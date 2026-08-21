# [EN] SunGo Go Generate Runner – Setup & Usage Guide

SunGo includes a built-in `go generate` runner: it scans your project for `//go:generate` directives, lets you run them one at a time or all together, and streams the output live.  
Access it via the **⚡ Go Generate** entry in the SunGo Tools panel.

<img width="1286" height="309" alt="Zrzut ekranu 2026-07-26 193146" src="https://github.com/user-attachments/assets/f107f073-d32c-46af-af80-44974b5463a7" />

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