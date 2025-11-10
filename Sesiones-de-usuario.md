La plataforma ya utiliza PostgreSQL para guardar las sesiones de usuario, pero algunos usuarios son más frecuentes que otros y tener que acceder a una tabla con todos los usuarios cada vez que deseemos la información de un usuario puede ralentizar bastante al sistema, por eso utilizamos Redis, porque debido a su ejecución sobre la RAM da una mejora enorme en velocidad y porque podemos cargar solo a los usuarios que hayan iniciado sesion, por lo que el tamaño de la base de datos de Redis es <= PostgreSQL.

A las sesiones le hemos puesto un plazo de expiración de 24 horas, para que no permanezcan mucho tiempo en memoria y a parte, hemos añadido un atributo que no tiene PostgreSQL, **"predicciones_hoy"** que utilizamos para contar el numero de apuestas realizadas por el jugador y junto con el limite de 24 horas, nos permite cumplir el requisito de 10 apuestas por día de forma sencilla

Para utilizarla en Django se puede usar esto:

``` python
from sportpredict.db.redis import session_manager # para importar la clase encargada de administrar Redis

session_key = session_manager.create_user_session(user)
# Devuelve la clave de ese usuario en Redis, necesaria para obtener el valor

session_data = session_manager.get_user_session(user_id)
# Devuelve los valores de ese usuario en Redis

session_data = session_manager.refresh_session(user)
# Actualiza la información del usuario para Redis
# Por tanto cada modificación de datos usuarios en PostgreSQL debe ejecutar esta función para actualizar los cambios

new_value = session_manager.increment_predictions_today(user_id)
# Incrementa en 1 el contador de predicciones

### user es una instancia de usuario ya existente en PostgreSQL ###
```

**session_key** y **sessions_data** serán los nombres para referirnos a la clave y el valor respectivamente

## Uso en Django

Redis es una caché, por lo que debemos reducir el acceso de datos a PostgreSQL

Por ello utilizamos **user_id** en las funciones que lo permiten, porque si usaramos user, tendríamos que acceder a PostgreSQL para obtener los datos, por lo que no obtendríamos mejora al usar Redis

Sin embargo, debemos evitar el uso de usuario.id, porque esto es realizar una consulta a PostgreSQL, por lo que las opciones a realizar entre backend y frontend sería una forma de almacenar en un sitio a parte ese id para así evitar el uso de PostgreSQL

Luego por otra parte, las funciones que usan **user**, es que lo necesitan usar, para la de creación de usuario no hay problema, ya que esta se ejecutará solo cuando el cliente inicie sesión en la plataforma, pero la función refresh que es para actualizar datos hay que controlarla, la mejor opción sería una actualización asincrona, es decir, cada vez que el usuario haga una acción que lleve a una modificación en PostgreSQL, ejecutar refresh, pero que el cliente no tenga la posiblidad de spamear el refresh, por lo que el backend no puede crear una API para esta función, para así evitar posibles problemas.