## Kontrola wersji i współpraca

Projekt prowadzony jest w centralnym repozytorium GitHub. Obowiązuje spójny Git-Flow oparty na dwóch typach gałęzi:

- **`main`**, gdzie gałąź stabilna, zawiera wyłącznie kod zatwierdzony i przetestowany,
- **`feature`**, gdzie każdy nowy element funkcjonalny rozwijany jest na osobnej gałęzi.

Scalanie kodu z gałęzią `main` odbywa się wyłącznie przez **Pull Requesty**. Każdy PR musi zostać zatwierdzony przez co najmniej jednego innego członka zespołu przed scaleniem. Służy to wzajemnemu przeglądowi kodu (code review) i zapewnieniu jakości.

Każdy commit musi posiadać opisowy komunikat w języku _<TBD>_, zwięźle opisujący wprowadzoną zmianę (np. `Add block fetching service`, `Fix null pointer in transaction parser`).

Dokumentacja niefunkcjonalna projektu (architektura, stos technologiczny, Git-Flow, metodologia) prowadzona jest w **GitHub Wiki** repozytorium.


## Ograniczenia czasowe i organizacja zespołu

- Zespół liczy **5 osób**.
- Spotkania twarzą w twarz podczas których odbędzie się zamknięcie i otwarcie sprintu organizowanę są co czwartek o 12:00.
- W razie potrzeby dodatkowe spotkania, komunikacja i pytania będą realizowane online przez platformy Github, Discord, Messenger oraz osobiście pomiędzy zajęciami na uczelni.
- **GitHub Projects** - tablica Kanban do zarządzania zadaniami (backlog, in progress, done). Każde zadanie reprezentowane jest jako Issue powiązane z odpowiednim Pull Requestem.
- Projekt realizowany jest zgodnie z uproszczoną metodologią Scrum, dostosowaną do akademickiego charakteru przedsięwzięcia.
Praca podzielona jest na sprinty. Każdy sprint obejmuje:

  1. **Sprint Planning** - zespół wspólnie wybiera zadania z backlogu na dany sprint, szacuje ich złożoność i przydziela odpowiedzialność poszczególnym członkom.
  2. **Praca indywidualna / w parach** - realizacja zadań na gałęziach `feature`, regularne commity, otwieranie Pull Requestów.
  3. **Code Review** - każdy PR przeglądany jest przez co najmniej jedną osobę spoza autora przed scaleniem.
  4. **Sprint Review & Retrospective** - krótkie spotkanie podsumowujące: co zostało zrealizowane, co przeszkadzało, co poprawić w kolejnym sprincie.

### Definicja ukończenia zadania (Definition of Done)

Zadanie uznaje się za ukończone, gdy:
- kod jest zcommitowany na gałęzi `feature`,
- PR został zatwierdzony przez co najmniej jednego członka zespołu,
- kod został scalony z `main`,
- zadanie zostało zamknięte na tablicy GitHub Projects.