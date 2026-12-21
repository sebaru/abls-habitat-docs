# Paramétrer les archives

Abls-Habitat enregistre les mesures des équipements (valeurs analogiques, états, compteurs, etc.). La page [/archive](https://console.abls-habitat.fr/archive) permet de consulter leur stockage et de configurer leur rétention.

## Deux niveaux de stockage

| Niveau | Organisation | Utilisation |
|---|---|---|
| **Chaud** (*hot*) | Une table avec des partitions mensuelles | Mesures récentes, utilisées par les courbes |
| **Froid** (*cold*) | Des tables annuelles | Conservation des mesures plus anciennes |

« Froid » désigne ici une séparation logique dans la base d'archives : le transfert ne déplace pas les données vers un autre service ou un stockage matériel différent.

!!! important "Le froid ne réduit pas la résolution"
    Lors du transfert, chaque mesure est copiée avec sa date et sa valeur d'origine. Elle n'est ni agrégée ni compressée par ce traitement. Les courbes de l'interface interrogent actuellement la table chaude uniquement : les données transférées au froid ne sont donc plus incluses dans ces courbes.

## Cycle de vie des mesures

1. L'agent DLS envoie les mesures à l'API, qui les met en attente avant leur insertion dans la base d'archives.
2. Les nouvelles mesures sont insérées dans les archives chaudes, dans la partition correspondant à leur mois.
3. La maintenance mensuelle transfère les partitions chaudes qui dépassent la rétention configurée dans une table froide correspondant à leur année. La partition chaude n'est supprimée qu'après la réussite de la copie.
4. Les anciennes tables froides sont supprimées lorsque leur année devient antérieure au seuil de purge.

Les maintenances automatiques s'exécutent normalement le premier jour du mois à 02 h, selon l'heure locale du serveur. L'insertion des mesures en attente est traitée séparément, toutes les minutes.

## Régler les durées de rétention

| Paramètre | Unité | Description |
|---|---|---|
| **Durée de rétention chaude** | Mois | Durée avant le transfert des partitions chaudes vers le froid |
| **Durée de rétention froide** | Années | Durée supplémentaire prise en compte pour la purge des tables froides |

Les domaines nouvellement créés utilisent généralement 18 mois pour le chaud et 2 ans pour le froid. Une valeur différente peut être présente sur un domaine existant : vérifiez les champs affichés dans la console.

La purge tient compte de la rétention chaude **et** froide : le seuil est calculé à partir de la durée chaude en mois, additionnée à la durée froide convertie en mois. Les opérations étant alignées sur des partitions mensuelles et des tables annuelles, la durée de conservation effective est approximative :

- le transfert chaud → froid porte sur des mois complets ;
- la purge supprime des années entières et peut donc conserver une table froide plus longtemps que le seuil calculé.

!!! warning "La purge est irréversible"
    Une fois une table froide supprimée, ses données ne sont plus disponibles dans la base d'archives. Réduire les durées de rétention peut donc entraîner leur suppression lors d'une maintenance ultérieure. Vérifiez vos sauvegardes avant de réduire ces valeurs.

Après avoir modifié les durées, cliquez sur **Save**. L'enregistrement de la configuration ne lance pas immédiatement le transfert ni la purge ; la maintenance automatique les effectuera à son prochain passage.

## Actions disponibles

- **Hot to Cold** : lance manuellement le transfert des partitions chaudes arrivées à échéance.
- **Delete Old** : lance manuellement la purge des tables froides arrivées à échéance.
- **Rebuild** : reconstruit une partition chaude sélectionnée, notamment pour récupérer de l'espace inutilisé.
- **Supprimer les archives** : supprime la table froide sélectionnée dans la liste. Cette action est définitive.

Ces opérations sont exécutées en arrière-plan. Le message de confirmation indique que l'opération a été lancée ; il ne signifie pas nécessairement qu'elle est terminée.

## Comprendre les indicateurs

La page affiche le nombre et la taille estimée des archives chaudes et froides, la liste des partitions chaudes, les tables froides et leur taille. Les nombres de lignes fournis par la base peuvent être des estimations.

Les courbes de supervision de la page suivent notamment la fragmentation et le nombre d'archives. La maintenance automatique peut reconstruire une partition chaude si elle dépasse 100 Mo et si sa fragmentation dépasse 5 %. Au plus une partition est reconstruite par domaine et par jour.

## Conseils

- Choisissez la rétention chaude selon la période que vous souhaitez consulter dans les courbes : les courbes actuelles ne lisent pas les tables froides.
- Vérifiez que l'espace disque permet le transfert : les mesures sont copiées avant la suppression de leur partition source.
- Surveillez la taille des archives et vérifiez vos sauvegardes, particulièrement avant de raccourcir la rétention ou de supprimer une table froide.
