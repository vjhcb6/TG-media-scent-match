# Plan działania: Media Scent Match od pomysłu do premiery

**Data:** 11 grudnia 2026  
**Status:** plan roboczy dla projektu edukacyjnego  
**Założenia:** jedna początkująca osoba realizująca projekt, budżet 0 PLN, aplikacja webowa i jeden prosty backend monolityczny bez mikroserwisów, płatnych integracji ani osobnych usług dla poszczególnych kategorii danych. Celem jest działające demo na zajęcia, nie bieżące zarabianie. Prowadzący wymaga jednak wskazania możliwej monetyzacji, więc opiszemy ją jako przyszłą opcję, bez wdrażania płatności.

## Kierunek

Główna hipoteza produktu: użytkownik wpisuje maksymalnie trzy własne inspiracje medialne (np. książkę, film, serial, piosenkę albo inny typ medium) i dostaje perfumy pasujące do ich wspólnego nastroju. Podaje tytuł oraz autora/twórcę/wykonawcę; może też dopisać, co go w danej rzeczy przyciąga. Nie korzystamy z gotowego katalogu inspiracji, żeby użytkownik mógł wybrać dowolne media. Dopasowanie ma być wyjaśnione i jawnie subiektywne.

Ty możesz być **główną testerką i użytkowniczką docelową**. Test ma pomóc poprawić działanie i czytelność demonstracji; nie jest badaniem gotowości do płacenia. Dodatkowe osoby z zajęć mogą sprawdzić, czy główny flow jest zrozumiały.

Panel Pop traktujemy jako **wstrzymany, osobny projekt**. Nie nadpisujemy ani nie kasujemy jego plików; cała dalsza praca nad nowym pomysłem odbywa się w `plans/media-scent-match/`.

## Etapy od teraz do premiery

**Bieżący status:** etap 3. Zasady danych i praw — w toku. Etap 2. Ręczny test koncepcji pozostaje odłożony. Powstały [regulamin danych i praw](./data-rights-and-sources.md) oraz [szablon karty źródła](../dostep-do-danych/source-card-template.csv); przed przejściem dalej trzeba wypełnić i zweryfikować małą pulę rekordów.

| Etap | Co robimy | Wynik / warunek przejścia |
|---|---|---|
| **0. Zamrożenie poprzedniego pomysłu** | Nie dodajemy nowych zadań do Panel Pop. Zachowujemy istniejące pliki bez zmian. | Media Scent Match jest aktywnym projektem; Panel Pop pozostaje archiwalnym folderem, nie jest usuwany. |
| **1. Ustalenie celu demonstracji** | Opisujemy, co aplikacja ma pokazać: wpisanie do 3 własnych inspiracji medialnych, wspólny vibe, dopasowanie perfum i zrozumiałe uzasadnienie. | Jasny opis funkcji i kryteriów demonstracji; nie zakładamy komercyjnego ICP ani przychodu. |
| **2. Ręczny test koncepcji** | Przygotowujemy przykładowe moodboardy z maksymalnie trzema dowolnymi, ręcznie wpisanymi mediami. Ty sprawdzasz, czy skojarzenia są trafne, czy pola tytuł/twórca/typ są jasne i czy własny opis wystarcza dla mniej znanych pozycji. Opinie i polecenia z sieci mogą być ręcznie sprawdzane jako inspiracja, ale wynik tworzymy własnymi słowami i nie traktujemy pojedynczej opinii jako konsensusu. Testujemy też krótkie pytania doprecyzowujące. | Przykładowe dopasowania i uwagi do logiki/czytelności; nie budujemy katalogu mediów ani AI. |
| **3. Zasady danych i praw** | Dla każdej nuty/perfumu zapisujemy źródło i URL. Opinie mogą dostarczyć tropów redakcyjnych, ale nie kopiujemy ich, opisów marketingowych ani cudzych zdjęć. Linkujemy źródła i oddzielamy opinie od potwierdzonych faktów o nutach. Dla obrazów wybieramy własne/licencjonowane assety. | Mała karta źródeł i jasna decyzja, jakie treści wolno pokazać. Jeśli praw do elementu nie da się ustalić, nie trafia do publicznego demo. |
| **4. Zablokowanie zakresu MVP** | Użytkownik sam wpisuje maks. 3 inspiracje: tytuł, autora/twórcę/wykonawcę i typ medium (książka, film, serial, piosenka/muzyka lub „inne”); może dodać krótką notatkę o swoim skojarzeniu. Nie ma gotowego katalogu mediów. Pula perfum pozostaje mała i kuratorowana; tagowanie i dopasowanie są regułowe/ręczne, bez kosztownego API. | Jednostronicowa lista „wchodzi / nie wchodzi”. MVP nie obejmuje kont, płatności, automatycznego scrapingu, katalogu mediów ani automatycznego rozpoznawania treści. |
| **5. Projekt ścieżki i prototypu** | Rozrysowujemy flow: wpisanie do 3 inspiracji (tytuł, twórca, typ, opcjonalne własne skojarzenie) → jedno krótkie pytanie o każdą z nich → pytanie o preferowany profil zapachu → podsumowanie vibe'u do korekty → do 3 rekomendacji → uzasadnienie i źródła → feedback. Odpowiedzi można pominąć; logika pytań może być ręcznie przygotowana. Wygląd awatara dopracowujemy później, zgodnie z Twoimi referencjami. | Osoba testująca może doprecyzować wizję bez długiego formularza, poprawić podsumowanie i zrozumieć rekomendację. |
| **6. Zbudowanie aplikacji monolitycznej** | Najprostsza wersja webowa z jednym backendem, małym lokalnym zbiorem JSON i wspólnym modułem rankingu. Bez kont, płatności i osobnych usług dla mediów/perfum/rankingu. Publikacja może być osobnym frontendem i jednym backendem albo, na najwcześniejszym etapie, statycznym demon. | Działający moodboard i wyjaśnione wyniki na telefonie i komputerze, bez płatnych usług i mikroserwisów. |
| **7. Testy i poprawki** | Testujesz aplikację jako główna testerka; opcjonalnie prosimy kilka osób z zajęć o wykonanie zadań. Sprawdzamy błędy, niejasne etykiety, źródła i to, czy uzasadnienia są zrozumiałe. | Główny flow działa, dopasowanie jest czytelne i nie ma błędów blokujących prezentację. |
| **8. Premiera demo na zajęcia** | Publikujemy stronę na bezpłatnym adresie, sprawdzamy ją na telefonie i komputerze oraz przygotowujemy krótką prezentację: problem, sposób dopasowania, źródła, ograniczenia i możliwa przyszła monetyzacja. | Publiczny link lub lokalna wersja gotowa do pokazania; projekt odpowiada wymaganiom prowadzącego. |
| **9. Poprawki po prezentacji** | Zapisujemy pytania prowadzącego i testerów oraz poprawiamy najważniejsze problemy, jeśli czas pozwala. Możemy rozwinąć projekt, jeśli będzie taka decyzja. | Gotowe demo i podsumowanie dalszych możliwości, w tym opcjonalnego modelu przychodów. |

