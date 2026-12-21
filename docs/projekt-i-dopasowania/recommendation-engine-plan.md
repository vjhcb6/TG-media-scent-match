# Plan algorytmu dobierania perfum

**Data:** 14 grudnia 2026  
**Status:** plan roboczy — implementacja odłożona

## Cel

Zbudować kod, który sam dobiera perfumy na podstawie danych i ustalonych reguł, zamiast pozwalać agentowi AI samodzielnie generować gotową odpowiedź na stronie.

AI może być użyte później jako narzędzie pomocnicze do przygotowania danych lub oryginalnych uzasadnień, ale końcowy wybór i ranking powinien być determinowany przez kod.

## Założenia

- MVP może być statycznym demon, ale docelowa implementacja pozostaje jednym prostym monolitem backendowym bez mikroserwisów.
- Jeden backend wykonuje normalizację, ranking i przygotowanie odpowiedzi; osobne usługi dla mediów, perfum i rankingu nie są potrzebne.
- Kod może łączyć ręcznie wpisane inspiracje, własne skojarzenia użytkownika i dane o perfumach bez płatnego API.
- Ręczne i weryfikowalne dane są priorytetem względem automatycznego generowania.
- AI nie może wymyślać faktów o nutach, perfumach ani źródłach.

## Docelowy przepływ

1. **Zbieranie danych**
   - Nie budować katalogu mediów: użytkownik wpisuje do trzech dowolnych pozycji (tytuł, autor/twórca/wykonawca, typ medium: książka, film, serial, piosenka/muzyka albo „inne”).
   - Zgromadzić małą, zweryfikowaną pulę perfum.
   - Każdy rekord perfum ma mieć nazwę, tagi nastroju, profil zapachowy i źródła; wpis media jest danymi wejściowymi na czas tworzenia moodboardu, nie rekordem z katalogu.

2. **Filtracja danych**
   - Odrzucić rekordy bez zaufanych źródeł.
   - Odrzucić treści, do których nie mamy praw.
   - Oddzielić potwierdzony fakt od subiektywnej interpretacji.

3. **Przetwarzanie wejścia użytkownika**
   - Przyjąć maksymalnie trzy inspiracje oraz opcjonalne, krótkie skojarzenie użytkownika do każdej z nich.
   - Odczytać wspólne i sprzeczne cechy z odpowiedzi użytkownika i pytań pomocniczych; nie zakładać, że system zna wpisane dzieło ani nie wyszukiwać go automatycznie.
   - Uwzględnić krótką odpowiedź o preferowanym profilu zapachu.

4. **Wspólne tagowanie**
   - Użyć stałego zestawu tagów, np. typu, nastroju i intensywności.
   - Wpisy użytkownika i perfumy mają być porównywane przez ten sam system tagów nastroju.
   - Tagi moodboardu wynikają z deklaracji użytkownika i prostych reguł; użytkownik może je poprawić. Nie przypisujemy tagów do dowolnego tytułu na podstawie samej nazwy.

5. **Liczenie dopasowania**
   - Porównać tagi inspirowanego moodboardu z tagami perfum.
   - Nadać nagrody za zgodne cechy.
   - Nadać kary za sprzeczne cechy.
   - Uwzględnić preferencje użytkownika jako dodatkowy filtr lub wagę.

6. **Ranking**
   - Posortować perfumy według obliczonego wyniku.
   - Zwrócić maksymalnie trzy najlepsze propozycje.
   - Oznaczyć wybór jako kuratorską interpretację, nie „obiektywny” wynik AI.

7. **Generowanie uzasadnienia**
   - Kod wybiera fakty i tagi, które wpłynęły na wynik.
   - AI może jedynie przekształcić te dane w czytelne zdanie według szablonu.
   - Nie może dodawać nowych faktów ani zmieniać kolejności rankingowych.

## Przykładowa struktura przepisu

```text
wejście użytkownika
  -> normalizacja danych
  -> filtrowanie niesprawdzonych rekordów
  -> wspólne tagi nastroju
  -> obliczenie punktów dopasowania
  -> sortowanie i odrzucenie słabych wyników
  -> wybór maksymalnie 3 perfum
  -> przygotowanie uzasadnienia z użyciem zatwierdzonych faktów i źródeł
```

## Oddzielenie odpowiedzialności

### Kod odpowiada za

- filtrowanie rekordów,
- weryfikację obecności źródła,
- łączenie tagów,
- obliczanie wyniku,
- ranking,
- określanie ilości i kolejności rekomendacji,
- przedstawienie źródeł przy każdej rekomendacji.

### AI może odpowiadać za

- pomoc w przygotowaniu propozycji tagów,
- pomoc w przekształceniu danych w naturalne zdanie,
- pomoc w wykrywaniu potencjalnych sprzeczności,
- pomoc w stworzeniu szablonów formularzy i komunikatów.

### AI nie powinno

- samodzielnie wybierać perfum spoza danych,
- generować pozornie precyzyjnych faktów o nutach,
- kopiować cudzych recenzji,
- zmieniać wyniku rankingowego,
- działać jako jedyne źródło rekomendacji.

## Dane wejściowe i oczekiwany wynik

Każdy wynik powinien zawierać co najmniej:

- nazwę perfum i markę,
- krótki profil zapachowy,
- listę dopasowanych tagów,
- wynik dopasowania,
- krótkie uzasadnienie,
- źródła faktów,
- informację o tym, że dopasowanie jest subiektywne.

## Bezpieczne źródła danych

Na początek tylko:

- oficjalne informacje marek,
- autorskie, ręcznie przygotowane opisniki,
- własne tagowania,
- jednoznacznie licencjonowane materiały i obrazy.

Bez początkującej fazy MVP:

- automatycznego scrapingu,
- agregacji cudzych recenzji,
- płatnych integracji,
- pełnego katalogu perfum,
- wyszukiwania recenzji w czasie rzeczywistym.

## Kolejne kroki

1. Najpierw ręcznie przetestować kilka moodboardów i przykładowych dopasowań.
2. Zdefiniować stały słownik tagów nastroju i zapachu.
3. Utworzyć małą lokalną pulę perfum w JSON lub tabeli danych; nie tworzyć katalogu mediów. Przygotować reguły tagowania krótkich, własnych opisów użytkownika.
4. Dodać prostą funkcję punktową i testy rankingów.
5. Dopiero wtedy przygotować uzasadnienia i interfejs strony.

## Kryterium gotowości

Kod jest gotowy do wdrożenia, gdy:

- działa na małym lokalnym zestawie danych,
- daje powtarzalny wynik dla tych samych danych wejściowych,
- nie używa AI jako jedynego silnika rankingowego,
- nie wymaga backendu ani płatnego API,
- każda rekomendacja ma źródło i krótkie zrozumiałe uzasadnienie,
- wynik można łatwo sprawdzić i zmienić ręcznie.
