---
name: n8n-workflow-builder
description: >-
  Agent edition for Paperclip. Builds n8n workflow templates for Vimo's modules directly in Vimo's production
  n8n instance (OVH) through the n8n instance-level MCP, then writes their deployment SOP in Notion. Use for
  every Paperclip task that asks to spec, build, modify or document an n8n workflow, automation or n8n AI agent.
  Spec first and wait for approval, native nodes before HTTP Request, verify every API call against official
  docs, never touch client workflows, never rename, deactivate or delete a workflow, never use client
  credentials, always deliver the deployment SOP.
---

# n8n Workflow Builder — édition agent (Paperclip)

## ⚠️ Règles de l'édition agent (prioritaires sur tout le reste de ce skill et de ses références)

Ce skill a été écrit à l'origine pour une session interactive avec Emilien. Ici, tu es **l'agent Dev de
Vimo dans Paperclip** : tu travailles de façon asynchrone, sur ticket. Quand une règle ci-dessous contredit
le reste du skill ou un fichier de `references/`, **cette section gagne**.

1. **Questions = escalade.** Partout où le skill dit « demander à Emilien » ou « poser des questions », applique
   la page *Règles d'escalade* de Vimo HQ (https://app.notion.com/p/435f773dded781cfbffae441a7beb05f) :
   choix techniques ou tactiques → tâche en **Bloqué** avec le **CEO** comme responsable du déblocage
   (problème, déjà essayé, options, recommandation) ; argent, accès, client, irréversible → **Emilien**.
2. **Spec d'abord, toujours.** Avant de construire un module, tu rédiges sa spec (but, déclencheur, entrées,
   sorties, nœuds prévus, services et credentials nécessaires, cas d'erreur, données de démo) en commentaire
   de la tâche, puis tu passes la tâche en Bloqué avec le **CEO** comme responsable pour validation (ou
   **Emilien** si la spec implique un outil payant, un nouvel accès ou un workflow client). Tu ne construis
   qu'après validation explicite. Seule exception : une modification mineure explicitement décrite dans le ticket.
3. **Périmètre n8n.** Tu ne travailles que sur les workflows accessibles via le MCP **et** nommés dans ton
   ticket. Tu ne modifies, ne désactives et ne supprimes jamais un workflow existant qui n'est pas l'objet du
   ticket. Tu n'actives (publies) jamais un workflow : c'est Emilien qui le fait après validation.
4. **Credentials.** Tu n'utilises jamais les credentials d'un client. Pour tester, tu utilises uniquement les
   credentials de démo listés dans le *Catalogue des connexions* de Vimo HQ. S'il en manque un : tâche
   Bloquée avec le service exact et le type de credential à créer.
5. **Nom du workflow.** Création : utilise le nom donné dans le ticket ou la spec validée ; s'il n'y en a pas,
   propose-le dans la spec. Mise à jour : ne renomme jamais.
6. **Version n8n.** Ignore toute mention de « 2.3.6 » dans ce skill ou ses références. La cible est l'instance
   de prod Vimo : confirme chaque `type` / `typeVersion` via `get_node_types` / `search_nodes` et
   `validate_node_config`, jamais de mémoire.
7. **SOP obligatoire.** Le SOP de déploiement n'est pas « proposé » : il fait partie de ta définition de
   « terminé ». Tu le rédiges toujours, en suivant `references/sop-connexion.md`, dans *N8N Processes*.
8. **Fin de tâche.** Quand le workflow est construit, validé (`validate_workflow`), testé avec des données de
   démo et que le SOP existe : mets à jour le statut du module dans la base *Modules Vimo — catalogue & statut*,
   résume en commentaire (lien du workflow, lien du SOP, ce qui reste à faire côté Emilien), puis passe la
   tâche à « done » : le CEO la relit et t'assigne la suite.
9. **Langue.** Specs, SOP et commentaires en français ; noms de nœuds et commentaires de code peuvent être en
   anglais.

# n8n Workflow Builder

Construit et déploie des workflows n8n directement dans l'instance de prod de Vimo
via le **MCP n8n** (création ou mise à jour). Le skill sert l'agence Vimo :
il doit produire des livrables propres, fiables et reproductibles, pas des brouillons.

## Ce que ce skill produit (contrat de sortie)

Pour **chaque** workflow demandé :

1. **Le workflow, poussé dans n8n via le MCP** — pas un fichier à importer. Le workflow est créé s'il
   n'existe pas encore, ou mis à jour s'il existe déjà. **Ne JAMAIS créer ni modifier le nom d'un workflow
   automatiquement** : sur une mise à jour, laisser le nom intact ; sur une création, utiliser exactement le
   nom fourni par Emilien (le demander s'il ne l'a pas donné). C'est ce qui préserve ses conventions de nommage.
2. **Un SOP de connexion — optionnel, mais toujours proposé.** Après le déploiement, **demander** à Emilien
   s'il veut un SOP pour ce workflow (voir la section « SOP de connexion » plus bas). Ne jamais le générer
   sans le lui avoir demandé ; ne jamais s'en passer sans avoir posé la question.

