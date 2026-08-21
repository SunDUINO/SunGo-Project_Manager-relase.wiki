# [EN] SunGo Code Metrics – Setup & Usage Guide

SunGo includes a built-in code metrics panel that scans your project's `.go` files and flags functions and files that are getting hard to maintain — no external linter required, everything runs locally.  
Access it via the **📊 Code Metrics** entry in the SunGo Tools panel.

<img width="1280" height="830" alt="Zrzut ekranu 2026-07-26 193010" src="https://github.com/user-attachments/assets/ec0f0504-2236-492c-a091-22ee5146abc7" />

---

## 📋 What it measures

For every function: lines of code, number of parameters, nesting depth, and whether it has a godoc comment (checked only for exported — capitalized — functions, since unexported ones don't need one). For every file: total lines and function count.

---

## ⚠️ Refactoring Hints

Any function or file that crosses a threshold gets a hint, color-coded by severity:

| Icon | Severity | Meaning |
|------|----------|---------|
| 🔴 | Error | Well over the limit — worth prioritizing |
| 🟡 | Warning | Over the limit |
| 🔵 | Info | Missing godoc on an exported function |

Click any hint to jump straight to that line in the editor. When a function is flagged for length, SunGo also suggests other sizeable functions in the same file that might be worth extracting into.

### Adjusting the thresholds

The default limits (50 lines per function, 300 per file, 5 parameters, nesting depth 3) can be tuned in your VS Code settings:

```json
"sungo.metrics.maxFuncLines": 50,
"sungo.metrics.maxFileLines": 300,
"sungo.metrics.maxParams": 5,
"sungo.metrics.maxNesting": 3
```

---

## 🔬 Reading the tables

**Functions** — every function in your project, sorted largest-first, with a visual bar for LOC alongside parameter count, nesting depth, and godoc status. **Files** — the same idea at file level. Click any row to jump to that code.

---

## ⚠️ Common Issues

**"No functions found in src/"** – SunGo scans your workspace for `.go` files, skipping `vendor/`, `bin/`, `.git/`, and test files (`_test.go`). If your source lives somewhere unusual, it may not be picked up.

**A function I know is long isn't flagged** – Check your threshold settings above; if you've raised `maxFuncLines`, shorter "long" functions won't trigger a hint anymore.

**Godoc hint fires for a function I don't intend to export** – Go treats any capitalized function name as exported/public, regardless of intent. If it's meant to stay internal, lowercase the name; otherwise, add the godoc comment.

---