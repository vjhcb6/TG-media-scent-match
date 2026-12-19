# Media Scent Match - C4 Poziom 2: Kontenery

**Status:** architektura MVP; niepotwierdzone wybory implementacyjne oznaczono jako `[TBD]`.

```mermaid
C4Container
  title Media Scent Match - Diagram kontenerów
  UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")

  Person(user, "Użytkownik", "Tworzy moodboard z maksymalnie trzech inspiracji medialnych")

  System_Boundary(app, "Media Scent Match") {
    Container(web, "Interfejs webowy", "[TBD]", "Układ OS/redakcyjny;<br/>trzy sloty vibe, statystyki statusu,<br/>log dopasowań i karta wyniku")
    Container(api, "Backend/API", "[TBD]", "Waliduje dane;<br/>koordynuje dopasowanie i odczyt danych")
    Container(engine, "Silnik dopasowania<br/>vibe-do-zapachu", "[TBD]", "Normalizuje trzy vibe;<br/>i rankinguje mały, zweryfikowany zestaw perfum")
    Container(db, "Baza perfum i nut", "[TBD]", "Przechowuje fakty, profile nut,<br/>tagi nastroju, źródła i uzasadnienia")
  }

  Container_Ext(llm, "Opcjonalny serwis<br/>LLM/Embedding", "[TBD]", "Pomoc przy redakcji lub embeddingach;<br/>nie jest źródłem rankingu lub faktów")
  Container_Ext(catalog, "Zewnętrzny katalog/<br/>API zapachów", "TBD", "Opcjonalne metadane o perfumach lub nutach;<br/>dostawca i integracja niepotwierdzone")

  Rel(user, web, "Wprowadza media i skojarzenia vibe")
  Rel(web, api, "HTTPS;<br/>maks. 3 vibe + odczyt wyników", "Protokół: [TBD]")
  Rel(api, engine, "Żąda rankingu")
  Rel(api, db, "Odczytuje dane i źródła")
  Rel(engine, db, "Używa profili i tagów")
  Rel(api, llm, "Opcjonalnie: tekst redakcyjny", "[TBD]")
  Rel(api, catalog, "Opcjonalnie: metadane", "[TBD]")
  Rel(catalog, db, "Ręczny lub zatwierdzony import;<br/>bez scrapowania runtime", "[TBD]")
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
