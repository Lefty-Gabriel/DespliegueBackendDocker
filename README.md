# Despliegue local de una API de estudiantes con Docker Compose

**Semana 8 · Gabriel Campoverde · 14 de diciembre de 2026**  
Duración aproximada según las capturas de la sesión: 2 horas y 14 minutos.

La API permitió registrar dos estudiantes, consultar ambos, actualizar la edad del primero y eliminar el segundo. Tras recrear los tres contenedores, PostgreSQL devolvió exactamente la misma fila que antes de detenerlos. La imagen optimizada ocupó **337 MB**, frente a los **1,65 GB** de la convencional.

## Objetivos y fundamentos

El objetivo fue automatizar el despliegue de un backend con PostgreSQL y pgAdmin, comprobar las cuatro operaciones CRUD y medir el tamaño de dos versiones de la imagen.

Una imagen contiene los archivos necesarios para ejecutar la aplicación. Compose define cómo iniciar los contenedores, conectarlos a una red y montar los volúmenes. Esta separación permitió sustituir el contenedor de PostgreSQL y volver a usar el directorio de datos. Para comprobarlo se compararon dos consultas SQL y una respuesta HTTP.

**Conocimientos previos.** Comandos de PowerShell, consultas SQL, peticiones HTTP y manejo básico de contenedores.  
**Equipo y materiales.** PC con Windows, Docker Desktop, Visual Studio Code, navegador, Node.js, npm y conexión a Internet para descargar imágenes y dependencias.

