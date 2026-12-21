# Architektura przepływu danych i dostępu do danych

## Zakres

MVP jest prostym monolitem: jeden backend webowy obsługuje walidację wejścia, odczyt katalogów JSON, normalizację tagów, ranking, przygotowanie uzasadnienia i odpowiedź API. Frontend jest osobną warstwą prezentacji, ale nie zawiera osobnych serwisów danych ani logiki rankingu. Projekt nie jest mikroserwisami.

## Przepływ główny

```mermaid
flowchart LR
  U["Użytkownik"] --> W["Frontend webowy"]
  W -->|"1. Maksymalnie 3 inspiracje i skojarzenia"| B["Monolitowy backend"]
  B -->|"2. Odczyt katalogu i reguł"| D["Lokalne pliki JSON"]
  B -->|"3. Normalizacja i filtrowanie tagów"| R["Moduł rankingu"]
  R -->|"4. Wynik i uzasadnienie"| B
  B -->|"5. JSON odpowiedzi"| W
```

1. Frontend zbiera maksymalnie trzy wpisy mediów oraz opcjonalne skojarzenia i preferencje zapachowe.
2. Backend waliduje typy i długości pól, odrzuca niewłaściwe wartości i normalizuje tekst do tagów ze `tag_matching_rules.json`.
3. Backend wczytuje `perfumes.json` i wybrane pliki katalogów testowych. Katalogi mediów nie są wymagane do działania: wpisane przez użytkownika media pozostają danymi wejściowymi, nie są zapisane jako katalog.
4. Moduł rankingu odrzuca rekordy ze statusem `blocked`, porównuje wspólny zestaw tagów i oblicza wynik według wag z pliku reguł.
5. Rekordy z wynikiem poniżej `minimum_score` nie trafiają do odpowiedzi. Wyniki są sortowane malejąco według wyniku i ograniczone przez `maximum_recommendations` oraz `result_limit`.
6. Backend zwraca nazwę, markę, faktograficzny profil nut, dopasowane tagi, wynik i krótkie uzasadnienie. Odpowiedź musi jasno oznaczać dopasowanie jako kuratorską interpretację.

## Dostęp do danych

### Warstwa MVP

- Jedno miejsce odczytu: moduły backendu ładują statyczne JSON-y z katalogów i reguł.
- Brak bezpośredniego dostępu frontendu do plików danych ani do źródeł zewnętrznych.
- Brak zapisu danych przez publiczny interfejs w pierwszej wersji.
- Brak baz danych, API zewnętrznych, kolejek i osobnych usług w MVP.
- Wczytane dane mogą być cache'owane w pamięci procesu, ale nie zastępują źródłowego JSON-a ani nie są pobierane automatycznie z sieci.

### Granice modułów w monolicie

| Moduł backendu | Odpowiedzialność | Dane wejściowe i wyjściowe |
|---|---|---|
| API i walidacja | Sprawdza shape żądania i granice ilościowe | Wpisy mediów, skojarzenia i preferencje -> znormalizowany obiekt wejściowy |
| Katalogi | Ładuje i filtruje rekordy | `perfumes.json`, opcjonalne JSON-y mediów i statusy rekordów -> rekordy do rankingu |
| Normalizacja tagów | Mapuje aliasy i grupuje tagi | Tekst i aliasy -> kanoniczne tagi |
| Ranking | Liczy zgodności i konflikty | Profile tagów i `tag_matching_rules.json` -> posortowana lista perfum |
| Prezentacja wyniku | Łączy wynik ze źródłami i uzasadnieniem | Zweryfikowane pola rekordu -> karta odpowiedzi |

### Przyszły dostep

Ewentualne TMDB/MusicBrainz/Open Library lub zatwierdzona baza perfum zostaną dodane jako adaptery wewnątrz tego samego backendu. Każdy adapter musi mieć pozwolenie/licencję na konkretny use case, mapowanie odpowiedzi na istniejący model, status źródła i możliwość wyłączenia integracji. Nie wolno tworzyć osobnego mikroserwisu dla każdego dostawcy ani pobierać recenzji i treści chronionych bez osobnego upoważnienia.

## Bezpieczne reguły danych

- `source_url` i `status` są wymagane do użycia rekordu publicznego.
- Rekordy `draft` mogą służyć tylko testom; rekomendacje dla MVP używają tylko `draft` i `verified`, zgodnie z regułą `tag_matching_rules.json`.
- `blocked` jest zawsze odrzucane.
- Dane faktograficzne, tagi i oryginalne uzasadnienie pozostają osobnymi polami.
- Frontend nie zapisuje cudzych recenzji ani nie wykonuje zapytań runtime do serwisów mediów.

