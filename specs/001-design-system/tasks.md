# Tasks: Sistema de Diseño del Portafolio

**Input**: Design documents from `/specs/001-design-system/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, design-system.md

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 [P] Create shared-types package structure in shared-types/package.json
- [ ] T002 Configure playwright testing configuration in portfolio-client/playwright.config.ts

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T003 [P] Implement tailwind css v4 @theme design tokens in portfolio-client/src/styles.css
- [ ] T004 Define type interfaces for profile data in shared-types/src/index.ts
- [ ] T005 Link shared-types package to portfolio-client/package.json
- [ ] T006 Link shared-types package to portfolio-server/package.json

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Exploración Inmersiva y Sin Distracciones (Priority: P1) 🎯 MVP

**Goal**: Establecer la estética base de Modo Oscuro y espacio negativo sin distracciones visuales.

**Independent Test**: Verificar que la app cargue en color negro (#09090b) y que use tipografía e interlineados correctos.

### Implementation for User Story 1

- [ ] T007 [P] [US1] Create basic layout shell components in portfolio-client/src/app/core/shell/
- [ ] T008 [US1] Apply dark theme classes to the layout shell in portfolio-client/src/app/app.html

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently.

---

## Phase 4: User Story 2 - Visualización y Navegación del Home o Inicio (Priority: P1)

**Goal**: Mostrar el perfil profesional estilo LinkedIn con secciones sobre mí, habilidades, herramientas, experiencia y educación.

**Independent Test**: Visualizar en el navegador el perfil formateado con datos estáticos en el Home.

### Implementation for User Story 2

- [ ] T009 [P] [US2] Implement Showcase route for testing components in portfolio-client/src/app/features/design-system/
- [ ] T010 [P] [US2] Create ghost-button component in portfolio-client/src/app/shared/components/ghost-button/
- [ ] T011 [P] [US2] Create skill-badge component in portfolio-client/src/app/shared/components/badge/
- [ ] T012 [US2] Create home page profile component in portfolio-client/src/app/features/home/
- [ ] T013 [US2] Create profile REST endpoint in portfolio-server/src/profile/

**Checkpoint**: At this point, User Stories 1 and 2 should both work independently.

---

## Phase 5: User Story 3 - Soporte Multi-idioma (i18n) (Priority: P2)

**Goal**: Permitir alternar el idioma del sitio de manera fluida entre español e inglés.

**Independent Test**: Cambiar el toggle del idioma y verificar que el texto traduzca al instante.

### Implementation for User Story 3

- [ ] T014 [P] [US3] Create language-toggle selector component in portfolio-client/src/app/shared/components/language-toggle/
- [ ] T015 [US3] Implement dynamic language endpoint fetching in portfolio-server/src/profile/

**Checkpoint**: All user stories should now be independently functional.

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T016 Write E2E design system validation test in portfolio-client/e2e/showcase.spec.ts
- [ ] T017 Verify accessibility benchmarks in Lighthouse for the Home page
- [ ] T018 Code cleanup and type alignment check between client and server

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete
