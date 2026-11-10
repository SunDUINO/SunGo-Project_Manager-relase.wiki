# [PL] SunGo Zdalny build przez SSH – Instrukcja konfiguracji i użytkowania

SunGo potrafi zbudować projekt na innym komputerze przez SSH i skopiować gotową binarkę z powrotem do projektu — bez wychodzenia z VS Code. Kierunek zależy od komputera, na którym działa VS Code:

| VS Code działa na | Host budujący | Binarka trafia do |
|-------------------|---------------|-------------------|
| **Windows** | **Linux** | `bin/linux/<projekt>` |
| **Linux** (lub macOS) | **Windows** | `bin/windows/<projekt>.exe` |

> 💡 To najlepsza droga dla projektów z CGO / GUI (Ebitengine, Fyne, raylib, webview…), których nie da się skompilować skrośnie. Projekty w czystym Go zwykle da się skompilować skrośnie lokalnie zwykłym buildem SunGo (`sungo.build.targetOS`).

---

## ☑️ Krok 1 – Włączenie

Otwórz ustawienia (Ctrl+,), sekcję **SunGo – Remote Build (SSH)**, i zaznacz **Enabled**. Dopiero wtedy narzędzie pojawia się w SunGo Tools jako **Zdalny build (SSH → Linux)** albo **Zdalny build (SSH → Windows)**, a jego komendy w palecie komend. **Target OS** (`auto` / `linux` / `windows`) pozwala wymusić kierunek — `auto` działa według tabeli powyżej.

Narzędzie otwiera małe menu: **Zbuduj na Linux/Windows**, **Zbuduj na innym hoście…** (przy więcej niż jednym hoście), **Sprawdź połączenie** i **Ustawienia…**.

---

## 📋 Krok 2 – Przygotowanie hosta budującego (jednorazowo)

**Wspólne:** SunGo używa systemowego `ssh` z `-o BatchMode=yes`, więc nigdy nie pyta o hasła ani ich nie zapisuje — logowanie kluczem musi działać **bez pytania o hasło**:

```bash
ssh user@192.168.0.10 echo ok
```

Raz zaakceptuj klucz hosta w tym terminalu.

### 🐧 Host Linux

* Klucz publiczny w `~/.ssh/authorized_keys` na hoście.
* Go (np. w `/usr/local/go`), `gcc`, `pkg-config` i pakiety `-dev`, których potrzebuje projekt (X11/GL dla Ebitengine, GTK/WebKit dla webview…).

### 🪟 Host Windows

* **Serwer OpenSSH**: *Ustawienia → System → Funkcje opcjonalne → Dodaj funkcję → Serwer OpenSSH*, potem uruchom usługę **OpenSSH SSH Server** (`sshd`) i ustaw ją na *Automatycznie*. W razie potrzeby odblokuj port 22 w zaporze.
* **Gdzie trafia klucz:** dla zwykłego konta `C:\Users\<użytkownik>\.ssh\authorized_keys`; dla konta z grupy **Administratorzy** `C:\ProgramData\ssh\administrators_authorized_keys` (plik musi być dostępny tylko dla Administratorów i SYSTEM). To najczęstsza przyczyna `Permission denied`.
* Go dla Windows (domyślnie `C:\Program Files\Go\bin`). `tar.exe` i PowerShell są częścią Windows 10/11. Dla projektów z CGO także kompilator C (np. `gcc` z MSYS2 / MinGW-w64) w `PATH` hosta.
* SunGo uruchamia skrypty PowerShell jako `-EncodedCommand`, więc nie ma znaczenia, czy domyślną powłoką sshd jest `cmd.exe`, czy PowerShell.

---

## ⚙️ Krok 3 – Ustawienia (Ctrl+,)

Gdy host nie jest jeszcze ustawiony, pierwszy build sam otwiera ustawienia z filtrem `@ext:SunRiver-LotharTeaM.sungo-project-manager remoteBuild`. To samo robią **Ustawienia…** w menu.

> 🔒 **Prywatność:** ustawienia połączenia mają scope `machine` — są zapisywane **wyłącznie w ustawieniach użytkownika VS Code na tym komputerze**. Nigdy nie trafiają do folderu `.vscode/` projektu (więc nie wylądują w repozytorium), a samo rozszerzenie zawiera pusty host.

