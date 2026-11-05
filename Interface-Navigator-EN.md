# SunGo Interface Satisfaction Navigator – Setup & Usage Guide

SunGo includes a built-in CodeLens that answers two questions right where you're reading the code: "which types implement this interface?" and "which interfaces does this type implement?"

Unlike the other SunGo Tools, this one isn't a panel you open — it works automatically, inline, above your Go type declarations.

No external tools required — this is a self-contained analyzer, same philosophy as Code Metrics.

---

## 📋 Step 1 – Just open a Go file

The moment you open any `.go` file in your project, SunGo scans your whole workspace in the background and adds small clickable labels (CodeLenses) directly above interfaces declared in the project and the types that implement them. There's nothing to configure or turn on.

---

## 🔬 Step 2 – Reading the CodeLenses

### Above an interface declaration

```go
🔎 3 implementations
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

Click it to see a list of every type in your project that satisfies this interface. With a single match, it jumps straight there; with several, you get a quick-pick list.

### Above a struct or named type declaration

```go
🧩 implements 2 interfaces
type File struct { ... }
```

Click it to see which interfaces this type satisfies, with the same jump / quick-pick behavior.

Only types and interfaces that actually have at least one method get a lens — a plain data struct with no methods can't implement anything, so it stays lens-free to avoid clutter. A type also needs to implement an interface declared in this project: a type that only satisfies a standard library interface (`error`, `fmt.Stringer`) gets no lens, and a project with no interfaces of its own shows no lenses at all.

Methods a struct gets by embedding another struct or an interface from this project are counted too.

---

## 🔁 Step 3 – Keeping the index fresh

The index is rebuilt automatically every time you **save** a `.go` file. If you've just done a large rename or refactor across many files without saving each one individually (e.g. a search-and-replace across the whole project), use the **🧩 Interface Navigator (Refresh)** entry in the SunGo Tools panel to force a full re-index.

After a refresh, a message and a frame under Gopher show what was found: the number of interfaces, implementing types and scanned `.go` files. The frame updates when you save a `.go` file, and you close it with ✕. If the project has no interfaces with methods, both tell you so instead of reporting success.

---

## ⚠️ Common Issues

**No lenses at all** – Lenses appear only above interfaces declared in the project and the types that implement them, so most files may have none. Run **Interface Navigator (Refresh)** and check the frame under Gopher: if it shows no interfaces, there is nothing to label. The file must also be inside the open project folder, and the VS Code setting `editor.codeLens` must be on.

**"No implementations found" on an interface I know has implementers** – Check that both the interface's method signatures and the implementing type's method signatures are written on a single line ending in `{` (standard `gofmt` style) — multi-line signatures aren't indexed in this version. Also double check the method signatures match *exactly*, including parameter and return types (not just names).

**"(≈ approx.)" next to an implementation count** – The interface embeds another interface that SunGo couldn't resolve locally (e.g. `io.Reader` from the standard library). SunGo still checks the methods it *can* see, but the count may be incomplete since it doesn't know the embedded interface's full method set.

**A lens shows a type that doesn't really implement the interface (or misses one that does)** – SunGo doesn't distinguish value-receiver vs. pointer-receiver method sets — it merges both together per type name. It also matches methods on **any type in the project sharing that method name**, without knowing which receiver they're actually attached to when names collide across types. This is an intentional trade-off to stay dependency-free; if you rely heavily on interface satisfaction checks, still run `go build`/`go vet` as the source of truth.

**Lenses don't update after I close and reopen VS Code** – They should appear again automatically the next time a Go file is opened; if not, use the manual **Interface Navigator (Refresh)** entry in SunGo Tools.

---

## 🧪 Example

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