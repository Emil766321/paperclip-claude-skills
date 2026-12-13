# Structure JSON d'un workflow n8n (vérifiée sur workflow réel exporté)

## Objet racine

Pour un fichier importable (*Import from File*), les clés qui comptent sont `nodes` et `connections`.
Inclure aussi `settings`, `pinData` et `meta` reproduit ce que n8n exporte et évite les surprises.
Les champs `id`, `versionId`, `createdAt`, `updatedAt`, `active`, `triggerCount`, `tags` sont
(re)générés par n8n à l'import — on peut les omettre.

```json
{
  "name": "Nom du workflow",
  "nodes": [ /* ... */ ],
  "connections": { /* ... */ },
  "settings": { "executionOrder": "v1" },
  "pinData": {},
  "meta": {}
}
```

- `settings.executionOrder` doit valoir `"v1"` (ordre d'exécution moderne).
- `settings` peut aussi porter `errorWorkflow`, `timezone`, `saveDataErrorExecution`, etc. (voir gestion-erreurs).

## Anatomie d'un nœud

```json
{
  "parameters": { /* propres au nœud — VÉRIFIER les noms sur docs.n8n.io */ },
  "id": "uuid-v4-unique-dans-le-workflow",
  "name": "Nom lisible du nœud",
  "type": "n8n-nodes-base.set",
  "typeVersion": 3.4,
  "position": [x, y],
  "credentials": {
    "<typeCredential>": { "id": "REMPLACER", "name": "Nom credential dans n8n" }
  }
}
```

Règles :
- **`type`** : `n8n-nodes-base.<node>` pour les nœuds cœur ; `@n8n/n8n-nodes-langchain.<node>` pour les
  nœuds IA/LangChain. Toujours confirmer la casse exacte sur la doc (ex. `httpRequest`, `googleSheets`,
  `facebookGraphApi`, `scheduleTrigger`, `errorTrigger`).
- **`id`** : chaîne unique dans le workflow (UUID v4 recommandé). n8n la régénère à l'import, donc une valeur
  factice cohérente suffit.
- **`name`** : c'est la **clé** utilisée dans `connections`. Doit être unique. Renommer en clair (ex.
  "Récupérer les leads", pas "HTTP Request").
- **`typeVersion`** : nombre (entier ou décimal, ex. `1`, `1.2`, `3.4`). Prendre la dernière version stable
  documentée pour la 2.3.6. En cas de doute, le signaler dans le SETUP.
- **`position`** : `[x, y]` en pixels. Espacer ~220 px horizontalement entre étapes ; placer les sous-nœuds
  AI ~150-220 px **sous** leur nœud racine. Un layout lisible compte pour un livrable d'agence.
- **`credentials`** : présent seulement si le nœud en a besoin. Mettre un `id` placeholder (`"REMPLACER"`) et
  un `name` parlant. **Jamais** de secret ici.

## Connexions

Objet indexé par **nom du nœud source**. Chaque type de sortie (`main`, ou `ai_*`) contient un tableau de
sorties, et chaque sortie un tableau de cibles.

### Connexion classique (`main`)

```json
"connections": {
  "Schedule Trigger": {
    "main": [
      [ { "node": "Récupérer les leads", "type": "main", "index": 0 } ]
    ]
  }
}
```

- Niveau 1 (`main[0]`, `main[1]`…) = index de **sortie** du nœud source (sortie 0 par défaut ; pour un IF :
  0 = true, 1 = false ; pour une sortie d'erreur, voir gestion-erreurs).
- Niveau 2 = liste des cibles branchées sur cette sortie (plusieurs = fan-out).
- `index` dans la cible = index de l'**entrée** du nœud cible (presque toujours `0`).

### Connexion AI (sous-nœuds LangChain) — ATTENTION AU SENS

Le **sous-nœud** (modèle, mémoire, tool…) est la **clé source**, et il pointe vers le **nœud racine**
(Agent, Chain…). Exemple réel vérifié :

```json
"connections": {
  "OpenAI Chat Model": {
    "ai_languageModel": [
      [ { "node": "AI Agent", "type": "ai_languageModel", "index": 0 } ]
    ]
  },
  "Window Buffer Memory": {
    "ai_memory": [
      [ { "node": "AI Agent", "type": "ai_memory", "index": 0 } ]
    ]
  }
}
```

Types de connexions AI : `ai_languageModel`, `ai_memory`, `ai_tool`, `ai_outputParser`, `ai_embedding`,
`ai_vectorStore`, `ai_document`, `ai_textSplitter`, `ai_retriever`, `ai_reranker`. (Voir `agents-ia.md`.)

## Erreur classique à éviter

- Clé de connexion = un nom de nœud **inexistant** ou mal orthographié → connexion silencieusement cassée.
- Inverser le sens d'une connexion AI (racine → sous-nœud) → l'agent ne reçoit pas son modèle.
- Oublier `settings.executionOrder: "v1"` → comportement d'ordonnancement legacy.

## Validation rapide

Après génération, valider le parse et l'intégrité référentielle (chaque cible de connexion existe dans
`nodes`) avant de livrer. Un simple `python3 -m json.tool fichier.json` détecte déjà le JSON invalide.
