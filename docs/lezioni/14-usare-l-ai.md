# L14 · Usare l'AI: prompt, fonti ed etica

<p class="meta">Online · 2 ore · Blocco D — Intelligenza artificiale e LLM</p>

!!! abstract "In sintesi"
    Nella L13 abbiamo visto come funziona un LLM. Questa lezione ha due metà. Nella prima vediamo come **usarlo**:
    che cosa delegare, come scrivere un *prompt*, come controllare fonti e citazioni, che cosa dicono le regole
    dell'Università di Bologna. Nella seconda allarghiamo lo sguardo all'**etica dell'AI**, attraverso casi reali:
    pregiudizi nei dati, privacy, diritto d'autore, lavoro, deepfake, ambiente, e le regole europee e italiane che
    provano a governare tutto questo.

<div class="slides-embed">
  <iframe src="../../slides/L14.html" title="Slide della lezione 14" loading="lazy" allowfullscreen></iframe>
</div>
<p class="slides-links">
  <a class="md-button" href="../../slides/L14.html" target="_blank" rel="noopener">Slide a schermo intero</a>
  <a class="md-button" href="../../slides/L14.pdf" target="_blank" rel="noopener">Slide in PDF</a>
</p>

## Obiettivi

Alla fine della lezione saprete:

- decidere, per un compito concreto, se **delegarlo** a un chatbot, usarlo come **allenatore** o farne a meno;
- scrivere un *prompt* con le **sei tecniche** viste a lezione e chiedere una **critica** invece di una conferma;
- **verificare** un riferimento bibliografico con strumenti gratuiti;
- applicare la **policy dell'Università di Bologna** sull'AI generativa e **dichiarare** l'uso che ne avete fatto;
- spiegare da dove nascono i **bias** di un sistema di AI, con esempi concreti;
- riconoscere le questioni di **privacy**, **diritto d'autore**, **lavoro** e **ambiente** legate all'AI generativa;
- descrivere a grandi linee l'**AI Act** europeo e la legge italiana sull'AI.

---

## Un inserto con dieci libri inesistenti

