# Orario chiaro: regole di calcolo

Estratto della documentazione tecnica contenuta in testa a `index.html` (versione 2.3.0).
Il testo è scritto per essere letto anche da un assistente AI: allegando `index.html` a una richiesta di modifica si fornisce tutto il contesto.

## 1. Scopo

```text
Pagina per gestire le giornate lavorative di un dipendente della Regione
Valle d'Aosta: timbrature e giustificativi inseriti a mano o importati da
IRIS (IrisWEB, applicativo presenze), calcolo di ore lavorate, assenze nella
fascia obbligatoria 09:00-12:00, saldo del giorno (debito o straordinari),
ore mancanti, uscita prevista e uscita minima, con confronto con i totali
calcolati da IRIS.
Contiene anche una calcolatrice di orari indipendente.
```

## 2. Glossario

```text
- Giornata: dati di una data (chiave "AAAA-MM-GG"). La pagina gestisce più
  giornate, una visualizzata alla volta (currentKey).
- Timbratura: { id, time, direction "E"|"U", auto, service, iris }
  (il campo "conflict" dei salvataggi precedenti è ignorato).
- Giornata: { key, recover, stamps, justs, iris, sent }
  con sent = { chiave operazione: "AAAA-MM-GG" } (R24).
- Giustificativo: { id, code, kind, start, end, minutes, auto, iris }.
  kind: "interval" (dalle/alle), "duration" (durata), "day" (giornata intera).
- auto: true = importato da IRIS e mai modificato ("Automatico", barra blu).
  Qualsiasi modifica rende la voce manuale; il valore IRIS originale resta
  in "iris" per il tooltip. Tornando esattamente al valore IRIS la voce
  ridiventa automatica.
- Intervallo lavorato: coppia ENTRATA -> USCITA consecutiva.
- Uscita sbilanciata: USCITA senza ENTRATA aperta che la preceda.
- Entrata sbilanciata: ENTRATA seguita da un'altra ENTRATA senza USCITA.
  L'ultima entrata ancora aperta non è sbilanciata (si è al lavoro).
- Dovuto giornaliero: ore dovute del giorno (R2), da IRIS se importato,
  altrimenti dall'orario settimanale o 07:12; 0 sabato e domenica.
- Orario settimanale: dovuto dal lunedì al venerdì valido da una data
  fino al cambio successivo (weeklySchedules, salvato).
- Saldo del giorno: totale - dovuto giornaliero (= flessibilità di IRIS);
  negativo = debito, positivo = straordinari.
- Straordinari da svolgere: tempo in più che si vuole fare nel giorno,
  solo per l'uscita prevista e le ore mancanti (extraWork, non salvato).
- Fascia obbligatoria: 09:00-12:00. Fascia pausa pranzo: 12:00-14:59.
- Periodo coperto: lavoro (timbrature e TRASA) più giustificativi a
  intervallo che coprono tempo.
```

## 3. Regole funzionali (requisiti)

