# Solid Batch — Specification Fonctionnelle Detaillee

**Version :** 2.5.1
**Date :** 2026-12-09
**Auteur :** DRO

---

## 1. Objectif

Solid Batch est un plugin SketchUp (Pro et Make) qui permet d'effectuer des operations booleennes par lot sur plusieurs solides en une seule action : booléens natifs sous SketchUp Pro, moteur booléen Ruby intégré sous SketchUp Make. Il cible les utilisateurs qui ont besoin de combiner et soustraire de nombreux objets solides efficacement (ex. modelisation architecturale, preparation pour impression 3D, assemblages mecaniques).

## 2. Perimetre

### Inclus
- Fusion par lot de plusieurs objets solides via l'API native SketchUp Pro
- Outer shell par lot de plusieurs objets solides via l'API native SketchUp Pro
- Soustraction par lot des objets solides marques par couleur depuis le resultat fusionne
- Identification persistante par couleur des objets a soustraire
- Etape d'annulation unique pour toute l'operation par lot
- Restauration automatique des cercles ET des arcs cassés sur le résultat (les opérations booléennes natives détruisent les `ArcCurve` ; le plugin les reconstruit en **vrais cercles/arcs natifs** — `ArcCurve` avec inférence du centre — selon la méthode de Re-Cercle, et les soude en courbes sélectionnables en un clic quand la reconstruction native est impossible)
- Seuil configurable pour désactiver la restauration sur les très gros objets (performance)
- Seuil configurable du nombre minimum de segments pour la détection des arcs (compromis entre détection des arcs courts et faux positifs)
- Sous SketchUp Make : les mêmes opérations par le moteur booléen Ruby `solid_operations.rb` (Solid for Maker 1.0.1, d'après Eneroth Solid Tools, licence MIT) ; une seule ligne de code réserve Combine All à SketchUp Pro (EF-07)

### Exclu
- Moteur booleen custom sous SketchUp Pro (supprime en v2.0 — sous Pro, le plugin repose entierement sur les methodes natives)
- Operations individuelles union/subtract/split (disponibles nativement dans SketchUp Pro)
- SketchUp Free (version web) : n'exécute pas d'extensions

## 3. Utilisateurs cibles

- Architectes et designers travaillant avec des modeles multi-solides complexes dans SketchUp Pro
- Utilisateurs qui fusionnent frequemment de nombreux solides en un seul (murs + ouvertures, assemblages, moules)
- Utilisateurs preparant des modeles pour l'impression 3D ou le calcul de volume

## 4. Exigences

### 4.1 Exigences systeme

| Exigence | Valeur |
|----------|--------|
| Version SketchUp | Pro 2017 ou plus récent (booléens natifs) ; Make 2017 (moteur Ruby, EF-07) |
| Systeme d'exploitation | Windows / macOS (tout OS supporte par SketchUp) |
| Methodes Ruby API | `Group#union`, `Group#outer_shell`, `Group#subtract`, `Group#manifold?`, `Sketchup.is_pro?` |
| Restauration cercles/arcs | Cercles et arcs natifs dans toutes les versions (2017+), *Set Repair Options* partout. Seule la soudure de secours nécessite SketchUp 2020.1+ (`Entities#weld`) : avant, une chaîne non reconstructible en natif reste en segments. |
| Ruby | 2.2 (SketchUp 2017) ou plus récent : aucune syntaxe ni méthode Ruby 2.3+ |

### 4.2 Exigences fonctionnelles

#### EF-01 : Combine All (Union)

| Champ | Description |
|-------|-------------|
| **Entree** | Selection de 2+ groupes/composants solides |
| **Precondition** | Au moins un solide ne doit PAS avoir la couleur de soustraction |
| **Traitement** | 1. Separer la selection en solides de base et solides-outils par couleur de soustraction : un solide est un outil si le groupe/composant lui-meme a cette couleur, **ou si toutes ses faces l'affichent** (faces peintes a l'interieur ; pour chaque face : matiere avant, sinon arriere, sinon celle du groupe/composant). Si des solides de base n'ont qu'une partie de leurs faces de cette couleur : question Oui/Non (« N object(s) have only some of their faces in the subtract color… Continue? ») ; Non = rien n'est modifie, ces solides sont selectionnes. 2. Fusionner sequentiellement tous les solides de base avec `Group#union`. 3. Soustraire sequentiellement tous les solides-outils avec `Group#subtract`. 4. Les faces du resultat qui ont la couleur de soustraction (parois des trous, peintes par la soustraction avec la couleur de l'outil) reprennent la matiere par defaut (avant et arriere), dans la meme etape d'annulation : le resultat garde la couleur de la base et ne declenche pas la question Oui/Non a l'execution suivante. |
| **Sortie** | Un seul groupe/composant solide contenant le resultat |
| **Annulation** | L'operation entiere est annulee par un seul Ctrl+Z |
| **Gestion d'erreur** | Si une étape échoue (résultat nul ou non solide, ou erreur) : l'étape est annulée et, avec elle, toutes les étapes déjà faites (SketchUp annule toute la chaîne d'opérations enchaînées, vérifié par T14) ; le modèle revient comme avant Combine All, l'action précédente de l'utilisateur reste. Message : étape n sur N, opération (ex. « Subtract 2 of 3 »), solide (nom, position), raison ; ce solide est sélectionné |

#### EF-02 : Combine All (Shell)

| Champ | Description |
|-------|-------------|
| **Entree** | Selection de 2+ groupes/composants solides |
| **Precondition** | Au moins un solide ne doit PAS avoir la couleur de soustraction |
| **Traitement** | Identique a EF-01 mais la Phase 1 utilise `Group#outer_shell` au lieu de `Group#union` |
| **Sortie** | Un seul groupe/composant solide (enveloppe exterieure uniquement) |
| **Annulation** | L'operation entiere est annulee par un seul Ctrl+Z |
| **Gestion d'erreur** | Identique a EF-01 |

#### EF-03 : Set Subtract Color

| Champ | Description |
|-------|-------------|
| **Entree** | Selection contenant au moins un groupe/composant avec un materiau applique, ou dont toutes les faces affichent une seule couleur |
| **Traitement** | Lire la couleur du materiau du premier groupe/composant qui en a un ; sinon la couleur commune des faces du premier groupe/composant dont toutes les faces ont la meme couleur ; persister les valeurs RGB dans le registre SketchUp |
| **Sortie** | Message de confirmation affichant la couleur RGB enregistree |
| **Persistance** | La couleur est stockee dans le registre SketchUp sous le namespace `SolidBatch` ; survit au redemarrage de l'application |
| **Defaut** | Rouge (255, 0, 0) si aucune couleur n'a ete definie |

#### EF-04 : Set Repair Options

| Champ | Description |
|-------|-------------|
| **Entree** | Aucune sélection requise |
| **Traitement** | Ouvre une `UI.inputbox` avec trois champs : `Auto-repair circles on large objects` (Yes/No), `Large object threshold (edges)` (entier), `Min segments for arc detection` (entier ≥ 3). Persiste les trois valeurs dans le registre SketchUp. |
| **Sortie** | Messagebox récapitulatif des trois valeurs sauvegardées + brève explication du tradeoff bas/haut pour le min segments arc |
| **Persistance** | Stockage sous `SolidBatch/auto_repair_large` (string Yes/No), `SolidBatch/large_threshold` (entier), `SolidBatch/min_arc_segments` (entier) |
| **Defauts** | `Yes`, `10000` edges, `6` segments (une valeur déjà enregistrée dans le registre reste prioritaire) |

#### EF-05 : Restauration automatique des cercles ET arcs (Phase 3 de Combine All)

| Champ | Description |
|-------|-------------|
| **Entree** | Le solide résultant des phases 1 et 2 de Combine All |
| **Precondition** | `result.valid?` |
| **Traitement** | 1. Compter les edges du résultat (`CircleRestore.count_edges`). 2. Si `edge_count <= threshold` OU `auto_repair_large == 'Yes'` → exécuter `CircleRestore.restore_in_solid(result, min_arc_segments: <user_setting>)` (voir Algorithme). 3. Sinon → afficher une messagebox modale expliquant que la réparation est ignorée et comment l'activer. |
| **Sortie** | Hash `{native: N, welded: M, unwelded: K, reasons: {raison => n}}`. Cercles et arcs reconstruits en `Sketchup::ArcCurve` natives (inférence du centre, rayon et segments dans *Infos sur l'entité*), ou soudés en `Sketchup::Curve` (secours), OU messagebox modale si skippé. Bilan dans la console Ruby (avec les raisons des soudures) et dans la barre de statut. |
| **Algorithme** | Méthode de Re-Cercle v2.0.0, copiée dans le plugin (`solid_batch/circle_restore/`, aucune dépendance à Re-Cercle). (1) **Détection** sur toutes les arêtes du résultat (groupes/composants imbriqués compris) : chaînes de segments égaux dont les coins sont sur un même cercle et tournent du même angle (± 1 %), segments recoupés par un sommet en trop fusionnés ; chaîne fermée ≥ 6 segments = cercle, chaîne ouverte ≥ `min_arc_segments` = arc ; tolérance `max(0.001", 0,5 % × r)` ; cercles natifs intacts et anneaux adoucis/masqués ignorés. (2) **Classement** de chaque chaîne, redétectée juste avant sa reconstruction : `:native` (rien à faire), `:planar` (toutes les faces touchées dans son plan → effacement + `add_arc` même centre, rayon, nombre de segments et phase + `find_faces` + propriétés des faces restaurées par point témoin), `:volume` (extrémité d'un cylindre ou tronc de cône droit : trou, tenon → paroi effacée, cercle redessiné par `add_arc`, `Face#pushpull` jusqu'à l'autre extrémité, mise à l'échelle d'un cône, propriétés paroi/extrémités restaurées : les deux extrémités deviennent natives), `:weld` (le reste → `Entities#weld`, raison journalisée). Une ligne raccordée à un cercle le découpe en arcs natifs. (3) **Vérification** après chaque reconstruction native : une `ArcCurve` par morceau avec le nombre de segments attendu ; sinon une exception annule la Phase 3. |
| **Performance** | Depuis la 2.4.0, `Volume.repair_holes` retrouve les arêtes des trous par des grilles de cases de la taille de la tolérance (`BASE_TOL × 10`) au lieu de parcourir toutes les arêtes pour chaque trou (code de Solid for Maker 1.0.0). Résultat identique, vérifié par la batterie (T11 : grilles = parcours complet ; T12 : 13 cas, ancienne et nouvelle méthode sur la même géométrie) ; plaque à 20 trous : 9,6 → 2,2 s (SketchUp 2021). |
| **Constantes** | `Detector::MIN_CIRCLE = 6`, `Detector::MIN_ARC = 3` (plancher), `DEFAULT_MIN_ARC_SEGMENTS = 6` (configurable), `BASE_TOL = 0.001"`, `REL_TOL = 0,5 %`, `STEP_TOL = 1 %`, `MAX_STEP = 60°` |
| **Annulation** | Phase 3 chaînée à l'undo unique des phases 1/2 via opération transparente |
| **Echec** | Exception pendant la Phase 3 → seule la Phase 3 est annulée : le résultat booléen est conservé, ses cercles restent dans leur état, une messagebox l'explique |
| **Limitations** | Les faces recréées (paroi du trou, extrémités, face hôte) gardent matériau, balise et orientation mais perdent la position de leur texture et leurs attributs ; les identifiants d'entités changent. Un polygone régulier de 6 côtés ou plus (hexagone…) est indiscernable d'un cercle. Restent soudés (non natifs) : arcs d'une arête arrondie (congé), cercle sur une surface courbe, cylindre coupé par une arête, trous qui se croisent ou empilés, cylindre oblique, face triangulée, ligne raccordée à un cercle de cylindre. Avant SketchUp 2020.1 (pas de `Entities#weld`), ces chaînes restent en segments. |

#### EF-06 : Validation des solides

| Champ | Description |
|-------|-------------|
| **Entree** | Selection courante |
| **Traitement** | Filtrer les entites en Groupes et ComposantInstances qui passent le test `manifold?` |
| **Sortie** | Tableau de solides valides, ou message d'erreur si moins que le minimum requis |

#### EF-07 : Sans SketchUp Pro (SketchUp Make)

| Champ | Description |
|-------|-------------|
| **Entree** | Combine All (Union ou Shell) sous SketchUp Make |
| **Traitement** | Premier contrôle de Combine All : édition de SketchUp (`ruby = !Sketchup.is_pro?`, seul contrôle de l'édition dans tout le plugin). Sans Pro, les phases 1 et 2 passent par le moteur Ruby (`ruby_boolean`) : `SolidOperations.union(base, autre)`, `.outer_shell(base, autre)`, `.subtract(base, outil)` — base en premier, à l'inverse du `outil.subtract(base)` natif ; la base est modifiée sur place, l'autre solide effacé ; un composant partagé avec d'autres instances est d'abord rendu unique. La phase 3 (cercles) est la même. |
| **Sortie** | Le même résultat que sous Pro (mêmes volumes, cercles natifs, une seule annulation) |
| **Pro seulement** | La ligne `# return pro_only(__LINE__) if ruby`, juste après le contrôle de l'édition dans `do_combine_all_pro` (`solid_batch/main.rb`), est commentée par défaut. Décommentée, Combine All est réservé à SketchUp Pro : sans Pro, message « PRO Only vs. main.rb:<ligne> » (la ligne à recommenter), rien n'est modifié |
| **Limitations** | Plus lent que les booléens natifs sur les pièces chargées ; le Shell du moteur efface un solide enfermé dans un autre (l'Outer Shell natif le garde) |

### 4.3 Exigences non fonctionnelles

| ID | Exigence |
|----|----------|
| ENF-01 | Sous SketchUp Pro, pas de moteur booleen custom — reposer exclusivement sur les methodes natives |
| ENF-02 | Etape d'annulation unique pour toutes les operations par lot |
| ENF-03 | La couleur de soustraction persiste entre les sessions via le registre SketchUp |
| ENF-04 | Journalisation console (`puts`) pour chaque etape d'operation pour le debogage |
| ENF-05 | Gestion d'erreur gracieuse avec abandon + annulation en cas d'echec |
| ENF-06 | Affichage de la progression dans la barre de statut pendant les operations batch (`Solid Batch — Subtract 7/13 (54%)`) |
| ENF-07 | Operations transparentes : chaque etape booleenne a son propre start/commit (petits deltas rapides) chainees via `transparent = true` pour un seul undo ; annuler l'étape en cours annule toute la chaîne (T14) |
| ENF-08 | Restauration des cercles et arcs applicable uniquement à la fin (Phase 3), jamais à chaque étape intermédiaire — performance et fiabilité |
| ENF-09 | Les seuils `large_threshold`, `auto_repair_large` et `min_arc_segments` persistent dans le registre SketchUp |
| ENF-10 | Chaque chaîne est redétectée juste avant sa reconstruction (reconstruire un cylindre reconstruit aussi son autre extrémité) ; chaque reconstruction native est vérifiée |
| ENF-11 | Plugin autonome : le moteur des cercles est une copie de Re-Cercle v2.0.0 sous `SolidBatch::CircleRestore`, le moteur booléen Ruby `solid_operations.rb` une copie de Solid for Maker 1.0.1 (porté d'Eneroth Solid Tools 3.0.0, licence MIT, `LICENSE-solid-operations.txt`) sous `SolidBatch::SolidOperations` ; aucune dépendance à un autre plugin ou à une librairie commune |
| ENF-12 | Compatibilité SketchUp 2017 et Ruby 2.2 : aucune syntaxe ni méthode Ruby 2.3+, garde `respond_to?` pour toute API postérieure à 2017 (`Entities#weld`) |
| ENF-13 | Batterie de tests automatique (`tools/tests/run_tests.ps1`, SketchUp 2021 et Make 2017) ; une optimisation n'est acceptée que si elle donne le même résultat sur la même géométrie |

## 5. Architecture

### 5.1 Structure des fichiers

```
solid_batch.rb                # Point d'entree — enregistrement de l'extension
solid_batch/
  version.rb                  # Constante VERSION
  main.rb                     # Menu, toolbar, commandes, logique metier
  circle_restore.rb           # Module CircleRestore — point d'entrée de la restauration (Phase 3)
  circle_restore/             # Copie du moteur de Re-Cercle v2.0.0
    detector.rb               # Détection des chaînes et classement
    rebuilder.rb              # Reconstruction plane native, soudure de secours
    volume.rb                 # Reconstruction Push/Pull native des cylindres et cônes
  solid_operations.rb         # Moteur booléen Ruby (Solid for Maker 1.0.1, Eneroth Solid Tools, MIT)
  LICENSE-solid-operations.txt # Licence MIT du moteur
  icons/
    combine_pro_union_16.png  # Icones toolbar (16px et 24px)
    combine_pro_union_24.png
    combine_pro_shell_16.png
    combine_pro_shell_24.png
    setcolor_16.png
    setcolor_24.png
    repair_circles_16.png     # Nouvelle icône Set Repair Options
    repair_circles_24.png
```

### 5.2 Structure du module

```
SolidBatch                  # Namespace principal
  PLUGIN_DIR                  # Chemin du repertoire du plugin
  PLUGIN_NAME                 # "Solid Batch"
  VERSION                     # "2.5.1"

  # Gestion des couleurs
  subtract_color()            # Lire la couleur persistee
  save_subtract_color(color)  # Ecrire la couleur dans le registre
  color_match?(c1, c2)        # Comparer deux couleurs par RGB
  is_subtract_solid?(entity)  # Outil : l'entite, ou toutes ses faces, ont la couleur de soustraction
  partly_subtract_colored?(e) # Base dont une partie seulement des faces a cette couleur (question Oui/Non)
  subtract_face_count(e)      # [faces de la couleur de soustraction, faces]
  shown_color(e)              # Couleur commune de toutes les faces, ou nil
  clear_subtract_faces(s)     # Faces du resultat de la couleur de soustraction -> matiere par defaut

  # Options de réparation des cercles et arcs
  auto_repair_large()         # Lire le toggle Yes/No persisté
  save_auto_repair_large(v)   # Écrire le toggle dans le registre
  large_threshold()           # Lire le seuil edges persisté
  save_large_threshold(v)     # Écrire le seuil dans le registre
  min_arc_segments()          # Lire le seuil min segments arc persisté
  save_min_arc_segments(v)    # Écrire le seuil arc dans le registre

  # Validation
  get_solids(min_count)        # Filtrer la selection aux solides valides

  # Commandes
  do_combine_all_pro(mode)    # Union/shell + soustraction + restauration cercles & arcs
  do_set_subtract_color()     # Enregistrer la couleur de soustraction
  do_set_repair_options()     # Configurer auto-repair + seuil + min segments arc
  pro_only(line)              # Message « PRO Only vs. main.rb:<ligne> » (option Pro seulement, EF-07)
  ruby_boolean(op, base, other) # Booléen du moteur Ruby (solid_operations.rb)
  step_info / solid_label     # Étape en cours et solide (nom, position), pour le message d'échec
  combine_failed(...)         # Échec d'une étape : tout annuler, message, solide sélectionné

SolidBatch::SolidOperations # Moteur booléen Ruby (copie de Solid for Maker 1.0.1, MIT)

SolidBatch::CircleRestore   # Module de restauration des cercles et arcs
  DEFAULT_MIN_ARC_SEGMENTS    # 6 (arcs, configurable)
  count_edges(solid)          # Compte récursif des edges
  restore_in_solid(solid, min_arc_segments:)  # Retourne {native:, welded:, unwelded:, reasons:}
  summary(result, reasons:)   # Bilan sur une ligne (console, barre de statut)
  restore_chain(...)          # Redétection, classement, reconstruction d'une chaîne (restore_chain de Re-Cercle)
  check_planar / check_volume # Vérifications après reconstruction (raise si échec)
  Detector                    # Copie de detector.rb de Re-Cercle (chaînes, analyse)
  Rebuilder                   # Copie de rebuilder.rb de Re-Cercle (plan, soudure)
  Volume                      # Copie de volume.rb de Re-Cercle (détection, reconstruction)
```

### 5.3 Flux d'operation

```
L'utilisateur clique "Combine All (Union)" ou "(Shell)"
  |
  v
Verifier l'edition (Sketchup.is_pro?) — sans Pro : moteur Ruby (option Pro seulement : « PRO Only », fin)
  |
  v
get_solids(2) — valider la selection
  |
  v
Separer les solides par couleur de soustraction (objet, ou toutes ses faces)
  |
  v
Bases dont une partie des faces a cette couleur ? -> Oui/Non (Non : rien de modifie, selection)
  |
  v
Phase 1 : union/outer_shell sequentiel des solides de base
  |   Pour chaque etape :
  |     start_operation(transparent = !first_op)
  |     base[0].union(base[1]) -> commit
  |     start_operation(transparent = true)
  |     result.union(base[2]) -> commit -> ...
  |
  +---> Phase 2 : soustraction sequentielle des solides-outils
  |   Pour chaque etape :
  |     start_operation(transparent = true)
  |     tool[0].subtract(result) -> commit
  |     tool[1].subtract(result) -> commit -> ...
  |
  +---> Barre de statut : "Solid Batch — Subtract 7/13 (54%)"
  |
  +---> Faces du resultat de la couleur de soustraction -> matiere par defaut
  |     (start_operation(transparent = true), clear_subtract_faces)
  |
  +---> Phase 3 : restauration des cercles ET arcs sur le résultat final
  |   edge_count = CircleRestore.count_edges(result)
  |   si edge_count <= threshold OU auto_repair_large == 'Yes' :
  |     start_operation(transparent = true)
  |     CircleRestore.restore_in_solid(result, min_arc_segments: ...)
  |       Detector.find_chains (cercles ≥ 6, arcs ≥ min_arc_segments segments)
  |       pour chaque chaîne : redétection -> analyse ->
  |         :planar -> Rebuilder.planar (natif)     -> vérification
  |         :volume -> Volume.rebuild (Push/Pull)   -> vérification
  |         :weld   -> Rebuilder.weld (Curve, raison journalisée)
  |     -> commit   (exception -> annulation de la Phase 3 seule, résultat booléen conservé)
  |   sinon :
  |     UI.messagebox modale "Repair skipped"
  |
  v
Toutes les etapes chainees via operations transparentes → un seul Ctrl+Z
  |
  v
Selectionner le resultat
```

### 5.4 Utilisation de l'API native

Le plugin utilise les methodes suivantes de l'API Ruby SketchUp Pro :

| Methode | Receveur | Argument | Retour | Effet de bord |
|---------|----------|----------|--------|---------------|
| `union(other)` | Solide A | Solide B | Solide fusionne | Efface B |
| `outer_shell(other)` | Solide A | Solide B | Solide coque | Efface B |
| `subtract(base)` | Outil (efface) | Base (conservee) | Base modifiee | Efface l'outil |
| `manifold?` | Groupe/Composant | — | Booleen | Aucun |

**Important :** Pour `subtract`, le receveur est l'outil (qui est efface) et l'argument est la base (qui est modifiee et retournee). C'est l'inverse de ce que le nom de la methode pourrait suggerer.

## 6. Persistance des donnees

| Donnee | Stockage | Cle | Defaut |
|--------|----------|-----|--------|
| Couleur de soustraction (R) | Registre SketchUp | `SolidBatch/subtract_color_r` | 255 |
| Couleur de soustraction (G) | Registre SketchUp | `SolidBatch/subtract_color_g` | 0 |
| Couleur de soustraction (B) | Registre SketchUp | `SolidBatch/subtract_color_b` | 0 |
| Auto-repair circles on large objects | Registre SketchUp | `SolidBatch/auto_repair_large` | `Yes` |
| Seuil "gros objet" en edges | Registre SketchUp | `SolidBatch/large_threshold` | `10000` |
| Min segments pour détection arc | Registre SketchUp | `SolidBatch/min_arc_segments` | `6` |

## 7. Interface utilisateur

### 7.1 Menu

Situe dans **Extensions > Solid Batch** :
1. Combine All (Union)
2. Combine All (Shell)
3. *(separateur)*
4. Set Subtract Color
5. Set Repair Options

### 7.2 Barre d'outils

Nommee "Solid Batch", contient 4 boutons avec des variantes d'icones 16px et 24px :
1. Combine All (Union)
2. Combine All (Shell)
3. Set Subtract Color
4. Set Repair Options

### 7.3 Messages

Tous les messages utilisateur utilisent `UI.messagebox` avec `MB_OK`. Les messages d'erreur incluent le numero d'etape ou l'echec s'est produit.

## 8. Gestion des erreurs

| Scenario | Comportement |
|----------|-------------|
| Moins de 2 solides selectionnes | Afficher le decompte, abandonner |
| Sans SketchUp Pro, option Pro seulement (ligne décommentée) | Afficher « PRO Only vs. main.rb:<ligne> », abandonner (rien n'est modifié) |
| Tous les solides ont la couleur de soustraction | Afficher "aucun objet de base", abandonner |
| Solide de base dont une partie seulement des faces a la couleur de soustraction | Question Oui/Non ; Oui : il est uni comme base ; Non : rien n'est modifie, ces solides sont selectionnes |
| Etape booleenne echoue (resultat nil/invalide) | Annuler l'étape et les étapes déjà faites (modèle comme avant), message : étape n/N, opération, solide (nom, position), raison ; solide sélectionné |
| Echec de la restauration des cercles/arcs (Phase 3) | Annuler la Phase 3 seule (résultat booléen conservé, cercles laissés dans leur état), journaliser la backtrace, afficher un message |
| Exception pendant une étape | Comme un échec d'étape, avec le message de l'erreur ; entre deux étapes (aucune opération ouverte), les étapes déjà faites sont annulées par `Sketchup.undo` ; backtrace (10 premières lignes) dans la console |
| Exception inattendue hors étape | Abandonner l'operation ouverte, journaliser la backtrace, afficher le message d'erreur |

## 9. Historique des versions

| Version | Date | Changements |
|---------|------|-------------|
| 1.0.0 | 2026-04-03 | Version initiale — moteur booleen custom (union, subtract, split) |
| 2.0.0 | 2026-04-04 | Suppression du moteur custom. Ajout Combine All (Union/Shell) utilisant les methodes natives Pro. Ajout Set Subtract Color. Suppression des operations individuelles Union, Subtract, Split. Operations transparentes pour commits rapides + undo unique. Affichage progression dans la barre de statut. |
| 2.1.0 | 2026-04-11 | Ajout Phase 3 : restauration automatique des cercles cassés sur le résultat (module `CircleRestore` adapté de Re-Cercle). Ajout commande `Set Repair Options` pour configurer le seuil et le toggle auto-repair. Persistance des nouvelles options. Nouvelle icône `repair_circles_*.png`. |
| 2.2.0 | 2026-04-11 | Phase 3 étendue : restauration automatique des **arcs** en plus des cercles via `find_arcs_by_geometry` + `open_chain?`. Nouveau paramètre `Min segments for arc detection` configurable dans `Set Repair Options` (défaut 8). `restore_in_solid` retourne maintenant `{circles:, arcs:, total:}`. Stage 1b inséré entre cercles et fragments de Curves. |
| 2.2.1 | 2026-04-12 | Rétrocompatibilité SketchUp Pro 2017+. Remplacement de la safe navigation Ruby 2.3 (`&.`) par des checks nil classiques pour compatibilité Ruby 2.2. Ajout guard `respond_to?(:weld)` dans `CircleRestore` — Phase 3 silencieusement ignorée sur SketchUp < 2020.1. Menu/toolbar Set Repair Options masqués sur versions < 2020.1. |
| 2.3.0 | 2026-10-11 | Phase 3 reconstruite sur la méthode de Re-Cercle v2.0.0, copiée dans le plugin (`solid_batch/circle_restore/`, aucune dépendance) : les cercles et arcs cassés deviennent des `ArcCurve` **natives** (inférence du centre) — reconstruction plane, reconstruction Push/Pull des cylindres et troncs de cône (trous, tenons) — la soudure n'est plus qu'un secours (raison journalisée). Détection par chaînes de segments égaux (tolérance `max(0.001", 0,5 % r)`), cercles ≥ 6 segments, `min_arc_segments` par défaut 8 → 6. Vérification après reconstruction ; un échec de la Phase 3 n'annule que la Phase 3 (résultat booléen conservé). `restore_in_solid` retourne `{native:, welded:, unwelded:, reasons:}` ; bilan console et barre de statut. |
| 2.4.0 | 2026-10-26 | Cercles et arcs natifs aussi avant SketchUp 2020.1 (la garde `weld` ne bloque plus que la soudure de secours) ; *Set Repair Options* dans toutes les versions. `repair_holes` accéléré par des grilles (résultat identique ; plaque à 20 trous 9,6 → 2,2 s). Sans SketchUp Pro, Combine All affiche « PRO Only » (un seul contrôle de l'édition, `Sketchup.is_pro?`) ; contrôle `respond_to?(mode)` retiré. Ajout de `solid_operations.rb` (moteur booléen Ruby de Solid for Maker 1.0.1, Eneroth Solid Tools, MIT). Batterie de tests automatique `tools/tests` (SketchUp 2021 et Make 2017). |
| 2.4.1 | 2026-10-26 | Échec d'une étape de Combine All : message clair (étape n/N, opération, solide avec nom et position, raison), solide de l'étape sélectionné, modèle inchangé (vérifié : SketchUp annule toute la chaîne, T14 ; échecs forcés au début, au milieu, à la fin et erreur Ruby, T13). Erreur entre deux étapes : étapes déjà faites annulées. |
| 2.5.0 | 2026-10-26 | SketchUp Make : Combine All par le moteur Ruby par défaut ; une seule ligne (commentée) réserve Combine All à Pro (« PRO Only vs. main.rb:<ligne> »). Notice MIT d'Eneroth reprise exactement (« Copyright (c) 2017 Julia Christina Eneroth »). Batterie : tous les tests de Combine All aussi avec le moteur Ruby (Make 2017, et Make simulé sous Pro). |
| 2.5.1 | 2026-12-09 | Solide à soustraire reconnu aussi quand ce sont ses faces (et non le groupe/composant) qui ont la couleur de soustraction ; avant, il était uni à la base au lieu d'être soustrait. Base dont une partie seulement des faces a cette couleur : question Oui/Non avant Combine All. Faces du résultat peintes de la couleur de soustraction par la soustraction : matière par défaut. *Set Subtract Color* accepte un solide dont toutes les faces ont une seule couleur. Tests T16, T17 ; T04 vérifie qu'aucune face de la couleur de soustraction ne reste. |
