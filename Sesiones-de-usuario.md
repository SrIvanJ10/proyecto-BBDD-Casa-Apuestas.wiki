La plataforma ya utiliza PostgreSQL para guardar las sesiones de usuario, pero algunos usuarios son más frecuentes que otros y tener que acceder a una tabla con todos los usuarios cada vez que deseemos la información de un usuario puede ralentizar bastante al sistema, por eso utilizamos Redis, porque debido a su ejecución sobre la RAM da una mejora enorme en velocidad y porque podemos cargar solo a los usuarios que hayan iniciado sesion, por lo que el tamaño de la base de datos de Redis es <= PostgreSQL.

A las sesiones le hemos puesto un plazo de expiración de 24 horas, para que no permanezcan mucho tiempo en memoria y a parte, hemos añadido un atributo que no tiene PostgreSQL, **"predicciones_hoy"** que utilizamos para contar el numero de apuestas realizadas por el jugador y junto con el limite de 24 horas, nos permite cumplir el requisito de 10 apuestas por día de forma sencilla

Para utilizarla en Django se puede usar esto:

``` python
from sportpredict.db.redis import session_manager # para importar la clase encargada de administrar Redis

session_key = session_manager.create_user_session(user)
# user es una instancia de usuario ya existente en PostgreSQL
# Devuelve la clave de ese usuario en Redis, necesaria para obtener el valor

session_data = session_manager.get_user_session(user_id)
# user_id es la clave de un usuario en Redis, obtenida al usar la función ceate_user_session

session_data = session_manager.refresh_session(user)
# user es una instancia de usuario ya existente en PostgreSQL
# Actualiza la información del usuario para Redis
# Por tanto cada modificación de datos usuarios en PostgreSQL debe ejecutar esta función para actualizar los cambios

new_value = session_manager.increment_predictions_today(user_id)
# Incrementa en 1 el contador de predicciones
```

**session_key** y **sessions_data** serán los nombres para referirnos a la clave y el valor respectivamente