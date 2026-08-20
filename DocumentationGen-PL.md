# [PL] SunGo Documentation Generator – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany generator dokumentacji, który buduje `README.md` (oraz opcjonalnie osobne pliki `ARCHITECTURE`, `API` i `CONTRIBUTING`) bezpośrednio z rzeczywistej struktury projektu — `go list -json`, `go.mod` oraz ustawień Header Generatora. W pełni lokalnie, bez AI, bez zewnętrznych usług.  
Dostęp przez wpis **📄 Doc Generator** w panelu SunGo Tools.

---

## 📋 Krok 1 – Pozwól SunGo zeskanować projekt

Panel skanuje automatycznie zaraz po otwarciu — nazwa modułu, wersja Go, każdy pakiet z własnym komentarzem godoc oraz (jeśli włączone) wyrenderowane drzewo katalogów. Kliknij **"Rescan"** w dowolnym momencie po edycji kodu, żeby odświeżyć te dane przed generowaniem.

---

## ⚙️ Krok 2 – Wybierz język i zawartość

Wybierz **polski**, **angielski**, albo wygeneruj oba naraz. Następnie wybierz:

**Osobne pliki** (każdy staje się własnym dokumentem zamiast sekcji wewnątrz README):
- `ARCHITECTURE.<LANG>.md`
- `API.<LANG>.md`
- `CONTRIBUTING.<LANG>.md`

**Opcje zawartości:**
- Odznaki (wersja Go, licencja)
- Wymagania systemowe
- Instrukcje budowania i uruchamiania
- Drzewo katalogów
- Tabela pakietów

> 💡 Nazwa projektu i krótki opis domyślnie pochodzą z nazwy projektu i komentarza godoc na poziomie modułu — edytuj je bezpośrednio w panelu przed generowaniem, jeśli chcesz czegoś innego.

---

## ▶️ Krok 3 – Wygeneruj

Kliknij generuj. SunGo zapisuje pliki bezpośrednio w projekcie (README.md w korzeniu, opcjonalne osobne pliki do folderu `Docs/`) i pokazuje, które pliki zostały utworzone.

---

## ⚠️ Częste problemy

**Tabela pakietów jest pusta** – Upewnij się, że projekt faktycznie ma `go.mod` i się kompiluje; lista pakietów pochodzi z `go list -json`, który potrzebuje działającego modułu, żeby się uruchomić.

**Wygenerowany README nadpisuje mój istniejący** – Przejrzyj wynik przed commitem, jeśli masz już ręcznie napisany `README.md` z treścią, którą chcesz zachować; generator zastępuje plik zamiast go scalać.

**Drzewo katalogów wygląda na zaśmiecone** – Drzewo renderuje całą strukturę projektu; jeśli zawiera foldery, które wolałbyś wykluczyć (artefakty budowania, kod z vendor), zazwyczaj i tak nie powinny trafiać do repo — rozważ dodanie ich do `.gitignore`.

**Treść Architecture/API ląduje w README zamiast w osobnym pliku** – Tak się dzieje, gdy odpowiedni checkbox "osobny plik" nie jest zaznaczony — treść i tak jest dołączana, tylko wewnątrz README zamiast w osobnym pliku.

---
