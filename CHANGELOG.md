# Changelog

Cambios de AutoReel por fase. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

## [Documentación final y retiro de AWS] - 2026-11-28

Rama `documentacion-final`. AutoReel se presentó al docente con la demostración en vivo del 2026-11-26. Esta entrega deja la documentación lista para usar AutoReel en una PC y para escribir el informe del proyecto. No cambia el comportamiento de la aplicación. Verificación en local del 2026-11-28: `mvnw verify` con 290 pruebas en 28 clases sin fallas, y `npm run lint` y `npm run build` sin errores.

### Agregado

- **`README.md` de instalación local en Windows:** paso a paso, pensado para una persona ajena al proyecto, para levantar AutoReel en su PC (requisitos, base de datos y almacenamiento con Docker Compose, backend, frontend, credenciales de Google y primer ingreso).
- **`docs/README.md`:** índice de toda la documentación.
- **`docs/funcionalidades.md`:** las funcionalidades del software, para el negocio y para el administrador.
- **`docs/proyecto/resumen-del-proyecto.md`:** resumen del proyecto completo, como base para el informe, con complementos: casos de uso, pantallas, trazabilidad RF-01 a RF-34, resultado de los casos V01 a V41, patrones de diseño, diagramas de despliegue, riesgos, uso de IA en el desarrollo, glosario y referencias.
- **`docs/proyecto/README.md`:** índice de la documentación del proyecto con la guía de lectura para el informe.

### Cambiado

- **`docs/` reorganizado:** en `docs/` queda la documentación de uso (`README.md`, `funcionalidades.md`, `manual-negocio.md` y `manual-administrador.md`) y el resto pasa a `docs/proyecto/`: especificación, contexto y visión, planes, arquitectura, API, modelo de datos, despliegue en AWS, decisiones (ADR) y guías. Las rutas de los documentos se actualizaron, incluido el comentario de `application-aws.yml`.
- **Documentación al día con el código:** el plan Lite usa Gemini (Google AI Studio) para el guion y Veo 3.1 Lite (Google Cloud) para los clips desde `V11`, así que hacen falta las dos credenciales de Google; una sola foto por producto; un solo modo de tomas (`HISTORIA_EN_MOVIMIENTO`); Instagram fuera del MVP. Las notas se agregaron con la fecha del cambio, sin reescribir la historia (especificación, contexto y visión, plan de desarrollo, arquitectura, API, modelo de datos, guías y ADR 0008, 0015, 0017 y 0027).
- **Correcciones de la verificación de la documentación** (prueba real del README en una PC con Windows y revisión contra el código): el README aclara qué pasa sin claves de IA (sin Gemini la propuesta no llega y el video queda en error a los 5 minutos), mueve la activación de la IA al paso 7, agrega requisitos previos, un resumen rápido, el puerto 5432 ocupado, los avisos 401 de Maven, la descarga en ZIP, la región de Veo y un glosario. Los manuales corrigen la campana (primero las no leídas), las notificaciones que marca un pago, el vencimiento de la sesión (sin mensaje), el fondo del cierre sin foto del local y textos de botones. `contexto-vision.md` suma notas de cambio (sin respaldo sin IA, 2 tomas, descarga en lugar de publicación).
- `docs/proyecto/despliegue-aws.md`: el número de la cuenta de AWS se reemplazó por `<ID_DE_CUENTA>`.
- `.env.example`: comentarios al día (paso 7 del README, otro puerto libre para Postgres, qué pasa sin `GEMINI_API_KEY`).
- `docs/proyecto/guias/nuevo-nicho.md` describe la plantilla actual (`estructuras`, `modosDeToma`), las creatividades de `movimientos.json`, los marcadores de `guion.md` y el archivo `correccion-toma.md`.

### Quitado

- **Los recursos de AWS** de la fase 8 (EC2, balanceador, RDS, bucket S3, secretos y el resto), borrados el 2026-11-28 para no generar costos. `https://autoreel.sapps.lat` ya no responde. El código del despliegue (perfil `aws`, `SecretosDeAws`, `SecretosDeArranque`, `ConfiguracionFrontend`, `backend/Dockerfile` y `deploy/`) se conserva, y `docs/proyecto/despliegue-aws.md` queda como referencia para volver a desplegar.

## [Fase 8: despliegue en AWS] - 2026-11-25

Rama `fase-8-despliegue`. Despliegue mínimo para la demostración en vivo del 2026-11-26: solo los servicios de AWS necesarios (ADR 0027). Guía en `docs/proyecto/despliegue-aws.md`.

### Agregado

- **Imagen Docker** (`backend/Dockerfile` y `/.dockerignore`, con la raíz del repositorio como contexto), en tres etapas: Node 24 compila el frontend, Temurin 21 compila el jar, y la imagen final (`debian:trixie-slim`) lleva OpenJDK 21 JRE, FFmpeg 7.1 y `fontconfig`, con un usuario sin root, `-XX:MaxRAMPercentage=60` y `HEALTHCHECK` en `/actuator/health`. Nunca entran `.env`, `credenciales/`, `docs/` ni `deploy/`.
- **El backend sirve el frontend** (`ConfiguracionFrontend`): la carpeta de `SPRING_WEB_RESOURCES_STATIC_LOCATIONS` (en la imagen, `/app/static`), con `/assets/**` en caché un año, lo demás sin caché, e `index.html` para las rutas de React Router. `/api/**`, `/actuator/**` y las rutas con extensión siguen respondiendo 404 con el error JSON.
- **Secretos de IA en AWS Secrets Manager** (`SecretosDeAws`, perfil `aws`): lee con un minuto de caché, guarda con `PutSecretValue` (o `CreateSecret`) y borra sin recuperación. Errores nuevos: 409 `CREDENCIAL_BORRANDOSE` (se pega una clave recién borrada) y 502 `SECRETOS_NO_DISPONIBLES` (sin permisos o sin red).
- **Secretos de arranque** (`SecretosDeArranque`, registrado en `META-INF/spring.factories`): la variable `SECRETOS_DE_ARRANQUE` lista secretos JSON (en AWS, `autoreel/app` con `DB_USER`, `DB_PASSWORD`, `JWT_SECRET`, `ADMIN_EMAIL` y `ADMIN_PASSWORD`) que se cargan como propiedades antes de arrancar. Si uno no se puede leer, el backend no arranca. Sin la variable, no hace nada.
- **Perfil `aws`** (`application-aws.yml`): pool de 8 conexiones y `server.forward-headers-strategy: native` detrás del balanceador.
- **Scripts de `deploy/`:** `preparar-servidor.sh` (Docker, compose y swap en Ubuntu 24.04), `docker-compose.yml` (un contenedor en el 8080), `autoreel.env.example` (variables no secretas) y `publicar.sh` (construye la imagen en la PC, la copia por `scp`, guarda la anterior como `autoreel-backend:anterior` y espera a que el backend esté sano).
- Dependencia `software.amazon.awssdk:secretsmanager`.
- Pruebas: `SecretosDeAwsTest`, `SecretosDeArranqueTest` y `FrontendIntegracionTest`.
- **ADR 0027** y `docs/proyecto/despliegue-aws.md` reescrita: arquitectura, recursos, secretos, IAM, red, DNS en Namecheap, publicación, vuelta atrás, apagado y costos (unos US$ 0,10 por hora). Los recursos se crearon el 2026-11-25 con la AWS CLI; los comandos y los ids están en su sección 7.

