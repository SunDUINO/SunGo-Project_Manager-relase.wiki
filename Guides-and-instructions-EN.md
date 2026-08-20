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

# [EN] SunGo Build Diff & Timeline – Setup & Usage Guide

SunGo includes a built-in build comparison panel: every time you build your project, a snapshot of your binary is recorded, so you can compare any two builds side by side and see exactly what changed.  
Access it via the **📊 Build Diff** entry in the SunGo Tools panel.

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

# [EN] SunGo Code Review – Setup & Usage Guide

SunGo includes a built-in static analysis panel that runs `go vet`, `staticcheck`, and `golangci-lint` against your project and shows the combined findings in one place.  
Access it via the **🔍 Code Review** entry in the SunGo Tools panel.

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

# [EN] SunGo Test Coverage Viewer – Setup & Usage Guide

SunGo includes a built-in test coverage panel powered by `go test -coverprofile`, with live in-editor highlighting and a per-file summary.  
Access it via the **🧪 Test Coverage** entry in the SunGo Tools panel.

<img width="1357" height="709" alt="Zrzut ekranu 2026-08-10 141550" src="https://github.com/user-attachments/assets/0c7a1662-afae-4d09-bf22-63bbae84a377" />


---

## 📋 Step 1 – Write (or generate) your tests

Coverage is calculated from your existing `_test.go` files. A minimal test looks like this:

```go
package main

import "testing"

func TestCreateStars(t *testing.T) {
    stars := createStars()
    if len(stars) == 0 {
        t.Fatal("expected at least one star")
    }
}
```

Don't have any tests yet? Open the source file you want covered and click **"📝 Generate Example Tests"** in the panel — SunGo will pick a couple of functions from that file and append ready-to-fill stubs (with `TODO` markers) into `<filename>_test.go` — a test file for `drawFigures.go` goes into `drawFigures_test.go`, and so on, matching Go's own convention.

> 💡 For a fast way to raise your coverage percentage, check the "Edge cases (raise coverage)" snippet in the Snippet Manager — testing nil / empty / error-path inputs usually covers the branches plain "happy path" tests miss.

---

## ▶️ Step 2 – Run coverage

Click **"▶ Run Coverage"** in the panel. SunGo runs `go test -coverprofile` in the background and reports the result once it finishes.

> ⚠️ If your project's `go.mod` lives in a subfolder (e.g. `src/`) rather than the workspace root, SunGo detects that automatically — no configuration needed.

---

## 🔬 Step 3 – Reading the results

### Total Coverage

A single percentage at the top: total statements covered out of total statements in the project. Color-coded — green (≥80%), yellow (50–79%), red (<50%) — so you can judge project health at a glance.

### Per-File Table

Every file with its own coverage percentage, sorted worst-first so the files needing the most attention are always at the top. Click a row to jump straight to that file.

### In-Editor Highlighting

While coverage data is loaded, every open editor showing a file from the report gets its lines tinted:

| Color | Meaning |
|-------|---------|
| 🟢 Green | Line was executed by at least one test |
| 🔴 Red | Line was never executed |

Toggle this on/off with the **"Highlight in editor"** checkbox in the panel header — handy if the tint gets in the way while you're actively editing.

---

## ⚠️ Common Issues

**Coverage shows 0% for everything** – Almost always means there are no `_test.go` files anywhere in the project yet. `go test -coverprofile` still runs successfully (compiles and reports "no test files"), it just has nothing to measure. Use "📝 Generate Example Tests" to get started.

**"Coverage profile was generated but is empty"** – Same root cause as above, worded differently: your packages compiled fine, but none of them contain any tests.

**Some functions never turn green even with tests passing** – Coverage tracks *executed lines*, not *correct behavior*. A test that calls a function but never exercises its error branch will leave that branch red — that's expected, and a good signal for where to add another test case.

**A file shown in the table isn't the one I expected** – SunGo matches Go's internal module paths back to files on disk by scanning your project tree; in rare cases with duplicate filenames across packages it can pick the wrong match. Click through to confirm, and let us know if you hit this.

---

# [EN] SunGo – CGO Cross-Compilation Guide

