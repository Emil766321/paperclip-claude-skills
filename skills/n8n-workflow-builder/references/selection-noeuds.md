# Sélection des nœuds : nœud natif d'abord, HTTP en dernier recours

## Principe

n8n fournit 400+ nœuds dédiés. Un nœud natif gère l'auth, la pagination, les types de ressources et les
erreurs mieux qu'un *HTTP Request* monté à la main. **On ne crée un nœud HTTP Request que si aucun nœud
natif ne couvre l'opération demandée.**

> Exemple de la consigne d'Emilien : pour publier sur une page Facebook, utiliser le nœud
> **Facebook Graph API** (`n8n-nodes-base.facebookGraphApi`) plutôt qu'un *HTTP Request* vers
> `graph.facebook.com`. Idem Google Sheets, Gmail, Slack, Telegram, Airtable, Notion, etc.

## Arbre de décision

1. Le service a-t-il un **nœud dédié** dans n8n ? → chercher sur `docs.n8n.io` (ou taper le nom du service
   dans le panneau "+" mental). Si oui → l'utiliser.
2. Le nœud dédié couvre-t-il **l'opération précise** (la "resource"/"operation") ? La plupart des nœuds
   exposent plusieurs ressources (ex. Gmail : Message/Draft/Label…). Si l'opération existe → l'utiliser.
3. L'opération manque-t-elle alors que le service a un nœud ? Beaucoup de nœuds (Google, Facebook Graph,
   Microsoft…) offrent un mode générique/"custom" qui appelle l'API tout en gérant l'auth → préférer ça à un
   HTTP Request brut.
4. Aucun nœud, ou nœud sans le mode requis → **HTTP Request** (`n8n-nodes-base.httpRequest`), avec auth via
   credential dédié si possible (voir plus bas).

## Nœuds natifs courants (vérifier le `type` exact sur la doc avant usage)

Cette liste est un point de départ, pas une référence figée — **toujours confirmer** sur `docs.n8n.io`.

**Déclencheurs** : `manualTrigger`, `scheduleTrigger`, `webhook`, `n8n-nodes-base.errorTrigger`,
`formTrigger`, `emailReadImap`, `executeWorkflowTrigger` ; côté IA : `@n8n/n8n-nodes-langchain.chatTrigger`.

**Logique & données** : `set` (Edit Fields), `if`, `switch`, `merge`, `filter`, `splitInBatches` (Loop),
`code` (JS/Python), `itemLists`/`aggregate`, `dateTime`, `noOp`, `stopAndError`, `wait`, `respondToWebhook`.

**Google** : `googleSheets`, `gmail`, `googleDrive`, `googleCalendar`, `googleDocs`.
**Messagerie** : `slack`, `telegram`, `discord`, `whatsApp`.
**Social / Ads** : `facebookGraphApi`, `linkedIn`, `x` (Twitter).
**Productivité / CRM / DB** : `airtable`, `notion`, `hubspot`, `postgres`, `mySql`, `redis`, `supabase`.
**Génériques utiles** : `httpRequest`, `executeWorkflow`, `readWriteFile`, `convertToFile`, `extractFromFile`,
`html`, `xml`, `crypto`, `compression`.

Si un nœud n'est pas certain (nom, existence, opération) → **vérifier en ligne** avant de l'écrire.

## Quand on tombe sur HTTP Request

Avant d'écrire le nœud, **vérifier la doc de l'API du service** : endpoint exact, méthode, en-têtes
requis, format du body (JSON/form/query), pagination, et schéma d'authentification.

Bonnes pratiques sur le nœud `httpRequest` :
- Renseigner `method`, `url`, et selon le cas `sendQuery`/`queryParameters`, `sendHeaders`/`headerParameters`,
  `sendBody`/`bodyParameters` (ou `jsonBody`).
- Pour l'auth, **préférer un credential prédéfini** plutôt que de coller un token dans un header :
  `genericCredentialType` + `httpHeaderAuth` / `httpQueryAuth` / `httpBasicAuth` / `oAuth2Api`. Le credential
  est créé côté n8n par Emilien ; le JSON ne contient que la **référence**.
- Activer `options.pagination` si l'API pagine.
- Vérifier les noms de paramètres réels du nœud HTTP sur la doc (ils évoluent entre versions).

## Credentials : règles

- **Jamais** de secret en clair dans le JSON (clé d'API, token, mot de passe, refresh token).
- Référencer un credential par `{ "id": "REMPLACER", "name": "<nom parlant>" }`.
- Lister dans le `-SETUP.md` : pour chaque nœud nécessitant un credential, le **type de credential** exact
  (ex. `facebookGraphApi`, `googleSheetsOAuth2Api`, `httpHeaderAuth`) et les valeurs qu'Emilien doit y mettre.
- Ne jamais créer de compte ni saisir de secret à la place d'Emilien — c'est lui qui crée les credentials
  dans n8n (Settings → Credentials) puis les sélectionne dans les nœuds après import.
