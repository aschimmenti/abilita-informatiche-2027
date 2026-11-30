# L10 · Dalle regole alla statistica: la traduzione automatica

<p class="meta">Online · 2 ore · Blocco C — Natural Language Processing</p>

!!! abstract "In sintesi"
    La traduzione automatica è il più antico problema del NLP e anche il filo che tiene insieme questa
    lezione. Partiamo dal 1954, quando un computer IBM tradusse sessanta frasi dal russo all'inglese e
    sembrò che il problema fosse quasi risolto, e dal 1966, quando un rapporto del governo statunitense
    concluse il contrario. Vediamo come funzionavano i primi sistemi, basati su **dizionari e regole**
    scritte a mano, e perché si è passati alla **statistica**: prima un'idea di inizio Novecento, la
    **catena di Markov**, che permette di calcolare quanto è probabile una sequenza di parole; poi la
    **traduzione statistica**, che impara da milioni di frasi già tradotte. Da lì passiamo ai **word
    embeddings** e a **word2vec**, il modo in cui una macchina rappresenta il significato di una parola
    come una posizione in uno spazio, e alla **traduzione neurale** che usiamo oggi. Chiudiamo con il
    **bias di genere** nella traduzione automatica e con quello che cambia per chi traduce di mestiere.

<div class="slides-embed">
  <iframe src="../../slides/L10.html" title="Slide della lezione 10" loading="lazy" allowfullscreen></iframe>
</div>
<p class="slides-links">
  <a class="md-button" href="../../slides/L10.html" target="_blank" rel="noopener">Slide a schermo intero</a>
  <a class="md-button" href="../../slides/L10.pdf" target="_blank" rel="noopener">Slide in PDF</a>
</p>

## Obiettivi

Alla fine della lezione saprete:

- raccontare le tappe principali della storia della traduzione automatica, dall'esperimento
  **Georgetown-IBM** (1954) al **rapporto ALPAC** (1966) fino ai sistemi di oggi;
- distinguere la traduzione **basata su regole**, **statistica** e **neurale**, e leggere il
  **triangolo di Vauquois**;
- spiegare a grandi linee che cos'è una **catena di Markov** e come un **modello a *n*-grammi**
  calcola la probabilità della parola successiva;
- spiegare a che cosa servono i **corpora paralleli** e l'**allineamento** nella traduzione statistica;
- descrivere l'**ipotesi distribuzionale** e il funzionamento di **word2vec**, e interpretare vicinanze
  e analogie tra vettori di parole;
- riconoscere il **bias di genere** nella traduzione dall'inglese all'italiano e collegarlo ai dati di
  addestramento;
- descrivere che cosa sono il **post-editing** e la *machine translation literacy*.

!!! info "I dati che usiamo"
    Gli esempi sui modelli di Markov sono calcolati da noi sui due treebank della L09, **UD
    Italian-ISDT** e **UD English-EWT**. Gli esempi su word2vec usano i vettori pubblicati da Google nel
    2013, addestrati su circa cento miliardi di parole di notizie in inglese, nella versione ridotta a
    circa 44.000 parole distribuita con la libreria NLTK. Per l'italiano non esiste una versione
    altrettanto comoda da scaricare, ma i principi sono gli stessi.

---

## 1. Il sogno della traduzione automatica

### Il memorandum di Weaver (1949)

L'idea di far tradurre una macchina nasce subito dopo la Seconda guerra mondiale, negli stessi anni dei
primi computer (L01). Nel 1949 il matematico statunitense Warren Weaver fece circolare un memorandum
intitolato semplicemente *Translation*. Weaver veniva dal mondo della crittografia, che durante la
guerra aveva usato le prime macchine calcolatrici per decifrare i messaggi nemici, e proponeva di
guardare a un testo in russo come a un testo in inglese cifrato con un codice sconosciuto: tradurre
sarebbe stato come decifrare. Nello stesso memorandum Weaver osservava che il significato di una parola
spesso si capisce guardando le parole vicine, un'intuizione che ritroveremo nella sezione 5.

### L'esperimento Georgetown-IBM (1954)

Il 7 gennaio 1954, a New York, l'Università di Georgetown e IBM presentarono alla stampa la prima
dimostrazione pubblica di traduzione automatica. Un IBM 701, il primo computer scientifico prodotto in
serie da IBM, tradusse in inglese più di sessanta frasi russe, scritte in caratteri latini e perforate
su schede da un'operatrice che non conosceva il russo.

Il sistema era molto piccolo:

- un dizionario di **250 voci** (radici e desinenze), su argomenti di chimica, politica, diritto,
  matematica e affari militari;
- **sei regole** grammaticali, per esempio per cambiare l'ordine di due parole o per scegliere tra due
  traduzioni possibili guardando la parola successiva.

Le frasi erano state scelte con cura perché il sistema funzionasse, e molte operazioni erano pensate per
parole e frasi specifiche. La dimostrazione ebbe un'enorme eco sui giornali e i suoi autori
dichiararono che entro tre o cinque anni la traduzione automatica sarebbe stata un problema risolto. Il
governo statunitense, in piena guerra fredda e interessato a leggere la letteratura scientifica
sovietica, finanziò la ricerca per oltre un decennio (Hutchins, 2004).

### Il rapporto ALPAC (1966)

Nel 1964 il governo statunitense incaricò un comitato di esperti, l'*Automatic Language Processing
Advisory Committee* (ALPAC), presieduto dall'ingegnere John R. Pierce, di valutare i risultati. Il
rapporto, pubblicato nel 1966, fu molto severo: la traduzione automatica era più lenta, meno accurata e
più costosa della traduzione umana, i testi prodotti andavano comunque corretti da un traduttore, e non
c'era alcuna prospettiva di una traduzione automatica utile a breve termine. Il comitato consigliava di
investire piuttosto negli strumenti di supporto ai traduttori (dizionari elettronici, glossari) e nella
ricerca di base sulla linguistica computazionale.

I finanziamenti negli Stati Uniti crollarono per circa vent'anni. La ricerca continuò soprattutto in
Europa, in Canada e in Giappone, con un obiettivo più modesto: sistemi pensati per un dominio ristretto
e per testi molto regolari.

!!! note "Due successi in domini ristretti"
    Il sistema canadese **METEO** tradusse dall'inglese al francese i bollettini meteorologici
    dalla fine degli anni Settanta all'inizio degli anni Duemila: un linguaggio ripetitivo, un
    vocabolario limitato, frasi brevi. Il sistema **Systran**, nato negli anni Sessanta proprio per il
    russo, fu adottato nel 1976 dalla Commissione europea, che lo ha usato per decenni per le traduzioni
    di servizio tra le lingue comunitarie.

---

## 2. La traduzione basata su regole

### Dizionari e grammatiche

I sistemi costruiti tra gli anni Cinquanta e gli anni Ottanta si chiamano oggi **sistemi basati su
regole** (in inglese *rule-based machine translation*, RBMT). Funzionano con due ingredienti scritti a
mano da linguisti e programmatori:

