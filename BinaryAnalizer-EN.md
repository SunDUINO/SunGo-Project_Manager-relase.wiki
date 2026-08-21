# [EN] SunGo Binary Analyzer – Setup & Usage Guide

SunGo includes a built-in binary size analyzer that breaks down your compiled binary by symbol and tracks its size over time.  
Access it via the **📊 Binary Analyzer** entry in the SunGo Tools panel.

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

# [EN] SunGo Benchmark Runner – Setup & Usage Guide

SunGo includes a built-in benchmark runner powered by `go test -bench`, with persistent run history, run-to-run comparison, and a performance trend chart.  
Access it via the **⚡ Benchmarks** entry in the SunGo Tools panel.


<img width="783" height="1041" alt="Zrzut ekranu 2026-08-10 141642" src="https://github.com/user-attachments/assets/20bb3ea7-5c91-4121-9f46-3c318dd6d9a1" />


---

## 📋 Step 1 – Write (or generate) your benchmarks

Benchmarks live in a `_test.go` file, just like regular tests. A minimal benchmark looks like this:

```go
package main

import "testing"

func BenchmarkCreateStars(b *testing.B) {
    for i := 0; i < b.N; i++ {
        createStars()
    }
}
```

Don't have any benchmarks yet? Open the source file you want to benchmark and click **"📝 Generate Example Benchmarks"** in the panel — SunGo will pick a couple of functions from that file and append ready-to-fill stubs (with `TODO` markers) into `bench_test.go`, so you always land in the same, predictable file no matter which source file you had open.

> 💡 If you're excluding setup work from the measurement (building test data, opening files, etc.), call `b.ResetTimer()` right after the setup is done — see the "Sub-benchmarks" snippet in the Snippet Manager for a full example.

---

## ▶️ Step 2 – Run your benchmarks

Click **"▶ Run Benchmarks"** in the panel. SunGo runs `go test -bench=. -benchmem -run=^$ ./...` in the background and streams the result once it finishes.

> ⚠️ Benchmarks can take a while, especially with many iterations or large data sets. The button stays disabled while a run is in progress — wait for the result before starting another one.

Every successful run is automatically saved to a persistent history file (`.vscode/.sungo_benchmarks.json`) — nothing to configure, it just accumulates over time (capped at the last 50 runs).

---

## 🔬 Step 3 – Reading the results

### Compare Runs

Pick any two past runs from the **Run A** / **Run B** dropdowns and click **Compare**. The comparison table shows, for every benchmark that exists in either run:

| Symbol | Meaning |
|--------|---------|
| ▼ (green) | Faster in Run B — good |
| ▲ (red) | Slower in Run B — investigate |
| + new | Benchmark exists only in Run B |
| – removed | Benchmark existed in Run A but not in Run B |

### Trend

Pick a specific benchmark from the dropdown to see its `ns/op` plotted across every run in your history — useful for spotting a slow performance regression that crept in over several commits, not just the last one.

### Run History

A simple table of every past run: timestamp, how many benchmarks it contained, and the average `ns/op` across all of them — a quick way to see if a run looks unusually slow before diving into the comparison.

---

## ⚠️ Common Issues

**"No benchmarks found"** – Your project has no functions matching `func BenchmarkXxx(b *testing.B)`. Write one manually or use "📝 Generate Example Benchmarks".

**"Go compiler not found in PATH"** – Same requirement as the rest of SunGo's Go tooling: `go` must be reachable from your terminal's PATH. Restart VS Code after installing/updating Go.

**Benchmark names collide across files** – Go benchmark names must be unique within a package. If "Generate Example Benchmarks" reports a function as already covered but you don't see it in `bench_test.go`, check whether another `_test.go` file in the same package already defines it.

**A benchmark that used to run now times out** – Very expensive benchmarks (or ones with an accidental infinite loop) can exceed the runner's timeout. Reduce the benchmark's workload or check the function for a logic error.

---