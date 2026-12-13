# Agents IA : nœuds LangChain dans n8n

Les nœuds IA sont des **cluster nodes** : un **nœud racine** (Agent, Chain, Vector Store…) auquel on
rattache des **sous-nœuds** (modèle de chat, mémoire, tools, parser…) via des connexions **typées `ai_*`**.

## Règle de câblage (la #1 source d'erreur)

Le **sous-nœud est la source** de la connexion et pointe **vers le nœud racine**. Voir `structure-json.md`.
Exemple : `"OpenAI Chat Model" → ai_languageModel → "AI Agent"`. Jamais l'inverse.

Types de connexions : `ai_languageModel`, `ai_memory`, `ai_tool`, `ai_outputParser`, `ai_embedding`,
`ai_vectorStore`, `ai_document`, `ai_textSplitter`, `ai_retriever`.

## Types de nœuds (confirmer `typeVersion` sur docs.n8n.io)

**Racines** :
- `@n8n/n8n-nodes-langchain.agent` — AI Agent (Tools Agent par défaut). Le cas standard.
- `@n8n/n8n-nodes-langchain.chainLlm` — Basic LLM Chain (prompt simple, sans tools).
- `@n8n/n8n-nodes-langchain.chatTrigger` — déclencheur de chat (interface de chat n8n / webhook chat).
- `@n8n/n8n-nodes-langchain.informationExtractor`, `.textClassifier`, `.sentimentAnalysis` — chaînes prêtes.
- `@n8n/n8n-nodes-langchain.vectorStoreInMemory` / `.vectorStorePinecone` / `.vectorStoreQdrant` /
  `.vectorStoreSupabase` — vector stores (racine en insert ou en retrieval).

**Modèles de chat** (sous-nœud `ai_languageModel`) :
- `@n8n/n8n-nodes-langchain.lmChatOpenAi`, `.lmChatAnthropic`, `.lmChatGoogleGemini`,
  `.lmChatGroq`, `.lmChatOllama`, `.lmChatAzureOpenAi`, `.lmChatMistralCloud`.

**Mémoire** (`ai_memory`) :
- `@n8n/n8n-nodes-langchain.memoryBufferWindow` (fenêtre en RAM, défaut),
  `.memoryPostgresChat`, `.memoryRedisChat` (persistante).

**Tools** (`ai_tool`) :
- `@n8n/n8n-nodes-langchain.toolHttpRequest` — appeler une API depuis l'agent.
- `@n8n/n8n-nodes-langchain.toolWorkflow` — appeler un autre workflow n8n comme outil.
- `@n8n/n8n-nodes-langchain.toolCode` — outil en code.
- `@n8n/n8n-nodes-langchain.toolVectorStore` — recherche dans un vector store.
- Beaucoup de nœuds natifs (Gmail, Slack, Google Sheets…) ont une variante "Tool" rattachable à l'agent.
  → règle native-first valable aussi pour les tools : préférer le tool natif au `toolHttpRequest`.

**Parser de sortie** (`ai_outputParser`) :
- `@n8n/n8n-nodes-langchain.outputParserStructured` — pour forcer une sortie JSON structurée.

**Embeddings / découpage / documents** (`ai_embedding`, `ai_textSplitter`, `ai_document`) :
- `.embeddingsOpenAi`, `.embeddingsGoogleGemini`, `.textSplitterRecursiveCharacterTextSplitter`,
  `.documentDefaultDataLoader`.

## 4 patterns d'agents

1. **Chatbot conversationnel** : `chatTrigger` → `agent` ; sous-nœuds : un modèle de chat + une mémoire.
   (Modèle de base d'un assistant client.)
2. **Agent avec outils** : pattern 1 + un ou plusieurs tools (`toolHttpRequest`, `toolWorkflow`, tools natifs)
   pour que l'agent agisse (chercher, écrire dans un Sheet, envoyer un message…).
3. **RAG (questions sur une base de connaissances)** : un vector store (insert via embeddings + document
   loader + text splitter en amont) puis, côté requête, un `toolVectorStore` ou un retriever branché à l'agent.
4. **Agent déclenché par événement** (pas de chat) : `webhook`/`scheduleTrigger`/un trigger natif → `agent`
   (avec prompt construit via un nœud `set`/`code` en amont), sortie routée vers un nœud d'action.

## Déclencheur : Chat Trigger vs Webhook

- **Chat Trigger** : pour une conversation (interface de chat n8n, ou intégration chat). L'entrée arrive sous
  `chatInput`. Idéal avec mémoire pour le multi-tours. La mémoire ne persiste pas entre sessions sauf mémoire
  externe (Postgres/Redis).
- **Webhook / autres triggers** : pour des appels programmatiques ou des événements. Construire le prompt de
  l'agent à partir des données entrantes (paramètre *Prompt → Define below* avec une expression).

## Bonnes pratiques agent

- Définir un **system prompt** clair dans les options de l'agent (rôle, périmètre, ton, langue).
- Pour une sortie exploitable en aval (autres nœuds), brancher un `outputParserStructured` et activer l'option
  de sortie structurée.
- Toujours vérifier sur la doc le nom réel des paramètres de l'agent et du modèle (ils changent avec les
  `typeVersion`) — règle d'or n°3.
- Gestion d'erreurs : les appels LLM peuvent échouer (rate limit, timeout). Voir `gestion-erreurs.md`
  (`retryOnFail`, sortie d'erreur, notification).
