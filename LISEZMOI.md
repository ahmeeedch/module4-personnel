# Carthage Airways · Module 4 « Gestion du personnel navigant »

Un seul `personnel.c`, un seul `personnel.h`, un `main.c`, même design que le module 1.

## Compiler et lancer

```sh
make -f Makefile.simple          # ou : chmod +x autogen.sh && ./autogen.sh && make
./src/carthage                   # TOUJOURS depuis ce dossier (les .txt y sont)
```

| Identifiant | Mot de passe | Ce qu'on voit |
|---|---|---|
| `admin` | `admin123` | espace administrateur |
| `PN1001` | `1234` | pilote, licence valide |
| `PN1009` | `1234` | copilote, qualification bientôt expirée (alerte) |
| `PN1004` | `1234` | pilote, licence expirée : affectation refusée |
| `PN1022` | `1234` | steward indisponible : affectation refusée |

## Cahier des charges → écrans → fonctions de `personnel.c`

| Demande | Écran | Fonctions |
|---|---|---|
| Ajouter, modifier, supprimer, unicité, contrôles | Admin · Ajouter / Modifier | `verifier_membre`, `ajouter_membre`, `modifier_membre`, `supprimer_membre` |
| Liste, recherche, filtre | Admin · Liste | `rechercher_membres`, `trier_membres_nom`, `bases_membres` |
| Consulter / mettre à jour ses coordonnées | Personnel · Mon profil | `modifier_coordonnees_membre` |
| Affectations (fonction spécifique) | Personnel · Vols disponibles | `vols_disponibles`, `affecter_membre` |
| Planning individuel | Personnel · Mon planning | `planning_membre`, `retirer_affectation` |
| Option 1 : statistiques | Admin · Statistiques | `minutes_vol`, `taux_disponibilite`, `statistiques_poste`, `statistiques_base` |
| Option 2 : licences et alertes | Admin · Licences | `etat_licence`, `etat_membre`, `mettre_a_jour_licence` |

Combo box **statiques** : `per_combo_poste`, `per_combo_base`, `per_combo_qualif` (liste écrite dans Glade).
Combo box **dynamiques** : `per_combo_f_base` (bases lues dans personnel.txt), `per_combo_f_dest` (destinations des vols).

## Règles choisies (non précisées par le cahier des charges : à valider en équipe)

- Équipage d'un vol : 1 pilote, 1 copilote, 1 chef de cabine, 3 hôtesses/stewards → `places_poste()`.
- Affectation refusée si : vol déjà parti, membre indisponible, licence ou qualification expirée le jour du vol,
  déjà affecté, plus de place pour ce poste, ou chevauchement avec un autre de ses vols.
- Alerte de licence : 60 jours avant l'expiration → `JOURS_ALERTE`.
- Taux de disponibilité : part des 30 prochains jours sans vol ; 0 % si indisponible ou licence expirée.
- Heures de vol : seulement les vols déjà arrivés.
- Âge minimum 18 ans ; matricule = PN + 4 chiffres.

## Changé pour l'intégration

- La connexion est sortie de `personnel.c` : elle est dans `connexion.c`, le même fichier dans les 3 modules.
- `per_admin_ouvrir()` et `per_espace_ouvrir()` reçoivent une fenêtre déjà créée.
- Le numéro du vol (TU199) est affiché à la place de l'identifiant.
- `vols.txt` et `affectations.txt` utilisent les vols du module 3.
- Les widgets de `window_personnel` s'appellent `epn_...`, car `esp_...` est pris par la fenêtre passager.

Fichiers : `personnel.txt` (`matricule;nom;prenom;naissance;sexe;poste;base;tel;email;licence;expiration;qualification;expiration;disponible`), `affectations.txt` (`matricule;id_vol`), `users.txt` (`login motdepasse ROLE`).

## Format commun de vols.txt

```
id;depart;arrivee;date_dep;date_arr;prix;escales;numero;passagers;avion;iata_dep;iata_arr
2001;Tunis;Paris;2026-11-15 08:00;2026-11-15 11:00;450.00;0;TU101;90;TS-IOL;TUN;CDG
```

Les 7 premiers champs sont ceux du module 3 (Réservations). `-` veut dire « pas encore choisi ».
Les autres modules gardent l'`id` ; le numéro (TU101) est seulement affiché.

## À la fusion

| Fichier | Que faire |
|---|---|
| `src/personnel.c`, `src/personnel.h` | copier tels quels dans `src/` du projet commun |
| `src/callbacks.c` | copier seulement la partie « MODULE », à la fin du `callbacks.c` commun |
| `carthage.glade` | reprendre `per_vbox_module` (page Personnel de l'admin) et la fenêtre `window_personnel` entière |
| `main.c`, `connexion.c/.h`, `ui_*`, `support.*` | ne pas copier : déjà dans le projet commun |
| `Makefile` | ajouter `personnel.o` ; si les `.txt` sont ailleurs : `-DFICHIER_VOLS='"data/vols.txt"'` |

Appels à ajouter dans le projet commun, après `ui_habiller()` et `shell_attacher()` :

```c
per_admin_ouvrir(fenetre_admin);
per_espace_ouvrir(window_personnel, matricule);   /* role PERSONNEL ; prefixe de shell_attacher : "epn" */
```
