# Formats de sortie — livrer le SOP vers la bonne destination

La destination change selon la demande. Si Emilien ne l'a pas précisée, la **demander** avant de livrer :

> « Tu veux ce SOP où : page Notion, fichier Markdown, document Word, ou directement ici dans le chat ? »

Le contenu (les 8 sections) est identique partout — seul le rendu diffère.

---

## A. Page Notion (via connecteur)

Créer la page avec l'outil Notion `notion-create-pages`.

- **Parent :** demander à Emilien où ranger la page (« sous quelle page / base Notion ? »). S'il ne sait pas ou
  ne précise pas, créer la page en standalone (sans `parent`) et le prévenir qu'il pourra la déplacer, ou lui
  donner l'URL pour qu'il la range.
- **Titre :** le titre du SOP (section 1). Ne pas le répéter dans le contenu.
- **Contenu :** Notion-flavored Markdown. Utiliser des titres `##` pour chaque section, des listes numérotées
  pour les étapes, et la syntaxe case à cocher `- [ ] ...` pour les critères de validation et la check-list
  (Notion les rend en vraies cases cochables).
- Icône suggérée : `📋`.
- Après création, donner l'URL de la page à Emilien.

## B. Fichier Markdown (.md)

- Créer `/mnt/user-data/outputs/SOP-<titre-en-kebab-case>.md`.
- Titre en `#`, sections en `##`, étapes en liste numérotée.
- Cases à cocher en `- [ ] ...` (rendu standard GitHub/Markdown).
- Présenter avec `present_files`.

## C. Document Word (.docx)

- **Lire d'abord** `/mnt/skills/public/docx/SKILL.md` (règle maison : toujours consulter le skill docx avant
  de générer un .docx).
- Suivre ce skill pour produire un document propre : titre en tête, sections en headings Word, étapes en liste
  numérotée, cases à cocher rendues avec le caractère `☐`.
- Sortir dans `/mnt/user-data/outputs/SOP-<titre-en-kebab-case>.docx` et présenter avec `present_files`.

## D. Directement dans le chat

- Rendre le SOP inline en Markdown, structuré et lisible.
- Étapes en liste numérotée ; critères et check-list avec `☐`.
- Pas de fichier créé. Proposer à la fin : « Je peux aussi te le sortir en Notion, Markdown ou Word si tu veux. »

---

## Nommage des fichiers

`SOP-<titre-en-kebab-case>` — ex. `SOP-onboarding-client.md`, `SOP-preparer-appel-vente.docx`.

## Rappel

Quel que soit le format, le **pied de page version + date + centralisation** (voir `structure-sop.md`) doit
figurer dans le livrable.
