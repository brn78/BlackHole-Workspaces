# Novità delle versioni

Il setup di ogni versione è nella pagina [Releases](https://github.com/brn78/BlackHole-Workspaces/releases).
Per aggiornare basta **Scarica e installa** in *Sistema → Impostazioni → Aggiornamento del programma* (dalla 1.136.0),
oppure caricare il setup nello stesso riquadro o eseguirlo sul server: dati, account e impostazioni restano.

## 1.226.0 · 4 dicembre 2026

Il bot delle presenze si adatta alle aziende che non lavorano per cantieri: tre parti diventano opzioni e, con tutte e
tre spente, il bot è un semplice timbro di entrata e di uscita.

> **Dopo l'aggiornamento**: da solo non cambia niente. Le tre opzioni partono come prima (cantieri cercati, viaggio
> contato, ferie e permessi gestiti) e l'elenco degli utenti da avvisare è vuoto. Si trovano in *Impostazioni →
> Telegram e presenze*.

**Novità**

- **Solo le sedi dell'azienda**: nel riquadro «Sedi e cantieri», alla voce «Alla fine di un'attività», si può scegliere
  di non cercare cantieri. Dalla posizione il bot scrive la sede in cui ci si trova, «Fuori sede» con la città oppure
  «Senza posizione»; se la chiusura non ha altre domande, l'attività si chiude da sola con il resoconto. Nella pagina
  Presenze la colonna diventa «Luogo», e l'ufficio sceglie il luogo al posto del cantiere quando aggiunge o corregge
  un'attività.
- **Viaggio non contato**: «Conta il viaggio» si può spegnere. Tutto il tempo è lavoro, niente chilometri, e le colonne
  del viaggio spariscono dagli elenchi e dai totali. «Ricalcola le ore» toglie il viaggio stimato alle attività già
  registrate e lo rimette quando si riaccende; un viaggio scritto a mano dall'ufficio resta.
- **Ferie e permessi che si spengono**: con «Gestisci ferie e permessi» spento spariscono la voce dal bot e la scheda
  dalla pagina. Le richieste rimaste da approvare si decidono ancora, e quelle già fatte restano nei conti e nei report.
- **Avviso delle richieste a chi si vuole**: in «Avvisa di ogni richiesta anche» si scelgono gli utenti che ricevono un
  avviso quando una persona chiede, cambia o elimina una richiesta di ferie o di permesso, e quando la richiesta viene
  approvata, rifiutata o revocata. L'avviso arriva nella campanella e poi per email e su Telegram, con le preferenze e
  gli orari di ognuno. Chi non può vedere le presenze di tutti riceve solo l'essenziale: chi, ferie o permesso, quando.
  Le assenze registrate dall'ufficio non vengono mandate.
- **Il bot come timbro**: con le sole sedi, il viaggio non contato, ferie e permessi non gestiti e nessuna domanda alla
  chiusura, la persona manda la posizione per entrare e la rimanda per uscire, e riceve subito il resoconto con il
  luogo e le ore. Ogni parte si riaccende per conto suo quando serve.
- **Informativa sulla posizione**: il testo proposto dal programma segue le scelte, e non parla di viaggio o di
  cantieri quando sono spenti.

**Correzioni**

- **Presenze, correzione di un'attività in sede**: una sede dell'azienda lasciata com'era in una correzione diventava
  lavoro generico. Ora resta una sede.
- **Guida**: aggiornato il capitolo delle presenze.

## 1.225.15 · 22 novembre 2026

Un ultimo giro di prova sulle parti che finora si erano viste poco: «Importa da una cartella» degli impianti, le
finestre della pagina di accesso (password dimenticata, cambio obbligatorio, prima configurazione), le Impostazioni e
il piano dei premi.

> **Dopo l'aggiornamento**: nel piano dei premi, con il fondo «percentuale del risultato», la percentuale va scritta:
> un piano salvato con quel campo vuoto aveva il fondo a zero e non dava premi a nessuno, e ora al salvataggio viene
> chiesta. In «Solo per i reparti» di una voce del piano si accettano solo i reparti delle schede del personale.

**Correzioni**

- **Premi, fondo dalla percentuale del risultato**: lasciando vuota la percentuale il piano si salvava lo stesso, con
  il fondo a zero. Ora la percentuale è obbligatoria, da 0 a 100.
- **Premi, limiti del piano**: un peso fuori misura, pesi delle tre parti tutti a zero o negativi, importi negativi
  si segnano sul loro campo prima di salvare. Un nome scritto in «Solo per i reparti» che non è un reparto vero viene
  rifiutato, con l'elenco dei reparti che ci sono: prima la voce si salvava e non valeva per nessuno.
- **Importa da una cartella, telefono del cliente**: le cifre dentro una matricola (per esempio quella di un
  registratore) potevano essere scambiate per un numero estero e proposte come telefono del cliente.
- **Importa da una cartella, cartella di clienti**: un file «leggimi» o «INFO» lasciato in cima alla cartella dei
  clienti la faceva leggere come un impianto solo, con dentro i file di tutti i clienti. Ora viene riconosciuta come
  cartella di clienti.
- **Importa da una cartella, «Torna alla revisione»**: se il cliente veniva rifiutato, tornando indietro si
  ritrovavano i dati proposti e le correzioni fatte a mano erano perse. Ora il modulo torna com'era.
- **Importa da una cartella, password**: una riga a cui si toglie la password non crea più una voce vuota nella
  gestione password.
- **Pagina di accesso**: quando una password o un codice vengono rifiutati (password attuale non giusta, nuova
  password troppo corta, codice della configurazione iniziale sbagliato), oltre all'avviso si segna il campo da
  correggere.
- **Messaggi dei controlli**: nei campi con accanto il file da cui viene il dato, il messaggio riporta solo il nome
  del campo.
- **Guida**: aggiornati i capitoli su accesso, impianti e indicatori.

## 1.225.14 · 22 novembre 2026

Finita la prova di ogni comando, sono stati ripresi i punti che erano rimasti aperti: quattro sono sistemati qui. In
più, il codice della verifica in due passaggi ora parte da solo.

> **Dopo l'aggiornamento**: all'accesso con la verifica in due passaggi il codice parte da solo alla sesta cifra, senza
> premere «Verifica»: su un PC condiviso la spunta «Non chiedere più il codice su questo browser» va tolta prima di
> scrivere il codice. Con un link di condivisione che accetta file non si possono più mandare programmi né file di
> comandi (.exe, .bat, .ps1 e simili): vanno messi in un archivio .zip. Una richiesta d'offerta ordinata solo in parte
> resta aperta, e diventa «Ordinata» quando tutte le righe sono in un ordine.

**Novità**

- **Codice a 6 cifre che parte da solo**: nel secondo passaggio dell'accesso, e quando si attiva la verifica in due
  passaggi (al primo accesso o dal profilo), appena la sesta cifra è scritta o incollata il codice viene inviato. Se è
  sbagliato il campo si svuota e si riscrive; lo stesso codice scritto due volte di fila aspetta il pulsante. Per
  disattivare la verifica serve ancora il pulsante.

**Correzioni**

- **Saldo dopo una nota di credito scritta a mano**: il saldo dal preventivo teneva conto solo delle note di credito
  nate dalle righe dell'acconto. Una nota di credito scritta a mano sull'acconto, con righe sue, non contava, e il saldo
  toglieva ancora l'acconto intero. Ora il suo importo si toglie dall'acconto, aliquota per aliquota, al centesimo.
- **Richiesta d'offerta ordinata in parte**: ordinando anche una sola riga la richiesta diventava «Ordinata» e per le
  altre non si poteva più aprire il confronto. Ora resta aperta finché ha righe da ordinare; in «Confronta e ordina» si
  scelgono le righe rimaste, quelle già ordinate compaiono in fondo con il numero del loro ordine e non si possono
  ordinare due volte.
- **Link che accettano file**: chi apre il link da fuori non può più caricare programmi e file di comandi, cioè i tipi
  che Windows avvia con un doppio clic. La pagina lo dice appena si sceglie il file e consiglia l'archivio .zip. Per gli
  utenti del programma, nei Documenti, non cambia nulla.
- **Dati dimostrativi**: gli indirizzi email e i siti delle schede di esempio ora stanno tutti sotto «.example», il nome
  riservato agli esempi, così una prova di invio non può arrivare a un indirizzo che esiste davvero.
- **Guida**: aggiornati i capitoli su accesso, condivisioni, acquisti e vendite.

## 1.225.13 · 21 novembre 2026

Ancora la prova sui comandi che nei giri precedenti non erano mai comparsi sullo schermo: la chiusura del mese delle
presenze, ferie e permessi, i DDT con le matricole, la fattura dal preventivo quando parte del materiale è già uscita
con un DDT, manutenzioni e scadenze. Una sola correzione, la stessa già fatta nei mezzi con la 1.225.12.

**Correzioni**

- **Scadenze dell'azienda e manutenzioni degli impianti**: scegliendo la ripetizione «Altro…» senza scrivere i mesi, la
  voce si salvava come «non si ripete», senza dirlo. Ora i mesi vengono chiesti, da 1 a 120.
- **Guida**: aggiornato il capitolo sulle scadenze.

## 1.225.12 · 21 novembre 2026

La prova è passata da mezzi e multe, attività, commesse, documenti, profilo e vendite. Il difetto più serio riguarda il
saldo di un preventivo dopo un acconto stornato.

> **Dopo l'aggiornamento**: in «Fattura… → Saldo» dal preventivo si detraggono solo gli acconti rimasti in piedi: un
> acconto stornato con una nota di credito non viene più tolto dal saldo. In «Salva come modello» di una commessa il
> codice scritto e le due spunte ora valgono: un modello salvato senza «Mantieni le persone assegnate alle attività»
> nasce davvero senza le persone.

**Correzioni**

- **Saldo dopo un acconto stornato**: il saldo dal preventivo toglieva tutti gli acconti fatturati, anche quelli già
  stornati con una nota di credito. Dopo un acconto fatturato per errore e stornato, al cliente si fatturava meno del
  preventivo. Ora di ogni acconto si detrae quello che resta, al centesimo, anche quando lo storno è parziale.
- **Salva come modello (commesse)**: il codice scritto nella finestra, «Copia i membri» e «Mantieni le persone assegnate
  alle attività» non avevano effetto: il modello prendeva sempre il codice successivo, con i membri e con le persone.
  Ora il codice è quello scritto (se è già usato lo dice) e le due scelte fanno quello che dicono.
- **Scadenze dei mezzi e delle attrezzature**: con la ripetizione «Altro…» e i mesi non scritti, la scadenza si salvava
  come «non si ripete».
- **Fattura d'acconto**: una percentuale scritta male viene segnata sul campo, con i limiti (da 1 a 100).
- **Profilo, «Quando disturbarmi»**: ritardo del mattino e anticipo della sera lasciati vuoti vengono segnati.
- **Guida**: aggiornati i capitoli su saldo e acconti, modelli di commessa e scadenze dei mezzi.

## 1.225.11 · 21 novembre 2026

La prova è passata da comunicazioni, presenze, schede tecniche degli impianti e indicatori (premi e schede delle
persone).

> **Dopo l'aggiornamento**: se tra i modelli di conteggio delle presenze c'erano dei doppioni dei due modelli di serie
> (due «Giornaliero 8 ore», due «A mezz'ore con fasce»), al primo avvio spariscono: solo quelli identici, mai cambiati e
> mai assegnati a qualcuno. I modelli creati o modificati da voi non vengono toccati.

**Correzioni**

- **Modelli di conteggio doppi**: alla prima apertura del report delle presenze i due modelli di serie potevano nascere
  due volte, tutti e due «predefiniti». Ora nascono una volta sola.
- **Modelli di conteggio, numeri fuori misura**: un valore fuori dai limiti veniva rifiutato con un messaggio in minuti
  per un campo in ore, e veniva segnato un altro campo dal nome simile; un campo lasciato vuoto valeva zero. Ora ogni
  numero ha i suoi limiti scritti nel messaggio e si segna il campo giusto. Il giorno da cui vale un'assegnazione deve
  avere un anno sensato.
- **Comunicazioni, riunioni**: giorno, ora, fine dopo l'inizio e link della videochiamata si controllano prima della
  conferma di pubblicazione, con il campo segnato. Prima lo si scopriva a conferma già data.
- **Premi**: un peso, una soglia o la percentuale di una fascia scritti male si salvavano vuoti. Ora il campo viene
  segnato.
- **Schede delle persone**: la nota di un colloquio accettava un giorno nel futuro e finiva nell'anno dopo, fuori
  dall'elenco. Ora il giorno arriva fino a oggi. Una valutazione salvata senza voti né motivazione non dice più
  «salvata».
- **Guida**: aggiornati i capitoli su comunicazioni, modelli di conteggio, valutazioni e premi.

## 1.225.10 · 21 novembre 2026

La prova è passata dalle finestre interne di preventivi, acquisti, magazzino e contabilità: quelle che si aprono da
un'altra finestra e che i giri precedenti non avevano mai raggiunto. Le correzioni che contano sono sui conti.

> **Dopo l'aggiornamento**: nel registro IVA degli acquisti una fattura con righe a detraibilità diversa (per esempio
> un'auto al 40% e il resto al 100%) ha una riga per ogni detraibilità. Le registrazioni già fatte restano come sono
> finché la fattura non viene salvata di nuovo. Il cliente di un preventivo collegato a un progetto o a una commessa non
> si cambia più: prima va tolto il collegamento. Nei solleciti ai fornitori il giorno «Da risentire il» non può essere
> già passato.

**Novità**

- **Bilancio di verifica**: quando una scrittura libera ha mosso il conto dei clienti o dei fornitori senza indicare il
  nome, sotto i saldi compare la riga «Senza cliente» o «Senza fornitore»: è la differenza tra il saldo del conto e la
  somma dei nomi.
- **Scrittura libera**: una riga sul conto dei clienti o dei fornitori senza il nome chiede conferma prima di
  registrare.
- **Guida**: aggiornati i capitoli su prima nota, registri IVA, bilancio di verifica, preventivi, acquisti e stati di
  avanzamento.

**Correzioni**

- **IVA detraibile riga per riga**: con righe della stessa aliquota a detraibilità diversa, la parte non detraibile
  veniva calcolata con una percentuale media arrotondata e scartava di qualche centesimo, di più al crescere
  dell'importo. Ora ogni detraibilità ha la sua riga nel registro, con la sua parte di imponibile e di imposta, e
  l'imposta detraibile è proprio la percentuale scritta accanto.
- **Conti delle righe di una fattura d'acquisto**: una detraibilità lasciata vuota o scritta male diventava 100% senza
  dirlo. Ora il campo viene segnato.
- **Liquidazione IVA**: l'acconto di dicembre scritto male o negativo non vale più zero: la chiusura si ferma e segna il
  campo.
- **Scrittura libera**: il nome di un cliente o di un fornitore scritto e non scelto dall'elenco si perdeva senza
  avviso. Ora ferma la registrazione.
- **Preventivi, cambio del cliente**: cambiando il cliente, il preventivo restava nel progetto del cliente di prima, e
  accettandolo risultava accettato quel progetto. Ora il programma lo dice subito e spiega come togliere il
  collegamento.
- **Preventivi, «Apri la commessa»**: le ore stimate scritte male aprivano la commessa con zero ore.
- **Preventivi, offerta del fornitore**: in un foglio Excel o CSV la partita IVA scritta in una riga sopra la tabella
  non faceva riconoscere il fornitore. Un ricarico scritto male non fermava «Aggiungi»: le righe entravano con quello di
  prima.
- **Acquisti, risposte dei fornitori**: uno sconto o dei giorni di consegna sbagliati davano un avviso generico senza
  indicare il campo. Ora viene segnato il campo, con i limiti.
- **Acquisti, solleciti**: i controlli sul giorno e sulla nota arrivavano dopo l'invio dell'email: il sollecito poteva
  partire senza restare registrato. Ora si controlla prima di spedire.
- **Acquisti, «Arrivato senza magazzino»**: una quantità negativa o più alta dell'ordinato veniva rifiutata con «quantità
  non valida», senza indicare il campo né il limite.
- **Acquisti, «Ordina il materiale» dal preventivo**: una quantità scritta male valeva zero e la voce restava fuori
  dall'ordine senza avviso.
- **Magazzino, carico da un documento**: il bordo rosso della quantità restava anche dopo averla corretta.
- **Commesse, stati di avanzamento**: la data di un SAL accettava il futuro. Ora arriva fino a oggi.

## 1.225.9 · 21 novembre 2026

Ancora la prova sui comandi mai comparsi: le finestre interne di preventivi e vendite. Una correzione sulla contabilità.

> **Dopo l'aggiornamento**: importando lo storico delle vendite, una fattura con la data precedente all'inizio della
> contabilità e segnata «già incassata» resta fuori dai conti insieme al suo incasso. Prima l'incasso poteva entrare in
> prima nota da solo.

**Correzioni**

- **Storico delle vendite e contabilità**: una fattura di prima dell'inizio della contabilità, importata «già
  incassata» con la scadenza dopo l'inizio, metteva in prima nota l'incasso senza la fattura: il cliente risultava a
  credito senza rate aperte. Ora l'incasso prende la data della fattura e resta fuori dai conti con lei.
- **Guida**: aggiornato il capitolo sullo storico delle vendite.

## 1.225.8 · 21 novembre 2026

Le importazioni da file, provate una per una: clienti, attività, commesse, personale, mezzi, dispositivi del
monitoraggio, preventivi, ordini, fatture storiche, listino, listini dei fornitori, password, estratti conto. Ogni
elenco è stato esportato e riletto, poi importato con testi lunghissimi, date e numeri impossibili.

> **Dopo l'aggiornamento**: nelle anteprime delle importazioni una data che non esiste (come il 31 febbraio) viene
> segnalata sulla riga. Un valore troppo lungo o scritto male non fa più rifiutare la riga dopo l'anteprima: la riga
> entra e il valore finisce nelle note, tra le cose «Da controllare».

**Novità**

- **Importazione dei clienti**: dall'anteprima il tasto «Le colonne» riporta alla scelta delle colonne con le scelte
  già fatte. Se un file Excel ha altri fogli non letti, l'anteprima lo dice.
- **Guida**: aggiornati i capitoli sulle importazioni, sull'estratto conto e sui listini dei fornitori.

**Correzioni**

- **Date che non esistono**: nelle importazioni da foglio una data impossibile veniva accettata nell'anteprima. Ora
  viene segnalata. In personale, mezzi e preventivi alcune date sbagliate sparivano senza lasciare traccia.
- **Righe date per buone e poi rifiutate**: in attività, commesse, personale, mezzi, dispositivi, preventivi, ordini e
  fatture storiche un titolo troppo lungo, un telefono, dei chilometri o uno sconto scritti male passavano l'anteprima e
  venivano rifiutati dopo. Ora o lo dice l'anteprima, o la riga entra con il valore tra le cose «Da controllare».
- **Importazione dei clienti**: con le colonne non importate messe nelle note, i numeri di riga dei messaggi non
  corrispondevano a quelli del foglio.
- **Estratto conto**: una riga con una data inesistente entrava nei totali mostrati e poi veniva scartata. Ora è un
  errore sulla riga e resta fuori dai totali. Nell'abbinamento un importo a zero o negativo viene segnato.
- **Listino**: i messaggi indicavano la riga con un numero più basso di uno.
- **Listini dei fornitori**: con il nome del listino cancellato l'importazione partiva lo stesso.
- **Scadenze**: lo scadenzario esportato non veniva riletto dall'importazione.
- **Password**: nell'importazione le voci scelte senza nome ora vengono segnate.

## 1.225.7 · 21 novembre 2026

L'ultima parte della prova a tappeto. Ogni funzione del server (sono 1.277) è stata chiamata direttamente, senza passare
dalle pagine: senza accesso, con un utente senza alcun permesso, con dati che non esistono, scritti male o vuoti,
controllando ogni volta che nei dati non cambiasse nulla. Nessuna ha risposto a chi non doveva e nessuna è andata in
errore. Poi il codice delle pagine è stato confrontato con quello che compare sullo schermo, e sono stati provati a mano
il calendario, la prima configurazione, le pagine senza alcun dato e le pagine pubbliche dei link.

> **Dopo l'aggiornamento**: nei campi che hanno anche l'ora il tasto in fondo al calendario si chiama «Adesso» (nei
> campi con la sola data resta «Oggi»). Il link online di un preventivo in bozza con la validità già passata non si crea
> più: prima si cambia la validità o si fa una revisione.

**Novità**

- **Calendario**: nei campi che hanno anche l'ora il tasto che scrive il momento attuale si chiama «Adesso». Quando oggi
  (o adesso) è fuori dai limiti del campo il tasto resta spento e dice perché. Prima scriveva un valore che poi veniva
  rifiutato.
- **Pagina di accesso e prima configurazione**: quando manca un dato o le due password non coincidono, oltre all'avviso
  viene segnato il campo da sistemare, come nel resto del programma.
- **Archivio di rete senza cartelle**: se non è ancora stata aggiunta nessuna cartella, la pagina lo dice e
  all'amministratore offre il tasto per aggiungerle. Prima compariva «il tuo profilo non ha il permesso», anche
  all'amministratore.
- **Guida**: aggiornati i capitoli sulle date, sul link del preventivo e sull'Archivio di rete.

**Correzioni**

- **Preventivo online**: per una bozza con la validità già passata il link si creava lo stesso: il preventivo veniva
  segnato «inviato» e il cliente riceveva un link già scaduto. Ora è rifiutato con il motivo e la bozza resta bozza.
- **Preventivo online, pagina del cliente**: un'email scritta male nel campo facoltativo veniva rifiutata senza indicare
  il campo. Ora il campo viene segnato. Il documento mostrato al cliente ha un controllo in più su ciò che può
  contenere.
- **Listini dei fornitori**: l'anteprima di un listino METEL chiesta senza alcun file rispondeva con un messaggio tecnico
  in inglese. Ora dice «Nessun file ricevuto.».

## 1.225.6 · 21 novembre 2026

La terza parte della prova a tappeto: i comandi che eliminano, spediscono o cambiano lo stato dei dati, premuti uno per
uno su dati di prova. Per ognuno è stato controllato che «Annulla» non scriva nulla, che la conferma dica davvero che
cosa succede e che quello che va nel cestino torni com'era. Due correzioni riguardano la contabilità.

> **Dopo l'aggiornamento**: la scheda di un cliente o di un fornitore che ha fatture, note di credito, DDT o
> registrazioni in contabilità non si elimina più, nemmeno spostandola nel cestino. Per non vederla più negli elenchi
> basta renderla «non attiva». Una scheda di questo genere già nel cestino ci resta finché non la ripristini. Le schede
> senza documenti si eliminano come prima.

**Novità**

- **Schede con fatture o registrazioni**: una scheda cliente o fornitore con documenti di vendita emessi, fatture
  ricevute o registrazioni contabili non va nel cestino e non si elimina per sempre: né una alla volta, né in gruppo, né
  da sola allo scadere dei 30 giorni del cestino. Il messaggio dice che cosa ha la scheda e suggerisce di renderla «non
  attiva». Prima si poteva eliminare, e fatture e crediti restavano senza intestatario.
- **Elimina definitivamente, detto per intero**: la conferma dell'eliminazione definitiva di una scheda elenca tutto
  quello che se ne va con lei: gli impianti con le loro certificazioni, le richieste di assistenza, le pratiche, i
  solleciti e i mandati di addebito.
- **Conferme dove mancavano**: «Togli il versamento» di una liquidazione IVA, «Ripristina quella di serie» della Home e
  «Togli» della carta intestata di un modello di stampa ora chiedono conferma. Prima partivano subito.
- **Guida**: aggiornati i capitoli sul cestino dei clienti, sulle liquidazioni IVA e sulla Home.

**Correzioni**

- **IVA in un esercizio chiuso**: togliere il versamento o riaprire una liquidazione eliminava registrazioni anche in
  un esercizio già chiuso. Ora vengono rifiutati con il motivo: se serve davvero, prima si riapre l'esercizio da «Fine
  anno».
- **Liquidazioni chiuse senza il nome del periodo**: nella finestra del versamento e nel registro delle attività il
  periodo di una liquidazione chiusa restava vuoto.
- **Modello di stampa di serie**: ripristinando dal cestino un modello che era quello di serie, ne restavano due per lo
  stesso genere di documento. Ora quello ripristinato torna l'unico.
- **Banca**: «Registra in prima nota» senza aver scelto il conto dava un errore nella pagina. Ora il campo del conto
  viene segnato.
- **File di testo vuoti**: aprendo un file di testo vuoto compariva «Errore del server (416)». Ora si legge «Il file è
  vuoto.».
- **Commesse**: la conferma dell'eliminazione dice che la commessa resta 30 giorni nel cestino, e quella che elimina
  anche le attività non dice più che non si potranno recuperare: tornano ripristinando la commessa.
- **Frasi delle conferme**: corretti gli accordi quando la cosa da eliminare è una sola o ha un solo file («1 scheda,
  che resterà senza categoria», «La voce non ci sarà più»), e alcune frasi nei tipi di mezzi, nelle multe, nei link
  condivisi e nei modelli delle presenze.
- **Campi vuoti senza avviso**: sei comandi con il campo vuoto mettevano solo il cursore nel campo, senza dire nulla:
  il commento e la sottoattività di un'attività, l'email a cui mandare un link, il nome di un preferito, la durata di
  un turno di reperibilità senza l'inizio, la prova del nome nelle Impostazioni. Ora compare l'avviso e il campo viene
  segnato.

## 1.225.5 · 20 novembre 2026

La seconda parte della prova a tappeto: ogni modulo è stato confermato con valori sbagliati di ogni genere (lettere al
posto dei numeri, date impossibili, testi smisurati, segni speciali, testi fatti apposta per forzare il database). Il
programma ora indica il campo che non va anche quando il rifiuto arriva dopo il salvataggio, e ricerche e cestino sono
più robusti.

**Novità**

- **Il campo rifiutato, segnato**: quando un salvataggio viene rifiutato per un valore che non va (un'email scritta
  male, un nome già usato, una data con l'anno sbagliato), il campo di cui parla il messaggio prende il bordo rosso e
  il cursore. Prima il messaggio diceva che cosa non andava, ma il campo andava cercato. Vale anche nei riquadri delle
  Impostazioni e nella pagina di un preventivo.
- **Numeri e date fuori misura**: un numero sotto il minimo o sopra il massimo, i decimali dove va un numero intero,
  una data con l'anno fuori da 1900–2100 o lasciata a metà fermano il salvataggio prima che parta. L'avviso dice il
  campo e il motivo.
- **Orari a fasce**: un'ora scritta male o una fine prima dell'inizio fermano il salvataggio nella reperibilità, nei
  gruppi, nel personale e nel profilo, con il campo segnato.
- **Database**: tutte le letture e le scritture sono state ricontrollate una per una e provate con testi fatti apposta
  per forzarle (SQL injection): nessun passaggio trovato. Il controllo ora si ripete a ogni versione.
- **Guida**: il capitolo sull'interfaccia spiega i valori che non vanno.

**Correzioni**

- **Valori cambiati senza dirlo**: nelle regole delle presenze (ore dei pasti e del pernottamento, minuti di viaggio)
  e nei ritocchi della voce da testo una lettera lasciava in silenzio il valore di prima, e un numero troppo grande
  veniva portato al limite. Ora il salvataggio si ferma e dice quale campo.
- **Valori sbagliati accettati**: il sito di un contatto della rubrica scritto male e la scadenza di un mezzo con un
  anno impossibile venivano salvati. Ora vengono rifiutati.
- **Ricerche con % e _**: nelle ricerche questi due segni facevano da jolly, e cercando «%» si trovava tutto. Ora si
  cercano come sono scritti: in contabilità, registro delle attività, distinte, acquisti, preventivi, vendite,
  assistenza, magazzino, fatture ricevute e posta.
- **Ricerca dei documenti**: un tipo di file troppo lungo veniva scartato e la ricerca tornava senza filtro. Ora non
  trova nulla.
- **Cestino**: al ripristino il contenuto di una voce viene controllato prima di usarlo, e una voce alterata viene
  rifiutata.
- **Magazzino**: in un movimento la quantità o il costo da controllare e le matricole in più dei pezzi indicano il
  campo della riga giusta.
- **Fatture ricevute**: le rate che non fanno il totale indicano gli importi.
- **Clienti e fornitori**: il codice si controlla prima di salvare, e sulla scheda di un fornitore il messaggio non
  parla più del «Codice cliente».
- **Modelli di stampa**: una misura che non si legge viene detta insieme a quelle fuori dai limiti.
- **Documenti**: il nome doppio di una cartella dice «una cartella chiamata», non più «chiamato».

## 1.225.4 · 20 novembre 2026

Una prova a tappeto di tutti i comandi del programma, pagina per pagina e tasto per tasto: ogni modulo ora indica il
campo da sistemare, e i difetti trovati lungo la strada sono corretti.

**Novità**

- **Il campo da sistemare, in tutti i moduli**: quando un salvataggio si ferma perché manca un dato o un valore non
  va, l'avviso dice che cosa manca, il campo prende il bordo rosso e il cursore ci va sopra, anche se sta in una
  linguetta che non stavi guardando. Il bordo se ne va appena scrivi o scegli. Prima in molti moduli compariva solo
  l'avviso, e il campo andava cercato. Se i campi da sistemare sono più d'uno vengono segnati tutti.
- **Righe dei documenti**: in ordini, fatture e DDT una riga con la quantità, il prezzo o lo sconto da correggere
  viene indicata sul campo giusto, e una riga senza descrizione si segnala prima di salvare. Nei preventivi viene
  indicata la riga a cui manca il titolo o il testo.
- **Guida**: il capitolo sull'interfaccia spiega i campi obbligatori rimasti vuoti.

**Correzioni**

- **Documenti Word**: dopo aver guardato l'anteprima di un file Word, salvarlo dall'editor non riusciva e compariva un
  errore. Ora si salva, in qualunque ordine si usino anteprima ed editor.
- **Corsi, documenti e visite del personale**: una voce nuova aveva già scelto il primo tipo dell'elenco, e un «Salva»
  dato per sbaglio registrava un corso mai fatto con la data del giorno. Ora il tipo va scelto.
- **Preferiti**: sulla scheda di un preferito la stella appariva spenta, e un clic toglieva il preferito.
- **Home**: le righe che non si possono aprire non si evidenziano più come quelle che si aprono.
- **Impianti**: salvando senza il cliente, il campo del cliente non veniva indicato.

## 1.225.3 · 19 novembre 2026

I modelli delle schede tecniche e delle certificazioni, provati a fondo: l'editor dice che cosa manca invece di
scartarlo in silenzio, e le sezioni si riducono per spostarle più comodamente.

**Novità**

- **Sezioni che si riducono**: nell'editor dei modelli delle schede tecniche la freccia accanto al titolo riduce una
  sezione alla sola testata, con il riassunto dei suoi campi. **Riduci tutte** le riduce insieme e poi diventa **Apri
  tutte**: con le sezioni ridotte le frecce le spostano su e giù senza dover scorrere, e dopo ogni spostamento il
  cursore resta sulla freccia premuta, per ripeterlo.
- **Controlli prima di salvare**: se manca qualcosa (il nome del modello, il titolo di una sezione, l'etichetta di un
  campo, le voci di una scelta) l'avviso dice in quale sezione, la scheda passa alla linguetta giusta e il cursore va
  sul campo da sistemare, segnato in rosso. Le righe e le sezioni lasciate del tutto vuote non contano.
- **Valore proposto**: si controlla secondo il tipo del campo mentre lo si scrive (numeri, importi, indirizzi IP e MAC,
  siti, coordinate, codice fiscale, partita IVA), con il motivo sotto il campo. Per «Una scelta» la voce proposta si
  sceglie da un elenco con le voci del campo.
- **Anteprima del modello**: dice che cosa non è mostrato perché ancora da completare.
- **Modelli delle certificazioni**: i campi seguono le stesse regole.

**Correzioni**

- **Campi senza etichetta**: un campo senza etichetta veniva scartato in silenzio, e il modello non si salvava con
  l'avviso «La sezione non ha campi» anche con i campi sotto gli occhi. Un campo con il valore proposto e senza
  etichetta spariva al salvataggio senza un segno.
- **Singola e ripetibile**: passando una sezione dall'una all'altra sparivano i campi ancora senza etichetta e il nome
  della riga.
- **Singola e ripetibile su un modello già usato**: i dati scritti nelle schede degli impianti non si vedevano più e si
  perdevano al primo salvataggio della scheda. Ora seguono il cambio: da singola a ripetibile ciò che era scritto
  diventa la prima riga, da ripetibile a singola l'unica riga diventa i dati della sezione. Se in un impianto le righe
  sono più di una il modello non si salva, e l'avviso dice in quale impianto.
- **Valori proposti sbagliati**: una voce che non c'è tra le scelte o un numero che non è un numero venivano tolti senza
  avviso. Ora il modello non si salva e dice il motivo.
- **Anteprima**: guardarla non fa più comparire l'avviso delle modifiche non salvate, e la riga di esempio non ha più
  pulsanti che non facevano nulla.
- **Tipo del campo**: cambiandolo il cursore resta sull'elenco dei tipi.

## 1.225.2 · 19 novembre 2026

Tre punti rimasti aperti dall'ultima prova: chi vede gli indicatori economici, i contratti a termine senza la data di
fine, i valori negativi negli Indicatori.

> **Dopo l'aggiornamento**: chi vedeva il fatturato, i crediti o i ricavi negli Indicatori senza avere i permessi delle
> vendite o della contabilità non li vede più. Per farglieli vedere ancora basta dargli il permesso nuovo
> **Indicatori riservati** (Sistema → Policy). Per gli amministratori non cambia nulla.

**Novità**

- **Indicatori con dati riservati**: un indicatore lo vede chi può leggere i dati con cui è fatto. Le misure delle
  Vendite chiedono il permesso di vedere le vendite, quelle della Contabilità di vedere la contabilità, i valori in euro
  dei preventivi di vedere i preventivi. Vale nell'Andamento, nella Tabella, nel dettaglio, nella Home, nella scheda del
  personale e negli avvisi delle soglie. La pagina e la stampa dicono quanti indicatori non sono mostrati e perché.
- **Permesso «Indicatori riservati»**: per chi deve vedere quegli indicatori senza aprire le Vendite o la Contabilità.
  Il permesso «Premi» lo comprende.
- **Misure riservate**: una misura inserita a mano (un fatturato o un margine scritti a mano) si può segnare
  **Riservata**: i suoi valori e gli indicatori che la usano li vede solo chi ha «Indicatori riservati», oltre a chi la
  inserisce. Nell'elenco un lucchetto segna le misure e gli indicatori riservati; chi configura li trova comunque tutti,
  senza i valori.
- **Misure che possono essere negative**: la casella **Può essere negativa** nella scheda della misura, per un saldo o
  una variazione. Spenta, come di partenza, un valore sotto zero non si salva.
- **Contratto a termine senza la scadenza**: per un tempo determinato o un tirocinio senza la data di fine la scheda
  del personale chiede conferma al salvataggio (**Scrivo la data** o **Salva senza la scadenza**). La scadenza che
  manca compare come «Mancante» nelle Scadenze, nella Home e nell'elenco del personale, finché non viene scritta.

**Correzioni**

- **Indicatori, dati**: una misura accettava qualsiasi valore sotto zero, anche dove non ha senso (pezzi prodotti,
  ore). Ora la cella diventa rossa mentre si scrive, con il motivo, e l'importazione salta la riga dicendo perché. Le
  misure che avevano già valori negativi restano come sono.
- **Personale**: un contratto a termine si salvava senza la data di fine e senza un segno, e la fine del contratto non
  compariva da nessuna parte.

## 1.225.1 · 18 novembre 2026

Le correzioni di una prova dedicata alle stampe, pagina per pagina, sui dati dimostrativi. La contabilità tornava al
centesimo anche dopo la prova.

**Novità**

- **Totali sul foglio**: la riga dei totali che la pagina mostra sotto un elenco (ore, turni, attività, fatture) va
  anche nella stampa, con il conteggio subito sotto.
- **Stampe della contabilità**: la prima nota con il totale di dare e avere; i registri IVA con il totale, il riepilogo
  per aliquota e, per gli acquisti, la colonna Detraibile; il bilancio di verifica con i totali e il risultato prima del
  periodo; il mastrino con «Totali e saldo finale»; le rate da incassare e da pagare con i totali e, a parte, le note di
  credito da rimborsare.
- **Che cosa c'è sul foglio**: il sottotitolo riporta il filtro, la vista e il testo cercato in ordini ai fornitori,
  giacenze, fatture emesse e ricevute, Presenze, Rubrica, Cestino e Listini fornitori.
- **Rete locale e Rubrica**: nella stampa le porte aperte sono separate e complete, il monitoraggio ha il suo stato, e
  ogni contatto ha tutti i telefoni, le email e le etichette.

**Correzioni**

- **Elenco vuoto**: una ricerca senza risultati non apre più un foglio con zero righe: compare l'avviso «niente da
  stampare».
- **Prima nota**: la stampa ignorava la ricerca e riportava tutto il periodo senza dirlo. Ora stampa le registrazioni
  che si vedono.
- **Tabelle larghe**: una tabella con molte colonne (la scheda tecnica di un impianto) usciva dal foglio a destra. Ora
  si stringe finché ci sta.
- **Conteggio da solo**: il numero delle righe non finisce più da solo su un foglio in più.
- **Reperibilità**: nella settimana del cambio dell'ora il riepilogo contava un'ora in meno dell'elenco dei turni. Le
  ore di un turno sono quelle vere.
- **Ordini ai fornitori**: lo stato nella stampa era in inglese; uno sconto scritto male toglieva la riga dal totale
  senza un segno sul campo, che ora diventa rosso.
- **Consuntivo dell'assistenza**: una riga ancora senza prezzo usciva a «0,00 €»; ora dice «da prezzare», con una nota
  sotto il totale.
- **Indicatori**: caricando un modello di settore compariva un errore accanto alla conferma e l'esito non si leggeva.
- **Bonifici**: nei file per la banca i nomi dei beneficiari sono in maiuscolo.
- **Testi**: «1 scaduta» nell'elenco del personale; un permesso senza l'ora di fine dice quale ora manca; nell'editor
  dei modelli di stampa le caselle del piè di pagina e della ricevuta dicono che cosa fanno.

## 1.225.0 · 18 novembre 2026

I modelli di stampa arrivano dove mancavano: le pagine che non avevano la stampa, un tipo di modello per le lettere e
le opzioni proprie di ogni tipo di documento.

**Novità**

- **Stampa in ogni elenco**: Reperibilità (i turni del mese, l'elenco dei turni, le ore), Presenze (la giornata, il
  periodo, le richieste di ferie e permessi), Listini fornitori, Rubrica, Rete locale, Archivio di rete, Cestino e la
  tabella degli Indicatori. Si trova in «Altro», usa i modelli di stampa e ha il suo codice tra i moduli.
- **Modelli per le lettere**: un tipo nuovo, «Lettere», per l'informativa sulla privacy, le lettere di autorizzazione
  e le comunicazioni al personale, con il destinatario nella finestra della busta. Finché non ne crei uno valgono i
  modelli degli elenchi.
- **Opzioni per tipo di documento**: nell'editor di un modello, un riquadro con le scelte proprie di quel tipo: la nota
  in fondo a rapporti, manutenzioni, schede tecniche e presenze; chi ha stampato e quando, il conteggio in fondo e le
  righe a colori alterni per gli elenchi; la nota in fondo e chi ha stampato per le lettere.
- **Un esempio per ogni stampa**: l'anteprima del modello mostra ogni documento di quel tipo. Per i preventivi con i
  prezzi, senza, a corpo e l'elenco dei materiali; per l'assistenza il rapporto, il laboratorio, il consuntivo e la
  ricevuta; per gli elenchi la tabella, la scheda e il testo.
- **Ricevuta del laboratorio**: segue il modello dell'assistenza, con la copia per il cliente e quella per l'azienda
  ognuna sul suo foglio. Chi preferisce le due copie su un foglio solo lo sceglie nel modello.
- **Tesserini**: prendono il colore del modello degli elenchi.

**Correzioni**

- **Informativa sulla privacy**: il titolo non resta più da solo sul primo foglio.

## 1.224.0 · 18 novembre 2026

Correzioni e idee nate da una prova completa sui dati dimostrativi, con utenti di ogni livello: da chi consulta
soltanto a chi segue un lavoro tra più pagine. La contabilità tornava al centesimo anche dopo la prova; una sola
correzione tocca i conti.

**Novità**

- **Reperibilità e ferie**: il turno di chi in quei giorni è in ferie, in permesso o comunque assente lo dice, nel
  calendario (bordo giallo), nell'elenco e nella scheda del turno: si vede quando, non il motivo. Chi registra, cambia
  o approva l'assenza di una persona di turno riceve l'avviso, che arriva anche all'ufficio.
- **Calendario del telefono**: riporta anche le proprie ferie e i permessi validi, le ferie a giorni interi e i
  permessi con l'ora; malattia e causali particolari compaiono solo come «Assenza». Si sceglie dal Profilo.
- **Ricerca senza accenti** in tutti gli elenchi e nelle scelte dei campi: «societa» trova «Società».
- **Banca**: la proposta che è un incasso o un pagamento già registrato lo dice («già registrato») e il pulsante
  diventa **Collega**: il movimento si lega a quello, senza una registrazione nuova. **Abbina quelli sicuri** dice
  quanti movimenti sicuri sono rimasti fuori e perché.
- **Fatture ricevute, «Cambia le rate»**: la finestra mostra quanto manca o avanza rispetto al «da pagare» e la rata
  nuova propone il resto. **Paga** mostra quanto resta da pagare.
- **Preventivi**: sotto il margine un avviso quando ci sono voci senza costo, che contano a costo zero e lo fanno
  sembrare più alto; nella scelta dal listino il costo è indicato come tale.
- **Documenti**: la scheda di un file nella cartella di un cliente dice di chi è.
- **Ricerca veloce** (Ctrl+K): «Nuova attività di presenza» e «Nuova richiesta di ferie o permesso».

**Correzioni**

- **Rate delle fatture ricevute**: le rate devono fare il «da pagare» al centesimo. Prima si potevano salvare rate più
  basse: la differenza restava nel debito verso il fornitore ma spariva dallo scadenzario. «Pagata in parte» compare
  solo quando c'è un pagamento.
- **Prima nota**: le registrazioni automatiche nascono in ordine di giorno; una nota di credito non prende più il
  numero prima della sua fattura.
- **Preventivi**: Dati e Testi si bloccano subito dopo l'invio, senza ricaricare la pagina, e si riaprono riportando
  il preventivo in bozza. **Duplica** chiede l'oggetto.
- **Clienti**: nelle «Schede» un'email lunga va a capo nella sua colonna invece di finire sopra quella accanto (vale
  per tutti gli elenchi); sistemate le larghezze delle colonne nella stampa.
- **Presenze**: le ore che mancano nella giornata in corso non sono più «da giustificare», si contano dal giorno dopo
  se restano. Le Regole e i Modelli di conteggio aperti in sola lettura lo dicono.
- **Messaggi più chiari**: la durata dei lavori del preventivo, una riga senza descrizione nelle vendite e negli
  acquisti, una data con l'anno fuori intervallo, un file che non è un PDF né una foto dato alla lettura dei documenti.

## 1.223.0 · 15 novembre 2026

Spese e commissioni bancarie, stipendi, interessi e prelievi segnati «non da abbinare» in Banca non entravano in
contabilità: andavano scritti a mano, e se ci si dimenticava il conto della banca in prima nota non tornava più con
l'estratto conto. Ora si registrano dalla scheda del movimento.

**Novità**

- **Banca, «Registra anche in prima nota»**: segnando un movimento «non da abbinare» si sceglie il conto dall'altra
  parte del conto corrente (per esempio Spese e commissioni bancarie, Debiti verso dipendenti, Cassa per un prelievo).
  Sotto si vedono le due righe, in dare e in avere, prima di salvare. Il conto si propone da solo: quello usato l'ultima
  volta per la stessa categoria, altrimenti dal nome dei conti; se la categoria ha già un conto usato, la spunta c'è già.
- La registrazione la scrive la contabilità, come per incassi e pagamenti, con il giorno e l'importo del movimento.
  Riaprendo il movimento, o con **Togli dalla prima nota**, sparisce da sola; cambiando conto si riscrive con lo stesso
  numero. In un esercizio chiuso non cambia più. Dalla prima nota un clic porta al movimento.
- Se in prima nota c'è già una scrittura sul conto della banca con lo stesso importo, a una settimana o meno (per
  esempio scritta a mano), la scheda lo dice: così lo stesso movimento non si registra due volte.
