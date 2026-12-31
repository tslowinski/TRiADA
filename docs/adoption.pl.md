# Wdrożenie TRiADA w projekcie

**Stan:** Projekt wersji 1.0 do oceny · **English:** [adoption.md](adoption.md)

Potrzebujesz tylko plików z tego repozytorium. Polecenia zakładają Git i powłokę zgodną z POSIX. Możesz też pobrać archiwum wybranego commitu i skopiować pliki ręcznie.

## Co ma być w projekcie

| Ścieżka w Twoim projekcie | Po co |
|---|---|
| `docs/triada/standards/` | Reguły, które agent czyta bez dostępu do sieci |
| `docs/triada/templates/` | Wzory kart, zadań i raportów |
| `AGENTS.md` | Role, reguły lokalne, wyjątki, wersja i rejestr decyzji |
| `CLAUDE.md` z linią `@AGENTS.md` | Tylko jeśli Twoje narzędzie czyta ten plik |

Kopiuj oba katalogi w całości, aby odnośniki między nimi działały. Obie wersje językowe są równoważne. W `AGENTS.md` wskaż jedną. Sprawdź w dokumentacji swojego narzędzia, który plik instrukcji wczytuje. Jeśli nie czyta `AGENTS.md`, wskaż mu ten plik na początku pracy.

## Skopiowanie wybranej wersji

Nie ma jeszcze wydań ani tagów. Wybierz commit, przejrzyj go i zapisz jego pełny identyfikator. W przykładach `TRIADA` oznacza katalog z klonem tego repozytorium, a `PROJEKT` katalog Twojego projektu.

```sh
TRIADA=/ścieżka/do/triada
PROJEKT=/ścieżka/do/projektu
SHA=$(git -C "$TRIADA" rev-parse HEAD)
echo "$SHA"

mkdir -p "$PROJEKT/docs/triada"
git -C "$TRIADA" archive "$SHA" standards templates | tar -x -C "$PROJEKT/docs/triada"
```

Jeśli `docs/triada` już istnieje, zacznij od części [Aktualizacja](#aktualizacja).

## Nowy projekt

1. Skopiuj wybraną wersję poleceniami powyżej.
2. Utwórz `AGENTS.md` z treści poniżej linii w [project-agents.pl.md](../templates/project-agents.pl.md).
3. Wpisz identyfikator commitu i datę.
4. Przypisz trzy role. Jeśli jedna osoba lub jedno narzędzie pełni kilka, opisz niezależną ocenę (T1.5).
5. Dodaj reguły lokalne, np. polecenia testów i sprawy zastrzeżone dla właściciela.
6. Usuń przykładowe wiersze tabel, które nie mają zastosowania. Tabelę bez wpisów oznacz „brak”.
7. Zapisz zmianę w systemie kontroli wersji i przejdź do części [Sprawdzenie](#sprawdzenie).

## Istniejący projekt

1. Zapisz bieżący stan, aby móc wrócić. Nie nadpisuj `AGENTS.md`.
2. Skopiuj wybraną wersję do `docs/triada`.
3. Porównaj każdą regułę swojego `AGENTS.md` ze standardem i zalicz ją do jednej z grup:

| Wynik porównania | Co zrobić |
|---|---|
| Zgodna | Zostaw regułę lokalną |
| Tylko lokalna | Zostaw bez zmian |
| Bardziej szczegółowa | Zostaw, w razie potrzeby wskaż regułę TRiADA |
| Sprzeczna | Zostaw i dopisz do tabeli „Konflikty do rozstrzygnięcia” |

4. Dołącz fragment wzorca na końcu `AGENTS.md`. Wcześniejszą treść pozostaw bez zmian.
5. Dopisz wcześniejsze decyzje do rejestru. Zachowaj ich numery i daty. Nie oznaczaj ich jako zweryfikowanych bez dowodu.
6. Przedstaw konflikty właścicielowi. Do rozstrzygnięcia obowiązuje dotychczasowa reguła.
7. Po decyzji przenieś zachowaną regułę lokalną do tabeli wyjątków albo zmień ją i zapisz datę.

### Przykład konfliktu

Dane są fikcyjne. Projekt ma regułę „Każda zmiana, także literówka, wymaga zgody właściciela”. T3.2 pozwala wykonać drobną poprawkę krótką ścieżką.

| Reguła lokalna | Reguła TRiADA | Skutek sprzeczności | Rozstrzygnięcie |
|---|---|---|---|
| Każda zmiana wymaga zgody właściciela | T3.2 | Programista nie wie, czy może poprawić literówkę bez pytania | Oczekuje, na razie obowiązuje reguła lokalna |

## Sprawdzenie

- [ ] `docs/triada/standards/triada.pl.md` i cztery polskie wzory istnieją w projekcie.
- [ ] `AGENTS.md` wskazuje standard, a zapisany identyfikator ma 40 znaków.
- [ ] Trzy role mają przypisane osoby lub narzędzia.
- [ ] Wcześniejsze reguły pozostały, a konflikty są w tabeli.
- [ ] W `AGENTS.md` nie ma niewypełnionych pól w nawiasach kwadratowych.
- [ ] Agent bez dostępu do sieci potrafi odpowiedzieć, kto zatwierdza zmianę kosztów i co robi przy drobnej poprawce.

W istniejącym projekcie polecenie `git diff -- AGENTS.md` powinno pokazać tylko dodane wiersze.

## Aktualizacja

Aktualizacja jest świadomą decyzją. Nie podłączaj automatycznego pobierania gałęzi `main`.

1. Pobierz zmiany w klonie TRiADA i ustaw oba identyfikatory. `STARY` odczytaj z `AGENTS.md`.

```sh
git -C "$TRIADA" fetch origin
STARY=identyfikator-z-AGENTS.md
NOWY=pełny-identyfikator-wybranego-commitu
```

2. Sprawdź, czy lokalna kopia nie była zmieniana. Brak wyniku `diff` oznacza zgodność.

```sh
TMP=$(mktemp -d)
git -C "$TRIADA" archive "$STARY" standards templates | tar -x -C "$TMP"
diff -r "$TMP" "$PROJEKT/docs/triada"
```

3. Lokalne zmiany przenieś do reguł lub wyjątków w `AGENTS.md`.
4. Przejrzyj różnice wersji i `CHANGELOG.md`. Porównaj zmienione reguły z regułami lokalnymi i wyjątkami.

```sh
git -C "$TRIADA" diff "$STARY" "$NOWY" -- standards templates CHANGELOG.md
```

5. Przedstaw skutki właścicielowi. Po jego zgodzie usuń katalogi `docs/triada/standards` i `docs/triada/templates`, a następnie skopiuj nową wersję. Bez usunięcia zostałyby pliki, których nowa wersja już nie zawiera.
6. Zmień identyfikator i datę w `AGENTS.md`, wykonaj sprawdzenie i zapisz wszystko jednym commitem.

## Wycofanie

Aby wrócić do poprzedniej wersji standardu, cofnij commit aktualizacji poleceniem `git revert`. Przywróci to kopię i zapisany identyfikator. Jeśli commit zawierał inne zmiany, skopiuj poprzednią wersję według jej identyfikatora.

Aby zrezygnować z TRiADA, usuń `docs/triada` i dołączony fragment `AGENTS.md`. Zachowaj wcześniejsze reguły projektu, rejestr oraz karty decyzji, bo nadal opisują historię produktu. Zapisz, kto podjął tę decyzję i dlaczego.
