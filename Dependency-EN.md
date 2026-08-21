# [EN] SunGo Dependency Graph – Setup & Usage Guide

SunGo includes a built-in, interactive dependency graph powered by `go mod graph` and `go list -json`, showing your external module dependencies and internal package structure side by side.  
Access it via the **🕸️ Dependency Graph** entry in the SunGo Tools panel.


<img width="898" height="698" alt="Zrzut ekranu 2026-08-10 141759" src="https://github.com/user-attachments/assets/9dc72d73-286a-42f2-a53d-cda72101fc41" />


---

## 📋 What you're looking at

The panel opens two graphs side by side — no setup required, both load automatically.

### 🌐 External Dependencies (left)

Built from `go mod graph`. Your project's main module starts in **gold**, its direct dependencies in **green**, and anything deeper in **grey**. To keep the initial view readable, only the first two levels are shown — the rest of the graph exists in memory and reveals itself as you explore.

### 📦 Internal Packages (right)

Built from `go list -json ./...`, showing how your **own** packages import each other (external packages are filtered out — this graph is only about your code). 

> 💡 If your entire project is a single flat package (all `.go` files in one folder, no subpackages — common for smaller tools and games), a package-level graph would just be one lonely node. SunGo detects this and automatically switches to a **file-level view** instead, showing which of your `.go` files reference functions/types declared in another file of the same package. The hint text above the graph tells you which mode you're in.

---

## 🖱️ Interacting with the graphs

| Action | External graph | Internal graph |
|--------|-----------------|-----------------|
| Click a node | Expands its own dependencies | Reveals its folder in the Explorer (or opens the file, in file-level mode) |
| Double-click a node | Opens the package on pkg.go.dev | — |
| Drag a node | Repositions it (physics simulation continues around it) | Same |
| Scroll wheel | Zoom in / out | Same |
| Click + drag background | Pan the graph | Same |

The **"↻ Refresh"** button on each side re-runs the underlying `go` command — useful after adding a new dependency or package.

---

## 🔬 Reading the internal file-level view

When SunGo falls back to showing files instead of packages, connections are found through a lightweight heuristic: for every top-level function, type, variable, or constant declared in file A, SunGo checks whether file B's source text mentions that name. If it does, an arrow is drawn from B to A.

> ⚠️ This is a textual heuristic, not a full compiler-grade analysis — it can occasionally produce a false connection (e.g. a name that also appears in a comment) or miss one hidden behind unusual formatting. Treat it as a helpful map of your code, not a guaranteed-exact call graph.

---

## ⚠️ Common Issues

**"No go.mod found"** – SunGo looks for `go.mod` at your workspace root, then in a `src/` subfolder. If your module lives somewhere else entirely, the graph can't be built.

**External graph looks empty or tiny** – Your project may genuinely have few or no external dependencies yet (a pure standard-library project). That's not a bug — check the Internal panel instead.

**Clicking an external node does nothing** – If a package has no further dependencies of its own (a "leaf" in the graph), there's nothing left to expand — that's expected, not an error.

**Internal graph unexpectedly shows a file-level view** – This happens automatically whenever `go list` reports exactly one package for the whole project. If you expected a multi-package view, check that your subfolders actually contain their own `package` declarations (a folder without a distinct `package` name doesn't count as a separate package to Go).

---