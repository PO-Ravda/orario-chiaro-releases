# Novità di Orario chiaro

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
