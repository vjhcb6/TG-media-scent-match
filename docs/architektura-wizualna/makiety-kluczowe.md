# Specyfikacja kluczowych makiet

**Status:** gotowa do projektowania w Figma

## Cel i zasady

Makiety przedstawiają statyczne MVP, w którym użytkownik dodaje maksymalnie trzy własne inspiracje, poprawia wspólny profil nastroju i otrzymuje maksymalnie trzy perfumy. Użytkownik nie wybiera mediów z katalogu ani nie importuje obrazu.

- Główny przepływ musi dać wynik w maksymalnie 5 minut.
- Pytania przewodnika są krótkie i opcjonalne.
- Filtracja rankingu nie zastępuje widocznego uzasadnienia.
- Zawsze oddzielaj fakt o nucie od kuratorskiej interpretacji i statusu źródła.
- Wynik ma być oznaczony jako subiektywna interpretacja, nie jako obiektywna prawda.
- MVP nie pokazuje zdjęć, recenzji ani danych pobieranych z zewnętrznych serwisów.

## Lista widoków

| ID | Widok | Cel | Ekran i stany |
|---|---|---|---|
| V1 | Moodboard wejściowy | Dodanie 1–3 inspiracji i utworzenie nowego zestawu | Desktop 2 kolumny, mobile pojedyncza kolumna; pusty, uzupełniony, walidacja, limit 3 |
| V2 | Krótkie doprecyzowanie | Zapisanie skojarzeń i preferencji zapachowych | Jeden krok na inspirację; opcjonalne pole i możliwość pominięcia |
| V3 | Podsumowanie vibe'u | Kontrola i korekta wspólnych tagów oraz preferencji | Edycja tagów, dodanie/odjęcie, konflikt, potwierdzenie |
| V4 | Wyniki rekomendacji | Porównanie maksymalnie trzech perfum i wybór wyniku | Lista dossier; ładowanie, słaby wynik, pusty wynik, błąd rankingu |
| V5 | Dossier perfum i źródeł | Wyjaśnienie jednej rekomendacji i przejście do źródła | Szczegół w panelu lub widoku; `draft`, `verified`, brak źródła |
| V6 | Zapisany rezultat | Ponowne otwarcie lokalnego moodboardu i wyniku | Lista lokalna, pusty stan, przywrócenie, usunięcie |

Widoki V5 i V6 są uzupełniające. Priorytetem implementacji są V1–V4.

## V1 — Moodboard wejściowy

### Kompozycja desktop

```text
+-----------------------------------------------------------------------+
| [MARKA/STATUS]                                [NOWY] [ZAPISANE]       |
+------------------------------+----------------------------------------+
| M1  [TYTUŁ] [TWÓRCA] [TYP]  | STATYSTYKI                              |
|     [SKOJARZENIE OPCJ.]      | 01/03 wpisów                            |
| [USUŃ]                       |                            [walidacja] |
|                              |                                         |
| M2  [TYTUŁ] [TWÓRCA] [TYP]  | LOG: 1. wejście  2. tagowanie           |
|     [SKOJARZENIE OPCJ.]      |                                         |
| [USUŃ]                       |                                        |
|                              |                                        |
| [+ DODAJ INSPIRACJĘ]         |                                        |
|                              |                                        |
| [DALEJ: DOPRECYZUJ]          |                                        |
+------------------------------+----------------------------------------+
```

### Komponenty

- `AppFrame`: 1 px ramka, ciemno-grafitowa powłoka, jasne moduły.
- `MoodSlot 01–03`: numer, tytuł, twórca, typ medium i opcjonalne skojarzenie.
- `MediaTypeSelect`: wybór `książka`, `film`, `serial`, `piosenka/muzyka`, `inne`.
- `AddInspirationButton`: aktywny dla 0–2 wpisów; wyłączony przy trzech wpisach.
- `StatusStats`: liczba slotów, tagów i statusu źródeł.
- `ValidationMessage`: błąd tekstowy i przy polu; nie tylko czerwony kolor.
- `PrimaryAction`: płaskie wypełnienie navy lub obramowana powierzchnia.

### Dane i walidacja

- Tytuł jest wymagany.
- Twórca jest opcjonalny.
- Typ jest enumem z modelu `MediaInput`.
- Skojarzenie jest opcjonalne i krótkie.
- Maksymalnie trzy sloty. Przed 3 slotami może być jeden pusty slot.
- Tytuł i skojarzenie nie mogą tworzyć lub zatwierdzać faktów o dziele.

## V2 — Krótkie doprecyzowanie

Pokazywana jest jedna inspiracja naraz, z progiem postępu `01/03`, `02/03` lub `03/03`.

- Pytanie: „Co najbardziej Cię w tym przyciąga?”.
- Odpowiedź: krótkie, opcjonalne pole tekstowe.
- Dodatkowo pytanie o preferencje zapachowe: styl unisex/męski/kobiecy, lubiane nuty i nuty wykluczane.
- Przyciski: „Pomiń”, „Wstecz”, „Dalej”.
- Nie używać długiego czatu ani generowania kolejnych pytań bez akcji użytkownika.

