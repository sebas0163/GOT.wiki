# GOT
Este programa es un manejador de versiones de archivos de texto que permite la colaboración entre varios usuarios. GOT se maneja mediante una aplicación de consola que permite gestionar los archivos mediante diferentes comandos.

Su sintaxis es la siguiente got < comando >

## Comandos 

### got init < name >
Este comando se encarga de crea un repositorio donde serán guardados todos los archivos deseados y sus versiones. También se encarga de mantener organizados los archivos en el area local.

### got help
Despliega la información necesaria para poder utilizar GOT. Es una ayuda que da una básica explicación de los comandos.

### got add [-A] [name] 
Permite agregar a la pila de archivos que se desean enviar al la base de datos, los archivos especificados. Si se especifica el comando [-A] este añade todos los archivos con cambios nuevos. Al ser agregados quedan pendientes de commit.
### got commit < mensaje > 
Envía todos los archivos pendientes al server, esto acompañado de un mensaje. Al hacer esto se retorna un número commit 
**NOTA:** el servidor verifica que el usuario esté al día con los demás commits, sino rechaza el del usuario.

### got status < file >
Muestra los cambios que se realizaron en el último commit, si se especifica el archivo, este muestra el historial de cambios que se encuentra en el server.

### got rollback < file > < commit >
Permite retornar un archivo en especifico a un commit en específico que se encuentre en el server.

### got reset < file >
Deshace los cambios locales de un archivo y los devuelve al último commit del server.

### got sync < file >
Recupera los cambios que se encuentran en el server de un archivo en específico y los añade al local, si hay cambios en el local, el usuario decide con cual quedarse.


