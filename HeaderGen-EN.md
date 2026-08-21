# [EN] SunGo Header Generator – Setup & Usage Guide

SunGo includes a built-in file header generator: pick a style, fill in your author details once, and insert a consistent comment header into any `.go` file — with a live preview as you type.  
Access it via the **✏️ Header Generator** entry in the SunGo Tools panel.


<img width="1284" height="900" alt="Zrzut ekranu 2026-07-26 193119" src="https://github.com/user-attachments/assets/b4c4c9d5-576a-4d32-b0f1-46bad651dd37" />

---

## 🎨 Step 1 – Pick a style

Six built-in styles are available, from a decorative boxed header down to a single comment line:

| Style | Look |
|-------|------|
| **Fancy** | Full double-line box border, most decorative |
| **Box** | Single-line box border |
| **Block** | Plain `/* ... */` block, no border |
| **Line** | Plain `//` comment lines, no border |
| **Minimal** | One line: project, file, author, date |
| **Custom** | Your own template — see below |
| **None** | Skip the header entirely |

The preview at the bottom of the panel updates live as you switch styles or edit your details.

---

## ✏️ Custom templates

Pick **Custom** to write your own single-line format using tokens — click any token below the text box to insert it at your cursor:

```
{project} {file} {author} {team} {website} {forum} {github} {version} {license} {date} {year}
```

For example: `// {project} v{version} — {author} — {date}`

---

## 👤 Step 2 – Fill in your details (once)

Author, team, website, forum, and license are saved to your VS Code settings, so you only need to enter them once — every future header reuses them automatically.

> 💡 **GitHub** and **Version** are filled in automatically when possible: GitHub from your `go.mod`'s module path, Version by scanning `src/main.go` for a `version`/`ver` variable assignment. No need to type these by hand if they're already in your code.

Check **"Auto-insert header on new .go file"** to have SunGo add the header automatically every time you create a new Go file, without opening this panel each time.

---

## ⬆️ Step 3 – Insert

With the style and preview looking right, click **"⬆ Insert into file"** to add the header to the top of your currently open file. Click **"💾 Save Settings"** first if you've changed any author details you want to keep for next time.

---

## ⚠️ Common Issues

**Version isn't auto-detected** – SunGo looks for a pattern like `version := "1.0.0"` or `ver = "1.0.0"` specifically in `src/main.go`. If your project structure or variable naming is different, just type the version manually — it won't be overwritten.

**Header gets inserted twice** – If you have "Auto-insert on new file" enabled *and* manually click "Insert" on a freshly created file, you'll get two headers. Turn off auto-insert if you prefer doing it manually, or just delete the duplicate.

**Custom template tokens aren't replaced** – Tokens are case-sensitive and must match exactly, including the curly braces — `{Author}` won't work, only `{author}`. Click the token buttons instead of typing them by hand to avoid typos.

---