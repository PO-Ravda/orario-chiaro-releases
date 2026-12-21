# Novità di Orario chiaro

## 2.3.0 (21/12/2026)

### Quadratura cartellino
- Ogni riga ha il pulsante **"Elimina"**: toglie la correzione o la
  richiesta e la voce torna com'è in IRIS. Viene sempre chiesta conferma
  ("No, mantienila" / "Sì, elimina"); per le richieste già inviate la
  finestra ricorda di ritirarle anche in IRIS.
- Le correzioni che **renderebbero non conforme una giornata** (per
  esempio l'eliminazione di un'uscita che andava bene, o un giustificativo
  che si sovrappone al lavoro) sono in **rosso**, con il motivo spiegato.
  All'apertura un riquadro in cima indica quante sono e in quali giorni.
  L'aggiunta di timbrature non viene mai segnalata.

### Avvisi più precisi
- Gli avvisi dicono esattamente quali timbrature o intervalli sono
  coinvolti: "Due entrate di fila: E 08:00 ed E 13:30", "Entrata 14:34
  senza uscita", "Assenze nella fascia 9-12 non giustificate: 00:05
  (09:10–09:15)".
- Nuovo avviso per i **giustificativi che si sovrappongono** al lavoro o
  tra loro, con la correzione suggerita ("correggilo in 09:00–09:15").

### Finestra dei giustificativi
- In cima, la **striscia della giornata**: timbrature, giustificativi e
  trasferte in ordine di orario, con il codice prima dell'orario.
- Mentre scrivi, il nuovo giustificativo compare al suo posto, **in rosso**
  se si sovrappone a qualcosa.
- Un clic su un riquadro copia il suo orario nel campo "Dalle" o "Alle".

## 2.2.0 (18/12/2026)

### Trasferte: il viaggio compensa il debito
- Il viaggio di trasferta (**TOREV**) non è lavoro e non genera
  straordinario, ma **copre il tempo che manca per raggiungere il dovuto
  del giorno**. In tabella la voce mostra "compensa il debito".
- Il lavoro vero (timbrature e TRASA) conta sempre per intero, anche nei
  giorni con viaggio.
- Consiglio pratico: in IRIS, se una trasferta resa definitiva va
  corretta, meglio cancellarla e reinserirla che riaprire il cartellino;
  dopo una riapertura i totali possono restare quelli vecchi.

## 2.1.0 (18/12/2026)

### Importazione dal file PDF, anche dal telefono
- Nuovo pulsante **"Scegli il PDF"**: si sceglie il PDF di "Stampa
  cartellino" scaricato da IRIS (anche più file insieme) e la pagina lo
  legge da sola, senza copiare nulla. Sul computer si può anche trascinare
  il file nel riquadro.
- Il PDF è letto solo nel browser e scartato subito: non viene inviato né
  salvato. Funziona anche aprendo la pagina dal disco.
- Su telefono e tablet resta solo questa via; sul computer la copia con
  Ctrl+A e Ctrl+C rimane come alternativa.

### Giustificativi
- I giustificativi **non vengono più tagliati** quando generano
  straordinario: contano per intero, come in IRIS. Se la parte fuori dalla
  fascia 9-12 genera straordinario compare un avviso, perché l'ufficio
  personale potrebbe contestarlo, con il suggerimento di eliminare quella
  parte.

## 2.0.1 (16/12/2026)

### Correzioni
- Saldo del mese: un giorno che IRIS segna "timbrature non in sequenza"
  ma che hai già corretto nella pagina non viene più escluso come "da
  sistemare": conta con la tua versione. Restano esclusi i giorni non
  corretti e quelli con timbrature sbilanciate.

## 2.0.0 (16/12/2026)

### Attenzione: nuovo formato dei dati
- La 2.0.0 riparte da zero con un nuovo formato dei salvataggi,
  **incompatibile con le versioni 1.x**. I vecchi file di salvataggio
  vengono rifiutati e conviene eliminarli; i dati salvati nel browser dalle
  versioni 1.x vengono cancellati all'apertura. Basta reimportare il
  cartellino da IRIS.

### Dovuto giornaliero e orario settimanale
- Il **dovuto giornaliero** è quello di IRIS nei giorni importati,
  altrimenti quello del tuo **orario settimanale** (lunedì–venerdì, con data
  "Valido dal" e storico dei cambi), altrimenti 07:12. Sabato e domenica
  hanno dovuto 0.
- Se il dovuto di IRIS non coincide con il tuo orario settimanale compare un
  avviso con **"Adegua orario settimanale"**, che propone i valori di IRIS
  da confermare. I festivi (dovuto IRIS 0) non sono differenze.
- Al posto del dovuto modificabile c'è **"Straordinari da svolgere"**: serve
  solo a calcolare l'uscita prevista e le ore mancanti e non viene salvato.
- Avviso se il dovuto è positivo ma inferiore a 06:00.

### Saldo e straordinari
- Nuova voce **"Saldo del giorno"** = totale − dovuto, come la flessibilità
  di IRIS: in rosso il debito, in verde gli straordinari.
