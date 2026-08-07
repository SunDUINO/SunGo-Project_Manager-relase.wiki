# 🐹 What's New (v1.8.3) – Gopher Assistant

The SunGo Manager panel now has a live companion. Click the ☀️ **SunGo** icon on the VS Code Activity Bar to open the panel — the Gopher Assistant sits right below the project list.

> 💡 **Tip:** You can drag the Gopher panel to the Secondary Sidebar (where Copilot lives) for a persistent companion view. VS Code remembers this position across sessions.

## How It Works

Gopher reacts automatically — no configuration required. It observes Go diagnostics and responds to every SunGo action:

* **📖 Idle (glasses, reading a book)** – Default state, no active operation
* **⚙️ Building (wrench, spinning gear)** – During `go build`
* **🚀 Running (laptop, progress bar)** – During `go run`
* **🧪 Testing (focused, progress bar)** – During `go test`
* **🔍 Go Vet (glasses + gear)** – During static analysis
* **📝 Go Fmt (calm, open book)** – During code formatting
* **❌ Error (tears, red X)** – Compilation error detected
* **🎉 OK (happy eyes, stars, confetti)** – Build completed successfully!

## Interacting with Gopher

* Click the speech bubble or the **🐹 Gopher Wisdom** button → new Go tip in your language (EN/PL)
* Triple-click within 2 seconds ...

## Moving Gopher to the Right Side

1. Open the SunGo panel (☀️ icon on the Activity Bar)
2. Right-click the **Gopher Assistant** section header
3. Select **Move View → Secondary Side Bar**

From now on, Gopher stays permanently on the right side.