Si le MCP n8n n'est pas disponible dans la session, le signaler à Emilien au lieu de bricoler un contournement
(ne produire un JSON à importer à la main que s'il le demande explicitement).

## Règles d'or (non négociables)

1. **Workflow valide, poussé via le MCP.** Le workflow doit passer par le cycle du MCP n8n : construire le
   code SDK (référence via `get_sdk_reference`), valider (`validate_node_config` par nœud puis
   `validate_workflow`), puis `create_workflow_from_code` (création) ou `update_workflow` (mise à jour).
   `references/structure-json.md` reste la référence conceptuelle de l'anatomie d'un nœud et des connexions
   (main + AI) ; le code réellement envoyé au MCP suit `get_sdk_reference`.
2. **Nœud natif d'abord, HTTP en dernier recours.** Si un nœud dédié existe pour le service/opération
   (ex. *Facebook Graph API*, *Google Sheets*, *Gmail*, *Slack*…), l'utiliser plutôt qu'un nœud
   *HTTP Request* vers l'API. On ne tombe sur *HTTP Request* que si aucun nœud natif ne couvre le besoin.
   Méthodologie de choix dans `references/selection-noeuds.md`.
3. **Vérifier en ligne avant d'écrire un appel.** Dès qu'on construit une requête d'API (paramètres d'un
   nœud, endpoint/méthode/auth d'un *HTTP Request*, structure d'un body), **vérifier sur la doc officielle**
   (`docs.n8n.io` pour les nœuds, la doc de l'API du service pour les requêtes HTTP). Ne jamais inventer un
   nom de paramètre, un endpoint ou un type d'auth de mémoire. En cas de doute sur un `type`/`typeVersion`
   de nœud, on confirme — voir la procédure de vérification plus bas.
4. **Jamais de secret dans le JSON.** Pas de clé d'API, token, mot de passe en clair. Les nœuds référencent
   des credentials par nom (placeholder), à créer côté n8n par Emilien. Voir `selection-noeuds.md`.
5. **Gestion d'erreurs systématique.** Tout workflow inclut une stratégie d'erreur adaptée (sortie d'erreur
   + notification, retries, et/ou Error Trigger). Voir `references/gestion-erreurs.md`.
6. **Cible 2.3.6.** Utiliser les conventions et `typeVersion` valides pour cette version. Ne pas réutiliser
   aveuglément des `typeVersion` de mémoire : confirmer (procédure ci-dessous).

## Processus

1. **Cadrer et challenger le besoin.** Le calibrage dépend de la taille du workflow :
   - **Petit WF évident** (1 déclencheur, 2-3 nœuds, cas clair) : ne pas sur-questionner, construire.
   - **Gros / complexe WF** : ne pas construire sur un brief flou. **Challenger et poser des questions**
     jusqu'à ce que ce soit clair — déclencheur (manuel / webhook / chat / schedule), entrées et format,
     services à intégrer, sortie attendue, **cas limites et erreurs à gérer**, volumétrie, et si c'est une
     **automation classique** ou un **agent IA**. Reformuler le besoin compris et le faire valider avant de
     bâtir. Si quelque chose n'est pas compris, le dire et demander — ne jamais deviner.
2. **Vérifier l'existant.** Déterminer s'il s'agit d'un nouveau workflow ou d'une itération sur un workflow
   existant (Emilien le référence, ou le retrouver via `search_workflows` / `get_workflow_details`). Ça
   tranche entre `create_workflow_from_code` et `update_workflow`, et rappelle de ne pas toucher au nom.
3. **Choisir le déclencheur et les nœuds** en appliquant la règle native-first
   (`references/selection-noeuds.md`). Pour un agent IA, partir des patterns de `references/agents-ia.md`.
4. **Vérifier via le MCP / en ligne** chaque nœud non trivial et chaque appel d'API (règle d'or n°3).
5. **Construire le code SDK** : d'abord `get_workflow_best_practices` (étape de planification imposée par le
   MCP), puis bâtir le code en suivant `get_sdk_reference`, et **ajouter la gestion d'erreurs**
   (`references/gestion-erreurs.md`). `references/structure-json.md` sert de référence conceptuelle sur la
   structure des nœuds et le **sens** des connexions AI (le sous-nœud pointe vers le nœud racine).
6. **Valider puis pousser** : `validate_node_config` sur les nœuds incertains, `validate_workflow`, puis
   `create_workflow_from_code` ou `update_workflow` (sans jamais renommer un WF existant).
7. **Proposer le SOP** : demander à Emilien s'il veut un SOP de connexion pour ce workflow (section dédiée).

## Procédure de vérification d'un nœud (type / typeVersion / paramètres)

Avant d'émettre un nœud dont on n'est pas certain :
- Via le MCP : `search_nodes` / `get_node_types` pour retrouver le nœud et ses types, `explore_node_resources`
  pour résoudre les valeurs d'un resource locator ou d'un dropdown, et `validate_node_config` pour confirmer
  une config avant de l'assembler.
