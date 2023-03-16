## Rendiamo le schede interattive
Un altra cosa che potremmo aggiungere alla nostra APP, è che una volta selezionato una scheda, questa si APRE mostrando alcuni dettagli riguardo la scheda stessa.

### Selezione di una scheda mediamte il tocco
Per fare questo possiamo usare un componente chiamato `<TouchableOpacity` che racchiude la nostra CARD e a cui possimo passare alcune "props": `onPress={() => props.onPress(props)}` e `activeOpacity={0.8}`
    
Quindi il nostro AssetExample avrà la seguente struttura:

```diff
function AssetExample(props) {
  const immagine = props.img ? props.img : require('./assets/snack-icon.png');

  return (
+    <TouchableOpacity
+      onPress={() => props.quandoPremuto(props)}
+      activeOpacity={0.8}
+    >
      <Card style={styles.card}>
        <View style={styles.compContainer}>
          <Text style={styles.compParagraph}>{props.title}</Text>
          <Image style={styles.logo} source={immagine} />
        </View>
      </Card>
+   </TouchableOpacity>
  );
}
```
l'attributo "onPress" del componente "TouchableOpacity" definisce l'azione che viene eseguita quando l'utente preme sulla "card". 

In particolare, quando l'utente preme sulla "card", viene chiamata la funzione "props.quandoPremuto()" passata al componente AssetExample. 

La funzione "props.quandoPremuto()" viene definita nel componente padre App e prende come argomento l'oggetto props della "card" che è stata premuta.

Nel componente padre ("App"), quando andiamo a renderizzare l'AssetExample, andiamo a specificare la funzione che deve essere eseguita quando premiamo la "card"
```diff
export default function App() {
  ...

    <AssetExample
      title={item.title}
      img={item.image}
+     quandoPremuto={(item) => console.log(item)}
    />
  );
  ...
  ```

## gli STATI
  Gli "stati"(state) in React sono dei contenitori(variabili) di dati che possono essere aggiornati e influenzare il rendering degli elementi dell'interfaccia. 
  
  Con la riga di comando `const [selectedItem, setSelectedItem] = useState(null);`, stiamo dichiarando un nuovo state chiamato "selectedItem" e un metodo per aggiornarlo chiamato "setSelectedItem". 
  
  Inizialmente, il valore di "selectedItem" è impostato su "null". Questo state verrà utilizzato per tenere traccia dell'elemento selezionato dall'utente nella lista. 
  
  Quando l'utente seleziona un elemento, il valore di "selectedItem" viene aggiornato con l'elemento selezionato, e questo influenzerà il rendering della finestra modale che viene aperta per mostrare i dettagli.

Per usare gli stati dobbiamo importartli:

`import React, { useState } from 'react';`

## Hooks
"useState" è un Hook di React che consente di aggiungere uno state locale a un componente funzionale. Questo hook restituisce un array con due elementi: il primo elemento è il valore dello state, mentre il secondo elemento è una funzione per aggiornare il valore dello state. In pratica, useState è una funzione che viene utilizzata per mantenere lo stato interno di un componente funzionale e aggiornarlo, quando necessario, a seguito di eventi o interazioni dell'utente.

### Modifica della schermata a seconda della scheda selezionata
Se volessimo modificare il titolo della "card" selezionata, potremmo fare nel seguente modo:

1. aggiungere ad AssetExample un prop che dice se la CARD è stata selezionata:

`selected={selectedItem && selectedItem.id === item.id}`

2. Nel componente AssetExample visualizzo il testo a seconda se la CARD è stata selezionata o meno

`<Text style={styles.compParagraph}>{props.selected ? `SELEZIONATO: ${props.title}` : props.title}</Text>`

3. Nel componente AssetExample riscrivo la funzione "quandoPremuto()" 

`quandoPremuto={() => setSelectedItem(item)}`

Adesso vedremo la scheda selezionata dal titolo...

#### Challange exercise
Come cambieresti la funzione "quandoPremuto()" per far si che quando premuta la scheda già selezionata venga de-selezionata?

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
fai in modo che una volta selezionata una scheda, quando inserito il testo nel TextInput venga mostrato nella scheda selezionata nella parte bassa della scheda dopo l'immagine.

## Finestra Modale
Un modo per visualizzare dei dettagli di una scheda selezionata potrebbe essere espandendo l'area dello schermo in cui mostrarne il contenuto, arricchendo le informazioni mostrate dato l'extra spazio disponibile per la scheda.

Un modo per farlo è quello di creare una finestra modale, Nel seguente esempio creiamo una finestra "principale" con un bottone, quando premiamo il bottone, viene aperta una finestra "secondaria" che si sovrappone a quella "principale" con delle info e un bottone per chiudere la finestra "secondaria".

Apri un nuovo SNACK e copia ed incolla il seguente codice:
```diff
import React, { useState } from 'react';
! import { Modal, Button, Text, View, StyleSheet } from 'react-native';

const ModalExample = () => {
!  const [modalVisible, setModalVisible] = useState(false);

  return (
    <View
      style={{
        borderColor: 'black',
        borderWidth: 1,
        flex: 1,
        backgroundColor: 'orange',
        alignItems: 'center',
      }}>
      <View style={{ width: '50%', marginTop: 50}}>
!        <Button
          title="Open Modal"
!          onPress={() => setModalVisible(true)}
        />
      </View>
!      <Modal
!       visible={modalVisible}
!        animationType="slide"
!        onRequestClose={() => setModalVisible(false)}
!        transparent={true}>
        <View
          style={{
            borderColor: 'blue',
            borderWidth: 1,
            margin: 50,
            backgroundColor: 'gray',
            alignItems: 'center',
          }}>
          <Text>This is a modal window!</Text>
          <View style={{ width: '50%', padding: 10 }}>
!            <Button
              title="Close Modal"
!              onPress={() => setModalVisible(false)}
            />
          </View>
        </View>
      </Modal>
    </View>
  );
};

export default ModalExample;
```
In questo codice notate le seguenti linee di codice: 

`import { Modal,...} from 'react-native';` dove importiamo il componente "Modal" dalla librearia "react-native"

`const [modalVisible, setModalVisible] = useState(false);` l'utilizzo di uno STATO per indicare se la finestra Modale sia visibile o meno

`onPress={() => setModalVisible(true)}` l'attributo "onPress" del bottone della finestra "principale" che se premuto setta la finestra Modale visibile

```
      <Modal
        visible={modalVisible}
        animationType="slide"
        onRequestClose={() => setModalVisible(false)}
        transparent={true}>
```
L'istanzazione del componente "Modal" con i suoi attributi che sono "self-explanatory"

#### Challange exercise
Come faccio a fermare la "Modal Window" più in basso?

#### Final Challange exercise
Includi nel codice sviluppato prima una finestra Modale che si apre quando una scheda viene selezionata per mostrare dei dettagli della scheda, premuto il pulsante di chiusura la scheda Modale si chiude e la scheda nella schermata principale viene de-selezionata.

Sostituisci il pulsante cone una ICONA MaterialDesign con il simbolo per CLOSE (crea un componente "CustumButton")