# Les Visuels **_I**

Les visuels, bit de classe **_I** vous permettent de matérialiser un objet, une commande, ou encore un état.
Chaque visuel est représenté par le **TECH_ID** de son D.L.S parent, et par son **ACRONYME**.
Par exemple, voici la définition la plus simple d'un visuel:

    /* Nous sommes dans le D.L.S "SONO" */
    /* Déclaration d'un visuel MON_VISUEL, de forme 'haut_parleur' */
    #define MON_VISUEL <-> _I(forme="haut_parleur");

Cette déclaration vous permet ensuite d'utiliser **MON_VISUEL** a l'intérieur même du D.L.S **SONO**.
Pour faire apparaitre ce visuel sur un autre D.L.S, il faudra utiliser un [lien](../liens.md) précisant son identification complète
**SONO:MON_VISUEL**.

---
## Comment piloter un visuel

Chaque visuel s'appui sur des options, permettant de définir facilement la déclinaison souhaitée par le [technicien](../../../admin/habilitations.md)
Ces options sont représentées dans la grammaire [D.L.S](../index.md) par les mots clefs suivants:

* `forme`: il s'agit de la forme principale du visuel. Pour choisir un visuel representant une porte, le champ forme sera `porte`.
* `mode`: il s'agit du mode principal d'affichage du visuel. Pour une porte, il peut s'agir du mode `ouverte` ou `fermée` par exemple.
* `color`: il s'agit de la couleur souhaitée d'affichage du visuel. Les couleurs sont représentées par leurs noms en anglais.
* `cligno`: cette option permet de faire clignoter le visuel dans l'interface.
* `noshow`: cette option permet de faire disparaitre le visuel à l'écran.
* `disable`: cette option permet de rendre inactif un viuel. Il n'est plus cliquable.
* `input`: cette option permet de relier un visuel à un bit interne, par exemple, un registre ou une entrée analogique. Le visuel permet ainsi d'afficher la valeur de ce bit interne en temps réel.
* `rw` / `ro`: ces options rendent un cadran modifiable (`rw`) ou en lecture seule (`ro`) depuis un synoptique. Par exemple, pour appliquer une consigne de température de chauffage. Voir [les cadrans modifiables](#les-cadrans-modifiables).

Voici des exemples de déclinaisons d'une même forme selon plusieurs `mode` et `color`:

    /* Nous sommes dans le D.L.S "SONO" */
    /* Déclaration d'un visuel MON_HAUT_PARLEUR, de forme 'haut_parleur' */
    /* Par défaut, le visuel est dans le mode inactif, en blanc */
    #define MON_HAUT_PARLEUR <-> _I(forme="haut_parleur", mode="inactif", color="white");

    /* Si MA_CONDITION est vraie, le visuel est actif, de couleur rouge, */
    /* et clignotant */
    - MA_CONDITION -> MON_HAUT_PARLEUR(mode="actif", color="red", cligno);

---
## Les cadrans modifiables

Un visuel déclaré avec `input` est un **cadran** : il affiche la valeur de sa cible.
Avec l'option `rw`, l'utilisateur peut saisir une nouvelle valeur depuis le synoptique : elle est
écrite dans le registre cible par l'agent D.L.S.

Un exemple de pilotage d'une consigne de chauffage:

    /* Nous sommes dans le D.L.S "CHAUFFAGE" */
    #define CONSIGNE            <-> _R(libelle="Consigne de chauffage", unite="°C");
    #define MODE_AUTO           <-> _B(libelle="Chauffage en mode automatique");
    /* Cadran modifiable entre 15 et 25°C */
    #define MON_VISUEL_CONSIGNE <-> _I(input=CONSIGNE, min=15, max=25, rw);

    /* En mode automatique, la consigne n'est plus modifiable */
    -  MODE_AUTO -> MON_VISUEL_CONSIGNE(ro);
    - /MODE_AUTO -> MON_VISUEL_CONSIGNE(rw);

Les règles sont les suivantes:

* seul un cadran dont l'`input` est un registre **_R** peut être `rw`. Un cadran sur une entrée analogique,
  un compteur ou un bistable est toujours en lecture seule;
* `rw`, `rw=1` et `rw=true` rendent le cadran modifiable; `ro`, `rw=0` et `rw=false` le passent en lecture seule.
  Toute autre valeur, ou `rw` et `ro` dans la même liste d'options, est une erreur de compilation;
* l'option de la déclaration donne l'état au chargement du module. Sans option, le cadran est en lecture seule;
* dans une action, `rw` ou `ro` est **mémorisé**: le cadran garde cet état jusqu'à ce qu'une autre action le change.
  Une action qui ne précise ni `rw` ni `ro` ne le modifie pas;
* la saisie est refusée si le cadran est en lecture seule, `disable` ou `noshow`, ou si l'utilisateur
  n'a pas le niveau d'accès du synoptique;
* la valeur saisie est ramenée entre `min` et `max` avant d'être écrite dans le registre.

!!! warning "Mots réservés"
    `ro`, `true` et `false` (en minuscules) sont des mots réservés de la grammaire D.L.S. Ils ne peuvent plus être utilisés comme noms de bits.

---
##Les couleurs

Les couleurs HTML sont reconnues, dans le format string, comme ci dessous:

* black
* brown
* white
* blue
* darkgreen
* gray
* green
* lightblue
* orange
* red
* yellow

---
## Les visuels complexes

Certaines formes de visuelles sont particulières, dans le sens ou le visuel en question est construit de manière dynamique.
Ces visuels complexes sont les suivants:

| forme                            |  description |
|:--------------------------------:|:-------------|
| [bouton](../../visuels/boutons.md)   | Ce visuel affiche un bouton dont le titre est le `libelle` |
| [comment](../../visuels/commentaires.md) | Ce visuel affiche son `libelle` sous la forme de texte, avec une police et une couleur dependants du `mode` et `color` |
| encadre          | Ce visuel affiche un cadre de couleur `color`, surmonté d'un titre selon le `libelle`. La taille du cadre est determinée selon son `mode` |




