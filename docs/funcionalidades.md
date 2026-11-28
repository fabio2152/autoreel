# Funcionalidades de AutoReel

Catálogo de todo lo que hace el software, revisado contra el código al **2026-11-28**. Para cada funcionalidad se indica **qué hace**, **quién la usa**, **dónde está** en la aplicación y sus **reglas y límites**. Los pasos detallados y los mensajes de cada pantalla están en el [manual del negocio](manual-negocio.md) y el [manual del administrador](manual-administrador.md).

Los códigos entre paréntesis (RF-xx, RN-xx) son los requisitos y reglas de negocio de la [especificación](proyecto/especificacion.md). Todas las fechas y los "días" del sistema se cuentan en **hora de Lima** (`America/Lima`).

**Palabras que se usan en este documento:**

- **Toma:** cada parte animada del video. Hay 2, de 6 segundos cada una.
- **Plano:** el nombre que usa la pantalla para una toma (por ejemplo, el botón "Regenerar plano"). En el código, el cierre también es un plano.
- **Momento:** la palabra que usa el manual del negocio para una toma o para el cierre.
- **Clip:** el video corto que genera la IA para una toma.
- **Cierre:** los 3 segundos finales con el logo, el precio o la frase y los datos del negocio. Lo arma FFmpeg, sin IA.
- **Propuesta o storyboard:** la vista previa del video (la idea, las tomas y el cierre) que el negocio revisa antes de crearlo. **Aprobar la propuesta** es lo mismo que pulsar **Crear mi video**.

Los nombres técnicos (rutas, estados como `GUION_PENDIENTE`, nombres de archivos) se dejan entre comillas invertidas para quien quiera ubicarlos en el código; se pueden saltar sin perder el sentido.

## Contenido

