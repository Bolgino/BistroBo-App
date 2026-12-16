# Correzioni BistroBò — debug completo (dicembre 2026)
Branch `fix/debug-test-completo` (PR #3). Per ogni correzione: **codice vecchio** e **codice nuovo**, con file, riga (nella versione corretta) e funzione in cui si trova. Le righe sono indicative: per trovare il punto cerca nel file la prima riga del codice vecchio.
Le sigle sono quelle del foglio "Debug_BistroBo" (BUG-01…BUG-67 = scheda "Bug sospetti"; BUG-68 e seguenti = problemi nuovi trovati durante i test, aggiunti in fondo alla stessa scheda; PAR-xx, PRE-xx, UTE-xx, REP-xx = test della scheda "Test Case").

## Indice

| Codice | Correzione | File |
|---|---|---|
| BUG-68 | I monitor ora salvano l'ora di fine reparto (dashboard, tempo medio cassa, statistiche, classifica) | `main/script.js` |
| BUG-01 | Le scorciatoie Alt+1…7 / Alt+0 funzionano solo per chi è davvero Admin | `main/script.js` |
| BUG-22 | Offline prolungato: un solo timer di riconnessione invece di uno nuovo ogni secondo | `main/script.js` |
| BUG-23 | Stampa automatica spenta se l'impostazione non esiste nel database | `main/script.js` |
| BUG-24 | Instradamento solo per categoria: "patatine"/"fritto" nel nome non spostano più il piatto in Snack | `main/script.js` |
| BUG-14 | Totale cassa con "Prendi X paga Y" calcolato su tutte le righe dello stesso piatto (come scontrino) | `main/script.js` |
| BUG-47 | Sconto % applicato solo al prezzo base (aggiunte e contorni a prezzo pieno), come nei preordini | `main/script.js` |
| BUG-11 | Scalo magazzino anche degli ingredienti dei contorni dei combo (e delle loro varianti) | `main/script.js` |
| BUG-11b | getIngredientiEffettivi funziona anche con ingredienti senza id (dati vecchi) | `main/script.js` |
| BUG-10 | Elimina comanda: tornano esattamente gli ingredienti scalati (senza quelli tolti, con aggiunte e contorni) | `main/script.js` |
| BUG-08 | Modifica comanda > Annulla: ripristina il magazzino anche delle rimozioni (−, X) | `main/script.js` |
| BUG-08b | (segue BUG-08) Annulla riprende dal magazzino ciò che era stato restituito | `main/script.js` |
| BUG-63a | Funzione escapeHtml: il testo scritto dai clienti viene mostrato come testo, non eseguito come HTML | `main/script.js` |
| BUG-13a | Spunte: ogni riga ha la sua chiave anche se nome e quantità sono uguali | `main/script.js` |
| BUG-12a | Spunte del piatto salvate nel database (restano dopo F5 e si vedono sugli altri dispositivi) | `main/script.js` |
| BUG-12b | Spunte dei contorni: chiave legata al piatto (due combo non si spuntano a vicenda) e salvate nel database | `main/script.js` |
| BUG-63b | Note sui monitor mostrate come testo | `main/script.js` |
| BUG-69/BUG-39 | Lampeggia solo la comanda appena arrivata; ogni reparto Extra ha la sua memoria notifiche | `main/script.js` |
| BUG-69b/BUG-39b | (segue) lampeggio limitato ai 3 secondi dall'arrivo; chiave notifiche per reparto anche in uscita | `main/script.js` |
| BUG-39c | Contatore "Comande da preparare" anche per Extra 1/2/3 | `main/script.js` |
| BUG-37 | Note destinazioni OFF: la nota arriva a tutti i reparti (prima solo Cucina + Snack) | `main/script.js` |
| BUG-38 | Dopo l'invio il numero tavolo viene azzerato | `main/script.js` |
| BUG-40 | Schermo cliente: si invia il prezzo base + il prezzo di riga già calcolato (niente doppio sconto) | `main/script.js` |
| BUG-41 | PDF statistiche: colonna Data/Ora compilata | `main/script.js` |
| BUG-42 | Grafico fasce orarie svuotato quando non ci sono comande | `main/script.js` |
| BUG-62 | Export prima del caricamento statistiche: messaggio invece di errore | `main/script.js` |
| BUG-50 | Badge della tab chat per i nuovi messaggi | `main/script.js` |
| BUG-56 | Filtro orario: intervalli a cavallo della mezzanotte (es. 22:00 → 02:00) | `main/script.js` |
| BUG-65 | Scontrino: "*** DA ASPORTO ***" anche per preordini Deliveroo ed Evento | `main/script.js` |
| BUG-74 | Archiviazione con nome vuoto: il turno si chiama "Turno …" come proposto | `main/script.js` |
| BUG-79 | Nessun errore se lo stato utente non esiste (es. subito dopo un ripristino) | `main/script.js` |
| BUG-36 | Svuotando il nome di un Extra si spegne davvero il reparto (extraNAbilitato) | `main/script.js` |
| BUG-04 | Cancella comande: il registro attività resta; gli archivi si cancellano solo con Sistema giornate ON | `main/script.js` |
| BUG-03a | Popup fondo cassa obbligatorio: non si chiude con click fuori/ESC | `main/script.js` |
| BUG-03b | Mansionario obbligatorio al logout: non si chiude con click fuori/ESC | `main/script.js` |
| BUG-17 | Invio = invia comanda solo con scorciatoie ON e mai mentre si scrive in chat o nei campi di ricerca | `main/script.js` |
| BUG-51 | Alt+C svuota il carrello (la funzione mancava) | `main/script.js` |
| BUG-70 | Scarti: id completo nel registro e niente doppio scalo se il salvataggio del registro fallisce | `main/script.js` |
| BUG-14b | Statistiche: "Prendi X paga Y" calcolato sull'intera comanda come in cassa | `main/script.js` |
| BUG-49 | Statistiche: ingredienti effettivi (senza i "tolti") e contorni dei combo contati | `main/script.js` |
| BUG-49b | (segue) elenco piatti della comanda anche per vecchi backup | `main/script.js` |
| BUG-81 | Dopo una comanda da asporto il campo Tavolo torna utilizzabile | `main/script.js` |
| BUG-85 | Nessun invio comanda a rete staccata (anche da tastiera con lo schermo bloccato) | `main/script.js` |
| BUG-83 | Scorciatoie Alt+… disattivate mentre è aperto un popup o lo schermo offline | `main/script.js` |
| BUG-84a | Popup Modifica comanda: Invio non salva per sbaglio | `main/script.js` |
| BUG-84b | (segue) il tasto Invio ignora i popup marcati "invioNonConferma" | `main/script.js` |
| BUG-82 | Annulla ultima vendita usa la comanda com'è ORA (se l'Admin l'ha modificata o eliminata) | `main/script.js` |
| BUG-09 | Salva in Modifica comanda: tornano "da fare" solo i reparti i cui piatti sono cambiati (Extra compresi) e il totale si aggiorna | `main/script.js` |
| BUG-14c | Totale nel popup Modifica comanda con "X paga Y" su tutta la comanda | `main/script.js` |
| BUG-28 | Pagamento "per articoli" con sconto globale: i prezzi degli articoli sono ridotti in proporzione e la somma torna | `main/script.js` |
| BUG-43 | Sezione Spese: incasso calcolato come nelle Statistiche (sconti globali compresi) su turno attuale + turni archiviati | `main/script.js` |
| BUG-73a | Backup manuale sul Cloud senza i backup precedenti dentro (prima cresceva a ogni salvataggio) | `main/script.js` |
| BUG-73b | La pulizia automatica tiene gli ultimi 2 backup AUTOMATICI e non cancella più quelli manuali | `main/script.js` |
| BUG-63k | Lista comande cassa: nota come testo | `main/script.js` |
| BUG-63l | Gestione comande Admin: nota e tavolo come testo | `main/script.js` |
| BUG-63m | (segue) tavolo nella lista Admin | `main/script.js` |
| BUG-63n | Monitor: nome piatto e nota del piatto come testo | `main/script.js` |
| BUG-45a | La comanda salva i reparti che devono davvero prepararla (dopo l'instradamento) per il tracker cliente | `main/script.js` |
| BUG-25 | Aggiunta per nome: il nuovo pezzo si somma solo a una riga NON personalizzata | `main/script.js` |
| BUG-26 | Chiusura servizio: si blocca il piatto in base al reparto che lo prepara davvero (dirottamenti compresi) | `main/script.js` |
| BUG-27 | Sistema Extra OFF: le righe del carrello restano cliccabili (si possono togliere ingredienti) | `main/script.js` |
| BUG-29 | Popup combo: esclusi anche i contorni esauriti o di reparti chiusi | `main/script.js` |
| BUG-31a | Esaurito ricorda la quantità che c'era… | `main/script.js` |
| BUG-31b | …e Disponibile la ripristina (illimitato solo se prima non c'era una quantità) | `main/script.js` |
| BUG-32 | Bottone "✏️ Modifica" ingrediente visibile anche con Sistema Extra OFF | `main/script.js` |
| BUG-33 | Nuovo piatto: quantità ingredienti decimali (0,5) come nella modifica | `main/script.js` |
| BUG-33b | (segue) parseFloat invece di parseInt | `main/script.js` |
| BUG-35a | Nuovo piatto: prezzo negativo rifiutato | `main/script.js` |
| BUG-35b | Modifica piatto: prezzo negativo rifiutato | `main/script.js` |
| BUG-35c | Modifica piatto: "contorni gratis" = 0 resta 0 | `main/script.js` |
| BUG-78 | Comande con piatti salvati come oggetto (vecchi backup / array con buchi) gestite ovunque passi separaComanda | `main/script.js` |
| BUG-77 | Reparto spento con comande ancora da fare: i piatti passano al reparto di destinazione, che torna "da fare" | `main/script.js` |
| BUG-30a | Lista comande in Cassa: anche i piatti dei reparti Extra… | `main/script.js` |
| BUG-30b | (segue) …con il loro stato colorato | `main/script.js` |
| PRE-29 | QR tavolo con apostrofo (es. 1'A): il bottone Copia link funziona | `main/script.js` |
| BUG-34 | Nuovo piatto: i tag dieta si leggono dal popup (prima dalle caselle nascoste con lo stesso id) | `main/script.js` |
| BUG-73c | Elenco backup Cloud: tolto l'ascolto da initImpostazioniToggle (partiva su ogni dispositivo)… | `main/script.js` |
| BUG-73d | …e avviato solo al login dell'Admin (nuova funzione avviaAscoltoBackupCloud, da mettere sopra renderCloudBackups) | `main/script.js` |
| BUG-73e | (segue) chiamata nel ramo Admin di mostraSchermata | `main/script.js` |
| PAR-05 | Due casse e l'ultimo pezzo: chi arriva secondo legge "Quantità insufficiente" invece di "Conflitto / transazione" | `main/script.js` |
| BUG-89a | Caduta della rete durante l'invio: la pagina aspetta la fine dell'invio prima di ricaricarsi… | `main/script.js` |
| BUG-89b | (segue) contatore degli invii in corso | `main/script.js` |
| BUG-89c | (segue) …altrimenti il magazzino era già scalato ma la comanda non veniva mai salvata | `main/script.js` |
| BUG-88a | Collegamento Firebase: si ricorda se è attivo… | `main/script.js` |
| BUG-88b | …e l'overlay offline (con ricarica) compare solo se il collegamento manca da più di 2 secondi, come per la rete del browser | `main/script.js` |
| BUG-90 | Login con ruolo "utente" o vuoto: messaggio chiaro invece della schermata vuota | `main/script.js` |
| BUG-67a | Fasce orarie: nuova funzione mostraRepFasce (da mettere sopra generaGraficoFasceOrarie) | `main/script.js` |
| BUG-67b | (segue) grafico, Excel e PDF: le condizioni sui reparti usano mostraRepFasce (stessa modifica su tutte le righe di Snack ed Extra 1/2/3) | `main/script.js` |
| BUG-91a | Sconti globali: l'ascolto parte dopo il login (con le regole Firebase prima veniva rifiutato e i bottoni non comparivano)… | `main/script.js` |
| BUG-91b | (segue) fine della funzione renderScontiGlobali | `main/script.js` |
| BUG-92 | Rinominando un reparto Extra si aggiornano anche i menu Ruolo di "Registra utente" e della registrazione pubblica | `main/script.js` |
| BUG-93a | Chat: i destinatari vengono generati da una funzione unica… | `main/script.js` |
| BUG-93b | …che si richiama quando un reparto viene acceso/spento o rinominato (prima la lista restava quella del login) | `main/script.js` |
| BUG-94 | Elenco backup Cloud: si vede se il backup è manuale o automatico, oltre alla data | `main/script.js` |
| BUG-95 | Cassa ottimizzata ON/OFF: i bottoni dei piatti vengono ridisegnati subito (prima serviva ricaricare la Cassa) | `main/script.js` |
| BUG-97 | Admin > Menu: i piatti con categorie vecchie o personalizzate ("risto", nome del reparto, "Fritti", "Dolci"…) compaiono nella sezione del reparto che li prepara | `main/script.js` |
| BUG-98a | Chiusura servizio spenta: i reparti tornano aperti (prima restavano bloccati senza tasto RIAPRI) | `main/script.js` |
| BUG-99 | Unità ingrediente "Nessuna" mostrata e mantenuta (prima il menu mostrava "pz" e toccandolo la scriveva) | `main/script.js` |
| BUG-100 | Tab Ingredienti: il gruppo di un reparto spento compare appena esiste un suo piatto (prima si usava un menu vecchio o mancante) | `main/script.js` |
| BUG-101 | Cassa: i bottoni dei piatti si ridisegnano quando l'Admin cambia nome, prezzo, sconto o categoria (prima serviva ricaricare) | `main/script.js` |
| BUG-102 | Monitor > Ingredienti: gli ingredienti "in prestito" (usati dai piatti del reparto) compaiono anche sui monitor | `main/script.js` |
| BUG-103 | Sconto "Prendi X paga Y": valori decimali (1,5) rifiutati invece di essere troncati e salvati | `main/script.js` |
| BUG-104a | Snack spento: i piatti Snack restano vendibili in Cassa nella sezione Cibi (vanno in Cucina, come nei Preordini) – layout ottimizzato | `main/script.js` |
| BUG-104b | (segue) layout standard | `main/script.js` |
| BUG-106 | Tempo medio in Cassa ricalcolato subito quando l'Admin cambia i reparti esclusi (prima solo al cambio di una comanda) | `main/script.js` |
| BUG-107a | Annulla ultima vendita: la comanda viene marcata come annullata un attimo prima di essere eliminata… | `main/script.js` |
| BUG-107b | …e il monitor che la aveva "da fare" o "in elaborazione" mostra un avviso rosso | `main/script.js` |
| BUG-04b | (segue BUG-04) il messaggio finale dice se gli archivi sono stati cancellati o no | `main/script.js` |
| BUG-108a | Vista Sommario: per ogni piatto si vede quanti sono "da fare" e quanti "in preparazione"… | `main/script.js` |
| BUG-108b | (segue) visualizzazione dei totali divisi | `main/script.js` |
| BUG-69c | (segue BUG-69) anche la Lista comande della Cassa fa lampeggiare solo le comande appena arrivate | `main/script.js` |
| BUG-69d | (segue BUG-69) idem per la lista comande dell'Admin | `main/script.js` |
| BUG-109a | La lista comande della Cassa si carica solo sui dispositivi Cassa (prima anche su monitor e Admin, a ogni cambio di "Snack")… | `main/script.js` |
| BUG-110 | Lista comande Admin: mostrato anche il totale della comanda | `main/script.js` |
| BUG-78c | (segue BUG-78) in tutti i 16 punti che scorrono i piatti di una comanda si usa piattiArray (stessa modifica ovunque) | `main/script.js` |
| BUG-01c | (segue BUG-01) il login come Admin (e il ritorno dalla simulazione) imposta __adminReale; il logout ricarica la pagina e lo azzera | `main/script.js` |
| BUG-111 | Modifica comanda > Aggiungi dal menu: sul bottone disabilitato si vede il motivo ("Pane insuff. (0)") | `main/script.js` |
| BUG-112 | Cassa ottimizzata: il riquadro dei piatti scorre invece di tagliare i bottoni in fondo | `main/script.js` |
| BUG-113 | Popup Modifica comanda: prezzo scontato visibile anche per "Prendi X a prezzo fisso" (e X paga Y su tutta la comanda) | `main/script.js` |
| BUG-78d | (segue BUG-78) Modifica comanda di una comanda con piatti salvati come oggetto | `main/script.js` |
| BUG-38b | (segue BUG-38) Annulla ultima vendita rimette nel campo anche il tavolo della comanda annullata | `main/script.js` |
| BUG-29b | (segue BUG-29) Contorno a pagamento scontato: lo sconto resta anche dopo "Salva" nelle varianti del menu | `main/script.js` |
| BUG-29c | (segue BUG-29) Contorno a pagamento: prezzoPagato salvato già scontato (prima era il prezzo pieno) | `main/script.js` |
| BUG-114 | Piatti toccati mentre una comanda è "Invio in corso...": non vengono più persi né finiscono nella comanda/scontrino sbagliati | `main/script.js` |
| BUG-114b | (segue BUG-114) Totale salvato = totale del carrello al momento del clic | `main/script.js` |
| BUG-114c | (segue BUG-114) Scontrino con i piatti inviati; i piatti aggiunti durante l'invio restano nel carrello | `main/script.js` |
| BUG-114d | (segue BUG-114) Il carrello si svuota solo dei piatti inviati | `main/script.js` |
| BUG-114e | (segue BUG-114) Funzione che toglie dal carrello i piatti già inviati | `main/script.js` |
| BUG-116b | (segue BUG-116) Funzioni riapriRepartoDestinazione e migraComandeRepartiSpenti | `main/script.js` |
| BUG-116c | (segue BUG-116) Spegnendo un reparto Extra si spostano le sue comande in coda | `main/script.js` |
| BUG-116d | (segue BUG-116) Spegnendo lo Snack si spostano le sue comande in coda | `main/script.js` |
| BUG-117 | Spese: errore di salvataggio mostrato (prima nessun messaggio se il database rifiutava la scrittura) | `main/script.js` |
| BUG-117b | (segue BUG-117) Spese: errore mostrato anche per "segna rimborsato" | `main/script.js` |
| BUG-117c | (segue BUG-117) Elimina comanda: se il magazzino non si aggiorna la comanda NON viene cancellata e compare l'errore | `main/script.js` |
| BUG-118 | Blocco automatico dei piatti (menu/<piatto>/bloccoIngredienti): il piatto resta bloccato finché ALMENO UN ingrediente è finito | `main/script.js` |
| BUG-119 | Archivia turno: avviso se ci sono comande ancora da preparare (spariscono dai monitor) | `main/script.js` |
| BUG-119b | (segue BUG-119) Testo dell'avviso nel popup | `main/script.js` |
| UTE-07a | La lista utenti si carica solo per l'Admin (prima su ogni dispositivo, anche al login) | `main/script.js` |
| REP-02/UTE-07 | Login di un utente di un reparto spento: lavora sul monitor che riceve i suoi piatti, senza perdere il ruolo | `main/script.js` |
| BUG-16a | Nuova funzione repartoEffettivo: segue i fallback fino a un reparto acceso (da incollare subito prima di separaComanda) | `main/script.js` |
| BUG-16b | separaComanda usa repartoEffettivo per Extra e Snack (insieme a BUG-24: niente regola sul nome) | `main/script.js` |
| BUG-21 | Utenti dei reparti spenti: nessuna migrazione automatica in Cucina; restano nel loro reparto (mostrato "spento") | `main/script.js` |
| BUG-63c | preordini.js: funzione escapeHtml anche nella pagina pubblica | `preordini.js` |
| BUG-63d | Schede preordine e popup tavolo: nome cliente come testo | `preordini.js` |
| BUG-63e | Schede preordine: tavolo come testo | `preordini.js` |
| BUG-63f | Schede preordine: telefono, indirizzo e orario come testo | `preordini.js` |
| BUG-63g | Schede preordine: nomi dei piatti come testo | `preordini.js` |
| BUG-63h | Schede preordine: note come testo | `preordini.js` |
| BUG-63i | Schede preordine: varianti e contorni come testo | `preordini.js` |
| BUG-63j | (segue) varianti dei contorni come testo | `preordini.js` |
| BUG-44b | Totale della scheda preordine in Cassa = totale vero (sconti, aggiunte, X paga Y) | `preordini.js` |
| BUG-44c | Totale della scheda preordine in Admin calcolato sui piatti originali (X paga Y su tutto l'ordine) | `preordini.js` |
| BUG-05/48 | Accettazione preordine: presa in carico atomica (una sola cassa), niente comanda se il magazzino non basta | `preordini.js` |
| BUG-05b | (segue) annullando il popup tavolo il preordine torna libero | `preordini.js` |
| BUG-44/54/05 | Numero libero verificato PRIMA di scalare il magazzino; contatore progressivo aggiornato; stop se gli ingredienti non bastano | `preordini.js` |
| BUG-37b | Preordini con Note destinazioni OFF: nota a tutti i reparti (come la Cassa) | `preordini.js` |
| BUG-14d | Totale comanda da preordine: X paga Y su tutto l'ordine e sconto globale | `preordini.js` |
| BUG-64 | Comanda da preordine: salvati cassiere (Classifica Staff), sconto globale e reparti coinvolti | `preordini.js` |
| BUG-58a | Pagina clienti: preordini disattivi se l'impostazione non esiste (come in Admin) | `preordini.js` |
| BUG-58b | (segue) tab Preordini in Cassa/Admin con lo stesso default | `preordini.js` |
| BUG-75 | Pagina clienti: il tempo per annullare è quello impostato dall'Admin (max 55 s per le regole Firebase) | `preordini.js` |
| BUG-07 | Preordine: salvati id, sconto e tag dieta del piatto (comanda al prezzo giusto) | `preordini.js` |
| BUG-06 | Annulla del cliente: se la cassa ha già preso/accettato l'ordine viene detto che non è più annullabile | `preordini.js` |
| BUG-60 | Pagina clienti: compaiono tutti i piatti vendibili in cassa (categorie personalizzate ed Extra spenti col fallback) | `preordini.js` |
| BUG-53a | Modalità tavolo senza numero nel link: avviso chiaro… | `preordini.js` |
| BUG-53b/BUG-76 | …e invio bloccato; prima dell'invio prezzi e disponibilità vengono ricontrollati sul menu attuale | `preordini.js` |
| BUG-98b | (segue) stessa regola nella pagina clienti e nelle schede preordini | `preordini.js` |
| BUG-98c | (segue) caricamento iniziale della pagina clienti | `preordini.js` |
| BUG-105 | Pagina clienti già aperta: prezzi e sconti si aggiornano quando l'Admin li cambia (prima restavano quelli dell'apertura) | `preordini.js` |
| BUG-29d | (segue BUG-29) Pagina Preordini: stesso calcolo del prezzo scontato dei contorni a pagamento | `preordini.js` |
| BUG-29e | (segue BUG-29) Pagina Preordini: prezzoPagato del contorno salvato già scontato | `preordini.js` |
| BUG-115 | Pagina cliente: un solo punto decide il bottone "Invia Preordine" (preordini spenti → "Preordini disabilitati"; modalità del link spenta → "Questa modalità è disabilitata") | `preordini.js` |
| BUG-115b | (segue BUG-115) Listener preordiniAbilitati | `preordini.js` |
| BUG-115c | (segue BUG-115) initPreordiniClienti | `preordini.js` |
| BUG-115d | (segue BUG-115) Listener della modalità del link | `preordini.js` |
| BUG-03c | Avviso bacheca obbligatorio: si chiude solo con "HO LETTO E COMPRESO" | `index.html` |
| BUG-45c | Tracker: usa i reparti reali della comanda; mai "TUTTO PRONTO" se un reparto sta ancora lavorando | `stato-ordine.html` |
| BUG-45d | (segue) per le comande vecchie niente regola sul nome e conta ogni reparto ancora al lavoro | `stato-ordine.html` |
| BUG-45e | (segue) un reparto con stato "da fare"/"in elaborazione" è sempre mostrato | `stato-ordine.html` |
| BUG-40b | Schermo cliente: prezzo di riga preso dalla cassa (niente doppio sconto) | `cliente.html` |
| BUG-40c | Schermo cliente: usa il prezzo di riga calcolato dalla cassa | `cliente.html` |
| BUG-59 | Cache offline: aggiunte stato-ordine, verifica, 404 e immagini delle monete (nuova versione cache) | `sw.js` |
| BUG-57 | Pagina 404: applica anche modalità notte e temi stagionali | `404.html` |

## main/script.js

### BUG-68 — I monitor ora salvano l'ora di fine reparto (dashboard, tempo medio cassa, statistiche, classifica)
Dove: `main/script.js`, riga ~13634, in `aggiornaStatoConTermine`

**Vecchio:**
```js
const comandaRef = db.ref("comande/" + comandaId);
await comandaRef.update({ [chiaveStato]: nuovoStato });
```
**Nuovo:**
```js
const comandaRef = db.ref("comande/" + comandaId);
const aggiornamentoStato = { [chiaveStato]: nuovoStato };
// Ora di fine del reparto (es. timestampFine_cucina): serve a dashboard, tempo medio cassa, statistiche e classifica.
// Prima la salvava solo il pulsante dell'Admin, quindi con i monitor questi dati restavano vuoti.
if (nuovoStato === "completato" && /^stato/.test(chiaveStato)) {
    aggiornamentoStato["timestampFine_" + chiaveStato.slice(5).toLowerCase()] = Date.now();
}
await comandaRef.update(aggiornamentoStato);
```

### BUG-01 — Le scorciatoie Alt+1…7 / Alt+0 funzionano solo per chi è davvero Admin
Dove: `main/script.js`, riga ~14097, in `isUtenteAdmin`
Aggiornata poi da BUG-01b: (segue BUG-01) l'Admin che simula un ruolo resta riconosciuto (Alt+1…7 / Alt+0 continuano a funzionare in simulazione).

**Vecchio:**
```js
function isUtenteAdmin() {
    // Se c'è un bottone con onclick="simulaRuolo" da qualche parte nell'HTML, sei Admin
    if (document.querySelector("[onclick*='simulaRuolo']")) return true;
    // Se c'è il bottone di ritorno (anche se in display:none), sei un Admin in simulazione
    if (document.getElementById("passaACassaBtn")) return true;
    return false;
}
```
**Nuovo:**
```js
function isUtenteAdmin() {
    // BUG-01: prima bastava la presenza dei bottoni simulaRuolo nell'HTML (sempre presenti), quindi chiunque era "admin".
    // Ora vale solo l'utente che ha fatto login come Admin (anche mentre simula un altro ruolo: __adminReale).
    return window.isLoggedInAdmin === true || window.__adminReale === true;
}
```

### BUG-22 — Offline prolungato: un solo timer di riconnessione invece di uno nuovo ogni secondo
Dove: `main/script.js`, riga ~120, in `checkOnline`
Aggiornata poi da BUG-89d: (segue SIC-08) anche la ricarica di checkOnline (Wi-Fi staccato) aspetta la fine di un invio in corso.

**Vecchio:**
```js
// Polling continuo per ricaricare appena torna online
const interval = setInterval(() => {
    if (navigator.onLine) {
        clearInterval(interval);
        location.reload(); // ricarica pagina quando ritorna rete
    }
}, 1000);
```
**Nuovo:**
```js
// Polling continuo per ricaricare appena torna online (BUG-22: un solo timer, non uno a ogni controllo)
if (!window.__timerRiconnessione) {
    window.__timerRiconnessione = setInterval(() => {
        if (navigator.onLine) {
            // SIC-08: se una comanda era in invio si aspetta (max 20 s) che venga salvata prima di ricaricare
            window.__onlineDa = window.__onlineDa || Date.now();
            if ((window.__invioInCorso || 0) > 0 && Date.now() - window.__onlineDa < 20000) return;
            clearInterval(window.__timerRiconnessione);
            window.__timerRiconnessione = null;
            location.reload(); // ricarica pagina quando ritorna rete
        }
    }, 1000);
}
```

### BUG-23 — Stampa automatica spenta se l'impostazione non esiste nel database
Dove: `main/script.js`, riga ~724, in `initImpostazioniToggle`

**Vecchio:**
```js
initToggle(toggleStampaBtn, stampaRef, {on: "ON", off: "OFF"}, true, val => {
```
**Nuovo:**
```js
initToggle(toggleStampaBtn, stampaRef, {on: "ON", off: "OFF"}, false, val => {
```

### BUG-24 — Instradamento solo per categoria: "patatine"/"fritto" nel nome non spostano più il piatto in Snack
Dove: `main/script.js`, riga ~3835, in `separaComanda`

**Vecchio:**
```js
if (cat === "snack" || cat.includes("fritti") || tip === "snack" || nom.includes("patatine") || nom.includes("fritto")) {
```
**Nuovo:**
```js
if (cat === "snack" || cat.includes("fritti") || tip === "snack") {
```

### BUG-14 — Totale cassa con "Prendi X paga Y" calcolato su tutte le righe dello stesso piatto (come scontrino)
Dove: `main/script.js`, riga ~4493, in `aggiornaComandaCorrente`

**Vecchio:**
```js
    tot += calcolaPrezzoConSconto(i);
});
```
**Nuovo:**
```js
    tot += calcolaPrezzoConSconto(i, comandaCorrente);
});
```

### BUG-47 — Sconto % applicato solo al prezzo base (aggiunte e contorni a prezzo pieno), come nei preordini
Dove: `main/script.js`, riga ~4896, in `calcolaPrezzoConSconto`

**Vecchio:**
```js
if(piatto.sconto.tipo === "percentuale"){
    return prezzoBaseEExtra * q * (1 - (Number(piatto.sconto.valore)||0)/100);
} 
```
**Nuovo:**
```js
if(piatto.sconto.tipo === "percentuale"){
    // BUG-47: lo sconto % vale sul prezzo del piatto; aggiunte e contorni restano a prezzo pieno (come nella pagina preordini)
    return (piatto.prezzo * (1 - (Number(piatto.sconto.valore)||0)/100) + (piatto.extraPrezzo || 0)) * q;
} 
```

### BUG-11 — Scalo magazzino anche degli ingredienti dei contorni dei combo (e delle loro varianti)
Dove: `main/script.js`, riga ~2257, in `calcolaRichiesteDaPiatti`

**Vecchio:**
```js
getIngredientiEffettivi(p).forEach(ing => {
  if (ing.id) {
    byId[ing.id] = (parseFloat(byId[ing.id]) || 0) + (ing.qty * q);
  } else if (ing.nome) {
    const n = (ing.nome || "").trim().toLowerCase();
    byName[n] = (parseFloat(byName[n]) || 0) + (ing.qty * q);
  }
});
```
**Nuovo:**
```js
const aggiungi = ing => {
  if (ing.id) {
    byId[ing.id] = (parseFloat(byId[ing.id]) || 0) + (ing.qty * q);
  } else if (ing.nome) {
    const n = (ing.nome || "").trim().toLowerCase();
    byName[n] = (parseFloat(byName[n]) || 0) + (ing.qty * q);
  }
};
getIngredientiEffettivi(p).forEach(aggiungi);
// BUG-11: anche i contorni dei combo consumano i loro ingredienti (con le varianti del contorno)
(p.contorniScelti || []).forEach(cont => {
  if (!cont) return;
  const base = (window.menuData && cont.id && window.menuData[cont.id]) ? window.menuData[cont.id].ingredienti : cont.ingredienti;
  if (!base || !base.length) return;
  getIngredientiEffettivi({ ingredienti: base, varianti: cont.varianti || [] }).forEach(aggiungi);
});
```

### BUG-11b — getIngredientiEffettivi funziona anche con ingredienti senza id (dati vecchi)
Dove: `main/script.js`, riga ~4579, in `getIngredientiEffettivi`

**Vecchio:**
```js
(p.ingredienti || []).forEach(i => {
    mappa[i.id] = { id: i.id, nome: i.nome, qty: parseFloat(i.qtyPerUnit || 1) };
});
// Applichiamo le varianti (+ o -)
(p.varianti || []).forEach(v => {
    if (v.tipo === "aggiunta") {
        if (mappa[v.id]) mappa[v.id].qty += parseFloat(v.qty || 1);
        else mappa[v.id] = { id: v.id, nome: v.nome, qty: parseFloat(v.qty || 1) };
    } else if (v.tipo === "rimozione") {
        if (mappa[v.id]) {
            const baseQty = p.ingredienti.find(i => i.id === v.id)?.qtyPerUnit || 1;
            mappa[v.id].qty = Math.max(0, mappa[v.id].qty - baseQty);
            if (mappa[v.id].qty === 0) delete mappa[v.id];
        }
    }
});
```
**Nuovo:**
```js
const chiave = x => x.id || ("nome:" + (x.nome || "").trim().toLowerCase());
(p.ingredienti || []).forEach(i => {
    mappa[chiave(i)] = { id: i.id, nome: i.nome, qty: parseFloat(i.qtyPerUnit || 1) };
});
// Applichiamo le varianti (+ o -)
(p.varianti || []).forEach(v => {
    const k = chiave(v);
    if (v.tipo === "aggiunta") {
        if (mappa[k]) mappa[k].qty += parseFloat(v.qty || 1);
        else mappa[k] = { id: v.id, nome: v.nome, qty: parseFloat(v.qty || 1) };
    } else if (v.tipo === "rimozione") {
        if (mappa[k]) {
            const baseQty = (p.ingredienti || []).find(i => chiave(i) === k)?.qtyPerUnit || 1;
            mappa[k].qty = Math.max(0, mappa[k].qty - baseQty);
            if (mappa[k].qty === 0) delete mappa[k];
        }
    }
});
```

### BUG-10 — Elimina comanda: tornano esattamente gli ingredienti scalati (senza quelli tolti, con aggiunte e contorni)
Dove: `main/script.js`, riga ~6524, in `caricaGestioneComandeAdmin`

**Vecchio:**
```js
for (const p of c.piatti || []) {
    for (const i of (p.ingredienti || [])) {
        const qty = (i.qtyPerUnit || 1) * (p.quantita || 1);
        if (i.id) await applicaIncrementoSingolo(i.id, qty);
        else {
            const nameLow = (i.nome||"").trim().toLowerCase();
            const mapped = Object.keys(ingredientData).find(k => (ingredientData[k].nome||"").trim().toLowerCase() === nameLow);
            if (mapped) await applicaIncrementoSingolo(mapped, qty);
        }
    }
}
```
**Nuovo:**
```js
// BUG-10: restituisce esattamente ciò che l'invio aveva scalato (varianti, aggiunte e contorni compresi)
if (!window.menuData) window.menuData = (await db.ref("menu").once("value")).val() || {};
const richieste = calcolaRichiesteDaPiatti(c.piatti || []);
for (const idIng in richieste.byId) await applicaIncrementoSingolo(idIng, richieste.byId[idIng]);
for (const nameLow in richieste.byName) {
    const mapped = Object.keys(ingredientData).find(k => (ingredientData[k].nome||"").trim().toLowerCase() === nameLow);
    if (mapped) await applicaIncrementoSingolo(mapped, richieste.byName[nameLow]);
}
```

### BUG-08 — Modifica comanda > Annulla: ripristina il magazzino anche delle rimozioni (−, X)
Dove: `main/script.js`, riga ~7072, in `modificaComanda`

**Vecchio:**
```js
const reserved = {}; 
function addReserved(id, qty) { reserved[id] = (reserved[id] || 0) + qty; }
function subReserved(id, qty) { reserved[id] = Math.max(0, (reserved[id] || 0) - qty); }
```
**Nuovo:**
```js
const reserved = {}; 
const restituiti = {}; // BUG-08: ingredienti già presenti nella comanda e restituiti al magazzino con − o X
function addReserved(id, qty) { reserved[id] = (reserved[id] || 0) + qty; }
function subReserved(id, qty) {
    const prima = reserved[id] || 0;
    if (qty > prima) restituiti[id] = (restituiti[id] || 0) + (qty - prima);
    reserved[id] = Math.max(0, prima - qty);
}
```

### BUG-08b — (segue BUG-08) Annulla riprende dal magazzino ciò che era stato restituito
Dove: `main/script.js`, riga ~7401, in `modificaComanda`

**Vecchio:**
```js
    if (Object.keys(reserved).length > 0) { await applicaIncrementiIngredienti(reserved); }
} catch (e) {}
```
**Nuovo:**
```js
    if (Object.keys(reserved).length > 0) { await applicaIncrementiIngredienti(reserved); }
    if (Object.keys(restituiti).length > 0) { await applicaDecrementiIngredienti({ byId: restituiti, byName: {} }); }
} catch (e) {}
```

### BUG-63a — Funzione escapeHtml: il testo scritto dai clienti viene mostrato come testo, non eseguito come HTML
Dove: `main/script.js`, riga ~19, in `piattiArray`
Aggiornata poi da BUG-78b: (segue BUG-78) funzione piattiArray: trasforma in elenco i piatti salvati come oggetto (da mettere sopra escapeHtml).

**Vecchio:**
```js
window.selectedMap = window.selectedMap || {};
window.tickState = window.tickState || {}; 
```
**Nuovo:**
```js
window.selectedMap = window.selectedMap || {};
window.tickState = window.tickState || {};

// BUG-78: i piatti di una comanda possono arrivare come oggetto (backup di versioni vecchie, array con buchi in Firebase)
function piattiArray(piatti) {
    return Array.isArray(piatti) ? piatti : (piatti && typeof piatti === "object" ? Object.values(piatti) : []);
}
// BUG-63: rende innocuo il testo scritto da clienti/utenti prima di inserirlo con innerHTML
function escapeHtml(testo) {
    return String(testo ?? "").replace(/[&<>"'`]/g, ch => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;", "`": "&#96;" }[ch]));
}
```

### BUG-13a — Spunte: ogni riga ha la sua chiave anche se nome e quantità sono uguali
Dove: `main/script.js`, riga ~7874, in `caricaComandePerRuolo`

**Vecchio:**
```js
items.forEach(i => {
    const pContainer = document.createElement("div");
```
**Nuovo:**
```js
const occorrenzeVoce = {}; // BUG-13: righe identiche (stesso nome e quantità) hanno chiavi diverse
items.forEach(i => {
    const baseVoce = `${i.nome}-${i.quantita}`;
    occorrenzeVoce[baseVoce] = (occorrenzeVoce[baseVoce] || 0) + 1;
    const suffissoVoce = occorrenzeVoce[baseVoce] > 1 ? `-${occorrenzeVoce[baseVoce]}` : "";
    const pContainer = document.createElement("div");
```

### BUG-12a — Spunte del piatto salvate nel database (restano dopo F5 e si vedono sugli altri dispositivi)
Dove: `main/script.js`, riga ~7950, in `caricaComandePerRuolo`

**Vecchio:**
```js
 const voceKey = `${i.nome}-${i.quantita}-main`;
 if (window.tickState[comandaId][voceKey] === undefined) window.tickState[comandaId][voceKey] = false;
 
 box.checked = window.tickState[comandaId][voceKey];
 box.disabled = isDisabled;

box.addEventListener("change", () => {
     window.tickState[comandaId][voceKey] = box.checked;
```
**Nuovo:**
```js
 const voceKey = `${i.nome}-${i.quantita}-main${suffissoVoce}`;
 if (window.tickState[comandaId][voceKey] === undefined) window.tickState[comandaId][voceKey] = false;
 // BUG-12: le spunte stanno anche nel database (comande/<id>/spunte/<reparto>/<voce>)
 const spuntaDbKey = voceKey.replace(/[.#$\[\]\/]/g, "_");
 const spuntaDb = c.spunte && c.spunte[statoKey] ? c.spunte[statoKey][spuntaDbKey] : undefined;

 box.checked = spuntaDb !== undefined ? spuntaDb === true : window.tickState[comandaId][voceKey];
 window.tickState[comandaId][voceKey] = box.checked;
 box.disabled = isDisabled;

box.addEventListener("change", () => {
     window.tickState[comandaId][voceKey] = box.checked;
     db.ref(`comande/${comandaId}/spunte/${statoKey}/${spuntaDbKey}`).set(box.checked ? true : null).catch(() => {});
```

### BUG-12b — Spunte dei contorni: chiave legata al piatto (due combo non si spuntano a vicenda) e salvate nel database
Dove: `main/script.js`, riga ~8081, in `caricaComandePerRuolo`

**Vecchio:**
```js
const cVoceKey = `${contorno.nome}-${cIdx}-cont`; 
if (window.tickState[comandaId][cVoceKey] === undefined) window.tickState[comandaId][cVoceKey] = false;

cBox.checked = window.tickState[comandaId][cVoceKey];
cBox.disabled = isDisabled;

cBox.addEventListener("change", () => {
    window.tickState[comandaId][cVoceKey] = cBox.checked;
```
**Nuovo:**
```js
const cVoceKey = `${contorno.nome}-${cIdx}-cont-${i.nome}${suffissoVoce}`;
if (window.tickState[comandaId][cVoceKey] === undefined) window.tickState[comandaId][cVoceKey] = false;
const cSpuntaDbKey = cVoceKey.replace(/[.#$\[\]\/]/g, "_");
const cSpuntaDb = c.spunte && c.spunte[statoKey] ? c.spunte[statoKey][cSpuntaDbKey] : undefined;

cBox.checked = cSpuntaDb !== undefined ? cSpuntaDb === true : window.tickState[comandaId][cVoceKey];
window.tickState[comandaId][cVoceKey] = cBox.checked;
cBox.disabled = isDisabled;

cBox.addEventListener("change", () => {
    window.tickState[comandaId][cVoceKey] = cBox.checked;
    db.ref(`comande/${comandaId}/spunte/${statoKey}/${cSpuntaDbKey}`).set(cBox.checked ? true : null).catch(() => {});
```

### BUG-63b — Note sui monitor mostrate come testo
Dove: `main/script.js`, riga ~6468, in `caricaGestioneComandeAdmin`

**Vecchio:**
```js
noteDiv.innerHTML = `<i>Note: ${c.note}</i>`;
noteDiv.style.color = "#555";
noteDiv.style.margin = "4px 0 0 2cm";
```
**Nuovo:**
```js
noteDiv.innerHTML = `<i>Note: ${escapeHtml(c.note)}</i>`;
noteDiv.style.color = "#555";
noteDiv.style.margin = "4px 0 0 2cm";
```

### BUG-69/BUG-39 — Lampeggia solo la comanda appena arrivata; ogni reparto Extra ha la sua memoria notifiche
Dove: `main/script.js`, riga ~8223, in `caricaComandePerRuolo`

**Vecchio:**
```js
if (c[statoKey] === "da fare") {
    d.classList.add("newOrder", "blink");
    setTimeout(() => d.classList.remove("blink"), 3000);

let storageKey =
    ruoloEffettivo === "cucina" ? "comandeNotificateCucina" :
    ruoloEffettivo === "bere"   ? "comandeNotificateBere" :
                                "comandeNotificateSnack";

let setNotifiche = window[storageKey] || new Set(JSON.parse(localStorage.getItem(storageKey) || "[]"));

// Se nuova comanda per quel ruolo → notifica separata
if (!setNotifiche.has(id)) {
    playDing();
```
**Nuovo:**
```js
if (c[statoKey] === "da fare") {
    d.classList.add("newOrder");

// BUG-39: una chiave per reparto (prima Extra 1/2/3 usavano quella dello Snack)
let storageKey = "comandeNotificate" + ruoloEffettivo.charAt(0).toUpperCase() + ruoloEffettivo.slice(1);

let setNotifiche = window[storageKey] || new Set(JSON.parse(localStorage.getItem(storageKey) || "[]"));
window.__blinkFino = window.__blinkFino || {};

// Se nuova comanda per quel ruolo → notifica separata
if (!setNotifiche.has(id)) {
    // N2: il lampeggio parte solo all'arrivo (prima ripartiva su TUTTE le "da fare" a ogni aggiornamento)
    window.__blinkFino[id + statoKey] = Date.now() + 3000;
    playDing();
```

### BUG-69b/BUG-39b — (segue) lampeggio limitato ai 3 secondi dall'arrivo; chiave notifiche per reparto anche in uscita
Dove: `main/script.js`, riga ~8243, in `caricaComandePerRuolo`

**Vecchio:**
```js
} else {
    d.classList.remove("newOrder", "blink");
        let storageKey =
            ruoloEffettivo === "cucina" ? "comandeNotificateCucina" :
            ruoloEffettivo === "bere"   ? "comandeNotificateBere" :
                                        "comandeNotificateSnack";
```
**Nuovo:**
```js
const blinkFino = window.__blinkFino[id + statoKey];
if (blinkFino && blinkFino > Date.now()) {
    d.classList.add("blink");
    setTimeout(() => d.classList.remove("blink"), blinkFino - Date.now());
}

} else {
    d.classList.remove("newOrder", "blink");
        let storageKey = "comandeNotificate" + ruoloEffettivo.charAt(0).toUpperCase() + ruoloEffettivo.slice(1);
```

### BUG-39c — Contatore "Comande da preparare" anche per Extra 1/2/3
Dove: `main/script.js`, riga ~8290, in `caricaComandePerRuolo`

**Vecchio:**
```js
const counterSpanId = ruoloEffettivo === "cucina" ? "conteggioCucina" :
                      ruoloEffettivo === "bere"   ? "conteggioBere" : "conteggioSnack";
```
**Nuovo:**
```js
const counterSpanId = "conteggio" + ruoloEffettivo.charAt(0).toUpperCase() + ruoloEffettivo.slice(1); // BUG-39: anche conteggioExtra1/2/3
```

### BUG-37 — Note destinazioni OFF: la nota arriva a tutti i reparti (prima solo Cucina + Snack)
Dove: `main/script.js`, riga ~11716, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
} else {
    noteDestinazioni = ["cucina"];
    if (window.settings.snackAbilitato) noteDestinazioni.push("snack");
}
```
**Nuovo:**
```js
} else {
    // BUG-37: senza scelta delle destinazioni la nota deve arrivare a tutti i reparti (prima Bere ed Extra non la vedevano mai)
    noteDestinazioni = ["cucina", "bere", "snack", "extra1", "extra2", "extra3"];
}
```

### BUG-38 — Dopo l'invio il numero tavolo viene azzerato
Dove: `main/script.js`, riga ~11782, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
if (!window.settings.comandeProgressive && numInput) {
    numInput.value = ""; 
}
if (letteraInput) letteraInput.value = "";

totalePagato = 0;
```
**Nuovo:**
```js
if (!window.settings.comandeProgressive && numInput) {
    numInput.value = "";
}
if (letteraInput) letteraInput.value = "";
// BUG-38: il tavolo della comanda appena inviata non deve restare per la successiva
const inputTavoloDopoInvio = document.getElementById("numeroTavoloCassa");
if (inputTavoloDopoInvio) inputTavoloDopoInvio.value = "";

totalePagato = 0;
```

### BUG-40 — Schermo cliente: si invia il prezzo base + il prezzo di riga già calcolato (niente doppio sconto)
Dove: `main/script.js`, riga ~11841, in `sincronizzaDisplayLive`

**Vecchio:**
```js
prezzo: p.sconto ? (calcolaPrezzoConSconto(p) / p.quantita) : p.prezzo, // prezzo unitario calcolato
```
**Nuovo:**
```js
prezzo: p.prezzo, // prezzo unitario di listino
prezzoRiga: calcolaPrezzoConSconto(p, comandaCorrente), // BUG-40: totale riga già scontato (come nel carrello)
```

### BUG-41 — PDF statistiche: colonna Data/Ora compilata
Dove: `main/script.js`, riga ~10898, in `generaPdf`

**Vecchio:**
```js
const ts = c.timestamp || 0;
const date = ts ? new Date(ts) : null;
```
**Nuovo:**
```js
const ts = c.timestamp || c.data || 0; // BUG-41: analizzaComande salva l'ora in "data"
const date = ts ? new Date(ts) : null;
```

### BUG-42 — Grafico fasce orarie svuotato quando non ci sono comande
Dove: `main/script.js`, riga ~11012, in `generaGraficoFasceOrarie`
Aggiornata poi da BUG-42b: (segue BUG-42) Turno senza comande: anche l'export Excel/PDF non mostra più le fasce orarie del turno visto prima.

**Vecchio:**
```js
window.generaGraficoFasceOrarie = function(comandeArray, tipo) {
    if (!comandeArray || comandeArray.length === 0) return;
```
**Nuovo:**
```js
window.generaGraficoFasceOrarie = function(comandeArray, tipo) {
    if (!comandeArray || comandeArray.length === 0) {
        // BUG-42: senza dati il grafico precedente va tolto (prima restava quello vecchio, anche nell'export)
        if (tipo === 'turno' && istanzaGraficoTurno) { istanzaGraficoTurno.destroy(); istanzaGraficoTurno = null; }
        if (tipo === 'globale' && istanzaGraficoGlobale) { istanzaGraficoGlobale.destroy(); istanzaGraficoGlobale = null; }
        window[`datiFasce_${tipo}`] = null; // l'export (Excel/PDF) legge le fasce da qui: senza azzerarle restavano quelle del turno precedente
        const divTopVuoto = document.getElementById(tipo === 'turno' ? 'topProdottiTurno' : 'topProdottiGlobale');
        if (divTopVuoto) divTopVuoto.innerHTML = "";
        return;
    }
```

### BUG-62 — Export prima del caricamento statistiche: messaggio invece di errore
Dove: `main/script.js`, riga ~10495, in `esportaStatistiche`
Aggiornata poi da BUG-62b: (segue BUG-62) Esporta PDF/Excel prima di aver aperto le statistiche: messaggio invece di errore.

**Vecchio:**
```js
window.esportaStatistiche = function(tipo, formato) {
    if (tipo === 'globale') {
```
**Nuovo:**
```js
window.esportaStatistiche = function(tipo, formato) {
    // BUG-62: se le statistiche non sono ancora state calcolate non c'è niente da esportare
    const statDaEsportare = tipo === 'globale' ? window.statisticheGlobale : window.statisticheTurno;
    // all'avvio statisticheTurno/Globale valgono {} (oggetto vuoto): senza totaleComande non sono ancora state calcolate
    if (!statDaEsportare || statDaEsportare.totaleComande === undefined) {
        notify("Nessuna statistica disponibile", "warn");
        return;
    }
    if (tipo === 'globale') {
```

### BUG-50 — Badge della tab chat per i nuovi messaggi
Dove: `main/script.js`, riga ~11983, in `notify`

**Vecchio:**
```js
if (msgLower.includes("nuovo messaggio") && window.aggiungiNotificaBadge) window.aggiungiNotificaBadge("chat");
```
**Nuovo:**
```js
// BUG-50: la notifica della chat è "💬 Nuovo da …" o "🔒 Privato da …"
if ((msgLower.includes("nuovo messaggio") || msgLower.includes("nuovo da ") || msgLower.includes("privato da ")) && window.aggiungiNotificaBadge) window.aggiungiNotificaBadge("chat");
```

### BUG-56 — Filtro orario: intervalli a cavallo della mezzanotte (es. 22:00 → 02:00)
Dove: `main/script.js`, riga ~6231, in `applicaFiltriAvanzati`

**Vecchio:**
```js
if (orarioOrdine) {
    if (orarioDa && orarioOrdine < orarioDa) mostra = false;
    if (orarioA && orarioOrdine > orarioA) mostra = false;
} else {
```
**Nuovo:**
```js
if (orarioOrdine) {
    const o = orarioOrdine.slice(0, 5); // "HH:MM" come i campi orario
    if (orarioDa && orarioA && orarioDa > orarioA) {
        // BUG-56: intervallo che passa la mezzanotte → vale se è dopo "Da" OPPURE prima di "A"
        if (o < orarioDa && o > orarioA) mostra = false;
    } else {
        if (orarioDa && o < orarioDa) mostra = false;
        if (orarioA && o > orarioA) mostra = false;
    }
} else {
```

### BUG-65 — Scontrino: "*** DA ASPORTO ***" anche per preordini Deliveroo ed Evento
Dove: `main/script.js`, riga ~12749, in `stampaComanda`

**Vecchio:**
```js
if (cliente && cliente.commento && cliente.commento.toUpperCase().includes("ASPORTO")) {
```
**Nuovo:**
```js
if (cliente && cliente.commento && /ASPORTO|DELIVEROO|EVENTO/.test(cliente.commento.toUpperCase())) { // BUG-65
```

### BUG-74 — Archiviazione con nome vuoto: il turno si chiama "Turno …" come proposto
Dove: `main/script.js`, riga ~1934, in `apriModaleArchiviazione`

**Vecchio:**
```js
const nomeTurno = document.getElementById("nomeTurnoInput").value.trim() || defaultName;
```
**Nuovo:**
```js
const nomeTurno = document.getElementById("nomeTurnoInput").value.trim() || ("Turno " + defaultName);
```

### BUG-79 — Nessun errore se lo stato utente non esiste (es. subito dopo un ripristino)
Dove: `main/script.js`, riga ~2604, in `evento click di #loginBtn`

**Vecchio:**
```js
const status = snap.val();

if (status.state === "offline") {
```
**Nuovo:**
```js
const status = snap.val();
if (!status) return; // N13: dopo un ripristino/reset il nodo può non esistere

if (status.state === "offline") {
```

### BUG-36 — Svuotando il nome di un Extra si spegne davvero il reparto (extraNAbilitato)
Dove: `main/script.js`, riga ~10131, in `modificaNomeExtra`

**Vecchio:**
```js
await db.ref(`impostazioni/${ruolo}`).set(false); 
```
**Nuovo:**
```js
await db.ref(`impostazioni/${ruolo}Abilitato`).set(false); // BUG-36: prima scriveva impostazioni/extraN
```

### BUG-04 — Cancella comande: il registro attività resta; gli archivi si cancellano solo con Sistema giornate ON
Dove: `main/script.js`, riga ~885, in `initImpostazioniToggle`

**Vecchio:**
```js
                     await db.ref("impostazioni/fondoCassa").remove(); 
await db.ref("system_logs").remove();
                     
                     // 2. Cancella l'intero archivio delle giornate (se abilitato)
                     await db.ref("storico_giornate").remove();
```
**Nuovo:**
```js
await db.ref("impostazioni/fondoCassa").remove();
// BUG-04: il registro attività NON si cancella più qui (ha il suo pulsante "Svuota log")

// 2. Cancella l'intero archivio delle giornate SOLO se il sistema a giornate è attivo (come dice il messaggio)
if (window.settings && window.settings.sistemaGiornateAbilitato) await db.ref("storico_giornate").remove();
```

### BUG-03a — Popup fondo cassa obbligatorio: non si chiude con click fuori/ESC
Dove: `main/script.js`, riga ~3319, in `gestisciFondoCassa`

**Vecchio:**
```js
overlay.id = "modaleFondoCassa";
```
**Nuovo:**
```js
overlay.id = "modaleFondoCassa";
overlay.dataset.obbligatorio = "true"; // BUG-03
```

### BUG-03b — Mansionario obbligatorio al logout: non si chiude con click fuori/ESC
Dove: `main/script.js`, riga ~14667, in `apriPopupMansionario`

**Vecchio:**
```js
modal.innerHTML = html;
overlay.appendChild(modal);
document.body.appendChild(overlay);

// Riabilitiamo le spunte
```
**Nuovo:**
```js
modal.innerHTML = html;
overlay.appendChild(modal);
if (isObbligatorio) overlay.dataset.obbligatorio = "true"; // BUG-03
document.body.appendChild(overlay);

// Riabilitiamo le spunte
```

### BUG-17 — Invio = invia comanda solo con scorciatoie ON e mai mentre si scrive in chat o nei campi di ricerca
Dove: `main/script.js`, riga ~13885, in `evento keydown della pagina`

**Vecchio:**
```js
if (e.key === "Enter" && window.isLoggedInCassa) {
    const tabAggiungi = document.getElementById("aggiungiComandaTab");
    if (tabAggiungi && tabAggiungi.classList.contains("active")) {
        // Impedisce di inviare la comanda se stiamo cercando qualcosa nella barra di ricerca
        if (e.target.id !== "cercaComandaCassa") {
```
**Nuovo:**
```js
// N14: Invio nella casella della chat manda il messaggio
if (e.key === "Enter" && e.target && e.target.id && e.target.id.startsWith("chatInput")) {
    e.preventDefault();
    const btnChat = document.getElementById(e.target.id.replace("chatInput", "chatSend") + "Btn");
    if (btnChat) btnChat.click();
    return;
}
// BUG-17: l'Invio che spedisce la comanda è una scorciatoia → solo con Scorciatoie tastiera ON
if (e.key === "Enter" && window.isLoggedInCassa && window.settings && window.settings.scorciatoieTastiera) {
    const tabAggiungi = document.getElementById("aggiungiComandaTab");
    if (tabAggiungi && tabAggiungi.classList.contains("active")) {
        // Impedisce di inviare la comanda se stiamo scrivendo in un campo di ricerca/filtro
        if (!(e.target.id || "").startsWith("cerca")) {
```

### BUG-51 — Alt+C svuota il carrello (la funzione mancava)
Dove: `main/script.js`, riga ~13816, in `svuotaCarrello`

**Vecchio:**
```js
// ================= GESTIONE TASTIERA (ESC / ENTER) =================
```
**Nuovo:**
```js
// BUG-51: Alt+C chiamava svuotaCarrello(), che non esisteva
window.svuotaCarrello = function() {
    if (!comandaCorrente || comandaCorrente.length === 0) return;
    comandaCorrente = [];
    if (typeof window.rimuoviScontoGlobaleCassa === "function") window.rimuoviScontoGlobaleCassa();
    if (typeof resetPagamentoMisto === "function") resetPagamentoMisto();
    aggiornaComandaCorrente();
    if (typeof sincronizzaDisplayLive === "function") sincronizzaDisplayLive();
    notify("🧹 Carrello svuotato", "info");
};
// ================= GESTIONE TASTIERA (ESC / ENTER) =================
```

### BUG-70 — Scarti: id completo nel registro e niente doppio scalo se il salvataggio del registro fallisce
Dove: `main/script.js`, riga ~14851, in `apriPopupScarti`

**Vecchio:**
```js
// Salviamo il log per lo storico (utile per le statistiche admin future)
await db.ref("scarti").push({
    tipo: selectVal.split("_")[0], // "ing" o "menu"
    id_oggetto: selectVal.split("_")[1],
    nome: itemName,
    quantita: qty,
    reparto: reparto,
    timestamp: Date.now(),
    operatore_uid: uid || "sconosciuto"
});
```
**Nuovo:**
```js
// Salviamo il log per lo storico (utile per le statistiche admin future)
// N4: le scorte sono GIÀ state scalate: se il registro non si salva (es. regole Firebase) non si deve
// ripetere lo scarto, altrimenti "Riprova" scala due volte. L'id viene preso intero (può contenere "_").
try {
    await db.ref("scarti").push({
        tipo: selectVal.split("_")[0], // "ing" o "menu"
        id_oggetto: selectVal.slice(selectVal.indexOf("_") + 1),
        nome: itemName,
        quantita: qty,
        reparto: reparto,
        timestamp: Date.now(),
        operatore_uid: uid || "sconosciuto"
    });
} catch (errLog) {
    console.warn("Registro scarti non salvato:", errLog);
}
```

### BUG-14b — Statistiche: "Prendi X paga Y" calcolato sull'intera comanda come in cassa
Dove: `main/script.js`, riga ~10207, in `analizzaComande`

**Vecchio:**
```js
(c.piatti || []).forEach(p => {
    const q = Number(p.quantita || 0);
    const prezzoTot = calcolaPrezzoConSconto(p); // sconto singolo (del piatto) già applicato
```
**Nuovo:**
```js
const piattiComanda = Array.isArray(c.piatti) ? c.piatti : Object.values(c.piatti || {}); // N12: vecchi backup con piatti come oggetto
piattiComanda.forEach(p => {
    const q = Number(p.quantita || 0);
    const prezzoTot = calcolaPrezzoConSconto(p, piattiComanda); // sconto singolo (del piatto) già applicato, X paga Y su tutta la comanda (BUG-14)
```

### BUG-49 — Statistiche: ingredienti effettivi (senza i "tolti") e contorni dei combo contati
Dove: `main/script.js`, riga ~10250, in `analizzaComande`

**Vecchio:**
```js
// Calcolo ingredienti base (per la tabella Ingredienti x Utilizzo)
(p.ingredienti || []).forEach(ing => {
    const qty = (Number(ing.qtyPerUnit) || 1) * q;
    ingrMap[ing.nome] = (ingrMap[ing.nome] || 0) + qty;
    // Anche l'incasso per ingrediente assorbe lo sconto globale
    incassiIngredienti[ing.nome] = (incassiIngredienti[ing.nome] || 0) + prezzoEffettivo;
});

// Aggiungiamo al conteggio ingredienti anche le "Aggiunte"
(p.varianti || []).filter(v => v.tipo === "aggiunta").forEach(v => {
    const qty = (Number(v.qty) || 1) * q;
    ingrMap[v.nome] = (ingrMap[v.nome] || 0) + qty;
});
```
**Nuovo:**
```js
// BUG-49: ingredienti realmente usati = base - "senza" + aggiunte (stessa logica dello scalo magazzino)
getIngredientiEffettivi(p).forEach(ing => {
    const nomeIng = ing.nome || ing.id;
    ingrMap[nomeIng] = (ingrMap[nomeIng] || 0) + (Number(ing.qty) || 1) * q;
});
// Anche l'incasso per ingrediente assorbe lo sconto globale
(p.ingredienti || []).forEach(ing => {
    incassiIngredienti[ing.nome] = (incassiIngredienti[ing.nome] || 0) + prezzoEffettivo;
});
// BUG-49: i contorni dei combo contano come piatti preparati (incasso già nel piatto principale) e consumano ingredienti
(p.contorniScelti || []).forEach(cont => {
    if (!cont || !cont.nome) return;
    if (!piattiMap[cont.nome]) piattiMap[cont.nome] = { quantita: 0, incasso: 0 };
    piattiMap[cont.nome].quantita += q;
    const baseCont = (window.menuData && cont.id && window.menuData[cont.id]) ? window.menuData[cont.id].ingredienti : cont.ingredienti;
    getIngredientiEffettivi({ ingredienti: baseCont || [], varianti: cont.varianti || [] }).forEach(ing => {
        const nomeIng = ing.nome || ing.id;
        ingrMap[nomeIng] = (ingrMap[nomeIng] || 0) + (Number(ing.qty) || 1) * q;
    });
});
```

### BUG-49b — (segue) elenco piatti della comanda anche per vecchi backup
Dove: `main/script.js`, riga ~10291, in `analizzaComande`

**Vecchio:**
```js
piatti: (c.piatti || []).map(p => p.quantita + "x " + p.nome).join(", "),
data: c.data || c.ora || c.timestamp || "", // <-- FIX: recupera la data corretta
```
**Nuovo:**
```js
piatti: piattiComanda.map(p => p.quantita + "x " + p.nome).join(", "),
data: c.data || c.ora || c.timestamp || "", // <-- FIX: recupera la data corretta
```

### BUG-81 — Dopo una comanda da asporto il campo Tavolo torna utilizzabile
Dove: `main/script.js`, riga ~11795, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
if (checkAsporto) checkAsporto.checked = false;
```
**Nuovo:**
```js
if (checkAsporto) checkAsporto.checked = false;
// N17: togliendo la spunta via codice l'evento "change" non parte, quindi il campo Tavolo restava
// disabilitato (grigio) e con "Richiedi tavolo" ON non si poteva più inviare la comanda successiva
const inputTavoloRiattiva = document.getElementById("numeroTavoloCassa");
if (inputTavoloRiattiva) { inputTavoloRiattiva.disabled = false; inputTavoloRiattiva.style.backgroundColor = ""; }
```

### BUG-85 — Nessun invio comanda a rete staccata (anche da tastiera con lo schermo bloccato)
Dove: `main/script.js`, riga ~11545, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
inviaBtn.addEventListener("click", async () => {
    const num = numInput ? numInput.value.trim() : "";
```
**Nuovo:**
```js
inviaBtn.addEventListener("click", async () => {
    // PAR-89: offline lo schermo è bloccato al mouse ma Alt+I/Invio arrivano lo stesso: non si invia
    if (!navigator.onLine) { notify("📡 Sei offline: la comanda NON è stata inviata.", "error"); return; }
    const num = numInput ? numInput.value.trim() : "";
```

### BUG-83 — Scorciatoie Alt+… disattivate mentre è aperto un popup o lo schermo offline
Dove: `main/script.js`, riga ~14136, in `evento keydown della pagina`

**Vecchio:**
```js
if (!window.settings.scorciatoieTastiera) return;
   if (e.altKey) {
       const key = e.key.toLowerCase();
```
**Nuovo:**
```js
if (!window.settings.scorciatoieTastiera) return;
   if (e.altKey) {
       const key = e.key.toLowerCase();
       // PAR-02 / PAR-89: con un popup aperto (varianti, combo, modifica…) o con lo schermo offline le scorciatoie
       // non devono agire sulla schermata sotto (es. Alt+I inviava la comanda col popup varianti aperto)
       const comboAperto = document.getElementById("popupCombo")?.style.display === "flex";
       const popupAperto = [...document.querySelectorAll(".modal-overlay, #popupVisibilitaPreordini, #modal-sommario")]
           .some(m => m.style.display !== "none" && !m.classList.contains("hidden") && m.id !== "loader" && m.id !== "offlineLoader");
       const schermoOffline = typeof offlineLoader !== "undefined" && offlineLoader && offlineLoader.style.display === "flex";
       if (schermoOffline || ((comboAperto || popupAperto) && key !== "h")) return;
```

### BUG-84a — Popup Modifica comanda: Invio non salva per sbaglio
Dove: `main/script.js`, riga ~7054, in `modificaComanda`

**Vecchio:**
```js
const overlayEdit = document.createElement("div");
overlayEdit.className = "modal-overlay";
```
**Nuovo:**
```js
const overlayEdit = document.createElement("div");
overlayEdit.className = "modal-overlay";
overlayEdit.dataset.invioNonConferma = "true"; // PAR-88: qui si salva solo col pulsante
```

### BUG-84b — (segue) il tasto Invio ignora i popup marcati "invioNonConferma"
Dove: `main/script.js`, riga ~13869, in `evento keydown della pagina`

**Vecchio:**
```js
else if (e.key === "Enter") {
    e.preventDefault();
    // Cerca il bottone di conferma/salvataggio 
```
**Nuovo:**
```js
else if (e.key === "Enter") {
    e.preventDefault();
    if (modaleAttivo.dataset.invioNonConferma === "true") return; // PAR-88
    // Cerca il bottone di conferma/salvataggio 
```

### BUG-82 — Annulla ultima vendita usa la comanda com'è ORA (se l'Admin l'ha modificata o eliminata)
Dove: `main/script.js`, riga ~11462, in `avviaTimerAnnullamento`

**Vecchio:**
```js
if (!window.ultimaComandaDaAnnullare) return;
const id = window.ultimaComandaDaAnnullare.id;
const c = window.ultimaComandaDaAnnullare.dati;
window.ultimaComandaDaAnnullare = null;

showLoader();
try {
```
**Nuovo:**
```js
if (!window.ultimaComandaDaAnnullare) return;
const id = window.ultimaComandaDaAnnullare.id;
let c = window.ultimaComandaDaAnnullare.dati;
window.ultimaComandaDaAnnullare = null;

showLoader();
try {
    // N18 (PAR-79): prima si usava la copia salvata all'invio → se l'Admin aveva già tolto/aggiunto piatti
    // il magazzino tornava sbagliato e la modifica si perdeva. Ora si legge la comanda attuale.
    const snapAttuale = await db.ref("comande/" + id).once("value");
    if (!snapAttuale.exists()) {
        notify("ℹ️ La comanda è già stata eliminata: non c'è niente da annullare.", "warn");
        return;
    }
    c = snapAttuale.val();
    if (!Array.isArray(c.piatti)) c.piatti = Object.values(c.piatti || {});
```

### BUG-09 — Salva in Modifica comanda: tornano "da fare" solo i reparti i cui piatti sono cambiati (Extra compresi) e il totale si aggiorna
Dove: `main/script.js`, riga ~7418, in `modificaComanda`
Aggiornata poi da BUG-45b: (segue) Modifica comanda aggiorna i reparti coinvolti.

**Vecchio:**
```js
} else {
    const ciboNuovo = comandaTemp.piatti.some(p => p.categoria !== "bevande" && !p.categoria.toLowerCase().includes("snack"));
    const bereNuovo = comandaTemp.piatti.some(p => p.categoria === "bevande");
    const snackNuovo = comandaTemp.piatti.some(p => (p.categoria && (p.categoria.toLowerCase().includes("snack") || p.categoria.toLowerCase().includes("fritti"))) || (p.tipo && p.tipo.toLowerCase() === "snack"));
    const extra1Nuovo = comandaTemp.piatti.some(p => p.categoria === "extra1" || p.tipo === "extra1");
    const extra2Nuovo = comandaTemp.piatti.some(p => p.categoria === "extra2" || p.tipo === "extra2");
    const extra3Nuovo = comandaTemp.piatti.some(p => p.categoria === "extra3" || p.tipo === "extra3");

    const updateData = {
        piatti: comandaTemp.piatti,
        statoCucina: ciboNuovo ? "da fare" : "completato",
        statoBere: bereNuovo ? "da fare" : "completato"
    };
    
    if (snackNuovo) updateData.statoSnack = "da fare"; else updateData.statoSnack = null;
    if (extra1Nuovo) updateData.statoExtra1 = "da fare"; else updateData.statoExtra1 = null;
    if (extra2Nuovo) updateData.statoExtra2 = "da fare"; else updateData.statoExtra2 = null;
    if (extra3Nuovo) updateData.statoExtra3 = "da fare"; else updateData.statoExtra3 = null;

    await db.ref("comande/" + id).update(updateData);
```
**Nuovo:**
```js
} else {
    // BUG-09: si usa lo stesso instradamento dei monitor (separaComanda) e si confrontano i piatti
    // di ogni reparto prima/dopo: torna "da fare" SOLO il reparto che ha piatti nuovi o cambiati.
    const firmaReparto = arr => JSON.stringify((arr || []).map(p => [
        p.nome, p.quantita || 1, p.isMainHere !== false,
        (p.varianti || []).filter(Boolean).map(v => v.tipo + ":" + v.nome).sort(),
        (p.contorniScelti || []).filter(Boolean).map(cc => cc.nome + ":" + (cc.varianti || []).filter(Boolean).map(v => v.tipo + v.nome).join(","))
    ]).sort());
    const piattiPrimaArr = Array.isArray(comanda.piatti) ? comanda.piatti : Object.values(comanda.piatti || {});
    const repPrima = separaComanda(piattiPrimaArr);
    const repDopo = separaComanda(comandaTemp.piatti);
    const repartiStato = [["cibo", "statoCucina", "cucina"], ["bere", "statoBere", "bere"], ["snack", "statoSnack", "snack"],
                          ["extra1", "statoExtra1", "extra1"], ["extra2", "statoExtra2", "extra2"], ["extra3", "statoExtra3", "extra3"]];

    const updateData = { piatti: comandaTemp.piatti };
    const repartiPresenti = {};
    repartiStato.forEach(([chiave, statoKey, rep]) => {
        repartiPresenti[chiave] = repDopo[chiave].length > 0;
        if (!repartiPresenti[chiave]) {
            updateData[statoKey] = (statoKey === "statoCucina" || statoKey === "statoBere") ? "completato" : null;
        } else if (!comanda[statoKey] || firmaReparto(repPrima[chiave]) !== firmaReparto(repDopo[chiave])) {
            updateData[statoKey] = "da fare";
            updateData["spunte/" + statoKey] = null;
            updateData["timestampFine_" + rep] = null;
        }
    });
    updateData.repartiCoinvolti = repartiStato.filter(([chiave]) => repartiPresenti[chiave]).map(([, , rep]) => rep); // BUG-45
    const snackNuovo = repartiPresenti.snack, extra1Nuovo = repartiPresenti.extra1,
          extra2Nuovo = repartiPresenti.extra2, extra3Nuovo = repartiPresenti.extra3;

    // Totale aggiornato (sconti del piatto, X paga Y su tutta la comanda, sconto globale)
    let totBaseMod = comandaTemp.piatti.reduce((s, p) => s + (calcolaPrezzoConSconto(p, comandaTemp.piatti) || 0), 0);
    let totMod = totBaseMod;
    const sgMod = comanda.scontoGlobale;
    if (sgMod) {
        if (sgMod.tipo === "gratis") totMod = 0;
        else if (sgMod.tipo === "percentuale") totMod = totBaseMod - totBaseMod * sgMod.valore / 100;
        else if (sgMod.tipo === "fisso") totMod = totBaseMod - sgMod.valore;
        if (totMod < 0) totMod = 0;
    }
    updateData.totale = Math.round(totMod * 100) / 100;

    await db.ref("comande/" + id).update(updateData);
```

### BUG-14c — Totale nel popup Modifica comanda con "X paga Y" su tutta la comanda
Dove: `main/script.js`, riga ~7236, in `modificaComanda`

**Vecchio:**
```js
    totale += calcolaPrezzoConSconto(p);
});

totDiv.innerHTML = `<b>Totale: €${totale.toFixed(2)}</b>`;
```
**Nuovo:**
```js
    totale += calcolaPrezzoConSconto(p, comandaTemp.piatti);
});

totDiv.innerHTML = `<b>Totale: €${totale.toFixed(2)}</b>`;
```

### BUG-28 — Pagamento "per articoli" con sconto globale: i prezzi degli articoli sono ridotti in proporzione e la somma torna
Dove: `main/script.js`, riga ~15396, in `generaListaArticoliDaDividere`

**Vecchio:**
```js
listaPiatti.forEach((p, indexOriginale) => {
    let prz = calcolaPrezzoConSconto(p) / p.quantita; 
    for(let i=0; i<p.quantita; i++) {
        window.articoliScomposti.push({
            nome: p.nome,
            prezzo: prz,
            pagato: false
        });
    }
});
renderizzaArticoliDaDividere();
```
**Nuovo:**
```js
listaPiatti.forEach((p, indexOriginale) => {
    let prz = calcolaPrezzoConSconto(p, listaPiatti) / p.quantita; // BUG-14: X paga Y su tutta la comanda
    for(let i=0; i<p.quantita; i++) {
        window.articoliScomposti.push({
            nome: p.nome,
            prezzo: prz,
            pagato: false
        });
    }
});
// BUG-28: con uno sconto globale la somma degli articoli non era mai uguale al totale da pagare → impossibile confermare.
// Si ripartisce lo sconto in proporzione sui singoli articoli.
const totaleDovutoArticoli = parseFloat((document.getElementById("contoMistoTotaleDovuto")?.innerText || "").replace("€", ""));
const sommaArticoli = window.articoliScomposti.reduce((s, a) => s + a.prezzo, 0);
if (!isNaN(totaleDovutoArticoli) && sommaArticoli > 0 && Math.abs(sommaArticoli - totaleDovutoArticoli) > 0.005) {
    const fattoreArticoli = totaleDovutoArticoli / sommaArticoli;
    window.articoliScomposti.forEach(a => { a.prezzo = a.prezzo * fattoreArticoli; });
}
renderizzaArticoliDaDividere();
```

### BUG-43 — Sezione Spese: incasso calcolato come nelle Statistiche (sconti globali compresi) su turno attuale + turni archiviati
Dove: `main/script.js`, riga ~15202, in `caricaSpeseAdmin`

**Vecchio:**
```js
db.ref("comande").on("value", snap => {
    let totIncassi = 0;
    snap.forEach(s => {
        const c = s.val();
        if (c.piatti) {
            c.piatti.forEach(p => {
                const q = p.quantita || 1;
                const prezzoRiga = typeof calcolaPrezzoConSconto === "function" 
                    ? calcolaPrezzoConSconto(p) 
                    : (p.prezzo + (p.extraPrezzo || 0)) * q;
                totIncassi += prezzoRiga;
            });
        }
    });
    globaleIncassoLordo = totIncassi;
    aggiornaRiepilogoSpese();
});
```
**Nuovo:**
```js
db.ref("comande").on("value", async snap => {
    // BUG-43: prima sommava solo le comande correnti e ignorava lo sconto globale, mentre le spese sono di tutto
    // l'evento. Ora: stesso calcolo delle Statistiche (analizzaComande) su turno attuale + turni archiviati.
    const comandeTutte = { ...(snap.val() || {}) };
    try {
        const storicoSpese = (await db.ref("storico_giornate").once("value")).val() || {};
        Object.values(storicoSpese).forEach(t => { if (t && t.comande) Object.assign(comandeTutte, t.comande); });
    } catch (e) { console.warn("Spese: archivio non leggibile", e); }
    globaleIncassoLordo = analizzaComande(comandeTutte, 0).totaleIncasso || 0;
    aggiornaRiepilogoSpese();
});
```

### BUG-73a — Backup manuale sul Cloud senza i backup precedenti dentro (prima cresceva a ogni salvataggio)
Dove: `main/script.js`, riga ~12428, in `click di backupDbBtn`

**Vecchio:**
```js
const snap = await db.ref().once("value");
const fullData = snap.val() || {};

const dataKey = Date.now();
```
**Nuovo:**
```js
const snap = await db.ref().once("value");
const fullData = { ...(snap.val() || {}) };
delete fullData.cloud_backups; // N7: niente backup dentro al backup
delete fullData.displayLive;

const dataKey = Date.now();
```

### BUG-73b — La pulizia automatica tiene gli ultimi 2 backup AUTOMATICI e non cancella più quelli manuali
Dove: `main/script.js`, riga ~14320, in `eseguiAutoBackupCloud`

**Vecchio:**
```js
const keys = Object.keys(backups).sort((a, b) => backups[a].timestamp - backups[b].timestamp); // Dal più vecchio al più nuovo
```
**Nuovo:**
```js
const keys = Object.keys(backups).filter(k => !backups[k].label) // N7: solo i backup automatici (i manuali hanno "label")
    .sort((a, b) => backups[a].timestamp - backups[b].timestamp); // Dal più vecchio al più nuovo
```

### BUG-63k — Lista comande cassa: nota come testo
Dove: `main/script.js`, riga ~5468, in `caricaComandeCassa`

**Vecchio:**
```js
${c.note ? `<div style="margin-left:20px; font-style:italic; color:#555;">Note: ${c.note}</div>` : ""}
```
**Nuovo:**
```js
${c.note ? `<div style="margin-left:20px; font-style:italic; color:#555;">Note: ${escapeHtml(c.note)}</div>` : ""}
```

### BUG-63l — Gestione comande Admin: nota e tavolo come testo
Dove: `main/script.js`, riga ~6468, in `caricaGestioneComandeAdmin`

**Vecchio:**
```js
noteDiv.innerHTML = `<i>Note: ${c.note}</i>`;
```
**Nuovo:**
```js
noteDiv.innerHTML = `<i>Note: ${escapeHtml(c.note)}</i>`;
```

### BUG-63m — (segue) tavolo nella lista Admin
Dove: `main/script.js`, riga ~6441, in `caricaGestioneComandeAdmin`

**Vecchio:**
```js
(🪑 Tav: ${c.tavolo})</span>`;
```
**Nuovo:**
```js
(🪑 Tav: ${escapeHtml(c.tavolo)})</span>`;
```

### BUG-63n — Monitor: nome piatto e nota del piatto come testo
Dove: `main/script.js`, riga ~7996, in `caricaComandePerRuolo`

**Vecchio:**
```js
textDiv.innerHTML = `<span> ${i.quantita}x ${nomePulito}</span>${variantiHtml}`;

if (i.note && i.note.trim() !== "") {
    textDiv.innerHTML += `<div style="margin-top:2px;"><small style="color:#d9534f; margin-left:10px;">📝 Note: ${i.note}</small></div>`;
```
**Nuovo:**
```js
textDiv.innerHTML = `<span> ${i.quantita}x ${escapeHtml(nomePulito)}</span>${variantiHtml}`;

if (i.note && i.note.trim() !== "") {
    textDiv.innerHTML += `<div style="margin-top:2px;"><small style="color:#d9534f; margin-left:10px;">📝 Note: ${escapeHtml(i.note)}</small></div>`;
```

### BUG-45a — La comanda salva i reparti che devono davvero prepararla (dopo l'instradamento) per il tracker cliente
Dove: `main/script.js`, riga ~11735, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
statoExtra3: extra3.length > 0 ? "da fare" : "completato",
timestamp: Date.now(),
orario: orario,
```
**Nuovo:**
```js
statoExtra3: extra3.length > 0 ? "da fare" : "completato",
// BUG-45: reparti che preparano davvero la comanda (dopo i dirottamenti) → li usa il tracker stato-ordine
repartiCoinvolti: Object.entries({ cucina: cibo, bere, snack, extra1, extra2, extra3 }).filter(([, a]) => a.length > 0).map(([r]) => r),
timestamp: Date.now(),
orario: orario,
```

### BUG-25 — Aggiunta per nome: il nuovo pezzo si somma solo a una riga NON personalizzata
Dove: `main/script.js`, riga ~4036, in `caricaMenuCassa`

**Vecchio:**
```js
const esiste = comandaCorrente.find(i => i.nome === item.nome);
if (esiste) {
    esiste.quantita += quant;
```
**Nuovo:**
```js
// BUG-25: non unire il pezzo nuovo a una riga con varianti/contorni/note (es. "senza Cipolla")
const esiste = comandaCorrente.find(i => i.nome === item.nome
    && !(i.varianti && i.varianti.length) && !(i.contorniScelti && i.contorniScelti.length) && !i.note);
if (esiste) {
    esiste.quantita += quant;
```

### BUG-26 — Chiusura servizio: si blocca il piatto in base al reparto che lo prepara davvero (dirottamenti compresi)
Dove: `main/script.js`, riga ~4321, in `aggiornaBottoniBloccati`

**Vecchio:**
```js
let repMatch = ctg;
if (ctg === "cibi") repMatch = "cucina";
if (ctg === "bevande") repMatch = "bere";

```
**Nuovo:**
```js
let repMatch = ctg;
if (ctg === "cibi") repMatch = "cucina";
if (ctg === "bevande") repMatch = "bere";
// BUG-26: conta il reparto che PREPARA il piatto (es. Snack spento → Cucina, Extra spento → fallback)
try {
    const sepChiusura = separaComanda([{ nome: item.nome, categoria: item.categoria, tipo: item.tipo, quantita: 1 }]);
    const destChiusura = Object.keys(sepChiusura).find(k => sepChiusura[k].length > 0);
    if (destChiusura) repMatch = destChiusura === "cibo" ? "cucina" : destChiusura;
} catch (e) {}

```

### BUG-27 — Sistema Extra OFF: le righe del carrello restano cliccabili (si possono togliere ingredienti)
Dove: `main/script.js`, riga ~4446, in `aggiornaComandaCorrente`

**Vecchio:**
```js
      if (window.settings.sistemaExtraAbilitato) {
    span.onclick = () => apriPopupVarianti(idx);
    span.title = "Clicca per personalizzare le varianti";
} else {
    span.onclick = null;
    span.style.cursor = "default";
}
```
**Nuovo:**
```js
      if (window.settings.sistemaExtraAbilitato) {
    span.title = "Clicca per personalizzare le varianti";
} // BUG-27: con Sistema Extra OFF la riga resta cliccabile (solo rimozione ingredienti)
```

### BUG-29 — Popup combo: esclusi anche i contorni esauriti o di reparti chiusi
Dove: `main/script.js`, riga ~5052, in `renderListaPiattiCombo`

**Vecchio:**
```js
if (arrayIDValidi.includes(pId) && !p.bloccato) {
    piattiAmmessi.push({ id: pId, ...p });
}
```
**Nuovo:**
```js
if (arrayIDValidi.includes(pId) && !p.bloccato) {
    // BUG-29: niente contorni con ingredienti esauriti o preparati da un reparto chiuso
    const ingDataCombo = window.ingredientData || {};
    const esaurito = (p.ingredienti || []).some(ing => ing && ing.id && ingDataCombo[ing.id] &&
        (ingDataCombo[ing.id].disponibile === false || ingDataCombo[ing.id].rimanente === 0));
    let repChiuso = false;
    try {
        const sepC = separaComanda([{ nome: p.nome, categoria: p.categoria, tipo: p.tipo, quantita: 1 }]);
        const destC = Object.keys(sepC).find(k => sepC[k].length > 0);
        repChiuso = !!(destC && window.repartiChiusi && window.repartiChiusi[destC === "cibo" ? "cucina" : destC] === true);
    } catch (e) {}
    if (!esaurito && !repChiuso) piattiAmmessi.push({ id: pId, ...p });
}
```

### BUG-31a — Esaurito ricorda la quantità che c'era…
Dove: `main/script.js`, riga ~5674, in `caricaIngredienti`

**Vecchio:**
```js
await db.ref(`ingredienti/${ing.id}`).update({ rimanente: 0, disponibile: false });
```
**Nuovo:**
```js
await db.ref(`ingredienti/${ing.id}`).update({ rimanente: 0, disponibile: false, rimanentePrecedente: ing.rimanente > 0 ? ing.rimanente : (ing.rimanentePrecedente || null) });
```

### BUG-31b — …e Disponibile la ripristina (illimitato solo se prima non c'era una quantità)
Dove: `main/script.js`, riga ~5667, in `caricaIngredienti`

**Vecchio:**
```js
await db.ref(`ingredienti/${ing.id}`).update({ rimanente: null, disponibile: true });
```
**Nuovo:**
```js
await db.ref(`ingredienti/${ing.id}`).update({ rimanente: ing.rimanentePrecedente > 0 ? ing.rimanentePrecedente : null, disponibile: true, rimanentePrecedente: null }); // BUG-31
```

### BUG-32 — Bottone "✏️ Modifica" ingrediente visibile anche con Sistema Extra OFF
Dove: `main/script.js`, riga ~5896, in `caricaIngredienti`

**Vecchio:**
```js
if (window.settings.sistemaExtraAbilitato) {
    row.appendChild(btnExtra);
}
```
**Nuovo:**
```js
row.appendChild(btnExtra); // BUG-32: nome, categoria e unità si devono poter modificare sempre
```

### BUG-33 — Nuovo piatto: quantità ingredienti decimali (0,5) come nella modifica
Dove: `main/script.js`, riga ~5992, in `renderIngredientOptionsForCategory`

**Vecchio:**
```js
qty.min = 1;
qty.value = (window.selectedMap && window.selectedMap[it.id]) ? window.selectedMap[it.id] : 1;
```
**Nuovo:**
```js
qty.min = "0.01";
qty.step = "any"; // BUG-33
qty.value = (window.selectedMap && window.selectedMap[it.id]) ? window.selectedMap[it.id] : 1;
```

### BUG-33b — (segue) parseFloat invece di parseInt
Dove: `main/script.js`, riga ~6000, in `renderIngredientOptionsForCategory`

**Vecchio:**
```js
if (chk.checked) window.selectedMap[it.id] = parseInt(qty.value) || 1;
```
**Nuovo:**
```js
if (chk.checked) window.selectedMap[it.id] = parseFloat(String(qty.value).replace(",", ".")) > 0 ? parseFloat(String(qty.value).replace(",", ".")) : 1;
```

### BUG-35a — Nuovo piatto: prezzo negativo rifiutato
Dove: `main/script.js`, riga ~9617, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
if (!nome || isNaN(prezzo)) {
    notify("Inserisci nome e prezzo validi!", "warn");
```
**Nuovo:**
```js
if (!nome || isNaN(prezzo) || prezzo < 0) { // BUG-35
    notify("Inserisci nome e prezzo validi!", "warn");
```

### BUG-35b — Modifica piatto: prezzo negativo rifiutato
Dove: `main/script.js`, riga ~9993, in `modificaPiattoMenu`

**Vecchio:**
```js
if (!newName || isNaN(newPrezzo)) {
    notify("Nome e prezzo validi sono obbligatori.", "warn");
```
**Nuovo:**
```js
if (!newName || isNaN(newPrezzo) || newPrezzo < 0) { // BUG-35
    notify("Nome e prezzo validi sono obbligatori.", "warn");
```

### BUG-35c — Modifica piatto: "contorni gratis" = 0 resta 0
Dove: `main/script.js`, riga ~9939, in `modificaPiattoMenu`

**Vecchio:**
```js
document.getElementById("editPiattoMaxContorniGratis").value = piatto.maxContorniGratis || 1;
```
**Nuovo:**
```js
document.getElementById("editPiattoMaxContorniGratis").value = piatto.maxContorniGratis ?? 1; // BUG-35: 0 è un valore valido
```

### BUG-78 — Comande con piatti salvati come oggetto (vecchi backup / array con buchi) gestite ovunque passi separaComanda
Dove: `main/script.js`, riga ~3805, in `separaComanda`

**Vecchio:**
```js
function separaComanda(items) {
    if (!Array.isArray(items)) return { cibo: [], bere: [], snack: [], extra1: [], extra2: [], extra3: [] };
```
**Nuovo:**
```js
function separaComanda(items) {
    if (!Array.isArray(items)) items = (items && typeof items === "object") ? Object.values(items) : []; // N12
```

### BUG-77 — Reparto spento con comande ancora da fare: i piatti passano al reparto di destinazione, che torna "da fare"
Dove: `main/script.js`, riga ~6294, in `caricaGestioneComandeAdmin`
Aggiornata poi da BUG-116: Reparto spento con comande in coda: le comande passano subito al reparto di destinazione (prima solo quando cambiava una comanda e con la lista Admin aperta). CON-08: il controllo N11 (BUG-77) stava solo nel ridisegno della lista comande dell'Admin, che parte quando cambia una comanda, non quando si spegne un reparto. Spegnendo la Griglia con 2 comande in coda, la Cucina non le vedeva finché non cambiava un'altra comanda.

**Vecchio:**
```js
// 🔹 Evita loop: aggiorna solo localmente, non scrivere subito su Firebase
if ((!snack || snack.length === 0) && c.statoSnack !== "completato") {
```
**Nuovo:**
```js
// N11 (CON-08): vedi riapriRepartoDestinazione
riapriRepartoDestinazione(c, id);

// 🔹 Evita loop: aggiorna solo localmente, non scrivere subito su Firebase
if ((!snack || snack.length === 0) && c.statoSnack !== "completato") {
```

### BUG-30a — Lista comande in Cassa: anche i piatti dei reparti Extra…
Dove: `main/script.js`

**Vecchio:**
```js
const { cibo, bere, snack } = separaComanda(c.piatti || []);
```
**Nuovo:**
```js
const { cibo, bere, snack, extra1, extra2, extra3 } = separaComanda(c.piatti || []); // BUG-30: anche gli Extra
```

### BUG-30b — (segue) …con il loro stato colorato
Dove: `main/script.js`, riga ~5461, in `caricaComandeCassa`

**Vecchio:**
```js
${window.settings.snackAbilitato ? `<div style="margin-bottom:2px; margin-left:20px;">Snack: ${piattiSnack}</div>` : ''}
${c.note ? `<div style="margin-left:20px; font-style:italic; color:#555;">Note: ${escapeHtml(c.note)}</div>` : ""}
```
**Nuovo:**
```js
${window.settings.snackAbilitato ? `<div style="margin-bottom:2px; margin-left:20px;">Snack: ${piattiSnack}</div>` : ''}
${[["extra1", extra1, "statoExtra1"], ["extra2", extra2, "statoExtra2"], ["extra3", extra3, "statoExtra3"]]
    .filter(([, lista]) => lista && lista.length > 0)
    .map(([rep, lista, k]) => {
        const nomeRep = (window.nomiRepartiExtra && window.nomiRepartiExtra[rep]) || rep;
        const col = c[k] === "completato" ? "green" : c[k] === "in elaborazione" ? "orange" : "red";
        return `<div style="margin-bottom:2px; margin-left:20px;">${escapeHtml(nomeRep)}: ${lista.map(formattaPiatto).join(" | ")} <span style="color:${col}; font-weight:bold;">(${c[k] || "—"})</span></div>`;
    }).join("")}
${c.note ? `<div style="margin-left:20px; font-style:italic; color:#555;">Note: ${escapeHtml(c.note)}</div>` : ""}
```

### PRE-29 — QR tavolo con apostrofo (es. 1'A): il bottone Copia link funziona
Dove: `main/script.js`, riga ~15101, in `apriQRModal`

**Vecchio:**
```js
link += `&t=${encodeURIComponent(tav)}`;
```
**Nuovo:**
```js
link += `&t=${encodeURIComponent(tav).replace(/'/g, "%27")}`; // PRE-29: l'apostrofo rompeva l'onclick di copia
```

### BUG-34 — Nuovo piatto: i tag dieta si leggono dal popup (prima dalle caselle nascoste con lo stesso id)
Dove: `main/script.js`, riga ~9635, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
const newTags = {
    sg: document.getElementById('piattoSG') ? document.getElementById('piattoSG').checked : false,
    sl: document.getElementById('piattoSL') ? document.getElementById('piattoSL').checked : false,
    v: document.getElementById('piattoV') ? document.getElementById('piattoV').checked : false,
    vg: document.getElementById('piattoVG') ? document.getElementById('piattoVG').checked : false
};
```
**Nuovo:**
```js
// BUG-34: in index.html esistono già caselle nascoste con gli stessi id: getElementById prendeva quelle.
// Si usa l'ultima casella con quell'id, cioè quella del popup aperto (aggiunto in fondo alla pagina).
const tagSpuntato = idTag => { const els = document.querySelectorAll("#" + idTag); return els.length ? els[els.length - 1].checked : false; };
const newTags = {
    sg: tagSpuntato('piattoSG'),
    sl: tagSpuntato('piattoSL'),
    v: tagSpuntato('piattoV'),
    vg: tagSpuntato('piattoVG')
};
```

### BUG-73c — Elenco backup Cloud: tolto l'ascolto da initImpostazioniToggle (partiva su ogni dispositivo)…
Dove: `main/script.js`, riga ~1721, in `initImpostazioniToggle`

**Vecchio:**
```js
// Ascoltatore per aggiornare la grafica delle copie Cloud disponibili
db.ref("cloud_backups").on("value", snap => {
    renderCloudBackups(snap.val() || {});
});
```
**Nuovo:**
```js
// Ascoltatore per aggiornare la grafica delle copie Cloud disponibili
// N7: ora parte solo al login dell'Admin (vedi avviaAscoltoBackupCloud): prima ogni dispositivo scaricava tutti i backup
```

### BUG-73d — …e avviato solo al login dell'Admin (nuova funzione avviaAscoltoBackupCloud, da mettere sopra renderCloudBackups)
Dove: `main/script.js`, riga ~14337, in `avviaAscoltoBackupCloud`

**Vecchio:**
```js
function renderCloudBackups(backupsData) {
```
**Nuovo:**
```js
// N7: elenco dei backup Cloud solo per l'Admin (contengono tutto il database)
function avviaAscoltoBackupCloud() {
    db.ref("cloud_backups").off("value");
    db.ref("cloud_backups").on("value", snap => {
        renderCloudBackups(snap.val() || {});
    }, err => console.warn("Backup Cloud non leggibili:", err));
}
function renderCloudBackups(backupsData) {
```

### BUG-73e — (segue) chiamata nel ramo Admin di mostraSchermata
Dove: `main/script.js`, riga ~3026, in `mostraSchermata`

**Vecchio:**
```js
initIngredientiAdminRealtime();
caricaGestioneComandeAdmin();
caricaStatistiche();
```
**Nuovo:**
```js
initIngredientiAdminRealtime();
avviaAscoltoBackupCloud(); // N7
caricaGestioneComandeAdmin();
caricaStatistiche();
```

### PAR-05 — Due casse e l'ultimo pezzo: chi arriva secondo legge "Quantità insufficiente" invece di "Conflitto / transazione"
Dove: `main/script.js`, riga ~2359, in `applicaDecrementiIngredienti`

**Vecchio:**
```js
const firstFailId = failed[0].id;
const info = ingData[firstFailId] ? ingData[firstFailId].nome : firstFailId;
return { success: false, message: `Conflitto / transazione non completata per ${info}. Operazione annullata.` };
```
**Nuovo:**
```js
const firstFailId = failed[0].id;
const info = ingData[firstFailId] ? ingData[firstFailId].nome : firstFailId;
// PAR-05: se nel frattempo un'altra cassa ha preso l'ultimo pezzo, il messaggio giusto è "quantità insufficiente"
const snapFail = failed[0].result && failed[0].result.snapshot ? failed[0].result.snapshot.val() : null;
const needFail = (jobs.find(j => j.id === firstFailId) || {}).need || 0;
if (snapFail && typeof snapFail.rimanente === "number" && snapFail.rimanente < needFail) {
  return { success: false, message: `Quantità insufficiente per ${info} (necessarie ${needFail}, disponibili ${snapFail.rimanente})` };
}
return { success: false, message: `Conflitto / transazione non completata per ${info}. Operazione annullata.` };
```

### BUG-89a — Caduta della rete durante l'invio: la pagina aspetta la fine dell'invio prima di ricaricarsi…
Dove: `main/script.js`, riga ~11599, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
try {
    inviaBtn.disabled = true;
    inviaBtn.innerText = "Invio in corso...";
```
**Nuovo:**
```js
window.__invioInCorso = (window.__invioInCorso || 0) + 1; // SIC-08: vedi ricarica al ritorno della rete
try {
    inviaBtn.disabled = true;
    inviaBtn.innerText = "Invio in corso...";
```

### BUG-89b — (segue) contatore degli invii in corso
Dove: `main/script.js`, riga ~11814, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
} finally {
    inviaBtn.disabled = false;
    inviaBtn.innerText = "Invia Comanda";
```
**Nuovo:**
```js
} finally {
    window.__invioInCorso = Math.max(0, (window.__invioInCorso || 1) - 1);
    inviaBtn.disabled = false;
    inviaBtn.innerText = "Invia Comanda";
```

### BUG-89c — (segue) …altrimenti il magazzino era già scalato ma la comanda non veniva mai salvata
Dove: `main/script.js`, riga ~2584, in `evento click di #loginBtn`

**Vecchio:**
```js
        // Forza reload della pagina
        location.reload();
    }
}, 1000);
```
**Nuovo:**
```js
        // SIC-08: se una comanda era in invio (magazzino già scalato, comanda non ancora salvata)
        // si aspetta che finisca prima di ricaricare, altrimenti la comanda va persa (max 20 s)
        const inizioAttesa = Date.now();
        while ((window.__invioInCorso || 0) > 0 && Date.now() - inizioAttesa < 20000) {
            await new Promise(r => setTimeout(r, 300));
        }

        // Forza reload della pagina
        location.reload();
    }
}, 1000);
```

### BUG-88a — Collegamento Firebase: si ricorda se è attivo…
Dove: `main/script.js`, riga ~2525, in `evento click di #loginBtn`

**Vecchio:**
```js
db.ref(".info/connected").on("value", async (snapshot) => {
    const connected = snapshot.val();

```
**Nuovo:**
```js
db.ref(".info/connected").on("value", async (snapshot) => {
    const connected = snapshot.val();
    window.__firebaseConnesso = connected === true; // SIC-06

```

### BUG-88b — …e l'overlay offline (con ricarica) compare solo se il collegamento manca da più di 2 secondi, come per la rete del browser
Dove: `main/script.js`, riga ~2558, in `evento click di #loginBtn`

**Vecchio:**
```js
if (connected === false && !isConnectionLost) {
    isConnectionLost = true;
```
**Nuovo:**
```js
if (connected === false && !isConnectionLost) {
    // SIC-06: una caduta breve (< 2 s) non deve bloccare lo schermo né ricaricare la pagina:
    // Firebase si ricollega da solo e invia le scritture rimaste in coda
    await new Promise(r => setTimeout(r, 2000));
    if (window.__firebaseConnesso || isConnectionLost) return;
    isConnectionLost = true;
```

### BUG-90 — Login con ruolo "utente" o vuoto: messaggio chiaro invece della schermata vuota
Dove: `main/script.js`, riga ~3109, in `mostraSchermata`

**Vecchio:**
```js
        } else {
            initRuoloTab(ruolo);
            hideLoader();
        }
    }
initChat();
```
**Nuovo:**
```js
        } else {
            initRuoloTab(ruolo);
            hideLoader();
        }
    } else {
        // SIC-13: account senza ruolo operativo ("utente" o vuoto): prima restava una schermata vuota con la sola barra in alto
        hideLoader();
        notify("⚠️ Il tuo account non ha ancora un ruolo assegnato. Chiedi all'amministratore di assegnartene uno.", "warn");
        return;
    }
initChat();
```

### BUG-67a — Fasce orarie: nuova funzione mostraRepFasce (da mettere sopra generaGraficoFasceOrarie)
Dove: `main/script.js`, riga ~11007, in `mostraRepFasce`

**Vecchio:**
```js
window.generaGraficoFasceOrarie = function(comandeArray, tipo) {
```
**Nuovo:**
```js
// BUG-67: nel grafico e negli export delle fasce orarie un reparto compare se è acceso OPPURE se ha vendite
// (prima, spegnendo Griglia, la sua colonna spariva anche se aveva venduto)
function mostraRepFasce(rep, datiFasce) {
    if (window.settings && window.settings[rep + "Abilitato"]) return true;
    return Object.values(datiFasce || {}).some(d => d && (d[rep] || 0) > 0);
}
window.generaGraficoFasceOrarie = function(comandeArray, tipo) {
```

### BUG-67b — (segue) grafico, Excel e PDF: le condizioni sui reparti usano mostraRepFasce (stessa modifica su tutte le righe di Snack ed Extra 1/2/3)
Dove: `main/script.js`, riga ~11102, in `generaGraficoFasceOrarie`

**Vecchio:**
```js
if (window.settings && window.settings.extra1Abilitato) {
    datasetsToUse.push({ label: window.nomiRepartiExtra?.extra1 || 'Extra 1', data: datiExtra1, backgroundColor: '#9C27B0' });
}
  // export Excel e PDF:
  if (window.settings && window.settings.extra1Abilitato) intestazioni.push(`${window.nomiRepartiExtra?.extra1 || 'Extra 1'} (pz)`);
      if (window.settings && window.settings.extra1Abilitato) rigaDati.push(d.extra1);
```
**Nuovo:**
```js
if (mostraRepFasce("extra1", fasce)) {
    datasetsToUse.push({ label: window.nomiRepartiExtra?.extra1 || 'Extra 1', data: datiExtra1, backgroundColor: '#9C27B0' });
}
  // export Excel e PDF:
  if (mostraRepFasce("extra1", datiFasce)) intestazioni.push(`${window.nomiRepartiExtra?.extra1 || 'Extra 1'} (pz)`);
      if (mostraRepFasce("extra1", datiFasce)) rigaDati.push(d.extra1);
```

### BUG-91a — Sconti globali: l'ascolto parte dopo il login (con le regole Firebase prima veniva rifiutato e i bottoni non comparivano)…
Dove: `main/script.js`, riga ~8479, in `eliminaScontoGlobale`

**Vecchio:**
```js
// 3. Render lista in Admin e Bottoni in Cassa
db.ref("scontiGlobali").on("value", snap => {
```
**Nuovo:**
```js
// 3. Render lista in Admin e Bottoni in Cassa
// BUG-91: le regole permettono di leggere scontiGlobali solo da autenticati. L'ascolto partiva al caricamento della
// pagina (prima del login): Firebase lo rifiutava e lo chiudeva, e dopo il login i bottoni degli sconti non comparivano.
let ascoltoScontiGlobali = false;
auth.onAuthStateChanged(user => {
    if (user && !ascoltoScontiGlobali) {
        ascoltoScontiGlobali = true;
        db.ref("scontiGlobali").on("value", renderScontiGlobali, () => { ascoltoScontiGlobali = false; });
    } else if (!user && ascoltoScontiGlobali) {
        db.ref("scontiGlobali").off("value", renderScontiGlobali);
        ascoltoScontiGlobali = false;
    }
});
function renderScontiGlobali(snap) {
```

### BUG-91b — (segue) fine della funzione renderScontiGlobali
Dove: `main/script.js`, riga ~8529, in `renderScontiGlobali`

**Vecchio:**
```js
            btn.onclick = () => applicaScontoGlobaleCassa(id, s);
            divCassa.appendChild(btn);
        }
    }
});
```
**Nuovo:**
```js
            btn.onclick = () => applicaScontoGlobaleCassa(id, s);
            divCassa.appendChild(btn);
        }
    }
}
```

### BUG-92 — Rinominando un reparto Extra si aggiornano anche i menu Ruolo di "Registra utente" e della registrazione pubblica
Dove: `main/script.js`, riga ~10062, in `listener impostazioni/nomiRepartiExtra`

**Vecchio:**
```js
    aggiornaUIExtra('extra1', window.nomiRepartiExtra.extra1);
    aggiornaUIExtra('extra2', window.nomiRepartiExtra.extra2);
    aggiornaUIExtra('extra3', window.nomiRepartiExtra.extra3);
});
```
**Nuovo:**
```js
    aggiornaUIExtra('extra1', window.nomiRepartiExtra.extra1);
    aggiornaUIExtra('extra2', window.nomiRepartiExtra.extra2);
    aggiornaUIExtra('extra3', window.nomiRepartiExtra.extra3);
    // BUG-92 (UTE-08): il nome nuovo deve comparire anche nei menu Ruolo (prima si aggiornavano solo le righe utenti)
    if (typeof aggiornaSelectRuoliDinamici === "function") aggiornaSelectRuoliDinamici();
});
```

### BUG-93a — Chat: i destinatari vengono generati da una funzione unica…
Dove: `main/script.js`, riga ~3405, in `initChat`

**Vecchio:**
```js
let optionsHtml = `
    <option value="tutti">🌐 A Tutti</option>
    <option value="admin">👑 @Admin</option>
    <option value="cassa">💶 @Cassa</option>
    <option value="cucina">🍳 @Cucina</option>
    <option value="bere">🍺 @Bere</option>
`;
if (window.settings.snackAbilitato) optionsHtml += `<option value="snack">🍟 @Snack</option>`;
if (window.settings.extra1Abilitato) optionsHtml += `<option value="extra1">📦 @${window.nomiRepartiExtra?.extra1 || 'Extra 1'}</option>`;
if (window.settings.extra2Abilitato) optionsHtml += `<option value="extra2">📦 @${window.nomiRepartiExtra?.extra2 || 'Extra 2'}</option>`;
if (window.settings.extra3Abilitato) optionsHtml += `<option value="extra3">📦 @${window.nomiRepartiExtra?.extra3 || 'Extra 3'}</option>`;

targetSelect.innerHTML = optionsHtml;
```
**Nuovo:**
```js
targetSelect.innerHTML = opzioniDestinatariChat(); // BUG-93: stessa funzione usata quando cambiano i reparti
```

### BUG-93b — …che si richiama quando un reparto viene acceso/spento o rinominato (prima la lista restava quella del login)
Dove: `main/script.js`, riga ~1990, in `opzioniDestinatariChat`
Aggiornata poi da BUG-96: Reparto acceso/spento o rinominato: la Cassa ridisegna subito le sezioni dei piatti (prima "Extra 2" e sezione Snack vuota fino al ricaricamento).

**Vecchio:**
```js
function aggiornaSelectRuoliDinamici() {
```
**Nuovo:**
```js
// BUG-93 (CHT-03): destinatari della chat calcolati dai reparti attivi in quel momento
function opzioniDestinatariChat() {
    let html = `
          <option value="tutti">🌐 A Tutti</option>
          <option value="admin">👑 @Admin</option>
          <option value="cassa">💶 @Cassa</option>
          <option value="cucina">🍳 @Cucina</option>
          <option value="bere">🍺 @Bere</option>
      `;
    if (window.settings.snackAbilitato) html += `<option value="snack">🍟 @Snack</option>`;
    if (window.settings.extra1Abilitato) html += `<option value="extra1">📦 @${escapeHtml(window.nomiRepartiExtra?.extra1 || 'Extra 1')}</option>`;
    if (window.settings.extra2Abilitato) html += `<option value="extra2">📦 @${escapeHtml(window.nomiRepartiExtra?.extra2 || 'Extra 2')}</option>`;
    if (window.settings.extra3Abilitato) html += `<option value="extra3">📦 @${escapeHtml(window.nomiRepartiExtra?.extra3 || 'Extra 3')}</option>`;
    return html;
}
function aggiornaDestinatariChat() {
    document.querySelectorAll(".chat-target-select").forEach(sel => {
        const prima = sel.value;
        sel.innerHTML = opzioniDestinatariChat();
        if ([...sel.options].some(o => o.value === prima)) sel.value = prima;
    });
}
function aggiornaSelectRuoliDinamici() {
    aggiornaDestinatariChat(); // BUG-93
    // BUG-96 (REP-01, REP-05): titoli e sezioni della Cassa dipendono dai reparti attivi e dai loro nomi
    if (window.isLoggedInCassa && typeof caricaMenuCassa === "function") {
        clearTimeout(window.__ridisegnoCassa);
        window.__ridisegnoCassa = setTimeout(() => caricaMenuCassa(), 300);
    }
```

### BUG-94 — Elenco backup Cloud: si vede se il backup è manuale o automatico, oltre alla data
Dove: `main/script.js`, riga ~14370, in `renderCloudBackups`

**Vecchio:**
```js
info.innerHTML = `<b>☁️ Salvataggio:</b> ${date.toLocaleDateString('it-IT')} - ${date.toLocaleTimeString('it-IT')}`;
```
**Nuovo:**
```js
// BUG-94 (BKP-07): prima l'elenco mostrava solo la data, senza distinguere backup manuali e automatici
const tipoBackup = b.label ? "Salvataggio Manuale" : "Salvataggio Automatico";
info.innerHTML = `<b>☁️ ${tipoBackup}:</b> ${date.toLocaleDateString('it-IT')} - ${date.toLocaleTimeString('it-IT')}`;
```

### BUG-95 — Cassa ottimizzata ON/OFF: i bottoni dei piatti vengono ridisegnati subito (prima serviva ricaricare la Cassa)
Dove: `main/script.js`, riga ~1261, in `initImpostazioniToggle`

**Vecchio:**
```js
    const cassaContainer = document.getElementById("aggiungiComandaTab");
    if (cassaContainer) {
        if (val) cassaContainer.classList.add("cassa-ottimizzata");
        else cassaContainer.classList.remove("cassa-ottimizzata");
    }
});
```
**Nuovo:**
```js
    const cassaContainer = document.getElementById("aggiungiComandaTab");
    if (cassaContainer) {
        if (val) cassaContainer.classList.add("cassa-ottimizzata");
        else cassaContainer.classList.remove("cassa-ottimizzata");
    }
    // BUG-95 (CAS-01): i bottoni hanno contenuto diverso nei due layout (riquadri per reparto, "Ing: …"):
    // vanno ricostruiti, non basta cambiare la classe
    if (window.isLoggedInCassa && typeof caricaMenuCassa === "function") caricaMenuCassa();
});
```

### BUG-97 — Admin > Menu: i piatti con categorie vecchie o personalizzate ("risto", nome del reparto, "Fritti", "Dolci"…) compaiono nella sezione del reparto che li prepara
Dove: `main/script.js`, riga ~9698, in `caricaMenuAdmin`

**Vecchio:**
```js
for(let id in data){
    const piatto = data[id];
    if (!piatto || !piatto.categoria) continue;
    if(!categorie[piatto.categoria]) categorie[piatto.categoria] = [];
    categorie[piatto.categoria].push({id, ...piatto});
}
```
**Nuovo:**
```js
for(let id in data){
    const piatto = data[id];
    if (!piatto) continue;
    // BUG-97 (REP-13): prima i piatti con categoria "risto", "griglia" (nome del reparto), "fritti", "dolci"…
    // erano venduti in Cassa ma in Admin > Menu non comparivano da nessuna parte (quindi non modificabili)
    let catPiatto = (piatto.categoria || "cibi").toLowerCase().trim();
    const nomeExtra = n => (window.nomiRepartiExtra?.[n] || "").toLowerCase().trim();
    if (catPiatto === "cibo") catPiatto = "cibi";
    else if (catPiatto === "risto" || (nomeExtra("extra1") && catPiatto === nomeExtra("extra1"))) catPiatto = "extra1";
    else if (nomeExtra("extra2") && catPiatto === nomeExtra("extra2")) catPiatto = "extra2";
    else if (nomeExtra("extra3") && catPiatto === nomeExtra("extra3")) catPiatto = "extra3";
    else if (catPiatto.includes("fritti")) catPiatto = "snack";
    else if (!categorie[catPiatto]) catPiatto = "cibi"; // come in Cassa: le categorie sconosciute vanno in Cucina
    categorie[catPiatto].push({id, ...piatto});
}
```

### BUG-98a — Chiusura servizio spenta: i reparti tornano aperti (prima restavano bloccati senza tasto RIAPRI)
Dove: `main/script.js`, riga ~537, in `abilitaIncrementoDinamico`

**Vecchio:**
```js
chiusuraRef.on("value", snap => {
    const data = snap.val() || {};
    window.repartiChiusi = data.chiusi || {};
```
**Nuovo:**
```js
chiusuraRef.on("value", snap => {
    const data = snap.val() || {};
    // BUG-98 (CHI-11): con il sistema spento nessun reparto è chiuso
    window.repartiChiusi = data.abilitato === true ? (data.chiusi || {}) : {};
```

### BUG-99 — Unità ingrediente "Nessuna" mostrata e mantenuta (prima il menu mostrava "pz" e toccandolo la scriveva)
Dove: `main/script.js`, riga ~5910, in `caricaIngredienti`

**Vecchio:**
```js
const selectUnita = document.createElement("select");
["pz", "kg", "g", "l", "ml", "Lattina 33cl"].forEach(u => {
    const opt = document.createElement("option");
    opt.value = u;
    opt.innerText = u;
    if(ing.unita === u) opt.selected = true;
    selectUnita.appendChild(opt);
});
```
**Nuovo:**
```js
const selectUnita = document.createElement("select");
// BUG-99 (MAG-14): anche l'opzione "Nessuna" (unità vuota), come nella creazione dell'ingrediente
["", "pz", "kg", "g", "l", "ml", "Lattina 33cl"].forEach(u => {
    const opt = document.createElement("option");
    opt.value = u;
    opt.innerText = u || "Nessuna";
    if((ing.unita || "") === u) opt.selected = true;
    selectUnita.appendChild(opt);
});
```

### BUG-100 — Tab Ingredienti: il gruppo di un reparto spento compare appena esiste un suo piatto (prima si usava un menu vecchio o mancante)
Dove: `main/script.js`, riga ~5584, in `caricaIngredienti`

**Vecchio:**
```js
const snapMenu = await db.ref("menu").once("value");
const menuData = snapMenu.val() || {};

// 🔹 Controllo automatico: blocca/sblocca piatti in base agli ingredienti
```
**Nuovo:**
```js
const snapMenu = await db.ref("menu").once("value");
const menuData = snapMenu.val() || {};
window.menuData = menuData; // BUG-100 (MAG-15): categoriaHaPiatti() legge window.menuData

// 🔹 Controllo automatico: blocca/sblocca piatti in base agli ingredienti
```

### BUG-101 — Cassa: i bottoni dei piatti si ridisegnano quando l'Admin cambia nome, prezzo, sconto o categoria (prima serviva ricaricare)
Dove: `main/script.js`, riga ~4226, in `caricaMenuCassa`

**Vecchio:**
```js
menuRef.on("value", snap => { window.menuData = snap.val() || {}; aggiornaBottoniBloccati(); });
initBloccoPiattiListener();
```
**Nuovo:**
```js
// BUG-101 (MNU-14, SCO-08): se il menu cambia (prezzo, sconto, categoria…) i bottoni vanno ridisegnati
let firmaMenuDisegnato = JSON.stringify(window.menuData);
menuRef.on("value", snap => {
    window.menuData = snap.val() || {};
    const firmaMenu = JSON.stringify(window.menuData);
    if (firmaMenu !== firmaMenuDisegnato) { firmaMenuDisegnato = firmaMenu; renderMenuCassa(); }
    aggiornaBottoniBloccati();
});
initBloccoPiattiListener();
```

### BUG-102 — Monitor > Ingredienti: gli ingredienti "in prestito" (usati dai piatti del reparto) compaiono anche sui monitor
Dove: `main/script.js`, riga ~8602, in `caricaIngredientiPerRuolo`

**Vecchio:**
```js
// 🔹 CERVELLO CONDIVISO: Trova TUTTI gli ingredienti usati dai piatti assegnati a questo ruolo
const ingredientiUsati = new Set();
if (window.menuData) {
```
**Nuovo:**
```js
// 🔹 CERVELLO CONDIVISO: Trova TUTTI gli ingredienti usati dai piatti assegnati a questo ruolo
const ingredientiUsati = new Set();
// BUG-102 (REP-19): sui monitor window.menuData non veniva mai caricato
if (!window.menuData) { try { window.menuData = (await db.ref("menu").once("value")).val() || {}; } catch (e) {} }
if (window.menuData) {
```

### BUG-103 — Sconto "Prendi X paga Y": valori decimali (1,5) rifiutati invece di essere troncati e salvati
Dove: `main/script.js`, riga ~11324, in `mostraFormSconto`

**Vecchio:**
```js
const x = parseInt(xInput.value, 10);
const y = parseInt(yInput.value, 10);
if (isNaN(x) || isNaN(y) || x < 1 || y < 1) return notify("Inserisci numeri interi validi.", "warn");
```
**Nuovo:**
```js
// BUG-103 (SCO-04): parseInt("1.5") = 1 → prima un valore decimale veniva accettato e troncato
const x = Number(String(xInput.value).replace(",", "."));
const y = Number(String(yInput.value).replace(",", "."));
if (!Number.isInteger(x) || !Number.isInteger(y) || x < 1 || y < 1) return notify("Inserisci numeri interi validi.", "warn");
```

### BUG-104a — Snack spento: i piatti Snack restano vendibili in Cassa nella sezione Cibi (vanno in Cucina, come nei Preordini) – layout ottimizzato
Dove: `main/script.js`, riga ~4146, in `caricaMenuCassa`

**Vecchio:**
```js
const conf = containerIdMap[ctg] || containerIdMap["cibi"];
```
**Nuovo:**
```js
// BUG-104 (MNU-15): con Snack spento i piatti Snack vanno in Cucina → si vendono dalla sezione Cibi (come nei Preordini)
const conf = (ctg === "snack" && !window.settings.snackAbilitato) ? containerIdMap["cibi"] : (containerIdMap[ctg] || containerIdMap["cibi"]);
```

### BUG-104b — (segue) layout standard
Dove: `main/script.js`, riga ~4200, in `caricaMenuCassa`

**Vecchio:**
```js
const targetGridId = gridIdMap[ctgStandard] || "grid-cibi";
```
**Nuovo:**
```js
const targetGridId = (ctgStandard === "snack" && !window.settings.snackAbilitato) ? "grid-cibi" : (gridIdMap[ctgStandard] || "grid-cibi"); // BUG-104
```

### BUG-106 — Tempo medio in Cassa ricalcolato subito quando l'Admin cambia i reparti esclusi (prima solo al cambio di una comanda)
Dove: `main/script.js`, riga ~5300, in `caricaComandeCassa`
Aggiornata poi da BUG-109b: …e senza ascolti doppi quando viene ricaricata.

**Vecchio:**
```js
// Listener realtime
db.ref("comande").on("value", snap => {
  aggiornaTempoMedioCassa(snap.val() || {});
```
**Nuovo:**
```js
// BUG-106 (CAS-34): se l'Admin cambia le esclusioni il box va ricalcolato subito con le comande già note
if (!window.__ascoltoEsclusioniTempo) {
    window.__ascoltoEsclusioniTempo = true;
    db.ref("impostazioni/esclusioniTempoCassa").on("value", () => {
        if (window.__ultimeComandeCassa) aggiornaTempoMedioCassa(window.__ultimeComandeCassa);
    });
}

// Listener realtime (BUG-109: si toglie quello vecchio, altrimenti ogni ricarica ne aggiungeva uno)
if (window.__listenerListaCassa) db.ref("comande").off("value", window.__listenerListaCassa);
window.__listenerListaCassa = db.ref("comande").on("value", snap => {
  window.__ultimeComandeCassa = snap.val() || {};
  aggiornaTempoMedioCassa(snap.val() || {});
```

### BUG-107a — Annulla ultima vendita: la comanda viene marcata come annullata un attimo prima di essere eliminata…
Dove: `main/script.js`, riga ~11499, in `avviaTimerAnnullamento`

**Vecchio:**
```js
// 2. ELIMINA LA COMANDA DEFINITIVAMENTE
await db.ref("comande/" + id).remove();
```
**Nuovo:**
```js
// 2. ELIMINA LA COMANDA DEFINITIVAMENTE
// BUG-107 (ANN-05): prima la si marca come annullata, così i monitor che la stavano preparando avvisano
try { await db.ref("comande/" + id).update({ annullataDallaCassa: true }); await new Promise(r => setTimeout(r, 300)); } catch (e) {}
await db.ref("comande/" + id).remove();
```

### BUG-107b — …e il monitor che la aveva "da fare" o "in elaborazione" mostra un avviso rosso
Dove: `main/script.js`, riga ~7745, in `caricaComandePerRuolo`

**Vecchio:**
```js
db.ref("comande").on("value", snap => {
    const tutteComande = snap.val() || {};

    // 🔹 Determina container usando ruoloEffettivo
```
**Nuovo:**
```js
db.ref("comande").on("value", snap => {
    const tutteComande = snap.val() || {};

    // BUG-107 (ANN-05): comanda annullata dalla cassa mentre questo reparto la doveva preparare → avviso
    window.__annullateViste = window.__annullateViste || new Set();
    const statoAnnullo = "stato" + ruoloEffettivo.charAt(0).toUpperCase() + ruoloEffettivo.slice(1);
    Object.entries(tutteComande).forEach(([idAnn, cAnn]) => {
        if (cAnn && cAnn.annullataDallaCassa && !window.__annullateViste.has(idAnn) &&
            (cAnn[statoAnnullo] === "da fare" || cAnn[statoAnnullo] === "in elaborazione")) {
            window.__annullateViste.add(idAnn);
            notify(`🚫 La comanda #${cAnn.numero} è stata ANNULLATA dalla cassa: non prepararla.`, "error");
        }
    });

    // 🔹 Determina container usando ruoloEffettivo
```

### BUG-04b — (segue BUG-04) il messaggio finale dice se gli archivi sono stati cancellati o no
Dove: `main/script.js`, riga ~888, in `initImpostazioniToggle`

**Vecchio:**
```js
notify("✅ Database completamente resettato (Comande, Preordini e Archivi)! 💣", "info");
```
**Nuovo:**
```js
notify(window.settings && window.settings.sistemaGiornateAbilitato
    ? "✅ Database completamente resettato (Comande, Preordini e Archivi)! 💣"
    : "✅ Comande e Preordini cancellati! (Archivi dei turni e registro attività conservati) 💣", "info");
```

### BUG-108a — Vista Sommario: per ogni piatto si vede quanti sono "da fare" e quanti "in preparazione"…
Dove: `main/script.js`, riga ~13752, in `aggiornaVistaSommario`

**Vecchio:**
```js
piattiReparto.forEach(articolo => {
    // Contiamo i piatti principali
    if (articolo.isMainHere !== false) {
        let nomePiatto = articolo.nome.replace(/\s*\([\+\-].*?\)/g, "").trim(); 
        totali[nomePiatto] = (totali[nomePiatto] || 0) + parseInt(articolo.quantita || 1);
    }

    // Se ci sono contorni gestiti dallo stesso reparto, sommiamo anche loro
    if (articolo.contorniScelti && articolo.contorniScelti.length > 0) {
        articolo.contorniScelti.forEach(c => {
            let nomeContorno = c.nome.replace(/\s*\([\+\-].*?\)/g, "").trim();
            totali[nomeContorno] = (totali[nomeContorno] || 0) + parseInt(articolo.quantita || 1);
        });
    }
});
```
**Nuovo:**
```js
// BUG-108 (MON-10): i totali tengono separati "da fare" e "in elaborazione"
const inPreparazione = ordine[statoKey] === 'in elaborazione';
const somma = (nome, q) => {
    if (!totali[nome]) totali[nome] = { tot: 0, fare: 0, prep: 0 };
    totali[nome].tot += q;
    if (inPreparazione) totali[nome].prep += q; else totali[nome].fare += q;
};
piattiReparto.forEach(articolo => {
    // Contiamo i piatti principali
    if (articolo.isMainHere !== false) {
        let nomePiatto = articolo.nome.replace(/\s*\([\+\-].*?\)/g, "").trim(); 
        somma(nomePiatto, parseInt(articolo.quantita || 1));
    }

    // Se ci sono contorni gestiti dallo stesso reparto, sommiamo anche loro
    if (articolo.contorniScelti && articolo.contorniScelti.length > 0) {
        articolo.contorniScelti.forEach(c => {
            let nomeContorno = c.nome.replace(/\s*\([\+\-].*?\)/g, "").trim();
            somma(nomeContorno, parseInt(articolo.quantita || 1));
        });
    }
});
```

### BUG-108b — (segue) visualizzazione dei totali divisi
Dove: `main/script.js`, riga ~13782, in `aggiornaVistaSommario`

**Vecchio:**
```js
const voci = Object.entries(totali).sort((a, b) => b[1] - a[1]); 

if (voci.length === 0) {
    listaHtml.innerHTML = `<li style="justify-content:center; color:#777; font-size:1.2rem; border:none; padding:40px;">Nessun piatto in coda! 🎉 Dai una pulita alla griglia!</li>`;
} else {
    for (const [nome, qta] of voci) {
        listaHtml.innerHTML += `
            <li>
                <span class="qta-evidenza">${qta}</span> ${nome}
            </li>
        `;
    }
}
```
**Nuovo:**
```js
const voci = Object.entries(totali).sort((a, b) => b[1].tot - a[1].tot); 

if (voci.length === 0) {
    listaHtml.innerHTML = `<li style="justify-content:center; color:#777; font-size:1.2rem; border:none; padding:40px;">Nessun piatto in coda! 🎉 Dai una pulita alla griglia!</li>`;
} else {
    for (const [nome, qta] of voci) {
        listaHtml.innerHTML += `
            <li>
                <span class="qta-evidenza">${qta.tot}</span> ${escapeHtml(nome)}
                <small style="margin-left:8px; color:#777;">(da fare ${qta.fare} · in preparazione ${qta.prep})</small>
            </li>
        `;
    }
}
```

### BUG-69c — (segue BUG-69) anche la Lista comande della Cassa fa lampeggiare solo le comande appena arrivate
Dove: `main/script.js`, riga ~5532, in `caricaComandeCassa`

**Vecchio:**
```js
// evidenziazione/blink per nuove
if (c.statoCucina === "da fare" || c.statoBere === "da fare") {
    d.classList.add("newOrder", "blink");
    setTimeout(() => d.classList.remove("blink"), 3000);
} else {
```
**Nuovo:**
```js
// evidenziazione/blink per nuove
// BUG-69: prima a ogni aggiornamento ripartiva il lampeggio di TUTTE le comande "da fare"
window.__vistiListaCassa = window.__vistiListaCassa || new Set();
if (c.statoCucina === "da fare" || c.statoBere === "da fare") {
    d.classList.add("newOrder");
    if (!window.__vistiListaCassa.has(id)) {
        window.__vistiListaCassa.add(id);
        d.classList.add("blink");
        setTimeout(() => d.classList.remove("blink"), 3000);
    }
} else {
```

### BUG-69d — (segue BUG-69) idem per la lista comande dell'Admin
Dove: `main/script.js`, riga ~6645, in `caricaGestioneComandeAdmin`

**Vecchio:**
```js
if(c.statoCucina==="da fare" || c.statoBere==="da fare"){
    riga.classList.add("newOrder");
    riga.classList.add("blink");
    setTimeout(()=>riga.classList.remove("blink"),3000);
} else {
```
**Nuovo:**
```js
window.__vistiListaAdmin = window.__vistiListaAdmin || new Set();
if(c.statoCucina==="da fare" || c.statoBere==="da fare"){
    riga.classList.add("newOrder");
    if (!window.__vistiListaAdmin.has(id)) { // BUG-69: solo le comande appena arrivate
        window.__vistiListaAdmin.add(id);
        riga.classList.add("blink");
        setTimeout(()=>riga.classList.remove("blink"),3000);
    }
} else {
```

### BUG-109a — La lista comande della Cassa si carica solo sui dispositivi Cassa (prima anche su monitor e Admin, a ogni cambio di "Snack")…
Dove: `main/script.js`, riga ~248, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
db.ref("impostazioni/snackAbilitato").on("value", snap => {
    window.settings.snackAbilitato = !!snap.val();
    caricaComandeCassa(); // ricarica la lista per applicare i cambiamenti
```
**Nuovo:**
```js
db.ref("impostazioni/snackAbilitato").on("value", snap => {
    window.settings.snackAbilitato = !!snap.val();
    if (window.isLoggedInCassa) caricaComandeCassa(); // ricarica la lista per applicare i cambiamenti (BUG-109: solo in Cassa)
```

### BUG-110 — Lista comande Admin: mostrato anche il totale della comanda
Dove: `main/script.js`, riga ~6621, in `caricaGestioneComandeAdmin`

**Vecchio:**
```js
// --- Mostra metodo pagamento ---
if (c.metodoPagamento) {
const mpDiv = document.createElement("div");
mpDiv.innerHTML = `<b>Pagamento:</b> ${c.metodoPagamento}`;
```
**Nuovo:**
```js
// --- Mostra metodo pagamento ---
// BUG-110 (ADC-01): anche il totale della comanda
if (typeof c.totale === "number") {
    const totDivAdmin = document.createElement("div");
    totDivAdmin.innerHTML = `<b>Totale:</b> €${c.totale.toFixed(2)}`;
    totDivAdmin.style.marginTop = "2px";
    riga.appendChild(totDivAdmin);
}
if (c.metodoPagamento) {
const mpDiv = document.createElement("div");
mpDiv.innerHTML = `<b>Pagamento:</b> ${escapeHtml(c.metodoPagamento)}`;
```

### BUG-78c — (segue BUG-78) in tutti i 16 punti che scorrono i piatti di una comanda si usa piattiArray (stessa modifica ovunque)
Dove: `main/script.js`, riga ~5491, in `caricaComandeCassa`

**Vecchio:**
```js
d.dataset.prodotti = (c.piatti || []).map(p => p.nome).join(" ").toLowerCase();
// ...
c.piatti.forEach(p => {
// ...
const { cibo, bere, snack, extra1, extra2, extra3 } = separaComanda(c.piatti || []);
```
**Nuovo:**
```js
d.dataset.prodotti = piattiArray(c.piatti).map(p => p.nome).join(" ").toLowerCase();
// ...
piattiArray(c.piatti).forEach(p => {
// ...
const { cibo, bere, snack, extra1, extra2, extra3 } = separaComanda(piattiArray(c.piatti));
```

### BUG-01c — (segue BUG-01) il login come Admin (e il ritorno dalla simulazione) imposta __adminReale; il logout ricarica la pagina e lo azzera
Dove: `main/script.js`, riga ~3020, in `mostraSchermata`

**Vecchio:**
```js
window.isLoggedInAdmin = true;
```
**Nuovo:**
```js
window.isLoggedInAdmin = true; window.__adminReale = true; // BUG-01
```

### BUG-111 — Modifica comanda > Aggiungi dal menu: sul bottone disabilitato si vede il motivo ("Pane insuff. (0)")
Dove: `main/script.js`, riga ~7366, in `modificaComanda`

**Vecchio:**
```js
const check = verificaDisponibilitaMenuItem(mp, ingData, 1);
if (!check.available) {
    b.disabled = true; b.style.opacity = 0.6;
} else {
    b.disabled = false; b.style.opacity = 1;
}
```
**Nuovo:**
```js
const check = verificaDisponibilitaMenuItem(mp, ingData, 1);
let motivoDiv = b.querySelector(".motivo-indisponibile");
if (!check.available) {
    b.disabled = true; b.style.opacity = 0.6;
    // BUG-111 (ADC-11): il motivo veniva calcolato ma non mostrato
    if (!motivoDiv) {
        motivoDiv = document.createElement("span");
        motivoDiv.className = "motivo-indisponibile";
        motivoDiv.style.cssText = "display:block; font-size:0.75em; color:#d32f2f; font-weight:bold;";
        b.appendChild(motivoDiv);
    }
    motivoDiv.textContent = check.reason || "non disponibile";
    b.title = check.reason || "";
} else {
    b.disabled = false; b.style.opacity = 1;
    if (motivoDiv) motivoDiv.remove();
    b.title = "";
}
```

### BUG-112 — Cassa ottimizzata: il riquadro dei piatti scorre invece di tagliare i bottoni in fondo
Dove: `main/script.js`, riga ~3975, in `caricaMenuCassa`

**Vecchio:**
```js
divParent.style.overflow = "hidden"; 
```
**Nuovo:**
```js
divParent.style.overflow = "auto"; // BUG-112 (UI-06): con tanti piatti i bottoni in fondo venivano tagliati
```

### BUG-113 — Popup Modifica comanda: prezzo scontato visibile anche per "Prendi X a prezzo fisso" (e X paga Y su tutta la comanda)
Dove: `main/script.js`, riga ~7125, in `modificaComanda`

**Vecchio:**
```js
} else if (p.sconto.tipo === "x_paga_y") {
    infoText = `<b>${p.quantita}x ${p.nome}</b> (€${(calcolaPrezzoConSconto(p)/p.quantita).toFixed(2)})`;
} else {
    infoText = `<b>${p.quantita}x ${p.nome}</b> (€${prezzoPiattoAttuale.toFixed(2)})`;
}
```
**Nuovo:**
```js
} else {
    // BUG-113 (ADC-18): anche "Prendi X a prezzo fisso" mostra il prezzo scontato (prima il prezzo pieno);
    // X paga Y / prezzo fisso calcolati su tutta la comanda come nel totale
    infoText = `<b>${p.quantita}x ${p.nome}</b> (€${(calcolaPrezzoConSconto(p, comandaTemp.piatti)/p.quantita).toFixed(2)})`;
}
```

### BUG-78d — (segue BUG-78) Modifica comanda di una comanda con piatti salvati come oggetto
Dove: `main/script.js`, riga ~7068, in `modificaComanda`

**Vecchio:**
```js
let comandaTemp = JSON.parse(JSON.stringify(comanda));
```
**Nuovo:**
```js
let comandaTemp = JSON.parse(JSON.stringify(comanda));
comandaTemp.piatti = piattiArray(comandaTemp.piatti); // BUG-78
```

### BUG-38b — (segue BUG-38) Annulla ultima vendita rimette nel campo anche il tavolo della comanda annullata
Dove: `main/script.js`, riga ~11521, in `avviaTimerAnnullamento`

**Vecchio:**
```js
comandaCorrente = c.piatti || [];
aggiornaComandaCorrente();

notify("✅ Ultima vendita annullata! Carrello e ingredienti ripristinati.", "success");
```
**Nuovo:**
```js
comandaCorrente = c.piatti || [];
aggiornaComandaCorrente();
// BUG-38: il tavolo ora si azzera dopo l'invio, quindi annullando va rimesso quello della comanda
const inputTavoloAnnullo = document.getElementById("numeroTavoloCassa");
if (inputTavoloAnnullo && c.tavolo && !c.commento) inputTavoloAnnullo.value = c.tavolo;

notify("✅ Ultima vendita annullata! Carrello e ingredienti ripristinati.", "success");
```

### BUG-29b — (segue BUG-29) Contorno a pagamento scontato: lo sconto resta anche dopo "Salva" nelle varianti del menu
Dove: `main/script.js`, riga ~5098, in `renderListaPiattiCombo`
NES-02: il prezzo del contorno a pagamento veniva salvato pieno (prezzoPagato = prezzo base) anche se il piatto-contorno aveva uno sconto; il totale del popup combo era giusto, ma premendo "Salva" nelle varianti del menu il prezzo veniva ricalcolato da prezzoPagato e lo sconto spariva.

**Vecchio:**
```js
    totaleExtra += Math.max(0, costoGruppo);
});
```
**Nuovo:**
```js
    totaleExtra += Math.max(0, costoGruppo);
    g.costoUnitario = Math.max(0, costoGruppo) / g.count; // prezzo scontato di ogni contorno del gruppo (serve a prezzoPagato)
});
```

### BUG-29c — (segue BUG-29) Contorno a pagamento: prezzoPagato salvato già scontato (prima era il prezzo pieno)
Dove: `main/script.js`, riga ~5152, in `renderListaPiattiCombo`

**Vecchio:**
```js
prezzoPagato: (index >= maxGratis) ? c.prezzoBase : 0, 
```
**Nuovo:**
```js
// NES-02: prezzo già scontato; prima qui c'era il prezzo pieno e "Salva" nelle varianti ricalcolava il menu senza lo sconto del contorno
prezzoPagato: (index >= maxGratis) ? ((gruppiPagamento[c.id || c.nome] && gruppiPagamento[c.id || c.nome].costoUnitario !== undefined) ? gruppiPagamento[c.id || c.nome].costoUnitario : c.prezzoBase) : 0, 
```

### BUG-114 — Piatti toccati mentre una comanda è "Invio in corso...": non vengono più persi né finiscono nella comanda/scontrino sbagliati
Dove: `main/script.js`, riga ~11566, in `evento DOMContentLoaded della pagina`
Prima: la comanda salvava i piatti presi al clic, ma il totale e lo scontrino leggevano il carrello alla fine dell'invio, e poi il carrello veniva svuotato. Un piatto aggiunto durante l'invio (rete lenta) finiva nel totale e nello scontrino della comanda appena inviata ma non tra i suoi piatti, e poi spariva dal carrello.

**Vecchio:**
```js
const piattiValidi = comandaCorrente.filter(p => p.quantita > 0);
```
**Nuovo:**
```js
// BUG-114: copia dei piatti al momento del clic; se durante l'invio il carrello cambia, la comanda resta quella cliccata
const piattiValidi = JSON.parse(JSON.stringify(comandaCorrente.filter(p => p.quantita > 0)));
const carrelloAlClic = JSON.stringify(comandaCorrente);
const totaleAlClic = parseFloat(document.getElementById("totale").innerText) || 0;
```

### BUG-114b — (segue BUG-114) Totale salvato = totale del carrello al momento del clic
Dove: `main/script.js`, riga ~11690, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
let totaleComanda = parseFloat(document.getElementById("totale").innerText) || 0;
```
**Nuovo:**
```js
let totaleComanda = totaleAlClic; // BUG-114: prima rileggeva il totale a schermo dopo le attese del database
```

### BUG-114c — (segue BUG-114) Scontrino con i piatti inviati; i piatti aggiunti durante l'invio restano nel carrello
Dove: `main/script.js`, riga ~11761, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
const piattiDaStampare = [...comandaCorrente];
```
**Nuovo:**
```js
const piattiDaStampare = piattiValidi; // BUG-114: si stampa quello che è stato salvato
const carrelloCambiato = JSON.stringify(comandaCorrente) !== carrelloAlClic;
const piattiAggiuntiNelFrattempo = carrelloCambiato ? togliPiattiGiaInviati(comandaCorrente, JSON.parse(carrelloAlClic)) : [];
```

### BUG-114d — (segue BUG-114) Il carrello si svuota solo dei piatti inviati
Dove: `main/script.js`, riga ~11769, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
const testoAsporto = (asportoCheck && asportoCheck.checked) ? "DA ASPORTO" : "";
    comandaCorrente = [];
```
**Nuovo:**
```js
const testoAsporto = (asportoCheck && asportoCheck.checked) ? "DA ASPORTO" : "";
    comandaCorrente = piattiAggiuntiNelFrattempo; // di solito vuoto
    if (piattiAggiuntiNelFrattempo.length) notify("ℹ️ I piatti toccati durante l'invio sono rimasti nel carrello per la prossima comanda: controllali.", "warn");
```

### BUG-114e — (segue BUG-114) Funzione che toglie dal carrello i piatti già inviati
Dove: `main/script.js`, riga ~3760, in `togliPiattiGiaInviati`

**Vecchio:**
```js
function separaComanda(items) {
```
**Nuovo:**
```js
// BUG-114: dal carrello attuale toglie le quantità già inviate (stesso piatto, stesse varianti); restano solo le aggiunte fatte durante l'invio
function togliPiattiGiaInviati(carrello, inviati) {
    const firma = p => { const c = Object.assign({}, p); delete c.quantita; return JSON.stringify(c); };
    const daTogliere = {};
    (inviati || []).forEach(p => { const k = firma(p); daTogliere[k] = (daTogliere[k] || 0) + (Number(p.quantita) || 0); });
    const resto = [];
    (carrello || []).forEach(p => {
        const k = firma(p);
        const togli = Math.min(daTogliere[k] || 0, Number(p.quantita) || 0);
        if (togli) daTogliere[k] -= togli;
        const q = (Number(p.quantita) || 0) - togli;
        if (q > 0) resto.push(Object.assign(p, { quantita: q }));
    });
    return resto;
}
function separaComanda(items) {
```

### BUG-116b — (segue BUG-116) Funzioni riapriRepartoDestinazione e migraComandeRepartiSpenti
Dove: `main/script.js`, riga ~3777, in `riapriRepartoDestinazione`

**Vecchio:**
```js
function separaComanda(items) {
```
**Nuovo:**
```js
// N11 / BUG-116 (CON-08): se un reparto viene spento mentre ha comande da preparare, i suoi piatti finiscono nel
// reparto di destinazione (fallback). Se quel reparto aveva già finito, deve tornare "da fare",
// altrimenti la comanda risultava completa senza che il piatto fosse stato preparato.
function riapriRepartoDestinazione(c, id) {
    const listePerRep = separaComanda(piattiArray(c.piatti));
    const statoDiRep = { cibo: "statoCucina", bere: "statoBere", snack: "statoSnack", extra1: "statoExtra1", extra2: "statoExtra2", extra3: "statoExtra3" };
    ["snack", "extra1", "extra2", "extra3"].forEach(rep => {
        const k = statoDiRep[rep];
        if ((listePerRep[rep] || []).length > 0 || !c[k] || c[k] === "completato") return;
        const dest = repartoEffettivo(rep);
        const kDest = statoDiRep[dest];
        if (kDest && (listePerRep[dest] || []).length > 0 && c[kDest] === "completato") {
            c[kDest] = "da fare";
            setTimeout(() => { db.ref("comande/" + id).update({ [kDest]: "da fare" }).catch(() => null); }, 0);
        }
    });
}
// BUG-116: chiamata dall'Admin quando spegne Snack o un reparto Extra
async function migraComandeRepartiSpenti() {
    if (!window.isLoggedInAdmin) return;
    try {
        const imp = (await db.ref("impostazioni").once("value")).val() || {};
        ["snackAbilitato", "extra1Abilitato", "extra2Abilitato", "extra3Abilitato", "fallbackExtra1", "fallbackExtra2", "fallbackExtra3"]
            .forEach(k => { if (imp[k] !== undefined) window.settings[k] = imp[k]; });
        const snap = await db.ref("comande").once("value");
        snap.forEach(s => { riapriRepartoDestinazione(s.val() || {}, s.key); });
    } catch (e) {
        console.warn("Spostamento comande del reparto spento non riuscito:", e);
    }
}
function separaComanda(items) {
```

### BUG-116c — (segue BUG-116) Spegnendo un reparto Extra si spostano le sue comande in coda
Dove: `main/script.js`, riga ~982, in `initImpostazioniToggle`

**Vecchio:**
```js
window.settings[prof + "Abilitato"] = val;
updateDependentVisibility(val);
```
**Nuovo:**
```js
window.settings[prof + "Abilitato"] = val;
updateDependentVisibility(val);
if (val === false) setTimeout(migraComandeRepartiSpenti, 500); // BUG-116
```

### BUG-116d — (segue BUG-116) Spegnendo lo Snack si spostano le sue comande in coda
Dove: `main/script.js`, riga ~982, in `initImpostazioniToggle`

**Vecchio:**
```js
window.settings.snackAbilitato = val;
// Come per i reparti Extra: aggiorna subito i menu Ruolo (registrazione e Admin)
```
**Nuovo:**
```js
window.settings.snackAbilitato = val;
if (val === false) setTimeout(migraComandeRepartiSpenti, 500); // BUG-116
// Come per i reparti Extra: aggiorna subito i menu Ruolo (registrazione e Admin)
```

### BUG-117 — Spese: errore di salvataggio mostrato (prima nessun messaggio se il database rifiutava la scrittura)
Dove: `main/script.js`, riga ~15256, in `aggiungiSpesa`

**Vecchio:**
```js
        if (typeof notify === "function") notify("Spesa registrata con successo!", "success");
    });
};
```
**Nuovo:**
```js
        if (typeof notify === "function") notify("Spesa registrata con successo!", "success");
    }).catch(err => {
        // CON-11: prima, se il database rifiutava la scrittura, non compariva nessun messaggio
        if (typeof notify === "function") notify("❌ Errore salvataggio spesa: " + (err && err.message ? err.message : err), "error");
    });
};
```

### BUG-117b — (segue BUG-117) Spese: errore mostrato anche per "segna rimborsato"
Dove: `main/script.js`, riga ~15264, in `toggleRimborsoSpesa`

**Vecchio:**
```js
    if (typeof notify === "function") notify(!statoAttuale ? "Rimborso segnato come SALDATO!" : "Rimborso annullato.", "info");
});
```
**Nuovo:**
```js
    if (typeof notify === "function") notify(!statoAttuale ? "Rimborso segnato come SALDATO!" : "Rimborso annullato.", "info");
}).catch(err => {
    if (typeof notify === "function") notify("❌ Errore aggiornamento spesa: " + (err && err.message ? err.message : err), "error");
});
```

### BUG-117c — (segue BUG-117) Elimina comanda: se il magazzino non si aggiorna la comanda NON viene cancellata e compare l'errore
Dove: `main/script.js`, riga ~6527, in `caricaGestioneComandeAdmin`

**Vecchio:**
```js
for (const idIng in richieste.byId) await applicaIncrementoSingolo(idIng, richieste.byId[idIng]);
for (const nameLow in richieste.byName) {
    const mapped = Object.keys(ingredientData).find(k => (ingredientData[k].nome||"").trim().toLowerCase() === nameLow);
    if (mapped) await applicaIncrementoSingolo(mapped, richieste.byName[nameLow]);
}
await db.ref("comande/"+id).remove();
```
**Nuovo:**
```js
// CON-11: se la restituzione di un ingrediente non riesce ci si ferma, senza cancellare la comanda
const restituisci = async (idIng, q) => {
    const r = await applicaIncrementoSingolo(idIng, q);
    if (r && r.success === false) throw new Error("magazzino non aggiornato (" + ((ingredientData[idIng] || {}).nome || idIng) + ")");
};
for (const idIng in richieste.byId) await restituisci(idIng, richieste.byId[idIng]);
for (const nameLow in richieste.byName) {
    const mapped = Object.keys(ingredientData).find(k => (ingredientData[k].nome||"").trim().toLowerCase() === nameLow);
    if (mapped) await restituisci(mapped, richieste.byName[nameLow]);
}
await db.ref("comande/"+id).remove();
```

### BUG-118 — Blocco automatico dei piatti (menu/<piatto>/bloccoIngredienti): il piatto resta bloccato finché ALMENO UN ingrediente è finito
Dove: `main/script.js`, riga ~5590, in `caricaIngredienti`
MAG-16: il ciclo girava ingrediente per ingrediente e un qualsiasi ingrediente disponibile toglieva il blocco messo da un altro ingrediente finito (Pane a 0 ma Hamburger disponibile → bloccoIngredienti tornava false). Ora la scrittura la fa solo l'Admin, perché le regole vietano agli altri profili di scrivere nel menu.

**Vecchio:**
```js
// 🔹 Controllo automatico: blocca/sblocca piatti in base agli ingredienti
for (const ingId in data) {
    const ing = data[ingId];
    if (!ing) continue;

    // Controlla se l'ingrediente è finito
    const finito = (ing.disponibile === false || (ing.rimanente !== null && ing.rimanente !== undefined && ing.rimanente <= 0));

    for (const [pid, piatto] of Object.entries(menuData)) {
        if (!piatto.ingredienti) continue;

        // Verifica se il piatto usa questo ingrediente
        const usa = piatto.ingredienti.some(i => i.id === ingId);
        if (!usa) continue;

        // Se l’ingrediente è finito → attiva bloccoIngredienti
        if (finito) {
            if (piatto.bloccoIngredienti !== true) {
                await db.ref(`menu/${pid}/bloccoIngredienti`).set(true);
            }
        } else {
            // Ingrediente disponibile → togli solo il blocco automatico
            if (piatto.bloccoIngredienti === true) {
                await db.ref(`menu/${pid}/bloccoIngredienti`).set(false);
            }
        }
    }
}
```
**Nuovo:**
```js
// 🔹 Controllo automatico: blocca/sblocca piatti in base agli ingredienti
// BUG-118 (MAG-16): il piatto è bloccato se ALMENO UNO dei suoi ingredienti è finito
// (prima un ingrediente disponibile toglieva il blocco messo da un altro finito). Scrive solo l'Admin.
if (window.isLoggedInAdmin) {
    const ingFinito = ing => !!ing && (ing.disponibile === false || (ing.rimanente !== null && ing.rimanente !== undefined && ing.rimanente <= 0));
    for (const [pid, piatto] of Object.entries(menuData)) {
        if (!piatto || !piatto.ingredienti) continue;
        const ingrPiatto = Array.isArray(piatto.ingredienti) ? piatto.ingredienti : Object.values(piatto.ingredienti);
        const bloccato = ingrPiatto.some(i => i && ingFinito(data[i.id]));
        if (bloccato !== (piatto.bloccoIngredienti === true)) {
            await db.ref(`menu/${pid}/bloccoIngredienti`).set(bloccato).catch(e => console.warn("bloccoIngredienti:", e));
        }
    }
}
```

### BUG-119 — Archivia turno: avviso se ci sono comande ancora da preparare (spariscono dai monitor)
Dove: `main/script.js`, riga ~1893, in `apriModaleArchiviazione`

**Vecchio:**
```js
// Generiamo un nome di default (es: "15/08/2026 - 23:30")
const now = new Date();
```
**Nuovo:**
```js
// BUG-119 (INC-17): comande non ancora completate in qualche reparto → avviso nel popup
const statiReparti = ["statoCucina", "statoBere", "statoSnack", "statoExtra1", "statoExtra2", "statoExtra3"];
let comandeNonPronte = 0;
snapComande.forEach(s => {
    const c = s.val() || {};
    if (statiReparti.some(k => c[k] === "da fare" || c[k] === "in elaborazione")) comandeNonPronte++;
});
const avvisoNonPronte = comandeNonPronte > 0
    ? `<p style="font-size: 0.95em; color: #c62828; font-weight: bold; margin-bottom: 15px;">⚠️ ${comandeNonPronte === 1 ? "1 comanda non è ancora completata" : comandeNonPronte + " comande non sono ancora completate"} (da fare o in preparazione): archiviando spariranno dai monitor.</p>`
    : "";

// Generiamo un nome di default (es: "15/08/2026 - 23:30")
const now = new Date();
```

### BUG-119b — (segue BUG-119) Testo dell'avviso nel popup
Dove: `main/script.js`, riga ~1919, in `apriModaleArchiviazione`

**Vecchio:**
```js
<p style="font-size: 0.9em; color: #555; margin-bottom: 15px;">Le comande verranno rimosse dai monitor attuali e salvate nello storico.</p>
```
**Nuovo:**
```js
<p style="font-size: 0.9em; color: #555; margin-bottom: 15px;">Le comande verranno rimosse dai monitor attuali e salvate nello storico.</p>
${avvisoNonPronte}
```

### UTE-07a — La lista utenti si carica solo per l'Admin (prima su ogni dispositivo, anche al login)
Dove: `main/script.js`, riga ~991, in `initImpostazioniToggle`

**Vecchio:**
```js
snackRef.on("value", snap => {
    window.settings.snackAbilitato = !!snap.val();
    caricaUtenti(); 
    if (typeof aggiornaTickSnackPreordini === "function") aggiornaTickSnackPreordini();
```
**Nuovo:**
```js
snackRef.on("value", snap => {
    window.settings.snackAbilitato = !!snap.val();
    // La lista utenti serve solo all'Admin: prima veniva caricata (e ascoltata) su ogni dispositivo, anche dalla pagina di login
    if (window.isLoggedInAdmin) caricaUtenti();
    if (typeof aggiornaTickSnackPreordini === "function") aggiornaTickSnackPreordini();
```

### REP-02/UTE-07 — Login di un utente di un reparto spento: lavora sul monitor che riceve i suoi piatti, senza perdere il ruolo
Dove: `main/script.js`, riga ~3077, in `mostraSchermata`

**Vecchio:**
```js
snackDiv.classList.add("hidden"); // forza sempre nascosto finché non si decide

    if (ruolo === "snack") {
        const attendiSnack = setInterval(() => {
            if (window.settings && typeof window.settings.snackAbilitato !== "undefined") {
                clearInterval(attendiSnack);
                if (window.settings.snackAbilitato) {
                    snackDiv.classList.remove("hidden");
                    // Carica tab completo con menu e ingredienti
                    initRuoloTab("snack");
                } else {
                    notify("⚠️ Il profilo Snack è disattivo nelle impostazioni.", "warning");
                    snackDiv.classList.add("hidden");
                }
                hideLoader();
            }
        }, 200);
    } else {
    initRuoloTab(ruolo);
    hideLoader();
```
**Nuovo:**
```js
snackDiv.classList.add("hidden"); // forza sempre nascosto finché non si decide

if (["snack", "extra1", "extra2", "extra3"].includes(ruolo)) {
    // REP-02 / REP-20 / UTE-07: legge lo stato dei reparti dal database (non dalla cache, che può non essere ancora pronta).
    // Se il reparto dell'utente è spento, l'utente NON perde il suo ruolo: lavora sul monitor del reparto
    // che in quel momento riceve i suoi piatti (Cucina per lo Snack, il fallback scelto per gli Extra).
    const ruoloUtente = ruolo;
    db.ref("impostazioni").once("value").then(snapImp => {
        const imp = snapImp.val() || {};
        ["snackAbilitato", "extra1Abilitato", "extra2Abilitato", "extra3Abilitato", "fallbackExtra1", "fallbackExtra2", "fallbackExtra3"]
            .forEach(k => { if (imp[k] !== undefined) window.settings[k] = imp[k]; });

        const dest = repartoEffettivo(ruoloUtente);
        const ruoloMonitor = dest === "cibo" ? "cucina" : dest;
        if (ruoloMonitor !== ruoloUtente) {
            const nomeRep = r => r === "cucina" ? "Cucina" : r === "bere" ? "Bere" : r === "snack" ? "Snack" : (window.nomiRepartiExtra?.[r] || imp.nomiRepartiExtra?.[r] || r);
            const msg = ruoloUtente === "snack"
                ? `⚠️ Il profilo Snack è disattivo nelle impostazioni: lavori sul monitor ${nomeRep(ruoloMonitor)}.`
                : `⚠️ Il reparto ${nomeRep(ruoloUtente)} è spento: lavori sul monitor ${nomeRep(ruoloMonitor)}.`;
            notify(msg, "warn");
            ruolo = ruoloMonitor; // solo per questa sessione: il ruolo salvato nel database non cambia
            initChat();
        }
        if (ruolo === "snack") snackDiv.classList.remove("hidden");
        initRuoloTab(ruolo);
        hideLoader();
    }).catch(err => {
        console.error("Lettura impostazioni reparto fallita:", err);
        initRuoloTab(ruolo);
        hideLoader();
    });
} else {
    initRuoloTab(ruolo);
    hideLoader();
```

### BUG-16a — Nuova funzione repartoEffettivo: segue i fallback fino a un reparto acceso (da incollare subito prima di separaComanda)
Dove: `main/script.js`, riga ~3745, in `repartoEffettivo`

**Vecchio:**
```js
    this.value = this.value.replace(/[^a-zA-Z]/g, '').toUpperCase();
});
function separaComanda(items) {
    if (!Array.isArray(items)) return { cibo: [], bere: [], snack: [], extra1: [], extra2: [], extra3: [] };

    let cibo = [], bere = [], snack = [], extra1 = [], extra2 = [], extra3 = [];
```
**Nuovo:**
```js
    this.value = this.value.replace(/[^a-zA-Z]/g, '').toUpperCase();
});
// Reparto che prepara davvero i piatti di un reparto, seguendo i reparti spenti e i loro fallback.
// Ritorna "cibo" (Cucina), "bere", "snack", "extra1", "extra2" o "extra3".
// BUG-16: prima un fallback verso un reparto a sua volta spento (es. Snack OFF o un altro Extra OFF)
// mandava i piatti in una lista che nessun monitor mostrava.
function repartoEffettivo(rep, visitati = []) {
    const s = window.settings || {};
    const attivo = v => v === true || v === "true";
    if (!rep || rep === "cibo" || rep === "cucina" || rep === "cibi") return "cibo";
    if (rep === "bere" || rep === "bevande") return "bere";
    if (visitati.includes(rep)) return "cibo"; // catena circolare: si va in Cucina
    if (rep === "snack") return attivo(s.snackAbilitato) ? "snack" : "cibo";
    if (/^extra[123]$/.test(rep)) {
        if (attivo(s[rep + "Abilitato"])) return rep;
        const fb = s["fallback" + rep.charAt(0).toUpperCase() + rep.slice(1)] || "cibo";
        return repartoEffettivo(fb, visitati.concat(rep));
    }
    return "cibo";
}
function separaComanda(items) {
    if (!Array.isArray(items)) return { cibo: [], bere: [], snack: [], extra1: [], extra2: [], extra3: [] };

    let cibo = [], bere = [], snack = [], extra1 = [], extra2 = [], extra3 = [];
```

### BUG-16b — separaComanda usa repartoEffettivo per Extra e Snack (insieme a BUG-24: niente regola sul nome)
Dove: `main/script.js`, riga ~3831, in `separaComanda`

**Vecchio:**
```js
// Incanaliamo le comande nel posto giusto
// Incanaliamo le comande nel posto giusto in base al Fallback scelto
if (cat === "extra1" || tip === "extra1" || (lE1 && (cat === lE1 || tip === lE1)) || cat === "risto") return extra1Abilitato ? "extra1" : (window.settings.fallbackExtra1 || "cibo");
if (cat === "extra2" || tip === "extra2" || (lE2 && (cat === lE2 || tip === lE2))) return extra2Abilitato ? "extra2" : (window.settings.fallbackExtra2 || "cibo");
if (cat === "extra3" || tip === "extra3" || (lE3 && (cat === lE3 || tip === lE3))) return extra3Abilitato ? "extra3" : (window.settings.fallbackExtra3 || "cibo");

if (cat === "snack" || cat.includes("fritti") || tip === "snack" || nom.includes("patatine") || nom.includes("fritto")) {
    return snackAbilitato ? "snack" : "cibo";
}
return "cibo";
```
**Nuovo:**
```js
// Incanaliamo le comande nel posto giusto
// Incanaliamo le comande nel posto giusto in base al Fallback scelto
// Se il reparto è spento si segue il fallback fino a un reparto acceso (BUG-16)
if (cat === "extra1" || tip === "extra1" || (lE1 && (cat === lE1 || tip === lE1)) || cat === "risto") return repartoEffettivo("extra1");
if (cat === "extra2" || tip === "extra2" || (lE2 && (cat === lE2 || tip === lE2))) return repartoEffettivo("extra2");
if (cat === "extra3" || tip === "extra3" || (lE3 && (cat === lE3 || tip === lE3))) return repartoEffettivo("extra3");

if (cat === "snack" || cat.includes("fritti") || tip === "snack") {
    return repartoEffettivo("snack");
}
return "cibo";
```

### BUG-21 — Utenti dei reparti spenti: nessuna migrazione automatica in Cucina; restano nel loro reparto (mostrato "spento")
Dove: `main/script.js`, riga ~9227, in `caricaUtenti`

**Vecchio:**
```js
  if (extra3Attivo) categorie.push("extra3");

  // Migra in automatico verso "Cucina" gli utenti dei reparti disabilitati
  db.ref("utenti").once("value").then(snapshot => {
      snapshot.forEach(snap => {
          const u = snap.val();
          if (!u) return;
          if (u.ruolo === "snack" && !snackAttivo) db.ref("utenti/" + snap.key).update({ ruolo: "cucina" });
          if (u.ruolo === "extra1" && !extra1Attivo) db.ref("utenti/" + snap.key).update({ ruolo: "cucina" });
          if (u.ruolo === "extra2" && !extra2Attivo) db.ref("utenti/" + snap.key).update({ ruolo: "cucina" });
          if (u.ruolo === "extra3" && !extra3Attivo) db.ref("utenti/" + snap.key).update({ ruolo: "cucina" });
      });
  });

  const categorieDiv = {};
  // ...
      attesaList.innerHTML = "";
      categorie.forEach(cat => { categorieDiv[cat].innerHTML = ""; });
// AGGIUNGI QUESTO BLOCCO:
      if (!snap.exists() || snap.numChildren() === 1) { // === 1 per ignorare l'admin predefinito
  // ...
          if (extra3Attivo) ruoliBase.push("extra3");

          ruoliBase.forEach(r => {
              const opt = document.createElement("option");
  // ...
              if (r === "extra2") labelRuolo = window.nomiRepartiExtra?.extra2 || "Extra 2";
              if (r === "extra3") labelRuolo = window.nomiRepartiExtra?.extra3 || "Extra 3";

              opt.innerText = labelRuolo;
  // ...
          } else {
              const role = u.ruolo || "utente";
              if(categorie.includes(role)){
                  categorieDiv[role].appendChild(d);
              } else {
```
**Nuovo:**
```js
  if (extra3Attivo) categorie.push("extra3");

  // UTE-07 / BUG-21: gli utenti dei reparti spenti NON vengono più spostati in Cucina nel database.
  // Mantengono il loro ruolo: al login lavorano sul monitor del reparto che riceve i loro piatti
  // (vedi mostraSchermata) e quando il reparto viene riacceso tornano automaticamente al loro monitor.

  const categorieDiv = {};
  // ...
      attesaList.innerHTML = "";
      categorie.forEach(cat => { categorieDiv[cat].innerHTML = ""; });
      // Rimuove le sezioni "reparto spento" create al giro precedente (vengono ricreate se servono)
      Object.keys(categorieDiv).forEach(k => {
          if (!categorie.includes(k)) {
              const el = document.getElementById("cat_" + k);
              if (el) el.remove();
              delete categorieDiv[k];
          }
      });
// AGGIUNGI QUESTO BLOCCO:
      if (!snap.exists() || snap.numChildren() === 1) { // === 1 per ignorare l'admin predefinito
  // ...
          if (extra3Attivo) ruoliBase.push("extra3");

          // Il ruolo attuale di un utente di un reparto spento resta nel menu (con l'indicazione "spento")
          const repartoSpento = ["snack", "extra1", "extra2", "extra3"].includes(u.ruolo) && !ruoliBase.includes(u.ruolo);
          if (repartoSpento) ruoliBase.push(u.ruolo);

          ruoliBase.forEach(r => {
              const opt = document.createElement("option");
  // ...
              if (r === "extra2") labelRuolo = window.nomiRepartiExtra?.extra2 || "Extra 2";
              if (r === "extra3") labelRuolo = window.nomiRepartiExtra?.extra3 || "Extra 3";
              if (repartoSpento && r === u.ruolo) labelRuolo += " (spento)";

              opt.innerText = labelRuolo;
  // ...
          } else {
              const role = u.ruolo || "utente";
              // Utenti di un reparto spento: sezione dedicata invece di finire in fondo alla lista
              if (!categorie.includes(role) && ["snack", "extra1", "extra2", "extra3"].includes(role) && !categorieDiv[role]) {
                  const catDiv = document.createElement("div");
                  catDiv.id = "cat_" + role;
                  const h = document.createElement("h3");
                  const nomeRep = role === "snack" ? "Snack" : (window.nomiRepartiExtra?.[role] || ("Extra " + role.replace("extra", "")));
                  h.innerText = nomeRep + " (reparto spento)";
                  h.style.color = "#888";
                  catDiv.appendChild(h);
                  const listDiv = document.createElement("div");
                  listDiv.id = "cat_list_" + role;
                  catDiv.appendChild(listDiv);
                  div.appendChild(catDiv);
                  categorieDiv[role] = listDiv;
              }
              if(categorieDiv[role]){
                  categorieDiv[role].appendChild(d);
              } else {
```

## preordini.js

### BUG-63c — preordini.js: funzione escapeHtml anche nella pagina pubblica
Dove: `preordini.js`, riga ~12, in `escapeHtml`

**Vecchio:**
```js
let carrelloCliente = []; // Qui salveremo i piatti configurati dal cliente
```
**Nuovo:**
```js
let carrelloCliente = []; // Qui salveremo i piatti configurati dal cliente

// BUG-63: il testo scritto dal cliente (nome, telefono, indirizzo, note…) va mostrato come testo, mai come HTML
function escapeHtml(testo) {
    return String(testo ?? "").replace(/[&<>"'`]/g, ch => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;", "`": "&#96;" }[ch]));
}
```

### BUG-63d — Schede preordine e popup tavolo: nome cliente come testo
Dove: `preordini.js`, riga ~300, in `renderPreordiniAdmin`

**Vecchio:**
```js
<b>${p.nome}</b>
```
**Nuovo:**
```js
<b>${escapeHtml(p.nome)}</b>
```

### BUG-63e — Schede preordine: tavolo come testo
Dove: `preordini.js`, riga ~304, in `renderPreordiniAdmin`

**Vecchio:**
```js
🍽️ Tavolo ${p.tavoloPreimpostato}</span>
```
**Nuovo:**
```js
🍽️ Tavolo ${escapeHtml(p.tavoloPreimpostato)}</span>
```

### BUG-63f — Schede preordine: telefono, indirizzo e orario come testo
Dove: `preordini.js`, riga ~308, in `renderPreordiniAdmin`

**Vecchio:**
```js
${p.telefono ? `<div><b>Telefono:</b> ${p.telefono}</div>` : ""}
${p.posizione ? `<div><b>Posizione/Indirizzo:</b> ${p.posizione}</div>` : ""}
${p.orarioConsegna ? `<div><b>Orario consegna:</b> ${p.orarioConsegna}</div>` : ""}
```
**Nuovo:**
```js
${p.telefono ? `<div><b>Telefono:</b> ${escapeHtml(p.telefono)}</div>` : ""}
${p.posizione ? `<div><b>Posizione/Indirizzo:</b> ${escapeHtml(p.posizione)}</div>` : ""}
${p.orarioConsegna ? `<div><b>Orario consegna:</b> ${escapeHtml(p.orarioConsegna)}</div>` : ""}
```

### BUG-63g — Schede preordine: nomi dei piatti come testo
Dove: `preordini.js`, riga ~317, in `renderPreordiniAdmin`

**Vecchio:**
```js
<b>${pi.quantita}× ${pi.nome}</b>
```
**Nuovo:**
```js
<b>${pi.quantita}× ${escapeHtml(pi.nome)}</b>
```

### BUG-63h — Schede preordine: note come testo
Dove: `preordini.js`, riga ~337, in `renderPreordiniAdmin`

**Vecchio:**
```js
<div style="margin-top:8px;"><i>Note: ${p.note}</i></div>
```
**Nuovo:**
```js
<div style="margin-top:8px;"><i>Note: ${escapeHtml(p.note)}</i></div>
```

### BUG-63i — Schede preordine: varianti e contorni come testo
Dove: `preordini.js`, riga ~215, in `generaHtmlVariantiPreordine`

**Vecchio:**
```js
return v.tipo === "aggiunta" ? `<span style="color:green; font-weight:bold;">+ ${qTxt}${v.nome}</span>` : `<span style="color:red; font-weight:bold;">- Senza ${v.nome}</span>`;
```
**Nuovo:**
```js
return v.tipo === "aggiunta" ? `<span style="color:green; font-weight:bold;">+ ${qTxt}${escapeHtml(v.nome)}</span>` : `<span style="color:red; font-weight:bold;">- Senza ${escapeHtml(v.nome)}</span>`;
```

### BUG-63j — (segue) varianti dei contorni come testo
Dove: `preordini.js`, riga ~232, in `generaHtmlVariantiPreordine`

**Vecchio:**
```js
        return v.tipo === "aggiunta" ? `<span style="color:green; font-weight:bold;">+${qTxt}${v.nome}</span>` : `<span style="color:red; font-weight:bold;">-${v.nome}</span>`;
    }).join(", ") + ")</small>";
}
return `↳ ${c.nome}${cVarTxt}`;
```
**Nuovo:**
```js
        return v.tipo === "aggiunta" ? `<span style="color:green; font-weight:bold;">+${qTxt}${escapeHtml(v.nome)}</span>` : `<span style="color:red; font-weight:bold;">-${escapeHtml(v.nome)}</span>`;
    }).join(", ") + ")</small>";
}
return `↳ ${escapeHtml(c.nome)}${cVarTxt}`;
```

### BUG-44b — Totale della scheda preordine in Cassa = totale vero (sconti, aggiunte, X paga Y)
Dove: `preordini.js`, riga ~482, in `renderPreordiniCassa`

**Vecchio:**
```js
let totale = 0;
p.piatti?.forEach(pi => totale += (Number(pi.prezzo || 0) * (pi.quantita || 0)));
totale = Number(totale.toFixed(2));
```
**Nuovo:**
```js
let totale = 0;
// BUG-44: prima era prezzo × quantità (senza aggiunte, contorni e sconti)
const piattiTot = Array.isArray(p.piatti) ? p.piatti : Object.values(p.piatti || {});
piattiTot.forEach(pi => totale += (typeof calcolaPrezzoConSconto === "function")
    ? calcolaPrezzoConSconto(pi, piattiTot)
    : (Number(pi.prezzo || 0) + Number(pi.extraPrezzo || 0)) * (pi.quantita || 1));
totale = Number(totale.toFixed(2));
```

### BUG-44c — Totale della scheda preordine in Admin calcolato sui piatti originali (X paga Y su tutto l'ordine)
Dove: `preordini.js`, riga ~286, in `renderPreordiniAdmin`

**Vecchio:**
```js
let totale = 0;
[...piattiCibo, ...piattiBere, ...piattiSnack].forEach(pi => {
    if (typeof calcolaPrezzoConSconto === "function") {
        totale += calcolaPrezzoConSconto(pi);
    } else {
        totale += (Number(pi.prezzo || 0) + Number(pi.extraPrezzo || 0)) * (pi.quantita || 1);
    }
});
```
**Nuovo:**
```js
let totale = 0;
const piattiTotAdmin = Array.isArray(p.piatti) ? p.piatti : Object.values(p.piatti || {});
piattiTotAdmin.forEach(pi => {
    if (typeof calcolaPrezzoConSconto === "function") {
        totale += calcolaPrezzoConSconto(pi, piattiTotAdmin);
    } else {
        totale += (Number(pi.prezzo || 0) + Number(pi.extraPrezzo || 0)) * (pi.quantita || 1);
    }
});
```

### BUG-05/48 — Accettazione preordine: presa in carico atomica (una sola cassa), niente comanda se il magazzino non basta
Dove: `preordini.js`, riga ~606, in `aggiungiPreordineAlleComande`

**Vecchio:**
```js
async function aggiungiPreordineAlleComande(id) {
    const snap = await preordiniRef.child(id).once("value");
    if (!snap.exists()) return;
    const p = snap.val();

```
**Nuovo:**
```js
async function aggiungiPreordineAlleComande(id) {
    // BUG-48: due casse che premono "Aggiungi" insieme creavano DUE comande. Ora il preordine viene "preso in carico"
    // con una transazione: solo una cassa ci riesce, l'altra riceve un avviso.
    const mioClaim = (typeof uid !== "undefined" && uid ? uid : "cassa") + "_" + Date.now() + "_" + Math.random().toString(36).slice(2, 7);
    let p = null;
    const presa = await preordiniRef.child(id).transaction(cur => {
        if (cur === null) return null;                      // (dato non ancora in cache: Firebase riprova con il valore vero)
        if (cur.presoDa && Date.now() - (cur.presoIl || 0) < 120000) return; // già in mano a un'altra cassa → annulla
        cur.presoDa = mioClaim;
        cur.presoIl = Date.now();
        return cur;
    }).catch(() => null);
    if (!presa || !presa.committed || !presa.snapshot.exists() || presa.snapshot.val().presoDa !== mioClaim) {
        notifypreordini("⚠️ Preordine già preso in carico da un'altra cassa (o annullato dal cliente).", "warn");
        return;
    }
    p = presa.snapshot.val();
    delete p.presoDa; delete p.presoIl;
    if (!Array.isArray(p.piatti)) p.piatti = Object.values(p.piatti || {});
    // BUG-63: i nomi arrivano dalla pagina pubblica → niente < > nei testi che finiscono nelle comande
    const pulisci = t => String(t ?? "").replace(/[<>]/g, "");
    p.piatti.forEach(pi => {
        pi.nome = pulisci(pi.nome);
        (pi.varianti || []).forEach(v => { if (v) v.nome = pulisci(v.nome); });
        (pi.contorniScelti || []).forEach(c => { if (c) { c.nome = pulisci(c.nome); (c.varianti || []).forEach(v => { if (v) v.nome = pulisci(v.nome); }); } });
    });
    const rilasciaPreordine = async () => {
        try {
            await preordiniRef.child(id).transaction(cur => {
                if (cur === null) return null;
                if (cur.presoDa !== mioClaim) return;
                cur.presoDa = null; cur.presoIl = null;
                return cur;
            });
        } catch (e) {}
    };

```

### BUG-05b — (segue) annullando il popup tavolo il preordine torna libero
Dove: `preordini.js`, riga ~697, in `aggiungiPreordineAlleComande`

**Vecchio:**
```js
if (numeroTavolo === null) {
    notifypreordini("Aggiunta comanda annullata.", "warn");
    return; 
}
```
**Nuovo:**
```js
if (numeroTavolo === null) {
    await rilasciaPreordine();
    notifypreordini("Aggiunta comanda annullata.", "warn");
    return;
}
```

### BUG-44/54/05 — Numero libero verificato PRIMA di scalare il magazzino; contatore progressivo aggiornato; stop se gli ingredienti non bastano
Dove: `preordini.js`, riga ~710, in `aggiungiPreordineAlleComande`
Aggiornata poi da PRE-26a: Preordini accettati insieme da due casse: funzione unica per trovare il prossimo numero libero….

**Vecchio:**
```js
const numeroBase = await getProssimoNumero(lettera);
const numeroComandaFinale = lettera ? numeroBase + lettera : numeroBase.toString();

// 🔥 2️⃣ SCALA INGREDIENTI DAL MAGAZZINO (Come fa la Cassa!)
if (typeof calcolaRichiesteDaPiatti === "function" && typeof applicaDecrementiIngredienti === "function") {
    const richieste = calcolaRichiesteDaPiatti(p.piatti || []);
    const resIng = await applicaDecrementiIngredienti(richieste);
    if (!resIng.success) {
        notifypreordini("❌ Errore scalo magazzino: " + (resIng.message || "ingredienti insufficienti"), "error");
    }
}
```
**Nuovo:**
```js
// BUG-44/BUG-54: il numero viene scelto e verificato libero PRIMA di toccare il magazzino.
// Con "Comande progressive" ON (e senza lettera) si usa lo stesso contatore della Cassa.
const numeroLibero = async n => !(await db.ref("comande").orderByChild("numero").equalTo(n).once("value")).exists();
const prossimoNumeroLibero = async () => {
    for (let tentativo = 0; tentativo < 15; tentativo++) {
        let candidato;
        if (!lettera && window.settings.comandeProgressive) {
            const res = await db.ref("impostazioni/contatoreComande").transaction(c => (c || 0) + 1);
            candidato = String(res.snapshot.val());
        } else {
            const numeroBase = await getProssimoNumero(lettera);
            candidato = lettera ? (numeroBase + tentativo) + lettera : (numeroBase + tentativo).toString();
        }
        if (await numeroLibero(candidato)) return candidato;
    }
    return "";
};
let numeroComandaFinale = await prossimoNumeroLibero();
if (!numeroComandaFinale) {
    await rilasciaPreordine();
    notifypreordini("❌ Impossibile trovare un numero comanda libero.", "error");
    return;
}

// 🔥 2️⃣ SCALA INGREDIENTI DAL MAGAZZINO (Come fa la Cassa!)
// BUG-05: se gli ingredienti non bastano NON si crea la comanda (prima mostrava l'errore ma la creava lo stesso)
let richiesteMagazzino = null;
if (typeof calcolaRichiesteDaPiatti === "function" && typeof applicaDecrementiIngredienti === "function") {
    if (!window.menuData) window.menuData = (await db.ref("menu").once("value")).val() || {};
    richiesteMagazzino = calcolaRichiesteDaPiatti(p.piatti || []);
    const resIng = await applicaDecrementiIngredienti(richiesteMagazzino);
    if (!resIng.success) {
        await rilasciaPreordine();
        notifypreordini("❌ Preordine NON accettato: " + (resIng.message || "ingredienti insufficienti"), "error");
        return;
    }
}
const restituisciMagazzino = async () => {
    if (!richiesteMagazzino || typeof applicaIncrementoSingolo !== "function") return;
    for (const idIng in richiesteMagazzino.byId) await applicaIncrementoSingolo(idIng, richiesteMagazzino.byId[idIng]);
    const ingData = window.ingredientData || {};
    for (const nomeLow in richiesteMagazzino.byName) {
        const k = Object.keys(ingData).find(x => (ingData[x].nome || "").trim().toLowerCase() === nomeLow);
        if (k) await applicaIncrementoSingolo(k, richiesteMagazzino.byName[nomeLow]);
    }
};
```

### BUG-37b — Preordini con Note destinazioni OFF: nota a tutti i reparti (come la Cassa)
Dove: `preordini.js`, riga ~768, in `aggiungiPreordineAlleComande`

**Vecchio:**
```js
let noteDestinazioni = ["cucina"];
if (window.settings.noteDestinazioniAbilitate) {
    if (p.noteDestinazioni && p.noteDestinazioni.length > 0) {
```
**Nuovo:**
```js
// BUG-37: con le destinazioni spente la nota va a tutti i reparti
let noteDestinazioni = window.settings.noteDestinazioniAbilitate ? ["cucina"] : ["cucina", "bere", "snack", "extra1", "extra2", "extra3"];
if (window.settings.noteDestinazioniAbilitate) {
    if (p.noteDestinazioni && p.noteDestinazioni.length > 0) {
```

### BUG-14d — Totale comanda da preordine: X paga Y su tutto l'ordine e sconto globale
Dove: `preordini.js`, riga ~802, in `aggiungiPreordineAlleComande`

**Vecchio:**
```js
let totaleComandaCalcolato = 0;
(p.piatti || []).forEach(pi => {
    if (typeof calcolaPrezzoConSconto === "function") { totaleComandaCalcolato += calcolaPrezzoConSconto(pi); } 
    else { totaleComandaCalcolato += (Number(pi.prezzo || 0) + Number(pi.extraPrezzo || 0)) * (pi.quantita || 1); }
});
```
**Nuovo:**
```js
let totaleComandaCalcolato = 0;
(p.piatti || []).forEach(pi => {
    if (typeof calcolaPrezzoConSconto === "function") { totaleComandaCalcolato += calcolaPrezzoConSconto(pi, p.piatti); }
    else { totaleComandaCalcolato += (Number(pi.prezzo || 0) + Number(pi.extraPrezzo || 0)) * (pi.quantita || 1); }
});
if (p.scontoGlobale) {
    const sg = p.scontoGlobale;
    if (sg.tipo === "gratis") totaleComandaCalcolato = 0;
    else if (sg.tipo === "percentuale") totaleComandaCalcolato -= totaleComandaCalcolato * sg.valore / 100;
    else if (sg.tipo === "fisso") totaleComandaCalcolato -= sg.valore;
    if (totaleComandaCalcolato < 0) totaleComandaCalcolato = 0;
}
totaleComandaCalcolato = Math.round(totaleComandaCalcolato * 100) / 100;
```

### BUG-64 — Comanda da preordine: salvati cassiere (Classifica Staff), sconto globale e reparti coinvolti
Dove: `preordini.js`, riga ~845, in `aggiungiPreordineAlleComande`
Aggiornata poi da PRE-26b: …e dopo il salvataggio, se un'altra cassa ha usato lo stesso numero nello stesso istante, la comanda salvata dopo prende il numero successivo.

**Vecchio:**
```js
    totale: totaleComandaCalcolato,  // <--- SALVATO NEL DB
    preordine: true
};

// 9️⃣ Controllo duplicati
const existing = await db.ref("comande").orderByChild("numero").equalTo(numeroComandaFinale).once("value");
if (existing.exists()) {
    notifypreordini(`❌ Comanda ${numeroComandaFinale} già presente!`, "error");
    return;
}

// Salvataggio ed eliminazione dal preordine
await db.ref("comande").push(nuovaComanda);
await preordiniRef.child(id).remove();
```
**Nuovo:**
```js
    totale: totaleComandaCalcolato,  // <--- SALVATO NEL DB
    scontoGlobale: p.scontoGlobale || null,
    uidCassiere: (typeof uid !== "undefined" && uid) ? uid : null, // BUG-64: conta nella Classifica Staff
    repartiCoinvolti: Object.entries({ cucina: cibo, bere, snack, extra1, extra2, extra3 }).filter(([, a]) => a.length > 0).map(([r]) => r), // BUG-45 (tracker)
    preordine: true
};

// 9️⃣ Il numero è già stato verificato libero prima di scalare il magazzino (BUG-44).
// BUG-48/BUG-06: il preordine viene tolto SOLO se è ancora in mano a questa cassa (il cliente può averlo annullato)
const consumato = await preordiniRef.child(id).transaction(cur => {
    if (cur === null) return null;
    if (cur.presoDa !== mioClaim) return;
    return null;
}).catch(() => null);
if (!consumato || !consumato.committed) {
    await restituisciMagazzino();
    notifypreordini("⚠️ Il preordine è stato annullato dal cliente o preso da un'altra cassa: comanda non creata.", "warn");
    return;
}

// Salvataggio ed eliminazione dal preordine
let refNuovaComanda;
try {
    refNuovaComanda = await db.ref("comande").push(nuovaComanda);
} catch (errPush) {
    await restituisciMagazzino();
    await preordiniRef.child(id).set(p).catch(() => {}); // rimette il preordine in lista
    notifypreordini("❌ Errore creazione comanda: " + errPush.message, "error");
    return;
}
// PRE-26: due casse che accettano insieme due preordini diversi possono calcolare lo stesso numero.
// Dopo il salvataggio si controlla (due volte, a distanza di poco): tiene il numero la comanda con la chiave
// più vecchia, l'altra passa al primo numero libero.
try {
    for (let controllo = 0; controllo < 2; controllo++) {
        if (controllo > 0) await new Promise(r => setTimeout(r, 1200));
        const doppi = Object.keys((await db.ref("comande").orderByChild("numero").equalTo(numeroComandaFinale).once("value")).val() || {}).sort();
        if (doppi.length > 1 && doppi[0] !== refNuovaComanda.key) {
            const nuovoNumero = await prossimoNumeroLibero();
            if (nuovoNumero) {
                await refNuovaComanda.update({ numero: nuovoNumero });
                numeroComandaFinale = nuovoNumero;
                nuovaComanda.numero = nuovoNumero;
            }
        }
    }
} catch (e) { console.warn("Controllo numero doppio non riuscito", e); }
```

### BUG-58a — Pagina clienti: preordini disattivi se l'impostazione non esiste (come in Admin)
Dove: `preordini.js`, riga ~959, in `initPreordiniClienti`

**Vecchio:**
```js
const preordiniAbilitati = snapImpostazioni.val() ?? true;
```
**Nuovo:**
```js
const preordiniAbilitati = snapImpostazioni.val() === true; // BUG-58: l'Admin li mostra OFF se la chiave non esiste
```

### BUG-58b — (segue) tab Preordini in Cassa/Admin con lo stesso default
Dove: `preordini.js`, riga ~1868, in `evento DOMContentLoaded della pagina`

**Vecchio:**
```js
const preordiniAbilitati = snap.val() ?? true;
```
**Nuovo:**
```js
const preordiniAbilitati = snap.val() === true; // BUG-58
```

### BUG-75 — Pagina clienti: il tempo per annullare è quello impostato dall'Admin (max 55 s per le regole Firebase)
Dove: `preordini.js`, riga ~1006, in `initPreordiniClienti`

**Vecchio:**
```js
window.settings.snackAbilitato = imp.snackAbilitato === true;
```
**Nuovo:**
```js
// N9: prima il cliente aveva sempre 30 s, qualunque fosse "tempoAnnullamento". Max 55 s: le regole permettono la cancellazione entro 60 s.
window.settings.tempoAnnullamento = Math.min(Math.max(parseInt(imp.tempoAnnullamento, 10) || 30, 5), 55);
window.settings.snackAbilitato = imp.snackAbilitato === true;
```

### BUG-07 — Preordine: salvati id, sconto e tag dieta del piatto (comanda al prezzo giusto)
Dove: `preordini.js`, riga ~1575, in `click di inviaBtn`

**Vecchio:**
```js
nome: c.nome, prezzo: c.prezzo, extraPrezzo: c.extraPrezzo || 0, varianti: c.varianti || [],
```
**Nuovo:**
```js
id: c.id || null, sconto: c.sconto || null, tags: c.tags || null, // BUG-07: prima sconto e tag andavano persi
nome: c.nome, prezzo: c.prezzo, extraPrezzo: c.extraPrezzo || 0, varianti: c.varianti || [],
```

### BUG-06 — Annulla del cliente: se la cassa ha già preso/accettato l'ordine viene detto che non è più annullabile
Dove: `preordini.js`, riga ~1686, in `click di inviaBtn`

**Vecchio:**
```js
try {
    await preordiniRef.child(preordineId).remove();
    mostraNotificaCentrale("🚫 Ordine annullato!");
} catch(err) {}

btnInviaMain.innerHTML = "📩 Invia Preordine";
```
**Nuovo:**
```js
// BUG-06: prima l'errore veniva ignorato e un ordine già accettato risultava "annullato"
let annullabile = true;
try {
    const snapAnn = await preordiniRef.child(preordineId).once("value");
    if (!snapAnn.exists() || snapAnn.val().presoDa) annullabile = false;
} catch (e) { /* senza login le regole possono vietare la lettura: decide la cancellazione */ }
if (annullabile) {
    try { await preordiniRef.child(preordineId).remove(); }
    catch (err) { annullabile = false; }
}
if (!annullabile) {
    mostraNotificaCentrale("⚠️ L'ordine è già stato preso in carico: non è più annullabile.");
    setTimeout(() => location.reload(), 3000);
    return;
}
mostraNotificaCentrale("🚫 Ordine annullato!");

btnInviaMain.innerHTML = "📩 Invia Preordine";
```

### BUG-60 — Pagina clienti: compaiono tutti i piatti vendibili in cassa (categorie personalizzate ed Extra spenti col fallback)
Dove: `preordini.js`, riga ~1021, in `initPreordiniClienti`

**Vecchio:**
```js
const categorieOrdine = ["cibi", "snack", "bevande"];
if (window.settings.extra1Abilitato) categorieOrdine.push("extra1");
if (window.settings.extra2Abilitato) categorieOrdine.push("extra2");
if (window.settings.extra3Abilitato) categorieOrdine.push("extra3");
```
**Nuovo:**
```js
// BUG-60 / BUG-53 (CLI-17, CLI-27): in cassa si vendono anche i piatti dei reparti Extra spenti (vanno nel
// reparto di fallback) e quelli con categorie personalizzate (Fritti, Dolci, nome del reparto…): online uguale.
const categorieOrdine = ["cibi", "snack", "bevande", "extra1", "extra2", "extra3"];
Object.values(menuData || {}).forEach(i => {
    let c = (i.categoria || "cibi").toLowerCase();
    if (c === "cibo") c = "cibi";
    if (c !== "servizio" && !categorieOrdine.includes(c)) categorieOrdine.push(c);
});
```

### BUG-53a — Modalità tavolo senza numero nel link: avviso chiaro…
Dove: `preordini.js`, riga ~1297, in `initPreordiniClienti`

**Vecchio:**
```js
infoBox.innerHTML = `🍽️ Stai ordinando per il <b>Tavolo ${tavoloPreimpostato || "Sconosciuto"}</b>. Ti porteremo tutto noi!`;
```
**Nuovo:**
```js
infoBox.innerHTML = tavoloPreimpostato
    ? `🍽️ Stai ordinando per il <b>Tavolo ${escapeHtml(tavoloPreimpostato)}</b>. Ti porteremo tutto noi!`
    : `⚠️ Link del tavolo non valido: inquadra di nuovo il QR code che trovi sul tavolo.`; // BUG-53
```

### BUG-53b/BUG-76 — …e invio bloccato; prima dell'invio prezzi e disponibilità vengono ricontrollati sul menu attuale
Dove: `preordini.js`, riga ~1582, in `click di inviaBtn`

**Vecchio:**
```js
if (piatti.length === 0) { notifypreordini("⚠ Il carrello è vuoto!", "warn"); return; }
```
**Nuovo:**
```js
if (piatti.length === 0) { notifypreordini("⚠ Il carrello è vuoto!", "warn"); return; }
if (window.currentPreorderMode === "tavolo" && !new URLSearchParams(window.location.search).get('t')) {
    notifypreordini("⚠ Link del tavolo non valido: inquadra di nuovo il QR code del tavolo.", "warn"); return; // BUG-53
}
// N10: il menu della pagina era quello caricato all'apertura. Prima di inviare si rilegge: piatti bloccati
// o con ingredienti finiti non partono e prezzo/sconto sono quelli attuali.
try {
    const [snapMenuNow, snapIngNow] = await Promise.all([db.ref("menu").once("value"), db.ref("ingredienti").once("value")]);
    const menuNow = snapMenuNow.val() || {}, ingNow = snapIngNow.val() || {};
    for (const pz of piatti) {
        if (!pz.id) continue;
        const m = menuNow[pz.id];
        const finito = m && (m.ingredienti || []).some(ing => ing && ing.id && ingNow[ing.id] &&
            (ingNow[ing.id].disponibile === false || ingNow[ing.id].rimanente === 0));
        if (!m || m.bloccato || finito) {
            notifypreordini(`⚠ "${pz.nome}" non è più disponibile: toglilo dal carrello.`, "warn");
            return;
        }
        pz.prezzo = Number(m.prezzo) || 0;
        pz.sconto = m.sconto || null;
    }
} catch (e) { console.warn("Controllo menu prima dell'invio non riuscito", e); }
```

### BUG-98b — (segue) stessa regola nella pagina clienti e nelle schede preordini
Dove: `preordini.js`, riga ~64, in `listener impostazioni/chiusuraServizio`

**Vecchio:**
```js
db.ref("impostazioni/chiusuraServizio/chiusi").on("value", snap => {
    window.repartiChiusi = snap.val() || {};
```
**Nuovo:**
```js
db.ref("impostazioni/chiusuraServizio").on("value", snap => {
    const datiChiusura = snap.val() || {};
    window.repartiChiusi = datiChiusura.abilitato === true ? (datiChiusura.chiusi || {}) : {}; // BUG-98
```

### BUG-98c — (segue) caricamento iniziale della pagina clienti
Dove: `preordini.js`, riga ~1003, in `initPreordiniClienti`

**Vecchio:**
```js
window.repartiChiusi = imp.chiusuraServizio?.chiusi || {};
```
**Nuovo:**
```js
window.repartiChiusi = imp.chiusuraServizio?.abilitato === true ? (imp.chiusuraServizio.chiusi || {}) : {}; // BUG-98
```

### BUG-105 — Pagina clienti già aperta: prezzi e sconti si aggiornano quando l'Admin li cambia (prima restavano quelli dell'apertura)
Dove: `preordini.js`, riga ~1433, in `initPreordiniClienti`

**Vecchio:**
```js
// Listener realtime combinato che si basa sulla memoria globale!
db.ref("menu").on("value", snapMenu => {
    window.menuPreordini = snapMenu.val() || {};
```
**Nuovo:**
```js
// BUG-105 (SCO-08): prezzo e sconto mostrati sulle schede dei piatti seguono il menu attuale
const aggiornaPrezziClienti = menuNuovo => {
    for (const id in menuItems) {
        const nuovo = menuNuovo[id];
        if (!nuovo) continue;
        const vecchio = menuItems[id];
        if (vecchio.prezzo === nuovo.prezzo && JSON.stringify(vecchio.sconto || null) === JSON.stringify(nuovo.sconto || null)) continue;
        menuItems[id] = { ...vecchio, prezzo: nuovo.prezzo, sconto: nuovo.sconto || null };
        const item = menuItems[id];
        const riga = document.getElementById("btn-add-" + id)?.closest(".menu-item");
        if (!riga) continue;
        const spanPrezzo = riga.querySelector(".piatto-prezzo");
        if (spanPrezzo) spanPrezzo.innerHTML = item.sconto && item.sconto.tipo === "percentuale"
            ? `<span style="text-align: right; display:inline-block;">
                <span style="text-decoration: line-through; color:#888; font-size: 0.9em;">€${Number(item.prezzo).toFixed(2)}</span><br>
                <span style="font-weight:bold; color:#d9534f;">€${(item.prezzo * (1 - item.sconto.valore / 100)).toFixed(2)}</span>
               </span>`
            : `<span>€${Number(item.prezzo).toFixed(2)}</span>`;
        let divSconto = riga.querySelector(".piatto-sconto");
        const testoSconto = !item.sconto ? "" : item.sconto.tipo === "percentuale" ? `${item.sconto.valore}% di sconto`
            : item.sconto.tipo === "x_paga_y" ? `Prendi ${item.sconto.valore.x} Paga ${item.sconto.valore.y}`
            : item.sconto.tipo === "x_paga_y_fisso" ? `Prendi ${item.sconto.valore.x} Paga €${Number(item.sconto.valore.y).toFixed(2)}` : "";
        if (!testoSconto && divSconto) divSconto.remove();
        else if (testoSconto) {
            if (!divSconto) {
                divSconto = document.createElement("div");
                divSconto.className = "piatto-sconto";
                divSconto.style.cssText = "color:#d9534f; text-align:center; font-weight:bold; font-size:0.85em; margin-bottom: 5px;";
                riga.querySelector(".menu-item-top")?.after(divSconto);
            }
            divSconto.textContent = testoSconto;
        }
    }
};

// Listener realtime combinato che si basa sulla memoria globale!
db.ref("menu").on("value", snapMenu => {
    window.menuPreordini = snapMenu.val() || {};
    aggiornaPrezziClienti(window.menuPreordini); // BUG-105
```

### BUG-29d — (segue BUG-29) Pagina Preordini: stesso calcolo del prezzo scontato dei contorni a pagamento
Dove: `preordini.js`, riga ~2466, in `renderListaPiattiComboCliente`

**Vecchio:**
```js
    totaleExtra += Math.max(0, costoGruppo);
});
```
**Nuovo:**
```js
    totaleExtra += Math.max(0, costoGruppo);
    g.costoUnitario = Math.max(0, costoGruppo) / g.count; // prezzo scontato di ogni contorno del gruppo (serve a prezzoPagato)
});
```

### BUG-29e — (segue BUG-29) Pagina Preordini: prezzoPagato del contorno salvato già scontato
Dove: `preordini.js`, riga ~2515, in `renderListaPiattiComboCliente`

**Vecchio:**
```js
prezzoPagato: (index >= maxGratis) ? c.prezzoBase : 0, 
```
**Nuovo:**
```js
prezzoPagato: (index >= maxGratis) ? ((gruppiPagamento[c.id || c.nome] && gruppiPagamento[c.id || c.nome].costoUnitario !== undefined) ? gruppiPagamento[c.id || c.nome].costoUnitario : c.prezzoBase) : 0, 
```

### BUG-115 — Pagina cliente: un solo punto decide il bottone "Invia Preordine" (preordini spenti → "Preordini disabilitati"; modalità del link spenta → "Questa modalità è disabilitata")
Dove: `preordini.js`, riga ~91, in `aggiornaBottoneInvioCliente`
Prima tre listener scrivevano lo stesso bottone e vinceva l'ultimo: con i preordini spenti il cliente leggeva "Questa modalità è disabilitata" (PRE-01), e riaccendendo i preordini dall'Admin il bottone si riattivava anche su una modalità spenta (es. ?mode=deliveroo).

**Vecchio:**
```js
db.ref("impostazioni/preordiniAbilitati").on("value", snap => {
```
**Nuovo:**
```js
// BUG-115: stato del bottone del cliente deciso in un solo punto (preordini accesi + modalità del link accesa)
function aggiornaBottoneInvioCliente() {
    const inviaBtn = document.getElementById("inviaPreordineBtn");
    if (!inviaBtn) return;
    const globali = !!(window.settings && window.settings.preordiniAbilitati === true);
    const modo = window.__modoPreordineAttivo !== false; // finché la modalità non è stata letta non blocca
    inviaBtn.disabled = !globali || !modo;
    inviaBtn.innerText = !globali ? "⚠ Preordini disabilitati" : (modo ? "📩 Invia Preordine" : "⚠ Questa modalità è disabilitata");
    inviaBtn.style.background = (globali && modo) ? "linear-gradient(135deg, #4caf50, #2e7d32)" : "#999";
}
db.ref("impostazioni/preordiniAbilitati").on("value", snap => {
```

### BUG-115b — (segue BUG-115) Listener preordiniAbilitati
Dove: `preordini.js`, riga ~109, in `listener impostazioni/preordiniAbilitati`

**Vecchio:**
```js
if (inviaBtn) {
    inviaBtn.disabled = !val;
    inviaBtn.innerText = val ? "📩 Invia Preordine" : "⚠ Preordini disabilitati";
}
```
**Nuovo:**
```js
if (inviaBtn) aggiornaBottoneInvioCliente(); // BUG-115
```

### BUG-115c — (segue BUG-115) initPreordiniClienti
Dove: `preordini.js`, riga ~109, in `listener impostazioni/preordiniAbilitati`

**Vecchio:**
```js
if (!preordiniAbilitati) {
    if (inviaBtn) {
        inviaBtn.disabled = true;
        inviaBtn.innerText = "⚠ Preordini disabilitati";
    }
    if (menuDiv) menuDiv.innerHTML = "<p>I preordini sono disabilitati.</p>";
} else {
    if (inviaBtn) {
        inviaBtn.disabled = false;
        inviaBtn.innerText = "📩 Invia Preordine";
    }
    if (menuDiv) menuDiv.innerHTML = "";
}
```
**Nuovo:**
```js
aggiornaBottoneInvioCliente(); // BUG-115
if (!preordiniAbilitati) {
    if (menuDiv) menuDiv.innerHTML = "<p>I preordini sono disabilitati.</p>";
} else {
    if (menuDiv) menuDiv.innerHTML = "";
}
```

### BUG-115d — (segue BUG-115) Listener della modalità del link
Dove: `preordini.js`, riga ~1255, in `initPreordiniClienti`

**Vecchio:**
```js
if (!modeEnabled || !window.settings.preordiniAbilitati) {
    if (inviaBtn) {
        inviaBtn.disabled = true;
        inviaBtn.innerText = "⚠ Questa modalità è disabilitata";
        inviaBtn.style.background = "#999";
    }
} else {
    if (inviaBtn) {
        inviaBtn.disabled = false;
        inviaBtn.innerText = "📩 Invia Preordine";
        inviaBtn.style.background = "linear-gradient(135deg, #4caf50, #2e7d32)";
    }
}
```
**Nuovo:**
```js
window.__modoPreordineAttivo = !!modeEnabled;
aggiornaBottoneInvioCliente(); // BUG-115
```

## index.html

### BUG-03c — Avviso bacheca obbligatorio: si chiude solo con "HO LETTO E COMPRESO"
Dove: `index.html`, riga ~1973

**Vecchio:**
```html
<div id="modalAvvisoGlobale" class="modal-overlay hidden" style="z-index: 999999; display: none;">
```
**Nuovo:**
```html
<div id="modalAvvisoGlobale" class="modal-overlay hidden" data-obbligatorio="true" style="z-index: 999999; display: none;">
```

## stato-ordine.html

### BUG-45c — Tracker: usa i reparti reali della comanda; mai "TUTTO PRONTO" se un reparto sta ancora lavorando
Dove: `stato-ordine.html`, riga ~267

**Vecchio:**
```html
let repartiReali = { cucina: false, bere: false, snack: false, extra1: false, extra2: false, extra3: false };

if (comandaData.piatti) {
```
**Nuovo:**
```html
let repartiReali = { cucina: false, bere: false, snack: false, extra1: false, extra2: false, extra3: false };
// BUG-45: le comande nuove dicono quali reparti le preparano davvero (dopo i dirottamenti)
const coinvolti = Array.isArray(comandaData.repartiCoinvolti) ? comandaData.repartiCoinvolti : null;
if (coinvolti) coinvolti.forEach(r => { if (r in repartiReali) repartiReali[r] = true; });

if (!coinvolti && comandaData.piatti) {
```

### BUG-45d — (segue) per le comande vecchie niente regola sul nome e conta ogni reparto ancora al lavoro
Dove: `stato-ordine.html`, riga ~281

**Vecchio:**
```html
else if (cat === "snack" || cat.includes("fritti") || tipo === "snack" || nomePiatto.includes("patatine") || nomePiatto.includes("fritto")) repartiReali.snack = true;
```
**Nuovo:**
```html
else if (cat === "snack" || cat.includes("fritti") || tipo === "snack") repartiReali.snack = true; // BUG-24: niente regola sul nome
```

### BUG-45e — (segue) un reparto con stato "da fare"/"in elaborazione" è sempre mostrato
Dove: `stato-ordine.html`, riga ~294

**Vecchio:**
```html
// --- 2. GENERIAMO L'HTML SOLO PER I REPARTI CHE HANNO PIATTI ---
```
**Nuovo:**
```html
// BUG-45: un reparto che sta ancora lavorando la comanda va mostrato anche se la categoria dice altro
[["cucina", "statoCucina"], ["bere", "statoBere"], ["snack", "statoSnack"], ["extra1", "statoExtra1"], ["extra2", "statoExtra2"], ["extra3", "statoExtra3"]]
    .forEach(([r, k]) => { if (comandaData[k] === "da fare" || comandaData[k] === "in elaborazione") repartiReali[r] = true; });

// --- 2. GENERIAMO L'HTML SOLO PER I REPARTI CHE HANNO PIATTI ---
```

## cliente.html

### BUG-40b — Schermo cliente: prezzo di riga preso dalla cassa (niente doppio sconto)
Dove: `cliente.html`, riga ~219

**Vecchio:**
```html
db.ref("impostazioni/displayClienteAbilitato").on("value", snap => {
    monitorAbilitato = snap.val() ?? true;
```
**Nuovo:**
```html
db.ref("impostazioni/displayClienteAbilitato").on("value", snap => {
    monitorAbilitato = snap.val() === true; // BUG-58: in Admin il display risulta OFF se la chiave non esiste
```

### BUG-40c — Schermo cliente: usa il prezzo di riga calcolato dalla cassa
Dove: `cliente.html`, riga ~401

**Vecchio:**
```html
let prezzoSingoloScontato = p.prezzo || 0;
if (p.sconto && p.sconto.tipo === "percentuale") {
    prezzoSingoloScontato = prezzoSingoloScontato * (1 - (p.sconto.valore / 100));
}
const prezzoTotalePiatto = (prezzoSingoloScontato + (p.extraPrezzo || 0)) * (p.quantita || 1);
```
**Nuovo:**
```html
let prezzoSingoloScontato = p.prezzo || 0;
if (p.sconto && p.sconto.tipo === "percentuale") {
    prezzoSingoloScontato = prezzoSingoloScontato * (1 - (p.sconto.valore / 100));
}
// BUG-40: la cassa manda già il totale di riga (sconti, aggiunte, X paga Y): non va ricalcolato
const prezzoTotalePiatto = typeof p.prezzoRiga === "number"
    ? p.prezzoRiga
    : (prezzoSingoloScontato + (p.extraPrezzo || 0)) * (p.quantita || 1);
```

## sw.js

### BUG-59 — Cache offline: aggiunte stato-ordine, verifica, 404 e immagini delle monete (nuova versione cache)
Dove: `sw.js`, riga ~1

**Vecchio:**
```js
const CACHE_NAME = 'bistrobo-cache-v2'; 
const ASSETS_TO_CACHE = [
  './',
  './index.html',
  './cliente.html',
  './preordini.html',
```
**Nuovo:**
```js
const CACHE_NAME = 'bistrobo-cache-v3'; // BUG-59: nuova versione → i telefoni scaricano la lista aggiornata
const ASSETS_TO_CACHE = [
  './',
  './index.html',
  './cliente.html',
  './preordini.html',
  './stato-ordine.html',
  './verifica.html',
  './404.html',
  './manifest.json',
  './img/moneta2.png',
  './img/moneta1.png',
  './img/moneta05.png',
  './img/moneta02.png',
  './img/moneta01.png',
```

## 404.html

### BUG-57 — Pagina 404: applica anche modalità notte e temi stagionali
Dove: `404.html`, riga ~114

**Vecchio:**
```html
// Applica in tempo reale il tema del BistroBò
db.ref("impostazioni/tema").on("value", snap => {
  const tema = snap.val() || "default";
  document.body.className = ""; // pulizia classi
  document.body.classList.add("tema-" + tema, "tema-caricato");
});
```
**Nuovo:**
```html
// Applica in tempo reale il tema del BistroBò
// BUG-57: stessa logica delle altre pagine (tema manuale → stagionale → notte dalle 21 alle 5)
let temaManuale404 = "default", stagionali404 = false, notte404 = false;
function stagione404() {
  const d = new Date(), m = d.getMonth() + 1, g = d.getDate();
  if ((m === 3 && g >= 21) || m === 4 || m === 5 || (m === 6 && g <= 20)) return "primavera";
  if ((m === 6 && g >= 21) || m === 7 || m === 8 || (m === 9 && g <= 22)) return "estate";
  if ((m === 9 && g >= 23) || m === 10 || m === 11 || (m === 12 && g <= 20)) return "autunno";
  return "inverno";
}
function applicaTema404() {
  let tema = temaManuale404;
  if (stagionali404) tema = stagione404();
  if (notte404) { const h = new Date().getHours(); if (h >= 21 || h < 5) tema = "notte"; }
  document.body.className = ""; // pulizia classi
  document.body.classList.add("tema-" + tema, "tema-caricato");
}
db.ref("impostazioni/tema").on("value", snap => { temaManuale404 = snap.val() || "default"; applicaTema404(); });
db.ref("impostazioni/temiStagionaliAttivi").on("value", snap => { stagionali404 = snap.val() === true; applicaTema404(); });
db.ref("impostazioni/modalitaNotte").on("value", snap => { notte404 = snap.val() === true; applicaTema404(); });
setInterval(applicaTema404, 60000);
```

# Secondo giro — bug rinviati e test della LAN (ramo `fix/rinviati-e-lan`)

Correzioni fatte dopo la PR #3: i bug rinviati decisi insieme (BUG-15, 87, 52, 61, 120, UI-01, UI-09, SIC-16) e quelli trovati
facendo girare la batteria del foglio Debug_BistroBo anche sulla versione LAN (BUG-121…125, UI-01b, UI-01c). Per ogni blocco: file, riga
di prima e di dopo, **codice vecchio** e **codice nuovo**. Se un blocco tocca più correzioni è sotto la prima ("vedi anche").

## Indice (secondo giro)

| Codice | Correzione | File |
|---|---|---|
| BUG-15 | Numero comanda progressivo preso con una transazione: due casse non danno mai lo stesso numero | `main/script.js` |
| BUG-52 | Resto: monete da 5 centesimi e banconote da 100 e 200 € (immagini disegnate) | `sw.js` |
| BUG-61 | Telefono obbligatorio nei preordini: campo mostrato e chiesto anche in Fila e al Tavolo, letto in tempo reale | `main/script.js`, `preordini.js` |
| BUG-87 | Modifica comanda: se il totale cambia si rifà la divisione contanti/POS (pagamento misto: la chiede all'Admin) | `main/script.js` |
| BUG-120 | Lista dei preordini in Admin: due aggiornamenti ravvicinati non disegnano più insieme "Nessun preordine" e le schede | `preordini.js` |
| BUG-121 | Diete e allergeni [SG][SL][V][VG] anche sui monitor dei reparti | `main/script.js` |
| BUG-122 | Avviso in bacheca visibile subito simulando il reparto e nascosto tornando Admin | `main/script.js` |
| BUG-123 | Fondo cassa e importo spese accettano la virgola con qualsiasi lingua del browser | `index.html`, `main/script.js` |
| BUG-124 | Pagina cliente: nel riepilogo prima dell'invio nome, note, telefono, indirizzo e tavolo del link sono testo (non HTML) | `preordini.js` |
| BUG-125 | Pagina cliente: menu combo scontato, lo sconto non viene più applicato due volte nel carrello | `preordini.js` |
| BUG-126 | Lista comande Admin: stati mancanti delle comande vecchie corretti con una sola scrittura (prima, con centinaia di comande, pagina bloccata fino al crash) | `main/script.js` |
| SIC-16 | Regole del database: ogni reparto può cambiare solo lo stato del proprio reparto sulle comande | `firebase-rules-corrette.json` |
| UI-01 | Leggibilità dei temi: testi e bottoni con contrasto sufficiente in tutti i temi | `index.html`, `main/script.js`, `main/style.css` |
| UI-01b | Temi Notte e Astronave: testo scuro e leggibile nei bottoni dei piatti della Cassa | `main/style.css` |
| UI-01c | Tema chiaro: bottoni colorati del monitor (Scarti, Vista Sommario) con testo bianco | `main/style.css` |
| UI-09 | Cassa su telefono: impaginazione verticale usabile | `main/style.css` |

### BUG-15 — Numero comanda progressivo preso con una transazione: due casse non danno mai lo stesso numero

Dove: `main/script.js`, riga 875 (prima) → riga 875 (dopo)

**Vecchio:**
```js
                            showLoader();
                            
                            // 1. Cancella comande attuali, PREORDINI, contatore e cassa
                            await db.ref("comande").remove();
                            await db.ref("preordini").remove(); // 🔥 ELIMINA I PREORDINI PENDENTI
                            await db.ref("impostazioni/contatoreComande").set(0); 
                            await db.ref("impostazioni/fondoCassa").remove();
                            // BUG-04: il registro attività NON si cancella più qui (ha il suo pulsante "Svuota log")
```
**Nuovo:**
```js
                            showLoader();
                            
                            // 1. Cancella comande attuali, PREORDINI, contatore e cassa
                            await db.ref("comande").remove();
                            await db.ref("numeriComande").remove(); // BUG-15: prenotazioni dei numeri manuali
                            await db.ref("preordini").remove(); // 🔥 ELIMINA I PREORDINI PENDENTI
                            await db.ref("impostazioni/contatoreComande").set(0); 
                            await db.ref("impostazioni/fondoCassa").remove();
                            // BUG-04: il registro attività NON si cancella più qui (ha il suo pulsante "Svuota log")
```

Dove: `main/script.js`, riga 1950 (prima) → riga 1962 (dopo)

**Vecchio:**
```js
            });

            // 3. Cancella le comande attive, il contatore e il fondo cassa
            await db.ref("comande").remove();
            await db.ref("impostazioni/contatoreComande").set(0); 
			logAttivita(`Ha archiviato il turno con nome: "${nomeTurno}" e azzerato le casse.`);
            await db.ref("impostazioni/fondoCassa").remove(); 

            notify(`✅ Turno "${nomeTurno}" archiviato con successo!`, "success");
```
**Nuovo:**
```js
            });

            // 3. Cancella le comande attive, il contatore e il fondo cassa
            await db.ref("comande").remove();
            await db.ref("numeriComande").remove(); // BUG-15: prenotazioni dei numeri manuali
            await db.ref("impostazioni/contatoreComande").set(0);
			logAttivita(`Ha archiviato il turno con nome: "${nomeTurno}" e azzerato le casse.`);
            await db.ref("impostazioni/fondoCassa").remove(); 

            notify(`✅ Turno "${nomeTurno}" archiviato con successo!`, "success");
```

Dove: `main/script.js`, riga 4927 (prima) → riga 4940 (dopo) — vedi anche BUG-52

**Vecchio:**
```js
    }

    return prezzoBaseEExtra * q;
}
// -------------------- SOLDI --------------------
const soldi = [
    { val: 50, img: "img/banconota50.png" },
    { val: 20, img: "img/banconota20.png" },
    { val: 10, img: "img/banconota10.png" },
    { val: 5, img: "img/banconota5.png" },
    { val: 2, img: "img/moneta2.png" },
    { val: 1, img: "img/moneta1.png" },
    { val: 0.5, img: "img/moneta05.png" },
    { val: 0.2, img: "img/moneta02.png" },
    { val: 0.1, img: "img/moneta01.png" }
];
let totalePagato = 0;
const totalePagatoSpan = document.getElementById("totalePagato");
const restoDovutoSpan = document.getElementById("restoDovuto");
```
**Nuovo:**
```js
    }

    return prezzoBaseEExtra * q;
}
// -------------------- BUG-15: PRENOTAZIONE ATOMICA DEL NUMERO COMANDA (numerazione manuale) --------------------
// numeriComande/<numero> = { id: id della comanda, ts: quando è stato prenotato }.
// Una prenotazione resta valida finché la sua comanda esiste; se la comanda non c'è (invio fallito o comanda
// cancellata) la prenotazione scade dopo 30 secondi, il tempo massimo di un invio.
function chiaveNumeroComanda(numero) { return String(numero).replace(/[.#$\[\]\/]/g, "_"); }
async function prenotaNumeroComanda(numero, idComanda) {
    const refNumero = db.ref("numeriComande/" + chiaveNumeroComanda(numero));
    const prima = (await refNumero.once("value")).val();
    let idEsistente = null;
    if (prima && prima.id && prima.id !== idComanda) {
        const c = await db.ref("comande/" + prima.id).once("value");
        if (c.exists()) idEsistente = prima.id;
    }
    const adesso = Date.now();
    const res = await refNumero.transaction(attuale => {
        if (!attuale || attuale.id === idComanda) return { id: idComanda, ts: adesso };
        if (attuale.id === idEsistente) return; // la comanda con questo numero esiste: numero occupato
        if (adesso - (Number(attuale.ts) || 0) < 30000) return; // un'altra cassa lo sta inviando adesso
        return { id: idComanda, ts: adesso }; // prenotazione vecchia senza comanda: il numero è libero
    });
    return !!(res && res.committed);
}
function liberaNumeroComanda(numero, idComanda) {
    return db.ref("numeriComande/" + chiaveNumeroComanda(numero)).transaction(attuale => {
        if (attuale && attuale.id === idComanda) return null;
        return; // prenotato da un'altra comanda: non si tocca
    }).catch(() => {});
}
// -------------------- SOLDI --------------------
// BUG-52 (PAG-07): aggiunti 200 €, 100 € e 5 centesimi (prima il resto di 7,65 € si fermava a 7,60 e niente banconote sopra i 50 €)
const soldi = [
    { val: 200, img: "img/banconota200.png" },
    { val: 100, img: "img/banconota100.png" },
    { val: 50, img: "img/banconota50.png" },
    { val: 20, img: "img/banconota20.png" },
    { val: 10, img: "img/banconota10.png" },
    { val: 5, img: "img/banconota5.png" },
    { val: 2, img: "img/moneta2.png" },
    { val: 1, img: "img/moneta1.png" },
    { val: 0.5, img: "img/moneta05.png" },
    { val: 0.2, img: "img/moneta02.png" },
    { val: 0.1, img: "img/moneta01.png" },
    { val: 0.05, img: "img/moneta005.png" }
];
let totalePagato = 0;
const totalePagatoSpan = document.getElementById("totalePagato");
const restoDovutoSpan = document.getElementById("restoDovuto");
```

Dove: `main/script.js`, riga 11601 (prima) → riga 11664 (dopo)

**Vecchio:**
```js
            inviaBtn.disabled = true;
            inviaBtn.innerText = "Invio in corso...";

            let numeroComandaFinale = "";

            // --- 4. ASSEGNAZIONE NUMERO E CONTROLLO DUPLICATI SUPER SICURO ---
            if (window.settings.comandeProgressive) {
                // SISTEMA PROGRESSIVO AUTOMATICO
```
**Nuovo:**
```js
            inviaBtn.disabled = true;
            inviaBtn.innerText = "Invio in corso...";

            let numeroComandaFinale = "";
            const refComandaNuova = db.ref("comande").push(); // BUG-15: l'id serve già per prenotare il numero
            let numeroPrenotato = null;

            // --- 4. ASSEGNAZIONE NUMERO E CONTROLLO DUPLICATI SUPER SICURO ---
            if (window.settings.comandeProgressive) {
                // SISTEMA PROGRESSIVO AUTOMATICO
```

Dove: `main/script.js`, riga 11641 (prima) → riga 11706 (dopo)

**Vecchio:**
```js
            } else {
                // SISTEMA MANUALE TRADIZIONALE
                numeroComandaFinale = String(num) + lettera;
                const existing = await db.ref("comande").orderByChild("numero").equalTo(numeroComandaFinale).once("value");
                
                if (existing.exists()) {
                    notify("❌ Comanda " + numeroComandaFinale + " già presente! Non è possibile inviarne un'altra identica.", "error");
                    inviaBtn.disabled = false;
                    inviaBtn.innerText = "Invia Comanda";
                    return;
```
**Nuovo:**
```js
            } else {
                // SISTEMA MANUALE TRADIZIONALE
                numeroComandaFinale = String(num) + lettera;
                const existing = await db.ref("comande").orderByChild("numero").equalTo(numeroComandaFinale).once("value");
                // BUG-15 (CON-02): il controllo qui sopra non basta se due casse inviano lo stesso numero nello stesso istante.
                // Il numero viene anche prenotato con una transazione: lo ottiene una sola cassa.
                if (!existing.exists() && await prenotaNumeroComanda(numeroComandaFinale, refComandaNuova.key)) numeroPrenotato = numeroComandaFinale;

                if (!numeroPrenotato) {
                    notify("❌ Comanda " + numeroComandaFinale + " già presente! Non è possibile inviarne un'altra identica.", "error");
                    inviaBtn.disabled = false;
                    inviaBtn.innerText = "Invia Comanda";
                    return;
```

Dove: `main/script.js`, riga 11655 (prima) → riga 11723 (dopo)

**Vecchio:**
```js
            const richieste = calcolaRichiesteDaPiatti(piattiValidi);
            const resIng = await applicaDecrementiIngredienti(richieste);

            if (!resIng.success) {
                notify("Impossibile inviare comanda: " + (resIng.message || "errore ingredienti"), "error");
                // Tolto return, il finally sblocca
                throw new Error(resIng.message || "errore ingredienti"); 
            }

            // --- 6. COSTRUZIONE OGGETTO COMANDA (MANTENUTO E MIGLIORATO) ---
			const orario = new Date().toLocaleTimeString("it-IT", { hour12: false });
			const ref = db.ref("comande").push();
			
			// 🔹 FIX ANTI-CRASH: Assegniamo " = []" in fase di destrutturazione. 
			// Se una categoria manca o è vuota, JS le assegnerà forzatamente un array vuoto, evitando l'errore .length.
			const {
```
**Nuovo:**
```js
            const richieste = calcolaRichiesteDaPiatti(piattiValidi);
            const resIng = await applicaDecrementiIngredienti(richieste);

            if (!resIng.success) {
                if (numeroPrenotato) liberaNumeroComanda(numeroPrenotato, refComandaNuova.key); // BUG-15: il numero torna libero
                notify("Impossibile inviare comanda: " + (resIng.message || "errore ingredienti"), "error");
                // Tolto return, il finally sblocca
                throw new Error(resIng.message || "errore ingredienti"); 
            }

            // --- 6. COSTRUZIONE OGGETTO COMANDA (MANTENUTO E MIGLIORATO) ---
			const orario = new Date().toLocaleTimeString("it-IT", { hour12: false });
			const ref = refComandaNuova; // BUG-15: stesso id usato per prenotare il numero
			
			// 🔹 FIX ANTI-CRASH: Assegniamo " = []" in fase di destrutturazione. 
			// Se una categoria manca o è vuota, JS le assegnerà forzatamente un array vuoto, evitando l'errore .length.
			const {
```

### BUG-52 — Resto: monete da 5 centesimi e banconote da 100 e 200 € (immagini disegnate)

Dove: `sw.js`, riga 1 (prima) → riga 1 (dopo)

**Vecchio:**
```js
const CACHE_NAME = 'bistrobo-cache-v3'; // BUG-59: nuova versione → i telefoni scaricano la lista aggiornata
const ASSETS_TO_CACHE = [
  './',
  './index.html',
  './cliente.html',
```
**Nuovo:**
```js
const CACHE_NAME = 'bistrobo-cache-v4'; // BUG-52: nuove immagini dei soldi → i telefoni scaricano la lista aggiornata
const ASSETS_TO_CACHE = [
  './',
  './index.html',
  './cliente.html',
```

Dove: `sw.js`, riga 12 (prima) → riga 12 (dopo)

**Vecchio:**
```js
  './img/moneta1.png',
  './img/moneta05.png',
  './img/moneta02.png',
  './img/moneta01.png',
  './main/style.css',
  './main/script.js',
  './preordini.js',
  './favicon.ico',
```
**Nuovo:**
```js
  './img/moneta1.png',
  './img/moneta05.png',
  './img/moneta02.png',
  './img/moneta01.png',
  './img/moneta005.png', // BUG-52
  './img/banconota200.png',
  './img/banconota100.png',
  './img/banconota50.png',
  './img/banconota20.png',
  './img/banconota10.png',
  './img/banconota5.png',
  './main/style.css',
  './main/script.js',
  './preordini.js',
  './favicon.ico',
```

### BUG-61 — Telefono obbligatorio nei preordini: campo mostrato e chiesto anche in Fila e al Tavolo, letto in tempo reale

Dove: `main/script.js`, riga 1117 (prima) → riga 1118 (dopo)

**Vecchio:**
```js
            window.settings.preordiniAbilitati = val;
            aggiornaVisibilitaSuonoPreordini();
        });
    }
    // 🔹 ORDINA PREORDINI
    const toggleOrdinaPreordiniBtn = document.getElementById("toggleOrdinaPreordiniBtn");
    const settingOrdinaPreordiniDiv = document.getElementById("settingOrdinaPreordini");
    const ordinaPreordiniRef = db.ref("impostazioni/ordinaPreordini");
```
**Nuovo:**
```js
            window.settings.preordiniAbilitati = val;
            aggiornaVisibilitaSuonoPreordini();
        });
    }
    // BUG-61 (IMP-15): "Telefono obbligatorio nei preordini" (impostazioni/preordiniRichiediInfo) ora esiste in Admin e funziona
    const toggleRichiediInfoBtn = document.getElementById("togglePreordiniRichiediInfoBtn");
    const settingRichiediInfoDiv = document.getElementById("settingRichiediInfoPreordini");
    if (toggleRichiediInfoBtn) {
        initToggle(toggleRichiediInfoBtn, db.ref("impostazioni/preordiniRichiediInfo"), {on: "ON", off: "OFF"}, false, val => {
            window.settings.preordiniRichiediInfo = val;
        });
        db.ref("impostazioni/preordiniAbilitati").on("value", snap => {
            if (settingRichiediInfoDiv) settingRichiediInfoDiv.style.display = (snap.exists() && snap.val() === true) ? "flex" : "none";
        });
    }
    // 🔹 ORDINA PREORDINI
    const toggleOrdinaPreordiniBtn = document.getElementById("toggleOrdinaPreordiniBtn");
    const settingOrdinaPreordiniDiv = document.getElementById("settingOrdinaPreordini");
    const ordinaPreordiniRef = db.ref("impostazioni/ordinaPreordini");
```

Dove: `preordini.js`, riga 11 (prima) → riga 11 (dopo)

**Vecchio:**
```js
// BUG-63: il testo scritto dal cliente (nome, telefono, indirizzo, note…) va mostrato come testo, mai come HTML
function escapeHtml(testo) {
    return String(testo ?? "").replace(/[&<>"'`]/g, ch => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;", "`": "&#96;" }[ch]));
}
let ingredientiGlobali = {}; // Per avere gli ingredienti sempre a disposizione

// ================================================================
// 🔹 1️⃣ GESTIONE TEMA GLOBALE (Manuale, Stagionale, Notte)
```
**Nuovo:**
```js
// BUG-63: il testo scritto dal cliente (nome, telefono, indirizzo, note…) va mostrato come testo, mai come HTML
function escapeHtml(testo) {
    return String(testo ?? "").replace(/[&<>"'`]/g, ch => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;", "`": "&#96;" }[ch]));
}
// BUG-61 (IMP-15): con "Telefono obbligatorio nei preordini" acceso il campo telefono compare anche in Fila e al Tavolo
// (Deliveroo ed Evento lo mostrano e lo chiedono già)
function telefonoRichiestoDallaModalita() { return window.currentPreorderMode === "deliveroo" || window.currentPreorderMode === "sanmatteo"; }
function aggiornaCampoTelefonoRichiesto() {
    const telWrap = document.getElementById("telefonoWrapper");
    if (!telWrap || telefonoRichiestoDallaModalita()) return;
    telWrap.style.display = (window.settings && window.settings.preordiniRichiediInfo === true) ? "block" : "none";
}
let ingredientiGlobali = {}; // Per avere gli ingredienti sempre a disposizione

// ================================================================
// 🔹 1️⃣ GESTIONE TEMA GLOBALE (Manuale, Stagionale, Notte)
```

Dove: `preordini.js`, riga 977 (prima) → riga 988 (dopo)

**Vecchio:**
```js
  totale = 0;

  // 🔹 Applica tema dal DB prima di mostrare tutto
  applicaTemaDaDatabase();
    // Legge la nuova impostazione
    const snapInfo = await db.ref("impostazioni/preordiniRichiediInfo").once("value");
    window.settings.preordiniRichiediInfo = snapInfo.exists() ? snapInfo.val() : false;
   

    // 🟢 AGGIUNGI QUESTE DUE RIGHE ESATTAMENTE QUI:
    const snapExtra = await db.ref("impostazioni/sistemaExtraAbilitato").once("value");
```
**Nuovo:**
```js
  totale = 0;

  // 🔹 Applica tema dal DB prima di mostrare tutto
  applicaTemaDaDatabase();
    // BUG-61 (IMP-15): "Telefono obbligatorio nei preordini" letto in tempo reale e usato davvero
    db.ref("impostazioni/preordiniRichiediInfo").on("value", snapInfo => {
        window.settings.preordiniRichiediInfo = snapInfo.exists() && snapInfo.val() === true;
        aggiornaCampoTelefonoRichiesto();
    });
   

    // 🟢 AGGIUNGI QUESTE DUE RIGHE ESATTAMENTE QUI:
    const snapExtra = await db.ref("impostazioni/sistemaExtraAbilitato").once("value");
```

Dove: `preordini.js`, riga 1298 (prima) → riga 1311 (dopo)

**Vecchio:**
```js
            ? `🍽️ Stai ordinando per il <b>Tavolo ${escapeHtml(tavoloPreimpostato)}</b>. Ti porteremo tutto noi!`
            : `⚠️ Link del tavolo non valido: inquadra di nuovo il QR code che trovi sul tavolo.`; // BUG-53
        document.getElementById("campiDinamiciWrapper").prepend(infoBox);
    }
    // Permette al cliente di cancellare un piatto se ci ha ripensato
    function rimuoviDalCarrello(index) {
        carrelloCliente.splice(index, 1);
        aggiornaRiepilogoCarrelloUI();
```
**Nuovo:**
```js
            ? `🍽️ Stai ordinando per il <b>Tavolo ${escapeHtml(tavoloPreimpostato)}</b>. Ti porteremo tutto noi!`
            : `⚠️ Link del tavolo non valido: inquadra di nuovo il QR code che trovi sul tavolo.`; // BUG-53
        document.getElementById("campiDinamiciWrapper").prepend(infoBox);
    }
    aggiornaCampoTelefonoRichiesto(); // BUG-61
    // Permette al cliente di cancellare un piatto se ci ha ripensato
    function rimuoviDalCarrello(index) {
        carrelloCliente.splice(index, 1);
        aggiornaRiepilogoCarrelloUI();
```

Dove: `preordini.js`, riga 1567 (prima) → riga 1581 (dopo)

**Vecchio:**
```js
        } else if (window.currentPreorderMode === "sanmatteo") {
            if (!telValue || telPuro.length < 8) { notifypreordini("⚠ Inserisci un numero di telefono valido (min. 8 cifre)!", "warn"); return; }
            if (document.getElementById("posizioneCliente").value.trim().length < 2) { notifypreordini("⚠ Inserisci una postazione valida!", "warn"); return; }
            if (!document.getElementById("orarioConsegnaCliente").value.trim()) { notifypreordini("⚠ Inserisci l'orario desiderato!", "warn"); return; }
        }

        const piatti = carrelloCliente.map(c => {
            return {
```
**Nuovo:**
```js
        } else if (window.currentPreorderMode === "sanmatteo") {
            if (!telValue || telPuro.length < 8) { notifypreordini("⚠ Inserisci un numero di telefono valido (min. 8 cifre)!", "warn"); return; }
            if (document.getElementById("posizioneCliente").value.trim().length < 2) { notifypreordini("⚠ Inserisci una postazione valida!", "warn"); return; }
            if (!document.getElementById("orarioConsegnaCliente").value.trim()) { notifypreordini("⚠ Inserisci l'orario desiderato!", "warn"); return; }
        } else if (window.settings.preordiniRichiediInfo === true) {
            // BUG-61: telefono obbligatorio anche in Fila e al Tavolo
            if (!telValue || telPuro.length < 8) { notifypreordini("⚠ Inserisci un numero di telefono valido (min. 8 cifre)!", "warn"); return; }
        }

        const piatti = carrelloCliente.map(c => {
            return {
```

Dove: `preordini.js`, riga 1615 (prima) → riga 1632 (dopo)

**Vecchio:**
```js
        } else if (window.currentPreorderMode === "tavolo") {
            const urlP = new URLSearchParams(window.location.search);
            html += `<p><b>Tavolo:</b> ${urlP.get('t')}</p>`;
        }

        html += `<hr><h3>Piatti</h3>`;
        piatti.forEach(p => { html += `<div>${p.quantita}× ${p.nome} — €${p.prezzo.toFixed(2)}</div>`; });
        html += `<hr><p><b>Totale: €${totale.toFixed(2)}</b></p>`;
```
**Nuovo:**
```js
        } else if (window.currentPreorderMode === "tavolo") {
            const urlP = new URLSearchParams(window.location.search);
            html += `<p><b>Tavolo:</b> ${urlP.get('t')}</p>`;
        }
        if (!telefonoRichiestoDallaModalita() && window.settings.preordiniRichiediInfo === true) {
            html += `<p><b>Telefono:</b> ${escapeHtml(telValue)}</p>`; // BUG-61
        }

        html += `<hr><h3>Piatti</h3>`;
        piatti.forEach(p => { html += `<div>${p.quantita}× ${p.nome} — €${p.prezzo.toFixed(2)}</div>`; });
        html += `<hr><p><b>Totale: €${totale.toFixed(2)}</b></p>`;
```

Dove: `preordini.js`, riga 1651 (prima) → riga 1671 (dopo)

**Vecchio:**
```js
            } else if (window.currentPreorderMode === "tavolo") {
                const urlP = new URLSearchParams(window.location.search);
                preordine.tavoloPreimpostato = urlP.get('t');
            }

            try {
                const nuovoPreordineRef = await preordiniRef.push(preordine);
                const preordineId = nuovoPreordineRef.key;
```
**Nuovo:**
```js
            } else if (window.currentPreorderMode === "tavolo") {
                const urlP = new URLSearchParams(window.location.search);
                preordine.tavoloPreimpostato = urlP.get('t');
            }
            if (!preordine.telefono && window.settings.preordiniRichiediInfo === true && telValue) preordine.telefono = telValue; // BUG-61

            try {
                const nuovoPreordineRef = await preordiniRef.push(preordine);
                const preordineId = nuovoPreordineRef.key;
```

### BUG-87 — Modifica comanda: se il totale cambia si rifà la divisione contanti/POS (pagamento misto: la chiede all'Admin)

Dove: `main/script.js`, riga 7453 (prima) → riga 7498 (dopo)

**Vecchio:**
```js
                    if (totMod < 0) totMod = 0;
                }
                updateData.totale = Math.round(totMod * 100) / 100;

                await db.ref("comande/" + id).update(updateData);
                
                // --- INIZIO LOGICA DETTAGLIATA LOG ---
                const formattaPiattiLog = (piattiArray) => (piattiArray || []).map(p => `${p.quantita}x ${p.nome}`).join(", ");
```
**Nuovo:**
```js
                    if (totMod < 0) totMod = 0;
                }
                updateData.totale = Math.round(totMod * 100) / 100;

                // BUG-87 (INC-07): se il totale cambia, anche la divisione contanti/POS va rifatta (prima restava quella
                // vecchia e statistiche e chiusura cassa non tornavano). Pagamento misto: la chiede all'Admin.
                const totPrima = Math.round((Number(comanda.totale) || 0) * 100) / 100;
                if (updateData.totale !== totPrima) {
                    if (comanda.metodoPagamento === "misto") {
                        const divisione = await chiediRipartizioneMisto(totPrima, updateData.totale, Number(comanda.importoContanti) || 0, Number(comanda.importoPos) || 0);
                        if (!divisione) return; // annullato: si resta nel popup Modifica comanda
                        updateData.importoContanti = divisione.contanti;
                        updateData.importoPos = divisione.pos;
                    } else if (comanda.metodoPagamento === "pos") {
                        updateData.importoContanti = 0;
                        updateData.importoPos = updateData.totale;
                    } else if (comanda.importoContanti !== undefined || comanda.importoPos !== undefined) {
                        updateData.importoContanti = updateData.totale;
                        updateData.importoPos = 0;
                    }
                }

                await db.ref("comande/" + id).update(updateData);
                
                // --- INIZIO LOGICA DETTAGLIATA LOG ---
                const formattaPiattiLog = (piattiArray) => (piattiArray || []).map(p => `${p.quantita}x ${p.nome}`).join(", ");
```

Dove: `main/script.js`, riga 13929 (prima) → riga 13998 (dopo)

**Vecchio:**
```js
});
// attiva di default "Aggiungi Comanda"
document.getElementById("aggiungiComandaTab").classList.add("active");
// ================= FUNZIONE POPUP CUSTOM (Sostituisce i prompt) =================
function chiediValoreConPopup(titolo, messaggio, valoreDefault, callback) {
    const overlay = document.createElement("div");
    overlay.className = "modal-overlay";
    overlay.style.zIndex = "10005";
```
**Nuovo:**
```js
});
// attiva di default "Aggiungi Comanda"
document.getElementById("aggiungiComandaTab").classList.add("active");
// ================= FUNZIONE POPUP CUSTOM (Sostituisce i prompt) =================
// BUG-87: nuova divisione contanti/POS quando la modifica cambia il totale di una comanda pagata in modo misto.
// Proposta: il POS resta quello di prima (se non supera il nuovo totale), la differenza va sui contanti.
// Restituisce { contanti, pos } oppure null se l'Admin annulla.
function chiediRipartizioneMisto(totalePrima, totaleNuovo, contantiPrima, posPrima) {
    return new Promise(resolve => {
        const r2 = n => Math.round(n * 100) / 100;
        const posProposto = r2(Math.min(Math.max(posPrima, 0), totaleNuovo));
        const contantiProposti = r2(totaleNuovo - posProposto);
        const overlay = document.createElement("div");
        overlay.className = "modal-overlay";
        overlay.id = "popupRipartizioneMisto";
        overlay.style.zIndex = "10006";
        overlay.dataset.obbligatorio = "true";
        overlay.dataset.invioNonConferma = "true";
        const modal = document.createElement("div");
        modal.className = "modal-varianti";
        modal.style.padding = "25px";
        modal.style.maxWidth = "380px";
        modal.innerHTML = `
            <h3 style="margin-top:0;">💳 Pagamento misto</h3>
            <p style="font-size:0.95em; margin-bottom:12px;">Il totale passa da <b>€ ${totalePrima.toFixed(2)}</b> a <b>€ ${totaleNuovo.toFixed(2)}</b>.<br>
            Prima: contanti € ${contantiPrima.toFixed(2)} · POS € ${posPrima.toFixed(2)}.<br>Come è stato pagato adesso?</p>
            <label style="display:block; font-weight:bold;">💵 Contanti</label>
            <input type="number" id="mistoModContanti" step="0.01" min="0" value="${contantiProposti.toFixed(2)}" style="width:100%; padding:10px; margin:4px 0 10px; box-sizing:border-box; font-size:1.1em;">
            <label style="display:block; font-weight:bold;">💳 POS</label>
            <input type="number" id="mistoModPos" step="0.01" min="0" value="${posProposto.toFixed(2)}" style="width:100%; padding:10px; margin:4px 0 6px; box-sizing:border-box; font-size:1.1em;">
            <div id="mistoModErrore" style="color:#d32f2f; font-weight:bold; min-height:1.3em; margin-bottom:8px;"></div>
            <div class="modal-actions" style="display:flex; gap:10px;">
                <button class="btn-chiudi" id="mistoModAnnulla" style="flex:1; margin:0;">Annulla</button>
                <button class="btn-salva" id="mistoModConferma" style="flex:1; margin:0;">Conferma</button>
            </div>`;
        overlay.appendChild(modal);
        document.body.appendChild(overlay);
        const inC = modal.querySelector("#mistoModContanti"), inP = modal.querySelector("#mistoModPos"), err = modal.querySelector("#mistoModErrore");
        // scrivendo un importo, l'altro si aggiorna da solo con la differenza
        inC.addEventListener("input", () => { const v = parseFloat(inC.value); if (!isNaN(v)) inP.value = r2(Math.max(totaleNuovo - v, 0)).toFixed(2); });
        inP.addEventListener("input", () => { const v = parseFloat(inP.value); if (!isNaN(v)) inC.value = r2(Math.max(totaleNuovo - v, 0)).toFixed(2); });
        modal.querySelector("#mistoModAnnulla").onclick = () => { overlay.remove(); resolve(null); };
        modal.querySelector("#mistoModConferma").onclick = () => {
            const c = r2(parseFloat(inC.value)), p = r2(parseFloat(inP.value));
            if (isNaN(c) || isNaN(p) || c < 0 || p < 0) { err.textContent = "Importi non validi."; return; }
            if (Math.abs(r2(c + p) - totaleNuovo) > 0.009) { err.textContent = `Contanti + POS devono fare € ${totaleNuovo.toFixed(2)}.`; return; }
            overlay.remove();
            resolve({ contanti: c, pos: p });
        };
    });
}
function chiediValoreConPopup(titolo, messaggio, valoreDefault, callback) {
    const overlay = document.createElement("div");
    overlay.className = "modal-overlay";
    overlay.style.zIndex = "10005";
```

### BUG-120 — Lista dei preordini in Admin: due aggiornamenti ravvicinati non disegnano più insieme "Nessun preordine" e le schede

Dove: `preordini.js`, riga 243 (prima) → riga 251 (dopo)

**Vecchio:**
```js
    const lista = document.getElementById("listaPreordiniAdmin");
    if (!lista) return;
    // salva sempre lo stato attuale
    ultimiPreordini = data;
    lista.innerHTML = "";

    // Leggi impostazione asporto dal DB
    const snapAsporto = await db.ref("impostazioni/asportoAbilitato").once("value");
    const asportoAbilitato = snapAsporto.exists() && snapAsporto.val() === true;
    
    let ids = Object.keys(data || {});
    if (window.settings.ordinaPreordini) {
        ids.sort((a, b) => data[b].timestamp - data[a].timestamp); // nuovi prima
```
**Nuovo:**
```js
    const lista = document.getElementById("listaPreordiniAdmin");
    if (!lista) return;
    // salva sempre lo stato attuale
    ultimiPreordini = data;
    // BUG-120 (LAN-08): due aggiornamenti ravvicinati disegnavano insieme ("Nessun preordine" + le schede): vale solo l'ultimo
    const mioDisegno = window.__disegnoPreordiniAdmin = (window.__disegnoPreordiniAdmin || 0) + 1;

    // Leggi impostazione asporto dal DB
    const snapAsporto = await db.ref("impostazioni/asportoAbilitato").once("value");
    const asportoAbilitato = snapAsporto.exists() && snapAsporto.val() === true;
    if (mioDisegno !== window.__disegnoPreordiniAdmin) return; // nel frattempo è arrivato un aggiornamento più nuovo
    lista.innerHTML = "";
    
    let ids = Object.keys(data || {});
    if (window.settings.ordinaPreordini) {
        ids.sort((a, b) => data[b].timestamp - data[a].timestamp); // nuovi prima
```

### BUG-121 — Diete e allergeni [SG][SL][V][VG] anche sui monitor dei reparti

Dove: `main/script.js`, riga 8055 (prima) → riga 8055 (dopo)

**Vecchio:**
```js
                        textDiv.style.display = "flex";
                        textDiv.style.flexDirection = "column";

                        // 🔥 Usiamo nomePulito al posto di i.nome
                        textDiv.innerHTML = `<span> ${i.quantita}x ${escapeHtml(nomePulito)}</span>${variantiHtml}`;

                        if (i.note && i.note.trim() !== "") {
                            textDiv.innerHTML += `<div style="margin-top:2px;"><small style="color:#d9534f; margin-left:10px;">📝 Note: ${escapeHtml(i.note)}</small></div>`;
                        }
```
**Nuovo:**
```js
                        textDiv.style.display = "flex";
                        textDiv.style.flexDirection = "column";

                        // 🔥 Usiamo nomePulito al posto di i.nome
                        // BUG-121 (MNU-03/04): diete e allergeni anche sui monitor dei reparti, in rosso come in Lista comande
                        let tagDieta = "";
                        if (i.tags) {
                            if (i.tags.sg) tagDieta += "[SG]";
                            if (i.tags.sl) tagDieta += "[SL]";
                            if (i.tags.v) tagDieta += "[V]";
                            if (i.tags.vg) tagDieta += "[VG]";
                        }
                        const tagDietaHtml = tagDieta ? ` <span style="color:#d32f2f; font-weight:900; font-size:0.95em;">${tagDieta}</span>` : "";
                        textDiv.innerHTML = `<span> ${i.quantita}x ${escapeHtml(nomePulito)}${tagDietaHtml}</span>${variantiHtml}`;

                        if (i.note && i.note.trim() !== "") {
                            textDiv.innerHTML += `<div style="margin-top:2px;"><small style="color:#d9534f; margin-left:10px;">📝 Note: ${escapeHtml(i.note)}</small></div>`;
                        }
```

### BUG-122 — Avviso in bacheca visibile subito simulando il reparto e nascosto tornando Admin

Dove: `main/script.js`, riga 3613 (prima) → riga 3613 (dopo)

**Vecchio:**
```js
    }

    // INIZIALIZZA LA CHAT NELLA SCHERMATA SIMULATA
    initChat();
};

function mostraAdminDaSimulazione() {
    if (!checkOnline(true)) return;
```
**Nuovo:**
```js
    }

    // INIZIALIZZA LA CHAT NELLA SCHERMATA SIMULATA
    initChat();
    // BUG-122 (BAC-06): l'avviso della bacheca per il reparto simulato compare subito
    if (typeof initBachecaListener === "function") initBachecaListener();
};

function mostraAdminDaSimulazione() {
    if (!checkOnline(true)) return;
```

Dove: `main/script.js`, riga 3660 (prima) → riga 3662 (dopo)

**Vecchio:**
```js
    }

    // RIATTIVA LA CHAT ADMIN
    initChat();
    
    document.querySelector("#adminDiv .tabBtn:first-child").click();
}
// REGISTRAZIONE utenti da admin
```
**Nuovo:**
```js
    }

    // RIATTIVA LA CHAT ADMIN
    initChat();
    // BUG-122: tornando Admin l'avviso del reparto simulato sparisce
    const avvisoSimulato = document.getElementById("modalAvvisoGlobale");
    if (avvisoSimulato) { avvisoSimulato.classList.add("hidden"); avvisoSimulato.style.display = "none"; }
    if (typeof initBachecaListener === "function") initBachecaListener();
    
    document.querySelector("#adminDiv .tabBtn:first-child").click();
}
// REGISTRAZIONE utenti da admin
```

### BUG-123 — Fondo cassa e importo spese accettano la virgola con qualsiasi lingua del browser

Dove: `index.html`, riga 940 (prima) → riga 940 (dopo)

**Vecchio:**
```html
		                    <input type="text" id="spesaDescrizione" placeholder="Es. Ghiaccio, Bicchieri..." style="width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #ccc;">
		                </div>
		                <div style="flex: 1; min-width: 100px;">
		                    <label style="font-size: 0.9em; font-weight: bold;">Importo (€):</label>
		                    <input type="number" id="spesaImporto" step="0.01" placeholder="0.00" style="width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #ccc;">
		                </div>
		                <div style="flex: 2; min-width: 150px;">
		                    <label style="font-size: 0.9em; font-weight: bold;">Pagato da chi:</label>
		                    <input type="text" id="spesaPagatoDa" placeholder="Es. Mario Rossi" style="width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #ccc;">
```
**Nuovo:**
```html
		                    <input type="text" id="spesaDescrizione" placeholder="Es. Ghiaccio, Bicchieri..." style="width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #ccc;">
		                </div>
		                <div style="flex: 1; min-width: 100px;">
		                    <label style="font-size: 0.9em; font-weight: bold;">Importo (€):</label>
		                    <input type="text" inputmode="decimal" id="spesaImporto" placeholder="0,00" style="width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #ccc;">
		                </div>
		                <div style="flex: 2; min-width: 150px;">
		                    <label style="font-size: 0.9em; font-weight: bold;">Pagato da chi:</label>
		                    <input type="text" id="spesaPagatoDa" placeholder="Es. Mario Rossi" style="width: 100%; padding: 8px; border-radius: 6px; border: 1px solid #ccc;">
```

Dove: `main/script.js`, riga 3340 (prima) → riga 3340 (dopo)

**Vecchio:**
```js
            <h3 style="margin-bottom: 15px; color: #333;">Fondo Cassa Iniziale</h3>
            <p style="font-size: 0.9em; color: #555; margin-bottom: 15px;">
                ${forzaModifica ? "Modifica l'importo attuale o azzera il fondo." : "Inserisci l'importo di partenza presente in cassa per la giornata."}
            </p>
            <input type="number" step="0.01" id="inputFondoCassa" value="${fondoAttuale !== "" ? fondoAttuale : "50.00"}" 
                   style="width: 100%; box-sizing: border-box; padding: 10px; margin-bottom: 20px; border: 1px solid #ccc; border-radius: 6px; font-size: 1.1rem; text-align: center;">
            <div class="modal-actions">
                ${forzaModifica ? `<button class="btn-chiudi" id="btnChiudiFondo">Annulla</button>` : ""}
                <button class="btn-salva" id="btnSalvaFondo" style="${forzaModifica ? '' : 'width: 100%;'}">Conferma Fondo</button>
```
**Nuovo:**
```js
            <h3 style="margin-bottom: 15px; color: #333;">Fondo Cassa Iniziale</h3>
            <p style="font-size: 0.9em; color: #555; margin-bottom: 15px;">
                ${forzaModifica ? "Modifica l'importo attuale o azzera il fondo." : "Inserisci l'importo di partenza presente in cassa per la giornata."}
            </p>
            <input type="text" inputmode="decimal" id="inputFondoCassa" value="${fondoAttuale !== "" ? fondoAttuale : "50.00"}" 
                   style="width: 100%; box-sizing: border-box; padding: 10px; margin-bottom: 20px; border: 1px solid #ccc; border-radius: 6px; font-size: 1.1rem; text-align: center;">
            <div class="modal-actions">
                ${forzaModifica ? `<button class="btn-chiudi" id="btnChiudiFondo">Annulla</button>` : ""}
                <button class="btn-salva" id="btnSalvaFondo" style="${forzaModifica ? '' : 'width: 100%;'}">Conferma Fondo</button>
```

Dove: `main/script.js`, riga 3365 (prima) → riga 3365 (dopo)

**Vecchio:**
```js
        }

        // Tasto di salvataggio (usato sia dalla Cassa che dall'Admin)
        document.getElementById("btnSalvaFondo").onclick = () => {
            let valStr = document.getElementById("inputFondoCassa").value.replace(",", ".");
            const fondo = parseFloat(valStr);
            if (!isNaN(fondo) && fondo >= 0) {
                db.ref("impostazioni/fondoCassa").set(fondo);
				if (typeof logAttivita === "function") logAttivita(`Ha impostato il fondo cassa a €${fondo.toFixed(2)}`);
                overlay.remove();
```
**Nuovo:**
```js
        }

        // Tasto di salvataggio (usato sia dalla Cassa che dall'Admin)
        document.getElementById("btnSalvaFondo").onclick = () => {
            // BUG-123 (PAG-01): campo di testo con tastiera numerica → "80,50" vale 80,50 qualunque sia la lingua del browser
            let valStr = document.getElementById("inputFondoCassa").value.trim().replace(",", ".");
            const fondo = valStr === "" ? NaN : Number(valStr);
            if (!isNaN(fondo) && fondo >= 0) {
                db.ref("impostazioni/fondoCassa").set(fondo);
				if (typeof logAttivita === "function") logAttivita(`Ha impostato il fondo cassa a €${fondo.toFixed(2)}`);
                overlay.remove();
```

Dove: `main/script.js`, riga 15358 (prima) → riga 15359 (dopo)

**Vecchio:**
```js
}

window.aggiungiSpesa = function() {
    const desc = document.getElementById("spesaDescrizione").value.trim();
    const importoStr = document.getElementById("spesaImporto").value.replace(",", ".");
    const importo = parseFloat(importoStr);
    const pagatoDa = document.getElementById("spesaPagatoDa").value.trim();
    const daRimborsare = document.getElementById("spesaDaRimborsare").checked;

    if (!desc || isNaN(importo) || importo <= 0 || !pagatoDa) {
```
**Nuovo:**
```js
}

window.aggiungiSpesa = function() {
    const desc = document.getElementById("spesaDescrizione").value.trim();
    // BUG-123 (SPE-07): campo di testo con tastiera numerica → "12,50" vale 12,50 qualunque sia la lingua del browser
    const importoStr = document.getElementById("spesaImporto").value.trim().replace(",", ".");
    const importo = importoStr === "" ? NaN : Number(importoStr);
    const pagatoDa = document.getElementById("spesaPagatoDa").value.trim();
    const daRimborsare = document.getElementById("spesaDaRimborsare").checked;

    if (!desc || isNaN(importo) || importo <= 0 || !pagatoDa) {
```

### BUG-124 — Pagina cliente: nel riepilogo prima dell'invio nome, note, telefono, indirizzo e tavolo del link sono testo (non HTML)

Dove: `preordini.js`, riga 1619 (prima) → riga 1619 (dopo)

**Vecchio:**
```js
        } catch (e) { console.warn("Controllo menu prima dell'invio non riuscito", e); }
        if (!haSoldiGiusti && (isNaN(restoRichiesto) || restoRichiesto <= 0)) { notifypreordini("⚠ Devi indicare soldi giusti o il resto!", "warn"); return; }

        // ================= POPUP DI RIEPILOGO =================
        let html = `<p><b>Nome:</b> ${nome}</p>`;
        if (window.currentPreorderMode === "deliveroo") {
            html += `<p><b>Telefono:</b> ${document.getElementById("telefonoCliente").value}</p>`;
            html += `<p><b>Indirizzo:</b> ${document.getElementById("posizioneCliente").value}</p>`;
            html += `<p><b>Consegna per le:</b> ${document.getElementById("orarioConsegnaCliente").value}</p>`;
        } else if (window.currentPreorderMode === "sanmatteo") {
            html += `<p><b>Telefono:</b> ${document.getElementById("telefonoCliente").value}</p>`;
            html += `<p><b>Postazione:</b> ${document.getElementById("posizioneCliente").value}</p>`;
            html += `<p><b>Orario:</b> ${document.getElementById("orarioConsegnaCliente").value}</p>`;
        } else if (window.currentPreorderMode === "tavolo") {
            const urlP = new URLSearchParams(window.location.search);
            html += `<p><b>Tavolo:</b> ${urlP.get('t')}</p>`;
        }
        if (!telefonoRichiestoDallaModalita() && window.settings.preordiniRichiediInfo === true) {
            html += `<p><b>Telefono:</b> ${escapeHtml(telValue)}</p>`; // BUG-61
        }

        html += `<hr><h3>Piatti</h3>`;
        piatti.forEach(p => { html += `<div>${p.quantita}× ${p.nome} — €${p.prezzo.toFixed(2)}</div>`; });
        html += `<hr><p><b>Totale: €${totale.toFixed(2)}</b></p>`;
        if (note) html += `<p><i>Note: ${note}</i></p>`;
        if (restoRichiesto > 0) html += `<p>Resto richiesto: €${restoRichiesto}</p>`;

        document.getElementById("popupRiepilogoContenuto").innerHTML = html;
        document.getElementById("popupRiepilogo").classList.remove("hidden");
```
**Nuovo:**
```js
        } catch (e) { console.warn("Controllo menu prima dell'invio non riuscito", e); }
        if (!haSoldiGiusti && (isNaN(restoRichiesto) || restoRichiesto <= 0)) { notifypreordini("⚠ Devi indicare soldi giusti o il resto!", "warn"); return; }

        // ================= POPUP DI RIEPILOGO =================
        let html = `<p><b>Nome:</b> ${escapeHtml(nome)}</p>`; // BUG-124: nel riepilogo i testi scritti dal cliente (e il tavolo del link) restano testo
        if (window.currentPreorderMode === "deliveroo") {
            html += `<p><b>Telefono:</b> ${escapeHtml(document.getElementById("telefonoCliente").value)}</p>`;
            html += `<p><b>Indirizzo:</b> ${escapeHtml(document.getElementById("posizioneCliente").value)}</p>`;
            html += `<p><b>Consegna per le:</b> ${escapeHtml(document.getElementById("orarioConsegnaCliente").value)}</p>`;
        } else if (window.currentPreorderMode === "sanmatteo") {
            html += `<p><b>Telefono:</b> ${escapeHtml(document.getElementById("telefonoCliente").value)}</p>`;
            html += `<p><b>Postazione:</b> ${escapeHtml(document.getElementById("posizioneCliente").value)}</p>`;
            html += `<p><b>Orario:</b> ${escapeHtml(document.getElementById("orarioConsegnaCliente").value)}</p>`;
        } else if (window.currentPreorderMode === "tavolo") {
            const urlP = new URLSearchParams(window.location.search);
            html += `<p><b>Tavolo:</b> ${escapeHtml(urlP.get('t'))}</p>`;
        }
        if (!telefonoRichiestoDallaModalita() && window.settings.preordiniRichiediInfo === true) {
            html += `<p><b>Telefono:</b> ${escapeHtml(telValue)}</p>`; // BUG-61
        }

        html += `<hr><h3>Piatti</h3>`;
        piatti.forEach(p => { html += `<div>${p.quantita}× ${escapeHtml(p.nome)} — €${p.prezzo.toFixed(2)}</div>`; });
        html += `<hr><p><b>Totale: €${totale.toFixed(2)}</b></p>`;
        if (note) html += `<p><i>Note: ${escapeHtml(note)}</i></p>`;
        if (restoRichiesto > 0) html += `<p>Resto richiesto: €${restoRichiesto}</p>`;

        document.getElementById("popupRiepilogoContenuto").innerHTML = html;
        document.getElementById("popupRiepilogo").classList.remove("hidden");
```

### BUG-125 — Pagina cliente: menu combo scontato, lo sconto non viene più applicato due volte nel carrello

Dove: `preordini.js`, riga 2539 (prima) → riga 2539 (dopo)

**Vecchio:**
```js
                    tags: c.tags || {}
                });
            });

            const prezzoBaseScontato = calcolaPrezzoConScontoPerPiattoSingolo(piattoCombo); 

            // Inseriamo il piatto combo configurato nel carrello dei preordini
            carrelloCliente.push({
                id: piattoCombo.id || statoComboCliente.piattoId,
```
**Nuovo:**
```js
                    tags: c.tags || {}
                });
            });

            // BUG-125: nel carrello va il prezzo PURO del menu (come nell'aggiunta rapida): lo sconto lo applica
    // calcolaPrezzoConScontoPerPiatto leggendo "sconto". Prima il prezzo era già scontato e lo sconto veniva applicato due volte.
    const prezzoBaseScontato = Number(piattoCombo.prezzo) || 0; 

            // Inseriamo il piatto combo configurato nel carrello dei preordini
            carrelloCliente.push({
                id: piattoCombo.id || statoComboCliente.piattoId,
```

### BUG-126 — Lista comande Admin: stati mancanti delle comande vecchie corretti con una sola scrittura (prima, con centinaia di comande, pagina bloccata fino al crash)

Dove: `main/script.js`, riga 6319 (prima) → riga 6319 (dopo)

**Vecchio:**
```js
		const data = snap.val() || {};
        if (typeof aggiornaDashboardAdmin === "function") aggiornaDashboardAdmin(data);
        listaDiv.innerHTML = "";
        let ordiniCount = 0;
        // 🔹 Leggi una sola volta se lo snack è abilitato
        let snackAbilitato = false;
        try {
            const snapSnack = await db.ref("impostazioni/snackAbilitato").once("value");
```
**Nuovo:**
```js
		const data = snap.val() || {};
        if (typeof aggiornaDashboardAdmin === "function") aggiornaDashboardAdmin(data);
        listaDiv.innerHTML = "";
        let ordiniCount = 0;
        const correzioniStatiAdmin = {}; // BUG-126
        // 🔹 Leggi una sola volta se lo snack è abilitato
        let snackAbilitato = false;
        try {
            const snapSnack = await db.ref("impostazioni/snackAbilitato").once("value");
```

Dove: `main/script.js`, riga 6344 (prima) → riga 6345 (dopo)

**Vecchio:**
```js
            
            // N11 (CON-08): vedi riapriRepartoDestinazione
            riapriRepartoDestinazione(c, id);

            // 🔹 Evita loop: aggiorna solo localmente, non scrivere subito su Firebase
            if ((!snack || snack.length === 0) && c.statoSnack !== "completato") { c.statoSnack = "completato"; setTimeout(() => { db.ref("comande/" + id).update({ statoSnack: "completato" }).catch(err => null); }, 0); }
            if ((!extra1 || extra1.length === 0) && c.statoExtra1 !== "completato") { c.statoExtra1 = "completato"; setTimeout(() => { db.ref("comande/" + id).update({ statoExtra1: "completato" }).catch(err => null); }, 0); }
            if ((!extra2 || extra2.length === 0) && c.statoExtra2 !== "completato") { c.statoExtra2 = "completato"; setTimeout(() => { db.ref("comande/" + id).update({ statoExtra2: "completato" }).catch(err => null); }, 0); }
            if ((!extra3 || extra3.length === 0) && c.statoExtra3 !== "completato") { c.statoExtra3 = "completato"; setTimeout(() => { db.ref("comande/" + id).update({ statoExtra3: "completato" }).catch(err => null); }, 0); }
           
            function formattaPiattoAdmin(i) {
                // --- MAGIA PER PIATTO PRINCIPALE ---
                let nomePulito = i.nome || "";
```
**Nuovo:**
```js
            
            // N11 (CON-08): vedi riapriRepartoDestinazione
            riapriRepartoDestinazione(c, id);

            // BUG-126: gli stati mancanti si correggono in locale e si salvano tutti insieme dopo il disegno (vedi sotto)
            if ((!snack || snack.length === 0) && c.statoSnack !== "completato") { c.statoSnack = "completato"; correzioniStatiAdmin[id + "/statoSnack"] = "completato"; }
            if ((!extra1 || extra1.length === 0) && c.statoExtra1 !== "completato") { c.statoExtra1 = "completato"; correzioniStatiAdmin[id + "/statoExtra1"] = "completato"; }
            if ((!extra2 || extra2.length === 0) && c.statoExtra2 !== "completato") { c.statoExtra2 = "completato"; correzioniStatiAdmin[id + "/statoExtra2"] = "completato"; }
            if ((!extra3 || extra3.length === 0) && c.statoExtra3 !== "completato") { c.statoExtra3 = "completato"; correzioniStatiAdmin[id + "/statoExtra3"] = "completato"; }
           
            function formattaPiattoAdmin(i) {
                // --- MAGIA PER PIATTO PRINCIPALE ---
                let nomePulito = i.nome || "";
```

Dove: `main/script.js`, riga 6710 (prima) → riga 6711 (dopo)

**Vecchio:**
```js
            listaDiv.prepend(riga);
            ordiniCount++;
        });
        document.getElementById("conteggioComandeAdmin").innerText = ordiniCount;
    });

    // Helper per aggiornare testo e colore del pulsante in base allo stato
    function aggiornaBtn(btn, tipo, stato) {
```
**Nuovo:**
```js
            listaDiv.prepend(riga);
            ordiniCount++;
        });
        document.getElementById("conteggioComandeAdmin").innerText = ordiniCount;
        // BUG-126: una sola scrittura per tutte le comande da correggere (e mai due insieme)
        if (Object.keys(correzioniStatiAdmin).length > 0 && !window.__correzioneStatiInCorso) {
            window.__correzioneStatiInCorso = true;
            setTimeout(() => {
                db.ref("comande").update(correzioniStatiAdmin).catch(err => null).then(() => { window.__correzioneStatiInCorso = false; });
            }, 0);
        }
    });

    // Helper per aggiornare testo e colore del pulsante in base allo stato
    function aggiornaBtn(btn, tipo, stato) {
```

### SIC-16 — Regole del database: ogni reparto può cambiare solo lo stato del proprio reparto sulle comande

Dove: `firebase-rules-corrette.json`, riga 1 (prima) → riga 1 (dopo)

**Vecchio:**
```json
{
  "rules": {
    ".read": "auth != null && root.child('utenti').child(auth.uid).child('ruolo').val() === 'admin'",
    ".write": "auth != null && root.child('utenti').child(auth.uid).child('ruolo').val() === 'admin'",

    "comande": {
      ".read": true,
      ".write": "auth != null && (root.child('utenti').child(auth.uid).child('approvato').val() === true || root.child('utenti').child(auth.uid).child('ruolo').val() === 'admin')",
      ".indexOn": "numero"
    },
    "statistiche_tempi_prodotti": {
      ".read": "auth != null",
      ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true",
```
**Nuovo:**
```json
{
  "rules": {
    ".read": "auth != null && root.child('utenti').child(auth.uid).child('ruolo').val() === 'admin'",
    ".write": "auth != null && root.child('utenti').child(auth.uid).child('ruolo').val() === 'admin'",
    "comande": {
      ".read": true,
      ".indexOn": "numero",
      ".write": "auth != null && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'admin' || (root.child('utenti').child(auth.uid).child('approvato').val() === true && root.child('utenti').child(auth.uid).child('ruolo').val() === 'cassa'))",
      "$id": {
        "statoCucina": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'cucina' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "timestampFine_cucina": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'cucina' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "statoBere": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'bere' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "timestampFine_bere": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'bere' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "statoSnack": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "timestampFine_snack": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "statoExtra1": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "timestampFine_extra1": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "statoExtra2": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "timestampFine_extra2": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "statoExtra3": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "timestampFine_extra3": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists() && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))"
        },
        "spunte": {
          "$statoKey": {
            ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && root.child('comande').child($id).exists() && (($statoKey === 'statoCucina' && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'cucina' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))) || ($statoKey === 'statoBere' && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'bere' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))) || ($statoKey === 'statoSnack' && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))) || ($statoKey === 'statoExtra1' && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))) || ($statoKey === 'statoExtra2' && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))) || ($statoKey === 'statoExtra3' && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'snack' && root.child('impostazioni/snackAbilitato').val() !== true && root.child('impostazioni/snackAbilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra1' && root.child('impostazioni/extra1Abilitato').val() !== true && root.child('impostazioni/extra1Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra2' && root.child('impostazioni/extra2Abilitato').val() !== true && root.child('impostazioni/extra2Abilitato').val() !== 'true') || (root.child('utenti').child(auth.uid).child('ruolo').val() === 'extra3' && root.child('impostazioni/extra3Abilitato').val() !== true && root.child('impostazioni/extra3Abilitato').val() !== 'true'))))"
          }
        },
        "completataGlobale": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists()"
        },
        "terminataIl": {
          ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true && data.parent().exists()"
        }
      }
    },
    "statistiche_tempi_prodotti": {
      ".read": "auth != null",
      ".write": "auth != null && root.child('utenti').child(auth.uid).child('approvato').val() === true",
```

Dove: `firebase-rules-corrette.json`, riga 94 (prima) → riga 142 (dopo)

**Vecchio:**
```json
    "system_logs": {
      ".read": "root.child('utenti').child(auth.uid).child('ruolo').val() === 'admin'",
      ".write": "auth != null",
      ".indexOn": "timestamp"
    }
  }
}
```
**Nuovo:**
```json
    "system_logs": {
      ".read": "root.child('utenti').child(auth.uid).child('ruolo').val() === 'admin'",
      ".write": "auth != null",
      ".indexOn": "timestamp"
    },
    "numeriComande": {
      ".read": "auth != null",
      ".write": "auth != null && (root.child('utenti').child(auth.uid).child('ruolo').val() === 'admin' || (root.child('utenti').child(auth.uid).child('approvato').val() === true && root.child('utenti').child(auth.uid).child('ruolo').val() === 'cassa'))"
    }
  }
}
```

### UI-01 — Leggibilità dei temi: testi e bottoni con contrasto sufficiente in tutti i temi

Dove: `index.html`, riga 173 (prima) → riga 173 (dopo)

**Vecchio:**
```html
		<div id="aggiungiComandaTab" class="tabContent active">
		    <div style="display:flex; gap:20px; flex-wrap: wrap;">
		        
                <div style="flex:1; background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); border-top: 5px solid #8BC34A;">
		            <h3 style="margin-top:0; color: #8BC34A; border-bottom: 2px solid #eee; padding-bottom: 10px;">🛒 Comanda Corrente</h3>
		            <span id="labelNumeroLettera">Numero e Lettera Comanda:</span> 
		            <input type="number" id="numComanda" min="1" style="width:60px; padding: 6px; border-radius: 6px; border: 1px solid #ccc;">
		            <input type="text" id="letteraComanda" maxlength="1" style="width:40px; padding: 6px; border-radius: 6px; border: 1px solid #ccc;" pattern="[A-Za-z]"><br><br>
