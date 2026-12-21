# Orario chiaro

Pagina web per tenere sotto controllo la giornata lavorativa di chi usa
**IRIS (IrisWEB)** per le presenze: timbrature, giustificativi, ore lavorate,
saldo del giorno e del mese (debito o straordinari), assenze nella fascia
obbligatoria 09:00–12:00, ore mancanti, orario di uscita previsto e uscita
minima. Importa il cartellino dal PDF
"Stampa cartellino", confronta i propri calcoli con quelli di IRIS e prepara
l'elenco dei movimenti da richiedere per mettere in quadratura il cartellino.

![Schermata di Orario chiaro](docs/schermata.png)

È un **unico file HTML** (`index.html`), senza installazione e senza
connessione a server: si apre con qualsiasi browser, anche dal disco.

**Versione attuale: 2.3.0**. Novità e storico in [`CHANGELOG.md`](CHANGELOG.md).

## Come iniziare

- **Online**: apri la pagina pubblicata con GitHub Pages
  (<https://po-ravda.github.io/orario-chiaro-releases/>).
- **Sul tuo computer**: scarica `index.html` dall'ultima
  [release](https://github.com/PO-Ravda/orario-chiaro-releases/releases/latest)
  e aprilo con un doppio clic.

In entrambi i casi i dati restano solo nel tuo browser.

## Come si usa

### Importare da IRIS

Scarica da IRIS il PDF di **Stampa cartellino** (anche più mesi) e, nel
riquadro "Importa da IRIS", premi **Scegli il PDF**: si possono scegliere
più file insieme e, sul computer, anche trascinarli nel riquadro. Funziona
anche dal telefono. Il PDF viene letto solo nel browser e scartato subito.

Sul computer resta possibile anche la copia: apri il PDF, premi **Ctrl+A**
e poi **Ctrl+C**, torna nella pagina e premi **Importa** (la prima volta il
browser chiede il permesso di leggere gli appunti; in Firefox compare un
piccolo pulsante "Incolla" da cliccare). Si possono
importare più mesi, anche in momenti diversi: ogni importazione aggiorna solo
i giorni che contiene. Dopo un'importazione il riquadro si riduce a una riga:
**"Nuova importazione"** lo riapre, **"Annulla"** lo richiude senza cambiare
nulla.

### La giornata

- Scegli il giorno nel **calendario**: i puntini indicano i giorni da IRIS
  (blu), con modifiche da inserire (arancione), con richieste in attesa
  (viola) e da controllare (rosso). Sotto il nome del mese c'è il **saldo
  del mese** (debito o straordinari), confrontato con IRIS per i mesi
  passati.
- Il **dovuto giornaliero** viene da IRIS nei giorni importati, altrimenti
  dal tuo **orario settimanale** ("Imposta orario settimanale", dal lunedì
  al venerdì, valido da una data), altrimenti è 07:12. Se IRIS e il tuo
  orario non coincidono, la pagina propone di adeguarlo.
- **"Straordinari da svolgere"**: indica quanto vuoi fermarti in più e
  l'uscita prevista si sposta di conseguenza (non viene salvato).
- Inserisci o correggi **timbrature** e **giustificativi** (PB, RECPB,
  TRASA e TOREV per le trasferte, FERIE, LA, RCOMS, MVISM, MD100; il
  viaggio TOREV copre solo il tempo che manca al dovuto del giorno). I
  giustificativi contano sempre per intero; se fuori dalla fascia 9-12
  generano straordinario, un avviso ricorda che l'ufficio personale
  potrebbe contestarlo. Nelle giornate
  intere (lavoro agile, ferie…) la pagina controlla quali altri istituti
  sono ammessi. Ogni voce mostra il suo stato: **IRIS**,
  **da inserire** in IRIS o **in attesa** di autorizzazione. Nella finestra
  dei giustificativi la **striscia della giornata** mostra timbrature e
  giustificativi in ordine di orario: il nuovo giustificativo compare al
  suo posto, in rosso se si sovrappone a qualcosa, e un clic su un orario
  lo copia nel campo.
- Il **riepilogo** mostra totale ore (con il confronto "IRIS: 07:14 ✓"),
  saldo del giorno, straordinari, assenze 9-12, ore mancanti, uscita
  prevista e uscita minima (06:00). Sotto compaiono gli avvisi sulle situazioni da sistemare.
- La spunta **"Recupera assenze 9-12"** sceglie se le assenze nella fascia
  obbligatoria saranno coperte da un permesso (spunta tolta) o recuperate in
  giornata (spunta messa).

### Quadratura cartellino

Il pulsante **"Quadratura cartellino"** elenca, per il mese visualizzato, i
movimenti da fare in IRIS, divisi in trasferte, giustificativi e timbrature,
più le situazioni ancora scoperte. Spunta "inviata" quando fai la richiesta:
la riga sparisce da sola quando una nuova importazione trova il dato in IRIS.
"Copia elenchi" copia tutto in un testo. **"Elimina"** toglie una correzione o
una richiesta (con conferma) e la voce torna com'è in IRIS. Le correzioni che
renderebbero non conforme una giornata sono in rosso, con il motivo.

### Reimportare

A ogni nuova importazione le tue correzioni vengono confrontate con IRIS voce
per voce: quelle accettate tornano dati IRIS, quelle non ancora accettate
restano. Se IRIS ha cambiato una voce in modo diverso dalla tua correzione,
una finestra mostra le due versioni e ti chiede quale tenere.

### Salvare

Il salvataggio è facoltativo: automatico nel browser (spunta) e/o su file
("Salva su file", "Carica da file"). Il salvataggio nel browser resta solo su
quel browser e quel computer e non è una copia di sicurezza; il file
(`orario-chiaro-AAAAMMGG-HHMMSS.json`) si conserva dove vuoi. Si salvano solo
date, orari, codici, totali e orario settimanale.

**Dalla versione 2.0.0** il formato dei salvataggi è nuovo e incompatibile
con le versioni 1.x: i vecchi file non si caricano più e conviene
eliminarli; basta reimportare il cartellino da IRIS.

## Regole di calcolo

Le regole complete (ore lavorate, pausa pranzo, fascia 9-12, straordinari,
uscita prevista, giustificativi, trasferte, stati e riconciliazione) sono in
[`docs/REGOLE.md`](docs/REGOLE.md) e, in forma completa con struttura del
codice e casi di test, nel commento in testa a `index.html`.

Le regole riflettono l'orario di lavoro per cui la pagina è nata (dovuto
giornaliero predefinito 07:12, fascia obbligatoria 09:00–12:00, minimo 06:00, pausa
pranzo di 30 minuti tra le 12:00 e le 14:59): verificale con il tuo ufficio
del personale prima di farci affidamento.

## Riservatezza

- La pagina lavora solo nel browser: non invia dati a nessun server.
- Il PDF e il testo copiato da IRIS contengono nome e matricola: vengono
  letti e scartati subito, non sono mai mostrati né salvati.
- Il salvataggio contiene solo date, orari, codici e totali.

## Avvertenze

Orario chiaro è uno strumento personale e non ufficiale: non è collegato a
IRIS né al suo produttore, e i suoi calcoli non sostituiscono il cartellino
ufficiale.

## Per chi mantiene il repository

- `VERSION` contiene il numero della versione pubblicata. Quando cambia,
  GitHub Actions crea la release `v<versione>` con `index.html` allegato e
  le note prese dalla sezione corrispondente di `CHANGELOG.md`
  (`.github/workflows/release.yml`).
- A ogni aggiornamento di `main` la pagina viene ripubblicata su GitHub Pages
  (`.github/workflows/pages.yml`).

## Licenza

MIT, vedi [`LICENSE`](LICENSE).
