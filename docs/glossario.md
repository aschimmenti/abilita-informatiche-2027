# Glossario

I termini tecnici introdotti nelle lezioni, in ordine alfabetico. Accanto a ogni voce, la lezione
in cui compare per la prima volta.

---

### Accesso aperto
In inglese *open access*. Modalità di pubblicazione che rende un testo scientifico liberamente
leggibile da chiunque, senza abbonamenti né pagamenti. Molti articoli a pagamento esistono anche in una
versione ad accesso aperto depositata in un archivio istituzionale. → L05

### AI Act
Regolamento (UE) 2024/1689, la prima legge generale sull'intelligenza artificiale dell'Unione europea. Classifica gli usi dell'AI in quattro livelli di rischio (inaccettabile, alto, limitato, minimo), con divieti e obblighi crescenti. In Italia è completato dalla legge 132/2025. → L14

### AI generativa
Intelligenza artificiale che produce contenuti nuovi (testi, immagini, voci, musica, video, codice) a partire da una richiesta, il *prompt*. Si contrappone ai sistemi che classificano o etichettano. → L13

### AI simbolica
Approccio all'intelligenza artificiale, prevalente fino agli anni Ottanta, che rappresenta la conoscenza con simboli e il ragionamento con regole scritte da persone. → L12

### Albero
Struttura dati gerarchica, in cui ogni elemento (nodo) può avere dei figli e ha un solo genitore, tranne
il primo, detto radice. Esempi: la struttura di un libro, le cartelle di un computer, l'albero
sintattico di una frase. → L03

### Algoritmo
Sequenza finita di istruzioni precise e non ambigue che, a partire da dati in ingresso (*input*),
produce un risultato (*output*) e termina. Il nome deriva dal matematico persiano al-Khwārizmī. → L04

### Allineamento
Nella traduzione statistica, l'individuazione automatica delle corrispondenze tra le parole (o i gruppi di parole) di una frase e quelle della sua traduzione, ricavata contando le co-occorrenze in un corpus parallelo. → L10

### Allucinazione
Risposta di un modello linguistico sicura e plausibile, ma falsa: fatti, citazioni o riferimenti inventati. Il termine è discusso, ma è ormai d'uso comune. → L13, L14

### Ambiguità
Proprietà di un'espressione che ammette più interpretazioni (lessicale, sintattica…). È il problema centrale del NLP. → L09

### Analisi a dipendenze
Analisi sintattica che collega ogni parola di una frase a quella da cui dipende, con una relazione etichettata (soggetto, oggetto…). → L09

### Analisi del sentiment
In inglese *sentiment analysis*. Stima dell'atteggiamento espresso in un testo: di solito la polarità (positiva, negativa, neutra), a volte l'intensità o le emozioni. Si fa con un lessico di parole valutative o con un modello addestrato su testi annotati. → L11

### Analogico / digitale
Una rappresentazione **analogica** varia in modo continuo, come il fenomeno che rappresenta (il solco
di un vinile). Una rappresentazione **digitale** è fatta di valori discreti, cioè numeri separati
(un file MP3). → L02

### Annotazione
Arricchimento di un testo o di un corpus con informazioni esplicite aggiunte a parole, frasi o
porzioni di testo: il lemma, la categoria grammaticale, la funzione sintattica, il significato, gli
errori. Ogni annotazione è anche un'interpretazione. → L01

### Apprendimento auto-supervisionato
Forma di *machine learning* in cui le risposte giuste si ricavano dai dati stessi, per esempio coprendo una parola di un testo e chiedendo al modello di indovinarla. È il metodo con cui si addestrano i modelli linguistici. → L12

### Apprendimento non supervisionato
Forma di *machine learning* in cui il modello riceve esempi senza risposta e cerca regolarità o gruppi. L'interpretazione dei risultati spetta a chi li legge. → L12

### Apprendimento per rinforzo
Forma di *machine learning* in cui un agente impara per tentativi ed errori, ricevendo premi o penalità per le sue azioni. → L12

### Apprendimento supervisionato
Forma di *machine learning* in cui il modello impara da esempi accompagnati dalla risposta giusta. → L12

### ASCII
*American Standard Code for Information Interchange* (1963). Codifica dei caratteri a 7 bit con 128
simboli: lettere inglesi, cifre, punteggiatura e caratteri di controllo. Non contiene lettere accentate
né alfabeti non latini. → L02

### Attenzione
In inglese *attention*. Meccanismo con cui una rete neurale, per ogni parola o token, decide quanto peso dare alle altre parole del testo. È il cuore del Transformer. → L10, L13

### Bias algoritmico
Tendenza di un sistema automatico a produrre risultati sistematicamente sfavorevoli per alcuni gruppi di persone. Nasce di solito dai dati di addestramento (bias storico, di campionamento, di misurazione), ma anche dalle scelte di chi progetta e usa il sistema. Esempi: il riconoscimento facciale che sbaglia di più con le donne dalla pelle scura, il software COMPAS. → L14

### Bias di genere
Nella traduzione automatica, la tendenza a scegliere il genere grammaticale più frequente nei dati di addestramento quando il testo di partenza non lo indica (o anche quando lo indica), spesso secondo gli stereotipi: *the surgeon* → *il chirurgo*, *the nurse* → *l'infermiera*. → L10

### BibTeX
Formato di testo per descrivere riferimenti bibliografici, nato negli anni Ottanta per il sistema di
composizione tipografica LaTeX. Ogni riferimento è un insieme di campi (`author`, `title`, `year`…).
→ L05

