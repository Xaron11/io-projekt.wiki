# Retrospektywa Sprintu #1

**Sprint:** 17.11–15.12.2026
**Data retrospektywy:** 22.12.2026
**Cel sprintu:** działające REST API JSON Tools (minifikacja, pretty-print, filtrowanie własności, porównanie tekstów) wydane jako v0.1.0

## Podsumowanie

Cel sprintu osiągnęliśmy: wszystkie zaplanowane elementy rejestru (#1–#6) są zrobione, a v0.1.0 wydaliśmy przed terminem. GUI (#7) zostaje w rejestrze produktu.

Największe problemy:
- Większość pracy przypadła na ostatni tydzień, w samym ostatnim dniu powstało 18 z 70 commitów.
- PR-y czekały na review i scalenie po kilka dni.
- Jeden duży PR z fundamentem API blokował resztę zespołu na początku sprintu.
- Refaktor architektury przyszedł na końcu, więc trzeba było poprawiać diagram UML.

## Zaczynamy

- Zaczynamy pracę nad kodem już w pierwszym tygodniu sprintu.
- Robimy review w ciągu 24 h od otwarcia PR-a.
- Wspólne interfejsy scalamy najpierw w osobnym, małym PR-ze, żeby reszta mogła ruszyć równolegle.

## Przestajemy

- Przestajemy zostawiać dokumentację, logowanie i wydanie na ostatni dzień.
- Przestajemy scalać PR-y bez review.

## Kontynuujemy

- Kontynuujemy CI, hooki i Conventional Commits.
- Dzielimy pracę na małe issues, każde na osobnej gałęzi.
- Piszemy testy do każdej funkcji.
- Robimy dokładne review.

## Akcje na Sprint #2

1. Do końca 2. tygodnia scalamy co najmniej połowę elementów rejestru sprintu.
2. Review każdego PR-a w ciągu 24 h.
3. Gałąź `main` przyjmuje zmiany tylko po zatwierdzeniu przez inną osobę.
4. Dokumentację (Javadoc, README, UML) aktualizujemy w tym samym PR-ze co zmianę w kodzie.
5. Wydanie jest gotowe najpóźniej 2 dni przed końcem sprintu.
