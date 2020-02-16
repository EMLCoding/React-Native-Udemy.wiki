Para tener una BBDD y un servicio Back-End ya montado se ha utilizado en este proyecto [Firebase](https://console.firebase.google.com/u/0/?hl=es)

## Configuración Inicial

Lo primero que hay que hacer es crear el proyecto de Firebase.

Una vez hecho esto hay que instalar el paquete de Firebase en el proyecto:
`yarn add firebase`

Cuando se haya instalado se va a crear un archivo de configuración de Firebase (FireBase.js), con el siguiente código:

```javascript
// Archivo de configuración de Firebase
import firebase from 'firebase/app';

// Trozo de código sacado del proyecto Firebase
const firebaseConfig = {
    apiKey: "AIzaSyCnl23fcarfBkjDJbWkjjJMsvbUxh4NCNg",
    authDomain: "tenedores-2ef6c.firebaseapp.com",
    databaseURL: "https://tenedores-2ef6c.firebaseio.com",
    projectId: "tenedores-2ef6c",
    storageBucket: "tenedores-2ef6c.appspot.com",
    messagingSenderId: "838230836910",
    appId: "1:838230836910:web:391f837a149f4ee1360f3f"
};

export const firebaseApp = firebase.initializeApp(firebaseConfig);
```

Y por último se importa en App.js

```javascript
// Importamos el archivo de Firebase
import {firebaseApp} from './app/utils/FireBase';
```

