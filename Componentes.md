React-Native es un framework de JavaScript orientado a Componentes. Estos componentes son, básicamente, elementos que tiene la aplicación, como puede ser un menú, un formulario, un listado, etc.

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