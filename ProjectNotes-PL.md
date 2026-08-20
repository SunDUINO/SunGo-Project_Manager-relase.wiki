# [PL] SunGo Project Notes – Instrukcja instalacji i użytkowania

SunGo zawiera plik notatek per projekt — zwykły notatnik Markdown, który leży obok Twojego kodu, na rzeczy, o których nie chcesz zapomnieć, ale też nie chcesz nimi zaśmiecać właściwych plików źródłowych.  
Dostęp przez wpis **📝 Project Notes** w panelu SunGo Tools.

<img width="727" height="328" alt="Zrzut ekranu 2026-07-26 193055" src="https://github.com/user-attachments/assets/7bd3ae5f-515c-4534-b4bf-ec8b6d3d2783" />

---

## 📋 Czym to jest

Za pierwszym otwarciem Project Notes dla danego projektu, SunGo tworzy `.vscode/<nazwa-projektu>_notes.md` z prostym szablonem startowym i otwiera go jako zwykłą zakładkę edytora Markdown — piszesz w nim dokładnie tak jak w każdym innym pliku Markdown.

Za każdym kolejnym otwarciem Project Notes (z panelu Tools albo z klawisza MacroPAD, jeśli go przypisałeś), SunGo przywraca fokus na ten sam plik zamiast otwierać nową zakładkę — nawet jeśli jest aktualnie w tle albo w innej grupie edytorów.

> 💡 Ponieważ to prawdziwy plik na dysku, działa ze wszystkim, czego oczekujesz od pliku Markdown: zwykłe skróty formatowania, podgląd Markdown i kontrola wersji, jeśli zdecydujesz się go śledzić.

---

## 🖱️ Typowe zastosowania

- Bieżąca lista TODO na obecną sesję pracy
- Szybkie przypomnienia o specyfice projektu ("pamiętaj: ścieżka configu inna na Windows")
- Notatki robocze podczas debugowania, zanim będą warte prawdziwego komentarza albo issue

---

## ⚠️ Częste problemy

**Nie chcę tego pliku w kontroli wersji** – Dodaj `.vscode/<nazwa-projektu>_notes.md` (albo wildcard typu `.vscode/*_notes.md`) do `.gitignore`. Jeśli plik był już wcześniej scommitowany zanim dodałeś regułę, musisz go też raz wypisać ze śledzenia: `git rm --cached .vscode/<nazwa-projektu>_notes.md`.

**Notatki zniknęły po zmianie nazwy folderu projektu** – Nazwa pliku pochodzi z nazwy folderu projektu w momencie utworzenia pliku notatek. Zmiana nazwy folderu później nie przenosi ani nie zmienia nazwy pliku notatek — dalej leży w `.vscode/` pod starą nazwą.

**Kliknięcie Project Notes otwiera drugą kopię zamiast wrócić do istniejącej** – To był znany problem we wcześniejszych wersjach, od tamtej pory naprawiony; upewnij się, że masz najnowszą wersję rozszerzenia.

---