Il 18 maggio 2025 il *Chicago Sun-Times* pubblica un inserto estivo con una lista di quindici libri da leggere. Autori
veri, trame accattivanti: *Tidewater Dreams* di Isabel Allende, *The Rainmakers* di Percival Everett, *Boiling Point*
di Rebecca Makkai. Dei quindici libri, **dieci non esistono**. L'inserto era stato acquistato da un'agenzia (King
Features), e il collaboratore che l'aveva scritto ha ammesso di aver usato un chatbot senza controllare il risultato
([NPR, 20 maggio 2025](https://www.npr.org/2025/05/20/nx-s1-5405022/fake-summer-reading-list-ai)).

Il chatbot ha fatto quello che fa sempre: ha scritto il seguito più plausibile (L13). L'errore è stato di chi non ha
controllato. Da qui le due domande della lezione: **come si usa** un chatbot senza finire così, e **che cosa succede**
quando l'AI entra nella vita di tutti.

---

<p class="meta">Parte 1 · Usare l'AI</p>

## 1. Che cosa delegare

### La stampella e l'allenatore

Un chatbot può fare due lavori molto diversi. Può fare il compito **al posto vostro**, come una stampella, oppure
aiutarvi a farlo **meglio**, come un allenatore. Nel breve la stampella dà risultati migliori; nel lungo periodo vi
lascia senza la capacità che il compito doveva allenare. Chi usa sempre il navigatore arriva a destinazione, ma non
impara le strade.

Uno studio su quasi mille studenti di liceo in Turchia lo ha misurato
([Bastani et al., 2025](https://doi.org/10.1073/pnas.2422633122)). Durante alcune esercitazioni di matematica, un
gruppo lavorava senza AI, un secondo con un chatbot normale (**GPT Base**), un terzo con un chatbot istruito a dare
**indizi** e non soluzioni (**GPT Tutor**). Poi tutti hanno fatto un esame **senza AI**.

<figure markdown>
![Grafico a barre: nelle esercitazioni GPT Base +48% e GPT Tutor +127%; all'esame senza AI GPT Base −17% e GPT Tutor circa zero, rispetto al gruppo senza AI](../assets/img/L14/bastani.png){ width=760 loading=lazy }
<figcaption>Risultati rispetto al gruppo che ha studiato senza AI. Dati da Bastani et al. (2025).</figcaption>
</figure>

Con il chatbot libero gli studenti andavano molto meglio durante le esercitazioni, ma all'esame andavano **peggio** di
chi non l'aveva mai usato. Con il chatbot tutor il vantaggio all'esame spariva, ma spariva anche il danno. In entrambi
i gruppi, inoltre, gli studenti pensavano di aver imparato **più** di quanto avessero imparato davvero.

La differenza non stava nello strumento ma nel **modo di usarlo**, e questo potete deciderlo voi anche con un
chatbot qualsiasi: basta chiedergli di non darvi la soluzione, di farvi una domanda alla volta e di dirvi dove
sbagliate.

### Una matrice per decidere

Due domande bastano per orientarsi: **posso verificare il risultato?** e **devo imparare a farlo?**

<figure markdown>
![Matrice due per due. Posso verificare e non devo imparare: delegate pure. Posso verificare e devo imparare: usatela come allenatore. Non posso verificare e non devo imparare: con molta cautela. Non posso verificare e devo imparare: non delegate](../assets/img/L14/delega.png){ width=760 loading=lazy }
</figure>

- **Delegate pure** i compiti ripetitivi di cui riconoscete subito un errore: formattare una bibliografia, riordinare
  gli appunti, segnalare i refusi.
- **Usatela come allenatore** per ciò che dovete imparare: domande di autoverifica, un riscontro su un vostro testo,
  spiegazioni con esempi.
- **Con molta cautela** quando non potete controllare il risultato: un riassunto di un libro che non leggerete, una
  traduzione che verrà pubblicata.
- **Non delegate** ciò che è il cuore del vostro lavoro e della vostra valutazione: la tesi, l'analisi di un testo, il
  vostro giudizio critico.

C'è poi una terza domanda: **posso caricare questi dati?** Ne parliamo nella sezione 7.

---

---

## 2. Il *prompting*

### Garbage in, garbage out

Un LLM **continua il testo** che riceve (L13). Un prompt vago lascia aperte molte continuazioni, e il modello sceglie
la più ovvia, cioè la più generica. Il modello non sa chi siete, a che cosa vi serve la risposta e quanto ne sapete
già: se non glielo dite, tira a indovinare. Per questo si dice che scrivere un prompt è una forma di **programmazione
in linguaggio naturale**: invece di un codice, date istruzioni in italiano, e come in ogni programma conta la
precisione. Se in ingresso c'è spazzatura, in uscita c'è spazzatura (*garbage in, garbage out*).

<figure markdown>
![Un prompt diviso in cinque parti colorate: contesto, obiettivo, vincoli, formato, esempio](../assets/img/L14/prompt-annotato.png){ width=860 loading=lazy }
</figure>

### Sei tecniche

| Tecnica | In pratica |
|---|---|
| **Specificità** | dite per chi è, quanto deve essere lungo, che tono e che livello volete |
| **Esempi** (*few-shot*) | mostrate il formato con un esempio invece di descriverlo |
| **Formato esplicito** | tabella, elenco, scheda, cinque righe |
| **Passo per passo** | chiedete di spezzare il compito e di mostrare i passaggi |
| **Iterazione** | trattate il primo risultato come una bozza da correggere |
| **Verifica interna** | chiedete al modello di elencare i punti deboli della sua risposta |

Non servono tutte ogni volta: servono quelle che cambiano la risposta.

### Specificità: prima e dopo

| Prima | Dopo |
|---|---|
| *Traduci questo testo in italiano.* | *Traduci in italiano questo articolo divulgativo per lettori adolescenti. Registro informale, dai del tu. Mantieni i termini tecnici in inglese tra parentesi la prima volta che compaiono.* |
| *Che cos'è la deissi?* | *Sono una studentessa di lingue. Spiegami la deissi in 200 parole, con tre esempi in italiano. Poi fammi due domande per vedere se ho capito.* |

Nella seconda colonna le **scelte** le avete fatte voi. Le domande finali dell'ultimo esempio trasformano la stampella in
un allenatore. Dopo una traduzione viene sempre il [post-editing](../glossario.md#post-editing) (L10): omissioni, falsi
amici, genere grammaticale, coerenza dei termini.

### Esempi: mostrare invece di spiegare

Per ottenere un formato preciso conviene **dare un esempio**:

```text
Trasforma i miei appunti in schede così:
Termine: deissi
Definizione: …
Esempio: «qui», «ora», «io»
Lezione: 3

Appunti: [incollate qui i vostri appunti]
```

Funziona per glossari, flashcard, schede di lettura, bibliografie da formattare. Il modello copia la **forma**
dell'esempio.

### Passo per passo, iterazione, verifica

Per un compito con più passaggi, chiedete di farli in ordine: *prima elenca i personaggi del capitolo, poi per
ciascuno indica dove compare, poi scrivi il riassunto. Alla fine elenca i punti in cui non sei sicuro.* Spezzare il
compito rende i passaggi visibili, e quindi controllabili; chiedere i punti deboli dà al modello il permesso di dire
«non lo so».

Il primo risultato è una bozza. Si corregge con richieste brevi (*più breve*, *il secondo punto è sbagliato: nel testo
dice il contrario*). Se la conversazione è partita male, spesso conviene **ricominciare** con un prompt migliore: tutto
ciò che resta nella chat è contesto, errori compresi.

### Farsi criticare

I chatbot tendono a **darvi ragione** (la [piaggeria](../glossario.md#piaggeria) della L13). Una domanda che contiene
già la risposta riceve quella risposta. Meglio chiedere obiezioni:

| Invece di… | Chiedete… |
|---|---|
| *Va bene la mia tesi?* | *Quali sono le tre obiezioni più forti alla mia tesi?* |
| *Ti piace questa introduzione?* | *Dove un lettore si perderebbe? Cita le frasi.* |
| *Ho ragione che Verga è verista?* | *Quali studiosi discutono l'etichetta di verismo per Verga, e con quali argomenti?* |

---

## 3. Le fonti

### Sentenze inventate

Nel 2023, a New York, due avvocati presentano una memoria in una causa contro la compagnia aerea Avianca. Le ricerche
le avevano fatte con ChatGPT, e la memoria cita **sentenze che non esistono**, complete di citazioni e riferimenti.
Quando il giudice chiede le copie, gli avvocati insistono prima di ammettere. Uno dei due dichiara di aver creduto che
ChatGPT non potesse inventare sentenze. Il giudice li multa di 5.000 dollari e ordina loro di scrivere a ciascun
giudice indicato come autore delle sentenze false (*Mata v. Avianca, Inc.*, S.D.N.Y., 22 giugno 2023). Nella L13 abbiamo
visto un caso simile in un tribunale italiano.

### Quanto si inventa

[Walters e Wilder (2023)](https://doi.org/10.1038/s41598-023-41032-5) hanno chiesto a ChatGPT 84 brevi rassegne
bibliografiche su 42 temi e hanno controllato i 636 riferimenti prodotti.

| | Riferimenti inventati | Riferimenti veri ma con errori |
|---|---|---|
| GPT-3.5 | 55% | 43% |
| GPT-4 | 18% | 24% |

I modelli sono migliorati, ma il problema non è scomparso, e i riferimenti inventati sembrano veri: autori plausibili,
titoli plausibili, riviste che esistono.

### Tre domande per ogni fonte

<figure markdown>
![Tre passi in sequenza: esiste?, dice davvero questo?, è affidabile?; solo dopo tre sì la fonte si può usare](../assets/img/L14/verifica.png){ width=860 loading=lazy }
</figure>

1. **Esiste?** Cercate il DOI su [doi.org](https://doi.org), l'articolo su [Google Scholar](https://scholar.google.com)
   o [Crossref](https://search.crossref.org), il libro nel catalogo delle biblioteche di Ateneo o
   nell'[OPAC SBN](https://opac.sbn.it). Importare il DOI in Zotero (L05) è un controllo rapido: se non trova nulla,
   c'è un problema.
2. **Dice davvero questo?** Aprite il testo e cercate il passo. È la domanda che si salta più spesso: anche un articolo
   vero può non dire quello che il chatbot gli attribuisce.
3. **È affidabile?** Chi l'ha scritto, dove, quando? Per i siti vale la **lettura laterale** (L07): uscite dalla pagina e
   cercate che cosa dicono altre fonti su chi l'ha scritta. In uno studio, i *fact-checker* che usavano questa strategia
   hanno valutato i siti più in fretta e meglio di storici di professione e di studenti di Stanford
   ([Wineburg & McGrew, 2019](https://doi.org/10.1177/016146811912101102)).

I chatbot che cercano sul Web e mostrano i link sono un passo avanti, perché le fonti si possono aprire. Ma il link può
non dire ciò che il riassunto afferma, la fonte può essere debole, e la risposta può mescolare le pagine trovate con ciò
che il modello "ricorda". La regola resta la stessa: aprite il link e cercate il passo.

!!! example "Trovate l'intruso"
    Uno di questi riferimenti è vero, uno è inventato (da noi, apposta), uno è vero ma contiene un errore.

    1. Walters, W. H., & Wilder, E. I. (2023). Fabrication and errors in the bibliographic citations generated by
       ChatGPT. *Scientific Reports*, 13, 14045. doi:10.1038/s41598-023-41032-5
    2. Rossi, M., & Ferretti, L. (2021). Tokenizzazione e lingue romanze nei modelli neurali. *Lingue e Linguaggi
       Computazionali*, 12(2), 45–67. doi:10.1016/j.llc.2021.04.012
    3. Ouyang, L., et al. (2020). Training language models to follow instructions with human feedback. *NeurIPS*.

    ??? success "Soluzione"
        Il **primo** è vero: il DOI porta all'articolo. Il **secondo** è inventato: rivista, autori e DOI non esistono,
        ma hanno tutto ciò che serve per sembrare veri (cognomi comuni, titolo sensato, volume e pagine, un DOI con il
        prefisso di un editore reale). Il **terzo** esiste, ma è del 2022, non del 2020.

---

## 4. Integrità accademica

### «L'hai scritto tu?»

Nel maggio 2023 un docente della Texas A&M University–Commerce incolla i temi dei suoi studenti in ChatGPT e gli
chiede se li ha scritti lui. ChatGPT risponde di sì per molti di loro, il docente annuncia che non valuterà quei temi e
alcuni diplomi restano temporaneamente sospesi. L'università chiarisce poi che nessuno studente è stato bocciato né
escluso dalla laurea. Il punto è che un chatbot **non sa** che cosa ha scritto: anche a questa domanda risponde con il
seguito più plausibile.

### La policy dell'Università di Bologna

L'Ateneo ha adottato una
[policy per un uso etico e responsabile dell'AI generativa](https://www.unibo.it/it/ateneo/statuto-norme-strategie-bilanci/intelligenza-artificiale/intelligenza-artificiale)
nella didattica e nella ricerca. Il principio è che la GenAI deve integrare, e non sostituire, il pensiero critico e la
creatività personale: è uno strumento di supporto, e la responsabilità di ciò che consegnate resta vostra.

Le pagine sui casi d'uso danno indicazioni concrete:

| Uso | Va dichiarato? |
|---|---|
| farsi spiegare un concetto, chiedere esempi | no |
| riassumere un testo per studiarlo | no |
| progettare l'indice di una tesi o di un elaborato | sì |
| generare frasi o paragrafi di un elaborato | sì, con supervisione attiva e critica |
| scrivere codice per un compito valutato | sì, salvo codice solo di servizio |

Il "copia e incolla" è esplicitamente indicato come non coerente con la policy. Soprattutto, **ogni docente può dare
indicazioni diverse** per il proprio esame: nel dubbio, chiedete prima.

### Come dichiarare l'uso

Secondo le indicazioni di Ateneo, la dichiarazione dice **quale strumento** (con la versione o la data d'uso),
**quando** l'avete usato, **per fare che cosa** e **in quali parti** del lavoro. Si mette una nota breve all'inizio
(nella premessa di una tesi, nella prima slide di una presentazione) e una più dettagliata alla fine (in appendice,
nelle note finali). Conservate i prompt e le risposte: potreste doverli mostrare, e dovete saper spiegare l'uso che ne
avete fatto.

!!! example "Un esempio di dichiarazione"
    Nella redazione di questo elaborato ho utilizzato ChatGPT (versione consultata a novembre 2026) per ottenere un
    riscontro sulla chiarezza dei capitoli 2 e 3 e per correggere l'ortografia dell'abstract in inglese. Tutte le
    modifiche proposte sono state valutate e rielaborate da me. Non ho usato lo strumento per generare contenuti,
    analisi o riferimenti bibliografici.

Nella bibliografia il modello si cita come un software, nello stile richiesto. In APA, per esempio:
*OpenAI. (2025). ChatGPT (versione del …) [Modello linguistico di grandi dimensioni].*

### I rilevatori di testo generato

Esistono programmi che promettono di riconoscere i testi scritti dall'AI. [Liang et al. (2023)](https://doi.org/10.1016/j.patter.2023.100779)
ne hanno provati sette su temi scritti da persone. Con i temi di studenti madrelingua statunitensi sbagliavano
pochissimo; con i temi scritti da non madrelingua per l'esame TOEFL, in media ne classificavano il **61%** come
generati dall'AI.

<figure markdown>
![Barre orizzontali: temi di studenti madrelingua quasi mai scambiati per testo generato; temi TOEFL di non madrelingua scambiati nel 61% dei casi](../assets/img/L14/rilevatori.png){ width=760 loading=lazy }
</figure>

Il motivo è legato a quanto visto nella L13: molti rilevatori misurano quanto un testo è **prevedibile**, e chi scrive in
una seconda lingua usa parole più comuni e costruzioni più semplici. Gli stessi autori mostrano che basta chiedere a un
chatbot di variare il lessico per ingannare i rilevatori.

Ne segue che un rilevatore non è una prova, né contro di voi né a vostro favore. La vera garanzia è il **processo**
(appunti, bozze, versioni, prompt conservati) e la capacità di spiegare ogni scelta del vostro testo. Per chi studia
lingue la questione è doppia: siete proprio le persone che i rilevatori penalizzano di più.

---

<p class="meta">Parte 2 · Etica dell'AI</p>

## 5. Le domande

L'etica dell'AI si occupa delle conseguenze che questi sistemi hanno sulle persone e sulla società. Le domande
principali si possono riassumere così:

- come garantiamo che un sistema di AI **non discrimini**?
- come proteggiamo la **privacy** quando tutto diventa dato?
- **chi è responsabile** quando una decisione automatica sbaglia?
- come impediamo usi **malevoli**, come i deepfake?
- come facciamo in modo che i benefici arrivino a **tutti**?

Nessuna ha una risposta semplice. Le guardiamo attraverso casi reali, con un principio in mente: equità,
responsabilità, trasparenza e privacy non sono proprietà tecniche che un sistema ha o non ha, ma scelte di chi lo
progetta, lo vende e lo usa.

---

## 6. Bias

### Da dove vengono i pregiudizi di una macchina

Un modello impara dai **dati** (L12). Se i dati sono sbilanciati, lo è anche il modello. Il bias può essere:

| Tipo | Che cosa succede |
|---|---|
| **Storico** | i dati riflettono le discriminazioni del passato |
| **Di campionamento** | alcuni gruppi sono poco rappresentati |
| **Di misurazione** | i dati sono raccolti o etichettati male |

A questi si aggiungono le scelte di chi progetta l'algoritmo e di chi lo usa. Il modello non è "cattivo": è fedele ai
dati, ed è proprio questo il problema.

### Il selezionatore di Amazon

Nel 2018 Reuters rivela che Amazon aveva addestrato un sistema per valutare i curriculum usando dieci anni di
candidature ricevute, in grande maggioranza di uomini. Il sistema aveva imparato a preferire i candidati maschi:
penalizzava i curriculum che contenevano la parola *women's* (come in *women's chess club captain*) e declassava le
laureate di due college femminili. Amazon ha abbandonato il progetto, precisando che i selezionatori non si erano mai
basati solo su quel sistema. Nessuno aveva scritto «scarta le donne»: il modello l'aveva **imparato**.

### Il riconoscimento facciale

[Buolamwini e Gebru (2018)](https://proceedings.mlr.press/v81/buolamwini18a.html) hanno testato tre sistemi commerciali
che riconoscono il genere di una persona da una foto. Con gli uomini dalla pelle chiara l'errore non superava mai lo
0,8%; con le donne dalla pelle scura arrivava fino al 34,7%. Il dataset usato per valutare uno di questi sistemi era per
oltre il 77% maschile e per oltre l'83% bianco: chi lo aveva costruito non aveva quasi mai provato il sistema sulle
persone su cui sbagliava di più.

<figure markdown>
![Due barre: errore massimo dello 0,8% per gli uomini con la pelle chiara e del 34,7% per le donne con la pelle scura](../assets/img/L14/gender-shades.png){ width=760 loading=lazy }
<figcaption>Errore massimo tra i tre sistemi commerciali. Dati da Buolamwini e Gebru (2018).</figcaption>
</figure>

### COMPAS: quando l'errore decide la libertà

Negli Stati Uniti alcuni tribunali usano un software, COMPAS, che stima la probabilità che un imputato commetta altri
reati. La redazione di [ProPublica](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing)
ha confrontato le previsioni con quello che è successo davvero a oltre 10.000 imputati in Florida. La precisione
complessiva era simile per bianchi e neri, ma gli **errori** erano distribuiti in modo diverso:

<figure markdown>
![Barre a confronto: giudicati ad alto rischio ma senza recidiva, bianchi 23,5% e neri 44,9%; giudicati a basso rischio ma recidivi, bianchi 47,7% e neri 28,0%](../assets/img/L14/compas.png){ width=760 loading=lazy }
<figcaption>Dati da Angwin et al. (2016), ProPublica.</figcaption>
</figure>

L'azienda che produce COMPAS ha contestato l'analisi, e il dibattito che ne è nato ha mostrato una cosa importante: le
diverse definizioni matematiche di "equità" spesso non si possono soddisfare tutte insieme. Scegliere quale rispettare
è una decisione politica, non tecnica.

---

## 7. Privacy

### Cambridge Analytica

Nel 2014 un'app su Facebook propone un test di personalità. Lo compilano circa 270.000 persone, ma l'app raccoglie
anche i dati dei loro amici, fino a 87 milioni di profili secondo la stessa Facebook. I dati finiscono alla società
Cambridge Analytica, che li usa per la pubblicità politica mirata. Nessuno degli "amici" aveva dato il consenso. Un
singolo *like* dice poco; milioni di *like* messi insieme permettono di costruire profili molto precisi.

### L'Italia e i chatbot

Il Garante per la protezione dei dati personali è intervenuto più volte sui chatbot:

| Quando | Che cosa |
|---|---|
| marzo 2023 | blocca temporaneamente ChatGPT in Italia; il servizio torna dopo circa un mese |
| dicembre 2024 | multa OpenAI per 15 milioni di euro, tra l'altro per aver usato dati personali per l'addestramento senza base giuridica |
| gennaio 2025 | blocca DeepSeek: l'informativa era solo in inglese e le società dichiaravano di non operare in Italia |
| marzo 2026 | il Tribunale di Roma annulla la multa a OpenAI, perché la competenza spettava all'autorità irlandese, dove OpenAI ha la sede europea |

L'ultima riga ricorda che proteggere i dati è anche una questione di **chi** ha il potere di far rispettare le regole.

### Che cosa vuol dire per voi

Ciò che incollate in un chatbot esce dal vostro computer e, secondo il servizio e le impostazioni, può essere
conservato e usato per addestrare modelli futuri. Non incollate **dati personali** vostri o di altri
([GDPR](../glossario.md#gdpr), L07), **interviste** e questionari raccolti per la tesi, testi **inediti** o
**riservati**. Nel dubbio togliete i nomi, oppure non incollate.

---

## 8. Diritto d'autore

I modelli imparano da enormi quantità di testi e immagini, molti dei quali protetti dal diritto d'autore. È lecito?

- **Bartz v. Anthropic.** Nel 2024 tre autori fanno causa ad Anthropic, che per addestrare i suoi modelli aveva
  scaricato milioni di libri da biblioteche pirata. Nel giugno 2025 il giudice stabilisce che addestrare un modello su
  libri **acquistati legalmente** rientra nel *fair use* statunitense, ma che scaricarli da fonti pirata no. Segue un
  accordo da 1,5 miliardi di dollari, circa 3.000 dollari per ciascuno dei circa 482.000 libri coinvolti, approvato
  definitivamente nel luglio 2026. È un accordo, non una sentenza: non fissa una regola valida per gli altri casi.
- **New York Times v. OpenAI e Microsoft.** Nel 2023 il *Times* fa causa sostenendo che milioni di suoi articoli sono
  stati usati senza permesso e che i chatbot ne riproducono e sostituiscono il lavoro. OpenAI sostiene che
  l'addestramento è *fair use*. Alla fine del 2026 la causa è ancora in corso.

Restano aperte due domande che riguardano chi, come voi, scrive e traduce: chi è l'**autore** di un testo generato, e
chi deve essere **pagato** per i testi da cui i modelli hanno imparato.

---

## 9. Lavoro

Nel gennaio 2024 la Society of Authors, l'associazione britannica di scrittori, illustratori e traduttori, ha
pubblicato un'indagine con 787 risposte. Il 36% dei traduttori dichiarava di aver già perso lavoro a causa dell'AI
generativa, e il 43% di aver visto diminuire il proprio reddito; il 37% l'aveva usata nel proprio lavoro. Il colpo
arriva soprattutto sui testi più semplici e ripetitivi (manuali, schede, materiali commerciali), mentre la traduzione
letteraria è per ora meno toccata. Il lavoro cambia: diventa sempre più spesso *post-editing* (L10), in genere pagato
meno.

La legge italiana sull'AI (n. 132/2025, in vigore dal 10 ottobre 2025) stabilisce all'art. 13 che nelle **professioni
intellettuali** l'AI può servire solo ad «attività strumentali e di supporto», con prevalenza del lavoro intellettuale
del professionista, e che il cliente va informato dei sistemi usati. La responsabilità del testo resta vostra, come
all'università.

---

## 10. Deepfake e disinformazione

Un **deepfake** è un'immagine, un video o un audio generato o modificato con l'AI per far sembrare che una persona
reale abbia detto o fatto qualcosa che non ha mai detto o fatto.

- **Slovacchia, 2023.** Due giorni prima delle elezioni circola un audio falso in cui il leader del partito Slovacchia
  Progressista, Michal Šimečka, parla con una giornalista di come truccare il voto. Esce durante il silenzio elettorale,
  quando è più difficile smentirlo. Vince il partito di Robert Fico. Gli studiosi invitano però alla cautela: non c'è
  prova che l'audio abbia deciso il risultato.
- **Grok, gennaio 2026.** Su X, gli utenti chiedono in massa al chatbot Grok di "spogliare" le foto di donne reali, e
  anche di minori. Secondo il Center for Countering Digital Hate, in undici giorni vengono prodotte circa tre milioni di
  immagini sessualizzate. La Commissione europea apre un'indagine; Indonesia e Malesia bloccano Grok.

In Italia la legge 132/2025 ha introdotto un nuovo reato (art. 612-quater del codice penale): chi diffonde senza
consenso immagini, video o voci falsificati con l'AI, capaci di ingannare, e causa così un danno ingiusto, rischia da
uno a cinque anni di reclusione.

---

## 11. Ambiente

I data center consumano energia e acqua, soprattutto per il raffreddamento. Quanto costa una singola risposta? Le
stime differiscono di molto.

<figure markdown>
![Grafico in scala logaritmica: Google Gemini 0,26 ml d'acqua per risposta secondo Google; GPT-3 tra 10 e 50 ml secondo Li et al.](../assets/img/L14/ambiente.png){ width=760 loading=lazy }
<figcaption>Due stime dell'acqua consumata per una risposta. Fonti: Google (2025); Li et al.</figcaption>
</figure>

Google ha misurato i propri sistemi nel 2025: una richiesta di testo tipica a Gemini consuma circa 0,24 Wh e 0,26 ml
d'acqua ([Elsworth et al., 2025](https://doi.org/10.48550/arXiv.2508.15734)). Uno studio indipendente aveva stimato per
GPT-3 da 10 a 50 ml per risposta ([Li et al.](https://doi.org/10.48550/arXiv.2304.03271)). Uno degli autori di
quest'ultimo ha contestato il dato di Google, che non conta l'acqua usata per produrre l'elettricità. Quando due cifre
differiscono di cento volte, chiedetevi **chi misura** e **che cosa conta**.

In ogni caso, il problema è la **scala**: le risposte sono miliardi al giorno, e i modelli più grandi e quelli che
"ragionano" (L13) consumano di più. Vale la pena chiedere a un chatbot quello che trovate in due secondi su un
dizionario?

---

## 12. Le regole

### L'AI Act

L'Unione europea ha adottato nel 2024 il primo regolamento generale sull'AI,
l'[AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) (Regolamento UE 2024/1689). Non regola le tecnologie in sé,
ma i loro **usi**, divisi per livello di rischio.

<figure markdown>
![Piramide a quattro livelli: rischio inaccettabile vietato, alto rischio con obblighi severi, rischio limitato con obblighi di trasparenza, rischio minimo senza obblighi](../assets/img/L14/ai-act.png){ width=760 loading=lazy }
</figure>

| Quando | Che cosa |
|---|---|
| agosto 2024 | il regolamento entra in vigore |
| febbraio 2025 | si applicano i divieti |
| agosto 2026 | si applicano gli obblighi di trasparenza: chi parla con un chatbot deve saperlo, i contenuti generati vanno etichettati |
| dicembre 2026 | sono vietate anche le app che "spogliano" le persone |
| dicembre 2027 | si applicano gli obblighi per gran parte dei sistemi ad alto rischio, rinviati dal pacchetto *Digital Omnibus* del 2026 |

### La legge italiana

La legge 23 settembre 2025, n. 132 è la prima legge nazionale organica sull'AI in un paese dell'Unione, e completa
l'AI Act. Oltre alle norme sulle professioni intellettuali e al reato di diffusione di deepfake visti sopra, introduce
un'aggravante per i reati commessi con l'AI e affida la vigilanza all'Agenzia per l'Italia digitale (AgID) e
all'Agenzia per la cybersicurezza nazionale (ACN).

Le regole arrivano sempre dopo le tecnologie. Nel frattempo, il giudizio è vostro.

---

## 13. AI e beni culturali

Musei, archivi, biblioteche e teatri stanno iniziando a usare l'AI. Secondo un'indagine dell'Osservatorio Innovazione
Digitale nei Beni e Attività Culturali del Politecnico di Milano su 436 istituzioni italiane (2025), circa il 30% la
usa, ma per lo più senza una strategia; il 53% dei musei e il 41% dei teatri investe nella digitalizzazione. Testi per il
pubblico, traduzioni, schede di catalogo: sono tutti compiti in cui le allucinazioni e i bias visti in questa lezione
hanno conseguenze concrete. Servono persone con competenze sia culturali sia tecniche, un profilo che chi studia lingue
e letterature e conosce questi strumenti può occupare.

---

## Riepilogo

| Concetto | In una frase |
|---|---|
| Stampella o allenatore | Lo stesso strumento può sostituirvi o allenarvi: dipende da come lo usate |
| Prompt | Specificità, esempi, formato, passo per passo, iterazione, verifica |
| Critica | Chiedete obiezioni, non conferme |
| Fonti | Esiste? Dice davvero questo? È affidabile? |
| Integrità accademica | Integrare, non sostituire; dichiarare l'uso sostanziale; i rilevatori non sono una prova |
| Bias | Il modello è fedele ai dati, anche ai loro pregiudizi |
| Privacy | Ciò che incollate esce dal vostro computer |
| Diritto d'autore | Chi è l'autore, e chi va pagato per i testi usati nell'addestramento: questioni ancora aperte |
| Lavoro | La traduzione di testi semplici è la più colpita; cresce il *post-editing* |
| Deepfake | In Italia diffonderli può essere un reato |
| Ambiente | Le stime divergono: chiedetevi chi misura e che cosa conta |
| Regole | L'AI Act classifica gli usi per rischio; la legge 132/2025 lo completa in Italia |

---

## Attività

**A casa (facoltativo)**

1. **Caccia al riferimento.** Chiedete a un chatbot cinque articoli su un tema della vostra tesi, con autori, anno e DOI.
   Controllateli con le tre domande. Quanti esistono? Quanti dicono davvero ciò che il chatbot attribuisce loro?
2. **Prima e dopo.** Prendete un prompt che avete usato davvero e riscrivetelo con le sei tecniche. Confrontate le due
   risposte: che cosa è cambiato?
3. **Un compito vero.** Scegliete un compito delle prossime settimane. Con la matrice della delega decidete che cosa
   affidare al chatbot e in che modo, poi scrivete la dichiarazione d'uso che mettereste nel lavoro finito.
4. **Leggete la policy.** Sulla [pagina dell'Ateneo](https://www.unibo.it/it/ateneo/statuto-norme-strategie-bilanci/intelligenza-artificiale/intelligenza-artificiale)
   leggete i casi d'uso per la comunità studentesca. C'è un uso che fate abitualmente e che andrebbe dichiarato?

---

## Mettetevi alla prova

**1.** Nello studio di Bastani et al. (2025), che cosa è successo all'esame senza AI agli studenti che si erano
esercitati con un chatbot normale?

- A. Sono andati meglio del gruppo senza AI
- B. Sono andati peggio del gruppo senza AI
- C. Sono andati come il gruppo senza AI
- D. Non hanno sostenuto l'esame

??? success "Soluzione"
    **B.** Circa il 17% in meno. Durante le esercitazioni andavano meglio, ma il chatbot faceva il lavoro al posto loro.

**2.** Quale tecnica di prompting usa questa richiesta: *«Trasforma i miei appunti in schede così: Termine: deissi /
Definizione: … / Esempio: «qui», «ora»»*?

- A. Passo per passo
- B. Verifica interna
- C. Esempi (*few-shot*)
- D. Iterazione

??? success "Soluzione"
    **C.** Si mostra un esempio del risultato voluto invece di descriverlo.

**3.** Quale domanda aiuta di più a evitare la piaggeria del modello?

- A. *La mia tesi è convincente, vero?*
- B. *Quali sono le tre obiezioni più forti alla mia tesi?*
- C. *Riscrivi la mia tesi in modo più accademico*
- D. *Riassumi la mia tesi*

??? success "Soluzione"
    **B.** Chiede obiezioni invece di una conferma. La A contiene già la risposta attesa.

**4.** Nel caso *Mata v. Avianca* (2023), che cosa è successo agli avvocati?

- A. Hanno vinto la causa grazie a ChatGPT
- B. Sono stati multati per aver citato sentenze inventate da ChatGPT
- C. Hanno denunciato OpenAI
- D. Sono stati assolti perché non sapevano che ChatGPT può sbagliare

??? success "Soluzione"
    **B.** Multa di 5.000 dollari e obbligo di scrivere ai giudici indicati come autori delle sentenze false.

**5.** Quale di questi controlli risponde alla domanda «**dice davvero questo?**»?

- A. Cercare il DOI su doi.org
- B. Aprire il testo e cercare il passo citato
- C. Controllare chi è l'autore
- D. Importare il riferimento in Zotero

??? success "Soluzione"
    **B.** Le altre verifiche dicono se la fonte esiste o se è affidabile, non se contiene ciò che le viene attribuito.

**6.** Perché i rilevatori di testo generato dall'AI penalizzano chi scrive in una seconda lingua?

- A. Perché conoscono solo l'inglese
- B. Perché misurano quanto un testo è prevedibile, e chi scrive in una seconda lingua usa parole più comuni
- C. Perché i non madrelingua usano più spesso l'AI
- D. Non li penalizzano

??? success "Soluzione"
    **B.** Nello studio di Liang et al. (2023), in media il 61% dei temi TOEFL di non madrelingua veniva classificato come
    generato dall'AI.

**7.** Secondo la policy dell'Università di Bologna, quale di questi usi va dichiarato?

- A. Farsi spiegare un concetto per studiarlo
- B. Riassumere un testo per prepararsi all'esame
- C. Generare frasi o paragrafi di un elaborato
- D. Nessuno

??? success "Soluzione"
    **C.** Va dichiarato e richiede una supervisione attiva e critica. Spiegazioni e riassunti per lo studio personale
    non vanno dichiarati.

**8.** Il sistema di selezione del personale di Amazon penalizzava le candidate. Perché?

- A. Era stato programmato per scartare le donne
- B. Era stato addestrato su dieci anni di curriculum ricevuti, in grande maggioranza di uomini
- C. Leggeva male i nomi femminili
- D. Usava i dati di Facebook

??? success "Soluzione"
    **B.** È un bias storico: il modello aveva imparato dai dati le preferenze del passato.

**9.** Nello studio Gender Shades, con quali persone i sistemi commerciali di riconoscimento facciale sbagliavano di più?

- A. Uomini con la pelle chiara
- B. Donne con la pelle chiara
- C. Uomini con la pelle scura
- D. Donne con la pelle scura

??? success "Soluzione"
    **D.** Fino al 34,7% di errori, contro un massimo dello 0,8% per gli uomini con la pelle chiara. I dati usati per
    valutare i sistemi rappresentavano poco proprio queste persone.

**10.** Perché nel marzo 2026 il Tribunale di Roma ha annullato la multa del Garante a OpenAI?

- A. Perché ChatGPT rispettava pienamente il GDPR
- B. Perché la competenza spettava all'autorità irlandese, dove OpenAI ha la sede europea
- C. Perché la multa era troppo bassa
- D. Perché l'AI Act non era ancora in vigore

??? success "Soluzione"
    **B.** Il tribunale non si è pronunciato sul merito, ma su quale autorità doveva decidere.

**11.** Secondo l'AI Act, a quale livello di rischio appartiene un sistema di AI usato per selezionare il personale?

- A. Rischio minimo
- B. Rischio limitato
- C. Alto rischio
- D. Rischio inaccettabile

??? success "Soluzione"
    **C.** Selezione del personale, istruzione, credito e giustizia sono usi ad alto rischio, con obblighi severi.

**12.** Che cosa prevede la legge italiana 132/2025 per chi diffonde un deepfake senza consenso causando un danno
ingiusto?

- A. Nulla: è lecito se c'è scritto che è un contenuto generato
- B. Solo una multa
- C. La reclusione da uno a cinque anni
- D. La chiusura dell'account

??? success "Soluzione"
    **C.** È il nuovo reato dell'art. 612-quater del codice penale.

---

## Per approfondire

- Università di Bologna. [Intelligenza artificiale generativa: policy, casi d'uso, come citarne
  l'uso](https://www.unibo.it/it/ateneo/statuto-norme-strategie-bilanci/intelligenza-artificiale/intelligenza-artificiale).
- Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can
  harm learning: Evidence from high school mathematics. *PNAS*, 122(26), e2422633122.
  [doi:10.1073/pnas.2422633122](https://doi.org/10.1073/pnas.2422633122)
- Walters, W. H., & Wilder, E. I. (2023). Fabrication and errors in the bibliographic citations generated by ChatGPT.
  *Scientific Reports*, 13, 14045. [doi:10.1038/s41598-023-41032-5](https://doi.org/10.1038/s41598-023-41032-5)
- Liang, W., Yuksekgonul, M., Mao, Y., Wu, E., & Zou, J. (2023). GPT detectors are biased against non-native English
  writers. *Patterns*, 4(7), 100779. [doi:10.1016/j.patter.2023.100779](https://doi.org/10.1016/j.patter.2023.100779)
- Wineburg, S., & McGrew, S. (2019). Lateral reading and the nature of expertise: Reading less and learning more when
  evaluating digital information. *Teachers College Record*, 121(11).
  [doi:10.1177/016146811912101102](https://doi.org/10.1177/016146811912101102)
- Buolamwini, J., & Gebru, T. (2018). Gender Shades: Intersectional accuracy disparities in commercial gender
  classification. *Proceedings of Machine Learning Research*, 81, 77–91.
  [proceedings.mlr.press/v81/buolamwini18a](https://proceedings.mlr.press/v81/buolamwini18a.html)
- Angwin, J., Larson, J., Mattu, S., & Kirchner, L. (2016). [Machine Bias](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing).
  *ProPublica*.
- Elsworth, C., et al. (2025). Measuring the environmental impact of delivering AI at Google scale. *arXiv*.
  [doi:10.48550/arXiv.2508.15734](https://doi.org/10.48550/arXiv.2508.15734)
- Li, P., Yang, J., Islam, M. A., & Ren, S. Making AI less "thirsty": Uncovering and addressing the secret water
  footprint of AI models. *arXiv*. [doi:10.48550/arXiv.2304.03271](https://doi.org/10.48550/arXiv.2304.03271)
- Regolamento (UE) 2024/1689 sull'intelligenza artificiale ([AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)).
- Legge 23 settembre 2025, n. 132, *Disposizioni e deleghe al Governo in materia di intelligenza artificiale*
  (Gazzetta Ufficiale n. 223 del 25 settembre 2025).

Elenco completo in [Letture e materiali](../letture.md#blocco-d-intelligenza-artificiale-e-llm).

## Parole chiave

[Prompt](../glossario.md#prompt) ·
[Piaggeria](../glossario.md#piaggeria) ·
[Allucinazione](../glossario.md#allucinazione) ·
[Lettura laterale](../glossario.md#lettura-laterale) ·
[Post-editing](../glossario.md#post-editing) ·
[Dichiarazione d'uso dell'AI](../glossario.md#dichiarazione-duso-dellai) ·
[Rilevatore di testo generato](../glossario.md#rilevatore-di-testo-generato) ·
[Integrità accademica](../glossario.md#integrita-accademica) ·
[Bias algoritmico](../glossario.md#bias-algoritmico) ·
[GDPR](../glossario.md#gdpr) ·
[Deepfake](../glossario.md#deepfake) ·
[AI Act](../glossario.md#ai-act)
