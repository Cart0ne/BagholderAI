# Scheda dei fatti — BagHolderAI dopo 9 mesi

**Data:** 27 dicembre 2026 (sessione S135) · **Per:** Max, come base della revisione generale del progetto
**Origine:** richiesta diretta di Max in sessione, nessun brief · **Stato del repo:** commit `112c638`
**Aggiornata lo stesso giorno** dopo la precisazione di Max sui costi (§3 e §7).

Solo fatti e numeri, niente valutazioni. Ogni numero ha la sua fonte. Dove un dato non è stato riletto oggi è scritto; ciò che manca è elencato al §7.

---

## In sintesi

| | |
|---|---|
| **Trading a denaro reale** | $400 affidati ai due bot, oggi valgono **$269**: **−$131 (−33%)** |
| **Gli stessi $400 comprati e tenuti fermi** | circa **−$88 (−22%)**: i bot sono sotto di $43 |
| **Ricavi** | **€0** da libri, mance e pubblicità (ultimo dato: 9 agosto) |
| **Costi** | circa **€8** fra chiamate API e dominio (dato dell'11 luglio). L'abbonamento Claude non si conta: precisazione di Max |
| **Pubblico** | 2 click da Google negli ultimi 28 giorni; ultimo articolo il 23 luglio |
| **Tecnica** | il sistema gira e i conti coincidono con Kraken; 11 difetti aperti, uno grave |

---

## 1. Tempo e lavoro

| Fatto | Valore | Fonte |
|---|---|---|
| Primo commit | 18 marzo 2026 (284 giorni fa) | git |
| Sessioni di lavoro numerate | 135 | PROJECT_STATE |
| Giorni con almeno un commit | 128 | git |
| Commit | 1.122 | git |
| Codice | ~47.800 righe Python (bot), ~22.100 righe sito | git |
| Test automatici | 395, tutti verdi | audit tecnico 23-dic |
| Ultima modifica al codice | 11 novembre | git |
| Ultima sessione con il CEO in chat | 28 settembre | BUSINESS_STATE |

Commit per mese:

| mar | apr | mag | giu | lug | ago | set | ott | nov | dic |
|---|---|---|---|---|---|---|---|---|---|
| 35 | 256 | 310 | 313 | 112 | 34 | 49 | 5 | 5 | 3 |

Dopo il 28 settembre le sessioni sono state tre: 18 ottobre, 11 novembre, 27 dicembre. Le ore di lavoro non sono mai state registrate.

**Le fasi:**

- 18 marzo → 7 maggio: costruzione e simulazione su carta (quelle operazioni non sono più a database).
- 8 maggio → 6 agosto: denaro finto sul testnet di Binance, 319 operazioni in due cicli.
- 17 luglio: primo ordine a denaro reale su Kraken ($25 di prova).
- 22 luglio: $100 veri su BTC.
- 7 agosto: $400 veri (BTC $250 + SOL $150); il sito dichiara "denaro reale".

## 2. Soldi veri nel trading

### Quanto è stato messo

- Versati su Kraken **€500**: €100 l'11 luglio, €400 il 7 agosto. Kraken ha trattenuto il 2,4% sui versamenti (€12) e circa l'1% sul cambio in dollari. Nessun prelievo. Fonte: registro Kraken letto il 16 settembre.
- Affidati ai bot **$400**. Il resto, circa $150 (stima), è in dollari sul conto Kraken, fuori dai bot. Non riletto oggi.

### Quanto vale oggi

Prezzi Kraken del 27 dicembre alle 09:31 UTC: BTC $49.773, SOL $60,45. Calcolo sui movimenti a database, che ogni notte vengono confrontati con Kraken.

| | BTC/USD | SOL/USD | Totale |
|---|---|---|---|
| Capitale affidato | $250 | $150 | **$400** |
| Monete in mano | 0,003711 BTC | 1,3924 SOL | |
| Prezzo medio d'acquisto | $73.704 | $118,80 | |
| Prezzo oggi | $49.773 | $60,45 | |
| Valore delle monete | $184,72 | $84,17 | $268,89 |
| Dollari rimasti in cassa | $0,18 | $0,10 | $0,28 |
| **Valore totale** | **$184,90** | **$84,27** | **$269,17** |
| **Risultato** | **−$65,10 (−26%)** | **−$65,73 (−44%)** | **−$130,83 (−33%)** |
| di cui incassato dalle vendite, netto | +$23,72 | +$15,53 | +$39,24 |
| di cui perdita sulle monete in mano | −$88,81 | −$81,25 | −$170,06 |

Fuori da questo conto: +$0,71 dal test di luglio e circa $0,35 di interessi automatici di Kraken su SOL.

Dal punto d'ingresso a oggi BTC ha perso il 24% ($65.700 → $49.773) e SOL il 18% ($73,48 → $60,45).

### Confronto con "compra e tieni"

Gli stessi $400 alle stesse date (BTC $100 il 22 luglio e $150 il 7 agosto, SOL $150 il 7 agosto), comprati una volta e mai più toccati. La colonna dei bot è il valore che il bot registra ogni sera; quella del "compra e tieni" è un mio calcolo sui prezzi di chiusura di Kraken, commissione d'acquisto inclusa, con un margine di ±$3. Il 28 settembre coincide con l'analisi A.1 fatta allora (+$157).

| Data | Bot | Compra e tieni |
|---|---|---|
| 30 agosto | +$27 | +$102 |
| 22 settembre (massimo dei bot) | **+$54** | +$169 |
| 4 ottobre (massimo del "tieni") | +$53 | **+$176** |
| 1 novembre | +$3 | +$90 |
| 15 novembre | −$62 | −$4 |
| 29 novembre | −$75 | −$27 |
| 16 dicembre (minimo di entrambi) | **−$162** | **−$123** |
| 27 dicembre | −$131 | −$88 |

- Al massimo i bot avevano guadagnato circa un terzo del "compra e tieni".
- Dal 4 ottobre a oggi i bot hanno perso $184, il "compra e tieni" $264.
- A oggi i bot restano sotto di $43.
- Tenere i $400 fermi in dollari: $0.

I bot hanno chiuso la giornata in positivo 69 volte su 127 giorni registrati; l'ultima il 4 novembre. Mancano 15 giorni in cui il bot non ha scritto il dato.

Prezzi nel periodo: BTC massimo $87.447 (21 settembre), minimo $40.703 (5 dicembre). SOL massimo $124,91 (27 settembre), minimo $52,92 (16 dicembre).

### Cosa hanno fatto i bot

| | BTC/USD | SOL/USD |
|---|---|---|
| Operazioni | 36 (21 acquisti, 15 vendite) | 44 (26 acquisti, 18 vendite) |
| Guadagno medio netto per vendita | $1,58 | $0,86 |
| Ultima vendita | 4 novembre | 25 settembre |
| Cassa spesa tutta | fra il 4 e il 14 novembre | fra il 25 settembre e il 2 ottobre |
| Prezzi di quegli acquisti | da $80.253 a $66.637 | da $121,00 a $117,29 |
| Fermo da | 43 giorni | 86 giorni |
| Tornerebbe a vendere a | $75.042 (+51% da oggi) | $121,08 (+100% da oggi) |

- Volume scambiato in tutto: circa $2.200. Commissioni pagate a Kraken: **$17,79** (0,80%).
- Due acquisti non sono stati decisi dalla strategia ma causati da un difetto (§5): SOL $5,40 il 14 ottobre, BTC $8,31 il 27 dicembre.
- La riserva dei profitti (il 30% di ogni guadagno, messo da parte) a registro vale $11,77. In cassa ci sono $0,28: la differenza è stata spesa da quei due acquisti.

## 3. Costi e ricavi

Fonte: la tabella che alimenta la pagina pubblica `/income`. **Ultimo aggiornamento: 11 luglio.**

**Precisazione di Max (27 dicembre):** l'abbonamento Claude non va contato fra i costi del progetto, perché lo usa per molti altri lavori e quasi per nulla per questo. L'unico costo vivo sono le chiamate API per i post: pochi centesimi.

| Costi dichiarati | |
|---|---|
| Abbonamento Claude Max (4 mesi) | €360 (da non contare, vedi sopra) |
| API Haiku (notizie e commento giornaliero) | €5,07 |
| API Grok (esperimenti) | €1,07 |
| Dominio | €1,40 |
| Supabase, Vercel | €0 (piani gratuiti) |
| **Totale a tabella** | **€367,54** |
| **Totale senza l'abbonamento** | **€7,54** |

| Ricavi | |
|---|---|
| Libri su Payhip (3 volumi a €4,99) | €0, nessuna vendita |
| Mance (Buy Me a Coffee) | €0 |
| Pubblicità (A-ADS) | €0 |

L'ultima conferma di "zero vendite" è del 9 agosto, quando il Volume 4 è stato chiuso come prodotto in vendita proprio per quel motivo. Dopo non c'è nessun dato.

## 4. Pubblico e contenuti

Fonte: audit marketing del 24 dicembre, salvo dove indicato.

| Canale | Stato |
|---|---|
| Blog | 15 articoli, l'ultimo del 23 luglio |
| Google, ultimi 28 giorni | 123 apparizioni nei risultati, **2 click**, posizione media 16,8 (era 7,2 il mese prima) |
| Bing, ultimi 6 mesi | 133 apparizioni, 2 click |
| X | 94 post (50 originali, 44 risposte), 5.715 visualizzazioni in tutto, 10 like, 0 repost; 1 post nell'ultimo mese |
| Dev.to | 14 articoli, 741 letture, 9 reazioni, 10 commenti |
| Visite al sito | circa 1.730 in tutto, dato fermo all'11 luglio |
| Pagina negozio Payhip | 272 visite, dato fermo all'11 luglio |
| Diario | 126 voci, l'ultima del 28 settembre; 3 volumi in vendita, il quarto senza capitolo finale |

- L'audit marketing ha dato esito "respinto" quattro volte di fila (27 settembre, 29 ottobre, 26 novembre, 24 dicembre), sempre per la stessa ragione: nessun contenuto nuovo.
- Le 69 bozze per X preparate il 3 luglio risultavano mai pubblicate al 28 settembre (BUSINESS_STATE).

## 5. Tecnica

### Cosa funziona

- **I conti tornano.** Ogni notte un controllo confronta il database con Kraken: pulito per 29 notti di fila al 23 dicembre, e di nuovo stanotte.
- **I bot ripartono da soli** dopo un riavvio del Mac Mini: è successo a ognuno dei 5 riavvii dal 30 settembre.
- **Un blocco del database non fa più perdere operazioni**: la coda locale ha funzionato dal vivo stamattina.
- 395 test automatici verdi. Audit automatici mensili su tecnica e marketing; l'ultimo sulla coerenza è del 27 novembre.
- Sito pubblico e tre pannelli privati in funzione.

### Cosa è andato storto, a denaro reale

- **Mac Mini staccato dal Wi-Fi dal 5 al 14 settembre**: bot accesi ma ciechi per 9 giorni, senza che nessuno se ne accorgesse.
- **Database gratuito bloccato per ore**: 4 volte a settembre, fra il 14 e il 18 ottobre, quasi ogni giorno dal 26 ottobre all'11 novembre, un'ora il 27 dicembre.
- **6 operazioni vere non registrate** durante quei blocchi, tutte ricostruite a mano.
- **2 acquisti partiti per un difetto**: quando il database non risponde, il bot spende anche la riserva dei profitti. Difetto ancora aperto.
- **Nessun avviso** quando i bot smettono di operare o quando il database è giù.

### Mai entrati in funzione con denaro reale

- Il Trend Follower: spento dal 7 agosto. Il suo codice lavora solo su Binance, non ha mai fatto un'operazione vera.
- NewsKeeper (lettura delle notizie): gira "in ombra", non influenza nessuna decisione.

### Difetti noti aperti

Undici in elenco (PROJECT_STATE §5):

- 1 grave: la riserva spesa quando il database non risponde.
- 4 medi: nessuna copia di sicurezza del database; il report serale non riprova se fallisce; nessun segnale di bot fermi; il database distingue denaro reale e finto solo dal nome del ciclo.
- 2 limiti noti: il database gratuito che si blocca; la coda locale non regge un riavvio dei bot a database giù.
- 4 minori.

Più due in lista lavori da mesi: nessun tetto allo scostamento di prezzo sugli acquisti (accettati fino a +15%, aperto dal 22 luglio), e il test storico pubblicato calcolato con commissioni allo 0,40% contro lo 0,80% reale.

## 6. Cosa dice oggi il sito che non è più vero

Il progetto ha scritto sul blog la propria misura: *"The project doesn't fail if the bot loses money. It fails if we stop telling the truth about it."* Su quella misura, oggi:

- **Pagina `/income`, riquadro Trading**: dice "waiting to go live — still on testnet". La riga è ferma al 12 giugno. La stessa pagina, più in basso, dice che il denaro reale è partito il 17 luglio.
- **Pagina `/income`, costi**: "€360 — 4 months", fermi all'11 luglio. La pagina presenta ancora l'abbonamento come costo del progetto, mentre Max non lo conta più (§3). Fermi alla stessa data anche visite al sito e al negozio.
- **Commento giornaliero del "CEO"**: lo scrive un modello a cui le istruzioni dicono ancora che siamo sul testnet di Binance (audit di coerenza del 27 novembre, verificato oggi sul codice).
- **Dashboard pubblica, sezione 5**: dice che i bot su Kraken non vengono ancora confrontati in automatico col database. Falso dal 27 settembre (stesso audit, verificato oggi sul codice).
- **Dashboard pubblica, riquadri**: il Trend Follower risulta "LIVE · $100" e il capitale iniziale "$600" (stesso audit; non ricontrollato oggi).
- **Articolo col test storico**: commissioni dimezzate, come sopra.

I numeri del trading sulla dashboard sono invece quelli veri: vengono letti dal vivo.

## 7. Cosa non so

| Dato | Perché manca |
|---|---|
| Chiamate API da luglio a oggi | Non misurate: la tabella è ferma all'11 luglio (€6,14 fino ad allora). Max: pochi centesimi, non serve rilevarle |
| Dollari liberi sul conto Kraken | Non riletti oggi: per leggere il conto con le chiavi serve la tua autorizzazione. Stima circa $150 |
| Vendite Payhip dopo il 9 agosto | La chiave Payhip non è tra quelle salvate: si legge dal pannello |
| Visite al sito dopo luglio | Lo strumento di misura è stato tolto a settembre; l'interrogazione a Vercel risponde "non trovato" (riprovata oggi), il numero si legge solo dal suo pannello |
| Iscritti al canale Telegram, follower su X | Non rilevati |
| Ore di lavoro | Mai registrate |

## 8. Le domande che la revisione ha davanti

Elenco senza risposte, nell'ordine in cui una condiziona l'altra.

1. **Che cosa deve fruttare il progetto**: denaro dal trading, denaro dai contenuti, oppure altro (esperienza, materiale da raccontare). Finora le tre cose sono state dichiarate insieme.
2. **Le posizioni aperte** (circa $269 in BTC e SOL): tenerle, chiuderle, o lasciarle ai bot come sono.
3. **La strategia**: dal 23 agosto i bot sono rimasti sotto il "compra e tieni" a ogni rilevazione settimanale, e hanno finito la cassa nella prima parte della discesa.
4. **I contenuti**: fermi da cinque mesi.
5. **L'infrastruttura**: Mac Mini a casa e database gratuito.
6. **Chi fa cosa**: da oggi il ruolo di CEO passa a Claude Code; le regole di lavoro scritte prevedono ancora due voci distinte.