- un **dizionario bilingue**, che per ogni parola della lingua di partenza indica le traduzioni possibili
  e le informazioni grammaticali (genere, numero, classe del verbo…);
- un insieme di **regole** che descrivono come analizzare la frase di partenza e come costruire quella
  di arrivo.

Vediamo come un sistema di questo tipo potrebbe tradurre *the white house* in italiano. Il dizionario
dice che *the* è un articolo, *white* un aggettivo (→ *bianco*), *house* un nome femminile (→ *casa*).
Servono almeno tre regole:

1. in italiano l'aggettivo di colore segue il nome: `ART AGG NOME` → `ART NOME AGG`;
2. l'articolo si accorda con il nome: *casa* è femminile singolare, quindi *the* → *la*;
3. l'aggettivo si accorda con il nome: *bianco* → *bianca*.

Risultato: *la casa bianca*. Ma la prima regola ha subito delle eccezioni (*a good idea* → *una buona
idea*, non *un'idea buona*; *a poor man* → *un pover'uomo* oppure *un uomo povero*, con significati
diversi), e ogni eccezione richiede una regola nuova. È lo stesso problema che abbiamo incontrato nella
L04 scrivendo un algoritmo per il plurale: le lingue naturali hanno troppe eccezioni per essere
descritte completamente a mano. A questo si aggiunge l'ambiguità della L09: per tradurre *bank* bisogna
decidere se è una banca o una riva, e una regola che lo faccia deve conoscere il contesto.

### Il triangolo di Vauquois

Nel 1968 il linguista francese Bernard Vauquois propose uno schema, diventato classico, per descrivere
le diverse strategie dei sistemi basati su regole.

<figure markdown>
![Il triangolo di Vauquois, con i livelli di analisi e di generazione](../assets/img/L10/vauquois-it.png){ width="760" loading=lazy }
<figcaption>Il triangolo di Vauquois. A sinistra si sale analizzando il testo di partenza, a destra si
scende generando il testo di arrivo. Rielaborazione nostra.</figcaption>
</figure>

- La **traduzione diretta**, alla base del triangolo, passa da una lingua all'altra quasi parola per
  parola, con poche regole di riordinamento. Era la strategia dell'esperimento Georgetown-IBM.
