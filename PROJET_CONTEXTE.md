# PROJET_CONTEXTE — Ulti_Coach — Formation entraîneurs

**Famille** : Proche-petit groupe
**Dernière mise à jour** : 2026-12-19

---

## STATUT — fait foi pour les statuts (lu par Pilotage)

```
STATUT DU PROJET : En pause
MISSION : aucune
REPRISE
  Fait : mission 2b (support générique des coachs) close ; mission 2a, étapes E1 à E6 closes.
  Reste : étape E7 de la mission 2a (passe finale : trous, [?], incohérences) ; mission 1 (formation) en attente.
  Prochaine action : Aucune : projet en pause (décision de Kinder, 2026-12-12) ; à sa reprise : reprendre la mission 2a (étape E7) ou la laisser en attente ?
  Branche : main (dépôt Kinder2149/Ulti_coach)
  Date : 2026-12-16
SERVICES : section 2
IDÉES PARQUÉES :
  - [À faire] Erreurs classiques à capter pendant la formation
  - [À faire] Nettoyage des doublons de la banque d'exercices (environ 55 réels sur 109)
  - [À faire] Plays présents dans la banque mais absents du référentiel
```

---

## 1. IDENTITÉ — OBLIGATOIRE toutes familles

| Champ | Valeur |
|---|---|
| Nom | Ulti_Coach — Formation entraîneurs |
| Famille | Proche-petit groupe |
| Type | Site statique (supports HTML publiés en artifacts) ; peu ou pas de code |
| Objectif (1 phrase) | Former en une séance de 3 h les nouveaux coachs du club d'ultimate à construire et animer seuls une séance, et archiver la saison dans Notion |
| Statut | Voir le bloc STATUT en tête de fichier |
| Publié | Support « Fil Rouge Ultimate » en ligne (artifact, lien en section 4) |
| Utilisateurs | Kinder ; les coachs du club |
| Dernière mise à jour | 2026-12-19 |

### Le besoin

Kinder anime une **formation unique de 3h (un après-midi)** destinée aux
**nouveaux coachs de son club d'ultimate frisbee**.

Public de la formation : des coachs peu expérimentés, pas à l'aise.
Public qu'ils encadrent : des **adultes**, de **niveau très hétérogène**,
en **nombre inconnu à l'avance** (petit club).

Objectif de la formation : qu'en repartant, chaque coach soit capable de
**construire et d'animer seul une séance la semaine suivante**.

Ce n'est pas un cours magistral : c'est un **atelier**. Ils construisent
leur propre séance pendant l'après-midi.

---

## 2. STACK ET SERVICES — OBLIGATOIRE toutes familles

**Stack :** pages HTML autonomes à la racine et dans `docs/` (pas de framework ; à vérifier : `docs/*.html` semblent des copies publiables). Pas de backend, pas de base de données. Aucun code applicatif repéré (vérifié le 2026-12-16 : seulement des .html, .md, .pdf, .docx, .png). Pas de graphe (`graphify-out/` absent) : aucun code à analyser, à confirmer par Kinder si besoin (D7).

**Services** (R84 ; aucun service = « aucun » ; jamais de clé ni de mot de passe)

| Service | À quoi il sert | Outil d'accès | État de connexion |
|---|---|---|---|
| Notion | Base existante des séances et archive de la saison (mission 2a) | à vérifier | à vérifier |
| Google Docs | Document de saison | à vérifier | à vérifier |

### La méthode de Kinder à transmettre

Elle tient en trois principes, plus un outil d'adaptation.

**P1 — Décomposer**
Le cadre transversal de Kinder est **PPA** :
`Prise d'information -> Prise de décision -> Action`.
Ce n'est pas seulement le geste qui est décomposé, c'est **la boucle de décision**.

Ce cadre est déjà décliné sur les deux faces du jeu :
- Attaque — **l'appel** = `cut 1 + changement de direction + cut 2 + zone de réception`
- Défense — `5 sec avant / le compte / 5 sec après`

Cas de référence utilisé en formation : **le cut**.
Chaque phase du cut peut occuper une séance entière ; un même exercice est
réutilisé d'une phase à l'autre en changeant le détail sur lequel on se concentre.

