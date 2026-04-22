SunGo – Przewodnik Cross-Compilation z CGO

SunGo obsługuje cross-compilation przez ustawienia `sungo.build.targetOS` i `sungo.build.targetArch`.  
Dla projektów w czystym Go (bez CGO) działa od razu po zmianie ustawienia. Dla projektów z bibliotekami CGO (Raylib, Fyne, Qt, SDL2…) wymagany jest cross-compiler toolchain.

> ⚠️ **Uwaga:** SunGo automatycznie wykrywa użycie CGO i blokuje cross-compilation z informacyjnym komunikatem gdy toolchain nie jest dostępny.

---

## 🟦 Czyste Go (bez CGO)

Biblioteki takie jak **Ebiten**, `net/http`, `encoding/json` i biblioteka standardowa Go **nie wymagają** CGO.  
Cross-compilation działa po zmianie ustawienia – bez żadnych dodatkowych narzędzi.

| Docelowy system | Działa od razu |
|-----------------|---------------|
| Windows         | ✅ |
| Linux           | ✅ |
| macOS           | ✅ |

---

## 🟧 Biblioteki CGO

| Biblioteka | Wymaga CGO |
|------------|-----------|
| Raylib (`gen2brain/raylib-go`) | ✅ |
| Fyne (`fyne.io/fyne`) | ✅ |
| Qt (`therecipe/qt`) | ✅ |
| SDL2 (`go-sdl2`) | ✅ |
| OpenGL / GLFW (`go-gl`) | ✅ |
| SQLite (`mattn/go-sqlite3`) | ✅ |
| GTK3 (`gotk3`) | ✅ |
| Ebiten (`hajimehoshi/ebiten`) | ❌ czyste Go |

---

## 🐧 Linux → 🪟 Windows

Zainstaluj cross-compiler MinGW-w64:

```bash
# Ubuntu / Debian
sudo apt install mingw-w64

# Arch Linux
sudo pacman -S mingw-w64-gcc

# Fedora
sudo dnf install mingw64-gcc
```

Ustawienia w SunGo:
```
sungo.build.targetOS   = windows
sungo.build.targetArch = amd64
```

Ręczne wywołanie:
```bash
CC=x86_64-w64-mingw32-gcc CGO_ENABLED=1 GOOS=windows GOARCH=amd64 \
  go build -o bin/cross/MyApp_windows_amd64.exe ./src/main.go
```

---

## 🐧 Linux → 🍎 macOS

Cross-compilation na macOS z CGO wymaga **osxcross** i **macOS SDK**.  
Użycie SDK jest prawnie ograniczone – może być stosowane wyłącznie na sprzęcie Apple.

### Kroki (zaawansowane):

1. Pobierz macOS SDK (z maszyny macOS lub Xcode):
```bash
# Na maszynie macOS:
xcodebuild -showsdks
# Skopiuj /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk
```

2. Zbuduj osxcross:
```bash
git clone https://github.com/tpoechtrager/osxcross
cd osxcross
# Umieść MacOSX.sdk.tar.xz w tarballs/
./build.sh
```

3. Kompiluj:
```bash
PATH="$PATH:/path/to/osxcross/target/bin" \
CC=o64-clang CGO_ENABLED=1 GOOS=darwin GOARCH=amd64 \
  go build -o bin/cross/MyApp_darwin_amd64 ./src/main.go
```

> ⚠️ Konfiguracja jest skomplikowana. Dla celów macOS zalecane jest budowanie natywnie na maszynie macOS.

---

## 🪟 Windows → 🐧 Linux

**Opcja A – WSL2 (zalecane):**

1. Zainstaluj WSL2 z Ubuntu:
```powershell
wsl --install
```

2. Wewnątrz WSL2:
```bash
sudo apt install gcc
```

3. Kompiluj wewnątrz WSL2:
```bash
CGO_ENABLED=1 GOOS=linux GOARCH=amd64 \
  go build -o bin/cross/MyApp_linux_amd64 ./src/main.go
```

**Opcja B – Linux sysroot (zaawansowane):**  
Wymaga konfiguracji Linux sysroot i cross GCC – niezalecane dla większości użytkowników.

---

## 🪟 Windows → 🍎 macOS

Cross-compilation na macOS z Windows z CGO **nie jest wspierana** bez:
- macOS SDK (prawnie ograniczone do sprzętu Apple)
- osxcross zbudowanego na hoście Linux/macOS

> ✅ **Zalecane:** Użyj maszyny macOS lub runnera CI z macOS (GitHub Actions `macos-latest`) do natywnego budowania binarek macOS.

---

## 🍎 macOS → 🪟 Windows

Zainstaluj MinGW przez Homebrew:

```bash
brew install mingw-w64
```

Kompiluj:
```bash
CC=x86_64-w64-mingw32-gcc CGO_ENABLED=1 GOOS=windows GOARCH=amd64 \
  go build -o bin/cross/MyApp_windows_amd64.exe ./src/main.go
```

---

## 🍎 macOS → 🐧 Linux

Wymaga Linux cross-compilera. Zainstaluj przez Homebrew:

```bash
brew install FiloSottile/musl-cross/musl-cross
```

Kompiluj:
```bash
CC=x86_64-linux-musl-gcc CGO_ENABLED=1 GOOS=linux GOARCH=amd64 \
  go build -o bin/cross/MyApp_linux_amd64 ./src/main.go
```

---

## 💡 GitHub Actions – zalecane dla binarek macOS

Jeśli potrzebujesz binarek macOS bez Maca, użyj GitHub Actions:

```yaml
jobs:
  build-macos:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: go build -o bin/MyApp_darwin_amd64 ./src/main.go
```
