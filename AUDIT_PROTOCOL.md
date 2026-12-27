# Audit Protocol — BagHolderAI

Protocollo unico per gli audit esterni del progetto. Consolida ciò che prima
viveva sparso tra `CLAUDE.md §[1]`, `WORKFLOW.md §G` e la prassi dei tre audit
già eseguiti. Questo file è la fonte autoritativa; CLAUDE.md e WORKFLOW.md vi
rimandano.

> Nota storica: fino al 2026-05-27 questo file conteneva per errore un vecchio
> audit *request* del 2026-05-07 ("V1 Calibration"), non un protocollo —
> nonostante CLAUDE.md/WORKFLOW.md lo citassero come tale (finding 6.1 audit
> Area 2). Riscritto in S88 (brief 88a).

---

## 1. Aree di audit

- **Area 1 — Integrità tecnica**: bot, agenti (Grid/TF/Sentinel/Sherpa/NewsKeeper), DB. I numeri tornano, le interazioni tra cervelli sono coerenti, lo schema regge.
- **Area 2 — Coerenza progetto**: narrazione pubblica (sito, roadmap, blog) ↔ codice LIVE ↔ state files (PROJECT_STATE/BUSINESS_STATE/brief). Il sito racconta la verità di cosa gira.
- **Area 3 — Strategia e marketing**: posizionamento, SEO (Google + Bing), performance social (X, Dev.to, Reddit), traffico sito + funnel di conversione (Umami), vendite (Payhip), coerenza cross-piattaforma, distribuzione. I dati si raccolgono via API con `python3.13 -m scripts.marketing_data_refresh` → `marketing_data/`; **alcune fonti sono manuali** (Umami ha 401 dal ~giugno 2026, Payhip, Reddit — vedi DATA_CAVEATS). Output = diagnosi **+ strategia** (target breve/medio/lungo). Template fisso: `audits/requests/audit_request_A3.md`.
  - **⚠️ OBBLIGO pre-analisi (S115a):** prima di leggere qualsiasi numero, l'Auditor DEVE aprire **`audits/DATA_CAVEATS.md`** (trappole note: bot DE/FI, self-traffic IT, Umami manuale, dedup Bing, posizione media GSC…) **e** la **`config/MASTER_TASK_LIST_*` più recente** (evita raccomandazioni doppione — es. non ri-proporre una strategia già a backlog). Saltare questo passo = rifare errori già pagati (traffico esterno reale giugno 2026 ≈ 3 visitatori, non i numeri lordi Umami).

---

## 2. Trigger (event-based — approvato Board 2026-05-27)

L'audit **Area 2** è obbligatorio PRIMA di:
  (a) ogni go-live mainnet;
  (b) ogni lancio di un nuovo Volume del Diary su Payhip;
  (c) ogni introduzione di un nuovo brain o macro-feature;
  (d) se un audit Area 1 o Area 3 trova ≥1 finding HIGH che tocca documentazione/state files.
**Backstop temporale:** 60 giorni se nessun trigger sopra è scattato.

- **Area 1**: dopo ogni feature significativa, oppure mensile. Backstop 30gg.
- **Area 3**: **mensile** (~30 giorni) + pre-lancio prodotto. Backstop 30gg. (Era bisettimanale/14gg fino al 2026-06-01; portata a mensile per allinearla al task schedulato Cowork — skip-guard 27gg. L'audit a 2 strati resta leggero da ripetere, ma il segnale utile è il movimento mese-su-mese.) Vedi `audits/requests/audit_request_A3.md`.

Razionale del passaggio da temporale a event-based (Area 2): la regola "ogni
90gg o fine-volume" non è mai stata applicata in pratica (6 settimane di inerzia
+ primo audit Area 2 mai eseguito fino al 2026-05-27). Legarla a eventi
concreti — soldi veri, prodotto nuovo, cervello nuovo — la rende auto-innescante
invece che affidata a un conteggio di giorni che nessuno guarda.

---

## 3. Chi può essere Auditor

Una sessione **CC FRESH**: nessun task di sviluppo prima nella stessa chat. Se
la sessione è contaminata da shipping precedente (commit + restart bot +
migration), NON è un Auditor — è una sessione di sviluppo, e il suo report va
in `report_for_CEO/`, non come audit.

