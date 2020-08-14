# Base de datos en MySQL
La base de datos está hecha para almacenar todos los datos necesarios para el control de versiones de documentos. Entre los que se verán albergados en esta base están los siguientes:

* **Los repositorios:** contienen una colección de documentos que son subidos por el usuario.
* **Los documentos:** estos son los documentos subidos por el usuario los cuales van a ser versionados.
* **Los usuarios:** se guarda toda la información de los usuarios y sobre que repositorios están trabajando
* **Versiones:** se guardaran todos los cambios de los archivos por commit.

## Tablas 
* **Documento:** está compuesta por un id que es la llave primaria de cada documento, por cada documento se especifica el nombre, a que repositorio pertenece, sus contenido original, su diccionario original y el último commit en el que fue modificado.
* **Repositorio:** tiene un id que sirve de llave primaria para cada repositorio, y especifica el nombre del repositorio.
* **Usuario:** cada usuario está identificado con primary key, al igual, se especifica el nombre del usuario y en cual repositorio está trabajando.
* **Versiones:** cada versión en esta tabla contiene está identificado por el número de commit, en el se especifica el mensaje del commit en el que se encuentra dicha versión, el documento al que pertenece la versión, el usuario que realizó el cambio, la fecha del cambio, el código de las lineas modificadas y el diccionario de dichas lineas.

## Procedimientos
En un scrip sql se crean procedimientos para las tablas, son parecidos a una funcion y con estos se pueden manejar los elementos de las tablas utilizando funciones internas y asi los utilizamos para crear las operaciones encargadas del manejo de archivos.

### Entre estos procedimientos se encuentran:
* **GOTInit:** Se encarga de crear un nuevo repositorio y almacenarlo en la tabla respectiva
* **GOTCommit:** Se encarga de añadir nuevos documentos o editar los que son modificados 
* **GOTBefriend:** Se encarga de asignar el id de un repo al usuario corresponidente
* **GOTfileStatus:** Devuelve la lista de versiones de un archivo especificado
* **GOTuserStatus:** Devuelve los documentos del ultimo commit para ello busca en la tabla de documentos los que sean mas recientes
* **GOTrollback:** Obtiene los datos y el respectivo diccionario en la tabala de versiones que concuerde con el commit y el id indicados
* **GOTnewestFile:** Obtiene los datos y su respectivo diccionario de la version mas actual 


## Diseño de la base de datos 


![](https://github.com/sebas0163/GOT/blob/master/Diagramas/GOT%20Database.png?raw=true)