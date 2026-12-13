# Gestion des erreurs

Tout workflow livré doit avoir une stratégie d'erreur adaptée à son enjeu. Trois leviers, combinables.

## 1. Au niveau du nœud : `onError` + retries

Propriétés posées directement sur le nœud (à confirmer sur la doc pour la 2.3.6) :

```json
{
  "type": "n8n-nodes-base.httpRequest",
  "onError": "continueErrorOutput",
  "retryOnFail": true,
  "maxTries": 3,
  "waitBetweenTries": 2000,
  "parameters": { /* ... */ }
}
```

- `onError` :
  - `"stopWorkflow"` — comportement par défaut : l'erreur arrête le workflow.
  - `"continueRegularOutput"` — continue sur la sortie normale malgré l'erreur (ancien `continueOnFail: true`).
  - `"continueErrorOutput"` — ajoute une **2e sortie (erreur)** au nœud ; on y branche un traitement d'échec.
- `retryOnFail` / `maxTries` / `waitBetweenTries` — réessais automatiques avant de déclarer l'échec.
  Pertinent pour les appels réseau (API, LLM) sujets aux erreurs transitoires.

### Câbler la sortie d'erreur

Quand `onError = "continueErrorOutput"`, le nœud a deux sorties : index `0` (succès) et index `1` (erreur).
Dans `connections`, la sortie d'erreur est le **2e tableau** sous `main` :

```json
"connections": {
  "Appel API": {
    "main": [
      [ { "node": "Suite normale", "type": "main", "index": 0 } ],
      [ { "node": "Notifier l'échec", "type": "main", "index": 0 } ]
    ]
  }
}
```

## 2. Workflow d'erreur global : Error Trigger

Pour capter **tous** les échecs d'un workflow sans câbler chaque nœud, créer un **workflow d'erreur** séparé
qui démarre par un `n8n-nodes-base.errorTrigger`, puis notifie (Slack/Telegram/Gmail) avec le contexte de
l'erreur (`$json` du trigger contient workflow, nœud, message, stack).

Côté workflow principal, le lier via les settings :

```json
"settings": { "executionOrder": "v1", "errorWorkflow": "REMPLACER_PAR_ID_DU_WORKFLOW_ERREUR" }
```

Indiquer dans le `-SETUP.md` qu'Emilien doit remplacer l'ID par celui du workflow d'erreur dans son instance.

## 3. Échec volontaire : Stop and Error

`n8n-nodes-base.stopAndError` pour interrompre explicitement avec un message clair quand une condition
métier n'est pas remplie (ex. donnée obligatoire manquante détectée par un `if`). Utile pour des erreurs
"propres" plutôt que de laisser un nœud planter plus loin.

## Quelle stratégie selon le cas

- **Appel d'API / LLM isolé important** → `retryOnFail` (3 essais) + `onError: continueErrorOutput` routé
  vers une notification.
- **Workflow critique en production** → en plus, un **error workflow** global (Error Trigger → notification).
- **Validation métier** → `if` + `stopAndError` avec message explicite.
- **Étape non bloquante** (nice-to-have) → `onError: continueRegularOutput` pour ne pas casser le flux.

## À documenter dans le -SETUP.md

- Quels nœuds ont des retries et combien.
- Où part la notification d'erreur et quel credential elle requiert.
- Si un `errorWorkflow` est référencé : rappeler de créer le workflow d'erreur et d'y mettre le bon ID.
