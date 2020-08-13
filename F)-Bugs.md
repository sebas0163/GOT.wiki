**Cambiar el nombre de un archivo:** Ya que la base de datos reconoce los archivos de un repositorio por su nombre, si el nombre del archivo es modificado la base de datos lo identificara como un nuevo archivo que se ha agregado al repositorio y no como una nueva version de un archivo antiguo. 

**Procedure init de la base de datos:** Hay un problema a la hora de insertar el usuario ya que se necesita el id del repo al que se encuentra asociado, se resuelve enviando directamente el id del repo al que se debe asociar.

