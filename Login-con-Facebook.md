Para poder hacer Login con Firebase y Facebook en nuestra aplicación hay que realizar una serie de pasos.

## 1 - Configuración de Facebook Developers

El primero de todos sería crear la cuenta de Facebook for Developers en caso de que no la tengamos ya creada. Para ello hay que ir a la página [Facebook Developers](https://developers.facebook.com) e iniciar sesión con una cuenta de Facebook normal. Luego hay que darle a Mis aplicaciones -> Crear nueva aplicación, escribimos el nombre y le damos a "Crear identificador de la aplicación".

En la página que se abre hay que darle a Configurar en "Inicio de sesión con Facebook". En el menú de la izquierda hay que darle a "Configuración" y a "Información básica".

En esta página, abajo del todo, hay que darle a "+ Añadir plataforma" y elegir, de forma separada, iOS y Android

### 1.1 - Configuración para iOS
En "Identificador de paquete" hay que poner `host.exp.Exponent` y le damos a "Guardar cambios"

### 1.2 - Configuración para Android
En "hashes de clave" hay que escribir `rRW++LUjmZZ+58EbN5DVhGAnkX4=` y guardar los cambios

## 2 - Configuración de Firebase

Hay que abrir el proyecto en Firebase e ir a "Authentication" y "Métodos de acceso". Aquí hacer click sobre Facebook y Habilitar.
En "ID de la aplicación" hay que coger el ID que se ha generado en el proyecto de Facebook Developers y en "Secreto de app" coger la clave secreta de la aplicación del proyecto de Facebook Developers.

## 3 - Configuración código de la aplicación

Lo primero que hay que hacer en el proyecto de React-Native es instalar el paquete de Facebook. Para ello `yarn add expo-facebook`.

Después se ha creado un archivo Social.js en la carpeta Utils donde van unas configuraciones para poder hacer login con Facebook.

Una vez hecho esto en el archivo LoginFacebook.js se hacen las siguientes importaciones:
```javascript
// Importaciones necesarias para hacer el Login con Facebook
import * as firebase from 'firebase';
import * as Facebook from 'expo-facebook';
import {FacebookApi} from '../../utils/Social';
```

El resto del código sería el siguiente:
```javascript
export default function LoginFacebook(props) {
    const {toastRef, navigation} = props
    const [isLoading, setIsLoading] = useState(false)

    const login = async () => {
        setIsLoading(true)
        // Ayuda a inicializar el SDK de Facebook
        await Facebook.initializeAsync('CAMBIAR POR EL ID');
        // type devuelve "success" si el inicio de sesión ha ido bien y "cancel" sino
        // token devuelve "undefined" si no se ha iniciado sesion y un token si si se ha iniciado sesion
        const {type, token} = await Facebook.logInWithReadPermissionsAsync(
            FacebookApi.application_id,
            {permissions: FacebookApi.permissions}
        );

        if(type==="success") {
            // Guardamos el token generado al iniciar sesión
            const credentials = firebase.auth.FacebookAuthProvider.credential(token);
            // Y hacemos iniciar sesión con el token generado
            await firebase.auth().signInWithCredential(credentials).then(() => {
                navigation.navigate("MyAccount")
            }).catch(() => {
                toastRef.current.show("Error al iniciar sesión")
            })
        } else if(type==="cancel") {
            toastRef.current.show("Inicio de sesión cancelado")
        } else {
            toastRef.current.show("Error desconocido")
        }
        setIsLoading(false)
    }
    return(
        /* Con <> </> no hace falta poner View, es algo genérico */
        <>
        <SocialIcon title="Iniciar sesión con Facebook" button type="facebook" onPress={login}/>
        <Loading isVisible={isLoading} text="Iniciando sesión" />
        </>
    )
}
```
