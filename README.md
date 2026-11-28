# AutoReel

AutoReel es una plataforma web que convierte las fotos de los productos de un negocio pequeño en un **Reel de 15 segundos hecho con IA**, listo para descargar y subir a Instagram. El negocio no necesita saber de marketing ni de edición: responde un chat corto y la plataforma arma el video.

El MVP (producto mínimo viable: la primera versión que resuelve el problema central) atiende un solo nicho: **pastelerías y postres**. Un administrador crea cada negocio, le asigna un plan y controla sus pagos.

```text
Fotos de los productos ─► Chat de 1 minuto ─► Propuesta editable ─► La IA crea el video ─► Revisar y aprobar ─► Descargar el MP4
                                                    │
                     Gemini escribe el guion ◄──────┘──► Veo anima cada foto ──► FFmpeg une los clips, los textos, la música y el cierre
```

> **Estado (2026-11-28):** fases 1 a 5, 7 y 8 terminadas. La publicación directa en Instagram (fase 6) quedó fuera del MVP (ADR 0026): el negocio descarga el MP4 y lo sube él mismo. El despliegue en AWS se usó para la demostración y ya se retiró; hoy AutoReel se ejecuta **en local** siguiendo esta guía. Historial en [`CHANGELOG.md`](CHANGELOG.md).

## Contenido

