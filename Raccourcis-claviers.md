Les raccourcis propres aux **plugins** sont traités dans la partie [[Plugins]], ceux propres aux **macros** dans la partie [[Macros]].

## Raccourcis clavier par défaut

La liste n'est pas exhaustive.

### Général

Voir [[Préférences générales]].

  * <key>Ctrl-o</key> : ouvrir un fichier.
  * <key>Ctrl-n</key> : crée un nouvel onglet.
  * <key>Ctrl-w</key> : ferme l'onglet actif.
  * <key>Clic molette</key> : ferme l'onglet visé.

Voir [[Préférences diverses]].

  * <key>Ctrl-Tab</key> : avance dans la liste des onglets ouverts.
  * <key>Ctrl-Shift-Tab</key> : recule dans la liste des onglets ouverts.
  * <key>Clic droit-Molette</key> : avance/recule dans la liste des onglets ouverts.

  * <key>Ctrl-s</key> : enregistre l'onglet actif.
  * <key>Ctrl-Alt-s</key> : enregistrer sous l'onglet actif.
  * <key>Ctrl-Shift-s</key> : enregistre tous les onglets modifiés.

  * <key>Alt-p</key> : imprimer l'onglet actif.
  * <key>Alt-F4</key> : quitter.

### Sélection

  * <key>Ctrl-a</key> : sélectionne tout.
  * <key>Alt</key> : sélection rectangulaire.

Il est possible de sélectionner une ou plusieurs lignes (retours chariot compris) en cliquant sur leurs numéros à gauche.

### Édition

  * <key>Ctrl-z</key> : annule la modification précédente.
  * <key>Ctrl-y</key> : rétablit la modification précédente.

Notepad++ enregistre un historique des modifications titanesque : vous pouvez revenir sur des heures de travail sans problème.

  * <key>Ctrl-x</key> : coupe la sélection.
  * <key>Ctrl-c</key> : copie la sélection.
  * <key>Ctrl-v</key> : colle l'élément en mémoire.
  * <key>Ctrl-d</key> : duplique la ligne active ou la sélection.

La duplication est parfois plus efficace que le couple copier/coller, et deviendra vite votre raccourci favori.

  * <key>Ctrl-i</key> : sépare la sélection en plusieurs lignes.
  * <key>Ctrl-j</key> : joint les lignes sélectionnées (supprime les retours chariot).
  * <key>Ctrl-l</key> : coupe la ligne active ou les lignes sélectionnées.
  * <key>Ctrl-t</key> : inverse la ligne active avec la précédente.

  * <key>Tab</key> : ajoute un niveau d'indentation à la ligne active ou la sélection.
  * <key>Shift-Tab</key> : supprime un niveau d'indentation à la ligne active ou la sélection.

  * <key>Ctrl-q</key> : Commente/décommente les lignes de la sélection.
  * <key>Ctrl-Shift-q</key> : Commente/décommente la sélection en mode multi-lignes.
Les commentaires s'adaptent automatiquement au langage utilisé.

  * <key>Ctrl-u</key> : met la sélection en minuscules.
  * <key>Ctrl-Shift-u</key> : met la sélection en majuscules.

  * <key>Ctrl-Entrée</key> : lance l'auto-complétion de mot sur la sélection.
  * <key>Ctrl-Espace</key> : lance l'auto-complétion de fonction sur la sélection.
Voir [[Préférences d'autocompletion]]

### Recherche, remplacement

Voir [[Recherches et remplacements]].

  * <key>Ctrl-g</key> : ouvre la fenêtre de positionnement.
  * <key>Ctrl-f</key> : ouvre la fenêtre de recherche.
  * <key>Ctrl-h</key> : ouvre la fenêtre de remplacement.
  * <key>Ctrl-Shift-f</key> : ouvre la fenêtre de recherche/remplacement dans les fichiers d'un dossier.
  * <key>C-r</key> : ouvre la fenêtre de recherche/remplacement complexe.

  * <key>F3</key> : recherche suivante.
  * <key>Shift-F3</key> : recherche précédente.
  * <key>Ctrl-m</key> : surligner toutes les occurrences de la recherche.
  * <key>Ctrl-Shift-m</key> : supprimer tous les surlignages.

  * <key>Ctrl-b</key> : aller au délimiteur jumeau.

### Affichage

  * <key>Ctrl-+</key> : zoome.
  * <key>Ctrl</key>+"-" : dézoome.
  * <key>Ctrl-Molette</key> : zoome/dézoome.
  * <key>Ctrl-/</key> : réinitialise le zoom.

  * <key>f11</key> : entrer/sortir du mode plein écran.
  * <key>f12</key> : entrer/sortir du mode "post-it" : les menus et bordures se retirent et la fenêtre se fixe au premier plan.

  * <key>Alt-h</key> : cacher la ligne active ou les lignes de la sélection.

Vous pouvez enrouler/dérouler des blocs d'instructions au moyen des petits "+/-" en début de lignes.

## Shortcut Mapper

Il est possible de créer ou modifier le raccourci clavier de importe quelle fonction de Notepad++, même celles habituellement inaccessibles (copier, coller, déplacement du curseur...).

Le //Shortcut Mapper// est accessible depuis le menu //Paramétrage -> Raccourcis clavier...// :

![Le Shortcut Mapper, qui gère les raccourcis claviers](npp_shortcut_mapper.png)

Double-cliquez sur une ligne (ou //Clic droit -> Modifier//) pour ouvrir la fenêtre //Shortcut//. Décochez-y toute option pour supprimer un raccourci :

![La fenêtre Shortcut, permettant de définir le raccourci clavier d'une fonction](npp_shortcut.png)

Les raccourcis de Scintilla peuvent être multiples, leur fenêtre d'attribution permet donc l'ajout ou la suppression de raccourcis pour une même fonction :

![La fenêtre Shortcut "améliorée", permettant de définir plusieurs raccourcis clavier pour une seule fonction](npp_shortcut_multi.png)
