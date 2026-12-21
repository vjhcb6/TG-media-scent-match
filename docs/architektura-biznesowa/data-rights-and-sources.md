# Zasady danych i praw — Media Scent Match

**Data:** 14 grudnia 2026  
**Etap roadmapy:** 3. Zasady danych i praw  
**Status:** aktywny dokument roboczy; nie jest poradą prawną

## Cel

Ustalić, jakie dane wolno pokazać, skąd pochodziły i jak należy je opisać w publicznym demo. Jeśli dla treści nie da się potwierdzić źródła, licencji lub prawa do wykorzystania, element nie trafia do aplikacji.

## Zasada podstawowa

Publiczny dostęp do strony, API albo pliku nie oznacza automatycznego prawa do skopiowania i ponownego opublikowania treści.

Każdy element w aplikacji musi być sklasyfikowany jako:

- **fakt sprawdzony** — np. nazwa marki, nazwa perfum, lista oficjalnie opublikowanych nut,
- **dane redakcyjne** — własny opis nastroju, tagi i uzasadnienie dopasowania,
- **interpretacja kuratorska** — subiektywne powiązanie inspirowanej pracy z perfumami,
- **treść chroniona** — cudzy tekst, zdjęcie, okładka, plakat, fragment recenzji lub logo,
- **źródło zewnętrzne** — link, którego dane są cytowane lub do którego użytkownik jest kierowany.

## Dopuszczalne treści w MVP

1. Własne oryginalne nazwy, tagi i uzasadnienia.
2. Krótkie metadane, których użycie jest dozwolone przez sprawdzony materiał źródłowy:
   - nazwy perfum i marki,
   - nazwy utworów, filmów, książek i gier,
   - twórcy i oficjalne nazwy produktów,
   - nuty podane przez oficjalną stronę marki lub źródło o potwierdzonym dozwolonym zakresie.
3. Linki do oficjalnych stron marek i źródeł metadanych.
4. Własne ilustracje, symbole, schematy i typografia.
5. Materiały z wyraźną licencją pozwalającą na publikację — po zapisaniu licencji i warunków przypisania.

## Niedozwolone treści bez osobnego upoważnienia

- Automatycznie pobierane recenzje i dyskusje.
- Cytaty z recenzji, komentarze i teksty użytkowników bez zgody.
- Kopiowanie opisów marketingowych innych serwisów.
- Zdjęcia opakowań, logo, plakaty, okładki i grafiki promocyjne pobrane z wyszukiwarki.
- Hurtowe pobieranie baz perfum lub metadanych z API.
- Ukryte elementy strony pobrane do obejścia mechanizmu ochrony lub ograniczeń serwisu.
- Dane z API bez potwierdzonych warunków użycia dla tego konkretnego projektu.

## Opinie i recenzje

Opinie mogą zostać ręcznie przeczytane jako **wstępna inspiracja badawcza**. Nie są podstawą automatycznego rankingowania ani nie mogą być wklejane do strony.

Stosujemy następujący proces:

1. Przeczytać opinię publiczną w celach badawczych.
2. Zanotować jedynie własne, krótkie słowa kluczowe lub skojarzenia.
3. Nie zapisywać tekstu recenzji ani danych identyfikujących autora.
4. Napisać odrębne uzasadnienie własnymi słowami.
5. Jeśli uzasadnienie wymaga potwierdzonych faktów, dodać sprawdzone źródło i link.
6. Nie przedstawiać jednej opinii jako konsensusu użytkowników.

Pojedyncza opinia może być oznaczona jako „trop redakcyjny”, ale nie jako „fakt o produkcie”.

## Obrazy i grafiki

Domyślna decyzja dla MVP: **brak cudzych zdjęć w aplikacji**.

Dozwolone warianty:

- własne abstrakcyjne ilustracje,
- skromna typografia i blok koloru,
- ikony o sprawdzonym statusie licencyjnym,
- oficjalny materiał pobrany i użyty zgodnie z wyraźną licencją,
- grafika udostępniona wprost przez autora na warunkach pozwalających na to zastosowanie.

Przed użyciem licencjonowanej grafiki trzeba zapisać:

- autora lub źródło,
- URL strony z licencją,
- nazwę licencji,
- wymagania atrybucji,
- datę sprawdzenia,
- datę ważności, jeśli podano,
- sposób wykorzystania w projekcie.

## Karta źródła

Każdy rekord danych, który trafia do katalogu, powinien mieć co najmniej następujące pola w JSON:

