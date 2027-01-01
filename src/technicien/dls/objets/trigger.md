# Les triggers _TRIGGER

Un trigger transmet une **demande d'impulsion** à un module D.L.S. Contrairement à un
[bistable](bistables.md), il ne mémorise pas un état durable : l'impulsion est visible
pendant un seul tour global de l'agent D.L.S.
[

## Déclaration

Déclarez le trigger dans le module qui doit recevoir l'impulsion :

```text
#define DEMANDE <-> _TRIGGER(libelle="Demande de traitement");
```

Le `libelle` est facultatif. Le module qui déclare le trigger en est le **propriétaire**.

## Demander et utiliser une impulsion

Tout module du même agent peut demander une impulsion en action ou lire le trigger
en condition. Dans un autre module, utilisez `MODULE:TRIGGER`.

```text
/* Module TRAITEMENT : déclaration et réception */
#define DEMANDE <-> _TRIGGER(libelle="Demande de traitement");
#define BOUTON_LOCAL <-> _DI(libelle="Demande locale");
#define A_TRAITER <-> _B(libelle="Traitement demandé");

- BOUTON_LOCAL -> DEMANDE;
- DEMANDE -> A_TRAITER;
```

```text
/* Module COMMANDE : demande adressée au module TRAITEMENT */
#define BOUTON <-> _DI(libelle="Bouton de demande");
#define DEMANDE_VUE <-> _B(libelle="Impulsion reçue");

- BOUTON -> TRAITEMENT:DEMANDE;
- TRAITEMENT:DEMANDE -> DEMANDE_VUE;
```

Le préfixe `/` est interdit directement devant un trigger, aussi bien en condition
(`/DEMANDE`) qu'en action (`/TRAITEMENT:DEMANDE`).

## Cycle de l'impulsion

1. Une demande est mise en attente, sans modifier l'impulsion active.
2. Au début du tour global, avant l'exécution des modules, l'agent
   applique les demandes et vide l'attente.
3. Tous les modules lisent la même valeur pendant ce tour, quel que soit leur
   ordre d'exécution. La lecture ne consomme pas l'impulsion.

Une demande émise par un module reste en attente jusqu'au début du tour suivant.
Plusieurs demandes entre deux applications sont fusionnées, pas mises en file
d'attente. L'impulsion est publiée sur **front montant** de la demande : une
demande renouvelée à chaque tour ne produit qu'une seule impulsion. Il faut
un tour global sans demande pour réarmer le trigger.

## Triggers système

Les tops horodatés `SYS:TOP_*` (voir [les bits système](../bits-systeme.md)) sont des
triggers du module `SYS` dont l'impulsion est émise par le moteur D.L.S lui-même.
Ils se lisent comme tout trigger, mais aucun module, y compris `SYS`, ne peut
déclencher un trigger de `SYS` : la compilation échoue avec
`TRIGGER 'SYS:...' is read-only`.

!!! warning "Pas de sauvegarde"
    Les impulsions en attente ne sont pas sauvegardées lors d'un rechargement ou
    d'un redémarrage. L'API et l'agent D.L.S doivent prendre en charge la même
    version de l'ABI D.L.S.
