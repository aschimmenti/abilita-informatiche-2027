# L15 · Un sito con l'AI, e il ripasso del corso

<p class="meta">Online · 2 ore · Chiusura</p>

!!! abstract "In sintesi"
    L'ultima lezione ha due parti. Nella prima costruiamo un piccolo sito con l'aiuto di un chatbot: un solo file
    `index.html`, una cartella di immagini, un prompt già pronto. Poi lo colleghiamo a un repository con
    **GitHub Desktop** e lo pubblichiamo con **GitHub Pages**, come nella L08 ma senza passare dal browser per
    caricare i file. Nella seconda parte seguiamo il **viaggio di quel file**, dal prompt allo schermo di chi lo apre:
    ogni tappa è un argomento del corso, e alla fine avremo ripassato tutti e quattro i blocchi. Chiudiamo con
    l'esame: come funziona e come prepararsi.

<div class="slides-embed">
  <iframe src="../../slides/L15.html" title="Slide della lezione 15" loading="lazy" allowfullscreen></iframe>
</div>
<p class="slides-links">
  <a class="md-button" href="../../slides/L15.html" target="_blank" rel="noopener">Slide a schermo intero</a>
  <a class="md-button" href="../../slides/L15.pdf" target="_blank" rel="noopener">Slide in PDF</a>
  <a class="md-button" href="../../assets/files/prompt-sito-L15.txt" target="_blank" rel="noopener">Il prompt in un file di testo</a>
</p>

## Obiettivi

Alla fine della lezione saprete:

- far scrivere a un chatbot una pagina HTML con **vincoli precisi**, e controllare che li abbia rispettati;
- creare con **GitHub Desktop** una cartella collegata a un repository, salvare una versione (**commit**) e
  mandarla su GitHub (**push**);
- pubblicare il repository con **GitHub Pages** e aggiornarlo;
- raccontare che cosa succede a una pagina web dal momento in cui la chiedete a un chatbot a quello in cui
  qualcuno la apre, collegando ogni passaggio alle lezioni del corso.

