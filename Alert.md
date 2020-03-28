El elemento Alert de react-native permite mostrar por pantalla el popup de aviso del SO en el que estamos. Este popup está formado por un título, un mensaje y dos botones : Cancelar o Aceptar. 

De esta forma con este popup podemos realizar acciones en función de lo necesitado. En el ejemplo se utiliza para aceptar si se quiere eliminar un imagen o no.

Lo primero de todo es hacer el import de react-native:
```javascript
import {Alert} from 'react-native';
```

En este ejemplo se ha utilizado dentro de la función que se ejecuta cuando pulsamos sobre una imagen para borrarla:

```javascript
const removeImage = image => {
        console.log(image);
        const arrayImages = imagesSelected;
        /* Alert permite mostrar por pantalla el popup de aviso de Android o iOS */
        Alert.alert(
            /* Título */
            "Eliminar imagen",
            /* Mensaje */
            "¿Estás seguro de que quieres eliminar la imagen?",
            /* Array de los botones que van a aparecer */
            [
                {
                    text: "Cancelar",
                    style: "cancel"
                }, 
                {
                    text: "Eliminar",
                    /* Con el onPress se va a modificar el array de imagenes seleccionadas. 
                    Con filter recorremos el array y mantenemos aquellos elementos cuya URL sea distinta a la URL de la imagen que queremos eliminar*/
                    onPress: () => setImagesSelected(arrayImages.filter(imageUrl => imageUrl !== image))
                }
            ], 
            { cancelable: false}
        )
    }
```