### Bit
*Binary digit*. L'unità minima di informazione: può valere 0 o 1. Con *n* bit si rappresentano
2<sup>*n*</sup> combinazioni diverse. → L02

### Bolla di filtraggio
In inglese *filter bubble* (Eli Pariser, 2011). L'ipotesi che gli algoritmi di personalizzazione,
mostrandoci solo contenuti simili a quelli che già preferiamo, ci isolino da punti di vista diversi. Le
ricerche empiriche ne danno un quadro più sfumato. Simile, ma riferita ai gruppi, è la *camera
dell'eco*. → L07

### Browser
Programma client che richiede le risorse del Web ai server tramite HTTP e le mostra all'utente:
Firefox, Chrome, Edge, Safari. Il primo, scritto da Tim Berners-Lee nel 1990, si chiamava WorldWideWeb.
→ L07

### Byte
Gruppo di 8 bit, che può assumere 256 valori. Unità di base per misurare file e memorie
(kilobyte, megabyte, gigabyte…). → L02

### Byte-pair encoding
Abbreviato BPE. Algoritmo che costruisce un vocabolario di token partendo dalle lettere e fondendo via via le coppie di simboli più frequenti in un corpus. → L13

### Catena di Markov
Modello matematico di una sequenza di eventi in cui la probabilità di ciascun evento dipende solo da quello immediatamente precedente (o da un numero fisso di eventi precedenti). Introdotto da Andrej Markov nel 1913 analizzando le lettere dell'*Evgenij Onegin*. → L10

### Cifra di controllo
Cifra aggiunta in fondo a un codice (ISBN, ISSN, ORCID, codice IBAN) e calcolata a partire dalle altre
con un algoritmo. Permette di rilevare automaticamente gli errori di trascrizione. → L05

### Client/server
Modello di comunicazione in cui un programma (il *client*, ad esempio il browser) invia una richiesta e
un altro (il *server*, sempre acceso) risponde fornendo un servizio o una risorsa. È il modello su cui
si basano il Web e la posta elettronica. → L06

### Codifica dei caratteri
Tabella condivisa che associa a ogni carattere un numero, e stabilisce come scrivere quel numero in
byte. Esempi: ASCII, Latin-1, UTF-8. In inglese *character encoding*. → L02

### Collocazione
Combinazione di parole che compaiono insieme più spesso di quanto ci si aspetterebbe per caso (es. *make a decision*). → L09

### Commit
In Git, una versione salvata di tutti i file di un repository, con un messaggio che descrive la modifica, l'autore, la
data e un identificativo univoco in esadecimale calcolato dal contenuto. → L15

### Commutazione di pacchetto
Modo di trasmettere i dati in cui il messaggio viene diviso in pacchetti, ciascuno con mittente,
destinatario e numero d'ordine, che viaggiano indipendentemente e vengono ricomposti all'arrivo. È il
principio di funzionamento di Internet, opposto alla *commutazione di circuito* della telefonia
tradizionale. → L06

### Compressione
Riduzione dello spazio occupato da un file. **Senza perdita** (*lossless*: ZIP, PNG, FLAC) se si può
ricostruire esattamente l'originale; **con perdita** (*lossy*: JPEG, MP3) se si eliminano dettagli
considerati poco percepibili. → L02

### Computabile
Si dice di un oggetto o di un problema rappresentato in una forma (discreta, codificata, strutturata)
che una macchina può memorizzare ed elaborare seguendo regole precise. → L01

### Concordanza
Elenco di tutte le occorrenze di una parola in un corpus, ciascuna con il contesto immediato a
sinistra e a destra, allineate al centro. In inglese *KWIC* (*Key Word In Context*). → L01

### Controllo di versione
Sistema che registra la storia di un insieme di file, una versione dopo l'altra, e permette di vedere che cosa è
cambiato, chi l'ha cambiato e di tornare a una versione precedente. Il più diffuso è Git. → L15

### Cookie
Piccolo file di testo che un sito chiede al browser di conservare e che il browser rimanda al sito a
ogni visita, permettendogli di riconoscere l'utente. I cookie *tecnici* servono al funzionamento del
sito; quelli di *profilazione*, spesso di terze parti, richiedono il consenso dell'utente. → L07

### Corpus
Raccolta di testi (scritti o trascritti dal parlato) selezionati secondo criteri precisi e
organizzati per essere analizzati, spesso con strumenti automatici. Plurale: *corpora*. → L01, L09

### Corpus parallelo
Corpus formato da testi accompagnati dalla loro traduzione in un'altra lingua, allineati frase per frase. È la materia prima della traduzione statistica e neurale. → L10

### Creative Commons
Famiglia di licenze (nate nel 2001) con cui un autore permette il riuso delle proprie opere a certe
condizioni, combinando le clausole BY (attribuzione), SA (condividi allo stesso modo), NC (non
commerciale) e ND (non opere derivate). CC0 rinuncia a tutti i diritti. → L07

### CSL (Citation Style Language)
Linguaggio basato su XML per descrivere gli stili citazionali. Zotero, Mendeley e molti altri
programmi lo usano per formattare citazioni e bibliografie; ne esistono oltre diecimila. → L05

### CSS
*Cascading Style Sheets*. Linguaggio con cui si descrive l'aspetto di una pagina web (colori, caratteri, margini) separandolo dal contenuto scritto in HTML. Una regola ha un selettore e delle dichiarazioni `proprietà: valore`. → L08

