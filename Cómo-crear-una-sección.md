Vamos a hacerlo con un ejemplo para que sea más cómodo. Pongamos que queremos una sección para que cuando le digamos `>hola`, nos conteste un mensaje de bienvenida como *hola, Buenos días, ...*. Esta sección se llamará **saludo**

## Primeros pasos (configuración de *Papalote TESTS*)
* Clonar este repositorio.
* Crear un archivo **secrets.py** con el siguiente contenido:
```python
TOKEN = "token del bot de pruebas"
```
Por convenio, usad el bot de **Papalote TESTS**, que usará el prefijo '*%*', ya que el bot en producción usa el prefijo '*>*'. Así que en el archivo *bot.py*, hay que reemplazar
```python
prefix = ">"
```
por (se encuentra debajo de los *import*)
```python
prefix = "%"
```
## Creación de la sección
* Crear la carpeta **saludo** con al menos el archivo *\_\_init\_\_.py*, para inicializar el paquete.
* Dentro de la carpeta, si la sección es corta, se puede poner todo en un mismo archivo. Si no, separaremos los comandos del bot con las demás funciones.
#### Ejemplo
```python
# saludo/__init__.py

import random

SALUDOS = ["Hola", "Buenos días", "que te den", "..."]

def saludar(saludo=""):
    return saludo if saludo else random.choice(SALUDOS)

```
```python
# saludo/cmd.py

import saludo
from discord.ext import commands

class Cog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command()
    async def hola(self, ctx, *args):
        # args es una lista con los argumentos
        await ctx.send(saludo.saludar(args[0] if args else ""))
```
#### Agregar los comandos al bot
La clase *commands.Cog(bot)* nos permite agregar comandos a *discord* sin necesidad de estar en el archivo principal. Luego, en el archivo principal del bot, *bot.py*,
hay que poner:
```python
import saludo

"""iniciamos el bot"""
prefix = ">"
intents = discord.Intents.all()
bot = commands.Bot(command_prefix=prefix, intents=intents)

# ...

"""añadimos los comandos"""
bot.add_cog(bd.cmd.Cog(bot))
bot.add_cog(pdd.Cog(bot))
# ...
bot.add_cog(saludo.cmd.Cog(bot))  # agregamos los comandos en la clase que hicimos
```
# Eventos del bot
Si, aparte de poner nuevos comandos, la sección necesita comprobar reacciones u otros eventos del bot, se agregan los eventos en `bot.py`, y allí se llama a las funciones necesarias. Si *saludo* tuviera una funcion `async def reaccionar()`, podríamos tener
```python
# bot.py
# ...
@bot.event
async def on_raw_reaction_add(payload):
    user = discord.utils.get(bot.get_all_members(), id=payload.user_id)
    await saludo.reaccionar(user, payload, bot)
```
Mirando el código del BOT encontraréis muchos más ejemplos:
* **PDD** crea una tarea que se repite siempre para comprobar si son las 00:00
* **react** hace uso de los eventos para controlar las reacciones

## NOTA
Es importante seguir estos criterios para mantener un mismo formato, un formato que es muy fácil de mantener y de escalar, puesto que el bot está dividido por secciones y en el archivo principal solo se llama a los eventos de las secciones. Ojo con mezclar secciones! A veces es necesario, pues **bd** es muy importante y se mezcla con **pdd**, pero hay que llevar cuidado con los métodos