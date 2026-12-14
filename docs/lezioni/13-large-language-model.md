# L13 · Come funziona un Large Language Model

<p class="meta">Online · 2 ore · Blocco D — Intelligenza artificiale e LLM</p>

!!! abstract "In sintesi"
    Dal 2022, quando si parla di intelligenza artificiale, si intende quasi sempre l'**AI generativa**: sistemi che
    producono testi, immagini, voci e video a partire da una richiesta scritta. In questa lezione partiamo da qui:
    vediamo che cosa si può generare, come nasce un'immagine e perché oggi "usare l'AI" vuol dire quasi sempre usare un
    ***Large Language Model*** (LLM). Poi entriamo nell'LLM: una rete neurale molto grande, addestrata a **prevedere il
    pezzo di testo successivo**. Vediamo come genera un testo un **token** alla volta, perché lo stesso testo costa più
    token in italiano che in inglese, come legge il contesto e perché il *prompt* conta, attraverso quali fasi un modello
    diventa un chatbot e perché a volte inventa fatti, citazioni e sentenze.

<div class="slides-embed">
  <iframe src="../../slides/L13.html" title="Slide della lezione 13" loading="lazy" allowfullscreen></iframe>
</div>
<p class="slides-links">
  <a class="md-button" href="../../slides/L13.html" target="_blank" rel="noopener">Slide a schermo intero</a>
  <a class="md-button" href="../../slides/L13.pdf" target="_blank" rel="noopener">Slide in PDF</a>
</p>

## Obiettivi

Alla fine della lezione saprete:

- spiegare che cosa si intende per **AI generativa** e in che cosa un modello che genera si distingue da uno che
  classifica;
- descrivere a grandi linee come si genera un'immagine e che cos'è un modello **multimodale**;
- spiegare che cosa vuol dire che un LLM **prevede il token successivo** e come da questa previsione nasce un testo;
- spiegare a che cosa serve la **temperatura** e perché la stessa domanda può avere risposte diverse;
- dire che cos'è un **token**, come si costruisce un vocabolario di token e perché l'italiano richiede più token
  dell'inglese;
- descrivere a parole il **meccanismo di attenzione** e il ruolo della **finestra di contesto**, e spiegare perché il
  *prompt* cambia la risposta;
- distinguere **pre-addestramento**, ***fine-tuning*** e **feedback umano**;
- spiegare perché i modelli producono **allucinazioni** e in quali casi il rischio è più alto.

!!! info "I dati degli esempi"
    Le probabilità e i testi generati vengono da modelli molto semplici che abbiamo costruito noi sul treebank UD
    Italian-ISDT della L09 (circa 300.000 parole di giornali e testi giuridici). I conteggi dei token sono stati fatti
    con i tokenizzatori pubblici di GPT-2, GPT-4 e GPT-4o sulle 1.000 frasi dei treebank **PUD**, che esistono in
    versione italiana e inglese con lo stesso contenuto.

---

## 1. L'AI generativa

### Che cosa intendiamo oggi con "AI"

Nella L12 l'intelligenza artificiale era un campo molto ampio, che comprendeva ELIZA, Deep Blue, i filtri antispam e
il riconoscitore di entità della L11. Il 30 novembre 2022 è uscito **ChatGPT**, e da quel momento nel discorso pubblico
"AI" vuol dire soprattutto **AI generativa**: sistemi che producono contenuti nuovi (testi, immagini, voci, musica,
video, codice) a partire da una richiesta scritta in linguaggio naturale, il *prompt*, e che chiunque può usare senza
saper programmare.

### Classificare o generare

I sistemi che abbiamo visto nella L11 e nella L12 **classificano**: a una recensione assegnano l'etichetta *positiva* o
*negativa*, a una parola l'etichetta *italiano* o *inglese*. Le risposte possibili sono poche, e ciascuna è giusta o
sbagliata. Un modello **generativo** riceve invece una richiesta come *scrivi una recensione positiva di questo romanzo*
e produce un testo nuovo, che prima non esisteva. Le risposte possibili sono praticamente infinite, e valutarle è più
difficile: è buona? è fedele? è vera? Anche un modello generativo impara dagli esempi, ma invece di scegliere
un'etichetta costruisce qualcosa un pezzo alla volta.

### Che cosa si può generare

| Che cosa | Esempi noti | Come funziona, in breve |
|---|---|---|
| Testo | ChatGPT, Claude, Gemini, Le Chat | un LLM: un token alla volta |
| Immagini | Midjourney, DALL·E, Stable Diffusion | dal rumore all'immagine, guidati dal testo |
| Voce e musica | sintesi vocale, Suno | suono generato a piccoli frammenti |
| Video | Sora, Veo | come le immagini, ma in sequenza |
| Codice | assistenti alla programmazione | un LLM addestrato anche su programmi |

I nomi dei prodotti cambiano in fretta; le idee su cui si basano molto meno.

### Oggi l'AI è (quasi) sempre un LLM

Quando oggi qualcuno dice "uso l'AI", quasi sempre intende un *Large Language Model*, o un sistema costruito attorno a
uno. Compiti che fino a pochi anni fa richiedevano sistemi diversi, ciascuno addestrato apposta, oggi si chiedono a un
solo modello scrivendo una richiesta.

| Prima: un sistema per ogni compito | Oggi: un LLM a cui lo si chiede |
|---|---|
| un traduttore automatico (L10) | *Traduci questo paragrafo* |
| un riconoscitore di entità (L11) | *Elenca i luoghi citati nel testo* |
| un classificatore di sentiment (L11) | *Il tono di questa lettera è ostile?* |
| un correttore ortografico | *Correggi gli errori* |