### CSV
*Comma-Separated Values*. Formato di testo semplice per rappresentare tabelle: ogni riga del file è
una riga della tabella e i valori sono separati da virgole (o, in alcune impostazioni locali, da punti
e virgola). → L03

### Data center
Edificio che ospita migliaia di server collegati alla rete, alimentati e raffreddati senza
interruzioni. È il luogo fisico in cui stanno i servizi "cloud". Nel 2024 i data center hanno consumato
circa l'1,5% dell'elettricità mondiale. → L06, L14

### Dataset
Raccolta di dati organizzata secondo criteri precisi per sostenere un'analisi o un'interpretazione.
Un corpus, un dizionario elettronico, una memoria di traduzione sono dataset. → L01

### Dato
Valore grezzo, privo di contesto (un numero, una parola, una data). Diventa **informazione** quando
viene interpretato. → L01

### Dato personale
Secondo il GDPR, qualsiasi informazione riguardante una persona fisica identificata o identificabile,
anche indirettamente: un nome, un numero di identificazione, dati sull'ubicazione, un identificativo
online come un indirizzo IP. → L07

### Deep learning
In italiano *apprendimento profondo*. *Machine learning* basato su reti neurali con molti strati, ciascuno dei quali costruisce tratti più complessi a partire da quelli del precedente. → L12

### Deepfake
Immagine, video o audio generato o modificato con l'AI per far sembrare che una persona reale abbia detto o fatto qualcosa che non ha mai detto o fatto. In Italia diffonderne uno senza consenso, causando un danno ingiusto, è reato (art. 612-quater c.p.). → L14

### Diagramma di flusso
Rappresentazione grafica di un algoritmo: ovali per inizio e fine, rettangoli per le azioni, rombi
per le decisioni, frecce per l'ordine dei passi. → L04

### Dichiarazione d'uso dell'AI
Nota con cui chi consegna un lavoro indica quale strumento di AI generativa ha usato (con versione o data), quando, per fare che cosa e in quali parti. All'Università di Bologna va inserita per ogni uso sostanziale in un lavoro valutato. → L14

### Digital Humanities
In italiano anche *informatica umanistica* o *umanistica digitale*. Campo che usa metodi e strumenti
informatici per la ricerca nelle discipline umanistiche e riflette criticamente sul digitale con gli
strumenti delle scienze umane. → L01

### Disinformazione
Informazione falsa creata e diffusa intenzionalmente per ingannare. Si distingue dalla
*misinformazione* (falsa ma diffusa in buona fede) e dalla *malinformazione* (vera ma usata per
nuocere). → L07, L14

### Distant reading
"Lettura a distanza". Approccio proposto da Franco Moretti: studiare la letteratura analizzando con
metodi quantitativi grandi quantità di testi, invece di leggerne da vicino pochi. → L01

### Distillazione
Tecnica con cui un modello più piccolo impara a imitare le risposte di un modello più grande, invece di imparare da etichette scritte da persone. Produce modelli leggeri, che però ereditano gli errori del modello di partenza. → L11

### Divario digitale
In inglese *digital divide*. Le disuguaglianze nell'uso delle tecnologie digitali tra paesi, territori,
generi, età e gruppi sociali. Si distinguono un divario di accesso, uno di competenze e uno nei
benefici che se ne ricavano. → L06

### Dizionario (struttura dati)
Struttura dati composta da coppie chiave → valore, in cui le chiavi sono uniche e permettono di
ritrovare rapidamente il valore corrispondente. Detto anche *mappa* o *tabella associativa*. → L03

### DNS (Domain Name System)
Il sistema che traduce i nomi di dominio (come `unibo.it`) negli indirizzi IP corrispondenti. È
organizzato ad albero, dalla radice ai domini di primo livello (`.it`, `.org`) e via via ai
sottodomini. → L06

### DOI
*Digital Object Identifier*. Identificativo persistente di un oggetto digitale (articolo, capitolo,
libro, dataset), composto da un prefisso che inizia con `10.` e da un suffisso. Anteponendo
`https://doi.org/` si ottiene un link che porta sempre alla collocazione attuale della risorsa. → L05

### Dublin Core
Insieme di quindici elementi di base per descrivere una risorsa (titolo, creatore, soggetto,
descrizione, editore, contributore, data, tipo, formato, identificativo, fonte, lingua, relazione,
copertura, diritti). È uno degli standard di metadati più diffusi. → L05

### Effetto ELIZA
La tendenza ad attribuire comprensione, intenzioni ed emozioni a una macchina che usa il linguaggio. Prende il nome dal programma di conversazione scritto da Joseph Weizenbaum nel 1966. → L12

### Entity linking
In italiano *collegamento delle entità*. Associazione di un nome trovato in un testo a una voce di una base di conoscenza, per esempio un identificativo Q di Wikidata. Avviene in due fasi: la ricerca dei candidati e la disambiguazione. Le entità senza una voce corrispondente si dicono NIL. → L11

### Esadecimale
Sistema di numerazione in base 16, che usa le cifre da 0 a 9 e le lettere da A a F. Ogni cifra
esadecimale corrisponde a quattro bit, e un byte si scrive con due cifre (es. `FF` = 255). → L02

### Finestra di contesto
La quantità di testo, misurata in token, che un modello linguistico può considerare in una volta: istruzioni, documenti e conversazione. Ciò che resta fuori non viene visto. → L13

