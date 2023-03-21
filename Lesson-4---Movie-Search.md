In questa lezione applicheremo quello che abbiamo visto fino ad ora per sviluppare un'APPlicazione che data una o più parole mostri i film con titoli contenenti tali parole.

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

