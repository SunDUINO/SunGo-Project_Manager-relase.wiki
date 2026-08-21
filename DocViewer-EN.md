# [EN] SunGo Go Doc Viewer – Setup & Usage Guide

SunGo includes a built-in documentation browser powered by `go doc`, with search, navigation history, and automatic import detection from your active file — no need to leave VS Code to look up a standard library or third-party package.  
Access it via the **📖 Go Doc Viewer** entry in the SunGo Tools panel.

<img width="648" height="817" alt="Zrzut ekranu 2026-07-26 193347" src="https://github.com/user-attachments/assets/28291fa1-54f5-4772-ae99-771e58f666b0" />

---

## 📋 Imports from your current file

As soon as you open the panel (or switch to a different `.go` file while it's open), SunGo lists every package your active file imports — click any one of them for its documentation instantly, no typing required.

---

## 🔍 Looking up any package

Type a package path into the search box — anything from the standard library (`fmt`, `net/http`) to a full module path for a third-party dependency — and press **Enter** or click **"🔍 Doc"**.

> 💡 To search *within* an already-open doc page for a specific function or symbol, click **"🔎 Find"** (or `Ctrl+F` while focused on the panel) rather than re-running a full lookup.

---

## 🖱️ Navigating

Use the **back / forward** buttons to move through your lookup history, just like a browser — handy when you followed a chain of related types and want to retrace your steps.

Each documentation entry also gives you:

| Action | What it does |
|--------|---------------|
| **🌐 Open in Browser** | Opens the same package on pkg.go.dev in your system browser |
| **📋 Copy** | Copies a symbol's name to your clipboard |

---

## ⚠️ Common Issues

**"Package not found"** – The package needs to be resolvable by `go doc` from your project's module context — a typo in the path, or a dependency that isn't actually in your `go.mod`, will both produce this.

**Imports list is empty** – Make sure a `.go` file is the active editor tab; the imports list is tied to whichever Go file currently has focus.

**Documentation looks outdated compared to pkg.go.dev** – `go doc` reads from the exact version of the package currently resolved in your `go.mod`/`go.sum`, which may be older than the latest release shown on pkg.go.dev. Use "Open in Browser" to see the very latest published docs.

---