### Fine-tuning
Addestramento aggiuntivo di un modello già addestrato, su un insieme di esempi mirati (per esempio dialoghi o testi annotati), per adattarlo a un compito. → L11, L13

### Formato aperto
Formato di file le cui specifiche sono pubbliche, così che chiunque possa scrivere programmi in grado
di leggerlo e scriverlo (es. `.txt`, `.html`, `.odt`). Si contrappone al formato **proprietario**,
controllato da un'azienda. → L02

### GDPR
*General Data Protection Regulation*, Regolamento UE 2016/679, applicato dal 25 maggio 2018. Stabilisce
le regole per il trattamento dei dati personali nell'Unione Europea e i diritti delle persone
interessate: accesso, rettifica, cancellazione, limitazione, portabilità, opposizione. → L07, L14

### Gestore bibliografico
Programma che conserva i riferimenti bibliografici come una base di dati e permette di inserire
citazioni e bibliografie nei documenti, formattandole automaticamente nello stile richiesto. Esempi:
Zotero, Mendeley, EndNote. → L05

### Git
Programma di controllo di versione, creato nel 2005 da Linus Torvalds. Si usa dalla riga di comando o con interfacce
grafiche come GitHub Desktop. GitHub è un servizio online che ospita repository Git. → L15

### GitHub Pages
Servizio gratuito di GitHub che pubblica come sito web i file di un repository. → L08

### Glifo
La forma grafica concreta con cui un carattere viene disegnato. La stessa lettera ha glifi diversi in
caratteri tipografici diversi; il file contiene i caratteri, il font fornisce i glifi. → L02

### Gold standard
Insieme di testi annotati a mano con cura, secondo linee guida esplicite, usato per addestrare e soprattutto per valutare i sistemi automatici. Quando le annotazioni sono prodotte in modo automatico o semiautomatico e controllate solo in parte si parla di *silver standard*. → L11

### Grafo
Struttura dati composta da nodi collegati da archi, senza vincoli gerarchici. Gli archi possono avere
una direzione e un'etichetta. Adatto a rappresentare reti di relazioni. → L03

### Grafo di conoscenza
In inglese *knowledge graph*. Rappresentazione della conoscenza come grafo, in cui i nodi sono entità
(persone, opere, luoghi, concetti) e gli archi sono relazioni tipizzate. È composto da triple ed è
spesso accompagnato da un'ontologia. Wikidata ne è un esempio. → L03

### Handle
Sistema di identificativi persistenti usato da molti archivi istituzionali e digitali, con indirizzi
della forma `https://hdl.handle.net/…`. Il sistema dei DOI si basa sulla stessa tecnologia. → L05

### Hapax
Da *hapax legomenon*: parola che compare una sola volta in un testo o in un corpus. → L09

### Hardware
La parte fisica di un computer: processore, memoria, dischi, schermo, tastiera. → L01

### Host
Qualsiasi dispositivo collegato a una rete e dotato di un indirizzo: un computer, un telefono, un
server, una stampante. → L06

### HTML
*HyperText Markup Language*. Linguaggio di marcatura delle pagine web, con un insieme fisso di elementi (`<h1>`, `<p>`, `<a>`…) interpretati dal browser. Definito da Tim Berners-Lee nel 1991. → L03, L08

### HTTP e HTTPS
*HyperText Transfer Protocol*. Il protocollo del Web, basato su richieste del client (con metodi come
GET e POST) e risposte del server (con codici di stato come 200 o 404). HTTPS è la sua versione
cifrata. → L07

### Identificativo persistente
Codice che identifica una risorsa in modo univoco e stabile, indipendentemente dalla sua collocazione
sul web, e che un servizio apposito (*resolver*) traduce di volta in volta nell'indirizzo corrente.
Esempi: DOI, Handle, ORCID. → L05

### IDN e Punycode
Gli *Internationalized Domain Names* sono nomi di dominio che contengono caratteri non ASCII
(`città.it`, `.рф`). Per compatibilità con il DNS vengono convertiti con la codifica Punycode in
stringhe ASCII che iniziano con `xn--`. → L06

### Indice inverso
Struttura dati usata dai motori di ricerca: per ogni parola, l'elenco dei documenti che la contengono.
Funziona come l'indice analitico in fondo a un libro. → L07

### Indirizzo IP
Numero che identifica un host in una rete basata sul protocollo IP. Nella versione IPv4 è lungo 32 bit
e si scrive come quattro numeri da 0 a 255 (`192.168.1.10`); nella versione IPv6 è lungo 128 bit. → L06

### Informatica
Dal francese *informatique* (*information* + *automatique*, 1962). Scienza della rappresentazione e
del trattamento automatico dell'informazione. In inglese *computer science*. → L01

### Informazione
Dato interpretato in un contesto, che acquista così un significato. → L01

### Integrità accademica
Insieme dei principi che rendono affidabile il lavoro di studio e di ricerca: presentare come proprio solo ciò che si è fatto, citare le fonti, dichiarare gli aiuti ricevuti, compreso l'uso dell'AI. → L14

### Intelligenza artificiale
Campo dell'informatica che costruisce sistemi capaci di svolgere compiti per i quali alle persone serve intelligenza: ragionare, apprendere, agire in modo autonomo. L'espressione risale alla proposta per il seminario di Dartmouth (1955–56). → L12

