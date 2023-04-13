# Lezione 6 - APP Centri Raccolta Tappi

## Intro
<table>
<tr>
<td><img src="https://user-images.githubusercontent.com/94290557/231792843-0f354e6d-8afa-42da-b6d4-97d35da8eb21.png" />

Questo vuole essere un semplice punto di partenza per la realizzazione dell’APP per i Lions che ogni gruppo realizzerà.

</td>
<td>
In questa lezione realizzeremo un’APP che mostra una lista di Centri di Raccolta Tappi, dal più vicino al più lontano rispetto alla posizione attuale dell’utente.
<br><br>
Ogni scheda contenente le informazioni di un centro di raccolta può essere in forma minimizzata o, se premuto il pulsante a destra del titolo, in forma espansa.
<br><br>
Nella forma minimizzata viene mostrata una barra con il nome del Centro di Raccolta. A sinistra c’è la distanza e a destra il tempo di percorrenza dalla posizione attuale dell’utente.
<br><br>
Nella forma espansa, oltre alla barra viene visualizzata un’area in cui sono racchiusi un pulsante per poter accedere direttamente a Google Maps con le indicazioni per raggiungere la destinazione e alcuni dettagli in formato testuale sul Centro di Raccolta.
<br><br>
<br><br>
La consegna di ogni gruppo sarà il codice e una presentazione dell’APP per i Lions.
<br><br>
I Lions selezioneranno l’APP più gradita da inserire nel Play Store e nell’App Store.
<br><br>
Potete trovare il codice al seguente <a href="https://snack.expo.dev/@matteo.palitto/lesson6---raccolta-tappi">SNACK</a>
</td>
</tr>
</table>

NOTA: non siete obbligati a prendere questa APP come punto di partenza... 
## Lista dei punti di raccolta
I dati sono parte integrante dell’applicazione, il che significa che l’APP non necessita di accedere a un database online. Questo può essere considerato un vantaggio poiché semplifica la nostra applicazione. Tuttavia, se la lista necessitasse di aggiornamento, gli utenti dovranno aggiornare l’APP per ottenere la nuova lista.


```
// Definiamo i dati dei punti come un array di oggetti
// NOTA: gli attributi: distance, driveDuration, cestinato, startingAddr, destinationAddr  saranno usati 
// per contenere delle informazioni che andranno ad essere inserite dal programma.

const turinLocations = [
  {
    location: 'Turin Cathedral',
    description: 'A historic Roman Catholic cathedral located in the heart of Turin, known for its stunning architectural design and beautiful stained glass windows.',
    coordinates: { lat: 45.07050, lng: 7.68688 },
    distance: 1.0,
    driveDuration: 1.0,
    startingAddr: '',
    destinationAddr: '',
      },
  {
    location: 'Mole Antonelliana',
    description: 'A landmark building in Turin, serving as the National Museum of Cinema, with a breathtaking panoramic view of the city from its rooftop terrace.',
    coordinates: { lat: 45.06816, lng: 7.68557 },
    distance: '2',
    driveDuration: '2',
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Royal Palace of Turin',
    description: 'A historic palace in Turin, built in the 16th century, that once served as the residence of the Royal House of Savoy.',
    coordinates: { lat: 45.06910, lng: 7.69000 },
    distance: 3.0,
    driveDuration: 3.0,
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin Olympic Park',
    description: 'A large park located in the western suburbs of Turin, built for the 2006 Winter Olympics and now used for various recreational activities and events.',
    coordinates: { lat: 45.06755, lng: 7.62094 },
    distance: 4.0,
    driveDuration: 4.0,
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin Egyptian Museum',
    description: 'A museum in Turin dedicated to the ancient civilizations of Egypt, with a vast collection of artifacts and exhibits dating back to over 4,000 years.',
    coordinates: { lat: 45.06971, lng: 7.68827 },
    distance: 5.0,
    driveDuration: 5.0,
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Piazza Castello',
    description: 'A central square in Turin, surrounded by historic buildings and beautiful baroque-style palaces, making it one of the most picturesque spots in the city.',
    coordinates: { lat: 45.06838, lng: 7.68493 },
    distance: 6.0,
    driveDuration: 6.0,
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin National Automobile Museum',
    description: 'A museum in Turin dedicated to the history of the automobile, showcasing over 200 classic cars, from the earliest models to the most recent.',
    coordinates: { lat: 45.06740, lng: 7.68417 },
    distance: 7.0,
    driveDuration: 7.0,
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Palazzo Madama',
    description: 'A historic palace in Turin, dating back to the 13th century, that has served as the city’s town hall, a royal residence, and now as a museum.',
    coordinates: { lat: 45.06957, lng: 7.69168 },
    distance: 8.0,
    driveDuration: 8.0,
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin Botanical Garden',
    description: 'A botanical garden in Turin, boasting a vast collection of plants and flowers from around the world, including exotic and endangered species.',
    coordinates: { lat: 45.06630, lng: 7.71639 },
    distance: 9.0,
    driveDuration: 9.0,
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin City Hall',
    description: 'A historic building in Turin, housing the city’s government offices and council chambers, with a stunning Renaissance-style façade and beautiful interiors.',
    coordinates: { lat: 45.06740, lng: 7.68417 },
    distance: 10.0,
    driveDuration: 10.0,
    startingAddr: '',
    destinationAddr: '',
  }];
export default turinLocations;
```
Questi dati possono essere memorizzati in un file, per esempio "puntiDraccolta.js"

