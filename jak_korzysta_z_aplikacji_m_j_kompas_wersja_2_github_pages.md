# Instrukcja: „Mój kompas” na GitHub Pages (wersja 2)

Publikacja na **GitHub Pages** daje Ci jeden stały link (np. `https://TWOJ-LOGIN.github.io/moj-kompas/`), który otworzysz na iPhonie i na komputerze bez ciągłego przerzucania pliku HTML.

## Krok 1: Przygotuj plik do wrzucenia
1. Weź swój plik `moja_tablica_2027.html`.
2. Zmień jego nazwę na **`index.html`** — GitHub Pages automatycznie otwiera ten plik jako stronę główną.
3. (Opcjonalnie) Zrób kopię zapasową oryginalnego pliku w osobnym folderze na komputerze/iCloud.

## Krok 2: Załóż repozytorium na GitHubie
1. Wejdź na [github.com](https://github.com) i zaloguj się (lub załóż darmowe konto).
2. Kliknij **New repository** (zielony przycisk / `+` w prawym górnym rogu).
3. Wpisz nazwę, np. `moj-kompas`.
4. Zostaw widoczność **Public** (darmowy GitHub Pages działa najprościej dla repozytoriów publicznych).
5. Kliknij **Create repository**.

## Krok 3: Wrzuć `index.html`
1. Na stronie nowego repozytorium kliknij **uploading an existing file** (lub **Add file** → **Upload files**).
2. Przeciągnij plik **`index.html`**.
3. Na dole kliknij **Commit changes**.

## Krok 4: Włącz GitHub Pages
1. W repozytorium wejdź w **Settings** (górne menu).
2. W lewym menu wybierz **Pages**.
3. W sekcji **Branch** wybierz `main` (oraz folder `/ (root)`), a potem kliknij **Save**.
4. Odczekaj 1–3 minuty i odśwież stronę **Pages** — pojawi się Twój link `https://...github.io/moj-kompas/`.

## Krok 5: Zrób z tego „appkę” na iPhonie
1. Otwórz swój link z GitHub Pages w **Safari**.
2. Kliknij **Udostępnij** (kwadrat ze strzałką) → **Do ekranu początkowego**.
3. Od tej pory ikona **Mój kompas** otwiera się na pełnym ekranie.

## Krok 6: Jak aktualizować aplikację w przyszłości
Gdy wygenerujemy kolejną wersję pliku:
1. Wejdź w repozytorium `moj-kompas` na GitHubie.
2. Kliknij **Add file** → **Upload files** i wrzuć nowy **`index.html`** (nadpisze poprzedni).
3. Po 1–2 minutach odśwież stronę w Safari.

## Ważne zasady przy użytkowaniu (zwłaszcza przy zmiennych wpływach)
- **Dane są lokalne:** Przeglądarka zapisuje je w `localStorage` danego urządzenia — publikacja na GitHub Pages **nie** synchronizuje automatycznie wpisów między iPhonem a komputerem.
- **Co niedzielę (backup):** Kliknij **Eksportuj backup (JSON)** i zapisz plik w iCloud Drive albo na Dysku Google.
- **Start od 1 stycznia:** Wyzeruj finanse przyciskiem **Wyzeruj**, sprawdź `0%` w *Mandali 2027* i w *Mój Dzień* dopasuj nawyki (wybierając *„Tylko ten dzień”* lub *„Ten i wszystkie kolejne dni”*).
- **Scriptable (przypomnienie):** Gdy link już działa, wrócimy do widgetu na iPhonie w aplikacji **Scriptable**.