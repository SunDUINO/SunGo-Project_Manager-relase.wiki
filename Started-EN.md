## 🚀 Getting Started
---

#### Workspace & Setup

<img width="349" height="414" alt="Zrzut ekranu 2026-07-26 192549" src="https://github.com/user-attachments/assets/853064de-7dce-42c3-b942-12db3d8d43b1" />


* **First Run:** Upon launch, select or create your root workspace folder.
* **Workspace Management:** You can switch or manage your workspace anytime using the project tree view in the SunGo side panel (click the **SunGo sun icon** on the left Activity Bar).


#### Project Structure
When creating a new Go project via **SunGo Project Manager**, the extension generates a clean, modular directory tree layout:

```text
📁 MyGoProject/
├── 📁 .vscode/
│   ├── launch.json          # Zero-config debugging setup
│   └── sungo_notes.md       # Automatic project notes & task tracker
├── 📁 bin/                  # Output directory for compiled binaries
├── 📁 src/                  # Source code directory
│   ├── main.go              # Main application entry point (with binary header)
│   └── main_test.go         # Test file (TDD ready)
├── .gitignore               # Default Git rules
├── go.mod                   # Go module definition (in project root)
└── README.md                # Project documentation

```

### Quick Start Workflow

<img width="869" height="31" alt="Zrzut ekranu 2026-07-26 185758" src="https://github.com/user-attachments/assets/c1deaf38-539e-4603-b4e2-24f81791ebe1" />


- **Create Project:** Click SunGo Creator on the status bar (or use the dedicated SunGO MacroPAD button), enter your project name, and select your preferred header style.

<img width="413" height="558" alt="Zrzut ekranu 2026-07-26 192504" src="https://github.com/user-attachments/assets/6c50e499-bf66-4c18-a43c-aa460dc3a959" />

- **Run:** Click Go RUN on the status bar (or SunGO MacroPAD I or II) to execute your application quickly.

- **Debug:** Press F5 to start standard Go debugging session (auto-configured via launch.json).

- **Build:** Click Go BUILD to generate an optimized binary with stripped debug symbols (-s -w) inside the bin/ folder.

- **Track Notes:** Use the automatically created .vscode/sungo_notes.md file to keep track of tasks, ideas, and execution errors.