## V3 — Podsumowanie vibe'u

Lewy panel pokazuje skrócone odpowiedzi i źródło każdego tagu. Prawy panel pokazuje edytowalny zestaw wspólnych tagów.

- Kanoniczne tagi tylko z istniejącego słownika i reguł mapowania.
- Widoczne stany: usunięty tag, dodany tag, konflikt i alias znormalizowany.
- Pole profilu może zawierać preferencje `lubiane nuty` i `nuty wykluczane`.
- Akcja „Potwierdź i dopasuj” uruchamia ranking.
- Akcja „Wróć do inspiracji” zachowuje bezpiecznie wprowadzone dane.

## V4 — Wyniki rekomendacji

```text
+-------------------------------+---------------------------------------+
| VIBE ZATWIERDZONY             | 1. NAZWA — MARKA                      |
| tag | tag | tag               | profile/nuty | 92 pkt | mocne |
|                               | dopasowane tagi i uzasadnienie       |
| [[lubiane]] [[wykluczone]]    | źródło: ...                           |
+-------------------------------+ 2. NAZWA — MARKA                      |
|                               | ...                                   |
|                               | 3. NAZWA — MARKA                      |
+-------------------------------+---------------------------------------+
```

### Karta wyniku

Karta musi mieć kolejność:

1. nazwa i marka,
2. profile/nuty,
3. dopasowane tagi,
4. wynik i klasyfikacja mocnego dopasowania,
5. krótkie uzasadnienie,
6. link do źródła,
7. etykieta „kuratorska interpretacja”.

Nie należy pokazywać zaawansowanego rankingu jako obiektywnej skali. Liczba punktów może być pomocnicza i musi pozostać towarzysząca dla czytelnego uzasadnienia.

### Stany

- `Loading`: stonowany komunikat i spójny log kroków: wejście, tagowanie, ranking, dossier.
- `Results`: maksymalnie 3 karty.
- `BelowThreshold`: komunikat o braku wystarczająco mocnego dopasowania, bez wymuszania czwartej propozycji.
- `RankingError`: komunikat o błędzie i możliwość ponowienia.
- `SourceMissing`: jawne oznaczenie `[TBD]`, blokada użycia publicznego rekordu.
- `Blocked`: rekord nie jest prezentowany.

## V5 — Dossier perfum i źródła

Panel lub strona szczegółowa zawiera:

- nazwę, markę i status,
- zweryfikowane nuty, osobno od tagów nastroju,
- listę `matched_tags`,
- wynik i krótkie uzasadnienie,
- `source_url`,
- informację o statusie `draft`, `verified` lub `blocked`,
- stałą etykietę: „Interpretacja redakcyjna; nie obiektywne dowody o zapachu”.

## V6 — Zapisane wyniki

Minimalna lista lokalna:

- tytuł moodboardu lub pierwsza inspiracja,
- data,
- podsumowanie tagów,
- nazwa pierwszej rekomendacji,
- akcje `Otwórz` i `Usuń`.

Brak konta i synchronizacji. Dane są zapisane lokalnie wyłącznie po świadomej akcji użytkownika.

## Komponenty wspólne

| Komponent | Reguły | A11y i treść |
|---|---|---|
| `AppFrame` | Grafitowa powłoka, obramowanie 1 px, jasny moduł parchments | Landmark główny i widoczny focus |
| `MoodSlot` | Numer 01–03, etykiety, typ medium, skojarzenie i status walidacji | Pola powiązane z `label`, błędy opisane przez `aria-describedby` |
| `StatusStats` | Sloty, tagi znormalizowane, liczba wyników, status źródeł | Wartość i jednostka widoczna tekstowo |
| `MatchLog` | Kroki wejścia, tagowania, rankingu i dossieru | Chronologiczny, aktualny krok również tekstem |
| `Tag` | Tekstowa etykieta, opcjonalny przycisk usunięcia | Nie przekazywać znaczenia samym kolorem |
| `ResultDossier` | Nazwa, marka, profil, dowód, uzasadnienie, źródło | Kolejność nagłówków i czytelny link |
| `SourceLink` | Widoczny tekst domeny i `source_url` | Otwiera nowe źródło bez sugerowania oficjalnej treści serwisu |
| `FeedbackControl` | „Pasuje / Nie pasuje”, opcjonalny komentarz | Jedna grupa, wybrana wartość czytelna tekstowo |
| `SaveControl` | Zapis lokalny i udostępnianie później | Potwierdzenie przy usunięciu |

## Filtry, sortowanie i grupowanie

MVP nie ma strony katalogowej ani rozbudowanego panelu filtrów.

### Stack interfejsu i dane

- **Node.js jako jeden backend/monolit** wykonuje filtrowanie rankingu, sortowanie i przygotowanie grup dossier; makiety przekazują mu tylko zatwierdzone wejścia i preferencje.
- **Tailwind CSS** realizuje responsywne kolumny, odstępy i stany makiet V1–V6.
- **shadcn/ui** zapewnia spójne formularze, przyciski, dialogi/panele i komunikaty, bez budowania osobnego systemu kontrolek.
- **Lucide** oznacza akcje, błędy i sukcesy; kolor i ikona nie są jedynym nośnikiem znaczenia.
- **JSON-y** są źródłem danych statycznych i reguł (`perfumes`, media, `tag_matching_rules`), a nie modelem interfejsu ani automatycznie pobieraną bazą. Filtry odwołują się do ich kanonicznych tagów i statusów, sortowanie do znormalizowanych pól rankingu, a grupowanie do sekcji dossier.

