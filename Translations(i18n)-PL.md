# [PL] SunGo Tłumaczenia (i18n) – Instrukcja

Narzędzie **Tłumaczenia** (SunGo Tools → **Tłumaczenia** albo polecenie **SunGo: Tłumaczenia (i18n)**) dba o wszystko, co dotyczy tekstów aplikacji: znajduje brakujące i nieużywane tłumaczenia, teksty wpisane wprost w kod, tworzy pliki tłumaczeń i tłumaczy brakujące teksty – z pamięci, Twojego słownika albo przez AI.

Samo rozpoznaje trzy rodzaje projektów:

| Projekt | Pliki tłumaczeń | W kodzie |
|---------|-----------------|----------|
| **Aplikacja Go** (Fyne, Ebitengine, konsola…) | `src/lang/nls_pl.json`, `nls_en.json`… | `lang.T("btn_save")` |
| **Aplikacja webview** (frontend HTML/JS) | `<frontend>/lang/nls_pl.json`… (obok `index.html`) | JS `t('btn_save')`, HTML `data-t="btn_save"` |
| **Rozszerzenie VS Code** | `package.nls.json` (EN) + `package.nls.pl.json` | `localize('klucz', 'fallback')` |

> 💡 Starsze projekty z `nls_*.json` bezpośrednio w folderze frontendu (np. SunRelease Wizard, SunPLOT) działają tak jak są – nic nie jest przenoszone.

---

## 🚀 Krok 1 – Pliki tłumaczeń w projekcie

* **Nowy projekt:** w **Kreatorze projektu** zaznacz **🌐 Utwórz pliki tłumaczeń** i wybierz języki (PL i EN; kolejne języki dołączysz ustawieniem `sungo.i18n.extraLanguages`, np. `["de", "ja"]`). Projekt startuje z gotowym `src/lang/`.
* **Istniejący projekt bez tłumaczeń:** otwórz panel **Tłumaczenia** i kliknij **✨ Wygeneruj tłumaczenia**. Podgląd pokazuje nowe pliki (teksty bazowe: przyciski, pytania, stany, komunikaty, menu) i oczywiste teksty, które zostaną podpięte automatycznie (np. przycisk z dokładnie „Anuluj” → `btn_cancel`). Nic nie jest zapisywane, dopóki nie klikniesz **✓ Zastosuj**.

Po wygenerowaniu przycisk znika – projekt ma już tłumaczenia, a panel pokazuje pozostałe zakładki.

---

## 🗂️ Krok 2 – Panel

**Projekt** – projekt otwarty w VS Code; z zaznaczonym **Cały workspace** dostajesz przegląd wszystkich projektów z folderu SunGo (zakładka **Workspace**), a ich tłumaczenia zasilają też pamięć tłumaczeń.

### ✅ Kontrola kluczy
* **Brak w języku** – klucz jest w jednym pliku, a w innym nie.
* **Użyte w kodzie, brak w plikach** – kod prosi o klucz, którego nie ma w żadnym pliku.
* **Nieprzetłumaczone** – puste albo ten sam tekst co po polsku. Jeśli ma tak zostać (np. „OK”, nazwa produktu), kliknij **Identyczne celowo**.
* **Niezgodne {n}** – `{0}`, `{1}` różnią się między językami.
* **Nieużywane** – klucz nie jest nigdzie użyty (klucze sklejane w kodzie z kawałków mogą tu trafić niesłusznie).
* **Fallback inny niż w pliku** (tylko rozszerzenie) – tekst wpisany w `localize()` różni się od pliku.

Kliknięcie miejsca otwiera plik na właściwej linii.

### ✂️ Teksty na sztywno
Teksty wpisane wprost w kod (etykiety, komunikaty, napisy na przyciskach, `placeholder`/`title` w HTML…). Logi, komentarze, ścieżki, identyfikatory i CSS są pomijane. Każdy tekst ma proponowany klucz – **Wyciągnij…** pokazuje podgląd (stara linia → nowa linia, nowe wpisy w plikach tłumaczeń); klucz możesz zmienić przed **✓ Zastosuj**. Zmieniane jest tylko to jedno miejsce.

> 💡 Linia, której narzędzie ma nie ruszać: dopisz w niej komentarz `sungo-i18n-ignore`.

### ✏️ Edytor tłumaczeń
Po lewej polski, po prawej tłumaczenie. Filtry: **do zrobienia**, **do sprawdzenia**, **wszystkie** oraz wyszukiwanie.
* **🌐 Przetłumacz brakujące** – uzupełnia braki w tej kolejności: **pamięć** (ten sam polski tekst przetłumaczony już w tym projekcie, w SunGo albo – z opcją Cały workspace – w innych Twoich projektach), **słownik**, na końcu **AI**.
* Wyniki AI są oznaczone **do sprawdzenia**. Trafiają do pliku po **💾 Zapisz zmiany**, ale zachowują oznaczenie, dopóki nie klikniesz **✓ Akceptuj**.
* Tłumaczenie, które zgubiło `{0}`, emoji, `**pogrubienie**` albo tag HTML, jest **odrzucane** i nie zostanie zapisane – popraw je ręcznie albo przetłumacz jeszcze raz.
* **+ Język** dodaje plik kolejnego języka (teksty skopiowane z polskiego, do przetłumaczenia).

### 📚 Słownik
Stałe terminy (np. „Wydanie” → „Release”) i nazwy, których nie wolno tłumaczyć (np. SunGo, nazwy Twoich programów). Zapisywany w projekcie w `.vscode/sungo-glossary.json`; AI zawsze go dostaje.

---

## 🤖 Krok 3 – AI (opcjonalnie)

