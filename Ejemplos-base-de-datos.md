Creando la base de datos
---
Para crear la base de datos sigue las siguientes instrucciones:

### 1. Primero importamos el módulo bd.
```python
import bd
```
### 2. A continuación vamos a instanciar la clase `BD` (en este caso llamamos a la instancia `test`).
```python
test = bd.BD("bd_ejemplo")
```
El argumento hace referencia al nombre de la carpeta que se utiliza como base de datos, en este caso voy a utilizar `bd_ejemplo`. Cada instancia es una base de datos nueva (en caso de no existir).

Antes de hacer nada, esta era la estructura de mi carpeta de pruebas:

![](https://i.imgur.com/C61piPY.png)

Este sería el código:

[//]: #(![](https://i.imgur.com/8xwTlHm.png))
```python
import bd

def main():
    # Instanciamos la clase BD pasando el nombre de la carpeta la cual vamos a usar de base de datos
    test = bd.BD("bd_ejemplo")

if __name__ == "__main__":
    main()
```

La estructura de mi carpeta después de ejecutar el codigo de arriba (importante utilizar python 3.x):

![](https://i.imgur.com/WdJn7zT.png)


En caso de querer borrar la base de datos, llamamos a la función `rm_bd()` desde nuestra instancia.

De esta forma había quedado la estructura de mi carpeta:

![](https://i.imgur.com/rakR8iY.png)

Este sería el código:

[//]: #(![](https://i.imgur.com/eA94Ss4.png))
```python
import bd

def main():
    # Instanciamos la clase BD pasando el nombre de la carpeta la cual vamos a usar de base de datos
    test = bd.BD("bd_ejemplo")
    test.rm_bd() # Eliminamos la base de datos 

if __name__ == "__main__":
    main()
```

La carpeta después de llamar a la función:

![](https://i.imgur.com/wfBI9NS.png)


**IMPORTANTE**: En caso de borrar la base de datos, nuestro objeto, en este caso `test` queda inutilizable salvo que le asignes una nueva instancia de la clase BD.

Funciones
---
Una vez que tenemos nuestro objeto de la clase BD, podemos llamar a las siguientes funciones:
* `(void) add(dificultad,campo,contenido)`
* `(void) edit(nombre_archivo,nuevo_contenido)`
* `(void) rm(nombre_archivo)`
* `(void) move(nombre_archivo,nueva_dificultad,nuevo_campo,(opcional)contenido)`
* `(list) search((opcional)deficultad,(opcional)campo)`
* `(str) get(nombre_archivo)`
* `(tuple) rand(mismos argumentos que search())`

La mayoría de funciones devuelven una advertencia, haz print(...) para debugging.

Ten en cuenta que `nombre_archivo` es el nombre sin la extensión (tampoco hay que especificar la carpeta `bd_ejemplo/nombre_archivo`). La dificultad puede pasarse como texto o número

Voy a separar estas funciones en dos categorías:
* Manejo de problemas
* Filtros

Manejo de problemas
---
Estas funciones son aquellas que me permiten añadir,actualizar,borrar registros o problemas de nuestra base de datos, es decir, las primeras cuatro.

### 1. Add

En este caso voy a utilizar los siguientes parámetros:
`dificultad = 5` `campo = "geometría"` `contenido = "Enunciado ejemplo 1"`

De esta forma había quedado la estructura de mi base de datos (/bd_ejemplo):

![](https://i.imgur.com/yQaYlbC.png)

Este sería el código:

[//]:#(![](https://i.imgur.com/D9DrL9A.png))
```python
import bd

def main():
    # Instanciamos la clase BD pasando el nombre de la carpeta la cual vamos a usar de base de datos
    test = bd.BD("bd_ejemplo")
    test.add(5,"geometria","Enunciado ejemplo 1") # Agregamos el problema de geometria con el enunciado 'Enunciado ejemplo 1' de dificultad 5  

if __name__ == "__main__":
    main()
```

La estructura de la base de datos después:

![](https://i.imgur.com/kxQHZU8.png)


### 2. Edit

Ahora, supongamos que nos hemos equivocado, resulta que el enunciado era un problema de combinatoria de dificultad 2. La solución más simple es llamar a la función `edit()` para cambiar el contenido

Los parámetros a utilizar en este caso serían:
`nombre_archivo = 5geometria0` `nuevo_contenido = Ahora el problema es mas complejo`

Este era el contenido del problema:

![](https://i.imgur.com/0FV6SdZ.png)

Este sería el código:

[//]:#(![](https://i.imgur.com/IjezJqb.png))
```python
def main():
    # Instanciamos la clase BD pasando el nombre de la carpeta la cual vamos a usar de base de datos
    test = bd.BD("bd_ejemplo")
    test.edit("5geometria0","Ahora el problema es mas complejo") # Hemos cambiado el enunciado del problema '5geometria0'

if __name__ == "__main__":
    main()
```
El contenido del problema después:

![](https://i.imgur.com/3thROGk.png)


### 3. Move

Resulta que de resolver tantos problemas, nos hemos vuelto a confundir, y el enunciado era de un problema de combinatoria pero de dificultad 6 en vez de 2. Pero no pasa nada, porque podemos llamar a `move()` para cambiar el nombre

Los parámetros a utilizar en este caso serían:
`nombre_archivo = 5geometria0` `nueva_dificultad = 6` `nuevo_campo = "combinatoria"`

De esta forma había quedado la estructura de mi base de datos:

![](https://i.imgur.com/JTQcLd5.png)

Este sería el código:

[//]:#(![](https://i.imgur.com/AeYSwsA.png))
```python
def main():
    # Instanciamos la clase BD pasando el nombre de la carpeta la cual vamos a usar de base de datos
    test = bd.BD("bd_ejemplo")
    test.move("5geometria0",6,"combinatoria") # Cambiamos el nombre del problema de geometria con dificultad 5 e id 0 a '6combinatoria0'

if __name__ == "__main__":
    main()
```

La estructura de la base de datos después:

![](https://i.imgur.com/hQA0Qp6.png)


Quiero destacar que se podía haber utilizado `move()` con el parámetro opcional contenido y así haber hecho ambas modificaciones (paso 2 y 3) con una sola función.

### 4. Remove

Al final de tantos cambios nos hemos mareado y preferimos empezar de nuevo, en este caso podemos borrar el problema de nuestra base de datos con la función `rm()`.

Los parámetros a utilizar en este caso serían:
`nombre_archivo = "6combinatoria0"`

De esta forma había quedado la estructura de mi base de datos:

![](https://i.imgur.com/hQA0Qp6.png)

Este sería el código:

[//]:#(![](https://i.imgur.com/U6swpvE.png))
```python
def main():
    # Instanciamos la clase BD pasando el nombre de la carpeta la cual vamos a usar de base de datos
    test = bd.BD("bd_ejemplo")
    test.rm("6combinatoria0") # Borramos el problema '6combinatoria0'

if __name__ == "__main__":
    main()
```

La estructura de la base de datos después:

![](https://i.imgur.com/5trW5fM.png)


Estas son las funciones que podemos usar para manejar registros de los problemas en la base de datos. Ahora vamos a centrarnos en aquellas que nos ayudan a filtrar los problemas.

Filtros
---
Hay 3 funciones que podemos usar para filtrar en nuestra base de datos.

### 1. Search

Supongamos que queremos saber cuantos problemas de combinatoria hay en la base de datos. En este caso podemos llamar a `search()` y el tamaño de la lista que devuelva es el número de problemas que coinciden con los criterios.

Los parámetros a utilizar en este caso serían:
`campo = "combinatoria"`

Este sería el código:

[//]:#(![](https://i.imgur.com/04cMO9k.png))
```python
def main():
    # Instanciamos la clase BD pasando el nombre de la carpeta la cual vamos a usar de base de datos
    test = bd.BD("bd_ejemplo")
    print(test.search(6,"combinatoria")) # Devuelve el nombre sin extension de todos los problemas que coincidan con los criterios

if __name__ == "__main__":
    main()
```

Esta es la lista que devuelve la función:

![](https://i.imgur.com/QRaLfH0.png)


### 2. Get

Si queremos obtener el enunciado de un problema, podemos simplemente llamar a `get()`.

Los parámetros a utilizar en este caso serían:
`nombre_archivo = "6combinatoria0"`

Este sería el código:

[//]:#(![](https://i.imgur.com/ywSfwXX.png))
```python
def main():
    # Instanciamos la clase BD pasando el nombre de la carpeta la cual vamos a usar de base de datos
    test = bd.BD("bd_ejemplo")
    print(test.get("6combinatoria0")) # Devuelve el enunciado del problema

if __name__ == "__main__":
    main()
```

Este es el str que devuelve la función:

![](https://i.imgur.com/8p36bZ1.png)


### 3. Random

Ahora queremos seleccionar un problema aleatoriamente. Para ello llamamos a `rand()`. Los parametros son iguales que los de la función `search()`, es más, se hace una llamada interna a esta función.

Los parámetros a utilizar en este caso serían:
`dificultad = 6` `campo = "combinatoria"`

He creado otros 3 problemas de ejemplo para ver como funciona:

![](https://i.imgur.com/Bi7XxUy.png)

Este sería el código:

[//]:#(![](https://i.imgur.com/Z5VIPXd.png))
```python
def main():
    # Instanciamos la clase BD pasando el nombre de la carpeta la cual vamos a usar de base de datos
    test = bd.BD("bd_ejemplo")
    print(test.rand(6,"combinatoria")) # Obtenemos un problema aleatorio que cumpla con el criterio

if __name__ == "__main__":
    main()
```

Después de llamar a la función 4 veces, estos son los resultados:

![](https://i.imgur.com/jNUw7hK.png)

![](https://i.imgur.com/iInZu8a.png)

![](https://i.imgur.com/ItGOyKC.png)

![](https://i.imgur.com/gfTYa3L.png)
