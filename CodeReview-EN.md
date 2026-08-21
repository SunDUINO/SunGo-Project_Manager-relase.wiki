# [EN] SunGo Code Review – Setup & Usage Guide

SunGo includes a built-in static analysis panel that runs `go vet`, `staticcheck`, and `golangci-lint` against your project and shows the combined findings in one place.  
Access it via the **🔍 Code Review** entry in the SunGo Tools panel.

<img width="646" height="412" alt="Zrzut ekranu 2026-07-26 192715" src="https://github.com/user-attachments/assets/e9db633d-c6b0-48c9-bb0b-e1e503f07733" />

---

## 📋 Step 1 – Install the analysis tools (optional but recommended)

`go vet` ships with Go itself, so it always works. `staticcheck` and `golangci-lint` are separate tools SunGo can use if they're installed:

```bash
go install honnef.co/go/tools/cmd/staticcheck@latest
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

SunGo detects which tools are available on your PATH and only offers the ones it can actually run — you don't need all three, but the more you have, the more thorough the review.

---

## ▶️ Step 2 – Select tools and run

Pick which of the available tools you want to run for this pass, then start the analysis. SunGo streams each tool's output as it runs, so you can see progress rather than waiting for a single combined result at the end.

---

## 🔬 Step 3 – Reading the results

Findings are grouped by tool and by file, each with the offending line and the tool's own message — click through to jump straight to the flagged code.

> 💡 `go vet` catches genuine correctness bugs (suspicious `Printf` formats, unreachable code, mistaken struct copies). `staticcheck` and `golangci-lint` add style, performance, and best-practice checks on top — treat vet's findings as higher priority.

---

## ⚠️ Common Issues

**A tool is missing from the list** – It's not installed, or not on your PATH. Install it with the commands above and restart VS Code so the extension picks up the updated PATH.

**"staticcheck"/"golangci-lint" behaves differently than expected** – Both respect their own config files (`staticcheck.conf`, `.golangci.yml`) if present in your project root — check there first if a check you expected to fire didn't, or vice versa.

**Review takes a long time on a large project** – `golangci-lint` in particular can be slow on first run while it builds its analysis cache; subsequent runs are typically much faster.

---