### Interfaccia
Il punto di contatto tra una persona e una macchina, che traduce le azioni dell'utente in istruzioni:
riga di comando, interfaccia grafica, touch, vocale, conversazionale. → L01

### Interlingua
Nella traduzione basata su regole, rappresentazione del significato di un testo indipendente da qualunque lingua, da cui generare la traduzione. È il vertice del triangolo di Vauquois. → L10

### Internet
La rete mondiale formata dall'interconnessione di decine di migliaia di reti indipendenti che usano i
protocolli TCP/IP. Nasce da ARPANET (1969). Il nome viene da *internetworking*, il collegamento tra
reti. → L06

### Inverno dell'AI
Periodo in cui, dopo promesse non mantenute, calano l'interesse e i finanziamenti per l'intelligenza artificiale. I due principali cadono negli anni Settanta e tra la fine degli anni Ottanta e i primi Novanta. → L12

### Ipertesto
Insieme di testi (nodi) collegati da link che partono da e arrivano a punti precisi (ancore),
percorribile dal lettore in ordini diversi. Dal punto di vista strutturale è un grafo orientato. La
parola è stata coniata da Ted Nelson nel 1965. → L07

### Ipotesi distribuzionale
L'idea che parole che compaiono in contesti simili tendano ad avere significati simili (Harris, 1954; Firth, 1957). È alla base dei *word embeddings*. → L10

### ISBN
*International Standard Book Number*. Codice di 13 cifre (10 prima del 2007) che identifica una
specifica edizione di un libro. L'ultima cifra è una cifra di controllo. → L05

### ISSN
*International Standard Serial Number*. Codice di otto caratteri che identifica una pubblicazione
periodica (rivista, collana, quotidiano). L'ultimo carattere è una cifra di controllo e può essere X.
→ L05

### JSON
*JavaScript Object Notation*. Formato di testo per lo scambio di dati strutturati, basato su liste
(tra parentesi quadre) e dizionari, detti oggetti (tra parentesi graffe). → L03

### Large Language Model
Abbreviato LLM. Modello linguistico basato su una rete Transformer di grandi dimensioni, addestrato a prevedere il token successivo su enormi quantità di testo. È alla base dei chatbot. → L13

### Legge di Zipf
Regolarità per cui la frequenza di una parola è circa inversamente proporzionale al suo rango nella lista di frequenza. → L09

### Lemma
La forma di citazione di una parola, quella che si trova nel dizionario (*vedere* per *vidi*,
*visto*, *vedranno*). → L01

### Lessico di sentiment
Elenco di parole a cui è associato un punteggio positivo o negativo. Un sistema basato su un lessico somma i punteggi delle parole di una frase: è trasparente, ma non vede la negazione, l'ironia e i cambi di significato tra domini. → L11

### Lettura laterale
Strategia di verifica delle fonti usata dai *fact-checker* professionisti: invece di analizzare a fondo
un sito, lo si lascia presto per cercare in altre schede che cosa dicono altri di quella fonte. → L07, L14

### Linguaggio di marcatura
Sistema di convenzioni per annotare un documento inserendo nel testo dei marcatori (tag) che ne
descrivono la struttura, il significato o la presentazione. Esempi: HTML, XML, Markdown. In inglese
*markup language*. → L01, L03

### Linguaggio di programmazione
Linguaggio formale con cui si scrivono i programmi, cioè le istruzioni che un computer esegue
(Python, JavaScript, R…). Ha un vocabolario ridotto e una grammatica rigida, priva di ambiguità. → L01

### Linguaggio formale
Linguaggio con un vocabolario e una grammatica definiti in modo rigoroso, senza ambiguità.
I linguaggi di programmazione sono linguaggi formali; le lingue naturali no. → L04

### Linked Open Data
Dati strutturati pubblicati sul web con licenze aperte e identificativi condivisi, in modo che i dati
di istituzioni diverse (biblioteche, archivi, musei, enciclopedie) si possano collegare tra loro.
→ L03

### Lista
Struttura dati che contiene una sequenza ordinata di elementi, ciascuno identificato dalla propria
posizione (indice), che in molti linguaggi di programmazione parte da 0. Detta anche *array* o
*vettore*. → L03

### Machine learning
In italiano *apprendimento automatico*. La parte dell'intelligenza artificiale in cui un programma ricava dagli esempi un modello, invece di seguire regole scritte da una persona. → L12

### Metadati
Dati che descrivono altri dati: l'autore e il titolo di un libro, la data e le coordinate GPS di una
fotografia, la lingua e la fonte di un testo in un corpus. → L02, L05

### Modello autoregressivo
Modello che genera una sequenza un elemento alla volta, usando ogni elemento prodotto come contesto per il successivo. I modelli linguistici generativi funzionano così. → L13

### Modello di base
Modello linguistico al termine del pre-addestramento, prima del *fine-tuning*: sa continuare un testo in modo plausibile ma non è ancora addestrato a conversare. → L13

### Modello di diffusione
Tipo di modello generativo usato soprattutto per le immagini: parte da un'immagine di solo rumore e la ripulisce a piccoli passi, guidato da una descrizione testuale. → L13

### Modello linguistico
Sistema che assegna una probabilità alle sequenze di parole e permette di stimare la parola successiva a partire dalle precedenti. I modelli a *n*-grammi ne sono la forma più semplice; i grandi modelli linguistici (LLM) la più complessa. → L10

### Modello multimodale
Modello che tratta più tipi di dati insieme, per esempio testo e immagini, trasformandoli tutti in vettori. → L13