```
**Nuovo:**
```html
		<div id="aggiungiComandaTab" class="tabContent active">
		    <div style="display:flex; gap:20px; flex-wrap: wrap;">
		        
                <div style="flex:1; background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); border-top: 5px solid #8BC34A;">
		            <h3 style="margin-top:0; color: #558B2F; border-bottom: 2px solid #eee; padding-bottom: 10px;">🛒 Comanda Corrente</h3><!-- UI-01: prima #8BC34A, poco leggibile sul bianco -->
		            <span id="labelNumeroLettera">Numero e Lettera Comanda:</span> 
		            <input type="number" id="numComanda" min="1" style="width:60px; padding: 6px; border-radius: 6px; border: 1px solid #ccc;">
		            <input type="text" id="letteraComanda" maxlength="1" style="width:40px; padding: 6px; border-radius: 6px; border: 1px solid #ccc;" pattern="[A-Za-z]"><br><br>
```

Dove: `index.html`, riga 356 (prima) → riga 356 (dopo)

**Vecchio:**
```html

		<div id="daFareTab" class="tabContent active">
			<div style="background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); border-top: 5px solid #FF9800;">
				<div style="display:flex; justify-content:space-between; align-items:center; border-bottom: 2px solid #eee; padding-bottom:10px; margin-bottom:15px; flex-wrap: wrap; gap: 10px;">
					<h3 style="margin:0; color: #FF9800; font-size: 1.3em;">🍳 Comande da Preparare (<span id="conteggioCucina">0</span>)</h3>
					<div style="display:flex; gap:10px; align-items:center;">
				        <button class="btn-sommario" onclick="apriVistaSommario('cucina')">🍳 VISTA SOMMARIO</button>
						<button class="btn-sommario" onclick="apriPopupScarti('cucina')" style="background-color:#d32f2f;">🗑️ SCARTI</button>
				        <button id="btnChiudiServizio_cucina" class="btn-sommario" style="display:none;">🛑 CHIUDI CUCINA</button>
