# Wstępna analiza zasobów: Media Scent Match

Powiązana dokumentacja: [przepływ danych](./przeplyw-danych.md), [modele danych](./modele-danych.md), [lista źródeł](./zrodla-danych.md).

**Data:** 11 grudnia 2026  
**Cel:** sprawdzić wykonalność małego projektu solo, przy roboczym założeniu 0 PLN i bez potwierdzonych umów licencyjnych. Nie jest to porada prawna; warunki serwisów mogą się zmieniać i trzeba je ponownie sprawdzić przed publikacją.

> **Aktualny zakres:** to projekt edukacyjny, nie komercyjny serwis. Opinie i polecenia mogą być ręcznie czytane jako jakościowa inspiracja do skojarzeń i dalszego researchu. Nie będą automatycznie pobierane, kopiowane ani pokazywane w aplikacji jako recenzje; własne podsumowanie i link do źródła nie zastępują sprawdzenia warunków serwisu. Niekomercyjny charakter nie oznacza automatycznie prawa do kopiowania danych, opisów lub obrazów.

## Wniosek

**Statyczne demo z małą, ręcznie kuratorowaną pulą perfum i swobodnym formularzem mediów jest wykonalne za 0 PLN.** Użytkownik może wpisać do trzech tytułów (np. książkę, film, serial, piosenkę lub „inne”), autora/twórcę/wykonawcę i własne skojarzenie; nie utrzymujemy katalogu mediów ani integracji do ich wyszukiwania. Ręczne czytanie opinii może pomóc zrozumieć skojarzenia fanów, ale nie daje podstaw do automatycznego pobierania, przechowywania ani publikowania cudzych treści. Opisy, zdjęcia i recenzje podlegają prawom oraz warunkom serwisów.

Nie budowałbym MVP od zależności na Fragrantica, Filmweb, IMDb, Reddit, Steam lub Spotify. Każde źródło dodaje odrębne ograniczenia; część ma ograniczenia niezgodne z komercyjnym lub interaktywnym serwisem.

## Źródła i ograniczenia