- I movimenti già segnati hanno il riquadro **Prima nota** per registrarli dopo; nell'elenco quelli in prima nota lo
  dicono sotto la categoria. **Segna le spese riconosciute** mette in prima nota anche quelle delle categorie con un
  conto già usato.
- Per sbaglio non si possono usare i conti di clienti e fornitori (i loro movimenti si abbinano alle fatture) né
  l'Erario c/IVA (il versamento si registra dalla liquidazione). Serve il permesso di registrare in contabilità.

## 1.222.1 · 15 novembre 2026

Una prova completa della contabilità con entrate e uscite di ogni tipo (vendite, acquisti, note di credito, incassi,
pagamenti, estratti conto, liquidazioni IVA): tutto torna al centesimo. Due numeri che sembravano in disaccordo ora si
spiegano da soli.

**Correzioni**

- **Fatturazione**: sotto «Da incassare» compaiono le note di credito ancora da rimborsare, che quel numero non toglie
  e il conto Crediti verso clienti della contabilità sì.
- **Registro IVA delle vendite**: una nota dice quanta IVA è di fatture in scissione dei pagamenti (la versa l'ente
  pubblico) e quanta quindi entra nella liquidazione; la chiusura della liquidazione lo ricorda accanto all'IVA sulle
  vendite. Nel riepilogo per aliquota torna lo spazio prima di «scissione» e «inversione contabile».

## 1.222.0 · 15 novembre 2026

Correzioni e chiarimenti nati da due prove complete di tutte le pagine, anche con l'assistente AI: il programma dice
meglio che cosa ha fatto, e alcuni dati non si perdono più in silenzio.

**Novità**

- **Schede compilate da un testo, da un documento o da un messaggio**: contano come non salvate finché non le salvi. Se
  le chiudi per sbaglio, la piattaforma chiede prima: i dati letti (con l'assistente sul server, anche minuti di attesa)
  non si perdono più con un clic.
- **Pratiche da un testo**: la scadenza scritta nella lettera («entro il …») va nelle note e nell'avviso in alto. Se il
  titolare non è in anagrafica, sotto il campo Cliente c'è **Crea … con i dati letti**: la scheda nasce già compilata
  e la pratica la prende.
- **Ricerca generale**: trova anche le comunicazioni della Bacheca indirizzate a te.
- **Ricerca veloce** (Ctrl+K): le azioni «nuovo…» anche per fornitore, produttore, voce del listino, ordine a
  fornitore, certificazione, comunicazione, controllo del monitoraggio, audio, turno di reperibilità, fattura, DDT,
  utente, gruppo e policy; funzionano anche sul telefono.
- **Migliora testo** anche nei testi del preventivo (premessa, pagamento, tempi, condizioni) e nelle note dei progetti.
- **Sistema**: la voce **Modelli tra server (esporta e importa)** porta dritta al riquadro.

**Correzioni**

- **Preventivi**: dopo un *Salva* senza modifiche, cambiando pagina compariva «Modifiche non salvate». Le quantità delle
  righe arrivano al massimo a 1.000.000 e una durata dei lavori negativa viene rifiutata invece che azzerata; nella
  finestra delle voci dal listino una quantità sbagliata si dice subito, con un solo avviso.
- **Numeri dei registri**: rapporti di manutenzione, certificazioni e richieste di assistenza non ridanno più il numero
  di una scheda finita nel cestino (che poi non si poteva ripristinare).
- **Indicatori**: i valori mensili con i decimali restano come scritti (25,5 diventava 26), anche nei campi dei Dati.
- **Carico da un documento**: una riga con un'unità di misura diversa da quella della voce di magazzino (metri nel
  documento, rotoli a magazzino) resta senza spunta e lo dice, invece di caricare 150 rotoli al posto di 150 metri.
- **Ferie e permessi** dal menu della riga del personale si aprivano su un errore.
- **Clienti appena creati**: si trovano subito nei campi «Cliente» delle altre schede, senza ricaricare la pagina.
- **Campi con l'elenco** (persone, clienti): maiuscole, accenti e ordine delle parole non contano («Rossi Luca» trova
  «Luca Rossi»); anche la ricerca del Personale non guarda gli accenti.
- **Utenti**: un codice fiscale che non torna non si salva più (come per clienti e personale) e il nome è obbligatorio.
- **Presenze**: *Salva* senza cambiare niente dice «Nessun dato cambiato» e non scrive una correzione vuota nello storico.
- **Incassi**: *Togli l'incasso* dice che toglie tutto l'incassato della rata, con l'importo.
- **Modelli di stampa**: *Duplica* copia anche la carta intestata; le misure fuori dai limiti, portate al limite, si dicono.
- **Controlli dei valori**, con il limite scritto nel messaggio: obiettivi degli indicatori, budget delle commesse,
  saldo iniziale dei conti, km dei mezzi, costi del listino, partita IVA dei produttori, data delle richieste privacy.
- **Messaggi più chiari**: la Home dice che *Banche e cassa* è il saldo della prima nota, la Banca che il suo saldo viene
  dagli estratti conto; il bilancio di verifica spiega la differenza tra attività e passività (il risultato non ancora
  chiuso); il bilancio CEE avvisa quando una voce dell'attivo è negativa; *Sotto scorta* con un magazzino scelto dice se
  quel magazzino non ha scorte minime; eliminare una scrittura della prima nota o una comunicazione è definitivo, e lo
  si dice prima; un cliente trovato per telefono ma con un altro nome va controllato; *Duplica* del personale dice che
  cosa copia; un responsabile esterno fuori dall'UE senza garanzie viene segnalato.
- **Lettori senza assistente** più precisi: il nome di una persona scritto in una frase, le ore settimanali,
  l'alimentazione e la marca di un mezzo, chi chiama e il ticket di una richiesta, «Urgente» nelle attività, la
  chiusura prevista di un progetto, la compagnia di una polizza, il referente, il codice del produttore; il tipo di
  corso non si sceglie più dal cognome della persona.
- **Altre**: in Documenti compaiono anche le etichette dei filtri Tipo e Categoria; nel Cestino un clic sulla riga chiede
  prima di ripristinare; *Ordina il materiale* con «Solo quello che manca» non mostra le voci già coperte; una scadenza
  lontana dice dove ritrovarla; nell'assistenza la durata degli interventi non si confonde con le ore delle persone;
  un'importazione dice quando nessuna colonna si riconosce; nella stampa dell'elenco dei DDT lo stato è in italiano;
  sul telefono i pulsanti della finestra dei filtri stanno nello schermo; nella Voce da testo il nome del file è pulito.

## 1.221.0 · 15 novembre 2026

L'assistente AI può rispondere anche da una macchina della rete, la piattaforma esamina il server prima di proporre un
modello, e la pagina delle impostazioni dell'assistente mostra solo quello che usi.

**Novità**

- **Server della rete**: oltre al motore sul server e al cloud, l'assistente può usare una macchina dell'azienda con
  **Ollama** o **LM Studio**, per esempio un PC con la scheda video che risponde per tutti. In *Chi risponde a che cosa*
  si sceglie, per la chat, Migliora testo e le analisi, *Sul server*, *Server della rete* o *In cloud*, anche tutti e tre
  insieme. Con Ollama la piattaforma imposta il contesto a ogni richiesta (i testi lunghi non vengono più tagliati senza
  dirlo), chiede la forma delle proposte e spegne il ragionamento nascosto, più lento. Le richieste insieme aspettano in
  coda nella piattaforma, e chi aspetta lo vede. Un Ollama o LM Studio della rete impostato prima come servizio esterno
  passa da solo nel server della rete. La guida spiega come preparare la macchina.
- **Analisi del server**: la pagina dell'assistente mostra com'è fatto il server (processore, memoria, scheda video,
  macchina virtuale) e, per ogni modello, se ci sta con il contesto scelto e perché, e quanto scriverebbe al secondo. Il
  modello consigliato è quello adatto a quel server. Cambiando il contesto si legge subito quanta memoria chiede.
- **È tutto pronto?**: i controlli di ogni posto in uso, in verde, giallo o rosso, con accanto il pulsante per sistemare
  quello che manca (installare il motore, scaricare il modello giusto, misurare).
- **Misura e regola**: per qualche minuto il motore del server prova alcune impostazioni (quanti processori usare,
  quanto testo leggere per volta) e tiene la più veloce, senza cambiare il modello o le risposte. Le velocità misurate
  servono anche alla finestra d'attesa, che sa quanto ci vorrà già dalla prima richiesta.
- **Pagina più leggibile**: in alto chi risponde a che cosa, poi *È tutto pronto?*, poi solo i riquadri dei posti che usi:
  chi non usa il cloud non vede le impostazioni del cloud. Un solo *Salva* per tutta la configurazione dell'assistente.

## 1.220.1 · 14 novembre 2026

Correzioni nate da una prova completa delle novità delle ultime versioni, con documenti veri.

**Correzioni**

- **Filtri salvati**: negli elenchi dove una scelta rapida o un filtro cambiano l'indirizzo della pagina (per esempio
  le Attività, i Preventivi, il Listino) un filtro salvato spariva dalla fascia appena li si cambiava. Ora resta, e
  funziona anche nelle scelte rapide del Registro attività. Provati tutti gli elenchi con la barra dei filtri.