```
**Nuovo:**
```html

		<div id="daFareTab" class="tabContent active">
			<div style="background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); border-top: 5px solid #FF9800;">
				<div style="display:flex; justify-content:space-between; align-items:center; border-bottom: 2px solid #eee; padding-bottom:10px; margin-bottom:15px; flex-wrap: wrap; gap: 10px;">
					<h3 style="margin:0; color: #E65100; font-size: 1.3em;">🍳 Comande da Preparare (<span id="conteggioCucina">0</span>)</h3>
					<div style="display:flex; gap:10px; align-items:center;">
				        <button class="btn-sommario" onclick="apriVistaSommario('cucina')">🍳 VISTA SOMMARIO</button>
						<button class="btn-sommario" onclick="apriPopupScarti('cucina')" style="background-color:#d32f2f;">🗑️ SCARTI</button>
				        <button id="btnChiudiServizio_cucina" class="btn-sommario" style="display:none;">🛑 CHIUDI CUCINA</button>
```

Dove: `index.html`, riga 492 (prima) → riga 492 (dopo)

**Vecchio:**
```html

		<div id="daSnackTab" class="tabContent active">
			<div style="background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); border-top: 5px solid #FF5722;">
				<div style="display:flex; justify-content:space-between; align-items:center; border-bottom: 2px solid #eee; padding-bottom:10px; margin-bottom:15px; flex-wrap: wrap; gap: 10px;">
					<h3 style="margin:0; color: #FF5722; font-size: 1.3em;">🍟 Comande da Preparare (<span id="conteggioSnack">0</span>)</h3>
					
					<div style="display:flex; gap:10px; align-items:center;">
				       <button class="btn-sommario" onclick="apriVistaSommario('snack')" style="background-color:#FF5722;">🍟 VISTA SOMMARIO</button>
						<button class="btn-sommario" onclick="apriPopupScarti('snack')" style="background-color:#d32f2f;">🗑️ SCARTI</button>
				        <button id="btnChiudiServizio_snack" class="btn-sommario" style="display:none;">🛑 CHIUDI SNACK </button>
				    </div>
				</div>
