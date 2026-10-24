# [EN] SunGo Translations (i18n) – User Guide

The **Translations** tool (SunGo Tools → **Translations**, or the command **SunGo: Translations (i18n)**) takes care of everything around app texts: it finds missing and unused translations, texts typed straight into the code, creates translation files and translates missing texts – from memory, your glossary or AI.

It recognises three kinds of projects by itself:

| Project | Translation files | In the code |
|---------|-------------------|-------------|
| **Go app** (Fyne, Ebitengine, console…) | `src/lang/nls_pl.json`, `nls_en.json`… | `lang.T("btn_save")` |
| **Webview app** (HTML/JS frontend) | `<frontend>/lang/nls_pl.json`… (next to `index.html`) | JS `t('btn_save')`, HTML `data-t="btn_save"` |
| **VS Code extension** | `package.nls.json` (EN) + `package.nls.pl.json` | `localize('key', 'fallback')` |

> 💡 Older projects with `nls_*.json` directly in the frontend folder (e.g. SunRelease Wizard, SunPLOT) work as they are – nothing is moved.

---

## 🚀 Step 1 – Translation files for a project

* **New project:** in the **Project Creator** tick **🌐 Create translation files** and choose the languages (PL and EN; more languages can be added with the `sungo.i18n.extraLanguages` setting, e.g. `["de", "ja"]`). The project starts with `src/lang/` ready.
* **Existing project without translations:** open the **Translations** panel and click **✨ Generate translations**. A preview shows the new files (base texts: buttons, questions, states, messages, menu) and the obvious texts that will be connected automatically (e.g. a button with exactly "Anuluj" → `btn_cancel`). Nothing is saved until you click **✓ Apply**.

After generating, the button disappears – the project has translations now and the panel shows its other tabs.

---

## 🗂️ Step 2 – The panel

**Project** – the project open in VS Code; with **Whole workspace** ticked you get an overview of all projects in the SunGo folder (the **Workspace** tab) and their translations also feed the translation memory.

### ✅ Key check
* **Missing in a language** – the key is in one file but not in another.
* **Used in code, missing in files** – the code asks for a key that no file has.
* **Untranslated** – empty, or the same text as in Polish. If it should stay the same (e.g. "OK", a product name), click **Identical on purpose**.
* **{n} mismatch** – `{0}`, `{1}` differ between languages.
* **Unused** – the key is not used anywhere (keys built in the code from pieces may show up here by mistake).
* **Fallback differs** (extension only) – the text written in `localize()` differs from the file.

Clicking a place opens the file at the right line.

### ✂️ Hardcoded strings
Texts typed straight into the code (labels, messages, button texts, `placeholder`/`title` in HTML…). Logs, comments, paths, ids and CSS are skipped. Each text has a proposed key – **Extract…** shows a preview (old line → new line, new entries in the translation files); you can change the key before **✓ Apply**. Only that one place is changed.

> 💡 A line that should be left alone: add a comment `sungo-i18n-ignore` on that line.

### ✏️ Translation editor
Polish on the left, the translation on the right. Filters: **to do**, **to review**, **all**, and search.
* **🌐 Translate missing** – fills the gaps in this order: **memory** (the same Polish text already translated in this project, in SunGo or – with Whole workspace – in your other projects), **glossary**, then **AI**.
* AI results are marked **to review**. They are written to the file after **💾 Save changes**, but keep the mark until you click **✓ Accept**.
* A translation that loses `{0}`, an emoji, `**bold**` or an HTML tag is **rejected** and not saved – correct it by hand or translate again.
* **+ Language** adds another language file (texts copied from Polish, to be translated).

### 📚 Glossary
Fixed terms (e.g. "Wydanie" → "Release") and names that must never be translated (e.g. SunGo, your program names). Saved in the project in `.vscode/sungo-glossary.json`; the AI always gets it.

---

## 🤖 Step 3 – AI (optional)

1. Settings (Ctrl+,) → **SunGo – Translations (i18n)** → **Provider**: `gemini` (default), `openai`, `ollama` (local, no key) or `none` (memory and glossary only).
2. **🔑 API key** in the editor (or the command **SunGo: Set AI API key for translations**). The key is kept in VS Code's secure storage, never in the settings files.
3. Right after the key you get a short list of the newest models to choose from. **📋 Model** opens the list again any time (for Ollama: the models installed on your computer).

---

