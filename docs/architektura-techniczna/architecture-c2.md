# Media Scent Match - architektura kontenerów

**Status:** architektura MVP; niepotwierdzone wybory implementacyjne oznaczono jako `[TBD]`.

```mermaid
flowchart LR
  U["Użytkownik"]

  subgraph MSM["Media Scent Match"]
    WEB["Interfejs webowy"]
    APP["Monolit - 1 backend<br/>API, walidacja, dopasowanie i dane"]
  end

  DB[("Baza danych MVP<br/>perfumy, nuty i źródła")]
  LLM["Opcjonalna usługa LLM<br/>redakcja i embeddingi"]
  SRC["Zewnętrzne źródło metadanych"]

  U -->|"Maksymalnie 3 wpisy i skojarzenia"| WEB
  WEB -->|"HTTPS, API TBD"| APP
  APP -->|"Odczyt i zapis"| DB
  APP -.->|"Opcjonalnie"| LLM
  SRC -.->|"Ręczny, zatwierdzony import"| APP
```

## Krótkie przepływy danych

1. **Trzy vibe -> podsumowanie nastroju:** interfejs przesyła przez API maksymalnie trzy wpisy (tytuł, twórcę, typ medium i opcjonalne skojarzenie). Backend normalizuje tekst względem zatwierdzonych tagów nastroju i zapachu.
2. **Podsumowanie nastroju -> dopasowanie:** jeden backend porównuje wspólny profil tagów ze zweryfikowanymi profilami perfum i nut, uwzględnia preferencje i zwraca deterministyczną listę maksymalnie trzech wyników.
3. **Dopasowanie -> dossier:** backend łączy ranking ze sprawdzonymi faktami, dopasowanymi tagami, oryginalnym uzasadnieniem i linkami źródeł. Interfejs pokazuje kartę wyniku i log; niezweryfikowane fakty są pomijane.

## Granice i zasady

- **Autoryzacja:** publiczne MVP nie wymaga konta ani płatnej funkcji. Autoryzacja dla tożsamości, moderacji lub analityki jest `[TBD]`; nie należy jej opierać na stanie interfejsu.
- **Środowisko:** sekrety, klucze dostawców, wdrożenie, adresy API i flagi funkcji są `[TBD]`. Klucze przechowuj po stronie serwera, nigdy w Web UI.
- **Storage:** dane MVP mogą używać małego lokalnego/osadzonego zbioru zgodnie z planem silnika. Produkcyjna baza, cache, retencja i storage plików są `[TBD]`. Wpisy mediów są wejściem, nie katalogiem.
- **Prawa do danych:** przechowuj tylko zweryfikowane fakty i oryginalne teksty redakcyjne. Zewnętrzne recenzje, scrapowane katalogi, chronione obrazy i dane API runtime są niedozwolone bez potwierdzonych praw i warunków.
- **Granica AI:** opcjonalny LLM może przekształcać zatwierdzone fakty w tekst lub tworzyć embeddingi. Nie może rankować, wymyślać nut, zmieniać wyników ani zastępować zweryfikowanych źródeł.

## Stack implementacyjny MVP

- **Node.js — jeden backend/monolit:** przyjmuje formularz, waliduje i normalizuje dane, stosuje reguły rankingu oraz zwraca wynik i dossier. Nie tworzy katalogu mediów ani nie wykonuje zależnego od sieci pobierania danych.
- **Tailwind CSS:** buduje responsywne układy makiet i obsługuje tokeny odstępów, typografii i koloru.
- **shadcn/ui:** dostarcza dostępne, składowalne elementy interfejsu, takie jak przyciski, pola, tagi i panele, zgodne ze wspólnymi zasadami systemu projektu.
- **Lucide:** dostarcza jednoznaczne ikony akcji, walidacji i stanu; znaczenie ma zawsze być potwierdzone tekstem lub atrybutem dostępności.

Pliki **JSON** są ręcznie kuratorowanym formatem danych MVP: `data/perfumes.json`, `data/songs.json`, `data/movies.json`, `data/books.json` i `data/other_media.json` opisują ograniczone rekordy, a `data/tag_matching_rules.json` opisuje reguły i progi. JSON-e nie zastępują backendu ani bazy i nie są automatycznie aktualizowane. Backend jedynie odczytuje zatwierdzony schemat, filtruje i sortuje rekordy oraz grupuje dane dossier według faktów, dopasowanych tagów, uzasadnienia i źródeł.
