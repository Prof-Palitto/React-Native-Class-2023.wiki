# Lezione 6 - APP Centri Raccolta Tappi
## Intro
Questa lezione realizzeremo una APP che mostra una lista di Centri di Raccolta Tappi, dal più vicino al più lontano rispetto alla posizione attuale dell'utente.

Questo vuole essere un semplice punto di partenza per la realizzazione dell'APP per i Lions che ogni gruppo realizzerà.

La consegna di ogni gruppo sarà il codice e una presentazione dell'APP per i Lions.

I Lions selezioneranno l'APP più gradita da inserire nel Play Store e nell' APP store.

## 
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