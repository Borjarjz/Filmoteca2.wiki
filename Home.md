# Bienvenido a la wiki de la aplicación Filmoteca.

La aplicacion cuenta con 6 Activity que se describirán a continuación:

## 1.MainActivity
Esta es la activity principal de la aplicación. En ella se muesta una imagen(ImageView) y un Button que nos llevará a la siguiente Activity conecta a BBDD. También cuenta con un menú en el que están las opciones "acerca de" que abre un cuadro de dialogo y describe el autor de la aplicación y la opción idioma que permite elegir mediante otro cuadro de dialogo entre español(predeterminado) e Inglés.

## 2.conectaaBBDD
En esta activity tenemos un TextView mientras la aplicación intenta conectar contra la BBDD(Firebase Realtime Database que guarda los datos en formato JSON). si se conecta correctamente se modifica el texto del textview (se muestra un mensaje de conexión OK en verde y si falla se mostrará un mensaje en rojo) y un botón que abrirá la siguiente activity.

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