## 🧩 Step 4 – Using translations in your code

### 🐹 Go app (`src/lang`)

```go
import "MyApp/src/lang"   // "<module from go.mod>/src/lang"

fmt.Println(lang.T("btn_save"))              // "Zapisz" / "Save"
msg := lang.T("msg_open_failed", path)       // {0} is replaced by path
```

* At start the language of the system is used; if there is no file for it – English.
* `lang.SetLang("en")` – change the language while the program runs (returns `false` if there is no such file).
* `lang.Lang()` – current language, `lang.Langs()` – available languages, e.g. `[en pl]`.
* The texts are built into the program – you ship one file, no `nls_*.json` next to it.

**Language switch (Fyne example):**

```go
a := app.NewWithID("pl.lothar.myapp")
if saved := a.Preferences().String("lang"); saved != "" {
    lang.SetLang(saved)                       // language remembered from the last run
}
w := a.NewWindow(lang.T("menu_file"))
saveBtn := widget.NewButton(lang.T("btn_save"), func() {})

refresh := func() {                           // set all texts again after a change
    w.SetTitle(lang.T("menu_file"))
    saveBtn.SetText(lang.T("btn_save"))
}
langSel := widget.NewSelect(lang.Langs(), func(l string) {
    lang.SetLang(l)
    a.Preferences().SetString("lang", l)
    refresh()
})
langSel.SetSelected(lang.Lang())
```

> 💡 Widgets do not change their text by themselves – keep one function that sets all texts again and call it after `SetLang`.

### 🌐 Webview app (HTML + JS)

In `index.html`, **before** your own scripts (Generate translations adds this line for you):

```html
<script src="i18n.js"></script>
<script src="app.js"></script>
```

In HTML – the text inside the element stays as a fallback:

```html
<button data-t="btn_save">Zapisz</button>
<input data-tp="ph_search" placeholder="Szukaj…">     <!-- placeholder -->
<span data-tt="tip_refresh" title="Odśwież">⟳</span>  <!-- tooltip (title) -->
```

In JS:

```js
status.textContent = t('state_saved');
alert(t('msg_open_failed', fileName));        // {0} → fileName
```

**Language switch:**

```html
<button class="lang" data-lang="pl">PL</button>
<button class="lang" data-lang="en">EN</button>
```

```js
document.querySelectorAll('.lang').forEach(b =>
  b.addEventListener('click', () => setLang(b.dataset.lang)));

// your own views drawn from JS – draw them again after a change
document.addEventListener('langchange', () => renderList());
```

* At start: the language chosen last time (remembered in the browser storage), otherwise the browser language, otherwise English. `t()` works already in your startup code.
* `setLang('en')` loads `lang/nls_en.json` and refreshes every element with `data-t` / `data-tp` / `data-tt`.
* HTML added later from JS (e.g. `innerHTML`) – call `applyNls(element)` or use `t()` directly in the template.
* `nlsLang()` – current language, `nlsLangs()` – available languages.
* The `lang/` folder must be served together with `index.html` (in apps with an embedded frontend it is, as long as it lies inside the frontend folder).

> 💡 Projects using `data-i18n` attributes (like SunPLOT) keep their own convention – the panel detects it and extracts texts the same way.

### 🧩 VS Code extension

```ts
vscode.window.showInformationMessage(localize('build.done', 'Gotowe: {0}', name));
```

* `package.nls.json` is English (default), `package.nls.pl.json` Polish.
* In `package.json` use `"%key%"`, e.g. `"title": "%cmd.showI18n%"`.
* **Extract…** inserts `localize()` and the import of `localize` by itself.

---

## ➕ Adding a new text by hand

Add the same key to **every** `nls_*.json` file (in Polish and in English), then use it in the code. If you forget a language, **Key check** shows it, and **Translate missing** fills it in.

---

## 🩺 Troubleshooting

* **The key shows up instead of the text** – the key is missing in the files (Key check → *Used in code, missing in files*), or the webview cannot load `lang/nls_*.json` (the files are not served next to `index.html`).
* **Translate missing does nothing / error 401/403** – check the API key (**🔑 API key**) and the provider in the settings.
* **"rejected: {n}" / "rejected: emoji"** – the AI lost a placeholder or an emoji; correct the text by hand.
* **The Generate translations button is missing** – the project already has translation files (they may be deeper, e.g. in `src/web/static`); the panel header shows their folder.