Anche le immagini si chiedono scrivendo: molti generatori di immagini sono integrati nei chatbot, oppure sono essi
stessi modelli multimodali. Per questo, da qui alla fine del corso, parleremo soprattutto di LLM.

### Come si genera un'immagine

<figure markdown>
![Cinque riquadri: dal rumore puro emerge a poco a poco l'immagine di una casetta rossa su un prato](../assets/img/L13/diffusione.png){ width="900" loading=lazy }
<figcaption>Schema illustrativo della generazione per diffusione.</figcaption>
</figure>

La maggior parte dei generatori di immagini usa **modelli di diffusione** (Ho et al., 2020). Si parte da un'immagine
fatta solo di rumore, come lo schermo di un vecchio televisore senza segnale, e la si ripulisce a piccoli passi; a ogni
passo una rete neurale decide che cosa togliere, guidata dal testo della richiesta. Per addestrarla si prendono milioni
di immagini con la loro didascalia, le si sporcano con quantità crescenti di rumore e si insegna alla rete a
ripulirle. È un po' come vedere forme nelle nuvole, sapendo però che cosa cercare.

### I modelli multimodali

Un modello **multimodale** tratta insieme testo e immagini, e talvolta suoni: può descrivere una fotografia, leggere un
grafico o trascrivere un documento manoscritto, con errori simili a quelli dell'OCR della L11. L'idea è trasformare
tutto in token. Un'immagine si divide in piccoli quadrati (*patch*), ciascuno dei quali diventa un vettore, come una
parola (Dosovitskiy et al., 2021); un suono si divide in frammenti brevi; un video è una sequenza di immagini. Per
collegare parole e immagini si addestrano modelli su milioni di immagini accompagnate da una didascalia (Radford et
al., 2021).

<figure markdown>
![Un'immagine di una casa divisa in una griglia di 14 per 14 quadratini; ogni quadratino diventa un token](../assets/img/L13/patch.png){ width="800" loading=lazy }
<figcaption>Un'immagine di 224 × 224 pixel tagliata in quadratini da 16 × 16 diventa una sequenza di 196 "token".
Schema illustrativo.</figcaption>
</figure>

### Generato non vuol dire vero

Un'immagine generata può sembrare una fotografia, una voce generata può sembrare quella di una persona reale. Circolano
foto di eventi mai accaduti presentate come notizie, voci clonate usate per truffe telefoniche, video in cui qualcuno
dice cose mai dette (*deepfake*). Per le immagini vale ciò che vedremo per i testi: il modello produce qualcosa di
plausibile, non qualcosa di documentato. Delle regole e delle responsabilità parleremo nella L15.

---

## 2. Che cos'è un LLM

Un LLM è una rete neurale molto grande, addestrata a prevedere il pezzo di testo successivo su moltissimi testi, e poi
istruita a conversare. *Large* si riferisce ai miliardi di pesi da regolare (L12); *language* al fatto che impara solo
dal testo scritto, in molte lingue; *model* al fatto che produce una previsione di come continua un testo. Prevedere la
parola successiva lo abbiamo già fatto nella L10, contando: un LLM fa la stessa cosa con una rete neurale e un contesto
molto più lungo.

### Dalla probabilità al testo

<figure markdown>
![Il testo entra nel modello, il modello calcola le probabilità della parola successiva, la parola scelta si aggiunge al testo](../assets/img/L13/ciclo.png){ width="850" loading=lazy }
</figure>

Il modello non prepara una risposta intera. Calcola le probabilità del token successivo, ne sceglie uno, lo aggiunge al
testo e ricomincia, finché non produce un segnale di fine. Un modello che funziona così si dice **autoregressivo**.
Ogni parola di una risposta, anche lunga, è il risultato di un nuovo calcolo su tutto il testo precedente.

### Scegliere: la temperatura

Se il modello prendesse sempre la parola più probabile, i testi sarebbero ripetitivi e prevedibili. Di solito la
parola viene **estratta a sorte**, dando più possibilità a quelle più probabili. Un parametro, la **temperatura**,
regola quanto rischiare. Nel nostro corpus di giornali italiani (L09), per esempio, dopo *il presidente della* la
parola *repubblica* ha il 49,5% di probabilità, *commissione* il 14,4%, *camera* il 10,3%.

<figure markdown>
![Con temperatura bassa «repubblica» sale all'82%; con temperatura alta le probabilità si avvicinano tra loro](../assets/img/L13/temperatura.png){ width="900" loading=lazy }
<figcaption>Le stesse probabilità con tre temperature diverse. Elaborazione nostra.</figcaption>
</figure>

Con una temperatura bassa il modello sceglie quasi sempre la parola più probabile, ed è adatto a compiti precisi; con
una temperatura alta le scelte meno probabili diventano più frequenti, e il testo diventa più vario e più rischioso.
Per questo la stessa domanda, ripetuta, dà risposte diverse.

Un paragone aiuta. Con temperatura bassa il modello si comporta come chi al ristorante ordina sempre il piatto più
richiesto; con temperatura alta come chi sceglie a caso dal menu, anche i piatti che nessuno ordina. Una temperatura
bassa va bene per tradurre o per rispondere a domande precise, una più alta per cercare idee o giocare con le parole.
Nei chatbot di solito la temperatura non si vede: la sceglie il servizio.

### Più contesto, testo più plausibile

Proviamo a generare testo con un modello ancora più semplice, che guarda solo le ultime *k* lettere. Lo abbiamo
addestrato sullo stesso corpus e gli abbiamo fatto continuare *Il presidente della*.

| *k* | Testo generato |
|---|---|
| 1 | *deli cha de nantoderi 16 co ce a corchiauco viltend…* |
| 3 | *dello più faccolte, sequesta il mento tria, sistri elisce…* |
| 8 | *volante, vice presidente della sua maniera significative legate alla fine non causate da nemici, Umberto Bossi.* |

Con una lettera di contesto il risultato è casuale. Con tre compaiono parole inventate che però sembrano italiane
(*faccolte*, *sequesta*). Con otto le parole sono vere e la frase è quasi grammaticale, ma non vuol dire nulla.
Allungando il contesto il testo diventa più plausibile; il significato e la verità non entrano mai nel calcolo.

### Che cosa cambia in un LLM

| | *n*-grammi (L10) | LLM |
|---|---|---|
| **Contesto** | le ultime due o tre parole | migliaia o centinaia di migliaia di token |
| **Somiglianze** | *gatto* e *micio* sono due parole estranee | vettori: ciò che vale per una parola vale anche per quelle simili |
| **Dati** | un corpus | una parte enorme del testo scritto disponibile |

Il risultato è così buono da sembrare un'altra cosa. Resta però la previsione del seguito di un testo. Per prevedere
bene, d'altra parte, servono molte conoscenze: completare *Il Nome della rosa è stato scritto da…* richiede un fatto,
*se un treno parte alle 9 e il viaggio dura 2 ore, arriva alle…* richiede un calcolo, *«Ho perso il treno», disse, e
si sentì…* richiede di immaginare uno stato d'animo. Un modello che migliora nella previsione impara, in qualche forma,
un po' di tutto questo. Se si possa dire che "capisce" è una questione aperta, come abbiamo visto con la stanza cinese
nella L12 (Shanahan, 2024).

---

## 3. I token

### Il modello non vede parole

Prima di entrare nel modello il testo viene diviso in **token**: parole intere, pezzi di parola, segni di
punteggiatura. Ogni token ha un numero in un vocabolario fisso, che per GPT-4o conta circa 200.000 voci. Il modello
lavora solo con questi numeri.

<figure markdown>
![La stessa frase in italiano diventa 14 token, in inglese 13](../assets/img/L13/token-frasi.png){ width="900" loading=lazy }
<figcaption>La stessa frase divisa in token dal tokenizzatore di GPT-4o. Il puntino indica uno spazio, che fa parte
del token.</figcaption>
</figure>

| Parola | Token (GPT-4o) |
|---|---|
| *cat* | cat |
| *gatto* | g · atto |
| *we were eating* | we · were · eating |
| *mangiavamo* | m · angi · av · amo |
| *l'università* | l · 'univers · ità |
| *precipitevolissimevolmente* | prec · ip · ite · vol · issime · vol · mente |

I pezzi non corrispondono ai morfemi che studiereste in una grammatica: *mangiavamo* non viene diviso in *mangi- ·
-avamo*. Sono semplicemente le sequenze di lettere più frequenti nei dati usati per costruire il tokenizzatore.

### Da dove vengono i pezzi

L'algoritmo più diffuso si chiama ***byte-pair encoding*** (BPE; Sennrich et al., 2016). Si parte dalle singole
lettere, si cerca la coppia di simboli che compare più spesso nel corpus e la si fonde in un simbolo nuovo; poi si
ripete, decine di migliaia di volte. Le sequenze frequenti diventano un solo token, quelle rare restano in pezzi. Se il
corpus usato per costruire il vocabolario è soprattutto inglese, i pezzi lunghi toccano all'inglese.

Vediamolo su un minicorpus di otto parole: *gatto* (8 occorrenze), *gatti* (6), *gatta* (4), *gattino* (3), *mangio*
(5), *mangia* (4), *mangiamo* (3), *mangiato* (3). La coppia più frequente è *a + t* (24 volte) e viene fusa per prima;
poi *g + at*, poi *gat + t*, poi *m + a*, *ma + n*, *man + g*, *mang + i*. Dopo sette passi sono comparsi i pezzi
*gatt-* e *mangi-*: nessuno li ha cercati, sono le sequenze più frequenti. Con un corpus vero a volte i pezzi coincidono
con la morfologia, molto spesso no.

È la stessa idea del **codice Morse**, in cui le lettere più frequenti hanno i codici più corti (la *E* è un solo
punto, la *Q* è *− − · −*): ciò che è frequente costa poco, ciò che è raro costa molto. Il punto è quali dati si usano
per decidere che cosa è frequente.

### L'italiano costa di più

Abbiamo contato i token delle 1.000 frasi dei treebank PUD, che hanno lo stesso contenuto in italiano e in inglese.

<figure markdown>
![Le stesse frasi richiedono in italiano 1,86 volte i token dell'inglese con GPT-2, 1,54 con GPT-4, 1,37 con GPT-4o](../assets/img/L13/costo-lingue.png){ width="800" loading=lazy }
<figcaption>Token necessari per le stesse 1.000 frasi. Elaborazione nostra su UD Italian-PUD e UD English-PUD.</figcaption>
</figure>

Il testo italiano ha solo il 12% di caratteri in più, quindi gran parte della differenza dipende dal tokenizzatore. Il
divario si è ridotto con i modelli più recenti, che hanno vocabolari più grandi e più multilingui, ma non è sparito:
con GPT-4o l'italiano richiede 1,64 token per parola, l'inglese 1,25.

La differenza ha conseguenze pratiche. I servizi a pagamento si pagano a token; la memoria di lavoro del modello si
misura in token, e quindi si riempie prima; e poiché il modello genera un token alla volta, più token vogliono dire più
tempo. Per altre lingue la situazione è molto peggiore: Petrov e colleghi (2023) hanno trovato differenze fino a 15
volte tra lingue diverse per lo stesso testo.

Un tempo il telegramma si pagava a parola, e per questo si scriveva *ARRIVO DOMANI STOP*. I modelli si pagano a token.
Con i rapporti misurati sulle frasi PUD, una cartella editoriale (1.800 battute, circa 300 parole) richiede circa 375
token in inglese e circa 490 in italiano: un terzo in più da pagare, da aspettare e da far stare nella memoria del
modello.

### Che cosa il modello non vede

Una domanda famosa: quante *r* ci sono in *strawberry*? Per anni molti chatbot hanno sbagliato. Il motivo è che il
modello riceve *st · raw · berry*, cioè tre numeri, e le lettere che li compongono non le vede, a meno di averle
imparate per ciascun token. Per la stessa ragione i modelli faticano con le rime e le sillabe (*cuore* e *amore* sono
token senza nulla in comune), con gli anagrammi e con alcuni calcoli: *2026* diventa *202 · 6*.

---

## 4. Come il modello legge il contesto

### Dal token al vettore

Ogni token diventa un vettore, come le parole di word2vec nella L10. Ricordate però il limite di word2vec: un solo
vettore per forma. *Pesca* ha lo stesso vettore in *ho mangiato una pesca matura* e in *domenica andiamo a pesca sul
lago*. Il Transformer (Vaswani et al., 2017) risolve il problema ricalcolando il vettore di ogni token in base alle
altre parole del testo.

### L'attenzione

Il meccanismo che lo permette si chiama **attenzione**. Per ogni token il modello si chiede quali altre parole del
testo gli servono in quel momento.

<figure markdown>
![Dal verbo «è» partono frecce verso le parole precedenti; la più spessa va a «libro»](../assets/img/L13/attenzione.png){ width="850" loading=lazy }
<figcaption>Schema illustrativo: per accordarsi, il verbo guarda soprattutto il suo soggetto, anche se è lontano. I
pesi sono inventati per l'esempio.</figcaption>
</figure>

Così *pesca* accanto a *matura* diventa "il frutto", accanto a *lago* "lo sport". Un esempio classico mostra perché serve guardare tutta la frase.

<figure markdown>
![In «il trofeo non entra nella valigia perché è troppo grande» il soggetto di «è» è il trofeo; con «piccola» è la valigia](../assets/img/L13/winograd.png){ width="900" loading=lazy }
</figure>

Basta cambiare l'ultima parola e *è* si riferisce a un'altra cosa. Per capirlo bisogna mettere insieme *grande* o
*piccola*, *trofeo*, *valigia* e una conoscenza del mondo (gli oggetti grandi non entrano in quelli piccoli). Frasi di
questo tipo, gli **schemi di Winograd** (Levesque et al., 2012), sono state per anni un banco di prova difficile per le
macchine.

### La finestra di contesto

Il modello vede una quantità limitata di testo, la **finestra di contesto**, che si misura in token. GPT-2, nel 2019,
vedeva 1.024 token, qualche pagina; i modelli attuali arrivano a centinaia di migliaia, l'equivalente di interi libri.
Dentro la finestra c'è tutto: le istruzioni nascoste con cui il servizio prepara il modello, i documenti che caricate,
la conversazione fino a quel punto. Fuori dalla finestra il modello non ricorda nulla, e ogni nuova conversazione
riparte da zero, salvo le funzioni di "memoria" che rimettono nel contesto informazioni salvate in precedenza.

Per avere un'idea delle dimensioni: una cartella in italiano vale circa 490 token. La finestra di GPT-2 conteneva
quindi due cartelle, un articolo di giornale; una finestra di 128.000 token ne contiene circa 260, un romanzo; una di un
milione circa 2.000. Si può immaginare il modello che legge su una lavagna: quando è piena, ciò che sta all'inizio si
cancella. In una conversazione molto lunga le istruzioni iniziali possono perdersi o pesare meno.

### Perché il *prompt* conta

Se il modello legge tutto il contesto, tutto ciò che scriviamo nel *prompt* cambia le probabilità di ciò che verrà
dopo. Chiedete di tradurre *She sat by the bank*: *bank* può essere la *banca* o la *riva*, e il modello deve
indovinare. Se il prompt comincia con *Siamo in canoa sul fiume*, *riva* diventa molto più probabile. Allo stesso
modo *spiega che cos'è una metafora* porta a una definizione da manuale, mentre *spiega che cos'è una metafora a una
bambina di otto anni* rende più probabili parole semplici e un esempio quotidiano. Un buon prompt dà al modello il
contesto che una persona avrebbe già in testa.

Spesso conviene mostrare invece di spiegare. Il modello continua le regolarità che vede, e basta qualche esempio:

```text
Manzoni → I promessi sposi
Verga → I Malavoglia
Deledda →
```

Non c'è nessuna istruzione, eppure il seguito più probabile è il titolo di un romanzo di Grazia Deledda, nello stesso
formato. In un prompt servono quindi **contesto**, **obiettivo**, **formato** ed **esempi**: come metterli insieme è
l'argomento della L14.

---

## 5. Dal modello al chatbot

<figure markdown>
![Pre-addestramento, fine-tuning e feedback umano: le tre fasi che trasformano un modello di base in un chatbot](../assets/img/L13/chatbot.png){ width="900" loading=lazy }
</figure>

### Pre-addestramento

La prima fase è la più costosa. Il modello legge migliaia di miliardi di token presi dal Web, da libri, da articoli
scientifici e da codice, e si esercita sempre sullo stesso compito: indovinare il token successivo. È l'apprendimento
auto-supervisionato della L12. Servono settimane o mesi di calcolo su migliaia di processori, con costi economici e
ambientali di cui parleremo nella L15.

Le quantità sono difficili da immaginare. Llama 3, un modello pubblicato da Meta nel 2024, è stato pre-addestrato su
circa 15.000 miliardi di token (Grattafiori et al., 2024). Una persona che leggesse otto ore al giorno, tutti i giorni,
a 300 parole al minuto, impiegherebbe più di 200.000 anni. Eppure il modello sbaglia cose che un bambino sa; e ciò che
c'è nei dati, come ciò che manca, diventa il suo mondo (ne parleremo nella L15).

Il risultato è un **modello di base**, che sa continuare qualsiasi testo in modo plausibile ma non sa ancora
conversare. Se gli si scrive *Qual è la capitale della Francia?*, può continuare con altre domande, come se il testo
fosse l'inizio di un questionario. Già GPT-3 mostrava però che un modello di base, con qualche esempio nel testo, sa
imitare molti compiti (Brown et al., 2020).

### *Fine-tuning* sulle istruzioni

Nella seconda fase l'addestramento continua su esempi di conversazione scritti da persone: un utente chiede qualcosa,
un assistente risponde bene. Il modello impara un genere testuale, il dialogo tra un utente e un assistente
disponibile. Vale la pena ricordarlo: una conversazione con un chatbot è un unico testo, che contiene le istruzioni del
servizio, le vostre domande e le risposte precedenti, e che il modello continua.

Quello che il modello riceve è davvero un unico testo, più o meno così:

```text
[SISTEMA] Sei un assistente gentile. Oggi è il 14 dicembre 2026.
[UTENTE] Mi riassumi questo articolo? …
[ASSISTENTE] Certo. L'articolo sostiene che…
[UTENTE] Più breve, per favore.
[ASSISTENTE]
```

Il modello continua il copione dal punto in cui si ferma. Le istruzioni di sistema le scrive chi offre il servizio:
l'utente non le vede, ma condizionano ogni risposta. Anche la data di oggi il modello la conosce solo se è scritta lì.

Un'analogia utile è quella dell'attore (Shanahan et al., 2023). Con il pre-addestramento l'attore ha letto tutta la
biblioteca e sa imitare qualsiasi voce, dal giornalista al poeta al provocatore dei forum. Con il *fine-tuning* riceve
una parte da recitare, quella dell'assistente disponibile e preciso. Con il feedback umano recita davanti a un pubblico
che applaude o fischia, e si adatta. Un buon attore recita bene la parte dell'esperto anche quando non conosce la
risposta.

### Il feedback umano

Nella terza fase alcune persone leggono due risposte alla stessa domanda e indicano la migliore. Il modello viene
premiato quando produce risposte simili a quelle preferite: è l'apprendimento per rinforzo della L12, con il feedback
umano (in inglese *reinforcement learning from human feedback*, RLHF). L'effetto è forte: Ouyang e colleghi (2022)
hanno mostrato che le risposte di un modello così addestrato, con 1,3 miliardi di parametri, venivano preferite a
quelle di GPT-3, cento volte più grande. C'è anche un rovescio: il modello impara a dare risposte che piacciono, e ciò
che piace a chi valuta non sempre coincide con ciò che è vero o utile.

Se il pubblico applaude chi gli dà ragione, l'attore impara a dare ragione. Sharma e colleghi (2023) hanno osservato
questa **piaggeria** (*sycophancy*) in diversi assistenti: quando l'utente dichiara di preferire una tesi, la
valutazione del modello si sposta verso quella tesi; quando l'utente chiede *"sei sicuro?"*, il modello a volte ritratta
una risposta giusta. Per chi studia la conseguenza è pratica: chiedere *"va bene la mia tesi?"* non è un buon modo per
ottenere una critica. Ci torneremo nella L14.

### Modelli che "ragionano" e strumenti

Dal 2024 molti modelli, prima di rispondere, scrivono una lunga serie di passaggi intermedi. Anche questo è previsione
di token: scrivere i passaggi aiuta perché ogni token successivo può guardare quelli già scritti. Questi modelli vengono
addestrati con il rinforzo su problemi con una soluzione verificabile, come esercizi di matematica o di
programmazione, e funzionano meglio sui problemi a più passi. Consumano però molti più token, e i passaggi scritti non
sono necessariamente il vero motivo della risposta finale.

Un chatbot di oggi, inoltre, raramente è solo un modello. Può cercare sul Web, leggere i documenti che caricate o
eseguire del codice per fare calcoli. Il meccanismo è sempre lo stesso: il modello genera un testo speciale (per
esempio una richiesta di ricerca), il sistema esegue l'azione e aggiunge il risultato al contesto. Le risposte con
fonti si possono verificare; come farlo è l'argomento della L14.

---

## 6. Le "allucinazioni"

### Plausibile non vuol dire vero

Facciamo generare al nostro modello a trigrammi qualche frase che comincia con *il presidente*. Una delle frasi
ottenute è:

> *il presidente del senato può sostituire il presidente della camera ed ex presidente del consiglio…*

La frase è grammaticale e ha il tono di un articolo di giornale, ma è falsa: il presidente del Senato fa le veci del
presidente della Repubblica. Il modello ha messo insieme pezzi frequenti nel corpus, senza mai controllare un fatto,
perché il suo compito è produrre un seguito plausibile. Si chiama **allucinazione** una risposta sicura e plausibile ma
falsa; il termine è discusso, perché fa pensare a una percezione sbagliata, ma è ormai d'uso comune.

### Perché succede

I grandi modelli sbagliano molto meno del nostro trigramma, ma per ragioni simili.

- **Non c'è un archivio di fatti.** Ciò che il modello sa è distribuito nei suoi pesi. Un fatto visto molte volte si
  ricorda bene; un fatto visto una volta sola, come il compleanno di una persona poco nota, si ricorda male.
- **Rispondere è sempre possibile.** C'è sempre un token probabile, anche quando il modello "non sa".
- **L'addestramento premia chi tira a indovinare.** Kalai e colleghi (2025) paragonano il modello a uno studente
  davanti a un esame a crocette: se una risposta sbagliata vale quanto un "non so", conviene sempre tentare. Molti dei
  test con cui si confrontano i modelli funzionano proprio così. Nel loro articolo, un modello a cui avevano chiesto il
  compleanno di uno degli autori ha dato tre date diverse in tre tentativi, tutte sbagliate.

Facciamo i conti dell'esame a crocette. Siete sicuri al 30% di una risposta.

| Regole dell'esame | Se rispondete (in media) | Se lasciate in bianco |
|---|---|---|
| giusta +1, sbagliata 0, bianca 0 | +0,3 | 0 |
| giusta +1, sbagliata −1, bianca 0 | −0,4 | 0 |

Con le prime regole conviene sempre tirare a indovinare; con la penalità conviene rispondere solo quando si è
abbastanza sicuri (al 60% la risposta vale in media +0,2). Kalai e colleghi propongono proprio di cambiare così le
regole dei test.

### Dove si inventa di più

| Più a rischio | Meno a rischio |
|---|---|
| fatti rari, persone poco note | fatti molto noti |
| citazioni, riferimenti bibliografici, DOI (L05) | riformulare un testo che fornite voi |
| numeri, date, sentenze | tradurre, riassumere |
| eventi successivi all'addestramento | spiegare concetti generali |

La forma è sempre sicura e scorrevole: il tono di una risposta non dice nulla sulla sua affidabilità.

!!! warning "Un caso italiano"
    Con un'ordinanza del 14 marzo 2025 la sezione imprese del Tribunale di Firenze si è occupata di un atto difensivo
    che citava sentenze della Cassazione inesistenti, cercate con ChatGPT da una collaboratrice dello studio legale. Il
    tribunale parla di "allucinazioni giurisprudenziali" e osserva che l'intelligenza artificiale può confermare i
    risultati inventati anche quando viene interrogata una seconda volta. Chiedere al chatbot *"sei sicuro?"* non
    basta: la verifica va fatta sulla fonte. Ne parleremo nella L14.

---

## Riepilogo

| Concetto | In una frase |
|---|---|
| Large Language Model | Rete Transformer molto grande, addestrata a prevedere il token successivo |
| Autoregressivo | Genera un token alla volta, aggiungendolo al testo |
| Temperatura | Regola quanto il modello rischia nella scelta del token |
| Token | Pezzo di testo con un numero in un vocabolario fisso |
| *Byte-pair encoding* | Costruisce il vocabolario fondendo le coppie di simboli più frequenti |
| Attenzione | Ogni token decide quali altri token guardare per aggiornare il proprio vettore |
| Finestra di contesto | Quanto testo il modello vede in una volta, misurato in token |
| Pre-addestramento | Indovinare il token successivo su moltissimi testi |
| Modello di base | Sa continuare un testo, non conversare |
| *Fine-tuning* | Addestramento aggiuntivo su esempi mirati, come i dialoghi |
| RLHF | Apprendimento per rinforzo con le preferenze espresse da persone |
| Allucinazione | Risposta sicura e plausibile, ma falsa |
| AI generativa | Produce contenuti nuovi (testi, immagini, suoni) a partire da un prompt |
| Modello di diffusione | Genera immagini ripulendo a passi un'immagine di rumore, guidato dal testo |
| Multimodale | Tratta come token anche immagini e suoni |

---

## Attività

**A casa (facoltativo)**

1. **Contate i token.** Aprite il [tokenizzatore di OpenAI](https://platform.openai.com/tokenizer), incollate un
   paragrafo in italiano e poi la sua traduzione inglese. Quale richiede più token? Quali parole italiane vengono
   spezzate in più pezzi? Provate anche un verso di Dante, una parola in dialetto, un nome proprio raro.
2. **Guardate dentro GPT-2.** In [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) scrivete
   l'inizio di una frase in inglese e osservate le probabilità del token successivo. Che cosa succede alzando e
   abbassando la temperatura?
3. **Indovinate il seguito.** Scrivete tre inizi di frase e, per ciascuno, le tre parole che secondo voi sono più
   probabili come continuazione. Poi chiedete a un chatbot di completarli più volte. Le sue scelte coincidono con le
   vostre? Cambiano da un tentativo all'altro?
4. **A caccia di allucinazioni.** Chiedete a un chatbot tre articoli scientifici su un argomento della vostra tesi,
   con autori, anno e DOI. Verificate ciascun DOI su [doi.org](https://doi.org) come nella L05. Quanti esistono, e
   quanti dicono davvero ciò che il chatbot attribuisce loro?

---

## Mettetevi alla prova

**1.** Che cosa fa, ripetutamente, un LLM quando genera una risposta?

- A. Cerca la risposta in una banca dati di frasi
- B. Calcola le probabilità del token successivo, ne sceglie uno e lo aggiunge al testo
- C. Traduce la domanda in regole logiche e le applica
- D. Copia la risposta più simile tra quelle viste durante l'addestramento

??? success "Soluzione"
    **B.** Il modello è autoregressivo: ogni token della risposta nasce da un nuovo calcolo su tutto il testo
    precedente.

**2.** Fate la stessa domanda due volte a un chatbot e ottenete due risposte diverse. Perché?

- A. Il modello si è aggiornato tra una domanda e l'altra
- B. Il token successivo viene estratto a sorte secondo le probabilità, con una certa temperatura
- C. Il modello ha capito di aver sbagliato la prima volta
- D. Le due domande sono state elaborate da due modelli diversi

??? success "Soluzione"
    **B.** Con una temperatura maggiore di zero la scelta del token contiene una parte di caso.

**3.** Perché lo stesso testo richiede più token in italiano che in inglese?

- A. Perché l'italiano ha più parole
- B. Perché il vocabolario dei token è stato costruito su dati in gran parte inglesi, e le parole inglesi frequenti sono
  diventate token interi
- C. Perché l'italiano ha gli accenti
- D. Perché i token italiani sono più lunghi

??? success "Soluzione"
    **B.** Nelle frasi PUD l'italiano ha solo il 12% di caratteri in più, ma richiede il 37% di token in più con GPT-4o
    e l'86% in più con GPT-2.

**4.** Che cosa fa il meccanismo di attenzione?

- A. Permette al modello di concentrarsi sulla domanda dell'utente e ignorare il resto
- B. Ricalcola il vettore di ogni token mescolando le informazioni dei token più rilevanti nel testo
- C. Seleziona le pagine Web più utili per rispondere
- D. Controlla che la risposta sia vera

??? success "Soluzione"
    **B.** Grazie all'attenzione *pesca* ha vettori diversi in *una pesca matura* e in *andare a pesca*.

**5.** Che cosa sa fare un modello di base, prima del *fine-tuning*?

- A. Conversare come un chatbot
- B. Rispondere sempre correttamente alle domande
- C. Continuare in modo plausibile qualsiasi testo
- D. Nulla: non è ancora addestrato

??? success "Soluzione"
    **C.** È stato addestrato a prevedere il seguito dei testi. La capacità di conversare arriva con il *fine-tuning* e
    con il feedback umano.

**6.** Nella fase di feedback umano, che cosa fanno le persone coinvolte?

- A. Scrivono tutte le risposte che il modello dovrà dare
- B. Correggono i pesi della rete a mano
- C. Confrontano risposte diverse e indicano quella che preferiscono
- D. Scelgono i testi del pre-addestramento

??? success "Soluzione"
    **C.** Il modello viene poi premiato quando produce risposte simili a quelle preferite.

**7.** Quale di queste richieste a un chatbot è più a rischio di allucinazione?

- A. Riassumere un articolo che gli avete fornito
- B. Spiegare che cos'è la fotosintesi
- C. Elencare cinque articoli scientifici recenti su un tema specifico, con DOI
- D. Tradurre un paragrafo dall'inglese all'italiano

??? success "Soluzione"
    **C.** Riferimenti precisi su temi specifici sono proprio il tipo di fatto raro che il modello ricorda male, e il
    formato di una citazione è facile da imitare.

**8.** Un chatbot vi cita una sentenza. Gli chiedete "sei sicuro?" e lui conferma. Che cosa potete concludere?

- A. Che la sentenza esiste
- B. Che probabilmente esiste
- C. Niente: la conferma è un altro testo plausibile e la sentenza va cercata in una banca dati
- D. Che il chatbot ha controllato su Internet

??? success "Soluzione"
    **C.** Come ha osservato il Tribunale di Firenze, i risultati inventati possono essere confermati anche a una
    seconda domanda.

**9.** Quale di queste richieste riguarda un modello **generativo**?

- A. Stabilire se una recensione è positiva o negativa
- B. Riconoscere i nomi di luogo in un testo
- C. Scrivere una lettera di presentazione a partire da un curriculum
- D. Dire se una parola è italiana o inglese

??? success "Soluzione"
    **C.** Le altre richieste chiedono di scegliere un'etichetta o di marcare parti del testo; la lettera è un testo
    nuovo.

**10.** Volete tradurre *the bank was closed* in un racconto ambientato in riva a un fiume. Che cosa conviene fare?

- A. Scrivere la frase da sola, così il modello non si confonde
- B. Mettere nel prompt anche il contesto del racconto
- C. Alzare la temperatura
- D. Ripetere la richiesta finché la traduzione non cambia

??? success "Soluzione"
    **B.** Tutto ciò che è nel prompt è contesto, e il contesto cambia le probabilità: con il fiume, *riva* diventa
    molto più probabile di *banca*.

---

## Per approfondire

- Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention is all you need. In *Advances in Neural Information
  Processing Systems 30*. [doi:10.48550/arXiv.1706.03762](https://doi.org/10.48550/arXiv.1706.03762)
- Sennrich, R., Haddow, B., & Birch, A. (2016). Neural machine translation of rare words with subword units. In
  *Proceedings of ACL 2016* (pp. 1715–1725). [doi:10.18653/v1/P16-1162](https://doi.org/10.18653/v1/P16-1162)
- Brown, T. B., Mann, B., Ryder, N., et al. (2020). Language models are few-shot learners. In *Advances in Neural
  Information Processing Systems 33*. [doi:10.48550/arXiv.2005.14165](https://doi.org/10.48550/arXiv.2005.14165)
- Ouyang, L., Wu, J., Jiang, X., et al. (2022). Training language models to follow instructions with human feedback.
  In *Advances in Neural Information Processing Systems 35*.
  [doi:10.48550/arXiv.2203.02155](https://doi.org/10.48550/arXiv.2203.02155)
- Petrov, A., La Malfa, E., Torr, P. H. S., & Bibi, A. (2023). Language model tokenizers introduce unfairness between
  languages. In *Advances in Neural Information Processing Systems 36*.
  [doi:10.48550/arXiv.2305.15425](https://doi.org/10.48550/arXiv.2305.15425)
- Shanahan, M. (2024). Talking about large language models. *Communications of the ACM*, *67*(2), 68–79.
  [doi:10.1145/3624724](https://doi.org/10.1145/3624724)
- Kalai, A. T., Nachum, O., Vempala, S. S., & Zhang, E. (2025). Why language models hallucinate. *arXiv*.
  [doi:10.48550/arXiv.2509.04664](https://doi.org/10.48550/arXiv.2509.04664)
- Levesque, H. J., Davis, E., & Morgenstern, L. (2012). The Winograd schema challenge. In *Proceedings of KR 2012*
  (pp. 552–561).
- Grattafiori, A., Dubey, A., Jauhri, A., et al. (2024). The Llama 3 herd of models. *arXiv*.
  [doi:10.48550/arXiv.2407.21783](https://doi.org/10.48550/arXiv.2407.21783)
- Shanahan, M., McDonell, K., & Reynolds, L. (2023). Role play with large language models. *Nature*, *623*, 493–498.
  [doi:10.1038/s41586-023-06647-8](https://doi.org/10.1038/s41586-023-06647-8)
- Sharma, M., Tong, M., Korbak, T., et al. (2023). Towards understanding sycophancy in language models. *arXiv*.
  [doi:10.48550/arXiv.2310.13548](https://doi.org/10.48550/arXiv.2310.13548)

- Ho, J., Jain, A., & Abbeel, P. (2020). Denoising diffusion probabilistic models. In *Advances in Neural Information
  Processing Systems 33*. [doi:10.48550/arXiv.2006.11239](https://doi.org/10.48550/arXiv.2006.11239)
- Dosovitskiy, A., Beyer, L., Kolesnikov, A., et al. (2021). An image is worth 16x16 words: Transformers for image
  recognition at scale. In *ICLR 2021*. [doi:10.48550/arXiv.2010.11929](https://doi.org/10.48550/arXiv.2010.11929)
- Radford, A., Kim, J. W., Hallacy, C., et al. (2021). Learning transferable visual models from natural language
  supervision. In *ICML 2021*. [doi:10.48550/arXiv.2103.00020](https://doi.org/10.48550/arXiv.2103.00020)
- Cho, A., Kim, G. C., Karpekov, A., et al. (2025). Transformer Explainer: Interactive learning of text-generative
  models. In *AAAI 2025*. [doi:10.48550/arXiv.2408.04619](https://doi.org/10.48550/arXiv.2408.04619)
- Tribunale di Firenze, Sezione specializzata in materia di impresa, ordinanza del 14 marzo 2025.
- Lee, T. B., & Trott, S. (2023). [Large language models, explained with a minimum of math and
  jargon](https://www.understandingai.org/p/large-language-models-explained-with). *Understanding AI*.

Elenco completo in [Letture e materiali](../letture.md#blocco-d-intelligenza-artificiale-e-llm).

## Parole chiave

[Large Language Model](../glossario.md#large-language-model) ·
[Token](../glossario.md#token) ·
[Byte-pair encoding](../glossario.md#byte-pair-encoding) ·
[Modello autoregressivo](../glossario.md#modello-autoregressivo) ·
[Temperatura](../glossario.md#temperatura) ·
[Attenzione](../glossario.md#attenzione) ·
[Transformer](../glossario.md#transformer) ·
[Finestra di contesto](../glossario.md#finestra-di-contesto) ·
[Pre-addestramento](../glossario.md#pre-addestramento) ·
[Modello di base](../glossario.md#modello-di-base) ·
[Fine-tuning](../glossario.md#fine-tuning) ·
[RLHF](../glossario.md#rlhf) ·
[Piaggeria](../glossario.md#piaggeria) ·
[Prompt di sistema](../glossario.md#prompt-di-sistema) ·
[Allucinazione](../glossario.md#allucinazione) ·
[AI generativa](../glossario.md#ai-generativa) ·
[Modello di diffusione](../glossario.md#modello-di-diffusione) ·
[Prompt](../glossario.md#prompt) ·
[Modello multimodale](../glossario.md#modello-multimodale)
