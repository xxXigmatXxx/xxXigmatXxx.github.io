# PureVideo Web

Nowoczesna strona internetowa do przeglądania i oglądania filmów, seriali oraz animacji online w interfejsie inspirowanym serwisami VOD.

> **Ważna informacja o rozwoju projektu**
>
> Aktualizuję i utrzymuję obecnie **wyłącznie stronę internetową**.
> Aplikacja na **Androida i Android TV** jest aktywnie rozwijana przez **[@neronreal](https://github.com/neronreal)** w forku:
>
> ### 👉 [neronreal/PureVideo-Continued](https://github.com/neronreal/PureVideo-Continued)
>
> Najnowsze pliki APK znajdziesz w sekcji wydań forka: **[Releases](https://github.com/neronreal/PureVideo-Continued/releases/latest)**.

> **Tymczasowa informacja o `/test`**
>
> Zwykła strona główna (`xxxigmatxxx.github.io`) **nie podcisza dźwięku** i działa normalnie w pełnej skali `0–100%`. Wyłącznie podstrona `/test` celowo podcisza dźwięk (skala `0–100%` na suwaku odpowiada `0–60%` głośności zwykłej strony), ponieważ jest mi to teraz potrzebne — za jakiś czas `/test` i to skalowanie zostaną usunięte. Dotyczy to wbudowanego odtwarzacza `<video>` (źródła HLS, np. Vidneo); zewnętrzne ramki `<iframe>` nie pozwalają przeglądarce zmieniać głośności z poziomu strony.

---

## ✨ Funkcje strony (w tym funkcje przeniesione z forka `PureVideo-Continued`)

Pomysły na statusy oglądania, zarządzanie historią, kopie zapasowe oraz ulepszenia odtwarzacza zostały zaczerpnięte z forka **[@neronreal](https://github.com/neronreal)** — pełne uznanie i podziękowania dla autora!

- **Katalog i wyszukiwarka**: Strona główna, Filmy, Seriale, Animacje oraz wyszukiwarka z filtrowaniem tytułów z aktywnymi źródłami wideo.
- **Statusy oglądania i Ulubione**: Oznaczanie tytułów jako `Planowane`, `Oglądane`, `Ukończone` lub `Ulubione` (widoczne również jako etykiety na plakatach).
- **Śledzenie odcinków**:
  - Oznaczanie pojedynczych odcinków jako obejrzane (kliknięcie numeru odcinka).
  - Masowe oznaczanie całego sezonu jako obejrzanego / nieobejrzanego.
  - Automatyczne wznawianie od **kolejnego nieobejrzanego odcinka**.
  - Podział długich list odcinków (np. anime) po 100 odcinków (`1–100`, `101–200`, …).
- **Profil i historia oglądania**:
  - Edytowalna nazwa profilu oraz przełącznik profili.
  - Filtrowanie list (`Wszystkie`, `Planowane`, `Oglądane`, `Ukończone`, `Ulubione`).
  - Pełna historia oglądania (do **500 wpisów**) z ignorowaniem krótkich testowych uruchomień (<15 s) oraz automatycznym ustawianiem statusu `Oglądane` / `Ukończone`.
  - **Eksport i import kopii zapasowej (JSON)** lokalnych danych.
- **Ulepszony odtwarzacz wideo (HLS + napisy VTT)**:
  - Gest podwójnego kliknięcia/stuknięcia po lewej lub prawej stronie ekranu (`-10s` / `+10s`) z animacją przewijania.
  - **Auto-przechodzenie do kolejnego odcinka** w ostatnich 120 sekundach (z odliczaniem i przyciskiem anulowania).
  - Przejrzyste etykiety źródeł (osobno nazwa serwera, język i rozdzielczość) oraz sortowanie od najwyższej jakości.
  - **Panel ustawień odtwarzacza**: ukrywanie/pokazywanie przycisków przewijania (±10s), przycisku wyboru źródeł, filtr niskiej jakości (`<720p`) oraz przełącznik auto-przejścia.
- **Sekcja „O twórcach” i pobieranie APK**: Bezpośrednie odnośniki do twórców projektu oraz najnowszego wydania APK z forka `neronreal/PureVideo-Continued`.

---

## 👨‍💻 Twórcy projektu

| Twórca | Rola i opis | Linki |
| :--- | :--- | :--- |
| <img src="https://avatars.githubusercontent.com/u/355560735?v=4" width="40" style="border-radius:50%" /> **neronreal** | **Twórca PureVideo - Continued** — Utrzymanie projektu, poprawki odtwarzania Byse/CDA/Vidneo, integracja Bajeczki24 i dalszy rozwój. | [Codefloe](https://codefloe.com/neronreal) · [PureVideo-Continued](https://github.com/neronreal/PureVideo-Continued) |
| <img src="https://avatars.githubusercontent.com/u/206862426?v=4" width="40" style="border-radius:50%" /> **xxXigmatXxx** | **Twórca forka bazowego (obecnie aktualizuje tylko stronę WWW)** — Interfejs pod telefon i Android TV, natywne resolvery w Darcie, Źródła dodatkowe, mechanizm OTA. | [GitHub](https://github.com/xxXigmatXxx) · [Archiwum apki](https://github.com/xxXigmatXxx/purevideo) |
| <img src="https://avatars.githubusercontent.com/u/53313289?v=4" width="40" style="border-radius:50%" /> **majusss** | **Twórca PureVideo** — Architektura bazowa aplikacji, wbudowany odtwarzacz, obsługa kont serwisów wideo, historia oglądania. | [GitHub](https://github.com/majusss/purevideo) |

---

## 🛠️ Uruchomienie lokalne

```bash
npm install
npm run dev
```

Budowanie wersji produkcyjnej:

```bash
npm run build
```

---

## 📄 Licencja

Projekt udostępniany na licencji **[GNU GPL v3.0](https://www.gnu.org/licenses/gpl-3.0.html)** — zgodnie z oryginalnym projektem PureVideo.
