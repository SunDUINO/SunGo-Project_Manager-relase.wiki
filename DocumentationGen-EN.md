# [EN] SunGo Documentation Generator – Setup & Usage Guide

SunGo includes a built-in documentation generator that builds a `README.md` (and optionally separate `ARCHITECTURE`, `API`, and `CONTRIBUTING` files) directly from your project's actual structure — `go list -json`, `go.mod`, and your Header Generator settings. Fully local, no AI, no external services involved.  
Access it via the **📄 Doc Generator** entry in the SunGo Tools panel.

---

## 📋 Step 1 – Let SunGo scan your project

The panel scans automatically as soon as it opens — module name, Go version, every package with its own godoc comment, and (if enabled) a rendered directory tree. Click **"Rescan"** any time after editing your code to refresh this data before generating.

---

## ⚙️ Step 2 – Choose language and content

Pick **Polish**, **English**, or generate both at once. Then choose:

**Separate files** (each becomes its own document instead of an inline section in the README):
- `ARCHITECTURE.<LANG>.md`
- `API.<LANG>.md`
- `CONTRIBUTING.<LANG>.md`

**Content options:**
- Badges (Go version, license)
- System requirements
- Build & run instructions
- Directory tree
- Package table

> 💡 Project name and short description default to your project's own name and any module-level godoc comment — edit them directly in the panel before generating if you want something different.

---

## ▶️ Step 3 – Generate

Click generate. SunGo writes the files directly into your project (README.md at the root, the optional separate files into a `Docs/` folder) and shows you which files were created.

---

## ⚠️ Common Issues

**Package table is empty** – Make sure your project actually has a `go.mod` and compiles; the package list comes from `go list -json`, which needs a working module to run against.

**Generated README overwrites my existing one** – Review the output before committing if you already have a hand-written `README.md` with content you want to keep; the generator replaces the file rather than merging with it.

**Directory tree looks cluttered** – The tree renders your whole project structure; if it includes folders you'd rather exclude (build artifacts, vendored code), those typically shouldn't be committed to your repo in the first place — consider whether they belong in `.gitignore`.

**Architecture/API content ends up inline in the README instead of a separate file** – That's expected when the corresponding "separate file" checkbox isn't checked — the content still gets included, just inline rather than split out.

---