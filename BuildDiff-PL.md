---

# [PL] SunGo Build Diff & Timeline – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany panel porównywania buildów: za każdym razem, gdy budujesz projekt, zapisywana jest migawka Twojej binarki, dzięki czemu możesz porównać dowolne dwa buildy obok siebie i zobaczyć dokładnie, co się zmieniło.  
Dostęp przez wpis **📊 Build Diff** w panelu SunGo Tools.

<img width="1273" height="719" alt="Zrzut ekranu 2026-07-26 192757" src="https://github.com/user-attachments/assets/4ec3c2f0-5e57-496f-aa89-7b117987bee9" />

---

## 📋 Krok 1 – Zbuduj projekt kilka razy

Każdy build uruchomiony przez SunGo jest przechwytywany jako migawka (rozmiar oraz podział na symbole) i dodawany do trwałej historii — nic nie trzeba konfigurować, po prostu narasta w miarę pracy.

> 💡 Porównanie staje się użyteczne dopiero przy co najmniej dwóch migawkach. Zbuduj raz, wprowadź jakieś zmiany, zbuduj ponownie, a potem otwórz panel.

---

## 🔬 Krok 2 – Porównaj dwa buildy

Wybierz dwie dowolne wcześniejsze migawki i porównaj je. Zobaczysz:

| Sygnał | Znaczenie |
|--------|-----------|
| ▲ grew | Ta część binarki urosła między dwoma buildami |
| ▼ shrunk | Ta część zmalała |
| + added | Obecne tylko w nowszym buildzie |
| – removed | Obecne tylko w starszym buildzie, zniknęło w nowszym |

To najszybszy sposób, żeby odpowiedzieć na pytanie "dlaczego moja binarka nagle urosła?" po dodaniu zależności albo refaktoryzacji — zamiast zgadywać, widzisz dokładnie które symbole się zmieniły.

---

## 🕐 Historia (Timeline)

Bieżąca historia każdej migawki builda — rozmiar i czas — dzięki czemu widać trend (stopniowy wzrost, nagły skok) jeszcze przed konkretnym porównaniem dwóch buildów.

---

## ⚠️ Częste problemy

**Tylko jeden wpis w historii** – Potrzebujesz co najmniej dwóch buildów, żeby porównanie miało z czym porównywać. Buduj dalej w miarę pracy.

**Zależność pokazuje się jako "added", której nie dodałem świadomie** – Zależności tranzytywne też się liczą — mała, bezpośrednia zależność może po cichu ciągnąć za sobą dużo większą. Sprawdź `go mod graph` albo narzędzie Dependency Graph, żeby zobaczyć pełny łańcuch.

**Historia rośnie duża przy długim życiu projektu** – Migawki są automatycznie limitowane, żeby plik historii nie rósł bez ograniczeń; starsze wpisy są usuwane w miarę dodawania nowych.

---
