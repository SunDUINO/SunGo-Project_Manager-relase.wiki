# [PL] SunGo Linux Packaging – Instrukcja instalacji i użytkowania

SunGo potrafi zamienić Twoją skompilowaną binarkę Go w prawdziwe, instalowalne paczki Linuksowe — `.deb`, `.rpm` i AppImage — bezpośrednio z poziomu edytora.  
Dostęp przez wpis **📦 Package for Linux** w panelu SunGo Tools.

> ⚠️ To narzędzie pojawia się wyłącznie przy buildzie **natywnym na hoście Linux**. Jeśli cross-kompilujesz target Linux z poziomu Windows, dostaniesz surową binarkę jak zwykle, ale bez pakowania — same narzędzia pakujące muszą uruchomić się na Linuksie.

---

## 📋 Krok 1 – Zbuduj projekt

Najpierw uruchom zwykły build (`go build` przez SunGo, jak zawsze). Pakowanie zawsze działa na Twoim **ostatnim udanym buildzie** — nie ma czego pakować, dopóki taki nie istnieje.

---

## 🧰 Krok 2 – Wymagane narzędzia

Pakowanie wymaga jednego, małego zewnętrznego narzędzia na format. SunGo nigdy nic nie instaluje systemowo ani nie pobiera binarnych plików po cichu w Twoim imieniu — jeśli narzędzia brakuje, zobaczysz dokładnie co uruchomić.

| Format | Narzędzie | Jak zainstalować |
|--------|-----------|-------------------|
| `.deb` / `.rpm` | [`nfpm`](https://nfpm.goreleaser.com) | `go install github.com/goreleaser/nfpm/v2/cmd/nfpm@latest` — wykorzystuje ten sam toolchain Go, który już masz do budowania projektów SunGo. |
| AppImage | [`appimagetool`](https://github.com/AppImage/appimagetool) | Pobierz plik AppImage ze [strony releases](https://github.com/AppImage/appimagetool/releases), następnie `chmod +x appimagetool-*.AppImage` i umieść go gdzieś na swojej ścieżce `PATH` (np. `/usr/local/bin`). |

Jeśli zaznaczysz format, którego narzędzia nie znaleziono, SunGo pokaże dialog z dokładną komendą (i przyciskiem **Run in Terminal** dla `nfpm`) albo bezpośrednim linkiem do strony releases (dla `appimagetool`). Ten format jest pomijany w bieżącym przebiegu — reszta zaznaczonych formatów buduje się normalnie.

> 💡 Status narzędzi możesz sprawdzić w dowolnej chwili w **Dashboard → Installed Tools → 🐧 Linux Packaging** (tylko na Linuksie).

---

## 🔬 Krok 3 – Wybierz formaty

Otwórz **Package for Linux** i zaznacz dowolną kombinację `.deb`, `.rpm` i AppImage. Enter buduje zaznaczone formaty, Esc anuluje.

- **`.deb` / `.rpm`** — budowane przez `nfpm`. Metadane paczki (nazwa, wersja, maintainer, opis) generowane są automatycznie:
  * **Nazwa** — z linii `module` w `go.mod`.
  * **Wersja** — ta sama wersja, której SunGo już używa przy nazywaniu binarki.
  * **Maintainer / Homepage / Opis** — z pól `author`, `homepage` i `description` w Twoim `package.json`, jeśli są obecne.
- **AppImage** — budowany przez `appimagetool`. SunGo samodzielnie składa strukturę `AppDir` (binarka, launcher `AppRun`, wpis `.desktop` oraz ikona).

### 🖼️ Ikona AppImage

SunGo dobiera ikonę AppImage automatycznie, sprawdzając kolejno te lokalizacje — bez żadnej konfiguracji dla większości projektów:

1. **Ustawienie `sungo.package.iconPath`**, jeśli je ustawiłeś (ścieżka względna do folderu projektu albo absolutna).
2. **Konwencjonalny plik w Twoim projekcie** — wygrywa pierwszy znaleziony: `icon.png`, `media/icon.png`, `assets/icon.png` albo `.sungo/icon.png`.
3. **Ikona samego SunGo** — używana tylko jako ostateczność, żeby pakowanie nigdy nie zawiodło z powodu brakującej ikony.

W praktyce oznacza to: jeśli Twój projekt ma już (albo dodasz) `media/icon.png`, Twój AppImage automatycznie dostanie Twoją ikonę, bez żadnej konfiguracji. Po `sungo.package.iconPath` sięgaj tylko, gdy chcesz użyć ikony spoza tych konwencjonalnych lokalizacji.

---

## 📦 Gdzie lądują paczki

Każda zbudowana paczka trafia do tego samego folderu **`bin/`**, którego używają Wasze zwykłe buildy — bez osobnego katalogu wyjściowego do szukania. `.deb`, `.rpm` i `.AppImage` z tego samego przebiegu siedzą tuż obok skompilowanej binarki.

---

## ⚙️ Ustawianie domyślnego wyboru

**SunGo – Linux Packaging › Default Formats** (`sungo.package.linuxDefaultFormats`) pozwala z góry zaznaczyć zwykle używane formaty, dzięki czemu picker otwiera się gotowy do użycia — wystarczy Enter bez dotykania żadnego checkboxa, jeśli zawsze pakujesz w ten sam sposób.

```json
"sungo.package.linuxDefaultFormats": ["deb", "rpm"]
```

---

## ⚠️ Częste problemy

**"Some formats failed" po zbudowaniu** – Otwórz powiadomienie po szczegóły; każdy format zawodzi niezależnie, więc problem z `.rpm` nie zatrzyma udanego zbudowania `.deb` czy AppImage.

**Narzędzie niewykryte mimo że właśnie je zainstalowałem** – Upewnij się, że lokalizacja instalacji faktycznie jest na `PATH` Twojego shella, i że otworzyłeś *nowy* terminal VS Code (albo przeładowałeś okno) po instalacji — już otwarty terminal nie złapie zmiany `PATH` zrobionej poza nim.

**Build AppImage kończy się błędem związanym z FUSE** – Niektóre minimalne/skonteneryzowane środowiska Linux nie mają dostępnego FUSE, którego `appimagetool` może potrzebować w runtime. Sprawdź dokumentację swojej dystrybucji jak włączyć FUSE, albo uruchom w środowisku desktopowym, gdzie zwykle jest już obecne.

**Package for Linux nie pojawia się w panelu Tools** – To narzędzie jest celowo ukryte poza natywnymi buildami Linux. Jeśli jesteś na Linuksie i nadal go nie widzisz, upewnij się, że nie cross-kompilujesz (sprawdź ustawienie `sungo.build.targetOS`).