SunGo supports cross-compilation via `sungo.build.targetOS` and `sungo.build.targetArch` settings.  
For pure Go projects (no CGO) this works out of the box. For projects using CGO libraries (Raylib, Fyne, Qt, SDL2…) a cross-compiler toolchain is required.

> ⚠️ **Note:** SunGo automatically detects CGO usage and blocks cross-compilation with an informative message if no toolchain is available.

---

## 🟦 Pure Go (no CGO)

Libraries like **Ebiten**, `net/http`, `encoding/json` and the Go standard library do **not** require CGO.  
Cross-compilation works with a single setting change — no additional tools needed.

| Target OS | Works out of the box |
|-----------|---------------------|
| Windows   | ✅ |
| Linux     | ✅ |
| macOS     | ✅ |

---

## 🟧 CGO Libraries

| Library | CGO required |
|---------|-------------|
| Raylib (`gen2brain/raylib-go`) | ✅ |
| Fyne (`fyne.io/fyne`) | ✅ |
| Qt (`therecipe/qt`) | ✅ |
| SDL2 (`go-sdl2`) | ✅ |
| OpenGL / GLFW (`go-gl`) | ✅ |
| SQLite (`mattn/go-sqlite3`) | ✅ |
| GTK3 (`gotk3`) | ✅ |
| Ebiten (`hajimehoshi/ebiten`) | ❌ pure Go |

---

## 🐧 Linux → 🪟 Windows

Install the MinGW-w64 cross-compiler:

```bash
# Ubuntu / Debian
sudo apt install mingw-w64

# Arch Linux
sudo pacman -S mingw-w64-gcc

# Fedora
sudo dnf install mingw64-gcc
```

Build with SunGo (settings):
```
sungo.build.targetOS   = windows
sungo.build.targetArch = amd64
```

If you need to build manually:
```bash
CC=x86_64-w64-mingw32-gcc CGO_ENABLED=1 GOOS=windows GOARCH=amd64 \
  go build -o bin/cross/MyApp_windows_amd64.exe ./src/main.go
```

For 32-bit Windows:
```bash
CC=i686-w64-mingw32-gcc CGO_ENABLED=1 GOOS=windows GOARCH=386 \
  go build -o bin/cross/MyApp_windows_386.exe ./src/main.go
```

---

## 🐧 Linux → 🍎 macOS

Cross-compiling to macOS with CGO requires **osxcross** and the **macOS SDK**.  
This is legally restricted — the macOS SDK may only be used on Apple hardware.

### Steps (advanced):

1. Obtain the macOS SDK (from a macOS machine or Xcode):
```bash
# On a macOS machine:
xcodebuild -showsdks
# Copy /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk
```

2. Build osxcross:
```bash
git clone https://github.com/tpoechtrager/osxcross
cd osxcross
# Place MacOSX.sdk.tar.xz in tarballs/
./build.sh
```

3. Build:
```bash
PATH="$PATH:/path/to/osxcross/target/bin" \
CC=o64-clang CGO_ENABLED=1 GOOS=darwin GOARCH=amd64 \
  go build -o bin/cross/MyApp_darwin_amd64 ./src/main.go
```

> ⚠️ This setup is complex. For macOS targets it is strongly recommended to build natively on a macOS machine.

---

## 🪟 Windows → 🐧 Linux

**Option A – WSL2 (recommended):**

1. Install WSL2 with Ubuntu:
```powershell
wsl --install
```

2. Inside WSL2:
```bash
sudo apt install gcc
```

3. Build inside WSL2 using SunGo or manually:
```bash
CGO_ENABLED=1 GOOS=linux GOARCH=amd64 \
  go build -o bin/cross/MyApp_linux_amd64 ./src/main.go
```

**Option B – Linux sysroot (advanced):**  
Requires setting up a Linux sysroot and cross GCC — not recommended for most users.

---

## 🪟 Windows → 🍎 macOS

Cross-compiling to macOS from Windows with CGO is **not supported** without:
- A macOS SDK (legally restricted to Apple hardware)
- osxcross built on a Linux/macOS host

> ✅ **Recommended:** Use a macOS machine or a macOS CI runner (GitHub Actions `macos-latest`) to build macOS binaries natively.

---

## 🍎 macOS → 🪟 Windows

Install MinGW via Homebrew:

