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