```
**Nuovo:**
```html

		<div id="daSnackTab" class="tabContent active">
			<div style="background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); border-top: 5px solid #FF5722;">
				<div style="display:flex; justify-content:space-between; align-items:center; border-bottom: 2px solid #eee; padding-bottom:10px; margin-bottom:15px; flex-wrap: wrap; gap: 10px;">
					<h3 style="margin:0; color: #D84315; font-size: 1.3em;">🍟 Comande da Preparare (<span id="conteggioSnack">0</span>)</h3>
					
					<div style="display:flex; gap:10px; align-items:center;">
				       <button class="btn-sommario" onclick="apriVistaSommario('snack')" style="background-color:#D84315;">🍟 VISTA SOMMARIO</button>
						<button class="btn-sommario" onclick="apriPopupScarti('snack')" style="background-color:#d32f2f;">🗑️ SCARTI</button>
				        <button id="btnChiudiServizio_snack" class="btn-sommario" style="display:none;">🛑 CHIUDI SNACK </button>
				    </div>
				</div>
```

Dove: `index.html`, riga 625 (prima) → riga 625 (dopo)

**Vecchio:**
```html

		<div id="daExtra2Tab" class="tabContent active">
			<div style="background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); border-top: 5px solid #009688;">
				<div style="display:flex; justify-content:space-between; align-items:center; border-bottom: 2px solid #eee; padding-bottom:10px; margin-bottom:15px; flex-wrap: wrap; gap: 10px;">
					<h3 style="margin:0; color: #009688; font-size: 1.3em;" id="comandeTitleExtra2">📦 Comande da Preparare (<span id="conteggioExtra2">0</span>)</h3>
					
					<div style="display:flex; gap:10px; align-items:center;">
				        <button class="btn-sommario" onclick="apriVistaSommario('extra2')" style="background-color:#009688;">📦 VISTA SOMMARIO</button>
						<button class="btn-sommario" onclick="apriPopupScarti('extra2')" style="background-color:#d32f2f;">🗑️ SCARTI</button>
				        <button id="btnChiudiServizio_extra2" class="btn-sommario" style="display:none;">🛑 CHIUDI REPARTO </button>
				    </div>
				</div>
