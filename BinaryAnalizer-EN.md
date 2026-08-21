# [EN] SunGo Binary Analyzer – Setup & Usage Guide

SunGo includes a built-in binary size analyzer that breaks down your compiled binary by symbol and tracks its size over time.  
Access it via the **📊 Binary Analyzer** entry in the SunGo Tools panel.

<img width="1275" height="984" alt="Zrzut ekranu 2026-07-26 192628" src="https://github.com/user-attachments/assets/c88d9007-4895-4eee-b1b9-2e1df058ac3e" />

---

## 📋 Step 1 – Build your project

The analyzer needs a compiled binary to inspect. Build your project normally (SunGo's build command, or `go build`) before opening the panel — SunGo automatically looks for the most recently built binary in `bin/`.

---

## 🔬 Step 2 – Reading the results

### Top Symbols Table

A breakdown of the largest contributors to your binary's size — which packages and functions take up the most space, sorted largest-first with a visual percentage bar. Useful for spotting an unexpectedly large dependency before it becomes a habit.

### Size History Trend

Every time you run the analyzer, the total binary size is recorded. Over multiple builds, this becomes a chart showing whether your binary is growing, shrinking, or holding steady — handy for catching a dependency that quietly bloated your build.

---

## ⚠️ Common Issues

**"No binary found"** – Build your project at least once first; the analyzer inspects an existing binary, it doesn't compile one itself.

**Binary size looks unexpectedly large** – Check whether debug symbols are included. Building with `-s -w` (stripping symbols) produces a noticeably smaller binary — see the `sungo.build.optimizeBinary` setting mentioned in the Profiler guide.

**History chart is empty or has only one point** – The trend needs multiple builds over time to be useful. Keep building and re-running the analyzer as your project evolves.

---