- **Straordinari** = saldo positivo. Nei fine settimana tutte le ore sono
  straordinari.
- Nel calendario, sotto il nome del mese, il **saldo del mese** ("Debito" o
  "Straordinari"): i giorni passati senza dati contano come debito, oggi
  conta solo a dovuto raggiunto, i giorni da sistemare (timbrature
  sbilanciate) sono esclusi e segnalati. Per i mesi passati c'è il
  confronto con IRIS (Ore rese − Ore dovute).
- Le **giornate intere** (FERIE, LA, RCOMS, MVISM, MD100) valgono il dovuto
  giornaliero.
- I giustificativi fuori dalla fascia 9-12 contano fino al dovuto
  giornaliero.
- L'uscita prevista aggiunge sempre la pausa pranzo se non è stata fatta;
  per il continuato vale l'uscita minima (06:00).

### Giustificativi
- Nuovo codice **MD100** (malattia retribuita al 100%): copre la giornata e
  prevale su timbrature e altri giustificativi.
- Riconosciuti i codici IRIS che contengono cifre.

### Importazione e salvataggio
- Dopo un'importazione il pulsante si chiama **"Nuova importazione"**;
  il riquadro riaperto ha **"Annulla"** e una nota che spiega che i mesi già
  importati restano.
- Il file di salvataggio ha data e ora nel nome
  (`orario-chiaro-AAAAMMGG-HHMMSS.json`); righe di aiuto spiegano la
  differenza tra salvataggio nel browser e su file.
- Tolta la sezione "Strumenti · esempio filtrato".

## 1.2.0 (16/12/2026)

### Trasferte
- Nuovo giustificativo **TOREV** (trasferta, viaggio), solo a intervallo:
  non conta come lavoro né come copertura del dovuto, ma nella fascia
  09:00–12:00 giustifica l'assenza, che non va recuperata.
- **TRASA** è ora indicato come servizio attivo della trasferta. TRASA e
  TOREV coprono le timbrature per servizio; avviso se c'è un TOREV senza
  TRASA.
- Nella Quadratura cartellino il blocco Trasferte comprende TRASA e TOREV.

### Giornate intere
- Con un giustificativo a giornata intera il totale è sempre 07:12.
- **Lavoro agile (LA)**: i giustificativi nella fascia 9-12 coprono solo la
  reperibilità e non generano straordinari; quelli fuori fascia o a durata
  non servono e chiedono conferma; recuperi (RECPB) e trasferte non sono
  ammessi.
- **FERIE, RCOMS e MVISM a giornata intera** non ammettono altri istituti
  nello stesso giorno.
- Le timbrature in una giornata intera non vengono conteggiate e sono
  segnalate; i casi non ammessi arrivati da IRIS compaiono tra gli "Ancora
  scoperti" della Quadratura.

## 1.1.0 (16/12/2026)

### Novità
- Il numero di versione è visibile accanto al titolo, nella scheda del
  browser e in fondo alla pagina.
- I salvataggi (file e browser) registrano la versione con cui sono stati
  creati.
- I salvataggi di versioni precedenti vengono convertiti automaticamente al
  formato attuale, con un messaggio e, per il salvataggio nel browser, una
  copia di riserva dell'originale.
- I file creati con una versione più recente vengono rifiutati con l'invito
  ad aggiornare la pagina, invece di rischiare una lettura sbagliata.

I salvataggi della 1.0.0 restano compatibili: si caricano senza perdere nulla.

## 1.0.0 (16/12/2026)

Prima versione pubblica.

### Giornate e calcoli
- Gestione di più giorni con calendario mensile; orario dovuto per giorno
  (07:12 predefinito, da IRIS o impostato a mano, es. 06:00 per il continuato).
- Totale ore come le "H lav." di IRIS: timbrature e trasferte unite senza
  doppi conteggi, giustificativi, pausa pranzo di 30 minuti.
- Assenze nella fascia obbligatoria 09:00–12:00, ore mancanti, straordinari
  oltre 07:12 con la fascia 9-12 considerata coperta.
- Uscita prevista e uscita minima (06:00), con la scelta "Recupera assenze 9-12".
- Uscita ed entrata nello stesso minuto ammesse.
- Avvisi: timbrature sbilanciate, giorni sotto le 06:00, assenze 9-12 non
  giustificate, giustificativi eccedenti, trasferte non coerenti con le
  timbrature per servizio.

### IRIS
- Importazione dal PDF "Stampa cartellino" (Firefox, browser, Acrobat
  Reader), anche più mesi, con percorso guidato in quattro passaggi.
- Confronto con i totali di IRIS ("IRIS: 07:14 ✓").
- Stati delle voci: IRIS, da inserire, in attesa.
- Riconciliazione voce per voce a ogni reimportazione, con finestra di
  confronto per i conflitti.
- Quadratura cartellino: movimenti da richiedere in IRIS per mese, con
  spunta "inviata" e copia degli elenchi.

### Altro
- Salvataggio facoltativo nel browser e su file.
- Calcolatrice orari indipendente.
- Strumento per creare un esempio del cartellino senza dati personali, utile
  se IRIS cambia formato.
