## 📦 Requirements & Installation

Before installing SunGo Project Manager, make sure the following tools are available on your system. All of them are required for full functionality (building, linting, GUI libraries, and PAD communication).

### 1. Visual Studio Code
The extension runs inside VS Code.  
🔗 [Download VS Code](https://code.visualstudio.com/)

### 2. Go Official VS Code Extension (gopls)
Provides language server support, IntelliSense, and `gopls` integration. Install directly from the VS Code Marketplace.  
🔗 [Go Extension for VS Code](https://marketplace.visualstudio.com/items?itemName=golang.go)

### 3. Go Compiler
The Go toolchain is required for building and running your projects.  
🔗 [Download Go](https://go.dev/dl/)

### 4. GCC Compiler – MSYS2 / MinGW-w64 (Windows) / / Native GCC (Linux)
Required for building native libraries (e.g., **Fyne**, **Raylib**) that depend on **CGO**. 
* **Windows (Automated):** You no longer need to install GCC manually. If SunGo detects it's missing, simply click **"Install GCC (MSYS2)"** in the Dashboard (HOME). The extension will download and configure the environment for you.
* **Linux (Manual):** Install the GCC toolchain using your package manager:
    * *Ubuntu/Debian:* `sudo apt update && sudo apt install build-essential`
    * *Arch Linux:* `sudo pacman -S base-devel`
    * *Fedora:* `sudo dnf groupinstall "Development Tools"`


### 5. PowerShell 7 (Core) (Windows)
SunGo uses PowerShell scripts for certain automation tasks. PowerShell 7 (cross-platform Core edition) is required.  
🔗 [Download PowerShell 7](https://github.com/PowerShell/PowerShell/releases/latest)

### 6. Git
Required for version control integration and dependency management.  
🔗 [Download Git](https://git-scm.com/downloads)

### 7. (Optional) Go GUI Libraries
If your project uses graphical interfaces, install the relevant library:

| Library | Purpose | Install |
|---|---|---|
| **Fyne** | Cross-platform GUI toolkit | `go get fyne.io/fyne/v2` |
| **Raylib-go** | Game / multimedia framework | `go get github.com/gen2brain/raylib-go/raylib` |

> Both Fyne and Raylib require GCC (step 4) to compile via CGO.

### ✅ Quick Checklist

```
[ ] VS Code installed
[ ] Go official extension (gopls) installed
[ ] Go compiler installed and in PATH
[ ] TDM-GCC 64-bit 10.3.0 installed and in PATH
[ ] PowerShell 7 (Core) installed
[ ] Git installed
[ ] (Optional) Fyne / Raylib-go for GUI projects
```

### Installing SunGo Project Manager
Search for **"SunGo Project Manager"** in the VS Code Extensions panel, or install directly from the Marketplace:  
🔗 [SunGo Project Manager on VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=SunRiver-LotharTeaM.sungo-project-manager)
