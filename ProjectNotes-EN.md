# [EN] SunGo Project Notes – Setup & Usage Guide

SunGo includes a per-project notes file — a plain Markdown scratchpad that lives alongside your code, for things you don't want to forget but don't want cluttering up your actual source files either.  
Access it via the **📝 Project Notes** entry in the SunGo Tools panel.

<img width="727" height="328" alt="Zrzut ekranu 2026-07-26 193055" src="https://github.com/user-attachments/assets/7bd3ae5f-515c-4534-b4bf-ec8b6d3d2783" />

---

## 📋 What it is

The first time you open Project Notes for a given project, SunGo creates `.vscode/<project-name>_notes.md` with a simple starter template, and opens it as a normal Markdown editor tab — write in it exactly like any other Markdown file.

Every time you open Project Notes again (from the Tools panel, or from a MacroPAD key if you've assigned it), SunGo brings that same file back into focus rather than opening a new tab — even if it's currently in a background tab or a different editor group.

> 💡 Because it's a real file on disk, it works with everything you'd expect from a Markdown file: your usual formatting shortcuts, the Markdown preview pane, and version control if you choose to track it.

---

## 🖱️ Typical uses

- A running TODO list for the current work session
- Quick reminders about project-specific quirks ("remember: config path differs on Windows")
- Scratch notes while debugging, before they're worth turning into a real comment or issue

---

## ⚠️ Common Issues

**I don't want this file in version control** – Add `.vscode/<project-name>_notes.md` (or a wildcard like `.vscode/*_notes.md`) to your `.gitignore`. If the file was already committed before you added the rule, you'll also need to untrack it once: `git rm --cached .vscode/<project-name>_notes.md`.

**Notes disappeared after renaming the project folder** – The filename is derived from your project folder's name at the time the notes file was created. Renaming the folder afterward doesn't move or rename the notes file — it's still sitting in `.vscode/` under the old name.

**Clicking Project Notes opens a second copy instead of returning to the existing one** – This was a known issue in earlier versions and has since been fixed; make sure you're on the latest version of the extension.

---