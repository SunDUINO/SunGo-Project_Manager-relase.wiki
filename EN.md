# [EN] SunGo Unchecked Error Scanner – Setup & Usage Guide

SunGo includes a built-in scanner that finds `err` values which are silently dropped — a class of bug the Go compiler doesn't catch on its own.  
Access it via the **🚨 Unchecked Error Scanner** entry in the SunGo Tools panel.

No external tools required — this is a self-contained analyzer, same philosophy as Code Metrics.

---

## 📋 Step 1 – Open the panel

Just click **Unchecked Error Scanner** in SunGo Tools; it scans every `.go` file in your project (excluding `vendor/` and `_test.go` files) — no build step needed.

---

## 🔬 Step 2 – Reading the results

The scanner looks for two distinct patterns:

### 🔴 Unchecked err

Every assignment to a variable literally named `err` is tracked forward through its enclosing function. If it gets **overwritten by a later assignment** before ever being checked, or the function **returns without ever using it**, it's flagged. This is the sneaky case the Go compiler misses: as long as `err` is used *somewhere* in the function, the compiler is satisfied — even if one particular call's result was silently thrown away in between.

### 🟡 Discarded call

A bare statement call — `something()` with no assignment at all — to a function or method **defined in your own project** whose last return value is `error`. The return value (including the error) is completely discarded. Calls into external packages or the standard library are never flagged this way — SunGo only knows the exact signature of code it can see in your project, and won't guess about anything else.

Click any finding to jump straight to the offending line.

---

## ⚠️ Common Issues

**A call to `fmt.Println` / `file.Close()` / a stdlib function isn't flagged even though it returns an error** – This is intentional, not a bug. "Discarded call" detection only covers functions and methods **defined in your own project**, to avoid guessing at external signatures and producing false positives.

**`if err := doSomething(); err != nil { ... }` gets flagged even though it's checked** – This idiom (assignment and check on the same line) is explicitly recognized and should never be flagged. If you see this happening, please check whether the line was reformatted onto multiple lines — only single-line assignments and single-line function signatures are analyzed in this version.

**I intentionally want to ignore an error** – Use the standard Go idiom `_ = err` right after the assignment; the scanner treats this as an explicit, intentional use and won't flag it.

**A function that returns `error` isn't recognized as "local"** – Its signature must be written on a single line ending in `{` (standard `gofmt` style). Multi-line function signatures aren't indexed in this version.