### Cambiado

- **Arquitectura de AWS** (ADR 0027): en `us-east-1`, una EC2 `t3.medium` con Docker detrás de un Application Load Balancer con certificado de ACM para `autoreel.sapps.lat`, RDS PostgreSQL 17 `db.t4g.micro` privada, un bucket S3 privado y Secrets Manager. Reemplaza a CloudFront con el frontend en S3 (especificación, sección 11.4). Sin ECR, NAT, Caddy ni CloudWatch Logs.
- `ConfiguracionSeguridad`: `GET /**` es público después de las reglas de `/api/**` (el frontend compilado).
- `FiltroJwtCookie` solo procesa `/api/**`: los archivos del frontend no consultan la base de datos.
- `SecretosDeConfiguracion` solo fuera del perfil `aws` (`@Profile("!aws")`).
- `.gitignore` excluye `/deploy/autoreel.env`.

### Pendiente

- Recorrer el guion de demostración (sección 20) en `https://autoreel.sapps.lat` e integrar la rama con un pull request. *Hecho:* PR #30 integrado el 2026-11-25, documentación en el PR #31 (2026-11-26) y demostración en vivo el 2026-11-26. Los recursos se borraron el 2026-11-28.

## [Edición con correcciones, una foto y mejoras del admin] - 2026-11-25

Pedidos del usuario al revisar los videos y el panel. Decisiones en el ADR 0026. Migraciones `V14` a `V19`.

### Agregado

- **Correcciones de un momento** (`V14`: `plano.correcciones` y `plano.correcciones_aplicadas`). "Editar texto y correcciones" tiene, además del texto en pantalla, el campo "¿Qué no quieres que aparezca?" (hasta 300 caracteres; por ejemplo, "que no tenga hojas de menta"). Antes de regenerar el plano, Gemini reescribe la toma una sola vez con las correcciones y la foto (`CorrectorDeTomas`, prompt `nichos/pasteleria/correccion-toma.md`; costo `GUION`, unos US$ 0,01). Si no lo logra, responde 503 `CORRECCION_NO_DISPONIBLE` y no se gasta la regeneración. Las correcciones guardadas en el storyboard se aplican al crear el video. La toma nueva no nombra lo que se quiere quitar (Veo dibuja lo que lee, aunque sea "no flowers"): Gemini lo devuelve aparte en inglés y se suma al prompt negativo de Veo (`V19`: `plano.negativos_correccion`). Errores nuevos: `CORRECCIONES_MUY_LARGAS`.
- `POST /api/videos/{id}/planos/{orden}/regenerar` acepta un cuerpo opcional `{texto}`: el texto editado en la misma edición se aplica junto con la regeneración.
- **Gráfico de costos por día** en la página Costos del admin: una línea por negocio con su costo acumulado en el mes, entre las cifras y la tabla (`GET /api/admin/costos/diario?mes=AAAA-MM`, `GraficoCostos.tsx` con SVG propio). Con más de 6 negocios, los más baratos se juntan en "Otros".
- **Comprobante de pago** (`V17`: `pago.comprobante_clave`). "Registrar pago" acepta una imagen opcional de hasta 5 MB (la captura de Yape o Plin, o la foto del voucher), con su enlace "Ver comprobante" en el historial. Endpoint nuevo `POST /api/admin/negocios/{id}/pagos/url-subida-comprobante` y propósito de archivo `COMPROBANTE_PAGO`.
- **"¿Olvidaste tu contraseña?" en Ajustes** (`V18`). Abre una ventana con el correo, un WhatsApp opcional y un mensaje; al enviarla crea la notificación `SOLICITUD_CONTRASENA` en la campana del administrador (una por negocio y por día), con el botón "Ir a reiniciar contraseña". Endpoint nuevo `POST /api/auth/solicitar-reinicio`.
- Pruebas: correcciones con reescritura simulada (`GeneracionIntegracionTest`), uso y devolución de los usos de un beneficio, serie diaria de costos, pago con comprobante, solicitud de contraseña y rechazo de una segunda foto.

### Cambiado

- **Una sola foto por producto** (`V15`): `FOTO_1`, "Foto del producto". Si un producto no tenía `FOTO_1`, su foto de menor número pasa a serlo; las demás filas se borran (sus objetos en el almacenamiento se conservan) y los planos anteriores conservan su foto. Una `FOTO_2` o `FOTO_3` en la API responde 400 `SOLICITUD_INVALIDA`. Los mensajes dicen "la foto" ("Falta la foto", "Para usar el producto en tu video necesitamos su foto.") y `guion.md` y `plantilla.json` hablan de una sola foto.
- **Beneficios por cantidad de usos** (`V16`), en lugar de un rango de fechas: el administrador otorga de 1 a 30 usos (`SolicitudBeneficio {planId, usos, motivo}`). Cada video creado con el beneficio y aprobado gasta un uso; si falla y se devuelve el video del día, vuelve el uso. Estados `VIGENTE`, `AGOTADO` y `TERMINADO`. Un video del beneficio no se aprueba si ya no le quedan usos (409 `BENEFICIO_AGOTADO`) o si el administrador lo terminó (409 `BENEFICIO_TERMINADO`). `NegocioDetalle.planEfectivo` y `NegocioResumen` traen los usos restantes. Los beneficios por fechas anteriores quedan terminados en el historial.
- **Storyboard:** el texto de la publicación va justo debajo del video cuando está listo o aprobado. "Regenerar plano (te quedan N)" solo aparece dentro de la edición, después de guardar; en la revisión, guardar no recompone y "Listo" aplica el texto nuevo.
- Las notificaciones `SOLICITUD_CONTRASENA` no se marcan leídas al registrar un pago.

### Quitado

- El cambio de foto de un plano (`foto` en `PUT /api/videos/{id}/planos/{orden}`, `FOTO_NO_DISPONIBLE`, `fotosDelProducto` en `VideoVista`, `Plano.cambiarFoto`).
- La Foto 2 y la Foto 3 de los productos.
- Los códigos `BENEFICIO_MUY_LARGO`, `BENEFICIO_FECHAS_INVALIDAS` y `BENEFICIO_CRUZADO` (reemplazados por `BENEFICIO_VIGENTE`), el estado `PROGRAMADO` de los beneficios y los checks `beneficio_rango_ck` y `beneficio_maximo_ck`.
- **Instagram en el MVP:** la sección Instagram de Ajustes y los textos "Muy pronto podrás publicarlo en Instagram". RF-27, RF-28 y `/api/instagram/**` quedan como trabajo futuro.

## [Un solo movimiento con pala y chat más simple] - 2026-11-25

### Cambiado

