# Componentes

## Descripción
React-Native es un framework de JavaScript orientado a Componentes. Estos componentes son, básicamente, elementos que tiene la aplicación, como puede ser un menú, un formulario, un listado, etc.

## Creación de un componente básico
Al crear un componente hay una importación que es obligatoria de hacer y otra que será obligatoria en el 99% de los casos:

 `import React from 'react`

 `import { elementos que se vayan a utilizar} from 'react-native`

Los componentes se crean en un archivo único para dicho componente, pero para que aparezcan en la pantalla tienen que llamarse desde el archivo App.js . Para que esto sea posible hay que exportar el componente:

```javascript
   export default function Loading() {
      return (
          <View>
              <Text>Loading</Text>
          </View>
      )
  }
```

Para poder utilizar el componente creado y que sea visible en la App hay que importarlo en el archivo App.js

`import Loading from './Loading;`

Y después añadirlo dentro del return() de App.js

```javascript
export default function App() {
  return (
    <View style={styles.container}>
      <Text>Open up App.js to start working on your app!</Text>
      {/* Y aquí dentro se utiliza el componente */}
      <Loading />
    </View>
  );
}
```

## Uso de datos dinámicos
Los componentes que se crean pueden recibir parámetros de entrada que se envían desde el componente donde se llama. Por ejemplo en el componente Loading. Para habilitar este componente para que reciba parámetros hay que utilizar la palabra reservada "props" al hacer el Export:

```javascript
export default function Loading(props) {
    // Aquí se irá escribiendo la lógica que debe realizar el componente
    console.log(props);

    return (
        // Aquí dentro irá todo el código de los elementos que deben aparecer en pantalla
        <View>
            <Text>Cargando...</Text>
        </View>
    )
}
```

Y ahora en la llamada al componente Loading se puede escribir aquel dato que se desea mandar:

```javascript
{/* Como el componente Loading permite la entrada de parámetros, desde aquí podemos enviarle cualquier cosa */}
<Loading texto="Restaurantes"/>
```

Por último, para que se puede renderizar el dato que se envía a través de "props" y se vea por pantalla hay que hacer la destructuración del dato:

```javascript
export default function Loading(props) {

    // A continuación se va a hacer "destructuring" que consiste en sacar los valores de un variable sin tener que   crear nuevas variables donde almacenar el dato
    const { texto } = props // Entre llaves hay que indicar el elemento que se quiere coger de props

    return (
        <View>
            {/* Entre llaves indicamos la propiedad de props que queremos utilizar */}
            <Text>Cargando {texto}...</Text>
        </View>
    )
}
```