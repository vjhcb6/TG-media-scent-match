# Wstępna strategia monetyzacji: Media Scent Match

**Data:** 11 grudnia 2026  
**Status:** koncepcja wymagana do omówienia na zajęciach; nie jest planem wdrożenia płatności ani potwierdzonym modelem biznesowym. Brak danych o cenie, retencji, kosztach i programach afiliacyjnych.

## Wniosek na potrzeby projektu edukacyjnego

Projekt nie ma obecnie celu zarobkowego, ale monetyzacja pozostaje możliwą opcją rozwoju. Najprostsza koncepcja do przedstawienia to freemium: podstawowy moodboard jest darmowy, a ewentualny płatny plan dodaje wygodę, np. więcej zapisanych moodboardów lub wyższe limity. Nie wdrażamy kont ani płatności w demonstracji.

Drugą możliwą ścieżką są jawnie oznaczone linki afiliacyjne do sklepów. Nie zakładamy, że istnieją programy, że będą dostępne dla projektu ani że zapewnią przychód. Prowizja nie może ukrycie wpływać na kolejność rekomendacji.

## Jednostka wartości

Potencjalna jednostka wartości to **ukończony moodboard / analiza vibe'u**, a nie „token”. „Token” jest technicznym żetonem, który może być niejasny dla użytkownika. Jeśli kiedyś limit będzie potrzebny, pokazywać jasne „analizy miesięcznie” lub „moodboardy”, nie wewnętrzny token.

Jednocześnie użytkowanie może być sporadyczne: ktoś tworzy moodboard dla danego nastroju albo prezentu, a niekoniecznie codziennie. To zwiększa ryzyko wysokiego churnu w abonamencie.

## Model testowy

### Teraz — projekt/demo

- Darmowy dostęp do rdzenia; brak kont, płatności i integracji billingowych.
- Mała, kuratorowana pula perfum, ręczne tagowanie i regułowe dopasowania; media wpisuje użytkownik, bez katalogu inspiracji.
- Jeśli pokażemy stronę z tierami, oznaczyć płatne pozycje jako koncepcję, nie sprzedawać niewykonanych funkcji.

### Możliwy model późniejszy: freemium + subskrypcja

| Element | Free — hipoteza | Premium — hipoteza |
|---|---|---|
| Core moodboard | Kilka analiz w miesiącu, aby sprawdzić całą wartość | Wyższy, ale niekoniecznie nieograniczony limit |
| Liczba inspiracji | Do 3 dowolnych pozycji wpisanych przez użytkownika | Więcej tylko jeśli użytkownicy tego chcą i wynik pozostaje dobry |
| Wyniki | Do 3 rekomendacji z wyjaśnieniem | Więcej wariantów, filtry i szczegółowy breakdown |
| Historia | Brak konta lub krótki lokalny zapis | Zapisane moodboardy, historia i ponowne mieszanie inspiracji |
| Listy publiczne/prywatne | Podstawowe udostępnienie może wspierać organiczny wzrost | Prywatne kolekcje, organizacja i zarządzanie większą liczbą boards — do sprawdzenia |
| Analiza obrazów | Na początku brak lub tylko przykładowe/licencjonowane obrazy | Ewentualna analiza własnych zdjęć, jeśli prawa, prywatność i inference cost są rozwiązane |

„Unlimited” nie jest dobrym pierwszym planem, jeśli każda analiza wymaga kosztownego modelu. Najpierw obliczyć koszt i zastosować hojny, jasny limit. Jeżeli później analiza będzie całkowicie lokalna i praktycznie bezkosztowa, limit może zostać przetestowany na nowo.

## Czy publiczne/prywatne listy to płatna funkcja?

- **Listy publiczne** mogą tworzyć pętlę dystrybucyjną — użytkownik dzieli się „moimi perfumami do Twin Peaks”, a odbiorcy odkrywają usługę. Potencjalnie powinny być dostępne także za darmo lub przynajmniej mieć publiczną kartę do udostępnienia.
- **Listy prywatne i długa historia** mogą być wygodą premium, jeśli ludzie faktycznie zapisują wiele moodboardów.
- Obie funkcje wymagają kont, przechowywania, ochrony danych i — przy publicznej treści — zasad zgłaszania/moderacji. Nie budować ich przed walidacją powtarzalnego użycia.

## Afiliacja jako alternatywne źródło przychodu

Linki do sklepów mogą być naturalnym dodatkiem, ponieważ produkt pomaga odkrywać perfumy. Nie zakładać, że dowolny sklep ma program afiliacyjny ani że prowizje wystarczą na koszty. Każdy link afiliacyjny trzeba jasno oznaczyć i nie pozwalać, by prowizja ukrycie decydowała o rankingu. To może podważyć zaufanie do rekomendacji.

Na etapie prototypu bezpieczniej linkować do źródła informacji o perfumie, bez przychodu.

## Co można pokazać na prezentacji

W ramach koncepcji biznesowej:

1. Wyjaśnij, że darmowa wersja pozwala doświadczyć głównego moodboardu.
2. Przedstaw płatne kolekcje/historię lub większe limity jako przyszłe hipotezy, nie istniejące funkcje.
3. Wspomnij o afiliacji tylko jako alternatywie; wymagałaby oznaczeń i sprawdzenia warunków programu.
4. Zaznacz, że cena, limity, koszty i gotowość do płacenia nie zostały zbadane.

Nie podaję ceny ani prognozy MRR: brak danych o odbiorcach, częstotliwości użycia, konwersji, prowizjach i kosztach multimodalnych.

## [RISKS]

| Ryzyko | Wpływ | Mitigacja |
|---|---|---|
| Użytkownicy tworzą tylko jeden moodboard | Krytyczny dla abonamentu | Walidować powroty, zanim powstanie subskrypcja. |
| Paywall chowa główny wyróżnik | Wysoki | Pozwolić każdemu spróbować pełnego flow. |
| Koszt obrazu/AI przekracza przychód użytkownika | Wysoki | Nie używać vision API w pierwszym prototypie; przed wdrożeniem mierzyć koszt per analiza. |
| „Nielimitowane” jest nadużywane albo kosztowne | Wysoki | Unikać obietnicy unlimited, dopóki brak twardych danych o koszcie. |
| Użytkownicy nie rozumieją tokenów | Średni | Używać czytelnych limitów analiz, jeśli będą potrzebne. |
| Afiliacja wpływa na bezstronność | Wysoki | Jasne oznaczenia, niezależne kryteria dopasowania, możliwość braku linku zakupowego. |
| Listy publiczne tworzą obowiązki moderacji i ochrony treści | Średni/Wysoki | Odłożyć społeczność; zacząć od linku do własnej, statycznej karty. |

## Rekomendacja

Traktować **moodboard jako darmowy core, subskrypcję jako hipotezę rozszerzenia**: więcej analiz, zapis/organizacja i ewentualnie analiza obrazów dopiero po potwierdzeniu retencji i kosztów. Nie sprzedawać „nieskończonych tokenów”; sprzedawać efekt („więcej moodboardów i własne kolekcje”), jeśli użytkownicy wykażą, że tego chcą.

**Następny krok:** do prezentacji przygotować prosty slajd „możliwy model rozwoju”, oddzielający darmowe MVP od przyszłych, niepotwierdzonych źródeł przychodu.