- **El producto hace un solo movimiento por toma**, de principio a fin y sin repetirlo: antes, Veo hacía caer la torta, la volvía a subir y la bajaba otra vez. Si sube, baja o se traslada, va **sobre una pala para tortas** que entra por el borde del cuadro (se ve solo una parte, nunca manos), así no parece que levita. Las prohibiciones del clip permiten esa pala y siguen prohibiendo cuchillos, tenedores, cucharas y manos. El producto entero ya no "se desliza" sobre su base (en una prueba, Veo puso una mano que empujaba la torta): siempre lo mueve la pala, y se prohíben manos, brazos y mangas incluso en los bordes del cuadro.
- **Chat:** la primera pregunta ya no ofrece "Tortas por encargo"; "¿Qué lo hace especial hoy?" pasa a "¿Con qué frase quieres presentarlo?" (la IA se inspira en esa frase para el gancho); el botón para omitir una pregunta opcional dice "No" en lugar de "No, gracias".

## [El producto ya no gira] - 2026-11-25

### Cambiado

- **El producto nunca gira sobre sí mismo:** al pedirle a Veo que una torta cuadrada girara en su base, la volvió redonda. Ahora, en la toma del producto entero, el producto avanza hacia la cámara sin girar (o se eleva un poco) y se mueven sus detalles (frutos que se acomodan, glaseado que cae). Las prohibiciones del clip piden mantener el contorno (una torta cuadrada sigue cuadrada) y los negativos suman "rotating product" y "spinning cake".
- **La porción solo se levanta si la foto ya muestra una porción o un corte:** nunca se corta un producto entero para inventar una porción.
- Probado con la Tres leches DC (cuadrada, una sola foto) con Veo 3.1 Fast: sigue cuadrada en las dos tomas.

## [Sin la foto quieta al inicio de cada toma] - 2026-11-25

### Cambiado

- **Cada toma entra directo a la animación.** Veo empieza cada clip con la foto casi quieta y luego salta a su animación; se veía como una pausa y un corte raro al pasar de una toma a otra. La composición ahora salta el primer segundo de cada clip (`recorteInicialSegundos` = 1,0 en los parámetros de los modelos Veo, migración `V13`) y, para que la toma siga durando 6 s, se le pide a Veo un clip de 8 s.
- Costo: cada video pide 16 s de Veo en lugar de 12 (con Veo 3.1 Fast, unos US$ 1,61 en lugar de 1,21).
- Pruebas: `SegundosDelClipTest` (duración con recorte) y la generación pide 8 s y compone con el recorte.

## [Sin efectos raros al cambiar de fondo] - 2026-11-25

### Cambiado

- El prompt del clip prohíbe humo, nubes, niebla, destellos, flashes blancos, fundidos y transformaciones de escena: el lugar nuevo (la vitrina, la mesa) aparece solo porque la cámara se mueve, como si la foto se hubiera tomado ahí. En una prueba, Veo dibujó unas nubes blancas al pasar de la foto a la vitrina.

## [Movimiento del producto más marcado] - 2026-11-25

### Cambiado

- **El producto es el protagonista del movimiento** (`movimientos.json`, `plantilla.json`, `guion.md`): en la toma de la porción, la porción siempre se levanta (con la paleta si se ve en la foto), sube y viaja hacia la cámara hasta un primer plano de la fruta y el relleno; en la toma del producto entero, el producto también se mueve a la vista (gira sobre su base, los frutos se acomodan o el glaseado cae). La toma pide verbos claros, no "subtly". Probado con un video por torta con Veo 3.1 Fast.

## [Un solo modo de tomas] - 2026-11-25

Decisión del usuario después de revisar 10 videos con Veo 3.1 (ADR 0025).

### Cambiado

- **Un solo modo, "Historia con ambiente y movimiento":** estructura Historia (2 tomas de 6 s) y creatividad Ambiente. Cada toma lleva el producto a un lugar bonito y creíble (la vitrina de la pastelería, una mesa junto a la ventana) y el producto mismo se mueve (una porción que se levanta y se acerca, frutos que se acomodan). Se prohíben las tomas simples (solo acercar, alejar o girar alrededor del postre), los fondos vacíos y agregar decoración que no está en la foto (en una prueba, Veo le puso pecanas y rosetas de crema a la torta de zanahoria).
- `guion.md` deja de ofrecer la lista de movimientos de cámara e incluye como ejemplo las tomas del video que más gustó.
- `ModoDeTomas` suma `creatividades`: el esquema del guion solo ofrece las del modo.
- El plan Lite usa Veo 3.1 Fast (cambio de datos desde el panel).

### Quitado

- El paso del chat "¿Cómo quieres las tomas del video?" y los modos Tomas cortas, Tomas largas con transiciones, Historia, Plano único y Plano extendido. Las transiciones con foto final y la extensión de clips quedan en el código, sin uso.

## [Modos de tomas] - 2026-11-25

Opciones experimentales para videos más continuos, pedidas por el usuario. Decisiones en el ADR 0024.

### Agregado

- **Paso nuevo del chat, el último: "¿Cómo quieres las tomas del video?"** con cinco opciones: Tomas cortas (por defecto, como antes: Rápida o Clásica), Tomas largas con transiciones (Clásica o Historia), Historia, Plano único y Plano extendido. Se guarda en `video.modo_tomas` y la IA solo puede elegir las estructuras de ese modo.
- **Transiciones entre fotos:** en "Tomas largas", cada clip de Veo termina exactamente en la foto de la toma siguiente (`lastFrame`), así el video se ve como un recorrido continuo.
- **Plano extendido:** estructura nueva `EXTENDIDA` (una toma de 12 s y cierre de 3 s). Veo genera un clip de 8 s y luego lo extiende; si la extensión falla, se usa el clip base.
- El storyboard muestra el modo elegido junto a la estructura y la creatividad.
- **Migración `V12`:** `video.modo_tomas` y `plano.extension_en_curso`.

## [Fotos sin medidas mínimas] - 2026-11-25

### Cambiado

- **Las fotos de producto y del local solo revisan el tipo de archivo (JPG, PNG o WebP) y el peso (10 MB):** ya no se piden 720 px (480 la del local) en el lado menor, ni en el navegador ni en el backend. El navegador ya no agranda las fotos chicas; se amplían al preparar el clip y pueden verse menos nítidas. Sigue el límite general contra imágenes enormes (8000 px por lado o 40 megapíxeles) y el aviso de foto horizontal.

### Quitado

- El error `FOTO_RESOLUCION_INSUFICIENTE` y `PropositoArchivo.esFoto()`, que ya no se usaba.

## [Venta por página web] - 2026-11-25

### Agregado

- **"¿Cómo te piden?" suma "Por página web"** y la pregunta **Página web** (tipo nuevo `WEB`): obligatoria si se elige ese canal, se guarda sin "https://", "www." ni la barra final, y se valida como dirección (por ejemplo `dulceencanto.pe` o `dulceencanto.com.pe/pedidos`).
- **El cierre del video muestra la página web** junto al WhatsApp, y el llamado "Pide en nuestra web" (prioridad después de WhatsApp). El storyboard la muestra en el cierre.
- Prueba `laPaginaWebSeGuardaSinProtocoloYSePideSiSeEligioElCanal`.

## [Logo sin medidas] - 2026-11-25

### Cambiado

- **El logo solo debe ser PNG y pesar hasta 5 MB:** ya no se piden 200 px en el lado menor ni se limita a 4000 px por lado, ni en el navegador ni en el backend. Sigue el límite general contra imágenes enormes (8000 px por lado o 40 megapíxeles) y el aviso, que no bloquea, de un logo sin fondo transparente. Se quitó el error `LOGO_MUY_PEQUENO`.

