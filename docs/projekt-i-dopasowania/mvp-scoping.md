# MVP Scope: Media Scent Match

**Data:** 11 grudnia 2026  
**Status:** zakres demonstracyjnego MVP na projekt edukacyjny  
**Założenia:** projekt solo, budżet 0 PLN; celem jest działające demo, nie komercyjna walidacja. Design zostanie ustalony później. Użytkownik sam wpisuje media — np. książkę, film, serial, piosenkę albo własny typ w polu „inne” — zamiast wybierać z gotowego katalogu. Nie integrujemy platform ani nie wyszukujemy automatycznie metadanych.

**Architektura MVP:** jeden prosty backend monolityczny, bez mikroserwisów i osobnych usług dla kategorii danych. W najprostszej wersji może zwracać dane z lokalnych plików JSON; w jednej przyszłościowej wersji ten sam backend może zawierać adaptery integracji zewnętrznych.

## Decyzja produktowa

**Główna obietnica:** „Wpisz maksymalnie trzy rzeczy, które lubisz lub które oddają Twój obecny vibe, a dostaniesz perfumy pasujące do ich wspólnego nastroju.”

Ta funkcja **C** jest głównym pomysłem demonstracji: łączy kilka rodzajów inspiracji w jednym wyniku. Nie oznacza to, że od razu należy budować pełne rozpoznawanie obrazów, dowolne importowanie linków i automatyczne analizowanie Internetu.

W MVP użytkownik sam wpisuje tytuł, autora/twórcę/wykonawcę i typ medium (książka, film, serial, piosenka/muzyka albo „inne”). Może też krótko opisać, co mu się z tą pozycją kojarzy. Nie ma gotowej biblioteki mediów, więc można użyć także niszowych lub nowych tytułów. Ponieważ aplikacja nie zna automatycznie każdego wpisanego dzieła, nastrój opiera się na własnej odpowiedzi użytkownika i krótkich pytaniach pomocniczych, a nie na udawanym rozpoznaniu treści. Wartość testowana to: **czy użytkownicy chcą połączyć kilka swoich inspiracji, czy rozpoznają się w wyniku i czy chcą go zachować lub udostępnić?**

## Hipoteza użytkownika i zadania

> „Mam kilka rzeczy, które dobrze oddają mój nastrój albo estetykę. Chcę znaleźć perfumy, które mają podobny klimat — bez samodzielnego przekopywania się przez katalogi i próbnego czytania dziesiątek opisów.”

To hipoteza, nie potwierdzony JTBD. Użytkownik może być fanem perfum i kultury, szukającym inspiracji lub produktu do zakupu. Nie ma jeszcze danych o częstotliwości takiego zachowania ani gotowości do płacenia.

## Core loop

1. Użytkownik dodaje 1–3 własne inspiracje, wpisując tytuł i autora/twórcę/wykonawcę oraz wybierając typ: książka, film, serial, piosenka/muzyka lub „inne”. Nie musi wybierać z katalogu.
2. Przy każdej inspiracji może dopisać krótkie skojarzenie lub odpowiedzieć na pytanie o to, co go w niej przyciąga. Aplikacja nie wyszukuje tytułu ani nie obiecuje, że zna jego treść.
3. Przewodnik pokazuje po jednym krótkim pytaniu do każdej inspiracji, np. „Co najbardziej Cię w tym przyciąga?” lub „Jakie odczucia to w Tobie wywołuje?”. Odpowiedź może być krótka; użytkownik może też pominąć dowolny element.
4. Przewodnik pyta o preferencje zapachowe, np. unisex/męski/kobiecy styl, lubiane nuty i nuty, których użytkownik nie chce.
5. Użytkownik widzi podsumowanie odczytanego vibe'u i preferencji — np. „leśny, żywiczny, melancholijny; unisex, bez słodkich nut” — i może je potwierdzić, poprawić lub wrócić do odpowiedzi.
6. Otrzymuje do trzech perfum dobranych do zatwierdzonego kierunku, z krótkim, autorskim uzasadnieniem opartym na nutach, źródłach i cechach nastroju.
7. Może zaznaczyć „pasuje / nie pasuje”, zapisać rezultat lokalnie albo udostępnić kartę.

