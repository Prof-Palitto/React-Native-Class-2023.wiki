# Lezione 6 - APP Centri Raccolta Tappi
## Intro
Questa lezione realizzeremo una APP che mostra una lista di Centri di Raccolta Tappi, dal più vicino al più lontano rispetto alla posizione attuale dell'utente.

Questo vuole essere un semplice punto di partenza per la realizzazione dell'APP per i Lions che ogni gruppo realizzerà.

La consegna di ogni gruppo sarà il codice e una presentazione dell'APP per i Lions.

I Lions selezioneranno l'APP più gradita da inserire nel Play Store e nell' APP store.

## Lista dei punti di raccolta
I dati sono parte integrante dell'Applicazione, questo significa che l'APP non necessita di accedere ad un DB online, e questo può essere considerato un PLUS visto che semplifica la nostra applicazione... ma se eventualmente la lista necessitasse di aggiornamento, questo implica che gli utenti dovranno aggiornare l'App per ottenere la nuova lista.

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
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
      },
  {
    location: 'Mole Antonelliana',
    description: 'A landmark building in Turin, serving as the National Museum of Cinema, with a breathtaking panoramic view of the city from its rooftop terrace.',
    coordinates: { lat: 45.06816, lng: 7.68557 },
    distance: '2',
    driveDuration: '2',
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Royal Palace of Turin',
    description: 'A historic palace in Turin, built in the 16th century, that once served as the residence of the Royal House of Savoy.',
    coordinates: { lat: 45.06910, lng: 7.69000 },
    distance: 3.0,
    driveDuration: 3.0,
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin Olympic Park',
    description: 'A large park located in the western suburbs of Turin, built for the 2006 Winter Olympics and now used for various recreational activities and events.',
    coordinates: { lat: 45.06755, lng: 7.62094 },
    distance: 4.0,
    driveDuration: 4.0,
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin Egyptian Museum',
    description: 'A museum in Turin dedicated to the ancient civilizations of Egypt, with a vast collection of artifacts and exhibits dating back to over 4,000 years.',
    coordinates: { lat: 45.06971, lng: 7.68827 },
    distance: 5.0,
    driveDuration: 5.0,
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Piazza Castello',
    description: 'A central square in Turin, surrounded by historic buildings and beautiful baroque-style palaces, making it one of the most picturesque spots in the city.',
    coordinates: { lat: 45.06838, lng: 7.68493 },
    distance: 6.0,
    driveDuration: 6.0,
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin National Automobile Museum',
    description: 'A museum in Turin dedicated to the history of the automobile, showcasing over 200 classic cars, from the earliest models to the most recent.',
    coordinates: { lat: 45.06740, lng: 7.68417 },
    distance: 7.0,
    driveDuration: 7.0,
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Palazzo Madama',
    description: 'A historic palace in Turin, dating back to the 13th century, that has served as the city’s town hall, a royal residence, and now as a museum.',
    coordinates: { lat: 45.06957, lng: 7.69168 },
    distance: 8.0,
    driveDuration: 8.0,
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin Botanical Garden',
    description: 'A botanical garden in Turin, boasting a vast collection of plants and flowers from around the world, including exotic and endangered species.',
    coordinates: { lat: 45.06630, lng: 7.71639 },
    distance: 9.0,
    driveDuration: 9.0,
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
  },
  {
    location: 'Turin City Hall',
    description: 'A historic building in Turin, housing the city’s government offices and council chambers, with a stunning Renaissance-style façade and beautiful interiors.',
    coordinates: { lat: 45.06740, lng: 7.68417 },
    distance: 10.0,
    driveDuration: 10.0,
    cestinato: false,  
    startingAddr: '',
    destinationAddr: '',
  }];
export default turinLocations;
```
Questi dati possono essere memorizzati in un file, per esempio "locations.js"

## Google Maps API
Come per l'APP dei film che abbiamo realizzato nella Lezione 4, anche qui usiamo delle API che sono offerte da Google.

In particolare useremo le API per Google Maps.

Date le coordinate geografica (latitudine e longitudine) del luogo di partenza e del luogo di arrivo viene fornita la distanza e il tempo di percorrenza.

Il luogo di partenza verrà ottenuto accedendo al GPS  e leggendo le coordinate della posizione attuale dell'utente.

Il luogo di destinazione sarà uno dei punti di raccolta.

NOTA: nel codice troverete una KEY per accedere alle API, questo verrà eventualmente sostituito con quello offerto da i Lions.

Al termine delle lezioni il KEY fornito nel codice terminerà di funzionare.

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
  const [cards, setCards] = useState([...turinLocations]);
  const [location, setLocation] = useState(null);
  const [errorMsg, setErrorMsg] = useState(null);
...
```
NOTA: la lista dei centri di raccolta sono memorizzati in una variabile di stato, questo perchè contengono le informazioni come la distanza, che quando l'utente si sposta, vengoo aggiornate, e noi vogliamo che anche la schermata rifletta l'aggionamento stesso.