1. [Qué es AutoReel en una página](#1-qué-es-autoreel-en-una-página)
2. [Actores](#2-actores)
3. [Funcionalidades del negocio (pastelería)](#3-funcionalidades-del-negocio-pastelería)
4. [Funcionalidades del administrador](#4-funcionalidades-del-administrador)
5. [Funcionalidades automáticas del sistema](#5-funcionalidades-automáticas-del-sistema)
6. [Ciclo de vida de un video](#6-ciclo-de-vida-de-un-video)
7. [Resumen de reglas y límites](#7-resumen-de-reglas-y-límites)
8. [Lo que el MVP no hace](#8-lo-que-el-mvp-no-hace)
9. [Detalles conocidos de la interfaz](#9-detalles-conocidos-de-la-interfaz)

---

## 1. Qué es AutoReel en una página

Una pastelería sin conocimientos de marketing entra a AutoReel, elige un producto de su catálogo, responde un chat corto y recibe un **Reel vertical de 15 segundos** listo para descargar y subir a Instagram.

El recorrido completo:

1. El **administrador** crea la cuenta del negocio y le entrega una contraseña temporal.
2. El **negocio** entra, crea su contraseña y completa su perfil de marca: logo, colores, estilo y datos del negocio.
3. Registra sus productos, cada uno con **una foto** y una descripción.
4. En el **chat del video del día** elige qué tipo de video quiere, el producto, la frase, el precio y algo extra.
5. **Gemini** mira la foto y escribe una **propuesta** (storyboard): la idea, dos tomas con su texto en pantalla, el cierre, la descripción de la publicación y los hashtags.
6. El negocio corrige los textos si quiere y toca **Crear mi video**.
7. **Veo** anima la foto en dos clips de video; **FFmpeg** los une con los textos, el cierre con el logo y la música.
8. El negocio revisa el video, puede cambiar textos o regenerar una toma, lo **aprueba** y lo **descarga** en MP4.

```mermaid
flowchart LR
    A[Admin crea el negocio] --> B[Negocio: perfil de marca]
    B --> C[Catálogo con foto]
    C --> D[Chat del video del día]
    D --> E[Gemini escribe la propuesta]
    E --> F[El negocio revisa y crea el video]
    F --> G[Veo anima la foto en clips]
    G --> H[FFmpeg arma el MP4 de 15 s]
    H --> I[Revisión, aprobación y descarga]
```

---

## 2. Actores

| Actor | Quién es | Cómo entra | Pantalla de inicio |
|---|---|---|---|
| **Negocio** | La pastelería cliente (rol `NEGOCIO`). Hay una cuenta de usuario por negocio. | Con el correo y la contraseña que le da el administrador. | `/` (Inicio, el chat). La primera vez, `/crear-contrasena` y luego `/bienvenida`. |
| **Administrador** | El dueño u operador de AutoReel (rol `ADMIN`). Hay **uno solo**. | Con `ADMIN_EMAIL` y `ADMIN_PASSWORD`, que se crean al arrancar el backend si no existe ningún administrador. | `/admin` (Negocios). |
| **Sistema** | Las tareas automáticas del backend: escribir guiones, pedir clips, componer videos, avisos de pago y costos. | No entra: trabaja en segundo plano. | — |

**Proveedores externos** (detrás de interfaces, se cambian sin tocar el resto del sistema): Google AI Studio (Gemini, texto), Google Cloud / Vertex AI (Veo, video), almacenamiento compatible con S3 (SeaweedFS en local, Amazon S3 en AWS) y FFmpeg (composición).

---

## 3. Funcionalidades del negocio (pastelería)

### N-01. Iniciar y cerrar sesión

- **Qué hace:** entra a AutoReel con correo y contraseña; la sesión se guarda en una cookie segura (JWT en cookie `HttpOnly`, con protección CSRF).
- **Quién:** negocio (y también el administrador, en la misma pantalla).
- **Dónde:** `/login`. Cerrar sesión: botón al final de **Ajustes**.
- **Reglas y límites:**
  - La sesión dura **8 horas** (`SESION_HORAS`). Al vencer, la app vuelve al login.
  - **5 intentos fallidos** bloquean la cuenta **15 minutos** (también con correos que no existen, para no revelar cuáles sí existen).
  - Un negocio **suspendido** no puede entrar: "Tu cuenta está suspendida. Comunícate con el administrador de AutoReel."
  - Al pie del login: "¿Olvidaste tu contraseña? Pide una nueva al administrador de AutoReel." No hay recuperación por correo.

### N-02. Crear la contraseña propia (primer ingreso)

- **Qué hace:** cambia la contraseña temporal que dio el administrador por una propia.
- **Quién:** negocio con contraseña temporal.
- **Dónde:** `/crear-contrasena` (aparece sola después del login).
- **Reglas y límites:**
  - La contraseña temporal vence a las **48 horas**.
  - La nueva: de **8 a 64 caracteres** (y como máximo 72 bytes, por BCrypt), con al menos **una letra y un número**, repetida igual y **distinta** de la actual.

### N-03. Onboarding: perfil de marca en 3 pasos

- **Qué hace:** reúne lo que la IA necesita para que los videos tengan la marca del negocio.
- **Quién:** negocio, una sola vez (después se cambia en Ajustes).
- **Dónde:** `/bienvenida`. Mientras no lo complete, no puede usar el resto de la app.
- **Pasos:**
  1. **Tu marca:** nombre comercial (hasta 120), **logo PNG** (idealmente transparente), **dos colores** (se pueden tomar del logo) y **estilo** de los videos: Casero, Elegante o Divertido. El estilo decide la tipografía, el tono de los textos y la música.
  2. **Tu negocio:** especialidad, clientes principales, ciudad y distrito, cómo le piden (WhatsApp, web, delivery, tienda), WhatsApp (obligatorio si eligió WhatsApp; celular peruano de 9 dígitos que empieza con 9, con o sin +51), página web (obligatoria si eligió web; hasta 80) y horario. Varias preguntas tienen la opción **"Otros"** para escribir una opción propia (hasta 40 caracteres).
  3. **Tu toque:** qué lo diferencia (hasta 80), **palabras prohibidas** que la IA nunca debe usar (hasta 300) y una **foto del local** opcional (se usa de fondo en el cierre del video).
- **Reglas:** las preguntas del paso 2 vienen del paquete de nicho (`onboarding.json`), no del código. Al terminar se ofrece registrar el primer producto.

### N-04. Catálogo de productos

- **Qué hace:** guarda los productos que se pueden mostrar en los videos.
- **Quién:** negocio.
- **Dónde:** **Catálogo** (`/catalogo`, `/catalogo/nuevo`, `/catalogo/:id`).
- **Reglas y límites:**
  - Cada producto tiene **nombre** (hasta 50), **descripción** (hasta 200; es lo único que la IA usa para hablar del producto) y **una sola foto**.
  - Un producto sin foto se marca **"Falta la foto"** y no aparece al crear videos.
  - Se puede **archivar** y **reactivar** (sin confirmación). Un producto archivado no aparece al crear videos. **No se pueden borrar** productos.
  - Pestañas **Activos** y **Archivados**, del más reciente al más antiguo.

### N-05. Subida y preparación de imágenes

- **Qué hace:** sube logo, fotos de productos y foto del local de forma segura y las deja listas para la IA.
- **Quién:** negocio (y el administrador, para el comprobante de pago).
- **Dónde:** onboarding, Ajustes, catálogo y el chat (producto nuevo).
- **Cómo funciona:** el navegador prepara la foto (corrige la orientación, reduce el lado mayor a **2560 px** y la convierte a JPEG, lo que **quita la ubicación GPS** y los metadatos). Luego pide al backend una **URL firmada** (válida 10 minutos), sube el archivo directo al almacenamiento y el backend **verifica** que el archivo sea de verdad una imagen del tipo declarado, que pertenezca al negocio y que no sea animada.
- **Reglas y límites:**
  - Fotos de producto y del local: **JPG, PNG o WebP de hasta 10 MB**.
  - Logo: **PNG de hasta 5 MB**, se sube tal cual.
  - Sin medidas mínimas. Máximo **8000 px por lado** y **40 megapíxeles**.
  - Una foto horizontal se acepta con un aviso: se recorta al formato vertical del Reel.
  - Las imágenes se muestran con enlaces de lectura que vencen en **1 hora**; algunas pantallas piden uno nuevo solas.

### N-06. Ajustes: perfil, contraseña y "¿Olvidaste tu contraseña?"

- **Qué hace:** cambia el perfil de marca, cambia la contraseña y avisa al administrador si olvidó la contraseña.
- **Quién:** negocio.
- **Dónde:** **Ajustes** (`/ajustes`).
- **Reglas y límites:**
  - El perfil usa los mismos campos del onboarding y **no puede quedar incompleto**.
  - **Cambiar contraseña** pide la actual y cierra las demás sesiones abiertas del negocio.
  - **¿Olvidaste tu contraseña?** envía al administrador un aviso con el correo, un WhatsApp opcional (hasta 20 caracteres) y un mensaje (hasta 200). Se envía **uno por negocio y por día**; si se repite, la pantalla responde igual. El administrador responde con una contraseña temporal nueva (no hay correos automáticos).
  - **Limitación:** el botón está dentro de Ajustes, así que **solo se puede usar con la sesión iniciada** (sirve, por ejemplo, desde un celular donde la sesión sigue abierta). En la pantalla de inicio de sesión solo aparece el texto "¿Olvidaste tu contraseña? Pide una nueva al administrador de AutoReel.": si el negocio no puede entrar, debe contactar al administrador por fuera de AutoReel (ver la sección 9).

### N-07. Chat del video del día

- **Qué hace:** reúne, con preguntas cortas, lo necesario para el guion del video.
- **Quién:** negocio.
- **Dónde:** **Inicio** (`/`).
- **Preguntas** (definidas en el paquete de nicho, `chat.json`):
  1. **¿Qué video quieres crear hoy?** Botones: Producto estrella, Promoción o Recién salido del horno. Un texto libre se toma como Producto estrella.
  2. **¿Qué producto mostramos?** Carrusel con los productos activos **con foto**, o **"Subir uno nuevo hoy"** (nombre, descripción y foto; se puede guardar en el catálogo o usar solo para este video).
  3. **¿Con qué frase quieres presentarlo?** Obligatoria; hay un botón para usar la descripción del producto.
  4. **¿Hay precio o promoción que quieras mencionar?** Opcional, pero **obligatoria si el video es una Promoción**.
  5. **¿Algo más que quieras que se diga?** Opcional.
- **Reglas y límites:**
  - Respuesta obligatoria: mínimo **3 caracteres**; cualquier respuesta: máximo **500**.
  - Respuestas que cuentan como "no": no, nop, ninguno, ninguna, nada, no hay, sin precio, no gracias y "-".
  - El chat **no responde preguntas**: una respuesta con "?" o "¿" se rechaza con un aviso.
  - Los mensajes enviados con **menos de 4 segundos** entre sí se juntan en una sola respuesta (el backend lleva el reloj).
  - Si sale a mitad, al volver puede **Continuar** o **Empezar de nuevo**.
  - Al terminar, el sistema crea el video y empieza a escribir la propuesta. Si el negocio no tiene plan activo: "Tu negocio no tiene un plan activo. Escríbenos para revisarlo."
  - Completar el chat **no gasta** el video del día; se puede crear más de una propuesta en el día.

### N-08. Propuesta (storyboard)

- **Qué hace:** muestra lo que escribió la IA antes de gastar nada, para que el negocio lo revise y lo corrija.
- **Quién:** negocio.
- **Dónde:** `/videos/:id`, al terminar el chat (botón **Ver mi propuesta**) o desde **Mis videos**.
- **Qué se ve:** la **idea** del video, dos tarjetas de toma ("1. Gancho · 6 s" y "2. Toma 2 · 6 s"), la tarjeta del **cierre** ("3. Cierre · 3 s", con precio o frase, llamado, ubicación, WhatsApp y web) y el **texto de la publicación** (descripción y hashtags).
- **Qué se puede editar:**
  - **Texto en pantalla** de cada toma: hasta **7 palabras** y 200 caracteres, sin emojis, sin saltos de línea y sin palabras prohibidas. El gancho es obligatorio.
  - **"¿Qué no quieres que aparezca?"** (correcciones) de cada toma: hasta 300 caracteres. Se aplican al crear el video.
  - **Cierre:** precio (hasta 40 caracteres) y frase (hasta 6 palabras y 40 caracteres).
- **Botones:** **Crear mi video** y **Descartar propuesta** (pide confirmación).
- **Mientras se prepara:** "Estoy preparando tu propuesta…". Si la IA falla, reintenta sola durante unos 5 minutos; si no lo logra, el video pasa a **Con problemas** y se puede **Reintentar sin gastar** el video del día.

### N-09. Crear el video

- **Qué hace:** manda a la IA a animar la foto y luego arma el video final.
- **Quién:** negocio.
- **Dónde:** botón **Crear mi video** en la propuesta.
- **Reglas y límites:**
  - **Gasta el video del día** (y un uso del beneficio, si el video se creó con uno).
  - Se desactiva si ya usó sus videos de hoy o si la IA de video no está disponible (sin clave o modelo inactivo).
  - La pantalla muestra el avance de cada toma (En espera, Creando el clip…, Listo) y del cierre, y se actualiza cada 5 segundos.
  - Si un clip no se logra, el video pasa a **Con problemas** y **se devuelve el video del día** (RN-27).

### N-10. Revisión del video listo

- **Qué hace:** permite ver el video, ajustarlo y decidir.
- **Quién:** negocio.
- **Dónde:** `/videos/:id` con el video en estado Listo.
- **Qué se ve:** la idea, el **reproductor**, el texto de la publicación y las tarjetas de las tomas y del cierre.
- **Qué se puede hacer:**
  - **Cambiar un texto, el precio o la frase:** el video se vuelve a armar (solo composición, sin IA y sin costo).
  - **Regenerar plano:** pide un clip nuevo para una toma, aplicando las correcciones escritas. Hasta **3 regeneraciones por video** en el plan Lite. Si falla, se conserva el clip anterior y **no se descuenta** la regeneración.
  - **Aprobar mi video** (sin confirmación).
  - **Descargar** el MP4.
  - **Descartar video** (pide confirmación; el video del día no se devuelve).

### N-11. Descargar el video

- **Qué hace:** descarga el MP4 final para subirlo a Instagram a mano.
- **Quién:** negocio.
- **Dónde:** botón **Descargar** en la revisión (estado Listo) o en un video **Aprobado**.
- **Reglas:** el enlace vence en **15 minutos**. El archivo se llama `autoreel-<producto>-<id del video>.mp4`.

### N-12. Mis videos

- **Qué hace:** lista los videos del negocio con su estado.
- **Quién:** negocio.
- **Dónde:** **Mis videos** (`/videos`).
- **Reglas:** muestra los **últimos 50**, con la foto, el producto, el tipo, la fecha y la etiqueta del estado. Se actualiza cada 5 segundos mientras alguno está en proceso.

### N-13. Aviso de video listo

- **Qué hace:** avisa dentro de la app cuando un video terminó ("Tu video de X está listo." con **Verlo**) o falló ("No pudimos terminar tu video de X." con **Ver detalle**).
- **Quién:** negocio.
- **Dónde:** encima de todas las pantallas del negocio, Inicio incluido.
- **Reglas:** consulta cada 15 segundos mientras hay un video creándose; funciona en la pestaña donde se vio el proceso. **No hay correos ni notificaciones push.**

---

## 4. Funcionalidades del administrador

### A-01. Lista de negocios

- **Qué hace:** muestra todos los negocios con su plan, su próximo pago, sus videos del mes, su estado y su último acceso.
- **Dónde:** **Negocios** (`/admin`).
- **Reglas:** ordenada por la próxima fecha de pago (la más cercana primero). Búsqueda por nombre o correo y filtro por estado de pago: Al día, Por vencer, Vence hoy o Vencido. Si hay un beneficio vigente, el plan muestra "(beneficio, quedan N usos)".

### A-02. Crear negocio y contraseña temporal

- **Qué hace:** crea en un solo paso el negocio, su perfil vacío, su suscripción y su usuario con una **contraseña temporal**.
- **Dónde:** botón **Crear negocio** en Negocios.
- **Reglas y límites:**
  - Campos: nicho (Pastelería), nombre (hasta 120), correo (único, hasta 254), plan activo, monto mensual (mayor que cero) y fecha del primer pago.
  - La contraseña temporal tiene **12 caracteres**, vence en **48 horas** y se muestra **una sola vez**, con un botón para **copiar un mensaje** listo para enviar al cliente (correo, contraseña y enlace de inicio de sesión).
  - Los días de aviso de pago son siempre **5** (no se cambian desde la interfaz).

### A-03. Detalle del negocio

- **Qué hace:** muestra todo sobre un negocio: datos, suscripción, pagos, beneficios, videos y costos del mes, perfil y catálogo.
- **Dónde:** `/admin/negocios/:id`.
- **Reglas:** el perfil y el catálogo son **de solo lectura** (incluye los productos archivados). Muestra los **últimos 20 videos** (fecha, estado, modelo de video, costo y motivo del error) y los **últimos 10 beneficios**. El administrador **no puede** editar el nombre, el correo ni el nicho del negocio, ver sus videos ni borrarlo.

### A-04. Reiniciar contraseña

- **Qué hace:** genera una contraseña temporal nueva (48 horas), cierra las sesiones del negocio y quita el bloqueo por intentos.
- **Dónde:** botón **Reiniciar contraseña** en el detalle (pide confirmación). También se llega desde la notificación de solicitud de contraseña.
- **Reglas:** no cambia la suspensión.

### A-05. Suspender y reactivar

- **Qué hace:** **Suspender** impide que el negocio entre y cierra sus sesiones. **Reactivar** le devuelve el acceso con su misma contraseña.
- **Dónde:** botones en el detalle del negocio (suspender pide confirmación).
- **Reglas:** la suspensión es **siempre manual**. El sistema solo la **sugiere** a los 7 días de un pago vencido (ver S-08).

### A-06. Registrar pago

- **Qué hace:** registra un pago del negocio y avanza su próxima fecha de pago un mes.
- **Dónde:** botón **Registrar pago** en el detalle o en una notificación de pago.
- **Reglas y límites:**
  - Fecha (no futura), monto (mayor que cero), medio (Transferencia, Yape, Plin, Efectivo u Otro), nota opcional (hasta 300) y **comprobante** opcional (JPG, PNG o WebP de hasta 5 MB).
  - Cada pago cubre la próxima fecha de pago y la avanza un mes, conservando el día de pago (o el último día del mes si es más corto).
  - Marca como leídos los avisos de pago del negocio de esa fecha y de fechas anteriores que sigan sin leer (por vencer, hoy, vencido y sugerencia de suspensión). Los avisos de integración y las solicitudes de contraseña no cambian.
  - Los pagos **no se editan ni se borran**. Un doble clic no paga dos veces.
  - **No hay cobro en línea**: el pago se recibe fuera de AutoReel (por ejemplo, Yape o transferencia) y aquí solo se registra.

### A-07. Cambiar plan

- **Qué hace:** cambia el plan y el monto mensual de la suscripción.
- **Dónde:** botón **Cambiar plan** en el detalle.
- **Reglas:** el plan debe estar activo. La fecha de pago no cambia. El cambio rige para los videos nuevos: cada video guarda el plan y los modelos con los que se creó (RN-54).

### A-08. Beneficios por usos

- **Qué hace:** regala al negocio una cantidad de videos con **otro plan** (por ejemplo, uno con un modelo de video mejor) sin cambiar su suscripción.
- **Dónde:** **Otorgar beneficio** y **Terminar** en el detalle.
- **Reglas y límites:**
  - De **1 a 30 usos** (5 por defecto), con un motivo obligatorio (hasta 300). El plan debe ser distinto del de la suscripción.
  - Solo **un beneficio vigente** a la vez.
  - Un uso se gasta al tocar **Crear mi video** y se devuelve si el video falla.
  - Estados: Vigente, Agotado o Terminado. Una propuesta creada con un beneficio agotado o terminado ya no se puede crear como video.
  - No cambia el monto ni la fecha de pago.

### A-09. Notificaciones (la campana)

- **Qué hace:** avisa al administrador de lo que necesita su atención.
- **Dónde:** la campana de la barra superior del panel.
- **Tipos:**
  - **Pago por vencer**, **pago hoy** y **pago vencido** (con atajo a Registrar pago).
  - **Sugerencia de suspensión** (7 días de vencido).
  - **Integración con error**: falló un modelo de IA (con enlace a Integraciones y claves).
  - **Solicitud de contraseña** de un negocio (con enlace a reiniciar la contraseña).
- **Reglas:** contador de no leídas (99+ como máximo), se actualiza cada 60 segundos y muestra **hasta 50**: primero las no leídas y luego las leídas, cada grupo de la más nueva a la más antigua. Se pueden marcar leídas una a una o todas.

### A-10. Costos de IA

- **Qué hace:** muestra cuánto se gastó en IA por mes y por negocio.
- **Dónde:** **Costos** (`/admin/costos`).
- **Qué se ve:** total del mes, costo de clips, costo de guiones, videos con costo, una tabla por negocio (del más caro al más barato) y un **gráfico** del costo acumulado día a día por negocio (con más de 6 negocios, colorea los 5 más caros y junta el resto en "Otros").
- **Reglas:** son **estimaciones** con el costo referencial de cada modelo (ver S-09). No permite meses futuros.

### A-11. Integraciones y claves de IA

- **Qué hace:** administra las claves de los proveedores de IA y los modelos que usa el sistema, **sin programar** y sin reiniciar el backend.
- **Dónde:** **Ajustes → Integraciones y claves** (`/admin/ajustes?seccion=integraciones`).
- **Claves:**
  - Una tarjeta por cada nombre de secreto que usa algún modelo (hoy `autoreel/gemini` y `autoreel/google-cloud`), con su origen (pegada en Ajustes, desde el archivo `.env` o sin configurar), una pista para reconocerla (nunca la clave completa) y los modelos que la usan.
  - **Pegar o cambiar** una clave (hasta 20 000 caracteres; acepta una clave de API o el JSON de una cuenta de servicio) y **quitar** la pegada en Ajustes.
  - La clave pegada en el panel tiene prioridad sobre la del `.env`. En local se guarda en `credenciales/secretos-del-panel.json`, fuera de git; en AWS, en Secrets Manager. **Nunca se guarda en la base de datos** (RN-55).
- **Modelos de IA:**
  - Agrupados en **Video** (clips) y **Texto** (guion), con proveedor, adaptador, identificador, costo, secreto, planes que lo usan y la última prueba.
  - **Probar conexión** (no genera contenido ni cuesta), **activar**, **desactivar**, **agregar** y **editar**.
  - Adaptadores que existen en el código: `GEMINI` y `GEMINI_CLOUD` (texto), `VEO` y `GEMINI_OMNI` (video). Un modelo nuevo de un proveedor ya integrado se agrega **sin programar** (RN-56).
  - Un modelo nuevo nace **inactivo**. Activar exige que la clave esté configurada. No se puede desactivar un modelo que usa un plan activo o con suscripciones (RN-48). **No se pueden borrar** modelos.

### A-12. Planes

- **Qué hace:** crea y edita los planes que se venden.
- **Dónde:** **Ajustes → Planes** (`/admin/ajustes?seccion=planes`).
- **Reglas y límites:** nombre único (hasta 40), descripción (hasta 300), **videos por día** (1 a 20), **regeneraciones por video** (0 a 20), modelo de texto y modelo de video (activos y del tipo correcto), precio de referencia opcional y casilla Activo. **No se pueden borrar** planes, solo desactivarlos. Los planes viven en la base de datos, no en el código.

### A-13. Entrar como el negocio

- **Qué hace:** permite ver y usar AutoReel exactamente como lo ve un negocio, para darle soporte.
- **Dónde:** botón **Entrar como el negocio** en el detalle. Arriba aparece una franja amarilla con **Volver al panel**.
- **Reglas:** lo que haga cuenta como del negocio (por ejemplo, crear un video gasta su video del día). No puede cambiar la contraseña del negocio ni pedir una temporal. No cambia el último acceso del negocio ni cierra su sesión. Funciona aunque el negocio esté suspendido. Cada entrada queda en el registro del backend.

---

## 5. Funcionalidades automáticas del sistema

### S-01. Generación del guion (propuesta)

- **Qué hace:** cuando termina el chat, el modelo de texto (**Gemini**) recibe la **foto del producto**, el perfil de marca, las respuestas del chat y las reglas del paquete de nicho, y devuelve un guion en JSON: la idea, las tomas (instrucciones de cámara en inglés para Veo y texto en pantalla en español), el cierre, la descripción de la publicación y los hashtags.
- **Cómo es el video:** siempre se usa el modo **"Historia con ambiente y movimiento"** (ADR 0025): estructura **Historia** (2 tomas de 6 s y un cierre de 3 s, hasta 7 palabras por toma) y creatividad **Ambiente**. En cada toma la cámara muestra el producto en un lugar bonito y creíble, y el producto hace **un solo movimiento** sobre una **pala para tortas** que entra por el borde, sin manos ni personas y sin girar. Otras estructuras (Rápida, Clásica, Plano único y Plano extendido) siguen en la plantilla del nicho, pero hoy ningún modo las usa.
- **Validación** (RN-21 a RN-23): el sistema rechaza un guion que no cumple las reglas, por ejemplo: tomas que faltan o sobran, textos con más palabras de las permitidas, precios fuera del cierre, palabras prohibidas del negocio o del nicho (como "el mejor"), afirmaciones como "sin azúcar" o "light" que el producto no declara, hashtags dentro de la descripción, menos de 5 o más de 8 hashtags, o descripción con hashtags de más de 600 caracteres.
- **Reintentos:** hasta 3 llamadas por intento en un plazo de 60 segundos; si el proveedor falla, el sistema vuelve a intentar cada 45 segundos durante unos **5 minutos**. No hay guion de respaldo sin IA.
- **Si falla:** el video pasa a ERROR con un motivo. Se puede reintentar sin gastar el video del día, salvo que el producto ya no exista o no tenga foto (error definitivo).

### S-02. Generación de los clips

- **Qué hace:** al tocar **Crear mi video**, el sistema pide al modelo de video (**Veo 3.1 Lite** en Google Cloud, plan Lite) un clip por toma, que empieza en la foto del producto. Antes del primer clip, si el negocio escribió correcciones, Gemini reescribe la toma una vez y devuelve lo que Veo debe evitar (negativos).
- **Reglas y límites:**
  - Clip vertical 9:16 a 720p, sin audio. Para una toma de 6 s se pide un clip de **8 s** (la duración más corta de Veo que cubre la toma más 1 s que se recorta al inicio).
  - Cada toma tiene **2 intentos**; cada intento espera el clip hasta **10 minutos**; el plazo total de una toma es de **20 minutos**.
  - Si una toma no consigue su clip, el video pasa a **ERROR** y se **devuelve el video del día** (y el uso del beneficio). Los clips ya pedidos se cobran igual.
  - Si las correcciones no se pudieron aplicar, el clip sale con la toma original y las correcciones quedan pendientes para una regeneración.
  - **No hay respaldo sin IA:** sin clave o con el modelo inactivo no se puede crear el video.

### S-03. Composición del video final

- **Qué hace:** con los clips listos, **FFmpeg** arma el MP4 final.
- **Resultado:** vertical **1080 × 1920**, **30 cuadros por segundo**, H.264 con audio AAC, **exactamente 15 segundos** (RN-31).
- **Qué agrega:** el texto de cada toma (con la tipografía del estilo, dentro de la zona segura de Instagram), fundidos entre tomas, el **cierre** (de fondo, la foto del local o el último cuadro desenfocado; encima, el logo, el precio o la frase, el llamado como "Pide por WhatsApp", la ubicación, el WhatsApp y la web) y la **música** del estilo del negocio, con fundido al final.
- **Reglas y límites:** cada composición tiene un máximo de **2 minutos** y **2 intentos**. Si falla la primera composición, el video pasa a ERROR y se devuelve el video del día. Si falla una recomposición (por un cambio de texto en la revisión), el video vuelve a Listo con su MP4 anterior y un aviso.
- **Nota:** la música incluida son **pistas de relleno** generadas para el proyecto, una por estilo; para uso comercial hay que reemplazarlas por pistas con licencia.

### S-04. Límites diarios y regeneraciones

- **Qué hace:** controla cuántos videos crea cada negocio por día y cuántas veces regenera tomas.
- **Reglas** (RN-26 a RN-28):
  - El **video del día** se gasta al tocar **Crear mi video** y al reintentar un video que falló al generarse.
  - Se **devuelve** si falla la generación o la composición.
  - El día es el de Lima y los videos no usados **no se acumulan**.
  - Las **regeneraciones** son por video (3 en el plan Lite). Una regeneración que falla no se cuenta, y tampoco si la corrección no se pudo aplicar.
  - El límite lo pone el plan del video (o el del beneficio con el que se creó).

### S-05. Procesamiento en segundo plano

- **Qué hace:** tres tareas programadas toman el trabajo pendiente desde la base de datos (sin colas externas, ADR 0004 y 0014):
  - **Guiones:** cada **3 segundos**.
  - **Clips:** cada **10 segundos**.
  - **Composición:** cada **10 segundos**.
- **Reglas:** cada tarea "reclama" un video por un tiempo (3 minutos los guiones, 5 minutos los clips) para que no lo procesen dos veces, y lo retoma si el backend se reinicia. Corren en hilos distintos para que una composición larga no frene lo demás.

### S-06. Notificaciones de pago

- **Qué hace:** una tarea diaria revisa todas las suscripciones y crea los avisos de pago para el administrador.
- **Cuándo:** todos los días a las **00:10 de Lima** y también al arrancar el backend.
- **Reglas** (RN-43): estado **Por vencer** si faltan 5 días o menos, **Vence hoy** el día del pago y **Vencido** después. No se duplican: hay un aviso por tipo, negocio y fecha de pago. Un negocio suspendido sigue recibiendo los avisos de pago.

### S-07. Avisos de integración

- **Qué hace:** cuando falla un modelo de IA (clave inválida, mal configurado o proveedor caído) al escribir un guion, pedir un clip o corregir una toma, el sistema crea una notificación **Integración con error** para el administrador.
- **Reglas:** una por modelo y por día. El mensaje se recorta a 300 caracteres y **nunca incluye la clave**.

### S-08. Sugerencia de suspensión

- **Qué hace:** a los **7 días** de un pago vencido, crea la notificación **Sugerencia de suspensión**.
- **Reglas:** solo si el negocio no está ya suspendido. **Nunca suspende solo**: la decisión es del administrador (A-05).

### S-09. Registro de costos

- **Qué hace:** registra el costo estimado de cada llamada a la IA y lo suma al video (RN-32).
- **Cómo se calcula:**
  - **Guion:** costo por solicitud del modelo de texto, por cada intento. La corrección de una toma cuenta como un guion más.
  - **Clip:** costo por segundo del modelo de video × segundos generados.
  - Con los valores sembrados, un video típico cuesta unos **US$ 0,81**: 2 clips de 8 s × US$ 0,05 por segundo (Veo 3.1 Lite) + US$ 0,01 del guion. Es un valor **referencial**, que el administrador ajusta en el panel.
- **Reglas:** cambiar el costo de un modelo no recalcula lo ya registrado. "Probar conexión" no registra costo. La composición con FFmpeg no tiene costo de IA.

### S-10. Seguridad

- Contraseñas guardadas con **BCrypt**. Sesión en cookie **`HttpOnly`** con JWT y protección **CSRF** (el frontend renueva el token y reintenta una vez).
- Cambiar la contraseña, reiniciarla o suspender el negocio **cierra las sesiones** abiertas.
- Cada negocio solo ve sus datos; el backend comprueba que cada archivo subido pertenezca al negocio.
- Las claves de IA **nunca** están en el código ni en la base de datos: se leen de variables de entorno, del archivo del panel o de AWS Secrets Manager (RN-55).
- Los errores siempre responden `{"codigo": "...", "mensaje": "..."}` en español, sin detalles internos.

### S-11. Datos iniciales

- **Al arrancar** (cualquier perfil): crea el **administrador** con `ADMIN_EMAIL` y `ADMIN_PASSWORD` si todavía no existe ninguno.
- **Migraciones Flyway** (`V1` a `V19`): crean las tablas y siembran el plan **Lite** y los modelos de IA.
- **Solo en el perfil `dev`** (local): crea el negocio de ejemplo **"Pastelería Dulce Encanto"** (Miraflores) con `DEMO_NEGOCIO_EMAIL` y `DEMO_NEGOCIO_PASSWORD`, con el onboarding completo, el plan Lite y 3 productos con imágenes de relleno (Torta Tres Leches de Fresa, Cheesecake de Maracuyá y Alfajores de Maicena). Su contraseña ya es propia, así que entra directo a Inicio.
- En el perfil `dev` también se publica la documentación de la API en Swagger: <http://localhost:8080/swagger-ui.html>.

### S-12. Paquete de nicho

- **Qué hace:** todo lo propio de las pastelerías vive en un paquete aparte, no disperso por el código (`backend/src/main/resources/nichos/pasteleria/`):
  - `onboarding.json`: preguntas del perfil.
  - `chat.json`: preguntas del chat.
  - `plantilla.json`: estructuras, modo de tomas, cierre y tipografías.
  - `movimientos.json`: movimientos de cámara, prohibiciones y negativos para Veo.
  - `vocabulario.json`: tonos por estilo y palabras prohibidas.
  - `guion.md` y `correccion-toma.md`: instrucciones para Gemini.
  - `musica.json`, `musica/` y `fuentes/`: música y tipografías.
  - `temporadas.json`: temporadas del Perú (no se usan en el MVP).
- **Para qué:** agregar otro rubro (por ejemplo, cafeterías) es crear otro paquete. Ver [la guía de nuevo nicho](proyecto/guias/nuevo-nicho.md).

---

## 6. Ciclo de vida de un video

Estados reales del enum `EstadoVideo` (`backend/src/main/java/com/autoreel/video/dominio/EstadoVideo.java`). `PROGRAMADO` y `PUBLICADO` existen en el enum para la publicación en Instagram, pero **ningún código los asigna** en el MVP.

```mermaid
stateDiagram-v2
    [*] --> GUION_PENDIENTE: termina el chat
    GUION_PENDIENTE --> STORYBOARD: Gemini escribe un guion válido
    GUION_PENDIENTE --> ERROR: no se logra el guion o el producto no tiene foto
    STORYBOARD --> GENERANDO: Crear mi video (gasta el video del día)
    STORYBOARD --> DESCARTADO: Descartar propuesta
    GENERANDO --> COMPONIENDO: todas las tomas tienen su clip
    GENERANDO --> ERROR: una toma sin clip (se devuelve el video del día)
    COMPONIENDO --> LISTO: FFmpeg arma el MP4
    COMPONIENDO --> ERROR: falla la primera composición (se devuelve el video del día)
    LISTO --> COMPONIENDO: cambia un texto, el precio o la frase
    LISTO --> GENERANDO: Regenerar plano
    LISTO --> APROBADO: Aprobar mi video
    LISTO --> DESCARTADO: Descartar video
    ERROR --> GUION_PENDIENTE: Reintentar (falló el guion, no gasta)
    ERROR --> GENERANDO: Reintentar (falló la generación, gasta otra vez)
    APROBADO --> [*]
    DESCARTADO --> [*]
```

Notas del diagrama:

- El guion "no se logra" cuando la IA no responde en unos 5 minutos, cuando su guion no cumple las reglas o por una falla interna; esos casos se pueden reintentar sin gastar.
- Una **regeneración** que falla no deja el video en ERROR: la toma conserva su clip anterior y el video vuelve a componerse y a **Listo** con un aviso.
- Una **recomposición** que falla (en la revisión) vuelve a **Listo** con el MP4 anterior.
- Un video en **ERROR definitivo** (el producto ya no existe o no tiene foto) no ofrece Reintentar: se crea otro video desde el inicio.
- Un video en ERROR no se puede descartar; queda en el historial.

| Estado (código) | Etiqueta para el negocio | Etiqueta para el admin | Qué significa | Qué puede hacer el negocio |
|---|---|---|---|---|
| `GUION_PENDIENTE` | Preparando propuesta | Preparando propuesta | La IA está escribiendo el guion. | Esperar. |
| `STORYBOARD` | Por revisar | Por revisar (propuesta) | La propuesta está lista; todavía no se gastó nada. | Editar textos, correcciones, precio y frase; **Crear mi video**; descartar. |
| `GENERANDO` | Creando video | Generando clips | Veo está creando los clips (también durante una regeneración). | Esperar. |
| `COMPONIENDO` | Creando video | Componiendo | FFmpeg está armando el MP4 (también tras un cambio de texto). | Esperar. |
| `LISTO` | Listo | Listo | El MP4 está listo para revisar. | Ver, cambiar textos, regenerar tomas, **aprobar**, **descargar** o descartar. |
| `APROBADO` | Aprobado | Aprobado | El negocio aprobó su video. Estado final. | **Descargar**. |
| `PROGRAMADO` | Programado | Programado | Reservado para Instagram. **No se usa en el MVP.** | — |
| `PUBLICADO` | Publicado | Publicado | Reservado para Instagram. **No se usa en el MVP.** | — |
| `ERROR` | Con problemas | Error | Falló el guion, los clips o la composición. Se muestra el motivo. | **Reintentar** (si se puede) o crear otro video. |
| `DESCARTADO` | Descartado | Descartado | El negocio lo descartó. Estado final. | Crear otro video. |

---

## 7. Resumen de reglas y límites

| Regla | Valor |
|---|---|
| Duración y formato del video | 15 s, 1080 × 1920, 30 fps, MP4 (H.264 + AAC) |
| Forma del video | 2 tomas de 6 s + cierre de 3 s |
| Palabras por toma / caracteres | Hasta 7 palabras y 200 caracteres |
| Frase del cierre / precio | Hasta 6 palabras y 40 caracteres / hasta 40 caracteres |
| Correcciones de una toma | Hasta 300 caracteres |
| Descripción + hashtags | Hasta 600 caracteres; de 5 a 8 hashtags |
| Videos por día (plan Lite) | 1 (no se acumulan) |
| Regeneraciones por video (plan Lite) | 3 |
| Intentos por clip / espera por clip / plazo por toma | 2 / 10 min / 20 min |
| Reintentos automáticos del guion | Unos 5 min, cada 45 s |
| Tiempo máximo de composición | 2 min, 2 intentos |
| Sesión | 8 horas |
| Bloqueo por intentos | 5 intentos, 15 minutos |
| Contraseña | 8 a 64 caracteres, con letra y número |
| Contraseña temporal | 12 caracteres, vence en 48 horas |
| Foto de producto y del local | JPG, PNG o WebP, hasta 10 MB |
| Logo | PNG, hasta 5 MB |
| Comprobante de pago | JPG, PNG o WebP, hasta 5 MB |
| Tamaño máximo de imagen | 8000 px por lado y 40 MP |
| Nombre / descripción de producto | 50 / 200 caracteres |
| Respuesta del chat | Mínimo 3 (si es obligatoria), máximo 500 caracteres |
| Agrupación de mensajes del chat | Menos de 4 s entre mensajes |
| URL firmada de subida / lectura / descarga | 10 min / 1 h / 15 min |
| Mis videos | Últimos 50 |
| Aviso de pago | 5 días antes |
| Sugerencia de suspensión | 7 días después del vencimiento |
| Beneficio | 1 a 30 usos, uno vigente a la vez |
| Plan | 1 a 20 videos por día, 0 a 20 regeneraciones |
| Campana del admin | Hasta 50 (primero las no leídas), cada 60 s |

---

## 8. Lo que el MVP no hace

| No incluido | Situación | Referencia |
|---|---|---|
| **Publicar en Instagram** (conectar la cuenta, publicar o programar) | Fuera del MVP. El negocio **descarga el MP4 y lo sube él mismo**. Los estados `PROGRAMADO` y `PUBLICADO` quedan reservados. | ADR 0026 (fase 6) |
| **Temporadas y fechas especiales** (Día de la Madre, Navidad…) y calendario de recordatorios | Fuera del MVP. `temporadas.json` existe en el paquete de nicho, pero el chat y el guion no lo usan. | ADR 0013 |
| **Otros nichos** (cafeterías, florerías…) | Solo existe el paquete **Pastelería**; la arquitectura está lista para agregar otros. | Guía de nuevo nicho |
| **Registro propio de negocios** | No hay; las cuentas las crea el administrador. | — |
| **Recuperar la contraseña por correo** | No hay correos. El negocio avisa al administrador desde Ajustes y este le da una temporal. | ADR 0026 |
| **Correos o notificaciones push al negocio** | No hay; solo el aviso dentro de la app. | — |
| **Cobro en línea** (tarjeta, pasarela de pago) | No hay; el administrador registra los pagos a mano. | — |
| **Elegir la forma del video** (número de tomas, estilo de cámara) | El chat no lo pregunta: siempre se usa "Historia con ambiente y movimiento". | ADR 0025 |
| **Varias fotos por producto** o cambiar la foto de una toma | Una sola foto por producto, que usan todas las tomas. | ADR 0026 |
| **Personas, manos o voz en off** en el video | El plan Lite no los permite: la IA no pone personas y no hay voz. | Plan Lite |
| **Video sin IA** (respaldo con la foto quieta) | No existe: sin IA de video no se crea el video. | ADR 0020 |
| **Borrar** negocios, productos, planes, modelos o pagos | No se borran: se archivan, se suspenden o se desactivan. | — |
| **Música con licencia comercial** | Las pistas son de relleno. | — |
| **Despliegue en la nube activo** | El despliegue en AWS se usó en la demostración y se borró el 2026-11-28. Hoy AutoReel se ejecuta en local. | ADR 0027, `proyecto/despliegue-aws.md` |
| **Integración continua (CI)** | No hay GitHub Actions; las pruebas se corren en local antes de integrar. | ADR 0023 |

---

## 9. Detalles conocidos de la interfaz

Pequeños detalles encontrados al revisar el código. No impiden usar la aplicación:

- En la pantalla **"Creando tu video"**, la fila del cierre dice siempre **"4. Cierre con tu marca"**, aunque con la forma actual el cierre es el momento 3 (`frontend/src/videos/Generacion.tsx`).
- El subtítulo del login dice "Tu Reel del día, hecho y **publicado** en dos minutos.", pero el MVP no publica en Instagram y el video tarda varios minutos (`frontend/src/auth/PaginaLogin.tsx`).
- El texto bajo el botón desactivado está siempre en singular ("Ya usaste tu video de hoy…"), aunque el plan tenga más de un video por día (`frontend/src/videos/PaginaStoryboard.tsx`).
- Un video descartado desde la revisión muestra "Descartaste esta propuesta.", aunque ya era un video (`frontend/src/videos/PaginaStoryboard.tsx`).
- Cuando un video queda en error y no se puede reintentar, el aviso repite el final: "El producto de este video ya no existe o no tiene foto. Crea otro video desde el inicio. Crea otro desde el inicio." La pantalla agrega " Crea otro desde el inicio." a un motivo que ya lo dice (`frontend/src/videos/PaginaStoryboard.tsx` y `ServicioGuion.MOTIVO_SIN_FOTOS`).
- En el perfil, la ayuda de la **foto del local** dice "Si no la subes, usaremos tus colores.", pero el video final no usa los colores: sin foto del local, el fondo del cierre es el último cuadro del último momento, desenfocado y oscurecido (`FfmpegComponedor`). Los colores solo se ven en la vista previa del cierre en la propuesta (`frontend/src/onboarding/SeccionesPerfil.tsx`).
- La ayuda de la tarjeta **Google AI Studio** en Ajustes dice que la clave "Sirve para el guion y los clips". Con el plan Lite que se crea al instalar, los clips usan Veo en Google Cloud; la clave de AI Studio solo sirve para los clips si se elige Gemini Omni Flash (`frontend/src/admin/SeccionIntegraciones.tsx`).
- **"¿Olvidaste tu contraseña?"** solo está dentro de Ajustes, con la sesión iniciada; un negocio que no puede entrar no llega a ese botón y debe contactar al administrador por fuera (`frontend/src/ajustes/PaginaAjustes.tsx` y `frontend/src/auth/PaginaLogin.tsx`).
