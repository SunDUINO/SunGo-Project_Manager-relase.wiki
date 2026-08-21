# [EN] SunGo Dependencies – Setup & Usage Guide

SunGo includes a built-in dependencies panel that lists every module your project depends on — direct and indirect — pulled straight from Go's own module system.  
Access it via the **📦 Dependencies** entry in the SunGo Tools panel.

<img width="1285" height="862" alt="Zrzut ekranu 2026-07-26 192835" src="https://github.com/user-attachments/assets/02aa3c7f-d4e3-4616-a6ad-d2e6d106c27b" />

---

## 📋 What you're looking at

The panel reads your project's full module list (`go list -m -json all`) and shows every dependency with its version, split into:

| Type | Meaning |
|------|---------|
| **Direct** | Listed explicitly in your `go.mod`'s `require` block — you import these yourself |
| **Indirect** | Pulled in by one of your direct dependencies, not something you reference directly |

> 💡 For a visual, connected view of *how* these dependencies relate to each other (who requires whom) rather than a flat list, see the **Dependency Graph** tool — the two are complementary.

---

## 🖱️ Using the panel

Click any dependency to open its documentation page on pkg.go.dev — the fastest way to check a package's API, changelog, or license without leaving VS Code.

---

## ⚠️ Common Issues

**A dependency I removed still shows up** – Run `go mod tidy` in your terminal to clean up `go.mod`/`go.sum`, then refresh the panel.

**Version looks unexpected (older than what I specified)** – Go's module resolution picks the *minimum* version that satisfies every dependency's own requirements — check `go mod graph` or the Dependency Graph tool to see which other module is pinning it lower than you expected.

**List is very long** – Normal for projects with several sizable dependencies, since indirect dependencies expand quickly. Use it to audit your dependency footprint occasionally, not necessarily every day.

---