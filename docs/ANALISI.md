# App di segnalazione parcheggi – Analisi e ricerca di mercato

Bozza v0.2 · 4 dicembre 2026 · nome, stile e colori: da definire

---

## 1. Il problema

In Italia trovare parcheggio in città è un problema quotidiano e misurabile.

| Dato | Valore | Fonte |
|---|---|---|
| Auto ogni 1.000 abitanti | **701** (Italia, 2024), contro 578 nella media UE. È il valore più alto in UE. | Istat, *Indicatori del parco veicolare* |
| Tempo medio per trovare posto in strada | circa **30–35 minuti al giorno**, con punte di 45 minuti | Parclick (2022, studio commerciale, da prendere come ordine di grandezza) |
| Media europea | circa 15 minuti al giorno | Osservatorio AIPARK |
| Traffico urbano causato da chi cerca parcheggio | circa **30%** | Osservatorio AIPARK |
| Fascia oraria peggiore | 19:00–20:00 | Parclick |

**In breve:** molte auto, pochi posti e tempo perso ogni giorno. Inoltre chi cerca parcheggio genera traffico e inquinamento per tutti.

## 2. A cosa serve l'app

> **Chi sta per lasciare un parcheggio lo segnala; chi lo sta cercando lo trova subito.**

Ogni giorno milioni di posti si liberano, ma nessuno lo sa. L'app rende visibile quell'informazione nei pochi minuti in cui serve.

| Per chi cerca | Per chi lascia il posto | Per la città |
|---|---|---|
| Meno giri dell'isolato e meno stress | Un gesto rapido che aiuta qualcuno | Meno traffico parassita |
| Meno benzina e meno ritardi | Un riconoscimento (punti, reputazione) | Meno emissioni |
| Sa in anticipo se c'è posto | Fa parte di una comunità di quartiere | Dati sulla domanda di sosta |

## 3. A chi è dedicata

### Target primario
**Chi parcheggia in strada nelle grandi città, di sera e per motivi personali.** In concreto, residenti senza box o posto auto nei quartieri densi (ad esempio Roma, Milano, Napoli, Torino, Bologna, Palermo). È il gruppo con il problema più forte e più frequente: ogni sera, sotto casa.

### Target secondari

| Segmento | Bisogno | Note |
|---|---|---|
| Lavoratori pendolari in auto | Parcheggiare vicino all'ufficio | Picco al mattino |
| Chi va in centro per svago (cene, eventi) | Trovare posto vicino alla meta | Uso occasionale, alta urgenza |
| Professionisti in movimento (tecnici, agenti, rappresentanti, assistenza a domicilio) | Molte soste brevi al giorno | Molto frequenti; potenziali utenti a pagamento |
| Genitori (scuole, attività) | Soste brevi in orari fissi | Si conoscono tra loro: comunità naturale |

### Profili tipo (personas)

1. **Giulia, 34 anni, Roma (Monteverde).** Torna dal lavoro alle 19:30 e gira 20 minuti ogni sera. Non ha il box. *Vuole sapere se c'è posto prima di arrivare sotto casa.*
2. **Marco, 45 anni, tecnico caldaie a Milano.** Fa 6–8 interventi al giorno e prende spesso multe. *Il tempo per lui è denaro.*
3. **Luca, 27 anni, Napoli.** La sera esce in centro con gli amici. *Usa le app per tutto e condivide volentieri se c'è qualcosa in cambio.*

### Dove partire
**Decisione: tutta Italia, per tutti.** L'app è aperta ovunque fin dal primo giorno.
Resta il rischio della massa critica (vedi §6). Per attenuarlo, le funzioni "di tutti i giorni" (regole della via, dove ho parcheggiato, strisce blu) danno valore anche dove ci sono ancora pochi segnalatori. Inoltre la promozione iniziale può concentrarsi dove arrivano i primi utenti.

## 4. Il mercato

