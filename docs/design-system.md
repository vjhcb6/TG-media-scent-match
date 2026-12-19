# Media Scent Match - system projektu

Zwięzłe, gotowe do użycia przez agenta zasady implementacji i kontroli wizualnej.

## Estetyka

- Ciemno-parchmentowy język redakcyjny oprawiony w ramę OS/matrix: nagłówki, znaki statusu, zwarte moduły, linie modułów i metadata monospaced.
- Instrument Serif lub Playfair Display do tytułów; IBM Plex Mono lub Space Mono do etykiet i statystyk; Inter do treści.
- Zachowaj hierarchię drukowanego dziennika wewnątrz precyzyjnej powłoki programowej.
- Nie używaj motywów RPG ani zbroi, rycerzy, herbów, fantasy okien i średniowiecza.
- Unikaj gradientów, ozdobnych efektów, błyszczącego 3D, generycznych dekoracji AI i nadmiaru złota premium retail.

## Paleta

| Token | Hex | Zastosowanie |
|---|---|---|
| `color.ink` | `#0A0A0A` | Główne ciemne powierzchnie i tekst |
| `color.parchment` | `#F4F3EF` | Ciepłe powierzchnie redakcyjne |
| `color.white` | `#FFFFFF` | Tekst i jasne elementy UI |
| `color.pale-blue` | `#B8CCE8` | Drugorzędny akcent UI |
| `color.blue-wash-1` | `#DCE6F5` | Delikatne panele |
| `color.blue-wash-2` | `#E7EDF7` | Najjaśniejsze wypełnienia |
| `color.muted` | `#7E828E` | Tekst pomocniczy i stany wyłączone |
| `color.graphite` | `#2B2D38` | Wyniesione powierzchnie i obramowania |
| `color.navy` | `#2C4270` | Focus, linki i stany aktywne |
| `color.alert` | `#A63A3A` | Błędy i akcje destrukcyjne |
| `color.accent` | `#C5A869` | Ograniczony akcent redakcyjny |

Zachowaj czytelny kontrast. Kolor może sygnalizować stan, ale musi być zestawiony z tekstem, ikoną lub wzorem.

## Typografia

- **Display:** Instrument Serif, rezerwowo Playfair Display, następnie serif.
- **UI/stats:** IBM Plex Mono, rezerwowo Space Mono, następnie monospace.
- **Body:** Inter, rezerwowo systemowy stack bezszeryfowy.
- Oszczędnie używaj typu display: tylko tytuły i nagłówki dossier.
- Używaj tekstu UI/stats do etykiet, liczników, statusów, metadanych źródeł i logów dopasowań.
- Treść główna musi być zwięzła, czytelna i świadoma źródeł.

## Układ i odstępy

- Jednostka bazowa: 4 px; typowe wartości: 4, 8, 12, 16, 24, 32, 48 px.
- Desktop: oprawiony obszar roboczy w dwóch kolumnach; wejście po lewej, podsumowanie i wynik po prawej.
- Mobile: pojedynczy przepływ pionowy.
- Trzy sloty vibe są zawsze widoczne i ograniczone do trzech.
- Przy moodboardzie pokazuj statystyki statusu oraz chronologiczny log dopasowań.
- Wynik przedstawiaj jako dossier/kartę: nazwa i marka, profil, dopasowane tagi, uzasadnienie, wynik i źródła.
- Używaj obramowań 1 px, ostrych lub OS-style radiusów, widocznego fokusu klawiatury i bez ciężkich cieni.

## Komponenty

- **Ramka:** ciemno-grafitowa powłoka z liniowanymi modułami papierowymi.
- **Slot vibe:** numer 01-03, tytuł, twórca, typ medium, opcjonalne skojarzenie i stan walidacji.
- **Statystyki statusu:** zwarte etykiety mono dla liczby slotów, znormalizowanych tagów, wyników i statusu źródeł.
- **Log dopasowań:** małe, chronologiczne kroki: wejście, tagowanie, ranking, dossier.
- **Karta wyniku:** spokojna hierarchia: nazwa i marka -> profil -> dowód dopasowania -> uzasadnienie -> źródło.
- **Przyciski:** płaskie wypełnienia lub obramowane powierzchnie, mocne etykiety, focus navy i alert dla błędów.
- **Tagi:** przede wszystkim tekstowe, nigdy tylko przez kolor.

## Ruch i dostępność

- Używaj natychmiastowych lub krótkich, stonowanych przejść; bez ciągłej animacji ozdobnej.
- Wszystkie kontrolki wymagają widocznych etykiet, stanu fokusu i obsługi klawiatury.
- Zachowaj kontrast tekstu i jednoznaczne komunikaty walidacji.
- Nie wymyślaj faktów: etykiety mogą mówić `[TBD]`, `zweryfikowane` lub `interpretacja kuratorska` tylko jeśli dane to pozwalają.

## Kontrola wizualna

Dołączone karty stylu **01/03**, **02/03** i **03/03** traktuj wyłącznie jako referencje wizualne. Porównuj kompozycję, gęstość, równowagę koloru, język ram i hierarchię. Nie przepisuj ani nie wykorzystuj tekstu z obrazów.
