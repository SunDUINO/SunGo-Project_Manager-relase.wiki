SunGo Profiler – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel profilowania oparty na `go tool pprof`.  
Dostęp przez ikonę `$(pulse)` przy aktywnym projekcie w drzewie projektów.

---

## 📋 Krok 1 – Instrumentacja kodu

Dodaj kod profilowania do `main.go`. Snippety możesz skopiować bezpośrednio z panelu SunGo Profiler.

### Profil CPU
```go
import (
    "os"
    "runtime/pprof"
)

func main() {
    // Profilowanie CPU – umieść na samym początku main()
    f, _ := os.Create("cpu.prof")
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()

    // ... reszta kodu
}
```

### Profil pamięci (Memory)
```go
import (
    "os"
    "runtime/pprof"
)

func main() {
    // Profilowanie pamięci – defer wykonuje się na końcu main()
    fm, _ := os.Create("mem.prof")
    defer fm.Close()
    defer pprof.WriteHeapProfile(fm)

    // ... reszta kodu
}
```

> 💡 Możesz używać obu profili jednocześnie – dodaj oba bloki do `main()`.


```go
import (
    "os"
    "runtime/pprof"
)

func main() {

    // Profilowanie CPU – umieść na samym początku main()
    f, _ := os.Create("cpu.prof")
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()

    // Profilowanie pamięci – defer wykonuje się na końcu main()
    fm, _ := os.Create("mem.prof")
    defer fm.Close()
    defer pprof.WriteHeapProfile(fm)

    // ... reszta kodu
}
```

---

## ▶️ Krok 2 – Uruchom program

Zbuduj i uruchom projekt normalnie. Pliki `.prof` powstają w **katalogu głównym projektu** podczas działania programu.

```bash
go run ./src/main.go
# lub
./bin/MyApp.exe
```

> ⚠️ Dla profilowania CPU program musi działać wystarczająco długo (co najmniej kilka sekund). Dla gry – zagraj chwilę, potem zamknij.

---

## 🔬 Krok 3 – Otwórz panel Profilera

1. Kliknij ikonę **`$(pulse)`** przy aktywnym projekcie w drzewie SunGo
2. SunGo automatycznie wykrywa `cpu.prof` / `mem.prof` w katalogu projektu
3. Panel pokazuje:
   - Tabelę **Top 20 funkcji** z wizualnymi paskami procentowymi
   - **Flame Graph** SVG (wymaga Graphviz – patrz poniżej)

Możesz też wczytać dowolny plik `.prof` ręcznie przez przycisk **📂 Load**.

---

## 🔥 Flame Graph – Instalacja Graphviz

Flame Graph wymaga **Graphviz** (komenda `dot`). Bez niego dostępna jest tylko tabela Top 20.

### 🪟 Windows

**Opcja A – winget (zalecane):**
```powershell
winget install graphviz
```

**Opcja B – Chocolatey:**
```powershell
choco install graphviz
```

Po instalacji **dodaj Graphviz do PATH** jeśli nie zostało zrobione automatycznie:

1. Otwórz **Właściwości systemu** → **Zaawansowane** → **Zmienne środowiskowe**
2. W sekcji **Zmienne systemowe** znajdź `Path` → kliknij **Edytuj**
3. Dodaj: `C:\Program Files\Graphviz\bin`
4. Kliknij OK i **zrestartuj VS Code całkowicie**

Jeśli Graphviz jest zainstalowany ale `dot` nadal nie jest widoczny, dodaj PATH trwale przez PowerShell **(uruchom jako Administrator)**:

```powershell
[System.Environment]::SetEnvironmentVariable(
    "PATH",
    [System.Environment]::GetEnvironmentVariable("PATH", "Machine") + ";C:\Program Files\Graphviz\bin",
    "Machine"
)
```

Weryfikacja w PowerShell:
```powershell
dot -V
# dot - graphviz version X.X.X
```

> ⚠️ Zawsze restartuj VS Code po instalacji Graphviz – rozszerzenie odczytuje PATH przy starcie.

---

### 🐧 Linux

```bash
# Ubuntu / Debian
sudo apt install graphviz

# Arch Linux
sudo pacman -S graphviz

# Fedora
sudo dnf install graphviz
```

Weryfikacja:
```bash
dot -V
```

Na Linuxie nie trzeba ręcznie dodawać do PATH – menedżer pakietów instaluje `dot` w `/usr/bin` automatycznie.

---

### 🍎 macOS

```bash
brew install graphviz
```

Weryfikacja:
```bash
dot -V
```

---

## 🖱️ Obsługa Flame Graph

| Akcja | Efekt |
|-------|-------|
| Kółko myszy | Zoom in / out |
| Klik + przeciągnij | Przesuwanie grafu |
| 🌐 Otwórz w przeglądarce | Pełna rozdzielczość w przeglądarce systemowej |

> 💡 Graf ograniczony jest do węzłów odpowiadających za >1% czasu/pamięci (`-nodefraction=0.01`). Dzięki temu pomijane są drobne funkcje pomocnicze i graf pozostaje czytelny.

---

## 📊 Odczytywanie tabeli Top 20

| Kolumna | Opis |
|---------|------|
| **Function** | Skrócona nazwa funkcji (najedź aby zobaczyć pełną ścieżkę) |
| **Flat** | Czas/pamięć spędzone bezpośrednio w tej funkcji |
| **Flat %** | Procent sumy – podstawa paska wizualnego |
| **Cum** | Czas/pamięć łącznie z wywoływanymi funkcjami |
| **Cum %** | Procent kumulatywny |

> 💡 **Flat** mówi gdzie faktycznie spędzany jest czas. **Cum** mówi które łańcuchy wywołań są najkosztowniejsze.

---

## ⚠️ Częste problemy

**"unrecognized profile format"** – Profil pamięci wymaga skompilowanej binarki. SunGo automatycznie szuka najnowszej binarki w `bin/`. Upewnij się że projekt był zbudowany co najmniej raz przed profilowaniem pamięci.

**"Profile may be empty"** – Binarka skompilowana z `-s -w` (optymalizacja usuwa symbole). Wyłącz optymalizację w ustawieniach SunGo (`sungo.build.optimizeBinary = false`) i zbuduj ponownie przed profilowaniem.

**Flame Graph się nie pojawia** – Graphviz nie zainstalowany lub nie w PATH. Sprawdź kroki instalacji powyżej. Zawsze restartuj VS Code po instalacji.

**Bardzo krótkie programy** – Profilowanie CPU potrzebuje co najmniej 1–2 sekund wykonania aby zebrać próbki. Hello World nie da użytecznych danych.