!!! info "Prima della lezione (15 minuti)"
    1. **L'account GitHub** della L08. Se non l'avete, iscrivetevi su [github.com/signup](https://github.com/signup).
    2. **GitHub Desktop**, gratuito, per Windows e macOS: scaricatelo da
       [desktop.github.com](https://desktop.github.com/), installatelo e accedete con il vostro account GitHub
       (all'avvio, *Sign in to GitHub.com*: si apre il browser e confermate). Se vi chiede nome ed e-mail per Git,
       usate gli stessi dell'account.
    3. **Visual Studio Code**, già installato per la L08.
    4. **Un chatbot**: quello che usate di solito, nella versione gratuita.
    5. **Una foto** da pubblicare: una vostra, oppure un'immagine che vi rappresenta con licenza Creative Commons, da
       Wikimedia Commons o Openverse (L07).

    Chi usa Linux non ha GitHub Desktop ufficiale: può caricare i file dal browser come nella L08.

---

<p class="meta">Parte 1 · Il laboratorio</p>

## 1. Che cosa costruiamo

Il vostro **sito personale di presentazione**: una pagina sola, con il vostro nome come titolo, che potete mettere
nel curriculum, nella firma delle e-mail o nel profilo LinkedIn. È una versione più completa della pagina della L08.
Dentro ci mettete:

- il nome e una riga che vi presenta;
- tre o quattro frasi su di voi, sui vostri studi e sui vostri interessi;
- formazione ed esperienze, dalla più recente;
- le lingue che conoscete, ciascuna con un saluto in quella lingua, marcato con `lang` (L08);
- una foto, con il suo testo alternativo;
- i link ai vostri profili: LinkedIn, ORCID (L05) se l'avete, GitHub, l'e-mail istituzionale;
- nel piè di pagina, la **licenza** dei testi e la **dichiarazione d'uso dell'AI** (L14).

I testi li scrivete voi, senza chatbot. Un modello che non vi conosce può soltanto inventare una biografia plausibile
(L13), e su una pagina che porta il vostro nome questo è il rischio peggiore. Il chatbot si occupa dell'HTML e del CSS,
che è la parte che conoscete meno. Scrivere codice chiedendolo a un chatbot invece di scriverlo a mano si chiama ormai
***vibe coding***, un'espressione coniata dall'informatico Andrej Karpathy nel febbraio 2025. Nella versione originale
si accetta il codice senza leggerlo; noi lo leggeremo e lo controlleremo.

Con la matrice della L14: impaginare una pagina è un compito di cui potete **verificare il risultato** e che non dovete
imparare a fare a mano, quindi si può delegare. Che cosa dire di voi, invece, lo sapete solo voi.

!!! warning "Che cosa non mettere"
    Il sito è pubblico, e le versioni precedenti restano visibili anche dopo che lo avrete cambiato, nella storia
    del repository (sezione 4). Niente indirizzo di casa, numero di telefono, data di nascita o codice fiscale. L'e-mail
    istituzionale è meglio di quella personale: i programmi che raccolgono indirizzi per lo spam leggono le pagine come i
    *crawler* dei motori di ricerca (L07). E prima di pubblicare una foto controllate i suoi **metadati**: potrebbe
    contenere le coordinate GPS del luogo in cui l'avete scattata (L02).

### La cartella

```text
mio-sito/
├── index.html
└── img/
    └── foto.jpg
```

Tutto sta in un unico file HTML. Il CSS va dentro un elemento `<style>` nell'`<head>`, invece che in un file
`stile.css` separato come nella L08, e **JavaScript non serve**. Una pagina così si apre con un doppio clic, si
controlla leggendo un solo file e funziona su GitHub Pages senza altro.

!!! tip "Nomi dei file"
    Usate solo lettere minuscole senza accenti, numeri e trattini: `foto-biblioteca.jpg`, non `Foto Biblioteca.JPG`.
    Il server di GitHub Pages distingue maiuscole e minuscole, il vostro computer spesso no: una pagina che sul
    vostro portatile funziona può non trovare l'immagine una volta pubblicata.

---

## 2. Il prompt

Il prompt usa le tecniche della L14: **contesto** (chi siete e che cosa sapete), **obiettivo**, **vincoli**
numerati, **formato** della risposta e una richiesta di **verifica** finale. Copiatelo, sostituite le parti tra
parentesi quadre e incollatelo nel chatbot. Lo trovate anche in un
[file di testo](../assets/files/prompt-sito-L15.txt) da scaricare.

```text
Sono una studentessa / uno studente di laurea magistrale in [CORSO DI LAUREA].
Conosco le basi di HTML e CSS (elementi, attributi, titoli, elenchi, link,
immagini, regole CSS con selettori e classi), ma non so programmare.

OBIETTIVO
Scrivi il mio sito personale di presentazione: una sola pagina,
con il mio nome come titolo principale.

CONTENUTI (li fornisco io: non inventare nulla e non aggiungere testi tuoi)
1. Nome e una riga che dice chi sono:
   [NOME COGNOME] - [ES. "STUDENTESSA DI LINGUE ALL'UNIVERSITÀ DI BOLOGNA"]
2. Chi sono: [TRE O QUATTRO FRASI SU DI VOI, I VOSTRI STUDI, I VOSTRI INTERESSI]
3. Formazione ed esperienze, dalla più recente:
   [ELENCO: ANNI, TITOLO O RUOLO, ISTITUZIONE]
4. Le lingue che conosco, con il livello, e per ciascuna un saluto
   in quella lingua: [ELENCO, CON I SALUTI SCRITTI DA VOI]
5. Una foto: il file è img/[NOME-FILE].jpg e mostra [DESCRIZIONE].
   Se non è una mia foto, autore e licenza: [AUTORE, LICENZA]
6. Contatti, come link: [LINKEDIN, ORCID, GITHUB, EMAIL ISTITUZIONALE:
   SOLO QUELLI CHE VOLETE RENDERE PUBBLICI, CON GLI INDIRIZZI COMPLETI]

VINCOLI
1. Un solo file, index.html, completo dalla prima all'ultima riga.
2. Il CSS va dentro un unico elemento <style> nell'<head>.
   Nessun file CSS separato.
3. Nessun JavaScript: niente elementi <script> e niente attributi
   come onclick.
4. Nessuna risorsa esterna: niente Google Fonts, niente librerie,
   niente immagini prese da internet. Usa solo caratteri di sistema.
5. Le immagini si richiamano con percorsi relativi: img/nome-file.jpg.
6. <html lang="it"> e <meta charset="utf-8">. Ogni saluto in
   un'altra lingua ha il suo attributo lang.
7. Accessibilità: un solo <h1>, titoli in ordine, un alt descrittivo
   per la foto, link che dicono dove portano ("Il mio profilo
   LinkedIn", non "clicca qui"). L'email è un link mailto:.
8. Nel piè di pagina: "Testi rilasciati con licenza CC BY 4.0" e
   questa dichiarazione: "Il codice HTML e CSS di questa pagina è stato
   scritto con [NOME DEL CHATBOT] il [DATA] e rivisto da me. I testi
   sono miei."

STILE
[Sobrio ed elegante / colorato e vivace / minimalista], leggibile anche
sul telefono, con righe di testo non troppo lunghe. I contatti in fondo,
ben visibili.

FORMATO DELLA RISPOSTA
Prima il codice completo in un unico blocco. Poi al massimo cinque
punti che spiegano le scelte del CSS. Infine controlla il tuo codice
vincolo per vincolo e dimmi se ne hai violato qualcuno.
```

Alcune scelte del prompt meritano una spiegazione.

- **«Non inventare nulla».** Un LLM continua il testo nel modo più plausibile (L13). Se gli chiedete un sito su di
  voi senza darvi i contenuti, scriverà una biografia plausibile: studi che non avete fatto, lingue che non parlate,
  un profilo LinkedIn con un indirizzo inventato (L13, L14).
- **I vincoli numerati.** Sono più facili da controllare per voi, e il modello li tratta come una lista da rispettare.
- **«Controlla vincolo per vincolo».** È la verifica interna della L14. Non sostituisce la vostra, ma spesso fa
  emergere da sola un `<script>` o un carattere scaricato da internet.

### Che cosa dovreste ottenere

Il codice cambierà da chatbot a chatbot, ma lo scheletro dev'essere simile a questo (Maria Rossi è un nome di fantasia):

```html
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Maria Rossi</title>
  <style>
    body { max-width: 42rem; margin: 2rem auto; padding: 0 1rem;
           font-family: Georgia, serif; line-height: 1.6; }
    h1, h2 { color: #980260; }
    /* … altre regole … */
  </style>
</head>
<body>
  <header>
    <img src="img/foto.jpg" alt="Maria Rossi sorride davanti a una libreria">
    <h1>Maria Rossi</h1>
    <p>Studentessa di Lingue e letterature straniere all'Università di Bologna</p>
  </header>
  <main>
    <section><h2>Chi sono</h2> … </section>
    <section><h2>Formazione ed esperienze</h2> <ul> … </ul> </section>
    <section><h2>Lingue</h2>
      <ul>
        <li>Inglese, C1: <span lang="en">Hello!</span></li>
        <li>Spagnolo, B2: <span lang="es">¡Hola!</span></li>
      </ul>
    </section>
    <section><h2>Contatti</h2>
      <a href="https://www.linkedin.com/in/…">Il mio profilo LinkedIn</a>
      <a href="mailto:maria.rossi@studio.unibo.it">Scrivimi</a>
    </section>
  </main>
  <footer> … </footer>
</body>
</html>
```

La riga `<meta name="viewport" …>` non l'avevamo vista nella L08: dice al telefono di non rimpicciolire la pagina come
se fosse uno schermo da computer. Gli elementi `header`, `main`, `section` e `footer` sono marcatura **descrittiva**
(L03): dicono che cosa è una parte della pagina, non come appare.

---

## 3. Controllare il risultato

Il chatbot vi ha dato del codice. Prima di pubblicarlo, controllatelo.

1. **Create la cartella** `mio-sito` (nella sezione 4 la creerà GitHub Desktop; per ora va bene anche sul desktop),
   con dentro `img/` e la vostra immagine.
2. **In VS Code** create `index.html`, incollate il codice e salvate.
3. **Cercate** (`Ctrl+F`, su Mac `Cmd+F`) queste parole: `script`, `onclick`, `http`. Le prime due non devono
   comparire. `http` deve comparire solo nei link che avete fornito voi, come quelli ai vostri profili: se trovate
   `fonts.googleapis.com` o un'immagine presa da un sito, il vincolo 4 non è stato rispettato.
4. **Aprite il file** con un doppio clic: si apre nel browser. Le lettere accentate sono a posto? L'immagine si vede?
5. **Leggete ogni frase.** Il testo dev'essere quello che avete scritto voi: il modello tende a «migliorarlo», ad
   aggiungere un aggettivo, a completare un riferimento.
6. **Provate i link**, uno per uno: portano al vostro profilo, o a quello di un omonimo? L'e-mail si apre?
7. **Validate** la pagina sul [validatore del W3C](https://validator.w3.org/#validate_by_upload): *Validate by File
   Upload*, scegliete `index.html`, *Check*. Non serve registrarsi. Gli errori segnalati sono errori di marcatura, come
   un elemento aperto e non chiuso.

### Correggere con il chatbot

Il primo risultato è una bozza (L14). Chiedete le correzioni una alla volta, in modo preciso.

| Invece di… | Scrivete… |
|---|---|
| *Non mi piace, rifallo.* | *Il testo è troppo largo sul computer: limita la larghezza a circa 40 caratteri per riga e centra la pagina.* |
| *Togli le cose esterne.* | *Alla riga 9 c'è un link a Google Fonts: toglilo e usa Georgia, serif. Restituisci il file completo.* |
| *Fallo più bello.* | *Metti i link dei contatti in una riga di pulsanti con i bordi arrotondati e la foto rotonda accanto al nome.* |
| *Correggi gli errori.* | *Il validatore del W3C dice: «[incollate l'errore]». Correggi solo quello.* |

Chiedete sempre **il file completo** e sostituite tutto il contenuto di `index.html`: incollare pezzi di codice qua e
là è il modo più rapido per rompere la pagina.

---

## 4. Dalla cartella a GitHub: GitHub Desktop

Nella L08 avete caricato i file dal browser. Funziona, ma per ogni modifica bisogna ricaricarli, e GitHub non sa
quale versione viene prima di quale. Oggi usiamo **Git** attraverso **GitHub Desktop**, senza riga di comando.

**Git** è un programma di **controllo di versione**: tiene la storia di una cartella, una versione dopo l'altra, e
permette di vedere che cosa è cambiato e di tornare indietro. **GitHub** è un servizio online che conserva una copia
di quella cartella e della sua storia. **GitHub Desktop** è l'interfaccia grafica che collega le due cose.

<figure markdown>
![Tre riquadri: la cartella sul vostro computer, il repository su GitHub, il sito pubblico. Commit salva una versione nella cartella, Push origin la manda su GitHub, Pages la pubblica](../assets/img/L15/git-flusso.png){ width=900 loading=lazy }
</figure>

Tre parole da sapere:

| Parola | Che cosa vuol dire | Il pulsante in GitHub Desktop |
|---|---|---|
| **Repository** | una cartella di cui Git conserva la storia | *Create repository* |
| **Commit** | una versione salvata, con un messaggio che dice che cosa è cambiato | *Commit to main* |
| **Push** | mandare su GitHub i commit fatti sul vostro computer | *Push origin* |

`main` è il nome del ramo principale della storia; `origin` è il nome che Git dà alla copia su GitHub.

### Passo 1 · Creare il repository

1. In GitHub Desktop: **File → New repository…**
2. **Name**: `mio-sito`. **Local path**: la cartella in cui volete crearlo (di solito *Documenti/GitHub*).
   Spuntate **Initialize this repository with a README**.
3. Cliccate **Create repository**. GitHub Desktop crea sul vostro computer la cartella `mio-sito`, con dentro un file
   `README.md`, e la registra come repository.

### Passo 2 · Mettere i file nella cartella

1. **Repository → Show in Explorer** (su Mac **Show in Finder**): si apre la cartella `mio-sito`.
2. Copiateci dentro `index.html` e la cartella `img/`.
3. Tornate in GitHub Desktop: nella colonna **Changes** compaiono i file nuovi. Cliccandone uno, vedete a destra il
   contenuto, con le righe aggiunte in verde.

### Passo 3 · Il primo commit

1. In basso a sinistra, nel campo **Summary**, scrivete che cosa avete fatto: `Prima versione del sito`.
2. Cliccate **Commit to main**.

La versione è salvata **sul vostro computer**. Su GitHub, per ora, non c'è ancora niente.

### Passo 4 · Pubblicare il repository

1. Cliccate **Publish repository**, in alto.
2. **Togliete la spunta** da **Keep this code private**. Con un account gratuito, GitHub Pages funziona solo con i
   repository pubblici.
3. Cliccate **Publish Repository**. I file partono verso GitHub.
4. Per controllare: **Repository → View on GitHub**. Si apre la pagina del repository nel browser.

### Passo 5 · Accendere GitHub Pages

Nella pagina del repository, sul sito di GitHub:

1. **Settings** (in alto a destra, con l'icona dell'ingranaggio) → **Pages** (nella colonna a sinistra).
2. In **Build and deployment**, alla voce **Source**, lasciate **Deploy from a branch**.
3. Alla voce **Branch** scegliete **main** e la cartella **/ (root)**, poi **Save**.
4. Aspettate uno o due minuti e ricaricate la pagina: in alto compare l'indirizzo del sito, con il pulsante
   **Visit site**.

L'indirizzo ha questa forma:

```text
https://nomeutente.github.io/mio-sito/
```

### Passo 6 · Modificare e aggiornare

Da qui in poi il ciclo è sempre lo stesso:

1. modificate `index.html` in VS Code e salvate (da GitHub Desktop: **Repository → Open in Visual Studio Code**);
2. in GitHub Desktop guardate le modifiche: righe tolte in rosso, righe aggiunte in verde;
3. scrivete un messaggio e cliccate **Commit to main**;
4. cliccate **Push origin**;
5. dopo un minuto il sito è aggiornato. Se non vedete le modifiche, ricaricate la pagina forzando l'aggiornamento
   (`Ctrl+Shift+R`, su Mac `Cmd+Shift+R`): il browser conserva una copia della versione precedente.

La scheda **History** di GitHub Desktop mostra tutti i commit, con data, messaggio e modifiche. Se una modifica rompe la
pagina, cliccate con il tasto destro sul commit sbagliato e scegliete **Revert changes in commit**: Git crea un nuovo
commit che annulla quello.

!!! warning "Avete già il sito della L08?"
    Il repository `nomeutente.github.io` della L08 resta com'è, all'indirizzo `https://nomeutente.github.io`. Il sito di
    oggi vive accanto, in `https://nomeutente.github.io/mio-sito/`. Visto che è una versione più completa della stessa
    pagina, potete anche metterlo al posto di quella della L08, all'indirizzo più corto. In
    GitHub Desktop scegliete **File → Clone repository…**, selezionate `nomeutente.github.io`, copiate i nuovi file
    nella cartella scaricata e fate commit e push: la pagina vecchia resta comunque nella storia.

### Se qualcosa va storto

| Che cosa vedete | Perché succede | Che cosa fare |
|---|---|---|
| **404** all'indirizzo del sito | Pages non è ancora attivo, oppure il file non si chiama `index.html` | aspettate due minuti; controllate *Settings → Pages* e il nome del file |
| Nelle impostazioni Pages non è disponibile | il repository è privato | *Settings → General → Danger Zone → Change visibility* e rendetelo pubblico |
| L'immagine non si vede online, ma sul computer sì | maiuscole e minuscole diverse tra il nome del file e l'`src` | rinominate il file tutto in minuscolo e correggete l'`src` |
| Lettere accentate sbagliate (`Ã¨` al posto di `è`) | manca `<meta charset="utf-8">`, oppure il file non è salvato in UTF-8 | aggiungete la riga; in VS Code controllate in basso a destra che ci sia *UTF-8* |
| Il sito non cambia dopo il push | il browser mostra la copia vecchia, o GitHub sta ancora pubblicando | ricaricate con `Ctrl+Shift+R`; nella scheda *Actions* del repository vedete se la pubblicazione è finita |
| GitHub Desktop dice che non avete il permesso | non avete fatto l'accesso, o con un altro account | *File → Options → Accounts* (su Mac *GitHub Desktop → Settings → Accounts*) |

Nessuno di questi problemi è nuovo: sono il 404 della L07, il *mojibake* della L02, i nomi di file della L02, i
permessi di accesso della L07.

---

<p class="meta">Parte 2 · Il ripasso</p>

## 5. Il viaggio di `index.html`

Il sito è online. Proviamo ora a raccontare che cosa è successo, dall'inizio alla fine, come se seguissimo il file.
Ogni tappa del viaggio è un argomento del corso.

<figure markdown>
![Nove riquadri collegati da frecce: il prompt, il codice, il file, il commit, il push, la visita, il sito nel Web, chi la legge, chi l'ha scritta, ciascuno con le lezioni corrispondenti](../assets/img/L15/viaggio.png){ width=900 loading=lazy }
</figure>

### Tappa 1 · Il prompt diventa codice (L13, L14)

Avete scritto il prompt in italiano. Prima di arrivare al modello, il testo è stato diviso in **token**, pezzi di
parola con un numero in un vocabolario fisso; in italiano ne servono circa un terzo in più che in inglese (L13). Il
modello ha letto tutto il prompt con il meccanismo di **attenzione** e ha generato la risposta **un token alla volta**,
scegliendo ogni volta tra i seguiti più probabili: è un modello **autoregressivo**. Il codice HTML lo sa scrivere
perché nel **pre-addestramento** ha letto moltissime pagine web e moltissimo codice pubblico, compreso quello dei
repository di GitHub. Il *fine-tuning* sulle istruzioni e il feedback umano (RLHF) lo hanno poi reso capace di
rispondere a una richiesta invece di continuare il testo.

Se fate la stessa richiesta due volte, ottenete due pagine diverse: la scelta del token ha una parte di **caso**,
regolata dalla **temperatura**. Se nel prompt non aveste dato i vostri testi, il modello avrebbe potuto inventarvi una
biografia plausibile: è un'**allucinazione**. Per questo il prompt dava contesto, vincoli e formato, e chiedeva una verifica
finale (L14).

### Tappa 2 · Il codice è marcatura (L01, L03, L04, L08)

Quello che il chatbot vi ha dato è scritto in due linguaggi. L'**HTML** è un **linguaggio di marcatura** (L01, L03):
annota un testo con dei *tag* e lo organizza in un **albero**, in cui `html` è la radice, `head` e `body` sono i suoi
figli, ogni `section` è figlia di `main`. Il **CSS** descrive l'aspetto con regole fatte di un **selettore** e di
alcune **dichiarazioni** (L08). Struttura da una parte, presentazione dall'altra: è la marcatura descrittiva della L03.

Nessuno dei due è un **linguaggio di programmazione** (L01, L04): la pagina non contiene istruzioni da eseguire in
sequenza, con selezioni e cicli, ed è per questo che abbiamo escluso JavaScript. Chi esegue un algoritmo, qui, è il
browser: legge il testo, costruisce l'albero, applica le regole e disegna la pagina.

Il prompt, d'altra parte, era scritto con il **pensiero computazionale** della L04: avete **scomposto** la pagina in
sezioni, avete **astratto** lasciando fuori i dettagli che non contavano, avete dato istruzioni precise e non ambigue.

### Tappa 3 · Il file sul disco (L01, L02)

Quando avete premuto *Salva* in VS Code, il testo è passato dalla **memoria centrale** (RAM), veloce ma volatile, alla
**memoria di massa** (SSD), che lo conserva anche a computer spento (L01). Il **processore** ha eseguito le istruzioni
dell'editor; il **sistema operativo** ha dato un nome al file e lo ha messo in una cartella, dentro un'altra cartella:
anche il disco è organizzato ad **albero**. VS Code, il browser e GitHub Desktop sono **applicazioni**; tutto insieme è
il **software**, che funziona sull'**hardware** secondo lo schema di von Neumann, con programmi e dati nella stessa
memoria (L01).

`index.html` è un file di **testo semplice**, cioè una sequenza di **byte** (L02). Ogni lettera dell'alfabeto inglese
occupa un byte; la `à` di *Abilità* ne occupa due, perché il file è in **UTF-8**, la codifica di **Unicode** che
assegna un numero a ogni carattere di ogni scrittura. Se il browser leggesse quei due byte con un'altra codifica,
vedreste `Ã`: il *mojibake*. Per questo la pagina dichiara `<meta charset="utf-8">`. È anche un **formato aperto**:
fra trent'anni qualsiasi editor di testo saprà ancora aprirlo.

L'immagine, invece, è una griglia di **pixel**, compressa con perdita se è un JPEG (L02). E una foto scattata con il
telefono può contenere, nei **metadati EXIF**, la data, il modello del telefono e le **coordinate GPS** del luogo in cui
l'avete scattata. Prima di pubblicarla, controllate (attività 2).

### Tappa 4 · Il commit (L03, L05)

Con *Commit to main* Git ha salvato una **versione** di tutta la cartella. La storia dei commit è una **lista**
ordinata nel tempo (L03); ogni commit ricorda quale lo precede, quindi la storia è anche un piccolo **grafo**.

Ogni commit ha un **identificativo** univoco, una lunga sequenza di cifre **esadecimali** (L02) come `a3f9c21…`,
calcolata a partire dal contenuto stesso: se cambia anche un solo byte, cambia l'identificativo. Come un DOI per un
articolo (L05), quel codice indica senza ambiguità una e una sola versione. E come un riferimento bibliografico, ogni
commit ha i suoi **metadati**: autore, data, messaggio.

### Tappa 5 · Il push: il viaggio in rete (L06)

Con *Push origin* i file sono partiti verso GitHub. Il nome `github.com` è stato tradotto in un **indirizzo IP** dal
**DNS**, che è organizzato ad albero e si legge da destra a sinistra (L06). GitHub Desktop ha aperto una connessione
cifrata; i dati sono stati divisi in **pacchetti**, che **TCP** numera e fa arrivare tutti e in ordine, mentre **IP**
li porta di **router** in router fino a destinazione: è la **commutazione di pacchetto** e la **pila TCP/IP** della
L06.

Dall'altra parte c'è un **server**, un computer senza schermo né tastiera, in un **data center** che ha un indirizzo,
un proprietario e un consumo di energia (L06). GitHub è un'azienda statunitense, di proprietà di Microsoft dal 2018.
Lungo la strada, con buona probabilità, i vostri pacchetti hanno attraversato un **cavo sottomarino** in fibra ottica:
la *nuvola*, come abbiamo visto, sta soprattutto sott'acqua.

### Tappa 6 · Qualcuno apre il sito (L06, L07)

Un'amica scrive `https://nomeutente.github.io/mio-sito/`. Smontiamo l'**URL** (L07): lo **schema** è `https`; il
**nome di dominio** è `nomeutente.github.io`, un sottodominio di `github.io`, a sua volta sotto il dominio di primo
livello `.io`; il **percorso** è `/mio-sito/`, e quando il percorso finisce con una barra il server restituisce il file
`index.html` di quella cartella.

Il DNS trova l'indirizzo IP, il browser apre una connessione sulla porta 443 e invia una richiesta **HTTP** con il
metodo `GET` (L06, L07). Fra le intestazioni comunica anche le lingue preferite. Il server risponde `200 OK`, oppure
`404 Not Found` se avete sbagliato il nome di un file. La **S** di HTTPS indica che la comunicazione è cifrata e che il
server ha un **certificato** valido per quel dominio: GitHub Pages lo fornisce gratis. Il lucchetto, però, non dice
niente sull'affidabilità dei contenuti (L07).

Il browser riceve i byte, li decodifica in UTF-8, costruisce l'albero degli elementi, applica le regole del CSS e
disegna la pagina. Se la vostra amica usa un lettore di schermo, sente il testo con la pronuncia della lingua
dichiarata in `lang` e l'immagine descritta dall'`alt`.

### Tappa 7 · Il sito nel Web (L07)

Il sito ora fa parte del **World Wide Web**, l'**ipertesto** distribuito inventato al CERN tra il 1989 e il 1991:
contiene link verso altre pagine (i vostri profili, per esempio) e altre pagine possono linkarlo (L07).

Se qualcuno lo linka, prima o poi il **crawler** di un motore di ricerca lo troverà, ne registrerà le parole
nell'**indice inverso** e lo ordinerà tra i risultati in base a centinaia di segnali, fra cui i link ricevuti
(**PageRank**).

Il sito ha anche una dimensione giuridica. I testi sono vostri e li avete rilasciati con licenza **CC BY 4.0**: chiunque
può riusarli citandovi. L'immagine ha la sua licenza, e se è CC BY-SA dovete indicarne autore e licenza. La pagina non
usa **cookie**, quindi non ha bisogno di banner. GitHub, però, registra gli **indirizzi IP** di chi la visita, per
ragioni di sicurezza: un indirizzo IP è un **dato personale** secondo il **GDPR** (L06, L07). E il repository è
pubblico: tutto quello che ci mettete, compresa la storia delle versioni precedenti, è visibile a chiunque.

### Tappa 8 · Chi legge la pagina (L09, L10, L11)

Per una macchina la vostra pagina è anche un **testo**, e quindi un piccolo **corpus** (L09). Si può **tokenizzare**,
contare i **type** e i **token**, assegnare a ogni parola la sua **parte del discorso**, costruire l'albero delle
**dipendenze** di ogni frase. Il passo in un'altra lingua, marcato con `lang`, dice esplicitamente a un programma quale
lingua aspettarsi, invece di costringerlo a indovinarla.

Se avete tradotto la presentazione in inglese con un traduttore automatico, il sistema è con ogni probabilità
**neurale** (L10): fluido, ma da rivedere con il **post-editing**. Controllate in particolare il genere: *the
researcher* può tornare in italiano come *il ricercatore* anche se siete una ricercatrice. È il **bias di genere** della
L10.

Incollate il testo della pagina nel [Laboratorio NLP](../laboratorio-nlp/index.html) del corso (L11): il riconoscimento
delle entità troverà il vostro nome, quello della vostra università, le città in cui avete studiato; il collegamento a Wikidata
proverà a dare a ciascuno un identificativo. Il vostro nome, molto probabilmente, sarà un'**entità NIL**: non ha una
voce nella base di conoscenza. Contate quante entità ha trovato correttamente e quante ne ha mancate: sono la
**precisione** e il **richiamo** (L11).

### Tappa 9 · Chi ha scritto la pagina (L12, L14)

Il chatbot è un sistema di **intelligenza artificiale** basato sul ***machine learning***: nessuno gli ha scritto le
regole dell'HTML, come si faceva con i **sistemi esperti** (L12); le ha ricavate dagli esempi. È una **rete neurale**
molto profonda (***deep learning***), con miliardi di **parametri** regolati durante l'addestramento.

Lo avete usato come la L14 suggeriva: avete **delegato** una parte che potete verificare (la grafica e la marcatura) e
avete tenuto per voi quella che solo voi potete scrivere (i testi su di voi). Lo avete **dichiarato** nel piè di pagina, dicendo
quale strumento, quando e per che cosa. Per l'**AI Act** europeo un chatbot è un sistema a **rischio limitato**, con
obblighi di **trasparenza**: chi ci parla deve sapere che è una macchina (L14). Restano aperte le domande sul **diritto
d'autore**: di chi è il codice che ha scritto, e che cosa si deve a chi ha scritto i testi e il codice da cui ha
imparato. E ogni risposta ha avuto un costo in energia, in un altro data center (L14).

---

## 6. Il corso in una tabella

Il viaggio tocca quasi tutto, ma non tutto. Per il ripasso, ecco per ogni lezione le idee da cui partire. Se una riga
non vi dice niente, riaprite quella lezione e rifate le domande *Mettetevi alla prova*.

| Lezione | Le idee principali |
|---|---|
| [L01](01-dati-e-macchine.md) | dati presi, non dati; dataset; la mappa di Snow; rendere computabile; Lovelace, Hollerith, Turing; hardware e software; von Neumann; CPU, RAM, memoria di massa |
| [L02](02-rappresentazione.md) | bit e byte; binario ed esadecimale; ASCII, Unicode, UTF-8, *mojibake*; carattere e glifo; pixel, campionamento, compressione; metadati; formati aperti |
| [L03](03-strutturare-i-dati.md) | lista, dizionario, tabella, albero, grafo; CSV, JSON, XML; marcatura descrittiva e di presentazione; TEI; triple, classi, proprietà, Linked Open Data |
| [L04](04-algoritmi.md) | pensiero computazionale; algoritmo; pseudocodice e diagrammi di flusso; sequenza, selezione, iterazione; ordinare e cercare; ricerca binaria |
| [L05](05-bibliografia-e-zotero.md) | riferimento e metadati; stili citazionali e CSL; ISBN, ISSN, DOI, ORCID, Handle; Zotero; verificare un riferimento |
| [L06](06-internet.md) | ARPANET; commutazione di pacchetto; pila TCP/IP; indirizzi IP; DNS; client/server; cavi sottomarini e data center; divario digitale; lingue in rete |
| [L07](07-web-e-societa.md) | ipertesto; CERN; URL, HTTP, codici di stato, HTTPS; motori di ricerca, indice inverso, PageRank; raccomandazioni e bolle; lettura laterale; cookie e GDPR; Creative Commons |
| [L08](08-laboratorio-pagina-web.md) | elementi e attributi; scheletro di una pagina; `lang` e `charset`; accessibilità; CSS; GitHub Pages |
| [L09](09-linguaggio-come-dato.md) | corpus e *treebank*; tokenizzazione; type e token; lemmi; legge di Zipf; concordanze e collocazioni; PoS e dipendenze; ambiguità |
| [L10](10-traduzione-automatica.md) | Georgetown-IBM e ALPAC; traduzione a regole, statistica, neurale; *n*-grammi; ipotesi distribuzionale e *word embeddings*; bias di genere; *post-editing* |
| [L11](11-nlp-nella-pratica.md) | classificare, etichettare, collegare, raggruppare; *gold standard*; precisione e richiamo; NER e schema BIO; collegamento a Wikidata; *sentiment*; *topic modelling* |
| [L12](12-intelligenza-artificiale.md) | che cosa chiamiamo AI; test di Turing; ELIZA; sistemi esperti; *machine learning* supervisionato, non supervisionato, per rinforzo; neuroni e reti; *deep learning* |
| [L13](13-large-language-model.md) | AI generativa; previsione del token successivo; temperatura; token e BPE; attenzione e finestra di contesto; pre-addestramento, *fine-tuning*, RLHF; allucinazioni |
| [L14](14-usare-l-ai.md) | stampella o allenatore; sei tecniche di prompt; tre domande per le fonti; policy di Ateneo e dichiarazione; bias, privacy, diritto d'autore, lavoro, deepfake, ambiente; AI Act |

Il [glossario](../glossario.md) raccoglie tutti i termini, con la lezione in cui compaiono per la prima volta.

---

## 7. L'esame

- Test al computer a **risposta multipla**: **30 domande** teoriche e di ragionamento.
- Durata: **60 minuti**.
- Un punto per ogni risposta corretta, zero per le risposte sbagliate o non date: conviene rispondere a tutto.
- **Idoneità con almeno 18 punti.** Il risultato si conosce subito.

Appelli della sessione invernale, nei laboratori di via Zamboni 34 (Lab. Informatica Affreschi e Lab. 3): **giovedì
7 gennaio 2027** alle 15:00 e **martedì 26 gennaio 2027** alle 10:00. Tutte le informazioni sono nella pagina
[Informazioni ed esame](../info.md).

### Come prepararsi

- **Studiate dalle pagine delle lezioni.** Le slide sono un supporto: le domande riguardano i contenuti delle pagine.
- **Rifate le domande *Mettetevi alla prova*** di ogni lezione, senza guardare la soluzione. Hanno lo stesso stile di
  quelle d'esame.
- **Le domande di ragionamento** chiedono di applicare un concetto a un caso nuovo: quanti byte occupa una parola,
  quale struttura dati conviene, quale errore restituisce un server, quale tecnica di prompt manca. Allenatevi a
  spiegare ogni concetto con un esempio vostro, magari preso dal sito di oggi.
- **Usate il chatbot come allenatore** (L14): chiedetegli di interrogarvi su una lezione, una domanda alla volta, e
  controllate le sue risposte sulla pagina della lezione.

---

## Attività

**Durante la lezione (online)**

1. **I testi.** Scrivete, senza chatbot, la presentazione, le esperienze, le lingue con i saluti e i contatti. Poi
   completate il prompt e fatevi scrivere la pagina.
2. **Il controllo.** Seguite i sette passi della sezione 3. Quanti vincoli aveva violato il chatbot al primo tentativo?
   Se ne ha violato qualcuno, se n'era accorto nella verifica finale?
3. **La pubblicazione.** Seguite i passi della sezione 4 e inviate al docente l'indirizzo del sito.
4. **Una modifica.** Cambiate una cosa (un colore, una riga della presentazione), fate commit e push e guardate il sito aggiornarsi.
   Poi aprite la scheda *History*: che cosa c'è scritto accanto al vostro commit?

**A casa (facoltativo)**

1. **I metadati.** Prima di pubblicare una vostra foto, controllatene le proprietà (su Windows: tasto destro →
   *Proprietà* → *Dettagli*; su Mac: Anteprima → *Strumenti* → *Mostra ispettore*). Ci sono coordinate GPS? Su Windows,
   nella stessa scheda, *Rimuovi proprietà e informazioni personali* crea una copia pulita.
2. **Il testo della pagina come dato.** Incollate il testo del sito nel [Laboratorio NLP](../laboratorio-nlp/index.html).
   Quali entità trova? Quali collega a Wikidata, e quali restano senza identificativo?
3. **Il viaggio raccontato da voi.** Senza guardare questa pagina, scrivete in dieci righe che cosa succede tra il
   momento in cui qualcuno scrive l'indirizzo del vostro sito e quello in cui lo vede. Poi confrontate con le tappe 5 e
   6.

---

## Mettetevi alla prova

Quindici domande, una o due per lezione, nello stile dell'esame.

**1.** Secondo l'architettura di von Neumann, che cosa si conserva nella stessa memoria? *(L01)*

- A. Il sistema operativo e le applicazioni
- B. Le istruzioni del programma e i dati su cui lavora
- C. I dati in ingresso e quelli in uscita
- D. Il processore e la memoria centrale

??? success "Soluzione"
    **B.** È l'idea del programma memorizzato: per cambiare programma basta caricare in memoria altre istruzioni,
    senza ricablare la macchina.

**2.** State modificando `index.html` e il computer si spegne prima che salviate. Perché le modifiche si perdono? *(L01)*

- A. Perché erano nella memoria centrale, che è volatile
- B. Perché erano sul disco, che si cancella allo spegnimento
- C. Perché erano nella cache del browser
- D. Perché il file non era ancora in UTF-8

??? success "Soluzione"
    **A.** La RAM si svuota quando manca la corrente; la memoria di massa (disco, SSD) conserva i dati.

**3.** In UTF-8, quanti byte occupa la parola *città*? *(L02)*

- A. 5
- B. 6
- C. 10
- D. 20

??? success "Soluzione"
    **B.** Le quattro lettere *c, i, t, t* occupano un byte ciascuna, la *à* ne occupa due.

**4.** Una pagina mostra *perchÃ©* al posto di *perché*. Qual è la causa più probabile? *(L02)*

- A. Il font non contiene la lettera *é*
- B. Il testo è in UTF-8 ma viene letto con un'altra codifica
- C. Il file è troppo grande
- D. Il server ha risposto con un errore 404

??? success "Soluzione"
    **B.** È il *mojibake*: i due byte della *é* in UTF-8 vengono interpretati come due caratteri separati. Se mancasse il
    glifo nel font, si vedrebbe un quadratino vuoto (il *tofu*).

**5.** Nel codice `<ul><li>uno</li><li>due</li></ul>`, che relazione c'è tra gli elementi? *(L03)*

- A. Sono tre elementi indipendenti
- B. I due `li` sono figli di `ul`, in una struttura ad albero
- C. `ul` è figlio del primo `li`
- D. Formano una tabella

??? success "Soluzione"
    **B.** Gli elementi HTML si annidano: ogni elemento ha un solo genitore, e il documento intero è un albero.

**6.** Avete un elenco di 1.000 parole in ordine alfabetico. Con la ricerca binaria, quanti confronti servono al massimo
per trovarne una? *(L04)*

- A. Circa 10
- B. Circa 100
- C. 500
- D. 1.000

??? success "Soluzione"
    **A.** Ogni confronto dimezza le parole rimaste: 1.000, 500, 250… In una decina di passi ne resta una sola. La ricerca
    lineare, nel caso peggiore, ne richiede 1.000.

**7.** Che cos'è un DOI? *(L05)*

- A. Il codice che identifica un libro a stampa
- B. Un identificativo persistente di un oggetto digitale, come un articolo
- C. Il codice che identifica un autore
- D. Lo stile di citazione delle riviste scientifiche

??? success "Soluzione"
    **B.** Il libro ha l'ISBN, la rivista l'ISSN, l'autore l'ORCID. Il DOI continua a puntare all'articolo anche se
    cambia l'indirizzo della pagina che lo ospita.

**8.** Quando aprite `https://nomeutente.github.io/mio-sito/`, che cosa fa il DNS? *(L06)*

- A. Cifra la comunicazione
- B. Traduce il nome di dominio in un indirizzo IP
- C. Divide la pagina in pacchetti
- D. Controlla che la pagina non contenga errori

??? success "Soluzione"
    **B.** La cifratura è compito di HTTPS (TLS), la divisione in pacchetti dei protocolli di trasporto e di rete.

**9.** Quale protocollo garantisce che tutti i pacchetti di un file arrivino e vengano rimessi in ordine? *(L06)*

- A. IP
- B. DNS
- C. TCP
- D. HTML

??? success "Soluzione"
    **C.** IP porta ogni pacchetto a destinazione ma non garantisce che arrivi; TCP chiede conferma, rispedisce quelli
    persi e li riordina. HTML non è un protocollo.

**10.** Avete scritto nel codice `<img src="img/Foto.jpg">`, ma il file si chiama `foto.jpg`. Sul sito pubblicato il
browser chiede l'immagine al server. Che codice di stato riceve? *(L07, L08)*

- A. 200
- B. 301
- C. 404
- D. 500

??? success "Soluzione"
    **C.** Per il server `Foto.jpg` e `foto.jpg` sono due nomi diversi, e il primo non esiste: è un errore del client
    (famiglia `4xx`). Gli errori `5xx` sono errori del server.

**11.** Volete usare nel vostro sito una foto di Wikimedia Commons con licenza CC BY-SA. Che cosa dovete fare? *(L07)*

- A. Niente: le foto di Wikimedia sono di pubblico dominio
- B. Indicare autore e licenza, e rilasciare con la stessa licenza un'eventuale versione modificata
- C. Chiedere il permesso all'autore
- D. Non potete usarla in un sito personale

??? success "Soluzione"
    **B.** BY chiede l'attribuzione, SA (*Share Alike*) chiede che le opere derivate abbiano la stessa licenza.

**12.** Nella frase *la casa e la sua casa*, quanti token e quanti type ci sono? *(L09)*

- A. 6 token e 6 type
- B. 6 token e 4 type
- C. 4 token e 6 type
- D. 5 token e 4 type

??? success "Soluzione"
    **B.** Le parole totali sono sei; quelle diverse sono quattro (*la*, *casa*, *e*, *sua*), perché *la* e *casa*
    compaiono due volte.

**13.** Un sistema di riconoscimento delle entità trova 10 nomi in un testo. 8 sono corretti, ma nel testo ce n'erano 16.
Quali sono precisione e richiamo? *(L11)*

- A. Precisione 80%, richiamo 50%
- B. Precisione 50%, richiamo 80%
- C. Precisione 80%, richiamo 80%
- D. Precisione 62,5%, richiamo 50%

??? success "Soluzione"
    **A.** Precisione: di quello che ha trovato, quanto è giusto (8 su 10). Richiamo: di quello che c'era da trovare,
    quanto ha trovato (8 su 16).

**14.** Chiedete due volte lo stesso prompt allo stesso chatbot e ottenete due pagine diverse. Perché? *(L13)*

- A. Perché il modello impara da ogni conversazione e cambia idea
- B. Perché la scelta di ogni token ha una componente casuale, regolata dalla temperatura
- C. Perché il secondo prompt è stato tokenizzato in modo diverso
- D. Perché il modello cerca la pagina su internet

??? success "Soluzione"
    **B.** Il modello calcola le probabilità dei token possibili e ne estrae uno; con una temperatura più alta, anche i
    token meno probabili hanno qualche possibilità.

**15.** Quale di questi elementi del prompt della sezione 2 serve soprattutto a evitare le allucinazioni? *(L13, L14)*

- A. «Leggibile anche sul telefono»
- B. «Un solo file, index.html»
- C. «Li fornisco io: non inventare nulla e non aggiungere testi tuoi»
- D. «Prima il codice completo in un unico blocco»

??? success "Soluzione"
    **C.** Se i contenuti li date voi, il modello non deve produrre un seguito plausibile per riempire i vuoti. Le altre
    richieste riguardano il formato e i vincoli tecnici.

---

## Per approfondire

- GitHub. [Creating your first repository using GitHub Desktop](https://docs.github.com/en/desktop/overview/creating-your-first-repository-using-github-desktop),
  la guida ufficiale passo per passo (in inglese).
- GitHub. [Documentazione di GitHub Pages](https://docs.github.com/en/pages) (in inglese).
- Chacon, S., & Straub, B. (2014). [*Pro Git*](https://git-scm.com/book/it/v2) (2ª ed.). Apress. Il libro di
  riferimento su Git, gratuito online, in parte tradotto in italiano.
- MDN Web Docs. [Imparare lo sviluppo web](https://developer.mozilla.org/it/docs/Learn_web_development): HTML e CSS
  spiegati passo per passo.
- W3C. [Markup Validation Service](https://validator.w3.org/), il validatore delle pagine HTML.

Elenco completo in [Letture e materiali](../letture.md).

## Parole chiave

[Vibe coding](../glossario.md#vibe-coding) ·
[Controllo di versione](../glossario.md#controllo-di-versione) ·
[Git](../glossario.md#git) ·
[Repository](../glossario.md#repository) ·
[Commit](../glossario.md#commit) ·
[Push](../glossario.md#push) ·
[GitHub Pages](../glossario.md#github-pages) ·
[HTML](../glossario.md#html) ·
[CSS](../glossario.md#css) ·
[UTF-8](../glossario.md#utf-8) ·
[DNS](../glossario.md#dns-domain-name-system) ·
[HTTP e HTTPS](../glossario.md#http-e-https) ·
[Prompt](../glossario.md#prompt) ·
[Allucinazione](../glossario.md#allucinazione)
