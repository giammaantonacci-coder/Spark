# Funzionalità e flusso utente – web app di test

Bozza v0.2 · 4 dicembre 2026 · basata sulle decisioni di [ANALISI.md](ANALISI.md) §11 · nome, stile e colori: da definire

Questo documento descrive **cosa fa** l'app e **in che ordine**. Non contiene grafica.

---

## 1. Principi

1. **Un tocco, auto ferma.** Ogni azione importante si fa con un tocco. L'app ricorda di non usarla mentre si guida.
2. **Il posto non si vende.** I punti premiano chi segnala e servono per prenotare un posto in attesa, ma non si comprano e non si convertono in denaro.
3. **Attesa solo in auto.** Chi lascia il posto aspetta dentro l'auto, al massimo **5 minuti**, solo se vuole.
4. **Utile anche senza segnalazioni.** Regole della via, strisce blu e "dove ho parcheggiato" funzionano ovunque.
5. **Niente pagamenti nell'app.** Per le strisce blu si rimanda a EasyPark.
6. **Gentilezza prima di tutto.** L'app nasce per aiutare il prossimo: chi la usa si impegna a essere gentile, altruista e corretto, per un mondo un po' più buono.

---

## 2. Elenco delle funzionalità (web app di test)

### A. Account e primo avvio
| # | Funzione | Note |
|---|---|---|
| A1 | Presentazione in 3 schermate | Segnala, prenota, guadagna punti |
| A1b | **Impegno di gentilezza** | Ultima schermata della presentazione: l'utente si impegna a essere gentile e altruista con il prossimo. Si accetta con un pulsante "Mi impegno" (vedi §2b) |
| A2 | Permessi | Posizione (obbligatoria) e notifiche (consigliate), con spiegazione chiara |
| A3 | Accesso | Numero di telefono con SMS, oppure Google o Apple |
| A4 | Veicolo | Tipo (auto, moto, furgone) e dimensione (piccola, media, grande), per abbinare posti adatti |
| A5 | Punti di benvenuto | Un saldo iniziale per provare subito a prenotare |

### 2b. L'impegno di gentilezza (testo proposto)

> **Qui ci si aiuta.**
> Ogni posto che lasci è un piccolo regalo a qualcuno che non conosci.
> Mi impegno a:
> - essere **gentile** con chi incontro, anche se è di fretta;
> - **aiutare** il prossimo quando posso, senza chiedere nulla in cambio;
> - essere **onesto**: segnalo solo posti veri e rispetto chi arriva;
> - rispettare le **regole della strada** e la sicurezza di tutti.
>
> Insieme rendiamo le nostre città un po' più gentili.
>
> **[ Mi impegno ]**

- L'impegno viene ricordato con piccoli messaggi nei momenti giusti. Per esempio dopo uno scambio: "Grazie, oggi hai reso la giornata di qualcuno più leggera."
- Chi riceve un posto può dire **"Grazie"** a chi lo ha lasciato con un tocco. I grazie ricevuti si vedono sul profilo, accanto alla reputazione.

### B. Mappa (schermata principale)
| # | Funzione | Note |
|---|---|---|
| B1 | Mappa con la tua posizione | Tutta Italia (OpenStreetMap) |
| B2 | Posti che si stanno liberando | Indicatore con tipo (strisce bianche, blu, garage), minuti rimasti e "in attesa" se chi esce aspetta |
| B3 | Filtri | Strisce bianche, strisce blu, adatto al mio veicolo |
| B4 | Ricerca indirizzo / meta | Mostra i posti vicino a dove stai andando |
| B5 | Livelli di zona | Zone di strisce blu e regole della via sulla mappa (vedi E e F) |
| B6 | Pulsante principale | "Sto lasciando il posto" |

