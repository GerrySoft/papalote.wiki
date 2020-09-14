# bd.py
Este archivo contiene la Clase _BD_, para manejar una base de datos con archivos .tex.
El funcionamento es el siguiente:
* Crea una carpeta con el nombre de la bd
* Guarda los problemas por dificultad y campo, con el formato {_dif_}{_campo_{_id_}.tex. El _id_ es para que no haya conflictos en caso de haber más de un problema con el mismo campo y dificultad
* Podrá poner listas de problemas con el archivo _listas.json_, pero eso ya lo hace el archivo _lista.py_, aunque la clase **BD** tiene un objeto **self.lista**, instancia de la clase _lista_ en _lista.py_

## Métodos
**NOTA:** para todos los métodos que haya que poner el nombre del archivo, solo se pondra el nombre sin la ruta y sin extensión.

* **add**(dificultad, campo, contenido): Esta función agrega un problema a la db, dado su _campo_, _dificultad_ y su _contenido_, guardándose en un archivo .tex con el formato citado anteriormente

* **edit**(nombre_archivo, nuevo_contenido): Cambia el contenido del archivo {_nombre\_archivo_.tex} al _nuevo\_contenido_.

* **rm**(nombres_archivo): Elimina los archivos pasados a la lsita _nombres\_archivo_. También se puede pasar un solo archivo en formato _str_ en vez de _list_.

* **move**(nombre_archivo, nueva_dificultad, nuevo_campo, nuevo_contenido=None): Esta función permite cambiar de dificultad, campo y contenido (opcional) un archivo. Tal archivo cambiará de nombre de acuerdo con el formato

### Acciones directas a la bd
* **\_\_init\_\_**(nombre): Crea la base de datos (la carpeta y el objeto self.lista)

### Métodos para obtener problemas
* **search**(dificultad="", campo="") -> _list_: Filtra los problemas en base a una dificultad y un campo (son opcionales) y devuelve una lista con todos los problemas filtrados.

* **get**(nombre\_archivo) -> _str_: Obtiene el contenido (tex) del problema

* **rand**(dificultad="", campo="") -> _tuple_: Lo mismo que _search(...)_, pero de la lista devuelta escoge uno aleatoriamente y devuelve una tuple con el nombre del archivo y su contenido

## EJEMPLOS
(Por hacer)