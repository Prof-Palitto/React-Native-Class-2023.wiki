In questa lezione applicheremo quello che abbiamo visto fino ad ora per sviluppare un'APPlicazione che, date una o più parole, mostri i film con titoli contenenti tali parole.

Per fare questo utilizzeremo OMDb API - una API per accedere al "Open Movie Database".

### Text Input
Vediamo un altro componente che potrebbe essere utile... un modo per chiedere all'utente di inserire del testo
```
      <TextInput
          style={styles.input}
          placeholder="LA MIA PRIMA APP!"
          returnKeyType="search"
          onChangeText={setText}
          onSubmitEditing={console.log(text)}>
          value={text}
      </TextInput>
```
L'attributo `onChangeText={setText}` va a inserire il testo digitato nella variabile di STATO "text" che dobbiamo inserire nella nostra App()
`const [text, setText] = useState();`

L'attributo `returnKeyType="search"` permette di personalizzare la tastiera del telefono con il return-key che mostra una lente di ingrandimento.

e il relativo STYLE
```
  input: {
    width: '85%',
    color: 'white',
    borderColor: 'white',
    height: 40,
    margin: 20,
    borderWidth: 1,
    padding: 10,
  },
```

### Icons
Possiamo usare svariate ICONS nella nostra APP, quelle che scegliamo dobbiamo importarle per usarle: `import { MaterialIcons } from '@expo/vector-icons';`

e le possiamo usare mediante il componente associato `<MaterialIcons name="search" size={24} color="white" />`

Il nome(name) seleziona quale ICON ci interessa usare.

Possiamo usare il componente `<TouchableOpacity` per trasformare l'ICONA in un pulsante:
```
        <TouchableOpacity
          onPress={() => {
            console.log(text);
            setText('');
          }}>
          <MaterialIcons name="search" size={24} color="white" />
        </TouchableOpacity>

```

Visto che vogliamo l'icona a fianco del TextInput, li possiamo inerire entrambi in una `View` :

```
      <View style={styles.search}>
        <TextInput
          style={styles.input}
          placeholder="LA MIA PRIMA APP"
          returnKeyType="search"
          onSubmitEditing={handleSubmit}
          onChangeText={(txt) => {
            inputText = txt;
          }}
          value={text}></TextInput>
        <TouchableOpacity
          onPress={() => {handleSubmit}
        >
          <MaterialIcons name="search" size={24} color="white" />
        </TouchableOpacity>
      </View>

```
Inoltre, visto che il pulsante inserito ha la stessa funzionalità del "RETURN", inseriamo la funzionalità all'interno di una funzione che verrà opportunamente eseguita nei due casi:
```
  const handleSubmit = () => {
    console.log('SUBMIT: ' + text);
    inputText = '';
    setText('');
  };

```
opportunamente stilizzato:
```
  input: {
    width: '85%',
    color: 'white',
    borderColor: 'white',
    height: 40,
    borderWidth: 1,
    padding: 10,
    marginRight: 20,
  },
  search: {
    width: '90%',
    margin: 20,
    flexDirection: 'row',
    fontSize: 18,
    fontWeight: 'bold',
    
  },
```
#### Challange exercise
fai in modo che una volta selezionata una scheda, quando inserito il testo nel TextInput, il testo venga inserito  nella parte bassa della scheda dopo l'immagine della scheda selezionata.