### Mojibake
Dal giapponese 文字化け, "caratteri trasformati". Testo illeggibile che si ottiene quando un file
viene letto con una codifica dei caratteri diversa da quella con cui è stato scritto
(es. "perchÃ©" invece di "perché"). → L02

### Motore di ricerca
Sistema che scansiona il Web con un *crawler*, ne registra il contenuto in un indice e restituisce, per
ogni ricerca, un elenco di pagine ordinate per rilevanza. → L07

### NER (Named Entity Recognition)
Riconoscimento delle entità nominate. Tecnica di elaborazione del linguaggio naturale che individua in
un testo i nomi di persone, luoghi, organizzazioni, date e altre entità. → L03

### Neurone artificiale
L'unità di base di una rete neurale: moltiplica ogni valore in ingresso per un peso, somma i risultati e produce una risposta in base alla somma. → L12

### n-gramma
Sequenza di *n* elementi consecutivi di un testo, di solito parole: bigrammi (due), trigrammi (tre). → L09

### Nome di dominio
Nome leggibile che identifica un insieme di risorse in rete (`unibo.it`, `it.wikipedia.org`). Si legge
da destra a sinistra, dal dominio di primo livello ai sottodomini. In Italia i domini `.it` sono
gestiti dal Registro .it del CNR. → L06

### Normalizzazione
Trasformazione di un testo Unicode in una forma standard, così che caratteri visivamente identici
ma codificati in modo diverso (es. `é` come un solo carattere o come `e` + accento) diventino uguali.
Le forme principali sono NFC e NFD. → L02

### OCR
*Optical Character Recognition*, riconoscimento ottico dei caratteri. Tecnica che trasforma
l'immagine di un testo (scansione, foto) in testo digitale ricercabile. Può commettere errori,
soprattutto con grafie antiche o alfabeti poco diffusi. → L02

### Ontologia
In informatica, la descrizione formale delle classi di entità e delle proprietà che si possono usare in
un dominio, con i relativi vincoli. Costituisce il livello terminologico di un grafo di conoscenza.
→ L03

### ORCID
*Open Researcher and Contributor ID*. Identificativo persistente di sedici caratteri che distingue in
modo univoco una ricercatrice o un ricercatore, indipendentemente da come ne viene scritto il nome.
→ L05

### Ordinamento
Disporre gli elementi di una lista secondo un criterio (numerico, alfabetico…). L'ordine alfabetico
dipende dalla lingua: le regole di ordinamento specifiche si chiamano *collation*. → L04

### PageRank
Algoritmo pubblicato da Sergey Brin e Larry Page nel 1998, alla base di Google. Misura l'importanza di
una pagina in base ai link che riceve, pesando di più quelli che provengono da pagine a loro volta
importanti. → L07

### Parametro
Ciascuno dei numeri (soprattutto i *pesi*) che un modello corregge durante l'addestramento. I grandi modelli linguistici ne hanno miliardi. → L12

### Peer-to-peer
Modello di rete in cui ogni nodo è insieme client e server, e i dati passano direttamente da un utente
all'altro senza un server centrale. Abbreviato P2P. → L06

### Pensiero computazionale
Modo di affrontare i problemi basato su quattro principi: scomposizione, riconoscimento di schemi,
astrazione, algoritmi. Espressione resa popolare da Jeannette Wing (2006), già presente in Seymour
Papert. → L04

### Piaggeria
In inglese *sycophancy*. Tendenza di un modello linguistico a dare ragione all'utente, anche a scapito della correttezza, appresa dal feedback di persone che preferiscono risposte accomodanti. → L13, L14

### Pixel
*Picture element*. Il singolo punto di un'immagine digitale, di solito descritto da tre valori di
rosso, verde e blu (RGB). → L02

### PoS tagging
*Part-of-speech tagging*: assegnazione automatica a ogni token della sua parte del discorso. → L09

### Post-editing
Revisione e correzione, da parte di un traduttore, di un testo prodotto dalla traduzione automatica. Può essere leggero (testo comprensibile e corretto nel contenuto) o completo (qualità di una traduzione umana). → L10, L14

### Pre-addestramento
In inglese *pre-training*. La prima fase dell'addestramento di un modello linguistico, in cui impara a prevedere il token successivo su enormi quantità di testo. → L13

### Precisione e richiamo
Le due misure principali per valutare un sistema che trova qualcosa in un testo. La precisione è la quota di risultati corretti tra quelli trovati; il richiamo (*recall*) è la quota di casi trovati tra quelli che c'erano da trovare. La F1 le combina in un solo numero. → L11

### Programma
Algoritmo scritto in un linguaggio di programmazione, in modo che un computer possa eseguirlo. → L04

### Prompt
Il testo con cui si chiede qualcosa a un modello generativo. Per un LLM è contesto: tutto ciò che contiene cambia le probabilità della risposta. → L13, L14

### Prompt di sistema
Istruzioni scritte da chi offre un servizio basato su un LLM, messe all'inizio di ogni conversazione: l'utente non le vede, ma condizionano tutte le risposte. → L13

### Protocollo
Insieme di regole condivise che stabilisce quali messaggi possono scambiarsi due dispositivi, in che
formato, in che ordine, e che cosa fare in caso di errore. Esempi: IP, TCP, HTTP. → L06

### Pseudocodice
Modo semi-formale di scrivere un algoritmo, a metà tra lingua naturale e linguaggio di
programmazione: preciso, ma leggibile da chiunque. Non ha una sintassi ufficiale. → L04

