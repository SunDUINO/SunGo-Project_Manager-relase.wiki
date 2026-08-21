# [EN] SunGo Project from GitHub Template – Setup & Usage Guide

SunGo includes a built-in project scaffolder: pick a curated template (or point it at any Git repository of your own) and get a fresh, ready-to-code SunGo project — module renamed, imports remapped, no leftover Git history.  
Access it via the **📦 Project from GitHub Template** entry in the SunGo Tools panel.

<img width="1280" height="566" alt="Zrzut ekranu 2026-07-26 193412" src="https://github.com/user-attachments/assets/0f03a077-dea2-4dfd-bca9-3b66950c5423" />

---

## 📋 Step 1 – Pick a source

**Curated templates** — SunGo fetches a live list from the [`SunDUINO/sungo-templates`](https://github.com/SunDUINO/sungo-templates) repository and shows each one as a card with its name, description, and tags. Pick one and you're ready to go.

**Your own repository** — Have a project of your own you use as a starting point instead? Paste any Git URL into the custom field. Works the same way as a curated template — same renaming, same cleanup.

---

## ✏️ Step 2 – Name your project

Enter a project name — letters, numbers, dashes, and underscores only. This becomes both the folder name and your new module's name in `go.mod`.

> ⚠️ If a folder with that name already exists in your workspace root, SunGo won't overwrite it — pick a different name.

---

## ▶️ Step 3 – Create

SunGo shallow-clones the source repository into a temporary folder (so it's fast, and no full history gets dragged along), then:

1. Copies the template's files into a proper SunGo project structure.
2. Renames every `${projectName}` placeholder and remaps Go import paths from the template's original module name to yours — including correctly adjusting paths whether the template used a `src/` subfolder or a flat layout.
3. Runs `go mod init` (or writes a fresh `go.mod` directly) so the new project's module matches its name from the start.
4. Writes a working `launch.json` so you can start debugging immediately.
5. Deletes the temporary clone and opens your new project.

The log at the bottom of the panel streams every step live, so you can see exactly what happened if something doesn't look right afterward.

---

## ⚠️ Common Issues

**"A project with this name already exists"** – Pick a different project name, or remove/rename the existing folder first if it was created by mistake.

**"Template directory not found in repository"** – The curated template's expected subfolder wasn't found in the source repo — this usually means the templates repository itself changed structure; try refreshing the template list.

**Imports still reference the template's original module after creation** – This can happen with unusual import patterns the automatic remapping doesn't recognize (e.g. import aliases, or non-standard folder layouts). Search-and-replace the old module name manually in that case.

**Custom URL doesn't work but the same URL clones fine from the terminal** – Make sure the URL is a plain `https://` clone URL (not an SSH URL, unless you've set up SSH Git credentials system-wide) and that the repository is public, or that your system Git is already authenticated for private access.

---