# [PL] SunGo Project from GitHub Template – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany generator projektów: wybierz kuratorowany szablon (albo wskaż dowolne własne repozytorium Git) i dostań świeży, gotowy do kodowania projekt SunGo — z przemianowanym modułem, przemapowanymi importami, bez pozostałości historii Git.  
Dostęp przez wpis **📦 Project from GitHub Template** w panelu SunGo Tools.

<img width="1280" height="566" alt="Zrzut ekranu 2026-07-26 193412" src="https://github.com/user-attachments/assets/0f03a077-dea2-4dfd-bca9-3b66950c5423" />

---

## 📋 Krok 1 – Wybierz źródło

**Kuratorowane szablony** — SunGo pobiera aktualną listę z repozytorium [`SunDUINO/sungo-templates`](https://github.com/SunDUINO/sungo-templates) i pokazuje każdy jako kartę z nazwą, opisem i tagami. Wybierz jeden i jesteś gotowy.

**Własne repozytorium** — Masz własny projekt, którego używasz jako punkt startowy? Wklej dowolny URL Git w pole niestandardowe. Działa tak samo jak kuratorowany szablon — to samo przemianowanie, to samo czyszczenie.

---

## ✏️ Krok 2 – Nazwij projekt

Wpisz nazwę projektu — tylko litery, cyfry, myślniki i podkreślenia. To staje się zarówno nazwą folderu, jak i nazwą nowego modułu w `go.mod`.

> ⚠️ Jeśli folder o tej nazwie już istnieje w korzeniu workspace, SunGo go nie nadpisze — wybierz inną nazwę.

---

## ▶️ Krok 3 – Utwórz

SunGo klonuje płytko (shallow) repozytorium źródłowe do folderu tymczasowego (szybko, bez ciągnięcia pełnej historii), a następnie:

1. Kopiuje pliki szablonu do właściwej struktury projektu SunGo.
2. Przemianowuje każdy placeholder `${projectName}` i przemapowuje ścieżki importów Go z oryginalnej nazwy modułu szablonu na Twoją — łącznie z poprawnym dopasowaniem ścieżek niezależnie od tego, czy szablon używał podfolderu `src/`, czy płaskiego układu.
3. Uruchamia `go mod init` (albo od razu zapisuje świeży `go.mod`), żeby moduł nowego projektu od razu pasował do jego nazwy.
4. Zapisuje działający `launch.json`, żeby móc od razu zacząć debugować.
5. Usuwa tymczasowy klon i otwiera nowy projekt.

Log na dole panelu pokazuje każdy krok na żywo, więc widzisz dokładnie co się stało, jeśli coś potem nie wygląda dobrze.

---

## ⚠️ Częste problemy

**"A project with this name already exists"** – Wybierz inną nazwę projektu, albo usuń/przemianuj istniejący folder najpierw, jeśli powstał przez pomyłkę.

**"Template directory not found in repository"** – Oczekiwany podfolder kuratorowanego szablonu nie został znaleziony w repozytorium źródłowym — zwykle oznacza to, że repozytorium szablonów samo zmieniło strukturę; spróbuj odświeżyć listę szablonów.

**Importy nadal odwołują się do oryginalnego modułu szablonu po utworzeniu** – Może się zdarzyć przy nietypowych wzorcach importów, których automatyczne przemapowanie nie rozpoznaje (np. aliasy importów albo niestandardowe układy folderów). W takim przypadku podmień starą nazwę modułu ręcznie przez znajdź-i-zamień.

**Niestandardowy URL nie działa, choć ten sam URL klonuje się poprawnie z terminala** – Upewnij się, że URL to zwykły adres `https://` do klonowania (nie SSH, chyba że masz systemowo skonfigurowane dane logowania SSH Git) i że repozytorium jest publiczne, albo że Twój systemowy Git jest już uwierzytelniony do dostępu prywatnego.

---