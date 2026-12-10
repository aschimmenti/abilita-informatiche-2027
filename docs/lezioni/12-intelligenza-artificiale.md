# L12 · Che cos'è l'intelligenza artificiale

<p class="meta">Online · 2 ore · Blocco D — Intelligenza artificiale e LLM</p>

!!! abstract "In sintesi"
    Nelle ultime lezioni abbiamo incontrato le reti neurali, il Transformer e BERT senza spiegare che cosa
    siano. In questa lezione facciamo un passo indietro. Partiamo dalla **definizione di intelligenza
    artificiale** e da una breve **storia per tappe**: il test di Turing, il seminario di Dartmouth, il
    programma ELIZA, i sistemi esperti. Vediamo poi il cambio di strada che ha portato all'AI di oggi: dalle
    regole scritte da persone al ***machine learning***, in cui il programma impara dagli esempi. Infine
    costruiamo una **rete neurale** un pezzo alla volta, a partire da un solo neurone, e vediamo che cosa
    succede quando gli strati diventano molti: è il ***deep learning***. Un unico problema ci accompagna per
    tutta la lezione: capire se una parola è italiana o inglese.

<div class="slides-embed">
  <iframe src="../../slides/L12.html" title="Slide della lezione 12" loading="lazy" allowfullscreen></iframe>
</div>
<p class="slides-links">
  <a class="md-button" href="../../slides/L12.html" target="_blank" rel="noopener">Slide a schermo intero</a>
  <a class="md-button" href="../../slides/L12.pdf" target="_blank" rel="noopener">Slide in PDF</a>
</p>

## Obiettivi

Alla fine della lezione saprete:

- spiegare che cosa si intende per **intelligenza artificiale** e perché la definizione cambia nel tempo;
- mettere in relazione **AI**, ***machine learning***, ***deep learning*** e **Transformer**;
- distinguere l'**AI simbolica**, basata su regole, dall'apprendimento dagli esempi, con i pregi e i
  limiti di ciascuna strada;
- raccontare le tappe principali della storia dell'AI e spiegare che cosa misura il **test di Turing** e
  che cos'è l'**effetto ELIZA**;
- distinguere l'apprendimento **supervisionato**, **non supervisionato**, **per rinforzo** e
  **auto-supervisionato**;
- riconoscere un caso di **sovradattamento** e spiegare perché un modello si valuta su dati mai visti;
- descrivere come un **neurone artificiale** calcola una risposta e come una **rete** impara dai propri
  errori;
- spiegare che cosa vuol dire "profondo" in *deep learning* e che cosa si perde in trasparenza.

!!! info "I dati degli esempi"
    I numeri sulle parole italiane e inglesi li abbiamo calcolati noi sui due treebank della L09, UD
    Italian-ISDT e UD English-EWT. Abbiamo tenuto le parole di almeno tre lettere che compaiono almeno tre
    volte, abbiamo tolto gli accenti (per non rendere il compito troppo facile), i nomi propri e le parole
    presenti in entrambi i corpora, come *radio*, *film* e *idea*. Ne abbiamo estratte a caso 3.000 per lingua:
    5.000 servono per imparare, 1.000 per la verifica.

---

## La mappa della lezione

<figure markdown>
![Intelligenza artificiale, machine learning, deep learning e Transformer come insiemi contenuti uno nell'altro](../assets/img/L12/insiemi.png){ width="850" loading=lazy }
<figcaption>Ogni insieme contiene il successivo. Rielaborazione nostra.</figcaption>
</figure>

Le parole *intelligenza artificiale*, *machine learning* e *deep learning* si usano spesso come sinonimi, ma
indicano insiemi contenuti uno nell'altro. L'**intelligenza artificiale** è il campo più ampio e comprende
anche programmi che non imparano nulla, come ELIZA. Il ***machine learning*** è la parte dell'AI in cui i
programmi imparano dagli esempi. Il ***deep learning*** è il *machine learning* fatto con reti neurali a
molti strati, e il **Transformer** è un particolare tipo di rete. In questa lezione percorriamo la figura
dall'esterno verso l'interno.

---

## 1. Che cosa chiamiamo intelligenza artificiale

### Una definizione che si sposta

Nel 1955 John McCarthy e altri tre ricercatori proposero di studiare come costruire macchine capaci di
comportamenti che chiameremmo **intelligenti**, se a tenerli fosse una persona. È ancora la definizione più
usata, e ha un difetto: quello che consideriamo intelligente cambia nel tempo. Giocare a scacchi, leggere un
testo stampato, trovare la strada più breve tra due città sono stati problemi di intelligenza artificiale.
Oggi li chiamiamo *app di scacchi*, *OCR* e *navigatore*. Questo fenomeno ha un nome, **effetto AI**: quando
un problema è risolto, la soluzione sembra un programma come gli altri.

### Tre capacità

Un modo utile di orientarsi è chiedersi quali di queste tre capacità possiede un sistema.

| Capacità | Che cosa vuol dire | Esempio |
|---|---|---|
| **Ragionamento** | trarre conclusioni da ciò che si sa, risolvere problemi, pianificare | scegliere una mossa a scacchi |
| **Apprendimento** | migliorare con l'esperienza o con i dati | un filtro antispam che si aggiorna |
| **Azione autonoma** | percepire l'ambiente, decidere e agire senza una guida continua | un robot aspirapolvere |

Pochi sistemi le hanno tutte e tre. *Deep Blue*, il computer che nel 1997 vinse a scacchi contro il campione
del mondo, ragionava molto bene e non imparava quasi nulla. Un riconoscitore di entità come quello della L11
impara dagli esempi, ma non agisce. Un robot aspirapolvere agisce da solo, con un ragionamento molto limitato.
Su altri casi gli studiosi discutono: se quello che fa un chatbot si possa chiamare "ragionamento" è una
questione aperta.

### La definizione di legge

Dal 2024 in Europa esiste anche una definizione giuridica, quella dell'**AI Act** (Regolamento UE
2024/1689, art. 3). Un sistema di AI è un sistema automatizzato che lavora con **livelli di autonomia
variabili**, che **può** adattarsi dopo la messa in uso e che **deduce** dall'input ricevuto come generare un
output (previsioni, contenuti, raccomandazioni o decisioni) capace di influenzare l'ambiente fisico o
virtuale. Il considerando 12 chiarisce che restano fuori i programmi che si limitano a eseguire in automatico
regole scritte da persone. Dell'AI Act parleremo nella L15.

