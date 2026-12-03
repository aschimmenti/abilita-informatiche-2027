# L11 · Natural Language Processing nella pratica

<p class="meta">Online · 2 ore · Blocco C — Natural Language Processing</p>

!!! abstract "In sintesi"
    Nelle due lezioni precedenti abbiamo visto come una macchina trasforma un testo in dati e come
    traduce. In questa lezione mettiamo le mani su alcuni dei compiti di NLP più usati nella ricerca
    umanistica e sociale. Il **riconoscimento delle entità** trova nel testo i nomi di persone, luoghi e
    organizzazioni. Il **collegamento a una base di conoscenza** li associa a un identificativo, per
    esempio su Wikidata. L'**analisi del sentiment** stima se una frase esprime un giudizio positivo o
    negativo. Le **parti del discorso**, che conosciamo dalla L09, diventano un mattone per altre analisi,
    e il ***topic modelling*** cerca gruppi di parole che ricorrono insieme in una raccolta di documenti.
    Per provare tutto questo usiamo il **Laboratorio NLP** del corso, una pagina che funziona nel browser
    senza iscrizioni, e Voyant Tools. Il filo che tiene insieme la lezione è una domanda: quanto ci si può
    fidare di un'etichetta assegnata da una macchina, e come si controlla?

<div class="slides-embed">
  <iframe src="../../slides/L11.html" title="Slide della lezione 11" loading="lazy" allowfullscreen></iframe>
</div>
<p class="slides-links">
  <a class="md-button" href="../../slides/L11.html" target="_blank" rel="noopener">Slide a schermo intero</a>
  <a class="md-button" href="../../slides/L11.pdf" target="_blank" rel="noopener">Slide in PDF</a>
  <a class="md-button md-button--primary" href="../../laboratorio-nlp/" target="_blank" rel="noopener">Apri il Laboratorio NLP</a>
</p>

## Obiettivi

Alla fine della lezione saprete:

- riconoscere in un compito di NLP una **classificazione** (di un testo o di ogni sua parola), un
  **collegamento** o un **raggruppamento**;
- spiegare come si costruisce e si valuta un sistema: **dati annotati**, ***gold standard***,
  **precisione** e **richiamo**;
- leggere l'output di un sistema di **riconoscimento delle entità** e lo **schema BIO**, e riconoscere i
  casi in cui sbaglia;
- descrivere le due fasi del **collegamento delle entità** (*entity linking*): la ricerca dei candidati e
  la disambiguazione;
- distinguere l'analisi del **sentiment** basata su un **lessico** da quella basata su un modello
  addestrato, e indicare perché entrambe faticano con la negazione e l'ironia;
- spiegare a grandi linee che cosa produce un ***topic model*** e quali scelte ne influenzano il risultato;
- usare il **Laboratorio NLP** e **Voyant Tools** su un vostro testo e controllare a campione i
  risultati.

