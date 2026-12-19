# Media Scent Match - C4 Poziom 2: Kontenery

**Status:** architektura MVP; niepotwierdzone wybory implementacyjne oznaczono jako `[TBD]`.

```mermaid
C4Container
  title Media Scent Match - Diagram kontenerów

  Person(user, "Użytkownik", "Tworzy moodboard z maksymalnie trzech inspiracji medialnych")

  System_Boundary(app, "Media Scent Match") {
    Container(web, "Interfejs webowy", "[TBD]", "Układ OS/redakcyjny; trzy sloty vibe, statystyki statusu, log dopasowań i karta wyniku")
    Container(api, "Backend/API", "[TBD]", "Waliduje dane, koordynuje dopasowanie i udostępnia odczyt danych")
    Container(engine, "Silnik dopasowania vibe-do-zapachu", "[TBD]", "Normalizuje deklaracje trzech vibe i rankinguje mały, zweryfikowany zestaw perfum")
    Container(db, "Baza perfum i nut", "[TBD]", "Przechowuje zweryfikowane fakty, profile nut, tagi nastroju, źródła i uzasadnienia")
  }

  Container_Ext(llm, "Opcjonalny serwis LLM/Embedding", "[TBD]", "Wyłącznie pomoc przy redakcji lub embeddingach; nigdy nie jest jedynym źródłem rankingu lub faktów")
  Container_Ext(catalog, "Zewnętrzny katalog/API zapachów", "TBD", "Opcjonalne źródło metadanych o perfumach lub nutach; dostawca i integracja niepotwierdzone")

  Rel(user, web, "Wprowadza media i skojarzenia vibe")
  Rel(web, api, "HTTPS; przesyła maksymalnie trzy vibe i odczytuje dopasowania", "Protokół: [TBD]")
  Rel(api, engine, "Żąda znormalizowanego rankingu")
  Rel(api, db, "Odczytuje perfumy, nuty, tagi, uzasadnienia i źródła")
  Rel(engine, db, "Używa zatwierdzonych danych profilów i tagów")
  Rel(api, llm, "Opcjonalnie: tworzy zatwierdzony tekst redakcyjny", "[TBD]")
  Rel(api, catalog, "Opcjonalnie: wyszukuje zatwierdzone metadane", "[TBD]")
  Rel(catalog, db, "Wyłącznie ręczny lub zatwierdzony import; bez scrapowania runtime", "[TBD]")
```

## Krótkie przepływy danych

1. **Trzy vibe -> podsumowanie nastroju:** interfejs przesyła przez API maksymalnie trzy wpisy (tytuł, twórcę, typ medium i opcjonalne skojarzenie). Silnik normalizuje tekst względem zatwierdzonych tagów nastroju i zapachu.
2. **Podsumowanie nastroju -> dopasowanie:** silnik porównuje wspólny profil tagów ze zweryfikowanymi profilami perfum i nut, uwzględnia preferencje i zwraca deterministyczną listę maksymalnie trzech wyników.
3. **Dopasowanie -> dossier:** API łączy ranking ze sprawdzonymi faktami, dopasowanymi tagami, oryginalnym uzasadnieniem i linkami źródeł. Interfejs pokazuje kartę wyniku i log; niezweryfikowane fakty są pomijane.

## Granice i zasady

- **Autoryzacja:** publiczne MVP nie wymaga konta ani płatnej funkcji. Autoryzacja dla tożsamości, moderacji lub analityki jest `[TBD]`; nie należy jej opierać na stanie interfejsu.
- **Środowisko:** sekrety, klucze dostawców, wdrożenie, adresy API i flagi funkcji są `[TBD]`. Klucze przechowuj po stronie serwera, nigdy w Web UI.
- **Storage:** dane MVP mogą używać małego lokalnego/osadzonego zbioru zgodnie z planem silnika. Produkcyjna baza, cache, retencja i storage plików są `[TBD]`. Wpisy mediów są wejściem, nie katalogiem.
- **Prawa do danych:** przechowuj tylko zweryfikowane fakty i oryginalne teksty redakcyjne. Zewnętrzne recenzje, scrapowane katalogi, chronione obrazy i dane API runtime są niedozwolone bez potwierdzonych praw i warunków.
- **Granica AI:** opcjonalny LLM może przekształcać zatwierdzone fakty w tekst lub tworzyć embeddingi. Nie może rankować, wymyślać nut, zmieniać wyników ani zastępować zweryfikowanych źródeł.