### Pubblico dominio
Condizione di un'opera non più (o mai) protetta dal diritto d'autore, che chiunque può usare
liberamente. In Italia un'opera entra di norma nel pubblico dominio settant'anni dopo la morte
dell'autore. → L07

### Punto di codice
Il numero che Unicode assegna a un carattere, scritto nella forma `U+` seguita da cifre esadecimali
(es. `U+00E8` per *è*). In inglese *code point*. → L02

### Push
In Git, l'invio a un repository remoto (per esempio su GitHub) dei commit fatti sul proprio computer. → L15

### Python
Linguaggio di programmazione molto diffuso, noto per la sintassi leggibile e molto usato nella
linguistica computazionale, nell'analisi dei dati e nelle Digital Humanities. → L04

### Repository
Cartella di file di cui un sistema di controllo di versione conserva la storia. Può esistere sul proprio computer e,
in copia, su un servizio online come GitHub. → L08, L15

### Rete neurale
Modello formato da neuroni artificiali disposti a strati, in cui ogni strato lavora sui risultati del precedente. Impara correggendo i propri pesi. → L12

### Retropropagazione
In inglese *backpropagation*. Metodo per addestrare una rete neurale: si risale dall'errore finale, strato per strato, per calcolare come correggere ogni peso. → L12

### Ricerca binaria
Algoritmo di ricerca in una lista **ordinata**: si guarda l'elemento centrale, si scarta la metà in
cui l'elemento cercato non può trovarsi e si ripete. Su mille elementi bastano circa dieci passi. → L04

### Riferimento bibliografico
Insieme strutturato di elementi (autore, anno, titolo, editore, rivista, pagine, identificativo) che
permette di identificare e ritrovare un documento citato. → L05

### Rilevatore di testo generato
Programma che stima se un testo è stato scritto da un modello linguistico. Non è affidabile: sbaglia spesso con chi scrive in una seconda lingua e si inganna facilmente. → L14

### RLHF
*Reinforcement learning from human feedback*: apprendimento per rinforzo in cui la ricompensa deriva dalle preferenze espresse da persone tra risposte diverse. → L13

### Router
Dispositivo che collega reti diverse e smista i pacchetti, scegliendo per ciascuno il collegamento
successivo verso la destinazione. → L06

### Schema BIO
Modo di etichettare le entità parola per parola: B (*begin*) per la prima parola di un'entità, I (*inside*) per le successive, O (*outside*) per le parole che non fanno parte di nessuna entità. → L11

### Sistema binario
Sistema di numerazione posizionale in base 2, che usa le sole cifre 0 e 1. Ogni posizione vale il doppio
della precedente (1, 2, 4, 8, 16…). → L02

### Sistema di raccomandazione
Algoritmo che propone a un utente contenuti o prodotti che probabilmente gli interesseranno, sulla base
dei suoi comportamenti passati e di quelli di utenti simili. Usato da social network, piattaforme video
e musicali, negozi online. → L07

### Sistema esperto
Programma che riproduce le decisioni di uno specialista combinando, con un motore di inferenza, le regole raccolte in una base di conoscenza. Esempio: MYCIN. → L12

### Sistema operativo
Il software che gestisce l'hardware e permette di eseguire le applicazioni (Windows, macOS, Linux,
Android, iOS). → L01

### Software
L'insieme dei programmi che un computer esegue. → L01

### Sovradattamento
In inglese *overfitting*. Difetto di un modello che ha imparato troppo fedelmente gli esempi di addestramento e risponde male su dati nuovi. → L12

### Stanza cinese
Esperimento mentale di John Searle (1980): una persona che segue un manuale può rispondere in cinese senza capirlo. Serve a sostenere che manipolare simboli non basta per comprendere. → L12

### Stemming
Riduzione di una parola a una radice (*stem*) tagliando i suffissi secondo regole fisse; più rozzo della lemmatizzazione. → L09

### Stile citazionale
Insieme di regole che stabilisce come presentare le citazioni nel testo e i riferimenti in bibliografia.
Le famiglie principali sono quella autore-data (APA, Chicago autore-data), quella con note (Chicago note
e bibliografia) e quella numerica (IEEE, Vancouver). → L05

### Stopword
Parole molto frequenti e poco informative (articoli, preposizioni…), spesso escluse dai conteggi. → L09

### Struttura dati
Modo sistematico di organizzare e memorizzare i dati per poterli ritrovare e manipolare in modo
efficiente. Le strutture fondamentali sono lista, dizionario, tabella, albero e grafo. → L01, L03