L'Auditor **NON shipa codice, NON tocca brief in corso, NON esegue il lavoro
che sta auditando**. Se identifica fix necessari, li flagga nel report; il fix
lo fa una sessione CC successiva, normale, con brief dedicato. Questo rimuove
il conflitto di interessi strutturale per cui chi esegue il task si
auto-certifica come Auditor.

---

## 4. Procedura

1. Il **CEO** crea `audits/requests/YYYYMMDD_audit[AX].md` (oppure usa il template evergreen `audits/requests/audit_request[AX].md`). Cartella gitignored, resta locale.
2. **Max** apre una sessione CC FRESH e le passa il file come brief.
3. **CC** esegue e produce `audits/reports/YYYYMMDD_audit[AX].md` (topic opzionale per audit one-off: `YYYYMMDD_audit[AX]_topic.md`).
4. **L'Auditor** aggiorna `PROJECT_STATE.md §9` con la sintesi (è l'unico autorizzato — vedi §5).

> La conta della cadenza/trigger si fa sui FILE `audits/reports/YYYYMMDD_audit[AX].md`, NON
> sulle righe §9 di PROJECT_STATE. Una riga §9 esiste se e solo se esiste il
> report corrispondente prodotto da un Auditor.

---

## 5. Output dell'Auditor

- **Findings** con severity (CRITICAL > HIGH > MED > LOW) e `file:linea`.
- **Verdetto**: APPROVED / CON RISERVE / REJECTED.
- File in `audits/reports/` con naming `YYYYMMDD_audit[AX].md` (X = 1, 2 o 3). Per audit one-off su scope specifico: `YYYYMMDD_audit[AX]_topic.md`.
- **Riga §9** in PROJECT_STATE.md (unico caso in cui CC scrive in §9). Una
  sessione di sviluppo che ha shippato codice scrive in §10 "Sessioni shipped",
  MAI in §9.

---

## 6. Alert in chiusura sessione CC

Quando un trigger di §2 è scattato, CC lo propone in chiusura sessione:

> "⚠️ Audit Area X dovuto (motivo: trigger Y). Brief draft disponibile.
> Vuoi che lo generi ora? [yes / no / later]"

Se Max dice **yes** → CC genera `audits/requests/YYYYMMDD_audit[AX].md` nella
stessa sessione (è un artefatto-richiesta, non l'esecuzione dell'audit: quella
resta a una sessione fresh separata, vedi §3).

---

## 7. Storico audit

