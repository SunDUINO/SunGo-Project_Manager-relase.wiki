# [EN] SunGo Snippet Manager – Setup & Usage Guide

SunGo includes a built-in library of ready-made Go code snippets, organized by category, plus the ability to save your own.  
Access it via the **✂️ Snippet Manager** entry in the SunGo Tools panel.

<img width="1289" height="519" alt="Zrzut ekranu 2026-07-26 193211" src="https://github.com/user-attachments/assets/8b3151bd-2b9e-4bf7-bba7-10c28d4d004a" />

---

## 🔍 Finding a snippet

Type into the search box to filter by title, description, or tag across every category at once. Click a snippet's card to expand it and see the full code before deciding to use it.

---

## 🖱️ Using a snippet

Each expanded snippet gives you two options:

| Button | What it does |
|--------|--------------|
| **Insert** | Pastes the snippet directly at your cursor position in the active editor |
| **Copy** | Copies the code to your clipboard, for pasting wherever you like |

---

## ➕ Adding your own snippets

Click **"+ Add Snippet"** to open the editor: give it a title, a short description, some comma-separated tags (used for search), and the code itself. Your own snippets appear alongside the built-in ones and can be deleted at any time — built-in snippets can't be deleted, only your own custom ones.

---

## ⚠️ Common Issues

**Can't find a snippet I know exists** – Try a shorter or more general search term; the search matches title, description, and tags, but not the code body itself.

**Inserted snippet has the wrong indentation** – The snippet is inserted as-is at the cursor position; if your cursor was already indented, you may end up with double indentation on subsequent lines — a quick "Format Document" (`Shift+Alt+F`) usually cleans this up.

**My custom snippet disappeared** – Custom snippets are stored per-installation, not per-project. If you switched VS Code profiles or reinstalled the extension, custom snippets created under a different profile won't carry over automatically.
