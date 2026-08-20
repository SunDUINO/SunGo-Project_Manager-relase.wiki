# [PL] SunGo Publish Any File to Any Repo – Instrukcja instalacji i użytkowania

SunGo zawiera wbudowane narzędzie do publikowania dowolnego pliku (lub zestawu plików) z Twojego projektu bezpośrednio do repozytorium Git — bez opuszczania VS Code i bez terminala.  
Dostęp przez wpis **🚀 Publish Any File to Any Repo** w panelu SunGo Tools.

---

## 📋 Krok 1 – Ustaw repozytorium docelowe

Wpisz adres URL repozytorium i branch, albo wybierz z **Saved Repositories**, jeśli już tam kiedyś publikowałeś — SunGo automatycznie pamięta ostatnie 10 adresów docelowych. Wpisanie innego adresu też zawsze działa; nie musi być na zapisanej liście.

> 💡 Użyj **"💾 Save to list"**, żeby dodać obecnie wpisany adres bez publikowania jeszcze, i **"🗑 Remove from list"**, żeby posprzątać wpis, którego już nie potrzebujesz.

---

## 📂 Krok 2 – Wybierz pliki i napisz commit message

Wybierz, które pliki z projektu opublikować, i napisz wiadomość commita opisującą zmianę. Wysyłane są tylko wybrane pliki — nic więcej z Twojego projektu nie jest ruszane ani udostępniane.

---

## ▶️ Krok 3 – Opublikuj

Kliknij przycisk publikacji. SunGo klonuje (albo synchronizuje, jeśli już tam wcześniej publikowałeś) repozytorium docelowe do odizolowanego, tymczasowego folderu roboczego — całkowicie osobnego od historii Git Twojego własnego projektu — kopiuje tam wybrane pliki, commituje i pushuje.

> 💡 Każde repozytorium docelowe ma wewnętrznie własny, odizolowany folder roboczy, który jest automatycznie czyszczony po każdej publikacji — przełączanie się między różnymi adresami docelowymi nigdy nie powoduje konfliktu.

---

## ⚠️ Częste problemy

**"Repository URL is required" / "No files selected"** – Zarówno adres docelowy, jak i co najmniej jeden plik są wymagane przed publikacją; uzupełnij brakujące pole i spróbuj ponownie.

**Push kończy się błędem uwierzytelniania** – To narzędzie używa Twoich własnych, systemowych danych uwierzytelniających Git (tych samych, których użyłby `git push` w terminalu). Upewnij się, że jesteś uwierzytelniony dla repozytorium docelowego — klucz SSH, zapisane dane logowania albo credential helper skonfigurowany dla HTTPS.

**"Nothing new to commit"** – Wybrane pliki są już identyczne z tym, co jest w repozytorium docelowym; nic nie zostało opublikowane, bo nie było czego zmieniać.

**Chcę przestać śledzić zapisane repozytorium, żeby nie pokazywało wrażliwej historii** – Usunięcie go z zapisanej listy dotyczy tylko pamięci SunGo o tym adresie — nie rusza samego repozytorium docelowego ani żadnych commitów już tam wypchniętych.

---