!!! info "Gli strumenti che usiamo"
    Il [**Laboratorio NLP**](../laboratorio-nlp/index.html) è una pagina di questo sito. Riconosce le entità e
    analizza il sentiment con due modelli che girano **sul vostro computer**, dentro il browser; per le
    parti del discorso usa il servizio **UDPipe** dell'Università Carlo di Praga, lo stesso della L09; per
    il collegamento interroga **Wikidata**. Non serve registrarsi. La prima volta il browser scarica i
    modelli (circa 180 MB per le entità e 135 MB per il sentiment), poi li tiene in memoria: conviene
    aprirlo con una buona connessione. Per il *topic modelling* usiamo [**Voyant
    Tools**](https://voyant-tools.org/), già visto nella L09.

    Per confronto, alcuni esempi della lezione riportano l'output di un secondo sistema, il modello
    italiano `it_core_news_lg` (versione 3.8) della libreria **spaCy**, che abbiamo fatto girare noi.

---

## 1. Che cosa vuol dire "fare NLP" su un testo

### Quattro operazioni di base

Dietro nomi molto diversi si nasconde spesso la stessa operazione. Quasi tutti i compiti di questa
lezione si possono ricondurre a una di queste quattro:

| Operazione | Che cosa riceve | Che cosa restituisce | Esempi |
|---|---|---|---|
| **Classificare un testo** | una frase, una recensione, un documento | un'etichetta per tutto il testo | sentiment, riconoscimento della lingua, filtro antispam |
| **Etichettare ogni parola** | una sequenza di *token* | un'etichetta per ciascun *token* | parti del discorso (L09), riconoscimento delle entità |
| **Collegare** | un nome trovato nel testo | un identificativo in una base di conoscenza | collegamento a Wikidata |
| **Raggruppare** | una raccolta di documenti | gruppi di parole o di documenti simili | *topic modelling* |

Le prime tre operazioni hanno una **risposta giusta** decisa in anticipo da qualcuno: il sistema impara da
esempi già etichettati (si parla di apprendimento **supervisionato**, ne riparleremo nella L12). La quarta
no: il sistema cerca da solo delle regolarità nei dati, e tocca a noi decidere che cosa significano.

### Come nasce un sistema di NLP

Un sistema che etichetta testi si costruisce quasi sempre in tre passaggi.

1. **Annotare.** Alcune persone etichettano a mano un insieme di testi seguendo delle linee guida: questa
   parola è un nome di persona, questa frase è negativa. L'insieme annotato con cura si chiama ***gold
   standard***. Quando le annotazioni sono prodotte in modo automatico o semiautomatico e poi controllate
   solo in parte si parla invece di ***silver standard***.
2. **Addestrare.** Un modello impara dagli esempi annotati a riprodurre le etichette. Oggi i modelli più
   usati sono reti neurali come BERT (Devlin et al., 2019), che partono da una conoscenza generale della
   lingua e vengono poi specializzate su un compito.
3. **Valutare.** Si confrontano le etichette del sistema con quelle del *gold standard*, su testi che il
   sistema non ha visto durante l'addestramento.

La conseguenza più importante per chi usa questi strumenti è che **un sistema funziona bene sui testi
simili a quelli su cui è stato addestrato**. Un riconoscitore di entità addestrato su articoli di
giornale vede soprattutto politici, città e aziende; su una novella di Verga o su una lettera del
Seicento incontrerà nomi, grafie e strutture che non conosce.

### Precisione e richiamo

Per valutare un sistema che trova qualcosa (entità, frasi negative, parole di un certo tipo) si usano due
misure. Immaginiamo un testo con **10 nomi di persona** e un sistema che ne segnala **8**, di cui **6
corretti** e 2 sbagliati.

- La **precisione** risponde alla domanda: di quello che il sistema ha trovato, quanto è giusto?
  Qui 6 su 8, cioè **75%**.
- Il **richiamo** (*recall*) risponde a un'altra domanda: di quello che c'era da trovare, quanto ha
  trovato? Qui 6 su 10, cioè **60%**.

Le due misure tirano in direzioni opposte. Un sistema prudente, che segnala solo i casi sicuri, ha alta
precisione e basso richiamo; un sistema generoso fa il contrario. La **F1** è un'unica cifra che le
combina (è la loro media armonica: qui circa 67%). Quando leggete che un modello ha "F1 = 90%", ricordate
sempre di chiedervi **su quali testi** è stata misurata.

!!! tip "La valutazione che potete fare voi"
    Non serve un *gold standard* di migliaia di frasi per sapere se uno strumento funziona sui vostri
    testi. Prendete un campione (per esempio 50 frasi scelte a caso), controllate a mano l'output e
    contate: quante entità trovate sono giuste, quante ne mancano. Avrete una stima grossolana ma onesta
    di precisione e richiamo **sul vostro materiale**, che è l'unica che conta per la vostra ricerca.

---

## 2. Riconoscere le entità

### Che cos'è un'entità

Il **riconoscimento delle entità** (*Named Entity Recognition*, NER) individua nel testo le espressioni che
nominano qualcosa di specifico e le classifica in tipi. Le categorie più comuni sono tre:

- **PER**, persone: *Umberto Eco*, *Geppetto*;
- **LOC**, luoghi: *Alessandria*, *New York*;
- **ORG**, organizzazioni: *Università di Bologna*, *Columbia University*.

Molti sistemi aggiungono **MISC** (altro: opere, eventi, prodotti) e alcuni riconoscono anche date, cifre
e quantità. Le categorie non sono un dato di natura: le decide chi scrive le linee guida di annotazione, e
una ricerca storica potrebbe aver bisogno di tipi che nessun sistema generico conosce, come *nave*,
*monastero* o *carica pubblica*.

### Lo schema BIO

Il NER è un compito di **etichettatura di ogni parola**, come il *PoS tagging* della L09. Per indicare dove
inizia e dove finisce un'entità di più parole si usa lo **schema BIO**: **B** (*begin*) marca la prima
parola di un'entità, **I** (*inside*) le parole successive della stessa entità, **O** (*outside*) tutto il
resto.

![Lo schema BIO applicato a una frase](https://raw.githubusercontent.com/aschimmenti/abilita-informatiche-2027/main/docs/assets/img/L11/ner-bio.png)

Grazie alla distinzione tra B e I, due entità vicine dello stesso tipo restano separate: in *ho visto
Mario Luigi* un sistema può segnare *Mario* B-PER e *Luigi* B-PER (due persone) oppure *Mario* B-PER e
*Luigi* I-PER (una persona sola). Nel Laboratorio NLP le etichette BIO restano nascoste: la pagina le usa
per ricomporre le entità e vi mostra direttamente i nomi evidenziati.

### Perché è difficile

Abbiamo fatto girare il modello italiano di spaCy su alcune frasi scelte apposta. Ecco l'output, così come
esce dal sistema:

| Frase | Entità trovate da spaCy (`it_core_news_lg`) |
|---|---|
| La Fiorentina ha battuto la Roma per due a uno. Firenze festeggia fino a tarda notte. | *Fiorentina* ORG · *Roma* ORG · *Firenze* LOC |
| Paris Hilton è arrivata ieri sera a Parigi. | *Paris Hilton* PER · *Parigi* LOC |
| Washington firmò il trattato a Washington. | *Washington* LOC · *Washington* LOC |
| Giorgio ha comprato una Ferrari rossa a Maranello. | *Giorgio* PER · *Ferrari* ORG · *Maranello* LOC |
| Il Mulino ha pubblicato un nuovo libro sul mulino di Pinocchio. | *Mulino* LOC · *Pinocchio* MISC |
| Pinocchio entrò nel paese delle api industriose e vide la Fata dai capelli turchini. | *Pinocchio* MISC · *Fata dai capelli turchini* MISC |

Alcune risposte sono notevoli: *Roma* riconosciuta come squadra e non come città, *Paris Hilton* separata
da *Parigi*. Altre mostrano i problemi tipici del NER.

- **Lo stesso nome, tipi diversi.** Il primo *Washington* è una persona, il secondo un luogo. Il sistema
  li classifica allo stesso modo, perché il nome da solo pesa più del contesto.
- **La metonimia.** *Firenze festeggia* parla degli abitanti, *la Ferrari* può essere un'automobile o
  un'azienda. Spesso anche le linee guida di annotazione devono scegliere una convenzione.
- **I confini.** *Il Mulino* è una casa editrice: il sistema la riconosce come entità, ma la classifica
  come luogo e lascia fuori l'articolo, che fa parte del nome. Nel testo di prova del Laboratorio, spaCy
  riconosce anche *Il nome della rosa* (MISC), un titolo che molti sistemi spezzano o ignorano.
- **I personaggi.** Per spaCy *Pinocchio* non è una persona ma "altro". Il modello è stato addestrato su
  WikiNER, un corpus costruito automaticamente da Wikipedia (Nothman et al., 2013), dove *Pinocchio* è
  soprattutto il titolo di un libro e di molti film. Quello che il sistema sa del mondo viene dai suoi
  dati di addestramento.

!!! example "Per provare"
    Aprite il [Laboratorio NLP](../laboratorio-nlp/index.html), cliccate sull'esempio **Ambiguità** e poi su
    **Trova le entità**. Il modello del Laboratorio è diverso da spaCy: è una rete BERT multilingue
    addestrata, per l'italiano, su I-CAB (Magnini et al., 2006), un corpus di notizie, e conosce solo PER,
    LOC e ORG. Confrontate le sue risposte con la tabella qui sopra: dove sono d'accordo i due sistemi? Dove
    sbagliano tutti e due? Passate il mouse sulle entità per vedere quanto è "sicuro" il modello.

### Testi diversi, prestazioni diverse

I sistemi di NER danno il meglio sulle notizie contemporanee e peggiorano molto sui testi storici: grafie
antiche, errori di OCR, nomi di persone e luoghi che non esistono più, modi diversi di riferirsi alle
persone (*il Signor Conte*, *S. E. il Ministro*). Una rassegna di Ehrmann e colleghi (2023) documenta
questo calo in molte lingue e indica come affrontarlo.

!!! note "Un caso italiano: ENEIDE"
    **ENEIDE** (*Extracting Named Entities from Italian Digital Editions*) è un dataset pubblicato nel 2026
    da un gruppo di ricercatori italiani (Santini et al., 2026). I testi vengono da due **edizioni digitali
    scientifiche**: il *Digital Zibaldone* di Giacomo Leopardi, che abbiamo incontrato nella L01, e *Aldo
    Moro Digitale*, l'opera completa dello statista. Insieme coprono circa due secoli di italiano. I curatori
    delle edizioni avevano già marcato a mano persone, luoghi, organizzazioni e opere letterarie: il gruppo
    ha estratto queste annotazioni in modo semiautomatico, le ha controllate e collegate a Wikidata, e ha
    segnato come **NIL** le entità che su Wikidata non esistono (sezione 3). Il risultato sono oltre 2.000
    documenti con più di 8.000 entità annotate. È un *silver standard* costruito riusando un lavoro
    filologico già fatto, e i primi esperimenti mostrano che è difficile anche per i sistemi migliori: un
    buon esempio di come le edizioni digitali possano diventare dati per strumenti adatti ai testi del
    passato.

---

## 3. Dal nome all'identificativo: il collegamento delle entità

### Perché non basta trovare un nome

Il NER ci dice che *Washington* è un nome, al più di che tipo. Ma quale Washington? Per contare quante
volte un autore cita una certa città, per metterla su una mappa o per sapere quando è nata una persona,
il nome deve diventare un **identificativo**: lo stesso per tutte le forme con cui compare (*Eco*, *Umberto
Eco*, *U. Eco*) e diverso per persone o luoghi omonimi. È lo stesso principio degli identificativi
persistenti della L05 e dei grafi di conoscenza della L03.

Il **collegamento delle entità** (*entity linking*) associa ogni nome trovato nel testo a una voce di una
base di conoscenza, di solito **Wikidata** o Wikipedia. Su Wikidata ogni voce ha un identificativo che
comincia con Q: *George Washington* è **Q23**, la città di *Washington, D.C.* è **Q61**, lo *Stato di
Washington* è **Q1223**.

### Due fasi: candidati e disambiguazione

![Le fasi del collegamento delle entità](https://raw.githubusercontent.com/aschimmenti/abilita-informatiche-2027/main/docs/assets/img/L11/el-pipeline.png)

1. **Generare i candidati.** Per ogni nome si cercano nella base di conoscenza le voci che potrebbero
   corrispondere: tutte quelle con quel nome o con un nome simile. Per *Washington* sono decine.
2. **Disambiguare.** Tra i candidati si sceglie quello giusto. I sistemi combinano di solito tre
   indizi: la **popolarità** (quanto spesso quel nome indica quella voce, per esempio nei link di
   Wikipedia), il **tipo** trovato dal NER (una persona non può essere una città) e il **contesto** (le
   altre parole e le altre entità della frase). Shen, Wang e Han (2015) descrivono in dettaglio queste
   tecniche.

Il Laboratorio NLP fa solo la prima fase e poi sceglie **il primo candidato** restituito da Wikidata, cioè
il più "rilevante" secondo il motore di ricerca di Wikidata. È la strategia più semplice possibile, e ve
la mostriamo apposta così: vedrete subito quando la popolarità basta (*Torino*, *Umberto Eco*) e quando no.

### Le entità che non ci sono

Nella ricerca umanistica capita spesso di incontrare persone e luoghi che **non hanno una voce** su
Wikidata: il notaio citato in un atto, un podere, un personaggio minore. Un buon sistema deve saper dire
"nessun candidato è giusto" (in inglese si parla di entità **NIL**) invece di scegliere la voce famosa più
simile. Un sistema che sceglie sempre qualcosa fa sembrare le persone note ancora più presenti nei testi di
quanto siano, e fa sparire quelle che nessuno ha ancora registrato.

!!! example "Per provare"
    Nel Laboratorio caricate l'esempio **Ambiguità** e cliccate su **Collega le entità a Wikidata**. Per
    ogni nome guardate la *prima proposta*: è quella giusta nel contesto della frase? Se no, cliccate sul
    candidato corretto (il file CSV registrerà la vostra correzione). Poi scrivete una frase con un nome di
    persona della vostra famiglia o del vostro paese e vedete che cosa propone il sistema.

---

## 4. L'analisi del sentiment

### Che cosa si misura

L'**analisi del sentiment** (*sentiment analysis*) stima l'atteggiamento espresso in un testo. Nella forma
più comune assegna una **polarità**: positiva, negativa o neutra. Alcuni sistemi danno anche un'**intensità**
(da molto negativo a molto positivo) o riconoscono **emozioni** specifiche. Il dataset italiano FEEL-IT,
per esempio, annota quattro emozioni di base: rabbia, paura, gioia e tristezza (Bianchi et al., 2021).

È uno dei compiti di NLP più usati fuori dall'università: le aziende lo applicano alle recensioni e ai
social network. Nella ricerca serve, per esempio, a seguire il tono del dibattito pubblico su un tema, a
confrontare la ricezione di un'opera in paesi diversi o a esplorare l'andamento emotivo di un romanzo.

### Contare parole: l'approccio basato su un lessico

L'idea più semplice è usare un **lessico di sentiment**: un elenco di parole con un punteggio positivo o
negativo. Si sommano i punteggi delle parole della frase e si guarda il segno del risultato.

![Un piccolo lessico di sentiment e i suoi limiti](https://raw.githubusercontent.com/aschimmenti/abilita-informatiche-2027/main/docs/assets/img/L11/sentiment-lessico.png)

Il metodo è trasparente: si può sempre sapere perché una frase ha ricevuto un certo punteggio. Ma
l'esempio mostra subito i suoi limiti.

- **La negazione.** *Non è affatto male* contiene una parola negativa e nessuna positiva, eppure è un
  giudizio positivo. Si possono aggiungere regole (*non* inverte il segno della parola successiva), ma
  ogni regola ha eccezioni.
- **L'ironia.** *Bellissimo, il treno è in ritardo* usa una parola positiva per dire il contrario. Per
  capirlo serve sapere che un ritardo di due ore non è una buona notizia.
- **Le parole che dipendono dal dominio.** *Imprevedibile* è positivo per un romanzo giallo e negativo per
  un'automobile; *lungo* è neutro per un fiume e spesso negativo per una riunione.
- **I fatti.** *Il film dura tre ore* non contiene parole valutative, ma chi la scrive in una recensione
  sta probabilmente esprimendo un giudizio.

### Imparare dagli esempi

I sistemi più usati oggi imparano da migliaia di frasi annotate, come nel NER. Per l'italiano esistono
diversi dataset di riferimento, molti dei quali costruiti nelle campagne di valutazione **EVALITA**: tra i
più citati c'è SENTIPOLC 2016, una raccolta di tweet annotati per polarità e ironia (Barbieri et al.,
2016). Un modello addestrato tiene conto del contesto molto meglio di un lessico, ma perde la
trasparenza: non è più possibile dire con certezza perché abbia scelto un'etichetta.

Il modello del Laboratorio ha una storia particolare. È un modello multilingue piccolo, che copre dodici
lingue tra cui l'italiano, e le etichette su cui ha imparato **non le ha scritte nessuna persona**: le ha
prodotte un modello più grande, che il modello piccolo ha imparato a imitare. Questa tecnica si chiama
**distillazione** e rende il modello abbastanza leggero da girare in un browser. La sua pagina riporta
solo quanto spesso il modello piccolo è d'accordo con quello grande, non quanto spesso hanno ragione
tutti e due: è un'informazione da tenere presente prima di usarlo per una ricerca.

!!! example "Per provare"
    Nel Laboratorio caricate l'esempio **Recensioni** e cliccate su **Analizza il sentiment**. Quali frasi
    sono classificate come vi aspettavate? Che cosa succede con la negazione, con la doppia negazione
    (*Non posso dire che non mi sia piaciuto*) e con l'ironia? E con la frase che contiene un giudizio
    negativo e uno positivo (*La camera era piccola, ma la vista…*)? Provate infine a riscrivere una frase
    sbagliata finché il modello non cambia idea.

!!! warning "Il sentiment nei testi letterari"
    In un romanzo chi "prova" il sentiment? Il narratore, un personaggio, il lettore? Quando il Gatto e la Volpe promettono a
    Pinocchio che i suoi zecchini si moltiplicheranno, la scena è piena di parole positive per il
    personaggio, ma chi conosce la storia sa che è una truffa. Gli strumenti addestrati su recensioni e tweet non
    fanno queste distinzioni: sui testi narrativi i loro risultati vanno letti come un indizio da
    verificare, non come una misura.

---

## 5. Le parti del discorso come mattone

Nella L09 abbiamo visto il *PoS tagging* e l'analisi a dipendenze come livelli di analisi linguistica. In
una ricerca sono spesso un **passaggio intermedio**: servono a preparare i dati per altre domande. Qualche
esempio:

- cercare **tutti gli aggettivi** riferiti a un personaggio, per studiare come viene descritto;
- contare i verbi al **passato remoto** e all'**imperfetto** (i tratti morfologici lo indicano) per
  distinguere le parti narrative da quelle descrittive;
- cercare per **lemma** invece che per forma, così che *andò*, *andavano* e *andare* contino come la
  stessa parola: è proprio quello che Voyant non sa fare;
- togliere da un'analisi tutte le parole grammaticali (articoli, preposizioni) e tenere solo nomi, verbi
  e aggettivi, prima di un *topic model*.

Anche qui gli errori sono possibili. Sulla frase *Il personale è gentilissimo* il modello di spaCy assegna
le parti del discorso corrette, ma propone come lemma di *gentilissimo* la parola inesistente *gentilo*:
il lemmatizzatore non ha riconosciuto il superlativo e ha trattato la parola come un aggettivo maschile
in *-o*.

!!! example "Per provare"
    Nel Laboratorio scegliete l'esempio **Pinocchio** e cliccate su **Analizza parti del discorso e
    sintassi**. Le preposizioni articolate (*nelle*, *dei*) compaiono in un riquadro tratteggiato, divise
    in due parole. Aprite la tabella di una frase e guardate i tratti morfologici di un verbo. Poi provate
    l'esempio **Ambiguità sintattica**: l'analisi di *La vecchia porta la sbarra* è quella che vi
    aspettavate? Il pulsante **Scarica CoNLL-U** salva il risultato nel formato visto nella L09.

---

## 6. Il *topic modelling*

### Che cosa fa

Un ***topic model*** cerca in una raccolta di documenti dei gruppi di parole che tendono a comparire
insieme, e li chiama **topic** (argomenti). Il metodo più diffuso, la **LDA** (*Latent Dirichlet
Allocation*; Blei et al., 2003), parte da due ipotesi:

- ogni **topic** è una distribuzione di probabilità sulle parole: alcune parole sono molto probabili in quel
  topic, altre quasi assenti;
- ogni **documento** è una miscela di topic in proporzioni diverse.

![Topic come gruppi di parole e documenti come miscele di topic](https://raw.githubusercontent.com/aschimmenti/abilita-informatiche-2027/main/docs/assets/img/L11/topic-model.png)

<p class="meta">Schema illustrativo: i topic e le percentuali sono inventati per spiegare l'idea.</p>

Il modello non riceve nessuna etichetta e non sa che cosa sia un "argomento": parte da un'assegnazione
casuale delle parole ai topic e la corregge molte volte, finché parole che compaiono spesso negli stessi
documenti finiscono nello stesso gruppo. Il risultato è una lista di parole per ogni topic e, per ogni
documento, le proporzioni dei topic. **Il nome dei topic lo diamo noi** guardando le parole: il modello
scrive "topic 1", siamo noi a leggerci "il mare".

Per una presentazione accessibile del metodo e dei suoi usi nelle scienze umane si può leggere Blei
(2012).

### Le scelte che cambiano il risultato

- **Il numero di topic** si decide in anticipo. Con pochi topic si ottengono gruppi molto generici, con
  molti si ottengono gruppi piccoli e difficili da interpretare. Non esiste un numero giusto: conviene
  provarne diversi.
- **Le stopword** vanno tolte, altrimenti *il*, *di* e *che* finiscono in tutti i topic. Nei testi
  narrativi conviene spesso togliere anche i nomi dei personaggi, che dominano i topic senza dire molto.
- **I documenti** devono essere abbastanza numerosi e non troppo lunghi. Un romanzo intero è un solo
  documento: per studiarne i temi bisogna dividerlo, per esempio in capitoli.
- **Il caso.** Poiché si parte da un'assegnazione casuale, due esecuzioni sullo stesso corpus danno
  risultati un po' diversi. Un topic che ricompare in tutte le esecuzioni è più affidabile di uno che
  compare una volta sola.

### In Voyant Tools

Voyant ha uno strumento **Topics** che applica la LDA ai documenti caricati. Per aprirlo, dal cruscotto
che conoscete dalla L09 passate il mouse sulla barra di un pannello, cliccate sull'icona a forma di
finestra e scegliete **Topics** dall'elenco degli strumenti. Il pannello elenca i topic con le loro parole principali e
mostra come si distribuiscono nei documenti. Nelle opzioni (l'icona
a forma di interruttore) potete scegliere il **numero di topic**, la **lista di stopword** e il numero di
parole per documento da usare: per impostazione predefinita Voyant considera solo le prime 1.000 parole di
ogni documento.

!!! example "Per provare"
    Caricate in Voyant almeno una decina di documenti dello stesso tipo: una serie di articoli, le
    lettere di un epistolario, le poesie di una raccolta, i capitoli di un romanzo salvati in file
    separati. Aprite **Topics**, scegliete la lista di stopword italiana e impostate 8 topic. Date un nome
    a ciascun topic, poi ricaricate lo strumento per rieseguire il modello: quanti dei vostri topic sono
    rimasti?

---

## 7. Usare questi strumenti in una ricerca

### Un percorso in sei passi

1. **Partite dalla domanda**, non dallo strumento. "Quali città compaiono nei romanzi di Calvino, e come
   cambiano nel tempo?" porta al NER e al collegamento; "Come cambia il tono delle recensioni di un
   romanzo tradotto?" porta al sentiment.
2. **Costruite il corpus** e documentate le scelte: quali testi, da quale edizione, con quali esclusioni
   (L09, *Chi entra in un corpus*).
3. **Scegliete lo strumento** e chiedetevi su quali testi è stato addestrato.
4. **Controllate un campione** a mano, come nel riquadro della sezione 1, e annotate gli errori ricorrenti.
5. **Correggete o filtrate**: a volte basta togliere un tipo di errore frequente, a volte bisogna
   cambiare strumento.
6. **Dichiarate** nel vostro lavoro lo strumento, il modello e la versione usati, e i limiti che avete
   osservato. Chi legge deve poter ripetere l'analisi.

### Dove va il vostro testo

Prima di incollare un testo in uno strumento online chiedetevi dove finisce. Nel Laboratorio NLP le
entità e il sentiment vengono calcolati sul vostro computer, mentre l'analisi delle parti del discorso
invia il testo a un server della Repubblica Ceca, che può conservarlo per migliorare il servizio. Per
interviste, dati personali o testi inediti di cui non avete i diritti questa differenza conta: ne abbiamo
parlato nella L07 (dati personali e GDPR) e ne riparleremo nella L15.

### E i chatbot?

Un modello linguistico come quelli che vedremo nel blocco D può svolgere molti di questi compiti su
richiesta: basta chiedere "elenca le persone e i luoghi di questo testo" o "questa recensione è positiva o
negativa?". Spesso il risultato è buono, a volte migliore di quello di un modello piccolo. Ma valgono le
stesse cautele, con qualche problema in più: il risultato può cambiare a ogni richiesta, è difficile
sapere su che cosa si basa e i testi vengono inviati a un servizio esterno. Il controllo a campione resta
indispensabile. Ne parleremo nella L14.

---

## Riepilogo

| Concetto | In una frase |
|---|---|
| Classificare / etichettare / collegare / raggruppare | Le quattro operazioni a cui si riducono quasi tutti i compiti di NLP della lezione |
| *Gold standard* | Un insieme di testi annotati a mano con cura, usato per addestrare e valutare i sistemi |
| Precisione | Di quello che il sistema ha trovato, quanto è giusto |
| Richiamo | Di quello che c'era da trovare, quanto il sistema ha trovato |
| Riconoscimento delle entità (NER) | Trovare nel testo nomi di persone, luoghi, organizzazioni e classificarli |
| Schema BIO | Etichette per ogni *token*: inizio di un'entità, continuazione, fuori |
| Collegamento delle entità | Associare ogni nome a un identificativo (Q… su Wikidata): candidati, poi disambiguazione |
| Entità NIL | Un'entità che non ha una voce nella base di conoscenza |
| Analisi del sentiment | Stimare la polarità (positiva, negativa, neutra) o le emozioni di un testo |
| Lessico di sentiment | Elenco di parole con un punteggio; trasparente, ma cieco a negazione e ironia |
| Distillazione | Un modello piccolo impara a imitare un modello più grande |
| *Topic model* (LDA) | Topic come gruppi di parole, documenti come miscele di topic; i nomi dei topic li diamo noi |

---

## Attività

**A casa (facoltativo)**

1. **Due sistemi a confronto.** Copiate nel [Laboratorio NLP](../laboratorio-nlp/index.html) le sei frasi della
   tabella della sezione 2 e trovate le entità. Completate una tabella con tre colonne: la frase, l'output
   di spaCy (dalla lezione) e l'output del Laboratorio. In quali frasi sbagliano entrambi?
2. **Precisione e richiamo fatti a mano.** Prendete una pagina di un quotidiano online, incollatela nel
   Laboratorio e trovate le entità. Contate le entità trovate correttamente, quelle sbagliate e quelle
   mancanti, e calcolate precisione e richiamo. Ripetete con una pagina di un romanzo dell'Ottocento:
   cambia qualcosa?
3. **Un collegamento da correggere.** Usate la scheda **Collegamento a Wikidata** su un testo che parla di
   un luogo o di una persona che conoscete bene (il vostro paese, un autore che studiate). Quante prime
   proposte sono giuste? Scaricate il CSV dopo aver corretto le scelte sbagliate.
4. **Ingannare il sentiment.** Scrivete cinque frasi che secondo voi il modello classificherà male
   (negazioni, ironia, confronti, fatti) e verificate.
5. **Una vostra domanda di ricerca.** Pensate a una domanda legata ai vostri studi a cui uno degli
   strumenti di questa lezione potrebbe contribuire. Scrivete in poche righe: la domanda, il corpus che vi
   servirebbe, lo strumento che usereste, come controllereste i risultati e un limite che vi aspettate.

---

## Mettetevi alla prova

**1.** Un sistema di NER trova 20 nomi di luogo in un testo. 15 sono corretti. Nel testo i nomi di luogo
sono 30. Quali sono la precisione e il richiamo?

- A. Precisione 75%, richiamo 50%
- B. Precisione 50%, richiamo 75%
- C. Precisione 67%, richiamo 75%
- D. Precisione 75%, richiamo 67%

??? success "Soluzione"
    **A.** Precisione = corretti / trovati = 15 / 20 = 75%. Richiamo = corretti / da trovare = 15 / 30 =
    50%. Il sistema è abbastanza affidabile su quello che trova, ma ne perde metà.

**2.** Nella frase *Ho incontrato Anna Maria Ortese a Napoli*, quali sono le etichette BIO corrette per
*Anna Maria Ortese*?

- A. B-PER, B-PER, B-PER
- B. B-PER, I-PER, I-PER
- C. I-PER, I-PER, I-PER
- D. B-PER, I-PER, O

??? success "Soluzione"
    **B.** La prima parola dell'entità riceve B, le successive della stessa entità I. La risposta A
    indicherebbe tre persone diverse.

**3.** Perché un sistema di NER addestrato su articoli di giornale funziona peggio su lettere del
Seicento?

- A. Perché le lettere non contengono nomi propri
- B. Perché i testi storici hanno grafie, nomi e convenzioni diverse da quelle che il sistema ha visto in
  addestramento
- C. Perché i sistemi di NER funzionano solo sull'inglese
- D. Perché le lettere sono troppo brevi

??? success "Soluzione"
    **B.** Un sistema funziona bene sui testi simili a quelli su cui è stato addestrato. È il problema
    affrontato da dataset come ENEIDE.

**4.** Nel collegamento delle entità, che cosa succede nella fase di disambiguazione?

- A. Si trovano nel testo i nomi propri
- B. Si scelgono tra i candidati della base di conoscenza quello che corrisponde al nome nel suo contesto
- C. Si traducono i nomi in inglese
- D. Si crea una nuova voce su Wikidata per ogni nome

??? success "Soluzione"
    **B.** Prima si generano i candidati (tutte le voci con un nome simile), poi si sceglie quello giusto
    usando popolarità, tipo dell'entità e contesto.

**5.** Che cos'è un'entità NIL?

- A. Un'entità che il NER non ha riconosciuto
- B. Un'entità che compare una sola volta nel testo
- C. Un'entità del testo che non ha una voce corrispondente nella base di conoscenza
- D. Un'entità di tipo MISC

??? success "Soluzione"
    **C.** Nei testi storici e locali le entità NIL sono frequenti. Un buon sistema deve riconoscerle
    invece di collegarle alla voce famosa più simile.

**6.** Un sistema di sentiment basato su un lessico classifica *Non è affatto male* come negativa. Perché?

- A. Perché la frase è troppo corta
- B. Perché somma i punteggi delle parole e *male* ha un punteggio negativo, senza tenere conto della
  negazione
- C. Perché il lessico non contiene la parola *affatto*
- D. Perché la frase è ironica

??? success "Soluzione"
    **B.** Il metodo conta le parole una per una. La negazione cambia il senso di *male*, ma il metodo non
    la vede se non si aggiungono regole apposite.

**7.** Che cosa produce un *topic model* come la LDA?

- A. Un riassunto di ogni documento
- B. Una lista di argomenti con un nome assegnato dal modello
- C. Gruppi di parole che compaiono spesso insieme e, per ogni documento, la proporzione di ciascun gruppo
- D. Una classificazione dei documenti in positivi e negativi

??? success "Soluzione"
    **C.** I nomi dei topic li assegna chi interpreta i risultati, guardando le parole di ciascun gruppo.

**8.** Eseguite due volte lo strumento Topics di Voyant sullo stesso corpus con le stesse impostazioni e
ottenete topic un po' diversi. Che cosa è successo?

- A. Voyant ha un errore di programmazione
- B. Il corpus è cambiato tra un'esecuzione e l'altra
- C. Il metodo parte da un'assegnazione casuale delle parole ai topic, quindi i risultati variano
- D. Voyant ha usato una lista di stopword diversa

??? success "Soluzione"
    **C.** È un comportamento normale della LDA. I topic che ricompaiono in più esecuzioni sono quelli più
    affidabili.

---

## Per approfondire

- Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2019). BERT: Pre-training of deep bidirectional
  transformers for language understanding. In *Proceedings of NAACL-HLT 2019* (pp. 4171–4186).
  [doi:10.18653/v1/N19-1423](https://doi.org/10.18653/v1/N19-1423)
- Magnini, B., Pianta, E., Girardi, C., Negri, M., Romano, L., Speranza, M., Bartalesi Lenzi, V., &
  Sprugnoli, R. (2006). I-CAB: The Italian Content Annotation Bank. In *Proceedings of LREC 2006*.
  [ACL Anthology L06-1313](https://aclanthology.org/L06-1313/)
- Nothman, J., Ringland, N., Radford, W., Murphy, T., & Curran, J. R. (2013). Learning multilingual
  named entity recognition from Wikipedia. *Artificial Intelligence*, *194*, 151–175.
  [doi:10.1016/j.artint.2012.03.006](https://doi.org/10.1016/j.artint.2012.03.006)
- Ehrmann, M., Hamdi, A., Linhares Pontes, E., Romanello, M., & Doucet, A. (2023). Named entity
  recognition and classification in historical documents: A survey. *ACM Computing Surveys*, *56*(2).
  [doi:10.1145/3604931](https://doi.org/10.1145/3604931)
- Santini, C., Barzaghi, S., Sernani, P., Frontoni, E., Melosi, L., & Alam, M. (2026). ENEIDE: A high
  quality silver standard dataset for named entity recognition and linking in historical Italian.
  *arXiv*. [doi:10.48550/arXiv.2603.29801](https://doi.org/10.48550/arXiv.2603.29801)
- Shen, W., Wang, J., & Han, J. (2015). Entity linking with a knowledge base: Issues, techniques, and
  solutions. *IEEE Transactions on Knowledge and Data Engineering*, *27*(2), 443–460.
  [doi:10.1109/TKDE.2014.2327028](https://doi.org/10.1109/TKDE.2014.2327028)
- Liu, B. (2012). *Sentiment Analysis and Opinion Mining*. Morgan & Claypool.
  [doi:10.2200/S00416ED1V01Y201204HLT016](https://doi.org/10.2200/S00416ED1V01Y201204HLT016)
- Barbieri, F., Basile, V., Croce, D., Nissim, M., Novielli, N., & Patti, V. (2016). Overview of the
  EVALITA 2016 SENTIment POLarity Classification task. In *Proceedings of EVALITA 2016*, CEUR Workshop
  Proceedings 1749. [CEUR-WS Vol-1749](https://ceur-ws.org/Vol-1749/)
- Bianchi, F., Nozza, D., & Hovy, D. (2021). FEEL-IT: Emotion and sentiment classification for the
  Italian language. In *Proceedings of the 11th Workshop on Computational Approaches to Subjectivity,
  Sentiment and Social Media Analysis* (pp. 76–83). [ACL Anthology
  2021.wassa-1.8](https://aclanthology.org/2021.wassa-1.8/)
- Blei, D. M., Ng, A. Y., & Jordan, M. I. (2003). Latent Dirichlet allocation. *Journal of Machine
  Learning Research*, *3*, 993–1022. [JMLR](https://www.jmlr.org/papers/v3/blei03a.html)
- Blei, D. M. (2012). Probabilistic topic models. *Communications of the ACM*, *55*(4), 77–84.
  [doi:10.1145/2133806.2133826](https://doi.org/10.1145/2133806.2133826)
- Straka, M. (2018). UDPipe 2.0 prototype at CoNLL 2018 UD shared task. In *Proceedings of the CoNLL 2018
  Shared Task* (pp. 197–207). [doi:10.18653/v1/K18-2020](https://doi.org/10.18653/v1/K18-2020)
- Jurafsky, D., & Martin, J. H. [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/)
  (3ª ed., bozza online), capitoli sul riconoscimento delle entità, sulla classificazione dei testi e
  sul sentiment.

Elenco completo in [Letture e materiali](../letture.md#blocco-c-natural-language-processing).

## Parole chiave

[Gold standard](../glossario.md#gold-standard) ·
[Precisione e richiamo](../glossario.md#precisione-e-richiamo) ·
[NER (Named Entity Recognition)](../glossario.md#ner-named-entity-recognition) ·
[Schema BIO](../glossario.md#schema-bio) ·
[Entity linking](../glossario.md#entity-linking) ·
[Wikidata](../glossario.md#wikidata) ·
[Analisi del sentiment](../glossario.md#analisi-del-sentiment) ·
[Lessico di sentiment](../glossario.md#lessico-di-sentiment) ·
[Distillazione](../glossario.md#distillazione) ·
[Topic modelling](../glossario.md#topic-modelling) ·
[PoS tagging](../glossario.md#pos-tagging)