## Google Maps API
Come per l’APP dei film che abbiamo realizzato nella Lezione 4, anche qui useremo delle API, in questo caso, offerte gentilmente da Google.

In particolare, useremo le API per Google Maps.

Date le coordinate geografiche (latitudine e longitudine) del luogo di partenza e del luogo di arrivo, verrà fornita la distanza e il tempo di percorrenza.

Il luogo di partenza verrà ottenuto accedendo al GPS e leggendo le coordinate della posizione attuale dell’utente.

Il luogo di destinazione sarà uno dei punti di raccolta.

NOTA: nel codice troverete una chiave per accedere alle API. Questa verrà eventualmente sostituita con quella offerta dai Lions.

Al termine delle lezioni, la chiave fornita nel codice smetterà di funzionare.

## Il codice
```
// Questo è il codice per creare una lista di punti di raccolta tappi con React Native
// Il codice usa i componenti FlatList, Image, TouchableOpacity per mostrare una lista di punti con le relative immagini e info
// Ogni punto ha un nome, una descrizione e una coordinata geografica
// Quando si clicca su un punto, si espande la scheda mostrando ulteriori informazioni e dando all'utente
// la possibilità di aprire google maps in una nuova schermata con la mappa e le indicazioni per raggiungerlo
// quando viene premuto il bottone della mappa.

// Importiamo i componenti necessari
import React, { useState, useEffect, useRef } from 'react';
import {
  Text,
  View,

  StyleSheet,
  ImageBackground,
  TouchableOpacity,
} from 'react-native';
import Constants from 'expo-constants';
import { MaterialIcons } from '@expo/vector-icons'; // per poter usare le icons 
import * as Location from 'expo-location';       // per accedere ai dati del GPS
import CARD from './components/CARD';
import turinLocations from './assets/locations'; // i dati dei centri di raccolta

```
### Il componente principale
```
// Definiamo il componente principale che mostra la lista dei punti di raccolta
export default function App() {
  const [centriRaccolta, setCentriRaccolta] = useState([...turinLocations]); // la lista dei centri di raccolta
  const [location, setLocation] = useState(null); // posizione attuale utente
  const [errorMsg, setErrorMsg] = useState(null);

  // testo da mostrare sulla parte dello schermo in alto
  let text = useRef('GPS: Connecting...');
...
```
NOTA: la lista dei centri di raccolta è memorizzata in una variabile di stato perché contiene informazioni come la distanza dalla posizione dell’utente. Quando l’utente si sposta, queste informazioni vengono aggiornate e vogliamo che anche la schermata rifletta l’aggiornamento.

