# AGENTS.md — KrokenKompass

Einstiegspunkt für Coding-Agenten im Repository `KrokenKompass`.

## Maßgeblicher Kontext (Source of Truth)
Die vollständige Architektur-, Contract- und Design-System-Dokumentation liegt im Submodul `.ai/`:

1. **Übersicht & Navigation:** `.ai/README.md`
2. **System-Blueprint (Global):** `.ai/architecture.md`
3. **Komponenten-Contracts (je nach Arbeitsbereich lesen):**
   - Backend / Graph- & Versions-Pipeline (`Code/backend/`): `.ai/contracts/backend.md`
   - Frontend / Elm 0.19.1 & Leaflet (`Code/frontend/`): `.ai/contracts/frontend.md`
   - UI / Design-System & Tokens: `.ai/contracts/design-system.md` und `.ai/design-system/krokenkompass/MASTER.md`
   - GeoJSON- & Graph-Daten (`Data/`): `.ai/contracts/data.md`

## Arbeitsregeln im Repo
- Vor Implementierungen oder Architekturänderungen zuerst `.ai/architecture.md` sowie den betroffenen Contract lesen.
- Änderungen am Design-System gegen `.ai/design-system/design-tokens.json` und `MASTER.md` abgleichen.
- Hinweis: `.ai/` ist ein Git-Submodul — Änderungen dort separat betrachten und nicht versehentlich unsauber einchecken.