### Reguła zaufania

Wynik jest **subiektywną kuratorską interpretacją**. Aplikacja nie mierzy zapachu i nie dowodzi obiektywnego związku między dziełem a perfumami. Powinna ujawniać, jakie cechy doprowadziły do rekomendacji i skąd pochodzą fakty o nutach. Opinie użytkowników mogą być ręcznie czytane jako wskazówki do skojarzeń, ale trzeba je odróżniać od zweryfikowanych faktów, nie kopiować i nie przedstawiać pojedynczych opinii jako konsensusu.

## Tier 1 — minimalny prototyp do walidacji

| Funkcja | Wchodzi? | Minimalna wersja |
|---|---|---|
| Wpisywanie kilku inspiracji | Tak | 1–3 dowolne pozycje wpisane przez użytkownika: tytuł, autor/twórca/wykonawca, typ medium (książka, film, serial, piosenka/muzyka lub „inne”) i opcjonalne własne skojarzenie. Bez gotowego katalogu i wyszukiwania zewnętrznego. |
| Obrazy w moodboardzie | Poza pierwszym MVP | Nie są potrzebne do głównego flow. Nie pobierać obrazów z Pinterest ani innych serwisów. |
| Synteza wspólnego vibe'u | Tak | Proste reguły/tagi oparte na krótkich odpowiedziach użytkownika; bez kosztownego API AI. Pokazać tagi i pozwolić użytkownikowi je poprawić. |
| Rekomendacje perfum | Tak | Niewielka, ręcznie opracowana pula perfum z legalnie użytymi faktami o nutach; maks. trzy propozycje. |
| Wyjaśnienie dopasowania | Tak | Krótki, oryginalny opis uzasadniający wspólne cechy; źródła faktów podlinkowane. |
| Korekta vibe'u | Tak | Użytkownik może zmienić proponowane tagi przed pokazaniem rekomendacji. |
| Doprecyzowanie przez przewodnik | Tak, w lekkiej wersji | Jedno krótkie pytanie do każdej inspiracji oraz jedno o preferencje zapachowe; odpowiedzi są opcjonalne. Logika może być przygotowana ręcznie, bez generatywnego AI. „Avatar” jest na tym etapie rolą/warstwą wizualną, nie osobnym backendem. |
| Feedback o trafności | Tak | Jeden wybór „pasuje / nie pasuje” oraz opcjonalny komentarz. |
| Zapis/udostępnianie | Minimalnie | Zapis w lokalnej przeglądarce; udostępnianie jako karta dopiero, jeśli technicznie proste. |
| Pojedyncze wyszukiwanie dzieło ↔ perfum | Drugorzędne | Można dodać prostą stronę przeglądania gotowych par; nie konkuruje z moodboardem o priorytet. |

## Poza MVP

- Automatyczne pobieranie i analiza opinii z Fragrantica, Reddita, IMDb, Filmwebu lub Steama.
- Automatyczne rozpoznawanie i analizowanie dowolnych zdjęć przez płatne albo niezweryfikowane modele wizji komputerowej.
- Import Pinterest URL-ami, pobieranie cudzych zdjęć/PNG i publiczne publikowanie obrazów bez sprawdzenia praw.
- Wszystkie media i wszystkie perfumy; pełny katalog produktów.
- Nielimitowane generowanie, płatności, konta, subskrypcje i publiczne profile.
- Moderacja społeczności, komentarze i rankingi użytkowników.
- Generatywne AI piszące recenzje lub twierdzące, że zapach „obiektywnie” pachnie jak dane dzieło.
- Długi, otwarty czat z awatarem; pytania mają być krótkie, opcjonalne i ograniczone, żeby nie spowalniać głównego flow.

## Możliwa monetyzacja po projekcie

Wymóg omówienia monetyzacji można spełnić, przedstawiając ją jako **opcję przyszłego rozwoju**, bez implementowania płatności w projekcie na zajęcia. Jeśli produkt kiedyś będzie rozwijany komercyjnie, moodboard powinien pozostać dostępny w darmowej wersji, by użytkownik poznał jego wartość.

