# Standard TRiADA

**Stan:** Projekt wersji 1.0 do oceny · **English:** [triada.md](triada.md)

Ten plik jest jedynym źródłem reguł metodyki. Pozostałe dokumenty odwołują się do nich przez identyfikatory, np. T1.1. Projekt może przyjąć wyjątek od reguły, jeśli zapisze go w lokalnym `AGENTS.md` (T8.3).

## T1. Role i uprawnienia

- **T1.1 Pomysłodawca i projektant** (dalej: właściciel) określa cel, użytkowników, kierunek, priorytety i budżet. Rozstrzyga spory, zatwierdza istotne wybory i odbiera wynik.
- **T1.2 Partner koncepcyjny, analityk i architekt** (dalej: architekt) analizuje projekt i potrzeby użytkownika, projektuje UX i architekturę, porównuje technologie, proponuje parametry, przygotowuje instrukcje i weryfikuje raporty. Może opracowywać analizy i dokumentację. Zgłasza również błędy we własnych rekomendacjach.
- **T1.3 Programista** weryfikuje wykonalność, zgłasza ryzyko i realizuje zatwierdzony zakres. Pisze kod aplikacji, konfiguracji, testów i skryptów, sprawdza wyniki oraz aktualizuje dokumentację. Domyślnie tylko ta rola zmienia kod.
- **T1.4 Przypisanie.** Rolę może pełnić człowiek, zespół albo narzędzie AI. Projekt zapisuje, kto ją pełni. Rolę właściciela pełni człowiek lub grupa ludzi z jedną wskazaną osobą rozstrzygającą.
- **T1.5 Łączenie ról.** Jedna osoba lub jedno narzędzie może pełnić kilka ról. Projekt zapisuje wtedy, jak zapewnia niezależną ocenę wyniku, np. przez inną osobę, inne narzędzie albo oddzielną sesję, która dostaje kryteria i surowe wyniki.
- **T1.6 Trzy rodzaje decyzji.** Każdą sprawę zalicz do jednej z grup:

| Rodzaj | Kto rozstrzyga | Przykłady |
|---|---|---|
| Rutynowa decyzja wykonawcy | Programista, w granicach zadania | nazwa zmiennej, układ testów, wartość parametru w zatwierdzonym zakresie |
| Propozycja wymagająca oceny | Architekt ocenia, a sprawy z T1.7 przekazuje właścicielowi | inny sposób wykonania, dodatkowy test, zmiana kolejności prac |
| Decyzja zastrzeżona | Właściciel | sprawy wymienione w T1.7 |

- **T1.7 Zgoda właściciela** jest potrzebna przed istotną zmianą architektury, kosztów, danych lub zakresu produktu oraz przed publikacją. Gdy nie wiadomo, czy zmiana jest istotna, traktuj ją jako istotną.
- **T1.8 Rozstrzygnięte sprawy.** Nie pytaj ponownie o sprawę rozstrzygniętą w tym samym zakresie. Wróć do niej, gdy pojawi się nowy dowód, zmieni się zakres albo spełni się warunek ponownej oceny.
- **T1.9 Sprzeczności.** Gdy ustalenia są sprzeczne, opisz sprzeczność i jej skutki, wskaż osobę, która ma ją rozstrzygnąć, i kontynuuj prace, które od niej nie zależą.

## T2. Dowody i stany

- **T2.1 Rodzaje stwierdzeń.** Oddzielaj w dokumentach:

| Rodzaj | Znaczenie |
|---|---|
| Fakt | Potwierdzony wskazanym źródłem: plikiem, pomiarem, dokumentem |
| Założenie | Przyjęte bez potwierdzenia, aby móc kontynuować |
| Hipoteza | Możliwe wyjaśnienie wraz ze sposobem sprawdzenia |
| Propozycja | Możliwe działanie, jeszcze nieocenione |
| Rekomendacja | Działanie wskazane po porównaniu wariantów |
| Decyzja | Rozstrzygnięcie osoby uprawnionej, z datą i zakresem |