### Filtry dla rankingu

- Marka: filtr katalogowy, ale nie priorytet V1–V4.
- Status: dopuszczalne `draft` i `verified`; `blocked` zawsze odrzucone.
- Tagi nastroju i zapachu: aliasowane do tagów kanonicznych.
- Nuty faktograficzne: filtr lub sygnał tylko po świadomym odwzorowaniu, nie jako zamiennik tagu.
- Nuty preferowane i wykluczane: preferencje użytkownika jako dodatkowy filtr lub waga.
- Limit odpowiedzi: maksymalnie trzy.

### Sortowanie

1. wynik rankingowy malejąco,
2. liczba mocnych dopasowań malejąco,
3. status `verified` przed `draft`,
4. identyfikator katalogowy rosnąco.

Nie zapewniać losowej kolejności ani zmiany kolejności przez użytkownika bez ponownego rankingu.

### Grupowanie

- Maksymalnie trzy perfumy w jednej listy wyników.
- W dossier grupować: `fakty o nucie`, `dopasowane tagi`, `skąd wynik` i `źródło`.
- Nie grupować mediów ani perfum według gatunku/kraju jako głównej metody dla MVP.

## Zgodność z systemem wizualnym

### Paleta

- `#0A0A0A`: główna ciemna powłoka i mocny tekst.
- `#F4F3EF`: tło arkuszy i paneli redakcyjnych.
- `#2B2D38`: obramowania i wyniesione powierzchnie.
- `#2C4270`: aktywny stan, focus i link.
- `#B8CCE8`, `#DCE6F5`, `#E7EDF7`: drugorzędne akcenty i tła.
- `#A63A3A`: walidacja i akcje destrukcyjne.
- `#C5A869`: wyłącznie ograniczony akcent redakcyjny.
- `#7E828E`: tekst pomocniczy i stany wyłączone.
- Kolor nigdy nie jest jedynym nośnikiem stanu.

### Typografia

- Instrument Serif: tytuł moodboardu i nagłówki dossier.
- Playfair Display: alternatywa tylko jeśli Instrument Serif jest niedostępny.
- IBM Plex Mono: sloty, statystyki, statusy, tagi i log.
- Inter: pola formularza, skojarzenia i treść objaśnień.

### Układ i odstępy

- Jednostka bazowa 4 px.
- Standardowe odstępy: 4, 8, 12, 16, 24, 32, 48 px.
- Desktop: V1–V3 w układzie 2 kolumn, wejście po lewej i podsumowanie po prawej.
- Desktop: V4 w układzie 2 kolumn, podsumowanie po lewej i dossier po prawej.
- Mobile: jedna kolumna, bez ukrywania krytycznych informacji.
- Obramowanie 1 px, radius `0 px` lub `2 px`, bez ciężkich cieni i gradientów.

### Ruch i dostępność

- Przejścia natychmiastowe lub krótkie, bez ciągłej animacji.
- Wszystkie kontrolki mają widoczne etykiety i focus navy.
- Kolejność klawiatury odzwierciedla kolejność wizualną.
- `Escape` zamyka panel dossier; focus wraca do przycisku otwarcia.
- Walidacja jest komunikowana tekstowo i ikoną, nie samym kolorem.
- Tekst pomocniczy i linki zachowują czytelny kontrast.

## Responsywność i adaptacja

| Zakres | Breakpoint docelowy | Zasada |
|---|---|---|
| Desktop | od 1024 px | Dwie kolumny i pełne statystyki/log |
| Tablet | 768–1023 px | Dwie kolumny tylko dla V1/V4, płynne zawężenie paneli |
| Mobile | do 767 px | Pionowy przepływ; trzy sloty kolejno, jedna karta wyniku |

Każdy panel musi zachować wszystkie akcje bez poziomego przewijania.

## Kryteria akceptacji makiet

- Maksymalnie trzy sloty zawsze pokazują numer, pola i stan.
- Użytkownik może dodać, usunąć i poprawić wpis bez odświeżania strony.
- Korekta tagów jest możliwa przed uruchomieniem rankingu.
- Maksymalnie trzy dossier wynikowe są widoczne i czytelne.
- Każdy wynik pokazuje fakt, dopasowane tagi, uzasadnienie i źródło.
- Brak źródła lub statusu `blocked` jest jednoznacznie widoczny i nie prowadzi do pozornej rekomendacji.
- Wynik jest opisany jako interpretacja kuratorska.
- Desktop i mobile zachowują ten sam przepływ i hierarchię treści.

## Uwagi o szablonach i eksporcie

W repo nie znaleziono plików szablonu Figma, HTML ani SVG. Nie dodano gotowych ekranów ani eksportów graficznych.