### AI ristretta e AI generale

Tutti i sistemi che abbiamo sono esempi di **AI ristretta** (*narrow AI*): sanno fare un compito o una
famiglia di compiti. Deep Blue, che batteva i campioni di scacchi, non sapeva giocare a tris. L'**AI
generale** (*artificial general intelligence*, AGI) saprebbe invece affrontare qualsiasi compito intellettuale
umano. È un'ipotesi, e non c'è accordo nemmeno su come la riconosceremmo. I grandi modelli linguistici
rendono il confine meno netto, perché lo stesso sistema traduce, riassume e scrive programmi; i loro errori
mostrano però che questa capacità è ancora irregolare.

### Due strade

<figure markdown>
![Nell'AI simbolica una persona scrive le regole; nel machine learning il computer ricava un modello dagli esempi](../assets/img/L12/regole-esempi.png){ width="850" loading=lazy }
</figure>

Nella storia dell'AI si alternano due strade, che in questo corso avete già incontrato più volte.

| | Con le regole (AI simbolica) | Con gli esempi (*machine learning*) |
|---|---|---|
| Plurale italiano (L04) | *-o → -i*, *-a → -e*, elenco di eccezioni | – |
| Traduzione (L10) | dizionari e grammatiche | corpora paralleli |
| Sentiment (L11) | lessico di parole con un punteggio | frasi annotate |
| **Pregio** | si sa sempre perché il sistema ha risposto così | funziona anche in casi imprevisti |
| **Difetto** | le eccezioni non finiscono mai | è difficile sapere perché ha risposto così |

---

## 2. Una storia per tappe

<figure markdown>
![Linea del tempo dell'intelligenza artificiale dal 1950 a oggi](../assets/img/L12/linea-del-tempo.png){ width="900" loading=lazy }
<figcaption>Le tappe principali. La curva è indicativa e serve solo a mostrare l'alternanza di entusiasmi e
delusioni. Rielaborazione nostra.</figcaption>
</figure>

### 1950: il gioco dell'imitazione

Alan Turing, che abbiamo incontrato nella L01, nel 1950 pubblica un articolo che si apre con una domanda: le
macchine possono pensare? Poiché nessuno sa definire con precisione "pensare", Turing propone di sostituire la
domanda con un **gioco**. Una persona conversa per iscritto con due interlocutori, un essere umano e una
macchina, e deve capire chi è chi. Se non ci riesce, la macchina ha superato la prova. È quello che oggi
chiamiamo **test di Turing**.

Il test misura la capacità di **sembrare umani in una conversazione**. Lascia fuori altre forme di
intelligenza e premia chi sa ingannare bene. Uno studio recente lo mostra con chiarezza. Jones e Bergen (2026)
hanno fatto giocare circa 500 persone, con conversazioni di cinque minuti.

| Sistema | Quante volte è stato scambiato per l'umano |
|---|---|
| GPT-4.5, istruito a recitare un personaggio | 73% |
| LLaMA 3.1, con le stesse istruzioni | 56% |
| *affidandosi al caso* | *50%* |
| ELIZA, un programma del 1966 | 23% |
| GPT-4o, senza istruzioni | 21% |

GPT-4.5 è stato scelto come umano più spesso delle persone vere. Allo stesso tempo GPT-4o, un sistema molto
più capace di ELIZA, ha ottenuto un risultato simile al suo, perché nessuno gli aveva chiesto di recitare.

!!! note "Sembrare e capire: la stanza cinese"
    Nel 1980 il filosofo John Searle propose un esperimento mentale. Una persona che **non sa il cinese** è
    chiusa in una stanza con un manuale, che le dice con quali simboli rispondere ai simboli che riceve. Chi
    sta fuori legge risposte perfette e pensa di parlare con un madrelingua. La persona nella stanza però
    manipola segni senza capirli, e per Searle un computer fa la stessa cosa. Tra le obiezioni, la più nota
    dice che a capire potrebbe essere il sistema nel suo insieme, cioè la persona con il suo manuale. La
    discussione è tornata attuale con i modelli linguistici: un sistema che ha visto solo la **forma** dei
    testi può arrivare al loro **significato**? (Bender e Koller, 2020).

### 1956: Dartmouth

L'espressione ***artificial intelligence*** nasce con un seminario estivo organizzato nel 1956 al Dartmouth
College, nel New Hampshire, da McCarthy con Marvin Minsky, Nathaniel Rochester e Claude Shannon. La proposta
di finanziamento partiva da un'ipotesi: ogni aspetto dell'intelligenza si può descrivere in modo così preciso
da permettere a una macchina di simularlo. Da questa idea discende l'**AI simbolica**, che rappresenta la
conoscenza con simboli e il ragionamento con regole. Gli organizzatori contavano di fare progressi importanti
in una sola estate, con una decina di persone.

### 1966: ELIZA e l'effetto ELIZA

<figure markdown>
![Una conversazione con ELIZA su un vecchio terminale](https://commons.wikimedia.org/wiki/Special:FilePath/ELIZA_conversation.png?width=900){ width="560" loading=lazy }
<figcaption>Una conversazione con ELIZA. Fonte: Wikimedia Commons, pubblico dominio.</figcaption>
</figure>

**ELIZA**, scritta da Joseph Weizenbaum al MIT, imita uno psicoterapeuta che rimanda al paziente le sue stesse
parole. La scelta del personaggio è astuta: un terapeuta che fa domande può conversare a lungo senza sapere
nulla del mondo. Il programma cerca nella frase una parola chiave, applica uno schema di risposta e, se non
trova nulla, dice qualcosa di generico. Possiamo scriverne una versione italiana in poche righe di Python:

```python
import re

REGOLE = [
    (r"\b(madre|padre|sorella|fratello)\b", "Mi parli ancora della sua famiglia."),
    (r"\bsono (.+)",                        "Da quanto tempo è {}?"),
    (r"\bmi sento (.+)",                    "Le capita spesso di sentirsi {}?"),
    (r"\b(sempre|mai|tutti|nessuno)\b",     "Può farmi un esempio preciso?"),
]

def eliza(frase):
    for schema, risposta in REGOLE:
        trovato = re.search(schema, frase.lower().rstrip(".!"))
        if trovato:
            return risposta.format(trovato.group(1))
    return "Capisco. Continui pure."
```

`(.+)` significa "qualsiasi cosa" e la parte che corrisponde finisce al posto di `{}` nella risposta. Il
programma prova le regole nell'ordine, con la stessa struttura *se… allora…* della L04. Ecco che cosa risponde:

| Noi | Il programma |
|---|---|
| Sono stanca di studiare. | Da quanto tempo è stanca di studiare? |
| Mia madre dice che esagero. | Mi parli ancora della sua famiglia. |
| Gli esami vanno sempre male. | Può farmi un esempio preciso? |
| Ieri ho mangiato la pizza. | Capisco. Continui pure. |
| Sono una lavatrice. | Da quanto tempo è una lavatrice? |

Finché stiamo al gioco, il programma sembra ascoltare. L'ultima riga mostra che cosa c'è sotto.

Weizenbaum raccontò dieci anni dopo che la sua segretaria, che lo aveva visto lavorare al programma per mesi,
dopo qualche battuta gli chiese di uscire dalla stanza per parlare con ELIZA da sola. La tendenza ad attribuire
comprensione, intenzioni ed emozioni a una macchina che usa il linguaggio si chiama oggi **effetto ELIZA**.
Funziona anche su chi sa come è fatto il programma, e con i chatbot di oggi, che parlano molto meglio, è ancora
più forte. Ne terremo conto nella L14.

!!! tip "ELIZA è tornata"
    Il codice originale di ELIZA, creduto perduto, è stato ritrovato nel 2021 negli archivi del MIT e rimesso
    in funzione alla fine del 2024 (Lane et al., 2025). Una ricostruzione fedele si può provare nel browser, in
    inglese: [anthay.github.io/eliza.html](https://anthay.github.io/eliza.html).

### Gli anni Settanta e Ottanta: i sistemi esperti

Se l'intelligenza generale era troppo difficile, si poteva provare con quella di uno specialista. Un **sistema
esperto** raccoglie il sapere di un esperto in centinaia di regole (la **base di conoscenza**) e le combina con
un programma, il **motore di inferenza**, per arrivare a una conclusione. Il più noto è **MYCIN**, sviluppato a
Stanford per le infezioni del sangue e le meningiti. Una sua regola, semplificata, dice: *se il batterio è
gram-positivo, ha forma di cocco e cresce in catene, allora c'è un indizio (con forza 0,7) che sia uno
streptococco*. In una valutazione in cui i giudici non sapevano chi avesse proposto ciascuna terapia, MYCIN
ottenne il 65% di giudizi favorevoli; cinque specialisti di Stanford ottennero tra il 42,5% e il 62,5% (Yu et
al., 1979). Nonostante questo MYCIN non fu mai usato in corsia: non era chiaro chi avrebbe risposto di un suo
errore.

### Il limite delle regole

Un esempio classico di ragionamento automatico: *tutti gli uccelli volano; Titti è un uccello; quindi Titti
vola*. E se Titti è un pinguino? Un pulcino? Se ha un'ala rotta, o è in gabbia? L'approccio basato su regole
si scontra con tre difficoltà:

- **le eccezioni non finiscono mai**, come avevamo visto nella L04 con *uomo → uomini* e *dito → dita*;
- **molto di ciò che sappiamo non sappiamo dirlo**: riconosciamo la faccia di un'amica, ma nessuno saprebbe
  scrivere le regole per farlo;
- **le regole non si aggiornano da sole**: ogni novità richiede l'intervento di una persona.

Più volte le promesse superarono i risultati e i finanziamenti vennero tagliati. Questi periodi si chiamano
**inverni dell'AI**; i due principali cadono negli anni Settanta e tra la fine degli anni Ottanta e i primi
Novanta. Il rapporto ALPAC del 1966, di cui abbiamo parlato nella L10, anticipò il primo.

Il punto più alto di questa strada è **Deep Blue**, il computer IBM che nel 1997 batté Garry Kasparov
valutando circa 200 milioni di posizioni al secondo, con criteri definiti in buona parte da persone. Per il Go,
un gioco con molte più mosse possibili, la forza di calcolo non sarebbe bastata: serviva l'altra strada.

---

## 3. Il *machine learning*

### Che cosa vuol dire imparare

Tom Mitchell (1997) ha dato una definizione diventata classica: un programma **impara** se, con l'esperienza,
migliora in un certo compito secondo una certa misura. Servono quindi tre cose, e nel nostro esempio sono
queste: un **compito** (dire se una parola è italiana o inglese), un'**esperienza** (5.000 parole di cui
conosciamo la lingua), una **misura** (quante ne indovina su 1.000 che non ha mai visto). In italiano il
*machine learning* si chiama **apprendimento automatico**.

### Primo modo: una regola

Risolviamo prima il problema senza apprendimento, con una regola scritta da noi: **se la parola finisce per
vocale, è italiana; altrimenti è inglese**. Sulle 1.000 parole di verifica la regola indovina il **92,1%**
delle volte. Sbaglia 70 parole inglesi (*bike*, *name*, *eye*, *more*, *snake*) e 9 italiane (*ovest*, *nord*,
*nessun*, *tunnel*, *caos*). Per migliorare dovremmo aggiungere altre regole, una per ogni eccezione.

### Secondo modo: gli esempi

Proviamo con l'apprendimento. Descriviamo ogni parola con **52 tratti**: quali lettere contiene (26) e con
quale lettera finisce (altri 26). Il programma assegna a ogni tratto un **peso**, positivo se spinge verso
l'italiano e negativo se spinge verso l'inglese. All'inizio i pesi non dicono nulla; il programma guarda le
5.000 parole e li corregge finché sbaglia il meno possibile. Ecco alcuni dei pesi che ha trovato:

<figure markdown>
![I pesi appresi: le finali in i, a, o spingono verso l'italiano; w, k, y e le finali in s, d, t verso l'inglese](../assets/img/L12/pesi.png){ width="800" loading=lazy }
<figcaption>Alcuni dei 52 pesi appresi. Elaborazione nostra su UD Italian-ISDT e UD English-EWT.</figcaption>
</figure>

Senza che nessuno glielo dicesse, il programma ha **riscoperto la nostra regola**: le finali in *-i*, *-a* e
*-o* sono l'indizio più forte. L'ha anche resa più precisa, perché la *-e* finale vale circa la metà: molte
parole inglesi finiscono così. E ha trovato indizi che non avevamo scritto, come la *w*, la *k*, la *y* e le
finali in *-s*, *-d* e *-t*. Il risultato sale al **93,3%**: ora *bike*, *eye* e *snake* sono riconosciute
come inglesi. Continua invece a sbagliare *name*, che con i tratti a disposizione somiglia davvero a una parola
italiana (si pensi a *mane*).

### Il modello sa solo ciò che gli mostriamo

L'esempio mette in luce due scelte che abbiamo fatto noi. Abbiamo scelto **i tratti**: contando solo le lettere,
*name* e *mane* sono quasi uguali. E abbiamo scelto **gli esempi**: nel treebank italiano si trovano
*kalashnikov* e *tunnel*, che il programma impara come parole italiane.

Queste scelte possono portare a risposte giuste per ragioni sbagliate. In un esperimento celebre, Ribeiro e
colleghi (2016) addestrarono apposta un classificatore con foto di lupi sulla neve e di husky senza neve. Il
sistema distingueva bene i due animali nelle foto simili a quelle viste, e quando i ricercatori controllarono
che cosa guardasse scoprirono che guardava la **neve**.

### Imparare o imparare a memoria?

<figure markdown>
![Con poche parole la rete indovina tutte quelle viste e solo il 65% delle altre; con 5.000 parole arriva al 95%](../assets/img/L12/curva-esempi.png){ width="800" loading=lazy }
<figcaption>Una rete neurale addestrata su un numero crescente di parole (media di sei prove). Elaborazione
nostra.</figcaption>
</figure>

Se addestriamo un modello abbastanza grande su sole 20 parole, le indovina tutte; sulle parole nuove però si
ferma al 65%, e tirando a sorte si arriverebbe già al 50%. Ha imparato le soluzioni a memoria, come uno studente che sa
rifare solo gli esercizi già visti. Questo difetto si chiama **sovradattamento** (*overfitting*). I rimedi
principali sono due: **più esempi** (con 5.000 parole si arriva al 95%) e una **verifica su dati mai visti**,
per accorgersi del problema. È il motivo per cui nella L11 abbiamo detto che una parte del *gold standard* va
tenuta da parte.

### Tre modi di imparare

**Apprendimento supervisionato.** Il modello riceve esempi con la risposta giusta e impara a darla sui casi
nuovi. La risposta può essere una categoria (*italiano* o *inglese*, *spam* o *non spam*) oppure un numero (il
prezzo di una casa). Sono supervisionati il riconoscimento delle entità e l'analisi del sentiment della L11. Il
costo principale è l'annotazione: qualcuno deve scrivere le risposte, e il modello impara anche gli errori e i
pregiudizi di chi le ha scritte.

**Apprendimento non supervisionato.** Il modello riceve esempi senza risposta e cerca delle regolarità. Abbiamo
preso 400 brani di circa 1.000 caratteri, metà italiani e metà inglesi, e abbiamo chiesto a un programma di
dividerli in due gruppi guardando solo la frequenza delle lettere, senza dirgli che c'erano due lingue.

<figure markdown>
![I brani disposti secondo la frequenza di h e i formano due nuvole, che l'algoritmo separa](../assets/img/L12/raggruppamento.png){ width="900" loading=lazy }
<figcaption>Ogni punto è un brano. Per poterlo disegnare mostriamo due lettere, il calcolo ne usa 26 (algoritmo
<em>k-means</em>). Elaborazione nostra.</figcaption>
</figure>

I due gruppi corrispondono alle due lingue: 400 brani su 400. Ci sono però alcune cautele. Il programma non sa
che cosa sia una lingua, e il nome dei gruppi lo mettiamo noi, come per i topic della L11. Con brani di soli 100
caratteri la corrispondenza scende al 94,5%. E se chiediamo **tre** gruppi il programma ne trova tre: divide in
due i testi italiani, senza un motivo evidente. Un algoritmo di raggruppamento trova sempre il numero di gruppi
che gli chiediamo.

**Apprendimento per rinforzo.** Un **agente** sceglie delle azioni in un **ambiente** e riceve premi o
penalità. Nessuno gli mostra la mossa giusta: scopre solo alla fine se è andata bene, e impara per tentativi ed
errori.

<figure markdown>
![L'agente compie un'azione, l'ambiente restituisce una nuova situazione e una ricompensa](../assets/img/L12/rinforzo.png){ width="650" loading=lazy }
</figure>

Così ha imparato **AlphaGo**, il programma che nel 2016 ha battuto a Go il campione Lee Sedol: prima ha studiato
partite umane, poi ha giocato un numero enorme di partite contro sé stesso (Silver et al., 2016). Nella seconda
partita la sua mossa 37 sembrò un errore a tutti i commentatori e si rivelò decisiva.

!!! note "E i modelli linguistici?"
    I modelli linguistici usano una variante del primo modo, l'apprendimento **auto-supervisionato**: le
    risposte giuste sono già nel testo. Si copre una parola (*C'era una volta un pezzo di…*), si chiede al
    modello di indovinarla e si confronta la risposta con l'originale. Nessuno deve annotare nulla, e ogni
    pagina scritta diventa un esercizio. È l'idea di word2vec (L10) e di BERT (L11). I chatbot aggiungono poi
    l'apprendimento per rinforzo, usando i giudizi di persone: ne parleremo nella L13.

---

## 4. Le reti neurali

### Il neurone artificiale

Nel 1943 Warren McCulloch e Walter Pitts descrissero un modello matematico molto semplificato del neurone: riceve
dei segnali, li somma e **si attiva** se la somma supera una **soglia**. Il cervello è stato l'ispirazione, ma un
neurone artificiale esegue solo moltiplicazioni e somme.

<figure markdown>
![Un neurone con due tratti in ingresso, due pesi, una somma e una soglia](../assets/img/L12/neurone.png){ width="850" loading=lazy }
<figcaption>Il neurone moltiplica ogni tratto per il suo peso, somma i risultati e decide.</figcaption>
</figure>

Il programma con 52 pesi della sezione 3 è già un neurone artificiale.

### Un neurone impara, passo per passo

Nel 1958 Frank Rosenblatt presentò il **percettrone**, un neurone capace di trovare i pesi da solo. La regola è
semplice:

- se la risposta è giusta, i pesi restano come sono;
- se ha risposto *inglese* ma la parola è italiana, aumenta di 1 i pesi dei tratti presenti;
- se ha risposto *italiano* ma la parola è inglese, diminuisce di 1 i pesi dei tratti presenti.

Proviamo con due soli tratti: **V** (*finisce per vocale*) e **K** (*contiene k, w, x o y*). Ogni tratto vale 1
se è presente e 0 se manca. I pesi partono da 0 e 0; se la somma è **maggiore di 0** la risposta è *italiano*,
altrimenti *inglese*.

| Parola | V | K | Somma | Risposta | Giusta? | Nuovi pesi (V, K) |
|---|---|---|---|---|---|---|
| *casa* | 1 | 0 | 0 | inglese | no | **1**, 0 |
| *window* | 0 | 1 | 0 | inglese | sì | 1, 0 |
| *maybe* | 1 | 1 | 1 + 0 = 1 | italiano | no | **0**, **−1** |
| *luna* | 1 | 0 | 0 | inglese | no | **1**, −1 |
| *maybe* | 1 | 1 | 1 − 1 = 0 | inglese | sì | 1, −1 |
| *casa* | 1 | 0 | 1 | italiano | sì | 1, −1 |
| *window* | 0 | 1 | −1 | inglese | sì | 1, −1 |

Dopo tre errori e tre correzioni il neurone ha capito che la vocale finale è un indizio a favore dell'italiano
e che *k, w, x, y* sono indizi contrari. Tutto l'apprendimento delle reti neurali, anche di quelle più grandi,
segue questo schema: sbagliare e ritoccare dei numeri.

### Il limite di un neurone solo

Proviamo un compito che per noi è banale: controllare l'accordo tra soggetto e verbo. La frase è corretta se
sono tutti e due singolari (*il cane abbaia*) o tutti e due plurali (*i cani abbaiano*).

<figure markdown>
![A sinistra, le quattro combinazioni di soggetto e verbo: nessuna retta separa quelle corrette. A destra, una rete con due neuroni intermedi risolve il problema](../assets/img/L12/concordanza.png){ width="900" loading=lazy }
<figcaption>L'asterisco indica le frasi scorrette. Rielaborazione nostra.</figcaption>
</figure>

Un neurone solo non può riuscirci, con nessuna coppia di pesi: equivale a separare con una riga dritta i punti
blu da quelli arancioni nella parte sinistra della figura, e quella riga non esiste. Marvin Minsky e Seymour
Papert lo dimostrarono nel 1969 con un problema equivalente, e il loro libro contribuì a raffreddare l'interesse
per i neuroni artificiali.

La soluzione è aggiungere uno **strato** intermedio. Un neurone si attiva solo per *\*i cani abbaia*, un altro
solo per *\*il cane abbaiano*, e l'ultimo segnala un errore se almeno uno dei due è attivo. I neuroni intermedi
hanno costruito dei **tratti nuovi**, che nell'ingresso non c'erano. Una **rete neurale** è questo: neuroni
disposti a strati, in cui ogni strato lavora sui risultati del precedente.

### Come impara una rete intera

Con molti strati nasce un problema: quando la rete sbaglia, quale dei tanti pesi va corretto? La risposta è la
**retropropagazione** (*backpropagation*), resa popolare da Rumelhart, Hinton e Williams (1986). Si misura
quanto la rete ha sbagliato, si risale dall'ultimo strato al primo calcolando quanto ogni peso ha contribuito
all'errore e si ritocca ogni peso di pochissimo, nella direzione che lo riduce. Poi si ripete, milioni di volte.

<figure markdown>
![Una pallina scende a piccoli passi lungo una curva, dai pesi casuali ai pesi buoni](../assets/img/L12/discesa.png){ width="750" loading=lazy }
<figcaption>Schema illustrativo con un solo peso.</figcaption>
</figure>

L'immagine più usata è quella di chi scende da una montagna nella nebbia: non vede la valle, ma sente sotto i
piedi da che parte il terreno scende, e fa un piccolo passo alla volta. Il procedimento si chiama **discesa del
gradiente**.

### Terzo modo: una rete

Torniamo al nostro problema con una rete che vede le prime e le ultime sei lettere di ogni parola, ciascuna con
la sua posizione.

| | Chi decide che cosa conta | Pesi | Risposte giuste |
|---|---|---|---|
| **Regola** | noi | 0 | 92,1% |
| **Neurone** | noi scegliamo i tratti, lui i pesi | 53 | 93,3% |
| **Rete** con tre strati di pesi | la rete, a partire dalle lettere | 22.145 | circa 94,5% |

La rete ha quattrocento volte più pesi del neurone e guadagna poco più di un punto. Su un problema semplice come
questo una regola di mezza riga basta: vale la pena ricordarsene ogni volta che qualcuno propone l'intelligenza
artificiale come soluzione a tutto. Le reti grandi sono utili dove **le regole non le sappiamo scrivere**.

---

## 5. Il *deep learning*

### "Profondo" vuol dire molti strati

Il ***deep learning***, o apprendimento profondo, usa reti con molti strati. Ogni strato combina i risultati del
precedente e costruisce tratti via via più complessi.

<figure markdown>
![Dai pixel ai bordi, alle parti, al gatto; dai token alle parti del discorso, alla sintassi, alle entità](../assets/img/L12/strati.png){ width="900" loading=lazy }
<figcaption>Schema semplificato. Nessuno dice alla rete che cosa cercare in ogni strato.</figcaption>
</figure>

Per la lingua il risultato è sorprendente. Tenney e colleghi (2019) hanno cercato in quali strati di BERT si
trovano le diverse informazioni linguistiche. Hanno trovato in media prima le parti del discorso, poi la
sintassi, poi le entità, i ruoli semantici e la coreferenza (a chi si riferisce *lui*). È quasi l'ordine dei
livelli di analisi della L09, eppure BERT non ha mai visto una grammatica: si è esercitato a indovinare parole
coperte. Il risultato va letto con cautela, perché l'ordine vale in media, e trovare un'informazione in uno
strato non dimostra che la rete la usi come faremmo noi.

### Perché proprio nel 2012?

Le idee fondamentali erano note dagli anni Ottanta. Mancavano tre cose:

- **i dati**: il Web li ha resi disponibili; **ImageNet**, per esempio, raccoglie oltre un milione di fotografie
  etichettate a mano in mille categorie per la sua gara annuale;
- **la potenza di calcolo**: le schede grafiche nate per i videogiochi (L01) eseguono migliaia di operazioni
  insieme, proprio ciò che serve a una rete;
- **le tecniche** per addestrare reti con molti strati.

Nel 2012 una rete chiamata **AlexNet** vinse la gara di ImageNet con il 15,3% di errore, contro il 26,2% del
secondo classificato (Krizhevsky et al., 2012). In pochi anni il *deep learning* si impose nel riconoscimento
vocale, nelle immagini e, dal 2014, nella traduzione (L10).

### Sempre più grandi

<figure markdown>
![Dal neurone con 53 pesi ai 175 miliardi di GPT-3](../assets/img/L12/numero-pesi.png){ width="850" loading=lazy }
<figcaption>Il numero di pesi, in scala logaritmica come nel grafico di Zipf della L09.</figcaption>
</figure>

I pesi si chiamano anche **parametri**: "un modello da 175 miliardi di parametri" ha 175 miliardi di numeri da
ritoccare durante l'addestramento. Il principio è lo stesso della tabella con sette parole.

### Architetture diverse per dati diversi

Il modo in cui i neuroni sono collegati si chiama **architettura**.

| Architettura | Come legge i dati | Usi tipici |
|---|---|---|
| **Rete convoluzionale** (CNN) | a piccole finestre che scorrono sull'immagine | immagini, OCR |
| **Rete ricorrente** (RNN) | una parola dopo l'altra, con una memoria | testo e voce, fino al 2017 circa |
| **Transformer** | tutte le parole insieme, decidendo a quali prestare attenzione | lingua, e oggi quasi tutto |

Le reti ricorrenti hanno un difetto: arrivate in fondo a una frase lunga, ricordano poco l'inizio. In *Il
**libro** che la professoressa ci aveva consigliato di leggere prima delle vacanze **è**…* il verbo si accorda
con una parola molto lontana. Il Transformer le collega direttamente, grazie all'**attenzione** che abbiamo
incontrato nella L10. Come ci riesca è l'argomento della L13.

### Che cosa si guadagna e che cosa si perde

Con il *deep learning* si affrontano compiti che nessuno saprebbe descrivere con regole, senza dover scegliere a
mano i tratti, e i risultati migliorano con più dati. Il prezzo è alto. Si perde **trasparenza**: i 53 pesi del
neurone si leggono uno per uno, i 22.145 della rete no. Per questo i modelli profondi vengono chiamati **scatole
nere** (*black box*). Si perde **controllo**, perché non sappiamo con certezza che cosa il modello abbia
imparato, come nel caso della neve. E servono dati, macchine ed energia che pochi possiedono. Di chi risponde
degli errori e di chi paga questi costi parleremo nella L15.

Ora possiamo descrivere con precisione il modello che nel Laboratorio NLP riconosce le entità: è una rete
**profonda** di tipo **Transformer** (BERT), addestrata prima in modo **auto-supervisionato** su molti testi e poi
in modo **supervisionato** su notizie annotate.

---

## Riepilogo

| Concetto | In una frase |
|---|---|
| Intelligenza artificiale | Sistemi che svolgono compiti per i quali alle persone serve intelligenza |
| Effetto AI | Quando un problema è risolto, smettiamo di chiamarlo AI |
| AI simbolica | Conoscenza e ragionamento espressi con regole scritte da persone |
| *Machine learning* | Il programma ricava un modello dagli esempi |
| Test di Turing | Misura quanto una macchina sembra umana in una conversazione |
| Effetto ELIZA | La tendenza ad attribuire comprensione a una macchina che usa il linguaggio |
| Sistema esperto | Il sapere di uno specialista scritto in regole, più un motore di inferenza |
| Sovradattamento | Il modello va bene sui dati visti e male su quelli nuovi |
| Supervisionato / non supervisionato / per rinforzo | Esempi con risposta / senza risposta / premi e penalità |
| Auto-supervisionato | Le risposte giuste sono già nel testo: si copre una parola e la si indovina |
| Neurone artificiale | Somma pesata dei tratti, seguita da una decisione |
| Rete neurale | Neuroni disposti a strati, che imparano correggendo i pesi |
| Retropropagazione | Risalire dall'errore ai pesi che l'hanno causato |
| *Deep learning* | Reti con molti strati, che costruiscono tratti sempre più complessi |

---

## Attività

**A casa (facoltativo)**

1. **Parlate con ELIZA.** Provate la [ricostruzione di ELIZA](https://anthay.github.io/eliza.html) (in inglese).
   Dopo quante battute si scopre il trucco? Cercate una frase che la faccia sembrare davvero comprensiva e una che
   la smascheri.
2. **La vostra mini-ELIZA.** Scrivete due regole da aggiungere alla tabella della sezione 2, su carta o nel codice
   Python. In quale posizione vanno messe perché funzionino? Trovate una frase a cui due regole potrebbero
   rispondere.
3. **Il percettrone a mano.** Continuate la tabella della sezione 4 con *yoga* (italiano), *strada* (italiano) e
   *movie* (inglese). Che cosa succede ai pesi? Confrontate poi i tratti di *movie* con quelli di *casa*: il
   neurone potrà mai classificarle bene tutte e due?
4. **Addestrate una rete.** Aprite [Teachable Machine](https://teachablemachine.withgoogle.com/), scegliete un
   progetto con le immagini e insegnate al computer a distinguere due oggetti con la webcam. Non serve
   registrarsi e le immagini restano sul vostro computer. Poi provate a ingannarlo: cambiate lo sfondo, la luce, la
   mano che tiene l'oggetto.
5. **Guardate una rete imparare.** In [TensorFlow Playground](https://playground.tensorflow.org/) scegliete, tra i
   dati, quello con quattro riquadri alternati: è il problema dell'accordo. Togliete tutti gli strati intermedi e
   premete *play*; poi aggiungetene uno con quattro neuroni. Che cosa cambia?

??? success "Soluzione dell'attività 3"
    Con i pesi 1 e −1, *yoga* ha V = 1 e K = 1: la somma è 0, la risposta è *inglese*, sbagliata. I pesi
    diventano 2 e 0. *strada* (V = 1, K = 0) dà 2: *italiano*, giusto. *movie* (V = 1, K = 0) dà 2: *italiano*,
    sbagliato. I pesi scendono a 1 e 0. Poiché *movie* e *casa* hanno gli stessi tratti, per il neurone sono la
    stessa parola: nessuna coppia di pesi può dare risposte diverse. Servono altri tratti.

---

## Mettetevi alla prova

**1.** Quale relazione c'è tra intelligenza artificiale, *machine learning* e *deep learning*?

- A. Sono tre nomi per la stessa cosa
- B. Il *deep learning* è una parte del *machine learning*, che è una parte dell'intelligenza artificiale
- C. L'intelligenza artificiale è una parte del *deep learning*
- D. Il *machine learning* ha sostituito l'intelligenza artificiale

??? success "Soluzione"
    **B.** Sono insiemi contenuti uno nell'altro. Esistono sistemi di AI che non imparano, come ELIZA, e sistemi
    di *machine learning* senza reti profonde, come il nostro neurone.

**2.** Che cosa misura il test di Turing?

- A. La velocità di calcolo di un computer
- B. La quantità di conoscenze di un sistema
- C. La capacità di una macchina di sembrare umana in una conversazione scritta
- D. La capacità di un sistema di imparare dagli esempi

??? success "Soluzione"
    **C.** Il test non dice nulla su altre forme di intelligenza. Nello studio di Jones e Bergen, lo stesso tipo
    di sistema ottiene risultati molto diversi se gli si chiede o no di recitare un personaggio.

**3.** Un'utente si confida con un chatbot e ha l'impressione che il programma la capisca e tenga a lei. Di che
cosa è un esempio?

- A. Effetto ELIZA
- B. Sovradattamento
- C. Effetto AI
- D. Apprendimento per rinforzo

??? success "Soluzione"
    **A.** È la tendenza ad attribuire comprensione ed emozioni a una macchina che usa il linguaggio.

**4.** Un modello riconosce correttamente tutte le 500 recensioni su cui è stato addestrato, ma solo il 60% di
quelle nuove. Che cosa è successo?

- A. Il modello è troppo piccolo
- B. Le recensioni nuove sono scritte male
- C. Il modello è andato in sovradattamento: ha imparato a memoria gli esempi
- D. Il modello usa l'apprendimento non supervisionato

??? success "Soluzione"
    **C.** Va bene sui dati visti e male su quelli nuovi. Di solito si rimedia con più esempi, oppure con un modello
    più semplice.

**5.** Un programma riceve 10.000 lettere senza nessuna etichetta e le divide in gruppi simili tra loro. Quale
tipo di apprendimento usa?

- A. Supervisionato
- B. Non supervisionato
- C. Per rinforzo
- D. Nessuno: è un sistema esperto

??? success "Soluzione"
    **B.** Non ci sono risposte giuste da imitare. Il significato dei gruppi lo decide chi legge i risultati.

**6.** Come impara un neurone artificiale?

- A. Riceve nuove regole scritte da un programmatore
- B. Memorizza tutte le parole che ha visto
- C. Corregge i propri pesi quando dà una risposta sbagliata
- D. Aumenta il numero dei propri strati

??? success "Soluzione"
    **C.** Se la risposta è sbagliata, i pesi vengono ritoccati nella direzione che riduce l'errore.

**7.** Che cosa vuol dire "profondo" in *deep learning*?

- A. Che il sistema capisce a fondo i dati
- B. Che la rete ha molti strati
- C. Che i dati di addestramento sono molto numerosi
- D. Che il sistema è difficile da programmare

??? success "Soluzione"
    **B.** Ogni strato lavora sui risultati del precedente e costruisce tratti via via più complessi.

**8.** Perché BERT si può addestrare su enormi quantità di testo senza che nessuno lo annoti?

- A. Perché usa regole grammaticali scritte da linguisti
- B. Perché i testi del Web sono già annotati
- C. Perché si coprono alcune parole e il modello deve indovinarle: la risposta giusta è il testo originale
- D. Perché riceve un premio per ogni testo letto

??? success "Soluzione"
    **C.** È l'apprendimento auto-supervisionato. L'annotazione serve solo nella seconda fase, quando il modello
    viene specializzato su un compito come il riconoscimento delle entità.

---

## Per approfondire

- Turing, A. M. (1950). Computing machinery and intelligence. *Mind*, *59*(236), 433–460.
  [doi:10.1093/mind/LIX.236.433](https://doi.org/10.1093/mind/LIX.236.433)
- McCarthy, J., Minsky, M. L., Rochester, N., & Shannon, C. E. (2006). A proposal for the Dartmouth summer
  research project on artificial intelligence, August 31, 1955. *AI Magazine*, *27*(4), 12–14.
  [doi:10.1609/aimag.v27i4.1904](https://doi.org/10.1609/aimag.v27i4.1904)
- Haenlein, M., & Kaplan, A. (2019). A brief history of artificial intelligence: On the past, present, and future of
  artificial intelligence. *California Management Review*, *61*(4), 5–14.
  [doi:10.1177/0008125619864925](https://doi.org/10.1177/0008125619864925)
- Jones, C. R., & Bergen, B. K. (2026). Large language models pass a standard three-party Turing test.
  *Proceedings of the National Academy of Sciences*.
  [doi:10.1073/pnas.2524472123](https://doi.org/10.1073/pnas.2524472123). Le percentuali della tabella vengono
  dalla versione ad accesso aperto: [doi:10.48550/arXiv.2503.23674](https://doi.org/10.48550/arXiv.2503.23674)
- Searle, J. R. (1980). Minds, brains, and programs. *Behavioral and Brain Sciences*, *3*(3), 417–424.
  [doi:10.1017/S0140525X00005756](https://doi.org/10.1017/S0140525X00005756)
- Bender, E. M., & Koller, A. (2020). Climbing towards NLU: On meaning, form, and understanding in the age of
  data. In *Proceedings of ACL 2020* (pp. 5185–5198).
  [doi:10.18653/v1/2020.acl-main.463](https://doi.org/10.18653/v1/2020.acl-main.463)
- Weizenbaum, J. (1966). ELIZA: A computer program for the study of natural language communication between man and
  machine. *Communications of the ACM*, *9*(1), 36–45.
  [doi:10.1145/365153.365168](https://doi.org/10.1145/365153.365168)
- Lane, R., Hay, A., Schwarz, A., Berry, D. M., & Shrager, J. (2025). ELIZA reanimated: The world's first chatbot
  restored on the world's first time sharing system. *arXiv*.
  [doi:10.48550/arXiv.2501.06707](https://doi.org/10.48550/arXiv.2501.06707)
- Shortliffe, E. H., & Buchanan, B. G. (1975). A model of inexact reasoning in medicine. *Mathematical
  Biosciences*, *23*(3–4), 351–379.
  [doi:10.1016/0025-5564(75)90047-4](https://doi.org/10.1016/0025-5564(75)90047-4)
- Yu, V. L., Fagan, L. M., Wraith, S. M., et al. (1979). Antimicrobial selection by a computer: A blinded
  evaluation by infectious diseases experts. *JAMA*, *242*(12), 1279–1282.
  [doi:10.1001/jama.1979.03300120033020](https://doi.org/10.1001/jama.1979.03300120033020)
- Campbell, M., Hoane, A. J., & Hsu, F. (2002). Deep Blue. *Artificial Intelligence*, *134*(1–2), 57–83.
  [doi:10.1016/S0004-3702(01)00129-1](https://doi.org/10.1016/S0004-3702(01)00129-1)
- Mitchell, T. M. (1997). *Machine Learning*. McGraw-Hill.
- Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). "Why should I trust you?": Explaining the predictions of any
  classifier. In *Proceedings of KDD 2016* (pp. 1135–1144).
  [doi:10.1145/2939672.2939778](https://doi.org/10.1145/2939672.2939778)
- Silver, D., Huang, A., Maddison, C. J., et al. (2016). Mastering the game of Go with deep neural networks and
  tree search. *Nature*, *529*, 484–489. [doi:10.1038/nature16961](https://doi.org/10.1038/nature16961)
- McCulloch, W. S., & Pitts, W. (1943). A logical calculus of the ideas immanent in nervous activity. *Bulletin of
  Mathematical Biophysics*, *5*, 115–133. [doi:10.1007/BF02478259](https://doi.org/10.1007/BF02478259)
- Rosenblatt, F. (1958). The perceptron: A probabilistic model for information storage and organization in the
  brain. *Psychological Review*, *65*(6), 386–408. [doi:10.1037/h0042519](https://doi.org/10.1037/h0042519)
- Minsky, M., & Papert, S. (1969). *Perceptrons*. MIT Press.
  [doi:10.7551/mitpress/11301.001.0001](https://doi.org/10.7551/mitpress/11301.001.0001)
- Rumelhart, D. E., Hinton, G. E., & Williams, R. J. (1986). Learning representations by back-propagating errors.
  *Nature*, *323*, 533–536. [doi:10.1038/323533a0](https://doi.org/10.1038/323533a0)
- LeCun, Y., Bengio, Y., & Hinton, G. (2015). Deep learning. *Nature*, *521*, 436–444.
  [doi:10.1038/nature14539](https://doi.org/10.1038/nature14539)
- Deng, J., Dong, W., Socher, R., Li, L.-J., Li, K., & Fei-Fei, L. (2009). ImageNet: A large-scale hierarchical
  image database. In *CVPR 2009* (pp. 248–255).
  [doi:10.1109/CVPR.2009.5206848](https://doi.org/10.1109/CVPR.2009.5206848)
- Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2017). ImageNet classification with deep convolutional neural
  networks. *Communications of the ACM*, *60*(6), 84–90 (ed. orig. 2012).
  [doi:10.1145/3065386](https://doi.org/10.1145/3065386)
- Tenney, I., Das, D., & Pavlick, E. (2019). BERT rediscovers the classical NLP pipeline. In *Proceedings of ACL
  2019* (pp. 4593–4601). [doi:10.18653/v1/P19-1452](https://doi.org/10.18653/v1/P19-1452)

Per cominciare, in italiano: Cristianini (2023), *La scorciatoia*, e Mitchell, M. (2022), *L'intelligenza
artificiale. Una guida per esseri umani pensanti*. Elenco completo in
[Letture e materiali](../letture.md#blocco-d-intelligenza-artificiale-e-llm).

## Parole chiave

[Intelligenza artificiale](../glossario.md#intelligenza-artificiale) ·
[AI simbolica](../glossario.md#ai-simbolica) ·
[Test di Turing](../glossario.md#test-di-turing) ·
[Stanza cinese](../glossario.md#stanza-cinese) ·
[Effetto ELIZA](../glossario.md#effetto-eliza) ·
[Sistema esperto](../glossario.md#sistema-esperto) ·
[Inverno dell'AI](../glossario.md#inverno-dellai) ·
[Machine learning](../glossario.md#machine-learning) ·
[Apprendimento supervisionato](../glossario.md#apprendimento-supervisionato) ·
[Apprendimento non supervisionato](../glossario.md#apprendimento-non-supervisionato) ·
[Apprendimento per rinforzo](../glossario.md#apprendimento-per-rinforzo) ·
[Apprendimento auto-supervisionato](../glossario.md#apprendimento-auto-supervisionato) ·
[Sovradattamento](../glossario.md#sovradattamento) ·
[Neurone artificiale](../glossario.md#neurone-artificiale) ·
[Rete neurale](../glossario.md#rete-neurale) ·
[Retropropagazione](../glossario.md#retropropagazione) ·
[Deep learning](../glossario.md#deep-learning) ·
[Parametro](../glossario.md#parametro) ·
[Transformer](../glossario.md#transformer)
