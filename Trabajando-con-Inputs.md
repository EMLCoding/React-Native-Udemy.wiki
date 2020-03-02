## Evitar ocultar el input con el teclado
Existe una funcionalidad que permite que la pantalla se ajuste de tal forma que el teclado no tape el campo del input donde se va a escribir.

Esta funcionalidad se llamada "Keyboard aware scrollview". Para utilizarla hay que realizar los siguientes pasos:

1. Instalar el paquete: `yarn add react-native-keyboard-aware-scrollview`

2. Importar el paquete en el archivo donde se vaya a utilizar:
```javascript
// Paquete necesario para que el teclado de la pantalla no oculte el campo input en el que se va a escribir
import {KeyboardAwareScrollView} from 'react-native-keyboard-aware-scrollview'
```

## Uso de validaciones
En el proyecto se ha creado un archivo de validaciones que se van a utilizar en los formularios. Básicamente consiste en una serie de reglas que habrá que definir según las necesidades y que posteriormente será importadas en el componente y en el input deseado.

Se ha creado un archivo Validation.js que tiene, entre otros, esta regla para validar los e-mail:

```javascript
// Validación para los input de email
export function validateEmail(email) {
    const re = /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
    return re.test(String(email).toLocaleLowerCase());
}
```

Lo siguiente será importarlo en el componente deseado, por ejemplo RegisterForm.js y utilizarlo como si fuera un método al que hay que pasarle el email(string):

```javascript
import {validateEmail} from '../../utils/Validation';

// Validador de email
if (!validateEmail(email)) {
   console.log('El email no es correcto')
}
```

## Crear componente de formulario
Para crear un formulario lo primero que se ha hecho es importar una serie de elementos que van a facilitar el uso del formulario, propios de react-native-elements: 
```javascript
import {Input, Icon, Button} from 'react-native-elements';
```

Lo siguiente será una serie de métodos y apariencia visual acorde a lo deseado. Aquí un ejemplo de un formulario:

```javascript
export default function RegisterForm() {

    // Controladores para mostrar o no las contraseñas
    const [hidePassword, setHidePassword] = useState(true)
    const [hideSecondPassword, setHideSecondPassword] = useState(true)

    // Controladores para guardar los datos del formulario (es una de las muchas formas que hay para guardar los datos del formulario)
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [repeatPassword, setRepeatPassword] = useState("");

    // Función utilizada al pulsar en el botón "Unirse" para registrar al usuario
    const register = () => {

        // Validaciones de datos
        if(!email || !password || !repeatPassword) {
            console.log('Todos los campos son obligatorios')
        } else {
            // Validador de email
            if (!validateEmail(email)) {
                console.log('El email no es correcto')
            } else {
                if (password !== repeatPassword) {
                    console.log('Las contraseñas no coinciden')
                } else {
                    console.log('Correcto')
                }
            }
        }
    }

    return (
        <View style={styles.formContainer}>
            <Input 
                placeholder="Correo electrónico" 
                containerStyle={styles.inputForm}
                /* De esta forma se coge el texto escrito en el input */
                onChange={e => setEmail(e.nativeEvent.text)} 
                rightIcon={
                    <Icon type="material-community" name="at" iconStyle={styles.iconRight}/>
                }
            />
            <Input
                placeholder="Contraseña"
                password={true}
                secureTextEntry={hidePassword} // Oculta la contraseña con puntitos
                containerStyle={styles.inputForm}
                onChange={e => setPassword(e.nativeEvent.text)} 
                rightIcon={
                    <Icon type="material-community" name={hidePassword ? "eye-outline" : "eye-off-outline"} iconStyle={styles.iconRight} onPress={() => setHidePassword(!hidePassword)}/>
                }
            />
            <Input
                placeholder="Repetir Contraseña"
                password={true}
                secureTextEntry={hideSecondPassword}
                containerStyle={styles.inputForm}
                onChange={e => setRepeatPassword(e.nativeEvent.text)} 
                rightIcon={
                    <Icon type="material-community" name={hideSecondPassword ? "eye-outline" : "eye-off-outline"} iconStyle={styles.iconRight} onPress={() => setHideSecondPassword(!hideSecondPassword)}/>
                }
            />
            <Button 
                title="Unirse"
                containerStyle={styles.btnContainerRegister}
                buttonStyle={styles.btnRegister}
                onPress={register}
            />
        </View>
    )
}

const styles = StyleSheet.create({
    formContainer: {
        flex: 1,
        alignItems: "center",
        justifyContent: "center",
        marginTop: 30
    },
    inputForm : {
        width: "100%",
        marginTop: 20
    },
    iconRight: {
        color: "#c1c1c1"
    },
    btnContainerRegister: {
        marginTop: 20,
        width: "95%"
    },
    btnRegister: {
        backgroundColor: "#00a680"
    }
})
```

## Permitir Login con Firebase
En caso de que el Back de nuestro proyecto sea con Firebase, como es el caso de este proyecto, hay que realizar antes de nada una serie de configuraciones en Firebase para poder hacer un Login desde nuestra App con los datos guardados en Firebase.

1. Abrir nuestro proyecto en Firebase e ir a "Authentication"
2. Pulsar en "Configura el método de inicio de sesión"
3. Elegimos el método deseado para hacer Login y pulsando en el icono del lápiz se abrirá un dialog donde hay que habilitar la primera opción.

Lo siguiente que queda es en el código.

En el archivo de RegisterForm.js, que es el utilizado un poco más arriba en esta página, habría que hacer una serie de cambios. 

El primero de todos es hacer el import de Firebase
```javascript
import * as firebase from 'firebase'; // Necesario para el envío de datos a Firebase
``` 

Lo siguiente es cambiar el método "register" ya que ahora tiene que ser asíncrono ya que hay que hacer peticiones a Firebase y quedarse a la espera de la respuesta.

Y lo último a cambiar es que, una vez superadas todas las validaciones necesarias para el registro de un nuevo usuario, hay que utilizar el método necesario de Firebase para crear un nuevo usuario.

```javascript
const register = async() => {

        // Validaciones de datos
        if(!email || !password || !repeatPassword) {
            console.log('Todos los campos son obligatorios')
        } else {
            // Validador de email
            if (!validateEmail(email)) {
                console.log('El email no es correcto')
            } else {
                if (password !== repeatPassword) {
                    console.log('Las contraseñas no coinciden')
                } else {
                    // Lo siguiente es un método de Firebase que permite registrar un usuario. Solo es necesario pasarle el correo y la contraseña
                    // "await" para quedar a la espera de la respuesta
                    await firebase.auth().createUserWithEmailAndPassword(email, password).then(() => {
                        console.log('usuario creado correctamente');
                    }).catch(() => {
                        console.log('error al crear la cuenta')
                    })
                }
            }
        }
    }
```

## Cerrar sesión de un usuario logueado
Para cerrar sesión de un usuario loqueado en nuestra app y registrado gracias a Firebase es tan fácil como hacer un botón con el siguiente método:

```javascript
{/* Botón para cerrar sesión, utilizando Firebase como Back */}
<Button title="Cerrar sesión" onPress={() => firebase.auth().signOut()}/>
```