1. Ustawienia (Ctrl+,) → **SunGo – Translations (i18n)** → **Provider**: `gemini` (domyślnie), `openai`, `ollama` (lokalnie, bez klucza) albo `none` (tylko pamięć i słownik).
2. **🔑 Klucz API** w edytorze (albo polecenie **SunGo: Ustaw klucz API AI do tłumaczeń**). Klucz jest w bezpiecznym magazynie VS Code, nigdy w plikach ustawień.
3. Zaraz po wpisaniu klucza dostajesz krótką listę najnowszych modeli do wyboru. **📋 Model** otwiera ją w każdej chwili (dla Ollamy: modele zainstalowane na Twoim komputerze).

---

## 🧩 Krok 4 – Tłumaczenia w Twoim kodzie

### 🐹 Aplikacja Go (`src/lang`)

```go
import "MojaApka/src/lang"   // "<moduł z go.mod>/src/lang"

fmt.Println(lang.T("btn_save"))              // "Zapisz" / "Save"
msg := lang.T("msg_open_failed", path)       // {0} zostanie zastąpione wartością path
```

* Na starcie używany jest język systemu; gdy nie ma dla niego pliku – angielski.
* `lang.SetLang("en")` – zmiana języka w trakcie działania programu (zwraca `false`, gdy nie ma takiego pliku).
* `lang.Lang()` – bieżący język, `lang.Langs()` – dostępne języki, np. `[en pl]`.
* Teksty są wkompilowane w program – wydajesz jeden plik, bez `nls_*.json` obok.

**Przełącznik języka (przykład Fyne):**

```go
a := app.NewWithID("pl.lothar.mojaapka")
if saved := a.Preferences().String("lang"); saved != "" {
    lang.SetLang(saved)                       // język zapamiętany z poprzedniego uruchomienia
}
w := a.NewWindow(lang.T("menu_file"))
saveBtn := widget.NewButton(lang.T("btn_save"), func() {})

refresh := func() {                           // ponowne ustawienie wszystkich tekstów po zmianie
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

> 💡 Widżety same nie zmieniają tekstu – trzymaj jedną funkcję, która ustawia wszystkie teksty od nowa, i wywołuj ją po `SetLang`.

### 🌐 Aplikacja webview (HTML + JS)

W `index.html`, **przed** własnymi skryptami (Wygeneruj tłumaczenia dopisuje tę linię sam):

```html
<script src="i18n.js"></script>
<script src="app.js"></script>
```

W HTML – tekst w środku elementu zostaje jako zapas:

```html
<button data-t="btn_save">Zapisz</button>
<input data-tp="ph_search" placeholder="Szukaj…">     <!-- placeholder -->
<span data-tt="tip_refresh" title="Odśwież">⟳</span>  <!-- podpowiedź (title) -->
```

W JS:

```js
status.textContent = t('state_saved');
alert(t('msg_open_failed', fileName));        // {0} → fileName
```

**Przełącznik języka:**

```html
<button class="lang" data-lang="pl">PL</button>
<button class="lang" data-lang="en">EN</button>
```

```js
document.querySelectorAll('.lang').forEach(b =>
  b.addEventListener('click', () => setLang(b.dataset.lang)));

// własne widoki rysowane z JS – narysuj je od nowa po zmianie
document.addEventListener('langchange', () => renderList());
```

* Na starcie: język wybrany ostatnio (zapamiętany w pamięci przeglądarki), inaczej język przeglądarki, inaczej angielski. `t()` działa już w Twoim kodzie startowym.
* `setLang('en')` wczytuje `lang/nls_en.json` i odświeża wszystkie elementy z `data-t` / `data-tp` / `data-tt`.
* HTML dodany później z JS (np. `innerHTML`) – wywołaj `applyNls(element)` albo użyj `t()` bezpośrednio w szablonie.
* `nlsLang()` – bieżący język, `nlsLangs()` – dostępne języki.
* Folder `lang/` musi być serwowany razem z `index.html` (w aplikacjach z wkompilowanym frontendem jest, jeśli leży w folderze frontendu).

> 💡 Projekty z atrybutami `data-i18n` (jak SunPLOT) zachowują swoją konwencję – panel ją rozpoznaje i wyciąga teksty tak samo.

### 🧩 Rozszerzenie VS Code

```ts
vscode.window.showInformationMessage(localize('build.done', 'Gotowe: {0}', name));
```

* `package.nls.json` to angielski (domyślny), `package.nls.pl.json` polski.
* W `package.json` używaj `"%klucz%"`, np. `"title": "%cmd.showI18n%"`.
* **Wyciągnij…** sam wstawia `localize()` i import `localize`.

---

## ➕ Ręczne dodanie nowego tekstu

Dopisz ten sam klucz do **każdego** pliku `nls_*.json` (po polsku i po angielsku), potem użyj go w kodzie. Jeśli zapomnisz o jakimś języku, pokaże to **Kontrola kluczy**, a **Przetłumacz brakujące** go uzupełni.

---

## 🩺 Rozwiązywanie problemów

* **Zamiast tekstu widać klucz** – brakuje klucza w plikach (Kontrola kluczy → *Użyte w kodzie, brak w plikach*) albo webview nie może wczytać `lang/nls_*.json` (pliki nie są serwowane obok `index.html`).
* **Przetłumacz brakujące nic nie robi / błąd 401/403** – sprawdź klucz API (**🔑 Klucz API**) i dostawcę w ustawieniach.
* **„odrzucone: {n}” / „odrzucone: emoji”** – AI zgubiło placeholder albo emoji; popraw tekst ręcznie.
* **Nie ma przycisku Wygeneruj tłumaczenia** – projekt ma już pliki tłumaczeń (mogą leżeć głębiej, np. w `src/web/static`); folder pokazuje nagłówek panelu.