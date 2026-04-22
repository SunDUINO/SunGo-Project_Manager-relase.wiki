# SunGo Project Manager 
to kompleksowe rozszerzenie dla Visual Studio Code, które wspiera pełny cykl życia projektu w języku Go 
– od błyskawicznego tworzenia struktury, przez budowanie i testowanie, aż po zaawansowaną analizę wydajności. 
Zostało stworzone z myślą o wygodzie i porządku w kodzie.

![SunGo Demo](https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/06be103/0d1f4b0/5e6c00051b6d3d97748d476b36fb2910.gif)

> 💡 **Master Tips** Wtyczka SunGo działa w 100% samodzielnie. Fizyczny kontroler SunGO PAD to opcjonalny dodatek dla entuzjastów elektroniki i tactile feedbacku.

### Filozofia Projektu
> **"SunGo powstało, aby wprowadzić porządek do procesu tworzenia aplikacji w języku Go. Wierzę, że przejrzysta struktura projektu i zoptymalizowane pliki binarne są fundamentem profesjonalnego oprogramowania."**

#### ⚡ Wygoda w stylu JetBrains
SunGo dąży do przeniesienia komfortu znanego z płatnych środowisk (IDE) do lekkiego edytora VS Code:
* **Debugowanie bez konfiguracji:** Automatycznie generuje i aktualizuje plik `launch.json`. Zapomnij o ręcznym wpisywaniu ścieżek, by uruchomić debugger.
* **Inteligentny kontekst:** Wszystkie akcje specyficzne dla Go (Build, Run, Test, Sign) są tam, gdzie ich potrzebujesz — na pasku statusu, nad edytorem i w menu pod prawym przyciskiem.
* **Automatyczne porządki:** Od `go mod tidy` po czyszczenie folderu `/bin`, SunGo zajmuje się powtarzalnymi zadaniami, pozwalając Ci skupić się na samym kodzie.
- **Analiza Rozmiaru Binarki** – Inteligentny licznik na pasku stanu, który porównuje wagę Twojego pliku `.exe` z poprzednim buildem. Od razu widzisz efekty optymalizacji.

---

### 🌟 Dlaczego SunGo? (Gopher Rules)
* **Binarna Tożsamość:** Każdy plik `main.go` otrzymuje unikalny nagłówek projektu zakodowany binarnie. Twój kod, Twój cyfrowy podpis.
* **Wydajność Przede Wszystkim:** Automatycznie stosuje flagi linkera `-s -w`, usuwając zbędne dane debugowania – Twoje binarki są do 40% mniejsze.
* **Debugowanie bez Konfiguracji:** Automatycznie generuje `launch.json`. Zapomnij o ręcznym ustawianiu ścieżek, by zacząć debugować.
* **Gotowość do Testów (TDD):** Każdy projekt startuje z wygenerowanym plikiem `main_test.go`. Nie tylko pisz kod – od razu go sprawdzaj.

![Wersja Marketplace](https://img.shields.io/visual-studio-marketplace/v/SunRiver-LotharTeaM.sungo-project-manager?label=wersja&color=orange)