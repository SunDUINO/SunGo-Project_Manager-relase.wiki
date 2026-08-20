# [PL] SunGo Code Review – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel analizy statycznej, który uruchamia `go vet`, `staticcheck` i `golangci-lint` na Twoim projekcie i pokazuje połączone wyniki w jednym miejscu.  
Dostęp przez wpis **🔍 Code Review** w panelu SunGo Tools.

<img width="646" height="412" alt="Zrzut ekranu 2026-07-26 192715" src="https://github.com/user-attachments/assets/e9db633d-c6b0-48c9-bb0b-e1e503f07733" />

---

## 📋 Krok 1 – Zainstaluj narzędzia analizy (opcjonalne, ale zalecane)

`go vet` jest częścią samego Go, więc zawsze działa. `staticcheck` i `golangci-lint` to osobne narzędzia, których SunGo może użyć, jeśli są zainstalowane:

```bash
go install honnef.co/go/tools/cmd/staticcheck@latest
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
```

SunGo wykrywa, które narzędzia są dostępne w Twoim PATH i oferuje tylko te, które faktycznie może uruchomić — nie musisz mieć wszystkich trzech, ale im więcej masz, tym dokładniejszy przegląd.

---

## ▶️ Krok 2 – Wybierz narzędzia i uruchom

Wybierz, które z dostępnych narzędzi chcesz uruchomić w tym przebiegu, a następnie rozpocznij analizę. SunGo pokazuje na żywo output każdego narzędzia w miarę uruchamiania, więc widzisz postęp zamiast czekać na jeden połączony wynik na końcu.

---

## 🔬 Krok 3 – Odczytywanie wyników

Wyniki są grupowane po narzędziu i pliku, każdy z linią, której dotyczy problem, i własnym komunikatem narzędzia — kliknięcie przenosi bezpośrednio do oznaczonego kodu.

> 💡 `go vet` wychwytuje realne błędy poprawności (podejrzane formaty `Printf`, nieosiągalny kod, przypadkowe kopiowanie struktur). `staticcheck` i `golangci-lint` dodają do tego sprawdzenia stylu, wydajności i dobrych praktyk — traktuj wyniki vet jako priorytetowe.

---

## ⚠️ Częste problemy

**Narzędzie brakuje na liście** – Nie jest zainstalowane albo nie jest w PATH. Zainstaluj komendami powyżej i zrestartuj VS Code, żeby rozszerzenie zobaczyło zaktualizowany PATH.

**"staticcheck"/"golangci-lint" zachowuje się inaczej niż oczekiwano** – Oba respektują własne pliki konfiguracyjne (`staticcheck.conf`, `.golangci.yml`), jeśli są obecne w korzeniu projektu — sprawdź tam najpierw, jeśli jakaś reguła, której się spodziewałeś, nie zadziałała (albo odwrotnie).

**Przegląd trwa długo na dużym projekcie** – Zwłaszcza `golangci-lint` może być wolny przy pierwszym uruchomieniu, gdy buduje swój cache analizy; kolejne uruchomienia są zwykle dużo szybsze.

---