| Data | Area | Topic | Verdetto | Report |
|---|---|---|---|---|
| 2026-05-07 | 1 | Phase 1 split `grid_bot.py` monolite → 6 moduli (brief 62a) | **APPROVED** (zero regressioni) | `audits/reports/20260507_audit[A1]_phase1_grid_split_review.md` |
| 2026-05-15 | 3 | Marketing + SEO/GSC + X performance pre-go-live (A3-S78) | **CON RISERVE** | `audits/reports/20260515_audit[A3].md` |
| 2026-05-27 | 2 | Coerenza narrazione pubblica ↔ codice LIVE ↔ state files (A2-S87, primo audit Area 2 mai eseguito) | **CON RISERVE** (0 CRITICAL, 6 HIGH, 12 MED) | `audits/reports/20260527_audit[A2].md` |
| 2026-05-27 | 1 | Monthly automated technical integrity (codebase + DB + bot health + code patterns) | **CON RISERVE** (0 CRITICAL, 2 HIGH, 3 MED) | `audits/reports/20260527_audit[A1].md` |
| 2026-05-31 | 3 | Cruscotto bisettimanale tutti i canali (X/Dev.to/Umami+funnel/GSC/Bing/blog/Payhip/Reddit) — Cowork scheduled automatico; refresh 5/5 OK dalla sandbox | **CON RISERVE** (0 CRITICAL, 3 HIGH, 4 MED, 2 LOW) | `audits/reports/20260531_audit[A3].md` |
| 2026-06-01 | 1 | Monthly automated technical integrity (codebase + DB + bot health + code patterns) | **APPROVED** (0 CRITICAL, 0 HIGH, 3 MED, 2 LOW) | `audits/reports/20260601_audit[A1].md` |
| 2026-06-30 | 1 | Monthly automated technical integrity, recidiva-check inclusa | **CON RISERVE** (0 CRITICAL, 0 HIGH, 2 MED, 1 LOW) | `audits/reports/20260630_audit[A1].md` |
| 2026-07-02 | 3 | Cruscotto tutti i canali (Cowork auto) — verifica CEO+Board S115 | **CON RISERVE** | Numeri grezzi OK, conclusioni corrette post-filtro bot (DE/FI)/self-traffic (IT). Nuovo prerequisito: leggere `audits/DATA_CAVEATS.md` + MASTER_TASK_LIST prima dell'analisi. Report locale `marketing/runs/2026-07-02/` |
| 2026-07-29 | 1 | Monthly automated technical integrity (test + schema DB + fleet health + code scan + remediation-check 06-30) — primo A1 con denaro reale in esercizio (Kraken Fase 2b) | **APPROVED** (0 CRITICAL, 0 HIGH, 0 MED, 2 LOW) | `audits/reports/20260729_audit[A1].md` |
| 2026-07-30 | 3 | Cruscotto mensile tutti i canali con connettore (Cowork auto). **Primo click organico su entrambi i motori** + pos Google 17,0→13,8 + Dev.to +16% | **CON RISERVE** (1 CRITICAL di processo, 2 HIGH, 2 MED, 2 LOW) | `audits/reports/20260730_audit[A3].md`. CRITICAL = Umami 401 al **2° ciclo** (fix era priorità #1 il 02-07, mai eseguito → funnel cieco; serve Max). **Verifica CC**: la priorità #2 dell'auditor (title/meta /roadmap, "impatto alto") è un **doppione già declassato a igiene** nell'A3 02-07 — query 92% anonime + 0 click su 84 impr a pos 7,7 = rumore statistico → **non eseguita**; e i 2 draft Dev.to non sono CC-eseguibili (update Dev.to manuali per design). Causa: auditor senza repo connesso → non ha letto DATA_CAVEATS/MASTER_TASK_LIST (obbligatori per §1) |
| 2026-07-29 | 2 | Coerenza narrazione pubblica ↔ codice LIVE ↔ state files (Cowork on-demand). **Adempie in ritardo il gate §2(a)**: era obbligatorio PRIMA del go-live denaro reale del 22-lug, eseguito 7 giorni dopo | **CON RISERVE** (0 CRITICAL, 1 HIGH, 1 MED, 3 LOW) | `audits/reports/20260729_audit[A2].md`. H1 = /terms afferma "no real money" mentre il denaro reale è live (decisione CEO: reveal o softening). **M1 non confermato** dalla verifica CC sul sito live (deploy current; artefatto del ripiego `web_fetch` no-JS). L3 riclassificato 🟠 da CC: la fee sbagliata è nel codice del backtest, non solo nella prosa |
| 2026-08-26 | 1 | Monthly automated technical integrity (Cowork auto) — 357/357 test, 0 schema mismatch, fleet sana (2 grid Kraken) | **APPROVED** (0C/0H/0M/2L) — LOW-1 finestra di rete del 24-ago sul Mini (**era il presagio del blackout Wi-Fi 5→14 set**, S127), LOW-2 non-atomicità 62a | `audits/reports/20260826_audit[A1].md` (travasato da CC in S127, 16-set) |
| 2026-09-27 | 1 | Monthly automated technical integrity (Cowork auto) — 359/359 test, 0 schema mismatch, 0 ERROR 7 gg | **APPROVED CON RISERVE** (0C/0H/1M/2L) — MED-1 NewsKeeper 13h senza scritture = feed fermi nel weekend (verifica CC S129, non guasto); LOW-1 riga retention corretta | `audits/reports/20260927_audit[A1].md` |
| 2026-09-27 | 2 | Coerenza narrazione ↔ codice/DB (Cowork, backstop 60 gg) — senza browser né DB | **CON RISERVE** (0C/1H/3M/4L) — H1 dashboard "reconciled against Binance, zero discrepancies" falso per Kraken → corretto S129 `b1e36e0`; M1 Vol IV: Max, va ancora pubblicato | `audits/reports/20260927_audit[A2].md` |
| 2026-09-27 | 3 | Cruscotto mensile canali (Cowork auto) — GSC pos 18,1→10,4, 3 click; 0 contenuti nuovi | **REJECTED** (2C) — C1 Umami 401 = fonte già esclusa da Max il 16-set, prompt Cowork da aggiornare (Max); C2 pipeline editoriale ferma | `audits/reports/20260927_audit[A3].md` |
| 2026-10-28 | 1 | Monthly automated technical integrity (Cowork auto) — 376/376 test, schema coerente, blackout DB 26 e 27-ott | **APPROVED CON RISERVE** (0C/1H/0M/4L) — **H1 `log_trade` senza retry → CHIUSO S134** (`210446c`, coda locale dei trade: l'auditor aveva visto giusto, l'8-nov si è perso un BUY BTC); LOW-1 `last_trade_at` (R.6, non-lavoro); LOW-2 griglie ferme; LOW-3 retention non in BUSINESS_STATE (CEO); LOW-4 TODO 62a | `audits/reports/20261028_audit[A1].md` (travasato da CC in S134, 11-nov) |
| 2026-10-29 | 3 | Cruscotto mensile canali (Cowork auto, prompt v2 senza Umami) — 4/4 connettori OK, GSC pos 10,4→7,5 ma 2 click, Dev.to +16,6% senza nuovi post | **REJECTED** (1C/1H/3M/3L) — C pipeline editoriale ferma 3° ciclo (ultimo post 23-lug); H `/roadmap` e `/diary` in 1ª pagina a 0 click (title/meta, 4° ciclo); Vercel/Payhip non forniti | `audits/reports/20261029_audit[A3].md` (travasato da CC in S134, 11-nov) |
| 2026-11-25 | 1 | Monthly automated technical integrity (Cowork auto) — 395/395 test, 0 differenze di schema; misura l'esito dell'osservazione S134 | **APPROVED** (0C/0H/0M/7L) — HIGH-1 del 28-ott chiuso e verificato sul campo (coda trade, 0 blocchi dal riavvio S134); LOW memoria VM Supabase, `last_trade_at`, griglie ferme, `requests` non dichiarata, retention, TODO 62a | `audits/reports/20261125_audit[A1].md` (travasato S135) |
| 2026-11-26 | 3 | Cruscotto mensile canali (Cowork auto) — 4/4 connettori OK, Google impressioni −43% e 0 click, Dev.to +21% senza post nuovi | **REJECTED** (1C/2H/2M/4L) — C pipeline editoriale ferma 4° ciclo; nessuna delle due condizioni del 29-ott soddisfatta | `audits/reports/20261126_audit[A3].md` (travasato S135) |
| 2026-11-27 | 2 | Coerenza narrazione ↔ codice/DB (Cowork, backstop 60 gg) — con browser, senza DB | **CON RISERVE** (0C/1H/5M/9L) — **H1 `commentary.py`: il "CEO's log" pubblico è generato da un prompt che dà per fatto il Binance testnet → aperto** (verificato sul codice S135); M1-M2 dashboard (Kraken "non riconciliato", TF "LIVE · $100"); L6 PROJECT_STATE §2 → corretto S135 | `audits/reports/20261127_audit[A2].md` (travasato S135) |
| 2026-12-23 | 1 | Monthly automated technical integrity (Cowork auto) — codice fermo dall'11-nov, 395/395 test, riconciliazione OK per 29 notti | **APPROVED** (0C/0H/0M/8L) — LOW-2 tre riavvii non documentati → S135: 13-nov e 18-dic aggiornamenti macOS, 3-dic manuale; LOW-8 ciclo documentale fermo → sanato S135; LOW-3 griglie ferme da 39 giorni (Board) | `audits/reports/20261223_audit[A1].md` (travasato S135) |
| 2026-12-24 | 3 | Cruscotto mensile canali (Cowork auto) — 4/4 connettori OK, Google posizione media 7,2 → 16,8 (2 click), Dev.to +9% | **REJECTED** (1C/2H/2M/5L) — C pipeline editoriale ferma 5° ciclo, nessun commit dall'11-nov; snippet a 0 click 6° ciclo | `audits/reports/20261224_audit[A3].md` (travasato S135) |
| 2026-08-27 | 3 | Cruscotto mensile tutti i canali (Cowork auto) — Dev.to +16,8% senza nuovi post, Bing 2° click, GSC pos 13,8→18,1, 0 nuovi post blog | **CON RISERVE in peggioramento** (1C/2H/2M/2L; minaccia REJECTED al prossimo giro) — il **CRITICAL Umami 401** poggia su una premessa da verificare (il prompt Cowork non legge `DATA_CAVEATS.md`; la chiave risponde "Invalid API key", documentazione Umami senza vincolo di piano) → MASTER_TASK_LIST bug S127 | `audits/reports/20260827_audit[A3].md` (travasato da CC in S127, 16-set) |

---

---

## 8. Accoppiamento artefatti (cross-analisi)

L'Auditor NON vede le conversazioni: lavora SOLO sugli artefatti (brief,
report, diary, state file). La sua cross-analisi vale quanto e' accoppiabile
la catena.

