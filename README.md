# GearLoot 🎭

**Marketplace dla społeczności LARP, rekonstrukcji historycznych i cosplayu, w którym nowe oferty ocenia model AI, a wątpliwe trafiają do człowieka.**

Projekt własny full-stack: Vue 3, Bun, Hono, PostgreSQL, n8n i model GLM. Kod powstaje z pomocą agentów AI, według zasad zapisanych w repo.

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

```mermaid
flowchart LR
  U[Vue 3 + Pinia] -->|REST| S[Bun + Hono]
  S --> P[(PostgreSQL)]
  N[n8n] -->|kolejka i werdykt| S
  N --> M[Model GLM]
  Z[Wspólne typy i schematy Zod] -.-> U
  Z -.-> S
```

| Warstwa | Technologie |
|---|---|
| Frontend | Vue 3, TypeScript, Vite, Pinia, Tailwind CSS 4, interfejs po polsku i angielsku |
| Backend | Bun, Hono, czysty SQL bez ORM |
| Dane | PostgreSQL 16, 60 migracji |
| Bezpieczeństwo | Argon2id, ciasteczka HttpOnly, szyfrowanie danych osobowych AES-256-GCM |
| Wdrożenie | Docker, GitHub Actions, osobne środowiska dev i prod |
| Testy | ponad 600 testów, uruchamianych przed pushem i w CI |

## Stan

Wersja beta działa na środowisku testowym. Produkcja przeszła próbne wdrożenie i czeka na premierę.

**Następne kroki w części AI:**

1. Zbiór 50–100 ofert z poprawnym werdyktem i pomiar błędów
2. Moderator jako serwis w Pythonie (FastAPI, Pydantic) zamiast n8n
3. Wyszukiwanie po znaczeniu i pytania o regulamin z linkiem do źródła

Więcej o tych decyzjach: [AI Engineer full-stack: roadmapa i kurs](https://github.com/noxxren/ai-engineer-roadmap).

---

Kod jest w prywatnym repozytorium. Chętnie pokażę go na rozmowie.
