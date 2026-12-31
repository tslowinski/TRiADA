# TRiADA

**Human–AI Collaboration & Engineering Framework**

Od pomysłu, przez architekturę, do realizacji.

**Stan:** Projekt wersji 1.0 do oceny · **English:** [README.en.md](README.en.md)

TRiADA porządkuje współpracę ludzi i narzędzi AI przy tworzeniu oprogramowania. Ustala, kto decyduje, kto projektuje, kto pisze kod i skąd wiadomo, że wynik jest poprawny. Składa się z dokumentów w Markdown. Nie wymaga konta u określonego dostawcy AI ani instalacji.

## Trzy role

| Rola | Odpowiada za | Granica |
|---|---|---|
| Pomysłodawca i projektant (właściciel) | cel, priorytety, budżet, istotne decyzje i odbiór | nie musi rozstrzygać rutynowych szczegółów kodu |
| Partner koncepcyjny, analityk i architekt | analizę, UX, architekturę, warianty, instrukcje i ocenę raportów | nie zatwierdza spraw zastrzeżonych i domyślnie nie zmienia kodu |
| Programista | wykonalność, kod, testy, dokumentację i raport | nie rozszerza zakresu i nie publikuje bez zgody |

Role mogą pełnić różne osoby i narzędzia. Właścicielem jest zawsze człowiek. Szczegóły: [Role i uprawnienia](standards/triada.pl.md#t1-role-i-uprawnienia).

## Szybki start

1. **Podziel odpowiedzialność.** Skopiuj standard i wzory do projektu według [instrukcji wdrożenia](docs/adoption.pl.md). Przypisz role we [fragmencie AGENTS.md](templates/project-agents.pl.md).
2. **Opisz problem.** Zapisz, kto go ma, jaki rezultat chce osiągnąć i co już wiadomo. Dla istotnej zmiany użyj [karty decyzji](templates/decision.pl.md).
3. **Porównaj rozwiązania.** Zestaw stan obecny, najmniejszą poprawkę i zamiennik. Architekt podaje rekomendację i argument przeciw niej.
4. **Zatwierdź wybór.** Właściciel wpisuje decyzję, zakres i datę.
5. **Przekaż zadanie.** Architekt wypełnia [instrukcję wykonawczą](templates/task.pl.md) ze sprawdzalnymi kryteriami.
6. **Sprawdź wynik.** Programista wypełnia [raport](templates/report.pl.md), architekt porównuje go z dowodami, a właściciel odbiera pracę.

Masz już projekt z własnym `AGENTS.md`? Przejdź do ścieżki dla [istniejącego projektu](docs/adoption.pl.md#istniejący-projekt). Zachowasz dotychczasowe reguły.

Drobna, łatwo odwracalna poprawka nie potrzebuje karty. Zapisz cel, granice, sprawdzenie i wynik.

## Przykład

W fikcyjnym katalogu książek filtry czasem gubią wyniki. [Przykład KAT-001](examples/catalog.pl.md) porównuje zmianę interfejsu, poprawę zapytania i oddzielną wyszukiwarkę. Prowadzi wybrane rozwiązanie przez decyzję, zadanie i raport oraz pokazuje, jak oznaczyć kryterium, którego nie sprawdzono.

## Dokumenty

| Dokument | Kiedy go użyć |
|---|---|
| [Standard](standards/triada.pl.md) | Gdy potrzebujesz dokładnej reguły |
| [Wdrożenie](docs/adoption.pl.md) | Przy rozpoczęciu, aktualizacji i rezygnacji |
| [Fragment AGENTS.md](templates/project-agents.pl.md) | Przy przypisywaniu ról i reguł lokalnych |
| [Karta decyzji](templates/decision.pl.md) | Przed istotną zmianą |
| [Instrukcja wykonawcza](templates/task.pl.md) | Po przyjęciu decyzji |
| [Raport](templates/report.pl.md) | Po realizacji |
| [Przykład](examples/catalog.pl.md) | Gdy chcesz zobaczyć wypełnione dokumenty |
| [Historia zmian](CHANGELOG.md) | Przed aktualizacją |
| [Zasady utrzymania](AGENTS.md) | Przed zmianą tego repozytorium |

## Jak sprawdzić wdrożenie

1. Przejdź listę [Sprawdzenie](docs/adoption.pl.md#sprawdzenie) w instrukcji wdrożenia.
2. Daj agentowi tylko pliki projektu i zapytaj, kto zatwierdza zmianę architektury, co wolno programiście i gdzie jest rejestr decyzji.
3. Porównaj odpowiedzi z `AGENTS.md`. Rozbieżność oznacza, że agent nie wczytał pliku albo reguła jest niejasna.

## Status i warunki użycia

To materiał do oceny. Nie ma wydania ani tagu. Repozytorium nie zawiera licencji, a warunki ponownego wykorzystania ustali właściciel projektu przed ogłoszeniem otwartego wydania.
