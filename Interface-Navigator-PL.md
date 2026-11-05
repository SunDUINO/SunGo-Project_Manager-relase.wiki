# SunGo Nawigator Zgodności Interfejsów – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowany CodeLens, który odpowiada na dwa pytania dokładnie tam, gdzie czytasz kod: "które typy implementują ten interfejs?" i "jakie interfejsy implementuje ten typ?"

W przeciwieństwie do pozostałych narzędzi SunGo Tools, to nie jest panel, który się otwiera — działa automatycznie, w tekście, nad deklaracjami typów Go.

Nie wymaga żadnych zewnętrznych narzędzi — to samodzielny analizator, ta sama filozofia co Code Metrics.

---

## 📋 Krok 1 – Po prostu otwórz plik Go

W momencie otwarcia dowolnego pliku `.go` w projekcie, SunGo skanuje w tle cały workspace i dodaje małe klikalne etykiety (CodeLensy) bezpośrednio nad interfejsami zadeklarowanymi w projekcie i typami, które je implementują. Nie trzeba niczego konfigurować ani włączać.

---

## 🔬 Krok 2 – Odczytywanie CodeLensów

### Nad deklaracją interfejsu

```go
🔎 3 implementations
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

Kliknięcie pokazuje listę wszystkich typów w projekcie, które spełniają ten interfejs. Przy jednym dopasowaniu następuje bezpośrednie przejście; przy kilku pojawia się lista szybkiego wyboru.

### Nad deklaracją structa lub nazwanego typu

```go
🧩 implements 2 interfaces
type File struct { ... }
```

Kliknięcie pokazuje, które interfejsy ten typ spełnia, z tym samym zachowaniem przejścia / szybkiego wyboru.

Lens pojawia się tylko przy typach i interfejsach, które mają co najmniej jedną metodę — zwykły struct z danymi bez metod nie może niczego implementować, więc pozostaje bez lensa, żeby nie zaśmiecać widoku. Typ musi też implementować interfejs zadeklarowany w tym projekcie: typ, który spełnia tylko interfejs z biblioteki standardowej (`error`, `fmt.Stringer`), nie dostaje lensa, a projekt bez własnych interfejsów nie pokazuje żadnych lensów.

Liczą się też metody, które struct dostaje przez osadzenie innego structa lub interfejsu z tego projektu.

---

## 🔁 Krok 3 – Odświeżanie indeksu

Indeks jest automatycznie przebudowywany za każdym razem, gdy **zapisujesz** plik `.go`. Jeśli właśnie wykonałeś duże przemianowanie lub refaktoring w wielu plikach bez zapisywania każdego z osobna (np. znajdź-i-zamień w całym projekcie), użyj wpisu **🧩 Interface Navigator (Refresh)** w panelu SunGo Tools, żeby wymusić pełne przeindeksowanie.

Po odświeżeniu dymek i ramka pod Gopherem pokazują, co znaleziono: liczbę interfejsów, typów implementujących i sprawdzonych plików `.go`. Ramka aktualizuje się przy zapisie pliku `.go`, a zamykasz ją przyciskiem ✕. Gdy w projekcie nie ma interfejsów z metodami, oba o tym informują, zamiast zgłaszać sukces.

---

## ⚠️ Częste problemy

**Nie widać żadnych lensów** – Lensy pojawiają się tylko nad interfejsami zadeklarowanymi w projekcie i nad typami, które je implementują, więc w większości plików może ich nie być. Użyj **Interface Navigator (Refresh)** i sprawdź ramkę pod Gopherem: jeśli nie pokazuje interfejsów, nie ma czego oznaczać. Plik musi też leżeć w otwartym folderze projektu, a ustawienie VS Code `editor.codeLens` musi być włączone.

**"No implementations found" przy interfejsie, o którym wiem, że ma implementacje** – Sprawdź, czy zarówno sygnatury metod interfejsu, jak i sygnatury metod implementującego typu, są zapisane w jednej linii kończącej się na `{` (standardowy styl `gofmt`) — sygnatury rozbite na kilka linii nie są indeksowane w tej wersji. Sprawdź też, czy sygnatury metod pasują *dokładnie*, łącznie z typami parametrów i wartości zwracanych (nie tylko nazwami).

**"(≈ approx.)" przy liczbie implementacji** – Interfejs osadza inny interfejs, którego SunGo nie potrafił rozwiązać lokalnie (np. `io.Reader` z biblioteki standardowej). SunGo nadal sprawdza metody, które *widzi*, ale liczba może być niepełna, bo nie zna pełnego zestawu metod osadzonego interfejsu.

**Lens pokazuje typ, który tak naprawdę nie implementuje interfejsu (albo pomija taki, który implementuje)** – SunGo nie rozróżnia zestawu metod odbiornika wartościowego od wskaźnikowego — łączy oba dla danej nazwy typu. Dopasowuje też metody na **dowolnym typie w projekcie dzielącym tę nazwę metody**, nie wiedząc, do którego odbiornika faktycznie należą, gdy nazwy się powtarzają między typami. To celowy kompromis, żeby zostać bez zależności zewnętrznych; jeśli mocno polegasz na sprawdzaniu zgodności interfejsów, nadal traktuj `go build`/`go vet` jako źródło prawdy.

**Lensy nie aktualizują się po zamknięciu i ponownym otwarciu VS Code** – Powinny pojawić się ponownie automatycznie przy następnym otwarciu pliku Go; jeśli nie, użyj ręcznego wpisu **Interface Navigator (Refresh)** w SunGo Tools.

---

## 🧪 Przykład

```go

//EN
//This code demonstrates how the Interface Navigator tool works. It includes examples of 
//types and their respective implementations. 

//PL
//Ten kod pozwala zobrazować działanie narzędzia Interface Navigator. 
//Zawiera praktyczne przykłady typów oraz odpowiadających im implementacji.

package main

import (
	"fmt"
	"math"
)

// Shape is implemented by anything that can report its area and perimeter.
type Shape interface {
	Area() float64
	Perimeter() float64
}

// Named is implemented by anything that has a name.
type Named interface {
	Name() string
}

// NamedShape embeds both Shape and Named — a type must satisfy all three
// methods (Area, Perimeter, Name) to implement it.
type NamedShape interface {
	Shape
	Named
}

type Circle struct {
	Radius float64
}

func (c Circle) Area() float64      { return math.Pi * c.Radius * c.Radius }
func (c Circle) Perimeter() float64 { return 2 * math.Pi * c.Radius }
func (c Circle) Name() string       { return "circle" }

type Square struct {
	Side float64
}

func (s Square) Area() float64      { return s.Side * s.Side }
func (s Square) Perimeter() float64 { return 4 * s.Side }

type Logger struct {
	Prefix string
}

func (l Logger) Name() string { return l.Prefix }

func main() {
	fmt.Println("Circle area:", Circle{Radius: 2}.Area())
	fmt.Println("Square area:", Square{Side: 3}.Area())
	fmt.Println("Logger name:", Logger{Prefix: "app"}.Name())
}

```