### C. Segnalare un posto (chi se ne va)
| # | Funzione | Note |
|---|---|---|
| C1 | "Sto lasciando il posto" | Posizione presa dal GPS, correggibile spostando l'indicatore |
| C2 | Dettagli rapidi | Tra quanto lo liberi (ora, 2, 5 o 10 minuti), tipo di striscia, dimensione del posto |
| C3 | "Posso aspettare" (facoltativo) | Chi esce si impegna ad aspettare in auto **fino a 5 minuti** chi prenota |
| C4 | Segnalazione attiva | Quanti utenti vicini la vedono, tempo di scadenza, possibilità di annullarla |
| C5 | Prenotato! | Avviso quando qualcuno prenota: nome, auto (modello e colore) e distanza |
| C6 | Scambio | Chi esce vede arrivare l'altro. Entrambi confermano "scambio avvenuto" |
| C7 | Scadenza automatica | Se nessuno prenota, la segnalazione resta visibile come "appena liberato" per pochi minuti, poi sparisce |

### D. Trovare e prenotare un posto (chi cerca)
| # | Funzione | Note |
|---|---|---|
| D1 | Dettaglio del posto | Indirizzo, distanza, tipo, dimensione, minuti rimasti, reputazione di chi segnala |
| D2 | Prenota con i punti | Possibile **solo se chi esce aspetta** (C3). Il posto viene tolto dalla mappa per gli altri utenti dell'app |
| D3 | Vai senza prenotare | Per posti senza attesa: "chi primo arriva" |
| D4 | Navigazione | Rimando a Google Maps, Apple Maps o Waze |
| D5 | Esito | "Ho parcheggiato" oppure "Era già occupato". In caso di posto occupato i punti vengono restituiti |
| D6 | Avvisi | Notifica quando si libera un posto vicino alla tua posizione o meta. **Con i punti arrivano prima agli altri** (avvisi prioritari) |

### E. Strisce blu (solo informazioni)
| # | Funzione | Note |
|---|---|---|
| E1 | Zone di strisce blu | Sulla mappa, dove disponibili |
| E2 | Orari e tariffe della zona | Per esempio: "Lun–Sab 8–20 · 1,50 €/h · domenica gratis" |
| E3 | "Paga con EasyPark" | Apre l'app EasyPark (o il suo sito). Nessun pagamento dentro l'app |
| E4 | Promemoria scadenza | Avviso facoltativo prima della fine della sosta impostata dall'utente |

### F. Regole della via
| # | Funzione | Note |
|---|---|---|
| F1 | Regole per via | Pulizia strade (giorno e ora), divieti, ZTL, carico e scarico, posti riservati |
| F2 | Fonti | **Dati dei comuni** dove sono disponibili (open data) + **segnalazioni degli utenti** |
| F3 | Segnala una regola | Con foto del cartello; gli altri utenti confermano o correggono |
| F4 | Avviso pulizia strade | "Domani 7–9 pulizia strade dove hai parcheggiato: sposta l'auto" |

### G. Dove ho parcheggiato
| # | Funzione | Note |
|---|---|---|
| G1 | Salvataggio della posizione | Automatico dopo "Ho parcheggiato", oppure manuale |
| G2 | Note e foto | Piano, colonna, dettagli |
| G3 | "Portami all'auto" | Navigazione a piedi |
| G4 | Unito a E4 e F4 | Promemoria strisce blu e pulizia strade sulla posizione salvata |

### H. Punti e reputazione
| # | Funzione | Note |
|---|---|---|
| H1 | Saldo punti e movimenti | Storico di guadagni e spese |
| H2 | Reputazione | Percentuale di segnalazioni confermate, visibile sugli annunci |
| H3 | Livelli | Crescono con le segnalazioni confermate (non con i punti) |
| H4 | Limiti contro gli abusi | Numero massimo di segnalazioni all'ora; chi ha bassa reputazione viene mostrato meno |

### I. Profilo e impostazioni
| # | Funzione | Note |
|---|---|---|
| I1 | I miei veicoli | Uno o più |
| I2 | Notifiche | Raggio degli avvisi, orari, tipo di avvisi |
| I3 | Privacy | Posizione usata solo quando serve; cancellazione dei dati |
| I4 | Aiuto e regole d'uso | Comprese le regole sull'attesa (solo in auto, massimo 5 minuti) |

---

## 3. Punti – proposta di valori (da confermare)

| Azione | Punti |
|---|---|
| Benvenuto | +10 |
| Segnalazione confermata (qualcuno ha parcheggiato) | +5 |
| Bonus attesa (hai aspettato e lo scambio è avvenuto) | +3 |
| Segnalazione onesta ma posto già preso da altri | +1 |
| Prenotare un posto in attesa | −3 |
| Posto prenotato ma trovato occupato | +3 (restituiti) |
| Avvisi prioritari | da definire (per esempio −1 per avviso, oppure un pacchetto settimanale) |
| Segnalazione falsa (segnalata da più utenti) | punti tolti e reputazione ridotta |

