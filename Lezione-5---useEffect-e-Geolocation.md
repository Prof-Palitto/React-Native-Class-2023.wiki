# useEffect (hook)
## Il Problema
Supponiamo di avere una varibile di stato **cnt** che vogliamo incrementare dal valore iniziale (0) e stampare il risultato sulla schermata della nostra App.
```
import React, { useState, useEffect, useRef } from 'react';
import { Text, View, StyleSheet } from 'react-native';
import Constants from 'expo-constants';

export default function App() {
  const [cnt, setCnt] = useState(0);

  setCnt(cnt + 1);

  console.log(cnt)

  return (
    <View style={styles.container}>
      <Text style={styles.paragraph}>{cnt}</Text>
    </View>
  );
}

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
Eseguendo questo codice vedremo un errore di esecuzione (non di compilazione) e nel LOG vedimo numeri stampati fino a 25 dopodichè si verifica l'errore.

## La Diagnosi
Il corpo di un componente (le istruzioni contenute nella funzione) viene ri-valutato ogni qual-volta che il componente stesso viene renderizzato (viene costruita e mostrata la schermata).
...Ma una volta che il componente App viene esguito, il contatore viene incrementato, causando la schermata a dover essere aggiornata, il che causa il componente(funzione) ad essere ri-eseguito, generando un loop infinito.

Questo loop infinito causa l'errore di esecuzione....

## La soluzione offerta da React
Per meglio controllare queste dinamiche, React fornisce un HOOK chiamato "useEffect()"

sintassi: `useEffect(f,[lista opzionale di dipendenze])` dove

**f** è una funzione che contiene le operazioni da eseguire

**[lista opzionale di dipendenze]** possono essere uno dei seguenti:
* Nel caso la lista fosse completamente omessa, la funzione verrebbe eseguita ogni volta che il componente viene renderizzato
* Nel caso in cui è vuota "[]" la funzione viene eseguita una volta solo inizialmente
* nel caso in cui contenga delle variabili di stato, la funzione verrà eseguita una volta inizialmente e ogni volta le varibili cambiano valore.

Quindi per ottenere il risultato voluto possiamo cambiare il corpo dell'App con il segunete codice:
```
export default function App() {
  const [cnt, setCnt] = useState(0);

  useEffect(() => {
    console.log(cnt);
    setCnt(cnt + 1);
  }, []);

//  console.log(cnt)
//  setCnt(cnt + 1);

  return (
    <View style={styles.container}>
      <Text style={styles.paragraph}>{cnt}</Text>
    </View>
  );
}
```
# Geolocation
React-Native, ovviamente, ci permette di accedere alle risorse del telefono, tra le quali c'è la funzione di geolocalizzazione.

EXPO ci fornisce una libreria per accedere a questa funzionalità:

`import * as Location from 'expo-location';`

Dalla documentazione della libreria potremmo selezionare le seguenti 2 funzioni da usare:
* `requestForegroundPermissionsAsync()`
* `getCurrentPositionAsync()`

Come si evince dai nomi di queste funzioni, esse sono Asincrone, perchè accedono a risorse che richiedono operazioni di Input/Output.

La funzione `requestForegroundPermissionsAsync()` serve a richiedere l'autorizzazione per accedere alle risorse del telefono coinvolte nella localizzazione (GPS).

Mentre la funzione `getCurrentPositionAsync()` ci permette di accedere alle risorse del telefono per richiedere la localizzazione del telefono stesso.

```
  const getLocation = async () => {
    let { status } = await Location.requestForegroundPermissionsAsync();
    console.log('USE EFFECT');

    if (status !== 'granted') {
      setErrorMsg('Permission to access location was denied');
      return;
    }
    const loc = await Location.getCurrentPositionAsync();
    console.log(loc);
    setLocation(loc);
    setTimeout(getLocation, 5000); //richiedi la localizzazione ogni 5 sec.
  };

```
Questo codice ci permette di verificare se l'App ha il permesso di accedere al GPS, nel caso in cui non gli fosse permesso, verrà richiesto il permesso all'utente per mezzo di una pop-up window.

Una volta ottenuto il permesso, viene inoltrata la richiesta di localizzazione al GPS, e si mette in attesa di una risposta (await).

Una volta ottenuta la risposta, verrà pianificata una nuova localizzazione 5 sec. dopo, richiamandosi in modo RECURSIVO dopo un DELAY di, appunto, 5 sec.

Questa funzione deve essere eseguita una volta sola all'avvio dell'APPlicazione, visto che essa stessa si preoccupa di ri-eseguirsi autonomamente in modo periodico. 

Per ottenere la prima esecuzione all'avvio dell'App, possiamo usare il seguente codice:

```
  useEffect(() => {
    getLocation();
  }, []);

```
### code challange
scrivi un'applicazione che stampi  le coordinate del telefono (latitude e longitude) sullo schermo; le coordinate andranno aggiornate ogni 5sec.

