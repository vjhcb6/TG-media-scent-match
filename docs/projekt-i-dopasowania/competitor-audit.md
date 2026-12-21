# Wstępny audyt konkurencji: Media Scent Match

**Data:** 11 grudnia 2026  
**Zakres:** desk research publicznych stron i oficjalnych dokumentów; bez testowania aplikacji po zalogowaniu, cen premium, ruchu ani wewnętrznych funkcji. To nie jest pełny audyt rynku.

## Summary

- **Problem jako hipoteza:** fani dzieł kultury chcą odkrywać perfumy, które oddają nastrój i estetykę ulubionego utworu, filmu, książki lub gry.
- **Wstępny ICP:** osoby zainteresowane jednocześnie perfumami i konkretnymi fandomami; szczególnie hobbyści, którzy lubią dyskutować o estetyce i dzielić się rekomendacjami.
- **Najważniejszy wniosek:** konkurencja jest mocna po stronie katalogów i recenzji perfum, a sam format „dopasuj zapach do dzieła” nie został potwierdzony jako osobna, stabilna kategoria produktu. Potencjalna luka to kuratorski cross-over z wyjaśnieniem i udostępnialnymi kartami — nie kolejny katalog perfum.

## Konkurenci i substytuty

| Serwis / kategoria | Co już robi | Relacja do pomysłu | Co można bezpiecznie stwierdzić |
|---|---|---|---|
| [Parfumo](https://www.parfumo.com/) | Platforma perfumeryjna z bazą produktów, ocenami, recenzjami i społecznością; strona główna pozycjonuje ją jako platformę dla entuzjastów perfum | Mocny substytut do wyszukiwania perfum oraz poznawania opinii | Nie potwierdziłam w przeglądzie publicznej funkcji wiążącej perfumy z filmami/utworami/książkami. Warunki API lub redystrybucji nie zostały potwierdzone. |
| [Fragrantica](https://www.fragrantica.com/) | Znany katalog perfum i społeczność opinii; użytkownik wskazał go jako planowane źródło opisów i nut | Źródło/konkurent w obszarze katalogu, niekoniecznie w cross-media matchmaking | Strona ograniczyła dostęp podczas sprawdzania (HTTP 429); nie potwierdziłam oficjalnego, publicznego API do tego use-case'u. Nie zakładać zgody na scraping ani redystrybucję. |
| [Bazy perfum i społeczności zapachowe](https://www.parfumo.com/) | Katalogi, oceny, listy i wymiana opinii | Użytkownik może już odkrywać zapachy samodzielnie | Konkurencja o tę samą uwagę i dane; nowy produkt musi dawać powód do powrotu poza jednorazową zabawą. |
| Wyszukiwarki, fandomowe posty, TikTok / Reddit / Pinterest | Ręczne pytania typu „jaki perfum pasuje do X?” i estetyczne listy | Najbliższe substytuty pomysłu na skojarzenia | Dystrybucja jest darmowa, naturalna i udostępnialna; produkt musi przewyższać pojedynczy post wyszukiwaniem w obu kierunkach, źródłami i uporządkowaną biblioteką. |
| [TMDB](https://www.themoviedb.org/) / [IMDb datasets](https://developer.imdb.com/non-commercial-datasets/) | Katalogi tytułów, metadane; IMDb udostępnia określone zbiory do użytku niekomercyjnego | Możliwe źródła metadanych, nie konkurenci | Warunki TMDB wymieniają użycie w serwisie wyszukiwawczym lub interaktywnym systemie rekomendacyjnym jako przykłady commercial use wymagającego pisemnej umowy; IMDb oznacza udostępnione zbiory jako niekomercyjne. Nie są gotowym, darmowym backendem dla komercyjnej wersji pomysłu. |

### Pozycjonowanie i funkcje

| Oś | Katalogi perfum | Fandomowe treści i wyszukiwarki | Szansa dla nowego produktu |
|---|---|---|---|
| Baza perfum, nuty, recenzje | Silna | Rozproszona | Połączyć ograniczoną, wiarygodną bazę z opisem nastroju |
| Dopasowanie do dzieł kultury | Nie zostało potwierdzone jako główna funkcja | Pojawia się jako ręczne, pojedyncze posty/zapytania | Uporządkowana relacja w obie strony |
| Uzasadnienie | Nuty, rodzina, opinie o zapachu | Często subiektywna lista bez źródeł | Wyjaśnić związek: nuty → klimat → elementy dzieła |
| Aktualność / szerokość katalogu | Duża przewaga incumbents | Trudne do utrzymania w postach | Nie ścigać się szerokością na starcie |
| Udostępnianie | Społecznościowe profile/listy | Naturalnie bardzo mocne | Karty wyników zaprojektowane pod udostępnianie |

## Luki i szansa

### Potencjalne wyróżnienie

1. **Wyszukiwanie w dwie strony:** media → perfum i perfum → media.
2. **Jawne, ludzkie uzasadnienie:** dopasowanie nie jest tylko wspólną etykietą „mroczny”, lecz ma konkretne elementy (np. iglasta żywica, mokra ziemia, dym) i wskazuje, że to interpretacja.
3. **Kolekcje tematyczne:** „perfumy jak folk horror”, „zapachy z leśnym klimatem”, „Twin Peaks — różne strony miasteczka”.
4. **Warstwa społecznościowa dopiero później:** głosowanie, propozycje, zgłaszanie lepszych dopasowań.

### Czego nie budować, by „dogonić” konkurencję

- własnego, kompletnego katalogu tysięcy perfum;
- ocen, recenzji i list życzeń pełniących tę samą rolę, co istniejące serwisy;
- pełnego agregatora Filmweb + IMDb + Reddit + Steam + Spotify;
- skoringu udającego obiektywność bez danych i walidacji użytkowników.

## Rekomendacja dla solo twórczyni

- Testować cross-over jako serię własnych kart i małą wyszukiwalną kolekcję.
- Pozostawić pełne recenzje i fotografie na oryginalnych stronach; własna strona linkuje do źródeł.
- Jakość mierzyć nie liczbą rekordów, tylko tym, czy użytkownik uznaje wyjaśnienie za trafne, zapisuje je lub wysyła dalej.
- Bez potwierdzonego API/licencji nie włączać automatycznego pobierania danych z serwisów perfumeryjnych ani społecznościowych.

## [RISKS]

- **Niepotwierdzona luka:** brak znalezionego bezpośredniego konkurenta w szybkim researchu nie dowodzi, że rynek jest pusty.
- **Silne substytuty:** pojedyncze posty, rekomendacje znajomych i katalogi perfum rozwiązują część zadania bez nowego produktu.
- **Brak przewagi przez samą funkcję:** łatwo skopiować generator rekomendacji; wartość musi kumulować się w kuratorskim zbiorze i społeczności.
- **Dostęp do źródeł:** dostępna publicznie strona nie oznacza dostępu do API ani praw do komercyjnego wtórnego użycia danych.
- **Subiektywność:** bez źródeł i jawnego uzasadnienia użytkownik może odczytać wyniki jako losowe lub reklamowe.

**Następny krok:** określić pierwszą niszę/ICP i testować ją przez kilka gotowych kart. Nie zaczynać jeszcze implementacji integracji.
