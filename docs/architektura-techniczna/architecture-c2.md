# Media Scent Match - architektura kontenerów

**Status:** architektura MVP; niepotwierdzone wybory implementacyjne oznaczono jako `[TBD]`.

```mermaid
flowchart LR
  user["Użytkownik"]

  subgraph app["Media Scent Match"]
    web["Interfejs webowy<br/>TBD"]
    backend["Jedyny backend - monolit<br/>walidacja, dopasowanie, API i dane"]
  end

  store[("Mała baza danych<br/>perfumy, nuty i źródła<br/>TBD")]
  llm["Opcjonalny serwis LLM<br/>tylko redakcja i embeddingi"]
  catalog["Opcjonalne zewnętrzne źródło<br/>metadanych zapachów"]

  user -->|"Maksymalnie 3 wpisy i skojarzenia"| web
  web -->|"HTTPS, protokół TBD"| backend
  backend -->|"Odczyt i zapis"| store
  backend -.->|"Opcjonalnie"| llm
  catalog -.->|"Ręczny lub zatwierdzony import"| backend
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
