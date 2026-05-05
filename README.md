# MyReconciliation Desk — Industry

Applicazione web single-file per la riconciliazione bancaria assistita da AI, sviluppata come prototipo funzionale per contesti industriali B2B (settore automotive/manufacturing).

## Demo

Aprire `AI-Reconciliation-Industry.html` direttamente nel browser. Nessuna installazione richiesta.

Utente demo attivo: `g.taglialatela@mta.it` — ruolo Admin.

## Cosa fa

Il sistema gestisce il ciclo completo:
Estratto conto bancario (SFTP)
→ Identificazione cliente (keyword matching)
→ Ricerca Avviso di Pagamento (±7 giorni)
→ Estrazione riferimenti fattura (OCR simulato)
→ Match partite aperte SAP
→ Score di confidenza → Esportazione SAP
I bonifici con confidenza ≥ 80% vengono abbinati automaticamente e presentati all'operatore per conferma. Sotto soglia, il caso viene segnalato per gestione manuale.

## Struttura
AI-Reconciliation-Industry.html   # Applicazione completa (single-file)
README.md                         # Questo file
MANUAL.md                         # Manuale utente
CHANGES.md                        # Changelog delle modifiche

## Stack tecnico

| Componente | Dettaglio |
|---|---|
| Framework | React 18 (via CDN, no build step) |
| Transpiler | Babel Standalone 7.23.5 |
| Fonts | IBM Plex Sans / IBM Plex Mono (Google Fonts) |
| Styling | CSS-in-JS (style objects) + CSS variables per theming |
| Dati | In-memory (mock data hardcoded) |
| Integrazione SAP | Simulata (nessuna connessione reale) |

## Funzionalità principali

- **Dashboard** con KPI real-time (totale incassato, tasso abbinamento, giorni medi giacenza)
- **Gestione bonifici** con dettaglio, AI Trail a 5 step, storico operazioni e export SAP
- **Avvisi di Pagamento** con associazione manuale e gestione OCR
- **Partite aperte** estratte da SAP con stato riconciliazione
- **Anagrafica clienti** con keyword e configurazione template
- **Storico globale** con audit trail completo (Sistema / AI Engine / Operatori)
- **Gestione utenti** con ruoli Admin / Operatore / Viewer
- **Dark mode**
- **Paginazione** e filtri avanzati su tutte le sezioni

## Ruoli

| Ruolo | Permessi |
|---|---|
| Admin | Accesso completo |
| Operatore | Conferma/rifiuta proposte, aggiunge note, esporta SAP |
| Controller / Viewer | Sola lettura |

## Clienti demo presenti

- Stellantis Europe S.A. (42 template AP)
- BMW Italia S.p.A. (12 template AP)
- CNH Industrial Italia S.p.A. (4 template AP)
- Leoni Wiring Systems S.r.l. (2 template AP)
- Yazaki Europe Ltd. (0 template — caso di errore)

## Versione

Vedere [CHANGES.md](./CHANGES.md) per il dettaglio delle modifiche.

## Licenza

Prototipo interno. Tutti i dati presenti sono fittizi.
