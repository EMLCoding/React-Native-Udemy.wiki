Para poder hacer la navegación entre las diferentes páginas/pestañas de nuestra App hay que utilizar la librería de [React Navigation](https://reactnavigation.org/docs/en/getting-started.html)

## Instalaciones necesarias
Lo primero que hay que realizar es la instalación de los paquetes necesarios, los cuales son:

`yarn add react-navigation`

`yarn add react-navigation-stack`

Para la navegación por taba: `yarn add react-navigation-tabs`

Para este paquete se instala una versión concreta porque cuando se realizaba el curso la última versión daba problemas: `yarn add react-native-gesture-handler@1.5.0`

`yarn add react-native-reanimated@1.4.0`

`yarn add react-native-screens`

`yarn add react-native-safe-area-context`

`yarn add @react-native-community/masked-view`

## Configuración de la navegación
En React Native la navegación está formada por dos partes principalmente:

1. Los Stacks
2. El Navigation.js

El archivo Navigation.js es el encargado de almacenar todos los Stacks de la aplicación, y los Stacks son los archivos de ruta que va a tener la aplicación.

Cada pantalla de nuestra aplicación va a estar asociado a un Stack, y cada Stack puede tener una o varias pantallas. Se suelen agrupar por funcionalidades.

De esta forma un ejemplo de un Stack sería:

```javascript
import {createStackNavigator} from 'react-navigation-stack'; // Importación necesaria para crear un Stack
import RestaurantsScreen from '../screens/Restaurants'; // Importación de la parte de la App a la que está vinculado este Stack

// Lo primero es crear la constante que será de tipo createStackNavigator
const RestaurantsScreenStacks = createStackNavigator({
    Restaurants: {
        /* Aquí se indica la pantalla a la que está vinculada el Stack */
        screen: RestaurantsScreen,
        navigationOptions: () => ({
            // Este es el nombre que aparece en la parte superior de la pantalla
            title: "Restaurantes"
        })
    }
})

// Hay que exportarlo para poder usarlo en el Navigation.js
export default RestaurantsScreenStacks;
```

Y en el Navigation.js quedaría algo como lo siguiente:

```javascript
import React from 'react';
import {Icon} from 'react-native-elements';

// Importaciones necesarias para el Navigation
import {createAppContainer} from 'react-navigation';
import {createBottomTabNavigator} from 'react-navigation-tabs'; // Necesario para montar una navegación basada en tabs en la parte inferior de la pantalla

// Importaciones de los Stacks
import RestaurantsScreenStacks from './RestaurantsStacks';

// En esta constante irán todas las rutas de navegación
const NavigationStacks = createBottomTabNavigator(
    {
        // Podemos darle cualquier nombre
        Restaurants: {
            // Aquí se indica el Stack al que está vinculado
            screen: RestaurantsScreenStacks,
            navigationOptions: () => ({
                // El tabBarLabel será el texto que aparecerá en el menú de navegación
                tabBarLabel: "Restaurantes",
                // Y esté será el icono que aparecerá
                tabBarIcon: ({tintColor}) => (
                    <Icon type="material-community" name="compass-outline" size={22} color={tintColor}/>
                )
            })
        }
    },
    // Se puede crear un objeto para indicar otras propiedades
    {
        // Para indicar la página en la que estaremos al abrir la app
        initialRouteName: "Restaurants",
        // Para indicar el orden en el que van a aparecer las páginas
        order: ["Restaurants", "TopLists", "Search", "Account"],
        // Para indicar el color de la página en la que estamos y el color de las páginas en las que no estamos
        tabBarOptions: {
            inactiveTintColor: "#646464",
            activeTintColor: "#00a680"
        }
    }
);

// Por último hay que exportarlo de esta forma para poder llamarlo en el App.js
export default createAppContainer(NavigationStacks);
```