## [Sin CI en GitHub Actions] - 2026-11-25

### Quitado

- El workflow `.github/workflows/ci.yml`: GitHub tenía bloqueadas las Actions de la cuenta por facturación y cada push fallaba. Antes de integrar se corre en local `mvnw verify`, `npm run lint` y `npm run build` (ADR 0023).

## [Guion flexible] - 2026-11-25

Videos menos de plantilla y más creativos, pedidos por el usuario para la demo. Decisiones en el ADR 0022.

### Agregado

- **Gemini ve las fotos del producto** (adjuntas al pedir el guion, reducidas a 1024 px) y elige qué foto usa cada toma: puede usar todas, solo algunas o una sola.
- **Cuatro estructuras** que elige la IA (`plantilla.json`), siempre de 15 s y con el gancho primero: Rápida (4 tomas de 3 s), Clásica (3 de 4 s), Historia (2 de 6 s) y Plano único (1 de 8 s con cierre de 7 s).
- **Tres niveles de creatividad** (`movimientos.json`): Producto, Ambiente (el producto aparece en la vitrina, una mesa…) y Origen (los ingredientes de la foto cayendo o flotando), con sus prohibiciones propias.
- **La IA escribe la toma de cada plano** (en inglés para Veo y en español para el storyboard) y la idea del video. El storyboard muestra la idea, la estructura y la creatividad, y "Toma: …" en cada plano.
- Las tomas que no son el gancho pueden ir **sin texto** ("Agregar texto" en el storyboard).
- **Cada clip pide su duración** (Veo: 4, 6 u 8 s, parámetro `duracionesClip`) y el costo se registra con ella.
- **Migración `V10`:** fotos `FOTO_1` a `FOTO_3`, `plano.segundos`, `plano.toma`, `plano.descripcion_toma`, `video.estructura`, `video.creatividad` y `video.idea`.
- **Migración `V11`:** Veo 3.1 Fast y Veo 3.1 (estándar) en Google Cloud, con la configuración de Veo 3.1 Lite; el plan Lite pasa a Veo 3.1 Lite.

### Cambiado

- **Fotos del producto:** la Foto 1 es obligatoria y la 2 y la 3 son opcionales, de cualquier ángulo (antes, entero, detalle y porción obligatorias). Un producto con su foto principal ya se puede usar en un video (RN-12), también al subirlo desde el chat.
- `guion.md` reescrito: director creativo que mira las fotos, elige estructura y creatividad, y hace que el texto del gancho tenga sentido con lo que se anima.

### Quitado

- La lista cerrada de movimientos en la respuesta del guion, el mínimo de planos con cámara 3D y la regla de no repetir el movimiento. Los 13 movimientos quedan como inspiración y para los videos anteriores.

## [Texto de los planos más legible] - 2026-11-14

### Cambiado

- **El texto de los planos se lee mejor** sobre fondos claros: letra de 96 a 64 px (antes de 76 a 52), contorno de 5 px al 60 % con sombra más marcada, y la franja oscura llega al 80 % y oscurece desde la mitad, donde va el texto. Comprobado recomponiendo el video de prueba con Veo.

## [Veo con clave de API de Google Cloud] - 2026-11-14

### Agregado

- **Google Cloud acepta una clave de API** además del JSON de la cuenta de servicio (`autoreel/google-cloud`). Con la clave, el ID del proyecto va en el parámetro `proyecto` del modelo (no es secreto). Sin proyecto, Gemini (Google Cloud) usa el modo exprés; Veo lo exige.
- **"Probar conexión" de Veo con clave de API**: consulta una tarea inexistente, sin costo, y distingue una clave o proyecto rechazados (401/403) de uno válido.
- Ajustes → Integraciones: la ayuda y el cuadro de Google Cloud piden "Clave de API o contenido del archivo JSON".
- Pruebas: `VeoGeneradorDeClipsTest` (la clave va en `x-goog-api-key` con el proyecto de los parámetros y sin token; falta de proyecto; prueba con 404 y con 403).

## [Foto del local desde 480 px] - 2026-11-12

### Cambiado

- **La foto del local acepta desde 480 px** en el lado más corto (antes 720). Solo es el fondo oscurecido del cierre y no pasa por la IA. Las fotos de producto siguen pidiendo 720 px (RN-11). El backend (`VerificadorDeImagenes.LADO_MENOR_FOTO_LOCAL`) y el navegador (`imagenes.ts`) usan el mismo mínimo; prueba nueva `laFotoDelLocalAceptaDesde480Pixeles`.

## [Calidad del video] - 2026-11-12

Cambios pedidos por el usuario al revisar un video real. Las frases salían feas o copiadas, el cierre mostró como precio una orden escrita en el chat ("no menciones precio…") y los clips solo se acercaban o se alejaban. La música no cambia. Decisiones en el ADR 0021.

### Agregado

- **El cierre lo escribe la IA.** El guion trae un objeto `cierre` con:
  - `precio`: solo si el negocio escribió uno real, resumido con sus mismos números y moneda, por ejemplo "S/ 65 la torta entera";
  - `frase`: un gancho de hasta 6 palabras que va en grande cuando no hay precio, por ejemplo "Recién salidas del horno";
  - `ubicacion`: opcional, un lugar más preciso que el distrito tomado de lo que dijo el negocio, por ejemplo "Plaza Lima Sur, Chorrillos".

  Una instrucción como "no menciones precio" nunca se muestra. En el storyboard y en la revisión se editan el precio y la frase ("Editar precio y frase", `FRASE_MUY_LARGA`).
- **Movimientos de cámara 3D** en el paquete de nicho: `ORBITA_FRONTAL`, `ARCO_HEROICO`, `MACRO_DETALLE`, `GRUA_REVELADO`, `PARALAJE_LATERAL` y `DIAGONAL_ENFOQUE`.
  - Al menos 2 de los 3 planos usan uno de ellos (`camara3d`, `minimoPlanosCamara3d`), y los tres no repiten el mismo movimiento.
  - Los arcos llegan como máximo a 60°.
- **`movimientos.json`** suma tres campos con el prompt del modelo de video:
  - `plantillaDeToma`: el envoltorio en inglés, con `{instruccion}`.
  - `prohibiciones`: lo prohibido, en frases.
  - `negativos`: lo mismo como lista, para el prompt negativo.

  Gemini Omni Flash y Veo reciben el mismo prompt: Omni con "Avoid: …" al final y Veo con `negativePrompt`.
- **Reintentos automáticos del guion.** Si el proveedor de texto falla o no está configurado, el video sigue en "Preparando propuesta" y se reintenta cada 45 s durante 5 minutos. Luego pasa a error con "No pudimos escribir tu guion con IA. Inténtalo de nuevo en un rato."
- **Migración `V9`:** `plano.frase`, `video.guion_iniciado_en` (inicio del plazo de reintentos) y `video.error_definitivo` (un error que no se arregla reintentando, como un producto sin fotos).
- **Pruebas** (268 en el backend):
  - validador: cierre, precio frente a instrucción, ubicación, variedad y cámara 3D;
  - integración: reintentos del guion y "Reintentar" sin consumo;
  - paquete: 13 movimientos y el prompt de toma;
  - composición: fundidos con 15 s y 450 cuadros exactos.

