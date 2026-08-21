# [EN] SunGo Build Diff & Timeline – Setup & Usage Guide

SunGo includes a built-in build comparison panel: every time you build your project, a snapshot of your binary is recorded, so you can compare any two builds side by side and see exactly what changed.  
Access it via the **📊 Build Diff** entry in the SunGo Tools panel.

<img width="1273" height="719" alt="Zrzut ekranu 2026-07-26 192757" src="https://github.com/user-attachments/assets/4ec3c2f0-5e57-496f-aa89-7b117987bee9" />

---

## 📋 Step 1 – Build your project a few times

Each build you run through SunGo is captured as a snapshot (size, and per-symbol breakdown) and added to a persistent history — nothing to configure, it just accumulates as you work.

> 💡 The comparison only gets useful once you have at least two snapshots. Build once, make some changes, build again, then open the panel.

---

## 🔬 Step 2 – Compare two builds

Pick any two past snapshots and compare them. You'll see:

| Signal | Meaning |
|--------|---------|
| ▲ grew | This part of the binary got bigger between the two builds |
| ▼ shrunk | This part got smaller |
| + added | Present in the newer build only |
| – removed | Present in the older build only, gone in the newer one |

This is the fastest way to answer "why did my binary suddenly get bigger?" after adding a dependency or refactoring — instead of guessing, you see exactly which symbols changed.

---

## 🕐 Timeline

A running history of every build snapshot — size and timestamp — so you can spot a trend (steady growth, a sudden jump) even before doing a specific two-build comparison.

---

## ⚠️ Common Issues

**Only one entry in the history** – You need at least two builds for a comparison to have something to compare against. Keep building as you work.

**A dependency shows as "added" that I didn't add on purpose** – Transitive dependencies count too — a small direct dependency can quietly pull in a much larger one. Check `go mod graph` or the Dependency Graph tool to see the full chain.

**History grows large over a long project lifetime** – Snapshots are capped automatically so the history file doesn't grow without bound; older entries roll off as new ones are added.

---