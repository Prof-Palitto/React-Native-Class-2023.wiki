# Snack di partenza
Nell'ambiente di sviluppo online, quando creaimo un nuovo SNACK, ci viene presentato un progetto di base da cui partire.

Andiamo ad analizzare quanto ci viene proposto:

Nella Cartella principale troviamo i seguenti files:
1. App.js
2. Packages.json
3. README.md

A noi interessa in particolare il file `App.js` che contiene il codice per la nostra APP che vi viene data un "WEB Preview" nella parte destra della finestra.

In particolare notiamo 3 sezioni:
##### Sezione 1 - IMPORTs NATIVI
dove vengono specificate le varie librerie che vengono importate
```
import * as React from 'react'; //importiamo ReactJS
import { Text, View, StyleSheet } from 'react-native'; //importiamo alcuni componenti nativi 
import Constants from 'expo-constants'; //importiamo delle costanti...
```
##### Sezione 1 - IMPORTs i miei file o file disponibili da terzi ma che richiederanno installazione
```
/ You can import from local files
import AssetExample from './components/AssetExample';

// or any pure javascript modules available in npm
import { Card } from 'react-native-paper';
```
##### Sezione 2 - La definizione dell'APPlicazione
```
export default function App() {
  return (
    <View style={styles.container}>
      <Text style={styles.paragraph}>
        Change code in the editor and watch it change on your phone! Save to get a shareable url.
      </Text>
      <Card>
        <AssetExample />
      </Card>
    </View>
  );
}
```
L'APPlicazione è il componente principale che usa i relativi componenti figli per creare la schermata.

##### Sezione 3 - Stili
```
const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    paddingTop: Constants.statusBarHeight,
    backgroundColor: '#ecf0f1',
    padding: 8,
  },
  paragraph: {
    margin: 24,
    fontSize: 18,
    fontWeight: 'bold',
    textAlign: 'center',
  },
});
```
Questi definiscono gli  STILI usati dai vari componenti che troviamo nella definizione del componente App().

#### Componenti Custom (defeniti dal programmatore)
Notiamo come tra i vari componenti ce ne sia uno `<AssetExample />` che viene importato da un file locale `import AssetExample from './components/AssetExample';`

Questo componente viene appunto definito nel file './components/AssetExample.js' ed è un componente che è stato creato dal programmatore di questa App.

