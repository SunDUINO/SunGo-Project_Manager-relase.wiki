SunGo Profiler – Setup & Usage Guide

SunGo includes a built-in profiling panel powered by `go tool pprof`.  
Access it via the `$(pulse)` icon next to your active project in the Tree View.

<img width="1267" height="908" alt="Zrzut ekranu 2026-07-26 192948" src="https://github.com/user-attachments/assets/8cc1c473-eeb8-4b34-acf4-d600f27b02d7" />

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