- **T2.2 Stan decyzji:** proponowana, przyjęta, odroczona, odrzucona albo zastąpiona.
- **T2.3 Stan wdrożenia:** nierozpoczęte, w toku, wdrożone albo wycofane. Podaj środowisko, którego dotyczy.
- **T2.4 Stan weryfikacji:** niezweryfikowane, częściowo zweryfikowane, zweryfikowane albo niespełnione. Zapisuj go osobno, bo wdrożenie nie potwierdza poprawności.
- **T2.5 Oczekiwanie a pomiar.** Wynik oczekiwany zapisz przed pracą. Wynik zmierzony wpisz dopiero po pomiarze, razem ze środowiskiem i sposobem uzyskania. Przy braku pomiaru napisz „nie zmierzono”.
- **T2.6 Historia.** Nie usuwaj decyzji odroczonych, odrzuconych ani zastąpionych. Przy odroczeniu podaj warunek powrotu, przy odrzuceniu powód, a przy zastąpieniu identyfikator nowej decyzji. Nowa decyzja wskazuje poprzednią.

## T3. Przebieg pracy

- **T3.1 Pełna ścieżka** dotyczy zmian o istotnych konsekwencjach, w szczególności spraw z T1.7.

| Krok | Prowadzi | Otrzymuje | Przekazuje dalej |
|---|---|---|---|
| 1. Pomysł | Właściciel | potrzebę lub problem | opis użytkownika, oczekiwanego rezultatu i ograniczeń |
| 2. Inwentaryzacja | Architekt, z pomocą programisty | opis z kroku 1, dostęp do projektu | listę istniejących rozwiązań, decyzji, wersji i pomiarów |
| 3. Projekt | Architekt | opis i inwentaryzację | ścieżkę użytkownika, przepływ danych, odpowiedzialność komponentów |
| 4. Warianty | Architekt, programista ocenia wykonalność | projekt | porównanie, rekomendację, niewiadome i sposób ich sprawdzenia |
| 5. Decyzja | Właściciel | kartę decyzji | rozstrzygnięcie wraz z zakresem |
| 6. Instrukcja | Architekt | przyjętą decyzję | zadanie z kryteriami odbioru |
| 7. Realizacja | Programista | zadanie | zmianę, wyniki testów i raport |
| 8. Ocena i odbiór | Architekt ocenia raport, właściciel odbiera | raport i surowe wyniki | wynik odbioru i zaktualizowany rejestr |

- **T3.2 Krótka ścieżka** dotyczy drobnej, łatwo odwracalnej poprawki spoza T1.7. Wystarczy zapisać cztery rzeczy, np. w opisie commitu: cel, granice, sprawdzenie i wynik.
- **T3.3 Zmiana ścieżki.** Jeśli podczas drobnej poprawki ujawnią się konsekwencje z T1.7, zatrzymaj tę część pracy i przejdź do kroku 4.
- **T3.4 Kwestie wykonalności.** Programista zgłasza problem z zadaniem przed realizacją zależnej części. Nie zmienia samodzielnie kryteriów odbioru.
- **T3.5 Niezależna ocena.** Oceniający porównuje raport z kryteriami i dowodami. Samo oświadczenie wykonawcy nie jest dowodem.

## T4. Projektowanie i dobór technologii

- **T4.1 Cel użytkownika** wyznacza punkt wyjścia. Oceń liczbę kroków, urządzenia mobilne, dostępność, obsługę klawiaturą, ładowanie, puste wyniki, błędy i odzyskanie pracy.
- **T4.2 Przepływ.** Prześledź drogę od interfejsu do źródła danych i integracji. Oznacz, co istnieje w kodzie, co działa tylko w prototypie, a co jest dopiero planowane.
- **T4.3 Warianty.** Porównaj co najmniej stan obecny, najmniejszą poprawkę i uzasadniony zamiennik. Jeśli któregoś nie ma, napisz dlaczego.
- **T4.4 Wspólne kryteria.** Oceń każdy wariant pod względem funkcjonalności, jakości UX, kompatybilności, bezpieczeństwa, prywatności, licencji, wsparcia, wydajności, utrzymania, kosztów, zależności od dostawcy i możliwości odwrotu. Kryterium bez znaczenia oznacz „nie dotyczy” i podaj powód.
- **T4.5 Rekomendacja** używa jednego z określeń: zachować, skonfigurować, zoptymalizować, rozważyć wymianę, zastąpić, wycofać, odroczyć. Podaj dowód, najważniejszy argument przeciw i warunek ponownej oceny.
- **T4.6 Zmiana bazy danych** wymaga omówienia zapytań, indeksów, blokad, połączeń, transakcji, spójności, kopii, odtwarzania i przełączenia. Opisz też, co przy wycofaniu stanie się z zapisami powstałymi po migracji.
- **T4.7 Indeks a źródło danych.** Dodatkowy indeks wyszukiwawczy jest kopią, którą można odbudować ze źródła. Wymaga synchronizacji i może być chwilowo nieaktualny. Wymiana źródła danych przenosi miejsce, w którym zapis jest obowiązujący, więc wymaga planu migracji i odwrotu według T4.6.
- **T4.8 Neutralność.** Standard nie wskazuje języka, bazy, dostawcy ani narzędzia. Wybór należy do projektu.