Możliwa przyszła granica:

- **Darmowa wersja:** kilka pełnych moodboardów w okresie rozliczeniowym, do trzech własnoręcznie wpisanych inspiracji, rekomendacje i wyjaśnienia; bez konta albo z lokalnym zapisem.
- **Płatna wersja (hipoteza):** wyższy limit lub pula analiz, historia i wiele zapisanych moodboardów, prywatne kolekcje, dodatkowe filtry i zaawansowane mieszanie; rozpoznawanie własnych obrazów dopiero, gdy jego koszt i prywatność są rozwiązane.
- **Listy publiczne:** mogą być darmowym mechanizmem odkrywania i udostępniania, ale potrzebują moderacji i jasnych praw do treści. Nie jest oczywiste, że same listy uzasadnią abonament.

Na potrzeby prezentacji nie ustalamy ceny ani limitów jako faktów rynkowych. Możliwy model to freemium: darmowy moodboard, a później płatne większe limity, historia/kolekcje lub zaawansowane funkcje, jeśli uzasadnią to koszty i zainteresowanie. Alternatywą są jawnie oznaczone linki afiliacyjne; nie wpływałyby one na ranking dopasowań.

## Kryteria sprawdzenia demonstracji

Główna testerka sprawdza, czy:

- potrafi wpisać od 1 do 3 różnych inspiracji (także spoza ewentualnych przykładów) i dotrzeć do wyniku w ciągu 5 minut;
- wyświetlone tagi wspólnego nastroju odpowiadają tagom przypisanym do inspiracji;
- proponowane perfumy mają przynajmniej jedną pasującą nutę lub cechę wskazaną w uzasadnieniu;
- wyjaśnienie i źródło faktów są widoczne i zrozumiałe;
- można poprawić wybór lub zacząć nowy moodboard bez odświeżania strony.

Kolega/koleżanka z zajęć może dodatkowo wykonać te same zadania i wskazać niejasności. To test działania i czytelności projektu, nie badanie popytu ani gotowości do płacenia.

## [RISKS]

| Ryzyko | Wpływ | Ograniczenie |
|---|---|---|
| Wspólny vibe jest niejasny albo zbyt subiektywny | Wysoki | Pokazać wspólne tagi i czynniki dopasowania; zbierać feedback. |
| Pytania przewodnika będą nużące, sugerujące lub stereotypowe | Średni | Zadawać tylko jedno krótkie pytanie na inspirację i jedno o preferencje zapachowe; pozwolić pominąć odpowiedź i pytać bezpośrednio o profil zamiast wnioskować o nim z dzieła. |
| Użytkownik oczekuje prawdziwego computer vision | Wysoki | Wprost oznaczyć ręczne tagowanie w prototypie; nie obiecywać automatycznej analizy zdjęć. |
| Analiza obrazów podnosi koszty, prywatność i obowiązki dotyczące uploadu | Wysoki | Ograniczyć upload w MVP; zaczynać od lokalnych/przykładowych obrazów i manualnego oznaczania. |
| Zdjęcia z Pinterest są cudzymi utworami | Wysoki | Nie importować automatycznie; użytkownik nie powinien publicznie udostępniać obrazu, do którego nie ma praw. Preferować własny lub licencjonowany asset. |
| Koncepcja przyszłej monetyzacji zostanie pomylona z gotową ofertą | Średni | Oznaczyć ją jako opcję rozwoju, bez ceny i obietnicy wdrożenia. |

## Rekomendacja

**C jest główną funkcją demonstracji.** Użytkownik sam wpisuje maksymalnie trzy dowolne media; nie budujemy katalogu inspiracji. Koncepcję monetyzacji zachowujemy jako opcję przyszłego rozwoju (np. freemium lub afiliacja), ale automatyczna analiza mediów/zdjęć, integracje katalogowe, płatności i unlimited nie są wymaganiami MVP.

**Następny krok:** wybrać małą pulę perfum, przygotować przykładowe wpisy z różnych typów mediów i przejść główny flow z osobą testującą.
