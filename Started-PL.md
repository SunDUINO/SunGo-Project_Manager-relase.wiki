## 🚀 Getting Started / Pierwsze kroki

#### Przestrzeń Robocza (Workspace)
* **Pierwsze uruchomienie:** Podczas pierwszego startu wtyczki wybierz lub utwórz katalog główny swojej przestrzeni roboczej (Workspace).

* **Zarządzanie przestrzenią:** Przestrzeń roboczą możesz w każdej chwili zmienić z poziomu drzewa projektów — wystarczy kliknąć ikonę słoneczka SunGo na lewym pasku narzędzi VS Code (Activity Bar).

<img width="349" height="414" alt="Zrzut ekranu 2026-07-26 192549" src="https://github.com/user-attachments/assets/cfc30d79-56b2-477b-a9f4-ba80a02f6a11" />


####Struktura Projektu
Przy tworzeniu nowego projektu za pomocą SunGo Project Manager, kreator generuje przejrzystą, modułową strukturę katalogów:

```text
📁 MojProjektGo/
├── 📁 .vscode/
│   ├── launch.json          # Gotowa konfiguracja debuggera (Zero-config)
│   └── sungo_notes.md       # Automatyczny notatnik projektu i lista zadań
├── 📁 bin/                  # Katalog wyjściowy dla skompilowanych plików wykonywalnych
├── 📁 src/                  # Główny katalog kodu źródłowego
│   ├── main.go              # Główny plik wejściowy aplikacji (z unikalnym nagłówkiem)
│   └── main_test.go         # Plik testów jednostkowych (gotowość do TDD)
├── .gitignore               # Domyślne reguły dla repozytorium Git
├── go.mod                   # Plik modułu Go (znajduje się w korzeniu projektu)
└── README.md                # Dokumentacja projektu

```

#### Szybki Start

<img width="869" height="31" alt="Zrzut ekranu 2026-07-26 185758" src="https://github.com/user-attachments/assets/7ee6605a-40e6-4977-a9ec-c47f1c7700db" />


- **Utwórz projekt:** Kliknij SunGo Creator na dolnym pasku statusu (lub użyj dedykowanego przycisku na kontrolerze SunGO MacroPAD), podaj nazwę projektu i wybierz styl nagłówka.

<img width="413" height="558" alt="Zrzut ekranu 2026-07-26 192504" src="https://github.com/user-attachments/assets/f1c71e82-6fd9-4f3f-b166-1274e1819599" />


- **Uruchomienie (Run):** Kliknij Go RUN na pasku statusu (lub na SunGO MacroPAD I lub II), aby sprawnie wywołać swój program.

- **Debugowanie:** Wciśnij F5, aby uruchomić standardowy debugger Go (z wygenerowaną automatycznie konfiguracją launch.json).

- **Kompilacja:** Kliknij Go BUILD, aby wygenerować zoptymalizowany plik binarny w katalogu bin/ z usuniętymi symbolami debugowania (-s -w).

- **Notatki projektu:** Korzystaj z automatycznie stworzonego pliku .vscode/sungo_notes.md, aby zarządzać zadaniami, pomysłami oraz rejestrować ewentualne błędy.