# [PL] SunGo Skaner Niesprawdzonych Błędów – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany skaner, który znajduje wartości `err` po cichu porzucane — klasę błędu, której kompilator Go sam z siebie nie wyłapie.  
Dostęp przez wpis **🚨 Unchecked Error Scanner** w panelu SunGo Tools.

Nie wymaga żadnych zewnętrznych narzędzi — to samodzielny analizator, ta sama filozofia co Code Metrics.

---

## 📋 Krok 1 – Otwórz panel

Wystarczy kliknąć **Unchecked Error Scanner** w SunGo Tools; skanuje każdy plik `.go` w projekcie (pomijając `vendor/` i pliki `_test.go`) — bez potrzeby budowania.

---

## 🔬 Krok 2 – Odczytywanie wyników

Skaner szuka dwóch odrębnych wzorców:

### 🔴 Unchecked err (niesprawdzony err)

Każde przypisanie do zmiennej dosłownie nazwanej `err` jest śledzone w przód przez obejmującą ją funkcję. Jeśli zostanie **nadpisane kolejnym przypisaniem** zanim zostanie sprawdzone, albo funkcja **zakończy się bez jego użycia** — zostaje to zgłoszone. To ten podstępny przypadek, którego kompilator Go nie wyłapuje: dopóki `err` jest użyty *gdziekolwiek* w funkcji, kompilator jest zadowolony — nawet jeśli wynik jednego konkretnego wywołania został po cichu odrzucony po drodze.

### 🟡 Discarded call (odrzucone wywołanie)

Samodzielne wywołanie-instrukcja — `something()` bez żadnego przypisania — funkcji lub metody **zdefiniowanej w Twoim projekcie**, której ostatnia wartość zwracana to `error`. Wynik (w tym błąd) jest całkowicie odrzucany. Wywołania do pakietów zewnętrznych lub biblioteki standardowej nigdy nie są w ten sposób zgłaszane — SunGo zna dokładną sygnaturę tylko kodu, który widzi w Twoim projekcie, i nie zgaduje niczego więcej.

Kliknięcie dowolnego wyniku przenosi bezpośrednio do właściwej linii.