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