# Minimalist Obsidian Vault

A portable starter vault built around a flat structure, minimal metadata, and plain Markdown.

For more details, please read this post: [A Minimalist Obsidian Vault: Flat Structure, Simple Workflow](https://szhoss.blog/posts/a-minimalist-obsidian-vault-flat-structure-simple-workflow/).

## Structure

```text
Daily/       Dated journals and records
Notes/       Ideas, memos, projects, reading notes, and writing
Attachments/ Images, PDFs, and other files
Templates/   Six reusable note templates
Bases/       Optional views for Daily and Notes
.obsidian/   Minimal settings for Templates and Daily Notes
```

## Start here

1. Open this folder as a vault in Obsidian.
2. Use **Settings → Core plugins** to enable **Templates**, **Daily notes**, and **Bases** if they are not already enabled.
3. In **Settings → Templates**, set the template folder to `Templates`.
4. In **Settings → Daily notes**, set the new file location to `Daily` and the date format to `YYYY-MM-DD`. The template is set to `Templates/Daily`.
5. Create notes in `Notes` and choose a template when it helps. Keep a note in one of the two main folders; use links, properties, or search instead of making more folders by default.

The included `.obsidian` settings prefill the Templates folder and Daily Notes location. Obsidian may prompt you to update its settings when you open the vault.

## Note types

Each template sets one `type` property: `daily`, `idea`, `memo`, `project`, `book-notes`, or `journal`. A `created date` is included on non-daily templates. These are starting points, not required forms; remove fields or sections that do not help.

The Bases in `Bases` are some views of different types of notes. Open either file in Obsidian to browse its view.

## Portability and backup

Notes and templates are Markdown files. Attachments are stored in `Attachments`. To use Git for version history, initialize a repository in this folder and commit the files you want backed up. Back up the vault independently; Git is not a substitute for an off-device backup.