Inoltre, notate la “strana” sintassi [...turinLocations]. Questo serve per indicare di usare una “shallow copy” della lista già esistente in memoria del computer. Ciò permette di non replicare all’interno della memoria del computer la lista, rendendo il codice più snello ed efficiente.

### Le funzioni accessorie

#### getLocation()
La funzione che ci permette di accedere al GPS e ottenere le coordinate della posizione attuale dell’utente, aggiornata ogni 10 secondi.

Per dettagli, vedi Lezione 5.
```
  //accede al GPS per trovare la posizione attuale dell'utente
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
    setTimeout(getLocation, 10000); // richiamo in modo recursivo la funzione stessa ogni 10 sec.
  };

  useEffect(() => {
    // il seguente codice viene eseguito una sola volta all'avvio dell'APP
    setTimeout(getLocation, 1000);
  }, []);
```

#### sortCentriRaccolta()
La funzione per ordinare i centri di raccolta in base alla distanza dalla posizione attuale dell’utente.

NOTA: definiamo una soglia al di sotto della quale non considerare due distanze differenti.

Nel caso in cui due punti di raccolta siano equidistanti dalla posizione dell’utente, allora si ordinano in ordine alfabetico.
```
  const THRESHOLD = 0.1; // Set your threshold value here

  const sortCentriRaccolta = () => {
    const newCentriRaccolta = [...centriRaccolta];
    newCentriRaccolta.sort((a, b) => {
      if (Math.abs(a.distance - b.distance) < THRESHOLD) {
        return a.location.localeCompare(b.location); // Sort alphabetically
      }
      return a.distance < b.distance ? -1 : 1; // Sort by distance
    });
    setCentriRaccolta(newCentriRaccolta);
  };
```

### L'aggiornamento della posizione dell'utente
Il seguente codice viene eseguito quando la posizione dell’utente cambia.

Per ottenere il controllo di quando eseguire questo codice, usiamo l’Hook useEffect(funzione, [lista var di stato che vogliamo il codice venga eseguito al loro cambiamento]) in cui specifichiamo nella lista [location], cioè la posizione attuale dell’utente.
```
  useEffect(() => {
    if (location) {
      //inutile eseguire il seguente codice nel caso GPS non abbia ancora acquisito la posizione dell'utente

      // ricava la stringa con le coordinate dell'utente
      const start =
        JSON.stringify(location.coords.latitude) +
        ',' +
        JSON.stringify(location.coords.longitude);

      // segnala che il GPS è stato agganciato e stampa le nuove coordinate della posizione dell'utente
      text.current = 'GPS connected: your location(' + start + ')';

      // Aggiorniamo i dati relativi alla posizione dell'utente per ognuna dei centri di raccolta
      const newCentriRaccolta = [...centriRaccolta]; // shallow copy della lista che andremo ad aggiornare
      newCentriRaccolta.map((centro, index) => {
        // il ciclo che viene eseguito per ogni punto di raccolta nella lista

        // ricava la stringa con le coordinate del punto di raccolta
        end = centro.coordinates.lat + ',' + centro.coordinates.lng;

        // accedo alle API di Google Maps per ricavare la distanza e tempo di percorrenza
        const URL = `https://maps.googleapis.com/maps/api/distancematrix/json?units=metric&origins=${start}&destinations=${end}&key=AIzaSyB5Pqu48PquPp9lAb6Upxn8jVku0lORJVY`;

        fetch(URL) // eseguo l'accesso alle API
          .then((response) => response.json()) // ricevo la risposta in formato JSON e lo converto in oggetto
          .then((data) => {
            // data contiene l'oggetto derivato dalla risposta di Google Maps
            if (data.rows.length > 0) {
              newCentriRaccolta[index].driveDuration = //inserisco il tempo di percorrenza in macchina
                data.rows[0].elements[0].duration.text;
              newCentriRaccolta[index].startingAddr = data.origin_addresses[0]; // memorizzo l'indirizzo della posizione attuale dell'utente
              newCentriRaccolta[index].distance =
                data.rows[0].elements[0].distance.text; //inserisco la distanza di percorrenza in macchina
              newCentriRaccolta[index].destinationAddr =
                data.destination_addresses[0]; // memorizzo l'indirizzo del centro di raccolta
            }
          })
          .catch((error) => console.error(error));
      });
      setCentriRaccolta(newCentriRaccolta); // Aggiorno la lista
      sortCentriRaccolta(); // ordino la lista dei punti di raccolta dal più vicino al più lontano
    }
  }, [location]);