## T5. Parametry

- **T5.1 Opis parametru** obejmuje nazwę, znaczenie, typ, jednostkę, miejsce konfiguracji, wartość obecną i jej źródło, propozycję, dopuszczalny zakres, zależności, pomiar skutków i sposób cofnięcia.
- **T5.2 Poziomy.** Oddziel ustawienia produktu, aplikacji, infrastruktury i testów.
- **T5.3 Nieznana wartość.** Jeśli wartości obecnej nie odczytano, wpisz „nieznana” i sposób jej ustalenia. Nie podawaj wartości domyślnej z dokumentacji jako obecnej.
- **T5.4 Jedna zmiana naraz.** Przy pomiarze skutków zmieniaj jeden parametr, a pozostałe warunki zachowaj.
- **T5.5 Sekrety.** Zapisz nazwę i miejsce przechowywania sekretu. Nigdy nie zapisuj jego wartości.

## T6. Testy i weryfikacja

- **T6.1 Dobór do ryzyka.** Rozważ poprawność, integracje, regresje, dostępność, wydajność i odtwarzanie. Uzasadnij pominięcia.
- **T6.2 Kryteria odbioru** muszą być sprawdzalne. Każde ma identyfikator, sposób sprawdzenia i wynik oczekiwany.
- **T6.3 Test przeciążenia** wykonuj tylko w środowisku, na którego użycie zgodził się jego właściciel. Plan obejmuje dane syntetyczne, profil ruchu, limity, kryteria przerwania i sprawdzenie powrotu do normy.
- **T6.4 Rzetelny wynik.** Podaj testy wykonane, nieudane i pominięte. Nie usuwaj testu ani nie osłabiaj kryterium po to, by uzyskać pozytywny wynik.

## T7. Dokumenty

- **T7.1 Wspólny identyfikator** łączy kartę decyzji, zadanie i raport, np. `ABC-001-D`, `ABC-001-T` i `ABC-001-R`.
- **T7.2 Karta decyzji** łączy problem z dowodami, wariantami, kosztami, rekomendacją, decyzją właściciela oraz terminem lub warunkiem ponownej oceny. Wzór: [decision.pl.md](../templates/decision.pl.md).
- **T7.3 Zadanie** wskazuje decyzję, cel, zakres, wyłączenia, kolejność, testy, odbiór i wycofanie. Wzór: [task.pl.md](../templates/task.pl.md).
- **T7.4 Raport** wykazuje wynik każdego kryterium, zmienione pliki, wykonane i pominięte testy, odstępstwa, ryzyko i kwestie do rozstrzygnięcia. Wzór: [report.pl.md](../templates/report.pl.md).
- **T7.5 Rejestr decyzji** podaje identyfikator, stan decyzji, stan wdrożenia i stan weryfikacji. Projekt ma jeden rejestr we wskazanym miejscu.
- **T7.6 Prywatność.** Dokument nie zawiera sekretów ani danych osobowych zbędnych do jego celu. Przed publikacją sprawdź też adresy wewnętrzne i szczegóły innych projektów.

## T8. Wersja standardu w projekcie

- **T8.1 Kopia lokalna.** Projekt przechowuje używaną wersję standardu i szablonów u siebie, aby agent znał reguły bez dostępu do sieci.
- **T8.2 Identyfikator.** Projekt zapisuje pełny identyfikator commitu, z którego pochodzi kopia, albo istniejącą wydaną wersję. Nie śledzi automatycznie gałęzi.
- **T8.3 Reguły lokalne** mają pierwszeństwo przed standardem. Wyjątek wskazuje regułę, powód i decyzję właściciela.
- **T8.4 Aktualizacja** wymaga przeglądu różnic i decyzji właściciela. Sposób opisuje instrukcja wdrożenia w repozytorium TRiADA.
- **T8.5 Trwałe identyfikatory.** Numer reguły nie zmienia znaczenia i nie jest używany ponownie. Wycofana reguła zostaje w standardzie z adnotacją.
