# Journal des modifications — Solid Batch

## Roadmap

- **v1.0** (livrée 2026-04-03) — Première version. Union, Subtract (multi-clic), Split. Ruby pur, fonctionne sans SketchUp Pro. Performances O(n²) sur le ray casting.
- **v2.0** (planifiée) — Optimisation Ruby : index spatial (bounding box pre-check, octree) pour `within?`, hash des plans pour `find_corresponding_faces`. Cible : 10-50x plus rapide sur modèles complexes (1000+ faces).
- **v3.0** (planifiée) — Backend Python avec trimesh/CGAL pour les opérations booléennes. Le plugin Ruby exporte la géométrie, appelle un script Python, réimporte le résultat. Vitesse C++ native pour le calcul booléen.

---

## Session du 2026-12-09

### Livraison 2.5.1 — outils dont ce sont les faces qui ont la couleur de soustraction

- **Demande utilisateur** : `exemple.skp` (non suivi) : les objets se soustraient bien avec l'outil Subtract de SketchUp, mais pas avec Combine All.
- **Diagnostic** (SketchUp 2021 lancé sur une copie du fichier, script de diagnostic hors dépôt) : un groupe blanc et 176 composants dont la matière de l'instance est vide et dont les **faces** sont peintes de la couleur de soustraction RGB(255, 229, 204). `is_subtract_solid?` ne lisait que la matière de l'instance : les 176 outils étaient unis à la base au lieu d'être soustraits (union de 177 objets, d'où aussi la lenteur). Test rapide (base + 1 outil) : volume 2 000 750 168 → 2 002 632 181 (union) avec le code 2.5.0, → 2 001 230 713 (soustraction) avec la détection corrigée.
- **solid_batch/main.rb** — `is_subtract_solid?` : matière de l'instance (comme avant) ou toutes les faces de la couleur de soustraction (matière avant, sinon arrière, sinon celle de l'instance) ; nouvelles méthodes `subtract_face_count`, `partly_subtract_colored?`, `shown_color`, `clear_subtract_faces`. Combine All : question Oui/Non quand des solides de base n'ont qu'une partie de leurs faces de cette couleur (Non : rien de modifié, ces solides sélectionnés) ; après la phase 2, faces du résultat de la couleur de soustraction remises à la matière par défaut (opération enchaînée, même annulation). *Set Subtract Color* : à défaut de matière sur l'instance, couleur commune de toutes les faces.
- **solid_batch/version.rb**, **solid_batch.rb** — Version 2.5.1.
- **tools/tests/run_tests.rb** — Réponses des `UI.messagebox` pilotables (`answers`) ; T04 : aucune face de la couleur de soustraction ne reste (vérification au lieu d'une note) ; T16 (natif et moteur Ruby) : outil aux faces peintes, outil peint sauf une face (Non / Oui) ; T17 : *Set Subtract Color*.
- **tools/tests/run_tests.ps1** — Sauvegarde de `PrivatePreferences.json` avant de l'écrire (`Backup-Preferences`, repris de Solid Progress : `%USERPROFILE%\claude-backups\<date>\LOCALAPPDATA\…`, 5 dernières gardées ; copie ratée → fichier non touché).
- **Documentation** — FSD FR/EN (EF-01, EF-03, méthodes, flux, erreurs, historique 2.5.1), manuels FR/EN (outils peints par faces, message « only some of their faces », parois des trous remises à la matière par défaut), README (démarrage rapide), PRD (EF-08 à EF-10, critères, décision).
- **Tests** : SketchUp 2021 : 55 réussis, 0 échec (333 vérifications) ; Make 2017 : 32 réussis, 0 échec (186). Premier passage sous 2017 : T16 « Oui » en échec à cause du test (le résultat de l'union y est le composant, premier de la sélection ; le test ne cherchait que des groupes), test corrigé. `exemple.skp` avec le plugin installé : 176 outils sur 176 reconnus, base + 1 outil puis + 5 outils soustraits, aucune face de la couleur de soustraction sur le résultat. Test de l'utilisateur : OK.
- **build/solid_batch.rbz** — Reconstruit (2.5.1, 19 fichiers, chemins avec `/`).
- **PRD.md** — EF-08 à EF-10 livrées en v2.5.1, historique des livraisons.
- **docs/SKETCHUCATION.md** (exclu de git, sauvegardé avant) — Version 2.5.1, notes de version, démarrage rapide, message « only some of their faces ».
- Étiquette `v2.5.1` et release GitHub avec le `.rbz`.

### Mise à jour SketchUcation 2.5.1 (aucun code)

- **SketchUcation PluginStore** (Dev Tools, par le navigateur, utilisateur connecté lui-même) — `.rbz` remplacé par « Upload new release » (la page indique que la publication n'est pas touchée ; le plugin est resté publié) ; Details : version `2.5.1` ; Release notes : v2.5.1 ; Quick start et Documentation : « the object itself, or all its faces » ; Documentation > Troubleshooting : message « only some of their faces ». Overview inchangé. Page publique vérifiée : v2.5.1, mise à jour le 2026-12-09. La republication 2.5.0 avait été validée entre-temps.
- **TACHES.md** — SketchUcation 2.5.1 fait ; republication 2.5.0 constatée.

## Session du 2026-10-26

### Préparation de la reprise (aucun code)

- **Demande utilisateur** (depuis la session Solid Procedural / Solid for Maker) : préparer dans Solid Batch le même travail de correction et d'optimisation que dans Solid Procedural 1.1.0 à 1.1.2, pour reprendre dans une nouvelle session ouverte dans ce dossier.
- **CLAUDE.md** (créé) — Instructions de projet : lire `TACHES.md` au démarrage, skills à charger, règles (nom identique partout, dépôt public sans chemin local, plugin autonome, booléens natifs inchangés sous Pro, Ruby 2.2 si Make est retenu, fiabilité avant vitesse, batterie de tests).
- **TACHES.md** (créé) — État de la 2.3.0 ; constats vérifiés par `diff` avec Solid Procedural (garde `weld` qui bloque toute reconstruction des cercles avant 2020.1, `repair_holes` non accéléré, *Set Repair Options* caché avant 2020.1, Make non détecté par `respond_to?`) ; décisions à prendre (moteur de Solid for Maker 1.0.1 sous Make ou non, version, installation, outils de test, release) ; plan en lots A (batterie de tests) à E (documentation et livraison) ; pièges connus.

### Mise à jour SketchUcation 2.5.0 (aucun code)

- **SketchUcation PluginStore** (Dev Tools, par le navigateur, à la demande de l'utilisateur, connecté lui-même) — Basic Info : version `2.5.0` (au lieu de `_2.2.1`), nouvelle description courte (Pro et Make 2017) ; Overview : présentation complète (description, fonctions, compatibilité Pro / Make, configuration, installation, crédits Eneroth, vidéo) ; Documentation et Release Notes à jour (2.3.0 à 2.5.0) ; `Solid_Batch.rbz` remplacé par la 2.5.0. Start, compatibilité, liens et Author Info inchangés. Enregistrement vérifié en rouvrant l'éditeur. Le retrait de l'ancien `.rbz` a dépublié le plugin ; republication demandée, en attente de validation par les administrateurs de SketchUcation.
- **TACHES.md** — Suite : état de la mise à jour SketchUcation (à vérifier : retour dans le PluginStore).

### Livraison 2.5.0 — SketchUp Make débloqué, licence d'Eneroth en ordre

- **Demande utilisateur** : pas de diffusion par l'Extension Warehouse ; Solid Batch, Solid Procedural et Solid for Maker débloqués pour Make, avec une seule ligne à commenter ou décommenter pour bloquer Make ; mécanisme documenté publiquement ; version 2.5.0 ; changements de Solid Procedural et Solid for Maker dans leurs propres sessions.
- **solid_batch/main.rb** — La ligne `return pro_only(__LINE__) if ruby` est livrée en commentaire : sous Make, Combine All passe par le moteur Ruby ; décommentée, « PRO Only vs. main.rb:<ligne> ». Commentaire public au-dessus (seul contrôle de l'édition du plugin, comment réserver à Pro). Commentaire de `pro_only` mis à jour.
- **solid_batch/solid_operations.rb** (en-tête seulement), **solid_batch/LICENSE-solid-operations.txt** — Ligne exacte du `LICENSE.md` d'Eneroth : « Copyright (c) 2017 Julia Christina Eneroth » (au lieu de « 2017-2018 »).
- **tools/tests/run_tests.rb** — Tests de Combine All (T02 à T05, T08, T12, T13) avec chaque moteur de la version (`engines` : natif et moteur Ruby sous Pro, Make simulé ; moteur Ruby sous Make) ; T06 aussi sous Make ; T10 réécrit (un seul `is_pro?` dans les fichiers du plugin, aucun autre message Pro, ligne Pro seulement commentée par défaut juste après le contrôle, copie de `main.rb` avec la ligne décommentée → « PRO Only vs. main.rb:<ligne> » exact, rien de modifié) ; T15 (base composant partagée, moteur Ruby). Aides `engines`, `use_engine`, `boolean` / `run_steps` par moteur, `load_main_pro_only`, `restore_main`, `force_failure` / `remove_failure` pour le moteur. **tools/tests/local/** supprimé (tests repris dans la batterie publique).
- **Documentation** — Version 2.5.0 ; README (titre, Pro et Make, section « SketchUp Pro only (developers) », « not an official Eneroth extension », rappel de la licence non commerciale de Make) ; FSD FR/EN (objectif, périmètre, configuration, EF-07 réécrite, module, flux, erreurs, historique) ; manuels FR/EN (présentation, configuration, tableau par version, dépannage « PRO Only vs. main.rb:… ») ; PRD (usages, périmètre, EF-07, NF-11, critères, contraintes de licence, décision Extension Warehouse, historique) ; `TACHES.md` (décisions 1 et 6 révisées, état, suite). Notes privées et mémoire mises à jour (la consigne privée est remplacée).
- **Autres dépôts (notes seulement, non commitées)** — `../sketchup-solid-for-maker/TACHES.md` et `JOURNAL.md` ; `../sketchup-solid-procedural/TACHES.md` (créé) et `JOURNAL.md`.
- **Incident et correction de tools/tests/run_tests.ps1** — Le lanceur lisait `PrivatePreferences.json` de SketchUp 2021 avec `Get-Content -Raw` (Windows PowerShell 5.1 : lu en ANSI) et le réécrivait en UTF-8 : chaque passage réencodait les caractères accentués du fichier, qui a atteint 1,96 Go ; SketchUp 2021 ne démarrait plus. Correction : `[IO.File]::ReadAllText` / `WriteAllText` avec `UTF8Encoding($false)`, fichier de plus de 20 Mo non touché, rétablissement de l'écran d'accueil dans un `try` (le rapport est toujours affiché). Fichier de l'utilisateur réparé hors dépôt (réencodage défait chaîne par chaîne, entrées géantes retirées : SketchUp les recrée par défaut), 52 Ko, SketchUp 2021 redémarre. Vérifié ensuite : un passage complet sous 2021 ne change qu'une ligne du fichier, `RunCounterSU` (compteur de lancements de SketchUp). Même défaut signalé dans les lanceurs de Solid Procedural et de Solid for Maker (leurs `TACHES.md`).
- **Validation** — SketchUp 2021 : 52 réussis, 0 échec (moteur natif et moteur Ruby, Make simulé). Make 2017 : 30 réussis, 0 échec, **0 sauté** (tous les tests de Combine All avec le moteur Ruby ; plaque à 20 trous 8,1 → 1,6 s).

### Livraison 2.4.1 — échec d'une étape de Combine All

- **Demande utilisateur** : en cas d'échec d'une étape, revenir au modèle d'avant (option B) avec un message bien clair de l'étape qui n'a pas fonctionné.
- **Constat corrigé** : le premier essai (`abort_operation` puis `Sketchup.undo` des étapes déjà faites) annulait aussi l'action de l'utilisateur d'avant Combine All (T13 en échec). Diagnostic T14 (2021 et Make 2017) : annuler une opération enchaînée (transparente) annule toute la chaîne. La 2.4.0 revenait donc déjà au modèle d'avant ; le constat écrit à la livraison 2.4.0 était faux (corrigé dans `TACHES.md` et le PRD).
- **solid_batch/main.rb** — `step_info`, `solid_label` (nom, position au centre de la boîte englobante, coordonnées séparées par des points-virgules), `combine_failed` : opération ouverte annulée (toute la chaîne avec elle) ; erreur entre deux étapes (aucune opération ouverte) : étapes déjà faites annulées par `Sketchup.undo` ; message « Combine All failed at step n of N: <opération>, <solide>. <raison> » + « Nothing was changed » ; solide de l'étape sélectionné (retrouvé par `persistent_id` si besoin). Ligne de garde inchangée.
- **tools/tests/run_tests.rb** — T13 (4 cas : échec forcé à l'étape 1, au milieu, à la dernière, erreur Ruby ; modèle comme avant, action précédente gardée, message, solide sélectionné) ; T14 (comportement de SketchUp : annulation d'une opération enchaînée). Test local L05 (moteur Ruby).
- **Validation** — SketchUp 2021 : 46 réussis, 0 échec. Make 2017 : 23 réussis, 0 échec, 23 sautés (booléens natifs).
- **Documentation** — Version 2.4.1 (`solid_batch.rb`, `version.rb`) ; FSD FR/EN (EF-01 gestion d'erreur, modules, ENF-07, erreurs, historique) ; manuels FR/EN (dépannage du message d'échec) ; README ; PRD (NF-10, critères T13/T14, décision, historique) ; `TACHES.md`.

### Lot E — documentation et livraison 2.4.0

- **solid_batch.rb, solid_batch/version.rb** — Version 2.4.0.
- **PRD.md** (créé) — Contexte, usages, objectifs, périmètre, exigences EF-01 à EF-07 et NF-01 à NF-09 avec statuts, contraintes, critères d'acceptation rattachés aux tests, décisions et questions ouvertes, historique des livraisons 1.0.0 à 2.4.0.
- **docs/FSD_FR.md, docs/FSD_EN.md** — Version 2.4.0 ; périmètre (Make / Free : « PRO Only ») ; configuration requise (cercles natifs dans toutes les versions, soudure de secours 2020.1+, Ruby 2.2) ; EF-05 : performance de `repair_holes`, chaînes non soudées avant 2020.1 ; EF-07 (sans SketchUp Pro) ; ENF-01 reformulée, ENF-11 (moteur Ruby, MIT), ENF-12 (SketchUp 2017, Ruby 2.2), ENF-13 (batterie de tests) ; fichiers et modules ; flux ; erreurs ; historique 2.4.0.
- **docs/USER_MANUAL_FR.md, docs/USER_MANUAL_EN.md** — Tableau des fonctions par version (tout dès Pro 2017, soudure de secours 2020.1+, Make / Free : « PRO Only ») ; Phase 3 avant 2020.1 ; dépannage « PRO Only ».
- **README.md** — Configuration requise mise à jour, section « Tests » (développeurs), crédit du moteur `solid_operations.rb` (Eneroth Solid Tools, MIT) ; anglais et français.
- **TACHES.md** — Lot E coché, suite possible. Notes SketchUcation locales (exclues de git) : version 2.4.0, compatibilité, notes de version.

### Lot D — moteur Ruby `solid_operations.rb`

- **solid_batch/solid_operations.rb** (créé) — Copie du moteur de Solid for Maker 1.0.1 (commit `2b2a596`, porté d'Eneroth Solid Tools 3.0.0), module `SolidForMaker` → `SolidBatch`, corps identique (vérifié par `diff`) ; en-tête avec copyright et licence MIT, liste des changements faits dans Solid for Maker.
- **solid_batch/LICENSE-solid-operations.txt** (créé) — Licence MIT du moteur (Eneroth, DRO).
- **solid_batch/main.rb** — `require_relative 'solid_operations'` ; `ruby_boolean(op, base, autre)` (moteur Ruby : base modifiée sur place, autre solide effacé ; composant partagé avec d'autres instances rendu unique d'abord) ; phases 1 et 2 : moteur natif sous Pro, inchangé ; un seul contrôle de l'édition de SketchUp dans tout le plugin ; contrôle `respond_to?(mode)` et son message « requires SketchUp Pro » retirés.
- **tools/tests/run_tests.rb** — `solid_operations` rechargé, T01 vérifie qu'il est chargé ; comparaison de T12 déplacée dans `compare_repair` ; cas de T12 gardés pour les tests locaux.
- **Validation** — SketchUp 2021 : 40 réussis, 0 échec (tests publics inchangés). Make 2017 : 21 réussis, 0 échec, 19 sautés (pas de booléens natifs).

### Lot C — versions antérieures à 2020.1 et SketchUp Make

- **solid_batch/circle_restore.rb** — Garde `respond_to?(:weld)` retirée de `restore_in_solid` (comme Solid Procedural M1) : seule la soudure de secours a besoin de `Entities#weld` (`Rebuilder.weld` renvoie déjà `:unavailable`) ; les reconstructions natives tournent avant 2020.1.
- **solid_batch/main.rb** — *Set Repair Options* dans toutes les versions (menu et barre d'outils, condition `>= 20.1` retirée) ; `do_combine_all_pro` commence par un contrôle `Sketchup.is_pro?` : sans SketchUp Pro, message « PRO Only » (méthode `pro_only`) avant toute autre vérification.
- **tools/tests/run_tests.rb** — `force_pro` / `restore_pro` (`Sketchup.is_pro?` simulé) ; T04, T07, T08 vérifient les cercles natifs dans toutes les versions ; T06 sauté sous Make ; T10 réécrit (message « PRO Only », rien de modifié ; sous Pro, Make simulé) ; tests locaux facultatifs chargés s'ils existent.
- **Validation** — SketchUp 2021 : 25 réussis, 0 échec, 0 sauté. Make 2017 : 6 réussis, 0 échec, 19 sautés (pas de booléens natifs) ; T07 : 2 cercles natifs reconstruits sous 2017.

### Lot B — accélération de `repair_holes` (résultat identique)

- **tools/tests/run_tests.rb** — Ajout de T11 (grilles de `repair_holes` = parcours complet, 2 200 recherches) et de T12 (13 cas de Solid Procedural T15 : reconstruction des cercles par l'ancienne méthode puis par celle du plugin, sur la même géométrie, opération annulée entre les deux ; faces, arêtes, cercles, compteurs et appels comparés ; plaque à 20 trous au moins 2 fois plus rapide). Aides `boolean` et `run_steps` ; `setup` annule son opération en cas d'exception ; définitions `TempInstance#n` laissées par les booléens natifs supprimées par le test.
- **Référence sur le code 2.3.0** (2021) : 22 réussis, 0 échec ; les 13 cas identiques (ancienne méthode contre elle-même).
- **solid_batch/circle_restore/volume.rb** — `repair_holes` cherche les arêtes des trous dans des grilles de cases de la taille de la tolérance au lieu de parcourir toutes les arêtes pour chaque trou ; ajout de `hole_edge`, `point_grid`, `cell_of`, `near_items`, `near_grid?` ; note d'en-tête. Copie du fichier de Solid Procedural 1.1.1 (code de Solid for Maker 1.0.0), noms remplacés ; même tolérance (`Detector::BASE_TOL * 10`).
- **Validation** — SketchUp 2021 : 23 réussis, 0 échec, 1 sauté ; 13 cas identiques, T11 sans écart, plaque à 20 trous 9,6 → 2,2 s. Make 2017 : 6 réussis, 0 échec, 18 sautés (pas de booléens natifs), T11 sans écart (Ruby 2.2.4).
- **OPTIMISATION_REPAIR_HOLES.md** — Ligne Solid Batch du tableau § 8 : fait.

### Lot A — batterie de tests automatiques (code du plugin inchangé)

- **tools/tests/run_tests.ps1** (créé) — Lanceur repris de Solid Procedural : SketchUp trouvé par le registre (`InstallLocation`), refus de démarrer si SketchUp est ouvert, déploiement (`solid_batch.rb` + miroir de `solid_batch/`), `-RubyStartup`, attente du rapport terminé par `DONE`, fermeture du seul SketchUp lancé (numéro de processus), écran d'accueil de 2021 coupé puis remis. Options `-Versions`, `-NoDeploy`, `-Timeout`. ASCII seulement (vérifié, analyse Windows PowerShell 5.1 OK).
- **tools/tests/run_tests.rb** (créé) — Cadre de Solid Procedural (module `SolidBatch::Tests`, modèle neuf, étapes par minuteries, rapport `results/latest-<version>.txt`), `UI.messagebox` et `UI.inputbox` enregistrés, `Sketchup.write_default` enregistré (aucune écriture dans le registre), options du plugin forcées puis rétablies après chaque test ; aides reprises pour le lot B (`shape_signature`, `force_repair`, `repair_holes_scan`…). Tests T01 à T10. Syntaxe vérifiée (`ruby -wc`), aucun chemin local.
- **.gitignore** — Ajout de `tools/tests/results/` (rapports non suivis).
- **Premier passage** — SketchUp 2021 : 9 réussis, 0 échec, 1 sauté. Make 2017 : 5 réussis, 0 échec, 5 sautés ; sous Make, Combine All affiche « Combine All error: 'union' is a Pro only feature. » (exception de l'API), aucun solide perdu ; aucun cercle natif avant 2020.1.
- **TACHES.md** — Lot A coché, constats ajoutés (Make confirmé, échec au milieu d'un lot, couleur de soustraction sur les parois des trous).

### Décisions de début de session (aucun code)

- **TACHES.md** — Décisions prises : SketchUp Make (moteur Ruby de Solid for Maker 1.0.1 copié dans `solid_batch/solid_operations.rb`, licence MIT ; « PRO Only » sous Make ; booléens natifs inchangés sous Pro), version 2.4.0, installation dans SketchUp 2021 et Make 2017, outils de test publics sans chemin local, release GitHub v2.4.0 avec le `.rbz`, documentation publique minimale sur le moteur. Lot D réécrit en conséquence ; notes propres au PC dans un fichier local exclu de git.

### Nettoyage des règles de permission locales (aucun code)

- **.claude/settings.local.json** (non suivi par git) — Avertissement de Claude Code sur une règle `cp …/icons/*.png` trop large (`*` accepte n'importe quel texte). Suppression de 37 règles obsolètes : commandes de l'époque `dro_solid_ops` (ancien dossier du projet, renommage), commits ponctuels déjà faits, copies et `ffprobe`/`ffmpeg` pointant vers l'ancien emplacement du projet, règle `Read` avec une faute de frappe dans le chemin. Puis suppression de 8 règles en double, déjà couvertes par une règle plus large (`curl:*`, `rm:*`, `powershell:*`, `ls:*`). 19 règles conservées, JSON vérifié.

## Session du 2026-10-11

### Cercles et arcs réparés en vrais cercles natifs (méthode Re-Cercle v2.0.0)

- **Constat** : la Phase 3 (v2.2.1) ne faisait que souder (`entities.weld`) → `Curve` simple, jamais d'`ArcCurve` native (pas d'inférence du centre). Mêmes défauts que Re-Cercle v1 (tolérance absolue 0.1", centre par centroïde, cercles mixtes ignorés).
- **Décisions utilisateur** : plugin **autonome** (code de Re-Cercle copié dans Solid Batch, aucune dépendance ni librairie commune) ; module conservé sous le nom `CircleRestore` ; minimum **6 segments** pour les cercles et par défaut pour les arcs ; avant SketchUp 2020.1 la Phase 3 reste ignorée (inchangé).
- **solid_batch/circle_restore/detector.rb, rebuilder.rb, volume.rb** — **Création** : copies de `re_cercle/detector.rb`, `rebuilder.rb`, `volume.rb` (Re-Cercle v2.0.0), seul le namespace change (`SolidBatch::CircleRestore::…`, indentation +2), en-tête « Ported from Re-Cercle v2.0.0 ». Identité vérifiée par `diff -w`.
- **solid_batch/circle_restore.rb** — Réécrit : `count_edges` conservé ; `restore_in_solid(solid, min_arc_segments:)` applique la méthode de Re-Cercle (`restore_circles`/`restore_chain`) à toutes les arêtes du résultat : `find_chains`, filtre des arcs < `min_arc_segments`, redétection avant chaque reconstruction, `:planar` / `:volume` / `:weld` ; vérification après chaque reconstruction native (`check_planar`, `check_volume` : une `ArcCurve`, nombre de segments attendu, sinon `raise`) ; retourne `{native:, welded:, unwelded:, reasons:}` ; nouvelle méthode `summary`. Ancien algorithme de soudure seule supprimé (`find_circles_by_geometry`, `find_arcs_by_geometry`, `group_by_circle_geometry`, `closed_chain?`, `open_chain?`, etc.). `DEFAULT_MIN_ARC_SEGMENTS` 8 → 6.
- **solid_batch/main.rb** — `DEFAULT_MIN_ARC_SEGMENTS` 8 → 6 ; Phase 3 : bilan console (natifs, soudés avec raisons) et barre de statut (`Done (…) — …`) ; `rescue` propre à la Phase 3 : en cas d'échec seule la Phase 3 est annulée (résultat booléen conservé) et un message l'explique.
- **docs/FSD_FR.md, docs/FSD_EN.md** — EF-05/FR-05 réécrit (algorithme, sortie, constantes, échec, limitations), EF-04 et persistance (défaut 6), ENF-10 remplacé, ENF-11 ajouté (plugin autonome), structure fichiers/module, flux Phase 3, gestion d'erreurs.
- Syntaxe vérifiée (`ruby -wc`), test hors SketchUp avec API simulée (chargement, résolution des constantes, `summary`, `short_arc?`).
- **Plugins SketchUp 2021 + 2017** — `main.rb`, `circle_restore.rb` et dossier `circle_restore/` copiés. En attente du test utilisateur (redémarrage de SketchUp nécessaire : nouveaux fichiers).
- Pas de bump de version ni de livraison (manuels, README, `.rbz`, commit) avant validation des tests.
- **Test utilisateur** : OK.

### Livraison v2.3.0

- **solid_batch/version.rb** — Version `2.2.1` → `2.3.0`
- **solid_batch.rb** — `ext.version = '2.3.0'`
- **README.md** — Fonctionnalité « restauration des cercles et arcs » réécrite (EN + FR) : cercles/arcs natifs, soudure en secours
- **docs/USER_MANUAL_EN.md, USER_MANUAL_FR.md** — Phase 3 (natif), défaut min arc segments 6 (valeur enregistrée prioritaire), tableau des repères mis à jour, nouvelle section « What Phase 3 produces » / « Ce que produit la Phase 3 » (cas natifs/soudés, limitations), dépannage « Circle and arc restoration failed », message final de la barre de statut
- **docs/FSD_EN.md, FSD_FR.md** — Version 2.3.0, date, ligne d'historique 2.3.0
- **docs/SKETCHUCATION.md** (local, non suivi) — Version 2.3.0, fonctionnalité, notes de version v2.3.0
- **build/solid_batch.rbz** — Reconstruit (inclut `solid_batch/circle_restore/`)
- **Plugins SketchUp 2021 + 2017** — Loader et `version.rb` copiés
- Commit + push

---

## Session du 2026-04-17

### Icône Sketchucation redimensionnée

- **docs/icone-app-54.png** — Création d'une version 54×54 px (4.8 KB) de l'icône, selon la spécification imposée par Sketchucation. L'original `docs/icone-app.png` (2048×2048, 4.78 MB) était trop lourd et n'apparaissait pas sur la page plugin. Original conservé comme master HD.

### Nettoyage git

- **`.gitignore`** — Simplifié pour ne contenir que des patterns génériques (`Thumbs.db`, `*.skb`). Les entrées privées (`.claude/settings.local.json`, `docs/SKETCHUCATION.md`, `references/`) ont été déplacées vers `.git/info/exclude` (local, non publié).
- **`CIRCLE_RESTORE_PATTERN.md`** — Retiré du suivi git (obsolète pour ce projet : le module `solid_batch/circle_restore.rb` utilise un algorithme de détection a posteriori qui ne nécessite pas d'inventaire préalable). Fichier conservé localement via `.git/info/exclude` pour référence.

---

## Session du 2026-04-12

### Nettoyage documentation

- **README.md** — Sections Credits (EN + FR) : mention des opérations booléennes natives de SketchUp Pro
- **LICENSE.md** — Nettoyage des attributions obsolètes
- **JOURNAL.md** — Nettoyage des références obsolètes

### Publication SketchUcation

- **docs/SKETCHUCATION.md** — Création du fichier avec tout le contenu pour la page SketchUcation (métadonnées, short description, overview, features, quick start, documentation, release notes, compatibilité par version)
- **docs/Solid_Batch.png** — Icône du plugin pour SketchUcation (2048x2048)
- **docs/icone-app.png** — Source de l'icône
- **docs/demo.mp4** — Nouvelle vidéo démo (incluant Set Repair Options et restauration arcs)
- **docs/demo_small.mp4** — Version compressée (800px, ~500 KB)
- **docs/demo-2017.skp** — Fichier de test SketchUp 2017
- **README.md** — Lien vidéo YouTube mis à jour
- **Plugin soumis sur SketchUcation** — en attente de validation

### Livraison v2.2.1 — Compatibilité SketchUp Pro 2017+

- **solid_batch/circle_restore.rb** — Ajout guard `entities.respond_to?(:weld)` dans `restore_in_solid` : retourne silencieusement `{circles: 0, arcs: 0, total: 0}` si `Entities#weld` n'est pas disponible (SketchUp < 2020.1)
- **solid_batch/main.rb** — 3 modifications de compatibilité :
  - Remplacement de tous les `result&.valid?` (Ruby 2.3+ safe navigation) par `result && result.valid?` (compatible Ruby 2.2 / SketchUp 2017)
  - Menu item et bouton toolbar "Set Repair Options" masqués si `Sketchup.version.to_f < 20.1` (fonctionnalité inutile sans `weld`)
  - Suppression du `weld_warning` dans la messagebox de `do_set_repair_options` (remplacé par masquage du bouton)
- **solid_batch/version.rb** — Version `2.2.0` → `2.2.1`
- **solid_batch.rb** — `ext.version = '2.2.1'`
- **docs/FSD_EN.md, FSD_FR.md** — Compatibilité mise à jour, note weld 2020.1+, version history
- **docs/USER_MANUAL_EN.md, USER_MANUAL_FR.md** — Note compatibilité par version
- **README.md** — Prérequis mis à jour (2017+, note restauration 2020.1+)
- **build/solid_batch.rbz** — Reconstruit
- **Plugins SketchUp 2017 + 2021** — Fichiers copiés
- **Tests** — Plugin testé dans SketchUp 2017 (booléens OK, Set Repair Options masqué) et SketchUp 2021 (toutes fonctionnalités OK)

---

## Session du 2026-04-11

### Livraison v2.2.0

- **solid_batch/version.rb** — Version `2.1.0` → `2.2.0`
- **solid_batch.rb** — `ext.version = '2.2.0'`
- **docs/FSD_FR.md** — Mise à jour EF-04 (nouveau champ min_arc_segments), EF-05 (Phase 3 traite arcs + cercles), section 6 persistance, section 9 history, structure module
- **docs/FSD_EN.md** — Idem en anglais
- **docs/USER_MANUAL_FR.md** — Mise à jour Set Repair Options (3e champ), section Phase 3 mentionne arcs
- **docs/USER_MANUAL_EN.md** — Idem
- **README.md** — Mise à jour fonctionnalités EN+FR avec arc restoration
- **build/solid_batch.rbz** — Reconstruit
- **Plugins SketchUp 2021** — Fichiers copiés (loader, main, version, circle_restore)
- **Tests utilisateur** — Tous les tests du plan validés (cercles, arcs, mixte, gros objets, undo, faux positifs)

### Restauration automatique des arcs (en plus des cercles) — vers v2.2.0

- **solid_batch/circle_restore.rb** — Extension du module pour gérer aussi les arcs :
  - Nouvelle constante `DEFAULT_MIN_ARC_SEGMENTS = 8`
  - `restore_in_solid` accepte maintenant un kwarg `min_arc_segments:` et retourne un hash `{circles:, arcs:, total:}` au lieu d'un entier
  - Nouveau Stage 1b après le Stage 1a (cercles) : appelle `find_arcs_by_geometry` puis `entities.weld()` chaque arc trouvé
  - Re-collection des entities entre les stages pour éviter les références obsolètes après les welds
  - Nouvelle méthode `find_arcs_by_geometry(edges, min_segments)` — miroir de `find_circles_by_geometry`, mais matche les chaînes ouvertes via `open_chain?`
  - Nouvelle méthode `open_chain?(edges)` — vérifie qu'exactement 2 vertices ont degré 1 (extrémités) et tous les autres ont degré 2 (intermédiaires), refuse les branchements (degré > 2)
  - Commentaire d'en-tête mis à jour pour mentionner les arcs
  - Algorithme entièrement basé sur Re-Cercle + API SketchUp publique, aucune dépendance externe
- **solid_batch/main.rb** — Modifications :
  - Nouvelle constante `DEFAULT_MIN_ARC_SEGMENTS = 8`
  - Nouveaux helpers `min_arc_segments` et `save_min_arc_segments` (persistance via `Sketchup.write_default('SolidBatch', 'min_arc_segments', ...)`)
  - `do_set_repair_options` étendu avec un 3e champ `Min segments for arc detection` dans l'`UI.inputbox` (valeurs < 3 ramenées à `DEFAULT_MIN_ARC_SEGMENTS`)
  - Messagebox récapitulatif mis à jour avec une brève explication du tradeoff bas/haut
  - Phase 3 dans `do_combine_all_pro` passe `min_arc_segments:` à `restore_in_solid` et adapte le log/status bar pour mentionner « circles and arcs »
  - Le hash retourné par `restore_in_solid` est utilisé pour logger `N circle(s), M arc(s) restored`
- **Plugins SketchUp 2021** — `main.rb` et `circle_restore.rb` copiés vers le dossier Plugins
- **Pas de bump version ni de livraison** — tests utilisateur en cours avant publication v2.2.0

### Livraison v2.1.0

- **solid_batch/version.rb** — Version `2.0.0` → `2.1.0`
- **solid_batch.rb** — `ext.version = '2.1.0'`
- **docs/FSD_FR.md** — Ajout EF-04 (circle restoration), EF-05 (Set Repair Options), ENF-08, mise à jour flow + version history
- **docs/FSD_EN.md** — Idem en anglais
- **docs/USER_MANUAL_FR.md** — Ajout commande `Set Repair Options`, section circle restoration, nouvelle icône
- **docs/USER_MANUAL_EN.md** — Idem
- **README.md** — Mise à jour fonctionnalités EN+FR avec circle restoration
- **build/solid_batch.rbz** — Reconstruit
- **Plugins SketchUp 2021** — Fichiers copiés (loader, main, version, circle_restore, icônes)
- **.claude/skills/sketchup-plugin/SKILL.md** — Copie du skill global dans le repo

### Restauration automatique des cercles après opérations booléennes

- **solid_batch/circle_restore.rb** — **Création** — Module `SolidBatch::CircleRestore` adapté du plugin Re-Cercle :
  - `count_edges(solid)` — compte récursif des edges dans un Group/ComponentInstance (entre dans les groupes/composants imbriqués)
  - `restore_in_solid(solid)` — point d'entrée principal, applique l'algorithme en 2 étapes (edges libres via circumcircle + fragments de Curves regroupés) et retourne le nombre de cercles restaurés
  - Utilise `entities.weld()` (SketchUp 2020.1+)
  - Constantes : `TOLERANCE = 0.1`, `MIN_SEGMENTS = 8`
  - Pas de menu/toolbar, pas de start_operation interne, pas de UI.messagebox interne — méthodes utilitaires pures pour usage par le caller
- **solid_batch/main.rb** — Modifications :
  - Ajout `require_relative 'circle_restore'`
  - `do_set_subtract_color` conservé tel quel (capture la couleur depuis la sélection — comportement initial inchangé)
  - **Nouveau** menu item `'Set Repair Options'` + nouveau bouton toolbar (icône `setcolor` réutilisée temporairement)
  - **Nouvelle** méthode `do_set_repair_options` : ouvre `UI.inputbox` avec 2 champs (`Auto-repair circles on large objects` Yes/No, `Large object threshold (edges)` entier), persistance via `Sketchup.write_default` sous `SolidBatch/auto_repair_large` et `SolidBatch/large_threshold`, messagebox récapitulatif
  - Nouveaux helpers : `auto_repair_large`, `save_auto_repair_large`, `large_threshold`, `save_large_threshold`
  - Nouvelles constantes : `DEFAULT_AUTO_REPAIR_LARGE = 'Yes'`, `DEFAULT_LARGE_THRESHOLD = 10000`
  - **Phase 3** ajoutée à `do_combine_all_pro`, après la phase 2 de soustraction :
    - Compte les edges du résultat via `CircleRestore.count_edges`
    - Si `edge_count <= threshold` OU `auto_repair_large == 'Yes'` → exécute `CircleRestore.restore_in_solid` dans une opération transparente chaînée à l'undo unique
    - Sinon → affiche une `UI.messagebox` modale expliquant que la réparation a été ignorée et comment l'activer
    - Status bar : `Solid Batch — Restoring circles...`
    - Logs console : `[Solid Batch]   Phase 3: N circle(s) restored` ou `Skipped`

---

## Session du 2026-04-04 (5)

### Livraison — mise à jour documentation

- **docs/FSD_EN.md** — Ajout NFR-06 (status bar progress), NFR-07 (transparent operations), mise à jour flow diagram et version history
- **docs/FSD_FR.md** — Idem en français (ENF-06, ENF-07)
- **docs/USER_MANUAL_EN.md** — Ajout section "Progress" (status bar pendant les opérations batch)
- **docs/USER_MANUAL_FR.md** — Ajout section "Progression" (idem en français)
- **Copie plugins** — Fichiers copiés vers le dossier plugins SketchUp 2021

---

## Session du 2026-04-04 (4)

### Optimisation performance + barre de statut

- **solid_batch/main.rb** — Optimisation des opérations batch :
  - Chaque étape booléenne a son propre `start_operation`/`commit_operation` (petits deltas = commits rapides)
  - Le paramètre `transparent = true` chaîne toutes les étapes en un seul Ctrl+Z
  - Ajout barre de statut avec progression : `Solid Batch — Subtract 7/13 (54%)`
  - Message final : `Solid Batch — Done (13 operations)`
- **build/solid_batch.rbz** — Reconstruit

---

## Session du 2026-04-04 (3)

### Renommage `dro_solid_ops` → `solid_batch`

- **dro_solid_ops.rb** → **solid_batch.rb** — Renommé fichier, module `DRO_SolidOps` → `SolidBatch`, `PLUGIN_NAME` → `'Solid Batch'`
- **dro_solid_ops/** → **solid_batch/** — Renommé dossier entier
- **solid_batch/main.rb** — Module `SolidBatch`, registre `SolidBatch`, logs `[Solid Batch]`, chemin icônes `solid_batch/icons`
- **solid_batch/version.rb** — Module `SolidBatch`
- **README.md** — Mis à jour : Solid Batch, `solid_batch.rbz`
- **docs/*.md** — Tous les docs EN/FR mis à jour avec les nouveaux noms
- **build/solid_batch.rbz** — Reconstruit avec les fichiers renommés
- **.gitignore** — Retiré `build/` pour l'inclure dans le repo

---

## Session du 2026-04-04 (2)

### Nettoyage — Suppression des fonctions non-Pro

- **dro_solid_ops/main.rb** — Suppression des 4 fonctions non-Pro :
  - Menu items et toolbar buttons : Union, Subtract, Split, Combine All
  - Handlers : `do_union`, `do_subtract`, `SubtractTool` (classe entière), `do_split`, `do_combine_all`
  - Suppression `require_relative 'boolean_ops'`
  - Fonctions conservées : `do_combine_all_pro` (Union/Shell), `do_set_subtract_color`, helpers couleur, `get_solids`
- **dro_solid_ops/boolean_ops.rb** — Fichier supprimé (moteur booléen custom plus utilisé, les fonctions PRO utilisent les méthodes natives SketchUp)
- **dro_solid_ops/icons/** — Suppression icônes : union_16/24, subtract_16/24, split_16/24, combine_16/24. Conservées : combine_pro_union, combine_pro_shell, setcolor
- **dro_solid_ops.rb** — Description mise à jour

---

## Session du 2026-04-04

### v2.0.0 — Optimisation : Bounding Box + Octree spatial

- **dro_solid_ops/boolean_ops.rb** — Ajout classe `FaceOctree` et optimisation de `within?` :
  - Bounding box pre-check : rejet immédiat si le point est hors de la bounding box du container
  - `FaceOctree` : octree spatial qui indexe les faces par leur bounding box, avec traversée par rayon (`query_ray`). Construction récursive (max depth 5, max 8 faces/nœud). Test d'intersection rayon-boîte par slab intersection.
  - Construction lazy : octree créé uniquement pour les containers avec > 50 faces
  - Cache par `definition.entityID`, invalidé si le nombre de faces change
  - `octree_faces_for_ray` : retourne les faces candidates via l'octree ou itération directe (fallback)
  - `clear_octree_cache` appelé en début de `union`, `subtract`, `split` pour invalider le cache
- **dro_solid_ops/version.rb** — Version 2.0.0

### Nouvelles fonctionnalités : Combine All, Combine All PRO, Set Subtract Color

- **dro_solid_ops/main.rb** — Ajout de 4 nouvelles commandes :
  - `do_combine_all` : sélectionner N solides, sépare par couleur (union vs subtract), union d'abord puis subtracts séquentiels via moteur custom BooleanOps.
  - `do_combine_all_pro(:union)` : idem mais utilise les méthodes natives Pro `group.union()` + `group.subtract()`. Détection auto si Pro disponible.
  - `do_combine_all_pro(:outer_shell)` : idem mais utilise `group.outer_shell()` + `group.subtract()` natifs. Opération unique pour Ctrl+Z.
  - `do_set_subtract_color` : capture la couleur du matériau de l'objet sélectionné et la sauvegarde via `Sketchup.write_default` (persistant entre sessions).
  - Helpers : `subtract_color`, `save_subtract_color`, `color_match?`, `is_subtract_solid?`
  - Menu Extensions > Solid Ops : 5 items + séparateur
  - Toolbar : 4 nouveaux boutons avec icônes
- **dro_solid_ops/boolean_ops.rb** — Ajout paramètre `wrap_operation:` (défaut `true`) à `union` et `subtract` pour permettre au caller de gérer l'opération undo lui-même.
- **dro_solid_ops/icons/** — Nouvelles icônes 16+24px : combine, combine_pro_union, combine_pro_shell, setcolor
- **dro_solid_ops/icons/union, subtract, split** — Icônes mises à jour avec symboles +, −, / en noir, alignés bas-gauche

### Corrections Combine All PRO
- Fix subtract natif : `tool.subtract(result)` au lieu de `result.subtract(tool)` — dans l'API native SketchUp, le receveur est l'outil (effacé), l'argument est la base (modifiée et retournée).
- Ajout `model.selection.clear` entre chaque opération native (nécessaire pour le subtract natif).
- Undo unifié : Combine All et Combine All PRO wrappés dans un seul `start_operation`/`commit_operation` → un seul Ctrl+Z annule toute l'opération.

---

## Session du 2026-04-03

- **dro_solid_ops.rb** — Création du loader principal (SketchupExtension, register_extension)
- **dro_solid_ops/version.rb** — Constante VERSION 1.0.0
- **dro_solid_ops/main.rb** — Menu Extensions > Solid Ops (Union, Subtract, Split), toolbar avec 3 commandes, validation de la sélection (solides manifold)
- **dro_solid_ops/boolean_ops.rb** — Première implémentation du moteur booléen (merged group + raytest classification). Nombreuses itérations pour résoudre les problèmes de face splitting et classification.
- **dro_solid_ops/icons/** — Icônes PNG 24x24 pour union, subtract, split
- **~/.claude/commands/sketchup-plugin.md** — Ajout directive de cohérence de nommage

### Réécriture complète du moteur booléen

- **dro_solid_ops/boolean_ops.rb** — Réécriture complète du moteur booléen :
  - `add_intersection_edges` : double intersect_with (2 sens) → temp group → merge_into (instance+explode) → interior_hole_hack
  - `within?` : ray casting manuel (234,1343,345) avec Geom.intersect_line_plane + classify_point
  - `point_at_face` : point fiable sur une face via mesh triangles
  - `find_faces` : classification intérieur/extérieur via point_at_face + within?
  - `find_corresponding_faces` : détection faces coplanaires identiques
  - `erase_faces_with_edges` : suppression faces + edges exclusifs
  - `weld_hack` : naked edges → temp group → explode
  - Union, Subtract (trim), Split (A-B, B-A, A∩B)
- **dro_solid_ops/main.rb** — SubtractTool interactif multi-soustraction :
  - Clic 1 = base, clics suivants = outils soustraits en boucle
  - Escape pour terminer
  - Barre de statut pour guider l'utilisateur
