## Evitar ocultar el input con el teclado
Existe una funcionalidad que permite que la pantalla se ajuste de tal forma que el teclado no tape el campo del input donde se va a escribir.

Esta funcionalidad se llamada "Keyboard aware scrollview". Para utilizarla hay que realizar los siguientes pasos:

1. Instalar el paquete: `yarn add react-native-keyboard-aware-scrollview`

2. Importar el paquete en el archivo donde se vaya a utilizar:
```javascript
// Paquete necesario para que el teclado de la pantalla no oculte el campo input en el que se va a escribir
import {KeyboardAwareScrollView} from 'react-native-keyboard-aware-scrollview'
```
