# Fondamenti di ReactJS e React Native
## Cross-Platform
React Native permette di creare applicazioni mobile cross-platform, sia per iOS che per Android.

Questo signifca che, con un singolo codice sorgente, possiamo creare applicazioni che saranno poi convertite automaticamente nel codice NATIVO per Android e per iOS. Questo permette di dimezzare il tempo di sviluppo di una applicazione che deve essere disponibile per entrambi le piattaforme, e semplificare la gestione della sincronizzazione dello sviluppo per le due piattaforme MA mantenendo l'efficacia e la velocità di esecuzione del codice nativo.

In particolare React Native è basato sulla libreria/framework introdotta da Facebook chiamata ReactJS. Quindi i concetti che vedremo applicati a React Native sono stati presi da ReactJS. Mentre ReactJS è stata pensata per lo sviluppo di WebAPPs, React Native traduce quei concetti per la progettazione di Mobile APPs.

## Movie Search

La prima APP che andremo a sviluppare e che ci permetterà di esplorare i concetti base di ReactJS:

0. What is ReactJS
1. Components
2. Props
3. States
4. Hooks

Inoltre per la realizzazione di questa APP andremo ad utilizzare una API (Application Programming Interface) fornita gratuitamente da IMDb (IMDb is the world's most popular and authoritative source for movie, TV and celebrity content. Find ratings and reviews for the newest movie and TV shows.)

### Ambiente di Sviluppo
Gli sviluppatori di React Native offrono un ambiente di sviluppo ONLINE (oltre alla possibilità di installarlo su proprio PC).

Ognuno di voi deve creare un ACCOUNT al seguente sito: https://snack.expo.dev/

Questo ambiente online ci semplifica la vita, dal punto di vista organizzativo (evitando l'installazione sui PC), di sviluppo (semplificando i passaggi per iniziare un nuovo progetto), e pratici (permettendo di visualizzare l'APP nel browser e sul nostro smartphone tramite una APP apposita).


Ognuno deve installare l'APP "EXPO GO" sul proprio smartphone da "Play Store" o "App Store".

## What is ReactJS
ReactJS è una libreria/framework Javascript per costruire interfaccie User Interface.

ReactJS è stata creata ed è mantenuta da Facebook e riguarda solamete il frontend (lato client), cioè viene eseguito dal broweser se parliamo di WebApp.

ReactJS viene usato nelle cosidette SPA (Single Page Application) dove l'applicazione è contenuta in un singolo documento HTML e tutto il resto è gestito mediante una Script in Javascript che si attiene e fa uso della libreria in oggetto.

ReactJS è stata pensata per dare all'utente una esperienza molto reattiva e interattiva, minimizzando i tempi di attesa nel caricamento delle risorse (immagini, video...) durante l'uso dell'App.

ReactJS permette di usare una sintassi Javascript Estesa JSX, dove Javascript|HTML|CSS sono integrate in un unico linguaggio di programmazione.

### Components 

In React Native, i "componenti" sono la base di ogni applicazione. 
Un componente è un blocco di codice riutilizzabile che rappresenta un'interfaccia utente o una funzionalità specifica dell'applicazione.

I componenti possono essere di due tipi: funzionali o di classe. 

I componenti funzionali sono semplici funzioni JavaScript che ricevono una serie di proprietà (props) in input e restituiscono un elemento React che descrive l'interfaccia utente. 

I componenti di classe sono classi JavaScript che estendono la classe "React.Component" e implementano il metodo render() per restituire l'elemento React corrispondente all'interfaccia utente.

I componenti vengono utilizzati in modo modulare per creare un'interfaccia utente complessa. Ad esempio, potresti avere un componente "Header" che rappresenta l'intestazione dell'applicazione, un componente "Menu" che rappresenta il menu di navigazione, e così via.

Ogni componente può accettare delle proprietà (props) in input, che possono essere utilizzate per personalizzare l'aspetto e il comportamento del componente. Ad esempio, il componente "Header" potrebbe accettare una proprietà "title" che viene utilizzata per visualizzare il titolo dell'applicazione.

I componenti possono anche comunicare tra loro attraverso le proprietà e i callback. Ad esempio, il componente "Menu" potrebbe passare una funzione di callback al componente "Header" per essere notificato quando l'utente seleziona un'opzione di menu.

In sintesi, i componenti sono la base di ogni applicazione React Native e vengono utilizzati per creare un'interfaccia utente modulare e personalizzabile.

### Props (Properties)
In React Native, le props (abbreviazione di "properties", ovvero proprietà) sono un meccanismo per passare dati da un componente genitore a un componente figlio. 

Le props sono immutabili, ovvero una volta che vengono passate a un componente, non possono essere modificate da quel componente.

Le props sono definite come oggetti JavaScript e vengono passate come argomenti ai componenti. 

Ad esempio, se abbiamo un componente "Button" che vogliamo utilizzare in un componente genitore, possiamo definire alcune proprietà per personalizzare l'aspetto e il comportamento del pulsante. Ecco un esempio di utilizzo delle props:

//***************************************************************************************
```
import React from 'react';
import { View, Button } from 'react-native';

const MyButton = (props) => {
  const { title, color, onPress } = props;
  return (
    <Button title={title} color={color} onPress={onPress} />
  );
};

const App = () => {
  const handlePress = () => {
    console.log('Button pressed');
  };

  return (
    <View>
      <MyButton title="Press Me" color="red" onPress={handlePress} />
    </View>
  );
};

export default App;
```
//***************************************************************************************

In questo esempio, abbiamo definito un componente "MyButton" che accetta tre proprietà: "title", "color" e "onPress". All'interno del componente, abbiamo estratto queste proprietà dall'oggetto "props" utilizzando la sintassi di destructuring degli oggetti di JavaScript.
Il componente "MyButton" restituisce un componente "Button" di React Native, passando le proprietà ricevute dal genitore. Il componente "MyButton" può essere utilizzato all'interno del componente "App", passando le proprietà desiderate.

Il componente "App" ha anche definito una funzione di callback "handlePress" che viene chiamata quando l'utente preme il pulsante. Questa funzione viene passata come proprietà al componente "MyButton", che la utilizza per gestire l'evento di pressione.

In sintesi, le props sono un meccanismo per passare dati da un componente genitore a un componente figlio. Le props sono definite come oggetti JavaScript e vengono passate come argomenti ai componenti. Le props possono essere utilizzate per personalizzare l'aspetto e il comportamento dei componenti, e possono essere utilizzate anche per comunicare tra componenti attraverso le callback.

//***************************************************************************************
```
import React, { Component } from 'react';
import { View, Text, Button } from 'react-native';

class Counter extends Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  incrementCount = () => {
    this.setState({ count: this.state.count + 1 });
  };

  render() {
    return (
      <View>
        <Text>{this.state.count}</Text>
        <Button title="Increment" onPress={this.incrementCount} />
      </View>
    );
  }
}

export default Counter;
```
//***************************************************************************************

In questo esempio, abbiamo un componente di classe "Counter" che ha uno stato iniziale con una proprietà "count" impostata a zero. Il componente include un pulsante "Increment" che, quando viene premuto, chiama il metodo "incrementCount", che utilizza il metodo setState() per aumentare il valore di "count" di uno.

Il valore dello stato può essere utilizzato all'interno del metodo render() per modificare l'interfaccia utente in base allo stato corrente. In questo caso, abbiamo un elemento "Text" che visualizza il valore corrente di "count".

Lo stato è molto utile per gestire i dati dinamici all'interno di un componente. Ad esempio, lo stato può essere utilizzato per gestire la visibilità di un elemento, l'input dell'utente, la selezione di un'opzione di menu, ecc.

Tuttavia, è importante notare che lo stato dovrebbe essere utilizzato solo per dati interni del componente e non per dati che possono essere condivisi tra componenti. In questi casi, è meglio utilizzare le props o un sistema di gestione dello stato centralizzato, come Redux o MobX.

In sintesi, lo stato è un oggetto JavaScript che rappresenta lo stato interno di un componente di classe in React Native. Lo stato può essere modificato tramite il metodo setState() e viene utilizzato per gestire i dati dinamici all'interno del componente.