```
**Nuovo:**
```html

		<div id="daExtra2Tab" class="tabContent active">
			<div style="background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); border-top: 5px solid #009688;">
				<div style="display:flex; justify-content:space-between; align-items:center; border-bottom: 2px solid #eee; padding-bottom:10px; margin-bottom:15px; flex-wrap: wrap; gap: 10px;">
					<h3 style="margin:0; color: #00796B; font-size: 1.3em;" id="comandeTitleExtra2">📦 Comande da Preparare (<span id="conteggioExtra2">0</span>)</h3>
					
					<div style="display:flex; gap:10px; align-items:center;">
				        <button class="btn-sommario" onclick="apriVistaSommario('extra2')" style="background-color:#00796B;">📦 VISTA SOMMARIO</button>
						<button class="btn-sommario" onclick="apriPopupScarti('extra2')" style="background-color:#d32f2f;">🗑️ SCARTI</button>
				        <button id="btnChiudiServizio_extra2" class="btn-sommario" style="display:none;">🛑 CHIUDI REPARTO </button>
				    </div>
				</div>
```

Dove: `index.html`, riga 1869 (prima) → riga 1869 (dopo)

**Vecchio:**
```html
						<small>Abilita/disabilita il suono dei preordini</small>
					</div>
					<button id="toggleSuonoPreordiniBtn" class="toggleBtn">🔔 ON</button>
				</div>
				<div class="settingItem" id="settingOrdinaPreordini" style="display:none;">
					<div class="settingLabel">
						<span>Nuovi Preordini in alto</span>
						<small>I nuovi Preordini appariranno sempre in cima alla lista</small>