### Strutture di controllo
I tre tipi di istruzione con cui si costruisce qualsiasi algoritmo: **sequenza** (un'istruzione dopo
l'altra), **selezione** (se… altrimenti…) e **iterazione** (ripeti finché…). → L04

### Tabella
Struttura dati che organizza i dati in righe (gli oggetti descritti) e colonne (i loro attributi). È la
struttura dei fogli di calcolo e delle basi di dati relazionali. → L03

### Tag
Marcatore inserito in un documento per delimitarne una porzione e descriverla. In XML e HTML un elemento
è racchiuso tra un tag di apertura (`<titolo>`) e uno di chiusura (`</titolo>`). → L03

### TCP/IP
La famiglia di protocolli su cui si basa Internet, organizzata in quattro livelli: collegamento, rete
(IP, che instrada i pacchetti), trasporto (TCP, che garantisce una consegna completa e ordinata) e
applicazione (HTTP, DNS, posta). → L06

### TEI (Text Encoding Initiative)
Standard nato nel 1987 per codificare in formato digitale la struttura dei testi (versi, capitoli,
varianti, note, personaggi), usato per le edizioni digitali. Si basa sul linguaggio XML. → L01

### Temperatura
Parametro che regola quanto un modello linguistico rischia nella scelta del token successivo: bassa favorisce i token più probabili, alta rende il testo più vario. → L13

### Test di Turing
Prova proposta da Alan Turing nel 1950: una macchina la supera se, in una conversazione scritta, non si riesce a distinguerla da una persona. → L12

### Tofu
Rettangolo vuoto (□) che compare al posto di un carattere quando il computer non dispone di un font in
grado di disegnarlo. A differenza del mojibake, la codifica è corretta: manca soltanto il glifo. → L02

### Token
Unità minima in cui viene diviso un testo: parole, numeri, segni di punteggiatura. Nei modelli linguistici i token sono spesso pezzi di parola, presi da un vocabolario fisso costruito con il *byte-pair encoding*. → L09, L13

### Tokenizzazione
Divisione di un testo in token. → L09

### Topic modelling
Famiglia di metodi che cercano in una raccolta di documenti gruppi di parole che ricorrono insieme (topic) e descrivono ogni documento come una miscela di topic. Il metodo più diffuso è la LDA (*Latent Dirichlet Allocation*). I nomi dei topic li assegna chi interpreta i risultati. → L11

### Traduzione automatica
In inglese *machine translation* (MT). Traduzione di un testo da una lingua all'altra eseguita da un programma. Si distinguono tre grandi approcci: basato su regole, statistico, neurale. → L10

### Traduzione basata su regole
Approccio alla traduzione automatica che usa dizionari bilingui e regole grammaticali scritte a mano. Prevalente dagli anni Cinquanta agli anni Ottanta. → L10

### Traduzione neurale
Approccio alla traduzione automatica, prevalente dal 2016, in cui un'unica rete neurale codifica la frase di partenza in vettori e genera la traduzione una parola alla volta. → L10

### Traduzione statistica
Approccio alla traduzione automatica, prevalente tra gli anni Novanta e il 2016, che ricava da corpora paralleli un modello di traduzione e lo combina con un modello della lingua di arrivo. → L10

### Transformer
Architettura di rete neurale presentata nel 2017, che elabora insieme tutte le parole di un testo e calcola quanto ciascuna è rilevante per le altre (attenzione). È alla base di BERT e dei grandi modelli linguistici. → L10, L13

### Treebank
Corpus in cui ogni frase è annotata con la sua struttura sintattica. → L09

### Tripla
Affermazione elementare di un grafo di conoscenza, nella forma *soggetto – predicato – oggetto*
(es. *Leopardi – è autore di – L'infinito*). → L03

### Type e token
I **token** sono tutte le occorrenze delle parole in un testo; i **type** sono le parole diverse. → L09

### Unicode
Standard che assegna un numero unico (punto di codice) a ogni carattere di ogni sistema di scrittura,
dalle lingue vive alle scritture storiche, comprese le emoji. Contiene oltre 150.000 caratteri. → L02

### Universal Dependencies
Progetto che definisce uno schema comune a molte lingue per annotare parti del discorso e dipendenze sintattiche. → L09

### URL
*Uniform Resource Locator*. L'indirizzo di una risorsa sul Web, composto da schema (`https`), nome di
dominio, percorso e, facoltativamente, parametri e frammento. → L07

### UTF-8
Il modo più diffuso di scrivere i punti di codice Unicode in byte: usa da 1 a 4 byte per carattere
ed è compatibile con ASCII. È la codifica della grande maggioranza delle pagine web. → L02

### Variabile
In un algoritmo, un contenitore con un nome che conserva un valore che può cambiare durante
l'esecuzione (es. un contatore). → L04

### Vibe coding
Scrivere un programma o una pagina web chiedendo il codice a un modello linguistico in linguaggio naturale, invece di
scriverlo a mano. L'espressione è dell'informatico Andrej Karpathy (febbraio 2025). Il codice generato va comunque
letto e verificato. → L15

### Wikidata
Base di conoscenza libera e multilingue della Wikimedia Foundation, attiva dal 2012. Descrive ogni
entità con un identificativo univoco (che inizia con Q) e con affermazioni nella forma proprietà →
valore. È un grande grafo di conoscenza. → L01

### Word embedding
Rappresentazione di una parola come vettore di numeri, cioè come posizione in uno spazio a molte dimensioni, in cui parole usate in contesti simili hanno vettori vicini. → L10

### word2vec
Metodo per calcolare *word embeddings* presentato da Tomas Mikolov e colleghi (Google) nel 2013: una piccola rete neurale impara a prevedere le parole a partire dal loro contesto. → L10

### World Wide Web
Sistema di documenti ipertestuali distribuiti su Internet, inventato da Tim Berners-Lee al CERN tra il
1989 e il 1991. Si basa su tre tecnologie: URL, HTTP e HTML. È uno dei servizi di Internet, non un suo
sinonimo. → L07

### XML
*eXtensible Markup Language* (1998). Linguaggio di marcatura estensibile, che permette di definire i
propri elementi. Rappresenta naturalmente strutture ad albero ed è usato per documenti, edizioni
digitali, formati bibliografici e di scambio dati. → L03
