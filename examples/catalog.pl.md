# Przykład: brakujące wyniki w katalogu książek

**English:** [catalog.md](catalog.md) · **Reguły:** [standard TRiADA](../standards/triada.pl.md)

**Wszystkie dane są fikcyjne.** Dotyczy to projektu, osób, dat i liczb, także tych w kolumnie „Zmierzono”. Pokazują sposób wypełnienia dokumentów i nie są wynikiem prawdziwego testu.

Sprawa KAT-001 przechodzi przez trzy dokumenty: [kartę decyzji](#kat-001-d-karta-decyzji), [zadanie](#kat-001-t-zadanie) i [raport](#kat-001-r-raport). Każdy powstał ze wzoru z katalogu [templates](../templates/decision.pl.md) i pomija pola, które w tej sprawie niczego nie wnoszą.

## Punkt wyjścia

Czytelniczka wybiera w katalogu język i dziedzinę. Czasem widzi pustą listę, choć biblioteka ma pasujące książki. Właściciel chce, aby filtry pokazywały wszystkie pasujące pozycje, a katalog nadal działał szybko na telefonie. Nie planuje nowych kosztów stałych.

## KAT-001-D: karta decyzji

- Stan decyzji: przyjęta
- Autor i data: architekt, 2030-01-10
- Zastępuje: brak

### Dowody i niewiadome

| Rodzaj | Stwierdzenie | Źródło albo sposób sprawdzenia |
|---|---|---|
| Fakt | 13 z 60 zapytań wzorcowych zwraca niepełną listę | Porównanie z listą przygotowaną wprost z danych |
| Fakt | Aplikacja pobiera 200 najtrafniejszych książek, a dopiero potem stosuje filtry | Odczyt kodu zapytania |
| Fakt | Opóźnienie p95 wynosi 180 ms | Pomiar w środowisku testowym |
| Założenie | 60 zapytań dobrze odzwierciedla użycie katalogu | Podważy je porównanie z anonimową statystyką filtrów |
| Hipoteza | Pasujące książki spoza pierwszych 200 giną przed filtrowaniem | Zastosować filtry przed limitem i powtórzyć pomiar |

Przepływ: formularz filtrów → usługa katalogu → baza książek → filtrowanie w usłudze → lista. Wszystkie elementy istnieją w kodzie. Oddzielna wyszukiwarka nie istnieje nawet jako prototyp.

### Warianty

| Kryterium | W0: stan obecny | W1: zmiana interfejsu | W2: poprawa zapytania | W3: oddzielna wyszukiwarka |
|---|---|---|---|---|
| Funkcjonalność | Gubi wyniki | Nadal gubi wyniki | Filtry przed limitem usuwają przypuszczalną przyczynę | Może usunąć przyczynę i dodać nowe funkcje |
| Jakość UX i dostępność | Pusta lista bez wyjaśnienia | Komunikat i przycisk czyszczenia filtrów | Pełna lista, komunikat można dołączyć | Zależy od osobnych prac nad interfejsem |
| Kompatybilność | Bez zmian | Bez zmian | Ten sam interfejs usługi | Nowa integracja |
| Bezpieczeństwo | Bez zmian | Bez zmian | Bez zmian | Dodatkowa usługa do zabezpieczenia |
| Prywatność | Bez zmian | Bez zmian | Bez zmian | Zapytania trafiają do kolejnego komponentu |
| Licencja | Bez zmian | Bez zmian | Bez zmian | Do sprawdzenia po wyborze produktu |
| Wsparcie | Obecny zespół | Obecny zespół | Obecny zespół | Potrzebna nowa wiedza |
| Wydajność | p95 180 ms | Bez zmian | Do zmierzenia, cel do 300 ms | Nieznana |
| Utrzymanie | Zgłoszenia czytelników | Małe | Jeden dodatkowy indeks bazy | Synchronizacja i monitoring |
| Koszt wdrożenia i stały | Brak | 1 dzień, bez stałego | 3 dni, bez stałego | 15 dni i stały koszt usługi |
| Zależność od dostawcy | Bez zmian | Bez zmian | Bez zmian | Możliwa |
| Możliwość odwrotu | Nie dotyczy, brak zmiany | Łatwa | Łatwa, bez zmiany danych | Średnia, źródłem pozostaje baza |

W3 dodaje indeks, który można odbudować z bazy. Nie wymienia źródła danych (T4.7). W2 dodaje do obecnej bazy indeks na polach języka i dziedziny. Przyspiesza on odczyt, ale zajmuje miejsce i trochę spowalnia zapis.

### Parametr

| Pole | Treść |
|---|---|
| Nazwa i znaczenie | `catalog.candidate_limit`, największa liczba książek przekazanych do sortowania |
| Poziom | Aplikacja |
| Typ i jednostka | Liczba całkowita, książki |
| Miejsce konfiguracji | Plik konfiguracji usługi katalogu |
| Wartość obecna i źródło | 200, odczytana z pliku konfiguracji |
| Propozycja | Najmniejsza spośród 200, 500 i 1000, która spełnia K1 i K2 |
| Dopuszczalny zakres | 200–1000 |
| Zależności | Kolejność filtrowania, indeks bazy, pamięć usługi |
| Pomiar skutków | Kompletność 60 zapytań i opóźnienie p95 na tych samych danych |
| Cofnięcie | Przywrócić 200 i ponownie uruchomić usługę |

### Rekomendacja

- **Zoptymalizować** zapytanie według W2 i dołączyć komunikat z W1. Kod pokazuje, że limit działa przed filtrami. Samo W1 wyjaśniłoby brak wyników, ale by ich nie przywróciło.
- **Odroczyć** W3. Obecne potrzeby nie uzasadniają stałego kosztu i synchronizacji.
- Najważniejszy argument przeciw: limit nadal istnieje, więc po rozroście katalogu problem może wrócić.
- Rezultat oczekiwany: 60 z 60 pełnych list i p95 do 300 ms.
- Ponowna ocena: gdy największy zbiór po filtrach przekroczy 800 książek albo p95 przekroczy 300 ms.

### Decyzja właściciela

Przyjęto W2 z komunikatem z W1. W3 odroczono do spełnienia warunku ponownej oceny. Zgoda obejmuje środowisko testowe i limit 200–1000. Wdrożenie dla czytelników wymaga osobnej zgody. Właściciel, 2030-01-11.

## KAT-001-T: zadanie

- Decyzja: KAT-001-D, przyjęta 2030-01-11
- Wykonawca: programista

**Cel:** czytelnik po wybraniu filtrów widzi wszystkie pasujące książki albo jasny komunikat, że ich nie ma.

**Zakres:** filtry stosowane w zapytaniu przed limitem, indeks na polach języka i dziedziny, komunikat o pustej liście z przyciskiem czyszczenia filtrów, dobór limitu.

**Wyłączenia:** oddzielna wyszukiwarka, zmiana sortowania, zmiana danych książek i wdrożenie dla czytelników.

**Swoboda wykonawcy:** wybór limitu spośród 200, 500 i 1000 zgodnie z regułą z karty.

**Kolejność:**

1. Powtórz pomiar stanu wyjściowego na fikcyjnym zbiorze 40 000 książek.
2. Dodaj indeks i zastosuj filtry przed limitem.
3. Zmierz limity 200, 500 i 1000. Zmieniaj tylko limit.
4. Dodaj komunikat, wykonaj testy i przygotuj raport.

| Kryterium | Sposób sprawdzenia | Wynik oczekiwany |
|---|---|---|
| K1 | Porównanie 60 zapytań z listą wzorcową | 60 z 60 pełnych list |
| K2 | p95 z 1000 kolejnych żądań, po jednym naraz, po 100 żądaniach rozgrzewki | Do 300 ms |
| K3 | Filtry bez pasujących książek na ekranie o szerokości 360 px | Widoczny komunikat i przycisk |
| K4 | Obsługa filtrów i przycisku samą klawiaturą | Wszystkie czynności możliwe |
| K5 | Odczyt komunikatu czytnikiem ekranu | Komunikat odczytany bez przenoszenia fokusu |

**Pomiar kompletności:** dla każdego zapytania porównaj identyfikatory zwróconych książek z listą wzorcową. Lista jest pełna, gdy oba zbiory są równe. Jedna brakująca lub nadmiarowa książka oznacza listę niepełną.

**Testy pominięte:** przeciążenie, ponieważ profil ruchu się nie zmienia. K2 mierzy opóźnienie przy pojedynczych żądaniach.

**Wycofanie:** przy spadku kompletności lub p95 ponad 300 ms przywróć poprzednią wersję usługi i limit 200, następnie usuń indeks. Dane książek pozostają bez zmian. Powrót potwierdza pomiar zgodny ze stanem wyjściowym: 47 z 60 i około 180 ms.

## KAT-001-R: raport

- Zadanie: KAT-001-T
- Wykonawca i data: programista, 2030-01-16
- Wdrożenie: wdrożone w środowisku testowym, nierozpoczęte dla czytelników
- Weryfikacja: częściowo zweryfikowane

### Dobór parametru

| Ustawienie | Pełne listy | p95 |
|---|---|---|
| Stan wyjściowy, limit 200, filtry po limicie | 47 z 60 | 180 ms |
| Filtry przed limitem, limit 200 | 56 z 60 | 150 ms |
| Filtry przed limitem, limit 500 | 59 z 60 | 190 ms |
| Filtry przed limitem, limit 1000 | 60 z 60 | 240 ms |

Wybrano 1000, najmniejszą sprawdzoną wartość spełniającą K1 i K2. Największy zbiór po filtrach liczył 640 książek, dlatego limit 500 nie wystarczył. Pomiar potwierdził hipotezę z karty: sama zmiana kolejności poprawiła 9 zapytań, a wyższy limit pozostałe 4.

### Wyniki kryteriów

| Kryterium | Oczekiwano | Zmierzono (dane fikcyjne) | Ocena | Dowód i środowisko |
|---|---|---|---|---|
| K1 | 60 z 60 | 60 z 60 | Spełnione | Zapis porównania, środowisko testowe |
| K2 | Do 300 ms | 240 ms | Spełnione | Zapis 1000 żądań, środowisko testowe |
| K3 | Komunikat i przycisk | Oba widoczne | Spełnione | Zrzut ekranu 360 px |
| K4 | Wszystkie czynności | Wszystkie możliwe | Spełnione | Lista wykonanych kroków |
| K5 | Komunikat odczytany | Nie zmierzono | Niesprawdzone | Brak czytnika ekranu w środowisku |

„Oczekiwano” przepisano z zadania sprzed realizacji. „Zmierzono” pochodzi z zapisów pomiaru. Przy K5 nie wpisano wyniku na podstawie samego kodu.

### Zmiany, testy i ryzyko

| Plik | Zmiana |
|---|---|
| `catalog/query` | Filtry przed limitem |
| `catalog/config` | Limit z 200 na 1000 |
| `catalog/migrations/add-filter-index` | Indeks na polach języka i dziedziny |
| `catalog/ui/empty-state` | Komunikat i przycisk |

- Testy: poprawność i regresja sortowania zaliczone, wycofanie zaliczone, czytnik ekranu i przeciążenie pominięte.
- Odstępstwa: nie wykonano sprawdzenia K5.
- Ryzyko: zbiór większy niż 1000 książek znów będzie niepełny. Warunek 800 z karty daje czas na reakcję.
- Do rozstrzygnięcia przez właściciela: K5 i zgoda na wdrożenie dla czytelników.

### Niezależna ocena

Architekt przeliczył K1 i K2 z zapisów pomiaru i uzyskał te same wartości. Pliki mieszczą się w zakresie. Zalecił sprawdzenie K5 przed wdrożeniem dla czytelników. 2030-01-17.

### Odbiór właściciela

Odebrano z uwagami, 2030-01-18. Wdrożenie dla czytelników czeka na K5, które sprawdzi osobne zadanie KAT-002.

Wpis w rejestrze:

| Identyfikator | Temat | Decyzja | Wdrożenie | Weryfikacja | Zastępuje lub zastąpiona przez |
|---|---|---|---|---|---|
| KAT-001 | Pełne wyniki po filtrach | Przyjęta, W3 odroczony | Wdrożone w środowisku testowym | Częściowo zweryfikowane, brak K5 | Brak |

## Dla porównania: krótka ścieżka

Literówka na przycisku „Wyczyść fitry” nie wymaga karty decyzji (T3.2). Wystarczy opis:

- Cel: poprawić napis na „Wyczyść filtry”.
- Granice: tylko tekst przycisku.
- Sprawdzenie: otworzyć pustą listę i przeczytać przycisk.
- Wynik: napis poprawny.
