# TG Media Scent Match

**Pomysł roboczy:** strona, która łączy perfumy z nastrojem mediów. Użytkownik sam wpisuje do trzech inspiracji — np. książkę, film, serial, piosenkę albo własny typ w polu „inne” — wraz z tytułem i autorem/twórcą/wykonawcą. Nie wybiera z gotowego katalogu, dzięki czemu może użyć także niszowych pozycji. Krótki opis własnego skojarzenia pomaga dopasować nieznane media.

**Status:** projekt edukacyjny na zajęcia, nie bieżący plan zarabiania. Celem jest bezpłatne demo webowe dopasowujące perfumy do wspólnego nastroju kilku inspiracji. Opinie i polecenia z internetu mogą być ręcznym źródłem inspiracji redakcyjnej; nie kopiujemy ich ani nie publikujemy jako recenzji produktu. Monetyzacja pozostaje możliwą koncepcją przyszłego rozwoju, zgodnie z wymaganiem prowadzącego; nie wdrażamy teraz płatności.

## Dokumenty

### Analiza biznesowa

- [kill-the-idea.md](./docs/analiza-biznesowa/kill-the-idea.md) — wcześniejszy stress test wariantu komercyjnego; kontekst, nie kryterium zaliczenia.
- [competitor-audit.md](./docs/analiza-biznesowa/competitor-audit.md) — wstępny przegląd podobnych usług i alternatyw.
- [resource-analysis.md](./docs/analiza-biznesowa/resource-analysis.md) — źródła danych, warunki użycia i wykonalność bezpłatnego demo.
- [mvp-scoping.md](./docs/analiza-biznesowa/mvp-scoping.md) — zakres demonstracyjnego MVP z maksymalnie trzema dowolnymi, ręcznie wpisywanymi inspiracjami.
- [monetization-strategy.md](./docs/analiza-biznesowa/monetization-strategy.md) — możliwy przyszły model freemium/afiliacyjny do omówienia na zajęciach; bez wdrażania płatności.

### Architektura wizualna

- [design-system.md](./docs/architektura-wizualna/design-system.md) — zasady estetyki, typografii, układu, komponentów i dostępności.
- [tokens.json](./docs/architektura-wizualna/tokens.json) — wartości tokenów projektowych.
- [design language.pdf](./docs/architektura-wizualna/design%20language.pdf) — referencja wizualnego języka projektowania.

### Architektura techniczna

- [architecture-c2.md](./docs/architektura-techniczna/architecture-c2.md) — diagram kontenerów C4 poziomu 2, przepływy danych i granice systemu MVP.

### Pozostałe dokumenty

- [roadmap.md](./docs/roadmap.md) — plan od prototypu do bezpłatnej premiery i prezentacji projektu.
- [data-rights-and-sources.md](./docs/data-rights-and-sources.md) — zasady danych, praw, źródeł i treści dopuszczonych do publicznego MVP.
- [source-card-template.csv](./docs/source-card-template.csv) — pusty szablon karty źródła dla każdego rekordu danych.
- [note-associations-draft.md](./docs/note-associations-draft.md) — roboczy słownik skojarzeń nut, klimatów, vibe'ów i mediów do późniejszego tagowania i testów.
- [recommendation-engine-plan.md](./docs/recommendation-engine-plan.md) — roboczy plan techniczny algorytmu rekomendacji.

## Rekomendacja na teraz

Główną funkcją demonstracji jest moodboard z maksymalnie trzema inspiracjami wpisanymi przez użytkownika i perfumami dobranymi do ich wspólnego nastroju. Krótkie pytania pomocnicze mają pozwolić doprecyzować własne skojarzenia, odczucia i preferencje zapachowe. Dopasowanie będzie kuratorskie i wyjaśnione, nie „obiektywnym” wynikiem AI. Opinie mogą inspirować ręczną kurację, ale aplikacja nie będzie ich kopiować ani automatycznie agregować; ewentualna monetyzacja zostaje opisana jako opcja przyszłości.

Następny krok: wybrać małą pulę perfum, przygotować przykładowe wpisy użytkownika (bez katalogu mediów) i przetestować główny flow przed budową aplikacji.