- **Voce del personale da un documento**: il tipo riconosciuto (con l'assistente o senza) cambiava il valore ma non il
  nome a vista, e si poteva salvare un tipo diverso da quello che si vedeva. Senza assistente il tipo si riconosce
  meglio, l'ente formatore è quello scritto sull'attestato e le prescrizioni della visita medica vanno nelle note.
- **Pratiche «Da un testo» senza assistente**: il tipo di pratica si sceglie dall'ente che il documento nomina di più,
  non da una parola qualsiasi; il titolare è il destinatario della lettera, mai l'ente né chi la firma, e la sua email
  è quella scritta vicino al suo nome. Il codice della pratica si trova anche dopo «Convenzione».
- **Scadenze «Da un testo» senza assistente**: il titolo viene dal tipo di documento (polizza con numero e compagnia,
  attestazione SOA, DURC, certificazione ISO…) e non dalla prima riga, che in una polizza è spesso pubblicità. La
  rateazione del premio non si scambia più per la frequenza del rinnovo; una polizza senza altre indicazioni si
  rinnova ogni anno.
- **Posta → Crea dal messaggio**: la scheda dice «Dati letti senza assistente dal messaggio di …» quando i dati non
  vengono dall'assistente.

## 1.220.0 · 14 novembre 2026

Quattro comodità per il lavoro di tutti i giorni negli elenchi e nella ricerca.

**Novità**

- **Filtri salvati**: una combinazione di filtri che usi spesso si salva con un nome. Messi i filtri (e, se serve, il
  testo nella ricerca), premi **Salva…** accanto alle etichette dei filtri attivi, oppure **Salva questi filtri** nella
  finestra dei filtri. Sotto la barra dell'elenco compare la fascia *Filtri salvati*: un clic li rimette. Sono tuoi e
  li ritrovi su ogni computer, anche nel menu sotto *Il mio spazio* e nella Home, da dove aprono la pagina già
  filtrata. La barra dell'elenco resta quella di sempre.
- **Azioni nella ricerca veloce** (Ctrl+K oppure `/`): oltre a cercare si può fare. Scrivendo «nuovo preventivo»,
  «nuova attività», «nuovo cliente», «nuova scadenza» e simili compare l'azione, e Invio apre la pagina con la scheda
  nuova. Con «tema» si cambia tema, con «scorciatoie» si apre il loro elenco.
- **Righe cambiate da un collega**: quando un elenco si aggiorna perché qualcun altro ha creato o cambiato una scheda,
  le righe nuove o cambiate si illuminano per un momento, anche dopo *Ci sono dati nuovi → Aggiorna*. Si vede subito
  che cosa è cambiato.
- **Il pulsante che conferma**: dopo un salvataggio riuscito, o una copia negli appunti, il pulsante premuto diventa
  per un momento verde con la spunta, lì dove hai cliccato. L'avviso in alto a destra resta.

## 1.219.1 · 14 novembre 2026

Tre rifiniture nate da una verifica di sicurezza della versione precedente.

**Correzioni**

- **Tempi del server**: l'indicazione di quanto ha impiegato il server per rispondere, che serve al piede degli
  elenchi, arriva solo a chi è entrato; prima usciva anche sulle risposte senza accesso.
- **Radio con la piattaforma in HTTPS**: le regole sui contenuti non ammettono più audio in chiaro nelle pagine in
  HTTPS. Una radio che trasmette in http viene chiesta sul suo indirizzo sicuro, e l'avviso compare solo se non
  risponde (prima compariva ogni volta). In rete locale, in HTTP, non cambia niente.
- **Fatture elettroniche ricevute**: fatture, ricevute e metadati dello SDI si leggono tutti allo stesso modo, senza
  dichiarazioni DTD e senza risorse esterne. Un file che ne porta una non si importa, e l'elenco dei file saltati dice
  perché.

## 1.219.0 · 14 novembre 2026

Ogni funzione che legge un testo o un documento si usa ora in due modi, a scelta ogni volta: **senza assistente**,
subito, oppure **con l'assistente AI**, se è configurato.

**Novità**

- **Senza assistente**: il programma compila quello che riconosce dalla forma di ciò che è scritto (partita IVA e
  codice fiscale, email e PEC, telefoni, indirizzi, date, la ragione sociale con la forma giuridica, gli elenchi con
  le quantità) e, nei documenti con una tabella, le righe così come sono. Risponde in un attimo e il testo non esce dal
  server. Quello che non è scritto in modo riconoscibile resta vuoto, da completare. Poi fa le stesse ricerche di
  prima: il cliente in anagrafica, l'impianto, gli ordini aperti, le voci del listino.
- **«Da un testo»** in tutte le pagine (clienti e fornitori, personale, mezzi e attrezzature, assistenza, attività,
  progetti, pratiche, scadenze, listino, preventivi): due pulsanti, **Senza assistente** e **Proponi con l'assistente**.
  Il pulsante della pagina c'è anche quando l'assistente non è configurato.
- **Carico di magazzino e arrivo merce da un documento**: se il DDT o la fattura ha la tabella delle righe, la scelta
  pronta è **Usa la tabella**; tipo, numero, data e fornitore (dalla partita IVA) li ricava il programma. Nella proposta
  si correggono le colonne e si può tornare a leggere il documento in un altro modo. **Leggi con l'assistente** resta.
- **Risposta a una richiesta d'offerta dall'offerta del fornitore**: le righe dell'offerta si abbinano a quelle della
  richiesta per codice, anche scritto in testa alla descrizione, poi per descrizione simile, e la nota lo dice.
- **Corsi, documenti e visite del personale dalla scansione**: tipo, numero, date, ore e giudizio di idoneità subito;
  con l'assistente anche ente o medico e prescrizioni.
- **Posta → Crea dal messaggio**: senza assistente la scheda si compila con quello che si riconosce nel messaggio (il
  cliente dalla partita IVA, dall'email o dal telefono, l'urgenza, le voci di un elenco).
- **Da dove vengono i dati**: la scheda che si apre lo dice sempre, «letti dal testo, senza assistente» oppure
  «proposti dall'assistente».

## 1.218.0 · 14 novembre 2026

Riviste tutte le funzioni che leggono un file, con l'assistente e senza. Chi carica un documento ora vede sempre che
cosa sta succedendo e quanto manca; e dove il documento ha già una tabella, le righe arrivano subito, senza aspettare
l'assistente.

**Novità**

- **Tabelle senza assistente**: quando un documento ha la tabella delle voci, la scelta pronta è **Usa la tabella**: le
  righe arrivano in un attimo, con le colonne riconosciute e i codici separati dalla descrizione. «Leggi con
  l'assistente» resta la seconda scelta, pagina per pagina. Vale in tutte le importazioni da PDF e in *Preventivi → Da
  un'offerta del fornitore*.
- **Scansioni e foto in tabella**: un PDF scansionato o la foto di un documento non vengono più rifiutati perché «senza
  testo». Il riconoscimento del testo dà le parole con la loro posizione, e righe e colonne si ricavano come da un PDF
  normale. Parte da solo quando almeno metà delle pagine non ha testo.
- **L'attesa a vista**: ogni proposta dell'assistente e ogni riconoscimento del testo aprono la stessa finestra. Dice
  che cosa sta succedendo (in coda dietro un'altra richiesta, avvio del modello, lettura del testo, righe già scritte),
  da quanto si aspetta e quanto dura di solito, e ha **Ferma**. Con l'assistente sul server una proposta può durare
  minuti: adesso si vede, invece di un pulsante che gira.
- **Riquadro dei file uguale ovunque**: «Scegli il file o trascinalo qui», con i formati accettati scritti sotto, in
  tutte le finestre che chiedono un file. Il file si può lasciare in qualunque punto della finestra; se è del tipo
  sbagliato viene detto subito; lasciato fuori da un riquadro non si apre più nel browser al posto della piattaforma.
- **Fogli Excel fatti come un documento**: la riga con i nomi delle colonne viene trovata anche sotto un'intestazione
  (titolo, cliente, data), i nomi scritti su due righe si uniscono, i dati scritti sopra la tabella diventano colonne e
  le righe vuote o a zero si saltano.
- **Offerta del fornitore nel preventivo**: accetta PDF, scansioni, foto, Excel e CSV. Se il codice è scritto
  all'inizio della descrizione una casella lo separa; una riga senza quantità entra con 1 e un avviso; le righe dei
  totali restano fuori.
- **«Da un testo»** (clienti, mezzi, attività, pratiche, scadenze, preventivi): il testo si può prendere anche da un
  file Excel, Word o di testo. Un testo più lungo di quanto il modello riesce a leggere non è più un errore:
  l'assistente ne legge la prima parte e una nota lo dice.
- **Importazioni, colonne riconosciute meglio**: più nomi di colonna capiti da soli nei listini e nelle anagrafiche
  (codice articolo, prezzo unitario, listino al pubblico, quantità minima…), prima i nomi esatti e poi quelli simili;
  letti anche i CSV separati dalla barra verticale. Un cliente o un fornitore scritto come «Nome - Codice» o
  «Nome (Codice)» viene riconosciuto.
- **Impostazioni → Assistente AI**: la prova ora dice la velocità del motore e i tempi da aspettarsi per una scheda e
  per un documento.
- **Posta → Crea dal messaggio** (richiesta di assistenza, attività, preventivo, scadenza): mentre l'assistente legge il
  messaggio si può scegliere «Compila senza l'assistente» e proseguire subito con oggetto, testo e cliente.

**Correzioni**

- **Mezzo da un libretto**: targa, telaio e alimentazione si leggono direttamente dal testo, dove hanno una forma
  fissa; l'assistente compila il resto. Prima poteva sbagliarli.
- **Cliente da un testo**: un numero di iscrizione non finisce più tra i telefoni e la PEC non viene ripetuta tra le
  email.
- **Proposte lunghe con l'assistente sul server**: hanno più tempo prima di essere fermate, e una richiesta in coda
  dice che sta aspettando il suo turno.

## 1.217.5 · 13 novembre 2026

Ritocchi dell'interfaccia nati dall'uso di tutti i giorni: l'Archivio di rete e l'editor dei modelli di stampa.

**Novità**

- **Archivio di rete**: il percorso della cartella non sta più nella barra dell'elenco, che torna uguale a quella degli
  altri elenchi, ma nella fascia sopra: la cartella dell'archivio in grassetto e una freccia tra una cartella e
  l'altra, fino a quella aperta. Davanti ci sono le frecce per spostarsi: **Indietro** e **Avanti** tra le cartelle già
  aperte (anche dopo essere entrati da un risultato della ricerca nelle sottocartelle) e **Su di un livello**. A destra,
  nella stessa fascia, lo stato dell'indice.
- **Modelli di stampa**: l'anteprima dei fogli resta a vista accanto alle impostazioni mentre si scorre il pannello;
  prima spariva dopo la prima schermata.

**Correzioni**

- **Modelli di stampa, intestazione**: caselle e campi in ordine (logo, dati dell'azienda, poi posizione e altezza del
  logo sulla stessa riga). Senza intestazione le sue scelte si nascondono; l'altezza del logo si vede solo con il logo.
- **Modelli di stampa, busta con la finestra**: con «Nessuna busta con la finestra» le misure e le caselle della busta
  non restano più a vista; su carta intestata non compare più la sezione dell'intestazione, che lì non serve.
- **Voce da testo**: il titolo proposto per un audio non ha più spazi doppi al posto di una pausa.

## 1.217.4 · 13 novembre 2026

Chiuse le questioni rimaste aperte dopo la quarta prova e fatta una quinta ondata di sedici utenti simulati sulle funzioni
ancora mai usate. Nessun errore del server; corretto quello che è uscito.

**Novità**

- **Ferie e permessi**: chi gestisce le presenze può approvare anche una propria richiesta (nelle aziende piccole è
  spesso l'unico che può), ma resta scritto: accanto allo stato compare «decisa da chi l'ha chiesta», e così nello
  storico della richiesta, nella stampa e nel registro. Vale anche per le richieste già decise in questo modo.
  Nell'elenco, sotto lo stato, ora si legge anche chi ha deciso.
- **Scadenze**: con «Fatta» i promemoria di quella scadenza che qualcuno aveva ancora da leggere nella campanella si
  segnano letti da soli, per tutti.
- **Elenchi senza risultati**: quando nella casella di ricerca c'è del testo, sotto «Nessun risultato» compare
  «Togli la ricerca», che riporta all'elenco intero.
- **Menu «Altro»**: una voce che apre un secondo menu lo dice con i puntini («Stampa…»).

**Correzioni**

- **Aziende del gruppo**: nella scheda di una nuova azienda del gruppo mancava il campo «Ragione sociale», e l'azienda
  non si poteva creare.
- **Date con l'anno scritto male** (1926, 2126): ora vengono rifiutate, con gli anni accettati nel messaggio, anche
  negli ordini ai fornitori e nelle richieste d'offerta (un ordine del 1926 prendeva il numero dell'anno 1926), nella
  scadenza di una password, nelle ferie e nei permessi, nel registro della privacy e nell'inizio del trasporto di un DDT.
- **Valori che sparivano senza una parola**: le ore negative di un corso, i colli e il peso di un DDT fuori misura, il
  moltiplicatore zero di un indicatore ora vengono segnalati, invece di essere tolti o cambiati in silenzio.
- **Messaggi più chiari**: fido, valore stimato di un'opportunità, tariffa e costo orario, ore di chi ha lavorato in un
  intervento, spese di un intervento, scrittura contabile con le righe a zero, risposta attesa di una richiesta
  d'offerta dicono il campo e il limite. I messaggi sulle date non hanno più errori di concordanza.
- **Mezzi**: i km negativi vengono fermati subito, prima della domanda «Meno km di prima?», che poi finiva in un errore.
- **Voce da testo**: il nome proposto per il file non ha più il doppio punto prima dell'estensione.
- **Cestino**: la pagina ricorda che anche la Rubrica ha il suo cestino nella propria pagina.
- **Aggiornamento del programma**: il riquadro dice quando la versione installata è più recente dell'ultima pubblicata.

## 1.217.3 · 13 novembre 2026

Una quarta prova con sedici utenti simulati, questa volta sulle funzioni che nelle prove precedenti nessuno aveva usato e
con le «prove cattive»: valori assurdi, doppi clic, cose eliminate mentre sono in uso, file sbagliati nelle importazioni,
due persone sulla stessa scheda. Nessun errore del server; corretto quello che è uscito.

**Novità**

- **Arrivo merce**: se arriva più merce di quella che l'ordine aspetta ancora, prima di registrare il programma chiede
  conferma con l'elenco delle voci in più.
- **File vuoti**: ovunque si scelga o si trascini un file di 0 byte compare un avviso con il suo nome. Di solito vuol
  dire che la copia non è riuscita.
- **Assistenza**: chiudendo o annullando una richiesta, l'attività con cui l'intervento era pianificato si chiude da
  sola, e nei suoi commenti resta scritto perché.

**Correzioni**

- **Personale**: un tipo di corso, documento o visita creato dopo aver aperto la scheda di una persona non compariva nel
  menu; riaprendo una voce di quel tipo, al salvataggio ne veniva scritto un altro.
- **DDT**: una quantità negativa creava ed emetteva il documento con il totale sotto zero. In un DDT le quantità sono
  positive; nelle fatture le righe negative restano ammesse.
- **Documenti**: la ricerca dell'elenco non ignorava gli accenti e le maiuscole accentate.
- **Importazioni**: un'immagine o un PDF, anche con il nome cambiato in `.csv`, diventavano righe di simboli da abbinare
  alle colonne. Ora il programma li riconosce e lo dice, in tutte le importazioni e nell'estratto conto della Banca.
- **Valori incoerenti**: ora vengono rifiutati, con un messaggio che dice il limite, la dismissione di un cespite prima
  dell'entrata in funzione, la consegna di un ordine prima della sua data, una riga del consuntivo dell'assistenza con
  quantità zero, i punti della patente fuori da 0-15, un compleanno con l'anno impossibile, una soglia negativa nel
  Monitoraggio, il periodo di un rateo che finisce prima di cominciare.
- **Pratiche**: una pratica chiusa o respinta mostrava ancora in rosso i giorni di ritardo dei passi rimasti.
- **Utenti**: per un nome utente già usato l'avviso offriva «Crea comunque», che poi non riusciva.
- **Messaggi**: più chiari quelli della quantità troppo grande negli ordini, del ricarico fuori dai limiti,
  dell'eliminazione di un intervento e dell'annullamento di un ordine.

## 1.217.2 · 12 novembre 2026

Una terza prova con sedici utenti simulati, un amministratore compreso, che hanno eseguito sezione per sezione le
procedure della guida.

**Novità**

- **Archivio di rete, «Anche nelle sottocartelle»**: una spunta accanto alla ricerca. Il nome si cerca nella cartella
  aperta e in tutto ciò che contiene, a qualsiasi profondità, e ogni risultato dice in quale sottocartella si trova.
- **Archivio di rete, DWG e vecchi file di Office**: si aprono nel visualizzatore come nei Documenti, il DWG nel
  visualizzatore dei disegni e DOC, XLS, PPT e simili in PDF. Il file di rete non viene toccato.
- **Mezzi**: chi vede i mezzi senza gestirli non legge più chi guidava, l'addebito e le note di una multa, né il numero
  intero della carta carburante.
- **Commesse**: «Stima a finire» e «Ore fatte e stimate» dicono che cosa misurano; con le attività tutte finite e lo
  stato ancora aperto la pagina lo fa notare.
- **Personale**: salvando la data di cessazione, un avviso dice subito che cosa la persona ha ancora in consegna e se il
  suo utente è ancora abilitato.
- **Documenti**: un file vuoto chiede conferma prima di essere caricato.
- **Contabilità**: una scrittura libera su un conto dell'IVA avvisa che non entra nei registri IVA.

**Correzioni**

- **Contabilità, Andamento**: il totale di «Dove vanno i costi» era al netto delle rettifiche (rimanenze finali,
  risconti) e non tornava con le voci mostrate. Ora torna, con una riga per le rettifiche e il netto dell'anno.
- **Assistenza**: chiudendo una richiesta, l'attività pianificata restava da fare al tecnico.
- **Listino**: reimportando il file appena esportato, le voci con il prezzo calcolato dal ricarico diventavano a prezzo
  fisso e risultavano aggiornate senza alcun cambiamento.
- **Ordini fornitori**: nella linguetta Fornitori l'acquistato perdeva un centesimo rispetto all'ordinato.
- **Clienti**: l'avviso delle schede simili scattava per le sedi chiamate «Sede», «Magazzino» o «Ufficio»; le iniziali
  non prendono più parentesi e altri segni.
- **Indicatori**: il valore si arrotonda ai decimali della misura, uguale in tutte le pagine.
- **Rubrica**: l'importazione di un CSV qualunque va subito alla scelta delle colonne.
- **Telefono**: la linguetta «Primi passi» resta intera, con il nome, sugli schermi da toccare.
- **Ricerca**: lo stato di un DDT è lo stesso della sua pagina (Da fatturare, Fatturato).
- **Piccole cose**: il numero sulle linguette della Fatturazione dice che cosa conta; il numero del registro delle
  stampe c'è anche prima di aprirne la linguetta; gli interruttori senza testo hanno un nome per il lettore di schermo.

## 1.217.1 · 12 novembre 2026

Due prove con sedici utenti simulati, ognuno con il suo ruolo e un browser vero, e con il carico di 150 utenti insieme.
Nessun errore del server in nessuna delle due; dopo le correzioni il 95% delle risposte arriva entro 44 millisecondi.

**Correzioni**

- **Fatturazione**: il riquadro «Scaduto» sommava tutto il residuo delle fatture con una rata scaduta, comprese le rate
  non ancora scadute. Ora somma le sole rate scadute, come Incassi e pagamenti e la Home.
- **Scadenze**: una nota di credito ancora da rimborsare compariva come un incasso da ricevere.
- **Preventivi**: nella finestra «Rifiutato dal cliente» la conferma finiva in «Altro» e a vista restava solo «Annulla».
- **Senza rete**: un problema della copia sul dispositivo veniva trattato come mancanza di rete, e la pagina restava su
  «Senza rete» finché non si cancellavano i dati del sito.
- **Utenti**: creando più utenti di seguito i salvataggi dei colleghi restavano fermi per qualche secondo.
- **Home**: «Commesse in corso» contava anche le pianificate.
- **IBAN**: nelle fatture e nelle impostazioni delle vendite si controllava solo la forma; ora una cifra sbagliata non
  passa.
- **Liquidazioni IVA chiuse**: dicevano «0 vendite · 0 acquisti» accanto agli importi.
- **Bilancio CEE**: quando un conto movimentato non ha la voce del bilancio, la pagina dice quali conti sono rimasti
  fuori e per quale importo.
- **Cartelle riservate**: scegliendo chi vede una cartella senza accendere l'interruttore, le scelte si perdevano e la
  cartella restava visibile a tutti. Ora scegliere chi la vede la riserva.
- **Telefono**: una finestra con molte scelte usciva dallo schermo.
- **Ordini a fornitore**: «Riapri» compariva anche su un ordine arrivato del tutto.
- **Esportazioni**: i numeri di telefono che iniziano con «+» uscivano con un apostrofo davanti.
- **Messaggi**: corretti alcuni testi di Personale, Ordini e Commesse.
- **Più veloce con tante persone collegate**: le pagine aperte chiedono le novità al server molto meno spesso.

## 1.217.0 · 12 novembre 2026

**Novità**

- **Righe alternate negli elenchi**: una riga sì e una no ha il fondo appena più scuro, così l'occhio segue la riga fino
  in fondo anche con tante colonne. Vale per tutti gli elenchi a righe e per l'elenco dei Documenti; non per le
  **Schede**, non sul telefono (dove ogni riga è già una scheda) e non nelle tabelle in cui si scrive, come le righe di
  una fattura o di un ordine.
- **«Righe alternate» nel menu della riga**: è l'ultima voce del menu che si apre con il tasto destro o con ⋯, con la
  spunta quando sono accese. Toglierle o rimetterle vale per tutti gli elenchi, nel browser in uso, e un avviso lo
  ricorda. La stessa scelta è in *Profilo → Aspetto*, alla voce **Righe degli elenchi**.
- **Tasto destro sugli elenchi senza un menu loro**: sulle tabelle di sola lettura e sulle intestazioni delle colonne
  mostra la voce **Righe alternate**.

Nei dati dimostrativi c'è ora un listino riservato d'esempio, «Clienti fedeli», usato da due clienti.

## 1.216.0 · 11 novembre 2026

Il programma provato partendo da zero, su due installazioni nuove e senza dati: ogni pagina guardata vuota, i dati creati
compilando i moduli uno per uno, ogni elenco esportato da una installazione e importato nell'altra. Corretto quello che è
uscito.

**Novità**

- **Pagine vuote tutte uguali**: una pagina o una linguetta senza dati lo dice sempre allo stesso modo, in un riquadro,
  con un titolo della stessa forma («Il laboratorio è vuoto», «Nessun indicatore») e una riga di spiegazione. Quando
  sono la ricerca o i filtri a non trovare niente, il titolo è sempre «Nessun risultato».
- **Cestini**: in tutte le pagine la stessa striscia grigia sopra l'elenco ricorda che gli elementi si eliminano da soli
  dopo 30 giorni.
- **IBAN**: nel conto corrente dell'azienda, nel mandato SDD e nella fattura l'IBAN viene controllato e messo in forma
  mentre lo scrivi, come nelle schede dei clienti.
- **Provincia**: si compila da sola anche scrivendo città e CAP a mano, quando la città ne ha una sola.
- **Mezzi, «Esporta»**: il foglio ha anche la data di acquisto, l'alimentazione, il gestore e la scadenza della carta
  carburante.

**Correzioni**

- **Avvisi delle operazioni**: comparivano sopra «Altro» e sopra il pulsante principale della pagina; in un preventivo,
  dopo aver aggiunto due voci, «Salva» non si poteva premere finché non sparivano. Ora compaiono appena sotto.
- **Valutazione del cliente**: un cliente appena creato, con il primo preventivo, risultava «Attenzione» perché non
  aveva ancora lavori. Nel primo anno il lavoro si giudica solo quando c'è un fatturato o ci sono delle ore.
- **Fornitori**: nel modulo del fornitore il campo si chiamava «Codice cliente».
- **Maiuscole**: il nome della banca e il luogo di nascita del personale prendono le maiuscole come nelle altre schede.
- **Nuovo impianto**: alla prima apertura il cursore finiva nella Sede invece che nel Cliente.
- **Fatturazione, DDT**: senza documenti, il riquadro vuoto era tagliato e aveva una barra di scorrimento accanto.
- **«Scegli più righe»**: con l'elenco vuoto resta al suo posto ma spenta.
- **Contatori delle linguette**: mostrano lo zero anche in Multe, Pratiche, Magazzini, Nomine e Codici dei moduli, dove
  restavano vuoti.
- **Importazioni**: un preventivo ancora senza righe, esportato e reimportato, risultava «con errori» invece di «già
  presente»; il riepilogo diceva «1 attività nuovo importato».

## 1.215.0 · 11 novembre 2026

Ogni pagina provata sui dati dimostrativi: i moduli riempiti con testi difficili (accenti, virgolette, emoji, parole
lunghissime), le stampe misurate foglio per foglio e la contabilità ricalcolata da capo con un controllo indipendente.

**Novità**

- **Note di credito che chiudono le rate**: una nota di credito emessa si compensa da sola con le rate ancora aperte
  della fattura stornata, dalla prima che scade. Prima quelle rate restavano da incassare nello scadenzario, nei
  solleciti e nell'esposizione del cliente. Quello che avanza, se la fattura era già incassata, resta **Da
  rimborsare**: si rimborsa oppure si compensa con un'altra fattura dello stesso cliente. Gli stati sono «Stornata»,
  «Da rimborsare» e «Chiusa»; riportare in bozza la nota riapre le rate. Le note già emesse si sistemano al primo
  avvio.
- **Incassi e pagamenti**: le note di credito compaiono con il meno, con il totale «Da rimborsare»; il conto clienti
  della contabilità coincide con lo scadenzario.

**Correzioni**

- **Importi**: un importo con il terzo decimale non viene più arrotondato di nascosto: va corretto prima di salvare
  (incassi, rimborsi, compensazioni, scritture libere e di fine anno, pagamenti ai fornitori). «12 50» in un campo
  importo non diventa più 1250. Poche rate su pochi centesimi non danno più una rata a zero.
- **Campi obbligatori**: in tutti i moduli un campo obbligatorio lasciato vuoto si segnala allo stesso modo, con
  l'avviso, il bordo rosso e il cursore sul campo.
- **Stampa**: quando nel menu c'è una sola stampa per la linguetta, parte subito; se non c'è niente da stampare, lo
  dice invece di non fare niente.
- **Stampe con parole lunghissime**: un nome, un indirizzo email o un sito senza spazi allargava la tabella oltre il
  foglio e le ultime colonne restavano fuori dalla carta (Clienti, Fornitori, Mezzi, Multe, Scadenze, Impianti,
  Rapporti di manutenzione, Registro dei trattamenti). Ora la parola va a capo.
- **Scissione dei pagamenti**: una fattura mai incassata non risulta più «Incassata in parte».

## 1.214.1 · 10 novembre 2026

**Novità**

- **Personale in Anagrafiche**: nel menu la pagina Personale passa dall'area Azienda all'area Anagrafiche, dopo
  Produttori, insieme a Clienti e Fornitori. Cambia solo il posto nel menu: la pagina, i permessi, i collegamenti e i
  preferiti restano gli stessi.

## 1.214.0 · 10 novembre 2026

**Novità**

- **Listini riservati ai clienti**: prezzi riservati ai clienti che fanno lavorare di più. Un listino riservato non
  copia le voci del listino aziendale: ne tiene le regole e ricava ogni prezzo dal listino aziendale di quel momento,
  così lo segue quando costi e prezzi cambiano.
- **Regole**: uno sconto (anche in cascata, «10+5») sul prezzo di listino oppure un ricarico diverso sul costo, per
  tutto il listino e per categoria; prezzi netti concordati sulle singole voci, che restano fermi; validità dal/al e
  l'interruttore «In uso». Con lo sconto si sceglie come entra nei documenti: il prezzo di listino con lo sconto nella
  sua colonna, oppure il prezzo già scontato.
- **Dove vale**: nei preventivi, nelle vendite e nell'assistenza le voci arrivano già con il prezzo del cliente, con
  scritto da dove viene. In un preventivo, **Altro › Prezzi del listino del cliente** riporta le righe già scritte ai
  suoi prezzi. I documenti già fatti non cambiano.
- **Dove si trovano**: **Listini riservati** in «Altro» della pagina del listino, con le linguette Regole, Prezzi
  concordati e Clienti, un esempio con i numeri e **Duplica**. Nella scheda del cliente c'è il riquadro **Listino
  riservato**; dalla pagina del listino si vedono, si stampano e si esportano i prezzi da dare al cliente. Ogni cliente
  ha un solo listino riservato.
- **Chi li vede**: chi vede il listino; li gestisce chi gestisce il listino. Ricarichi, costi e «sotto costo» solo a
  chi vede i costi. Un listino riservato eliminato va nel cestino e si ripristina con regole e clienti.
- **Assistenza**: la ricerca del materiale da mettere nel consuntivo è più rapida.

## 1.213.0 · 10 novembre 2026

**Novità**

- **Assistenza, «Esporta»**: in ogni linguetta (Da fare, Laboratorio, Chiuse, Da fatturare) **Esporta** scarica le
  richieste in Excel o in CSV: quelle mostrate con i filtri oppure tutte, con le colonne a scelta. Ogni linguetta propone
  le sue; in «Da fatturare» sono quelle per l'amministrazione, al posto del vecchio «Scarica in CSV».
- **Ricerca: scadenze dell'azienda e listini dei fornitori**: la ricerca generale trova le scadenze dell'azienda
  (assicurazioni, DURC, certificazioni, rinnovi…), in una linguetta **Scadenze** con lo stato di ognuna, e i listini dei
  fornitori per nome, fornitore e produttore. Il risultato apre la scheda della scadenza o il listino, dove si cercano
  gli articoli.
- **Consuntivo dell'assistenza**: la colonna **Costo** mostra il costo della riga (quantità per costo di un'unità, con
  l'unitario scritto sotto), da confrontare con l'importo accanto. La somma della colonna è il costo del consuntivo.

**Correzioni**

- **Rubrica**: importando un file, i contatti che vedi perché li condivide un collega non risultano più «nuovi»: sono
  «già in rubrica», con scritto da chi sono condivisi, e non nascono doppioni. «Aggiungi i dati nuovi» vale per i tuoi
  contatti, «Creali comunque» ne fa una copia tua.
- **Importa fornitori**: la finestra parla di fornitori («Fornitori condivisi», «Importa 2 fornitori») e non più di
  clienti.
- **Ricerca**: una parola trovata in una scadenza, in un listino o in una manutenzione programmata non fa più comparire
  un «Forse cercavi» fuori luogo.

## 1.212.3 · 10 novembre 2026

Una giornata d'ufficio provata per intero sui dati dimostrativi (dalla richiesta di assistenza alla prima nota,
dall'ordine al fornitore alle giacenze), con ogni elenco esportato e reimportato e ogni scheda cercata nella ricerca
generale. Corretto quello che è uscito.

**Correzioni**

- **Rubrica**: l'importazione da un foglio con la colonna delle etichette restava ferma su «Lettura del file…».
- **CSV esportati e reimportati**: i telefoni che iniziano con «+39» tornavano con un apostrofo davanti, e il contatto
  non veniva riconosciuto come già presente.
- **Password**: reimportare lo stesso file raddoppiava le voci. Ora quelle già presenti, uguali, si saltano, e
  l'anteprima dice quante sono.
- **Giacenze**: il foglio esportato si reimporta per un inventario senza scegliere le colonne a mano.
- **Clienti e fornitori**: l'Excel esportato con tutte le colonne si reimporta così com'è, come il CSV.
- **Ricerca**: le manutenzioni programmate si trovano anche quando non hanno ancora un rapporto.
- **Assistenza**: nel consuntivo della scheda i pulsanti non finiscono più sopra il titolo, e matita e cestino restano
  in vista.

Provati in Firefox anche la stampa, il caricamento dei file e i trascinamenti: nessun difetto. Nei dati dimostrativi
gli indirizzi di rete degli esempi sono tutti nella rete 192.168.1.x.

## 1.212.2 · 9 novembre 2026

**Correzioni**

- **Finestra dei filtri**: nella finestra che si apre dall'imbuto, premendo su una tendina la finestra si chiudeva subito
  e non lasciava scegliere niente (succedeva dalla 1.209.0, in tutti i browser). Ora le tendine, i campi a colori e le
  caselle si usano di nuovo, e un clic sullo sfondo chiude la finestra come prima.

## 1.212.1 · 9 novembre 2026

**Novità**

- **Provato in Firefox**: tutte le pagine del menu, anche sul telefono, le schede, l'anteprima di stampa e la stampa
  dei documenti funzionano in Firefox come in Chrome ed Edge. Mancano solo due comodità: la lettura dei codici a barre
  con la fotocamera (resta il lettore USB o Bluetooth) ed «Elimina dal PC dopo il caricamento». La guida lo dice.

**Correzioni**

- **Preventivi**: nell'elenco, il collegamento alla commessa e al progetto di un preventivo ora si apre in tutti i
  browser.

## 1.212.0 · 9 novembre 2026

La modulistica controllata come la chiede il sistema di gestione (ISO 9001, SOA): di ogni modulo si sa quale revisione
vale, chi l'ha approvata e da quando, e di ogni documento uscito con quale revisione è uscito.

**Novità**

- **Approvazione dei moduli**: sono controllati i documenti che hanno il codice del modulo. Salvare codice e revisione
  vale come approvazione, senza passaggi in più, e la colonna **In vigore** dice «dal … · approvato da …». Approva
  l'amministratore o chi ha il nuovo permesso riservato **Approvare i moduli**, da dare al responsabile della qualità:
  vede i codici dei moduli e il registro, mentre la grafica dei modelli resta all'amministratore.
- **Registro delle stampe**: una nuova linguetta in *Sistema → Modelli di stampa* annota ogni documento controllato che
  esce: quando, quale documento, il modulo con codice e revisione di quel momento, il modello di stampa usato, come
  (stampa, email, PEC, Telegram, link), a chi e chi l'ha fatto. Vale per le stampe dall'anteprima, i preventivi, la
  ricevuta del laboratorio, i documenti partiti in PDF per email o con la PEC e i report del mese del bot. Si apre sugli
  ultimi due anni, si cerca, si stampa e non si cancella mai da solo.
- **Ristampe**: un documento ristampato dopo un cambio di revisione esce con la revisione in vigore, e il registro dice
  con quale era uscito la prima volta. Si può stampare anche con un modello diverso da quello di serie (per esempio su
  carta intestata): il registro annota quale.

## 1.211.0 · 9 novembre 2026

**Novità**

- **Lettere del recupero crediti in PDF**: promemoria, solleciti e diffida, per email o con la PEC, anche quando si
  mandano insieme, partono con la lettera in PDF, fatta con il modello di stampa delle vendite come le fatture: carta
  intestata, indirizzo del cliente nella finestra della busta, fatture con scadenze e importi, interessi, IBAN e il
  codice del modulo nel piè. Nella finestra della lettera, **Stampa** (in **⋯ Altro**) apre l'anteprima di stampa, per
  vederla prima o per spedirla con la raccomandata.

## 1.210.0 · 9 novembre 2026

**Correzioni**

- **Modelli di stampa che non arrivano**: se al momento della stampa i modelli non arrivavano dal server (server lento,
  rete che cade), il documento usciva senza dirlo con l'impaginazione del programma, senza carta intestata e senza codice
  e revisione del modulo. Ora si apre una finestra che lo dice, con il motivo: **Riprova** li chiede di nuovo, **Annulla**
  non stampa niente. Vale per documenti, elenchi, schede, preventivi (anche il link per il cliente) e ricevuta del
  laboratorio. Negli invii per email, se i modelli mancano, un avviso giallo dice che il documento parte nel testo
  invece che in PDF.

## 1.209.0 · 8 novembre 2026

Le tendine si usano come il campo dei clienti: si scrive quello che si cerca, invece di aprire e scorrere.

**Novità**

- **Tendine in cui si scrive**: aperta una tendina (elenchi, tipi, modelli, categorie, conti, reparti…), si scrive
  direttamente nel campo e sotto restano solo le voci che contengono quello che si è scritto, in qualsiasi punto, senza
  badare a maiuscole e accenti. Con più parole restano le voci che le hanno tutte, in qualsiasi ordine: «computer
  fondo» trova «Fondo ammortamento computer». Le frecce si spostano tra le voci rimaste, Invio sceglie la prima, Esc
  chiude lasciando la scelta di prima, Tab passa al campo dopo. Basta anche scrivere sulla tendina chiusa: si apre con
  la ricerca già avviata. Il menu non copre mai il campo e, mentre si accorcia, resta attaccato.
- **La gestione resta com'è**: spunta, pallini colorati, «Nuova voce…» e «Gestisci l'elenco…» (F2) restano in fondo
  anche mentre si cerca. Se la voce non c'è, «Nuovo «testo scritto»…» la crea partendo da quel nome.
- **Menu più rapidi**: tutti i menu della piattaforma si aprono in circa metà del tempo di prima.

## 1.208.1 · 8 novembre 2026

**Correzioni**

- **Righe dei documenti**: nelle righe libere di vendite, acquisti e magazzino la descrizione occupa di nuovo tutta la
  colonna «Voce» (restava larga un terzo), e sotto ogni voce non compare più «pz», doppione dell'unità che sta già nel
  campo della quantità.

## 1.208.0 · 8 novembre 2026

Una prova pratica della contabilità e dei documenti, usati come farebbe chi non li conosce: date e importi scritti nei
modi più strani, operazioni ripetute, passaggi saltati. Qui le correzioni di quello che non andava.

**Correzioni**

- **Anno scritto con due cifre**: scrivendo «08/11/26» il browser registrava l'anno 26 dopo Cristo e la fattura usciva
  con una numerazione a parte, fuori dalla contabilità. Ora, uscendo dal campo, un anno di due cifre si completa da solo
  come in Excel (26 diventa 2026), e vendite, acquisti, contabilità e magazzino rifiutano le date prima del 2000 e dopo
  il 2100.
- **Esercizi fantasma**: una scrittura con una data sbagliata, per esempio nel 2099 o prima dell'inizio della
  contabilità, apriva un esercizio vuoto che poi impediva di chiudere l'anno vero. Ora la data viene rifiutata con il
  motivo, e gli esercizi rimasti vuoti fuori dagli anni della contabilità si tolgono da soli. Per i cespiti le date
  partono dal 1950.
- **Note di credito**: la stessa fattura si poteva stornare per intero due volte, e una nota poteva avere la quantità al
  contrario. Ora una nota di credito storna al massimo quello che resta della fattura, e il controllo si ripete quando
  la nota viene emessa.
- **Incassi e pagamenti**: si potevano registrare con una data di anni prima della fattura o prima dell'inizio della
  contabilità, così la fattura risultava pagata ma la contabilità non lo sapeva; un incasso negativo veniva accettato.
  Ora la data deve stare nel periodo giusto, anche negli abbinamenti della banca, e l'incasso si scrive positivo: per
  togliere gli incassi di una rata basta scrivere 0.
- **Fatture a totale zero**: non hanno più una rata da 0 € nello scadenzario.
- **Importi enormi**: un importo con più di 12 cifre prima della virgola dava «Errore interno del server». Ora il
  programma dice quale campo è troppo grande e fino a quanto si può scrivere (999.999.999.999).
- **Fatture elettroniche dei fornitori**: un importo scritto «1.234,56» invece che come prevede il tracciato diventava
  0 €; date dell'anno 26 o nel futuro e aliquote oltre il 100% passavano; un file vuoto spariva senza avviso. Ora queste
  fatture restano fuori dall'importazione, ciascuna con il suo motivo.
- **Scrittura libera in contabilità**: una riga con l'importo ma senza conto spariva alla registrazione, mentre il piede
  diceva «quadra». Ora il programma si ferma e indica la riga; con il totale a zero il piede non dice più «quadra».
- **Dati dimostrativi**: nelle righe dei canoni di manutenzione i mesi sono in italiano.

## 1.207.2 · 8 novembre 2026

Le versioni dalla 1.206.1 alla 1.207.2 escono insieme, in un solo setup.

**Correzioni**

- **Schede in sola lettura**: in un documento emesso una data vuota, per esempio la data dell'ordine del cliente,
  mostrava «gg/mm/aaaa» come se fosse scritta. Ora resta vuota come gli altri campi.

## 1.207.1 · 7 novembre 2026

**Correzioni**

- **PDF dei documenti senza accessi falliti a Windows**: per preparare i PDF il programma usa Edge o Chrome senza
  finestra. A ogni stampa il browser controlla se la password di Windows è cambiata e, quando gli sembra di sì, prova ad
  accedere con la password vuota: per Windows è un accesso fallito e, se l'account si blocca dopo pochi errori, poteva
  chiudere fuori chi lavora su quel computer. Succedeva solo con il computer molto carico e con il programma avviato da
  un utente, non come servizio. Ora il programma prepara il profilo del browser prima di ogni stampa e il browser non
  riprova più.

## 1.207.0 · 7 novembre 2026

**Novità**

- **Importi a prova di errore**: un importo scritto male non si salva più. Il programma si ferma, porta il cursore sul
  campo e dice che cosa non va, anche se il campo sta in una linguetta che non si vede e anche salvando con Ctrl+S o dal
  menu *Altro*. Chiudere, annullare ed eliminare restano sempre possibili.
- **«1.000» non passa più in silenzio**: in un importo non si capisce se sono mille o uno, quindi il programma chiede di
  scriverlo per intero (1.000,00 oppure 1,00). Nei prezzi vale quando la terza cifra è zero, come in «1.200»; un prezzo
  a quattro decimali come «1.125» resta 1,125.
- **Tutti i campi in euro controllati**: dare e avere, prezzi e costi delle righe di fatture, ordini, preventivi,
  offerte e assistenza, incassi, pagamenti, rate, saldo iniziale dei conti, importi da abbinare in banca, acconto IVA e
  premi.
- **Euro e unità dentro il campo**: il simbolo € o %, e le unità come pz o ore, stanno dentro il campo come le icone
  degli altri campi. Uscendo dal campo il numero si scrive in forma, «1.250,50»; rientrando i punti delle migliaia
  spariscono e si correggono solo le cifre.
- **Righe dei documenti leggibili**: nelle fatture e negli ordini prezzo e quantità si leggono sempre per intero; si
  accorcia la descrizione della voce, con i puntini, e la tabella non scorre di lato.

**Correzioni**

- **Preventivi**: un «1.000» scritto in un prezzo diventava 1 senza nessun avviso.

## 1.206.1 · 7 novembre 2026

**Correzioni**

- **Ordine del cliente**: nelle fatture e negli altri documenti di vendita il numero e la data dell'ordine del cliente
  hanno ciascuno il suo campo, con la sua etichetta; prima la data stava attaccata al numero e non si capiva a che cosa
  servisse.
- **Freccia per tornare a Sistema**: ora è allineata al titolo della pagina.

## 1.206.0 · 7 novembre 2026

**Novità**

- **Colori e sfondi a scelta**: oltre al tema chiaro, scuro o automatico si sceglie il colore d'accento (Blu, Indaco,
  Viola, Verde acqua o Grafite) e lo sfondo (Fresco, Neutro o Caldo, color carta, riposante dopo tante ore allo schermo).
  Si cambiano con un clic da *Profilo → Aspetto* o dal menu in alto, con il tema chiaro e con quello scuro, e valgono per
  il browser che stai usando. Rosso, verde e ambra restano quelli di errori, cose fatte e avvisi, e i colori scelti per
  categorie, cartelle e progetti non cambiano.
- **Sistema nel menu dell'utente**: si apre dal menu in alto a destra, non più dal fondo del menu laterale. Gli
  amministratori trovano la voce *Sistema*, con il pallino e il numero quando c'è una versione da installare; gli altri
  utenti vedono soltanto le pagine di gestione che possono aprire.
- **Freccia per tornare a Sistema**: nelle pagine di gestione (Utenti, Backup, Impostazioni…) la freccia davanti al titolo
  riporta a Sistema, senza riaprire il menu dell'utente.
- **Menu dell'aspetto più ordinato**: in alto ci sono Tema, Colore, Sfondo e Densità; i caratteri hanno un menu loro.

## 1.205.1 · 6 novembre 2026

Le versioni dalla 1.203.0 alla 1.205.1 escono insieme, in un solo setup.

**Novità**

- **Codice rivisto prima della pubblicazione**: le parti ripetute in più punti sono diventate una sola, condivisa (i
  programmi esterni che convertono i file, i nomi dei file, gli allegati in PDF delle email, «Mostra altre», la scelta
  dell'anno degli elenchi, i conteggi della Home).

**Correzioni**

- **PDF dei documenti**: se il primo browser del server si blocca, il programma prova il secondo, invece di fermarsi.
  Quando un PDF riesce, *Sistema → Modelli di stampa* dice che i PDF si fanno, anche se la prova all'avvio non era
  andata (per esempio con Chrome installato dopo).
- **Posta e documenti con testi costruiti apposta**: un messaggio o un documento pieno di tag o di stili lasciati aperti
  poteva tenere occupato il controllo per minuti. Ora la pulizia richiede pochi millesimi di secondo, qualunque sia il
  testo.
- **Banca, ultimi due anni**: i movimenti già abbinati degli anni prima non compaiono più tra quelli da abbinare.
- **Fatturazione, ultimi due anni**: le fatture rifiutate dalla Pubblica Amministrazione degli anni prima restano in vista
  tra quelle da sistemare.
- **Preventivi, ultimi due anni**: un preventivo degli anni prima accettato o chiuso di recente resta tra gli Accettati
  o i Chiusi.
- **Scelta dell'anno**: passando dalle fatture ai DDT l'anno scelto resta, anche se in quella linguetta non ci sono
  documenti di quell'anno.
- **Incassi e pagamenti**: se le rate già chiuse non arrivano, la tabella torna a quelle di prima invece di restare in
  caricamento.

## 1.205.0 · 6 novembre 2026

**Novità**

- **Gli elenchi lunghi si aprono sugli ultimi due anni**: fatture emesse e ricevute, DDT, preventivi, assistenze chiuse e
  movimenti di banca mostrano l'anno in corso e quello prima, più quello che degli anni prima è ancora da sbrigare
  (bozze, fatture da incassare o da mandare allo SDI, DDT da fatturare, fatture da controllare o da pagare, preventivi
  aperti, assistenze aperte o da fatturare, movimenti da abbinare). I numeri sulle linguette restano giusti. Con
  «Tutti gli anni», o scegliendo un anno più vecchio, l'elenco si carica intero. La scelta dell'anno resta sempre in
  vista nella barra dell'elenco.
- **Incassi e pagamenti** legge le rate già incassate o pagate solo con «Anche le incassate» o «Anche le pagate».
- **Home più leggera**: clienti, impianti, certificazioni e scadenze si contano sul server, senza scaricare gli elenchi
  interi.

## 1.204.0 · 6 novembre 2026

**Novità**

- **Pronta per tanti anni di lavoro**: misurata su un'azienda di prova con dieci anni di dati (9.000 preventivi, 19.200
  documenti di vendita, 9.000 richieste di assistenza, 254.000 attività delle presenze). «Da fatturare» passa da 35
  secondi a meno di uno; Indicatori, Contabilità, Preventivi e Home si aprono in una frazione del tempo di prima.
- **Elenchi più leggeri**: il browser riceve gli elenchi grandi in una forma compatta, da metà a un sesto del peso di
  prima, senza che cambi niente nelle pagine.
- **Da fatturare** mostra le prime voci di ogni parte, con «Mostra altre».

## 1.203.3 · 6 novembre 2026

**Novità**

- **Prestazioni misurate su un archivio vero**: le pagine si aprono in pochi decimi di secondo. Report del mese, ore per
  cantiere e ore per cliente sono fino a quattro volte più veloci; le Presenze non scaricano più tutte le attività del
  periodo per un solo numero.

**Correzioni**

- **Pagine ferme che lavoravano**: alcune pagine, anche senza fare niente, ricalcolavano di continuo la loro
  impaginazione e tenevano occupato il processore. Ora restano ferme.
- **Comunicazioni programmate**: tengono di nuovo i secondi dell'ora scelta; una comunicazione programmata tra pochi
  secondi non parte più subito.

## 1.203.2 · 5 novembre 2026

**Correzioni**

- **PDF quando il programma gira come servizio di Windows**: se lì non si riesce a preparare il PDF, la pagina dei
  modelli di stampa e le finestre d'invio dicono di installare Google Chrome e riavviare il servizio. La guida spiega la
  differenza tra programma e servizio.

## 1.203.1 · 5 novembre 2026

**Correzioni**

- **PDF dei documenti anche come servizio di Windows**: come servizio Microsoft Edge può non preparare il PDF; il
  programma prova allora Google Chrome e si ricorda quello che funziona.

## 1.203.0 · 5 novembre 2026

**Novità**

- **I documenti partono in PDF per email**: DDT, fatture, note di credito e solleciti delle vendite, ordini, richieste
  d'offerta e solleciti degli acquisti, link del preventivo e informativa privacy si mandano con il documento allegato in
  PDF, uguale alla stampa: stesso modello, carta intestata, caratteri, colori e codice del modulo. Il messaggio fa da
  lettera di accompagnamento.
- **Sistema → Modelli di stampa** dice con quale browser del server si fanno i PDF, o perché non si possono fare.

## 1.202.3 · 5 novembre 2026

Le versioni dalla 1.200.0 alla 1.202.3 escono insieme, in un solo setup.

**Novità**

- **Codice rivisto prima della pubblicazione**: altre funzioni ripetute in più pagine sono diventate una sola, condivisa
  (giorno e ora scritti nei moduli, allegati della Posta salvati nelle schede, la persona già scelta che resta tra le
  scelte anche quando non è più nell'elenco).
- **Dati dimostrativi aggiornati**: due multe dei furgoni, una pagata e addebitata al conducente e una appena notificata
  con le sue scadenze.

**Correzioni**

- **Importi delle multe**: chi modifica i mezzi senza vedere i costi, salvando una multa, ne cancellava gli importi.
  Ora restano quelli scritti da chi vede i costi.
- **Multa di nuovo da pagare**: se il ricorso non va e la multa torna «Da pagare», la scadenza del pagamento si riapre
  nello scadenzario.
- **Chi guidava**: un nome scritto ma non scelto dall'elenco del personale ora ferma il salvataggio e dice che cosa fare.
- **Scheda nata da un messaggio**: da quale messaggio è nata lo vede solo chi vede la scheda.

## 1.202.2 · 5 novembre 2026

**Novità**

- **La persona si cerca per nome in tutte le schede**: le ultime tendine con l'elenco delle persone diventano il campo
  con la lente, come il Cliente. Si scrive il nome, la mansione o il reparto e si sceglie dai suggerimenti. Vale per il
  tecnico della richiesta di assistenza e per chi ha lavorato nell'intervento, il revisore di un'attività, il reperibile
  di un turno e chi lo sostituisce (con il telefono sotto il nome), «Per» nei modelli di conteggio delle Presenze, il
  proprietario di un contatto privato, il commerciale del progetto e del preventivo, il responsabile della commessa,
  chi segue una pratica, chi inserisce una misura, i responsabili di reparto e «Di chi» negli Indicatori (con l'azienda
  e i reparti in cima ai suggerimenti).
- **Nome scritto ma non scelto**: la scheda non si salva e dice che cosa fare. Dove il campo vuoto vuol dire «nessuno»
  o «tutta l'azienda», basta svuotarlo.

**Correzioni**

- **Persona cambiata e non salvata**: chiudendo la scheda il programma ora chiede se salvare, come per gli altri campi.
- **Responsabile della commessa**: è sempre richiesto, e la scheda lo chiede prima di salvare invece di sceglierlo da
  sola.

## 1.202.1 · 5 novembre 2026

**Novità**

- **Un editor solo**: la stessa barra dei testi nella Posta, negli appunti, nelle attività, nei progetti e negli impianti
  (annulla e ripeti, stile e dimensione, colori, elenchi e rientri, allineamento, citazione, collegamento).
  L'assistente ✨ c'è anche nei messaggi della Posta.
- **Persona da cercare** anche nella consegna di un mezzo o di un'attrezzatura e nella nuova attività delle Presenze.

**Correzioni**

- **Pagine che non si aprivano dopo un aggiornamento**: alcune pagine davano errore finché non si ricaricava il
  programma. Ora prendono i file della versione giusta e, se una pagina non si carica lo stesso, il programma si ricarica
  da solo una volta.

## 1.202.0 · 5 novembre 2026

**Novità**

- **Elenco di tutte le multe**: nella pagina dei Mezzi la linguetta «Multe» mostra le multe di tutti i mezzi. I numeri
  in testa filtrano quelle da pagare, in ricorso, con i dati di chi guidava da comunicare e da addebitare; ci sono i
  filtri per stato, addebito, chi guidava e anno, e un riepilogo scritto dice quanto c'è da pagare, il primo termine, a
  chi addebitare e quanto. Si stampa con l'anteprima e si esporta in Excel o CSV. «Nuova multa» chiede prima il mezzo.

**Correzioni**

- **«Altro» nelle finestre sul telefono**: resta sulla stessa riga di Annulla e del pulsante blu quando c'è posto; va su
  una seconda riga solo se non ci sta.

## 1.201.0 · 4 novembre 2026

**Novità**

- **Multe dei mezzi**: nella scheda del mezzo la linguetta «Multe» raccoglie il verbale (numero, ente, giorno e ora,
  luogo, infrazione, importo, punti, notifica), chi guidava (una persona del personale o un nome; «Chi aveva il mezzo?»
  lo cerca nelle presenze), il pagamento (da pagare, pagata, in ricorso, annullata), l'addebito al conducente e i file
  della multa.
- **Scadenze delle multe**: dalla notifica nascono da sole la scadenza per pagare e, se ci sono punti, quella per
  comunicare i dati di chi guidava. Si chiudono quando la multa è pagata, annullata o i dati sono comunicati, e «Fatta»
  nello scadenzario aggiorna la multa.

## 1.200.0 · 4 novembre 2026

**Novità**

- **Crea dal messaggio**: in «Altro» di un messaggio della Posta si crea una richiesta di assistenza, un'attività, un
  preventivo o una scadenza dell'azienda, già compilati dall'assistente oppure dal messaggio (oggetto, testo senza la
  citazione, cliente dal mittente). Gli allegati scelti vanno nei file della scheda o in Documenti; la scheda dice da
  quale messaggio arriva e il messaggio ricorda che cosa è stato creato.
- **Immagini nei messaggi**: nei messaggi e nelle firme si inseriscono immagini, anche incollate o trascinate, ridotte
  da sole, con misura, posizione e descrizione. Arrivano dentro il messaggio, non come allegati. In più: dimensione del
  testo, allineamento, rientri e citazione, e i collegamenti si scrivono in una finestra che completa da sola sito,
  email e telefono.

## 1.199.0 · 4 novembre 2026

Le versioni dalla 1.173.1 alla 1.199.0 escono insieme, in un solo setup.

**Novità**

- **Codice rivisto da cima a fondo**: le funzioni ripetute in più pagine sono diventate una sola, condivisa: date e ore,
  importi e somme, testo per cercare senza accenti, scaricamento dei file, esportazioni in CSV, finestre di conferma,
  caricamento dei componenti esterni, letture dal database e controlli dei testi. Lo stesso dato si comporta allo stesso
  modo in tutte le pagine, e il programma ha meno codice da caricare.
- **Esempi neutri**: guida, segnaposto, aiuti, esempi delle importazioni e testi di prova dell'assistente usano solo
  nomi, aziende, indirizzi e luoghi d'esempio; tolte le marche e i prodotti dove non servono a riconoscere qualcosa.
- **Dati dimostrativi aggiornati**: la demo ha le presenze di ottobre con cantieri, mezzi, pause e una reperibilità,
  ferie, un permesso e una malattia, una richiesta da decidere, attrezzature su un mezzo e in magazzino, un furgone a
  noleggio con la sua carta carburante, due comunicazioni in bacheca e i codici di alcuni moduli.

**Correzioni**

- **Date subito dopo mezzanotte**: alcune esportazioni prendevano la data del giorno prima nel nome del file, e
  l'importazione di un documento con la data di oggi poteva dirlo «nel futuro»; ora conta sempre l'ora del PC.
- **Numeri scritti con il punto**: nella calcolatrice della ricerca, nelle formule, nel disegno e nella misura nota,
  il punto o la virgola scritti per ultimi sono i decimali, come negli importi («1.125» = 1,125; «1.125,65» = 1125,65).
  La scala della misura nota con «0.90» o «1.5» ora è giusta.
- **CSV delle ore delle Attività**: protetto dalle formule come le altre esportazioni.
- **File di testo in UTF-16**: la lettura delle cartelle dei clienti e degli impianti ora li legge.
- **Scelta di un file annullata**: ritagliare un'immagine o leggere un testo da un file non resta più in attesa se si
  chiude la finestra senza scegliere.
- **Download senza rete**: se il server non risponde, lo scaricamento di un file lo dice come le altre richieste.

## 1.198.0 · 4 novembre 2026

**Novità**

- **Home personalizzabile**: ognuno sceglie che cosa vedere nella propria Home e in che ordine, partendo dalla Home
  di serie preparata dall'amministratore. In *Altro → Personalizza la Home* si spuntano o si tolgono i blocchi, si
  spengono intere parti (I miei numeri, Preferiti, L'azienda, Grafici, Riquadri) e si mettono in ordine
  trascinandoli dalla maniglia. Da tastiera si usa Alt con le frecce, sul telefono i pulsanti a freccia. Salvando,
  un riepilogo dice com'è disposta la Home.
- **Home di serie per tutti**: l'amministratore può rendere la propria Home la Home di serie dell'azienda, oppure
  togliere quella dell'azienda. Chi ha già una Home propria la tiene, e «Ripristina quella di serie» la riporta a
  quella dell'azienda.
- **Più leggera**: i blocchi nascosti non caricano più i loro dati, e restano visibili solo quelli a cui si ha
  accesso.

## 1.197.1 · 4 novembre 2026

**Novità**

- **Pulsante blu uguale in ogni pagina vuota**: quando una pagina o una linguetta è vuota, al centro compare lo
  stesso pulsante blu della barra in alto, con al massimo un'azione grigia accanto. Con i dati il riquadro sparisce
  e il blu resta in alto.

**Correzioni**

- **Blu sempre in alto**: nelle pagine vuote il pulsante blu della barra in alto non scompariva più.
- **Previsione e Andamento**: senza dati, Progetti → Previsione e Fatturazione → Andamento mostrano un invito con il
  pulsante blu, al posto dei riquadri a zero.

## 1.197.0 · 4 novembre 2026

**Novità**

- **Comunicazioni al personale**: nuova sezione in *Azienda → Comunicazioni* per avvisi, comunicati, circolari,
  riunioni, assemblee e convocazioni. Ogni comunicazione va a tutto il personale, a un reparto, a un gruppo di
  utenti o a persone scelte, e prima di pubblicarla si vede chi la riceverà e con quali canali. Si può salvarla come
  bozza, pubblicarla subito o in una data, metterla in evidenza, archiviarla in automatico e allegare file.
  Pubblicare richiede un permesso dedicato.
- **Bacheca**: in *Il mio spazio → Bacheca* ognuno trova le comunicazioni, con il numero nel menu, il riquadro nella
  Home e l'avviso della campanella. Aprirla vale come lettura; si può dare presa visione oppure rispondere «Ci sarò»
  o «Non ci sarò», e le risposte compaiono nel riepilogo.
- **Email e Telegram**: l'email arriva con gli allegati e con un link personale per leggere e rispondere senza
  accedere al programma. Su Telegram arrivano i file e i pulsanti HO LETTO, CI SARÒ e NON CI SARÒ, che si tolgono
  quando si risponde, all'archiviazione o all'inizio della riunione. Valgono gli interruttori degli invii e l'elenco
  di chi usa il bot.
- **Chi ha letto**: il dettaglio mostra chi ha letto e risposto, permette di sollecitare chi manca e di segnare a mano
  una risposta, e conserva lo storico. Per le riunioni arriva un promemoria il giorno prima. Si stampano
  la comunicazione e le prese visione.

## 1.196.0 · 3 novembre 2026

**Novità**

- **Aggiornamento da Excel**: mezzi e attrezzature già in archivio si aggiornano da un foglio, con proprietà, tipo,
  immatricolazione, km e scadenze, tutti insieme invece che scheda per scheda. Il foglio trova ogni scheda dal
  numero, dalla targa o dal telaio; le celle compilate sostituiscono i dati attuali, e quelle vuote li lasciano come
  sono. Ogni riga è indipendente: una riga sbagliata viene segnalata e non blocca le altre, e prima di applicare si
  vede un'anteprima dei cambiamenti.
- **Km e scadenze**: i km si indicano come dati iniziali o come lettura di oggi. Le scadenze si scrivono per nome e
  spostano quella aperta oppure ne aprono una nuova; quando cambiano tipo, immatricolazione, acquisto o km, le
  scadenze del tipo che mancano si aggiungono da sole.
- **Importazioni che aggiornano**: tutte le importazioni da foglio possono aggiornare le schede già presenti.
  L'anteprima dice quali righe verranno aggiornate e che cosa cambia, e il pulsante blu indica quante nuove e quante
  aggiornate.
- **Esportazione**: l'elenco dei mezzi e delle attrezzature esporta anche acquisto, immatricolazione, alimentazione,
  gestore della carta e scadenze aperte, e il file si può reimportare così com'è.

## 1.195.1 · 3 novembre 2026

**Novità**

- **Scadenze a chilometri senza lettura**: una scadenza a chilometri di un mezzo che non ha ancora una lettura dei
  km compare ora anche nello scadenzario, con «Km da registrare» e il promemoria «mancano i km attuali del mezzo».
  Dal menu della riga si apre subito la lettura dei km, senza lasciare la pagina. Finché non si sa quanto manca,
  nessun avviso parte.
- **Home**: compare la voce «Km da registrare» quando serve, e il rosso resta solo per le scadenze scadute o
  mancanti.

## 1.195.0 · 3 novembre 2026

**Novità**

- **PIN della carta carburante**: sulla scheda del mezzo si può salvare il PIN della tessera carburante, così si
  risale subito al PIN della carta assegnata. Lo vede e lo cambia solo chi ha il permesso «PIN delle carte
  carburante»; senza permesso non compare nemmeno. Va da 4 a 12 cifre, è conservato in modo cifrato, e ogni lettura
  resta nello storico del mezzo, senza il PIN. Non compare mai negli elenchi, nelle ricerche, nelle stampe o nelle
  esportazioni. Cambiando numero di carta, il PIN resta segnato come «della carta di prima».
- **Responsabili di mezzi e attrezzature**: nella pagina Mezzi e attrezzature, da *Altro → Responsabili*, si
  indicano una o più persone che ricevono per email e/o su Telegram tutte le scadenze dell'elenco, con dove o con
  chi sta il bene, oltre a chi ce l'ha in consegna. La finestra dice che cosa manca a ciascuno (indirizzo, bot,
  accesso). La campanella va ai responsabili che hanno l'accesso al programma, al posto di chi gestisce i beni.
- **Nella scheda**: i responsabili compaiono negli avvisi delle scadenze e nelle stampe, e i primi passi spiegano
  come sceglierli.

## 1.194.0 · 3 novembre 2026

**Novità**

- **Noleggio, leasing e comodato**: mezzi e attrezzature si indicano come di proprietà o a noleggio, in leasing o in
  comodato d'uso, con chi li dà, il periodo e il canone (il canone si vede solo a chi vede i costi). A fine periodo
  compare una scadenza che segue i dati della scheda: se la data cambia, la scadenza si sposta; se si toglie,
  sparisce. Il preavviso è di 30 giorni, e di 7 giorni quando mancano meno di tre mesi.
- **Restituzione o rinnovo**: alla scadenza il bene si segna come restituito, e finisce tra i dismessi come
  «Restituito», con la consegna chiusa e le attrezzature a bordo liberate; oppure si rinnova fino a una nuova data,
  e il rinnovo porta alla nuova scadenza anche la carta carburante collegata. Dismettere un mezzo libera le
  attrezzature a bordo.
- **Avvisi a chi ha il bene**: chi ha in consegna un mezzo o un'attrezzatura riceve il preavviso e l'avviso di
  scadenza passata per email e/o su Telegram, nel rispetto degli interruttori degli invii e di chi usa il bot. La
  campanella resta, senza un secondo messaggio.

## 1.193.1 · 3 novembre 2026

**Correzioni**

- **Piè delle stampe**: al posto del nome del modello di stampa e del nome del programma, che non dicevano nulla,
  c'è il codice del modulo, che identifica il documento. A sinistra stanno il codice e la revisione, poi il testo
  del modello se c'è, chi ha stampato e il numero di pagina. Vale anche per la ricevuta del laboratorio e per il
  report del mese in PDF.

## 1.193.0 · 3 novembre 2026

**Novità**

- **Codici dei moduli**: ogni stampa riporta in fondo il codice e la revisione del suo modulo, come le
  certificazioni. Il codice appartiene al documento e non al modello di stampa: lo stesso documento ha sempre lo
  stesso codice.
- **Gestione dei codici**: in *Sistema → Modelli di stampa* c'è la linguetta «Codici dei moduli», con il campo cerca
  per cambiare codice e revisione di ciascun documento. È riservata agli amministratori, e ogni cambiamento resta
  nel registro delle attività.

## 1.192.1 · 3 novembre 2026

**Novità**

- **Anteprima prima della stampa**: anche gli elenchi e le schede aprono l'anteprima, come i documenti. Lì si cambia
  al volo il modello (quando ce ne sono più d'uno per elenchi e schede), la carta e i colori, e si vede quanti fogli
  usciranno; «Stampa» apre poi la stampa del browser.
- **Stampe dirette**: restano senza anteprima le etichette, i cartellini, i tesserini, le ricevute, i messaggi della
  Posta e i file, che si stampano così come sono.

## 1.192.0 · 3 novembre 2026

**Novità**

- **Stampe degli elenchi e delle schede**: passano dai Modelli di stampa, con il tipo nuovo «Elenchi e schede».
  Hanno intestazione con il logo e i dati dell'azienda, carta, colori, margini, carattere e piè come i documenti, e
  le firme dove servono. I preventivi si stampano solo con un modello di stampa.

**Correzioni**

- **Etichette**: il pulsante delle schede dice «Stampa la scheda» ovunque, e l'informativa privacy ha un pulsante
  «Stampa» che stampa davvero.
- **Ore per cliente**: i minuti sono scritti senza secondi, come nel report della persona e negli orari stampati,
  così non nasce più una differenza di un minuto.
- **Sul telefono**: la griglia delle Impostazioni non supera lo spazio disponibile, i percorsi della guida e le
  pillole «Da controllare» del Periodo vanno a capo, le tendine restano nello schermo, e nelle schede degli elenchi
  la colonna dei numeri parte sotto il pulsante «⋯».

## 1.191.0 · 3 novembre 2026

**Novità**

- **Ore per cliente**: nel report delle presenze la voce «Per cliente» dà una riga per cliente, con cantieri,
  persone, giorni, lavoro, viaggio, reperibilità e totale. Il pannello di ogni cliente mostra i cantieri, chi ci ha
  lavorato e il giorno per giorno; la ricerca funziona anche dentro cantieri e persone.
- **Orari arrotondati al quarto d'ora**: per ogni persona e giorno, le ore registrate su ogni cantiere si
  arrotondano secondo la regola scelta nelle impostazioni delle presenze (0, 5, 10, 15, 30 o 60 minuti).
- **Stampe ed esportazione**: la stampa per il committente riporta ore, nomi e firme, mai i costi; la stampa di
  tutti i clienti e l'esportazione hanno una riga per persona e giorno.
- **Stima dei costi**: è facoltativa e visibile solo a chi vede i costi del personale o il consuntivo delle
  commesse. Le ore si valutano con il costo orario della scheda, della mansione o con la media.
- **Dai clienti e dalle commesse**: la voce «Ore presso il cliente» è nel menu dei Clienti e delle Commesse.

## 1.190.1 · 3 novembre 2026

**Novità**

- **Indicatori delle presenze più veloci**: il conto di ogni mese si fa una volta sola, e si riusa finché non
  cambiano attività, richieste, chiusure, persone o modelli. I mesi prima dei primi dati restano vuoti, e gli
  indicatori si aprono subito anche con molti dati.

**Correzioni**

- **PDF del report del mese**: le ore tolte dalle finestre e dagli arrotondamenti compaiono una sola volta.
- **Giornate da controllare**: l'attività unica e più lunga della giornata è segnalata in una frase sola.

## 1.190.0 · 2 novembre 2026

**Novità**

- **Presenze e ferie negli indicatori**: gli indicatori leggono ora il report delle presenze, mese per mese e con le
  chiusure. Ci sono nuove misure automatiche: ore lavorate, straordinario, viaggio, notturno, reperibilità, ore
  lavorabili, giorni e giornate da controllare per persona; ferie, permessi, malattia, assenze e ore da giustificare
  per reparto e per azienda. Prima le ore di assenza andavano inserite a mano. C'è anche il modello «Presenze e
  ferie».
- **Primi passi**: nuovi per Presenze, Indicatori, Attività, Posta, Fornitori, Utenti e Backup.

**Correzioni**

- **Pagine controllate una per una**: corretti i primi passi del Listino e degli Ordini; in Progetti il passo sulla
  commessa si segna da solo; il commerciale si sceglie con il campo persona standard; la pagina delle cartelle
  indicizzate si chiama «Cartelle dell'archivio».

## 1.189.0 · 2 novembre 2026

**Correzioni**

- **Bot, pulsanti**: a procedura conclusa i pulsanti si tolgono. Dopo «REPORT INVIATO», il riepilogo del mese
  conservava ancora i suoi pulsanti. Ora vale una regola per tutto il bot: si fa una procedura alla volta, e quella
  finita, annullata o scaduta non lascia pulsanti. Un comando dal menu o «ANNULLA» chiude quelli rimasti, e le
  domande scadute si chiudono dicendo il perché.

## 1.188.1 · 2 novembre 2026

**Correzioni**

- **Report del mese in PDF**: nelle giornate senza attività la riga ambra «Da controllare» ripeteva le ore da
  giustificare già scritte nella riga del giorno, e il PDF si allungava. Ora il motivo compare una volta sola.

## 1.188.0 · 2 novembre 2026

**Novità**

- **Riepilogo del mese leggibile**: nel bot il riepilogo è diviso in righe e gruppi (ore, assenze, fuori sede), con
  le giornate fino a ieri da controllare e il perché: attività rimaste aperte, ore da giustificare, giornata molto
  lunga, pausa mancante, una sola attività, buchi, attività di pochi minuti. Così si vede subito se ci sono errori
  di timbratura e si può avvisare l'ufficio in tempo. Ci sono i pulsanti «RICEVI IL REPORT» e «SEGNALA UN ERRORE».
- **Ricevi il report**: si sceglie uno dei tre report (riepilogo, giorno per giorno, con i cantieri) e il modo di
  averlo: PDF in chat, email all'indirizzo dell'utente (o a quello della scheda, se manca) oppure un link da
  scaricare, valido 7 giorni. Il PDF usa il modello di stampa Presenze di serie, con intestazione, piè e firme, e le
  giornate da controllare all'inizio. Non resta salvato sul server: il file si crea al momento, e il link lo rifà a
  ogni apertura.
- **Segnala un errore**: il testo della persona arriva a chi gestisce le presenze, con il link al suo report del
  mese, e il bot risponde con il resoconto. Chi gestisce le presenze ne è avvisato con una notifica, regolabile
  nelle preferenze.

## 1.187.2 · 1° novembre 2026

**Novità**

- **Riepilogo del mese nel bot**: nel menu del bot c'è la voce RIEPILOGO DEL MESE, subito dopo il riepilogo di oggi.
  Riporta gli stessi conti della pagina Report: giorni lavorati, ordinario, straordinario, festivo, viaggio,
  notturno, reperibilità, assenze, ore da giustificare, pasti e pernotti. Il mese in corso arriva fino a oggi, con
  la chiusura dell'ufficio se c'è.
- **Mese prima e dopo**: le frecce ‹ › cambiano mese sullo stesso messaggio, fino a un anno indietro. Ognuno vede
  solo il proprio.

## 1.187.1 · 1° novembre 2026

**Novità**

- **Interruttori degli invii**: in cima alle impostazioni ci sono due interruttori, uno per le email e uno per
  Telegram. Con l'email spenta non parte nessuna email dal server (notifiche, inviti, recupero della password,
  monitoraggio, esiti delle richieste, messaggi a clienti e fornitori), nemmeno dalla casella dei servizi nella
  Posta; le caselle personali continuano a funzionare. Con Telegram spento il bot tace; Telegram si accende solo se
  il bot è collegato, e un nuovo collegamento lo riaccende.
- **Notifiche in attesa**: quelle nate mentre un canale era spento non partono nemmeno dopo la riaccensione, e
  restano nella campanella.

**Correzioni**

- **Telegram spento**: l'avviso di accesso, il benvenuto delle presenze e alcuni messaggi partivano lo stesso anche
  con Telegram spento. Ora no, e il controllo del bot dice che è spento.

## 1.187.0 · 1° novembre 2026

**Novità**

- **Causali delle assenze**: oltre a ferie, permesso e malattia si possono creare altre causali, in *Altro →
  Causali*, ognuna con il suo modo di contare: ferie, permesso o assenza. Per ciascuna si decide se la persona può
  chiederla dal bot oppure se la registra solo l'ufficio, anche nei giorni passati. Nei report contano nella colonna
  del loro modo di contare, e nel «Chi c'è» compaiono come assenza, come la malattia.
- **Una sola «Nuova richiesta»**: in Presenze c'è un unico pulsante blu «Nuova richiesta», al posto di «Chiedi ferie
  o permesso» e «Registra per una persona». La persona si cerca con il campo grande come quello del Cliente, e la
  causale si sceglie dall'elenco delle causali.
- **Bot**: per ogni causale che la persona può chiedere compare un pulsante «CHIEDI» con il nome della causale.
- **Giornate da controllare**: lo straordinario non è più da controllare, perché lo conta già il report. La giornata
  molto lunga è quella oltre 12 ore di lavoro con una giornata di 8 ore, e la pillola dice il totale della giornata.

**Correzioni**

- **Suggerimenti nei pannelli**: quando un pannello laterale scorre, l'elenco dei suggerimenti segue il campo invece
  di chiudersi.

## 1.186.0 · 1° novembre 2026

**Novità**

- **Porte che vanno e vengono**: una porta della Rete locale che nell'ultima settimana ha già cambiato stato almeno
  due volte, come quella di un PC che va in sospensione, non genera più un avviso a ogni cambiamento. Il cambiamento
  resta nella storia della porta. Se nella stessa scansione c'è un cambiamento vero, la porta viene nominata nel
  riepilogo come «di nuovo aperta (va e viene)». Dopo sette giorni di calma la porta torna ad avvisare, e la scheda
  del dispositivo la elenca tra «Vanno e vengono».

## 1.185.0 · 1° novembre 2026

**Novità**

- **Giornate da controllare**: in Presenze compare l'elenco delle giornate da controllare, per persona e per giorno,
  ognuna con il perché scritto: straordinario, giornata molto lunga (oltre tre ore in più dell'orario), senza pausa
  oltre sei ore, una sola attività in un giorno di lavoro passato senza ferie né permessi, un'attività più lunga
  della giornata, un buco di più di due ore, un'attività di meno di dieci minuti. Nella Giornata c'è il filtro «Da
  controllare»; nel Periodo il filtro delle giornate e una colonna nei totali per persona. Il margine si regola in
  Ore e attività.
- **Prefestivo il sabato**: il prefestivo è il sabato, perché la settimana di lavoro va dal lunedì al venerdì, e lo
  indica la pillola nella Giornata. Il venerdì prima di una festa resta lavorativo, ma lo ricorda.
- **Campo cerca delle persone**: ovunque si sceglie una persona c'è il campo di ricerca con la lente, uguale in
  tutto il programma. Sostituisce anche le tendine delle ore, dell'assegnatario delle attività e del tecnico
  dell'assistenza.
- **Notturno dal modello**: il lavoro notturno segue la fascia e il minimo del modello di conteggio della persona in
  quel giorno, sia nelle attività sia nel resoconto del bot. Le impostazioni non mostrano più la fascia, e il
  notturno già registrato si rifà una volta.

## 1.184.0 · 1° novembre 2026

**Novità**

- **Ore per cantiere di tutte le persone**: nel report delle presenze, con tutte le persone, si sceglie tra «Per
  persona» e «Per cantiere». Ogni cantiere mostra le ore, chi ci ha lavorato (prima chi ne ha di più) e le attività
  giorno per giorno; un clic su una persona apre il suo mese.
- **Stampe ed esportazione**: «Stampa le ore del cantiere» dà una pagina in orizzontale con le firme del committente
  e dell'azienda; «Stampa le ore per cantiere» mette le persone sotto ogni cantiere; «Esporta» dà una riga per
  cantiere e persona. Nei modelli di stampa Presenze ci sono gli esempi «Per cantiere» e «Un cantiere».
- **Mesi chiusi**: per i mesi chiusi si usano i numeri della chiusura. Il riepilogo scritto dice quanti cantieri,
  persone e ore ci sono, quale cantiere ha più ore e quali mesi sono chiusi o cambiati dopo.

## 1.183.0 · 1° novembre 2026

**Novità**

- **Chiusura del mese**: dal report di una persona si chiude il mese. Chiudere non blocca niente: attività, ferie e
  permessi si correggono sempre. Il mese chiuso mostra il report salvato e dice che cosa è cambiato da allora; «Vedi
  com'è adesso» mostra quello aggiornato.
- **Aggiornare, riaprire, storico**: «Aggiorna la chiusura» salva una nuova revisione con la nota dei cambiamenti;
  «Riapri il mese» chiede il motivo; lo storico conserva tutte le revisioni.
- **Chiudi per tutti**: «Chiudi il mese per tutti» chiude il mese per chi non l'aveva ancora chiuso, con il
  riepilogo scritto.
- **Stampe**: nelle stampe compare lo stato del mese (chiuso da chi e quando, oppure aperto), con l'elenco dei mesi
  chiusi.

## 1.182.0 · 1° novembre 2026

**Novità**

- **Dettaglio con i cantieri**: nuova stampa «Dettaglio con i cantieri», in orizzontale. Una riga per giorno, con le
  attività numerate (cantiere, tipo, orari registrati e contati, viaggio, km, mezzo, chi guidava, reperibilità,
  pasti), poi l'arrotondamento della giornata, il totale del mese, le ore per cantiere, i totali, il riepilogo e le
  firme. Si trova in *Altro* della linguetta Report.
- **Pausa nel report**: il report mostra quanto dura la pausa, cioè il tempo tra la fine di un gruppo di attività e
  l'inizio del successivo, più le pause dichiarate, senza la reperibilità. È una colonna nel report e nel dettaglio,
  e compare nel riepilogo scritto. È solo informativa: non cambia le ore.
- **Firme a scelta**: nei modelli di stampa di preventivi, DDT, assistenza, manutenzioni e presenze c'è una sezione
  Firme con «Stampa lo spazio per le firme», che si può attivare o no. Gli spazi vuoti si tolgono, e le firme già
  raccolte restano. Nei preventivi lo spazio per l'accettazione si toglie, salvo la firma online.

## 1.181.6 · 1° novembre 2026

**Correzioni**

- **Intestazioni di sicurezza**: tutte le pagine del programma, compresi i suoi file, ricevono le intestazioni che
  il browser richiede per isolarle dagli altri siti, senza bloccare le mappe o i contenuti esterni. Il vecchio
  filtro di sicurezza del browser, ormai superato, è spento: la protezione è affidata alle regole sui contenuti.

## 1.181.5 · 1° novembre 2026

**Correzioni**

- **Accesso da fuori**: con un servizio di nome pubblico davanti al programma, la connessione è riconosciuta come
  sicura. I cookie di accesso viaggiano solo su HTTPS, e il browser ricorda di usare sempre la connessione sicura.
- **Isolamento dagli altri siti**: le finestre aperte dal programma non hanno più un collegamento con la pagina di
  partenza, e il programma isola meglio le risorse che apre da altri siti.

## 1.181.4 · 1° novembre 2026

**Novità**

- **Report di tutti**: nel report con tutte le persone compaiono tutte le schede in forza nel mese, anche senza
  Telegram e senza attività. Prima c'erano solo quelle con il bot collegato, con attività o richieste. Chi è entrato
  dopo il mese o è uscito prima non compare.
- **Nessuna attività**: chi non ha attività nel mese ha la dicitura «nessuna attività» sotto il nome, anche nella
  stampa, e in fondo alla tabella c'è quante persone sono senza attività.

## 1.181.3 · 1° novembre 2026

**Novità**

- **Totali del Periodo**: la ricerca (per persona, cantiere, tipo, mezzo o nota) vale anche per i totali per persona
  e per mezzo, non solo per l'elenco. Arrivando da Clienti o Commesse con il nome del cliente, le ore sono quelle
  delle sole attività di quel cliente, e sotto i totali si legge «solo le attività con …».
- **Persona scelta**: sopra il periodo scritto compare una riga con quante attività e giorni trova la ricerca, con
  lavoro, reperibilità, viaggio, notturno e km. Il periodo scritto resta quello di tutto il periodo, con la voce
  «Tutto il periodo, senza la ricerca».

## 1.181.2 · 1° novembre 2026

**Correzioni**

- **Attività inserite dall'ufficio**: non si accettano più se si sovrappongono a un'altra della stessa persona, se
  il giorno deve ancora venire o la scheda non è in forza, o se viaggio o pausa sono negativi o il viaggio supera
  l'attività. Un'attività lunga zero minuti non occupa tempo.
- **Periodo scritto**: le date sono le stesse per elenco, richieste e testo; si contano solo i giorni in forza; le
  attività nei giorni non lavorativi sono elencate a parte, e ferie, permessi e malattia compaiono nel periodo. Un
  avviso segnala le attività in giorni di assenza intera.
- **Giornata e persone uscite**: chi non era ancora assunto non compare nella giornata; un'attività in un giorno di
  ferie o malattia intera finisce in «Da sistemare». Chi è uscito da meno di 92 giorni resta tra le persone da
  scegliere, con la data di cessazione.
- **Omonimi**: due persone con lo stesso nome si distinguono dalla mansione sotto il nome, e i totali del Periodo
  sono per scheda.
- **Collegamenti**: da Personale, Clienti e Commesse si arriva direttamente al report, al periodo o alle presenze di
  quella persona o di quel cliente.

## 1.181.1 · 31 ottobre 2026

**Correzioni**

- **Nuova attività**: cliccando su chi non ha attività nella Giornata si apre il menu della persona, con «Nuova
  attività» per prima, invece di creare subito un'attività già compilata. Nel menu non ci sono più doppioni.
- **Orari proposti**: la nuova attività propone la giornata della persona con un'ora di pausa già scritta. Prima
  08:00–17:00 senza pausa faceva comparire subito l'avviso delle nove ore senza pausa. Dopo l'aggiunta compare il
  riepilogo scritto.

## 1.181.0 · 31 ottobre 2026

**Novità**

- **Giornata più chiara**: i riquadri Lavoro e Viaggio diventano una riga che dice anche che giorno è: festivo con
  il nome, prefestivo con la festa di domani, lavorativo o no secondo l'orario. Nei giorni non lavorativi chi non ha
  attività è a riposo e non conta tra i «Senza attività».
- **Mappa**: è la terza vista, accanto a Elenco e Schede, alta quanto lo spazio che resta. Un fumetto appare al
  passaggio del mouse e un clic apre l'attività (sul telefono il primo tocco mostra il fumetto). Con una persona
  sola, il percorso in linea d'aria è numerato, con frecce e chilometri.
- **Persona da cercare**: la persona si cerca con il campo di ricerca al posto della tendina «Tutte le persone», nel
  Periodo, in Ferie e permessi e nel Report. Il menu della persona è lo stesso in tutte le linguette: report del
  mese, periodo, giornata, percorso, nuova attività, ferie e permessi, scheda, chiama, scrivi.
- **Periodo di una persona**: il periodo è scritto in parole. Indica i giorni con attività sui lavorativi e quelli
  che mancano, con il motivo; il lavoro con la media, il viaggio, i km alla guida e da passeggero, il notturno e i
  pasti. I mezzi hanno i km separati.
- **Report che resta in vista**: il mese si cambia con le frecce, c'è il pulsante «Questo mese», e il mese scelto
  non si perde cambiando i filtri.
- **Ricerca dentro le schede**: clienti e fornitori trovano anche sedi, indirizzi, referenti, recapiti, IBAN e note,
  e la scheda trovata è indicata con «Trovato nella scheda», anche nella scelta del cliente nei moduli e nella
  ricerca generale. Il Personale cerca negli altri recapiti, negli indirizzi, nel codice fiscale e nelle note;
  l'avviso dei doppioni dice se il nome è già una sede di un'altra scheda.

## 1.180.1 · 31 ottobre 2026

**Correzioni**

- **Cambiamenti della rete**: ogni scansione ricorda le porte che ha provato. Una porta aperta conta come
  cambiamento solo se anche la scansione precedente la provava: dopo l'aggiornamento, o dopo aver aggiunto porte
  nelle impostazioni, la prima scansione non riempie più i Cambiamenti di «porta aperta».

## 1.180.0 · 31 ottobre 2026

**Novità**

- **Cambiamenti della rete**: nella Rete locale c'è la linguetta Cambiamenti, con quello che è cambiato a ogni
  scansione: dispositivi nuovi (indirizzo, produttore, tipo, porte), dispositivi ricomparsi dopo un'assenza,
  dispositivi cambiati (indirizzo, nome, porte aperte e chiuse) e dispositivi assenti, ma solo dopo due scansioni di
  fila senza risposta. Il server non viene mai segnalato come assente. Nome, produttore e sistema già noti non si
  perdono, e alla prima scansione non ci sono avvisi.
- **Fiducia e riepilogo**: ogni dispositivo è da classificare, affidabile (quello già noto) o sospetto. Quando
  ricompare un sospetto l'avviso è di livello «attenzione». Il riepilogo sta in una riga, e il numero dei
  cambiamenti da vedere compare accanto alla voce del menu, che si azzera aprendo la pagina.
- **Riconoscere i dispositivi**: il programma riconosce più dispositivi, grazie a un insieme di porte predefinite,
  ai nomi della rete, alle pagine web e ai servizi che offrono. Riconosce anche router, Smart TV, dispositivi per la
  casa e telefoni, con il tipo scritto per esteso. Molti dispositivi hanno ora un nome, ricavato senza attese
  lunghe.
- **Porte con pazienza**: le porte si provano con un'attesa che cresce con il tempo di risposta del dispositivo.
  Quelle che erano aperte e non rispondono si riprovano, e restano segnate come aperte finché non mancano per più
  scansioni di fila. Nelle prime tre scansioni di un dispositivo le porte in più si imparano senza segnalarle. Non
  compaiono più «porta chiusa» e «porta aperta» inventati dai piccoli moduli Wi-Fi economici.
- **Pagina Cambiamenti**: ci sono «Segna tutto come visto» e «Presenti» al posto di «Online»; la fiducia compare
  nell'elenco, nei filtri e nella scheda, e un avviso segnala i cambiamenti che arrivano con la pagina aperta.

## 1.179.0 · 31 ottobre 2026

**Novità**

- **Chi usa il bot**: in *Impostazioni → Telegram e presenze* si sceglie se il bot è per tutto il personale o solo
  per le persone scelte, con un elenco a spunta e la ricerca. Alle altre persone il bot non scrive e non risponde:
  niente esiti, neanche per email, niente avvisi, benvenuto, codici di attivazione né collegamenti.
- **Calendario nel bot**: il calendario segue l'orario di lavoro e i festivi. I giorni in cui non si lavora non si
  scelgono; OGGI e DOMANI compaiono solo se si lavora; gli orari proposti sono quelli di lavoro, e per oggi partono
  da adesso.
- **Richieste controllate subito**: una data o un'ora non valida, le ferie fuori dai giorni liberi e i permessi
  fuori orario si rifiutano al passo in cui si scelgono, con il perché. CONFERMA compare solo se la richiesta conta
  davvero. Un permesso di oggi non comincia prima della mezz'ora in corso. ANNULLA chiude la richiesta, ed ELIMINA
  vale per la versione vista.
- **Mai senza risposta**: i messaggi arrivati durante un aggiornamento o un riavvio, negli ultimi dieci minuti,
  vengono eseguiti; quelli più vecchi si scartano e la persona lo sa. Un errore nel registrare una risposta chiude
  la domanda e lo dice. L'esito di una richiesta parte anche subito dopo un riavvio, e la pagina avvisa l'ufficio se
  Telegram non l'ha preso.

## 1.178.0 · 31 ottobre 2026

**Novità**

- **Storico delle presenze da un altro sistema**: lo storico si può portare nel programma in un solo passaggio, con
  persone, mezzi, clienti con le sedi dei cantieri, attività e richieste, ognuno con il suo riferimento nel sistema
  di partenza. Si lancia dal server, anche con il programma in funzione. Prima si può controllare senza scrivere
  niente: il programma dice che cosa entra, che cosa no e perché.
- **Riconoscere ciò che c'è già**: le persone si riconoscono dal nome, i mezzi dalla targa e i clienti dal nome; due
  sedi a meno di 50 metri, o con lo stesso nome e la stessa città, valgono come una. Ripetere l'importazione
  aggiunge solo quello che manca.
- **Attività e richieste**: il viaggio calcolato dalla fonte resta, altrimenti è stimato dalle posizioni. Le
  attività ancora aperte, quelle oltre 24 ore e quelle con la fine prima dell'inizio o sovrapposte non entrano, e il
  programma le elenca per nome e giorno. Le richieste entrano con lo stato che avevano; una mai decisa entra come
  rifiutata, con il motivo.
- **Nessun messaggio**: durante l'importazione non parte nessun messaggio, né su Telegram né per email.

## 1.177.2 · 31 ottobre 2026

**Correzioni**

- **Permessi e ferie fuori orario**: un permesso tutto fuori dall'orario di lavoro (di sabato se non si lavora, in
  un festivo, o dalle 19 alle 21) e le ferie che cadono solo in giorni non lavorativi si rifiutano, dal bot come
  dalla pagina, con il perché scritto.

## 1.177.1 · 31 ottobre 2026

**Novità**

- **Modello di conteggio da file**: un modello di conteggio preparato a parte si può portare nel server da un file,
  anche con il programma in funzione. Con lo stesso nome aggiorna quello presente; con la scelta «predefinito»
  diventa il modello predefinito, e si applicano gli stessi controlli della pagina.

## 1.177.0 · 31 ottobre 2026

**Novità**

- **Report del mese**: nella linguetta Report di Presenze, il mese di una persona mostra gli orari registrati e
  quelli contati, la spiegazione di ogni giorno e il pulsante «Giustifica». Per l'ufficio c'è il report di tutte le
  persone, da esportare in Excel. Il report conta il tempo senza mai riscrivere le attività registrate.
- **Modelli di conteggio**: il tempo si conta con un modello scelto per tutta l'azienda o per una persona,
  sostituibile nel tempo. Ci sono modelli di serie («Giornaliero 8 ore», «A mezz'ore con fasce») e si può vedere
  l'anteprima con un altro modello. Si trovano in *Altro → Modelli di conteggio*.
- **Come si conta**: il modello distingue i viaggi (nulli, ordinari o interprovinciali, con le città d'eccezione e
  la provincia dove si è dormito), arrotonda le giornate, divide gli straordinari in due fasce, considera il sabato
  tutto straordinario e i festivi, il notturno, la reperibilità con un gettone per uscita, ferie, permessi e
  malattia approvati, e i pasti.
- **Stampe del mese**: nuovo tipo di modello di stampa «Presenze», con riepilogo e firme, dettaglio in orizzontale e
  tabella.
- **Ufficio**: l'ufficio scrive anche città e province di un'attività, e registra ferie e permessi nei giorni
  passati.

## 1.176.0 · 31 ottobre 2026

**Novità**

- **Consegna delle attrezzature**: un'attrezzatura si consegna a una persona, si mette su un mezzo o si deposita in
  un luogo, come il magazzino, con le scelte «A una persona», «Su un mezzo» e «In un luogo». Ogni passaggio ha una
  data: un nuovo passaggio chiude la consegna aperta dello stesso giorno, e il programma rifiuta una data prima di
  quella attuale o la stessa destinazione di adesso.
- **Storico e chi l'aveva**: lo storico registra «Messo sul mezzo», «Depositato in» e «Tolto da». Da lì si risale a
  chi l'aveva o a dove stava in un dato giorno; se era su un mezzo e c'è un'ora, si vede anche chi lo guidava, per
  chi vede le presenze di tutti.
- **Schede ed elenco**: la scheda del mezzo elenca le attrezzature a bordo; la linguetta Consegne mostra mezzo e
  luogo; l'elenco ha la colonna «Dove o a chi», e la linguetta Utilizzi dell'attrezzatura riepiloga chi l'ha avuta e
  quando.

## 1.175.0 · 31 ottobre 2026

**Novità**

- **Chi aveva il mezzo**: quando arriva una multa, il verbale riporta targa, giorno e ora. Nella scheda del mezzo la
  nuova linguetta Utilizzi dice chi era alla guida e chi a bordo in quel momento, dalle attività delle presenze, per
  addebitare le spese. Se in quel momento non c'era un'attività, mostra l'ultimo utilizzo prima e il primo dopo
  nello stesso giorno, e la consegna di quel giorno. La ricerca è riservata a chi vede le presenze di tutti.
- **Avvisi sulla guida**: il risultato segnala i casi da verificare, come due persone alla guida, nessuno alla guida
  o una guida non dichiarata, e include un riepilogo scritto da tenere con il verbale. Ogni ricerca finisce nel
  registro delle attività.
- **Diario del mezzo**: in un periodo il diario mostra chi ha usato il mezzo e i km di ciascuno. Si stampano il
  risultato della ricerca e il diario, e un clic su una riga apre l'attività nelle Presenze.

## 1.174.5 · 31 ottobre 2026

**Correzioni**

- **Lavoro notturno dal minimo**: i minuti nella fascia notturna (di serie dalle 22 alle 6) sono lavoro notturno
  solo se nella giornata della persona arrivano al minimo, di serie tre ore e modificabile (con zero conta ogni
  minuto). Chi entra alle 05:00, esce alle 12:00, rientra alle 13:00 e finisce alle 16:00 ha un'ora nella fascia, ma
  è la sua giornata normale e non fa lavoro notturno.
- **Il conto è sulla giornata**: il turno dalle 21:00 alle 23:50 e dalle 00:30 alle 03:00 raggiunge il minimo con la
  seconda parte, e contano entrambe. Ricalcola rifà il notturno giorno per giorno, e nel resoconto del bot compare
  il totale della giornata quando più attività hanno lavoro notturno.

## 1.174.4 · 30 ottobre 2026

**Novità**

- **Lavoro notturno**: in *Ore e attività → Lavoro notturno* si sceglie la fascia notturna (di serie dalle 22 alle
  6, anche oltre la mezzanotte; con due ore uguali la fascia si spegne). Per ogni attività il programma calcola la
  parte che cade nella fascia, di lavoro o di viaggio, anche in reperibilità: dalle 21:30 alle 01:15 fa 3 ore e 15
  su 3 ore e 45. Ricalcola rifà il conto.
- **Presenze**: la giornata, il Periodo e i totali per persona hanno la colonna Notturno, e il dettaglio di ogni
  attività ne riporta la riga.
- **Bot**: il lavoro notturno compare nel resoconto della chiusura e in «Oggi».

## 1.174.3 · 30 ottobre 2026

**Novità**

- **Reperibilità solo fuori dalla giornata**: nella modalità automatica il programma guarda l'orario di lavoro della
  persona, o quello dell'azienda, con i festivi. Un'attività che tocca l'orario, o che comincia entro il margine
  dalla fine dell'orario o della precedente, fa parte della giornata che continua, anche con lo straordinario, e il
  bot non chiede niente. Chiede solo per un'attività fuori orario e staccata dalla giornata (per esempio alle 18:35,
  dopo una giornata finita alle 18:00) e per una che riparte subito dopo un'attività in reperibilità.
- **Il perché**: il bot spiega per esteso perché chiede, per esempio festivo, giorno senza lavoro, prima o dopo
  l'orario, pausa, di notte, «staccata di 35 minuti dalla precedente» o «subito dopo l'attività in reperibilità».
- **Margine**: in Impostazioni il margine dalla giornata, di serie 30 minuti e regolabile da 0 a 240 minuti,
  sostituisce la fascia della notte e le spunte di sabato, domenica e festivi. La modalità automatica diventa
  quella di serie.

## 1.174.2 · 30 ottobre 2026

**Novità**

- **Giorni lavorativi**: il calendario di lavoro usa l'orario della persona o, se non c'è, quello dell'azienda, con
  i festivi e il loro nome. Ferie e permessi si contano sui giorni lavorativi (la mezza giornata vale 0,5), e i
  permessi si misurano anche in ore di lavoro. I giorni che non contano sono scritti, per esempio «5 giorni
  lavorativi su 8 di calendario (non contano sabato e domenica, in cui non lavori)».
- **Nel bot e in pagina**: il conto compare nella conferma del bot, con l'orario usato. Nella pagina Presenze
  l'elenco mostra i giorni lavorativi, e mentre si scelgono le date una nota spiega il conto.

## 1.174.1 · 30 ottobre 2026

**Novità**

- **Permessi su più giorni**: un permesso ha un inizio (giorno e ora) e una fine (giorno e ora), anche su più giorni
  e tra mesi. Il programma controlla che la fine venga dopo l'inizio e segnala le sovrapposizioni. In Presenze, «Al
  giorno» vale anche per il permesso.
- **Calendario nel bot**: per ferie e permessi il bot mostra il calendario del mese, con le frecce ‹ › per cambiarlo
  fino a due anni avanti (solo le settimane con giorni da scegliere) e i pulsanti OGGI e DOMANI. Gli orari si
  propongono ogni mezz'ora. Per il permesso si sceglie da quale giorno e ora comincia, in quale giorno finisce
  (STESSO GIORNO) e a che ora. Le risposte già date stanno in cima alla scheda.
- **Resoconto a ogni operazione**: ogni operazione dal bot finisce con un resoconto scritto, che riporta «Stai
  chiedendo…», RICHIESTA INVIATA, REGISTRATA, CAMBIATA, ELIMINATA o ANNULLATA, con il dettaglio della richiesta, gli
  esiti dell'ufficio e chi ha deciso, e gli avvisi dell'ufficio. Un'attività appena iniziata spiega come chiuderla,
  riaprirla o eliminarla; un nuovo cantiere dice che cliente e sede sono stati creati.

## 1.174.0 · 30 ottobre 2026

**Novità**

- **Bot Telegram più pulito**: niente icone nei messaggi, nei pulsanti e negli avvisi su Telegram, come gli esiti di
  ferie e permessi, l'attività eliminata o il compleanno. Le icone restano solo nelle voci del menu dei comandi.
- **Pulsanti in maiuscolo**: le parole dei pulsanti del bot sono in maiuscolo; cantieri, clienti, sedi, lavori
  generici e mezzi sono scritti come in archivio. Per i pasti i pulsanti sono «PRANZO: SÌ» e «PRANZO: NO».
- **Posizione**: la risposta alla posizione conferma l'indirizzo e toglie la tastiera.
- **Resoconto scritto**: il resoconto di una giornata riporta giorno, cantiere e tipo, orari e luoghi, distanza dal
  cantiere, pausa, lavoro e viaggio, km con velocità media e dislivello, mezzo con numero e targa, pasti,
  reperibilità e controlli dell'ufficio. Fa da riepilogo da confermare e da resoconto finale, nella stessa scheda.
  «Oggi» è scritto a paragrafi, con il totale.
- **Mezzi nei pulsanti**: i mezzi compaiono con il numero, il modello e la targa, nella forma «numero · modello
  (targa)».

## 1.173.1 · 30 ottobre 2026

**Novità**

- **Controllo della posta**: il server tiene il punto del giro (la fase, la cartella «N di M», i messaggi nuovi
  scaricati) e lo mostra nell'elenco delle caselle e nella riga sotto l'elenco. La pagina lo aggiorna ogni due
  secondi e mezzo, e a fine giro la rotellina si ferma da sola.
- **Stampa del messaggio**: c'è un'icona accanto alla stella; il documento riporta oggetto, mittente, destinatari,
  data e allegati.
- **Allegati e testata**: gli allegati stanno sotto il testo, in riquadri affiancati, e le immagini della firma sono
  raccolte in una riga che si apre a richiesta. La testata della lettura è in asse: frecce, stella, stampa, pulsanti
  e oggetto stanno sulla stessa linea.

## 1.173.0 · 30 ottobre 2026

Le versioni dalla 1.172.0 alla 1.173.0 escono insieme, in un solo setup.

**Novità**

- **Stili e allineamenti in ordine dappertutto**: tutte le pagine, le linguette, le schede e i menu sono stati rivisti
  uno per uno. Campi, pulsanti e caselle della stessa riga sono alti uguali e in asse; numeri e importi stanno sempre a
  destra, con la loro intestazione; i titoli delle sezioni hanno tutti la loro icona; gli elenchi e le sezioni vuote
  dicono che cosa manca; in ogni vista c'è un solo pulsante blu; lo stesso stato ha lo stesso colore in ogni pagina.
- **Schede e barre di scorrimento**: barre sottili, con l'aspetto della piattaforma, che non spostano il contenuto quando
  compaiono; la testata e i pulsanti in fondo alle schede restano fermi mentre il resto scorre.
- **Menu scritti allo stesso modo**: «Esporta», «Importa», «Impostazioni», «Apri …» in tutte le pagine; le azioni che
  cancellano stanno in fondo, in rosso; «Altro» non ripete i pulsanti già a vista e si chiude quando si apre una
  scheda. La guida usa i nomi nuovi.
- **Piccoli dettagli**: le percentuali si scrivono ovunque «22 %»; le date vuote sono in grigio; i campi spenti si
  riconoscono; il piè degli elenchi dice «1 contatto su 8» al singolare.

**Correzioni**

- **Dati dimostrativi**: la cartella dell'Archivio di rete e qualche documento di vendita contenevano ancora dei
  riferimenti reali; ora sono inventati come il resto.

## 1.172.1 · 29 ottobre 2026

**Novità**

- **Messaggio in una scheda**: nella Posta il doppio clic su un messaggio, o «Apri in una scheda» del tasto destro, lo
  apre in una scheda che si può allargare fino a tutto lo schermo.

**Correzioni**

- **Messaggi bianchi**: alcuni messaggi scritti con Outlook si aprivano vuoti; ora si leggono, e se dal testo formattato
  non resta niente si vede il testo semplice.
- **Immagini nei messaggi**: le immagini da internet non comparivano neanche dopo «Mostra le immagini».
- **Cartella «[Gmail]»**: la cartella che contiene le altre, che il server elenca ma non apre, dava un avviso a ogni
  sincronizzazione; ora non si mostra, le sue cartelle sì.

## 1.172.0 · 28 ottobre 2026

**Novità**

- **Tendine e calendario della piattaforma**: ogni elenco a scelta apre il menu della piattaforma, sulla voce scelta,
  e si salta alle voci scrivendo le prime lettere; date e ore aprono il calendario della piattaforma, con il lunedì in
  testa, oggi, i festivi, i mesi e gli anni, e per le ore l'elenco delle mezz'ore.
- **Elenchi modificabili senza uscire dalla scheda**: serie dei preventivi, tipi di attività delle presenze, livelli
  dei solleciti, indicatori e misure, piano dei conti, conti correnti e gruppi del monitoraggio hanno in fondo
  «Nuovo…» e «Gestisci l'elenco…» (anche con F2).
- **Reparti e mansioni**: diventano elenchi gestiti, in «Altro» del Personale, riempiti con i nomi già scritti;
  rinominarli aggiorna personale, utenti, listino e indicatori.
- **Coordinate**: il pulsante della mappa sta nel campo; se il campo è vuoto apre la mappa e, al ritorno, prende le
  coordinate copiate.
- **Numeri**: senza frecce e senza la rotella del mouse; i campi con l'unità accanto sono allineati a destra.

**Correzioni**

- **Menu**: un menu aperto e chiuso nello stesso istante faceva chiudere il menu seguente al primo clic, anche su una
  voce.

## 1.171.0 · 28 ottobre 2026

Le versioni dalla 1.168.9 alla 1.171.0 escono insieme, in un solo setup.

**Novità**

- **«Invia da»**: documenti e solleciti delle vendite, ordini, richieste d'offerta e solleciti agli acquisti, lettere
  del recupero crediti, link del preventivo, condivisioni, riparazione pronta e informativa privacy partono, di serie,
  dalla tua casella della Posta: dal suo server, con il suo indirizzo, e restano nella sua Posta inviata; le risposte
  arrivano lì. Il server di posta dell'azienda resta tra le scelte, e una riga sotto il campo dice che cosa succede. Le
  lettere in blocco e le PEC partono come prima.
- **Icona di stato in ordine**: il menu dell'icona accanto all'orologio, sul server, è diviso in gruppi, con un'icona
  per voce e il pallino dello stato in cima.
- **Codice per l'aggiornamento**: quando il server non può confrontare il setup con quello pubblicato, la nuova voce
  «Mostra il codice per l'aggiornamento…» dell'icona di stato chiede la conferma di Windows e mostra il codice, già
  copiato negli appunti.

**Correzioni**

- **Codice per l'aggiornamento**: la finestra diceva solo in quale file si trova, che il Blocco note aperto normalmente
  non riesce a leggere. Ora spiega le due strade: l'icona di stato, o il Blocco note avviato come amministratore.

## 1.170.0 · 28 ottobre 2026

**Novità**

- **La casella dei servizi nella Posta**: in *Impostazioni → Email* l'amministratore può mostrare nella Posta la casella
  con cui la piattaforma manda le email. È una casella aziendale, che si condivide come le altre; indirizzo, mittente e
  server di invio sono quelli delle impostazioni e si aggiornano quando le salvi; il server di arrivo è proposto dal
  dominio e si può usare la stessa password.
- **Copia nella Posta inviata**: i messaggi a clienti e fornitori mandati dalla piattaforma (vendite, acquisti, recupero
  crediti, preventivi, condivisioni, riparazione pronta, informativa privacy) restano nella Posta inviata di quella
  casella. Inviti, recupero della password e notifiche ai colleghi no.

## 1.169.1 · 28 ottobre 2026

**Correzioni**

- **Ordini e richieste d'offerta**: scegliendo «Per telefono», «Stampato» o «In altro modo» l'email al fornitore
  partiva lo stesso. Ora vale il modo scelto.
- **Ordini chiusi o annullati**: non si mandano più (prima l'email partiva e il rifiuto arrivava dopo).
- **Richieste d'offerta e solleciti a più fornitori**: se uno non parte, quelli già mandati restano registrati; la
  risposta dice chi manca e rimandando va solo a lui.
- **Riparazione pronta**: l'avviso al cliente controlla permessi e stato della scheda prima di partire.
- **Recupero crediti in blocco**: un errore su una lettera non ferma più le altre.
- **Email partite**: un errore dopo l'invio (chiusura della connessione, copia nella Posta) non segna più il messaggio
  come non inviato.
- **Annullare l'iscrizione per email**: la conferma mostra indirizzo, oggetto e testo, e avvisa se l'indirizzo è di un
  altro dominio.

## 1.169.0 · 28 ottobre 2026

**Novità**

- **Posta indesiderata**: all'arrivo, senza filtri a parole. I messaggi dei mittenti bloccati vanno nel cestino; quelli
  segnalati come spam dal server, quelli che non superano i controlli sull'autenticità del mittente e le newsletter
  disiscritte da più di 10 giorni vanno nella Posta indesiderata. I mittenti fidati (clienti e fornitori, Rubrica, chi
  ha già ricevuto un messaggio dalla casella, le tue regole) restano in arrivo. Le PEC e la posta che c'era già quando
  hai collegato la casella non si toccano.
- **Lettura al sicuro**: nella Posta indesiderata collegamenti e immagini sono spenti; il pulsante «Non è posta
  indesiderata» rimette il messaggio in arrivo e rende fidato il mittente. La storia del messaggio dice perché è finito
  lì.
- **Mittenti bloccati e fidati**: dal menu «Altro» del messaggio, «È posta indesiderata», «Blocca il mittente…»
  (l'indirizzo o tutto il dominio, anche per i messaggi già arrivati) e «Sblocca il mittente».
- **Annulla l'iscrizione…**: per le newsletter, nel modo che la newsletter indica.
- **Scheda della casella**: la linguetta «Posta indesiderata» raccoglie il filtro, dopo quanti giorni svuotarla, i
  mittenti bloccati e fidati e le iscrizioni annullate.
- La cartella si chiama «Posta indesiderata» anche nell'elenco delle cartelle (prima «Spam»).

## 1.168.9 · 28 ottobre 2026

**Novità**

- **Destinatari controllati**: nella Posta un indirizzo scritto male resta in rosso, con il motivo sotto il campo, e il
  messaggio non parte finché c'è; un clic lo rimette nel campo da correggere; la spunta verde dice che vanno bene tutti.
  Un elenco incollato diventa un destinatario per indirizzo, e gli indirizzi lunghi non si tagliano più.
- **Allegati da trascinare**: il riquadro «Scegli i file o trascinali qui»; i file si lasciano su tutta la scheda,
  anche sopra il testo. Oltre i 25 MB insieme lo dice subito.

**Correzioni**

- **Finestre di conferma**: chiusa la finestra, il cursore non si perde più sulla pagina.

## 1.168.8 · 27 ottobre 2026

Le versioni dalla 1.168.3 alla 1.168.8 escono insieme, in un solo setup.

**Novità**

- **«Inviare lo stesso?»**: un messaggio senza oggetto, o che nel testo parla di un allegato («in allegato», «allego»)
  senza nessun file, chiede conferma prima di partire; il pulsante già scelto è «Torna al messaggio».
- **Avvisi in ordine**: in basso a destra se ne vedono al più tre; gli altri si raccolgono nella riga «Altri N avvisi»,
  che li mostra con un clic. Sul telefono gli avvisi sono più bassi, con il testo su una riga, e non coprono più la
  pagina.

**Correzioni**

- **Possibili doppioni**: dopo «Annulla» sulla conferma il cursore torna sul campo da correggere, con il testo già
  selezionato. Prima restava sulla pagina e quello che si scriveva subito dopo andava perso.
- **Posta, caselle nuove**: la prima lettura della posta parte subito, invece di aspettare fino a 30 secondi.
- **Posta, nomi delle cartelle**: i caratteri che il server non accetta si segnalano già nella finestra del nome.
- **Posta, Canc in una ricerca**: in una ricerca su tutta la casella, i messaggi che sono già nel cestino si eliminano
  definitivamente invece di restare dove sono.
- **Posta, tasto destro**: su una casella senza azioni (in sola lettura) lascia il menu normale del browser.
- **Registro attività**: «Cartella eliminata» dice quale cartella.

## 1.168.7 · 27 ottobre 2026

**Correzioni**

- **Posta, cartelle che il server non accetta**: una cartella rifiutata dal server (per esempio dentro una cartella che
  non ne ammette altre) si toglie subito, con un avviso, e i messaggi spostati lì tornano dov'erano. Prima restava solo
  nel programma e rallentava la lettura della posta.
- **Posta, rinomina verso un nome già usato**: se sul server c'è già un'altra cartella con quel nome, o il server rifiuta
  la rinomina, la cartella riprende il nome di prima. Prima finiva agganciata all'altra e i suoi messaggi si
  riscaricavano come nuovi.
- **Posta, spostamenti**: un messaggio non si sposta più in una cartella appena eliminata; letto e «In evidenza» messi su
  un messaggio appena spostato arrivano anche sul server.

## 1.168.6 · 27 ottobre 2026

**Novità**

- **Cartelle del server a un clic**: in *Sistema → Archiviazione* l'icona per aprire la cartella di lavoro è accanto al
  «Percorso», al posto del pulsante in cima. L'icona di stato accanto all'orologio, e quella del programma avviato con
  doppio clic, hanno «Apri la cartella di lavoro» e «Apri la cartella dei backup».

**Correzioni**

- **Cartella dei backup sul NAS**: aprirla dalla piattaforma mostrava Documenti, perché l'utente di Windows non era
  collegato alla condivisione. Ora la piattaforma la collega in quella sessione di Windows con l'utente e la password
  salvati nei backup, senza ricordarla al prossimo accesso; se il NAS non si raggiunge, il messaggio dice perché.
- **Posta, cartelle di sistema al sicuro**: una cartella creata con il nome di una di sistema (per esempio «Cestino»
  accanto al cestino del server) diventava il cestino e non si toglieva più. Ora quei nomi non si accettano, e le
  sottocartelle si creano solo nella Posta in arrivo e nelle cartelle proprie.
- **Posta, cartelle speciali di Gmail**: «Tutti i messaggi», «Speciali» e «Importanti», e le cartelle di altri utenti o
  condivise, non si rinominano né si eliminano più. Eliminare «Tutti i messaggi» mandava nel cestino l'intera casella.
- **Posta, messaggi da leggere**: il numero conta solo la Posta in arrivo e le cartelle proprie; su Gmail lo stesso
  messaggio si contava fino a quattro volte.
- **Prova della connessione**: non ripete più «Ricezione: Ricezione:».

## 1.168.5 · 27 ottobre 2026

**Novità**

- **Cartelle proprie nella Posta**: con il tasto destro (o ⋯) su una casella o su una cartella si crea una cartella o
  una sottocartella, si rinomina, si elimina, si segnano tutti i messaggi come letti e si svuota il cestino. Con IMAP le
  cartelle si creano anche sul server; con POP3 restano nel programma.
- **«Controlla la posta» a portata di mano**: è l'icona accanto al nome della cartella, oppure il tasto F9.
- **Posta nuova nel menu**: accanto a «Posta» c'è il numero dei messaggi da leggere.
- **Canc** manda nel cestino il messaggio selezionato.

**Correzioni**

- **Riga del copyright**: nella Posta resta sempre in vista in fondo alla pagina.

## 1.168.4 · 27 ottobre 2026

**Novità**

- **Messaggi della Posta tra i preferiti**: la stella accanto all'oggetto mette il messaggio tra i preferiti. Il
  preferito lo apre in una scheda sopra la pagina in cui sei, anche dopo che l'hai spostato in un'altra cartella.
  «In evidenza» ora è la bandierina, così la stella resta ai preferiti.

## 1.168.3 · 27 ottobre 2026

**Novità**

- **Password per l'invio che si toglie**: nella scheda della casella, sotto una password per l'invio salvata, c'è
  «Rimuovi la password salvata»: l'invio torna a usare la password della casella. «Prova la connessione» usa la stessa
  password dell'invio vero.

## 1.168.2 · 27 ottobre 2026

**Correzioni**

- **Posta, spostamenti annullati**: un messaggio spostato in un'altra cartella mentre il programma stava già
  controllando la posta a volte tornava da solo nella cartella di partenza. Ora lo spostamento resta, anche quando la
  posta si aggiorna più volte di seguito.

## 1.168.1 · 27 ottobre 2026

**Novità**

- **Posta come Outlook**: a sinistra l'albero con ogni casella come radice e le sue cartelle; tre visualizzazioni da
  scegliere in «Altro» (cartelle, messaggi e messaggio in fila; messaggio sotto l'elenco; messaggio nella scheda
  laterale); i messaggi si trascinano su una cartella per spostarli; ‹ › e frecce ↑ ↓ per il messaggio precedente e
  successivo; riquadri da allargare o stringere con la maniglia; la colonna delle cartelle si nasconde con un clic.
- **Posta con gli stili di tutta la piattaforma**: impostazioni, condivisione e firma della casella in una scheda sola
  con le linguette; condivisione come negli appunti; allegati con l'anteprima; assegnazione come nelle attività;
  modifiche non salvate che chiedono conferma. Chi può scrivere in una casella condivisa cambia dal ⋯ la propria firma.
- **Il cursore nel primo campo**: ogni scheda e finestra, appena aperta, mette il cursore nel primo campo dove si scrive,
  anche quelle che leggono i dati dopo l'apertura e quando «Modifica» apre il modulo.
- **L'occhio su tutte le password**: ogni campo password (caselle di posta, server, chiavi, conferme con la propria
  password) ha l'occhio per vedere quello che si scrive.
- **Esempi uguali dappertutto**: negli esempi dei campi e nella guida la persona è Mario Rossi, la città Ragusa e il
  santo patrono San Giovanni Battista.

**Correzioni**

- **Posta senza caselle**: si vede solo l'invito ad aggiungerne una, senza le colonne vuote.
- **Messaggi e firme che vanno a capo**: ogni spazio scritto diventava uno spazio fisso, e le righe lunghe non andavano
  più a capo nei messaggi inviati e nelle firme.
- **Immagini dei messaggi**: quelle scritte senza «https:» (frequenti nelle newsletter) ora sono riconosciute come
  immagini esterne: compare «Mostra le immagini» invece di un'immagine rotta.
- **Caselle POP3**: «Posta inviata» e «Cestino» ci sono da subito, non solo dopo il primo invio o la prima eliminazione.
- **Elenco dei messaggi**: l'ora di oggi senza i secondi; nella lettura il mittente non si ripete quando il nome è
  l'indirizzo.
- **Eliminazioni definitive della Posta**: non promettono più il Cestino.

## 1.168.0 · 27 ottobre 2026

**Novità**

- **Posta in «Il mio spazio»**: le caselle di posta si leggono, si cercano e si scrivono dentro BlackHole, con le
  cartelle, la firma, le risposte e gli inoltri. Ogni casella è IMAP o POP3, a scelta; i server li propone il programma
  dall'indirizzo e «Prova la connessione» dice subito se ricezione e invio funzionano.
- **Caselle personali e condivise**: le tue le vedi solo tu; quelle che condividi con colleghi o gruppi si danno in
  lettura, in scrittura (rispondere e inviare dalla casella) o in gestione. Le caselle dell'azienda (info, PEC) le
  gestisce chi ne ha il permesso; quelle personali degli altri non le vede nessuno, nemmeno l'amministratore.
- **PEC**: invio e ricezione, con le ricevute di accettazione e di consegna legate al messaggio inviato e il suo stato
  (consegnata, consegna parziale, mancata consegna); i messaggi PEC non si cancellano mai dall'archivio.
- **Il server della posta tieni o svuoti tu**: per ogni casella si sceglie se lasciare i messaggi sul server, toglierli
  dopo lo scarico, dopo un certo numero di giorni o quando si eliminano in BlackHole, e cosa fare del cestino del server.
  Nulla si cancella dal server finché il messaggio non è nell'archivio di BlackHole **e** in un backup completato.
- **Archivio a pezzi**: la posta di ogni casella è divisa in pezzi per trimestre, compressi, con gli allegati salvati
  una volta sola anche se arrivano più volte. I pezzi chiusi non cambiano più e il backup li copia una volta sola,
  accanto ai backup, nella cartella «BlackHole-posta» («Includi la posta» nelle impostazioni dei backup).
- **Collegata al resto**: il mittente riconosciuto tra clienti e fornitori, con la scheda che si apre sopra la pagina;
  i destinatari suggeriti dalla Rubrica e dai clienti; gli allegati si salvano in Documenti; nelle caselle condivise
  «La prendo io» e chi ha letto o risposto.
- **Sicura per com'è fatta**: i messaggi si mostrano in una cornice isolata, senza script e con le immagini esterne
  bloccate finché non le chiedi; le password delle caselle sono cifrate e non vanno mai a un server diverso da quello
  per cui le hai scritte.

**Correzioni**

- **Ripristino**: due ripristini nello stesso secondo mettevano da parte i dati attuali nella stessa cartella; ora ogni
  ripristino ha la sua.

## 1.167.0 · 26 ottobre 2026

**Novità**

- **Preventivo da un'offerta del fornitore**: nel preventivo, «Aggiungi» › «Da un'offerta del fornitore…» legge il PDF
  dell'offerta (codice, descrizione, quantità, prezzo, sconto), riconosce il fornitore dalla partita IVA e propone per
  ogni riga il costo netto, il ricarico e il prezzo di vendita, da controllare prima di aggiungere. Le voci possono
  aggiornare anche il listino e il PDF va nei file del preventivo. Chi non vede i costi vede solo i prezzi di vendita.
- **Le schede si aprono sopra la pagina dove sei**: un collegamento a un cliente, un fornitore, un progetto, una
  fattura, un ordine, una persona, un mezzo, una voce del listino e alle altre schede apre la scheda nel pannello sopra
  la pagina; chiusa la scheda si resta lì. Cambiano pagina solo commessa, preventivo e impianto. Ctrl+clic apre ancora
  in una nuova scheda del browser.

## 1.166.0 · 26 ottobre 2026

**Novità**

- **Un solo campo per tipi, categorie e modelli**: ovunque si sceglie una voce da un elenco che si gestisce (tipi di
  impianto, di mezzi e attrezzature, di pratica e delle commesse, catalogo del personale, categorie del listino,
  aliquote IVA, termini di pagamento, magazzini, modelli di preventivo e di voce) c'è lo stesso campo: con il colore
  dove l'elenco ce l'ha, «Nuovo…» e «Gestisci l'elenco… F2», per cambiare l'elenco senza chiudere la scheda. Nei filtri
  lo stesso campo, senza «Nuovo…». Le categorie del listino hanno anche il colore.
- **Categorie dei fornitori**: i fornitori hanno un elenco di categorie tutto loro, separato da quello dei clienti
  («Altro» › «Categorie dei fornitori»). Le categorie usate solo dai fornitori passano da sole nell'elenco nuovo.
- **Matricole facoltative**: la matricola non blocca mai il lavoro. La quantità si scrive sempre, le matricole si
  aggiungono se ci sono, anche dopo («Aggiungi le matricole» sul movimento). «Con la matricola» si imposta anche dalla
  scheda del listino e in ogni momento, anche con merce a magazzino; inventari e giacenza iniziale valgono anche per
  queste voci.
- **Più codici a barre di fila**: nei preventivi, nelle fatture e DDT, negli ordini e nei movimenti la lettura resta
  aperta: ogni codice letto va nel riepilogo (lo stesso codice fa +1), con la quantità subito o alla fine, poi
  «Aggiungi» porta tutte le righe nel documento.
- **Offerte dei fornitori in PDF nel listino**: dall'offerta o dal preventivo di un fornitore in PDF l'importazione
  trova da sola la tabella delle voci, con le sue colonne, fino ai totali. Le voci senza codice prendono il prossimo
  codice libero (o ritrovano quella con la stessa descrizione) e il prezzo del fornitore diventa il costo.

**Correzioni**

- **Valutazione del cliente**: un margine sulla carta non è un guadagno. Lo scaduto da oltre 60 giorni conta come perso
  («A rischio», con quanto ci si rimette); la frase comincia dal problema più grave («Bloccato per i pagamenti: …
  scaduti, il …% del fatturato»); il giudizio di un cliente bloccato è «Bloccato»; nel primo anno la fedeltà conta per
  la parte d'anno passata.
- **Preventivi**: tolto da «Altro» il doppione «Nuovo modello» (è nel pannello «Modelli di preventivo»).

## 1.165.1 · 26 ottobre 2026

**Correzioni**

- **Assistenza**: torna il pulsante blu «Nuova richiesta» (in Laboratorio «Ricevi un pezzo»). Lo stesso errore poteva
  nascondere il pulsante blu anche in altre pagine con più linguette.
- **F2** apre «Gestisci l'elenco» anche quando l'elenco delle scelte è già aperto.
- **Scadenze**: ogni scheda si apre sopra lo scadenzario e, chiusa, si resta nelle Scadenze con l'elenco aggiornato. Il
  preventivo da risentire si apre con un riassunto (stato, cliente, date e importi), «Cliente sentito» e «Apri il
  preventivo».
- **Listino**: «Stampa le etichette» è nel menu «Altro» della scheda della voce, insieme alle altre stampe.
- **Menu «Altro»**: tipi, categorie e modelli hanno il nome intero dell'elenco («Tipi di impianto», «Categorie del
  listino», «Modelli delle certificazioni»…); «Tipi di impianto» c'è anche in Assistenza e Manutenzioni.

## 1.165.0 · 26 ottobre 2026

**Novità**

- **Attività e ore del progetto**: il lavoro per preparare un'offerta (sopralluogo, disegni, calcoli) si segue con le
  attività del progetto e le loro ore, anche quando il cliente rifiuta. La scheda del progetto ha la parte «Attività e
  ore» con il totale; chi vede budget e consuntivo delle commesse vede anche il costo. La Previsione ha il riquadro
  «Costo delle offerte» per in corso, accettati e rifiutati; il kanban e gli accettati e rifiutati mostrano le ore.
  Un'attività sta in un progetto oppure in una commessa.
- **Materiale nella commessa**: la nuova linguetta mostra il materiale movimentato per la commessa, voce per voce: uscito,
  rientrato, netto e ancora in cantiere, con le matricole, le registrazioni di magazzino e i DDT. Solo quantità, mai
  prezzi: la vede anche chi lavora in campo.
- **Policy proposte per reparto**: Reception, Progettazione, Acquisti, Magazziniere, Amministrazione e Squadre in campo,
  più Commercialista e Sola consultazione. Si sommano (chi fa due lavori ne riceve due); i dati riservati ci sono solo
  dove sono il lavoro del reparto, gli altri si danno a mano. Le policy già create non cambiano.

**Correzioni**

- Lo scarico di magazzino di un DDT ricorda la sua commessa, e il materiale consegnato con i DDT arriva al consuntivo
  della commessa (anche per i DDT già emessi).
- Il magazzino non mostra il nome di una commessa riservata a chi non ne fa parte, e il netto degli ordini ai fornitori
  resta nascosto a chi non vede i costi.

**Dati dimostrativi**

- I dati dimostrativi e le immagini della documentazione usano solo luoghi inventati.

## 1.164.2 · 25 ottobre 2026

**Sicurezza**

- **Da fuori dalla rete dell'ufficio** un amministratore entra solo con la verifica in due passaggi attiva, e così chi la
  deve avere per una policy. La verifica si attiva solo dall'ufficio o dalla VPN: chi avesse rubato una password non può
  collegare il suo telefono.
- **Aggiornamento caricato a mano**: il server confronta l'impronta del setup con quella della stessa versione pubblicata
  su GitHub e installa solo il setup originale. Se non la può confrontare, chiede il codice scritto sul server nel file
  `update-code.txt`, che vale una volta.
- **Cartelle di rete** di backup, archivio e «Sfoglia» solo su computer della rete locale. La password salvata di un NAS
  vale solo per la sua cartella condivisa: se la cartella passa su un altro NAS va riscritta.
- **Indirizzo pubblico in HTTPS**: chi apre la piattaforma con quel nome ha i cookie «solo HTTPS», e il browser non torna
  più in chiaro.

**Correzioni**

- Il lettore di codici a barre con la fotocamera del telefono ora funziona anche quando la piattaforma è pubblicata in
  HTTPS.

## 1.164.1 · 25 ottobre 2026

**Revisione a tappeto di pannelli e pulsanti**

- **Quantità del materiale**: nello scarico dal magazzino, la quantità di un articolo con matricola è il numero delle
  matricole scritte, e ora il pannello lo dice. Sul telefono, nel consuntivo dell'assistenza, la matita e il cestino
  restano sempre a vista sulla destra. Nella scelta dal listino si legge la descrizione della voce.
- **Campi bloccati spiegati**: l'intervento registrato da un collega mostra un lucchetto con chi lo può correggere. Le
  voci del listino nel consuntivo, lo sconto senza prezzo di listino, il tipo di una pratica già aperta, l'impianto del
  monitoraggio senza cliente, l'aliquota IVA proposta, il piano del rapporto di manutenzione, gli allegati di una
  certificazione emessa e il nome utente dicono perché non si cambiano.
- **Un solo pulsante blu per schermata**: le azioni secondarie non sono più blu, e il pulsante blu segue la linguetta
  aperta. Tolti i doppioni: ogni comando sta in un posto solo, e le impostazioni sono in fondo al menu «Altro».
- **Allineamenti**: icone centrate nei pulsanti piccoli, barre degli elenchi tutte alla stessa altezza, linguette della
  scheda cliente tutte a vista, elenchi che non escono dalla pagina, pulsanti disattivati leggibili.
- **Telefono**: fascia in basso dei pannelli su due righe, linguette che non escono dallo schermo, pulsante tondo e
  avvisi nascosti con il menu aperto.
- **Linguette numerose**, come nella scheda cliente: se non ci stanno nemmeno con le sole icone, compaiono le frecce ‹ ›
  per scorrerle, e la linguetta aperta resta sempre in vista. Si usano anche con le frecce della tastiera.
- **Altri ritocchi**: i cestini sono grigi e diventano rossi al passaggio. Con due pannelli aperti, la maniglia per
  allargare è solo su quello in cima. Il colore «Predefinito» si vede anche con il tema scuro.
- **Sicurezza**: il testo tecnico di un errore del server lo vedono solo gli amministratori. Gli altri utenti leggono
  l'ora, per ritrovarlo nel registro; i messaggi scritti per chi usa il programma, come l'importazione annullata alla
  riga N, arrivano a tutti.
- **Correzioni**: il collegamento dallo storico prezzi di un produttore ai listini dei fornitori ora funziona. Una riga
  di materiale cambiata nel frattempo dal consuntivo non si perde più in silenzio.

## 1.164.0 · 25 ottobre 2026

**Progetti e commesse, con i nomi di chi li usa**

- Le **Trattative** ora si chiamano **Progetti**: sono i lavori da prendere presso un cliente, con le fasi primo
  contatto, sopralluogo, preventivo e trattativa. L'esito è **Accettato** o **Rifiutato**.
- **Progetti e commesse** ora si chiama **Commesse**: sono i lavori partiti. Usano i nomi nuovi anche la cartella in
  Documenti, i permessi, le notifiche, il registro attività, gli storici, la guida e la ricerca.
- Quando un progetto è **accettato**, il programma propone di **aprire la commessa**, nuova o già esistente dello
  stesso cliente. Il collegamento si vede sia nel progetto sia nella commessa. Il filtro **Senza commessa** mostra i
  progetti accettati ancora da avviare.
- Quando un **preventivo** è accettato, si sceglie se aprire la commessa, creare il progetto, collegarlo a uno che
  esiste già o non fare nulla. Nell'elenco dei preventivi, la colonna **Collegato a** e il suo filtro dicono a cosa è
  legato ciascuno.

**Commesse interne**

- Una commessa senza cliente è una **commessa interna**: un lavoro per l'azienda stessa. Nell'elenco si riconosce
  subito e ha il filtro **Interne**.

## 1.163.1 · 25 ottobre 2026

**Menu Magazzino più chiaro**

- Il gruppo **Magazzino** del menu ora contiene **Ordini fornitori**, **Listini fornitori**, **Listino aziendale** e
  **Magazzino**.
- **Listino** si chiama **Listino aziendale** e passa da Progettazione a Magazzino: sono i prezzi dell'azienda
  (prezzario, articoli di magazzino, prestazioni, manodopera), distinti dai listini dei fornitori.
- **Ordini ai fornitori** si chiama **Ordini fornitori**.
- **Prezzi da verificare** non è più una voce del menu: è la linguetta degli ordini fornitori. I preferiti e i
  collegamenti salvati portano ancora lì.

**Ritocchi**

- **Leggi codice** è un'icona accanto al filtro, nel Listino aziendale, nel Magazzino e nel nuovo movimento.
- La stella dei preferiti e il «?» accanto al titolo sono in asse con il titolo.
- Lo stato di commesse e richieste di assistenza nei suggerimenti è in italiano, come quello delle fatture nella stampa
  dell'elenco.

## 1.163.0 · 25 ottobre 2026

**I SAL delle commesse**

- Nella pagina della commessa c'è la linguetta **SAL**: l'ufficio tecnico scrive la **percentuale di avanzamento**
  raggiunta, la data e i lavori eseguiti, e vede subito quanto andrà da fatturare.
- Il SAL vale il **valore della commessa** (i preventivi accettati) per la percentuale, **meno quanto è già fatturato**
  (acconti e SAL precedenti, al netto delle note di credito); si calcola a oggi. Un SAL alla volta.
- In **Fatturazione → Da fatturare** c'è la parte **SAL delle commesse**: **Fattura** prepara la fattura con la riga
  «SAL n. … al …%», divisa tra le aliquote IVA come nei preventivi. Emessa la fattura, il SAL risulta fatturato.

## 1.162.0 · 24 ottobre 2026

**Fatturazione: emesse e ricevute in una pagina**

- Le linguette sono **Da fatturare** (la prima), **Emesse**, **DDT**, **Ricevute**, **Fattura elettronica**,
  **Crediti** e **Andamento**: le fatture dei fornitori stanno nella stessa pagina delle emesse, con la stessa
  intestazione. Ognuno vede le linguette che i suoi permessi gli aprono.
- **Da fatturare per origine**: in cima un riquadro per l'assistenza (le richieste chiuse con il consuntivo), i DDT e i
  preventivi accettati, con quanto aspetta; ogni cosa dice **da quando aspetta** (oltre 30 giorni in giallo). Dei
  preventivi si vede quanto **resta** da fatturare (al netto delle note di credito); se dal preventivo c'è già una
  fattura in bozza, c'è **Apri la bozza** e una seconda non si prepara. La stampa elenca tutto per origine.
- **Vendita al banco**: una fattura immediata per chi paga subito, con la merce che esce dal magazzino; si sceglie
  l'incasso (contanti, carta, bonifico, assegno) e **Emetti e incassa** la emette e la segna incassata. Niente
  scontrini.
- Gli incassi dicono **con che cosa** si è incassato (anche l'assegno); i contanti vanno in cassa nella contabilità.

**Incassi e pagamenti**

- Una pagina nuova in Amministrazione: le rate **da incassare** dai clienti e **da pagare** ai fornitori, prima le
  scadute, e le **prossime settimane** con quanto entra, quanto esce e la differenza. Si incassa e si paga da qui.

## 1.161.0 · 24 ottobre 2026

**I preferiti**

- **La stella** ☆ accanto al titolo di ogni pagina la mette tra i preferiti, con la linguetta che stai
  guardando (per esempio *Clienti · Gruppi*); su un preventivo aperto, quel preventivo.
- **La stella nelle schede**: nell'intestazione di un cliente, un fornitore, un progetto, un impianto, una pratica, una
  fattura, un ordine, una richiesta di assistenza e delle altre schede salvate.
- **Dove li ritrovi**: nel menu sotto *Il mio spazio → Preferiti* (i primi otto, poi *Tutti i preferiti*) e nel nuovo
  riquadro **Preferiti** della Home, a tessere.
- **Modifica**: dalla Home (o con il tasto destro sul menu) li rinomini, li metti in ordine e li togli.
- Fino a 30 per persona, **solo tuoi** e salvati sul server: li ritrovi su ogni computer e telefono. Una pagina che non
  puoi più aprire non compare.

## 1.160.0 · 24 ottobre 2026

**Il menu per reparti**

- Le pagine sono raccolte come in azienda: **Il mio spazio** (Home, Attività, Appunti, Rubrica, Password),
  **Anagrafiche** (Clienti, Fornitori, Produttori), **Azienda** (Assistenza, Reperibilità, Presenze, Mezzi,
  Attrezzature, Personale, Indicatori, Scadenze), **Progettazione** (Trattative, Preventivi, Progetti e commesse,
  Impianti, Certificazioni, Manutenzioni, Pratiche, Listino), **Magazzino** (Ordini ai fornitori, Prezzi da verificare,
  Listini fornitori, Magazzino), **Amministrazione** (Fatturazione, Fatture ricevute, Banca, Contabilità), poi
  Archivio, Strumenti e Sistema.
- Nomi più chiari: *Progetti e commesse*, *Ordini ai fornitori*, *Fatturazione* (prima Vendite), *Fatture ricevute*
  (prima Fatture dei fornitori); «La mia giornata» diventa **Il mio spazio**.
- **Prezzi da verificare** ha una voce sua nel Magazzino e apre direttamente la linguetta degli ordini.
- Le sezioni delle impostazioni, le aree del cestino, la ricerca e la guida seguono i nomi nuovi. Le sezioni spente,
  i permessi e i collegamenti salvati restano come prima.

## 1.159.0 · 24 ottobre 2026

Comprende anche le novità delle versioni dalla 1.151.1 alla 1.158.2.

**Importi e conti a prova di errore**

- **Un solo modo di leggere i numeri**, in tutte le pagine e sul server: l'ultimo punto o virgola che scrivi è quello
  dei decimali, quelli prima separano le migliaia. *1.125* e *1,125* valgono 1,125; *1.125.65*, *1,125.65* e
  *1.125,65* valgono 1.125,65. Lo zero davanti fa da «zero virgola»: *01*, *010* e *0,10* valgono 0,10. Il segno si
  scrive davanti, in fondo o tra parentesi; il simbolo € si può scrivere o no.
- **Mai un valore sbagliato preso per buono**: quello che non ha un senso unico si rifiuta con il campo rosso e la
  spiegazione sotto, invece di essere indovinato. *1.000.000* chiede di scrivere i decimali (un milione o mille?), le
  migliaia vanno a gruppi di tre cifre, e un importo con tre decimali non si arrotonda da solo.
- **Conti esatti** su righe, sconti in cascata, IVA e totali, con l'arrotondamento commerciale al centesimo come nella
  fattura elettronica: lo schermo e il documento salvato danno sempre lo stesso totale.
- **Importi sempre con i decimali** (*1.250,00 €*): un valore copiato dallo schermo e incollato in un campo vale lo
  stesso.
- **Corretti**: uno sconto scritto male nei preventivi valeva «nessuno sconto»; gli importi delle regole dei costi
  dell'assistenza scritti con la virgola diventavano 0; nei documenti di magazzino «1.5» era letto come quindici; lo
  sconto del 100% era accettato negli acquisti e poi rifiutato al salvataggio; l'aliquota IVA «04» era letta come 0,4%;
  la compensazione di una nota di credito del fornitore con un importo scritto male usava tutto il disponibile; fido e
  tasso di mora del recupero crediti scritti male diventavano 0.

**Presenze e attività sul campo con il bot di Telegram**

- **Nuova sezione Presenze**: il dipendente collega la sua chat con un codice (o con la chat già collegata alle
  notifiche) e dal bot inizia e chiude le attività con la posizione, sceglie il cantiere tra i clienti vicini o un
  lavoro generico, e riceve il riepilogo della giornata.
- **Chiusura guidata in una sola scheda della chat**: tipo di attività, pranzo, cena e pernotto in trasferta, mezzo
  (con quello abituale proposto), alla guida o passeggero, reperibilità (anche automatica di notte, nei fine settimana
  e nei festivi), pause quando la giornata è lunga; ogni domanda con Indietro e Annulla.
- **Viaggio stimato** dalle due posizioni con la velocità che cresce con la distanza e il dislivello del percorso,
  sempre dentro la durata dell'attività; quando la stima non torna l'attività è segnata «viaggio da verificare».
- **Ferie, permessi e malattia**: richieste dal bot o dalla pagina, da approvare o valide subito, con l'esito su
  Telegram; nella Giornata chi è assente.
- **Menu del bot a numeri** secondo i permessi della persona: riapri o elimina l'attività, chi c'è adesso, nuovo
  cantiere (cliente nuovo o sede nuova, dalla posizione o da un indirizzo), informazioni. Frasi variate, saluto non
  ripetuto a ogni messaggio, auguri nei festivi.
- **Pagina Presenze** con Giornata (tutto il personale e il suo stato), Periodo (totali, pasti, km per mezzo,
  reperibilità) e Ferie e permessi; correzioni con lo storico, aggiunte dall'ufficio, «Da sistemare», ricalcolo delle
  ore con le regole di adesso, giornata contabile per i turni a cavallo della mezzanotte.

**Più persone sulla stessa scheda**

- In tutte le schede la fascia in alto dice chi altro l'ha aperta o la sta modificando; mentre un collega modifica, la
  scheda è in sola lettura (con «Modifica comunque»); quando salva, la tua si aggiorna da sola.
- Se due persone salvano la stessa scheda, la seconda vede che cosa ha cambiato l'altra e sceglie se ricaricare o
  salvare le sue modifiche. Lo stesso controllo vale per le eliminazioni.
- Le pagine con dati condivisi (Clienti, Fornitori, Indicatori, Utenti, Gruppi, Policy, Privacy) mostrano «Ci sono
  dati nuovi» con Aggiorna quando un collega cambia qualcosa.

**Più facile da usare**

- **Il pulsante blu segue la linguetta**: crea quello che la linguetta mostra. In Assistenza → Laboratorio *Ricevi un
  pezzo*, in Magazzino *Nuovo magazzino*, *Nuovo inventario* e *Crea gli ordini*, in Contabilità *Nuovo cespite* e
  *Nuovo conto*, in Banca *Nuova distinta*, *Nuovo mandato* e *Nuovo conto*. Esporta e Importa stanno sempre in «Altro».
- **Modelli e tipi fuori dal lavoro di ogni giorno**: Modelli di progetto, Modelli di preventivo, Tipi di pratica e
  Modelli della voce da testo non sono più linguette: si aprono da «Altro» in un elenco nel pannello a destra, con
  «Nuovo…», importazione, esportazione e quelli proposti.
- **Un solo menu nella fascia in basso dei pannelli**: nelle schede dell'assistenza, della rubrica e delle condivisioni
  c'erano due «⋯»; ora le azioni sono tutte in «Altro».
- **Nuovo preventivo da questo modello** sceglie già il modello, con la sua serie.

**Moduli e pagine**

- **Nome e Cognome propongono le persone già in archivio** (utenti, personale, clienti, rubrica): sceglierne una
  riempie i campi vuoti e collega le schede.
- **Impostazioni con il Salva per riquadro**: ogni riquadro modificato prende il bordo blu e in fondo Annulla e Salva;
  cambiando pagina la conferma dice quali riquadri non sono salvati.
- **Modifiche non salvate**: l'avviso alla chiusura c'è ora anche nei pannelli dei preventivi (impostazioni comprese),
  del recupero crediti, delle fatture dei fornitori, dei modelli di stampa, del cambio di stato dell'assistenza, delle
  notifiche del profilo e nelle informative della privacy.
- **«Disabilita account»** dal menu della riga degli utenti chiede conferma.
- **Avvisi uniformi**: tutte le spiegazioni delle pagine e delle finestre sono riquadri azzurri con l'icona «i».
- **Messaggi delle operazioni** di nuovo in alto a destra, con la × più visibile.
- **Esempi generici** nella guida, nei suggerimenti dei campi, nelle anteprime di stampa e nei messaggi del bot.
- **Le mappe** non passano più sopra pannelli e finestre; nell'**Archivio di rete** un errore lungo va a capo invece di
  allargare la pagina.

## 1.151.0 · 21 ottobre 2026

- **Il genere dai nomi impara dalle tue schede**: un nome a cui hai dato il genere una volta (a mano o con
  genderize.io) viene proposto subito le volte dopo, senza chiedere niente fuori e anche con genderize.io spento: «Proposto
  come le altre 3 schede con il nome Andrea». Se le schede non sono d'accordo vale la maggioranza (almeno 3 su 4); il
  codice fiscale conta più di tutto.
- **Genere compilato da solo**: salvando o importando un cliente, una scheda del personale o un utente senza genere, il
  genere si compila dal codice fiscale o dalle altre schede con lo stesso nome. Un nome che nessuna scheda conosce resta
  vuoto.
- **Sistema i generi** (Impostazioni → Servizi esterni): mostra i generi vuoti da compilare e quelli da correggere,
  perché diversi dal codice fiscale o in minoranza netta (tre Andrea maschi e uno femmina: la scheda femmina diventa
  maschio). Togli la spunta a quelle da lasciare e premi Sistema; oppure accendi **Sistema i generi da solo ogni notte**.
- **Codice fiscale**: la spunta verde o l'avviso rosso stanno dentro il campo, come per email e telefono (anche partita
  IVA, codice SDI e IBAN). Scrivendo il codice fiscale, o aprendo una scheda nuova con il codice già messo (per esempio
  la scheda del personale creata da Utenti), data, genere e **luogo di nascita** mancanti si compilano da soli.
- **Data di nascita**: l'icona del calendario non scende più sotto il campo quando accanto compare il suggerimento sul
  genere.
- **Personale e Utenti**: contatti e indirizzi in due linguette, **Contatti** e **Indirizzi** con la mappa, come nei
  clienti e nella rubrica.
- **Indirizzi**: l'avviso su come mettere gli indirizzi sulla mappa è un riquadro azzurro con l'icona «i», come gli
  altri avvisi della piattaforma.
- **Privacy**: i pulsanti di ogni linguetta stanno in alto a destra come nelle altre pagine (Salva le informative, Nuovo
  trattamento, Nuova richiesta, Registra una violazione, Nuovo responsabile) e le stampe in «Altro»; le spiegazioni sono
  riquadri azzurri. Nella tabella delle persone autorizzate «Stampa la lettera» e «Consegnata oggi» non escono più dalla
  tabella.

## 1.150.4 · 20 ottobre 2026

- **I messaggi non coprono più i pulsanti**: i messaggi con l'esito delle operazioni («Preventivo salvato», «Fattura
  emessa»…) ora sono una striscia colorata in basso, larga quanto la pagina, con l'icona davanti, come gli avvisi delle
  pagine (verde se è andata bene, azzurro per un'informazione, giallo per un'attenzione, rosso per un errore). Prima
  stavano in alto a destra, proprio sopra Salva, Invia e la × dei pannelli. Con un pannello aperto la striscia si ferma
  accanto al pannello, oppure, se il pannello è largo, va dentro il pannello sopra Annulla e Salva; sul telefono resta
  sopra il pulsante tondo e sopra gli avvisi. Un pulsante come «Annulla» dopo aver messo qualcosa nel cestino ora sta
  sulla stessa riga, a destra.
- **Pagine più veloci ad aprirsi**: l'app salvata sul dispositivo (per lavorare anche senza rete) cercava ogni file in
  un modo che in Chrome costava circa un secondo a file, così una pagina aperta la prima volta, o dopo aver ricaricato,
  poteva aspettare diversi secondi su «Caricamento…». Ora i file salvati si trovano subito.
- Le notifiche della campanella non cambiano: restano nel loro pannello dalla campanella (e, se le hai scelte, per
  email e su Telegram); gli avvisi di sistema (password da cambiare, aggiornamento) restano in basso a destra, e la
  striscia si mette sopra di loro.

## 1.150.2 · 20 ottobre 2026

- **Fattura dal preventivo con la merce già consegnata**: se parte del materiale è uscito con dei DDT non ancora fatturati,
  la finestra «Fattura dal preventivo» li elenca (già spuntati quelli della stessa commessa o dello stesso preventivo).
  La fattura delle righe o del saldo li richiama e diventa differita, con il riferimento ai DDT nella fattura
  elettronica, e i DDT escono da «Da fatturare». Prima restavano da fatturare e si rischiava di fatturarli due volte.

## 1.150.1 · 20 ottobre 2026

**Più robusta nei casi peggiori** (prove di spegnimenti a metà, disco pieno, backup rovinati, file ostili):
- **Ripristino interrotto**: se la corrente salta o il server si ferma mentre si applica un ripristino, al riavvio riprende
  da dove era arrivato. Prima, in un momento preciso, il server poteva ripartire vuoto (i dati restavano nella cartella
  di recupero, ma sembravano spariti).
- **Backup interrotti**: il file a metà lasciato da un backup interrotto (grande quanto un backup) si toglie da solo al
  backup successivo, dopo qualche ora.
- **Disco pieno**: un messaggio chiaro, «il disco del server è pieno… i dati salvati finora sono al sicuro», invece
  dell'errore tecnico; liberato lo spazio si riprende senza riavviare.
- **Storico delle vendite**: un'importazione interrotta a metà non lascia più una bozza in giro; ripetendola, le fatture
  già entrate si riconoscono e si aggiungono le altre.

**Correzioni trovate usando la piattaforma come un ufficio vero:**
- Uscendo da un preventivo inviato, accettato o rifiutato compariva «Modifiche non salvate» anche senza aver toccato
  niente.
- «Aggiungi dal listino» nei preventivi: descrizione e codice di nuovo su due righe e il pulsante «Aggiungi» sempre in
  vista (prima la tabella usciva dalla finestra).
- Ordini, richieste d'offerta, DDT e fatture: con la scheda stretta il menu «Altro» non ripete più la stessa azione due
  volte («Invia» e «Invia…», «Emetti» ed «Emetti»).
- Fattura dal preventivo: la percentuale dell'acconto compare solo scegliendo «Acconto».
- Scheda del cliente: l'avviso sulle coordinate degli indirizzi non compare più quando gli indirizzi non ci sono.
- Matricole: «1 pezzo», non «1 pezzi».

## 1.150.0 · 20 ottobre 2026

**Importare ed esportare, terza parte: i documenti con le righe.** Un foglio con una riga per ogni riga del documento e
i dati del documento ripetuti (oppure scritti solo nella prima): le righe con lo stesso numero fanno un documento.
- **Preventivi**: esportati e importati con capitoli, voci, note e subtotali; lo stato scritto nel file (inviato,
  accettato, rifiutato, annullato) si segna con la data del preventivo.
- **Acquisti**: ordini ai fornitori e richieste d'offerta. Si importano in bozza, e le righe con il codice di una voce
  del listino si collegano alla voce, così all'arrivo la merce entra in magazzino.
- **Vendite**: fatture, note di credito e DDT si esportano con le righe.

**Lo storico delle fatture**: le fatture e le note di credito già emesse con un altro programma entrano con il loro
numero e la loro data, dai file delle fatture elettroniche (XML, P7M e ZIP, come quelli del cassetto fiscale o
dell'intermediario) oppure da un foglio. Non si rimandano allo SDI e non toccano il magazzino; i clienti che mancano si
aggiungono con i dati della fattura; si possono segnare già incassate; la numerazione dell'anno prosegue dopo l'ultima
fattura importata.

Nella release anche i dati dimostrativi aggiornati alla 1.150.0.

## 1.149.1 · 20 ottobre 2026

- **Setup, scelta delle opzioni**: «Apri la porta nel Firewall di Windows» ora si spunta anche da sola; prima si
  accendeva solo spuntando «anche per le reti Pubbliche». Allo stesso modo, togliere «Icona di stato» non spegne più
  «Installa come servizio di Windows».

## 1.149.0 · 20 ottobre 2026

**Importare ed esportare, seconda parte: il lavoro di tutti i giorni.** Le stesse finestre «Importa» ed «Esporta» della
1.148.0 (tutti i fogli del file, modello Excel da compilare, import diretto, scelta delle colonne) arrivano in:
- **Impianti**: cliente, nome, tipo, sede, stato, data di installazione e Leggimi.
- **Manutenzioni**: il piano, con ogni quanto (in mesi o «semestrale», «annuale»…), prossima scadenza, controlli e
  contratto.
- **Progetti** e **attività**: codice, cliente, responsabile o assegnatari, stato, priorità, date, ore, voci da
  spuntare.
- **Scadenze dell'azienda**: certificazioni, polizze, contributi, con ogni quanto si ripetono e il preavviso.
- **Reperibilità**: i turni, con giorno e ora di inizio e fine.
- **Trattative**: un cliente che non è in anagrafica diventa il potenziale cliente, con telefono ed email.
- **Giacenze del magazzino**: le quantità di un foglio entrano come giacenza iniziale (un carico solo) oppure in un
  inventario da controllare e chiudere; l'export ha una colonna per ogni magazzino e furgone.

**Calendario (.ics)**: scadenze, manutenzioni, progetti, attività, turni di reperibilità e prossimi passi delle
trattative si esportano anche come calendario, da aprire in Outlook, Google Calendar o sul telefono.

**Collegamenti nelle importazioni**: il cliente, l'impianto, il progetto o la persona di una riga si riconoscono dal
codice, dalla partita IVA, dal codice fiscale o dal nome (anche senza la forma societaria). Quello che non si trova non
ferma la riga: finisce nelle note, «Da controllare».

Nella release anche i dati dimostrativi aggiornati alla 1.149.0.

## 1.148.0 · 20 ottobre 2026

**Importare ed esportare, uguale dappertutto** (prima parte: anagrafiche e listini). Le finestre «Importa» ed
«Esporta» di clienti e fornitori, rubrica, listino, listini dei fornitori, produttori, personale, mezzi e attrezzature e
monitoraggio funzionano ora allo stesso modo, e quello che esce si reimporta così com'è.
- **Qualsiasi foglio**: Excel, CSV o testo, letto come una tabella di database (la prima riga ha i nomi dei campi,
  sotto una scheda per riga). Le colonne con un nome noto si abbinano da sole, le altre si scelgono o le propone
  l'assistente AI.
- **Tutti i fogli del file**: un Excel con Foglio1, Foglio2, Foglio3… li mostra tutti, con le righe e le colonne
  riconosciute; si spuntano quelli da importare, anche più d'uno insieme. Nell'anteprima ogni riga dice da quale foglio
  e da quale riga viene.
- **Modello Excel da compilare** in ogni importazione: la riga dei campi già scritta e un foglio di istruzioni con i
  valori possibili e un esempio. Un foglio fatto con il modello, o esportato dalla piattaforma, salta la scelta delle
  colonne e va dritto all'anteprima.
- **La prima riga contiene già dei dati**: per i fogli senza la riga dei nomi (il programma se ne accorge da solo).
- **Esporta** apre una finestra unica: il formato, che cosa esportare (le schede scelte, quelle mostrate con i filtri
  o tutte) e le colonne. Le scelte restano per la volta dopo.
- **Clienti e fornitori**: export in Excel e in **vCard** per il telefono, Outlook e Google Contatti (anche i referenti,
  ognuno come contatto); la colonna «P.IVA/C.F.» dei gestionali si divide da sola tra partita IVA e codice fiscale; un
  CSV con colonne dai nomi sconosciuti passa sempre dalla scelta delle colonne, così non si perde niente.
- **Rubrica**: si importa anche da un foglio Excel o CSV qualunque e si esporta anche in Excel e CSV.
- **Listino e listini dei fornitori in METEL**: il listino al pubblico con la sigla dell'azienda, per un cliente o un
  altro gestionale, e i listini dei fornitori come li dà il produttore (con le famiglie di sconto).
- Guida utente: nuovo paragrafo *Importare ed esportare* (capitolo L'interfaccia) e i capitoli delle pagine aggiornati.

Nella release anche i dati dimostrativi aggiornati alla 1.148.0.

## 1.147.0 · 19 ottobre 2026

**Indicatori** (Azienda → Indicatori). L'andamento dell'azienda, dei reparti e, se si vuole, delle singole persone,
mese per mese: pezzi prodotti, rilavorazioni, ore, interventi chiusi nei tempi, preventivi accettati, fatturato,
crediti scaduti, persone in forza o qualunque altro numero si voglia seguire.
- **Misure**: quelle che il programma conta da solo (progetti, ore, assistenza, manutenzioni, preventivi, vendite,
  crediti, contabilità, personale) e quelle che si inseriscono a mano, anche importandole da Excel o CSV, con chi deve
  inserirle e il promemoria.
- **Indicatori**: si costruiscono dalle misure (per esempio rilavorazioni ÷ pezzi × 100), per mese, trimestre o anno,
  con obiettivo e soglia d'allarme. Il cruscotto li mostra con il grafico, il confronto con l'anno prima e il colore
  dello stato; la tabella li mette a confronto periodo per periodo. Quando un indicatore passa la soglia arriva un
  avviso a chi si è scelto.
- **Reparti e responsabili**: ogni responsabile vede il proprio reparto e le sue persone, senza bisogno di permessi.
- **Persone** (facoltativo): indicatori personali, valutazioni con voci a scelta, note dei colloqui e riepilogo da
  stampare e firmare, anche nella nuova linguetta *Indicatori* della scheda del personale. Si può lasciare che ognuno
  veda i propri.
- **Premi di fine anno** (facoltativo): fondo fisso o percentuale dell'utile, tre parti (azienda, reparto, persona) con
  i loro pesi, fasce, calcolo in proporzione per chi è entrato o uscito durante l'anno e forme del premio a scelta per
  persona. Tutti i nomi (del piano, delle parti, delle fasce, delle forme come «Welfare») si cambiano liberamente.
- **Modelli pronti** per produzione, squadre sul campo e ufficio, e configurazione da esportare e importare.
- **Periodi chiusi**: un mese chiuso conserva valori e obiettivi di allora, anche se poi si cambiano le formule.
- Nuovo gruppo di permessi *Indicatori*; il modulo è una sezione che si può spegnere in *Impostazioni → Sezioni*.

**La guida segue le sezioni**: i capitoli delle sezioni spente non compaiono più nella guida, nella sua ricerca e nelle
risposte dell'assistente AI.

**Dati dimostrativi nella release**: insieme al setup c'è `BlackHoleWorkspaces-demo-1.147.0.bhbak`, un backup con
un'azienda inventata e tutti i moduli pieni (Indicatori e Rubrica compresi) per provare la piattaforma su un PC di
prova; istruzioni nel README e in `BlackHoleWorkspaces-demo-LEGGIMI.txt`. Da ora ogni versione ha il suo.

## 1.146.1 · 19 ottobre 2026

- **Possibili doppioni anche nelle Password**: creando una voce, se tra quelle che vedi c'è già lo stesso utente (o la
  stessa email) sullo stesso sito o nello stesso «Dove si usa», compare l'avviso con il link alla voce e prima di
  salvare viene chiesta conferma. Lo stesso sito con un altro utente, o un nome simile, compaiono solo come
  informazione. Le password non si confrontano mai.
- **Guida utente**: nuovo paragrafo *Avviso dei possibili doppioni* (capitolo L'interfaccia), con la tabella di che
  cosa si controlla in ogni scheda; l'avviso ha la sua icona di aiuto con il rimando alla guida.

## 1.146.0 · 19 ottobre 2026

**Avviso dei possibili doppioni.** Mentre si compila una scheda, il programma controlla se c'è già: scrivendo
«Rossi srl» compare subito che in archivio c'è «Rossi S.r.l.», con il link per aprirla.
- **Possibile doppione** (avviso arancione): stesso nome, anche scritto con maiuscole, punteggiatura o forma societaria
  diverse, oppure stesso codice che identifica la scheda (partita IVA, codice fiscale, targa, matricola, codice
  dell'articolo, codice a barre, email…). Creando la scheda, il programma chiede conferma prima di salvarla.
- **Schede simili** (avviso azzurro): nomi che si somigliano, per esempio «Rossi Mario S.r.l.» e «Rossi». È solo
  un'informazione.
- **Dove**: clienti e fornitori, rubrica, listino, produttori, mezzi e attrezzature, personale, impianti (dello stesso
  cliente), progetti e utenti.

## 1.145.1 · 19 ottobre 2026

Altre correzioni di sicurezza, dal terzo giro del controllo del codice. Si consiglia di aggiornare.
- **Programmi e pacchetti nei documenti e nei link**: la verifica della firma usa solo i certificati già presenti sul
  server, senza scaricarne altri da indirizzi scritti nel file; la scheda di un programma si ricorda e non si rifà a
  ogni apertura.
- **Anteprime con LibreOffice**: i collegamenti contenuti nei documenti (immagini, sezioni o oggetti presi da indirizzi
  web, cartelle di rete o file del server) non si aprono più e le macro restano disattivate. Se una conversione non
  riesce, il messaggio non mostra più dettagli del server.
- **Posta in uscita**: come per la PEC, cambiando server, porta, sicurezza o nome utente va scritta di nuovo la
  password.

## 1.145.0 · 19 ottobre 2026

Altre correzioni di sicurezza, dal secondo giro del controllo del codice. Si consiglia di aggiornare.
- **Contatti privati e progetti riservati**: non si possono più usare scegliendoli per numero in vendite, acquisti,
  gestione crediti, magazzino e monitoraggio da chi non li vede. Le bozze già fatte si modificano come prima; nel
  monitoraggio il cliente di un controllo si mostra come *Contatto riservato* a chi non lo vede.
- **Sintesi vocale**: gli audio di un cliente eliminato per sempre restano visibili solo agli amministratori.
- **Attività dei progetti riservati**: chi esce da un gruppo (o perde il permesso di vedere i progetti) non vede più
  la cartella delle attività del progetto.
- **Archivio di rete**: i file si aprono solo se sono davvero dentro la cartella dell'archivio, senza seguire
  collegamenti. Corretta la ricerca con parole di una o due lettere, che non trovava nulla.
- **PEC dello SDI**: cambiando server o nome utente della casella va scritta di nuovo la password.
- **Link di condivisione e anteprime**: limiti sugli archivi ZIP scaricati da un link (numero di file, dimensione e
  download insieme: la pagina spiega il motivo) e sui caricamenti in corso; le conversioni di disegni DWG e documenti
  Office che non riescono non si ripetono di continuo; la lettura del testo dei documenti e l'anteprima degli archivi
  ZIP hanno limiti di tempo e di dimensione.
- **Vendite e fatture dei fornitori**: i permessi si controllano prima di leggere i file caricati.

## 1.144.0 · 18 ottobre 2026

Correzioni di sicurezza, da un controllo del codice. Si consiglia di aggiornare.
- **Configurazione iniziale con un codice**: per creare il primo amministratore dal browser serve il codice del file
  `setup-code.txt` nella cartella dei dati, leggibile solo dagli amministratori del server. Aprendo la piattaforma
  dall'installazione o dall'icona del server il codice è già scritto. Le installazioni esistenti non cambiano.
- **Link di condivisione**: non mostrano più le cartelle con un permesso speciale (come i *Listini* dei produttori),
  che si condividono solo con un link fatto apposta su di loro. Il link di un impianto con i documenti lo crea solo chi
  vede la cartella dell'impianto. I file caricati con un link rispettano i limiti anche quando il programma che li manda
  non ne dichiara la dimensione.
- **Anteprima dei fogli di calcolo**: il testo formattato di un file si mostra come testo.
- **Dati riservati dei clienti**: IBAN, codice SDI e banche non si trovano più con la ricerca generale e nei
  suggerimenti da chi non li vede nella scheda. La ricerca nei documenti non usa più i nomi dei clienti che non si
  vedono.
- **PEC dello SDI**: si leggono solo i messaggi certificati dal gestore con lo SDI come mittente. Se usi l'invio con
  la PEC, dopo l'aggiornamento controlla che le ricevute continuino ad arrivare: i messaggi scartati restano non letti
  nella casella.
- **Preventivi**: l'indirizzo del link online lo vede solo chi compila i preventivi; riportando un preventivo in bozza
  il link si spegne e al nuovo invio se ne crea uno nuovo.
- **Recupero della password**: il limite di 3 email all'ora per account ora funziona.
- **Aggiornamento e motori dal browser**: più controlli che la richiesta arrivi davvero dalla rete locale.
- **Immagini da un indirizzo web**: rifiutati anche gli indirizzi IPv6 della rete interna.

## 1.143.7 · 18 ottobre 2026

- Il **«?»** accanto ai nomi dei campi non si illumina più passando con il mouse su tutta la riga: risponde solo
  sull'icona.
- **Crediti**: con più clienti scelti, il tasto destro su uno di loro propone *Manda N lettere* per tutti.

## 1.143.6 · 18 ottobre 2026

- **Filtri uguali in tutti gli elenchi**: accanto alla ricerca l'icona dell'imbuto apre al centro dello schermo la
  finestra con tutti i filtri; sull'icona il numero di quelli attivi, e sotto la barra le loro etichette con la × per
  toglierli (o *Togli tutti*). La barra resta su una riga. *Filtri…* anche nel menu di una riga.
- **Ordinamento delle schede** con un'icona e il suo menu (colonna e verso), anche sul telefono.
- **Più righe scelte**: il tasto destro (o ⋯) su una di esse mostra le azioni della scelta e vale per tutte; prima, per
  esempio in Documenti, eliminava solo quella cliccata.
- **Documenti** come gli altri elenchi: *Scegli più righe* a sinistra, *Elenco | Griglia* a destra.

## 1.143.5 · 18 ottobre 2026

- **Tipi e categorie senza chiudere la scheda**: nella scelta del tipo o della categoria (impianti, progetti, clienti,
  documenti, password) ci sono *Nuovo tipo…* / *Nuova categoria…*, che la crea e la sceglie, e *Gestisci l'elenco…*;
  anche con **F2** sulla scelta.
- **Rubrica a più righe**: con *Scegli più righe* si aggiungono o tolgono dai preferiti, si esportano e si spostano nel
  cestino tanti contatti insieme; nel cestino si ripristinano o si eliminano.
- **Impianti**: la cartella in Documenti si chiama come il tipo (*Antintrusione*), il nome dell'impianto resta una
  descrizione; la linguetta Documenti mostra il percorso vero della cartella. Il modello di partenza dell'antintrusione
  non crea più una cartella con il nome di una marca.
- **Cliente dalla Rubrica**: la scheda nasce normale, non più privata (la cartella in Documenti non è riservata).
- **Primi passi** in basso a sinistra, accanto al menu: una linguetta che sale col mouse sopra, e il riquadro che sale
  dal bordo.
- **Elenco/Schede** segnato già all'apertura degli elenchi; in Attività resta solo il selettore della pagina.
- Il **«?»** di un campo si apre solo sull'icona, non su tutta la riga; riga della Privacy del cliente allineata.

## 1.143.4 · 18 ottobre 2026

- **Pannello dell'assistente in ordine**: la modalità e *Nuova conversazione* sono sopra, il campo per scrivere è largo
  con *Invia* accanto e l'indicazione sotto, sul computer e sul telefono. Lo stesso in *Chiedi al documento*.

## 1.143.3 · 18 ottobre 2026

- **Rete locale a più righe**: con *Scegli più righe* si segnano tanti dispositivi insieme come conosciuti, ignorati o
  da eliminare. I conosciuti hanno la spunta verde accanto al nome, i nuovi la pastiglia *Nuovo*, e c'è il filtro
  *Conosciuti*.
- **Campi con la loro icona**: ogni campo che fa qualcosa (sito, indirizzo IP o nome di rete, MAC, coordinate, codice
  fiscale, partita IVA, importi, etichette…) ha la sua icona a destra e si distingue dai campi liberi; la spunta del
  controllo sta accanto all'icona, non sopra.
- **Etichette**: icona, aiuto che spiega come si aggiungono e si tolgono, un solo bordo quando il campo è attivo.
- **Calendario sul telefono**: *Copia l'indirizzo* lo ricopia quando serve; gli indirizzi creati prima vanno rifatti
  una volta.
- **Pagina di accesso rivista**: titolo fermo con gli errori, pulsanti alti quanto i campi, marchio uguale a tutte le
  larghezze.

## 1.143.2 · 18 ottobre 2026

- **Menu del telefono che restano aperti**: il menu che sale dal basso non sparisce più quando lo si tocca o trascina;
  se le voci sono tante scorrono dentro il menu, e si chiude con un tocco fuori o trascinandolo in giù (basta un gesto
  veloce). La pagina sotto resta ferma.
- **Scorrimento che non passa alla pagina**: arrivati in fondo al menu laterale, a un pannello, a una finestra o a un
  menu, la pagina principale non scorre più insieme.
- **Barra in alto del telefono più leggera**: restano menu, ricerca, notifiche, chat e profilo; assistente AI, radio e
  tema sono nel menu del profilo (la radio resta in barra mentre suona).

## 1.143.1 · 18 ottobre 2026

- **Testi incollati senza sorprese**: i caratteri che non si vedono e arrivano copiando da PDF, Word, pagine web o email
  (spazi di larghezza zero, segni di controllo, spazi «non separabili») si tolgono da soli al salvataggio, così ricerca
  e controlli trovano il testo anche incollato. Tabulazioni e a capo restano; password e note riservate restano come
  sono.
- **Testi lunghi su più righe** (una tabella copiata da Excel, un testo incollato dalla tastiera del telefono) entrano
  subito nelle descrizioni e nelle note: prima, con qualche centinaio di righe, la pagina poteva restare ferma per minuti.
- **Troppi dati**: un testo incollato enorme ferma il salvataggio con un messaggio che dice quanto pesa e cosa fare
  (accorciarlo o allegarlo come file), invece di «Server non raggiungibile» e della barra «Senza rete».
- **Fattura elettronica**: le virgolette tipografiche diventano quelle semplici (prima diventavano «?»), le lettere con
  segni che non ci sono in italiano tornano alla lettera di base (Dvořák → Dvorák), emoji e simboli si tolgono.
- Messaggi in italiano, con il nome del campo, quando un dato non si riesce a leggere.

## 1.143.0 · 17 ottobre 2026

- **Rubrica**, una pagina nuova in *La mia giornata*: i contatti che non sono clienti né fornitori (parenti, amici,
  tecnici di fiducia, numeri utili), personali oppure condivisi con colleghi, gruppi o tutti, con preferiti, cestino,
  foto o icona. Si importano dal telefono (vCard di iPhone e Android, CSV di Google Contatti e di Outlook) con
  l'anteprima, i doppioni riconosciuti e le foto, e si esportano in vCard.
- **Dalla rubrica ai clienti**: scrivendo un nome nei campi Cliente e Fornitore (preventivi, trattative, assistenza,
  attività, progetti, documenti, vendite, acquisti, pratiche) compaiono anche i contatti della rubrica; sceglierne uno
  apre la scheda cliente già compilata, che resta collegata al contatto.
- **Avviso di accesso**: un'email o un messaggio Telegram quando qualcuno entra con il tuo account, a ogni accesso o
  solo da un browser nuovo (*Profilo → Notifiche*).
- Indirizzi degli utenti e del personale con le coordinate e la mappa; **Genera** su ogni campo di una password nuova.
- **Elenchi tutti uguali**: *Scegli più righe* in alto a sinistra, il conteggio («3 di 7 contatti») in basso a sinistra,
  le indicazioni in basso a destra, e il menu della riga (tasto destro o ⋯) in ogni elenco; contatori sempre con il
  numero, anche 0, su fondo colorato.
- Interfaccia rifinita: notifiche sotto la barra in alto con il colore del tipo, altezze uniformi, barre con molti
  filtri su due righe; movimento rivisto, con dissolvenze anche quando il sistema chiede di ridurre le animazioni,
  pulsanti che rispondono alla pressione e menu che nascono dal pulsante che li apre.

## 1.142.0 · 17 ottobre 2026

- **Strumenti di rete**, una pagina nuova in *Strumenti*: diagnostica fatta dal server (ping in serie con perdita e
  jitter, traceroute con i nomi dei router, DNS con tutti i record e il server che scegli, WHOIS con RDAP, porte aperte
  con quello che dicono i servizi), il traffico delle schede di rete del server con l'andamento degli ultimi minuti e le
  **prove della connessione** (latenza, jitter e perdita verso il gateway e internet, DNS, download e upload), a mano o
  da sole ogni tante ore, con la storia e una nota che dice per che cosa basta la connessione.
- **Rete locale più ricca**, con le idee di WhoIs Pro: sistema operativo probabile dal TTL, indirizzi IPv6, porte UDP
  (DNS, orario NTP, SNMP con la descrizione del dispositivo, UPnP), che cosa dicono i servizi sulle porte aperte
  (programma e versione, certificato) e la storia delle porte aperte e chiuse, con l'avviso facoltativo delle porte
  nuove. L'elenco dei produttori si aggiorna da solo dall'IEEE alla prima scansione, se non ne è mai stato caricato uno.
- **Monitoraggio**: i ping mandano più pacchetti per controllo e misurano perdita e jitter (anche nell'andamento, con il
  grafico dei ping persi); un controllo diventa **rallentato** (pallino giallo) quando risponde oltre una soglia di tempo
  o di perdita; *Diagnostica* nella scheda apre il traceroute verso il dispositivo.
- **Tutti gli elenchi anche a schede**: con *Elenco | Schede* nella barra ogni voce si vede per intero in una scheda
  larga, con *Ordina per*; la scelta resta per ogni elenco.
- Barre di avanzamento nuove, piene e con un riflesso che scorre; negli elenchi lunghi frecce, Pag su/giù, Home e Fine
  fanno scorrere l'elenco.

## 1.141.2 · 16 ottobre 2026

- L'avviso di licenza è anche dentro il programma, in italiano e in inglese: nelle informazioni del file, in
  `AVVISO-LICENZA.txt` accanto all'eseguibile e in testa ai file dell'interfaccia. Ricorda che BlackHole Workspaces è
  gratuito ma non open source, anche a chi lo decompila o chiede a un assistente AI di estrarne o ricostruirne il codice.

## 1.141.1 · 16 ottobre 2026

- Scanner della rete locale: le marche dei produttori si cercano a parole intere. Prima alcuni produttori venivano
  scambiati per altri con un nome simile (per esempio Aztek per ZTE, quindi un apparato di rete, o Minimax per la
  centrale d'allarme Inim) e il tipo proposto era sbagliato.

## 1.141.0 · 16 ottobre 2026

- **Produttori più precisi nello scanner della rete locale**: per ogni dispositivo si usa il blocco di indirizzi MAC più
  preciso tra i tre registri dell'IEEE (MA-L, MA-M e MA-S), come in WhoIs Pro. Telecamere, domotica e apparati
  industriali mostrano il produttore vero invece di «IEEE Registration Authority».
- L'elenco dei produttori (oltre 58.000 blocchi) è **incluso nel programma**: il produttore si vede subito, anche senza
  internet. *Scarica l'elenco dall'IEEE* scarica i tre registri aggiornati; si possono anche caricare oui.csv, mam.csv,
  oui36.csv o il file manuf di Wireshark.
- Il tipo proposto riconosce anche le macchine virtuali, i telefoni dal nome e altri moduli di domotica.

## 1.140.0 · 16 ottobre 2026

- **Regole delle password**: in *Impostazioni → Sicurezza* l'amministratore sceglie la lunghezza minima (da 8 caratteri,
  12 consigliati con la piattaforma raggiungibile da internet) e la complessità (base, media con maiuscole, minuscole e
  numeri, alta anche con un simbolo). Valgono per tutte le password nuove; la pagina di accesso e i campi le dicono.
- **Password trafugate**: come fa Home Assistant, la piattaforma controlla con *Have I Been Pwned* se una password compare
  nei furti di dati, senza farla uscire dal server (parte solo l'inizio della sua impronta). Una password nuova
  trafugata viene rifiutata; chi entra con una password trafugata o che non rispetta più le regole riceve un avviso, o
  deve cambiarla subito se l'amministratore lo sceglie. Nell'elenco degli utenti le etichette *Password trafugata* e
  *Password debole*.
- Controllate anche le voci della **gestione password** (sezione *Trafugate* nella vista Controllo e avviso quando se ne
  salva una) e le **password dei servizi**: posta, PEC, NAS e password dei backup, archivio di rete.
- Senza internet, o se il servizio non risponde, non si blocca nulla.
- Le notifiche in alto a destra: la barra del tempo che resta si svuota verso destra, il lato da cui la notifica esce.

## 1.139.0 · 15 ottobre 2026

- **Sfoglia** per le cartelle del server: in *Backup*, *Archiviazione* e *Archivio di rete* la cartella si sceglie
  dall'elenco dei dischi del server e delle cartelle condivise dei NAS, come le vede il server, e se serve se ne crea una
  nuova.
- **Backup su un NAS**: se il NAS non lascia scrivere il servizio della piattaforma, si salvano utente e password della
  cartella di rete (cifrata); **Prova** dice se il server scrive nella cartella, con quale utente, e quanto spazio c'è. Il
  server entra nel NAS prima di ogni backup, anche quelli automatici della notte.
- Quando una cartella non si raggiunge o non si può scrivere, il messaggio dice con quale account ha provato il server e
  cosa fare.
- La cartella di lavoro, che contiene il database, non si sposta più in una cartella di rete: se la rete si interrompe il
  database si può rovinare. Sul NAS vanno i backup.

## 1.138.1 · 15 ottobre 2026

- Pagina **Sistema**: il campo di ricerca resta in vista sotto il titolo mentre si scorrono i riquadri, con il bordo
  intero.

## 1.138.0 · 15 ottobre 2026

- **Chi è collegato durante l'aggiornamento**: in *Impostazioni → Aggiornamento del programma* e nelle finestre che
  avviano il setup l'amministratore vede chi ha la piattaforma aperta (attivo o assente, quante pagine) e gli manda un
  **avviso** o l'**invito a non operare**; vede chi ha confermato e toglie l'avviso quando vuole.
- Chi lavora riceve l'avviso in una fascia in alto («Ho capito»); l'invito a non operare apre anche una finestra
  («Ho salvato, aspetto»). Tolto l'avviso, la piattaforma dice che si può riprendere.
- Quando il setup parte, l'avviso dell'aggiornamento arriva **da solo** a tutti; al ritorno del server la fascia offre di
  ricaricare la pagina con la versione nuova.
- **Durante l'aggiornamento non si entra**: la pagina di accesso mostra l'attesa e si riapre da sola appena il server è
  di nuovo online. Lo stesso per i **link di condivisione** e il **preventivo online**. Se il setup non parte, l'accesso
  si riapre da solo.

## 1.137.0 · 15 ottobre 2026

- **Sezioni del menu**: in *Impostazioni → Sezioni* l'amministratore spegne per tutta l'azienda le pagine che non usa
  (per esempio magazzino, vendite e contabilità per chi lavora solo con personale, assistenza e mezzi). Spariscono dal
  menu, dalla Home, dalla ricerca, dalle scadenze, dalle schede e dai pulsanti delle altre pagine e dalle notifiche, e i
  loro automatismi si fermano. I dati restano: riaccesa la sezione, torna tutto com'era.
- Le sezioni che servono ad altre si spengono e si riaccendono insieme (per esempio Impianti con Manutenzioni e
  Pratiche); chi ha la piattaforma aperta vede il menu cambiare da solo.

## 1.136.0 · 14 ottobre 2026 · prima versione pubblica

BlackHole Workspaces diventa **gratis per tutti**: il setup si scarica da questa pagina, senza limiti di utenti,
commesse o documenti e senza scadenza.

- **Scarica e installa**: quando esce una nuova versione, un amministratore la installa con un clic da *Sistema →
  Impostazioni → Aggiornamento del programma*. Il server scarica il setup da questa pagina, controlla che sia proprio
  quello pubblicato (impronta SHA-256), fa il backup completo dei dati e lo installa; la pagina si ricarica da sola.
- **Avviso delle nuove versioni** da questa pagina: una volta al giorno il server chiede a GitHub l'ultima versione e
  gli amministratori ricevono una notifica con le novità.
- **Licenza d'uso gratuita e responsabilità**: il setup la mostra da accettare e la copia nella cartella del programma
  (`LICENZA.txt`), accanto alle licenze dei componenti di terze parti.

Le novità delle ultime versioni, già comprese:

- **Pagina di accesso** rivista (marchio anche sul telefono e nelle finestre strette) e **bordo dei campi** attivi più
  netto in tutta la piattaforma; un campo sbagliato resta rosso mentre lo si corregge (1.135.1).
- **Pagina Sistema**: un riquadro per ogni pagina di gestione, con che cosa fa e le sue funzioni, e la ricerca (1.135.0).
- **Voce da testo**: l'audio creato si salva nei documenti del cliente o dell'impianto, oppure si scarica (1.134.0).
- **Fascia dei pannelli** con una regola sola in tutta la piattaforma: Annulla e il pulsante blu a destra, Altro a
  sinistra (1.133.0).
- **Voce da testo** in *Strumenti*: file audio da un testo con enfasi e pause, per centralini, annunci EVAC, video e
  social; motori OpenAI, Gemini, Piper sul server e voci di Windows; WAV, G.711, MP3 e M4A (1.132.0).
- **Valutazione del cliente** (come paga, quanto è fedele, quanto lavoro porta e quanto si guadagna), con il filtro
  nell'elenco clienti e il giudizio nei preventivi (1.130.0–1.131.0).
- **Disegni** nel visualizzatore come in un CAD: agganci, orto e polare, livelli, misure da preventivo e stampa in PDF
  vettoriale (1.126.0–1.129.0).
