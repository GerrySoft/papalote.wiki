Esta sección es quizás la más importante de todas. Hace uso de la librerí *sqlite3* (se puede apreciar en el código que es bastante corto y eficiente), y se conecta a la base de datos *papalote.db*. Es la sección encargada de manipular la bd, la batería de problemas, pudiendo agregar, editar, eliminar, y obtener.

La tabla que guarda los problemas se llama **bd**, siendo:
```sql
CREATE TABLE IF NOT EXISTS bd (id text, usuario text, fuente text, link text, solucion text, tex text)
/*5 columnas: ID (único), usuario, fuente, link, solucion, text*/
```
En general, en la bd, todas son opcionales salvo el campo (el id es combinación de campo y un número para hacerlo único) y el link, que es la imagen del problema. Esta sección tiene 3 archivos: **\_\_init\_\_.py, cmd.py, bd.py**.

# \_\_init\_\_.py
Este archivo inicia el paquete *bd*, y solo importa los otros dos archivos y llama al método *init()*, que crea la tabla si ésta no existe.

# bd.py
En este se hacen todas las consultas SQL, pero no hay nada de la API de discord.py, solo los métodos generales de la bd:

* __tablas(), init()__: inicializa la bd

* __get(campo="", estricto=False)__: obtiene todos los problemas, filtrándolos por campo, y solo devuelve uno si se quiere estricto. Esto es poque si hay los problemas `TDN1, TDN11, TDN14`, al poner `get("TDN1", False)` podría devolver cualquiera, pero con *estrcito=True* solo devolverá *TDN1*.

* __add(campo, link, user="", font="", solution="", tex="")__: añade un problema a la bd, dándole todos esos parámetros. Como se aprecia, _campo_ y _link_ son obligatorios. En el campo basta con poner **ALG**, y en ese mismo método detectará cual es el siguiente número de **ALG** para que ese ID sea único, por ejemplo, **ALG19**.

* __edit(_id, nuevo_campo="", nuevo_link="", nuevo_user="", nueva_fuente="", nueva_sol="", nuevo_tex="")__: Funciona igual que **add()**, pero se ha de pasar primero el *ID* del problema. Si no queremos cambiarlo de campo (para no cambiar se deja en blanco), no hara falta cambiar el ID. Sin embargo, si queremos cambiar de **TDN** a **ALG**, el ID debería cambiar, y entonces borra el **TDN** actual y llama a la función **add()** con el campo de **ALG**.

* __rm(nombre)__: elimina un problema dado el ID.

* __aleatorio(campo="", estricto=False, check_pdd=True)__: hace lo mismo que **get()**, pero escogiendo uno aleatorio de la lista que se devuelve. De hecho, hace uso de la función *get()*. El parámetro *check_pdd* es lo único que combina esta sección con la sección de **pdd**, que es para no poder obtener un problema que podría salir en el problema del día, para no practicarlo justo el día antes.

# cmd.py
Contiene la clase `Cog(bot)` para agregar luego al bot. Para ver sus métodos, puedes hacer *>man* para ver cómo funciona cada orden:
```python
# bot.py
import bd
...
bot.add_cog(bd.cmd.Cog(bot))
```