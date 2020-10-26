Esta sección es la encargada del "**PROBLEMA DEL DÍA**" (de ahora en adelante *pdd*). Hace uso de la librerí sqlite3, y se conecta a la base de datos papalote.db.

La tabla que guarda los futuros pdd se llama *pdd*
```sql
CREATE TABLE IF NOT EXISTS pdd (id text, dificultad text, fecha text)
/*3 columnas: id, dificultad (f|m|d), fecha*/
```

### Detalles del funcionamiento:
* Solo se agrega el ID del problema de la BD. Si se cambia o elimina el id de la BD, no cambiará la PDD, por lo que se tendrá que actualizar
* Se asigna una dificultad, pero en la bd no. El campo de dificultad será solo **f** para fácil, **m** para intermedio y **d** para difícil.
* A priori la fecha se deja en blanco, pero cuando un problema es seleccionado *pdd*, se le asigna la fecha del día en qué salió.
* A la hora de seleccionar el problema, se tienen en cuenta estos detalles:
   * que el problema no haya salido (revisa los que no tengan *fecha*)
   * que la dificultad y el campo no se repita con los pdd de los **2** días anteriores

La última condición no siempre se cumple, así que va revisando todas las opciones. Si no puede alternar campo y dificultad para los 2 dias anteriores, mirará solo 1 opción para 1 día y la otra para 2; y si no solo revisará el día anterior. Si aún así no hay problemas, coge uno que quede aunque repita deificultad. Y si no quedarán, recurriría a uno que ya salió

En general, en la bd, todas son opcionales salvo el campo (el id es combinación de campo y un número para hacerlo único) y el link, que es la imagen del problema. Esta sección tiene 3 archivos: **\_\_init\_\_.py, cmd.py, pdd.py.**

# pdd.py
Contiene los métodos generales para manipular la tabla más el método *tarea_diaria()*, el método más largo del archivo, que es el que determina el próximo PDD.

* **_\_init.py\_\_, tablas(), get(...)**: lo mismo que en **BD**
* **add(ids: list, dificultad)**: agrega (o actualiza) una serie de problemas con la misma dificultad (si ya existe un problema, se actualizará, borrando la fecha y asignando la nueva dificultad.

* **rm(ids: list)**: elimina unos pdd dados unos ID.

* **aleatorio(...)**: (por ahora no está en uso, pero escoge uno aleatorio

* **tarea_diaria()**. Procesa el siguiente PDD, procurando no coincidir en campo i/o dificultad con los dos días anteriores

# cmd.py
Contiene los comandos de discord.py (ver `>man pdd`) para ver cómo funcionan, además de los siguientes métodos:
* **tarea(bot)**: es la función que se ejecutará en bucle (tarea) que asigna una tarea cada día a las 00:00, y cuando sea esa hora llama al método PDD
* **PDD()**: obtiene el siguiente PDD, dándole un formato en `show_problem(...)` y lo asigna a la variable *pdd_problema* del archivo *variables.py*, donde se ponen variables globales.