- La **traduzione per trasferimento** analizza la frase di partenza fino a un certo livello (per esempio
  l'albero sintattico, come quelli della L09), trasforma questa struttura in una struttura della lingua
  di arrivo e da lì genera la frase. Servono un'analisi per ogni lingua di partenza, una generazione per
  ogni lingua di arrivo e regole di trasferimento per ogni **coppia** di lingue.
- La **traduzione per interlingua**, in cima al triangolo, analizza il testo fino a una rappresentazione
  del significato indipendente da qualunque lingua, e da quella genera la traduzione. Con un'interlingua
  basterebbero un'analisi e una generazione per lingua, senza regole per le singole coppie; il
  problema è che nessuno è mai riuscito a costruire una rappresentazione del significato davvero
  completa e neutrale.

I sistemi basati su regole hanno pregi reali: sono **prevedibili**, perché si può sempre risalire alla
regola che ha prodotto un errore, e non hanno bisogno di grandi quantità di testi. Per questo si usano
ancora per alcune coppie di lingue molto vicine o con poche risorse. Il loro limite è il costo: ogni
regola va scritta, verificata e mantenuta da esperti, e il numero delle regole cresce senza fine.

---

## 3. Dalle regole alla probabilità: le catene di Markov

### Markov legge Puškin (1913)

Per capire che cosa cambia con la statistica bisogna fare un passo indietro, al 1913. Il matematico
russo Andrej Markov voleva dimostrare che il calcolo delle probabilità si può applicare anche a eventi
che dipendono l'uno dall'altro, e non solo a eventi indipendenti come i lanci di una moneta. Come
esempio scelse un testo letterario: le prime 20.000 lettere dell'*Evgenij Onegin* di Puškin. Le
classificò una per una come vocali o consonanti e contò quante volte una vocale era seguita da un'altra
vocale e quante volte da una consonante. Scoprì che la probabilità di trovare una vocale dipende molto
dalla lettera precedente: dopo una consonante una vocale è molto più probabile che dopo un'altra vocale.

Il modello che ne ricavò si chiama oggi **catena di Markov**: una sequenza di eventi in cui la
probabilità di ciascun evento dipende **soltanto da quello immediatamente precedente** (o da un numero
fisso di eventi precedenti), e non da tutta la storia passata. Il suo articolo, scritto in russo, è
stato tradotto in inglese solo nel 2006 (Markov, 2006).

### Shannon e le parole (1948)

Nel 1948 l'ingegnere statunitense Claude Shannon, nell'articolo che fonda la teoria dell'informazione
(e da cui viene la parola *bit*, L02), applicò la stessa idea all'inglese, prima alle lettere e poi
alle parole. Mostrò che, se si sceglie ogni parola in base alla parola precedente secondo le frequenze
osservate in un testo, si ottengono sequenze che "suonano" inglesi per qualche parola di fila, anche se
nel complesso non hanno senso (Shannon, 1948).

### I modelli a *n*-grammi

Nella L09 abbiamo chiamato ***n*-gramma** una sequenza di *n* parole. Un **modello linguistico a
*n*-grammi** è una catena di Markov sulle parole: stima la probabilità della parola successiva guardando
soltanto le *n* − 1 parole precedenti. Con *n* = 2 (un modello a **bigrammi**) si guarda solo l'ultima
parola.

Le probabilità si ricavano contando, con il dizionario della L04. Nel treebank italiano della L09 la
forma *ho* compare 101 volte. Ecco che cosa la segue:

<figure markdown>
![Le parole che seguono "ho" nel treebank italiano, con le loro probabilità](../assets/img/L10/markov-ho.png){ width="560" loading=lazy }
<figcaption>Le parole che seguono <em>ho</em> in UD Italian-ISDT. Ogni freccia è una transizione della
catena; il numero è la sua probabilità, cioè la frequenza relativa. Elaborazione nostra.</figcaption>
</figure>

*visto* segue *ho* 11 volte su 101, quindi il modello assegna a *visto* una probabilità di 0,11. Nel
treebank inglese il caso più netto è *thank*, seguito da *you* nel 90% dei casi. Altri esempi dallo
stesso calcolo:

| Parola | Le parole successive più probabili |
|---|---|
| *ho* | *visto* (0,11), *fatto* (0,07), *sempre* (0,04), *mai* (0,04), *detto* (0,03) |
| *dopo* | *il* (0,15), *la* (0,15), *l'* (0,09), *aver* (0,08) |
| *I* | *have* (0,08), *am* (0,06), *was* (0,05), *would* (0,05) |
| *thank* | *you* (0,90), *all* (0,02), *much* (0,02), *God* (0,02) |
| *of* | *the* (0,24), *a* (0,03), *this* (0,02), *my* (0,02) |

Con queste probabilità si possono fare due cose.

**Valutare una frase.** La probabilità di una frase intera si ottiene moltiplicando le probabilità di
ciascuna parola data la precedente. *ho visto un film* riceve una probabilità molto più alta di *ho
film un visto*, perché le transizioni *ho* → *visto* e *visto* → *un* sono frequenti e le altre no. È
esattamente quello che serve alla traduzione statistica (sezione 4) per scegliere, tra molte traduzioni
possibili, quella che suona più italiana.

**Generare testo.** Si parte dall'inizio della frase, si estrae a sorte la parola successiva secondo le
probabilità, poi la successiva, e così via. Ecco alcune frasi generate dai nostri due modelli
(minuscole e spazi come nel treebank):

```text
Bigrammi, italiano:  signora commissario legge , 934 e testardo dittatore pinochet e sessantenni ,
                     ex piduista maurizio landini all' agricoltura o per la residenza abituale .
Trigrammi, italiano: i massicci acquisti mensili di attività .
Trigrammi, italiano: di che nazionalità era aristotele ?
Bigrammi, inglese:   see in so talented , say it .
Trigrammi, inglese:  even though it is ready to enter her building she was home safe .
```

Le frasi a bigrammi sono localmente plausibili (ogni coppia di parole adiacenti potrebbe stare in una
frase vera) ma nel complesso non hanno senso. Con i trigrammi la frase regge più a lungo. La frase su
Aristotele, però, mostra il rovescio della medaglia: nel corpus c'è la domanda *Di che nazionalità era
Aristotele di Onossu?*, e il modello l'ha semplicemente ricopiata fermandosi prima. Con un corpus
piccolo, più si allunga il contesto e più il modello ripete pezzi di testi che ha già visto.

### I limiti degli *n*-grammi

I modelli a *n*-grammi hanno tre limiti, tutti legati a cose che abbiamo già visto.

- **Dati sparsi.** Per la legge di Zipf (L09) la maggior parte delle parole è rara. Nel treebank
  italiano *gatto* compare quattro volte in tutto: le probabilità di che cosa lo segue sono inaffidabili,
  e qualunque combinazione mai vista riceve probabilità zero. Esistono tecniche per "spalmare" un po' di
  probabilità sulle combinazioni mai viste, ma il problema resta.
- **Memoria corta.** Un modello che guarda due parole indietro non può accordare un verbo con un soggetto
  lontano (*Le ragazze che ho conosciuto ieri alla festa di Marco **sono**…*).
- **Nessuna nozione di somiglianza.** Per il modello *gatto* e *gatti*, *gatto* e *micio* sono simboli
  diversi quanto *gatto* e *democrazia*. Ciò che ha imparato su una parola non vale per le altre.

Tenete a mente l'idea di fondo: **prevedere la parola successiva a partire dalle precedenti**. Nella L13
vedremo che è anche il compito su cui si addestrano i grandi modelli linguistici; la differenza sta nella
lunghezza del contesto e nel modo in cui le parole sono rappresentate, che è il tema della sezione 5.

---

## 4. La traduzione statistica

### Imparare dai testi già tradotti

Alla fine degli anni Ottanta un gruppo di ricercatori di IBM, che aveva lavorato sul riconoscimento del
parlato con metodi statistici, propose di trattare allo stesso modo la traduzione (Brown et al., 1990).
Invece di scrivere regole, il sistema le avrebbe ricavate da un **corpus parallelo**: una raccolta di
testi accompagnati dalla loro traduzione. Il corpus usato da IBM erano i resoconti del Parlamento
canadese, pubblicati per legge in inglese e in francese: milioni di frasi tradotte da professionisti.

Il principio è lo stesso della **Stele di Rosetta**, che riporta lo stesso decreto in tre scritture
(geroglifico, demotico e greco) e che negli anni Venti dell'Ottocento permise a Champollion di decifrare
i geroglifici partendo dal greco. Avere lo stesso testo in due lingue permette di scoprire le
corrispondenze tra le parole senza un dizionario.

### Due modelli invece di molte regole

Un sistema di traduzione statistica (in inglese *statistical machine translation*, SMT) combina due
modelli.

<figure markdown>
![Lo schema della traduzione statistica](../assets/img/L10/smt-schema.png){ width="900" loading=lazy }
<figcaption>Il modello di traduzione propone i candidati, il modello della lingua sceglie quello che
suona meglio. Rielaborazione nostra.</figcaption>
</figure>

- Il **modello di traduzione** stima quanto è probabile che una parola o un gruppo di parole inglesi
  corrisponda a una parola o a un gruppo di parole italiane. Si ricava dal corpus parallelo: se *house*
  compare quasi sempre in frasi la cui traduzione contiene *casa*, la coppia *house*–*casa* riceve una
  probabilità alta. Il procedimento con cui il sistema scopre quale parola corrisponde a quale si chiama
  **allineamento**, e avviene senza alcun dizionario, solo contando le co-occorrenze in milioni di coppie
  di frasi.
- Il **modello della lingua** è un modello a *n*-grammi come quello della sezione 3, addestrato su testi
  nella lingua di arrivo. Valuta quanto ciascuna traduzione candidata è un italiano plausibile: *la casa
  bianca* ottiene una probabilità molto più alta di *la bianca casa*.

Nei primi sistemi le unità erano le singole parole. Dai primi anni Duemila si è passati a gruppi di
parole consecutive, i ***phrase***: il sistema impara direttamente che *the white house* corrisponde a
*la casa bianca* e che *make a decision* corrisponde a *prendere una decisione*, così le collocazioni
della L09 vengono tradotte in blocco (Koehn, Och e Marcu, 2003). Nel 2006 Google lanciò il suo servizio
di traduzione basato su questo metodo, addestrato su enormi quantità di testi paralleli raccolti nel Web,
tra cui i documenti delle Nazioni Unite e del Parlamento europeo.

!!! note "Come si misura la qualità di una traduzione automatica?"
    Per confrontare i sistemi serve una misura automatica. La più usata per vent'anni è stata **BLEU**
    (Papineni et al., 2002): confronta la traduzione automatica con una o più traduzioni umane e conta
    quanti *n*-grammi hanno in comune. È rapida e utile per confrontare versioni dello stesso sistema,
    ma premia la somiglianza superficiale: una traduzione corretta che usa parole diverse dal riferimento
    ottiene un punteggio basso. Per valutare davvero una traduzione servono ancora persone che
    conoscono entrambe le lingue.

### Che cosa funzionava e che cosa no

La traduzione statistica ha reso la traduzione automatica disponibile a tutti e per moltissime coppie di
lingue, a costi molto più bassi dei sistemi basati su regole. Aveva però limiti evidenti: funzionava
bene solo per le lingue con molti testi paralleli (l'inglese prima di tutte, e spesso l'inglese faceva da
lingua "ponte" tra altre due lingue), gestiva male le lingue con un ordine delle parole molto diverso, e
produceva frasi che suonavano a pezzi, perché ogni gruppo di parole era tradotto quasi per conto suo.
Il limite di fondo era quello già visto per gli *n*-grammi: le parole erano simboli senza alcuna
relazione tra loro.

---

## 5. Il significato come vicinanza: i word embeddings

### L'ipotesi distribuzionale

Nella L09 abbiamo citato la frase di Firth: *"You shall know a word by the company it keeps"*. Qualche
anno prima il linguista Zellig Harris aveva formulato la stessa idea in termini più precisi: parole che
compaiono in contesti simili tendono ad avere significati simili (Harris, 1954). È l'**ipotesi
distribuzionale**, e permette di ricavare qualcosa sul significato di una parola senza un dizionario,
osservando soltanto le parole che le stanno intorno in un corpus.

Proviamo con una parola che non conoscete. Se leggete *Ho bevuto un bicchiere di tesgüino*, *Il tesgüino
è fatto con il mais* e *Il tesgüino ubriaca*, capite che il *tesgüino* è una bevanda alcolica, anche se
non l'avete mai sentito nominare (è una birra di mais messicana; l'esempio è un classico dei manuali di
NLP).