### OMDb API
La documentazione per [OMDb API](https://www.omdbapi.com/) descrive le varie opzioni che mette a disposizione.

Ognuno può [richiedere le KEY](https://www.omdbapi.com/apikey.aspx) con accesso gratuito fino a 1000 interrogazioni al giorno

Per risparmiare tempo oggi potete usare la mia KEY.

Dalla documentazione possiamo risalire a come accedere al Db e inseriamo nel nostro codice il seguente comando `const API_URL = 'http://www.omdbapi.com/?i=tt3896198&apikey=c4bfce58';`

Se dovessimo fare la ricerca di film contente la parola "matteo", dovremmo usare il segente URL: `https://www.omdbapi.com/?i=tt3896198&apikey=c4bfce58&s=matteo`.

Notate come alla fine dell'API_URL è stato aggiunto `&s=matteo`.

Prendiamo tale URL e inseriamolo nella barra degli indirizzi di un Browser e otteniamo la seguente risposta:
```
{
"Search":[{"Title":"Don Matteo","Year":"2000–","imdbID":"tt0178132","Type":"series","Poster":"https://m.media-amazon.com/images/M/MV5BZmZkY2JjOTMtMDc3Ni00OGIwLWFjYzktYWUyNjY0NGI4NmY5XkEyXkFqcGdeQXVyMTcxNTM0OQ@@._V1_SX300.jpg"},
    {"Title":"Sopralluoghi in Palestina per il vangelo secondo Matteo","Year":"1965","imdbID":"tt0059741","Type":"movie","Poster":"https://m.media-amazon.com/images/M/MV5BMTIwNjU3OTIxNV5BMl5BanBnXkFtZTcwMjk0NDQzMQ@@._V1_SX300.jpg"},
    {"Title":"Matteo Falkone","Year":"1960","imdbID":"tt1992179","Type":"movie","Poster":"https://m.media-amazon.com/images/M/MV5BZDQyODE1YjMtNjU3Ni00MTY3LThhZmUtMjJlZTRiOTNjZWI5L2ltYWdlXkEyXkFqcGdeQXVyNTkyMTcwODg@._V1_SX300.jpg"},
    {"Title":"Don Matteo: A Conversation with Milena Miconi","Year":"2013","imdbID":"tt2820902","Type":"movie","Poster":"N/A"},
    {"Title":"Matteo Garrone: The Player","Year":"2013","imdbID":"tt3219552","Type":"movie","Poster":"N/A"},
    {"Title":"Matteo Setti","Year":"2014","imdbID":"tt3640780","Type":"movie","Poster":"https://m.media-amazon.com/images/M/MV5BMjIzNjgzNzUyOF5BMl5BanBnXkFtZTgwNzM5OTg1MTE@._V1_SX300.jpg"},
    {"Title":"La vocazione di San Matteo","Year":"1984","imdbID":"tt3767144","Type":"movie","Poster":"N/A"},
    {"Title":"Don Matteo with Ron Rafael Shimshilashvili","Year":"2014","imdbID":"tt4326642","Type":"movie","Poster":"N/A"},
    {"Title":"Jade et Mattéo","Year":"2015","imdbID":"tt5128780","Type":"movie","Poster":"https://m.media-amazon.com/images/M/MV5BMDNiYWZiNzktZGYwYS00MmI0LTlmZWQtZDkxNzEwYjFhMWQxXkEyXkFqcGdeQXVyNDgyMDY4NTc@._V1_SX300.jpg"},
    {"Title":"Matteo","Year":"1990","imdbID":"tt5359638","Type":"movie","Poster":"N/A"}],
"totalResults":"15",
"Response":"True"
}
```

Viene restituito un Oggetto contenete i seguenti 3 attributi:

* Search: il cui valore è la lista della ricerca
* totalResults: il cui valore riporta il numero di risultati trovati
* Response: il cui valore è "True" (restituisce "False" in caso di nessun risultato trovato o di errore)

Andiamo ad analizzare la lista dei film restituita dalla ricerca...

viene restituito un []Array, al cui interno troviamo la lista di oggetti, ognuno con i dati di un film:
* Title: titolo
* Year: Anno
* imdbID: un codice che identifica il film all'interno del DB
* Type: il cui valore identifica il TIPO di film (film, serie televisiva, episodio)
* Poster: il cui valore è l'URL dell'immagine del poster del film... (nel caso non fosse disponibile viene restituito "N/A")

Il formato di questa risposta risponde alla grammatica JSON (JavaScript Object Notation) molto usata per le comunicazioni di dati tra applicazioni.

### la funzione di ricerca
Una volta inserito il testo della ricerca e premuto il tasto con la lente avviamo la ricerca con la seguente funzione

```
  const searchMovie = async () => {
    //console.log('seachMovies containing the words: ' + text);
    if (text) {
      const response = await fetch(`${API_URL}&s=${text}`);
      const data = await response.json();

      //console.log(data.Search);
      setMovies(data.Search);
    } else {
      setMovies([]);
    }
  }
```
Notate che la variabile di stato "text" è visibile all'interno della funzione "searchMovie" e quindi non è necessario inserirla come argomento della funzione.

Notate che per trasformare la risposta di tipo "testo in formato JSON" in un oggetto di Javascript uso la linea di comando `const data = await response.json();` , che applica il metodo ".json()" per elaborare la conversione. 

Per capire perchè viene usata la parola chiave "await" leggi la seguente sezione...

#### Programmazione Asincrona

Notiamo innanzi tutto che la funzione "searchMovie" è asincrona, il che significa che utilizza il `async` keyword e quindi può attendere il completamento di operazioni asincrone.

La funzione controlla se il valore di "text" esiste. Se esiste, la funzione procede con la chiamata di API per cercare il film con un titolo corrispondente al valore di text. Per fare questo, viene utilizzata la funzione "fetch", che è una funzione integrata in JavaScript che consente di fare richieste HTTP.

La risposta di tale richiesta arriva dopo un certo tempo che dipende da tanti fattori, quali la velocità della rete informatica... quindi la funzione si deve mettere in attesa della risposta prima di continuare.

`await` può essere utilizzato solo all'interno di una funzione asincrona, dichiarata con la parola chiave `async`. La parola chiave `await` serve ad attendere il completamento di un'operazione asincrona, ma non ha alcun effetto al di fuori di una funzione asincrona.

Quindi, se si utilizza `await` senza la parola chiave `async`, il compilatore genera un errore di sintassi, perché non può attendere il completamento di un'operazione asincrona al di fuori di una funzione asincrona.

Notate che una volta ricevuto la risposta dal Servizio OMDb vine settata la variabile di stato "movies"

##### APPROFONDIMENTO: Programmazione asincrona VS Programmazione multi-tasking

La programmazione asincrona e la programmazione multi-tasking sono due approcci differenti per gestire l'esecuzione di processi concorrenti.

La programmazione asincrona si riferisce all'esecuzione di operazioni in modo non bloccante, ovvero senza bloccare l'esecuzione di altre operazioni nel frattempo. In pratica, le operazioni asincrone vengono eseguite in background, mentre il flusso di controllo principale del programma può continuare a eseguire altre operazioni. La programmazione asincrona è spesso utilizzata per gestire operazioni di I/O (input/output), come la lettura e la scrittura di dati da un database o un file.

La programmazione multi-tasking, invece, si riferisce alla capacità di un sistema operativo di eseguire più processi/tasks contemporaneamente, condividendo la CPU e la memoria del computer. In questo caso, ogni processo ha un proprio flusso di controllo separato e può eseguire le proprie operazioni in modo indipendente, senza influire sugli altri processi/tasks in esecuzione. La programmazione multi-tasking può essere usata per aspettare una operazione di I/O senza interrompere tutto il programma (che è l'insieme delle varie tasks) ma interrompe solamente il task responsabile di ricevere e gestire l'operazione di I/O, come avviene con le funzioni asincrone.

### Challange
Adatta l'applicazione fino ad ora sviluppata per  fare la ricerca dei film data le parole chiave e per ogni film mostrare una scheda nel seguente formato: 

![image](https://user-images.githubusercontent.com/94290557/226719349-0d034a69-e12d-4e6b-83f8-ffb683fbb50e.png)

#### NOTA: come visualizzare una immagine dato il suo URI
`<Image style={styles.logo} source={{uri: movie.Poster}} />`

### Final Challange
Selezionato un film dalla lista data dal risultato della ricerca, fare un nuovo accesso al OMDb per richiedere la descrizione del film e visulizzarla usando una finestra modale che mostra la descrizione sotto la scheda.