### Cambiado

- **Guion publicitario** (`guion.md`):
  - La IA escribe como el copywriter de la pastelería. Toma las respuestas del negocio como indicaciones, no como textos para copiar, y corrige la ortografía y las tildes.
  - Cada plano tiene su papel: enganchar, presentar y rematar el antojo.
  - Incluye ejemplos buenos y malos.
- **"Reintentar"** (llegó con el PR #12 para los videos que fallaron al generarse) también sirve si falló el guion. La propuesta se vuelve a escribir y **no usa el video del día** ("Volveremos a escribir tu propuesta. No usa tu video de hoy."). No se ofrece si el error no se arregla reintentando.
- **Movimientos anteriores:** se conservan sus ids. Los acercamientos y deslizamientos son ahora movimientos reales de cámara (no zoom), y los efectos suman un arco de cámara. Ya no existe el límite de 15° ni la prohibición de "cortes de cámara", que cubre "una sola toma continua".
- **Composición:**
  - Fundido de 0,3 s entre todos los planos, en lugar del corte directo, manteniendo los 15 s exactos.
  - Textos en el tercio inferior, sobre una franja oscura degradada, con entrada animada.
  - Cierre con el logo en una insignia redonda, el texto principal en grande, el llamado en una píldora del color de marca, y la ubicación y el WhatsApp más chicos.
  - Sin foto del local, el fondo del cierre es el último cuadro del plano 3, desenfocado y oscurecido (antes, un degradado de los colores de marca).
  - Más nitidez: escalado `lanczos`, `unsharp` suave y CRF 20.
- El aviso "Está tardando más de lo normal" se cuenta desde el inicio del guion en curso, no desde la creación del video.
- **Especificación:** cambian RNF-09, 7.1, 7.4, 7.5, 8.0, 8.1, 8.2, 8.5, 9.1, 9.2, RN-21, RN-22, RN-25, RN-27, V19 y V20.

### Quitado

- **El guion de respaldo** (RN-25 anterior), que copiaba los textos del negocio, y el aviso "Preparamos una propuesta básica…" (`avisoDeRespaldo`).
- En `plantilla.json`: `respaldoDesde`, `textoDeRespaldo`, `ganchosDeRespaldo`, `descripcionDeRespaldo`, `descripcionFijaDeRespaldo` y `avisoDeRespaldo`.
- Las columnas `video.guion_de_respaldo` y `video.motivo_respaldo` quedan en la base de datos solo para los videos anteriores.

### Pendiente

- Probar con 2 o 3 videos reales de Gemini Omni Flash que los arcos no deformen el producto. Si no convence, se puede cambiar a Veo 3.1 Fast desde el panel, sin programar.
- La facturación de Google AI Studio debe estar activa: sin Gemini ya no hay propuesta.

## [Documentación al día] - 2026-11-06

### Cambiado

- **README:** el estado del proyecto, la clave de AI Studio (sin ella no se crean videos; también se puede pegar en el panel), las funciones del administrador y el número de pruebas.
- **`.env.example`:** el comentario de `GEMINI_API_KEY` ya no menciona el respaldo con FFmpeg.
- **Panel:** el detalle del negocio ya no muestra "Planos con respaldo" (`planosConRespaldo`), que siempre valía 0 en los videos nuevos (ADR 0020).
- **Chat:** los ejemplos de la primera pregunta y de "¿Algo más?" ya no hablan de fechas especiales ni usan frases prohibidas.
- **Código:** se corrigieron comentarios desactualizados y la versión de OpenAPI pasa a `fase-7`.

## [Revisión del flujo del negocio] - 2026-11-06

Cambios pedidos por el usuario al probar el flujo del negocio desde el primer ingreso.

### Agregado

- **Onboarding:** especialidad, clientes principales y "¿Cómo te piden?" tienen un chip **"Otros"**. Abre un campo para escribir la opción del negocio, de hasta 40 caracteres (una característica, no una oración). El texto se guarda entre los valores, llega al guion y se ve en el panel.
- **Chat:**
  - La caja de texto aparece también en la primera pregunta. Si el negocio escribe en lugar de tocar un botón, su texto se guarda (`tipoVideoLibre`) y llega al guion como contexto, con la forma de "Producto estrella".
  - Cada pregunta muestra un ejemplo corto de respuesta.

### Cambiado

- **Sin respaldo sin IA para los clips** (sección 8.5):
  - Si un clip falla dos veces, una regeneración conserva el clip anterior, no descuenta la regeneración y avisa.
  - Un video nuevo pasa a error y devuelve el video del día.
  - Sin el modelo de video disponible, "Crear mi video" y el cambio de foto en la revisión se desactivan.
- **Fotos:** el mínimo baja a **720 px** en el lado menor (RN-11), lo que pide el clip de IA en 720p.
- **Chat:**
  - Va centrado.
  - El aviso dice "Este chat está diseñado para recibir respuestas, no para recibir preguntas" y se abre con un botón "?" junto a la respuesta.
- La pregunta "¿Qué te hace distinto?" pasa a "¿Qué te diferencia?".

### Quitado

- **Temporadas en el catálogo:** no se piden ni se muestran. Un producto nuevo queda como "Todo el año" y el dato se conserva para retomarlas.

## [Fase 7 — Facturación] - 2026-11-06

Se adelantó a la fase 6 (Instagram sigue en pausa), a pedido del usuario tras revisar el panel.

### Agregado

- **Pagos** (RF-08, RN-42, V35): "Registrar pago" con fecha, monto, medio (transferencia, Yape, Plin, efectivo u otro) y nota, más el historial en el detalle.
  - El pago cubre la próxima fecha de pago, que avanza un mes conservando el día; si el mes no lo tiene, se usa el último día.
  - No se acepta una fecha futura.
- **Notificaciones** (RF-09, RN-44, RN-45, RN-57, V34, V36): campana con contador en el panel.
  - Una tarea diaria (00:10 de Lima, y también al arrancar) crea avisos de pago por vencer, que vence hoy y vencido, y una sugerencia de suspender a los 7 días de vencido. El negocio nunca se suspende solo.
  - Las fallas de un proveedor de IA crean un aviso por modelo y por día.
  - Ningún aviso se repite. Registrar el pago atiende los avisos de esa fecha.
  - Desde la campana se va directo a "Registrar pago".
- **Planes** (RF-10, RN-47): Ajustes → Planes para crear y editar planes, con sus videos por día, regeneraciones, modelos de texto y de video y precio de referencia, sin programar.
- **Cambiar plan** de un negocio (RN-49), con su monto mensual. Rige para los videos nuevos.
- **Integraciones y claves** (RF-11, RN-48, RN-56, V37, V38):
  - Modelos de IA con su estado, costo, clave y planes que los usan.
  - "Probar conexión" sin costo, activar y desactivar. No se desactiva un modelo que usa un plan activo o con negocios.
  - Agregar y editar modelos de adaptadores existentes.
- **Claves pegadas en Ajustes** (ADR 0018): el administrador pega o reemplaza la clave de AI Studio o el JSON de Google Cloud.
  - Se guardan fuera de la base de datos, en `credenciales/secretos-del-panel.json` (ignorado por git), y tienen prioridad sobre el `.env`.
  - Nunca se vuelven a mostrar: solo los últimos 4 caracteres o el correo de la cuenta de servicio.
- **Beneficios temporales** (RF-12, RN-50 a RN-53, V40, V41): otro plan durante un período de hasta 30 días, con motivo y sin cruzarse con otro beneficio. Al terminar, el negocio vuelve solo a su plan. Se puede terminar antes.
- **Costos** (RF-07, V32):
  - Nueva página Costos, con el costo estimado de IA por negocio y por mes (clips y guiones).
  - En el detalle del negocio, el costo del mes y el modelo y el costo de cada video.
- **Modelo de IA a la vista** (pedido del usuario): la lista y el detalle del negocio muestran el plan que rige hoy con sus modelos de video y de texto.
- **Entrar como el negocio** (ADR 0019): el administrador ve AutoReel tal como lo ve el negocio, con acceso completo salvo cambiar su contraseña.
  - Una franja fija lo indica, con "Volver al panel".
- **Migración `V8`:** `pago`, `beneficio_temporal`, `notificacion_admin`, el día de pago de la suscripción y el resultado de la última prueba de cada modelo.
- **Pruebas** (251 en total): fecha de pago, notificaciones, pagos, planes, integraciones, claves, beneficios, costos y entrar como el negocio.

### Cambiado

- RN-55 permite pegar las claves en el panel (ADR 0018). Se agrega RN-58 (entrar como el negocio).

## [Proveedores de Google] - 2026-11-05

### Agregado

- **Dos caminos de Google para texto y video**, elegibles desde la base de datos sin programar (RN-56):
  - **Google AI Studio (activo):** una sola clave (`GEMINI_API_KEY`) para el guion con Gemini y para los clips con **Gemini Omni Flash** (`gemini-omni-1.2-flash`, adaptador `GEMINI_OMNI`), por la API de interacciones en modo síncrono (con segundo plano como opción).
  - **Google Cloud (listo, inactivo):** una cuenta de servicio (`GOOGLE_CLOUD_CREDENCIAL_ARCHIVO`) para los clips con Veo y para el guion con **Gemini en Vertex AI** (adaptador `GEMINI_CLOUD`, endpoint `global`).
- El costo de un clip usa los segundos que informa el proveedor (tokens de video de Omni) cuando vienen.
- **Migración `V7`:** los dos modelos nuevos, Veo y Gemini Cloud inactivos con el secreto `autoreel/google-cloud`, y el plan Lite con Gemini Omni Flash para el video. Los videos ya creados conservan su modelo (RN-54).
- **Pruebas** (234 en total): adaptadores de Omni y de Gemini en Google Cloud contra servidores simulados, y la generación de punta a punta con Omni.

### Cambiado

- La credencial de Google Cloud se llama `GOOGLE_CLOUD_CREDENCIAL_ARCHIVO` (la variable anterior, `VEO_CREDENCIAL_ARCHIVO`, sigue funcionando como respaldo) y sus propiedades pasan a `autoreel.ia.google-cloud`.
- El plazo total de la generación cuenta desde el último envío de cada plano, no desde la aprobación: con un proveedor síncrono, un video que espera su turno no pierde sus clips.

### Decisiones

- **Por ahora, todo con Google AI Studio** (decisión del usuario): la clave se crea en https://aistudio.google.com/apikey, en un proyecto con facturación activa porque Omni no tiene plan gratuito.

## [Fase 5 — Generación] - 2026-11-04

### Agregado

- **"Crear mi video"** (RF-22, RN-26, V22): aprobar el storyboard usa el video del día (día de Lima). Con el video del día ya usado, el botón se desactiva con "Ya usaste tu video de hoy. Mañana tienes uno nuevo."; al día siguiente se puede otra vez. Los videos no usados no se acumulan.
- **Generación de los clips** (RF-23) con Veo 3.1 Lite en Google Cloud (Vertex AI), a partir de la foto de cada plano y su movimiento de cámara. La credencial es el JSON de una cuenta de servicio, leído del archivo que indica `VEO_CREDENCIAL_ARCHIVO`, nunca del código ni de la base de datos (RN-55).
- **Plan de respaldo** (RN-30, V24): si un clip falla dos veces, no llega en 10 minutos o no hay credencial, ese plano usa un acercamiento lento de la foto hecho con FFmpeg y el video se entrega igual. Ninguna generación dura más de 20 minutos.
- **Composición del video final** (RN-31, V23): vertical 1080 × 1920, 30 cuadros por segundo, H.264 con AAC y 15 segundos exactos.
  1. Los textos de cada plano van dentro de la zona segura de Instagram, con la tipografía del estilo del negocio y un tamaño que se ajusta para que quepan.
  2. Fundido hacia el cierre: foto del local (o un degradado con los colores de la marca), logo, precio, llamado, distrito y WhatsApp.
  3. Música del estilo del negocio, con fundido al final.
  4. Las fotos se enderezan según la cámara y se recortan en vertical antes de usarse.
- **Pantalla "Creando tu video"** con mensajes que cambian y el avance de cada plano. Se puede salir: el video espera en "Mis videos", y la aplicación avisa "Tu video está listo".
- **Revisión del video** (RF-24): reproductor vertical y, por plano:
  1. "Regenerar este plano" (hasta 3 por video en el plan Lite, RN-28, V26). Una regeneración que falla no se cuenta y se conserva el clip anterior.
  2. "Reintentar con IA" en los planos que usaron el respaldo.
  3. Editar el texto o el precio vuelve a armar el video sin gastar regeneraciones (RN-29, V25).
  4. Cambiar la foto crea un clip nuevo y usa una regeneración.
- **Aprobar y descargar** (RF-25): "Aprobar mi video" y "Descargar" el MP4 con un nombre de archivo propio.
- **Devolución del video del día** (RN-27, V27): si el video no se puede armar por una falla del sistema, pasa a error y se devuelve el video del día. Si falla un cambio posterior, se conserva el video anterior con un aviso.
- **Costo de cada clip** por segundo (RN-32); el video registra Gemini y Veo 3.1 Lite como modelos usados en el plan Lite (V39).
- **Biblioteca de música** por nicho y estilo, cargada desde el paquete de nicho al arrancar (`musica.json`).
- **Tipografías por estilo** con licencia OFL en el paquete de nicho: Nunito (casero), Playfair Display (elegante) y Fredoka (divertido).
- **Panel de administración:** la lista muestra los videos del mes de cada negocio (RF-02) y el detalle, el consumo del mes y sus últimos videos con su estado, los planos con respaldo y el motivo de error (RF-05).
- **Migración `V6`:** `pista_musical`, `consumo_diario`, columnas nuevas de `video` y `plano`, y los datos del modelo Veo.
- **FFmpeg** como requisito del backend (`FFMPEG_PATH`); el CI lo instala con apt.
- **Pruebas** (220 en total): composición con FFmpeg real (V23), adaptador de Veo contra un servidor simulado y 10 pruebas de integración de la generación (V22, V24, V25, V26, V27, V39, regeneración fallida, recomposición fallida, sin credencial, 10 minutos sin clip y aislamiento entre negocios, V08).

### Pendiente en fases siguientes

- **Publicar en Instagram** el video aprobado: fase 6. Hoy el video aprobado muestra "Muy pronto podrás publicarlo en Instagram desde aquí".
- **Editar la descripción y los hashtags:** todavía solo se muestran.
- **Aviso al administrador** cuando falla una integración de IA (RN-57) y beneficios temporales en el consumo diario: fase 7.
- **Precio por segundo de Veo:** sin confirmar en la página oficial; es un dato editable que se ajusta en la fase 7.
- **FFmpeg en el servidor y credenciales desde AWS Secrets Manager:** fase 8.
- **Música definitiva** (P-02): las tres pistas actuales son de relleno.
- **Prueba con Veo real:** cuando haya una cuenta de servicio de Google Cloud.

### Decisiones

- **Veo 3.1 en Google Cloud (Vertex AI):** Google cerró los Veo 3.1 *preview* de la API de Gemini el 22/10/2026. El plan Lite sigue con Veo 3.1 Lite (`veo-3.1-lite-generate-001`, en vista previa en Google Cloud); Veo 3.1 y Veo 3.1 Fast son GA. El modelo es un dato editable.
- **Sin credencial todavía:** el adaptador se probó contra un servidor simulado y, sin `VEO_CREDENCIAL_ARCHIVO`, todos los planos usan el acercamiento de FFmpeg.
- **Una regeneración que falla no se cobra** y conserva el clip anterior. Sin IA disponible, no se ofrece regenerar.
- **El video del día se devuelve en el día del error** (día de Lima), una sola vez.
- **Música y tipografías dentro del paquete de nicho**, como el resto del contenido del nicho.
- **FFmpeg instalado en la PC con winget** y en el CI con apt; en producción, en la imagen del servidor (fase 8).

## [Fase 4 — Guion] - 2026-11-04

### Agregado

- **Propuesta del video (storyboard)** (RF-21, RF-22): al terminar el chat, "Ver mi propuesta" abre el storyboard. Mientras se escribe el guion, "Estoy preparando tu propuesta…"; si tarda más de un minuto, un aviso de que se puede salir y volver.
  1. Gancho, producto y relleno: cada uno con su foto (detalle, entera, porción), el movimiento de cámara en palabras simples y su texto.
  2. Cierre armado por el sistema, sin IA: el precio tal como lo escribió el usuario (editable, hasta 40 caracteres; si es más largo, se propone recortado sin dejar la frase cortada), el llamado según los canales del negocio, el distrito y el logo sobre la foto del local o los colores de la marca.
  3. Descripción de la publicación y hashtags.
- **Edición del storyboard:** cambiar los textos con contador de palabras (V21: un texto por encima del límite muestra un error), cambiar la foto de un plano por otra del producto o por una nueva solo para ese video, y descartar la propuesta. "Crear mi video" se ve, pero se activa en la fase 5.
- **Mis videos:** nueva pestaña con las propuestas del negocio, las más recientes primero.
- **Guion con IA** (Gemini) a partir de las respuestas del chat, el perfil y la descripción del producto, con hasta 3 intentos. El modelo de texto se elige desde la base de datos (fábrica de proveedores) y la clave se lee de `GEMINI_API_KEY`, nunca del código ni de la base de datos (RN-55).
- **Validador del guion** (RN-21 a RN-24, V18, V19): planos y fotos de la plantilla, textos dentro de su máximo de palabras, sin precios ni promociones que el usuario no haya escrito (también en palabras, como "45 soles", y en los hashtags), sin palabras prohibidas del nicho ni del negocio, sin emojis ni caracteres de control en pantalla, textos de hasta 200 caracteres, descripción sin hashtags dentro y, con los hashtags, de hasta 600 caracteres y entre 5 y 8 hashtags con uno del distrito.
- **Guion de respaldo** (RN-25, V20): si la IA no responde, no hay clave o devuelve un guion inválido tres veces, el usuario igual recibe su propuesta, armada con sus respuestas y textos fijos del paquete de nicho, con un aviso para que la revise. Si el negocio prohibió una palabra de los textos fijos o de los hashtags base, se omite sin descartar el resto.
- **Paquete de nicho Pastelería:** plantilla de 4 planos, movimientos de cámara, vocabulario por estilo y las instrucciones del guion (`plantilla.json`, `movimientos.json`, `vocabulario.json`, `guion.md`), validados al arrancar.
- **Registro de costos** (RN-32): cada respuesta del modelo de texto guarda su costo.
- **El video guarda el plan y los modelos** con los que se creó (RN-54).
- **Migración `V5`:** `video`, `plano` y `registro_costo`.
- **Pruebas** (193 en total): validador del guion, guion de respaldo, recorte del precio del cierre, adaptador de Gemini contra un servidor simulado y 9 pruebas de integración del storyboard (V18, V19, V20, V21, sin clave, proveedor caído, proceso interrumpido, aislamiento y "Mis videos").

### Pendiente en fases siguientes

- **"Crear mi video"** (aprobar el storyboard, consumir el video del día con RN-26 y V22) y la generación de los clips: fase 5.
- **Editar la descripción y los hashtags** del storyboard: todavía solo se muestran.
- **Aviso al administrador** cuando falla una integración de IA (RN-57): por ahora queda en el registro de la aplicación; la notificación llega en la fase 7.
- **Credenciales desde AWS Secrets Manager:** fase 8.

### Decisiones

- **El cierre lo arma el sistema**, no la IA: así el precio siempre es el que escribió el usuario.
- **Sin clave de Gemini todavía:** el adaptador se probó contra un servidor simulado y, sin `GEMINI_API_KEY`, la propuesta usa el guion de respaldo.
- **"Mis videos" desde esta fase**, como base del historial de la fase 5.
- **Sin temporadas ni fechas especiales** en el guion, igual que en el chat (decisión de la fase 3).

## [Fase 3 — Chat] - 2026-11-04

### Agregado

- **Chat del video del día** (RF-19, RF-20): la pantalla principal del negocio. Preguntas fijas, sin IA, definidas en el paquete de nicho (`chat.json`, RN-16):
  1. Tipo de video: producto estrella, promoción, tortas por encargo o recién salido del horno.
  2. Producto: elegirlo del catálogo (solo activos y con sus tres fotos, V11) o subir uno nuevo en el momento.
  3. Qué lo hace especial hoy, con la descripción del producto como sugerencia.
  4. Precio o promoción: opcional, y obligatorio en una promoción (RN-20, V17).
  5. Algo más que quieras que se diga: opcional.
- **Agrupación de mensajes** (RN-17, V15): los mensajes enviados con menos de 4 segundos de diferencia forman una sola respuesta. El backend lleva el reloj; el frontend le avisa cuándo revisar.
- **Detección de preguntas** (RN-18, V16): si la respuesta tiene "?" o "¿", el chat recuerda que no responde preguntas y repite la suya. También pide más detalle si la respuesta es muy corta y que la resuma si pasa de 500 caracteres.
- **Producto subido desde el chat** (RN-14, V14): el usuario decide si lo guarda en su catálogo o lo usa solo para ese video. Si no lo guarda, no aparece en el catálogo.
- **Una conversación en curso por negocio** (RN-19): al volver, "¿Continuamos donde quedamos?" o "Empezar de nuevo".
- **Sin onboarding no se crean videos** (RN-09, V10).
- **Resumen final** con las respuestas, que serán la entrada del guion de la fase 4, y "Crear otro video".
- **Migración `V4`:** `conversacion`, `mensaje_chat` y `producto.en_catalogo`.
- **Pruebas** (125 en total): agrupación de mensajes, evaluación de respuestas, guion del chat y 16 pruebas de integración del chat (V10, V11, V14, V15, V16, V17, RN-19, aislamiento y concurrencia).

### Corregido

- En el celular, la barra de navegación del negocio aparecía arriba y tapaba el logo: ahora queda al pie.

### Decisiones

- **Sin fechas especiales ni temporadas en el flujo del video**, por decisión del dueño del producto: el chat no ofrece "Fecha especial" ni ordena el carrusel por temporada. V13 queda fuera del MVP y se retomará junto con el calendario de fechas especiales (RF-31).

## [Fase 2 — Negocio] - 2026-11-04

### Agregado

- **Paquete de nicho Pastelería** (`PaqueteNicho` / `PaquetePasteleria`): estilos, preguntas del onboarding y temporadas en `resources/nichos/pasteleria/`, validados al arrancar. Cálculo de temporadas vigentes y fechas especiales próximas (15 días), listo para el chat de la fase 3.
- **Almacenamiento de archivos** (`AlmacenDeArchivos` → `S3Almacen`):
  - Subida directa desde el navegador con URL firmada (tipo y tamaño exactos).
  - Verificación del contenido real (formato, medidas, transparencia del logo, orientación de la cámara, límites contra imágenes enormes o animadas).
  - Copia a una clave definitiva que nadie puede sobrescribir.
  - SeaweedFS en docker compose para desarrollo; Amazon S3 en producción sin cambiar código.
- **Onboarding y perfil** (RF-16, RF-17, RN-09): asistente de tres pasos en pantalla completa (marca, negocio, toque), que se retoma donde quedó. Logo PNG, dos colores con "Tomar del logo", estilo, preguntas del paquete, foto del local opcional. Edición en Ajustes.
- **Catálogo de productos** (RF-18, RN-10 a RN-13): nombre, descripción, temporadas y tres fotos (entero, detalle, porción) con imagen de ejemplo e indicaciones. Productos incompletos marcados; archivar y reactivar.
- **Fotos preparadas en el navegador:** se aplica la orientación de la cámara, se reducen a 2560 px y se quitan los metadatos (GPS).
- **Ajustes** del negocio: perfil y cambio de contraseña (RF-15).
- **Panel de administración:** el detalle del negocio muestra su perfil y su catálogo (RF-05).
- **Negocio de ejemplo** en el perfil `dev` (sección 16), con imágenes de relleno generadas.
- **Migración `V3`:** `perfil_negocio`, `producto` y `foto_producto`.
- **Pruebas** (93 en total): paquete de nicho y temporadas, validación de respuestas, verificador de imágenes (incluidos logos de paleta y PNG animados), adaptador S3 contra SeaweedFS real, e integración para V08, V11, V12, aislamiento de archivos entre negocios, reintento tras un guardado fallido, onboarding y catálogo.

### Pendiente en fases siguientes

- **V10, V13 y V14** se verifican con el chat (fase 3); la regla RN-09 ya está guardada en `onboardingCompleto`.
- **RN-14** (producto subido desde el chat sin guardarlo) llega con el chat.
- **RN-15** (detección de rostros con Rekognition) en la fase 9.
- **Limpieza de subidas abandonadas:** regla de expiración del bucket en la fase 8.

## [Fase 1 — Base] - 2026-11-03

### Agregado

- **Repositorio y monorepo:** `backend/` (Spring Boot 4.1.2, Java 21, Maven wrapper, paquete `com.autoreel`) y `frontend/` (React 19, TypeScript, Vite 8, Tailwind CSS 4).
- **Entorno local:** `docker-compose.yml` con PostgreSQL 17 y `.env.example` con las variables de todas las fases.
- **Base de datos con Flyway:**
  - `V1`: negocios y usuarios.
  - `V2`: modelos de IA, planes y suscripciones.
  - Datos iniciales: Gemini (texto), Veo 3.1 Lite (video) y el plan Lite (sección 16).
- **Autenticación (RF-01, RF-13, RF-14):**
  - JWT en una cookie `HttpOnly`, con protección CSRF y sesión de 8 horas.
  - Roles ADMIN y NEGOCIO verificados en el backend.
  - Contraseña temporal de 12 caracteres que vence a las 48 horas y obliga a crear una propia.
  - Reglas de contraseña (RN-04).
  - Bloqueo de 15 minutos tras 5 intentos fallidos.
  - Cierre de sesiones al reiniciar la contraseña o suspender el negocio (RN-01 a RN-08).
- **Panel de administración:**
  - Lista de negocios con búsqueda, filtro y color por estado de pago (RF-02, parcial).
  - Crear negocio con nicho, plan, monto mensual y fecha del primer pago, mostrando la contraseña temporal una sola vez (RF-03, RN-41).
  - Detalle del negocio (RF-05, parcial).
  - Reinicio de contraseña (RF-04).
  - Suspender y reactivar (RF-06, parcial).
- **Administrador inicial** creado desde `ADMIN_EMAIL` y `ADMIN_PASSWORD`.
- **Errores de la API** con la forma `{"codigo", "mensaje"}` en español, incluidos los de seguridad.
- **Documentación OpenAPI** con springdoc, solo en el perfil `dev`.
- **Endurecimiento del inicio de sesión:**
  - Los correos inexistentes se bloquean igual que las cuentas reales y responden en el mismo tiempo, para no revelar qué correos están registrados.
  - Los intentos simultáneos se cuentan uno a uno (bloqueo de fila).
  - El límite de 72 bytes de BCrypt se valida como regla de contraseña.
  - Los errores estándar de Spring MVC conservan su estado HTTP.
- **Frontend:** si la sesión termina en el servidor, la aplicación vuelve al inicio de sesión; los fallos de red se muestran con un mensaje en español y la opción de reintentar.
- **Pruebas** (45):
  - Reglas de contraseña, generador de contraseñas temporales, usuario y cálculo del estado de pago.
  - Integración con PostgreSQL real (Testcontainers) para V01 a V07, V09 y V33, bloqueo y su duración, desbloqueo al reiniciar, correos inexistentes, CSRF y datos iniciales.
- **CI con GitHub Actions** en cada push y pull request: compilación y pruebas del backend; lint y build del frontend.
- **Documentación:** `README.md`, `CLAUDE.md` y este changelog. `docs/` es local y no se versiona.

### Pendiente en fases siguientes

- **RF-02:** la columna "videos del mes" muestra "—" hasta la fase 5.
- **RF-05:** pagos, catálogo, videos y consumo aparecen como "Disponible en la fase N".
- **RF-06:** el cambio de plan llega en la fase 7.