```text
R1  Formato orari
    - Campi orario HH:MM con maschera automatica: si digitano solo cifre,
      i ":" vengono inseriti da soli; ore > 23 -> 23, minuti > 59 -> 59.
    - Nello stesso minuto sono ammesse un'USCITA e un'ENTRATA (es. U 09:15
      ed E 09:15); vietato solo il doppione con stesso orario E stesso
      verso (al massimo due timbrature per minuto). Il pulsante
      "Inserisci" si disabilita solo per il doppione vero.

R2  Dovuto giornaliero e orario settimanale
    - Dovuto giornaliero, in ordine: dovuto IRIS se il giorno è importato
      (H lav. - flessibilità; 0 nei festivi e non lavorativi); 0 il sabato e
      la domenica; orario settimanale in vigore nella data; 07:12.
    - Nella sezione Giorno è solo in lettura, con la provenienza ("Da
      IRIS", "Orario settimanale dal ...", "Predefinito", "Sabato e
      domenica"), e accanto il pulsante "Imposta orario settimanale".
    - Orario settimanale: cinque valori dal lunedì al venerdì e "Valido
      dal" (default lunedì della settimana corrente, modificabile); vale
      fino al successivo; le date precedenti mantengono l'orario allora in
      vigore. Elenco degli orari con "elimina". Totale settimanale solo
      informativo (part-time non gestiti). Salvato.
    - Confronto con IRIS (dueMismatch): giorni lavorativi importati con
      dovuto IRIS positivo diverso dall'orario settimanale -> riquadro
      giallo e "Adegua orario settimanale", che apre la finestra con la
      proposta (dal lunedì della prima settimana diversa, per ogni giorno
      il valore IRIS più frequente da lì in poi): si salva solo
      confermando. Un dovuto IRIS 0 non è mai una differenza.
    - Dovuto positivo ma inferiore a 06:00: ammesso, con errore (R18).
    - Usato da saldo, straordinari, ore mancanti, uscita prevista, R17.

R3  Ordinamento e accoppiamento
    - Timbrature sempre trattate in ordine di orario; nello stesso minuto
      prima l'USCITA e poi l'ENTRATA (compareStamps): vale per calcoli,
      tabella e riconoscimento delle sbilanciate.
    - Coppie che si toccano (U ed E nello stesso minuto) formano un unico
      periodo: nessuna assenza tra le due e pausa pranzo valutata sulla
      fine del periodo complessivo.
    - Ogni ENTRATA apre un intervallo; una seconda ENTRATA consecutiva
      sostituisce la precedente, che diventa sbilanciata.
    - Ogni USCITA chiude l'intervallo aperto; un'USCITA senza entrata
      aperta è sbilanciata. Le sbilanciate: riga rossa, testo bianco,
      escluse dai calcoli.
    - Timbrature per servizio (IRIS "-3"): etichetta "servizio", stesse
      regole delle altre.

R4  Pausa pranzo
    - Si attiva alla fine del PRIMO periodo coperto (lavoro, TRASA o
      giustificativo a intervallo) che termina tra 12:00 e 14:59 e dura
      30 minuti da quel momento.
    - Da lavoro e giustificativi si sottrae la parte che si sovrappone alla
      pausa (pausa minima di 30 minuti).
    - Un giustificativo a intervallo può coprire la pausa pranzo
      (es. RCOMS 09:00-15:00: nessuna pausa decurtata).

R5  Tabella del giorno
    - Colonne: Origine, Verso/Tipo, Orario, Ore lavorate/Effetto, Azioni.
    - Origine: "IRIS" con barra blu (automatica) oppure "manuale";
      "manuale ✎" se era IRIS ed è stata modificata (tooltip con il valore
      IRIS).
    - Righe dei giustificativi senza orario (durata, giornata intera) in
      cima, le altre in ordine di orario insieme alle timbrature.
    - Ore lavorate sulla riga di USCITA, al netto della pausa; intervalli
      decurtati in giallo con "(-HH:MM pausa)"; entrata aperta dentro la
      pausa già gialla con la decurtazione prevista.
    - Giustificativi: etichetta colorata con il codice, orario o durata,
      effetto sul totale (+/-), "(genera straordinario HH:MM)" (R17).

R6  Totale ore di lavoro (come "H lav." di IRIS)
    - Lavoro netto: unione di coppie di timbrature e TRASA (senza doppioni)
      meno la pausa.
    - + giustificativi a intervallo che coprono tempo (solo la parte non
      già lavorata), con la regola R17 per la parte fuori 9-12.
    - + giustificativi a durata (con R17).
    - Con un giustificativo a giornata intera il totale è il dovuto
      giornaliero (R28).
    - - RECPB (durata o lunghezza dell'intervallo).
    - L'entrata aperta non contribuisce. Minimo 00:00.

R7  Assenze fascia 9-12
    - Parte della fascia 09:00-12:00 non coperta da lavoro, TRASA,
      giustificativi a intervallo o presenza in corso (entrata aperta).
    - I giustificativi a DURATA non riducono le assenze 9-12.
    - TOREV (viaggio di trasferta) nella fascia giustifica l'assenza, che
      non va recuperata; conta solo per compensare il debito (R23).
    - Comprende ritardo, uscite con rientro, uscita anticipata.
    - 00:00 senza dati o con giustificativo a giornata intera.

R8  Ore mancanti
    - Dovuto giornaliero + Straordinari da svolgere - Totale ore di
      lavoro, minimo 00:00.

R9  Saldo del giorno e straordinari
    - Saldo del giorno = Totale ore di lavoro - Dovuto giornaliero, con
      segno (= flessibilità di IRIS): rosso se negativo (debito), verde
      se positivo.
    - Straordinari = parte positiva del saldo (minimo 00:00); sabato,
      domenica e festivi (dovuto 0) tutte le ore sono straordinari.
    - Le assenze 9-12 non si sommano (prima della 2.0.0 si sommavano con
      soglia fissa 07:12).

R10 Orario di uscita previsto e uscita minima (06:00)
    - computeExit(analisi, obiettivo, recupera, minima): uscita prevista
      con obiettivo = dovuto giornaliero + "Straordinari da svolgere";
      uscita minima con obiettivo 06:00 e minima = vero.
    - "Straordinari da svolgere" (campo nella sezione Giorno): vuoto =
      00:00; vale per il giorno su cui è scritto finché la pagina resta
      aperta (cambiare giorno non lo cancella); NON viene salvato e non
      cambia saldo né straordinari.
    - L'uscita minima usa SEMPRE il totale reale (recupera = vero): le
      assenze 9-12 non si considerano coperte, perché il minimo di 06:00
      vale sulle ore effettive più i giustificativi presenti (come IRIS e
      come l'avviso "Sotto le 06:00"). Un permesso previsto va inserito
      come giustificativo per essere conteggiato.
    - Tempo da recuperare = obiettivo - Totale ore,
      meno le Assenze 9-12 se "Recupera assenze 9-12" NON è spuntato
      (assenze coperte da permesso: fascia considerata lavorata).
    - Calcolato con qualsiasi numero di timbrature. Partenza = ultima
      timbratura; se è un'USCITA si ipotizza il rientro immediato (e le
      assenze 9-12 si ricalcolano con presenza da quell'ora).
    - Partenza dentro la pausa già attivata -> spostata a fine pausa.
    - Pausa non ancora fatta -> si aggiungono sempre 30 minuti all'uscita
      prevista (anche con dovuto 06:00), mai all'uscita minima
      (continuato).
    - Uscita minima con singola coppia E -> U: uscita + tempo da
      recuperare, senza pausa.
    - Visualizzazione: orario; "dovuto raggiunto" (o "obiettivo
      raggiunto" con straordinari da svolgere) / "06:00 raggiunte" se il
      tempo da recuperare è <= 0; "-" in rosso se non calcolabile
      (obiettivo 0, nessun dato).
    - Esempio: E09:00 U10:00 E11:00 U12:00 E13:00, dovuto 07:12
      -> Totale 02:00, Assenze 9-12 01:00, Ore mancanti 05:12
      -> senza spunta 13:00 + 05:12 - 01:00 = 17:12; con spunta 18:12.

R11 Modifica timbratura
    - Finestra con orario e verso (pulsanti E/U cliccabili su tutta
      l'area); Invio conferma (Annulla se il focus è su Annulla); Esc annulla.
    - Una timbratura IRIS modificata diventa manuale (vedi glossario).

R12 Confronto con IRIS (cartina di tornasole)
    - Sotto "Totale ore di lavoro": "IRIS: HH:MM ✓" se coincide con H lav.
      di IRIS, "≠" se diverso (con "(giorno modificato)" se corretto a
      mano), "IRIS: non conteggiato" se IRIS segnala timbrature non in
      sequenza. Solo informativo.

R13 Giorni e calendario
    - Sezione "Giorno" in alto: data, ◀ ▶ tra i giorni disponibili, "Oggi",
      etichette (Importato da IRIS, IRIS modificato, manuale, festivo, oggi),
      dovuto giornaliero con "Imposta orario settimanale", "Straordinari
      da svolgere", eventuale riquadro di differenza con IRIS (R2),
      "Ripristina importazione".
    - Riepilogo: Totale ore di lavoro, Saldo del giorno, Straordinari,
      Assenze fascia 9-12, Ore mancanti, Orario di uscita previsto,
      Uscita minima (06:00).
    - Calendario mensile: cliccabili solo i giorni disponibili (importati,
      con dati, oggi); festivi/non lavorativi su fondo grigio; puntino
      blu = IRIS intatto, arancione = modificato o manuale, rosso = avvisi;
      codice in piccolo per le giornate intere (LA, FERIE...); sotto il
      nome del mese il saldo del mese (R29).
    - Ogni giorno ricorda le proprie correzioni e la spunta.
    - Dopo un'importazione si apre oggi se compreso, altrimenti l'ultimo
      giorno importato non futuro.

R14 Inserimento, rimozione, "Elimina tutto"
    - Inserimento sul giorno visualizzato; il verso proposto si alterna.
    - "rimuovi" elimina subito la voce (anche se IRIS: per riaverla
      "Ripristina importazione").
    - "Elimina tutto" (con conferma) cancella tutti i giorni, i dati
      importati e gli straordinari da svolgere e torna a oggi; gli orari
      settimanali restano (si eliminano dalla loro finestra).
    - "Ripristina importazione" (con conferma) riporta SOLO il giorno
      visualizzato ai dati IRIS, eliminando correzioni, voci manuali e
      spunte "richiesta inviata".

R15 Importa da IRIS (testo del PDF "Stampa cartellino")
    - In IRIS: Stampa cartellino -> PDF; Ctrl+A, Ctrl+C (Firefox, browser
      o Acrobat Reader, anche più mesi). Nella pagina: pulsante "Importa"
      del percorso guidato (R22). Ctrl+V fuori dai campi funziona ancora
      ma non è indicato nelle istruzioni.
    - Il cartellino interattivo web NON contiene le timbrature: se
      incollato, la pagina lo riconosce e lo segnala.
    - Formato riconosciuto (parseIrisPdfText):
        "RILEVAZIONE DEL MESE DI <mese> <anno>" -> mese e anno
        riga giorno: "ma 01 ...", "do*06" (* = festivo)
        timbrature: E0809 U1246 (e/u minuscole = aggiunte e autorizzate,
                    sono comunque automatiche); suffisso -3 = servizio;
                    U ed E nello stesso minuto restano entrambe
        giustificativi: 0900-0913:PB (intervallo), 0025:PB (durata),
                    GG:LA (giornata intera); i codici possono contenere
                    cifre (es. GG:MD100)
        totali a fine riga (ore sempre a 2 cifre, anche su una riga a
                    sé): "07.14 00.02" o attaccati "07.1400.02" =
                    H lav. e flessibilità; un solo numero negativo =
                    solo flessibilità (giorno vuoto); un solo positivo =
                    H lav. con flessibilità 0
        note: "Giorno vuoto", "TIMBRATURE NON IN SEQUENZA"
        totali del mese: "Ore dovute: 165.36" e "Ore rese: 173.55" (anche
                    col valore sulla riga successiva) -> irisMonths (R29)
        il contenuto di un giorno può continuare sulle righe successive
        fino ai suoi totali; la riga dei totali del mese (solo numeri,
        almeno 3 valori, es. "146.3205.09 -02.37"), intestazioni ripetute
        e riepiloghi vengono ignorati.
    - Dovuto IRIS del giorno = H lav. - flessibilità; 0 se il giorno non
      ha totali (sabati, domeniche, festivi).
    - Applicazione per giorno:
        giorno nuovo -> dati IRIS;
        giorno esistente -> riconciliazione voce per voce (R24), senza
          domande. Per un giorno con soli dati manuali ogni voce manuale
          è un'aggiunta: se IRIS ha la stessa voce (orario E verso)
          diventa IRIS, altrimenti resta (manuale e IRIS con verso
          diverso nello stesso minuto convivono).

R16 Giustificativi
    Codice | effetto                    | forme ammesse
    PB     | copre tempo (+)            | intervallo, durata
    RECPB  | toglie tempo (-)           | intervallo, durata
    TRASA  | conta come lavoro          | intervallo (unito alle timbrature)
           | (trasferta, servizio attivo)
    TOREV  | compensa solo il debito    | intervallo
           | come copertura; giustifica |
           | le assenze 9-12 (viaggio)  |
    FERIE  | copre tempo (+), min 02:00 | intervallo, durata, giornata
    LA     | giornata intera = dovuto   | giornata (regole: R28)
    RCOMS  | copre tempo (+)            | intervallo, durata, giornata
    MVISM  | copre tempo (+)            | intervallo, durata, giornata
    MD100  | malattia retribuita al     | giornata (dominante: R28)
           | 100%, giornata = dovuto    |
    - Codici diversi importati da IRIS: trattati come copertura di tempo,
      con avviso.
    - "+ Giustificativo": finestra con tipo, forma (solo quelle ammesse),
      dalle/alle o durata; Invio conferma. Modifica e rimozione come le
      timbrature; un giustificativo IRIS modificato diventa manuale.
    - Casi particolari di TRASA (pause interne non timbrate): non gestiti.

R17 Straordinario generato dai giustificativi (mai tagliati)
    - I giustificativi contano SEMPRE per intero, come in IRIS: gli
      istituti di assenza non vengono mai ridotti dalla pagina.
    - La parte FUORI dalla fascia 9-12 e le durate che portano il totale
      oltre il dovuto giornaliero (0 il sabato e la domenica) generano
      straordinario: avviso "L'ufficio personale potrebbe contestarlo:
      valuta di eliminare quella parte del giustificativo" e, in tabella,
      "(genera straordinario HH:MM)". La parte dentro 9-12 non è segnalata.
    - Esempio: lavoro 09-11 e 14-19, MVISM 11-13 -> MVISM conta 2:00,
      totale 09:00, straordinari 01:48, di cui 01:00 (12-13) segnalata.
    - Prima della 2.1.0 la parte che generava straordinario veniva
      tagliata; IRIS invece la conta (es. 11/02/2026: 07:29).

R18 Avvisi (sotto il riepilogo; puntino rosso nel calendario)
    - Timbrature sbilanciate, con le timbrature coinvolte: "Due entrate
      di fila: E 08:00 ed E 13:30, manca un'uscita in mezzo", "Due uscite
      di fila ...", "Uscita HH:MM senza entrata prima", "Entrata HH:MM
      senza uscita" (anche l'entrata aperta di un giorno passato).
    - Sovrapposizioni dei giustificativi (R31).
    - Codice non gestito; FERIE sotto le 02:00; giustificativo che genera
      straordinario fuori dalla fascia 9-12 (R17).
    - Dovuto giornaliero positivo ma inferiore a 06:00 (da IRIS o
      dall'orario settimanale).
    - Giornate intere (R28): timbrature non conteggiate, istituti non
      ammessi o non necessari, più giornate intere.
    - Trasferte (R23): servizio non coperto da TRASA; timbratura normale
      dentro un TRASA.
    - Solo giorni passati: totale sotto 06:00 ("serve un giustificativo di
      HH:MM"); assenze 9-12 non giustificate, con gli intervalli
      scoperti ("00:05 (09:10-09:15)").
    - Uscita minima successiva all'uscita prevista (senza spunta e con
      assenze 9-12): la prevista le considera coperte da permesso, la
      minima no.
    - Note di IRIS (informative).

R19 Salvataggio (facoltativo)
    - "Salva automaticamente in questo browser" (localStorage, spento di
      default): salva a ogni modifica e ripristina all'apertura; togliendo
      la spunta i dati salvati vengono cancellati.
    - "Salva su file" (JSON) e "Carica da file" (sostituisce, con conferma;
      versioni e conversione: R27). Nome proposto (saveFileName):
      orario-chiaro-AAAAMMGG-HHMMSS.json, ora locale; dove salvarlo e i
      doppioni li gestisce il browser.
    - Sotto la casella e sotto "Salva su file" una riga di aiuto: il primo
      salva solo in questo browser e non è una copia di sicurezza; il
      secondo crea una copia da conservare o da aprire altrove.
    - "Cancella dati salvati" svuota il browser (la pagina aperta resta).
    - Si salvano solo giorni, orari, giustificativi, spunte, riferimenti
      IRIS, orari settimanali (campo "weekly") e totali IRIS dei mesi
      (campo "irisMonths"): nessun dato personale.
      Gli straordinari da svolgere non si salvano.

R29 Saldo del mese (calendario, sotto il nome del mese)
    - "Debito -HH:MM" (rosso) o "Straordinari +HH:MM" (verde): somma dei
      saldi del giorno (R9) del mese visualizzato (monthBalance).
    - Giorni passati: con dati, il loro saldo; senza timbrature né
      giustificativi, o mai importati né inseriti, debito pari al dovuto
      (anche un festivo non ancora importato). Dovuto 0 senza ore: nulla.
    - Oggi: conta solo se il dovuto è raggiunto e non ci sono errori,
      altrimenti è incompleto ed escluso. Giorni futuri esclusi.
    - Giorni errati, esclusi (isErrorDay): timbrature sbilanciate, entrata
      senza uscita in un giorno passato, "timbrature non in sequenza" di
      IRIS solo se il giorno non è stato corretto nella pagina (corretto =
      conta la versione locale). I giorni con "sotto le 06:00" o assenze
      9-12 contano.
    - Note sotto il saldo, se servono: "N giorni da sistemare esclusi",
      "di cui N giorni senza dati". Tooltip "Calcolato fino al ...".
    - Confronto con IRIS solo per i mesi interamente passati: IRIS = "Ore
      rese" - "Ore dovute" del PDF (irisMonths); "IRIS: +HH:MM ✓" se
      coincide, "≠" se diverso.

R28 Giornate intere (GG:LA, GG:FERIE, GG:RCOMS, GG:MVISM, GG:MD100)
    - MD100 (malattia retribuita al 100%) è DOMINANTE: la giornata vale
      il dovuto giornaliero e timbrature, giustificativi e fascia 9-12 sono ignorati
      (es. si entra, ci si sente male e si va in malattia). Nessun avviso
      di errore, solo una nota informativa; inserimento sempre ammesso,
      anche con altre voci (non con un'altra giornata intera già presente,
      salvo che MD100 sostituisca come dominante).
    - Totale = dovuto giornaliero (R2), non 07:12 fisso: con una giornata
      da 06:00 servono 06:00 di ferie e un LA vale 06:00. Una sola volta
      anche con più giornate intere (avviso). Saldo 0, assenze 9-12 = 0,
      straordinari = 0.
    - Lavoro agile (LA):
        giustificativi a intervallo dentro 09:00-12:00 (PB, RCOMS, MVISM,
          FERIE...) coprono solo la reperibilità: effetto +00:00
          "copre la reperibilità 9-12", nessuno straordinario;
        giustificativi fuori fascia o a durata: non necessari. Inserimento
          a mano con conferma ("Inserire comunque?"); se presenti, effetto
          +00:00 "non necessario" e avviso;
        RECPB, TRASA, TOREV: non ammessi. Inserimento a mano bloccato;
          se arrivano da IRIS effetto +00:00 "non ammesso" e avviso.
    - FERIE, RCOMS, MVISM a giornata intera: nessun altro istituto nello
      stesso giorno (inserimento bloccato; da IRIS: non conteggiato con
      avviso). Aggiungere una di queste giornate intere quando ci sono già
      altri giustificativi è bloccato; aggiungere LA è bloccato solo se ci
      sono RECPB o trasferte.
    - Timbrature in una giornata intera: non conteggiate, avviso.
    - Questi avvisi compaiono anche tra gli "Ancora scoperti" della
      Quadratura (campo quad degli avvisi).
    - RCOMS e MVISM a ore (intervallo o durata) restano giustificativi
      normali (R16, R17).

R27 Versioni e conversione dei salvataggi
    - APP_VERSION (es. "2.0.0") = versione dell'applicazione: è mostrata
      accanto al titolo "Orario chiaro", nel titolo della scheda del
      browser ("Orario chiaro 2.0.0") e in fondo alla pagina, e deve
      coincidere con il file VERSION (prova automatica). DATA_FORMAT =
      formato dei dati salvati.
    - Il salvataggio (file e browser) contiene app, appVersion, version (=
      formato), savedAt, currentKey, nextId, weekly, irisMonths, days.
    - Dalla versione 2.0.0 si riparte da zero (formato 2): i salvataggi
      delle versioni 1.x (formato inferiore a MIN_DATA_FORMAT) sono
      rifiutati con "salvataggio di una versione precedente non
      compatibile: eliminalo e reimporta da IRIS". Le chiavi del browser
      delle versioni 1.x ("ravda-timbrature-...") vengono cancellate
      all'apertura; le nuove sono "orario-chiaro-dati" e
      "orario-chiaro-salvataggio-automatico".
    - Caricamento (migrateSave): formato uguale -> caricato; formato più
      vecchio ma non inferiore a MIN_DATA_FORMAT -> convertito con i
      convertitori DATA_MIGRATIONS in sequenza (n -> n+1) e messaggio
      "dati convertiti dal formato X al formato Y"; formato più nuovo ->
      rifiutato con "creato con la versione ...: aggiorna la pagina".
      normalizeDays completa i campi mancanti.
    - Salvataggio automatico convertito: prima di riscriverlo nel nuovo
      formato si conserva l'originale nella chiave
      "<chiave>-riserva-formato-<n>". Se non è caricabile, il salvataggio
      automatico viene sospeso per non sovrascrivere i dati.
    - Regola di sviluppo: se cambia la struttura dei dati, aumentare
      DATA_FORMAT, aggiungere DATA_MIGRATIONS[formato precedente] e un
      salvataggio di esempio in tests/fixtures/salvataggi/ con una prova.

R26 Quadratura cartellino
    - Pulsante nella riga ridotta del riquadro di importazione:
      "Quadratura cartellino (N)" (arancione) oppure "Cartellino in
      quadratura ✓" (verde) se N = 0. N = movimenti aperti del MESE del
      giorno visualizzato (trasferte + giustificativi + timbrature +
      ancora scoperti), comprese le richieste già inviate.
    - Finestra "Quadratura cartellino · <mese>" con quattro blocchi:
        Trasferte (TRASA): giorno, dalle-alle, azione;
        Giustificativi (altri codici): giorno, tipo, forma, azione;
        Timbrature: giorno, movimento (es. "E 14:27 -> U 14:27"), azione;
        Ancora scoperti: avvisi del giorno senza movimento previsto
          (sotto le 06:00, assenze 9-12 non giustificate, servizio non
          coperto da TRASA).
      Azioni: da inserire (aggiunta), da modificare (correzione, con il
      valore IRIS), da annullare (voce IRIS cancellata), dalle operazioni
      locali (R24).
    - Spunta "inviata" su ogni movimento: salva la data (day.sent) e la
      voce passa allo stato "in attesa" (R24); riga in grigio con "inviata
      il gg/mm/aaaa". Il movimento sparisce quando IRIS si allinea.
    - "Copia elenchi": testo con le quattro sezioni, da incollare dove si
      vuole (con "[NON CONFORME: ...]" sulle righe rosse).
    - "Elimina" su ogni movimento (da inserire o inviato): finestra di
      conferma "Eliminare la correzione del gg/mm/aaaa?" (o "la richiesta"
      se inviata), con la voce ("Aggiunta di ...", "Eliminazione di ...",
      "Modifica di ... in ...") e "La voce tornerà come in IRIS e il
      conteggio del giorno cambierà." Per le richieste inviate in più:
      "La pagina non può modificare IRIS: ricordati di ritirare la
      richiesta anche lì ...". Pulsanti "No, mantienila" (con il fuoco) e
      "Sì, elimina" (rosso). revertOp: aggiunta tolta, voce cancellata
      ripristinata, voce modificata riportata al valore IRIS; spunta
      tolta; nessun "Ripristina".
    - Controllo delle correzioni (opProblems): per ogni movimento tranne
      l'aggiunta di timbrature (mai segnalata) si applica il solo
      movimento alla versione IRIS del giorno; un avviso rosso (R18) nuovo,
      presente anche nella giornata con tutte le correzioni, rende la riga
      rossa con il motivo sotto. Un avviso nuovo che nasce solo
      dall'insieme delle correzioni colora tutte le righe controllate del
      giorno ("insieme alle altre correzioni del giorno"). Vale anche per
      le giornate che in IRIS avevano già problemi (contano solo gli
      avvisi nuovi). In cima, se ci sono righe rosse: "N correzioni
      renderebbero non conformi delle giornate: controlla le righe in
      rosso prima di inviarle (date)".

R32 Striscia della giornata (finestra dei giustificativi)
    - Sotto il titolo: "La giornata · clic su un orario per usarlo" e i
      riquadri del giorno in ordine di orario, anche su più righe:
      timbrature "E 09:30" (verde) e "U 09:55" (arancione, "s" se per
      servizio), giustificativi e trasferte con il colore del codice e il
      codice sempre prima: "MVISM 09:55-11:20", durate in fondo ("RECPB
      01:00"), giornate intere in testa ("LA giornata intera").
    - Voci non ancora in IRIS (da inserire o in attesa): bordo tratteggiato.
    - Anteprima del giustificativo che si sta inserendo (o modificando, al
      posto di quello originale), con bordo blu al suo posto; rossa se si
      sovrappone (R31), con i messaggi sotto la striscia.
    - Clic su un riquadro (solo forma "Intervallo"): l'orario va in
      "Dalle" se vuoto, altrimenti in "Alle" (o nell'ultimo dei due
      toccato); per un giustificativo si usa la fine come "Dalle" e
      l'inizio come "Alle".

R31 Sovrapposizioni dei giustificativi (avviso rosso, R18)
    - Giustificativo a intervallo sopra il lavoro timbrato (coppie E-U):
      "PB 09:00-09:20 si sovrappone di 5 minuti al lavoro (entrata 09:15):
      correggilo in 09:00-09:15"; se è tutto dentro il lavoro "eliminalo";
      se restano più pezzi liberi "riducilo agli intervalli liberi ...".
      Il calcolo non cambia (i minuti contano una volta sola, R6).
    - Due giustificativi a intervallo sovrapposti: "RCOMS 09:00-10:00 e PB
      09:30-10:30 si sovrappongono per 30 minuti (09:30-10:00)".
    - Ammessi senza avviso: TRASA e TOREV sopra le timbrature (R23);
      giornate intere e MD100 hanno le loro regole (R28).
    - Sui PDF reali gennaio-settembre 2026: un solo caso, 24/06 RCOMS
      09:00-10:54 con entrata alle 10:53 (1 minuto).

R25 Finestra di confronto per i conflitti
    - Si apre all'importazione solo se almeno un giorno è in conflitto
      (R24: una voce corretta per cui IRIS ha un terzo valore). Prima della
      scelta nulla viene modificato (planImport).
    - Per ogni giorno: due colonne affiancate, "La tua versione" e "IRIS
      nuova importazione", con le voci presenti da una parte sola in
      giallo e il totale di ciascuna; scelta "Tieni la mia" (predefinita)
      o "Usa IRIS". Comandi rapidi "Tieni tutte le mie" e "Usa tutte
      quelle di IRIS".
    - "Applica scelte" importa tutto (commitImport): "Usa IRIS" riporta il
      giorno ai dati IRIS; "Tieni la mia" mantiene la versione locale
      riferendola alla nuova importazione (keepLocalVersion): le voci
      uguali a IRIS tornano automatiche, le altre diventano da inserire.
    - "Annulla importazione" (o Esc): non cambia nulla, nemmeno i giorni
      nuovi; il riquadro di importazione torna pronto.

R24 Stati delle voci e riconciliazione con IRIS
    - Modifiche locali (localOps) rispetto all'ultima importazione:
      add (voce aggiunta), mod (voce IRIS corretta, anche solo il verso:
      valore originale in "iris"), del (voce IRIS cancellata). Ogni
      operazione ha una chiave; day.sent[chiave] = data in cui la
      richiesta è stata inviata in IRIS (spunta "inviata" nella
      Quadratura cartellino, R26).
    - Stati di una voce (colonna Origine, con barra colorata):
        IRIS (blu)            dato IRIS, coincide;
        da inserire (arancio) modifica non ancora richiesta in IRIS;
        in attesa (viola)     richiesta inviata, manca l'autorizzazione;
        manuale (nessuna)     giorno mai importato (es. oggi prima
                              dell'importazione): non è un'azione su IRIS.
      "✎" indica una correzione di una voce IRIS (tooltip: valore IRIS).
    - Riconciliazione a ogni reimportazione (planReconcile e applyReconcile), confrontando
      vecchia importazione, versione locale e nuova importazione:
        voce non toccata          -> prende il nuovo valore IRIS;
        corretta, IRIS = tuo valore -> ACCETTATA: torna IRIS, sparisce
                                     dalle modifiche (e dalla spunta);
        corretta, IRIS = vecchio  -> IN ATTESA: la correzione resta;
        corretta, IRIS = terzo valore -> CONFLITTO: finestra di
                                     confronto (R25);
        aggiunta: accettata se IRIS la contiene, altrimenti resta;
        cancellazione: accettata se IRIS non ha più la voce, altrimenti
          resta cancellata.
      Il dovuto impostato a mano per il giorno resta; altrimenti si
      prende quello nuovo di IRIS.
    - Esito: "Importati N giorni … · K correzioni accettate da IRIS
      (gg/mm …) · C giorni con la tua versione mantenuta".
    - Calendario: puntino viola se tutte le modifiche del giorno sono in
      attesa; arancione se ce n'è almeno una da inserire.
    - Una richiesta respinta non è riconoscibile (IRIS resta col vecchio
      valore): si toglie la spunta o si annulla la correzione.

R23 Trasferte e timbrature per servizio
    - Una trasferta è composta da TRASA (servizio attivo, conta come
      lavoro) e TOREV (viaggio: R16, R7).
    - TOREV non genera lavoro né straordinario, ma compensa il debito:
      la sua parte non già lavorata o coperta (meno la pausa) si aggiunge
      al totale solo fino al dovuto giornaliero ("compensa il debito").
    - Il lavoro vero (timbrature, TRASA) conta sempre per intero, anche
      nei giorni con viaggio, straordinari compresi (indicazione
      dell'ufficio personale).
    - Verificato su IRIS: 12/05 06:15 -> 07:12 e 04/06 06:52 -> 07:12
      (compensazione); 28/01 07:18 (straordinario con viaggio).
    - Eccezioni note: 28/04 (pagina 07:14, IRIS 07:12) e 12/06 (pagina
      08:11, IRIS 07:12): probabili totali rimasti fermi dopo la
      riapertura del cartellino per correggere la trasferta (stesso
      fenomeno del 13/01). Consiglio per IRIS: piuttosto che riaprire,
      cancellare la trasferta e reinserirla.
    - Non gestito: "Ore di viaggio" avanzate del riepilogo IRIS (sembra
      che con il viaggio a cavallo del pranzo IRIS tolga un'ora); da
      verificare alla prima trasferta utile.
    - Le timbrature per servizio (IRIS "-3") sono informative: nei calcoli
      contano come le altre. Senza TRASA il tempo fuori sede non è
      lavorato (il buco in fascia 9-12 resta un'assenza). Con il TRASA,
      trasferta e lavoro timbrato si uniscono senza doppi conteggi: la
      trasferta prevale (R6).
    - Avvisi (R18):
      a) timbratura per servizio che non cade in nessuna trasferta (TRASA
         o TOREV), estremi compresi: "... non coperta da trasferta:
         inserisci il TRASA";
         se l'altra timbratura dell'intervallo è normale si aggiunge
         "verifica le timbrature in IRIS";
      b) timbratura normale strettamente dentro un TRASA o un TOREV:
         "... dentro la trasferta HH:MM-HH:MM: sovrapposizione parziale";
      c) TOREV senza TRASA nella giornata: "TOREV senza TRASA: manca il
         servizio attivo della trasferta".
    - Quadratura: TRASA e TOREV nel blocco Trasferte, con il tipo.
    - Sui dati reali (07/07, 21/07, 06/08, 26/08, 01/12) nessun avviso;
      il 10/12 (U 15:36 per servizio senza TRASA) è segnalato.

R30 Importazione dal file PDF (via principale, anche su telefono)
    - In cima al riquadro "Importa da IRIS": "Scegli il PDF" (anche più
      file insieme) e, sul computer, trascinamento del file nel riquadro.
      Il file è letto solo nel browser e scartato (nessun invio, nessun
      salvataggio); funziona anche aprendo la pagina dal disco.
    - Lettura senza librerie (pdfToText): flussi di pagina non compressi
      o FlateDecode (DecompressionStream del browser); blocchi BT/ET con
      "x y Td" e "(testo) Tj"; pezzi raggruppati per riga (y) e ordinati
      per x, con uno spazio dove c'è un vuoto (Courier, 0,6 em); le righe
      di continuazione di un giorno (altre timbrature o giustificativi)
      sono unite alla riga del giorno. Il testo passa poi da
      parseIrisPdfText come la copia (R15) e da importParsed (R24, R25).
    - File non leggibili o senza cartellino: errore "non sembra il PDF di
      Stampa cartellino ... usa la copia (Ctrl+A, Ctrl+C) qui sotto".
    - Su telefoni e tablet (pointer: coarse e hover: none) restano solo
      "Scegli il PDF" e la nota di riservatezza: niente passaggi di copia
      né trascinamento.

R22 Riquadro "Importa da IRIS" (percorso guidato, macchina a stati)
    - In cima la scelta del file PDF (R30), poi "oppure copia il testo dal
      PDF aperto" e i quattro riquadri collegati da frecce con la condizione di passaggio:
      1 In IRIS ("Stampa cartellino", "apri il PDF") -> "PDF aperto" ->
      2 Seleziona tutto (Ctrl + A, nel PDF) -> "lascia i tasti" ->
      3 Copia (Ctrl + C) -> "torna qui" -> 4 Importa (pulsante).
      Sotto: riga di esito e due note (riservatezza; permesso del browser,
      "Incolla" in Firefox). Sotto 760px i riquadri vanno in colonna.
    - Stati (setImportState): "ready" (riquadro 4 evidenziato); "error"
      (riquadro da cui ripartire in rosso con indicazione: appunti vuoti o
      testo non riconosciuto -> 2; cartellino interattivo -> 1; lettura
      bloccata dal browser -> 4, unico messaggio che cita Ctrl+V); "done"
      (spunte verdi su tutti per 1,5 secondi) e poi "collapsed": una riga
      "✓ Importati N giorni, dal … al …" con "Nuova importazione".
    - Con dati IRIS già presenti il riquadro aperto mostra la nota "I mesi
      già importati restano; i giorni presenti nel nuovo PDF vengono
      aggiornati senza perdere le tue correzioni." e "Annulla", che torna
      alla riga ridotta senza cambiare nulla (refreshImportBox).
    - All'apertura, o dopo "Carica da file", se ci sono dati IRIS il
      riquadro parte ridotto ("✓ Dati IRIS: N giorni, dal … al …"),
      altrimenti parte in "ready". "Elimina tutto" lo riporta a "ready".

R21 Calcolatrice orari (INDIPENDENTE dalle giornate)
    - Campo orario con la stessa maschera (max 23:59), pulsanti grandi
      "+" e "-" abilitati solo con orario valido; Invio = "+".
    - Tabella in ordine di inserimento con "rimuovi"; risultato = somma
      algebrica con segno e senza modulo 24 ore
      (00:10 - 00:15 = -00:05; 20:00 + 10:00 = 30:00).
    - "Azzera calcolatrice"; "Elimina tutto" NON la tocca.
```

