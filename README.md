# Claude Skills

Skills Claude (format `SKILL.md` + `references/`) utilisés par l'agence.

## Structure

```
.
├── README.md
└── skills/
    ├── n8n-workflow-builder/
    │   ├── SKILL.md
    │   └── references/   (5 fichiers .md)
    └── sop-creator/
        ├── SKILL.md
        └── references/   (3 fichiers .md)
```

## Skills

| Skill | Rôle |
|---|---|
| [`n8n-workflow-builder`](skills/n8n-workflow-builder/SKILL.md) | Construit et déploie des workflows n8n (automations classiques et agents IA LangChain) via le MCP n8n : nœuds natifs d'abord, vérification en ligne des appels d'API, gestion d'erreurs systématique, SOP de connexion proposé après déploiement. Cible : n8n self-hosted 2.3.6. |
| [`sop-creator`](skills/sop-creator/SKILL.md) | Crée des SOP en 8 sections (titre, objectif, responsables, ressources, limites, étapes, critères de « terminé », check-list), en mode « je décris » ou en mode interview, livrés en Notion, Markdown, Word ou dans le chat. |

### Références

- **n8n-workflow-builder** : `structure-json.md`, `selection-noeuds.md`, `agents-ia.md`, `gestion-erreurs.md`, `sop-connexion.md`
- **sop-creator** : `structure-sop.md`, `mode-interview.md`, `formats-sortie.md`

## Installation

Copier un dossier de `skills/` dans le répertoire de skills de Claude Code (`~/.claude/skills/` pour un usage personnel, ou `.claude/skills/` dans un projet), ou l'importer comme skill dans Claude.ai.