| Ustawienie | Znaczenie |
|------------|-----------|
| **Enabled** | Włącza/wyłącza całe narzędzie. |
| **Target OS** | `auto` (Windows → host Linux, Linux → host Windows), `linux` albo `windows`. |
| **Host** | Adres IP lub nazwa hosta budującego (np. `192.168.0.10`). |
| **User** | Nazwa użytkownika SSH (logowanie kluczem). |
| **Port** | Port SSH, domyślnie 22. |
| **Remote Dir** | Folder budowania na hoście, domyślnie `~/build/${project}` (`${project}` = nazwa folderu projektu, `~` = katalog domowy na hoście — także na Windows). |
| **Go Bin** | Folder z programem `go`. Puste = `/usr/local/go/bin` (Linux) albo `C:\Program Files\Go\bin` (Windows). Potrzebne, bo nieinteraktywne ssh nie czyta profilu logowania. |
| **Go Toolchain** | `GOTOOLCHAIN` na hoście. `auto` pozwala Go pobrać wersję wymaganą przez `go.mod`. |
| **Webkit Shim** | *Tylko host Linux, domyślnie włączone.* Dla `webview_go`, który pyta pkg-config o `webkit2gtk-4.0` — Debian 13 / Ubuntu 24.04+ już go nie mają. Gdy host ma `4.1`, a nie ma `4.0`, SunGo tworzy małe pliki `.pc` w `~/.cache/sungo/pkgconfig` wskazujące na `4.1`; na dystrybucjach, które mają `4.0`, nic nie zmienia. |
| **Run Vet** | Najpierw `go vet ./...` (tylko raport, nigdy nie przerywa buildu). |
| **Pack Tar Gz** | *Tylko host Linux.* Pobieraj też `<projekt>_linux_<arch>.tar.gz`, który zachowuje bit wykonywalności. |
| **Linux Output** | *Tylko host Linux.* `binary` (sama binarka), `appimage` (AppImage z ikoną i `.desktop`; wymaga `appimagetool` na hoście) albo `bundle` (tar.gz z programem, ikoną, `.desktop` i `install.sh`, który dodaje go do menu). Binarka linuksowa nie może mieć ikony jak `.exe`; ikona pochodzi z **Package › Icon Path** albo `media/icon.png`. |
| **Package** | Co budować (`auto` = `./src`, jeśli projekt ma folder `src`, w przeciwnym razie `.`). |
| **Exclude** | Wpisy najwyższego poziomu, które nie są wysyłane (domyślnie `bin`, `media`, `.git`, `.vscode`, `.sungo`, `node_modules`, `*.md`). |

Działają też ustawienia zwykłego buildu: `sungo.build.optimizeBinary` dodaje `-ldflags "-s -w"`, a na hoście Windows `sungo.build.hideConsoleWindow` dodaje `-H=windowsgui`.

**Sprawdź połączenie** testuje logowanie kluczem i `go version` na hoście.

**Więcej hostów budujących?** Dopisz kolejne do `sungo.remoteBuild.hosts` w `settings.json` użytkownika (pola `host`, `user`, `port`, `remoteDir`, `goBin`, `goToolchain`, `webkitShim`, opcjonalnie `name`). SunGo zapyta wtedy, którego hosta użyć, i zapamięta wybór per workspace; **Zbuduj na innym hoście…** pyta zawsze.

---

## 🚀 Krok 4 – Build

Uruchom **Zbuduj na Linux/Windows**. W panelu Output **SunGo: Remote Build** zobaczysz:

1. **Wysyłanie źródeł** – lokalny `tar czf -` przesyłany strumieniem do `tar xzf -` na hoście. Pliki usunięte lokalnie znikają też na hoście (SunGo pamięta, co wysłał, w `.sungo_entries`). Cache buildów Go na hoście zostaje, więc kolejne buildy są szybkie.
2. **`go vet ./...` i `go build -v`** – wynik na żywo. Zdalne ścieżki (`src/main.go:12:3`, `C:\…\src\main.go:12:3`) są zamieniane na lokalne pliki, więc każdy błąd jest klikalny i pojawia się też w panelu **Problems**. `-v` pokazuje aktualnie kompilowany pakiet.
3. **Pobieranie binarki** – do `bin/linux/<projekt>_v<wersja>` albo `bin/windows/<projekt>_v<wersja>.exe` (wersja z `src/main.go`, jak przy zwykłym buildzie; bez niej po prostu `<projekt>`) (folder jest tworzony w razie potrzeby). Rozmiar jest porównywany z plikiem na hoście.