Inoltre notate la "strana" sintassi `[...turinLocations]`, questo è per dire di usare una "shallow copy" della lista già esistente in memoria del computer, questo permette di non replicare all'interno della memoria del computer la lista, rendendo il codice più snello ed efficiente.

```
// Questo è il codice per creare una lista di punti di raccolta tappi con React Native
// Il codice usa i componenti FlatList, Image, TouchableOpacity e MapView per mostrare una lista di punti con le relative immagini e mappe
// Ogni punto ha un nome, un indirizzo, una descrizione e una coordinata geografica
// Quando si clicca su un punto, si apre una nuova schermata con la mappa e le informazioni del punto

// Importiamo i componenti necessari
import React from 'react';
import { StyleSheet, Text, View, FlatList, Image, TouchableOpacity } from 'react-native';
import MapView from 'react-native-maps';

// Definiamo i dati dei punti come un array di oggetti
const data = [
  {
    id: '1',
    name: 'Scuola elementare',
    address: 'Via Roma 12',
    description: 'La scuola elementare accetta tappi di plastica da lunedì a venerdì dalle 8 alle 16',
    image: require('./assets/school.png'),
    latitude: 45.464664,
    longitude: 9.18854,
  },
  {
    id: '2',
    name: 'Supermercato',
    address: 'Via Milano 33',
    description: 'Il supermercato accetta tappi di plastica tutti i giorni dalle 9 alle 20',
    image: require('./assets/supermarket.png'),
    latitude: 45.465074,
    longitude: 9.189508,
  },
  {
    id: '3',
    name: 'Biblioteca',
    address: 'Via Torino 44',
    description: 'La biblioteca accetta tappi di plastica da martedì a sabato dalle 10 alle 18',
    image: require('./assets/library.png'),
    latitude: 45.463375,
    longitude: 9.187998,
  },
];

// Definiamo il componente principale che mostra la lista dei punti
export default function App() {
  // Usiamo uno stato per memorizzare il punto selezionato
  const [selectedPoint, setSelectedPoint] = React.useState(null);

  // Definiamo una funzione che viene chiamata quando si clicca su un punto
  const handlePress = (point) => {
    // Impostiamo lo stato con il punto cliccato
    setSelectedPoint(point);
  };

  // Definiamo una funzione che viene chiamata quando si vuole tornare alla lista
  const handleBack = () => {
    // Impostiamo lo stato con null per rimuovere il punto selezionato
    setSelectedPoint(null);
  };

  // Se c'è un punto selezionato, mostriamo la schermata dei dettagli
  if (selectedPoint) {
    return (
      <View style={styles.container}>
        <Text style={styles.title}>{selectedPoint.name}</Text>
        <Image source={selectedPoint.image} style={styles.image} />
        <Text style={styles.address}>{selectedPoint.address}</Text>
        <Text style={styles.description}>{selectedPoint.description}</Text>
        <MapView
          style={styles.map}
          initialRegion={{
            latitude: selectedPoint.latitude,
            longitude: selectedPoint.longitude,
            latitudeDelta: 0.01,
            longitudeDelta: 0.01,
          }}
        >
          <MapView.Marker
            coordinate={{
              latitude: selectedPoint.latitude,
              longitude: selectedPoint.longitude,
            }}
            title={selectedPoint.name}
          />
        </MapView>
        <TouchableOpacity style={styles.button} onPress={handleBack}>
          <Text style={styles.buttonText}>Torna alla lista</Text>
        </TouchableOpacity>
      </View>
    );
  }

  // Altrimenti, mostriamo la lista dei punti
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Punti di raccolta tappi</Text>
      <FlatList
        data={data}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <TouchableOpacity onPress={() => handlePress(item)}>
            <Image source={item.image} style={styles.image} />
            <Text style={styles.name}>{item.name}</Text>
          </TouchableOpacity>
        )}
      />
    </View>
  );
}    


const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    margin: 16,
  },
  image: {
    width: 100,
    height: 100,
    margin: 8,
  },
  name: {
    fontSize: 18,
    textAlign: 'center',
  },
  button: {
    backgroundColor: '#FFFFFF',
    padding: 16,
    borderRadius: 8,
    margin: 16,
  },
  buttonText: {
    color: '#000000',
    fontSize: 18,
    fontWeight: 'bold',
  },
});
```