# Pre-mortem: Media Scent Match

**Data:** 11 grudnia 2026  
**Etap:** idea / pierwszy desk research  
**Założenia robocze:** solo twórczyni, projekt edukacyjny lub portfolio, budżet początkowy 0 PLN; przyszły komercyjny SaaS nie jest potwierdzony. Nie przeprowadzono wywiadów, testów ani analizy płatności.

> **Aktualizacja:** to był stress test szerszego, potencjalnie komercyjnego wariantu pomysłu. Bieżący cel to projekt na zajęcia. Opinie z internetu mogą być ręcznie czytane jako jakościowa inspiracja, ale nie będą automatycznie pobierane, kopiowane ani publikowane w aplikacji. Wnioski o płatnym popycie nie są kryterium powodzenia demo. Prowadzący wymaga jedynie zachowania możliwej koncepcji monetyzacji.

## Jednozdaniowy opis

Strona ma rekomendować perfumy pasujące do nastroju utworu, filmu/serialu, książki lub gry — i działać też odwrotnie, pokazując dzieła pasujące do danego zapachu. Uzasadnienie miałoby uwzględniać nuty zapachowe, opisy i język emocjonalny.

## Werdykt

**PROCEED WITH CAUTION — jako ręcznie kuratorowane, rozrywkowe narzędzie odkrywania; nie jako automatyczny agregator opinii z Fragrantica, Filmwebu, IMDb, Reddita i Steama.**

Pomysł jest charakterystyczny i łatwy do pokazania wizualnie. Jego podstawowa wartość to kreatywne połączenie dwóch światów, a nie rozwiązanie pilnego problemu. Największą przeszkodą nie jest kod: to legalny dostęp do danych, jakość uzasadnień i koszt ręcznego rozwijania katalogu.

### Szybka ocena wartości

| Kryterium | Ocena wstępna | Uzasadnienie |
|---|---|---|
| Pain point severity | Niska | To przede wszystkim rozrywka, inspiracja zakupowa i odkrywanie; użytkownik może bez szkody zrezygnować. |
| Time-to-value | Wysoki potencjał | Jedno wyszukanie może od razu dać interesujące skojarzenie. |
| Skalowalność solo | Niska dla szerokiego katalogu; umiarkowana dla wąskiej kuracji | Każdy nowy tytuł i perfum wymaga źródeł, tagów i przekonującego uzasadnienia. |
| Monetyzacja | Niepotwierdzona | Możliwe linki afiliacyjne, ale kliknięcie rekomendacji nie oznacza zakupu; dostęp do programów afiliacyjnych i prowizje nie zostały sprawdzone. |

## Pięć zabójczych filtrów

### 1. Distribution Hell — ostrzeżenie

- Użytkownicy prawdopodobnie odkrywaliby produkt przez krótkie, atrakcyjne dopasowania w TikToku, Instagramie, Pinterest lub fandomowych społecznościach.
- To naturalny format do udostępniania, ale kanały są konkurencyjne i nie dają gwarancji organicznego zasięgu.
- Bez budżetu trzeba sprawdzić dystrybucję przed budową katalogu: publikować kilka kart „zapach dla X” i mierzyć zapisy, udostępnienia, komentarze oraz kliknięcia do listy oczekujących.
- Nie zakładać, że reklama albo SEO same rozwiążą problem pozyskania użytkowników.

### 2. Feature, Not a Product — istotne ryzyko

- Pojedyncze skojarzenie typu „perfumy dla postaci/filmu” można łatwo opublikować jako post na social media albo artykuł blogowy.
- Dedykowana strona ma sens dopiero, gdy użytkownik może eksplorować relacje w obie strony, zobaczyć spójne powody dopasowania, porównywać propozycje i dodawać własne sugestie.
- Sam generator tekstu lub filtr nut nie jest trwałą przewagą.

### 3. The Support Trap — wysokie ryzyko przy agregowaniu opinii

- Każdy serwis ma inne warunki, format, limity, dostępność i politykę usuwania danych.
- Zmiana API lub blokada scrapingu może zepsuć katalog; skargi na pominięte albo „nietrafione” dopasowania wymagają moderacji.
- Analizowanie dużej liczby recenzji i utrzymywanie ich źródeł to ciągła praca redakcyjna i operacyjna.
- Wersja kuratorska może korzystać z ręcznie sprawdzonych opinii jako inspiracji, bez przechowywania ani publikowania ich treści. Ogranicza utrzymanie, jeśli trzyma nazwę produktu, faktyczne nuty z legalnego źródła, autorskie tagi, własne uzasadnienie i linki do źródeł.

### 4. Nice-to-Have Vitamin — mocne ograniczenie

- Nie rozwiązuje pilnego ani kosztownego problemu. Jest „zabawą dla fanów” i narzędziem inspiracji.
- Potencjalnie dobry projekt na portfolio, społeczność i treści viralowe; słabszy fundament dla subskrypcji.
- Użytkownicy mogą lubić darmowe rekomendacje, lecz nie płacić za nie. Nie wdrażać paywalla przed dowodem, że odbiorcy wracają lub klikają w oferty.

### 5. Zero-Moat — wysokie ryzyko

- Funkcję można odtworzyć szybko; rekomendacje można skopiować lub zastąpić promptem.
- Potencjalny zasób obronny to własny, dobrze opisany graf dopasowań, zaufanie społeczności, charakterystyczny styl redakcyjny oraz wkład użytkowników.
- Ten zasób trzeba budować od początku i pilnować pochodzenia wpisów. Kopia cudzych recenzji nie jest moat'em.

