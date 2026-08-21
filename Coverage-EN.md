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