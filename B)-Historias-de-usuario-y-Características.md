# Historias de Usuario 

1. Yo como usuario deseo guardar mis documentos en una base de datos para que puedan se accesados por otras personas.
>  a) Crear una base de datos
> > * Hacer que la base de datos guarde los repositorios creados.
> > * Permitir que la base datos guarde la información de un documento.
> > * Modelar la base de datos mediante archivos SQL.
> > * Crear los diferentes procedimientos para insercion y selecion de datos.

>  b) Crear un servidor API que permita la conexión con la base de datos
> > * Crear conexión entre el rest API y la base de datos
> > * Crear una conexión entre la interfaz y el rest API
> > * Crear una direccion para cada comando especifico

2. Yo como usuario quiero guardar las versiones de cada archivo para mantener un registro de sus cambios.
> a) Permitir que la base de datos guarde un registro de las versiones de cada documento.
> > * Guardar cada versión identificada por un número de commit
> > * Encriptar el nombre del commit mediante MD5
> > * Guardar las lineas modificadas en dicha versión
> > * Método del api que convierta la llamada en un Query SQL y lo envíe a la base de datos

3. Yo como usuario quiero interactuar con una interfaz, para un mejor manejo de los comandos.
> a) Crear una GUI para la inserción de comandos
> > * Permitir la inserción de los comandos por medio de consola.
> > * Crear una opción que permita seleccionar la carpeta sobre la cual se va a trabajar.
> > * Mostrar el status de los archivos.

4. Yo como usuario quiero que varios usuarios trabajen en mi repositorio, para trabajar en conjunto.
> a) Adaptar el Rest API para recibir múltiples usuarios.

> b) Se debe crear un registro de usuarios.

> > * Agregar un control de usuarios por repositorio

5. Yo como usuario quiero movilizarme entre las diferentes versiones del repositorio para regresar a un commit específico.

> a) Aspecto operativo del rollback, sustituir todos los documentos con el especificado en el commit.
> > * Método que tome el documento base, elimine las lineas que no se encuentren en dicho commit y agregue las lineas de modificación de este.

> b) Notificar al servidor que hay un regreso de commit para un usuario en específico.
6. Yo como usuario quiero modificar los archivos locales.

> a) Enviar el archivo base y las modificaciones
> > * Algoritmo de Huffman
> > * Identificar las lineas que cambiaron en un documento.
> > * Identificar si el usuario se encuentra al dia con los commits.
> > * Permitir al usuario hacer merge de los archivos.

# Features
* Acceso a una base de datos
* Sincronización de archivos 
* Interfaz práctica