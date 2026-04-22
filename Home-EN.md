# SunGo Project Manager
is a comprehensive extension for Visual Studio Code that supports the full Go project lifecycle
—from rapid project scaffolding to building, testing, and advanced performance analysis. 
It is designed with developer convenience and code organization in mind.

![SunGo Demo](https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/06be103/0d1f4b0/5e6c00051b6d3d97748d476b36fb2910.gif)

> 💡 **Master's Tip:** SunGo is 100% functional as a standalone extension. The physical SunGO PAD is an optional (but awesome) hardware companion for electronics enthusiasts.

## 💡 Philosophy & UX

### Project Philosophy
> **"SunGo was created to bring order to the Go development process. I believe that a clean project structure and optimized binaries are the foundation of professional software."**

#### ⚡ JetBrains-like Experience
SunGo aims to bring the "it just works" comfort known from premium IDEs to the lightweight Visual Studio Code:
* **Zero-Config Debugging:** Automatically generates and updates `launch.json`. No more manual path editing to start your debugger.
* **Contextual Intelligence:** All Go-specific actions (Build, Run, Test, Sign) are available exactly where you need them — in the status bar, editor title, and context menus.
* **Automated Housekeeping:** From `go mod tidy` to cleaning the `/bin` folder, SunGo handles the repetitive tasks so you can focus on the logic.
* **Binary Health Monitor:** Instant feedback on your executable size directly in the status bar.

--- 

### 🌟 Why SunGo? (Gopher Rules)
* **Binary Identity:** Every `main.go` gets a unique project header encoded in binary format. Your code, your signature.
* **Performance First:** Automatically applies `-s -w` linker flags to strip debug data—making your binaries up to 40% smaller.
* **Zero-Config Debugging:** Automatically generates `launch.json`. No more manual path editing to start debugging.
* **TDD Ready:** Every project starts with a generated `main_test.go`. Don't just code—verify.


![Marketplace Version](https://img.shields.io/visual-studio-marketplace/v/SunRiver-LotharTeaM.sungo-project-manager?label=version&color=orange)