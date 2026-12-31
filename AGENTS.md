# Utrzymanie TRiADA / Maintaining TRiADA

[Polski](#polski) · [English](#english)

## Polski

Ten plik dotyczy pracy nad tym repozytorium. Reguły metodyki są w [standardzie](standards/triada.pl.md).

### Odpowiedzialność

| Rola | Kto |
|---|---|
| Pomysłodawca i projektant | Właściciel projektu |
| Partner koncepcyjny, analityk i architekt | ChatGPT |
| Programista | Claude Code |

- Programista ma wyłączność na zmiany kodu. Architekt może opracowywać analizy i dokumentację.
- Właściciel zatwierdza nazwę, podtytuł, treść standardu, licencję, publikację i wydanie. Zatwierdzona jest dotąd tylko nazwa.
- Nie wysyłaj zmian na GitHub, nie twórz PR, tagu ani wydania i nie zmieniaj ustawień repozytorium bez wyraźnej zgody właściciela.

### Treść i języki

- Pisz „TRiADA” z małym „i”. Nie rozwijaj nazwy jako skrótu.
- Reguły zapisuj tylko w `standards/`. Gdzie indziej wskazuj identyfikator. README może zawierać krótkie streszczenie.
- Najpierw zmień wersję polską, potem równoważną angielską. Obie zmień w tym samym commicie.
- Główne README jest po polsku, a `README.en.md` po angielsku. W pozostałych parach `.pl.md` oznacza polski, a `.md` angielski. `AGENTS.md` i `CHANGELOG.md` są dwujęzyczne.
- Nowe pliki nazywaj po angielsku, małymi literami, z łącznikami. Wyjątkiem są nazwy konwencjonalne, np. `README.md`.
- Nie zmieniaj znaczenia istniejącego numeru reguły i nie używaj go ponownie (T8.5).
- Standard nie może narzucać technologii ani dostawcy.
- We wzorach treść do skopiowania zaczyna się poniżej linii `---` i nie zawiera odnośników względnych.

### Prywatność

Repozytorium jest publiczne. Nie dodawaj sekretów, danych osób, adresów wewnętrznych, prywatnych rozmów ani szczegółów innych projektów. Dane przykładowe oznacz jako fikcyjne.

### Gałęzie i wersje

- Pracuj na osobnej gałęzi od aktualnej gałęzi domyślnej. Nie przepisuj cudzej historii.
- Każdą zmianę standardu, wzorów lub wdrożenia opisz po polsku i angielsku w `CHANGELOG.md`, w części niewydanej.
- Numer i datę wersji wpisz dopiero po decyzji właściciela. Zmień wtedy oznaczenie stanu we wszystkich plikach.

### Odbiór

1. Sprawdź odnośniki, kotwice i wielkość liter w ścieżkach.
2. Porównaj identyfikatory reguł i znaczenie obu wersji językowych.
3. Po zmianie wdrożenia lub wzorów przejdź obie ścieżki w tymczasowych katalogach.
4. Przejrzyj `git diff --cached` i uruchom `git diff --cached --check`.
5. Przekaż raport z wynikami, pominięciami i decyzjami dla właściciela.

## English

This file covers work on this repository. The methodology rules are in the [standard](standards/triada.md).

### Responsibilities

| Role | Who |
|---|---|
| Originator and designer | Project owner |
| Concept partner, analyst and architect | ChatGPT |
| Developer | Claude Code |

- Only the developer changes code. The architect may write analyses and documentation.
- The owner approves the name, subtitle, standard content, licence, publication and release. Only the name has been approved so far.
- Do not push to GitHub, create a PR, tag or release, or change repository settings without the owner's explicit consent.

### Content and languages

- Write "TRiADA" with a lowercase "i". Do not expand the name as an acronym.
- Keep rules only in `standards/`. Elsewhere, cite the identifier. The README may contain a short summary.
- Change the Polish version first, then the equivalent English one. Change both in the same commit.
- The main README is in Polish and `README.en.md` is in English. In all other pairs, `.pl.md` is Polish and `.md` is English. `AGENTS.md` and `CHANGELOG.md` are bilingual.
- Give new files lowercase English names with hyphens. Conventional names such as `README.md` are the exception.
- Do not change the meaning of an existing rule number or reuse it (T8.5).
- The standard must not impose a technology or vendor.
- In templates, the content to copy starts below the `---` line and contains no relative links.

### Privacy

This repository is public. Do not add secrets, personal data, internal addresses, private conversations or details of other projects. Mark sample data as fictional.

### Branches and versions

- Work on a separate branch from the current default branch. Do not rewrite other people's history.
- Describe every change to the standard, templates or adoption guide in Polish and English in the unreleased section of `CHANGELOG.md`.
- Add a version number and date only after the owner's decision. Update the status label in all files at the same time.

### Acceptance

1. Check links, anchors and letter case in paths.
2. Compare rule identifiers and meaning in both languages.
3. After changing the adoption guide or templates, follow both paths in temporary directories.
4. Review `git diff --cached` and run `git diff --cached --check`.
5. Hand over a report with results, omissions and decisions for the owner.
