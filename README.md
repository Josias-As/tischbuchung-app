# Tischbuchungs-App (Desktop + Handy)

> **Claude-Code-Sitzung ohne Projektanweisung?** Deine Anweisung steht in `Josias-As/Universal` → [`claude-code/ANWEISUNG.md`](https://github.com/Josias-As/Universal/blob/main/claude-code/ANWEISUNG.md). Zuerst alle fünf Repos verbinden: `Universal`, `Rundgang-DEV-More-App-reverse-engeneering`, `tischbuchung-app`, `lieferantenreklas-planung`, `IMS-werkzeuge` (alle unter `Josias-As`).

Power-Apps-Canvas-Apps für Technoform als Ersatz für GoBright (live seit 14.10.2026): Tische buchen, für andere buchen, einchecken, Grundriss OG/UG, Serienbuchungen.
- **Desktop:** App „Tischbuchung“ (1366 × 768), App-ID beginnt mit `d247d18b`. Nicht verwechseln mit den Klonen „App“ und „App – Kopie“.
- **Handy:** App „Tischbuchung Handy“, gleiche Listen.
- Daten: SharePoint-Listen `Tische` und `Tischbuchungen` (Raumcode `Räume`/`Raumbuchungen` ist tot, nicht löschen).

> **Für Claude:** Zuerst `CLAUDE.md` (beginnt mit dem Verbund-Block zu `Josias-As/Universal`). Stand über alle Chats: `Universal/projekte/tischbuchung/STATUS.md`.

## Wo was liegt
| Ordner | Inhalt | Regel |
|---|---|---|
| `CLAUDE.md` | Rahmen, Werkzeuge, Formelregeln (§4), Fakten aus dem Export (§5), Entscheidungen (§5a), Stand (§6), Backlog (§7), Fehler (§8) | zuerst lesen |
| `werkzeuge/` | Generatoren je Paket (`app.py` liest Exporte, `paket_*.py`, `doc_*.py`) | immer `python3 -I` |
| `quellen/<datum>_…/` | Exporte, Wissenspakete, Übergaben | nur lesen |
| `arbeit/<datum>_<thema>/` | Pakete, Übergaben, Prüfberichte (`pruefung*.txt/.md`) | alte Fassungen nie überschreiben |
| `arbeit/2026-11-10_Abgestimmt/EINSETZPLAN.md` | maßgebliche Reihenfolge der abgestimmten Pakete P0–P4 | |
| `arbeit/2026-10-20_Konzept_Zwei_Chats/` | Konzept Bau-Chat + Einsetz-Chat auf zwei Konten (Grundlage des Verbunds) | |

## Wichtigste Lehren
Die große Fehler- und Lösungsdatenbank aus diesem Projekt (G1–G13, 48 Regeln) liegt im claude.ai-Projekt „Technoform Share Point“ (`claude/01_PROJEKTABSCHLUSS_Fehler_und_Loesungsdatenbank_2026-10-13.md`). Neue Probleme kommen nach `Universal/wissen/PROBLEME.md`.

## Branch
Standard-Branch ist `claude/ziel-problematiken-verstehen-vspfp6` (kein `main`). Dort arbeiten, nicht `main` annehmen.
