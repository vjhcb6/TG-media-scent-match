# Modele danych

## Spójność ze źródłami JSON

Poniższe modele odzwierciedlają katalogi `data/perfumes.json`, `data/songs.json`, `data/movies.json`, `data/books.json`, `data/other_media.json` oraz `data/tag_matching_rules.json`. Nazwy i wartości są utrzymywane po polsku, a neutralne identyfikatory i nazwy pól pozostają zgodne z istniejącymi JSON-ami.

## 1. Perfumy

Plik: `data/perfumes.json`  
Encja: `Perfume`

| Pole | Typ | Zastosowanie i relacje |
|---|---|---|
| `id` | string | Unikalny identyfikator rekordu, np. `perfume-citrus-sun`; wartość dla sortowania stabilizującego remisy |
| `name` | string | Nazwa perfum; filtr po tekście i wynik |
| `brand` | string | Marka; filtr po marce i pole wyświetlane |
| `tags` | string[] | Tagi nastroju/zapachu, kanoniczne lub aliasowane; wejście do dopasowania i filtrowania |
| `factual_notes` | string[] | Zweryfikowane nuty zapachowe; filtrowanie i profil wyniku |
| `source_url` | string/null | Link do źródła faktów; wymagany przed zmianą statusu na `verified` |
| `status` | enum | `draft`, `verified` lub `blocked`; filtrowanie dostępnych rekordów |
| `curation_note` | string | Oryginalna, redakcyjna interpretacja klimatu; nie jest faktem o nucie |

## 2. Media

Pliki: `songs.json`, `movies.json`, `books.json`, `other_media.json`  
Encja: `MediaItem`

Wspólne pola:

| Pole | Typ | Zastosowanie i relacje |
|---|---|---|
| `id` | string | Unikalny identyfikator typu i rekordu, np. `movie-blade-runner-2049` |
| `title` | string | Tytuł; filtr po tekście i pole wyświetlane |
| `creator` | string | Autor, twórca, reżyser lub wykonawca; filtr po twórcy |
| `type` | string opcjonalne | Rodzaj medium, np. `serial` lub `gra`; domyślnie wynika z pliku źródłowego |
| `tags` | string[] | Tagi nastroju i otoczenia; wejście do dopasowania |
| `source_url` | string/null | Link referencyjny |
| `status` | enum | `draft`, `verified` lub `blocked` |
| `curation_note` | string | Własna interpretacja redakcyjna |

Te encje są obecnie katalogami testowymi. Użytkownikowe wpisy mediów nie tworzą rekordów `MediaItem` ani nie są zapisywane; reprezentują tylko żądanie wejściowe z polami `title`, `creator`, `type` i `association`.

## 3. Wpis użytkownika

Encja niezależna od bazy: `MediaInput`

| Pole | Typ | Reguła |
|---|---|---|
| `title` | string | Maksymalna długość do ustalenia w API; wymagane |
| `creator` | string opcjonalne | Wpisane przez użytkownika pole twórcy/wydawcy/wykonawcy |
| `type` | enum/string | `ksiazka`, `film`, `serial`, `piosenka`, `muzyka`, `gra` lub `inne` |
| `association` | string opcjonalne | Krótki, własny opis skojarzenia |
| `profile_tags` | string[] opcjonalne | Tagi preferencji dobrane lub zatwierdzone przez użytkownika |

Maksymalnie trzy encje `MediaInput` tworzą jeden obiekt żądania `RecommendationRequest`.

## 4. Model rankingu

Plik: `data/tag_matching_rules.json`  
Encje: `TagMatchingRules`, `TagAliases`, `TagGroups`

| Pole | Typ | Zastosowanie |
|---|---|---|
| `tag_aliases` | object<string,string[]> | Mapowanie aliasów do kanonicznych tagów |
| `tag_groups` | object<string,string[]> | Grupy `mood`, `environment`, `scent` |
| `weights.exact_match` | number | Premia za identyczny tag |
| `weights.alias_match` | number | Premia za dopasowanie aliasu |
| `weights.group_match` | number | Premia za wspólną grupę |
| `weights.conflict_penalty` | number | Ujemna kara za parę konfliktową |
| `conflict_tags` | string[][] | Parzyste sprzeczne tagi |
| `thresholds.minimum_score` | number | Filtrowanie wyników poniżej progu |
| `thresholds.strong_match_score` | number | Klasyfikacja mocnego dopasowania |
| `thresholds.maximum_recommendations` | number | Maksymalna liczba rekordów odpowiedzi |
| `ranking.score_formula` | string | Deterministyczna formuła punktów |
| `ranking.tie_breakers` | string[] | Kolejność remisu: mocne tagi, status, `catalog_id` |
| `ranking.result_limit` | number | Ostateczne sortowanie i limit |
| `status.recommendation_requires` | string[] | Statusy dopuszczalne, obecnie `draft` i `verified` |
| `status.exclude` | string[] | Statusy eliminowane, obecnie `blocked` |

## 5. Wynik rekomendacji

Encja odpowiedzi: `Recommendation`

| Pole | Typ | Zastosowanie |
|---|---|---|
| `perfume_id` | string | Referencja do `Perfume.id` |
| `name` | string | Nazwa perfum |
| `brand` | string | Marka perfum |
| `factual_notes` | string[] | Lista nut do wizualizacji |
| `matched_tags` | string[] | Tagi dodające wynik; sortowane według siły dopasowania |
| `score` | number | Wynik według reguł rankingu |
| `strong_match` | boolean | `score >= strong_match_score` |
| `reason` | string | Oryginalne, krótkie uzasadnienie oparte na tagach i faktach |
| `source_url` | string/null | Źródło faktograficzne |
| `subjective_label` | string | Stała etykieta informująca o kuratorskim charakterze |

## Relacje i filtrowanie

- `Perfume.tags` i `MediaItem.tags` są porównywane z `TagMatchingRules.tag_aliases` i `TagGroups`.
- `Perfume.status` i `MediaItem.status` filtrowane są według reguły statusu.
- `Perfume.factual_notes` nie są traktowane jako tagi nastroju, chyba że są świadomie odwzorowane do kanonicznych tagów.
- Dostępne filtry MVP: `brand`, `status`, `tags`, `factual_notes`, `title`, `creator` i `type`.
- Pola sortowania: wynik rankingowy malejąco, liczba mocnych dopasowań malejąco, status `verified` przed `draft`, następnie identyfikator katalogowy rosnąco.

