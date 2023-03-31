# Local Storage
Quando l'utente seleziona delle impostazioni dell'APP, vorremmo che esse possano essere memorizzate per non constringerlo a inserirle ogni volta viene eseguita l'APP stessa.

Questo è solo uno degli scenari per cui sarebbe utile salvare sul Telefono dei dati da poter usare nel in futuro.

## La libreria "@react-native-async-storage/async-storage"
Una delle librie disponibili per accedere alla memoria "non volatile" del telefono. Permette di memorizzare dati testuali specificando dati e il nome del file.

### importare la libreria
`import { useAsyncStorage } from '@react-native-async-storage/async-storage';`

estraiamo di tutte le funzioni che la libreria ci mette a disposizione la funzione `useAsyncStorage(...)`
che funziona come un HOOK, e ci mette a disposizione altre funzioni dato il nome del file:

`  const { getItem, setItem } = useAsyncStorage('fileName'); //accedo alle funzioni per leggere-e-scrivere dal-e-nel file chiamato fileName sul telefono

In particolare `getItem()` che  serve per leggere il file e `setItem` per scrivre nel file.

In realtà ci sono molte funzioni offerte da questa libreria e invito ad accedere alla [documentazione](https://react-native-async-storage.github.io/async-storage/docs/install/) ufficiale per vedere le varie opzioni disponibili

NOTA: librerie sono sempre in evoluzione e possono essere dismesse a favore di nuove...


`