CHIAVE DI ACCOPPIAMENTO: sessione (SXX) + SCOPE.
  brief:  YYYY-MM-DD_SXX[z]_brief_SCOPE.md     (scritto dal CEO)
  report: YYYY-MM-DD_SXX[z]_RforCEO_SCOPE.md   (scritto da CC, SCOPE ereditato)
Stesso SXX + stesso SCOPE = brief e report sono la stessa unita' di lavoro.

MANDATO: trova le incoerenze tra
  (a) cio' che il brief ha DECISO,
  (b) cio' che il report dice sia stato IMPLEMENTATO,
  (c) cio' che lo stato reale (codice / DB / sito live) mostra DAVVERO.
Un report senza brief accoppiabile, o un brief senza report, e' esso stesso
un finding.

DAL S135 (2026-12-27) — CEO E CC SONO UNA VOCE SOLA
Decisione di Max (`CLAUDE.md` [0b]): i brief del CEO non esistono piu'. Un
lavoro nasce da un piano che CC porta a Max in sessione e che Max approva.
Per i lavori da S135 in poi:
  - un report che dichiara "Origine: richiesta di Max in sessione, nessun
    brief" e riporta il piano approvato NON e' un finding per il brief
    mancante;
  - il confronto (a) si fa sul piano riportato nel report e sulle decisioni
    in PROJECT_STATE §4 / BUSINESS_STATE §4, al posto del brief;
  - restano finding: un report S135+ che non dichiara l'origine, e un brief
    (di audit, o precedente al S135) senza report.