```
**Nuovo:**
```html
						<small>Abilita/disabilita il suono dei preordini</small>
					</div>
					<button id="toggleSuonoPreordiniBtn" class="toggleBtn">🔔 ON</button>
				</div>
				<div class="settingItem" id="settingRichiediInfoPreordini" style="display:none;">
					<div class="settingLabel">
						<span>Telefono obbligatorio nei preordini 📞</span>
						<small>Il cliente deve scrivere nome e telefono anche in Fila e al Tavolo (Deliveroo ed Evento lo chiedono già)</small>
					</div>
					<button id="togglePreordiniRichiediInfoBtn" class="toggleBtn">OFF</button>
				</div>
				<div class="settingItem" id="settingOrdinaPreordini" style="display:none;">
					<div class="settingLabel">
						<span>Nuovi Preordini in alto</span>
						<small>I nuovi Preordini appariranno sempre in cima alla lista</small>
```

Dove: `main/script.js`, riga 6866 (prima) → riga 6911 (dopo)

**Vecchio:**
```js
        const sr = statsReparti[r.id];
        
        // Sovraccarico dalle 15 comande in poi
        let stressPercent = Math.min((sr.inCoda / 15) * 100, 100); 
        let stressColor = "#4CAF50"; // Verde
        if (sr.inCoda >= 10) stressColor = "#FF9800"; // Giallo
        if (sr.inCoda >= 15) stressColor = "#F44336"; // Rosso
        
        if (sr.inCoda >= 15 && maxGlobalStress < 2) maxGlobalStress = 2;
        else if (sr.inCoda >= 10 && maxGlobalStress < 1) maxGlobalStress = 1;
