Esta sección tiene la función de asignar o quitar un rol cuando un usuario reacciona con un cierto *emoji* a un mensaje en concreto.

Se puede dividir en dos partes:
* Eventos (al reaccionar o quitar reacción) del bot
* Comandos del bot

## Funcionamiento
Las reacciones se guardan en un archivo *JSON*. Por ejemplo, si queremos reaccionar al mensaje *1234* con 👍 para el rol *Me gusta* y 👎 para el de *No me gusta*, el archivo **react/reactions.json** quedaría así:
```json
{
    "1234": {
        "👍": "Me gusta",
        "👎": "No me gusta"
    },
    "msg2_ID": "..."
}
```
Hay roles que solo se quiere que se asignen pero no que se quiten, y entonces el evento para *quitar* el rol comprueba que el "emoji" (entrada del diccionario) **add_only** no esté en el ID del mensaje.

Entonces, cuando se dé lugar una reacción, el bot comprobará si el ID del mensaje está registrado, y entonces verá si es emoji que ha pulsado tiene un rol, que se lo asignará o se lo quitará.

## Eventos
Hay dos, `async def on_react()` y `async def on_anti_react()`; los encargados de otorgar o quitar los roles. Para que sean llamados, en el archivo `bot.py` se han llamado a estos métodos de la siguiente manera:
```python3
# bot.py
import react
...
@bot.event
async def on_raw_reaction_add(payload):
    user = discord.utils.get(bot.get_all_members(), id=payload.user_id)
    await react.on_react(user, payload, bot)  # llamamos al evento para agregar rol


@bot.event
async def on_raw_reaction_remove(payload):
    guild = await bot.fetch_guild(payload.guild_id)
    user = await guild.fetch_member(payload.user_id)
    await react.on_anti_react(user, payload, bot)  # llamamos al que quita el rol
```
## Comandos
Hay varios comandos para manejar las reacciones (ver `>man react`):
* **react-add**: añade un mensaje (ID) con varios emojis y reacciones (también se especifíca el *add_only*). Si el mensaje ya estaba registrado en el *JSON*, se reseteará por los nuevos emojis.
* **react-append**: Lo mismo que *react-add*, pero si ya existía no borrará y reemplazará las reacciones sinó que se añadirán.
* **react-rm**: Borra IDs para que no se usen más las reacciones en esos mensajes.
* **react-list**: Muestra las reacciones de cada mensaje