## Minimalny produkt do premiery

- Jedno główne doświadczenie: moodboard z maksymalnie trzema własnoręcznie wpisanymi inspiracjami medialnymi i rekomendacjami perfum do wspólnego nastroju.
- Dowolne inspiracje: użytkownik wpisuje tytuł i autora/twórcę/wykonawcę oraz wybiera typ (książka, film, serial, piosenka/muzyka lub „inne”); nie musi znaleźć pozycji w katalogu. Krótki opis własnego skojarzenia pomaga dopasować nieznane lub niszowe media.
- Do trzech rekomendacji na wynik, każda z krótkim oryginalnym wyjaśnieniem i źródłem faktów o nutach.
- Jasne oznaczenie, że dopasowanie jest interpretacją kuratorską.
- Prosty feedback „pasuje / nie pasuje”.
- Działa na urządzeniach mobilnych i nie wymaga konta.
- Bez importowania lub automatycznego pobierania recenzji i obrazów z serwisów zewnętrznych. Ręczne czytanie opinii może inspirować redakcję, ale aplikacja nie publikuje cudzych recenzji.

## Czego nie budujemy przed pierwszą premierą

- Faktycznych subskrypcji, tokenów i płatności (można je opisać jako przyszłą opcję monetyzacji).
- „Nieskończonych” analiz lub płatnego rozpoznawania zdjęć.
- Automatycznych integracji z Fragrantica, Reddit, IMDb, Filmweb, Steam, Spotify i innymi serwisami.
- Pełnego katalogu perfum ani katalogu filmów, seriali, utworów, książek i innych mediów.
- Kont, profili społecznościowych, komentarzy i moderacji publicznych list.
- Własnych mikroserwisów i osobnych backendów dla mediów, perfum, tagów i rankingów.

## Roboczy czas

To nie jest gwarantowany termin. Na podstawie obecnego zakresu prototyp może wymagać około **24–48 godzin pracy nad statycznym MVP**, do czego dochodzi czas na naukę narzędzi, zebranie danych, testy i późniejszy design. Dla początkującej osoby pracującej dorywczo rozsądniej planować kilka tygodni, a nie obiecywać konkretną datę premiery. Najpierw wykonujemy etapy walidacji; jeśli test ręczny nie przekona użytkowników, oszczędzamy czas na kodowanie.

## [RISKS]

| Ryzyko | Co robimy |
|---|---|
| Jesteś jedyną testerką i znasz pomysł od środka | Traktujemy Twoje uwagi jako ważne, lecz zapraszamy też inne osoby z grupy docelowej, które nie współtworzyły koncepcji. |
| Oczekiwanie, że koncepcja monetyzacji oznacza wdrożenie płatności | Pokazujemy możliwy przyszły model, ale nie dodajemy billing do demonstracji. |
| Brak praw do opisów, recenzji lub obrazów | Używamy własnych uzasadnień, weryfikowalnych faktów, linków i własnych/licencjonowanych grafik. |
| Ręczne kuratorowanie staje się zbyt pracochłonne | Zaczynamy od wąskiej puli i mierzymy czas dodania jednego nowego dopasowania. |
| „Wspólny vibe” wydaje się arbitralny | Pokazujemy konkretne tagi i czynniki dopasowania; zbieramy informację, co nie pasowało. |
| Pytania przewodnika będą sugerujące lub nużące | Jedno krótkie pytanie na inspirację, jedno o profil zapachu; odpowiedzi można pominąć, a podsumowanie poprawić. |
| Projekt zaczyna wymagać płatnego AI lub hostingu | Wyłączamy tę funkcję z MVP; nie dokładamy kosztu przed potwierdzeniem wartości. |

## Następny krok

Zakończyć etap 3: uzupełnić małą liczbę rekordów perfum w karcie źródła, sprawdzić ich prawa i nadać status `verified` albo `blocked`. Etap 2 oraz budowa MVP pozostają odłożone do czasu zamknięcia zasad danych i praw.