> ⏳ **Postęp:** powiadomienie pokazuje bieżący etap i ma przycisk **Anuluj**; spinner na pasku stanu (`Remote: <projekt> — …`) pokazuje etap także po zamknięciu powiadomienia — kliknięcie otwiera wynik. Na koniec przez kilka sekund widać ✓ lub ✗.

> ℹ️ **Bit wykonywalności (binarka linuksowa na Windows):** NTFS nie przechowuje uniksowej flagi `+x`. Po skopiowaniu samego pliku na Linuksa wykonaj `chmod +x <projekt>` — albo włącz **Pack Tar Gz** i użyj `.tar.gz`, który ją zachowuje.

---

## 📱 Krok 5 – APK Androida (host Linux)

Projekty z projektem Gradle w `android/` mają w SunGo Tools osobny przycisk **Zdalny build (SSH → Android)**, obok **Zdalny build (SSH → Linux)** — jedno kliknięcie uruchamia build APK (także komenda **SunGo: Zdalny build — APK Androida (SSH → Linux)**).

1. SunGo wysyła źródła jak przy zwykłym zdalnym buildzie (razem z `android/`).
2. Na hoście uruchamia skrypt projektu przez `bash` — domyślnie pierwszy z `build_android.sh`, `android/build.sh`, `build.sh`. Bez `chmod +x`; windowsowe końce linii w kopii na hoście są najpierw poprawiane. `ANDROID_HOME` domyślnie = **Android: Sdk** (`~/Android/Sdk`), Go i `platform-tools` są dodawane do `PATH`.
3. Najnowszy `.apk` zbudowany w tym przebiegu (kopia, którą skrypt położył w `bin/`, a jeśli jej nie ma — wyjście Gradle `outputs/apk`) jest pobierany do **`bin/android/`** — np. `bin/android/SunGopher_AI-android_v01.11.00.apk`.
4. **Zainstaluj (adb)** instaluje go na telefonie podłączonym do tego komputera i uruchamia aplikację.

Cache i wrapper Gradle (`android/.gradle`, `android/build`, `android/app/build`, `gradlew`, `gradle/`) zostają na hoście między buildami. Postęp pokazuje etapy `>> …` ze skryptu i taski Gradle; błędy Go / Kotlin / Java są klikalne.

| Ustawienie | Znaczenie |
|------------|-----------|
| **Android: Command** | `auto` (wykrywanie skryptu) albo własny skrypt / polecenie, np. `cd android && ./gradlew assembleRelease`. |
| **Android: Sdk** | Folder Android SDK na hoście, używany, gdy host nie ustawia `ANDROID_HOME`. |
| **Android: Adb** | Ścieżka do `adb` na tym komputerze (puste = `adb` z `PATH`). |
| **Android: Install After Build** | Po udanym buildzie automatycznie zainstaluj i uruchom aplikację. |

Telefon musi mieć włączone **debugowanie USB**. Wymagania na hoście: JDK 17+, Android SDK (`platforms`, `build-tools`, `platform-tools`), Go.

---

## 🩺 Rozwiązywanie problemów

| Komunikat | Przyczyna / rozwiązanie |
|-----------|-------------------------|
| `Zdalny build jest wyłączony` | Zaznacz **Remote Build › Enabled** w ustawieniach. |
| `Permission denied (publickey…)` | Logowanie kluczem nie działa — patrz Krok 2. Host Windows + konto administratora: klucz w `C:\ProgramData\ssh\administrators_authorized_keys`. |
| `Connection refused` / timeout | Host Windows: czy usługa `sshd` działa i port 22 jest odblokowany w zaporze? |
| `Host key verification failed` | Uruchom raz `ssh user@host` w terminalu i zaakceptuj klucz hosta. |
| `'go' not found on the host` | Ustaw **Go Bin** na folder z programem `go`. |
| `Package webkit2gtk-4.0 was not found` | Host Linux: **Webkit Shim** musi być włączony (domyślnie jest). Jeśli jest, a błąd zostaje, na hoście brakuje pakietu deweloperskiego WebKitGTK: `sudo apt install libwebkit2gtk-4.1-dev`. |