```
**Nuovo:**
```js
        const sr = statsReparti[r.id];
        
        // Sovraccarico dalle 15 comande in poi
        let stressPercent = Math.min((sr.inCoda / 15) * 100, 100); 
        let stressColor = "#2E7D32"; // Verde (UI-01: prima #4CAF50, poco leggibile sul bianco)
        if (sr.inCoda >= 10) stressColor = "#E65100"; // Arancio (prima #FF9800)
        if (sr.inCoda >= 15) stressColor = "#F44336"; // Rosso
        
        if (sr.inCoda >= 15 && maxGlobalStress < 2) maxGlobalStress = 2;
        else if (sr.inCoda >= 10 && maxGlobalStress < 1) maxGlobalStress = 1;
```

Dove: `main/script.js`, riga 14046 (prima) → riga 14162 (dopo)

**Vecchio:**
```js
            Mantieni premuto <b>ALT + Tasto</b> per navigare rapidamente:
        </p>
        
        <div style="text-align: left; background: rgba(128,128,128,0.1); padding: 15px; border-radius: 8px; font-size: 0.9em; line-height: 1.8; margin-bottom: 15px;">
            <b style="color: var(--primary-color, #4CAF50);">-- 🌐 GLOBALI & RICERCA --</b><br>
            <b>Alt + S</b> : Seleziona barra di Ricerca<br>
            <b>Alt + P</b> : Pulisci barra di Ricerca<br>
            <b>Alt + L</b> : Logout / Esci<br>
            <b>Alt + H</b> : Mostra questo Aiuto<br>

            <hr style="border: 0; border-top: 1px solid rgba(128,128,128,0.2); margin: 10px 0;">

            <b style="color: var(--primary-color, #4CAF50);">-- 👑 SIMULAZIONE (Solo Admin) --</b><br>
            <b>Alt + 1</b> : Cassa &nbsp;|&nbsp; <b>Alt + 2</b> : Bere<br>
            <b>Alt + 3</b> : Cucina &nbsp;|&nbsp; <b>Alt + 4</b> : Snack<br>
            <b>Alt + 5, 6, 7</b> : Extra 1, 2, 3<br>
            <b>Alt + 0</b> : Torna ad Admin<br>
            
            <hr style="border: 0; border-top: 1px solid rgba(128,128,128,0.2); margin: 10px 0;">
            
            <b style="color: var(--primary-color, #4CAF50);">-- 💶 IN CASSA --</b><br>
            <b>Alt + I</b> : Invia la Comanda (Invio)<br>
            <b>Alt + A</b> : Annulla ultima comanda inviata<br>
            <b>Alt + C</b> : Svuota il carrello<br>
            <b>Alt + R</b> : Azzera il Resto<br>
