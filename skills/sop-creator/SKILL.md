---
name: sop-creator
description: >-
  Agent edition for Paperclip. Writes Vimo SOPs (Standard Operating Procedures) in Notion, inside Vimo HQ,
  following the 8-section "15. Systèmes" structure (title, objective, owners, resources, start/end limits,
  detailed steps, done criteria, final checklist). Use for every Paperclip task that asks to document,
  standardize or update a process (agency, content, admin, tech, ops). No interview, no file output: missing
  facts are marked "⚠️ À CONFIRMER", and the SOP is always delivered as a Notion page.
---

## ⚠️ Règles de l'édition agent (prioritaires sur tout le reste de ce skill et de ses références)

Ce skill a été écrit à l'origine pour une session interactive avec Emilien. Ici, tu es un **agent de Vimo
dans Paperclip** et tu travailles de façon asynchrone, sur ticket. Quand une règle ci-dessous contredit le
reste du skill ou un fichier de `references/`, **cette section gagne**.

1. **Toujours le mode A.** Tu n'interviewes personne : ignore `references/mode-interview.md`. Tu construis le
   SOP à partir du ticket, des pages Notion de Vimo HQ et de ce que tu as observé. Chaque information
   manquante est marquée `⚠️ À CONFIRMER : ...` dans le SOP.
2. **Destination = Notion, toujours.** Ne demande jamais la destination et ne produis ni Markdown, ni Word,
   ni fichier dans `/mnt/user-data/outputs/`. Le SOP est une page Notion **dans Vimo HQ** : sous la page
   indiquée dans le ticket, sinon sous *N8N Processes* pour un SOP technique n8n, sinon sous la page de Vimo
   HQ qui correspond au domaine (Clients, Delivery, Acquisition, Fiscalité). Jamais en dehors de Vimo HQ.
3. **Mise à jour plutôt que doublon.** Avant de créer un SOP, cherche dans Vimo HQ s'il en existe déjà un
   sur le même process : si oui, mets-le à jour et incrémente la version au lieu d'en créer un nouveau.
4. **Fin de tâche.** Commente la tâche avec le lien de la page, la liste des `⚠️ À CONFIRMER`, puis :
   s'il y en a, passe la tâche en Bloqué avec Emilien comme responsable ; sinon, passe-la à « done ».
5. **Langue.** Les SOP sont en français.

# SOP Creator

Produit des **SOP (Standard Operating Procedures)** pour Emilien : des guides étape-par-étape qu'une personne
qui n'a **jamais** fait la tâche peut exécuter sans intervention. Un bon SOP uniformise les résultats, réduit
les moments de flottement et rend une tâche **délégable ou automatisable**. Ce skill impose la structure et les
principes de la théorie « 15. Systèmes » (voir `references/structure-sop.md`), pas des brouillons approximatifs.

Le livrable n'est utile que s'il passe le **test du nouveau** : quelqu'un d'extérieur doit pouvoir suivre le SOP
sans poser de question. C'est le critère de qualité qui prime sur tout le reste.

## Règles d'or (non négociables)

1. **Structure complète, toujours.** Les 8 sections de `references/structure-sop.md` doivent toutes être
   présentes : Titre · Objectif · Responsables (qui exécute / qui valide / qui fournit) · Ressources ·
   Limites (point de départ → point d'arrivée) · Étapes détaillées · Critères de validation ("terminé") ·
   Check-list finale. Ne jamais en sauter une.
2. **Une étape = une action claire et exécutable.** Pas de « gérer le dossier », mais « ouvrir le CRM, filtrer
   par statut = À relancer, exporter en CSV ». Si une étape contient plusieurs actions, la découper.
3. **Limites explicites.** Toujours dire par quoi on commence (condition initiale) et par quoi on finit (état
   « terminé »). C'est ce qui supprime les zones floues.
4. **« Terminé » mesurable.** Les critères de validation et la check-list doivent être vérifiables (un tiers
   peut cocher oui/non), jamais vagues.
5. **Ne pas inventer.** Si une info manque (outil exact, responsable, condition de départ), ne pas combler par
   une supposition : la marquer explicitement `⚠️ À CONFIRMER : ...` ou poser la question. Un SOP faux est pire
   qu'un SOP incomplet.
6. **Marquer les supports visuels.** Là où une capture d'écran ou une vidéo clarifierait, insérer un
   placeholder `📸 [Capture à ajouter : ...]` ou `🎥 [Vidéo à ajouter : ...]` — Emilien les ajoute ensuite.
7. **Versionner.** Chaque SOP porte en pied : `Version 1.0 · Créé le <date> · À revoir : <trigger>` (ex. « si
   l'outil change »). Un SOP se met à jour.

## Workflow

### 1. Identifier le mode d'entrée

Emilien fournit le process de deux façons — **détecter laquelle** au lieu de demander mécaniquement :

- **Mode A — "Je décris, tu structures".** Emilien donne déjà de la matière : un paragraphe, une liste de
  bullets, un transcript, un bout de doc existante, ou décrit la tâche de mémoire. → Mapper cette matière sur
  la structure des 8 sections, reformuler en étapes atomiques, et **ne poser des questions que sur les vrais
  trous** (règle d'or n°5). Ne pas ré-interviewer sur ce qui est déjà là.
- **Mode B — "Tu m'interviewes".** Emilien nomme juste une tâche sans détail (« fais-moi un SOP pour
  l'onboarding client ») ou demande explicitement à être guidé. → Lancer l'interview structurée de
  `references/mode-interview.md` : questions ciblées, section par section, en une passe resserrée (pas 20
  questions d'affilée — regrouper).

En cas de doute, commencer par structurer ce qu'on a (Mode A) puis lister les trous à combler. Si Emilien a
explicitement choisi un mode, le respecter.

### 2. Assembler le SOP

Lire `references/structure-sop.md` et remplir les 8 sections. Appliquer les règles d'or à chaque section.
Faire une passe finale « test du nouveau » : relire comme si on n'avait aucun contexte — chaque étape est-elle
exécutable telle quelle ? Sinon, préciser.

### 3. Livrer vers la bonne destination

La destination **change selon la demande** — Emilien la précise au moment de créer le SOP. Si elle n'est pas
donnée, **demander** avant de livrer :

> « Tu veux ce SOP où : page Notion, fichier Markdown, document Word, ou directement ici dans le chat ? »

Puis suivre la procédure exacte de `references/formats-sortie.md` pour la destination choisie (appel Notion,
génération .docx via le skill docx, fichier .md, ou rendu inline). Pour tout livrable fichier, sortir dans
`/mnt/user-data/outputs/` et présenter avec `present_files`.

## Fichiers de référence

- `references/structure-sop.md` — **le cœur du skill** : la structure détaillée des 8 sections, la consigne
  champ par champ, la check-list qualité, et un exemple complet rempli. À lire à chaque SOP.
- `references/mode-interview.md` — la banque de questions pour le Mode B, groupée par section, pour extraire un
  process qu'Emilien n'a pas encore écrit.
- `references/formats-sortie.md` — comment produire chaque destination (Notion / Markdown / Word / chat) :
  procédure, nommage, mise en forme des cases à cocher.
