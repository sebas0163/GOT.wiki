# Algoritmo de Huffman

El algoritmo de huffman es utilizado en el proyecto para ahorrar memoria en la base de datos y para disminuir el trafico de informacion . La representación de caracteres dentro de un archivo del repositorio se pueden codificar en binario. Para esto se necesita obtener el código prefijo que utilice el menor número de bits posibles. Para lograr esto cuando un caracter es utilizado con mucha frecuencia, se le asignan un conjunto de bits con longitud corta y si son poco frecuentes se le asigna una cadena con longitud más larga. Para ello se utilizan los árboles dirigidos con raíz donde los caracteres son las etiquetan de las hojas. Ya que los archivos van variando, cada version tiene su  propio diccionario con el cual se decodifica.

## Encode 

Para la codificacion se toma todo el documento, se calcula la frecuencia de cada caracter. Y se va formando el arbol, segun la frecuencia de de los caracteres. Una vez formado el arbol se procede a crear el diccionario recorriendo el arbol. Ya con el diccionario se procede codificar el archivo. Se lee caracter por caracter y utilizando el diccionario se va creando un string con los contenidos del archivo expresados mediante la codificacion de Huffman.  


## Decode

Se recibe un mensaje codificado por Huffman y un diccionario en forma de string. El diccionario en forma de string es parseado y se genera el arbol. Teniendo el arbol se procede a analizar el documento y se va recorriendo el arbol segun la secuencia de 1 y 0, hasta llegar al caracter. Este procedimiento se repite mientras se va generando un archivo con la decodificacion.


# Algoritmo MD5

En el proyecto se ha utilizado el MD5 , ques es un algoritmo de hash, con el fin de crear IDs para los diferentes commits que se van a realizar en la base de datos. Esto con el fin de tener IDs manejables y distintos en la base de datos. 

El algoritmo recibe un string que contiene el mensaje que el usuario asignó al commit. Seguidamente el algoritmo lo encripta con una serie de funciones para asi dar origen al identificador del commit que se ha realizado. Este ID luego es enviado con cada documento donde es agregado en la base de datos. Mediante este ID se puede accesar a todos los archivos que se modificaron al realizar dicho commit.