```
**Nuovo:**
```js
            Mantieni premuto <b>ALT + Tasto</b> per navigare rapidamente:
        </p>
        
        <div style="text-align: left; background: rgba(128,128,128,0.1); padding: 15px; border-radius: 8px; font-size: 0.9em; line-height: 1.8; margin-bottom: 15px;">
            <b style="color: var(--primary-color, #2E7D32);">-- 🌐 GLOBALI & RICERCA --</b><br>
            <b>Alt + S</b> : Seleziona barra di Ricerca<br>
            <b>Alt + P</b> : Pulisci barra di Ricerca<br>
            <b>Alt + L</b> : Logout / Esci<br>
            <b>Alt + H</b> : Mostra questo Aiuto<br>

            <hr style="border: 0; border-top: 1px solid rgba(128,128,128,0.2); margin: 10px 0;">

            <b style="color: var(--primary-color, #2E7D32);">-- 👑 SIMULAZIONE (Solo Admin) --</b><br>
            <b>Alt + 1</b> : Cassa &nbsp;|&nbsp; <b>Alt + 2</b> : Bere<br>
            <b>Alt + 3</b> : Cucina &nbsp;|&nbsp; <b>Alt + 4</b> : Snack<br>
            <b>Alt + 5, 6, 7</b> : Extra 1, 2, 3<br>
            <b>Alt + 0</b> : Torna ad Admin<br>
            
            <hr style="border: 0; border-top: 1px solid rgba(128,128,128,0.2); margin: 10px 0;">
            
            <b style="color: var(--primary-color, #2E7D32);">-- 💶 IN CASSA --</b><br>
            <b>Alt + I</b> : Invia la Comanda (Invio)<br>
            <b>Alt + A</b> : Annulla ultima comanda inviata<br>
            <b>Alt + C</b> : Svuota il carrello<br>
            <b>Alt + R</b> : Azzera il Resto<br>
```

Dove: `main/style.css`, riga 345 (prima) → riga 345 (dopo)

**Vecchio:**
```css
}

/* Colori specifici per le tab attive (più brillanti) */
#cassaDiv .tabBtn.active { 
    background: linear-gradient(135deg, #43a047, #66bb6a); /* Verde Cassa */
} 
#cucinaDiv .tabBtn.active { 
    background: linear-gradient(135deg, #fb8c00, #ffa726); /* Arancio Cucina */
} 
#bereDiv .tabBtn.active { 
    background: linear-gradient(135deg, #0288d1, #29b6f6); /* Blu Bere */
}
```
**Nuovo:**
```css
}

/* Colori specifici per le tab attive (più brillanti) */
#cassaDiv .tabBtn.active { 
    background: linear-gradient(135deg, #2e7d32, #388e3c); /* Verde Cassa (UI-01: più scuro, testo bianco leggibile) */
} 
#cucinaDiv .tabBtn.active { 
    background: linear-gradient(135deg, #e65100, #ef6c00); /* Arancio Cucina (UI-01: più scuro, testo bianco leggibile) */
} 
#bereDiv .tabBtn.active { 
    background: linear-gradient(135deg, #0288d1, #29b6f6); /* Blu Bere */
}
```

Dove: `main/style.css`, riga 1140 (prima) → riga 1140 (dopo)

**Vecchio:**
```css
}

body.tema-primavera button {
  background: linear-gradient(135deg, #ff8da3, #81c784); /* rosa → verde */
  color: #fff;
  border: 1px solid #d96d82;
}

/* ================= ESTATE ================= */
```
**Nuovo:**
```css
}

body.tema-primavera button {
  background: linear-gradient(135deg, #ff8da3, #81c784); /* rosa → verde */
  color: #2b1d1f; /* UI-01: testo scuro (il bianco sul rosa/verde chiaro non si leggeva) */
  border: 1px solid #d96d82;
}

/* ================= ESTATE ================= */
```

Dove: `main/style.css`, riga 2120 (prima) → riga 2120 (dopo)

**Vecchio:**
```css
}
.modal-cassa-box { background: #fff; padding: 25px; border-radius: 12px; min-width: 300px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); }
/* ================= VISTA SOMMARIO ================= */
.btn-sommario {
    background-color: #ff9800; /* Arancione base, sovrascritto inline negli altri reparti */
    color: white;
    font-weight: bold;
    padding: 10px 20px;
    border-radius: 8px;
```
**Nuovo:**
```css
}
.modal-cassa-box { background: #fff; padding: 25px; border-radius: 12px; min-width: 300px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); }
/* ================= VISTA SOMMARIO ================= */
.btn-sommario {
    background-color: #E65100; /* UI-01: arancione più scuro (prima #ff9800, testo bianco poco leggibile); sovrascritto inline negli altri reparti */
    color: white;
    font-weight: bold;
    padding: 10px 20px;
    border-radius: 8px;
```

Dove: `main/style.css`, riga 3156 (prima) → riga 3156 (dopo)

**Vecchio:**
```css
    vertical-align: middle; color: white; text-shadow: none !important;
    box-shadow: 0 1px 2px rgba(0,0,0,0.2); line-height: 1;
}
.badge-sg { background-color: #8D6E63; } /* Senza Glutine - Marrone */
.badge-sl { background-color: #29B6F6; } /* Senza Lattosio - Azzurro */
.badge-v  { background-color: #66BB6A; } /* Vegetariano - Verde */
.badge-vg { background-color: #43A047; } /* Vegano - Verde Scuro */

/* Bottoni Filtro Pagina Clienti */
.diet-filter-btn {
    padding: 6px 14px; border-radius: 20px; border: 1px solid #ccc;
```
**Nuovo:**
```css
    vertical-align: middle; color: white; text-shadow: none !important;
    box-shadow: 0 1px 2px rgba(0,0,0,0.2); line-height: 1;
}
.badge-sg { background-color: #8D6E63; } /* Senza Glutine - Marrone */
.badge-sl { background-color: #0277BD; } /* Senza Lattosio - Azzurro (UI-01: prima #29B6F6, testo bianco illeggibile) */
.badge-v  { background-color: #2E7D32; } /* Vegetariano - Verde (UI-01: prima #66BB6A) */
.badge-vg { background-color: #1B5E20; } /* Vegano - Verde Scuro (UI-01: prima #43A047) */

/* Bottoni Filtro Pagina Clienti */
.diet-filter-btn {
    padding: 6px 14px; border-radius: 20px; border: 1px solid #ccc;
```

Dove: `main/style.css`, riga 3588 (prima) → riga 3588 (dopo)

**Vecchio:**
```css
    flex-direction: column;
    align-items: flex-start;
    line-height: 1.2;
}
.profile-text-info span { font-weight: bold; color: #333; font-size: 0.95em; }
.profile-text-info small { color: #777; font-size: 0.8em; font-style: italic; }

/* --- SELETTORE AVATAR NEL MODAL --- */
.avatar-option {
    width: 50px; height: 50px;
```
**Nuovo:**
```css
    flex-direction: column;
    align-items: flex-start;
    line-height: 1.2;
}
/* UI-01: nome e stato prendono il colore del testo del bottone del tema (prima #333/#777 anche sui bottoni colorati dei temi) */
.profile-text-info span { font-weight: bold; color: inherit; font-size: 0.95em; }
.profile-text-info small { color: inherit; opacity: 0.85; font-size: 0.8em; font-style: italic; }

/* --- SELETTORE AVATAR NEL MODAL --- */
.avatar-option {
    width: 50px; height: 50px;
```

### UI-01b — Temi Notte e Astronave: testo scuro e leggibile nei bottoni dei piatti della Cassa

Dove: `main/style.css`, riga 3758 (prima) → riga 3758 (dopo)

**Vecchio:**
```css
    .stickyRight { max-width: 100%; align-items: flex-start; min-height: 0; }
    #banconoteDiv img { width: 58px !important; height: 37px !important; }
    #moneteDiv img { width: 40px !important; height: 40px !important; }
}
```
**Nuovo:**
```css
    .stickyRight { max-width: 100%; align-items: flex-start; min-height: 0; }
    #banconoteDiv img { width: 58px !important; height: 37px !important; }
    #moneteDiv img { width: 40px !important; height: 40px !important; }
}

/* UI-01b (temi Notte e Astronave): nei bottoni dei piatti della Cassa il testo era bianco su sfondo chiaro,
   perché la regola generale dei temi scuri "div:not(...)" vinceva su quella dei bottoni. Con l'id della griglia
   questa regola è più forte e riporta il testo scuro. */
body.tema-notte :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn div,
body.tema-notte :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn span:not(.badge-diet),
body.tema-astronave :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn div,
body.tema-astronave :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn span:not(.badge-diet) {
    color: #000000 !important;
    text-shadow: none !important;
}
body.tema-notte :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn .piatto-prezzo,
body.tema-astronave :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn .piatto-prezzo {
    color: #b71c1c !important;
}
body.tema-notte :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn .piatto-ing,
body.tema-astronave :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn .piatto-ing {
    color: #333333 !important;
}
```

### UI-01c — Tema chiaro: bottoni colorati del monitor (Scarti, Vista Sommario) con testo bianco

Dove: `main/style.css`, riga 3777 (prima) → riga 3777 (dopo)

**Vecchio:**
```css
body.tema-notte :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn .piatto-ing,
body.tema-astronave :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn .piatto-ing {
    color: #333333 !important;
}
```
**Nuovo:**
```css
body.tema-notte :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn .piatto-ing,
body.tema-astronave :is(#grid-cibi, #grid-bevande, #grid-snack, #grid-extra1, #grid-extra2, #grid-extra3) .piatto-btn .piatto-ing {
    color: #333333 !important;
}

/* UI-01c: i bottoni colorati del monitor (Vista Sommario, Scarti...) tengono il testo bianco anche nel tema chiaro */
body.tema-chiaro .btn-sommario { color: #fff !important; }
```

### UI-09 — Cassa su telefono: impaginazione verticale usabile

Dove: `main/style.css`, riga 3742 (prima) → riga 3743 (dopo)

**Vecchio:**
```css
}
body.tema-astronave .input-misto-base {
    border-color: #00A6CC !important;
}
```
**Nuovo:**
```css
}
body.tema-astronave .input-misto-base {
    border-color: #00A6CC !important;
}

/* UI-09: telefono in verticale — colonne della cassa una sotto l'altra e barra del totale su più righe
   (prima il pannello dei soldi e il tasto "Reset Soldi" finivano fuori dallo schermo).
   In fondo al file perché deve vincere sulle regole "REVISIONE LAYOUT CASSA" e "RIORGANIZZAZIONE TOTALI". */
@media (max-width: 600px) {
    #aggiungiComandaTab > div:first-child { grid-template-columns: 1fr !important; }
    #aggiungiComandaTab > div:first-child > div:nth-child(2) { grid-template-columns: 1fr !important; } /* cassa ottimizzata: un reparto per riga */
    .stickyBar { flex-wrap: wrap; padding: 12px; gap: 12px; max-height: 65vh; overflow-y: auto; }
    .stickyLeft { grid-template-columns: 1fr !important; column-gap: 0 !important; }
    .stickyLeft > b:first-child, #rigaRestoPagato { grid-column: 1 !important; }
    #rigaRestoPagato { flex-wrap: wrap !important; gap: 6px 20px !important; }
    .stickyRight { max-width: 100%; align-items: flex-start; min-height: 0; }
    #banconoteDiv img { width: 58px !important; height: 37px !important; }
    #moneteDiv img { width: 40px !important; height: 40px !important; }
}
```


# Terzo giro — schermo bianco all'apertura (ramo `fix/loader-subito`)

Stessa correzione fatta sulla LAN (LAN-34). Il foglio di stile teneva invisibile tutto il `body` finché non arrivava il tema (`body { opacity: 0 }` fino a `tema-caricato`), quindi era invisibile anche il panino di caricamento, che sta dentro il `body`. Il tema arriva da Firebase: con la rete lenta lo schermo restava bianco per qualche secondo, e se Firebase non rispondeva restava bianco del tutto (il ripiego dei 10 secondi toglieva il panino ma lasciava la pagina invisibile). In più le librerie da CDN (Firebase, Excel, PDF, grafici) si caricavano nella `<head>`, prima del panino. Le altre pagine che usano lo stesso stile (cliente, preordini, stato ordine, 404) si vedono come prima.

## Indice (terzo giro)

| Codice | Correzione | File |
|---|---|---|
| BUG-127 | Panino di caricamento visibile subito; pagina visibile anche se Firebase non risponde | `main/style.css`, `index.html`, `main/script.js`, `sw.js` |

### BUG-127 — Pagina principale: il panino di caricamento compare subito (prima schermo bianco finché Firebase mandava il tema); se Firebase non risponde entro 10 s la pagina si apre con l'ultimo tema usato

Dove: `main/style.css`, riga 1 (prima) → riga 1 (dopo)

**Vecchio:**
```css
/* BODY inizialmente invisibile fino al caricamento del tema */
body {
    opacity: 0;
    transition: opacity 0.3s ease-in-out; /* transizione più morbida */
    font-family: 'Poppins', sans-serif;
    min-height: 100vh;
```
**Nuovo:**
```css
/* BUG-127: il body è visibile da subito, così il loader (panino) compare appena si apre la pagina.
   Fino al caricamento del tema restano nascosti solo gli altri elementi. Prima era invisibile tutto il body,
   loader compreso: lo schermo restava bianco finché Firebase non mandava il tema. */
body {
    font-family: 'Poppins', sans-serif;
    min-height: 100vh;
```

### BUG-127 — Pagina principale: il panino di caricamento compare subito (prima schermo bianco finché Firebase mandava il tema); se Firebase non risponde entro 10 s la pagina si apre con l'ultimo tema usato

Dove: `main/style.css`, riga 11 (prima) → riga 11 (dopo)

**Vecchio:**
```css
}

/* Mostra il body solo dopo aver applicato il tema */
body.tema-caricato {
    opacity: 1;
}

```
**Nuovo:**
```css
}

/* Fino al caricamento del tema si vede solo il loader (BUG-127) */
body:not(.tema-caricato) > :not(#loader) {
    opacity: 0 !important;
}

```

### BUG-127 — Pagina principale: il panino di caricamento compare subito (prima schermo bianco finché Firebase mandava il tema); se Firebase non risponde entro 10 s la pagina si apre con l'ultimo tema usato

Dove: `index.html`, riga 6 (prima) → riga 6 (dopo)

**Vecchio:**
```html
	<title>BistroBò</title>
	<link rel="manifest" href="manifest.json">
	<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app-compat.js"></script>
	<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-database-compat.js"></script>
	<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-auth-compat.js"></script>
	<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
	<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
	<script src="https://cdn.jsdelivr.net/npm/exceljs/dist/exceljs.min.js"></script>
	<script src="https://cdnjs.cloudflare.com/ajax/libs/qrious/4.0.2/qrious.min.js"></script>
	<link rel="icon" href="favicon.ico" type="image/x-icon">
	<!--STYLE-->
	<link rel="stylesheet" href="main/style.css">
	<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
	<script type="text/javascript">
	   (function(){
	      emailjs.init("NaeWRUYCDcaApeOXd");
	   })();
	</script>
	<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>
```
**Nuovo:**
```html
	<title>BistroBò</title>
	<link rel="manifest" href="manifest.json">
	<link rel="icon" href="favicon.ico" type="image/x-icon">
	<!--STYLE-->
	<link rel="stylesheet" href="main/style.css">
</head>
<body>
```

### BUG-127 — Pagina principale: il panino di caricamento compare subito (prima schermo bianco finché Firebase mandava il tema); se Firebase non risponde entro 10 s la pagina si apre con l'ultimo tema usato

Dove: `index.html`, riga 35 (prima) → riga 21 (dopo)

**Vecchio:**
```html
	<div id="loaderText">ACCENDENDO I FORNELLI...</div>
</div>

<div id="offlineLoader" class="hidden">
```
**Nuovo:**
```html
	<div id="loaderText">ACCENDENDO I FORNELLI...</div>
</div>
<!-- BUG-127: le librerie si caricano DOPO il loader, così il panino compare subito (prima, mentre il browser
     scaricava le librerie, lo schermo restava bianco). L'ordine delle librerie è lo stesso di prima. -->
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-database-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-auth-compat.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/exceljs/dist/exceljs.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrious/4.0.2/qrious.min.js"></script>
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
<script type="text/javascript">
   (function(){
      emailjs.init("NaeWRUYCDcaApeOXd");
   })();
</script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<div id="offlineLoader" class="hidden">
```

### BUG-127 — Pagina principale: il panino di caricamento compare subito (prima schermo bianco finché Firebase mandava il tema); se Firebase non risponde entro 10 s la pagina si apre con l'ultimo tema usato

Dove: `index.html`, riga 2176 (prima) → riga 2178 (dopo)

**Vecchio:**
```html
// Se per qualche motivo assurdo il tema non carica in 10 secondi, apri comunque
setTimeout(() => {
	if(loader) loader.classList.add("nascosto-davvero");
}, 10000);
```
**Nuovo:**
```html
// Se per qualche motivo assurdo il tema non carica in 10 secondi, apri comunque
setTimeout(() => {
	// BUG-127: se Firebase non ha ancora mandato il tema (rete lenta o assente) si usa l'ultimo tema visto su questo
	// dispositivo, altrimenti, tolto il panino, sotto restava una pagina bianca
	if (!document.body.classList.contains("tema-caricato")) {
		let ultimoTema = "default";
		try { ultimoTema = localStorage.getItem("bistrobo_ultimoTema") || "default"; } catch (e) {}
		document.body.classList.add("tema-" + ultimoTema, "tema-caricato");
	}
	if(loader) loader.classList.add("nascosto-davvero");
}, 10000);
```

### BUG-127 — Pagina principale: il panino di caricamento compare subito (prima schermo bianco finché Firebase mandava il tema); se Firebase non risponde entro 10 s la pagina si apre con l'ultimo tema usato

Dove: `main/script.js`, riga 13541 (prima) → riga 13541 (dopo)

**Vecchio:**
```js
    document.body.classList.add("tema-" + temaPulito);
    document.body.classList.add("tema-caricato");
}

```
**Nuovo:**
```js
    document.body.classList.add("tema-" + temaPulito);
    document.body.classList.add("tema-caricato");
    try { localStorage.setItem("bistrobo_ultimoTema", temaPulito); } catch (e) {} // BUG-127: per aprire la pagina anche se Firebase tarda
}

```

### BUG-127 — Pagina principale: il panino di caricamento compare subito (prima schermo bianco finché Firebase mandava il tema); se Firebase non risponde entro 10 s la pagina si apre con l'ultimo tema usato

Dove: `sw.js`, riga 1 (prima) → riga 1 (dopo)

**Vecchio:**
```js
const CACHE_NAME = 'bistrobo-cache-v4'; // BUG-52: nuove immagini dei soldi → i telefoni scaricano la lista aggiornata
const ASSETS_TO_CACHE = [
  './',
```
**Nuovo:**
```js
const CACHE_NAME = 'bistrobo-cache-v5'; // BUG-127: pagina e stile nuovi (loader subito visibile); v4 = BUG-52 immagini dei soldi
const ASSETS_TO_CACHE = [
  './',
```


# Quarto giro — barra dei soldi in Cassa (ramo `fix/pannello-soldi`)

Su PC il pannello dei soldi era largo al massimo 325 px: le banconote andavano a capo (4+2), le monete pure (5+1), la barra era alta circa 310 px con un grande spazio vuoto al centro. Le nuove foto dei soldi pesavano 5,4 MB in tutto (fino a 750 KB l'una per un'immagine mostrata a 70×45 px): le monete comparivano in ritardo e per qualche secondo i riquadri restavano vuoti. Ora banconote su una riga, monete su una riga con "Reset Soldi" accanto (barra alta circa 160 px); da 1180 px in su il pannello sta a destra dei totali, sotto va sotto; il suggerimento del resto va a capo dentro i totali senza spostare il pannello. Le immagini sono le stesse foto, ritagliate ai bordi e ridotte al doppio della dimensione mostrata (banconote 90 px di altezza, monete 100×100): 318 KB in tutto. Il telefono (fino a 600 px) resta come con UI-09.

## Indice (quarto giro)

| Codice | Correzione | File |
|---|---|---|
| BUG-128 | Barra della Cassa compatta; immagini dei soldi alleggerite (stesse foto) | `main/style.css`, `sw.js`, `img/*.png` |

### BUG-128 — Barra in fondo alla Cassa: banconote e monete su una riga ciascuna, niente spazi vuoti; immagini dei soldi alleggerite

Dove: `main/style.css`, riga 3783 (prima) → riga 3783 (dopo)

**Vecchio:**
```css
body.tema-chiaro .btn-sommario { color: #fff !important; }

```
**Nuovo:**
```css
body.tema-chiaro .btn-sommario { color: #fff !important; }

/* BUG-128: barra in fondo alla Cassa più ordinata su PC e tablet (il telefono resta con le regole di UI-09).
   Prima il pannello dei soldi era largo al massimo 325 px: banconote e monete andavano a capo (4+2 e 5+1),
   la barra era alta il doppio e restava un grande spazio vuoto. Ora banconote su una riga e monete su una
   riga con "Reset Soldi" accanto. Da 1180 px in su il pannello sta a destra dei totali; sotto, va sotto.
   Il suggerimento del resto va a capo dentro i totali invece di allargarli e spostare il pannello. */
@media (min-width: 601px) {
    .stickyBar {
        display: grid;
        grid-template-columns: minmax(0, 1fr);
        align-items: center;
        gap: 12px 20px;
    }
    .stickyLeft { justify-self: start; max-width: 100%; }
    #rigaRestoPagato { flex-wrap: wrap; row-gap: 6px !important; }
    #suggerimentoResto { max-width: 100% !important; flex-wrap: wrap; overflow: visible !important; white-space: normal !important; }
    .stickyRight {
        display: grid;
        grid-template-columns: auto auto;
        grid-template-areas: "banconote banconote" "monete reset";
        justify-self: end;
        justify-content: end;
        align-items: center;
        gap: 8px 12px;
        max-width: 100%;
        width: auto;
        min-height: 0;
    }
    #banconoteDiv { grid-area: banconote; flex-wrap: nowrap !important; justify-content: flex-end; }
    #moneteDiv { grid-area: monete; flex-wrap: nowrap !important; justify-content: flex-end; }
    #resetSoldiBtn { grid-area: reset; white-space: nowrap; }
}
@media (min-width: 1180px) {
    .stickyBar { grid-template-columns: minmax(0, 1fr) auto; }
}
/* immagini dei soldi: proporzioni giuste dentro il riquadro (le foto hanno formati diversi) */
#banconoteDiv img, #moneteDiv img { object-fit: contain; }

```

### BUG-128 — Barra in fondo alla Cassa: banconote e monete su una riga ciascuna, niente spazi vuoti; immagini dei soldi alleggerite

Dove: `sw.js`, riga 1 (prima) → riga 1 (dopo)

**Vecchio:**
```js
const CACHE_NAME = 'bistrobo-cache-v5'; // BUG-127: pagina e stile nuovi (loader subito visibile); v4 = BUG-52 immagini dei soldi
const ASSETS_TO_CACHE = [
  './',
```
**Nuovo:**
```js
const CACHE_NAME = 'bistrobo-cache-v6'; // BUG-128: stile della barra e immagini dei soldi alleggerite; v5 = BUG-127 loader; v4 = BUG-52 immagini dei soldi
const ASSETS_TO_CACHE = [
  './',
```

### BUG-128 — Barra in fondo alla Cassa: banconote e monete su una riga ciascuna, niente spazi vuoti; immagini dei soldi alleggerite

Dove: `img/` (12 immagini, stessi nomi)

**Vecchio:** foto caricate il 16/12/2026, da 627×372 a 2000×1000 px, 176–757 KB l'una (5.430 KB in tutto).

**Nuovo:** stesse foto, bordi trasparenti tolti; banconote alte 90 px (161–180 px di larghezza), monete 100×100 px; 22–34 KB l'una (318 KB in tutto).


# Quinto giro — barra della Cassa ferma e Cassa ottimizzata dentro lo schermo (ramo `fix/barra-ferma`)

**BUG-129.** Dando i soldi, il suggerimento del resto (le banconote e monete da restituire) si metteva dopo "Resto": Pagato e Resto andavano su due righe, la barra si allungava e tutto si spostava a ogni moneta. Ora Totale, Pagato e Resto stanno sempre sulla stessa riga, con gli importi a larghezza fissa; sotto c'è una riga fissa per il suggerimento (se è lungo scorre di lato); "Annulla" compare a destra di "Invia Comanda" senza spostare niente.

**BUG-130.** Con "Cassa ottimizzata" il menu poteva essere alto quasi quanto la finestra e lo scontrino era fisso a 160 px: con tanti piatti la barra del totale e "Invia Comanda" finivano sotto lo schermo. Ora menu e scontrino prendono l'altezza che resta (funzione `adattaCassaOttimizzata`), la colonna della comanda è un po' più compatta e, dove c'è posto (da 970 px), "Invia Comanda" sta sulla riga del metodo di pagamento. Su schermi 1920×1080 e 1536×864 tutto sta nello schermo; su 1366×768 restano circa 90 px da scorrere (la colonna della comanda non scende sotto circa 400 px).

## Indice (quinto giro)

| Codice | Correzione | File |
|---|---|---|
| BUG-129 | La barra della Cassa non cambia forma mentre si danno i soldi | `main/style.css` |
| BUG-130 | Cassa ottimizzata adattata all'altezza dello schermo | `main/style.css`, `main/script.js` |

### BUG-129 / BUG-130 — Barra della Cassa ferma mentre si danno i soldi; Cassa ottimizzata dentro lo schermo

Dove: `main/style.css`, riga 3786 (prima) → riga 3786 (dopo)

**Vecchio:**
```css
   Prima il pannello dei soldi era largo al massimo 325 px: banconote e monete andavano a capo (4+2 e 5+1),
   la barra era alta il doppio e restava un grande spazio vuoto. Ora banconote su una riga e monete su una
   riga con "Reset Soldi" accanto. Da 1180 px in su il pannello sta a destra dei totali; sotto, va sotto.
   Il suggerimento del resto va a capo dentro i totali invece di allargarli e spostare il pannello. */
@media (min-width: 601px) {
    .stickyBar {
```
**Nuovo:**
```css
   Prima il pannello dei soldi era largo al massimo 325 px: banconote e monete andavano a capo (4+2 e 5+1),
   la barra era alta il doppio e restava un grande spazio vuoto. Ora banconote su una riga e monete su una
   riga con "Reset Soldi" accanto. Da 1280 px in su il pannello sta a destra dei totali; sotto, va sotto. */
@media (min-width: 601px) {
    .stickyBar {
```

### BUG-129 / BUG-130 — Barra della Cassa ferma mentre si danno i soldi; Cassa ottimizzata dentro lo schermo

Dove: `main/style.css`, riga 3795 (prima) → riga 3794 (dopo)

**Vecchio:**
```css
    gap: 12px 20px;
}
.stickyLeft { justify-self: start; max-width: 100%; }
#rigaRestoPagato { flex-wrap: wrap; row-gap: 6px !important; }
#suggerimentoResto { max-width: 100% !important; flex-wrap: wrap; overflow: visible !important; white-space: normal !important; }
.stickyRight {
    display: grid;
```
**Nuovo:**
```css
    gap: 12px 20px;
}
.stickyRight {
    display: grid;
```

### BUG-129 / BUG-130 — Barra della Cassa ferma mentre si danno i soldi; Cassa ottimizzata dentro lo schermo

Dove: `main/style.css`, riga 3813 (prima) → riga 3809 (dopo)

**Vecchio:**
```css
    #moneteDiv { grid-area: monete; flex-wrap: nowrap !important; justify-content: flex-end; }
    #resetSoldiBtn { grid-area: reset; white-space: nowrap; }
}
@media (min-width: 1180px) {
    .stickyBar { grid-template-columns: minmax(0, 1fr) auto; }
}
/* immagini dei soldi: proporzioni giuste dentro il riquadro (le foto hanno formati diversi) */
#banconoteDiv img, #moneteDiv img { object-fit: contain; }

```
**Nuovo:**
```css
    #moneteDiv { grid-area: monete; flex-wrap: nowrap !important; justify-content: flex-end; }
    #resetSoldiBtn { grid-area: reset; white-space: nowrap; }

    /* BUG-129: mentre si danno i soldi la barra non cambia più forma.
       Prima il suggerimento del resto si metteva dopo "Resto": Pagato e Resto andavano su due righe, la barra
       si allungava e tutto si spostava a ogni moneta.
       Ora: Totale, Pagato e Resto sempre sulla stessa riga, con gli importi a larghezza fissa (fino a 9999.99);
       sotto, una riga fissa per il suggerimento (se è lungo scorre di lato, non allarga niente). */
    .stickyLeft {
        justify-self: stretch;
        grid-template-columns: auto auto minmax(0, 1fr) !important;
        column-gap: 28px !important;
        row-gap: 10px !important;
        align-items: start !important;
    }
    .stickyLeft > b:first-child { grid-column: 1 !important; grid-row: 1; white-space: nowrap; }
    #rigaRestoPagato {
        grid-column: 2 / -1 !important;
        grid-row: 1;
        position: relative;
        flex-wrap: nowrap;
        gap: 28px !important;
        white-space: nowrap;
        margin-bottom: 50px !important; /* posto fisso per il suggerimento del resto */
    }
    #rigaRestoPagato > b { white-space: nowrap; }
    #totale, #totalePagato, #restoDovuto { display: inline-block; min-width: 7ch; font-variant-numeric: tabular-nums; }
    .stickyLeft #rigaRestoPagato #suggerimentoResto {
        position: absolute !important;
        top: calc(100% + 6px) !important;
        left: 0 !important;
        right: 0 !important;
        height: 42px;
        max-width: none !important;
        margin: 0 !important;
        transform: none !important;
        display: flex !important;
        align-items: center;
        flex-wrap: nowrap !important;
        overflow-x: auto !important;
        overflow-y: hidden !important;
        white-space: nowrap !important;
    }
    /* metodo di pagamento su una riga; "Invia Comanda" (e "Annulla" alla sua destra) sulla riga sotto, come prima */
    .stickyLeft > div:nth-of-type(1) { grid-column: 1 / -1 !important; grid-row: 2; align-self: center; margin: 0 !important; }
    .stickyLeft > div:nth-of-type(2) { grid-column: 1 / -1 !important; grid-row: 3; flex-wrap: nowrap !important; }
}
@media (min-width: 1280px) {
    .stickyBar { grid-template-columns: minmax(0, 1fr) auto; }
}
/* BUG-130: dove c'è posto "Invia Comanda" sta sulla stessa riga del metodo di pagamento: la barra è più bassa e
   la Cassa ottimizzata entra nello schermo. "Annulla" compare a destra di "Invia Comanda": niente si sposta.
   - da 1480 px (soldi a destra) e da 970 a 1279 px (soldi sotto): riga intera con la scritta "Metodo pagamento:";
   - da 1280 a 1479 px (soldi a destra, meno posto): stessa riga senza la scritta (resta la tendina Contanti/POS). */
@media (min-width: 970px) {
    .stickyLeft > div:nth-of-type(1) { grid-column: 1 / 3 !important; }
    .stickyLeft > div:nth-of-type(2) { grid-column: 3 !important; grid-row: 2; justify-self: start; align-self: center; }
    .stickyLeft > div:nth-of-type(2) #inviaComandaBtn, .stickyLeft > div:nth-of-type(2) #annullaUltimaVenditaBtn { margin-top: 0 !important; }
}
@media (min-width: 1280px) and (max-width: 1479px) {
    .stickyLeft > div:nth-of-type(1) > label[for="metodoPagamento"] { display: none; }
    .stickyLeft { column-gap: 18px !important; }
}
/* immagini dei soldi: proporzioni giuste dentro il riquadro (le foto hanno formati diversi) */
#banconoteDiv img, #moneteDiv img { object-fit: contain; }

/* BUG-130: Cassa ottimizzata un po' più compatta (meno spazi vuoti nella colonna della comanda), così con
   l'adattamento all'altezza dello schermo (adattaCassaOttimizzata in script.js) resta più posto allo scontrino. */
@media (min-width: 601px) {
    #aggiungiComandaTab.cassa-ottimizzata > div:first-child > div:first-child { padding: 12px 15px !important; }
    #aggiungiComandaTab.cassa-ottimizzata > div:first-child > div:first-child > h3 { margin-bottom: 8px !important; padding-bottom: 6px !important; font-size: 1.1em; }
    #aggiungiComandaTab.cassa-ottimizzata #letteraComanda + br + br { display: none; }
    #aggiungiComandaTab.cassa-ottimizzata #asportoContainer { margin: 6px 0 !important; }
    #aggiungiComandaTab.cassa-ottimizzata #comandaCorrente { margin-top: 6px !important; }
}

```

### BUG-129 / BUG-130 — Barra della Cassa ferma mentre si danno i soldi; Cassa ottimizzata dentro lo schermo

Dove: `main/script.js`, riga 3994 (prima) → riga 3994 (dopo)

**Vecchio:**
```js
divParent.style.maxHeight = "calc(100vh - 120px)"; 
divParent.style.overflow = "auto"; // BUG-112 (UI-06): con tanti piatti i bottoni in fondo venivano tagliati

const scontiCont = document.getElementById("scontiGlobaliCassaContainer");
```
**Nuovo:**
```js
divParent.style.maxHeight = "calc(100vh - 120px)"; 
divParent.style.overflow = "auto"; // BUG-112 (UI-06): con tanti piatti i bottoni in fondo venivano tagliati
if (typeof window.adattaCassaOttimizzata === "function") window.adattaCassaOttimizzata(); // BUG-130

const scontiCont = document.getElementById("scontiGlobaliCassaContainer");
```

### BUG-129 / BUG-130 — Barra della Cassa ferma mentre si danno i soldi; Cassa ottimizzata dentro lo schermo

Dove: `main/script.js`, riga 15662 (prima) → riga 15663 (dopo)

**Vecchio:**
```js
}

```
**Nuovo:**
```js
}

// ================= BUG-130: CASSA OTTIMIZZATA ADATTATA ALL'ALTEZZA DELLO SCHERMO =================
// Prima il menu poteva essere alto quasi quanto la finestra (calc(100vh - 120px)) e lo scontrino era fisso a 160 px:
// con tanti piatti la barra del totale e "Invia Comanda" finivano sotto lo schermo e bisognava scorrere.
// Ora menu e scontrino prendono l'altezza che resta tra la parte in alto e la barra del totale (minimo: scontrino
// 110 px, menu 200 px; su schermi molto bassi la pagina scorre come prima). Solo con "Cassa ottimizzata" e da 601 px in su.
(function () {
    const MIN_SCONTRINO = 110, MAX_SCONTRINO = 420, MIN_MENU = 200;
    let inAttesa = null;
    function ricorda(el, prop) {
        const chiave = "orig_" + prop.replace(/-/g, "_");
        if (!(chiave in el.dataset)) el.dataset[chiave] = el.style.getPropertyValue(prop) || "";
    }
    function ripristina(el, prop) {
        const chiave = "orig_" + prop.replace(/-/g, "_");
        if (!(chiave in el.dataset)) return;
        const v = el.dataset[chiave];
        if (v) el.style.setProperty(prop, v); else el.style.removeProperty(prop);
        delete el.dataset[chiave];
    }
    function adatta() {
        inAttesa = null;
        const tab = document.getElementById("aggiungiComandaTab");
        const griglia = tab && tab.firstElementChild;
        const colSx = griglia && griglia.children[0], colDx = griglia && griglia.children[1];
        const scontrino = document.getElementById("comandaCorrente");
        const barra = document.getElementById("totaleDiv");
        if (!tab || !colSx || !colDx || !scontrino || !barra) return;
        const attiva = tab.classList.contains("cassa-ottimizzata") && tab.offsetParent !== null && window.innerWidth > 600;
        if (!attiva) { ripristina(scontrino, "height"); ripristina(colDx, "max-height"); return; }
        ricorda(scontrino, "height"); ricorda(colDx, "max-height");
        const alto = griglia.getBoundingClientRect().top + window.scrollY;
        const stileBarra = getComputedStyle(barra);
        const sotto = barra.offsetHeight + (parseFloat(stileBarra.marginTop) || 0) + (parseFloat(stileBarra.marginBottom) || 0) + 12;
        const disponibile = Math.floor(window.innerHeight - alto - sotto);
        const fissiSx = colSx.offsetHeight - scontrino.offsetHeight;
        const hScontrino = Math.max(MIN_SCONTRINO, Math.min(MAX_SCONTRINO, disponibile - fissiSx));
        const hMenu = Math.max(MIN_MENU, disponibile);
        imposta(scontrino, "height", hScontrino); imposta(colDx, "max-height", hMenu);
        // seconda passata: se la pagina scorre ancora (margini e spazi sotto la barra) si toglie l'eccesso
        const eccesso = document.documentElement.scrollHeight - window.innerHeight;
        if (eccesso > 0) {
            imposta(scontrino, "height", Math.max(MIN_SCONTRINO, hScontrino - eccesso));
            imposta(colDx, "max-height", Math.max(MIN_MENU, hMenu - eccesso));
        }
    }
    function imposta(el, prop, px) {
        if (el.style.getPropertyValue(prop) !== px + "px") el.style.setProperty(prop, px + "px", "important");
    }
    function programma() { if (!inAttesa) inAttesa = requestAnimationFrame(adatta); }
    window.adattaCassaOttimizzata = programma;
    window.addEventListener("resize", programma);
    function avvia() {
        const tab = document.getElementById("aggiungiComandaTab");
        if (!tab) return;
        new MutationObserver(programma).observe(tab, { attributes: true, attributeFilter: ["class"] }); // ottimizzata on/off, tab mostrata
        const barra = document.getElementById("totaleDiv");
        if (barra && window.ResizeObserver) new ResizeObserver(programma).observe(barra); // es. gestione soldi accesa/spenta
        programma();
    }
    if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", avvia); else avvia();
})();

```
