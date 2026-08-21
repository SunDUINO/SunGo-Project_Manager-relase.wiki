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