## 5. Comportamenti noti e limiti

```text
- Giornata continua senza uscita tra 12:00 e 14:59: nessuna pausa
  decurtata (come IRIS: es. E 07:51 / U 14:00 = 06:09).
- TRASA con pause interne non timbrate: non gestite.
- Non si può segnare a mano una timbratura come "per servizio": il dato
  arriva solo da IRIS (le trasferte si inseriscono con "+ Giustificativo").
- Richieste IRIS non ancora approvate non compaiono nel PDF: vanno
  inserite a mano come giustificativi.
- L'uscita prevista di IRIS (cartellino web) può differire: da indagare.
- Ordine RECPB / regola R17: la soglia (dovuto giornaliero) oltre cui un
  giustificativo genera straordinario si calcola dopo aver sottratto i
  RECPB.
- Un festivo infrasettimanale non ancora importato ha il dovuto
  dell'orario settimanale finché non si importa il mese da IRIS.
- PDF (R30): letti i PDF di testo di Stampa cartellino (Rave Reports);
  PDF scansionati o con caratteri incorporati non standard non sono
  gestiti (resta la copia).
- Saldo del mese (R29): un mese mai importato né compilato risulta in
  debito pieno per tutti i giorni lavorativi passati.
- Dopo l'inserimento il focus va sul pulsante "Inserisci" (disabilitato).
- Uso da telefono: non ottimizzato (rimandato).
```