- [Funcionalidades principales](#funcionalidades-principales)
- [Tecnologías](#tecnologías)
- [Instalar y ejecutar en tu PC (Windows)](#instalar-y-ejecutar-en-tu-pc-windows)
- [Problemas frecuentes](#problemas-frecuentes)
- [Pruebas y calidad](#pruebas-y-calidad)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Documentación](#documentación)
- [Glosario mínimo](#glosario-mínimo)

## Funcionalidades principales

**Para el negocio (pastelería):**

- **Bienvenida y perfil:** logo, colores, estilo y datos del negocio (especialidad, público, ubicación, canales de venta, horario).
- **Catálogo:** productos con nombre, descripción y una foto, con una guía para tomarla bien.
- **Chat del video del día:** preguntas con botones o texto libre (qué producto, su precio, con qué frase presentarlo, etc.).
- **Propuesta editable (storyboard, la vista previa del video por partes):** la IA propone el guion; el negocio cambia los textos, el precio y lo que no quiere que aparezca.
- **Creación con IA:** dos tomas animadas a partir de la foto, más un cierre con el logo; se puede salir y la app avisa cuando el video está listo.
- **Revisión:** regenerar un momento del video (hasta 3 veces en el plan Lite), corregir textos, aprobar y **descargar el MP4** de 15 segundos.
- **Mis videos:** historial de todos los videos.

**Para el administrador:**

- **Negocios:** crear negocios (con contraseña temporal), ver su estado y "Entrar como el negocio".
- **Pagos:** registrar pagos con comprobante opcional; la fecha del próximo pago avanza un mes. Campana de notificaciones (pagos por vencer, pedidos de nueva contraseña).
- **Planes y beneficios:** cambiar el plan de un negocio y otorgar beneficios por cantidad de usos.
- **Costos de IA:** costo por negocio y por mes, con gráfico por día.
- **Ajustes:** claves de los proveedores de IA, modelos de IA (con "Probar conexión") y planes, todo sin programar.

Detalle completo en [`docs/funcionalidades.md`](docs/funcionalidades.md).

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Java 21, Spring Boot 4.1 (Web MVC, Security, Data JPA, Validation, Actuator), Flyway, springdoc-openapi (Swagger) |
| Base de datos | PostgreSQL 17 (en Docker) |
| Archivos | SeaweedFS en local, compatible con Amazon S3 (AWS SDK for Java v2) |
| IA | Google AI Studio: **Gemini** escribe el guion. Google Cloud (Vertex AI): **Veo 3.1** crea los clips. Alternativa: Gemini Omni Flash (AI Studio) para los clips |
| Video | FFmpeg (une los clips, los textos, la música y el cierre) |
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 4, TanStack Query, React Router |
| Pruebas | JUnit, Spring Security Test, Testcontainers (PostgreSQL y SeaweedFS), FFmpeg real |

Arquitectura: una API REST en un **monolito modular** (`backend/`, paquete `com.autoreel`, un módulo por área de negocio con capas `api`, `aplicacion`, `dominio` e `infraestructura`) y una aplicación React en `frontend/`. Los proveedores externos (IA, almacenamiento, video) están detrás de interfaces. Los planes y los modelos de IA se leen de la base de datos, y todo lo propio de las pastelerías vive en un paquete de nicho (`backend/src/main/resources/nichos/pasteleria/`).

## Instalar y ejecutar en tu PC (Windows)

Esta guía está pensada para alguien que nunca vio el proyecto. Usa **PowerShell** (menú Inicio → escribe "PowerShell"). Cada bloque de código se copia y se pega tal cual. Usa una línea por comando: la PowerShell que trae Windows no acepta `&&`.

En total usarás **tres ventanas de PowerShell**: una para preparar todo, otra para el backend y otra para el frontend.

Los pasos 0 a 6 dejan AutoReel funcionando **sin claves de IA**: puedes iniciar sesión y recorrer el panel, el perfil, el catálogo y el chat. El paso 7 activa la IA, que es lo que hace falta para crear videos.

### Antes de empezar

| Necesitas | Detalle |
|---|---|
| Sistema | Windows 10 u 11 de 64 bits, con la virtualización activada (Docker Desktop la necesita; casi todas las PC la traen activada) |
| Permisos | Una cuenta con permisos de administrador: `winget` y Docker Desktop piden confirmar la instalación |
| Memoria y disco | Recomendado: 8 GB de RAM o más y unos 10 GB libres (Docker Desktop, las imágenes, las dependencias de Java y las de Node) |
| Internet | Para instalar los programas y descargar las dependencias la primera vez |
| Tiempo | Calcula entre 30 y 60 minutos la primera vez, casi todo en instalar programas. Después, AutoReel arranca en uno o dos minutos |

Estas cifras son aproximadas. Como referencia, en una PC con buena conexión y los programas ya instalados, las dependencias de Java (unos 85 MB) se descargaron en 1 minuto, `npm install` tardó unos 12 segundos y el backend arrancó en menos de 1 minuto.

### Resumen rápido (si ya tienes Git, Java 21, Node 24, Docker Desktop y FFmpeg)

```powershell
git clone https://github.com/fabio2152/autoreel.git
cd autoreel
Copy-Item .env.example .env          # y genera JWT_SECRET con el bloque del paso 2
docker compose up -d
cd backend; .\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"   # deja esta ventana abierta
cd frontend; npm install; npm run dev                                     # en otra ventana, desde la carpeta autoreel
```

Luego abre http://localhost:5173 y entra con `admin@autoreel.local` / `cambia-esta-contrasena-1` (administrador) o `dulce.encanto@autoreel.local` / `cambia-esta-contrasena-2` (pastelería de ejemplo). Si algo falla, sigue los pasos detallados.

### Paso 0. Instalar los programas necesarios

| Programa | Para qué sirve |
|---|---|
| Git | Descargar el código |
| Java 21 (JDK Temurin) | Ejecutar el backend. No hace falta instalar Maven: el proyecto trae `mvnw.cmd`, que lo descarga solo |
| Node.js 24 o mayor | Ejecutar el frontend |
| Docker Desktop | Levantar la base de datos (PostgreSQL) y el almacenamiento de archivos (SeaweedFS) |
| FFmpeg | Armar el video final |

1. Instálalos con `winget` (viene con Windows 10 y 11). Si Windows pregunta si permites cambios, acepta:

   ```powershell
   winget install -e --id Git.Git
   winget install -e --id EclipseAdoptium.Temurin.21.JDK
   winget install -e --id OpenJS.NodeJS.LTS
   winget install -e --id Docker.DockerDesktop
   winget install -e --id Gyan.FFmpeg
   ```

2. **Cierra PowerShell y abre una nueva.** Los programas recién instalados solo se ven en ventanas abiertas después de instalarlos.

3. **Abre Docker Desktop** desde el menú Inicio.
   - Si pide **reiniciar** Windows o cerrar la sesión para terminar de instalarse, hazlo y vuelve a abrirlo.
   - La primera vez acepta su acuerdo de uso. Si pide **iniciar sesión o crear una cuenta**, no hace falta: pulsa *Skip* (Omitir).
   - Espera a que abajo a la izquierda diga *Engine running* (el motor está en marcha). Sin eso, los comandos `docker` no funcionan.
   - Si pide WSL 2 (el subsistema de Linux de Windows que usa Docker), abre PowerShell **como administrador**, ejecuta `wsl --install` y reinicia la PC.

4. Comprueba que todo quedó instalado:

   ```powershell
   git --version
   java -version
   node -v
   docker version
   ffmpeg -version
   ```

   | Comando | Qué debes ver |
   |---|---|
   | `git --version` | `git version 2.x` |
   | `java -version` | `openjdk version "21..."` |
   | `node -v` | `v24` o mayor (por ejemplo `v26.13.1`) |
   | `docker version` | Dos bloques: `Client` y `Server`. Si falta `Server`, Docker Desktop no está abierto o su motor todavía no arrancó |
   | `ffmpeg -version` | `ffmpeg version ...` |

   Si alguno dice "no se reconoce como nombre de un cmdlet", abre una PowerShell nueva y vuelve a probar. Si sigue igual, mira [Problemas frecuentes](#problemas-frecuentes).

### Paso 1. Descargar el código

```powershell
cd $HOME
git clone https://github.com/fabio2152/autoreel.git
cd autoreel
```

A partir de aquí, todos los comandos parten de esta carpeta (`C:\Users\<tu-usuario>\autoreel`), salvo que se diga otra cosa.

- **Si ya existe una carpeta `autoreel`** en tu usuario, `git clone` se niega a escribir encima. Bórrala o renómbrala antes.
- **Si descargaste el código con "Code → Download ZIP" de GitHub**, la carpeta se llama `autoreel-main` y queda en Descargas. Descomprímela, renómbrala a `autoreel` y muévela a `C:\Users\<tu-usuario>\`. Así funcionan tal cual los comandos de esta guía.
- **Si la pusiste en otra carpeta**, en los pasos siguientes cambia `$HOME\autoreel` por tu ruta (por ejemplo `cd "C:\Users\<tu-usuario>\Desktop\autoreel\backend"`).

### Paso 2. Crear el archivo `.env`

El archivo `.env` guarda la configuración local. Se crea copiando el ejemplo:

```powershell
Copy-Item .env.example .env
```

Los valores de ejemplo ya funcionan en local. **Lo único obligatorio es `JWT_SECRET`** (la clave que firma las sesiones): con el valor de ejemplo el backend no arranca. Este bloque genera una clave aleatoria y la escribe en el `.env`:

```powershell
$bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$jwt = [Convert]::ToBase64String($bytes)
$ruta = Join-Path (Get-Location) ".env"
$texto = [IO.File]::ReadAllText($ruta) -replace '(?m)^JWT_SECRET=[^\r\n]*', "JWT_SECRET=$jwt"
[IO.File]::WriteAllText($ruta, $texto)
Select-String -Path .env -Pattern '^JWT_SECRET='
```

La última línea debe mostrar `JWT_SECRET=` seguido de unos 44 caracteres (letras, números, `+`, `/` y `=` al final).

Para revisar o cambiar el resto, abre el archivo con `notepad .env`. Lo que conviene saber:

| Variable | Valor de ejemplo | ¿Cambiarlo? |
|---|---|---|
| `POSTGRES_PASSWORD` y `DB_PASSWORD` | `cambia-esta-contrasena` | Opcional. Si lo cambias, pon **el mismo valor en las dos** |
| `POSTGRES_PORT` y `DB_URL` | `5432` y `jdbc:postgresql://localhost:5432/autoreel` | Solo si el puerto 5432 está ocupado (ver el paso 3). Cambia el número **en las dos** |
| `ADMIN_EMAIL` y `ADMIN_PASSWORD` | `admin@autoreel.local` y `cambia-esta-contrasena-1` | Opcional. Es la cuenta del administrador. La contraseña necesita de 8 a 64 caracteres, con al menos una letra y un número |
| `DEMO_NEGOCIO_EMAIL` y `DEMO_NEGOCIO_PASSWORD` | `dulce.encanto@autoreel.local` y `cambia-esta-contrasena-2` | Opcional. Es la cuenta de la pastelería de ejemplo |
| `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY` | `autoreel-local` y `cambia-este-secreto-local` | No. Son solo para el almacenamiento local (SeaweedFS), no son de AWS |
| `GEMINI_API_KEY` y `GOOGLE_CLOUD_CREDENCIAL_ARCHIVO` | vacías | Ver el paso 7 |
| `FFMPEG_PATH` | `ffmpeg` | No, si `ffmpeg -version` funcionó en el paso 0 |

Reglas del archivo: una línea `CLAVE=valor`, sin comillas ni espacios alrededor del `=`, y en las rutas usa `/` en lugar de `\` (por ejemplo `C:/ffmpeg/bin/ffmpeg.exe`).

### Paso 3. Levantar la base de datos y el almacenamiento

Con Docker Desktop abierto (*Engine running*), en la carpeta del proyecto:

```powershell
docker compose up -d
docker compose ps
```

La primera vez descarga las imágenes `postgres:17-alpine` y `chrislusf/seaweedfs:4.48` (puede tardar unos minutos). En `docker compose ps` deben aparecer **los dos** contenedores, `autoreel-postgres-1` y `autoreel-seaweedfs-1`, con estado `Up`. El de Postgres, además, debe decir `(healthy)`: significa que la base de datos ya acepta conexiones. Si dice `(health: starting)`, espera unos segundos y vuelve a ejecutar `docker compose ps`.

**Si sale un error de puerto 5432 ocupado** (*ports are not available* o *port is already allocated*), tienes otro PostgreSQL instalado en la PC. SeaweedFS arranca igual, pero Postgres no aparece en `docker compose ps` hasta que lo corrijas. Mira la primera fila de [Problemas frecuentes](#problemas-frecuentes).

### Paso 4. Arrancar el backend (segunda PowerShell)

Abre **otra PowerShell**, entra a la carpeta `backend` y arranca:

```powershell
cd $HOME\autoreel\backend
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

- **Arráncalo siempre desde la carpeta `backend`**: desde ahí lee el `.env` de la carpeta de arriba. Las comillas del último argumento son necesarias.
- **La primera vez tarda varios minutos**, porque descarga Maven 3.10.0 y todas las dependencias. Las siguientes veces arranca en menos de un minuto.
- Puede mostrar dos avisos `[WARNING] Could not transfer metadata ... HTTP Status: 401`, uno de `flyway-community-db-support` y otro de `MavenFeed`. **Se pueden ignorar**: las dependencias se descargan igual desde Maven Central.
- Al arrancar, el backend crea las tablas (Flyway), la carpeta de archivos en SeaweedFS, la pastelería de ejemplo y el administrador.
- Estará listo cuando veas una línea como `Started AutoReelApplication in ... seconds`. **Justo después** verás, solo la primera vez, `Negocio de ejemplo creado (dulce.encanto@autoreel.local)` y `Administrador inicial creado`.
- Para comprobarlo, abre http://localhost:8080/actuator/health en el navegador: debe mostrar `"status":"UP"`.
- **Deja esta ventana abierta.** Si la cierras, el backend se detiene.

La documentación interactiva de la API (Swagger) queda en http://localhost:8080/swagger-ui.html.

### Paso 5. Arrancar el frontend (tercera PowerShell)

Abre **una tercera PowerShell**:

```powershell
cd $HOME\autoreel\frontend
npm install
npm run dev
```

`npm install` solo hace falta la primera vez. Cuando aparezca `Local: http://localhost:5173/`, el frontend está listo. **Deja esta ventana abierta.**

Si sale un error de "ejecución de scripts deshabilitada", mira [Problemas frecuentes](#problemas-frecuentes).

### Paso 6. Entrar a AutoReel

Abre http://localhost:5173 en el navegador. Te lleva a la pantalla de inicio de sesión. Con los valores de `.env.example`:

| Cuenta | Correo | Contraseña |
|---|---|---|
| Administrador | `admin@autoreel.local` | `cambia-esta-contrasena-1` |
| Pastelería de ejemplo ("Pastelería Dulce Encanto") | `dulce.encanto@autoreel.local` | `cambia-esta-contrasena-2` |

Si cambiaste esos valores en el `.env` antes del primer arranque, usa los tuyos.

La pastelería de ejemplo ya tiene su perfil completo (Miraflores, Lima), el plan Lite y tres productos: Torta Tres Leches de Fresa, Cheesecake de Maracuyá y Alfajores de Maicena. **Sus fotos son de relleno** (un degradado con el texto "Imagen de ejemplo"): la IA mira y anima esa foto, así que para un video que luzca bien, cámbialas por fotos reales de postres.

**Qué funciona sin claves de IA:** iniciar sesión, el panel del administrador, el perfil, el catálogo, las fotos y responder el chat. Lo que no funciona:

- **Sin `GEMINI_API_KEY`**, al terminar el chat la pantalla queda en "Estoy preparando tu propuesta…" y, a los 5 minutos, el video pasa a error (en **Mis videos** dice **Con problemas**) y el administrador recibe un aviso de integración en la campana. Es lo esperado: falta la clave del guion.
- **Con la clave de Gemini pero sin la del modelo de video**, ves la propuesta, pero el botón **Crear mi video** queda desactivado.

### Paso 7. Activar la IA para crear videos

> **Crear videos cuesta dinero en Google**: entre US$ 0,57 y 1,61 por video, según el modelo (ver [Más detalles sobre la IA](#más-detalles-sobre-la-ia)). Las dos formas de abajo necesitan una cuenta de Google con **facturación activa** para generar los clips.

Un video necesita dos cosas: el **guion** (lo escribe Gemini) y los **clips** (los anima Veo u Omni Flash). Haz esto con AutoReel funcionando (pasos 3 a 6):

**a) Crea la clave de Google AI Studio (para el guion).**

1. Entra a https://aistudio.google.com/apikey con una cuenta de Google y crea una clave (empieza con `AIza`).
2. En AutoReel, entra como **administrador** y abre **Ajustes → Integraciones y claves**.
3. En la tarjeta **Google AI Studio**, pega la clave y guarda. (Otra opción: escribirla en el `.env` como `GEMINI_API_KEY=AIza...`, sin comillas, y reiniciar el backend).

**b) Elige cómo crear los clips.** Hay dos formas:

**Forma A: Veo 3.1 en Google Cloud (la de la demostración, mejor calidad).**

1. En https://console.cloud.google.com crea un proyecto y **activa la facturación**.
2. Habilita la **API de Vertex AI** en ese proyecto.
3. En "IAM y administración → Cuentas de servicio", crea una cuenta con el rol **Usuario de Vertex AI** y descarga una clave en formato **JSON**.
4. En AutoReel, en **Ajustes → Integraciones y claves**, abre la tarjeta **Google Cloud (Vertex AI)** y pega el contenido completo del JSON.

   Otra opción: guardar el JSON en una carpeta `credenciales` dentro del proyecto (git la ignora) y escribir su ruta en el `.env`, con `/`: `GOOGLE_CLOUD_CREDENCIAL_ARCHIVO=../credenciales/google-cloud.json` (la ruta es relativa a la carpeta `backend`). Luego reinicia el backend.

**Forma B: Gemini Omni Flash con la misma clave de AI Studio (más simple, menos calidad).**

1. El proyecto de Google de la clave del punto a) necesita **facturación activa**, porque Gemini Omni Flash no tiene nivel gratuito.
2. En AutoReel, en **Ajustes → Planes**, edita el plan **Lite** y en "Modelo de video (clips)" elige **Gemini Omni Flash**.

   Omni Flash genera clips de 4 segundos: en una toma de 6 segundos, el último cuadro queda quieto al final.

**c) Prueba la conexión.** En **Ajustes → Integraciones y claves**, pulsa **Probar conexión** en el modelo de texto (Gemini) y en el modelo de video del plan Lite (Veo 3.1 Lite en la forma A, Gemini Omni Flash en la forma B). Cada uno debe decir que la conexión funciona. Si no, mira [Problemas frecuentes](#problemas-frecuentes).

**Nunca subas claves a git.**

### Paso 8. Recorrido rápido de prueba

1. **Entra como administrador.** En **Negocios** verás "Pastelería Dulce Encanto" con su plan y su próximo pago.
2. **Revisa la IA.** En **Ajustes → Integraciones y claves**, cada clave dice si viene del panel, del `.env` o si falta (paso 7).
3. **Entra como la pastelería.** Abre el negocio y pulsa **Entrar como el negocio** (o pulsa **Salir** y entra con la cuenta de la pastelería).
4. **Cambia una foto.** En **Catálogo**, abre un producto y sube una foto real del postre (desde tu PC o tu celular).
5. **Haz el chat del video.** En **Inicio**, responde las preguntas (con los botones o escribiendo) y pulsa **Ver mi propuesta**.
6. **Edita la propuesta.** Cambia algún texto o el precio y pulsa **Crear mi video**. Verás el avance de cada parte; puedes salir y la app avisa "Tu video de … está listo." Suele tardar unos minutos; si Google no responde, a los 20 minutos como máximo el video pasa a **Con problemas**.
7. **Revisa y descarga.** Mira el video, regenera un momento si quieres (te quedan 3), pulsa **Aprobar mi video** y luego **Descargar**. El video queda en **Mis videos**.
8. **Mira el costo.** Vuelve como administrador a **Costos**: aparece lo que costó el video.

El plan Lite permite **un video por día**. Para crear más en el mismo día, el administrador puede crear en **Ajustes → Planes** un plan con más videos y asignárselo al negocio, u otorgarle un beneficio.

Para probar un negocio nuevo: como administrador, **Negocios → Crear negocio**. El sistema muestra una contraseña temporal una sola vez; al entrar con ella, el negocio crea su propia contraseña y pasa por la bienvenida.

### Paso 9. Detener y volver a iniciar

**Detener:**

1. En las ventanas del backend y del frontend, pulsa `Ctrl + C` (si pregunta, responde `S`).
2. En la carpeta del proyecto: `docker compose stop`. Los datos se conservan.

**Volver a iniciar otro día:**

1. Abre Docker Desktop y espera a que diga *Engine running*.
2. En la carpeta del proyecto: `docker compose up -d`.
3. En otra PowerShell: `cd $HOME\autoreel\backend` y `.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"`.
4. En otra PowerShell: `cd $HOME\autoreel\frontend` y `npm run dev` (ya no hace falta `npm install`).

### Paso 10. Borrar todo

1. Detén el backend y el frontend (`Ctrl + C`).
2. En la carpeta del proyecto, borra los contenedores **y todos los datos** (base de datos, fotos y videos):

   ```powershell
   docker compose down -v
   ```

   Si solo quieres empezar de cero, vuelve a ejecutar `docker compose up -d` y arranca el backend: se crean otra vez las tablas, el administrador y la pastelería de ejemplo.
3. Las claves pegadas en el panel **no se borran** con eso: están en `credenciales\secretos-del-panel.json`. Bórralo con `Remove-Item credenciales\secretos-del-panel.json`.
4. Para quitar también las imágenes de Docker: `docker image rm postgres:17-alpine chrislusf/seaweedfs:4.48`.
5. Por último, borra la carpeta `autoreel`.

### Probar desde el celular (opcional)

Con la PC y el celular en la misma red Wi-Fi:

1. Arranca el frontend con `npm run dev -- --host` y abre en el celular `http://<IP-de-tu-PC>:5173` (la IP sale con `ipconfig`, en "Dirección IPv4").
2. Para que el celular pueda subir fotos, agrega en el `.env` `S3_ENDPOINT_PUBLICO=http://<IP-de-tu-PC>:8333` y, solo mientras pruebas, en `docker-compose.yml` cambia `127.0.0.1:` por `0.0.0.0:` en el puerto de SeaweedFS. Luego `docker compose up -d` y reinicia el backend.

### Más detalles sobre la IA

**Costo aproximado por video** (costos referenciales guardados en la base de datos; la factura real de Google puede variar):

| Modelo de video | Costo aproximado |
|---|---|
| Veo 3.1 Lite (el que trae el plan Lite al instalar) | US$ 0,81 |
| Veo 3.1 Fast (el que se usó en la demostración) | US$ 1,61 |
| Veo 3.1 | US$ 6,41 |
| Gemini Omni Flash (forma B) | US$ 0,57 |

Cada video pide a la IA dos clips de 8 segundos más un guion (unos US$ 0,01). Regenerar un momento vuelve a cobrar ese clip. El modelo de video de un plan se cambia en **Ajustes → Planes**, y el cambio solo afecta a los videos nuevos.

**Dónde se guardan las claves.** Se pueden poner en el `.env` o pegar en **Ajustes → Integraciones y claves**. Las del panel se guardan en `credenciales/secretos-del-panel.json` (fuera de la base de datos e ignorado por git) y tienen prioridad sobre el `.env`. Si cambias el `.env`, reinicia el backend.

**Región de Veo.** Veo se llama en la región `us-central1` de Google Cloud. Para usar otra, edita el modelo Veo en **Ajustes → Integraciones y claves** y agrega `"region"` en sus **Parámetros (JSON)**.

**Clave de API de Google Cloud en lugar del JSON.** La tarjeta Google Cloud también acepta una clave de API de Google Cloud. En ese caso, agrega el ID de tu proyecto como `"proyecto"` en los parámetros del modelo Veo.

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| `docker compose up -d` dice que el puerto 5432 está ocupado (*port is already allocated* o *ports are not available ... bind: Intento de acceso a un socket no permitido*), y `docker compose ps` no muestra Postgres | Otro PostgreSQL usa ese puerto. En el `.env` usa otro número libre, por ejemplo 5433 o 5434, **en las dos variables**: `POSTGRES_PORT=5433` y `DB_URL=jdbc:postgresql://localhost:5433/autoreel`. Vuelve a ejecutar `docker compose up -d` (solo recrea Postgres) |
| `git`, `java`, `node`, `npm` o `ffmpeg` "no se reconoce como nombre de un cmdlet" | Cierra PowerShell y abre una nueva: el PATH nuevo solo se ve en ventanas abiertas después de instalar |
| `docker version` no muestra `Server`, o `docker compose` dice que no se puede conectar | Abre Docker Desktop y espera a que diga *Engine running*. Si pide WSL 2: `wsl --install` en PowerShell como administrador y reinicia. Si dice que la virtualización está desactivada, actívala en la BIOS |
| El backend dice `Port 8080 was already in use` | Busca el programa con `netstat -ano \| findstr :8080` y ciérralo con `Stop-Process -Id <número de la última columna>`. El frontend espera el backend en el 8080 |
| El backend falla con un error que menciona `DB_URL` | No encontró el `.env`. Arráncalo desde la carpeta `backend` y comprueba que `.env` existe en la carpeta de arriba (paso 2) |
| El backend dice `JWT_SECRET debe estar en base64` o `debe tener al menos 32 bytes` | Falta generar la clave: repite el bloque del paso 2 y vuelve a arrancar |
| El backend dice `password authentication failed for user "autoreel"` | Dos causas posibles. (1) Cambiaste `POSTGRES_PASSWORD` después del primer `docker compose up`: pon el mismo valor en `DB_PASSWORD`; si aun así falla, `docker compose down -v` (borra los datos) y `docker compose up -d`. (2) Hay otro PostgreSQL instalado en tu PC usando el 5432 y el backend se conecta a ese: usa otro puerto como se explica en la primera fila |
| Maven muestra `[WARNING] Could not transfer metadata ... HTTP Status: 401` (`flyway-community-db-support` o `MavenFeed`) | Se puede ignorar: las dependencias se descargan desde Maven Central y el arranque sigue |
| `mvnw.cmd` dice `JAVA_HOME ... is not defined correctly` | Ejecuta `$jdk = (Get-ChildItem "C:\Program Files\Eclipse Adoptium" -Directory -Filter "jdk-21*" \| Select-Object -First 1).FullName` y luego `[Environment]::SetEnvironmentVariable('JAVA_HOME', $jdk, 'User')`. Abre una PowerShell nueva |
| `cd $HOME\autoreel\backend` dice que no encuentra la ruta | Clonaste o descomprimiste el proyecto en otra carpeta. Usa tu ruta (paso 1) |
| `npm` dice que "la ejecución de scripts está deshabilitada en este sistema" | Ejecuta `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` y responde `S`. O usa `npm.cmd install` y `npm.cmd run dev` |
| El backend avisa `No se encontró FFmpeg en 'ffmpeg'` | El backend arranca, pero no puede armar videos. Abre una PowerShell nueva y arráncalo otra vez. Si sigue, busca la ruta con `Get-ChildItem "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Recurse -Filter ffmpeg.exe` y ponla en `FFMPEG_PATH` con `/` (por ejemplo `FFMPEG_PATH=C:/Users/<usuario>/AppData/Local/Microsoft/WinGet/Packages/.../bin/ffmpeg.exe`) |
| La propuesta del chat nunca llega y a los 5 minutos el video queda en error (**Con problemas** en Mis videos) | Falta la clave de Gemini, es inválida o Google la rechazó (por ejemplo, por límite de uso o falta de facturación en su proyecto). Pega la clave (paso 7) y pulsa **Probar conexión** en el modelo Gemini. Luego crea otro video o pulsa **Reintentar** en el que falló |
| "Crear mi video" está desactivado | Falta la credencial del modelo de video. Haz el paso 7 (forma A o B) y revisa en **Ajustes → Integraciones y claves** que ninguna clave diga "Sin configurar" |
| "Probar conexión" de Veo dice que Google Cloud rechazó la cuenta de servicio | Revisa que la cuenta tenga el rol **Usuario de Vertex AI**, que la API de Vertex AI esté habilitada y que el proyecto tenga facturación |
| Google Cloud no te deja crear la clave JSON de la cuenta de servicio | Tu organización lo bloquea (política `iam.disableServiceAccountKeyCreation`, común en cuentas de universidades o empresas). Usa una cuenta de Gmail personal o la forma B |
| Vite abrió en `http://localhost:5174` en lugar de 5173 | El 5173 estaba ocupado. Funciona igual; usa la dirección que muestra Vite |
| La primera ejecución tarda mucho | Es normal: se descargan Maven, las dependencias de Java y Node y las imágenes de Docker. Necesitas internet |

## Pruebas y calidad

Con Docker Desktop abierto y FFmpeg instalado (las pruebas levantan sus propios contenedores con Testcontainers y arman un video real):

```powershell
cd $HOME\autoreel\backend
.\mvnw.cmd verify
cd ..\frontend
npm run lint
npm run build
```

- Las pruebas **no necesitan claves de IA**: los proveedores de Google se prueban contra servidores simulados.
- La última ejecución completa del backend (2026-11-28) corrió **290 pruebas en 28 clases**, sin fallas. `npm run lint` (oxlint) y `npm run build` terminaron sin errores ni advertencias.
- No hay CI (integración continua) en GitHub Actions (ADR 0023): estos tres comandos se corren en local antes de integrar cada cambio.

## Estructura del repositorio

```text
autoreel/
├── backend/              API REST en Spring Boot (Java 21)
│   └── src/main/
│       ├── java/com/autoreel/   módulos: auth, admin, negocio, catalogo, chat, video, ia, costos,
│       │                        facturacion, almacenamiento, nicho, compartido
│       └── resources/
│           ├── db/migration/    migraciones Flyway (V1 a V19)
│           └── nichos/pasteleria/   paquete de nicho: preguntas, plantilla, prompts, música
├── frontend/             aplicación React (Vite + TypeScript + Tailwind)
├── docs/                 documentación (uso y proyecto)
├── deploy/               scripts del despliegue en AWS (referencia)
├── docker-compose.yml    PostgreSQL y SeaweedFS para el desarrollo local
├── .env.example          plantilla de la configuración local
└── CHANGELOG.md          cambios por fase
```

## Documentación

**Cómo usar AutoReel** (en [`docs/`](docs/README.md)):

- [`docs/README.md`](docs/README.md): índice de toda la documentación.
- [`docs/funcionalidades.md`](docs/funcionalidades.md): qué hace la plataforma, en detalle.
- [`docs/manual-negocio.md`](docs/manual-negocio.md): guía paso a paso para la pastelería.
- [`docs/manual-administrador.md`](docs/manual-administrador.md): guía paso a paso para el administrador.

**Documentación del proyecto** (en [`docs/proyecto/`](docs/proyecto/README.md)):

- [`resumen-del-proyecto.md`](docs/proyecto/resumen-del-proyecto.md): resumen general del proyecto.
- [`especificacion.md`](docs/proyecto/especificacion.md) y [`contexto-vision.md`](docs/proyecto/contexto-vision.md): requisitos, reglas de negocio, visión y hoja de ruta.
- [`arquitectura.md`](docs/proyecto/arquitectura.md), [`modelo-de-datos.md`](docs/proyecto/modelo-de-datos.md) y [`api.md`](docs/proyecto/api.md): diseño técnico.
- [`decisiones/`](docs/proyecto/decisiones/README.md): decisiones de arquitectura (ADR).
- [`plan-de-desarrollo.md`](docs/proyecto/plan-de-desarrollo.md) y los planes de cada fase.
- Guías: [cómo agregar un nicho nuevo](docs/proyecto/guias/nuevo-nicho.md) y [cómo agregar un proveedor de IA nuevo](docs/proyecto/guias/nuevo-proveedor-ia.md).
- [`despliegue-aws.md`](docs/proyecto/despliegue-aws.md): guía del despliegue en AWS.

## Despliegue en AWS

En la fase 8, AutoReel se desplegó en AWS (EC2, RDS, S3 y Secrets Manager) para la demostración del 2026-11-26. Los recursos se borraron el 2026-11-28 para no generar costos, así que ya no hay una versión en línea. El perfil `aws`, el `backend/Dockerfile` y la carpeta `deploy/` se conservan como referencia para volver a desplegar; la guía está en [`docs/proyecto/despliegue-aws.md`](docs/proyecto/despliegue-aws.md).

## Glosario mínimo

| Término | Qué significa |
|---|---|
| Reel | Video vertical corto de Instagram. AutoReel crea Reels de 15 segundos |
| MVP | Producto mínimo viable: la primera versión que resuelve el problema central |
| Storyboard (propuesta) | La vista previa del video por partes (tomas y cierre), con sus textos, antes de crearlo |
| Toma, plano, clip | Toma: cada parte animada del video (hay 2). Plano: el nombre que usa la pantalla para una toma ("Regenerar plano"). Clip: el video que genera la IA para una toma |
| Cierre | Los 3 segundos finales con el logo, el precio o la frase y los datos del negocio. Lo arma FFmpeg, sin IA |
| Backend / frontend | Backend: el servidor (Java), que guarda los datos y llama a la IA. Frontend: la aplicación que se ve en el navegador (React) |
| API REST / endpoint | La forma en que el frontend habla con el backend; cada dirección (`/api/...`) es un endpoint |
| Docker, contenedor, imagen | Docker ejecuta programas aislados (contenedores) a partir de imágenes descargadas. Aquí corre PostgreSQL y SeaweedFS |
| PostgreSQL | La base de datos |
| SeaweedFS, S3, bucket | SeaweedFS guarda las fotos y los videos en local, con la misma interfaz que Amazon S3. Un bucket es la "carpeta" principal de ese almacenamiento |
| Flyway | Crea y actualiza las tablas de la base de datos con migraciones numeradas (V1 a V19) |
| Swagger | Página que documenta la API y permite probarla desde el navegador |
| JWT | El "pase" firmado que guarda la sesión iniciada; se firma con `JWT_SECRET` |
| Base64 | Una forma de escribir datos binarios con letras y números (así va `JWT_SECRET`) |
| WSL 2 | El subsistema de Linux de Windows que usa Docker Desktop |
| Lint y build | Lint: revisa el código del frontend en busca de errores. Build: lo compila para producción |
| Testcontainers | Librería que levanta contenedores de Docker solo para las pruebas |
| CI | Integración continua: pruebas que corren solas en cada cambio. Este proyecto no la usa (ADR 0023) |
| ADR | Registro de una decisión de arquitectura: qué se decidió y por qué ([índice](docs/proyecto/decisiones/README.md)) |

## Autor

Fabio Malpartida. Proyecto individual del curso Diseño de Software.