```bash
brew install mingw-w64
```

Build:
```bash
CC=x86_64-w64-mingw32-gcc CGO_ENABLED=1 GOOS=windows GOARCH=amd64 \
  go build -o bin/cross/MyApp_windows_amd64.exe ./src/main.go
```

---

## 🍎 macOS → 🐧 Linux

Requires a Linux cross-compiler. Install via Homebrew:

```bash
brew install FiloSottile/musl-cross/musl-cross
```

Build:
```bash
CC=x86_64-linux-musl-gcc CGO_ENABLED=1 GOOS=linux GOARCH=amd64 \
  go build -o bin/cross/MyApp_linux_amd64 ./src/main.go
```

---

## 💡 GitHub Actions – recommended approach for macOS targets

If you need macOS binaries without a Mac, use GitHub Actions:

```yaml
jobs:
  build-macos:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: go build -o bin/MyApp_darwin_amd64 ./src/main.go
```

---

# [EN] SunGo Dependencies – Setup & Usage Guide

SunGo includes a built-in dependencies panel that lists every module your project depends on — direct and indirect — pulled straight from Go's own module system.  
Access it via the **📦 Dependencies** entry in the SunGo Tools panel.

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

# [EN] SunGo Fuzz Testing – Setup & Usage Guide

SunGo includes a built-in panel for Go's native fuzzer (`go test -fuzz`): pick a fuzz function, choose how long to run it, and get a single, time-bounded run — no background processes, no automation running after you close the panel.  
Access it via the **🐛 Fuzz Testing** entry in the SunGo Tools panel.

---

## 📋 Step 1 – Write (or generate) a fuzz test

A fuzz test looks like this — a seed corpus (`f.Add(...)`) plus a function that gets called repeatedly with generated inputs:

```go
package main

import "testing"

func FuzzParseCommand(f *testing.F) {
    f.Add("move 5 10")
    f.Add("")

    f.Fuzz(func(t *testing.T, input string) {
        _, err := ParseCommand(input)
        if err != nil {
            return // an error is a fine, expected outcome for bad input
        }
        // TODO: assert whatever should always hold true for successfully parsed input
    })
}
```

Don't have one yet? Open the source file you want to fuzz and click **"📝 Generate Example Fuzz Test"** — SunGo picks a function from that file and appends a skeleton to `<filename>_test.go`, the same convention as the Coverage Viewer's generated tests.

> ⚠️ The generated skeleton can't know your function's actual parameter types (that needs full type analysis, not just a name scan), so it leaves the seed value and parameter list marked `TODO` — fill those in to match the function you're targeting before running it.

---

## ▶️ Step 2 – Pick a function and run

The panel lists every `FuzzXxx` function found in your project. Pick one, set a duration in seconds (default 30, capped between 5 and 600), and click **"▶ Run"**.

> 💡 This is a deliberately manual, one-shot action — nothing keeps running once the duration is up or the panel is closed. If you want a longer, unattended fuzzing session, run `go test -fuzz` directly from a terminal instead; that's the right tool for that job.

---

## 🔬 Step 3 – Reading the result

**No crash found** — you get an execution count and executions/sec, so you know the fuzzer actually did meaningful work in the time given, not just a "nothing happened" result.

**Crash found** — you get three things:
| What | Why it matters |
|------|------------------|
| **Failing input path** | Click to open the exact file Go saved — a permanent, minimal reproduction of the crash |
| **Re-run command** | A ready-to-copy `go test -run=...` targeting just that one failing case, for fast iteration in a terminal |
| **Failure detail** | The assertion or panic message extracted from the test output |

> 💡 The failing input file lives under `testdata/fuzz/FuzzXxx/` and is a real file Go itself manages — it becomes part of your test corpus automatically. Committing it to version control means that exact case gets checked on every future `go test` run, even without fuzzing.

---

## ⚠️ Common Issues

**"No fuzz functions found"** – Write one manually or use "Generate Example Fuzz Test" to get started.

**A fuzz run "succeeds" but I expected it to find a bug** – Fuzzing is probabilistic; a short duration may simply not have explored the input space that triggers your bug. Try a longer duration, or add a more targeted seed value with `f.Add(...)` closer to what you suspect breaks it.