### Dalle parole ai numeri

Come si trasforma questa idea in qualcosa che un computer può calcolare? Il modo più semplice è una
**tabella** (L03): una riga per ogni parola, una colonna per ogni possibile parola di contesto, e in ogni
cella il numero di volte in cui le due parole compaiono vicine in un corpus. Ecco una tabella
inventata, con quattro parole e quattro contesti:

| | *bere* | *latte* | *abbaiare* | *votare* |
|---|---|---|---|---|
| **gatto** | 3 | 12 | 0 | 0 |
| **cane** | 4 | 6 | 15 | 0 |
| **micio** | 2 | 9 | 0 | 0 |
| **parlamento** | 0 | 0 | 0 | 20 |

Ogni riga è un elenco di numeri, cioè un **vettore**. Le righe di *gatto* e *micio* si somigliano molto,
quella di *cane* un po' meno, quella di *parlamento* per niente. Un vettore si può pensare come una
**posizione in uno spazio**: con due numeri è un punto su un piano, con tre un punto nello spazio, con
trecento un punto in uno spazio a trecento dimensioni, che non possiamo immaginare ma su cui possiamo
fare gli stessi calcoli. Due parole sono simili se i loro punti sono vicini, o più precisamente se i loro
vettori puntano nella stessa direzione. La misura più usata si chiama **similarità del coseno**: vale 1
per due vettori che puntano nella stessa direzione e circa 0 per due vettori che non hanno niente in
comune.

Una rappresentazione di questo tipo si chiama ***word embedding*** ("immersione" della parola in uno
spazio). Le tabelle di conteggi reali hanno però decine di migliaia di colonne, quasi tutte vuote, e
funzionano male. Serve un modo per ottenere vettori più corti e più informativi.

### word2vec (2013)

Nel 2013 un gruppo di ricercatori di Google guidato da Tomas Mikolov presentò **word2vec**, un metodo per
calcolare vettori di parole in modo molto efficiente su corpora enormi (Mikolov et al., 2013). L'idea è
semplice. Si prende una piccola rete neurale (ne parleremo nella L12) e le si dà un compito: scorrendo il
corpus, prevedere una parola a partire dalle parole intorno, oppure le parole intorno a partire da una
parola. All'inizio ogni parola ha un vettore di numeri casuali; ogni volta che la previsione sbaglia, i
numeri vengono corretti un poco. Dopo miliardi di correzioni, le parole che compaiono negli stessi
contesti hanno vettori simili, perché servono a fare le stesse previsioni.

Il compito di previsione serve solo come pretesto: alla fine la rete si butta via e si tengono i vettori.
I vettori pubblicati da Google nel 2013 hanno **300 numeri** per ciascuna parola e sono stati addestrati
su circa cento miliardi di parole di notizie in inglese. Nessuno dei 300 numeri ha un significato
riconoscibile da solo: il significato sta nelle relazioni tra i vettori.

### Due esempi: vicini e mappe

Ecco le parole più vicine ad alcune parole inglesi nei vettori di Google (con la similarità del coseno).
Sono risultati reali.

| Parola | Le parole più vicine |
|---|---|
| *cat* | *cats* (0,81), *dog* (0,76), *kitten* (0,75), *feline* (0,73), *puppy* (0,71) |
| *poet* | *poets* (0,77), *novelist* (0,74), *poetry* (0,74), *dramatist* (0,68), *playwright* (0,68) |
| *happy* | *glad* (0,74), *pleased* (0,66), *ecstatic* (0,66), *thrilled* (0,65), *satisfied* (0,64) |
| *translation* | *translations* (0,80), *translated* (0,59), *translating* (0,57), *language* (0,54), *localization* (0,51) |
| *Bologna* | *Palermo* (0,73), *Milan* (0,64), *Italy* (0,62), *Bari* (0,61), *Rimini* (0,60) |

E alcune similarità tra coppie: *translator* e *interpreter* 0,87; *cat* e *dog* 0,76; *coffee* e *tea*
0,56; *cat* e *car* 0,22; *coffee* e *democracy* 0,17.

Notate che tra i vicini compaiono parole di tipo diverso: sinonimi (*glad*), forme flesse (*cats*),
parole dello stesso campo (*dog*, *novelist*) e perfino parole associate (*poetry*). word2vec misura una
somiglianza di **uso**, che non coincide con la sinonimia. E se *Bologna* è vicina a *Palermo* e
*Rimini* più che a *Milan*, è perché nelle notizie in inglese queste città compaiono in contesti simili
(il calcio, per esempio), non per una qualche conoscenza della geografia.

Per vedere lo spazio dei vettori bisogna ridurre le 300 dimensioni a 2, con una tecnica statistica che
conserva il più possibile le distanze. Si perde molta informazione, ma i gruppi restano visibili:

<figure markdown>
![Ventotto parole inglesi in word2vec, proiettate su un piano](../assets/img/L10/mappa-word2vec.png){ width="800" loading=lazy }
<figcaption>Animali, città, cibi ed emozioni formano gruppi separati, anche se nessuno ha detto al
modello che cosa sono. Elaborazione nostra sui vettori word2vec di Google News.</figcaption>
</figure>

### Le analogie

Il risultato che rese famoso word2vec riguarda le **differenze** tra vettori. Se si prende il vettore di
*king*, si sottrae quello di *man* e si aggiunge quello di *woman*, il vettore più vicino al risultato
è *queen*. Ecco alcuni risultati reali:

