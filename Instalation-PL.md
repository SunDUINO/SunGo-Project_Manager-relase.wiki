## 📦 Wymagania i Instalacja

Przed zainstalowaniem wtyczki SunGo Project Manager upewnij się, że poniższe narzędzia są dostępne w Twoim systemie. Wszystkie są wymagane do pełnej funkcjonalności (budowanie, linting, biblioteki GUI, komunikacja z PAD).

### 1. Visual Studio Code
Wtyczka działa wewnątrz VS Code.  
🔗 [Pobierz VS Code](https://code.visualstudio.com/)

### 2. Oficjalna wtyczka Go dla VS Code (gopls)
Zapewnia obsługę serwera językowego, IntelliSense oraz integrację z `gopls`. Zainstaluj bezpośrednio z VS Code Marketplace.  
🔗 [Wtyczka Go dla VS Code](https://marketplace.visualstudio.com/items?itemName=golang.go)

### 3. Kompilator Go
Wymagany do budowania i uruchamiania projektów.  
🔗 [Pobierz Go](https://go.dev/dl/)

### 4. Kompilator GCC – MSYS2  MinGW-w64 (Windows) / Native GCC (Linux)
Wymagany do budowania natywnych bibliotek GUI takich jak **Fyne** i **Raylib**, które korzystają z CGO.  
* **Windows (Automatycznie):** - Nie musisz już instalować GCC ręcznie. Jeśli SunGo wykryje jego brak, po prostu kliknij **"Zainstaluj GCC (MSYS2)"** w Dashboardzie (HOME). Rozszerzenie pobierze i skonfiguruje środowisko za Ciebie.
* **Linux (Ręcznie):** Zainstaluj zestaw narzędzi GCC za pomocą menedżera pakietów:
    * *Ubuntu/Debian:* `sudo apt update && sudo apt install build-essential`
    * *Arch Linux:* `sudo pacman -S base-devel`
    * *Fedora:* `sudo dnf groupinstall "Development Tools"`

### 5. PowerShell 7 (Core) (Windows)
SunGo korzysta ze skryptów PowerShell do automatyzacji zadań. Wymagana jest wersja 7 (edycja Core).  
🔗 [Pobierz PowerShell 7](https://github.com/PowerShell/PowerShell/releases/latest)

### 6. Git
Wymagany do integracji z kontrolą wersji i zarządzania zależnościami.  
🔗 [Pobierz Git](https://git-scm.com/downloads)

### 7. (Opcjonalnie) Biblioteki GUI dla Go
Jeśli Twój projekt korzysta z interfejsów graficznych, zainstaluj odpowiednią bibliotekę:

| Biblioteka | Zastosowanie | Instalacja |
|---|---|---|
| **Fyne** | Wieloplatformowy toolkit GUI | `go get fyne.io/fyne/v2` |
| **Raylib-go** | Framework do gier i multimediów | `go get github.com/gen2brain/raylib-go/raylib` |

> Obie biblioteki wymagają GCC (krok 4) do kompilacji przez CGO.

### ✅ Szybka lista kontrolna

```
[ ] VS Code zainstalowany
[ ] Oficjalna wtyczka Go (gopls) zainstalowana
[ ] Kompilator Go zainstalowany i dostępny w PATH
[ ] GCC – MSYS2 MinGW-w64 zainstalowany i dostępny w PATH
[ ] PowerShell 7 (Core) zainstalowany
[ ] Git zainstalowany
[ ] (Opcjonalnie) Fyne / Raylib-go dla projektów GUI
```

### Instalacja SunGo Project Manager
Wyszukaj **„SunGo Project Manager"** w panelu Rozszerzeń VS Code lub zainstaluj bezpośrednio z Marketplace:  
🔗 [SunGo Project Manager na VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=SunRiver-LotharTeaM.sungo-project-manager)

---