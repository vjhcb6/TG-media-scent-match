# Lista źródeł danych

Dokument zbiera aktualne źródła i decyzyjny status ich użycia. Szczegóły prawne i ograniczenia są opisane w [analizie zasobów](./resource-analysis.md) oraz [zasadach danych i praw](../architektura-biznesowa/data-rights-and-sources.md).

## Źródła MVP

| Źródło | Dane używane w projekcie | Status i ograniczenie |
|---|---|---|
| Własne katalogi JSON | Mała pula perfum i testowe rekordy mediów oraz tagów | Główne źródło MVP; ręcznie tworzone, oznaczane `draft` lub `verified`, bez cudzych recenzji i obrazów |
| `tag_matching_rules.json` | Alias, grupy, wagi, konflikty i progi rankingu | Własna konfiguracja redakcyjna; deterministyczne reguły |
| Oficjalne strony marek perfum | Nazwy perfum i potwierdzone nuty | Preferowane dla faktów o produktach; każdy rekord musi mieć sprawdzony `source_url` |
| Oficjalne strony mediów i platform metadanych | Nazwy i twórcy wpisane przez użytkownika | Nie są pobierane automatycznie w MVP; mogą zostać wykorzystane jako linki po osobnej weryfikacji |
| Własne teksty redakcyjne | Skojarzenia, uzasadnienia, tagi i etykiety | Jedynym dopuszczalnym źródłem interpretacji i bezpiecznym odpowiednikiem recenzji |

## Źródła do osobnej oceny przed integracją

| Źródło | Potencjalne dane | Uwagi |
|---|---|---|
| TMDB | Metadane filmów i seriali, grafiki | API nie może być traktowane jako darmowa baza dla interaktywnego rekomendatora; potrzebna byłaby osobna zgoda i ścisłe warunki |
| IMDb datasets/API | Metadane, gatunki i lata | Zbiór non-commercial; nie dla produktu komercyjnego bez osobnej licencji |
| MusicBrainz | Artysta i metadane nagrań | Możliwy niekomercyjny MVP, limity zapytań i osobne warunki komercyjne |
| Spotify Web API | Metadane utworów | Bez starego API audio features dla nowych aplikacji; nie jako źródło nastroju |
| Open Library | Metadane książek | Niezdrowo budować ciężki backend bez potwierdzonych warunków, cache i limitów |
| Steam Web API | Metadane i recenzje gier | Bez automatycznego pobierania lub utrwalania recenzji bez osobnej zgody |
| Fragrantica i Parfumo | Nuty, opisy, zdjęcia i opinie | Brak potwierdzonego publicznego API/licencji na wtórne wykorzystanie; w MVP linki lub ręczny research, nie kopia danych |
| Reddit | Publiczne dyskusje i tropy nastroju | Wyłącznie badanie ręczne; bez automatycznej retencji i analizy recenzji |

## Przyszłe bazy i API

W przyszłości można dodać zatwierdzoną bazę perfum, oddzielną bazę relacyjnej encji mediów lub cache metadanych, ale muszą one być adapterami jednego monolitycznego backendu. Nie będzie osobnego mikroserwisu dla każdej bazy ani dostawcy API.

Każda przyszła integracja wymaga:

1. pisemnie potwierdzonych lub zweryfikowanych warunków,
2. mapowania odpowiedzi do modeli opisanych w [modelach danych](./modele-danych.md),
3. zachowania odrębności faktów i interpretacji,
4. statusu źródła i daty sprawdzenia,
5. ograniczenia zapytań, cache i retencji,
6. możliwości wyłączenia integracji bez wpływu na działanie lokalnych JSON-ów.