**Go compiler not found in PATH** – Same requirement as the rest of SunGo's Go tooling: `go` must be reachable from your terminal's PATH. Restart VS Code after installing/updating Go.

**Run seems to hang near the end** – Go needs a little time after `fuzztime` elapses to shut down cleanly and write out results; the panel's timeout accounts for this automatically, so let it finish rather than assuming it's stuck.

---

# [EN] SunGo Project from GitHub Template – Setup & Usage Guide

SunGo includes a built-in project scaffolder: pick a curated template (or point it at any Git repository of your own) and get a fresh, ready-to-code SunGo project — module renamed, imports remapped, no leftover Git history.  
Access it via the **📦 Project from GitHub Template** entry in the SunGo Tools panel.

---

## 📋 Step 1 – Pick a source

**Curated templates** — SunGo fetches a live list from the [`SunDUINO/sungo-templates`](https://github.com/SunDUINO/sungo-templates) repository and shows each one as a card with its name, description, and tags. Pick one and you're ready to go.

**Your own repository** — Have a project of your own you use as a starting point instead? Paste any Git URL into the custom field. Works the same way as a curated template — same renaming, same cleanup.

---

## ✏️ Step 2 – Name your project

Enter a project name — letters, numbers, dashes, and underscores only. This becomes both the folder name and your new module's name in `go.mod`.

> ⚠️ If a folder with that name already exists in your workspace root, SunGo won't overwrite it — pick a different name.

---

## ▶️ Step 3 – Create

SunGo shallow-clones the source repository into a temporary folder (so it's fast, and no full history gets dragged along), then:

1. Copies the template's files into a proper SunGo project structure.
2. Renames every `${projectName}` placeholder and remaps Go import paths from the template's original module name to yours — including correctly adjusting paths whether the template used a `src/` subfolder or a flat layout.
3. Runs `go mod init` (or writes a fresh `go.mod` directly) so the new project's module matches its name from the start.
4. Writes a working `launch.json` so you can start debugging immediately.
5. Deletes the temporary clone and opens your new project.

The log at the bottom of the panel streams every step live, so you can see exactly what happened if something doesn't look right afterward.

---

## ⚠️ Common Issues

**"A project with this name already exists"** – Pick a different project name, or remove/rename the existing folder first if it was created by mistake.

**"Template directory not found in repository"** – The curated template's expected subfolder wasn't found in the source repo — this usually means the templates repository itself changed structure; try refreshing the template list.

**Imports still reference the template's original module after creation** – This can happen with unusual import patterns the automatic remapping doesn't recognize (e.g. import aliases, or non-standard folder layouts). Search-and-replace the old module name manually in that case.

**Custom URL doesn't work but the same URL clones fine from the terminal** – Make sure the URL is a plain `https://` clone URL (not an SSH URL, unless you've set up SSH Git credentials system-wide) and that the repository is public, or that your system Git is already authenticated for private access.

---

# [EN] SunGo Go Doc Viewer – Setup & Usage Guide

SunGo includes a built-in documentation browser powered by `go doc`, with search, navigation history, and automatic import detection from your active file — no need to leave VS Code to look up a standard library or third-party package.  
Access it via the **📖 Go Doc Viewer** entry in the SunGo Tools panel.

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

# [EN] SunGo Go Generate Runner – Setup & Usage Guide

SunGo includes a built-in `go generate` runner: it scans your project for `//go:generate` directives, lets you run them one at a time or all together, and streams the output live.  
Access it via the **⚡ Go Generate** entry in the SunGo Tools panel.

---

## 📋 Step 1 – Add generate directives to your code

`//go:generate` directives live as comments directly above the code they relate to — nothing SunGo-specific here, this is standard Go tooling:

```go
//go:generate stringer -type=Weekday
type Weekday int
```

Don't have any yet? SunGo simply won't find anything to list — this tool discovers existing directives, it doesn't create them for you.

---

## 🔬 Step 2 – Review what SunGo found

Opening the panel automatically scans your workspace and lists every directive found, along with the file and line it lives on. Click any entry to jump straight to that line in the editor.

---

## ▶️ Step 3 – Run

Run a single directive with its own button, or click **"Run All"** to execute every directive found across the project in sequence. Output streams into the panel in real time as each command runs, so you can catch a failure as it happens rather than waiting for everything to finish.

Use **"Scan"** to re-discover directives after adding or editing one, and **"Clear Output"** to reset the log between runs.

---

## ⚠️ Common Issues

**"command not found" when running a directive** – The tool referenced in the directive (e.g. `stringer`, `mockgen`) needs to be installed and on your PATH separately — `go generate` doesn't install tools for you. Run `go install <tool>@latest` for whatever the directive calls.

**Directive doesn't show up in the list** – Check the exact syntax: it must be `//go:generate` with no space between `//` and `go:generate`, and it must be a standalone comment line (not part of a larger comment block).

**"Run All" stops partway through** – If one directive fails, check its output in the panel before assuming later ones didn't run — depending on the failure, some setups continue to the next directive while others may not.

---

# [EN] SunGo Header Generator – Setup & Usage Guide

SunGo includes a built-in file header generator: pick a style, fill in your author details once, and insert a consistent comment header into any `.go` file — with a live preview as you type.  
Access it via the **✏️ Header Generator** entry in the SunGo Tools panel.

---

## 🎨 Step 1 – Pick a style

Six built-in styles are available, from a decorative boxed header down to a single comment line:

| Style | Look |
|-------|------|
| **Fancy** | Full double-line box border, most decorative |
| **Box** | Single-line box border |
| **Block** | Plain `/* ... */` block, no border |
| **Line** | Plain `//` comment lines, no border |
| **Minimal** | One line: project, file, author, date |
| **Custom** | Your own template — see below |
| **None** | Skip the header entirely |

The preview at the bottom of the panel updates live as you switch styles or edit your details.

---

## ✏️ Custom templates

Pick **Custom** to write your own single-line format using tokens — click any token below the text box to insert it at your cursor:

```
{project} {file} {author} {team} {website} {forum} {github} {version} {license} {date} {year}
```

For example: `// {project} v{version} — {author} — {date}`

---

## 👤 Step 2 – Fill in your details (once)

Author, team, website, forum, and license are saved to your VS Code settings, so you only need to enter them once — every future header reuses them automatically.

> 💡 **GitHub** and **Version** are filled in automatically when possible: GitHub from your `go.mod`'s module path, Version by scanning `src/main.go` for a `version`/`ver` variable assignment. No need to type these by hand if they're already in your code.

Check **"Auto-insert header on new .go file"** to have SunGo add the header automatically every time you create a new Go file, without opening this panel each time.

---

## ⬆️ Step 3 – Insert

With the style and preview looking right, click **"⬆ Insert into file"** to add the header to the top of your currently open file. Click **"💾 Save Settings"** first if you've changed any author details you want to keep for next time.

---

## ⚠️ Common Issues

**Version isn't auto-detected** – SunGo looks for a pattern like `version := "1.0.0"` or `ver = "1.0.0"` specifically in `src/main.go`. If your project structure or variable naming is different, just type the version manually — it won't be overwritten.

**Header gets inserted twice** – If you have "Auto-insert on new file" enabled *and* manually click "Insert" on a freshly created file, you'll get two headers. Turn off auto-insert if you prefer doing it manually, or just delete the duplicate.

**Custom template tokens aren't replaced** – Tokens are case-sensitive and must match exactly, including the curly braces — `{Author}` won't work, only `{author}`. Click the token buttons instead of typing them by hand to avoid typos.

---

# [EN] SunGo Code Metrics – Setup & Usage Guide

SunGo includes a built-in code metrics panel that scans your project's `.go` files and flags functions and files that are getting hard to maintain — no external linter required, everything runs locally.  
Access it via the **📊 Code Metrics** entry in the SunGo Tools panel.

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

# [EN] SunGo Project Notes – Setup & Usage Guide

SunGo includes a per-project notes file — a plain Markdown scratchpad that lives alongside your code, for things you don't want to forget but don't want cluttering up your actual source files either.  
Access it via the **📝 Project Notes** entry in the SunGo Tools panel.

---

## 📋 What it is

The first time you open Project Notes for a given project, SunGo creates `.vscode/<project-name>_notes.md` with a simple starter template, and opens it as a normal Markdown editor tab — write in it exactly like any other Markdown file.

Every time you open Project Notes again (from the Tools panel, or from a MacroPAD key if you've assigned it), SunGo brings that same file back into focus rather than opening a new tab — even if it's currently in a background tab or a different editor group.

> 💡 Because it's a real file on disk, it works with everything you'd expect from a Markdown file: your usual formatting shortcuts, the Markdown preview pane, and version control if you choose to track it.

---

## 🖱️ Typical uses

- A running TODO list for the current work session
- Quick reminders about project-specific quirks ("remember: config path differs on Windows")
- Scratch notes while debugging, before they're worth turning into a real comment or issue

---

## ⚠️ Common Issues

**I don't want this file in version control** – Add `.vscode/<project-name>_notes.md` (or a wildcard like `.vscode/*_notes.md`) to your `.gitignore`. If the file was already committed before you added the rule, you'll also need to untrack it once: `git rm --cached .vscode/<project-name>_notes.md`.

**Notes disappeared after renaming the project folder** – The filename is derived from your project folder's name at the time the notes file was created. Renaming the folder afterward doesn't move or rename the notes file — it's still sitting in `.vscode/` under the old name.

**Clicking Project Notes opens a second copy instead of returning to the existing one** – This was a known issue in earlier versions and has since been fixed; make sure you're on the latest version of the extension.

---

# [EN] SunGo Profiler – Setup & Usage Guide

SunGo includes a built-in profiling panel powered by `go tool pprof`.  
Access it via the `$(pulse)` icon next to your active project in the Tree View.

---

## 📋 Step 1 – Instrument your code

Add profiling code to your `main.go`. You can copy the snippets directly from the SunGo Profiler panel.

### CPU Profile
```go
import (
    "os"
    "runtime/pprof"
)

func main() {
    // CPU profiling – place at the very beginning of main()
    f, _ := os.Create("cpu.prof")
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()

    // ... rest of your code
}
```

### Memory Profile
```go
import (
    "os"
    "runtime/pprof"
)

func main() {
    // Memory profiling – defer runs at the end of main()
    fm, _ := os.Create("mem.prof")
    defer fm.Close()
    defer pprof.WriteHeapProfile(fm)

    // ... rest of your code
}
```

> 💡 You can use both CPU and Memory profiling at the same time — just add both blocks to `main()`.

---

## ▶️ Step 2 – Run your program

Build and run your project normally. The `.prof` files are created in the **project root directory** while the program runs.

```bash
go run ./src/main.go
# or
./bin/MyApp.exe
```

> ⚠️ For CPU profiling the program must run long enough to collect meaningful samples (at least a few seconds). For a game — play it for a while, then close it.

---

## 🔬 Step 3 – Open the Profiler panel

1. Click the **`$(pulse)`** icon next to your active project in the SunGo Tree View
2. SunGo automatically detects `cpu.prof` / `mem.prof` in the project root
3. The panel shows:
   - **Top 20 functions** table with visual percentage bars (flat time / memory)
   - **Flame Graph** SVG (requires Graphviz – see below)

You can also load any `.prof` file manually via the **📂 Load** button.

---

## 🔥 Flame Graph – Graphviz Installation

The Flame Graph requires **Graphviz** (`dot` command). Without it, only the Top 20 table is shown.

### 🪟 Windows

**Option A – winget (recommended):**
```powershell
winget install graphviz
```

**Option B – Chocolatey:**
```powershell
choco install graphviz
```

After installation, **add Graphviz to PATH** if it wasn't done automatically:

1. Open **System Properties** → **Advanced** → **Environment Variables**
2. Under **System Variables** find `Path` → click **Edit**
3. Add: `C:\Program Files\Graphviz\bin`
4. Click OK and **restart VS Code completely**

If Graphviz was installed but `dot` is still not found, add the PATH permanently via PowerShell **(run as Administrator)**:

```powershell
[System.Environment]::SetEnvironmentVariable(
    "PATH",
    [System.Environment]::GetEnvironmentVariable("PATH", "Machine") + ";C:\Program Files\Graphviz\bin",
    "Machine"
)
```

Verify in PowerShell:
```powershell
dot -V
# dot - graphviz version X.X.X
```

> ⚠️ Always restart VS Code after installing Graphviz – the extension reads PATH at startup.

---

### 🐧 Linux

```bash
# Ubuntu / Debian
sudo apt install graphviz

# Arch Linux
sudo pacman -S graphviz

# Fedora
sudo dnf install graphviz
```

Verify:
```bash
dot -V
```

No PATH changes needed on Linux – package managers add `dot` to `/usr/bin` automatically.

---

### 🍎 macOS

```bash
brew install graphviz
```

Verify:
```bash
dot -V
```

---

## 🖱️ Using the Flame Graph

| Action | Result |
|--------|--------|
| Scroll wheel | Zoom in / out |
| Click + drag | Pan the graph |
| 🌐 Open in Browser | Full resolution view in system browser |

> 💡 The flame graph is limited to nodes accounting for >1% of total time/memory (`-nodefraction=0.01`). This keeps the graph readable by hiding tiny helper functions.

---

## 📊 Reading the Top 20 Table

| Column | Description |
|--------|-------------|
| **Function** | Short function name (hover for full path) |
| **Flat** | Time/memory spent directly in this function |
| **Flat %** | Percentage of total — used for the visual bar |
| **Cum** | Cumulative time/memory including called functions |
| **Cum %** | Cumulative percentage |

> 💡 **Flat** tells you where time is actually spent. **Cum** tells you which call chains are most expensive.

---

## ⚠️ Common Issues

**"unrecognized profile format"** – Memory profile requires a compiled binary. SunGo automatically looks for the latest binary in `bin/`. Make sure you have built the project at least once before profiling memory.

**"Profile may be empty"** – Binary was compiled with `-s -w` (optimization strips symbols). Disable optimization in SunGo settings (`sungo.build.optimizeBinary = false`) and rebuild before profiling.

**Flame Graph not showing** – Graphviz not installed or not in PATH. See installation steps above. Always restart VS Code after installing.

**Very short programs** – CPU profiling needs at least 1–2 seconds of execution to collect samples. Hello World won't produce useful data.

---

# [EN] SunGo Publish Any File to Any Repo – Setup & Usage Guide

SunGo includes a built-in tool for publishing any file (or set of files) from your project straight to a Git repository — without leaving VS Code or touching your terminal.  
Access it via the **🚀 Publish Any File to Any Repo** entry in the SunGo Tools panel.

---

## 📋 Step 1 – Set the destination repository

Enter the repository URL and branch, or pick one from **Saved Repositories** if you've published there before — SunGo remembers your last 10 destinations automatically. Typing a different URL always works too; it doesn't have to be on the saved list.

> 💡 Use **"💾 Save to list"** to add the currently typed URL without publishing yet, and **"🗑 Remove from list"** to clean up an entry you no longer need.

---

## 📂 Step 2 – Select files and write a commit message

Choose which files from your project to publish, and write a commit message describing the change. Only the files you select are sent — nothing else in your project is touched or exposed.

---

## ▶️ Step 3 – Publish

Click the publish button. SunGo clones (or syncs, if it's published there before) the destination repository into an isolated, temporary working folder — separate from your own project's Git history entirely — copies your selected files in, commits, and pushes.

> 💡 Each destination repository gets its own isolated working folder internally, and that folder is automatically cleaned up after every publish — switching between different destinations never causes a conflict.

---

## ⚠️ Common Issues

**"Repository URL is required" / "No files selected"** – Both a destination and at least one file are required before publishing; fill in the missing field and try again.

**Push fails with an authentication error** – This tool uses your system's own Git credentials (the same ones your terminal's `git push` would use). Make sure you're authenticated for the destination repo — an SSH key, a stored credential, or a credential helper configured for HTTPS.

**"Nothing new to commit"** – The files you selected are already identical to what's in the destination repository; nothing was published because there was nothing to change.

**I want to stop tracking a saved repository from showing sensitive history** – Removing it from the saved list only affects SunGo's own memory of the URL — it doesn't touch the destination repository itself or any commits already pushed there.

---

# [EN] SunGo Snippet Manager – Setup & Usage Guide

SunGo includes a built-in library of ready-made Go code snippets, organized by category, plus the ability to save your own.  
Access it via the **✂️ Snippet Manager** entry in the SunGo Tools panel.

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
