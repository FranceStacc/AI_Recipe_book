# Gourmet_AI

### 🍴 Gourmet AI

Gourmet AI è un'applicazione web che genera ricette personalizzate utilizzando l'API di Gemini. Puoi specificare gli ingredienti che hai a disposizione, il tipo di cucina desiderato e il numero di persone, e l'app ti fornirà una ricetta su misura.

L'immagine qui sotto mostra l'interfaccia principale dove l'utente seleziona le opzioni prima di generare una ricetta.

<img src="img/Schermata-opzioni.png" alt="Schermata opzioni" width="700">

---

### 💻 Come funziona

L'applicazione si basa su tre file:

* **`index.html`**: Definisce la struttura della pagina web, inclusi i campi per gli ingredienti, la selezione del tipo di cucina, il contatore per il numero di persone e i pulsanti per interagire con l'app.

* **`style.css`**: Gestisce lo stile e il layout dell'interfaccia, includendo le transizioni tra le diverse schermate (opzioni, caricamento e risultati).

* **`script.js`**: Contiene la logica dell'applicazione. Si occupa di:

    * **Gestire gli input dell'utente**: Incrementa e decrementa il numero di persone e recupera gli ingredienti e il tipo di cucina selezionato.

    * **Chiamare l'API di Gemini**: Crea un prompt dinamico in base alle scelte dell'utente e invia una richiesta all'endpoint dell'API. Il prompt richiede una risposta in formato JSON puro contenente il nome della ricetta e le relative informazioni (dettagli e preparazione).

    * **Visualizzare i risultati**: Una volta ricevuta la risposta dall'API, il codice analizza il JSON e genera le schede delle ricette, mostrandole all'utente.

    * **Gestire l'interfaccia**: Alterna tra le schermate (`.schermata-opzioni`, `.schermata-caricamento`, `.schermata-risultati`) per mostrare il processo di generazione della ricetta.

---

### 🛠️ Come avviare il progetto

#### Prerequisiti

* Una Gemini API Key valida. (https://aistudio.google.com/apikey)
* Un browser web per eseguire l'applicazione.

#### Installazione

1.  Clona o scarica i file del progetto.
2.  Apri il file `script.js` e sostituisci `"GEMINI_API_KEY"` con la tua chiave API Gemini.
3.  Apri il file `index.html` nel tuo browser web.