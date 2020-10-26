Esta sección no es importante, pero es imprescindible. Solo contiene un archivo, pues es bastante corta. Se trata de los manuales.

### Propiedades de los manuales
* Puede haber manuales dentro de manuales (man > pdd > add), para cada sección o incluso subsección
* si el manual que queremos contiene más entradas del manual, solo mostraremos las entradas y lo haremos con un embed de color verde. En caso contrario, en rojo y muestra el manual.

Cuando se hacen cambios en el bot, hay un comando `>man` que es una guía para saber cómo funciona. Así pues, esta sección se divide en lo siguiente:

* **get_man(manual: list, tuple)**: obtiene una entrada del manual, por ejemplo, `get_man(["pdd", "add"])` obtiene el manual de `pdd-add`.

* **Cog(bot) -> man**: es el comando para mostrar los embeds con los manuales de discord.

* **MANUALES**: Es un diccionario con las entradas del manual. Cada sección es otro diccionario con las entradas; y cada entrada es una lista de dos elementos: el primero es la descripción del embed y el segundo es otro diccionario con cada apartado del manual, por ejemplo, *uso*, *sintaxis*, *ejemplo*, ...