| Źródło | Co potencjalnie daje | Ograniczenia z oficjalnych informacji / stan researchu | Decyzja dla MVP |
|---|---|---|---|
| [Fragrantica](https://www.fragrantica.com/) | Nuty, opisy, zdjęcia, oceny i recenzje perfum | Strona zwróciła HTTP 429 podczas researchu. Nie udało się potwierdzić publicznego API ani licencji na wtórne wykorzystanie danych. Publiczna dostępność treści nie jest pozwoleniem na scraping/kopiowanie. | Nie scrapować; nie uzależniać produktu od tej strony. Linkować do źródła, a zgodę/API uzyskać przed ewentualną integracją. |
| [Parfumo](https://www.parfumo.com/) | Baza perfum, nuty i społeczność z ocenami/recenzjami | Nie potwierdzono w researchu publicznego API ani warunków redystrybucji. | Nie kopiować recenzji/zdjęć; wykorzystać jako linkowany punkt odniesienia, nie bazę backendową. |
| [Reddit Data API Terms](https://redditinc.com/policies/data-api-terms) | Publiczne dyskusje i opinie | Wymaga rejestracji i stosowania OAuth/warunków. Warunki mówią o osobnej umowie dla commercial use, wykorzystania poza wyraźnie dozwolonym zakresem oraz określonych zastosowań; użytkownikom przysługują prawa do User Content, a dostęp i retencja są ograniczone. Nie zakładać zgody na utrwalanie lub dalsze przetwarzanie recenzji dla rekomendacji. | Ręczne przeczytanie wątku może zainspirować własne skojarzenie, ale nie opierać rankingu na automatycznej analizie postów ani nie kopiować tekstów. Linkować źródło i sprawdzić jego warunki przed szerszym lub publicznym wykorzystaniem. |
| [IMDb non-commercial datasets](https://developer.imdb.com/non-commercial-datasets/) | Podstawowe metadane tytułów, gatunki, lata i część ocen | Udostępnione zbiory są opisane jako do użytku osobistego i niekomercyjnego oraz podlegają warunkom/licencji IMDb; nie stanowią zbioru tekstów recenzji. | Mogą być kandydatem do niekomercyjnego prototypu po sprawdzeniu warunków; nie dla płatnego produktu bez osobnej licencji. |
| [TMDB API Terms](https://www.themoviedb.org/api-terms-of-use) | Metadane filmów/seriali i grafiki promocyjne | Warunki wymagają atrybucji. Wymieniają destination website, search engine i interaktywny system query-response/rekomendacyjny jako przykłady commercial use, które wymaga osobnej pisemnej umowy. To bliski opis planowanego use-case'u; nie zakładać, że publiczne API jest dla niego darmowe. | Nie projektować produktu wokół TMDB bez wyjaśnienia/umowy; dla demo bezpieczniej ręcznie opracować ograniczone wpisy i linkować do źródeł. |
| [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API) | Metadane artystów, nagrań i wydań | Oficjalna dokumentacja: bezpłatne użycie API jest non-commercial; komercyjne plany lub kontakt wymagany dla commercial use. API ma limity zapytań. Nie zawiera recenzji ani gotowych opisów nastroju. | Opcjonalne wyszukiwanie/identyfikacja dla demo; nie traktować jako źródła emocjonalnej oceny ani darmowej komercyjnej bazy. |
| [Spotify Web API — zmiany z 2024](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) | Identyfikacja/metadata utworów; dawniej także audio features | Spotify ogłosiło, że nowe aplikacje nie uzyskają m.in. audio features i audio analysis endpointów. Funkcje te nie są wiarygodną podstawą nowego projektu. | Nie budować dopasowania na rzekomym API nastroju utworu. W demo lepiej ręcznie opisać nastrój, z linkiem do utworu. |
| [Open Library API](https://openlibrary.org/developers/api) | Metadane książek | Projekt mówi, że API ma wspierać odkrywanie książek, nie ma służyć jako backend danych dla usług trzecich/high-traffic commercial use; zaleca cache, identyfikację aplikacji i rejestrację use-case'u. | Nie traktować jako nieograniczonego backendu. Używać wyłącznie małych, potrzebnych odczytów, jeśli zaakceptowane warunki odpowiadają use-case'owi. |
| [Open Beauty Facts — reuse conditions](https://world.openbeautyfacts.org/data) | Dane kosmetyczne/produktowe, potencjalnie pojedyncze produkty | Baza ODbL (atrybucja i ShareAlike); zawartość ma osobną DbCL, zdjęcia CC BY-SA i mogą mieć dodatkowe prawa. To nie jest wyspecjalizowana kompletna baza perfum z recenzjami i nutami. | Nie rozwiązuje rdzenia danych perfum; dodanie bazy i obowiązków ShareAlike nie jest uzasadnione dla MVP. |
| [Steam Web API](https://developer.valvesoftware.com/wiki/Steam_Web_API) | Tożsamość/metadane gier i możliwe publiczne recenzje przez wybrane endpointy | Nie potwierdzono w tym researchu warunków pozwalających na hurtowe pobieranie/analizowanie/utrwalanie recenzji w rekomendacyjnej aplikacji. Sama możliwość wykonania żądania HTTP nie jest licencją na treść recenzji. | Na pierwsze demo wybrać wpisy ręczne i linki; przed użyciem opinii przeprowadzić osobny audyt API/Steam Subscriber Agreement. |
| Obrazy perfum, plakatów, okładek | Szybko zwiększają atrakcyjność kart | Grafika produktowa jest chroniona niezależnie od tego, że można ją znaleźć w Google. API nie zawsze przyznaje prawa do użycia w danym celu. | Na prototyp: własne ilustracje, typografia i kolory; ewentualnie obrazy z wyraźną licencją albo pisemną zgodą. |

## Kluczowe rozróżnienia prawne i produktowe

- „Jest na stronie” ≠ „wolno skopiować do naszej bazy”.
- Informacja o pojedynczej nucie może być faktem; opis marketingowy, fotografia i recenzja to odrębne utwory/treści.
- Dostęp do API ≠ prawo do użycia w komercyjnej usłudze.
- Podanie linku źródłowego nie zastępuje wymaganej licencji ani zgody.
- Opinie można ręcznie czytać jako kontekst i inspirację, ale nie należy kopiować recenzji słowo w słowo ani przedstawiać pojedynczych wypowiedzi jako reprezentatywnego konsensusu. Własna synteza i link źródłowy nie znoszą warunków API/serwisu ani praw dotyczących pobierania, przechowywania i przetwarzania danych; przed automatyczną analizą trzeba sprawdzić warunki konkretnego źródła.
- Należy odróżnić **fakty z bazy** (np. wymienione nuty) od **autorskiej interpretacji** („kojarzy się z wilgotnym lasem z Silent Hill”).

## Proponowana architektura danych dla demonstracji

Bez API runtime i bez gromadzenia recenzji. Domenowy backend działa jako jeden prosty monolit i jest jedynym punktem wejścia dla formularza, normalizacji tagów, rankingu oraz zwrotu rekomendacji:

```text
perfume:
  id, name, brand
  factual_notes[]
  notes_source_url
  product_source_url

media:
  id, title, type, creator
  media_source_url

match:
  perfume_id, media_id
  mood_tags[]
  original_editorial_reason
  optional_community_source_urls[]
  confidence_label
  author_or_submitter
```

Pliki `data/perfumes.json`, `data/songs.json`, `data/movies.json`, `data/books.json` i `data/other_media.json` mogą dostarczać małą pulę danych redakcyjnych i tagów testowych. `data/tag_matching_rules.json` opisuje mapowanie, wagi i progi rankingu. Te katalogi nie zastępują wpisywania własnych mediów przez użytkownika i nie są automatycznie uzupełniane podczas pracy aplikacji.

W MVP treść można przechowywać w statycznym JSON/CSV i hostować na darmowej stronie. Każdy rekord ma źródło; można zapisać linki do ręcznie sprawdzonych dyskusji, ale nie przechowujemy tekstów recenzji ani obrazów chronionych prawem. Wyniki opisujemy jako „editorial match”, nie automatyczną prawdę o tym, jak każdy użytkownik będzie odbierał zapach.

## Koszt i nakład

Założenia: jedna osoba o podstawowej znajomości programowania, statyczna strona, brak kosztów prawnych/usług płatnych w wycenie. To wstępne oszacowanie, nie gwarancja:

| Obszar | Zakres pierwszego prototypu | Orientacyjny czas |
|---|---|---:|
| Ręczny prototyp przed kodowaniem | Kilka przykładowych moodboardów, sprawdzenie logiki i czytelności | 4–8 h |
| Research i karta źródeł | Weryfikacja faktów o nutach/tytułach i zapis URL/warunków | 4–8 h |
| Statyczne MVP | Wyszukiwanie z dwóch stron w ograniczonym zbiorze, strony wyników i linki źródłowe | 12–24 h |
| QA, responsywność i dostępność | Sprawdzenie danych, widoków, linków i urządzeń | 4–8 h |
| **Razem** | Mały prototyp bez kont, scraping/API opinii, płatności i pełnego katalogu | **24–48 h** |

Profesjonalna konsultacja licencyjna, API komercyjne, domena i płatne bazy nie są wliczone i mogą przełamać budżet 0 PLN. Statyczny hosting jest bezpłatny, lecz nie usuwa obowiązków prawnych ani redakcyjnych.

## Priorytety integracji

| Integracja / komponent | Krytyczność | Decyzja |
|---|---|---|
| Statyczna, mała pula perfum i formularz własnych inspiracji | Krytyczna | Tak, po walidacji koncepcji; bez gotowego katalogu mediów. |
| Linki do źródeł z nutami i metadanymi | Krytyczna | Tak; nie kopiować treści ponad zakres licencji. |
| Fragrantica / Parfumo API | Krytyczna dla szerokiej bazy, ale niedostępność licencji blokuje | Nie implementować bez pisemnie potwierdzonych warunków. |
| Reddit sentiment | Niepotrzebna do MVP, wysoki risk | Odrzucić na starcie. |
| IMDb / TMDB / Filmweb | Niepotrzebne dla ręcznego formularza; ryzyka licencyjne | Nie integrować w MVP; użytkownik wpisuje tytuły samodzielnie. Ewentualna integracja wymaga osobnego audytu warunków. |
| Spotify audio features | Niepotrzebna i niedostępna dla nowych aplikacji wg zmian endpointów | Odrzucić; nastroje opisuje kuratorka/użytkownik. |
| Zdjęcia opakowań/plakaty | Niepotrzebne do sprawdzenia hipotezy | Odrzucić, użyć własnej grafiki. |
| Konta, social graph, płatności | Poza hipotezą core | Nie budować. |

## [RISKS] — zasoby

| Ryzyko | Wpływ | Mitigacja |
|---|---|---|
| Pojedyncze opinie zostaną pomylone z konsensusem albo z faktami o produkcie | Wysoki | Traktować je jako tropy do dalszego researchu, pisać własną syntezę, linkować źródła i jasno oddzielać ją od zweryfikowanych nut. |
| Brak praw do cudzych tekstów/zdjęć | Krytyczny | Oprzeć pierwszą wersję na własnych uzasadnieniach, faktach z dozwolonych źródeł i linkach zewnętrznych. |
| API zmienia warunki, limity lub dostęp | Wysoki | Nie mieć krytycznych zależności runtime; cache tylko jeśli warunki wyraźnie na to pozwalają. |
| Ręczne tworzenie katalogu spowalnia skalowanie | Wysoki | Zawęzić tematy i mierzyć powrót/udostępnienia, zanim wzrośnie katalog. |
| Błędne lub nieaktualne nuty | Średni | Weryfikować na stronie marki/źródle i zachowywać datę oraz URL. |
| Afiliacja nie pokrywa kosztów | Wysoki | Najpierw zbadać kliknięcia i dostęp do programów, nie zakładać przychodów. |

## Rekomendacja

Możliwy jest budżet 0 PLN **dla ręcznego researchu i prostego statycznego demo**, jeśli nie używa się niedozwolonych API ani cudzych obrazów/tekstów. Budżet 0 nie jest realistycznym założeniem dla legalnej, automatycznej, komercyjnej bazy opinii z wielu serwisów bez umów.

**Następny krok:** przed kodowaniem wybrać małą pulę perfum, sprawdzić źródła faktów oraz przetestować formularz, w którym użytkownik wpisuje do trzech własnych mediów i opisuje swoje skojarzenia.
