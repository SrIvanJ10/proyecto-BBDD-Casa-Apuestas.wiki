En esta sección se muestra un resumen de los contenedores utilizados para el proyecto.

# Ejecutar contenedores:

Para iniciar los contenedores en linux deberás tener instalado docker-compose ir al directorio del proyecto y ejecutar este comando:

``` bash
cd /ruta/proyecto

docker-compose up -d
```

para parar los contenedores:

``` bash
docker-compose down
```

para ver el estado de los contenedores

``` bash
docker-compose ps

#o

docker ps
```

Para reconstruir contenedores y asegurarse de que se detecten todos los nuevos cambios:
``` bash
docker-compose down
docker-compose up -d --build
```

si no te funciona prueba con ``` sudo ```.

# Contenedores:

- Redis - Puerto: 6379

- MongoDB - Puerto: 27017

- Neo4j - Puerto: 7474
> - [Neo4j browser](http://localhost:7474)

- PostgreSQL - Puerto: 5432
``` yml
POSTGRES_DB: sportpredict # nombre de la base de datos
POSTGRES_USER: sportpredict_user # usuario
POSTGRES_PASSWORD: DiosBendito # contraseña
```

- Django - Puerto: 8000
> - [Página administración](http://localhost:8000/admin)
> > - **usuario:** admin
> > - **contraseña:** PorElPadreElHijoYElEspirituSanto

- React - Puerto: 3000
> - [Página principal](http://localhost:3000)