```

### La schermata 
```
  return (
    <ImageBackground
      source={require('./assets/background.jpeg')}
      style={{ width: '100%', height: '100%' }}>
      <View style={styles.container}>
        <View style={styles.header}>
          <Text style={styles.paragraph}>J.C.Maxwell</Text>
        </View>
        <View>
          <Text style={styles.paragraph}>{text.current}</Text>
        </View>
      {centriRaccolta.map((centro, index) => (
        <CARD key={index} cardData={centro} />
      ))}
      </View>

    </ImageBackground>
  );
}
```
e il relativo styles
```
const styles = StyleSheet.create({
  container: {
    flex: 1,
    paddingTop: Constants.statusBarHeight,
    paddingLeft: 10,
    paddingRight: 10,
  },

  header: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 12,
  },

  paragraph: {
    color: 'white',
    margin: 10,
    fontSize: 18,
    fontWeight: 'bold',
    //textAlign: 'left',
  },
});
```
### Il componente CARD
```
import React, { useState } from 'react';
import { View, Text, StyleSheet, TouchableOpacity } from 'react-native';
import { MaterialIcons } from '@expo/vector-icons';
import DriveDirectionButton from './DriveDirectionButton';

const CARD = ({ cardData }) => {
const [mini, setMini] = useState(true);  // mostrare la scheda espansa o mini

  return (
    <View style={styles.cardContainer}>
      <View style={styles.header}>
        <Text>{cardData.distance}</Text>
        <View style={{ alignItems: 'center', flex: 1 }}>
          <Text>{cardData.location}</Text>
        </View>
        <Text>{cardData.driveDuration}</Text>
        <TouchableOpacity
          onPress={() => {
            setMini(!mini);
          }}>
          {(!mini && (
            <MaterialIcons name="remove" size={24} color="#333" />
          )) || <MaterialIcons name="menu" size={24} color="#333" />}
        </TouchableOpacity>
      </View>
      {!mini && (
        <View style={{ flexDirection: 'row', alignItems: 'center' }}>
          <DriveDirectionButton
            style = {styles.logo}
            startAddress = {cardData.startingAddr}
            endAddress = {cardData.destinationAddr}
          />
          <Text style={styles.paragraph}>{cardData.description}</Text>
        </View>
      )}
    </View>
  );
};

const styles = StyleSheet.create({
  cardContainer: {
    backgroundColor: '#fff',
    borderRadius: 5,
    padding: 1,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.2,
    shadowRadius: 2,
    elevation: 2,
    //alignItems: 'center',
    marginTop: 3,
    opacity: 0.7,
  },
  header: {
    //flex: 1,
    flexDirection: 'row',
    borderRadius: 5,
    //borderWidth: 1,
    backgroundColor: 'lightgray',
    alignItems: 'center',
    //position: 'absolute',
    marginBottom: 10,
  },
  logo: {
    height: 36,
    width: 36,
    marginRight: 10,
    marginLeft: 10,
  },
});
export default CARD;
```
### Drive Direction Button
```
import React from 'react';
import { TouchableOpacity, Image } from 'react-native';
import * as Linking from 'expo-linking';

const DriveDirectionButton = ({ style, startAddress, endAddress }) => {
  const openMap = () => {
    const url = `https://www.google.com/maps/dir/?api=1&origin=${startAddress}&destination=${endAddress}&travelmode=driving`;
    Linking.openURL(url);
  };

  return (
    <TouchableOpacity onPress={openMap}>
      <Image style={style}
        source={require('../assets/googleMaps.png')}
      />
    </TouchableOpacity>
  );
};

export default DriveDirectionButton;
```