**P2 — Un vocabulaire commun et parlant**
Les mêmes mots, par tous les coachs, tout le temps. Sinon le joueur est perdu.
Le vocabulaire de Kinder est **volontairement imagé**, pour se retenir et se crier
depuis le bord du terrain : « porte placard », « position de crabe »,
« grand goéland », les « chiens » du 1er rideau, le « phare » et ses zones de
lumière / d'ombre, la « patate chaude », la « Bise à Mathilde », les « pistons »,
le « cavalier ».

Modèle du cue moteur réussi (changement de direction) :
> « J'arrive, petit pas, je plante, je tourne et pousse ! »

**P3 — Un critère de réussite observable**
Pas « c'était bien ». Quelque chose que le joueur peut vérifier lui-même,
avec des exemples concrets de validation.
Kinder va jusqu'à **chiffrer** : système de points sur le turnover
(0 turnover = 3 pts, 1 = 2 pts, 2 = 0 pt, 3+ = 2 pts pour l'adverse),
découpage du compte à 10 (1-5 milieu, 5-7 espace ouvert, 6-10 soutien).

**Outil — Les variables + / −**
Chaque exercice est conçu avec une variable qui le complexifie et une qui le
simplifie. Cela règle d'un coup :
- le niveau hétérogène (nourrir ceux qui vont vite, simplifier pour les autres) ;
- le nombre de joueurs inconnu (marge de manœuvre le jour J).

**Réponse trouvée dans les séances papier** (elle n'était dans aucune autre
source) : Kinder **ne sépare pas le groupe**. Il écrit **deux colonnes
d'exigences — Débutant / Expert — sur le même exercice**. Le débutant a 4 choses
à réussir, l'expert en a 5 plus dures, tout le monde tourne ensemble.
Complété par l'**auto-positionnement** : plusieurs ateliers de niveaux différents,
chacun évalue le niveau global et se positionne lui-même.
La séparation n'intervient que sur le **match** pour les vrais débutants
(2v2 / 3v3, petites zones, peu de consignes).

**L'effectif** décide du **format**, pas du contenu :
≈10 présents → circuit d'ateliers · ≈15 → circuit de contraintes.
Trois leviers d'adaptation : nombre de terrains, nombre de plots, rotation.

### La couche au-dessus de la séance — la planification du thème (ancienne « 2 bis »)

C'est là que la réflexion se fait vraiment, et c'est ce qui manque le plus aux
nouveaux coachs.

**Niveau 1 — l'année.** Un thème par mois (parfois deux mois), en spirale :
l'individuel avant le collectif, et chaque thème est revisité plus tard.
Progression réellement jouée l'an passé :

| Mois | Thème |
|---|---|
| Septembre | Le Cut |
| Octobre | Continuité et prise de décision |
| Novembre | Défense — les bases |
| Décembre | Passer devant l'attaque (pied de pivot défensif) |
| Janvier | Défense de zone (switch, couverture du fond) |
| Février | Techniques d'attaque (horizontale, verticale) |
| Mars | Progression défense individuelle |
| Avril | Perfectionnement défense de zone (cup, wall, transition) |
| Mai | Perfectionnement attaque collective (end-zone, tactiques) |
| Juin | Travail d'équipe (matchs à contraintes) |

**Niveau 2 — le thème.** On découpe le thème en phases. Exemple du cut :
placement sur le terrain (stack) -> je regarde -> cut 1 -> changement de
direction -> cut 2 -> zone de réception. Chaque phase peut valoir une séance.

**Niveau 3 — la séance.** On cherche un exercice qui met en lumière le détail
de la semaine. Le même exercice resservira sur une autre phase, avec un autre
point d'attention. De semaine en semaine : détailler, répéter, faire évoluer.

---

## 3. ARCHITECTURE — la base existante

### Notion

Page **SPORT** (privée), 3 bases :

- **🏃 Banque de données - Ultimate Training - BD**
  Base d'exercices, taguée sur 7 axes : Type d'exercice, Éléments Travaillés,
  Niveau, Travail Spécifique, Intensité, Info +, Zone du corps.
  Vues : Avec disc / Sans disc / Étirements / Play.
  Templates de page : Exercice, Échauffement, Étirements.

- **🥏 Historique Training Fribee - BD**
  Les séances réellement faites, datées et taguées par thème.
  Trame observée : Échauffement → Exercice n°1 → Exercice n°2 → Situation.

- **💪 Banque de données - EPS - BD**
  Base parallèle, même logique. Non exploitée à ce jour.

**Grille de fiche exercice** (ex. « La flèche ») — à réutiliser telle quelle :
Description (version simple + variantes) · Schéma · Objectif · Travail spécifique ·
Critère de réussite · Variable (+) · Variable (−) · Format · Matériel · Durée ·
Notes · Feedback

Kinder possède également de nombreuses **séances complètes sur papier**
(même dynamique) et beaucoup d'**astuces de terrain non écrites**.

### Document de saison (Google Docs) (ancienne « 3 bis »)

« Chronologie Global - Ultimate Frisbee Training », travail de la saison passée.
Contient trois choses à séparer :

| Partie | Nature | Usage formation |
|---|---|---|
| Chronologie Septembre -> Juin | Progression pédagogique annuelle | Coeur du support |
| Vocabulaire + base stratégique détaillée | Référentiel technique commun | Coeur du support |
| Plays, compos, rotations, effectifs nominatifs | Playbook compétition N2/N3 | **Écarté** |

**Écarté volontairement** : le document contient les noms complets, postes et
compositions d'équipes des joueurs et joueuses. Sans utilité pour les coachs,
et n'a pas à circuler dans un support de formation.

**Manques identifiés dans ce document :**
- Tableau des objectifs de défense à moitié vide (Orientée, Wall, Cup, Lanceur,
  Milieu = « à détailler »)
- Aucun exercice nommé : le doc dit *quoi* travailler, jamais *avec quoi*.
  Aucun lien avec la banque Notion.
- Aucune erreur classique répertoriée, ni la correction associée
- Rien sur l'hétérogénéité ni sur l'effectif variable : écrit pour une équipe
  compétition à effectif connu — or c'est justement le problème des coachs du club

### 63 pages de séances manuscrites (ancienne « 3 ter »)

Fichier `2025 Training.pdf` (scans, sans couche texte). Séances réelles des
groupes **Gones** et **ENS**, de septembre 2024 à février 2026.

Contenu : ~40 séances complètes, plus des pages de théorie (le cut, la défense
orientée, la clam, le cavalier, les plays). C'est la source la plus riche des
trois : elle contient ce que les deux autres n'avaient pas —
**la trame réelle de séance, la gestion de l'hétérogénéité, l'adaptation à
l'effectif, et le répertoire d'exercices du club.**

Dépouillé intégralement dans [METHODE_KINDER.md](METHODE_KINDER.md),
[LE_CUT.md](LE_CUT.md) et [CATALOGUE_EXERCICES.md](CATALOGUE_EXERCICES.md).

---

## 4. FONCTIONNALITÉS — OBLIGATOIRE toutes familles

**✅ Stables**
- Mission 2b : support « Fil Rouge Ultimate » publié (artifact), clôturée
- Mission 2a, étapes E1 à E6 closes (bases Contenu et Lexique, ossature et contenu des séances, exercices reliés aux phases)

**🚧 En cours**
- Aucune mission active (projet en pause)

**❌ Bugs connus**
- aucun enregistré

**🔒 Hors scope**
- Playbook compétition et toute donnée nominative de joueur (décision figée, section 6)

### La trame de séance à enseigner

**Corrigée après lecture des séances papier.** La vraie trame, identique sur
toutes les feuilles, sur deux saisons et deux groupes :

```
THÈME  |  LEXIQUE (les 3-4 mots de la séance, écrits AVANT)
ÉCHAUFFEMENT : 1. gamme de passe · 2. physique/dynamique · 3. un jeu
EXO 1  (CR / V+ / V-)   |   EXO 2  (CR / V+ / V-)
MATCH À THÈME (contrainte + système de points)
```

Deux corrections par rapport à la première version :
- **pas d'étirements** dans les feuilles de séance ;
- le dernier bloc est un **match à thème**, pas une simple situation ;
- et surtout : **le LEXIQUE est un bloc à part entière, écrit avant la séance.**
  Le vocabulaire est un contenu planifié, pas de l'improvisation de terrain.

### Les deux missions (ancienne « 5 »)

### Mission 1 — La formation (3h, un après-midi)

**Objectif recadré** : donner des **billes réutilisables toute l'année**, pas
présenter l'année ni distribuer des séances toutes faites. Un seul thème est
creusé, à la fin, et il sert de **démonstration** de tout ce qui précède.

**Déroulé rééquilibré** (validé) : la pratique entre dans chaque bloc au lieu
d'être empilée à la fin — **90 min de contenu, 75 min de pratique**, et chaque
bloc se termine par une trace écrite sur la feuille du coach.

**Thème creusé : le cut** (tranché par Kinder).

**Livrables produits :**
- **Support coachs** → https://claude.ai/code/artifact/57b7b211-cf4d-4559-8adc-756dae9f9c3d
  (`fil-rouge-ultimate.html`) — projeté le jour J, emporté par les coachs
- **Conducteur d'animation** → https://claude.ai/code/artifact/a5f90dd2-2599-4a32-9017-43942b0c322c
  (`conducteur-atelier-coachs.html`) — pour Kinder seul : minutage, ce qu'il dit,
  ce qu'ils font, ce qu'il regarde, les pièges.
- **Diaporama projeté** → https://claude.ai/code/artifact/01027921-8d0a-4205-bc1f-104cc43ba683
  (`diaporama-atelier-coachs.html`) — 31 écrans calés sur le conducteur.
  Navigation ← → · espace · clic · F plein écran · swipe.
- **Fiches à photocopier** → https://claude.ai/code/artifact/cfc383de-abe5-41b5-96c7-047aecaf4d47
  (`fiches-a-photocopier.html`) — 2 pages A4 : « Ma séance » et « Mon exercice ».
  Bouton Imprimer / PDF.

**Les 4 objets et leur usage :**

| Objet | Pour qui | Quand |
|---|---|---|
| Diaporama | La salle | Projeté pendant les 3 h |
| Conducteur | Kinder seul | Dans sa main, le jour J |
| Fiches A4 | Les coachs | Photocopiées, remplies pendant les ateliers |
| Support Fil Rouge | Les coachs | Lien envoyé à la fin, gardé toute l'année |

| Temps | Bloc | La bille emportée |
|---|---|---|
| 15 min | **Une année a une forme** — fil rouge, un thème à la fois, la spirale (le principe, pas le calendrier) | « Je ne pars pas de zéro chaque semaine » |
| 30 min | **Une séance a une forme** — la trame, et le **lexique écrit avant** | La trame vierge, applicable dès mardi |
| 35 min | **Un exercice a une forme** — objectif / CR / V+ / V−, et la progression `pas de consigne -> une consigne -> avec défense -> en compétition` | Faire vivre n'importe quel exercice |
| 15 min | Pause | |
| 30 min | **Le terrain** — niveaux mélangés (2 colonnes d'exigences, auto-positionnement), effectif inconnu (terrains / plots / rotation), quoi dire | Ne plus paniquer le jour J |
| 45 min | **Un thème creusé** — atelier : on décortique ensemble, ils construisent leur séance | La preuve + leur séance écrite |
| 10 min | **Où piocher** — le répertoire d'exercices | Savoir où chercher |

Thème à creuser : **à choisir par Kinder** (le cut est le mieux documenté).

**Les erreurs classiques** ne sont pas récitables à froid : Kinder les corrige en
direct, par réflexe. Décision : **les capter pendant la formation** (les cas
apportés par les coachs feront ressortir ses réponses) et les ajouter au support
après coup. On ne bloque pas la production là-dessus.

### Mission 2 — Figer le processus de la saison passée

**2a — L'archive → dans Notion.**
Une base « Saison » où chaque séance devient une page structurée
(Thème / Lexique / Échauffement / Exo 1 / Exo 2 / Match), scan en pièce jointe,
**reliée à la banque d'exercices existante** (ce lien n'existe nulle part
aujourd'hui). Filtrable par thème, par mois, par groupe.
Choix de Notion : outil réel de Kinder, éditable sans Claude Code, la banque
d'exercices y est déjà, le club y a accès. L'archive reste **vivante** — l'an
prochain, les séances s'y ajoutent.

**2b — Le support générique coachs → un Artifact web.** ✅ **PUBLIÉ**
→ https://claude.ai/code/artifact/57b7b211-cf4d-4559-8adc-756dae9f9c3d
Source : `fil-rouge-ultimate.html` (à la racine du projet). Republier ce même
fichier met à jour la page sans changer le lien.
Titre : **Fil Rouge Ultimate**. 9 sections : les 3 niveaux · l'année · le thème ·
la séance · l'exercice · les mots · le terrain · le répertoire · le mémo.
Code couleur repris de l'archive Notion (jaune échauffement, bleu objectif,
violet déroulement, vert V+, rouge V−). Imprimable, lisible sur téléphone.

Page unique, propre, partagée par lien, lisible sur téléphone au bord du terrain.
Contenu : le déroulement générique d'une année — méthode, trame, grille
d'exercice, variables, répertoire.
**Cette même page sert de support projeté le jour de la formation.**
Un seul objet au lieu de trois.
Choix de l'Artifact : **figé**, non modifiable par erreur, lien partageable.

---

## 5. RÈGLES SPÉCIFIQUES AU PROJET — OBLIGATOIRE Proche-petit groupe

- Hygiène git : voir [CLAUDE.md](CLAUDE.md).
- Autres règles propres au projet : à vérifier (les choix validés sont en section 6).

---

## 6. DÉCISIONS FIGÉES — OBLIGATOIRE toutes familles

- **Format** : session unique de 3h, un après-midi. Pas un parcours.
- **Nature** : atelier, pas cours magistral. Ils repartent avec LEUR séance écrite.
- **Peu ou pas de code.** Le projet produit des supports, pas une application.
- La grille de fiche exercice existante (Notion) est **reprise telle quelle**,
  pas réinventée.
- Le cas concret de référence pour la décomposition du geste est **le cut**.
- Le cadre de décomposition enseigné est **PPA**, pas une grille inventée.
- Le playbook compétition et **toute donnée nominative de joueur** sont exclus
  des supports.
- Le **fil rouge est commun à tout le club**. L'ajustement au niveau du groupe
  porte sur *jusqu'où on pousse le détail*, jamais sur le thème.
- La trame de séance enseignée est **celle des feuilles réelles**
  (Thème + Lexique → Échauffement → Exo 1 → Exo 2 → Match à thème).
- La formation donne des **billes générales**, pas un programme d'année ni des
  séances clés en main. Un seul thème est creusé, en démonstration.
- **Archive = Notion (vivante) · Support coachs = Artifact web (figé).**
- Une mission à la fois : **Mission 1 d'abord**, Mission 2 ensuite.
- **2026-12-19 — Famille « Proche-petit groupe »** (décision de Kinder, P1) : les utilisateurs forment un cercle connu et fermé. Remplace « Perso ».

---

## 7. FICHIERS DE DOCUMENTATION — OBLIGATOIRE Proche-petit groupe

| Fichier | Note |
|---|---|
| PROJET_CONTEXTE.md | Fiche du projet |
| CHANGELOG.md | Historique |
| CLAUDE.md | Hygiène git |
| METHODE_KINDER.md | Dépouillement des séances papier |
| LE_CUT.md | Dépouillement des séances papier |
| CATALOGUE_EXERCICES.md | Dépouillement des séances papier |

Dossier d'archive (hors limite, R30) : `docs\archive\`. Pas de BUGS.md (aucun bug enregistré).
Limite de 5 fichiers .md : 6 présents à la racine. À trancher par Kinder : exception à justifier en section 6, ou fichier à ranger dans `docs\` ?

---

## 8. SESSION EN COURS — OBLIGATOIRE toutes familles

**Graphify :** absent (aucun code, D7 : pas de graphe)
**Objectif de la session :** passage en famille Proche-petit groupe (décision de Kinder, 2026-12-19)
**Fichiers concernés :** PROJET_CONTEXTE.md, CHANGELOG.md
**Hors scope cette session :** tout le reste du projet
**Résultat fin de session :** famille changée, sections 5 et 7 ajoutées
**Graphe mis à jour :** Non (aucun code)

---

## 9. BACKLOG — OBLIGATOIRE Proche-petit groupe — OPTIONNEL Perso/Client

> Missions à venir, numérotées dans l'ordre où elles passeront (R29, R88).

1. Mission 2a — Archive de la saison dans Notion — reprise à l'étape E7 « Passe finale (trous, [?], incohérences) » ; critère : dans Notion, la liste des points ouverts (trous, [?], incohérences) est affichée avec une décision de Kinder en face de chacun, et plus aucun « [?] » ne reste dans les pages de séances. Plan : `docs\archive\PLAN_MISSION_2A.md`.
2. Mission 1 — La formation (atelier de 3 h) — détail en section 4.