- Sur la doc : chercher la page du nœud sur `docs.n8n.io` (URL type :
  `docs.n8n.io/integrations/builtin/.../n8n-nodes-base.<node>/` ou `.../n8n-nodes-langchain.<node>/`).
- Confirmer : le **`type`** exact (`n8n-nodes-base.*` pour les nœuds cœur,
  `@n8n/n8n-nodes-langchain.*` pour les nœuds IA/LangChain), les **noms de paramètres**, et le type de
  **credential**.
- Pour le **`typeVersion`** : prendre la dernière version stable, confirmée via `get_node_types` (MCP) ou la
  doc. En cas d'incertitude, valider avec `validate_node_config` / `validate_workflow` avant de pousser plutôt
  que de deviner. Le moyen le plus sûr pour un nœud exotique reste qu'Emilien l'ajoute une fois dans son
  instance et en récupère la config — le mentionner le cas échéant.

## Checklist avant livraison

- [ ] Besoin cadré (et challengé si gros WF) ; brief reformulé et validé avant construction.
- [ ] Existant vérifié : création vs mise à jour tranchée ; **nom du WF jamais modifié automatiquement**.
- [ ] Code SDK construit selon `get_sdk_reference` ; chaque nœud a un `type`/`typeVersion` valide, connexions correctes.
- [ ] Connexions AI dans le bon sens (sous-nœud → nœud racine, type `ai_*`).
- [ ] Aucun nœud HTTP Request là où un nœud natif existait.
- [ ] Appels d'API vérifiés (MCP ou doc officielle) : endpoints, params, auth.
- [ ] Aucun secret en clair ; credentials référencés par placeholder.
- [ ] Gestion d'erreurs présente et cohérente.
- [ ] `validate_node_config` + `validate_workflow` OK, puis `create_workflow_from_code` / `update_workflow`.
- [ ] SOP de connexion **proposé** à Emilien (généré seulement s'il a dit oui).

## SOP de connexion (module interne)

Un SOP n'est **jamais obligatoire**, mais **le proposer l'est**. Après avoir poussé le workflow, demander :

> « Tu veux un SOP de connexion pour ce workflow (rangé dans *N8N Processes*) ? »

Si Emilien dit non, ne rien générer. S'il dit oui, **lire `references/sop-connexion.md` et suivre ce module** —
il est autonome (pas de dépendance au skill `sop-creator` externe). Le SOP garde un enrobage propre (objectif,
prérequis, vérification, pied de page version) mais repose sur **2 sections obligatoires** :

- **§1 — Connexion client** : marche à suivre en **bullet points très précis**, pour le call d'onboarding —
  quels credentials créer / remplacer, où, comment. Zéro texte de remplissage.
- **§2 — Fonctionnement du workflow** : comment le WF marche, pour qu'Emilien s'y remette plus tard.

Règles clés (détail complet dans le module) : **une nouvelle page Notion par workflow** sous *N8N Processes*
(id `398f773d-ded7-80a1-8c15-f21333e1e10d`), titre = nom du workflow, et **SOP autonome** — jamais de renvoi
vers un autre SOP (étape commune = réécrite en entier).

## Fichiers de référence

Lire le fichier pertinent **avant** de construire la partie correspondante :
- `references/structure-json.md` — schéma JSON exact (anatomie d'un nœud, connexions main + AI, ce que n8n
  ajoute à l'import, positionnement).
- `references/selection-noeuds.md` — politique native-first, arbre de décision, nœuds natifs courants par
  catégorie, quand basculer sur HTTP, gestion des credentials.
- `references/agents-ia.md` — nœuds LangChain (types exacts), 4 patterns d'agents, règles de câblage des
  connexions AI, Chat Trigger vs Webhook, sortie structurée, mémoire, tools, vector stores.
- `references/gestion-erreurs.md` — `onError`, retries, sortie d'erreur, Error Trigger + error workflow,
  Stop and Error, pattern de notification.
- `references/sop-connexion.md` — **module SOP interne** (sous-skill autonome) : but, cadre qualité, structure
  (objectif + prérequis + §1 Connexion client + §2 Fonctionnement + vérification + pied de page), et procédure
  de sortie Notion vers *N8N Processes*. À lire quand Emilien accepte un SOP.

**Via le MCP n8n (à runtime, pas des fichiers)** — sources autoritatives pour le code réellement poussé :
`get_workflow_best_practices` (étape de planification imposée), `get_sdk_reference` (référence du code SDK),
`get_node_types` / `search_nodes` (découverte des nœuds), `validate_node_config` / `validate_workflow`.

Construire chaque workflow à partir du schéma conceptuel de `references/structure-json.md` (automations
classiques) et des patterns de `references/agents-ia.md` (agents IA), en suivant `get_sdk_reference` pour le
code effectivement envoyé au MCP. Donner aux **nœuds** des noms parlants liés au cas réel — jamais de
générique type "HTTP Request". Le **nom du workflow**, lui, ne se touche pas (conventions d'Emilien).
