# Module SOP de connexion — le sous-skill SOP de n8n-builder

## But de ce module

Produire, pour un workflow n8n donné, un **SOP autonome** qu'Emilien utilise à deux moments : (1) pendant un
**call d'onboarding client**, pour brancher le workflow sur les comptes du client sans hésiter ; (2) **plus
tard**, pour se remettre dans le workflow sans le reconstruire de tête. Le SOP doit passer le **test du
nouveau** : quelqu'un qui n'a jamais touché ce workflow peut suivre la §1 et le connecter sans poser de question.

Ce module est **interne au skill n8n-builder** : il ne dépend pas du skill `sop-creator` externe. Il en reprend
l'esprit (objectif clair, étapes atomiques, cadre qualité) mais impose sa propre structure, taillée pour les
workflows n8n.

## Règles d'or (non négociables)

1. **Les deux sections principales sont obligatoires.** §1 Connexion client et §2 Fonctionnement du workflow
   doivent **toujours** être présentes et remplies. Le reste (objectif, prérequis, vérification) est l'enrobage
   qui rend le SOP propre — utile, mais c'est §1 et §2 qui portent la valeur.
2. **§1 en bullets précis, zéro remplissage.** Chaque bullet = une action concrète et atomique, dans l'ordre.
   Pensée pour être lue à voix haute pendant le call. Pas de paragraphe de contexte, pas de blabla.
3. **Autonome, zéro dépendance.** Ne **jamais** renvoyer à un autre SOP ni à un autre workflow (« comme dans le
   WF de SAV… » est interdit). Si une étape est commune à un autre workflow, la **réécrire en entier** ici.
4. **Ne pas inventer.** Si une info manque (nom exact d'un credential, URL de callback, ID de compte), la
   marquer `⚠️ À CONFIRMER : ...` au lieu de la deviner. Un SOP faux est pire qu'un SOP incomplet.
5. **Jamais de secret.** On écrit *quel* credential créer et *où*, jamais la valeur (clé, token, mot de passe).
6. **Marquer les visuels utiles.** Là où une capture aide (écran de création de credential, page OAuth), insérer
   `📸 [Capture à ajouter : ...]` — Emilien la mettra ensuite.
7. **Versionner.** Pied de page systématique (voir plus bas).

## Structure du SOP n8n

Dans l'ordre. ⭐ = obligatoire.

### 1. Titre
Le **nom du workflow** (mêmes conventions que dans n8n). Ne pas le reformuler.

### 2. Objectif / But
1 à 2 phrases : à quoi sert ce workflow et quel résultat il produit pour le client. C'est le « pourquoi »
qu'on relit vite avant un call.
- Ex. « Génère chaque lundi le rapport de performance des campagnes Meta/Google du client et l'envoie sur son
  Telegram. »

### 3. Prérequis côté client
Ce que le client doit avoir / fournir **avant** de brancher le workflow : comptes, accès, autorisations.
Lister « accès à X » — jamais le secret. « — » si rien.
- Ex. *Compte Meta Business Manager avec accès admin · Compte Google Ads (niveau MCC) · Chat Telegram créé.*

### 4. ⭐ Connexion client
**LE cœur.** Marche à suivre en **bullets précis**, dans l'ordre, pour connecter le workflow aux comptes du
client : **quels credentials créer / remplacer dans n8n, où, et comment.**
- Chaque bullet commence par un verbe : *Créer…, Ouvrir…, Coller…, Sélectionner…, Tester…*.
- Nommer le credential n8n exact et le/les nœud(s) qui l'utilisent.
- Marquer `⚠️ À CONFIRMER` sur toute valeur incertaine ; `📸` là où une capture clarifie.
- Exemple de forme :
  1. Dans n8n → *Credentials* → *New* → type `Facebook Graph API`. Le nommer `Meta – <client>`.
  2. Coller l'App ID et l'App Secret fournis par le client. `⚠️ À CONFIRMER : périmètre des permissions Meta.`
  3. Ouvrir le nœud *Get Insights* du workflow et y sélectionner ce credential.
  4. Lancer une exécution manuelle et vérifier qu'une ligne de données remonte.

### 5. ⭐ Fonctionnement du workflow
**LE second cœur.** Comment le workflow marche, pour qu'Emilien s'y remette plus tard : déclencheur → étapes
clés → sortie, les nœuds importants, et les points d'attention (limites d'API, retries, ce qui casse si un
credential expire). Prose courte ou bullets — clair, pas exhaustif.
- Ex. « Déclenché par un Schedule (lundi 8h). Récupère les insights Meta puis Google Ads, fusionne, formate en
  message, envoie sur Telegram. Point d'attention : si le token Meta expire, le nœud *Get Insights* échoue et
  la branche d'erreur notifie Emilien. »

### 6. Vérification (« connecté »)
Liste **vérifiable** (oui/non) prouvant que la connexion est bonne. Ce qu'on coche à la fin du call.
- ☐ Une exécution manuelle passe sans erreur.
- ☐ La sortie arrive au bon endroit (message reçu / fichier créé / ligne écrite).
- ☐ Chaque credential du client est bien sélectionné dans les nœuds concernés.

### Pied de page
> **Version 1.0** · Créé le `<date du jour>` · À revoir : `<déclencheur, ex. "si l'API Meta change">` ·
> Centralisation : Notion → *N8N Processes*

## Destination : page Notion (obligatoire)

Un SOP = **une nouvelle page Notion par workflow**, rangée sous la page *N8N Processes* :
`https://www.notion.so/N8N-Processes-398f773dded780a18c15f21333e1e10d`
(parent id `398f773d-ded7-80a1-8c15-f21333e1e10d`).

- Créer la sous-page via `notion-create-pages` avec ce `parent`.
- **Titre de la page** = le nom du workflow (section 1).
- **Contenu** en Notion-flavored Markdown : titres `##` par section, listes numérotées pour la §1, cases
  `- [ ] ...` pour la section Vérification (Notion les rend cochables). Icône suggérée : `📋`.
- Après création, donner l'URL de la page à Emilien.

## Check-list qualité avant de livrer

- [ ] §1 Connexion client et §2 Fonctionnement présentes et remplies.
- [ ] §1 en bullets atomiques commençant par un verbe, zéro texte de remplissage.
- [ ] Aucun renvoi vers un autre SOP / workflow (tout est réécrit ici).
- [ ] Aucune valeur inventée : les trous sont en `⚠️ À CONFIRMER`.
- [ ] Aucun secret en clair ; on nomme les credentials, pas leurs valeurs.
- [ ] Section Vérification cochable (oui/non).
- [ ] Pied de page version + date + centralisation présent.
- [ ] Nouvelle page Notion créée sous *N8N Processes*, titre = nom du workflow.
- [ ] **Test du nouveau** : la §1 relue à froid permet de connecter le workflow sans question.