## Scenariusz porażki po czterech miesiącach

Twórczyni próbuje utrzymywać dane o perfumach z Fragrantica/Parfumo, tytuły i opinie z Filmwebu/IMDb/Reddita/Steama. Część stron blokuje automatyczne pobieranie; inne API nie pozwalają na zamierzony użytek lub wymagają osobnych zgód. Obrazki są chronione prawem autorskim, a opisy i opinie trzeba przypisać i aktualizować. Zamiast dopracowywać produkt, twórczyni ręcznie naprawia integracje. Jednocześnie krótkie posty zdobywają pojedyncze reakcje, ale użytkownicy nie wracają i nie kupują. Projekt zostaje zamrożony z kosztownym katalogiem i bez przewagi nad postami w social media.

## Bezpieczniejsze zawężenie

Zacząć od **jednej, ręcznie kuratorowanej kolekcji** (np. 10–20 perfum × 10–20 utworów/filmów), zamiast pełnej wyszukiwarki obejmującej cztery media i tysiące produktów.

Każda karta dopasowania powinna jasno oddzielać:

1. **Fakty o perfumie:** nuty lub opis nut, z linkiem i atrybucją do legalnego źródła.
2. **Interpretację projektu:** własne krótkie uzasadnienie, np. „żywiczna sosna + chłodna ziemistość przywodzą na myśl leśny, niepokojący klimat”.
3. **Poziom pewności:** „kuratorskie skojarzenie / opinia”, a nie obiektywny wynik naukowy.

Opinie mogą pomóc znaleźć nieoczywiste skojarzenia i polecane zapachy, ale nie kopiujemy ich, nie traktujemy pojedynczej wypowiedzi jako konsensusu i nie zastępujemy nimi faktów o nutach. Nie kopiować całych recenzji, marketingowych opisów ani zdjęć opakowań. W pilotażu można linkować do źródeł i używać własnych, tekstowych kart zamiast cudzych grafik.

## Minimalny eksperyment walidacyjny

Przed implementacją katalogu:

1. Opracować 8–12 przykładowych dopasowań z krótkim wyjaśnieniem i źródłami faktów o nutach.
2. Opublikować je jako prostą galerię lub landing page z możliwością głosowania: „pasuje / nie pasuje”, zapisu i zgłoszenia kolejnego dzieła.
3. Pokazać treści docelowym odbiorcom w co najmniej dwóch fandomowych/fragrance społecznościach, zgodnie z ich regułami promocji.
4. Mierzyć: odsetek odwiedzających, którzy zapiszą albo udostępnią dopasowanie; głosy „pasuje”; prośby o kolejne kategorie; kliknięcia w produkt/źródło.
5. Próg sukcesu ustalić przed testem. Nie przedstawiać małej próby jako dowodu wielkości rynku.

## [RISKS]

| Ryzyko | Waga | Działanie ograniczające |
|---|---|---|
| Błędne założenie, że internetowe opisy/zdjęcia można dowolnie kopiować | Krytyczne | Używać własnych tekstów/ilustracji, dozwolonych faktów i linków; dla każdego źródła sprawdzić warunki. |
| Brak legalnego i stabilnego API do opinii o perfumach | Krytyczne | Nie uzależniać MVP od Fragrantica/Parfumo; zapytać o licencję lub oprzeć się na ręcznej kuracji. |
| Bazy filmowe lub społecznościowe nie dopuszczają commercial use albo interaktywnego serwisu | Krytyczne | Zweryfikować warunki przed integracją; dane nie mogą być uznane za bezpłatne tylko dlatego, że są publiczne. |
| Subiektywne dopasowanie będzie odbierane jako arbitralne | Wysokie | Pokazywać czynniki skojarzenia, źródła nut i jawnie subiektywny charakter wyniku; umożliwić feedback. |
| Mały powracający popyt | Wysokie | Testować udostępnienia, zapis i powroty przed pełną bazą; nie zaczynać od subskrypcji. |
| Zbyt szeroki zakres (4 rodzaje mediów × cały katalog perfum) | Wysokie | Jedna kategoria i ograniczona kolekcja na pilotaż. |
| Afiliacja obniży zaufanie do rekomendacji | Średnie | Jawnie oznaczać linki sponsorowane/afiliacyjne i nie uzależniać dopasowania od prowizji. |

## Konkluzja

**Nie porzucać pomysłu. Zmienić jego podstawę z „automatycznie pobieramy recenzje z wielu baz i wyliczamy dopasowanie” na „ręcznie inspirujemy się skojarzeniami, kuratorujemy własne dopasowania i linkujemy źródła zgodnie z ich warunkami”.**

To może być świetne, oryginalne demo. Komercyjna rentowność pozostaje hipotezą; przed budową szerokiego produktu trzeba zmierzyć, czy ludzie będą wracać lub klikać dalej.

**Dalszy krok dla aktualnego projektu edukacyjnego:** stosować zakres z [mvp-scoping.md](./mvp-scoping.md) i kolejność prac z [roadmap.md](../architektura-biznesowa/roadmap.md). Wskazówka o jednej kategorii dotyczyła wcześniejszego wariantu komercyjnego, nie jest już wymaganiem demonstracji.
