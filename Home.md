# Bienvenido a la wiki de la aplicación Filmoteca.



## 1.MainActivity
Esta es la activity principal de la aplicación. En ella se muesta una imagen(ImageView) y un Button que nos llevará a la siguiente Activity conecta a BBDD. También cuenta con un menú en el que están las opciones "acerca de" que abre un cuadro de dialogo y describe el autor de la aplicación y la opción idioma que permite elegir mediante otro cuadro de dialogo entre español(predeterminado) e Inglés.

## 2.conectaaBBDD
En esta activity tenemos un TextView mientras la aplicación intenta conectar contra la BBDD(Firebase Realtime Database que guarda los datos en formato JSON). si se conecta correctamente se modifica el texto del textview (se muestra un mensaje de conexión OK en verde y si falla se mostrará un mensaje en rojo) y un botón que abrirá la siguiente activity.

También se añade un Boton para ir a la activity que nos permitirá conectar contra nuestro servidor de aplicaciones (https://github.com/Borjarjz/restSpring/tree/master).

## 3.PelisListView
Esta activity contendrá una listview en la que se mostrarán todos los elementos de la BBDD. Se crea una instancia y una query para buscar todos los títulos de películas que tenemos en nuestra BBDD se añaden a un arraylist de string y con un adaptador se pasan a nuestra listview que nos va a mostrar las películas que tenemos en BBDD.

Al pulsar en algún elemento de la lista se llama a la activity visor(que mostrará atributos de la película como veremos en el punto 4)

En el menú ademas de las opciones acerca de y idioma tenemos una opción extra que llamará a la activity "IntroducePeli"(en la que podremos crear un objeto en la BBDD con todos sus parámetros como veremos en el punto 6)

## 4.Visor
Al abrirse esta activity se instancia la BBDD y se hace una query que busca en la BBDD el objeto con "Titulo" igual al que se le ha pasado a través de un Intent a esta nueva activity desde la anterior. En la query se rescata la información de todos los atributos hijos de ese objeto (Titulo, Genero, Sinopsis, Director y el booleano si esta vista o no). En la activity tenemos un TextView para cada atributo que mostrará esos datos.

Además el Activity visor tiene implementado otro layout diferente si se gira el dispositivo en modo apaisado.

## 5.Editor
Al igual que la activity anterior se instancia la BBDD y se hace una query que busca en la BBDD el objeto con "Titulo" igual al que se le ha pasado a través de un Intent a esta nueva activity desde la anterior. En la query se rescata la información de todos los atributos hijos de ese objeto (Titulo, Genero, Sinopsis, Director y el booleano si esta vista o no). Pero esta vez tenemos un EditText y un checkbox para el boolean para cada atributo que se mostrará  y podremos editar. Tenemos un botón que al pulsarlo recogerá la información de estos EditText y sobreescribirá los atributos de ese objeto.

## 6.IntroducePeli
De manera similar que la anterior Activity tenemos un EditText y un checkbox para el boolean para cada campo(Titulo Genero Sinopsis Director y visto) vacíos. En este caso el usuario introducirá datos. De igual manera hay un botón Guardar Película que pasará los valores de los EditText y del checkbox y creará un objeto en la BBDD y escribirá esos valores en los atributos hijos.

## 7.ConJSON
Esta activity nos pide la "direccion:puerto" (el puerto es 8080, la direccion variará en cada caso) en la que estará levantada nuestra instancia de servidor de aplicaciones:
**nota, si la app se está ejecutando en un dispositivo físico han de estar en la misma red e indicarle a la app la ip interna del host que tiene corriendo el servidor.


## 8.ListaJSON
En esta activity se nos muestra una ListView de objetos Película (Obtenidos via JSON del servidor de aplicaciones) en la que podemos pulsar sobre cualquier elemento para ver los datos de esa pelicula:


## 9.DetallePelicula
Esta activity contiene un Tablayout y un ViewPager, en el tab layout hay 2 pestañas que mostrarán los Fragments (Info y Videoclubs) que se detallarán a continuación...
Al iniciarse esta activity se pide permiso para acceder a la localización FINA del dispositivo (se pide desde el Fragment Videoclubs, pero lógicamente aparece al iniciarse la activity que lo contiene)

## 10.Info
En este Fragment se muestran TextView con los datos de la película pulsada y un boton que interactua con otra app del telefono (el navegador predeterminado, abre la pagina web de IMDB y busca el nombre de la película pulsada)

## 11.Videoclubs
Este Fragment es un mapa de GoogleMaps, centrado en la comunidd de madrid y al cual se le han añadido algunas ubicaciones de Videoclubs. Tambien se muestra la ubicacion via GPS del telefono (Para lo que se piden permisos al inicio de la Activity Detalle pelicula)


