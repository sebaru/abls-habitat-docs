# Les triggers _TRIGGER

Un trigger transmet une **demande d'impulsion** à un module D.L.S. Contrairement à un
[bistable](bistables.md), il ne mémorise pas un état durable : l'impulsion est visible
pendant un seul tour d'exécution de son module propriétaire.

## Déclaration

Déclarez le trigger dans le module qui doit recevoir l'impulsion :

```text
#define DEMANDE <-> _TRIGGER(libelle="Demande de traitement");
```

Le `libelle` est facultatif. Le module qui déclare le trigger en est le **propriétaire**.

## Demander et utiliser une impulsion

Un trigger est demandé en action par un autre module. Le propriétaire ne peut
pas demander son propre trigger ; il est le seul à pouvoir le lire en condition.

```text
/* Module TRAITEMENT : déclaration et réception */
#define DEMANDE <-> _TRIGGER(libelle="Demande de traitement");
#define A_TRAITER <-> _B(libelle="Traitement demandé");

- DEMANDE -> A_TRAITER;
```

```text
/* Module COMMANDE : demande adressée au module TRAITEMENT */
#define BOUTON <-> _DI(libelle="Bouton de demande");

- BOUTON -> TRAITEMENT:DEMANDE;
```

Le préfixe `/` est interdit directement devant un trigger, aussi bien en condition
(`/DEMANDE`) qu'en action (`/TRAITEMENT:DEMANDE`). Un autre module ne peut
pas lire `TRAITEMENT:DEMANDE` en condition.

## Cycle de l'impulsion

Le cycle de référence est **le tour du module propriétaire**, et non un tour global
de l'agent :

1. Une action demande une impulsion. Tant que sa condition reste vraie, elle en
   redemande une à chaque tour du module demandeur.
2. La demande active immédiatement le trigger. Toutes les conditions du
   propriétaire peuvent le lire pendant son prochain tour.
3. À la fin de ce tour, l'impulsion active est remise à zéro.

Plusieurs demandes avant un même tour du propriétaire sont donc fusionnées par un
**OU logique** : elles produisent une seule impulsion, pas une file d'attente.
En revanche, deux demandes séparées par un tour du propriétaire produisent deux
impulsions, chacune lors du tour propriétaire suivant sa demande. Des impulsions
peuvent ainsi être actives pendant deux tours consécutifs.

!!! warning "Pas de sauvegarde"
    Les impulsions en attente ne sont pas sauvegardées lors d'un rechargement ou
    d'un redémarrage. L'API et l'agent D.L.S doivent prendre en charge la même
    version de l'ABI D.L.S.