```json
{
  "id": "record-id",
  "type": "perfume",
  "name": "Nazwa",
  "creator_or_brand": "Twórca lub marka",
  "tags": ["tag-1"],
  "source_url": "https://example.org/source",
  "source_name": "Nazwa źródła",
  "source_type": "official-brand",
  "fact_or_interpretation": "fact",
  "claimed_data": [],
  "license_or_terms_url": "https://example.org/terms",
  "usage_permission": "allowed",
  "attribution_text": "Źródło",
  "source_checked_at": "2026-12-21",
  "checked_by": "Redakcja",
  "notes": "",
  "status": "draft"
}
```

## Reguła publikacji

Treść może zostać opublikowana tylko wtedy, gdy każdy z poniższych warunków jest spełniony:

- [ ] źródło jest znane i zapisane,
- [ ] URL działa,
- [ ] treść została zaklasyfikowana jako fakt, interpretacja albo materiał chroniony,
- [ ] autorski tekst jest napisany oryginalnie,
- [ ] do faktów o nucie lub produkcie wskazano oficjalne bądź sprawdzalne źródło,
- [ ] nie skopiowano cudzej recenzji ani opisu marketingowego,
- [ ] obraz ma własne źródło lub licencję,
- [ ] nie są naruszane warunki konkretnego API lub serwisu,
- [ ] status „verified” został ustawiony w karcie źródła.

Jeżeli któregoś warunku nie da się potwierdzić: **status = blocked** i element nie trafia do publicznego demo.

## Schemat jawnego rozdziału danych

```json
{
  "verifiedFacts": {
    "name": "Nazwa",
    "brand": "Marka",
    "officialNotes": ["nuta"],
    "sourceUrl": "https://example.org/source"
  },
  "editorialCuration": {
    "moodTags": ["nastrojowy-tag"],
    "originalReason": "Oryginalne uzasadnienie",
    "confidenceLabel": "draft",
    "author": "Redakcja"
  },
  "externalLinks": {
    "brandUrl": "https://example.org/brand",
    "perfumeUrl": "https://example.org/perfume",
    "mediaUrl": null
  },
  "usageMetadata": {
    "sourceUrl": "https://example.org/source",
    "termsUrl": "https://example.org/terms",
    "licenseUrl": null,
    "checkedAt": "2026-12-21",
    "status": "draft"
  }
}
```

Przykład: fakt, że perfumy mają daną nutę, pochodzi z oficjalnej strony marki. Natomiast stwierdzenie, że zapach „pasuje do deszczowego nocnego miasta”, jest autorską interpretacją i powinno być oznaczone jako takie.

## Odrębność prawna treści

- Nazwa perfum i nazwa utworu nie są zastępowane cudzym opisem.
- Dane faktograficzne i opis marketingowy to osobne pola.
- Recenzja nie jest środkiem potwierdzającym fakt o nucie.
- Link nie przenosi własności treści ze strony zewnętrznej.
- Obraz nie staje się wolny tylko dlatego, że jest dostępny w wyszukiwarce.
- Brak poboru automatycznego nie usuwa obowiązków dotyczących ręcznie kopiowanych danych.

## Obecne decyzje dla MVP

| Element | Decyzja |
|---|---|
| Inspiracje medialne | Użytkownik wpisuje do 3 własnych pozycji (tytuł, autor/twórca/wykonawca, typ i opcjonalne własne skojarzenie); projekt nie utrzymuje gotowego katalogu mediów ani nie pobiera metadanych z platform |
| Dane perfum | Mała, ręcznie opracowana pula z zapisanymi źródłami faktów; bez pełnego backendu |
| Recenzje | Nie kopiować; ręcznie używać jedynie jako trop redakcyjny |
| Nuty | Tylko po weryfikacji oficjalnym lub jasno oznaczonym źródłem |
| Zdjęcia | Najlepiej własne; licencjonowane tylko po sprawdzeniu warunków |
| API | Bez integracji runtime przed osobnym audytem warunków |
| Ranking | Bez automatycznej analizy cudzych treści |
| Treści publiczne | Tylko z statusem „verified” |
| Niejasne prawa | Brak treści w demo |

## Weryfikacja przed premierą

Przed publikacją należy ponownie sprawdzić:

1. czy strony źródłowe nadal działają,
2. czy warunki serwisów nie zmieniły się,
3. czy każdy użyty obraz ma zgodę lub licencję,
4. czy nie pozostały fragmenty cudzych recenzji,
5. czy wszystkie źródła faktów są widoczne dla użytkownika,
6. czy aplikacja jasno mówi, że dopasowanie jest subiektywne,
7. czy nie ma ukrytych zależności od API bez sprawdzonych warunków.

## Wynik etapu 3

Etap 3 uznajemy za wykonany po stworzeniu i wypełnieniu małej listy rekordów zgodnie z kartą źródła oraz po ustaleniu statusów **verified** lub **blocked** dla treści przeznaczonych do MVP.