ATTENZIONE PER L'AUDITOR: da S135 piano e report hanno lo stesso autore. Il
controllo incrociato CEO/CC non c'e' piu': l'audit e' l'unico controllo
indipendente oltre a Max. Il punto (c), lo stato reale, va verificato con
piu' rigore, non con meno.

GRANDFATHER — pre-S88
Gli audit Area 1 e Area 2 del 2026-05-27 (S87) hanno certificato la coerenza
fino a S87. La convenzione di naming vale da S88 in poi. I file pre-S88 hanno
naming storico disordinato: accoppiamento best-effort, e il disordine di
naming pre-S88 NON e' un finding (accettato consapevolmente, non rilevarlo
di nuovo — chiude il finding 2.4 dell'audit del 27/05).

NOTA FORMATO DATA: i file audit (reports/ e requests/) usano la data SENZA trattini
(`YYYYMMDD_audit[AX].md`); brief e report CEO usano la data CON trattini (`YYYY-MM-DD`).
L'Auditor gestisce entrambi i formati.

---

*Last updated: 2026-09-16 (S127) — §7 +righe A1 2026-08-26 e A3 2026-08-27 (travaso tardivo: i report erano rimasti in `bagholderai-audits/*/runs/`). Prec.: 2026-07-02 (S115a) — §A3 +obbligo di leggere `audits/DATA_CAVEATS.md` + MASTER_TASK_LIST prima dell'analisi (anti-doppione/anti-recidiva); nota fonti manuali (Umami 401); §7 +riga A3 2026-07-02. Prec.: 2026-07-01 (S114) — §7 +riga A1 2026-06-30 (CON RISERVE, 2 MED remediati in S114). Prec.: 2026-06-19 (S108) — §2 Area 3 cadenza mensile allineata anche nel corpo; §7 +riga A1 2026-06-01. Prec.: 2026-06-01 (S96) — Area 2 backstop 120→60 giorni; Area 3 cadenza bisettimanale→mensile.*
