# [PL] SunGo Header Generator – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany generator nagłówków plików: wybierz styl, uzupełnij dane autora raz, a potem wstawiaj spójny nagłówek komentarza do dowolnego pliku `.go` — z podglądem na żywo w trakcie pisania.  
Dostęp przez wpis **✏️ Header Generator** w panelu SunGo Tools.

<img width="1284" height="900" alt="Zrzut ekranu 2026-07-26 193119" src="https://github.com/user-attachments/assets/b4c4c9d5-576a-4d32-b0f1-46bad651dd37" />

---

## 🎨 Krok 1 – Wybierz styl

Dostępnych jest sześć wbudowanych stylów, od ozdobnego nagłówka w ramce po pojedynczą linię komentarza:

| Styl | Wygląd |
|------|--------|
| **Fancy** | Pełna ramka z podwójną linią, najbardziej ozdobny |
| **Box** | Ramka z pojedynczą linią |
| **Block** | Zwykły blok `/* ... */`, bez ramki |
| **Line** | Zwykłe linie komentarza `//`, bez ramki |
| **Minimal** | Jedna linia: projekt, plik, autor, data |
| **Custom** | Twój własny szablon — patrz niżej |
| **None** | Pomiń nagłówek całkowicie |

Podgląd na dole panelu aktualizuje się na żywo przy zmianie stylu albo edycji danych.

---

## ✏️ Własne szablony

Wybierz **Custom**, żeby napisać własny, jednoliniowy format za pomocą tokenów — kliknij dowolny token pod polem tekstowym, żeby wstawić go w pozycji kursora:

```
{project} {file} {author} {team} {website} {forum} {github} {version} {license} {date} {year}
```

Na przykład: `// {project} v{version} — {author} — {date}`

---

## 👤 Krok 2 – Uzupełnij dane (raz)

Autor, zespół, strona, forum i licencja są zapisywane w ustawieniach VS Code, więc musisz je wpisać tylko raz — każdy kolejny nagłówek automatycznie ich używa.

> 💡 **GitHub** i **Wersja** są wypełniane automatycznie, gdy to możliwe: GitHub z nazwy modułu w `go.mod`, Wersja przez przeszukanie `src/main.go` pod kątem przypisania zmiennej `version`/`ver`. Nie musisz wpisywać ich ręcznie, jeśli są już w Twoim kodzie.

Zaznacz **"Auto-insert header on new .go file"**, żeby SunGo automatycznie dodawał nagłówek za każdym razem, gdy tworzysz nowy plik Go, bez otwierania tego panelu za każdym razem.

---

## ⬆️ Krok 3 – Wstaw

Kiedy styl i podgląd wyglądają dobrze, kliknij **"⬆ Insert into file"**, żeby dodać nagłówek na górę aktualnie otwartego pliku. Kliknij najpierw **"💾 Save Settings"**, jeśli zmieniłeś jakieś dane autora, które chcesz zachować na przyszłość.

---

## ⚠️ Częste problemy

**Wersja nie jest wykrywana automatycznie** – SunGo szuka wzorca typu `version := "1.0.0"` albo `ver = "1.0.0"` konkretnie w `src/main.go`. Jeśli struktura Twojego projektu albo nazewnictwo zmiennych jest inne, po prostu wpisz wersję ręcznie — nie zostanie nadpisana.

**Nagłówek wstawia się dwa razy** – Jeśli masz włączone "Auto-insert on new file" *i* ręcznie klikniesz "Insert" na świeżo utworzonym pliku, dostaniesz dwa nagłówki. Wyłącz auto-insert, jeśli wolisz robić to ręcznie, albo po prostu usuń duplikat.

**Tokeny w niestandardowym szablonie nie są podmieniane** – Tokeny są wrażliwe na wielkość liter i muszą pasować dokładnie, łącznie z klamrami — `{Author}` nie zadziała, tylko `{author}`. Klikaj przyciski tokenów zamiast wpisywać je ręcznie, żeby uniknąć literówek.

---