| Servicio | Contenedor | Acceso desde Windows | Destino en la red de Compose |
|---|---|---|---|
| API Express | `backend_api` | [localhost:3001](http://localhost:3001) | `backend:3000` |
| PostgreSQL 16 | `postgres_db` | `127.0.0.1:15432` | `postgres:5432` |
| pgAdmin 4 | `pgadmin_panel` | [localhost:5050](http://localhost:5050) | `pgadmin:80` |

## 1. Preparación del proyecto

Se verificaron Docker 28.3.2, Compose 2.38.2, Node.js 24.14.1 y npm 11.21.1. En la carpeta `backend-docker` se inicializó el proyecto y se instalaron Express para las rutas, pg para PostgreSQL, dotenv para las variables y cors para las solicitudes entre orígenes.

```powershell
docker --version
docker compose version
node -v
npm -v
docker ps
npm init -y
npm install express pg dotenv cors
```

![Entorno de trabajo y respuesta del motor de Docker](capturas/01.png)

*Figura 1. Entorno de trabajo y respuesta del motor de Docker.*

![Inicialización de Node.js e instalación de 82 paquetes](capturas/02.png)

*Figura 2. Inicialización de Node.js e instalación de 82 paquetes.*

![Organización de la aplicación, el script SQL y los archivos de Docker](capturas/03.png)

*Figura 3. Organización de la aplicación, el script SQL y los archivos de Docker.*


Se reservaron las contraseñas para `.env`. La plantilla `.env.example` conserva los nombres de las variables y deja vacíos los campos de contraseña. Para repetir el despliegue en una copia nueva se debe crear `.env` a partir de la plantilla y completar ambas claves. El archivo local se excluyó de Git y del contexto de construcción.

![Plantilla de variables sin contraseñas](capturas/04.png)

*Figura 4. Plantilla de variables sin contraseñas.*

![Exclusiones de Docker y Git](capturas/05.png)

*Figura 5. Exclusiones de Docker y Git.*


## 2. PostgreSQL y pgAdmin

El script `database/init.sql` definió siete columnas. La clave primaria identifica cada estudiante, la restricción UNIQUE evita correos repetidos y CHECK exige una edad positiva. El script se montó en modo de solo lectura en `/docker-entrypoint-initdb.d/init.sql` para la inicialización del volumen vacío.

![Definición de la tabla estudiantes](capturas/06.png)

*Figura 6. Definición de la tabla estudiantes.*

![Primera configuración de Compose, antes del cambio de puerto](capturas/07.png)

*Figura 7. Primera configuración de Compose, antes del cambio de puerto.*


### Incidencia al publicar el puerto

Windows rechazó la publicación de `127.0.0.1:5432`. Se cambió el mapeo a `127.0.0.1:15432:5432`. La causa exacta del bloqueo quedó sin determinar. Dentro de la red, pgAdmin y el backend continuaron usando `postgres:5432`. Para la API se eligió el puerto externo 3001 porque otra aplicación ya usaba el 3000.

```powershell
docker compose config --quiet
docker compose up -d
docker compose ps
docker volume ls --filter name=backend-docker
docker volume inspect backend-docker_postgres_data
docker network inspect backend-docker_backend_network
```

![PostgreSQL saludable y arranque de pgAdmin](capturas/08.png)

*Figura 8. PostgreSQL saludable y arranque de pgAdmin.*

![Puertos publicados después del ajuste](capturas/09.png)

*Figura 9. Puertos publicados después del ajuste.*

![Volúmenes de datos y ruta de montaje de PostgreSQL](capturas/10.png)

*Figura 10. Volúmenes de datos y ruta de montaje de PostgreSQL.*

![PostgreSQL y pgAdmin conectados a la misma red](capturas/11.png)

*Figura 11. PostgreSQL y pgAdmin conectados a la misma red.*


Se registró el servidor en pgAdmin con el usuario `admin`, la base `estudiantes_db` y el nombre de servicio `postgres`. Las IP observadas eran 172.23.0.2 y 172.23.0.3. Usar el nombre del servicio permite mantener la conexión si Compose asigna otras IP al recrear los contenedores [2].

![Inicio de sesión en pgAdmin](capturas/12.png)

*Figura 12. Inicio de sesión en pgAdmin.*

![Parámetros de conexión al servidor](capturas/13.png)

*Figura 13. Parámetros de conexión al servidor.*

![Siete columnas disponibles en el esquema public](capturas/14.png)

*Figura 14. Siete columnas disponibles en el esquema public.*


## 3. Implementación del backend

En `src/db.js` se creó un conjunto de conexiones reutilizables mediante `Pool`. El servidor ejecuta `SELECT 1` antes de escuchar peticiones. Las rutas usan parámetros SQL como `$1` para separar los valores del texto de la consulta. La aplicación comprueba los campos obligatorios y devuelve un error 409 si el correo ya existe.

![Conexión a PostgreSQL mediante variables de entorno](capturas/15.png)

*Figura 15. Conexión a PostgreSQL mediante variables de entorno.*

![Configuración de Express y validación de datos](capturas/16.png)

*Figura 16. Configuración de Express y validación de datos.*


<details>
<summary>Código de las operaciones CRUD y manejo de errores</summary>

![Inserción con devolución del registro creado](capturas/17.png)

*Figura 17. Inserción con devolución del registro creado.*

![Consulta ordenada por identificador](capturas/18.png)

*Figura 18. Consulta ordenada por identificador.*

![Actualización de un estudiante por ID](capturas/19.png)

*Figura 19. Actualización de un estudiante por ID.*

![Eliminación con devolución de la fila afectada](capturas/20.png)

*Figura 20. Eliminación con devolución de la fila afectada.*

![Manejo de errores y arranque del servidor](capturas/21.png)

*Figura 21. Manejo de errores y arranque del servidor.*


</details>

```powershell
npm pkg set main="src/index.js"
npm pkg set scripts.start="node src/index.js"
node --check src/db.js
node --check src/index.js
npm pkg get main scripts.start dependencies
```

![Comprobación de sintaxis y dependencias](capturas/22.png)

*Figura 22. Comprobación de sintaxis y dependencias.*


## 4. Construcción y comparación de imágenes

Cada instrucción `FROM` inicia una etapa. En el Dockerfile optimizado, la etapa `builder` ejecutó `npm ci --omit=dev` sobre Node 24 Bookworm. La etapa final partió de Bookworm Slim y recibió `node_modules` mediante `COPY --from=builder`. Así se evitó trasladar la caché de instalación y las demás herramientas de la primera etapa [1]. En ambas imágenes se ejecutó la aplicación con el usuario `node`.

```powershell
docker build -f Dockerfile.simple -t backend-estudiantes:simple .
docker build -t backend-estudiantes:multistage .
docker images backend-estudiantes
```

![Dockerfile de una etapa](capturas/23.png)

*Figura 23. Dockerfile de una etapa.*

![Descarga de las capas de la imagen convencional](capturas/24.png)

*Figura 24. Descarga de las capas de la imagen convencional.*

![Finalización de la construcción convencional](capturas/25.png)

*Figura 25. Finalización de la construcción convencional.*

![Dockerfile con las etapas builder y production](capturas/26.png)

*Figura 26. Dockerfile con las etapas builder y production.*

![Construcción de la versión optimizada](capturas/27.png)

*Figura 27. Construcción de la versión optimizada.*

![Tamaños informados por Docker para las dos etiquetas](capturas/28.png)

*Figura 28. Tamaños informados por Docker para las dos etiquetas.*


| Versión | Base de ejecución | Tamaño aproximado |
|---|---|---:|
| simple | node:24-bookworm | 1.650 MB |
| multistage | node:24-bookworm-slim | 337 MB |
| Diferencia | | **1.313 MB** |

Con la equivalencia decimal de 1 GB = 1.000 MB, la reducción estimada fue **(1.650 − 337) / 1.650 × 100 = 79,58 %**. La medición combina el cambio de base y la separación de etapas. Para medir el efecto exclusivo de las etapas habría que repetir la comparación con la misma base final. Los tamaños mostrados están redondeados y las capas compartidas afectan al espacio real en disco.

## 5. Despliegue automatizado

El servicio backend se incorporó a `backend_network`. Compose esperó a que `pg_isready` indicara que PostgreSQL aceptaba conexiones. El backend recibió las variables de conexión en tiempo de ejecución.

```powershell
docker compose up -d --build
docker compose ps
docker compose logs backend
```

![Servicio backend con el puerto local 3001](capturas/29.png)

*Figura 29. Servicio backend con el puerto local 3001.*

![Construcción con capas reutilizadas y arranque de los servicios](capturas/30.png)

*Figura 30. Construcción con capas reutilizadas y arranque de los servicios.*

![Los tres contenedores en ejecución](capturas/31.png)

*Figura 31. Los tres contenedores en ejecución.*

![Conexión exitosa a PostgreSQL y escucha en el puerto interno 3000](capturas/32.png)

*Figura 32. Conexión exitosa a PostgreSQL y escucha en el puerto interno 3000.*

![Respuesta de la ruta principal](capturas/33.png)

*Figura 33. Respuesta de la ruta principal.*

![Lista de estudiantes antes de insertar registros](capturas/34.png)

*Figura 34. Lista de estudiantes antes de insertar registros.*


## 6. Pruebas CRUD desde PowerShell

Se empleó `Invoke-RestMethod` para enviar JSON a la API. Esta secuencia reproduce la prueba sobre una tabla vacía y utiliza los identificadores devueltos por el servidor. Ejecutarla de nuevo con los mismos correos puede producir un conflicto de unicidad.

```powershell
$url = 'http://localhost:3001/estudiantes'
$tipo = 'application/json'
$a = @{nombre='Gabriel'; apellido='Campoverde'; edad=22; correo='gabriel@example.com'; carrera='Desarrollo de Software'}
$b = @{nombre='Carlos'; apellido='Perez'; edad=24; correo='carlos@example.com'; carrera='Redes y Telecomunicaciones'}
$registro = Invoke-RestMethod -Uri $url -Method Post -ContentType $tipo -Body ($a | ConvertTo-Json)
$registro2 = Invoke-RestMethod -Uri $url -Method Post -ContentType $tipo -Body ($b | ConvertTo-Json)
Invoke-RestMethod -Uri $url -Method Get | Format-Table -AutoSize
```

![Primer registro con ID 1 y edad de 22 años](capturas/35.png)

*Figura 35. Primer registro con ID 1 y edad de 22 años.*

![Segundo registro con ID 2](capturas/36.png)

*Figura 36. Segundo registro con ID 2.*

![Consulta GET con ambos estudiantes](capturas/37.png)

*Figura 37. Consulta GET con ambos estudiantes.*

![Comprobación de las dos filas desde pgAdmin](capturas/38.png)

*Figura 38. Comprobación de las dos filas desde pgAdmin.*


Se actualizó la edad del primer estudiante y se eliminó el segundo. El método PUT recibió todos los campos del estudiante y DELETE identificó la fila por su ID.

```powershell
$a.edad = 23
Invoke-RestMethod -Uri "$url/$($registro.id)" -Method Put -ContentType $tipo -Body ($a | ConvertTo-Json)
Invoke-RestMethod -Uri "$url/$($registro2.id)" -Method Delete | ConvertTo-Json
```

![PUT devuelve la edad actualizada a 23 años](capturas/39.png)

*Figura 39. PUT devuelve la edad actualizada a 23 años.*

![DELETE confirma la eliminación del estudiante con ID 2](capturas/40.png)

*Figura 40. DELETE confirma la eliminación del estudiante con ID 2.*

![pgAdmin muestra una sola fila después de los cambios](capturas/41.png)

*Figura 41. pgAdmin muestra una sola fila después de los cambios.*


## 7. Prueba de persistencia

Se tomó una consulta de referencia, se retiraron los contenedores y la red con `docker compose down` y se verificó la existencia de los volúmenes. Se omitió la opción `-v` porque eliminaría los volúmenes declarados en Compose [3]. Después se recrearon los servicios y se repitió la consulta sin insertar registros.

```powershell
docker compose exec postgres psql -U admin -d estudiantes_db -c "SELECT * FROM estudiantes;"
docker compose down
docker compose ps -a
docker volume ls --filter name=backend-docker
docker compose up -d
docker compose ps
docker compose exec postgres psql -U admin -d estudiantes_db -c "SELECT * FROM estudiantes;"
```

| Comprobación | Antes | Después |
|---|---|---|
| Filas | 1 | 1 |
| ID y edad | 1 · 23 años | 1 · 23 años |
| Fecha de registro en PostgreSQL | 2026-12-15 01:52:56.506803 | 2026-12-15 01:52:56.506803 |

![Consulta SQL antes de retirar los contenedores](capturas/42.png)

*Figura 42. Consulta SQL antes de retirar los contenedores.*

![Eliminación de los tres contenedores y de la red](capturas/43.png)

*Figura 43. Eliminación de los tres contenedores y de la red.*

![Los volúmenes de PostgreSQL y pgAdmin permanecen disponibles](capturas/44.png)

*Figura 44. Los volúmenes de PostgreSQL y pgAdmin permanecen disponibles.*

![Recreación de los servicios y comprobación del estado](capturas/45.png)

*Figura 45. Recreación de los servicios y comprobación del estado.*

![Consulta SQL posterior con la misma fecha de registro](capturas/46.png)

*Figura 46. Consulta SQL posterior con la misma fecha de registro.*

![Respuesta de GET /estudiantes tras la recreación](capturas/47.png)

*Figura 47. Respuesta de GET /estudiantes tras la recreación.*


## Conclusiones y recomendaciones

La coincidencia del identificador, la edad modificada y la fecha de registro demuestra que PostgreSQL conservó la fila original. El segundo estudiante siguió ausente, lo que también confirma que se conservó la eliminación. La respuesta del navegador verificó que la API recuperó el acceso a esos datos.

La separación entre puertos internos y externos permitió resolver el conflicto de Windows sin modificar la conexión entre servicios. Para repetir el despliegue conviene revisar los puertos disponibles, mantener las credenciales fuera del repositorio y realizar copias de seguridad independientes del volumen. La versión optimizada fue la utilizada en el despliegue final.

## Referencias

1. Docker. [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/).
2. Docker. [Networking in Compose](https://docs.docker.com/compose/how-tos/networking/).
3. Docker. [docker compose down](https://docs.docker.com/reference/cli/docker/compose/down/).

