# TRiADA — instrukcja dla Claude Code

Przygotuj pierwszą roboczą wersję metodyki TRiADA w istniejącym publicznym repozytorium [tslowinski/TRiADA](https://github.com/tslowinski/TRiADA). Pracuj wyłącznie w tym projekcie. Oddaj właścicielowi projektu lokalny commit i raport do oceny. Nie wysyłaj zmian na GitHub, nie twórz wydania, tagu ani PR. Nie zmieniaj ustawień repozytorium.

## 1. Co ma otrzymać użytkownik

Osoba rozpoczynająca nowy projekt ma po lekturze README umieć podzielić odpowiedzialność, opisać problem, porównać rozwiązania, zatwierdzić wybór, przekazać zadanie do realizacji i sprawdzić wynik. Przygotuj też ścieżkę dla istniejącego projektu z własnym AGENTS.md. Całość musi działać po pobraniu samej dokumentacji, bez konta u określonego dostawcy AI, dodatkowych usług ani prywatnych zależności.

Zachowaj pisownię **TRiADA** z małym „i”. Nie rozwijaj nazwy jako skrótu. Użyj roboczego podtytułu „Human–AI Collaboration & Engineering Framework” i polskiego opisu „Od pomysłu, przez architekturę, do realizacji”. Oznacz stan jako „Projekt wersji 1.0 do oceny”. Zatwierdzona jest nazwa. Podtytuł, treść standardu i pierwsze wydanie pozostają do odbioru.

## 2. Przygotowanie repozytorium

1. Sprawdź katalog roboczy, uprawnienia, adres origin, stan plików i gałęzie zdalne. Jeśli trzeba, sklonuj istniejące repozytorium do nowego katalogu. Nie twórz kolejnego repozytorium na GitHubie.
2. Jeśli repozytorium nadal jest puste, pracuj na początkowej lokalnej gałęzi main, o ile zdalne ustawienia nie wskazują innej nazwy. Utwórz pierwszy lokalny commit z kompletem dokumentacji. Nie zakładaj istnienia origin/main ani możliwości otwarcia PR bez gałęzi bazowej.
3. Jeżeli pojawiła się historia, przeczytaj obowiązujące instrukcje, pobierz aktualną gałąź domyślną i utwórz od niej claude/triada-foundation. Zachowaj istniejące zmiany. Tuż przed raportem ponownie sprawdź stan zdalny. Opisz ewentualne rozbieżności.
4. To repozytorium jest publiczne. Napisz dokumenty własnymi słowami. Nie kopiuj prywatnych plików, rozmów, adresów wewnętrznych, danych osób, sekretów ani szczegółów innych projektów. Nie uzależniaj instrukcji od prywatnych odnośników. Nie wybieraj licencji za właściciela. W raporcie wskaż, że warunki ponownego wykorzystania wymagają decyzji przed ogłoszeniem otwartego wydania.

## 3. Pliki i ich zadania

Przygotuj poniższy zestaw. Nawiasy klamrowe oznaczają dwie osobne wersje językowe. Najpierw opracuj polską, następnie równoważną angielską. Wersje językowe połącz względnymi odnośnikami. Stosuj angielskie nazwy plików pisane małymi literami z łącznikami poza konwencjonalnymi nazwami głównymi.

| Plik | Oczekiwany rezultat |
|---|---|
| README.md i README.en.md | Polski punkt wejścia i odpowiednik angielski. Cel, status, trzy role, szybki start, przykład, spis dokumentów i procedura sprawdzenia. |
| AGENTS.md | Zasady utrzymywania samej TRiADY, odpowiedzialność, języki, gałęzie, prywatność, aktualizacja wersji i odbiór. |
| CLAUDE.md | Jedna linia z importem @AGENTS.md. |
| standards/triada{.pl.md,.md} | Jedno źródło reguł metodyki w dwóch językach. Nadaj regułom stabilne identyfikatory, np. T1.1. |
| docs/adoption{.pl.md,.md} | Wdrożenie w nowym i istniejącym projekcie, aktualizacja i wycofanie wersji. |
| templates/project-agents{.pl.md,.md} | Fragment do włączenia do lokalnego AGENTS.md. Zachowaj miejsce na wyjątki i decyzje właściciela. |
| templates/decision{.pl.md,.md} | Karta decyzji z porównaniem wariantów i tabelą parametrów. |
| templates/task{.pl.md,.md} | Instrukcja wykonawcza dla programisty. |
| templates/report{.pl.md,.md} | Raport z realizacji i lista kontrolna odbioru. |
| examples/catalog{.pl.md,.md} | Jeden spójny przykład od problemu do oceny wyniku. |
| CHANGELOG.md | Dwujęzyczna sekcja zmian niewydanych. |

Nie twórz pustych katalogów, aplikacji, pakietu instalacyjnego, automatyzacji CI ani osobnego serwisu WWW. Nie powtarzaj pełnego standardu w README i szablonach.

## 4. Treść standardu

### Trzy role i uprawnienia

W publicznym standardzie stosuj nazwy ról. Opisz możliwość przypisania różnych ludzi i narzędzi. W naszej pracy role pełnią następujące osoby i narzędzia.

- **Pomysłodawca i projektant — właściciel projektu.** Określa cel, użytkowników, kierunek, priorytety i budżet. Rozstrzyga spory, zatwierdza istotne wybory i odbiera wynik.
- **Partner koncepcyjny, analityk i architekt — ChatGPT.** Analizuje projekt i potrzeby użytkownika, projektuje UX i architekturę, porównuje technologie, proponuje parametry, przygotowuje instrukcje i weryfikuje raporty. Może opracowywać analizy i dokumentację. Zgłasza również błędy we własnych rekomendacjach.
- **Programista — Claude Code.** Weryfikuje wykonalność, zgłasza ryzyko, realizuje zatwierdzony zakres, pisze kod aplikacji, konfiguracji, testów i skryptów, sprawdza wyniki oraz aktualizuje dokumentację. W naszym modelu ma wyłączność na zmiany kodu.

W szablonie projektu pozostaw pola na konkretne przypisania. Rozróżnij rutynową decyzję wykonawcy, propozycję wymagającą oceny i decyzję zastrzeżoną dla właściciela. Istotna zmiana architektury, kosztów, danych, zakresu produktu lub publikacja wymaga zgody właściciela. Nie ponawiaj pytania o sprawę już rozstrzygniętą w tym samym zakresie. Jeśli ujawni się sprzeczność, opisz jej skutki i kontynuuj niezależne prace.

### Przebieg pracy

Pokaż, kto prowadzi każdy krok, co otrzymuje i co przekazuje dalej.

1. Pomysł, użytkownik, oczekiwany rezultat i ograniczenia.
2. Inwentaryzacja istniejącego projektu, decyzji, wersji i pomiarów.
3. Projekt ścieżki użytkownika, danych i odpowiedzialności komponentów.
4. Warianty, rekomendacja, niewiadome i sposób ich sprawdzenia.
5. Decyzja właściciela wraz z zakresem.
6. Instrukcja wykonawcza z kryteriami odbioru.
7. Implementacja, testy i raport.
8. Niezależna ocena raportu, odbiór przez właściciela i aktualizacja rejestru.

Dla drobnej poprawki pokaż krótką ścieżkę z celem, granicami, sprawdzeniem i wynikiem. Pełną kartę decyzji stosuj do zmian o istotnych konsekwencjach. Oddzielaj fakty, założenia, hipotezy, propozycje, rekomendacje i decyzje. Osobno oznaczaj wdrożenie i weryfikację. Uwzględnij odroczenie, odrzucenie i zastąpienie wcześniejszej decyzji z zachowaniem historii.

### Projektowanie i dobór technologii

- Zacznij od celu użytkownika. Oceń liczbę kroków, urządzenia mobilne, dostępność, klawiaturę, ładowanie, puste wyniki, błędy i odzyskanie pracy.
- Prześledź przepływ od interfejsu do źródła danych i integracji. Ustal, co istnieje w kodzie, co działa tylko w prototypie i co dopiero zaplanowano.
- Porównaj według wspólnych kryteriów stan obecny, najmniejszą poprawkę i uzasadniony zamiennik. Uwzględnij funkcjonalność, jakość UX, kompatybilność, bezpieczeństwo, prywatność, licencję, wsparcie, wydajność, utrzymanie, koszty, zależność od dostawcy i możliwość odwrotu.
- Stosuj rekomendacje „zachować”, „skonfigurować”, „zoptymalizować”, „rozważyć wymianę”, „zastąpić”, „wycofać” i „odroczyć”. Podaj dowód, najważniejszy argument przeciw rekomendacji oraz warunek ponownej oceny.
- Przy zmianie bazy uwzględnij zapytania, indeksy, blokady, połączenia, transakcje, spójność, kopie, odtwarzanie, przełączenie i zachowanie zapisów powstałych po migracji. Wyjaśnij różnicę między dodatkowym indeksem wyszukiwawczym a wymianą źródła danych.
- Przy parametrze podaj nazwę, znaczenie, typ, jednostkę, miejsce konfiguracji, wartość obecną i źródło, propozycję, dopuszczalny zakres, zależności, pomiar skutków i cofnięcie. Oddziel ustawienia produktu, aplikacji, infrastruktury i testów. Nie zapisuj wartości sekretów.
- Testy dobierz do ryzyka. Uwzględnij poprawność, integracje, regresje, dostępność, wydajność oraz odtwarzanie. Przy przeciążeniu opisz autoryzowane środowisko, dane syntetyczne, profil ruchu, limity, kryteria przerwania i powrót do normy. W ramach tego zadania nie uruchamiaj testów obciążeniowych.

## 5. Szablony, przykład i przenoszenie między projektami

Karta decyzji ma łączyć problem z dowodami, wariantami, kosztami, rekomendacją, decyzją właściciela i terminem lub warunkiem ponownej oceny. Zadanie ma wskazywać decyzję, cel, zakres, wyłączenia, kolejność, testy, odbiór i wycofanie. Raport ma wykazywać wynik każdego kryterium, zmienione pliki, wykonane i pominięte testy, odstępstwa, ryzyko i kwestie do rozstrzygnięcia.

Użyj fikcyjnego katalogu książek. Po wybraniu filtrów czasem brakuje wyników. Porównaj zmianę interfejsu, optymalizację zapytania i oddzielną wyszukiwarkę. Pokaż jeden zmienny parametr i sposób pomiaru poprawności oraz opóźnienia. Przeprowadź ten sam przypadek przez kartę decyzji, instrukcję i raport. Połącz dokumenty wspólnym identyfikatorem. Dane demonstracyjne oznacz jako fikcyjne. Pokaż, jak odróżnić wynik oczekiwany od rzeczywiście zmierzonego.

W instrukcji adopcji pokaż dwie ścieżki. W nowym projekcie skopiuj wzorzec, przypisz role i określ lokalne reguły. W istniejącym porównaj AGENTS.md z wzorcem, zachowaj dotychczasowe decyzje i przedstaw konflikty do rozstrzygnięcia. Wyjaśnij, które pliki użytkownik powinien mieć lokalnie, aby agent znał reguły bez dostępu do sieci. Zapisz wersję lub identyfikator wybranego commitu w projekcie korzystającym ze standardu. Opisz przegląd różnic i świadomą aktualizację. Nie używaj nieistniejącego tagu ani automatycznego śledzenia main. Nie zmieniaj teraz innych projektów.

## 6. Weryfikacja i raport dla właściciela projektu

Przed oddaniem pracy sprawdź i podaj wynik każdego punktu.

- Wszystkie względne odnośniki, ścieżki, kotwice i import CLAUDE.md działają z uwzględnieniem wielkości liter.
- Wersje PL i EN mają zgodne reguły, identyfikatory i decyzje. Nazwa TRiADA ma poprawną pisownię.
- Czytelnik może przejść od README do przykładu i użyć wszystkich szablonów bez znajomości naszych rozmów.
- Na tymczasowych, fikcyjnych danych sprawdzono adopcję w pustym projekcie oraz w projekcie z własnym AGENTS.md. W drugim przypadku potwierdzono zachowanie wcześniejszej reguły i wykrycie przykładowego konfliktu.
- Ogólny standard nie narzuca stosu technologicznego. Dokumentacja publiczna nie zawiera prywatnych zależności ani poufnych treści.
- Przejrzano listę plików, różnice w indeksie i wynik git diff --cached --check przed commitem. Do indeksu dodano wyłącznie pliki zadania.

W raporcie podaj gałąź, SHA lokalnego commitu, listę plików, ścieżkę szybkiego startu, wyniki i ograniczenia weryfikacji, odstępstwa oraz decyzje pozostające po stronie właściciela projektu. Wyraźnie wskaż stan publikacji i kwestię licencji. Zakończ na przekazaniu materiałów do odbioru.
