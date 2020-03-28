Existe un paquete que permite mostrar en pantalla un mapa (Google maps si es Android, Apple Maps si es iOS) y otro que permite coger la localización del usuario.

[MapView](https://docs.expo.io/versions/latest/sdk/map-view/)

[Location](https://docs.expo.io/versions/latest/sdk/location/)

Lo primero de todo será instalar ambos paquetes en nuestro proyecto:
`expo install react-native-maps`
`expo install expo-location`

Una vez instalado todo habrá que hacer los import en el componente en el que se vaya a utilizar. En el ejemplo se muestra el componente "AddRestaurantForm.js". Como el mapa se va a mostrar en un dialog es necesario importar también el Modal.

```javascript
import MapView from 'react-native-maps';
import * as Location from 'expo-location';
import Modal from '../Modal';
```

Van a ser necesario añadir los siguientes useState en el componente AddRestaurantForm.js:
```javascript
const [isVisibleMap, setIsVisibleMap] = useState(false)
const [locationRestaurant, setLocationRestaurant] = useState(null)
```

Y añadir el componente Map en el return() del componente AddRestaurantForm:
```javascript
<Map isVisibleMap={isVisibleMap} setIsVisibleMap={setIsVisibleMap} setLocationRestaurant={setLocationRestaurant} toastRef={toastRef}/>
```

Una vez hecho esto todo lo que queda es rellenar el código del componente MapView.

Para ello vamos a crear una function llamada "Map" que es la que se ha inyectado en el return del componente padre.

```javascript
function FormAdd(props) {
    const {setRestaurantName, setRestaurantAddress, setRestaurantDescription, setIsVisibleMap, locationRestaurant} = props

    return(
        <View style={styles.viewForm}>
            <Input 
                placeholder="Nombre del restaurante"
                containerStyle={styles.input}
                onChange={e => setRestaurantName(e.nativeEvent.text)}
            />
            <Input 
                placeholder="Dirección"
                containerStyle={styles.input}
                rightIcon={{
                    type: "material-community",
                    name: "google-maps",
                    color: locationRestaurant ? "#00a680" : "#c2c2c2",
                    onPress: () => setIsVisibleMap(true)
                }}
                onChange={e => setRestaurantAddress(e.nativeEvent.text)}
            />
            <Input 
                placeholder="Descripción del restaurante"
                multiline={true}
                inputContainerStyle={styles.textArea}
                onChange={e => setRestaurantDescription(e.nativeEvent.text)}
            />
        </View>
    )
}

/* Mapa de la marca del movil en un modal */
function Map(props) {
    /* Le pasamos por props las propiedades que va a necesitar */
    const {isVisibleMap, setIsVisibleMap, setLocationRestaurant, toastRef} = props;
    /* Y agregamos una localización interna para este componente */
    const [location, setLocation] = useState(null)
    /* Va a ser necesario pedir permisos al usuario para poder usar la geolocalización del movil */
    useEffect(() => {
        (async () => {
            /* Aquí preguntamos por los permisos, igual que como se hizo con los permisos para acceder a la galería de fotos */
            const resultPermissions = await Permissions.askAsync(Permissions.LOCATION)
            const statusPermissions = resultPermissions.permissions.location.status

            if(statusPermissions !== "granted") {
                toastRef.current.show("Para poder acceder al mapa es necesario aceptar los permisos de localización. Vaya a ajustes para aceptarlos manualmente")
            } else {
                /* Con este método cogemos la posición del usuario */
                const loc = await Location.getCurrentPositionAsync({})
                console.log(loc)
                /* Y agregamos al useState interno de Map la localización del usuario. 
                Los elementos de un usState son objetos, con lo que pueden tener varios atributos, como se ve con latitude y longitude */
                setLocation({
                    latitude: loc.coords.latitude,
                    longitude: loc.coords.longitude,
                    /* Los Delta son obligatorios para que funcione y tienen que llevar ese valor */
                    latitudeDelta: 0.001,
                    longitudeDelta: 0.001
                })
            }
        }) ()
    }, [])

    /* Esta es la función que se ejecuta al darle al botón de Guardar */
    const confirmLocation = () => {
        setLocationRestaurant(location);
        toastRef.current.show("Localización actualizada correctamente")
        setIsVisibleMap(false)
    }

    return (
        <Modal isVisible={isVisibleMap} setIsVisible={setIsVisibleMap} >
            <View>
                {/* El mapa solo se podrá abrir si el usuario ha dado permisos de localización */}
                {location && (
                    /* el onRegionChange se ejecuta cada vez que movemos la chincheta del mapa */
                    <MapView style={styles.mapStyle} initialRegion={location} showsUserLocation={true} onRegionChange={region => setLocation(region)}>
                        {/* Esto pone una marca en el mapa */}
                        <MapView.Marker coordinate={{
                            latitude: location.latitude,
                            longitude: location.longitude
                        }}
                        draggable/>
                    </MapView>
                )}
                <View style={styles.viewMapBtn}>
                        <Button 
                            title="Guardar"
                            onPress={confirmLocation}
                            containerStyle={styles.viewMapBtnContainerSave}
                            buttonStyle={styles.viewMapBtnSave}
                        />
                        <Button 
                            title="Cancelar"
                            onPress={() => setIsVisibleMap(false)}
                            containerStyle={styles.viewMapBtnContainerCancel}
                            buttonStyle={styles.viewMapBtnCancel}
                        />
                </View>
            </View>
        </Modal>
    )
}
```

Y por último los estilos utilizados son:
```javascript
const styles = StyleSheet.create({
    mapStyle: {
        width: "100%",
        height: 350
    },
    viewMapBtn: {
        flexDirection: "row",
        justifyContent: 'center',
        marginTop: 10
    },
    viewMapBtnContainerSave: {
        paddingRight: 5
    },
    viewMapBtnSave: {
        backgroundColor: "#00a680"
    },
    viewMapBtnContainerCancel: {
        paddingLeft: 5
    },
    viewMapBtnCancel: {
        backgroundColor: "#a80d0d"
    }
})
```

NOTA: Para que los permisos de localización funcionen en Android es necesario añadir el permiso de Location junto al de la Camara en app.json:
```javascript
"android": {
  "permissions": ["CAMERA_ROLL", "LOCATION"]
}
```




