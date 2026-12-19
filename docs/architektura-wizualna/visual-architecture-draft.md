# Architektura wizualna — wersja robocza

**Status:** propozycja do omówienia z wykładowcą i zespołem; paleta oraz estetyka nie są jeszcze zatwierdzone.

## Cel projektu

Media Scent Match łączy maksymalnie trzy inspiracje wpisane przez użytkownika z kuratorskimi rekomendacjami perfum. Interfejs powinien przypominać osobisty moodboard lub redakcyjny przewodnik po zapachach, a nie sklep ani rozbudowany katalog mediów.

## Pytania do wykładowcy

Warto zadać je **przed dopracowaniem makiet**, bo odpowiedzi określą pola formularza, zawartość karty rekomendacji i to, jakie źródła trzeba pokazać.

1. **Czy otrzymamy dane do projektu?** Jeśli tak, jakie pola zawierają i czy wolno użyć ich w makiecie lub publicznym demo?
2. **Jeśli danych nie będzie, czy możemy przygotować mały, ręcznie opracowany zestaw?** Czy dopuszczalne są dane przykładowe do prototypu, czy informacje o perfumach muszą być prawdziwe i potwierdzone źródłami?
3. **Jaki zestaw danych wystarczy do osiągnięcia celu i zaliczenia?** Czy celem jest tylko pokazanie wyglądu, działającego przepływu rekomendacji, czy również sprawdzenie trafności dopasowań?
4. **Jakie informacje mają być dostępne dla rekomendacji?** Propozycja: nazwa i marka perfum, nuty, autorskie tagi nastroju oraz źródło faktów. Czy wymagane są też ceny, obrazy, oceny lub dodatkowe metadane?
5. **Jaki jest wymagany rezultat wizualny na poniedziałek?** Czy wystarczy moodboard i makiety w Figmie, czy potrzebny jest klikalny prototyp albo wersja w Lovable? Ile ekranów i na jakie urządzenia?
6. **Jakie są kryteria oceny architektury wizualnej?** Czy są wymagania dotyczące dostępności, responsywności, języka interfejsu lub brandingu?
7. **Czy można użyć UI kitu?** Jeśli tak, czy trzeba wskazać źródło/licencję i dostosować komponenty do własnego stylu?

### Czy przykładowe dane wystarczą?

- **Do makiety wizualnej:** wystarczy jeden czytelny, realistyczny przykład karty wyniku; dane demonstracyjne należy oznaczyć jako przykładowe.
- **Do demonstracji przepływu:** mała kuratorowana pula, np. 6–10 perfum z różnymi profilami, może pokazać kilka wyników i stany interfejsu. To propozycja do uzgodnienia, nie gwarancja spełnienia wymagań wykładowcy.
- **Do sprawdzenia trafności lub popytu:** taka mała pula nie wystarczy do mocnych wniosków. Potrzebne byłyby osobne testy z użytkownikami i uzgodniona metoda oceny.

Nie należy wymyślać faktów o prawdziwych produktach. Jeśli dane będą sztuczne, trzeba je jawnie oznaczyć jako fikcyjne i nie przedstawiać jako potwierdzonych rekomendacji.

## Proponowany kierunek estetyczny

**Editorial scent journal × osobisty moodboard:** ciepłe, papierowe tło, wyrazista typografia redakcyjna i stonowane akcenty roślinne. Inspiracje użytkownika są pierwszoplanowe; rekomendacja ma pokazywać krótkie uzasadnienie i źródło, a nie tylko dekoracyjne zdjęcie flakonu.

Unikać: generycznych gradientów „AI”, nadmiaru złota i czerni kojarzącego się ze sklepem premium, przeładowanych dekoracji oraz cudzych zdjęć perfum, plakatów i okładek bez potwierdzonych praw.

## Paleta robocza

| Rola | Kolor | Zastosowanie |
|---|---|---|
| Papier / tło | `#F6F1E8` | Tło główne, duże powierzchnie |
| Atrament | `#242126` | Tekst podstawowy i ikony |
| Śliwka | `#4E3649` | Główne przyciski, aktywne elementy, nagłówki sekcji |
| Ziołowa szałwia | `#68735F` | Akcenty i tagi z białym tekstem |
| Terakota | `#C68F72` | Drobne akcenty, wyróżnienia i stany pomocnicze |
| Piaskowa karta | `#E9E0D3` | Powierzchnie kart i delikatne separatory |

