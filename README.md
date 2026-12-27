<h1 align="center">Document Editor</h1>
<h3 align="center">Real-time collaborative text editor with ProseMirror and Django Channels</h3>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white" alt="Redux Toolkit" />
  <img src="https://img.shields.io/badge/Material_UI-007FFF?style=for-the-badge&logo=mui&logoColor=white" alt="Material UI" />
  <img src="https://img.shields.io/badge/ProseMirror-181717?style=for-the-badge" alt="ProseMirror" />
  <img src="https://img.shields.io/badge/Rsbuild-F97316?style=for-the-badge" alt="Rsbuild" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
</p>

A prototype of a collaborative document editor for the web. Several users edit the same document and see each other's changes and cursors in real time.

## What works

- Real-time collaborative editing and cursors over WebSocket, with a version check that rejects stale steps
- Debounced saving of the document content
- Export to Markdown, done in the browser

## Not implemented yet

- PDF and DOCX export: the buttons exist, but the back end has no export routes (TXT export does not exist)
- Version history with rollback (the version number only guards concurrent edits)
- Comments and annotations
- Creating, listing and deleting documents. A demo document is seeded at startup

## How it works

![Sequence: one browser submits steps, the Django Channels consumer checks the version, stores them and broadcasts to the other browser](.github/assets/collab-sync.svg)

## Stack

- **Front end:** React, ProseMirror, Redux Toolkit, built with Rsbuild
- **Back end:** Django and Django Channels on Daphne. In-memory channel layer in development, Redis in production
- **Database:** SQLite in development. The production settings point to PostgreSQL, but its driver is not in `requirements.txt`

Per-document locks are held in process memory, so running several server workers is not safe yet.

## Run

`scripts/dev.sh` (or `scripts/dev.ps1`) migrates, seeds the demo document, starts Daphne on `:8000` and two clients on `:3000` and `:3001`. The demo document is reset on every start.

Tests: `pytest` in `server/`, after `pip install -r requirements-dev.txt`.