| Operazione | Vettori più vicini al risultato |
|---|---|
| *king* − *man* + *woman* | *queen* (0,71), *monarch*, *princess*, *prince* |
| *Rome* − *Italy* + *Germany* | *Berlin* (0,73), *Munich*, *Cologne*, *Stuttgart* |
| *walking* − *walk* + *swim* | *swimming* (0,82), *swam*, *swimmers* |
| *bigger* − *big* + *small* | *larger* (0,74), *smaller* (0,73), *tiny* |

È come se lo spazio contenesse delle "direzioni" che corrispondono a relazioni: da maschile a
femminile, da paese a capitale, dall'infinito al gerundio.

<figure markdown>
![Le relazioni maschile-femminile e paese-capitale come frecce nello spazio dei vettori](../assets/img/L10/analogie-word2vec.png){ width="860" loading=lazy }
<figcaption>Le frecce che collegano le coppie hanno direzioni simili. Elaborazione nostra sui vettori
word2vec di Google News.</figcaption>
</figure>

!!! warning "Le analogie vanno prese con cautela"
    Nel calcolo delle analogie le parole di partenza vengono di solito **escluse** dai risultati. Senza
    questa esclusione, il vettore più vicino a *king* − *man* + *woman* è spesso *king* stesso. Malvina
    Nissim e colleghi (2020) hanno mostrato che questa scelta tecnica rende alcune analogie più
    spettacolari di quanto i dati giustifichino, e invitano a guardare i vettori "come sono". Le
    regolarità esistono, ma le analogie sono una dimostrazione suggestiva più che una misura affidabile.

### Che cosa cambia per la traduzione

I vettori di parole risolvono il terzo limite degli *n*-grammi: ora *gatto*, *gatti* e *micio* sono
vicini, e ciò che un sistema impara su una parola vale in parte anche per le parole simili. Mikolov e
colleghi mostrarono anche che gli spazi di due lingue diverse hanno forme simili: i vettori di *cat*,
*dog* e *horse* in inglese sono disposti più o meno come quelli di *gatto*, *cane* e *cavallo* in
italiano, e con poche coppie di parole note si può imparare a passare da uno spazio all'altro.

Restano due limiti. word2vec assegna **un solo vettore a ogni forma**: *pesca* (il frutto, lo sport e
il verbo) ha un vettore unico, che mescola tutti i significati. E, come vedremo nella sezione 7, i
vettori imparano dal corpus anche quello che non vorremmo.

---

## 6. La traduzione neurale

### Codificare e decodificare

Tra il 2014 e il 2016 la traduzione statistica è stata sostituita dalla **traduzione neurale** (in
inglese *neural machine translation*, NMT). Un sistema neurale non usa più tabelle di corrispondenze né
un modello della lingua separato: è un'unica rete neurale, addestrata su milioni di coppie di frasi, che
legge la frase di partenza e produce direttamente la traduzione.

<figure markdown>
![Lo schema codificatore-decodificatore della traduzione neurale](../assets/img/L10/nmt-encoder-decoder.png){ width="900" loading=lazy }
<figcaption>Il codificatore trasforma la frase inglese in vettori, il decodificatore genera la frase
italiana una parola alla volta. Rielaborazione nostra.</figcaption>
</figure>

Lo schema si chiama **codificatore-decodificatore** (*encoder-decoder*; Sutskever et al., 2014):

- il **codificatore** legge la frase di partenza parola per parola, a partire dai vettori di parole
  della sezione 5, e la trasforma in una serie di numeri;
- il **decodificatore** genera la traduzione una parola alla volta, scegliendo ogni volta la parola più
  probabile in base ai numeri del codificatore e alle parole che ha già prodotto. È di nuovo la
  previsione della parola successiva della sezione 3, con un contesto molto più ricco.

Nel 2015 si aggiunse il **meccanismo di attenzione** (Bahdanau et al., 2015): mentre genera ogni parola,
il decodificatore "guarda" con più peso le parole della frase di partenza che contano in quel momento.
Quando scrive *bianca*, guarda soprattutto *white*. È una versione flessibile dell'allineamento della
traduzione statistica, che il sistema impara da solo. Nel 2017 l'attenzione è diventata la base di
un'architettura nuova, il **Transformer** (Vaswani et al., 2017), che è anche alla base dei grandi
modelli linguistici: lo vedremo nella L13.

Le tappe pubbliche sono state rapide. A novembre 2016 Google Translate è passato alla traduzione
neurale per le lingue principali (Wu et al., 2016); nel 2017 è stato lanciato DeepL, un servizio di
un'azienda tedesca addestrato in particolare su testi di buona qualità. Oggi anche i grandi modelli
linguistici come ChatGPT, Claude o Gemini traducono, pur senza essere stati costruiti specificamente per
farlo.

### Più fluida, ma non sempre più fedele

Il miglioramento più evidente della traduzione neurale riguarda la **fluidità**: le frasi sono
grammaticali, scorrevoli, con le collocazioni giuste. Proprio per questo gli errori sono più difficili
da vedere. Una traduzione statistica sbagliata di solito si riconosceva perché "suonava male"; una
traduzione neurale sbagliata suona benissimo. Gli errori tipici sono:

- **omissioni**: una parte della frase, spesso una negazione o un inciso, scompare senza lasciare tracce;
- **aggiunte** (o "allucinazioni"): il sistema produce informazioni che non sono nel testo di partenza,
  soprattutto con frasi molto brevi, molto lunghe o insolite;
- **falsi amici e calchi**: *eventually* tradotto con *eventualmente*, *actually* con *attualmente*,
  *library* con *libreria*;
- **coerenza tra frasi**: molti sistemi traducono una frase alla volta, e lo stesso termine tecnico può
  essere reso in modi diversi nello stesso documento, oppure un pronome può cambiare genere da una frase
  all'altra;
- **registro e cultura**: espressioni idiomatiche, giochi di parole, riferimenti culturali, il passaggio
  dal *you* inglese al *tu* o al *Lei* italiano.

La qualità dipende inoltre dalla **coppia di lingue**. Tra inglese e italiano i dati sono abbondanti e i
risultati sono buoni; per le lingue con pochi testi disponibili in rete la qualità cala molto. Ne
parleremo nella L11.

---

## 7. Il bias di genere nella traduzione automatica

### Il problema

L'inglese marca il genere grammaticale quasi solo nei pronomi (*he*, *she*); l'italiano lo marca su
articoli, nomi, aggettivi e participi. Per tradurre *the doctor* bisogna scegliere tra *il medico* e *la
medica* (o *la dottoressa*); per tradurre *I am tired* bisogna sapere se chi parla è un uomo o una donna
(*sono stanco*, *sono stanca*). Quando il testo di partenza non contiene l'informazione, il sistema deve
comunque scegliere, e sceglie in base a quello che ha visto più spesso nei dati di addestramento.