Paleta jest propozycją. Sprawdzone kombinacje tekst/tło spełniają kontrast WCAG AA dla zwykłego tekstu: atrament na papierze **14,14:1**, biel na śliwce **10,78:1**, biel na szałwii **4,99:1**, atrament na terakocie **5,73:1** i atrament na piasku **12,17:1**. Nie używać atramentu na szałwii ani bieli na terakocie dla małego tekstu. Kolor nie powinien być jedynym sposobem przekazywania stanu.

## Typografia robocza

- **Cormorant Garamond** — duże nagłówki i krótkie cytaty/hasła; używać oszczędnie, nie do małych etykiet.
- **DM Sans** — tekst interfejsu, formularze, przyciski, opisy i dłuższe akapity.
- Zapewnić lokalne fonty zastępcze, czytelny rozmiar tekstu na telefonie i wyraźne style nagłówków.
- Przed użyciem sprawdzić licencje i sposób osadzenia fontów w finalnym prototypie.

## Układ i przepływ ekranów

1. **Start:** krótka obietnica produktu i CTA do stworzenia moodboardu.
2. **Inspiracje:** dodawanie 1–3 dowolnych pozycji; tytuł, twórca, typ medium i opcjonalne własne skojarzenie. Bez katalogu mediów.
3. **Preferencje:** krótkie, opcjonalne pytanie o profil zapachu.
4. **Podsumowanie vibe’u:** tagi i opis do poprawienia przed pokazaniem rekomendacji.
5. **Wyniki:** do trzech kart perfum z nazwą, marką, pasującymi nutami/tagami, krótkim autorskim uzasadnieniem i źródłem faktów.

Makiety powinny pokazywać co najmniej stany: pusta lista inspiracji, dodana inspiracja, błąd walidacji, edytowalne podsumowanie i wynik z widocznym źródłem. Najpierw zaprojektować układ mobilny, potem sprawdzić adaptację na desktop.

## Podstawowe komponenty i reguły

- Skala odstępów oparta na wielokrotnościach 8 px; spójne marginesy i rytm pionowy.
- Karty z wyraźną hierarchią: nazwa → opis → uzasadnienie → źródło.
- Przyciski i pola formularza z widocznym fokusem klawiatury, etykietą oraz stanem błędu.
- Tagom nastroju nadać tekstowe nazwy; nie polegać wyłącznie na kolorze.
- Używać własnych kształtów, typografii i abstrakcyjnych motywów zamiast niezweryfikowanych zdjęć.

## Narzędzia i sposób pracy

- **Figma:** źródło prawdy dla moodboardu, stylów, komponentów i makiet.
- **Dribbble:** inspiracja do zebrania kilku przykładów typografii, kart i kompozycji; nie kopiować gotowych ekranów ani identyfikacji.
- **Lovable:** opcjonalnie do szybkiego, klikalnego prototypu po uzgodnieniu przepływu; nie zastępuje decyzji o danych ani sprawdzenia praw do assetów.
- **UI kit:** można użyć po potwierdzeniu licencji, dopasowaniu do palety i sprawdzeniu dostępności oraz responsywności.

## Proponowany rezultat do pokazania

1. Jedna plansza z kierunkiem estetycznym, uzasadnieniem, paletą i fontami.
2. Schemat przepływu od wpisania inspiracji do karty rekomendacji.
3. Makiety głównych ekranów: start, formularz, podsumowanie vibe’u i wyniki.
4. Lista pytań do wykładowcy oraz odpowiedzi/założeń, na których oparto projekt.
5. Link do Figmy lub klikalnego prototypu, jeśli jest wymagany.

## Kolejność decyzji

1. Zadać wykładowcy pytania o dane, kryteria i wymagany rezultat.
2. Zapisać odpowiedzi; niepotwierdzone kwestie oznaczyć jako założenia.
3. Rozrysować przepływ i zawartość ekranów w niskiej wierności.
4. Zatwierdzić paletę, typografię i komponenty na podstawie przepływu.
5. Przygotować makiety wysokiej wierności i sprawdzić kontrast oraz widoki mobilne.