| Indicatore | Valore | Fonte |
|---|---|---|
| Valore della sosta su strisce blu in Italia | **795 milioni di euro** (2025, +2%) | Osservatori PoliMi |
| Pagamenti delle strisce blu non in contanti | **41%** nel 2025 (erano l'8% nel 2019) | Osservatori PoliMi |
| Mercato europeo smart parking | circa **3–4,5 miliardi di dollari** nel 2025, con una crescita annua stimata del 9–18% | Report di settore (stime molto variabili) |
| Quota delle app di sosta (mondo) | circa 33% del mercato smart parking, con crescita intorno al 15% annuo | Report di settore |

**Cosa ci dice:** gli italiani stanno passando in fretta alle app per la sosta. Però il mercato "pagato" riguarda soprattutto le strisce blu e i garage. Il parcheggio gratuito in strada, dove si perde più tempo, non è servito bene da nessuno.

## 5. Concorrenza

### Chi fa qualcosa di simile in Italia

| App | Cosa fa | Limiti |
|---|---|---|
| **Parcheggia** | Tocchi "Sto uscendo" e chi cerca vede il posto in un raggio da 150 m a 1 km. Nessuna prenotazione: vince chi arriva prima. | Poca diffusione; nessun incentivo forte a segnalare |
| **PLATEasy** (Roma) | Comunità che segnala posti liberi o in via di liberarsi, anche se non sei tu a lasciarli | Diffusione locale |
| **Social Parking** | Segnalazione dalla comunità con "Auto-Detect": rileva da sola quando lasci la sosta | Poca massa critica |
| **Spotter** (Milano, 2019) | Premiava con punti chi segnalava il posto appena lasciato | Era una sperimentazione; probabilmente non più attiva |
| **MonkeyParking** (Roma e San Francisco, 2014) | Asta a pagamento per il posto che stai lasciando | Diffidata a San Francisco perché vendeva suolo pubblico; polemiche anche a Roma |

### I grandi player (indiretti)

| App | Cosa fa | Perché conta |
|---|---|---|
| **EasyPark** | Pagamento delle strisce blu in oltre 800 città italiane, più la funzione **FIND**, che stima dai dati la probabilità di trovare posto in ogni via | È il rivale più forte: ha milioni di utenti e prevede i posti liberi. Non sa però *quando* un posto si libera davvero |
| **Telepass, MyCicero** | Pagamento delle strisce blu (Telepass in circa 500 località) | Abitudine di pagare dal telefono; possibili partner |
| **Parclick e simili** | Prenotazione di garage e parcheggi privati | Coprono il fuori strada, non la strada |
| **SpotAngels** (USA) | Mappa dalla comunità di regole, divieti e posti | Ha mostrato che il valore iniziale viene dalle **regole** (divieti, pulizia strade), non dai posti in tempo reale |

### Lo spazio libero
Nessuno unisce bene queste quattro cose:
- la segnalazione **in tempo reale** di chi sta lasciando il posto;
- un **incentivo** vero a segnalare;
- un **passaggio** sicuro del posto tra chi esce e chi arriva;
- la **legalità** italiana (niente vendita di suolo pubblico).

## 6. Perché app simili falliscono (lezioni)

1. **Massa critica (problema "uovo e gallina").** Senza tanti utenti nella stessa via non ci sono segnalazioni, e senza segnalazioni nessuno resta. È la prima causa di insuccesso.
2. **Il posto lo prende chi non ha l'app.** Il segnalato può sparire in pochi secondi, e la fiducia cala.
3. **Dati vecchi o falsi.** Servono scadenze rapide, conferme e reputazione contro gli abusi.
4. **Vendere un posto pubblico è vietato.** Haystack è stata bandita a Boston, Los Angeles, San Francisco e Santa Monica, poi ha chiuso. MonkeyParking è stata diffidata.
5. **Valore troppo stretto.** Se l'app serve solo quando trovi una segnalazione, la apri poco. Servono motivi per aprirla ogni giorno: regole della via, dove ho parcheggiato, pagamento delle strisce blu.

## 7. Vincoli legali in Italia (da verificare con un legale)

- **Niente vendita del posto.** Il suolo pubblico non si vende. Eventuali punti o premi devono riguardare la *segnalazione* (l'informazione), non il posto.
- **Tenere il posto a piedi.** Secondo la Cassazione (n. 19075/2015, come riportata dalle fonti) è tollerato solo se momentaneo e senza intralcio. Un'attesa lunga, o oggetti per riservare il posto, può diventare occupazione abusiva (art. 20 del Codice della Strada, multa da 173 a 694 euro). **L'app non deve chiedere di "tenere il posto" a qualcuno a piedi.**
- **Attesa in auto.** Chi lascia il posto può aspettare qualche minuto in sosta regolare. Va valutato quanto, senza intralciare il traffico.
- **Telefono alla guida.** Usare il telefono guidando è vietato (art. 173 del Codice della Strada). Segnalazione e ricerca devono funzionare **a un tocco, a voce o in automatico**, con l'auto ferma o da un passeggero.
- **Privacy (GDPR).** La posizione GPS è un dato personale. Servono consenso chiaro, dati ridotti al minimo e posizioni anonimizzate.

## 8. Funzionalità – prime proposte da discutere

### Il nucleo (cosa deve fare per forza)
1. **Segnala "sto uscendo"** con un tocco: posizione automatica e tra quanti minuti.
2. **Mappa dei posti in arrivo** vicino a te, con scadenza automatica.
3. **Avviso** quando si libera un posto vicino alla tua meta.
4. **Conferma dell'esito** ("trovato" o "già preso"), che alimenta la reputazione.

### Possibili elementi distintivi (da scegliere)
| Idea | Valore | Rischio o complessità |
|---|---|---|
| **Passaggio del posto** (chi esce aspetta qualche minuto chi arriva) | Risolve "lo prende chi non ha l'app" | Limiti legali sull'attesa; serve fiducia |
| **Rilevamento automatico** dell'uscita (tramite Bluetooth dell'auto o movimento) | Segnalazioni senza toccare il telefono | Batteria, privacy, precisione |
| **Punti o crediti** guadagnati segnalando, spesi per gli avvisi prioritari | Motiva a segnalare | Non devono sembrare la vendita del posto |
| **Previsione dei posti** dai dati storici | Utile anche con pochi utenti | Richiede dati |
| **Regole della via** (pulizia strade, ZTL, strisce blu e orari) | Motivo per aprire l'app ogni giorno | Dati comunali spesso mancanti |
| **Dove ho parcheggiato e promemoria della sosta** | Utilità quotidiana | Semplice |
| **Pagamento delle strisce blu** tramite partner (EasyPark, Telepass, MyCicero) | Ricavi e abitudine | Accordi commerciali |
| **Comunità di quartiere** (classifiche, gruppi di vicini) | Crea fedeltà locale | Moderazione |

## 9. Modelli di business possibili

| Modello | Pro | Contro |
|---|---|---|
| Gratis con funzioni premium (avvisi prioritari, più raggio, previsioni) | Semplice, scalabile | Pochi pagano finché l'app non è utile |
| Commissioni dai partner (strisce blu, garage) | Ricavi senza far pagare l'utente | Serve volume |
| Dati aggregati e anonimi venduti a comuni e aziende | Valore alto per la mobilità urbana | Lungo, serve tanta base |
| Abbonamento per professionisti (tecnici, rappresentanti) | Clienti con bisogno forte | Segmento più piccolo |
| Pubblicità locale | Facile da aggiungere | Rovina l'esperienza se esagerata |

## 10. Rischi principali

1. **Massa critica**: il rischio più grande. Serve un piano di lancio iper-locale.
2. **Concorrenza di EasyPark e Google**: hanno utenti e dati.
3. **Aspetti legali**: va escluso ogni scambio di denaro sul posto.
4. **Sicurezza alla guida**: l'interfaccia deve richiedere pochissime interazioni.
5. **Abusi**: segnalazioni false o per scherzo.

## 11. Decisioni prese

| # | Tema | Decisione |
|---|---|---|
| 1 | Dove | **Tutta Italia** fin da subito |
| 2 | Per chi | **Tutti**: residenti, pendolari, chi esce la sera, professionisti, genitori |
| 3 | Passaggio del posto | **Chi lascia il posto può aspettare chi arriva per un tempo massimo, se vuole.** Non è obbligatorio. Se nessuno prenota, vale "chi primo arriva". L'attesa avviene in auto, in sosta regolare, mai a piedi. |
| 4 | Incentivo | **Punti e reputazione.** I punti premiano la segnalazione (l'informazione), non vendono il posto. La reputazione sale con le segnalazioni confermate e scende con quelle false. |
| 5 | Funzioni quotidiane | **Sì, da subito:** regole della via, dove ho parcheggiato, strisce blu |
| 6 | Modello di business | **Gratis per ora.** Si decide più avanti, in base all'uso reale. |
| 7 | Formato | **Web app installabile** per la fase di test |

### Da definire nel prossimo passo
- Durata massima dell'attesa di chi lascia il posto.
- A cosa servono i punti: per esempio prenotare un posto in attesa, oppure avvisi prioritari.
- Strisce blu: solo informazioni (zone, orari, tariffe) o anche pagamento tramite un partner?
- Regole della via: da quali fonti prenderle (dati comunali, segnalazioni degli utenti).

---

### Fonti
- [Istat, Indicatori del parco veicolare 2024](https://www.istat.it/wp-content/uploads/2026/02/Statistica-Today_Indicatori-del-parco-veicolare_Anno-2024.pdf)
- [AGI, Gli italiani perdono 30 minuti al giorno in cerca di parcheggio](https://www.agi.it/cronaca/news/2022-04-30/automobilisti-italiani-perdono-30-minuti-giorno-parcheggio-16553725/)
- [CarX, 30% del traffico causato da chi cerca parcheggio](https://www.carx.it/news/traffico-in-citta-in-italia-il-30-causato-da-chi-cerca-parcheggio/)
- [Key4biz, Osservatori PoliMi sui pagamenti nella mobilità](https://www.key4biz.it/pagare-mentre-ci-si-muove-il-digitale-e-la-mobilita-italiana/570081/)
- [Telepass, strisce blu](https://www.telepass.com/en/consumer/services/street-parking)
- [EasyPark, funzione FIND](https://easypark.com/en-fr/why-easypark/find-parking)
- [Parcheggia su Google Play](https://play.google.com/store/apps/details?id=com.parcheggia.app&hl=it)
- [The Roman Post, app gratuita per trovare parcheggio a Roma](https://www.theromanpost.com/2024/05/arriva-lapp-gratuita-per-trovare-parcheggio-a-roma/)
- [Il Fatto Quotidiano, Spotter](https://www.ilfattoquotidiano.it/2019/12/17/spotter-lapp-che-ti-premia-se-segnali-il-parcheggio-auto-che-hai-appena-lasciato/5621598/)
- [Zeusnews, MonkeyParking e la vendita di parcheggi su suolo pubblico](https://www.zeusnews.it/n.php?c=21322)
- [PhoneArena, perché Haystack è fallita](https://phonearena.com/news/Why-in-street-parking-app-Haystack-failed_id65211)
- [Harvard Digital Initiative, SpotAngels](https://d3.harvard.edu/platform-digit/?p=4739)
- [Brocardi, tenere occupato il posto a piedi e Cassazione](https://www.brocardi.it/notizie-giuridiche/tenere-occupato-posto-auto-piedi-ecco-quando-rischi-multa-salata/5270.html)
- [alVolante, tenere il posto occupato: cosa si rischia](https://www.alvolante.it/da_sapere/legge-e-burocrazia/tenere-occupato-il-parcheggio-per-auto-cosa-dice-la-legge-397467)
- [Ken Research, mercato europeo smart parking](https://www.kenresearch.com/europe-smart-parking-market)
- [GII Research, mercato europeo smart parking](https://www.giiresearch.com/report/moi1910916-europe-smart-parking-market-share-analysis.html)