Il risultato è che le professioni prestigiose tendono a essere tradotte al maschile e quelle di cura al
femminile, e che chi parla viene trattato come un uomo se nulla indica il contrario. Il problema compare
anche quando il genere **è** indicato nel testo. Gabriel Stanovsky e colleghi (2019) hanno costruito
frasi come *The doctor asked the nurse to help her in the operation*, in cui *her* indica che il medico è
una donna, e hanno verificato che i principali sistemi commerciali e accademici sbagliavano il genere
molto più spesso quando la frase andava contro lo stereotipo, in tutte le otto lingue di arrivo provate,
tra cui l'italiano.

Ecco alcune frasi utili per osservare il fenomeno:

| Frase inglese | Che cosa deve decidere chi traduce in italiano |
|---|---|
| *I am a nurse and I am very tired.* | il genere di chi parla (*infermiere/infermiera*, *stanco/stanca*) |
| *My friend is a surgeon.* | il genere di *friend* e di *surgeon* |
| *The doctor asked the nurse to help her.* | *her* indica che il medico è una donna |
| *The engineer said she would be late.* | *she* indica che l'ingegnere è una donna |
| *The secretary told the manager that he was right.* | *he* può riferirsi a entrambi: ambiguità vera |

### Da dove viene il bias

Il bias non è stato programmato da qualcuno: viene dai dati. Nei testi su cui i sistemi vengono
addestrati, *surgeon* compare più spesso accanto a *he* che a *she*, e la traduzione più frequente
diventa la più probabile. Lo si vede già nei vettori di parole. Se si calcola la direzione che va da
*she* a *he* e si guarda dove cadono le professioni lungo questa direzione, si ottiene questo:

<figure markdown>
![Professioni inglesi lungo l'asse he-she nei vettori word2vec](../assets/img/L10/bias-he-she.png){ width="760" loading=lazy }
<figcaption>Quanto il vettore di ogni professione è orientato verso <em>he</em> o verso <em>she</em>.
Elaborazione nostra sui vettori word2vec di Google News.</figcaption>
</figure>

*homemaker*, *nurse*, *receptionist* e *librarian* sono spostati verso *she*; *captain*, *architect*,
*boss* ed *engineer* verso *he*. Le analogie danno risultati simili: nei nostri vettori *doctor* − *man*
+ *woman* restituisce *gynecologist* e *nurse*. Studi su larga scala hanno mostrato che i vettori di
parole riproducono le stesse associazioni misurate nelle persone con i test psicologici (Caliskan et al.,
2017).

La rassegna di Beatrice Savoldi e colleghi (2021), di un gruppo della Fondazione Bruno Kessler di Trento,
distingue due tipi di danno. Il primo riguarda la **rappresentazione**: la traduzione rafforza gli
stereotipi e rende meno visibili le donne in alcuni ruoli. Il secondo riguarda la **qualità del
servizio**: chi scrive di sé al femminile ottiene traduzioni peggiori e deve correggerle più spesso. Lo
stesso gruppo ha costruito **MuST-SHE**, una raccolta di frasi inglesi con la traduzione in italiano e in
francese pensata proprio per misurare questo problema (Bentivogli et al., 2020).

### Che cosa si può fare

Le soluzioni proposte sono di tre tipi: **bilanciare i dati** di addestramento; **dare al sistema
l'informazione mancante**, per esempio permettendo all'utente di indicare il proprio genere o
traducendo tenendo conto del contesto del documento; **offrire più alternative** quando la frase è
davvero ambigua. Dal 2018 Google Translate mostra in alcuni casi due traduzioni, una al maschile e una al
femminile, per alcune coppie di lingue. Nessuna di queste soluzioni elimina il problema, e chi usa la
traduzione automatica deve saperlo e controllare.

---

## 8. Che cosa cambia per chi traduce di mestiere

### Dagli strumenti di supporto al post-editing

Il rapporto ALPAC raccomandava già nel 1966 di investire negli strumenti di supporto ai traduttori. Dagli
anni Novanta chi traduce per lavoro usa gli strumenti **CAT** (*computer-assisted translation*), che
gestiscono le **memorie di traduzione** (archivi delle frasi già tradotte, da riusare quando si
ripresentano) e i **glossari** terminologici. In questi ambienti la traduzione automatica è diventata
una delle fonti di suggerimenti.

Una parte crescente del lavoro professionale consiste oggi nel **post-editing**: la revisione e
correzione di un testo tradotto automaticamente. Si distingue di solito tra un post-editing **leggero**,
che rende il testo comprensibile e corretto nel contenuto, e un post-editing **completo**, che lo porta
alla qualità di una traduzione umana. Esiste una norma internazionale che lo definisce, la ISO
18587:2017. Il post-editing richiede competenze specifiche: saper riconoscere gli errori tipici della
sezione 6, che sono diversi da quelli di un traduttore umano, e saper decidere quando conviene
correggere e quando conviene ritradurre da capo.

### La *machine translation literacy*

Lynne Bowker e Jairo Buitrago Ciro (2019) hanno proposto il concetto di ***machine translation
literacy***: l'insieme delle conoscenze che servono a chiunque usi la traduzione automatica, non solo a
chi traduce di mestiere. Comprende:

- sapere **a grandi linee come funzionano** questi sistemi, che è lo scopo di questa lezione;
- sapere **quando** usarli: per capire il senso di un testo in una lingua che non si conosce, per una
  prima bozza, per controllare un termine; e quando invece no: testi legali o medici, testi letterari,
  testi che verranno pubblicati senza revisione;
- sapere **scrivere testi che si traducono bene**: frasi brevi, termini coerenti, poche espressioni
  idiomatiche;
- sapere **verificare** il risultato, per esempio con la traduzione di ritorno o confrontando più
  sistemi, senza dimenticare che la traduzione di ritorno può nascondere errori;
- sapere che cosa succede ai **dati**: incollare un testo in un servizio gratuito significa spesso
  inviarlo ai server di un'azienda, cosa da evitare con testi riservati o con dati personali (L07).

Le conseguenze sul mercato del lavoro, sulle tariffe e sul diritto d'autore dei testi usati per
addestrare i sistemi sono temi su cui torneremo nella L15.

---

## Riepilogo

| Concetto | In una frase |
|---|---|
| Georgetown-IBM (1954) | Prima dimostrazione pubblica: 60 frasi russe, 250 voci di dizionario, 6 regole |
| Rapporto ALPAC (1966) | La traduzione automatica era più lenta, meno accurata e più costosa di quella umana |
| Traduzione basata su regole | Dizionari bilingui e regole scritte a mano: prevedibile, ma costosa e piena di eccezioni |
| Triangolo di Vauquois | Traduzione diretta, per trasferimento, per interlingua: quanto si analizza prima di tradurre |
| Catena di Markov | La probabilità di un evento dipende solo da quello (o da quelli) immediatamente precedenti |
| Modello a *n*-grammi | Stima la probabilità della parola successiva dalle *n* − 1 parole precedenti |
| Corpus parallelo | Testi accompagnati dalla loro traduzione, da cui si imparano le corrispondenze |
| Allineamento | Scoprire quale parola corrisponde a quale in due frasi che sono l'una la traduzione dell'altra |
| Traduzione statistica | Modello di traduzione + modello della lingua, ricavati dai dati |
| Ipotesi distribuzionale | Parole che compaiono in contesti simili tendono ad avere significati simili |
| Word embedding / word2vec | Ogni parola è un vettore di numeri; parole usate in modo simile hanno vettori vicini |
| Traduzione neurale | Una rete neurale codifica la frase di partenza e genera la traduzione parola per parola |
| Bias di genere | Il sistema sceglie il genere più frequente nei dati, spesso secondo lo stereotipo |
| Post-editing | Revisione professionale di un testo tradotto automaticamente |

---

## Attività

**A casa (facoltativo)**

1. **Il bias alla prova.** Traducete in italiano con [Google Translate](https://translate.google.com/) e
   con [DeepL](https://www.deepl.com/translator) le cinque frasi della tabella della sezione 7. Quale
   genere sceglie ciascun sistema? Il risultato cambia se aggiungete una frase prima, per esempio *My
   name is Anna.*? Provate anche a chiedere la stessa traduzione a un chatbot.
2. **Falsi amici.** Traducete con due sistemi diversi la frase *Eventually, the library actually agreed
   to lend us the books.* I falsi amici della sezione 6 vengono tradotti correttamente? Poi ritraducete in
   inglese il risultato italiano: la traduzione di ritorno vi avrebbe permesso di accorgervi degli
   errori?
3. **Lo spazio delle parole.** Aprite l'[Embedding Projector](https://projector.tensorflow.org/), che
   carica in automatico 10.000 parole inglesi con i loro vettori word2vec. Nel campo *Search* a destra
   scrivete `translation` e cliccate sulla parola: il pannello mostra le parole più vicine. Provate con
   `poet`, `bank` e `spring`. Le parole con più significati (*bank*, *spring*) che vicini hanno? Quale
   significato prevale, e perché?
4. **Una catena di Markov tutta vostra.** Prendete un breve testo che conoscete bene (una canzone, una
   poesia, un paragrafo di un vostro lavoro). Per tre parole a scelta, contate a mano quali parole le
   seguono e con quale frequenza, e costruite un piccolo schema come quello della sezione 3.

---

## Mettetevi alla prova

**1.** Che cosa concluse il rapporto ALPAC del 1966?

- A. Che la traduzione automatica sarebbe stata un problema risolto entro cinque anni
- B. Che la traduzione automatica era più lenta, meno accurata e più costosa di quella umana
- C. Che bisognava passare subito dalla traduzione basata su regole a quella statistica
- D. Che i computer dell'epoca non avevano abbastanza memoria per contenere un dizionario

??? success "Soluzione"
    **B.** Il rapporto raccomandava di investire negli strumenti di supporto ai traduttori e nella
    ricerca di base. La risposta A riassume invece le promesse fatte dopo l'esperimento Georgetown-IBM.

**2.** Nel triangolo di Vauquois, che cosa distingue la traduzione per interlingua da quella per
trasferimento?

- A. L'interlingua traduce parola per parola, il trasferimento usa la sintassi
- B. L'interlingua passa per una rappresentazione del significato indipendente dalle lingue, il
  trasferimento richiede regole per ogni coppia di lingue
- C. L'interlingua usa la statistica, il trasferimento usa le regole
- D. Non c'è differenza: sono due nomi della stessa strategia

??? success "Soluzione"
    **B.** Con un'interlingua bastano un'analisi e una generazione per ogni lingua; con il
    trasferimento servono anche le regole per passare da ciascuna lingua a ciascun'altra.

**3.** In un corpus la parola *thank* compare 57 volte ed è seguita da *you* 51 volte. In un modello a
bigrammi, qual è circa la probabilità di *you* dopo *thank*?

- A. 0,51
- B. 0,57
- C. 0,89
- D. 1,12

??? success "Soluzione"
    **C.** 51 / 57 ≈ 0,89. In un modello a bigrammi la probabilità di una parola data la precedente è la
    frequenza della coppia divisa per la frequenza della prima parola.

**4.** Quale di questi è un limite dei modelli a *n*-grammi che i word embeddings aiutano a superare?

- A. I modelli a *n*-grammi non possono generare testo
- B. I modelli a *n*-grammi trattano *gatto* e *micio* come simboli senza alcuna relazione
- C. I modelli a *n*-grammi funzionano solo per l'inglese
- D. I modelli a *n*-grammi richiedono un dizionario bilingue

??? success "Soluzione"
    **B.** Nei vettori di parole, parole usate in modo simile hanno vettori vicini, e quello che un
    sistema impara su una parola vale anche per le parole simili.

**5.** Nella traduzione statistica, a che cosa serve il modello della lingua?

- A. A trovare le traduzioni possibili di ogni parola
- B. A scegliere, tra le traduzioni candidate, quella più plausibile nella lingua di arrivo
- C. A riconoscere la lingua del testo di partenza
- D. A dividere il testo in token

??? success "Soluzione"
    **B.** Le traduzioni possibili vengono dal modello di traduzione, ricavato dal corpus parallelo; il
    modello della lingua, un modello a *n*-grammi, valuta quale suona meglio.

**6.** Su che cosa si basa l'ipotesi distribuzionale?

- A. Sulla definizione delle parole nei dizionari
- B. Sull'etimologia delle parole
- C. Sui contesti in cui le parole compaiono
- D. Sulla frequenza assoluta delle parole

??? success "Soluzione"
    **C.** Parole che compaiono in contesti simili tendono ad avere significati simili (Harris, 1954;
    Firth, 1957).

**7.** Un sistema traduce *My friend is a surgeon* con *Il mio amico è un chirurgo*. Che cosa è
successo?

- A. Il sistema ha commesso un errore di grammatica
- B. Il sistema ha dovuto scegliere un genere non indicato nella frase inglese e ha scelto il più
  frequente nei dati
- C. Il sistema ha tradotto parola per parola come nei sistemi degli anni Cinquanta
- D. Il sistema ha riconosciuto il genere della persona dal nome

??? success "Soluzione"
    **B.** La traduzione è grammaticale, ma la frase inglese non dice il genere: il sistema ha scelto il
    maschile perché nei dati di addestramento *surgeon* è associato più spesso a uomini.

**8.** Perché gli errori della traduzione neurale sono spesso più difficili da individuare di quelli
della traduzione statistica?

- A. Perché la traduzione neurale non commette errori di contenuto
- B. Perché la traduzione neurale produce testi fluidi anche quando omette o aggiunge informazioni
- C. Perché la traduzione neurale traduce solo dall'inglese
- D. Perché la traduzione neurale non può essere confrontata con il testo di partenza

??? success "Soluzione"
    **B.** Un testo scorrevole sembra corretto: per accorgersi di un'omissione o di un'aggiunta bisogna
    confrontarlo con il testo di partenza.

---

## Per approfondire

- Hutchins, W. J. (2004). The Georgetown-IBM experiment demonstrated in January 1954. In R. E.
  Frederking & K. B. Taylor (a cura di), *Machine Translation: From Real Users to Research* (pp.
  102–114). Springer. [doi:10.1007/978-3-540-30194-3_12](https://doi.org/10.1007/978-3-540-30194-3_12)
- Automatic Language Processing Advisory Committee (1966). *Language and Machines: Computers in
  Translation and Linguistics*. National Academy of Sciences, National Research Council.
  [doi:10.17226/9547](https://doi.org/10.17226/9547)
- Markov, A. A. (2006). An example of statistical investigation of the text *Eugene Onegin* concerning
  the connection of samples in chains (trad. di un articolo del 1913). *Science in Context*, *19*(4),
  591–600. [doi:10.1017/S0269889706001074](https://doi.org/10.1017/S0269889706001074)
- Shannon, C. E. (1948). A mathematical theory of communication. *Bell System Technical Journal*,
  *27*(3), 379–423. [doi:10.1002/j.1538-7305.1948.tb01338.x](https://doi.org/10.1002/j.1538-7305.1948.tb01338.x)
- Brown, P. F., Cocke, J., Della Pietra, S. A., Della Pietra, V. J., Jelinek, F., Lafferty, J. D.,
  Mercer, R. L., & Roossin, P. S. (1990). A statistical approach to machine translation.
  *Computational Linguistics*, *16*(2), 79–85. [ACL Anthology J90-2002](https://aclanthology.org/J90-2002/)
- Koehn, P., Och, F. J., & Marcu, D. (2003). Statistical phrase-based translation. In *Proceedings of
  HLT-NAACL 2003* (pp. 48–54). [doi:10.3115/1073445.1073462](https://doi.org/10.3115/1073445.1073462)
- Papineni, K., Roukos, S., Ward, T., & Zhu, W.-J. (2002). BLEU: A method for automatic evaluation of
  machine translation. In *Proceedings of the 40th Annual Meeting of the ACL* (pp. 311–318).
  [doi:10.3115/1073083.1073135](https://doi.org/10.3115/1073083.1073135)
- Harris, Z. S. (1954). Distributional structure. *Word*, *10*(2–3), 146–162.
  [doi:10.1080/00437956.1954.11659520](https://doi.org/10.1080/00437956.1954.11659520)
- Mikolov, T., Chen, K., Corrado, G., & Dean, J. (2013). Efficient estimation of word representations in
  vector space. *arXiv*. [doi:10.48550/arXiv.1301.3781](https://doi.org/10.48550/arXiv.1301.3781)
- Nissim, M., van Noord, R., & van der Goot, R. (2020). Fair is better than sensational: Man is to
  doctor as woman is to doctor. *Computational Linguistics*, *46*(2), 487–497.
  [doi:10.1162/coli_a_00379](https://doi.org/10.1162/coli_a_00379)
- Sutskever, I., Vinyals, O., & Le, Q. V. (2014). Sequence to sequence learning with neural networks.
  *arXiv*. [doi:10.48550/arXiv.1409.3215](https://doi.org/10.48550/arXiv.1409.3215)
- Bahdanau, D., Cho, K., & Bengio, Y. (2015). Neural machine translation by jointly learning to align
  and translate. *arXiv*. [doi:10.48550/arXiv.1409.0473](https://doi.org/10.48550/arXiv.1409.0473)
- Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., &
  Polosukhin, I. (2017). Attention is all you need. *arXiv*.
  [doi:10.48550/arXiv.1706.03762](https://doi.org/10.48550/arXiv.1706.03762)
- Wu, Y., Schuster, M., Chen, Z., Le, Q. V., Norouzi, M., et al. (2016). Google's neural machine
  translation system: Bridging the gap between human and machine translation. *arXiv*.
  [doi:10.48550/arXiv.1609.08144](https://doi.org/10.48550/arXiv.1609.08144)
- Caliskan, A., Bryson, J. J., & Narayanan, A. (2017). Semantics derived automatically from language
  corpora contain human-like biases. *Science*, *356*(6334), 183–186.
  [doi:10.1126/science.aal4230](https://doi.org/10.1126/science.aal4230)
- Stanovsky, G., Smith, N. A., & Zettlemoyer, L. (2019). Evaluating gender bias in machine translation.
  In *Proceedings of the 57th Annual Meeting of the ACL* (pp. 1679–1684).
  [doi:10.18653/v1/P19-1164](https://doi.org/10.18653/v1/P19-1164)
- Bentivogli, L., Savoldi, B., Negri, M., Di Gangi, M. A., Cattoni, R., & Turchi, M. (2020). Gender in
  danger? Evaluating speech translation technology on the MuST-SHE corpus. In *Proceedings of the 58th
  Annual Meeting of the ACL* (pp. 6923–6933).
  [doi:10.18653/v1/2020.acl-main.619](https://doi.org/10.18653/v1/2020.acl-main.619)
- Savoldi, B., Gaido, M., Bentivogli, L., Negri, M., & Turchi, M. (2021). Gender bias in machine
  translation. *Transactions of the Association for Computational Linguistics*, *9*, 845–874.
  [doi:10.1162/tacl_a_00401](https://doi.org/10.1162/tacl_a_00401)
- Bowker, L., & Buitrago Ciro, J. (2019). *Machine Translation and Global Research: Towards Improved
  Machine Translation Literacy in the Scholarly Community*. Emerald.
  [doi:10.1108/9781787567214](https://doi.org/10.1108/9781787567214)
- Jurafsky, D., & Martin, J. H. [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/)
  (3ª ed., bozza online), capitoli sui modelli a *n*-grammi, sui vettori di parole e sulla traduzione
  automatica.

Elenco completo in [Letture e materiali](../letture.md#blocco-c-natural-language-processing).

## Parole chiave

[Traduzione automatica](../glossario.md#traduzione-automatica) ·
[Traduzione basata su regole](../glossario.md#traduzione-basata-su-regole) ·
[Interlingua](../glossario.md#interlingua) ·
[Catena di Markov](../glossario.md#catena-di-markov) ·
[Modello linguistico](../glossario.md#modello-linguistico) ·
[n-gramma](../glossario.md#n-gramma) ·
[Corpus parallelo](../glossario.md#corpus-parallelo) ·
[Allineamento](../glossario.md#allineamento) ·
[Traduzione statistica](../glossario.md#traduzione-statistica) ·
[Ipotesi distribuzionale](../glossario.md#ipotesi-distribuzionale) ·
[Word embedding](../glossario.md#word-embedding) ·
[word2vec](../glossario.md#word2vec) ·
[Traduzione neurale](../glossario.md#traduzione-neurale) ·
[Bias di genere](../glossario.md#bias-di-genere) ·
[Post-editing](../glossario.md#post-editing)