**Reputazione:** si calcola come percentuale delle segnalazioni confermate rispetto al totale. Sotto una certa soglia la segnalazione viene mostrata meno.

---

## 4. Flusso utente

### 4.1 Primo avvio
```
Apertura → Presentazione (3 schermate) → Impegno di gentilezza ("Mi impegno") → Permessi (posizione, notifiche)
→ Accesso (telefono / Google / Apple) → Veicolo → Mappa (con punti di benvenuto)
```

### 4.2 Chi lascia il posto
```
Mappa → "Sto lasciando il posto"
→ Conferma posizione → Dettagli (tra quanto, tipo, dimensione)
→ "Posso aspettare fino a 5 min?"  [Sì / No]
→ Segnalazione attiva (quanti la vedono, scadenza)
   ├─ Nessuno prenota → resta "appena liberato" per pochi minuti → scade
   │                    → se qualcuno conferma di aver parcheggiato: +5
   └─ Qualcuno prenota (solo se "Sì")
        → Avviso "Prenotato da Marco · Panda bianca · 400 m"
        → Attesa in auto (timer 5 min)
        → Scambio: entrambi confermano → +5 e +3 (bonus attesa) → l'altro può dire "Grazie"
        → Se l'altro non arriva entro 5 min → chi aspetta può andare, senza penalità
```

### 4.3 Chi cerca un posto
```
Mappa (o avviso) → tocca un posto → Dettaglio
   ├─ Posto con attesa → "Prenota (−3 punti)" → Navigazione
   │      → Arrivo → Scambio confermato da entrambi → "Ho parcheggiato"
   │      → Se era occupato → "Era già occupato" → +3 restituiti
   │                          → altri posti vicini
   └─ Posto senza attesa → "Vai" (chi primo arriva) → Navigazione
          → "Ho parcheggiato" / "Era già occupato"
→ Dopo il parcheggio: posizione salvata (G1)
   + promemoria strisce blu e pulizia strade se servono
```

### 4.4 Strisce blu
```
Mappa → tocca una zona blu → Orari e tariffe
→ "Paga con EasyPark" (apre EasyPark) → facoltativo: promemoria scadenza
```

### 4.5 Regole della via
```
Mappa → tocca una via → Regole (pulizia, divieti, ZTL)
→ "Manca o è sbagliato?" → Segnala con foto → altri utenti confermano
```

### 4.6 Dove ho parcheggiato
```
"Ho parcheggiato" → posizione salvata → (note e foto)
→ Più tardi: "Portami all'auto" → navigazione a piedi
```

---

## 5. Elenco delle schermate

| # | Schermata |
|---|---|
| 1 | Apertura |
| 2–4 | Presentazione (3) |
| 5 | Impegno di gentilezza |
| 6 | Permessi |
| 7 | Accesso |
| 8 | Veicolo |
| 9 | Mappa |
| 10 | Segnala · posizione |
| 11 | Segnala · dettagli e "posso aspettare" |
| 12 | Segnalazione attiva |
| 13 | Prenotato! · attesa (timer 5 min) |
| 14 | Scambio confermato |
| 15 | Dettaglio del posto |
| 16 | Navigazione / in arrivo |
| 17 | Ho parcheggiato |
| 18 | Era già occupato |
| 19 | Strisce blu · orari e tariffe |
| 20 | Regole della via · dettaglio e segnalazione |
| 21 | Dove ho parcheggiato |
| 22 | Punti e movimenti |
| 23 | Attività (in corso e passate) |
| 24 | Profilo, reputazione e livello |
| 25 | Impostazioni (notifiche, privacy, veicoli) |

---

## 6. Ancora da decidere
1. Valori dei punti (§3) e costo degli avvisi prioritari.
2. Durata della segnalazione senza prenotazione (per esempio 3 o 5 minuti).
3. Livelli, badge o classifiche: sì o no, e quanto "gioco" inserire.
4. Fonti dei dati comunali per strisce blu e regole: da censire città per città.
