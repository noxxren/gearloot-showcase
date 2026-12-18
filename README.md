# GearLoot 🎭

**Marketplace dla społeczności LARP, rekonstrukcji historycznych i cosplayu, w którym nowe oferty ocenia model AI, a wątpliwe trafiają do człowieka.**

Projekt własny full-stack: Vue 3, Bun, Hono, PostgreSQL, n8n i model GLM. Kod piszą agenci AI według zasad i automatycznych kontroli, które zaprojektowałem w repo ([jak to działa](#jak-ai-pisze-tu-kod)).

**Wersja testowa:** [dev.gearloot.pl](https://dev.gearloot.pl/), z danymi przykładowymi.

## Założenia projektu

| Założenie | Jak wygląda w kodzie |
|---|---|
| Jeden język w całym stosie | TypeScript na froncie, backendzie, w migracjach i we wspólnym pakiecie |
| Jeden kontrakt API | Typy, schematy Zod i kody błędów w `@gearloot/shared`, używane po obu stronach |
| Jasny kierunek zależności | View → Store → Service na froncie, Route → Controller → Service na backendzie |
| Spójność danych przed wygodą | Czysty SQL bez ORM, transakcje i blokady `FOR UPDATE` tam, gdzie decyzje mogą się nałożyć |
| Mało zależności | Najpierw natywne API Bun i Hono. Backend ma 8 bibliotek w produkcji |
| Bezpieczeństwo domyślnie | Argon2id, ciasteczka HttpOnly, szyfrowanie danych osobowych, limity zapytań na trasach |
| Dwa języki interfejsu | Serwer zwraca klucz błędu, a tekst PL/EN wyświetla frontend |
| AI pomaga, człowiek decyduje | W moderacji ofert i przy pisaniu kodu ostatnie słowo ma człowiek |
| Dokumentacja obok kodu | Każda warstwa ma `AGENTS.md` z zasadami dla ludzi i agentów AI |

## Moderacja ofert przez AI

Sprzedawca dodaje ofertę „miecz”. Pianka na LARP jest w porządku, a ostra broń już nie. Model czyta opis, ogląda zdjęcia i wydaje jeden z trzech werdyktów.

```mermaid
flowchart LR
  A[Nowa oferta] --> B[Kolejka]
  B --> C[Model: opis i zdjęcia]
  C -->|approve| D[Publikacja]
  C -->|reject| E[Powód dla sprzedawcy]
  C -->|escalate lub błąd| F[Moderator]
  D --> G[(Dziennik decyzji)]
  E --> G
  F --> G
```

| Decyzja | Dlaczego | Cena |
|---|---|---|
| Wątpliwość to eskalacja, a nie zgadywanie | Błędne odrzucenie uderza w uczciwego sprzedawcę | Więcej pracy dla moderatora |
| AI ma osobny klucz i nie może niczego usuwać | Uprawnienia działają także wtedy, gdy model się pomyli | Osobna ścieżka logowania w API |
| Człowiek zawsze wygrywa | Spóźniony werdykt AI dostaje `409`, a wiersz chroni `SELECT … FOR UPDATE` | Werdykt modelu czasem przepada |
| Ocena w tle | Awaria modelu nie blokuje dodania oferty | Publikacja po kilku minutach |
| Start w n8n, a nie w kodzie | Szybkie sprawdzenie pomysłu | Trudniej testować, stąd plan przeniesienia do Pythona |

## Co jeszcze działa

- **Oferty:** sprzedaż, kupno, usługi i zlecenia, od szkicu do archiwum
- **Profile rzemieślników:** albumy, kalendarz dostępności, opinie obu stron
- **Rozmowy** ze zdjęciami i ochroną przed oszustwami
- **Wydarzenia** z harmonogramem i listą chętnych
- **Panel moderacji:** oferty, zgłoszenia, użytkownicy, statystyki, logowanie dwuetapowe

## Architektura

![Architektura GearLoot: frontend i backend łączy wspólny pakiet typów i schematów](docs/architektura.svg)

- **Monorepo TypeScript** na Bun: `apps/client`, `apps/server`, `apps/database` i `packages/shared`.
- **Warstwy po obu stronach:** View → Store → Service na froncie oraz Route → Controller → Service na backendzie. Żadna warstwa nie sięga do warstwy wyżej.
- **Wspólny kontrakt:** `@gearloot/shared` trzyma typy, schematy Zod i kody błędów. Korzysta z niego 154 plików frontendu i 56 backendu.

### Jedno zapytanie od formularza do bazy

![Dodanie oferty: ten sam schemat Zod w przeglądarce i na serwerze](docs/przeplyw.svg)

| Decyzja | Dlaczego | Cena |
|---|---|---|
| Jeden pakiet typów i schematów dla obu stron | Zmiana pola od razu psuje typecheck tam, gdzie trzeba poprawić kod | Front i back muszą być w jednym repo |
| Serwer zwraca kod błędu, a nie tekst | Tłumaczenie PL/EN jest w jednym miejscu, na froncie | Każdy nowy błąd to nowy klucz |
| Czysty SQL zamiast ORM | Pełna kontrola nad blokadami i transakcjami | Więcej kodu przy prostych zapytaniach |

| Warstwa | Technologie |
|---|---|
| Frontend | Vue 3, TypeScript, Vite, Pinia, Tailwind CSS 4, interfejs po polsku i angielsku |
| Backend | Bun, Hono, czysty SQL bez ORM |
| Dane | PostgreSQL 16, 60 migracji |
| Bezpieczeństwo | Argon2id, ciasteczka HttpOnly, szyfrowanie danych osobowych AES-256-GCM |
| Wdrożenie | Docker, GitHub Actions, osobne środowiska dev i prod |
| Testy | ponad 600 testów, uruchamianych przed pushem i w CI |

## Jak AI pisze tu kod

![Framework pracy z AI: kontekst, zasady, automatyczne bramki i człowiek](docs/ai-framework.svg)

Agent AI szybko pisze kod, ale łatwo łamie zasady, których nie widzi. Dlatego repo ma własny prototyp frameworka do pracy z agentami:

1. **Kontekst w każdej warstwie.** Główny `AGENTS.md` i 10 plików przy katalogach (views, stores, services, routes…). Agent czyta zasady miejsca, w którym pracuje.
2. **Zasady pracy.** Najpierw plan, kod dopiero po zgodzie. Agent edytuje, a commit robi człowiek. Najpierw natywne API Hono i Bun, nowa biblioteka tylko z uzasadnieniem.
3. **Automatyczne bramki.** `typecheck` przed commitem, 6 kroków przed pushem (typy, build, migracja, testy) i CI. Roadmapa sama odhacza punkty na podstawie kodu.
4. **Człowiek na końcu.** Przegląda zmianę, uruchamia aplikację i decyduje.

### Dlaczego tyle plików AGENTS.md

Każdy plik opisuje strukturę i zasady **jednej warstwy** i leży obok jej kodu:

```text
AGENTS.md                     zasady wspólne i mapa: który plik dla jakiego zadania
├─ apps/client/AGENTS.md      View → Store → Service, dozwolone importy
│  ├─ src/views/AGENTS.md     routing i widoki
│  ├─ src/stores/AGENTS.md    wzorzec store'u Pinia
│  ├─ src/services/AGENTS.md  wywołania API
│  └─ src/components/AGENTS.md  komponenty UI
├─ apps/server/AGENTS.md      Route → Controller → Service, format błędów, testy
│  ├─ src/routes/AGENTS.md    endpointy i wzorzec kontrolera
│  └─ src/services/AGENTS.md  logika biznesowa i SQL
├─ apps/database/AGENTS.md    schemat bazy i migracje
└─ packages/shared/AGENTS.md  typy, schematy Zod, stałe
```

- **Agent czyta tylko to, czego potrzebuje.** Przy zmianie w store'ach bierze plik główny, frontendu i store'ów, a nie zasady SQL czy migracji.
- **Mniej tekstu to mniej pomyłek.** Model z krótkim, trafnym kontekstem rzadziej miesza zasady różnych warstw i taniej go uruchomić.
- **Opis zmienia się razem z kodem,** w tym samym commicie, bo leży w tym samym katalogu.
- **Cena:** każda zmiana struktury wymaga aktualizacji pliku, inaczej agent dostaje nieaktualne zasady.

**Najważniejsza lekcja:** prompt można zignorować, a test i hook nie. Dlatego zasady, które naprawdę muszą obowiązywać, są zapisane jako kod.

## Stan

Wersja beta działa na [środowisku testowym](https://dev.gearloot.pl/). Produkcja przeszła próbne wdrożenie i czeka na premierę.

**Następne kroki w części AI:**

1. Zbiór 50–100 ofert z poprawnym werdyktem i pomiar błędów
2. Moderator jako serwis w Pythonie (FastAPI, Pydantic) zamiast n8n
3. Wyszukiwanie po znaczeniu i pytania o regulamin z linkiem do źródła

Więcej o tych decyzjach: [AI Engineer full-stack: roadmapa i kurs](https://github.com/noxxren/ai-engineer-roadmap).

---

Kod jest w prywatnym repozytorium. Chętnie pokażę go na rozmowie.
