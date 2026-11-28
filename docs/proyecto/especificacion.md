# AutoReel — Especificación completa

> **AutoReel** es el nombre de la plataforma. Antes de lanzarla comercialmente, verificar que el nombre y el dominio estén disponibles y registrar la marca ante el Indecopi.

Plataforma web que permite a negocios pequeños, sin conocimientos de marketing, crear en pocos minutos un Reel de 15 segundos de sus productos a partir de sus propias fotos, con Inteligencia Artificial, y publicarlo directamente en Instagram.

*Cambio del 2026-11-28:* así se planteó la visión original. En el MVP entregado, la publicación en Instagram quedó fuera (ADR 0026): el negocio descarga el video MP4 y lo sube a Instagram por su cuenta, con la descripción y los hashtags que la IA le propone en el storyboard.

Cada rubro de negocio se atiende con un **paquete de nicho** propio. **El MVP incluye un solo nicho: pastelerías y postres.** Después se agregarán cafeterías, otros negocios de comida y, si se decide, florerías.

El MVP es parte de un curso universitario, pero la plataforma está pensada para convertirse en un negocio real con clientes. Por eso este documento prioriza una arquitectura que pueda crecer, sin sacrificar la simplicidad del primer lanzamiento.

---

## 0. Instrucciones para Claude Code

1. **Proyecto nuevo**, en un repositorio nuevo con dos carpetas: `backend/` (Java, Spring Boot) y `frontend/` (React).
2. **Sin TDD.** Desarrollo normal. Las pruebas automatizadas recomendadas de la sección 18 son pocas y se escriben después del código, solo para la lógica crítica.
3. **Respeta la arquitectura de la sección 12:** monolito modular en el backend, con los proveedores externos (IA, almacenamiento, Instagram, composición de video) detrás de interfaces, para poder cambiarlos sin tocar el resto.
4. **Los planes y los modelos de IA no se escriben en el código:** se leen de la base de datos (secciones 11 y 12). Agregar un plan o un modelo nuevo de un proveedor ya integrado no debe requerir programar.
5. **Todo lo propio del nicho** (preguntas, plantilla, movimientos, vocabulario, temporadas) vive en el **paquete de nicho Pastelería** (sección 7), nunca disperso por el código.
6. **Nunca escribas claves en el código ni en la base de datos.** Todas las credenciales (base de datos, Gemini, Meta, AWS) se leen de variables de entorno en desarrollo y de AWS Secrets Manager en producción. Los modelos de IA solo guardan el nombre del secreto que usan (RN-55). *Cambio del 2026-11-06 (ADR 0018):* el administrador puede pegar las claves de IA en Ajustes; se guardan fuera de la base de datos (archivo ignorado por git en desarrollo, Secrets Manager en producción).
7. **La base de datos se versiona con Flyway.** No uses `ddl-auto=update`.
8. **Código claro y simple:** nombres de dominio en español, sin abstracciones que no se usen.
9. **Trabaja por fases**, en el orden de la sección 19, y al terminar cada fase verifica sus casos de la sección 17.
10. Commits por funcionalidad (por ejemplo, `feat: catalogo de productos`), sin la línea de coautoría de Claude.
11. **Mantén la documentación de la sección 23** al día: cada fase termina con su documentación actualizada.
12. Si algo no está definido aquí, pregúntame antes de decidir.

---

## 1. El problema

Las pastelerías viven de lo visual y de Instagram, pero la mayoría son negocios pequeños que no tienen presupuesto para un community manager ni para producir video. Además:

- **Producir un Reel cuesta tiempo y conocimiento:** grabar, editar, escribir textos y elegir música.
- **La IA de video, usada sin control, produce resultados raros:** manos deformes, caras extrañas, letras ilegibles y productos que cambian de forma. Un negocio no puede publicar eso.
- **Las herramientas generales exigen saber qué pedir:** escribir instrucciones, elegir planos y entender de marketing.

## 2. La solución

Una plataforma **especializada en un solo nicho**, que decide casi todo por el usuario:

- **Parte de fotos reales** de los productos del negocio. La IA solo les da un movimiento suave; nunca inventa el producto. *Cambio del 2026-11-25 (ADR 0022):* la IA ve las fotos y escribe cada toma; puede llevar el mismo producto a otro lugar creíble (la vitrina, una mesa de cumpleaños) o hacer caer a su alrededor los ingredientes que se ven, pero el producto nunca cambia.
- **Usa una plantilla fija de 4 planos y 15 segundos,** pensada para evitar los errores típicos de la IA. *Cambio del 2026-11-25 (ADR 0022):* el video sigue durando 15 segundos, pero la IA elige entre cuatro estructuras de 1 a 4 tomas, más el cierre (sección 7.4).
- **Pide la información con un chat de preguntas fijas,** sin que el usuario tenga que saber de marketing.
- **Muestra un storyboard antes de generar,** para no gastar en videos que el usuario no quiere.
- **Publica directamente en Instagram,** con el texto y los hashtags ya escritos. *Fuera del MVP desde el 2026-11-25 (ADR 0026): el negocio descarga el video y lo sube a mano.*

## 3. Modelo de negocio

- **Cliente:** pastelerías y negocios de postres. Después se agregan cafeterías y otros negocios de comida, y si fuera necesario, florerías, cada uno como un paquete de nicho nuevo.
- **Venta asistida en el MVP:** el administrador crea cada negocio, le asigna un plan y una fecha de pago, y le entrega sus credenciales. No hay registro público ni pagos en línea: el cobro es manual y el administrador registra cada pago.
- **Suscripción mensual por plan.** El MVP tiene un solo plan, **Lite**: un video por día con los modelos más económicos. El sistema está preparado para agregar planes superiores (por ejemplo, **Pro**) que usen modelos de IA más avanzados.
- **Costo por video** de unos 0,60 dólares con el plan Lite (sección 15).

---

## 4. Actores

- **Administrador de la plataforma** (el dueño del producto): crea y gestiona los negocios, reinicia contraseñas, asigna planes y ve el uso y los costos de cada cliente.
- **Usuario del negocio:** la persona que el negocio designa para crear los videos. Cada negocio tiene **exactamente un usuario**.
- **Actores externos:** el proveedor de video con IA (Google Veo), el proveedor del modelo de lenguaje, Instagram (Meta) y AWS.

---

## 5. Requisitos

Prioridad: **M** = imprescindible para el MVP, **S** = importante, **C** = deseable, **F** = versión futura.

### 5.1 Administración

- **RF-01 (M).** El administrador inicia sesión y entra al panel de administración.
- **RF-02 (M).** El administrador ve la lista de negocios con su nombre, correo, nicho, plan, próxima fecha de pago, estado de pago, videos generados en el mes, estado y último acceso.
- **RF-03 (M).** El administrador crea un negocio eligiendo el nicho (solo "Pastelería" por ahora, marcado por defecto), el nombre, el correo del usuario, el plan (solo "Lite" por ahora), el monto mensual acordado y la fecha del primer pago. El sistema genera una contraseña temporal y la muestra una sola vez.
- **RF-04 (M).** El administrador reinicia la contraseña de un negocio: se genera una nueva contraseña temporal que el administrador entrega manualmente. *Cambio del 2026-11-25 (ADR 0026):* el negocio puede pedirla desde Ajustes con "¿Olvidaste tu contraseña?" (RF-15): se crea una notificación `SOLICITUD_CONTRASENA` en la campana y el administrador la reinicia con esta misma función. No hay recuperación por correo.
- **RF-05 (M).** El administrador entra al detalle de un negocio: perfil, suscripción, pagos, catálogo, videos y consumo.
- **RF-06 (S).** El administrador suspende o reactiva un negocio y le cambia el plan.
- **RF-07 (S).** El administrador ve el costo estimado acumulado de IA por negocio y por mes.
- **RF-08 (M).** El administrador registra cada pago recibido; la próxima fecha de pago avanza automáticamente un mes.
- **RF-09 (M).** El administrador recibe notificaciones en el panel cuando un cliente está por llegar a su fecha de pago, cuando la fecha es hoy y cuando el pago está vencido.
- **RF-10 (M).** El administrador gestiona los planes: cada plan define cuántos videos por día permite, cuántas regeneraciones por video, qué modelo de texto y qué modelo de video usa, y qué opciones de producción habilita. En el MVP existe solo el plan Lite, pero se pueden crear más sin programar.
- **RF-11 (M).** En los ajustes del panel, el administrador ve las **integraciones de IA**: los modelos disponibles, su tipo (texto o video), su costo de referencia y su estado; puede activarlos o desactivarlos y probar la conexión. *Hoy hay cuatro (ADR 0017): Gemini y Gemini Omni Flash por Google AI Studio (activos), y Gemini y Veo 3.1 Lite por Google Cloud (inactivos). Desde el 2026-11-06 también pega ahí las claves de los proveedores (ADR 0018).*
- **RF-12 (S).** El administrador otorga a un negocio un **beneficio temporal**: usar un plan superior durante un período (por ejemplo, el plan Pro por un día), como cortesía a clientes antiguos o por un inconveniente. *Cambio del 2026-11-25 (ADR 0026):* el beneficio ya no es por un período sino por una **cantidad de usos** (de 1 a 30, por ejemplo 5 videos con el plan Pro): cada video creado con el beneficio y aprobado gasta un uso (RN-50 a RN-53).

### 5.2 Acceso del negocio

- **RF-13 (M).** El usuario inicia sesión con su correo y la contraseña temporal, y el sistema lo obliga a crear y confirmar una contraseña propia.
- **RF-14 (M).** El usuario del negocio entra directamente a su negocio; solo el administrador ve el panel de administración.
- **RF-15 (S).** El usuario cambia su contraseña desde Ajustes. *Cambio del 2026-11-25 (ADR 0026):* debajo hay un botón **"¿Olvidaste tu contraseña?"** que abre una ventana con su correo, un WhatsApp opcional y un mensaje de hasta 200 caracteres; al enviarla, se avisa al administrador (una vez por día) para que le envíe una contraseña temporal (RF-04).

### 5.3 Perfil y catálogo

- **RF-16 (M).** En el primer ingreso aparece el onboarding en pantalla completa, con las preguntas del paquete de nicho y el aviso de que podrá cambiarlas en Ajustes.
- **RF-17 (M).** El usuario edita su perfil en Ajustes en cualquier momento.
- **RF-18 (M).** El usuario gestiona su catálogo: crea productos con nombre, descripción y tres fotos; los edita y los archiva. *Cambio del 2026-11-06:* la temporada no se pide en el MVP (cada producto queda como "Todo el año"; ADR 0013). *Cambio del 2026-11-25 (ADR 0022):* solo la **Foto 1** (principal) es obligatoria; la Foto 2 y la Foto 3 son opcionales (sección 7.2). *Cambio del 2026-11-25 (ADR 0026):* cada producto tiene **una sola foto**.

### 5.4 Creación del video

- **RF-19 (M).** La pantalla principal es un chat de preguntas fijas, sin IA, que reúne la información del video del día.
- **RF-20 (M).** En el chat, el usuario elige un producto del catálogo (primero los de temporada) o sube uno nuevo ese día, con la opción de guardarlo en el catálogo.
- **RF-21 (M).** Con las respuestas, el perfil y las fotos, el sistema genera un guion y muestra el storyboard de 4 planos. *Cambio del 2026-11-25 (ADR 0022):* el storyboard tiene de 1 a 4 tomas, según la estructura que eligió la IA, más el cierre, y muestra la idea del video.
- **RF-22 (M).** El usuario ajusta los textos o cambia la foto de un plano, y aprueba el storyboard. *Cambio del 2026-11-25 (ADR 0026):* ya no se cambia la foto de un plano. En cada toma, el usuario edita el texto y escribe **correcciones** (lo que no quiere que aparezca, hasta 300 caracteres); se aplican al crear el video (sección 8.4).
- **RF-23 (M).** El sistema genera los clips con IA, compone el video con la plantilla y avisa cuando está listo.
- **RF-24 (M).** El usuario ve el video, regenera un plano específico o edita un texto, y lo aprueba. *Cambio del 2026-11-25 (ADR 0026):* "Regenerar plano" está dentro de la edición del plano, después de guardar el texto o las correcciones; el texto de la publicación se muestra justo debajo del video.
- **RF-25 (M).** El usuario descarga el video.
- **RF-26 (M).** El usuario ve el historial de sus videos con su estado.

### 5.5 Publicación

- **RF-27 (M).** El usuario conecta su cuenta profesional de Instagram. *Cambio del 2026-11-25 (ADR 0026):* **fuera del MVP (futuro)**.
- **RF-28 (M).** El usuario publica el video como Reel en Instagram, con el texto y los hashtags generados, que puede editar. *Cambio del 2026-11-25 (ADR 0026):* **fuera del MVP (futuro)**. Por ahora el usuario descarga su video (RF-25) y lo sube a mano.
- **RF-29 (S).** El usuario programa la publicación para una fecha y hora. *Fuera del MVP desde el 2026-11-25 (ADR 0026), como RF-27 y RF-28.*
- **RF-30 (F).** Publicación en una página de Facebook.

### 5.6 Futuro

- **RF-31 (S).** Calendario de fechas especiales con recordatorios ("Faltan 10 días para el Día de la Madre").
- **RF-32 (F).** Opciones de producción personalizables (sección 8.6).
- **RF-33 (F).** Nuevos paquetes de nicho: cafeterías, comida, florerías.
- **RF-34 (F).** Pagos en línea y registro público.

### 5.7 Requisitos no funcionales

- **RNF-01, simplicidad.** Crear un video, desde el chat hasta la aprobación del storyboard, toma menos de 2 minutos para el usuario.
- **RNF-02, calidad.** Ningún video muestra personas, manos ni texto generados por IA.
- **RNF-03, móvil primero.** Toda la interfaz del negocio funciona cómodamente en el celular.
- **RNF-04, seguridad.** Contraseñas con BCrypt, sesión con JWT en una cookie `HttpOnly` y `Secure`, tokens de Instagram cifrados en la base de datos, y permisos verificados en el backend.
- **RNF-05, aislamiento.** Ningún negocio puede ver ni modificar datos de otro.
- **RNF-06, privacidad.** Los datos personales se tratan conforme a la Ley 29733 de Protección de Datos Personales.
- **RNF-07, intercambiabilidad.** Cambiar de proveedor de video o de modelo de lenguaje solo requiere un adaptador nuevo.
- **RNF-08, trazabilidad de costos.** Cada llamada a un proveedor de IA registra su costo estimado.
- **RNF-09, robustez.** Si la IA falla, el sistema no pierde el video del día ni cobra regeneraciones fallidas (sección 8.5). *Cambio del 2026-11-06:* ya no se entrega un video con planos sin IA. *Cambio del 2026-11-12 (ADR 0021):* tampoco hay guion sin IA. Si el modelo de texto falla, el guion se reintenta solo durante unos minutos y, si sigue fallando, el video queda en error y el usuario lo puede reintentar sin gastar su video del día (sección 8.1).

---

## 6. Flujos principales

### 6.1 Administrador

1. Inicia sesión y entra a `/admin`. La campana de notificaciones muestra los pagos por vencer, de hoy y vencidos.
2. Ve la lista de negocios y puede buscar por nombre o correo, o filtrar por estado de pago.
3. **Crear negocio:** elige el nicho, escribe el nombre y el correo, elige el plan, escribe el monto mensual y la fecha del primer pago, y confirma. El sistema muestra la contraseña temporal **una sola vez**, con un botón para copiarla junto con el enlace de la aplicación.
4. **Registrar un pago:** desde la notificación o el detalle del negocio, indica la fecha, el monto y el medio de pago. La próxima fecha de pago avanza un mes.
5. **Reiniciar contraseña:** desde el detalle del negocio, genera una nueva contraseña temporal y se la entrega al cliente.
6. **Otorgar un beneficio temporal:** desde el detalle del negocio, elige el plan, el período y el motivo.
7. **Gestionar planes e integraciones** desde los ajustes del panel.

### 6.2 Primer ingreso del negocio

1. Abre el enlace e inicia sesión con su correo y la contraseña temporal.
2. El sistema le pide crear su contraseña y confirmarla.
3. Aparece el onboarding en pantalla completa, en tres pasos, con el aviso: "Podrás cambiar estos datos cuando quieras en Ajustes".
4. Al terminar, el sistema le sugiere registrar sus primeros productos en el catálogo, y luego llega al chat.

### 6.3 Video del día

1. El chat hace sus preguntas fijas (sección 7.3).
2. El sistema genera el guion y muestra el storyboard.
3. El usuario ajusta y aprueba.
4. El sistema genera los clips, compone el video y lo avisa.
5. El usuario revisa, regenera un plano si hace falta y aprueba.
6. Publica en Instagram, lo programa o lo descarga. *Desde el 2026-11-25 (ADR 0026), en el MVP solo lo descarga: la publicación en Instagram es futura.*

```mermaid
flowchart LR
    A[Chat de preguntas] --> B[Guion con IA]
    B --> C[Storyboard]
    C -->|Ajusta| C
    C -->|Aprueba| D[Clips con Veo]
    D --> E[Composición<br/>con plantilla]
    E --> F[Revisión]
    F -->|Regenera un plano| D
    F -->|Aprueba| G{Publicar}
    G --> H[Instagram ahora]
    G --> I[Programar]
    G --> J[Descargar]
```

---

## 7. Paquete de nicho: Pastelería

Todo lo de esta sección se implementa como **un paquete**: una clase `PaquetePasteleria` que implementa la interfaz `PaqueteNicho`, más archivos de configuración en `resources/nichos/pasteleria/`. Un nicho nuevo es otro paquete, sin cambiar el resto del sistema.

La interfaz `PaqueteNicho` expone: el identificador y el nombre del nicho, las preguntas del onboarding, el guion del chat, la plantilla de video, los movimientos permitidos, las reglas de vocabulario, las temporadas y fechas especiales, la biblioteca de música por estilo y las instrucciones base para el modelo de lenguaje y para el modelo de video.

### 7.1 Onboarding (perfil del negocio)

**Paso 1, tu marca:**

1. **Nombre comercial**, ya escrito desde el panel de administración (obligatorio).
2. **Logo**, PNG con fondo transparente (obligatorio).
3. **Dos colores de marca**, con un selector y la opción "tomar del logo" (obligatorio).
4. **Estilo**, con botones: casero, elegante o divertido (obligatorio).

**Paso 2, tu negocio:**

5. **Especialidad**, selección múltiple: tortas personalizadas, postres individuales, dulces tradicionales, panadería dulce u opciones saludables (obligatorio).
6. **Público principal**, selección múltiple: familias, jóvenes, celebraciones y cumpleaños, empresas y eventos (obligatorio).
7. **Ciudad y distrito** (obligatorio).
8. **Cómo te piden:** número de WhatsApp, apps de delivery o solo en tienda, y el horario (obligatorio al menos uno).

**Paso 3, tu toque (opcional):**

9. **Lo que te hace distinto**, en una frase de hasta 80 caracteres.
10. **Palabras o temas que nunca quieres** en tus videos.

**Foto del local (opcional):** una foto de la vitrina o la fachada, que se usa como fondo del plano de cierre. Si no existe, el cierre usa los colores de marca. *Cambio del 2026-11-12 (ADR 0021):* sin foto del local, el fondo del cierre es el último cuadro del plano 3, desenfocado y oscurecido; el color primario de la marca se usa en el llamado. *Desde el 2026-11-25 (ADR 0022)* es el último cuadro de la última toma, que puede ser la 1, 2, 3 o 4 según la estructura.

### 7.2 Catálogo de productos

Cada producto tiene:

- **Nombre**, hasta 50 caracteres.
- **Descripción**, hasta 200 caracteres: sabor, relleno, ingredientes destacados. Es la única fuente de detalles que la IA puede usar.
- **Temporada**, una o varias etiquetas: todo el año, verano, invierno, San Valentín, Día de la Madre, Día del Padre, Fiestas Patrias, Halloween y Canción Criolla, Navidad.
- **Hasta tres fotos** (*cambio del 2026-11-25, ADR 0022*):
  1. **Foto 1, la principal (obligatoria):** la que mejor muestra el producto, completo y bien iluminado.
  2. **Foto 2 (opcional):** otro ángulo: muy cerca de la crema o la fruta, una porción o el producto en la vitrina.
  3. **Foto 3 (opcional):** otra más, distinta de las anteriores.

  La IA ve las fotos y elige cuál usa en cada toma del video: puede usar todas, solo algunas o repetir una sola. La versión anterior pedía **tres fotos obligatorias**, cada una para un plano fijo: **Entero** (el producto completo, de frente), **Detalle** (muy cerca, mostrando crema, glaseado o fruta) y **Porción** (una porción ya cortada, mostrando el relleno). La migración `V10` renombró las fotos ya guardadas en ese orden: Entero pasó a Foto 1, Detalle a Foto 2 y Porción a Foto 3.
- **Estado:** activo o archivado.

Cada foto se pide con una imagen de ejemplo y tres indicaciones: luz natural, sin personas ni manos, y en vertical. *Desde el 2026-11-25*, la guía de fotos sugiere variedad (la Foto 2 y la Foto 3 distintas de la principal) y avisa que la IA elige cuáles usar.

*Cambio del 2026-11-25 (ADR 0026): **una sola foto por producto**,* la **Foto del producto** (`FOTO_1`): la que mejor lo muestra, completo, bien iluminado y con lo que lo hace especial a la vista. Todas las tomas del video parten de ella, porque la IA trabaja mejor con una sola foto. La guía muestra un solo ejemplo. La migración `V15` dejó en cada producto su foto de menor número como `FOTO_1` y borró las demás (los videos ya hechos conservan las suyas).

### 7.3 Guion del chat

El chat es una **conversación simulada**: las preguntas son siempre las mismas y están en el paquete. Cada pregunta tiene un tipo (botones, selector de producto, texto libre u opcional).

1. **"¡Hola! ¿Qué video quieres crear hoy?"**, con botones:
   - Producto estrella
   - Promoción
   - Fecha especial (muestra las fechas próximas)
   - Tortas por encargo *(quitado del chat el 2026-11-25)*
   - Recién salido del horno
2. **"¿Qué producto mostramos?"**, con dos botones:
   - **Elegir del catálogo:** un carrusel que muestra primero los productos de la temporada actual, con un mensaje como "Es verano: estos suelen funcionar mejor".
   - **Subir uno nuevo hoy:** pide nombre, descripción y las tres fotos, y al final pregunta "¿Lo guardo en tu catálogo?". *Cambio del 2026-11-25 (ADR 0022):* solo la foto principal es obligatoria; la Foto 2 y la Foto 3 son opcionales. *Desde el ADR 0026:* pide una sola foto.
3. **"¿Qué lo hace especial hoy?"** *(desde el 2026-11-25: "¿Con qué frase quieres presentarlo?", una frase o idea para el gancho; el botón para omitir las preguntas opcionales dice "No")*, texto libre. Se ofrece la descripción del catálogo como sugerencia.
4. **"¿Hay precio o promoción que quieras mencionar?"** Opcional; acepta "no". Si el tipo de video es Promoción, es obligatoria.
5. **"¿Algo más que quieras que se diga?"** Opcional.
5b. *(Quitado el 2026-11-25, ADR 0025: hay un solo modo de tomas, "Historia con ambiente y movimiento", y el chat ya no lo pregunta.)* **"Por último, ¿cómo quieres las tomas del video?"** *Nuevo el 2026-11-25 (ADR 0024), experimental.* Botones: **Tomas cortas** (por defecto: la IA elige entre Rápida y Clásica, clips con fundido), **Tomas largas con transiciones** (Clásica o Historia; cada clip termina en la foto de la toma siguiente con `lastFrame` de Veo), **Historia (2 tomas)**, **Plano único** y **Plano extendido** (una toma de 12 s: Veo genera 8 s y luego extiende el clip; si la extensión falla, se usa el clip base). Se guarda en `video.modo_tomas` y la IA solo puede elegir las estructuras de ese modo (`modosDeToma` en `plantilla.json`).
6. **"¡Listo! Estoy preparando tu propuesta…"**, y se muestra el storyboard.

**Comportamiento del chat:**

- **Agrupación de mensajes:** después de cada mensaje del usuario, el sistema espera 4 segundos. Si llega otro mensaje en ese tiempo, el plazo se reinicia. Al vencer, todos los mensajes se unen como una sola respuesta.
- **Preguntas del usuario:** si la respuesta agrupada contiene "?" o "¿", el chat responde con un mensaje fijo: "Soy un asistente para reunir información, no puedo responder preguntas. Cuéntame todo lo que se te ocurra sobre tu producto y yo me encargo del resto." Y repite la pregunta pendiente.
- **Respuestas vacías o muy cortas:** en preguntas obligatorias de texto, si la respuesta tiene menos de 3 caracteres, el chat pide un poco más de detalle.
- **Longitud máxima:** 500 caracteres por respuesta agrupada.
- **Aviso en un botón "?"** junto a la respuesta (cambio del 2026-11-06; antes era un aviso lateral fijo): "Este chat está diseñado para recibir respuestas, no para recibir preguntas."
- **Un solo borrador activo:** si el usuario sale a mitad del chat, al volver puede continuar o empezar de nuevo.

### 7.4 La plantilla de video

- **Formato:** vertical, 1080 × 1920, 30 cuadros por segundo, H.264 con audio AAC, 15 segundos exactos.
- **Planos.** *Cambio del 2026-11-25 (ADR 0022): ya no hay cuatro planos fijos.* El modelo de texto elige una **estructura** del paquete de nicho (`plantilla.json`). Todas duran 15 segundos, la **toma 1 es siempre el gancho** y el sistema agrega al final el **cierre** con el logo, sin clip de IA. El cierre es el plano que sigue a la última toma (su orden es la cantidad de tomas más 1).

| Estructura | Tomas con IA | Cierre | Texto por toma | Para qué sirve |
|---|---|---|---|---|
| **Rápida** (`RAPIDA`) | 4 de 3 s | 3 s | hasta 5 palabras | Mostrar variedad: varias fotos, varios ángulos o un producto muy vistoso. |
| **Clásica** (`CLASICA`) | 3 de 4 s | 3 s | hasta 6 palabras | El gancho, el producto y el antojo final. Funciona con casi todo. |
| **Historia** (`HISTORIA`) | 2 de 6 s | 3 s | hasta 7 palabras | Dos tomas largas que cuentan algo: de dónde viene el producto o a dónde llega. |
| **Plano único** (`PLANO_UNICO`) | 1 de 8 s | 7 s | hasta 8 palabras | Una sola toma muy cuidada, para un producto que luce con una sola gran foto. |

- Cada toma parte de la foto del producto que elige la IA (Foto 1, 2 o 3); puede repetir una.
- **El texto en pantalla es obligatorio solo en el gancho.** Las demás tomas pueden ir sin texto, y el usuario puede agregarlo o quitarlo en el storyboard.
- El texto del gancho debe tener sentido con lo que muestra su toma.
- Los videos creados antes del cambio quedan con la estructura Clásica y conservan sus planos de 3, 4 y 4 segundos y su cierre de 4 segundos.

La versión anterior tenía **cuatro planos fijos:**

1. **Gancho** (0 a 3 s), con IA, a partir de la foto **Detalle**. Texto: una frase de antojo de hasta 6 palabras.
2. **Producto** (3 a 7 s), con IA, a partir de la foto **Entero**. Texto: el nombre del producto, hasta 5 palabras.
3. **Relleno** (7 a 11 s), con IA, a partir de la foto **Porción**. Texto: lo que lo hace especial, hasta 7 palabras.
4. **Cierre** (11 a 15 s), **sin clip de IA**. Fondo: la foto del local con un zoom suave hecho por el sistema, o los colores de marca. Contenido: el precio o la promoción (solo si el usuario los escribió), el llamado a la acción ("Pide por WhatsApp", "Te esperamos en [distrito]"), el WhatsApp y el logo. *Cambio del 2026-11-25:* "¿Cómo te piden?" suma la opción **Por página web** (`WEB`), con la pregunta **Página web** (tipo `WEB`, obligatoria si se elige ese canal, se guarda sin "https://" ni "www."). Su llamado es "Pide en nuestra web" (prioridad después de WhatsApp) y el cierre muestra la dirección junto al WhatsApp.

   *Desde el 2026-11-25 (ADR 0022)*, el cierre dura 3 segundos (7 en el plano único) y su contenido no cambia.

   *Cambio del 2026-11-12 (ADR 0021):* **los textos del cierre los propone el modelo de texto** (sección 8.1), y el sistema arma el plano:
   - **Texto principal, en grande:** el **precio**, si el negocio escribió un precio o una promoción real, resumido con sus mismos números y moneda ("S/ 65 la torta entera"). Si no, una **frase** gancho de hasta 6 palabras ("Recién salidas del horno"). Una instrucción del negocio ("no menciones precio") nunca se muestra.
   - **Ubicación:** un lugar más preciso que el distrito si el negocio lo mencionó ("Plaza Lima Sur, Chorrillos"); si no, el distrito.
   - **Llamado a la acción:** lo sigue poniendo el sistema según los canales del negocio.
   - **Fondo:** la foto del local con un zoom suave o, si no existe, el último cuadro del plano 3 desenfocado y oscurecido (desde el 2026-11-25, el de la última toma).
   - **Logo:** en una insignia redonda.
   - **Llamado:** en una píldora del color primario de la marca.
   - **Ubicación y WhatsApp:** más chicos.

- **Transiciones:** corte directo entre los planos 1, 2 y 3, y un fundido corto hacia el cierre. *Cambio del 2026-11-12 (ADR 0021):* **fundido cruzado de 0,3 s entre todos los planos**. El cierre, que es un fondo fijo, absorbe la duración de los fundidos, así que los planos con clip duran sus segundos y el video sigue durando 15 s exactos.
- **Textos:** en la mitad inferior, dentro de la zona segura de Instagram (sin tapar los botones laterales ni la descripción), con la tipografía del estilo y los colores de marca, con sombra o fondo para garantizar la lectura. *Cambio del 2026-11-12:* van en el **tercio inferior**, sobre una franja oscura degradada (sin caja), para no tapar el producto. Entran con un fundido y una subida corta, línea por línea, y se desvanecen antes del siguiente fundido. Los textos del cierre también entran escalonados.
- **Música:** una pista de la biblioteca del estilo elegido, con fundido al final. El audio que genere el modelo de video se descarta.
- **Sin voz en off** en esta versión.

### 7.5 Movimientos permitidos

*Cambio del 2026-11-25 (ADR 0022): guion flexible.* **La lista de movimientos deja de ser cerrada.** El modelo de texto ve las fotos del producto, elige un **nivel de creatividad** y **escribe la toma** de cada plano: en inglés para el modelo de video (`toma`, hasta 1200 caracteres) y en pocas palabras en español para el storyboard (`descripcionToma`). Los 13 movimientos de abajo siguen en `movimientos.json`: van en las instrucciones del guion como inspiración y son los que usan los videos creados antes del cambio. Se quitaron las "Reglas de la elección" (al menos 2 planos de cámara 3D y no repetir el movimiento).

**Niveles de creatividad** (`movimientos.json`, la IA elige uno por video):

- **Producto** (`PRODUCTO`): el producto es el protagonista en su propia escena, con movimientos de cámara de comercial (órbita, macro de la textura, grúa, paralaje). El fondo sigue siendo el de la foto.
- **Ambiente** (`AMBIENTE`): el mismo producto aparece en otro lugar creíble para el negocio: la vitrina de la tienda, una mesa de cumpleaños, una ventana con luz de mañana. El lugar se arma alrededor del producto, sin personas ni letreros con texto.
- **Origen** (`ORIGEN`): los ingredientes que se ven en la foto o que dice la descripción del producto caen o flotan en cámara lenta alrededor del producto, y la toma termina en el producto tal como se ve en la foto.

En los tres niveles el producto nunca se deforma, no se corta, no se come ni cambia su decoración, y no aparecen personas, manos ni letreros con texto. Cada nivel trae una guía (en inglés) para escribir la toma y sus prohibiciones y negativos extra.

*Cambio del 2026-11-12 (ADR 0021):* la lista sigue siendo **cerrada**, pero ahora es un catálogo de **movimientos de cámara 3D**. La cámara se mueve por el espacio alrededor del producto, con paralaje y profundidad de campo, en lugar de solo acercarse o alejarse. Se quitaron el límite de 15 grados y la prohibición de los "cortes de cámara", que ya cubre "una sola toma continua". La versión anterior era: ACERCAMIENTO_LENTO, ALEJAMIENTO_LENTO, DESPLAZAMIENTO_LATERAL (unos centímetros), BRILLO_GLASEADO, AZUCAR_CAYENDO, VAPOR_SUAVE y LUZ_CALIDA, con "giros del producto de más de 15 grados" y "cortes de cámara" entre lo prohibido.

Cada plano usa un movimiento de esta lista. El modelo de lenguaje solo puede elegir entre ellos. *Desde el 2026-11-25 (ADR 0022)* ya no los elige: los usa como inspiración para escribir su propia toma.

**Movimientos de cámara 3D** (la cámara rodea, sube o cruza el producto):

- **ORBITA_FRONTAL:** la cámara gira alrededor del frente del producto en un arco suave de unos 60 grados.
- **ARCO_HEROICO:** toma desde abajo que rodea el producto unos 45 grados y lo hace ver imponente.
- **MACRO_DETALLE:** la cámara entra, con un arco de unos 20 grados, hasta un primer plano de la textura y la decoración.
- **GRUA_REVELADO:** la cámara sube desde la base y revela la decoración de arriba.
- **PARALAJE_LATERAL:** la cámara se desplaza de lado mientras rodea el producto unos 45 grados.
- **DIAGONAL_ENFOQUE:** la cámara pasa en diagonal y el enfoque va de lo más cercano al fondo.
- **BRILLO_GLASEADO:** la cámara rodea el producto unos 30 grados y los brillos recorren el glaseado.
- **AZUCAR_CAYENDO:** azúcar impalpable cayendo mientras la cámara rodea el producto unos 30 grados.
- **VAPOR_SUAVE:** vapor tenue mientras la cámara rodea el producto (solo en "Recién salido del horno").
- **LUZ_CALIDA:** la luz cálida recorre la escena mientras la cámara rodea el producto unos 30 grados.

**Movimientos simples** (sin rodear el producto, y con un movimiento real de la cámara, no un zoom):

- **ACERCAMIENTO_LENTO:** la cámara avanza hacia el producto.
- **ALEJAMIENTO_LENTO:** la cámara retrocede desde cerca y revela el producto completo.
- **DESPLAZAMIENTO_LATERAL:** la cámara se desliza de lado frente al producto.

**Reglas de la elección:**

- Al menos **2 de los 3 planos** usan un movimiento de cámara 3D.
- Los tres planos no pueden usar el mismo movimiento.
- Ningún arco pasa de unos 60 grados: con una sola foto, una vuelta completa obliga al modelo de video a inventar el lado oculto y deforma el producto.

*Cambio del 2026-11-25 (ADR 0022):* estas reglas ya no se validan. El validador revisa que el nivel de creatividad exista y que cada plano traiga su foto, su toma y su descripción (sección 8.1).

**El prompt del modelo de video** se arma con el paquete de nicho, en inglés:

- Una **plantilla de toma**: comercial de postres, una sola toma continua, la foto como primer cuadro y el producto idéntico mientras la cámara se mueve.
- La **instrucción del movimiento**. *Desde el 2026-11-25 (ADR 0022):* la **toma que escribió la IA**; en los videos anteriores, la instrucción del movimiento.
- Las **prohibiciones**, en frases. *Desde el 2026-11-25:* las generales más las **prohibiciones extra del nivel de creatividad** del video.

**Siempre prohibido:** manos, personas, caras, cuchillos o utensilios, texto, letras o logotipos, objetos o decoraciones que no estén en la foto (salvo lo que pide el movimiento, como el azúcar o el vapor), deformar, derretir, redecorar o duplicar el producto, zoom digital, destellos de lente, diálogo y voz en off. La misma lista va, como sustantivos, en el prompt negativo del proveedor que lo admite.

*Cambio del 2026-11-25 (ADR 0022):* siempre prohibido: personas, caras, manos, dedos, cuchillos o utensilios; texto, letras, números, letreros, logotipos o marcas de agua; deformar, derretir, cortar, morder, redecorar o duplicar el producto, o cambiar sus colores; agregar algo que la toma no describa; destellos de lente, diálogo y voz en off. Lo que antes era "objetos o decoraciones que no estén en la foto" depende ahora del nivel de creatividad: en **Producto** no se agregan objetos, decoraciones ni otro fondo; en **Ambiente** el lugar nuevo no tiene personas ni letreros, y las velas, globos, platos o flores van alrededor del producto, nunca encima; en **Origen** solo aparecen ingredientes que se ven en la foto o que nombra la descripción, y al producto no le pasa nada irreal. Los negativos (como sustantivos) también suman los del nivel; el zoom digital sigue entre ellos.

### 7.6 Vocabulario

- **Tono por estilo:** casero (cálido y cercano), elegante (sobrio y refinado), divertido (alegre, con signos de exclamación).
- **Prohibido:** afirmaciones de salud o nutrición ("saludable", "sin azúcar", "sin gluten", "light", "bajo en calorías"), salvo que la descripción del producto lo declare; superlativos absolutos ("el mejor de Lima"); promesas de entrega o tiempos no declarados; y las palabras que el negocio marcó como prohibidas.

### 7.7 Temporadas y fechas especiales (Perú)

- **Verano:** del 21 de diciembre al 20 de marzo.
- **Invierno:** del 21 de junio al 22 de septiembre.
- **San Valentín:** 14 de febrero.
- **Día de la Madre:** segundo domingo de mayo.
- **Día del Padre:** tercer domingo de junio.
- **Fiestas Patrias:** 28 y 29 de julio.
- **Halloween y Día de la Canción Criolla:** 31 de octubre.
- **Navidad:** todo diciembre (temporada de panetón).

Una fecha especial se considera "próxima" durante los 15 días anteriores.

---

## 8. El proceso de generación

### 8.0 Por qué se usan dos modelos de IA

Hacen trabajos distintos, y ninguno puede hacer el del otro:

- **El modelo de video (Veo) solo anima una imagen.** Recibe una foto y una instrucción de movimiento, y devuelve un clip. No escribe los textos que aparecen en pantalla (esos los pone nuestra plantilla, para que nunca salgan deformes), ni la descripción de la publicación, ni los hashtags.
- **El modelo de texto (Gemini) convierte las respuestas del negocio en el guion.** Las respuestas del chat son datos sueltos ("fresas frescas, crema batida, la más pedida, S/ 65"). El modelo de texto las transforma en frases cortas de antojo para cada plano, elige qué movimiento conviene a cada foto, y redacta la descripción y los hashtags con el tono del negocio. *Desde el 2026-11-12 (ADR 0021)* también escribe los textos del cierre: interpreta la respuesta del precio (un precio real o una instrucción) y propone una frase gancho. Pasarle los campos tal cual al modelo de video no produciría esos textos. *Desde el 2026-11-25 (ADR 0022)* además **ve las fotos del producto**, elige la estructura del video, el nivel de creatividad y qué foto usa cada toma, y escribe la toma de cámara de cada plano.

**Lo que el modelo de texto no hace es escribir libremente la instrucción para el modelo de video.** Solo elige un movimiento de la lista permitida, y el sistema arma la instrucción con una plantilla fija (sección 8.2). Así se aprovecha la creatividad del modelo de texto donde suma, sin arriesgar que pida algo que genere errores.

*Cambio del 2026-11-25 (ADR 0022):* **el modelo de texto sí escribe la toma** para el modelo de video, pero no el prompt completo: el sistema la envuelve con la plantilla de toma del paquete de nicho y le suma las prohibiciones generales y las del nivel de creatividad (sección 7.5). Así la toma puede tener sentido con lo que se ve en la foto y con el texto del gancho, y lo que nunca debe pasar (personas, texto, el producto deformado) lo sigue poniendo el sistema.

**En la práctica es una sola integración:** Gemini y Veo se usan con la misma API de Google y la misma clave.

**Qué modelos se usan lo decide el plan efectivo del negocio** (sección 10.8): en el plan Lite, Gemini para el texto y Veo 3.1 Lite para el video. Un plan Pro podría usar Veo 3.1 Fast, Veo 3.1 estándar o Runway sin cambiar el proceso. *Desde el 2026-11-05 (ADR 0017), el plan Lite usa Gemini Omni Flash (`GEMINI_OMNI`, Google AI Studio, unos 0,07 dólares por segundo a 720p) con la misma clave que el guion; Veo 3.1 Lite (Google Cloud) queda listo e inactivo.* *Cambio del 2026-11-25 (ADR 0022, migración `V11`): el plan Lite vuelve a usar **Veo 3.1 Lite** en Google Cloud para el video, y Gemini Omni Flash queda registrado sin plan. Con la clave de AI Studio solo existe Gemini Omni Flash: Veo salió de la API de Gemini el 2026-10-22 y hoy solo se usa en Google Cloud. `V11` también agrega **Veo 3.1 Fast** y **Veo 3.1** (estándar) con la misma configuración, para comparar Lite, Fast y estándar a 720p.*

### 8.1 Guion con el modelo de lenguaje

El sistema envía al modelo de texto del plan efectivo (Gemini en el plan Lite) una solicitud con: las instrucciones base del paquete, el perfil del negocio, el producto y su descripción, las respuestas del chat, el tipo de video, la plantilla, la lista de movimientos y las reglas de vocabulario. El modelo debe responder **solo con un JSON** con esta forma:

```json
{
  "planos": [
    { "orden": 1, "foto": "DETALLE", "movimiento": "ACERCAMIENTO_LENTO", "texto": "Antojo de fresa" },
    { "orden": 2, "foto": "ENTERO", "movimiento": "BRILLO_GLASEADO", "texto": "Torta Tres Leches de Fresa" },
    { "orden": 3, "foto": "PORCION", "movimiento": "LUZ_CALIDA", "texto": "Fresas frescas y crema batida" },
    { "orden": 4, "precio": "S/ 65", "llamado": "Pide por WhatsApp", "ubicacion": "Miraflores" }
  ],
  "descripcionPublicacion": "Nuestra Tres Leches de Fresa ya está en vitrina...",
  "hashtags": ["#pasteleria", "#miraflores", "#tresleches"]
}
```

**El sistema valida el JSON antes de usarlo:** cantidad de planos, fotos y movimientos dentro de las listas permitidas, longitud de cada texto, ausencia de palabras prohibidas, y que el precio o la promoción coincidan exactamente con lo que escribió el usuario. Si la validación falla, se reintenta hasta 2 veces indicando el error. Si vuelve a fallar, se usa un **guion de respaldo** armado sin IA con los textos del usuario.

*Cambio del 2026-11-12 (ADR 0021): guion publicitario, cierre de la IA y sin guion de respaldo.*

**Forma de la respuesta.** El modelo escribe los planos 1 a 3 y el objeto `cierre`. Hasta el 2026-11-25, cada plano traía solo `orden`, `movimiento` (un id de la lista de la sección 7.5) y `texto`.

*Cambio del 2026-11-25 (ADR 0022): guion flexible.* La solicitud lleva, después de las instrucciones, **las fotos del producto como imágenes** (Foto 1, 2 y 3, las que tenga), reducidas a JPEG de hasta 1024 píxeles. El modelo elige la estructura y el nivel de creatividad, escribe la idea del video y una entrada por cada toma de la estructura (el cierre no va en `planos`). Los nombres son los del código:

```json
{
  "estructura": "CLASICA",
  "creatividad": "AMBIENTE",
  "idea": "Las fresas de la torta brillan de cerca y la cámara termina en la vitrina: muestra la fruta fresca y que ya está lista en el local.",
  "planos": [
    { "orden": 1, "foto": 2,
      "toma": "Extreme macro push-in over the glossy strawberries on top of the cake, shallow depth of field, soft window light...",
      "descripcionToma": "La cámara se acerca a las fresas brillantes", "texto": "Fresas recién llegadas hoy" },
    { "orden": 2, "foto": 1,
      "toma": "The camera slowly pulls back and rises, revealing the same cake on a bakery display counter...",
      "descripcionToma": "La cámara retrocede y revela la torta en la vitrina", "texto": null },
    { "orden": 3, "foto": 3,
      "toma": "Slow lateral parallax around the slice, the focus moving from the cream layers to the sponge...",
      "descripcionToma": "La cámara pasa de lado frente a la porción", "texto": "Cremosa en cada cucharada" }
  ],
  "cierre": { "precio": "S/ 65 la torta entera", "frase": "Tu antojo te espera", "ubicacion": null },
  "descripcion": "Nuestra Tres Leches de Fresa ya está en vitrina...",
  "hashtags": ["#pasteleria", "#miraflores", "#tresleches", "#postres", "#antojo"]
}
```

- `estructura` y `creatividad`: un id de las listas del paquete de nicho (secciones 7.4 y 7.5). El esquema JSON los da como listas cerradas.
- `idea`: el concepto del video en una o dos frases, en español, hasta 400 caracteres. Se muestra arriba del storyboard, con los nombres de la estructura y de la creatividad.
- `planos`: tantos como tomas tiene la estructura, con `orden` de 1 en adelante. `foto` es el número de una foto que el producto tiene (1 a 3); la IA puede usar una sola o repetirla. `toma` va en inglés, hasta 1200 caracteres. `descripcionToma` va en español, hasta 160 caracteres, y el storyboard la muestra como "Toma: …". `texto` puede ir en `null`, salvo en el gancho.

**Cómo escribe:**

- Las instrucciones (`guion.md`, en el paquete de nicho) le piden escribir como el **copywriter** de la pastelería, con buena ortografía y tildes. *Desde el 2026-11-25*, como su **director creativo y copywriter**: las tomas en inglés y los textos en español.
- Las respuestas del negocio son **indicaciones**, no textos para copiar. Una instrucción ("no menciones precio") se cumple y nunca se muestra. Si la instrucción dice qué comunicar ("solo di que están recién salidas del horno"), ese mensaje es el material del gancho o de la frase del cierre. *Desde el 2026-11-25*, si el negocio pide algo para la escena ("que se vea en la tienda", "con frutas"), lo tiene en cuenta al elegir la creatividad y escribir las tomas.
- Cada plano tiene su papel: el 1 engancha, el 2 presenta el producto y el 3 remata el antojo. *Cambio del 2026-11-25 (ADR 0022):* la toma 1 es siempre el **gancho** (lo más llamativo, con un texto que detenga el scroll); las demás tomas se ordenan según la estructura. Cada toma empieza exactamente en su foto, se escribe pensando en lo que de verdad se ve en ella y solo menciona ingredientes, decoraciones o frutas que se ven en las fotos o que dice la descripción. Los movimientos de la sección 7.5 le llegan como inspiración.

**El cierre** (sección 7.4):

- **`precio`:** solo si el negocio escribió un precio o una promoción real con números. Va resumido en hasta 40 caracteres, con los **mismos números y moneda** de su respuesta del precio. Si no, `null`.
- **`frase`:** siempre, de hasta 6 palabras y 40 caracteres. Se muestra en grande cuando no hay precio.
- **`ubicacion`:** opcional, de hasta 40 caracteres. Solo con palabras que el negocio usó.
- El llamado a la acción lo agrega el sistema.

**El sistema valida el JSON antes de usarlo:**

- La cantidad de planos y los movimientos dentro de la lista permitida, con al menos 2 de cámara 3D y sin repetir el mismo en los tres (sección 7.5). *Cambio del 2026-11-25 (ADR 0022):* que la estructura y el nivel de creatividad existan; que la idea venga y no pase de 400 caracteres; que haya exactamente tantos planos como tomas tiene la estructura, sin repetir ni sobrar; que la foto de cada plano exista en el producto; y que cada plano traiga su toma (hasta 1200 caracteres) y su descripción (hasta 160). Ya no hay lista cerrada de movimientos, mínimo de cámara 3D ni regla de no repetir.
- La longitud de cada texto, la ausencia de palabras prohibidas y de precios en los planos 1 a 3, y ningún número o promoción que el negocio no haya escrito (RN-22). *Desde el 2026-11-25*, el máximo de palabras es el de la estructura (5, 6, 7 u 8), el texto es obligatorio solo en el gancho y los de las demás tomas se revisan solo si vienen.
- En el cierre:
  - si el negocio escribió un precio real con moneda, `precio` no puede ir vacío;
  - si lo que escribió no trae números, `precio` debe ir vacío;
  - los números y la moneda del precio deben estar en la respuesta del precio (no en la descripción del producto);
  - la frase respeta sus límites;
  - cada palabra de la ubicación debe estar en los datos del negocio.

Si la validación falla, se reintenta hasta 2 veces indicando el error.

**Sin guion de respaldo.** El guion de respaldo copiaba los textos del negocio y se quitó. Ahora:

- **El proveedor de texto falla** (no responde, rechaza la clave, no hay credencial o el modelo está inactivo): el video sigue en `GUION_PENDIENTE` y se vuelve a intentar solo cada 45 segundos, durante 5 minutos desde que empezó el guion. Si sigue fallando, pasa a `ERROR` con el mensaje "No pudimos escribir tu guion con IA. Inténtalo de nuevo en un rato."
- **Tres respuestas no pasan la validación:** el video pasa a `ERROR` con "No logramos escribir un guion que cumpla las reglas. Inténtalo de nuevo."
- **El producto ya no existe o no tiene fotos:** el error es definitivo. No se llama al modelo y no se ofrece reintentar.
- **"Reintentar"** vuelve a escribir el guion de un video que falló en esta etapa, con un plazo nuevo. **No usa el video del día**, porque todavía no se aprobó el storyboard (RN-25, RN-26).

### 8.2 Clips con el modelo de video

- **Modelo:** el modelo de video del plan efectivo del negocio. En el plan Lite, Google Veo 3.1 Lite, en modo imagen a video, 9:16, clips de 4 segundos. *Desde el 2026-11-05 (ADR 0017), el plan Lite usa Gemini Omni Flash (`GEMINI_OMNI`, Google AI Studio, unos 0,07 dólares por segundo a 720p) con la misma clave que el guion; Veo 3.1 Lite (Google Cloud) queda listo e inactivo.* *Cambio del 2026-11-25 (ADR 0022, `V11`): el plan Lite vuelve a Veo 3.1 Lite en Google Cloud (720p, 9:16, sin audio), con clips de 4, 6 u 8 segundos según la toma.*
- **Un clip por plano con IA** (3 en total), usando la foto correspondiente como primer cuadro. *Desde el 2026-11-25 (ADR 0022):* uno por toma (de 1 a 4, según la estructura), con la foto que eligió la IA para esa toma.
- **La instrucción de movimiento** se arma a partir de una plantilla fija por movimiento, en inglés, más la lista de prohibiciones de la sección 7.5. Si el proveedor admite una instrucción negativa separada, las prohibiciones van ahí. *Cambio del 2026-11-12 (ADR 0021):* el prompt completo sale del paquete de nicho: la plantilla de toma con la instrucción del movimiento y las prohibiciones en frases. La lista de lo prohibido como sustantivos va como prompt negativo en Veo, y al final del prompt ("Avoid: …") en Gemini Omni Flash, que no admite uno. Los dos modelos reciben el mismo prompt. *Cambio del 2026-11-25 (ADR 0022):* el prompt es la `plantillaDeToma` con la **toma que escribió la IA**, más las prohibiciones generales y las extra del nivel de creatividad; los negativos también suman los del nivel. Los videos anteriores siguen usando la instrucción de su movimiento.
- **Las tres generaciones se envían en paralelo** y el sistema consulta su estado periódicamente.
- **Cada clip se recorta** a la duración de su plano (3 o 4 segundos). *Cambio del 2026-11-25 (ADR 0022):* cada plano guarda sus segundos, y al modelo de video se le pide **la duración más corta que admite y que cubre el plano** (parámetro `duracionesClip` del modelo; en Veo, 4, 6 u 8 segundos). Por ejemplo, una toma de 3 s pide un clip de 4 s que se recorta; una de 6 s, uno de 6 s; y una de 8 s, uno de 8 s. Si ninguna duración alcanza, se pide la más larga y la composición alarga el clip con su último cuadro. Un modelo sin `duracionesClip` usa su `duracionClipSegundos`. El costo del clip usa la duración pedida (o la que informe el proveedor).

### 8.3 Composición

FFmpeg, ejecutado por el backend, une los clips, agrega el plano de cierre, los textos, el logo, la música y las transiciones, y exporta el MP4 final con las especificaciones de la sección 7.4. Todos los archivos se guardan en S3.

### 8.4 Revisión

- **Editar un texto** solo vuelve a componer el video: no tiene costo de IA.
- **Regenerar un plano** genera un clip nuevo solo para ese plano. Cada video permite la cantidad de regeneraciones que define su plan: **3 en el plan Lite**. Agotadas, el botón se desactiva.
- **Cambiar la foto de un plano** también regenera ese clip.

*Cambio del 2026-11-25 (ADR 0026):*

- **Ya no se cambia la foto de un plano** (cada producto tiene una sola foto).
- **Correcciones.** Al editar una toma, el usuario escribe, además del texto en pantalla, lo que no quiere que aparezca ("que no tenga hojas de menta"), hasta 300 caracteres. Guardarlas no tiene costo ni recompone el video.
- **Regenerar** está dentro de la edición: después de guardar, el formulario muestra "Regenerar plano (te quedan N)" y "Listo". "Listo" aplica un texto nuevo (solo recompone).
- **Si la toma tiene correcciones nuevas,** antes de pedir el clip el modelo de texto **reescribe la toma una sola vez** con la toma actual, las correcciones, la foto y las reglas del paquete de nicho (prompt `correccion-toma.md`). Cuesta un guion más (unos US$ 0,01). Si la reescritura falla, no se regenera y **no se gasta la regeneración** ("No pudimos aplicar tus correcciones; inténtalo en un rato. No se usó ninguna regeneración.").
- Las correcciones escritas en el storyboard se aplican en la primera generación, antes de pedir el clip. Si ahí falla la reescritura, el clip sale con la toma de siempre y las correcciones quedan para una regeneración.
- El **texto de la publicación** va justo debajo del video cuando está listo o aprobado.

### 8.5 Plan de respaldo

*Cambio del 2026-11-06 (decisión del usuario):* **ya no hay respaldo sin IA para los clips**. El acercamiento de FFmpeg a la foto no sirve para el MVP.

- Si la generación de un clip falla dos veces seguidas, o el proveedor no responde en 10 minutos:
  - **En una regeneración**, el plano conserva su clip anterior, la regeneración no se descuenta y el usuario ve un aviso.
  - **En la primera generación**, el video pasa a ERROR, se devuelve el video del día (RN-27) y los clips ya pedidos se registran como costo (RN-32).
- Sin el modelo de video disponible (inactivo o sin credencial), "Crear mi video" se desactiva y no se puede cambiar una foto en la revisión. Los textos sí se pueden editar.
- El guion de respaldo (sección 8.1) se mantiene. *Cambio del 2026-11-12 (ADR 0021):* **el guion tampoco tiene respaldo sin IA.** Si el modelo de texto falla, el guion se reintenta solo durante 5 minutos y luego el video queda en `ERROR`, sin consumir el video del día; el usuario lo puede reintentar (sección 8.1).

### 8.6 Opciones de producción (preparado para el futuro)

Cada video guarda desde el inicio sus opciones de producción, aunque en el MVP son fijas:

- **música:** activada.
- **textoEnPantalla:** completo.
- **vozEnOff:** desactivada.
- **escenas:** solo producto.
- **personas:** ninguna.

Evolución prevista:

1. **Versión 2:** activar o desactivar música, texto y subtítulos; incluir el local en las escenas.
2. **Versión 3:** voz en off generada.
3. **Versión 4:** personas reales, con un clip que el negocio sube y se inserta sin IA.
4. **Versión 5:** personas generadas por IA, con un modelo premium y la etiqueta que exige Meta.

---

## 9. Modelo de datos

### 9.1 Entidades

- **Usuario:** id, correo (único), contrasenaHash, rol (ADMIN o NEGOCIO), negocio (vacío para el administrador), debeCambiarContrasena, contrasenaTemporalVence, activo, ultimoAcceso, fechaCreacion.
- **Negocio:** id, nombre, nicho, estado (ACTIVO o SUSPENDIDO), onboardingCompleto, fechaCreacion.
- **PerfilNegocio:** id, negocio, logoUrl, colorPrimario, colorSecundario, estilo, fotoLocalUrl y las respuestas del onboarding del nicho, guardadas como JSON validado contra las preguntas del paquete.
- **Plan:** id, nombre, descripcion, videosPorDia, regeneracionesPorVideo, modeloTexto, modeloVideo, opcionesProduccionPermitidas (JSON), permitePersonas, precioReferencial, activo.
- **ModeloIA:** id, nombre visible, proveedor (GOOGLE, RUNWAY, ANTHROPIC…), tipo (TEXTO o VIDEO), adaptador (el identificador de la implementación en el código, por ejemplo `VEO` o `GEMINI`), identificadorModelo (el nombre exacto que exige la API del proveedor), parametros (JSON: resolución, duración por clip, etc.), costoReferencial, unidadCosto (POR_SEGUNDO o POR_SOLICITUD), nombreSecreto (dónde está su credencial), estado (ACTIVO o INACTIVO), ultimaPrueba.
- **Suscripcion:** id, negocio, plan, montoMensual, fechaInicio, proximaFechaPago, diasAviso (5 por defecto), diaPago (el día del primer pago, que se conserva al avanzar; RN-42).
- **Pago:** id, suscripcion, fechaPago, monto, medio (TRANSFERENCIA, YAPE, PLIN, EFECTIVO u OTRO), periodoCubierto, nota, registradoPor. *Desde el 2026-11-25 (ADR 0026, `V17`):* también comprobanteClave (la imagen del comprobante, opcional).
- **BeneficioTemporal:** id, negocio, plan, desde, hasta, motivo, otorgadoPor, fechaCreacion. *Cambio del 2026-11-25 (ADR 0026):* usosOtorgados (1 a 30), usosConsumidos y terminado (`V16`); desde y hasta solo quedan en los beneficios anteriores.
- **NotificacionAdmin:** id, tipo (PAGO_POR_VENCER, PAGO_HOY, PAGO_VENCIDO, SUGERENCIA_SUSPENSION, INTEGRACION_CON_ERROR y, desde el 2026-11-25, SOLICITUD_CONTRASENA), negocio, modeloIA (en las de integración), periodo, mensaje, fecha, leida.
- **ConsumoDiario:** id, negocio, fecha, videosGenerados.
- **Producto:** id, negocio, nombre, descripcion, temporadas, estado, fechaCreacion.
- **FotoProducto:** id, producto, tipo (ENTERO, DETALLE o PORCION), claveS3, ancho, alto. *Desde el 2026-11-25 (ADR 0022, `V10`):* tipo FOTO_1, FOTO_2 o FOTO_3. *Desde el ADR 0026 (`V15`):* solo FOTO_1, una foto por producto.
- **Conversacion:** id, negocio, estado (EN_CURSO, COMPLETA o ABANDONADA), pasoActual, respuestas (JSON), video.
- **MensajeChat:** id, conversacion, autor (SISTEMA o USUARIO), texto, fechaHora.
- **Video:** id, negocio, conversacion, producto, tipoVideo, estado, planAplicado, modeloTextoUsado, modeloVideoUsado, opcionesProduccion (JSON), guion (JSON), descripcionPublicacion, hashtags, claveS3Final, regeneracionesUsadas, costoEstimado, motivoError, fechas. *Desde el 2026-11-25 (ADR 0022, `V10`):* también estructura, creatividad e idea, lo que eligió la IA. *Desde el ADR 0026 (`V16`):* también beneficio, el beneficio cuyo plan usa el video.
- **Plano:** id, video, orden, tipoFoto, movimiento, texto, claveS3Clip, estado, intentos, usoRespaldo (solo en videos anteriores al 2026-11-06, ADR 0020), idTareaProveedor. En el cierre: precio, frase (desde el 2026-11-12, ADR 0021), llamado y ubicación. *Desde el 2026-11-25 (ADR 0022, `V10`):* también segundos (en todos los planos, el cierre incluido), toma y descripcionToma (las escribe la IA). El orden va de 1 a 5: el cierre es el plano sin foto que sigue a la última toma. `movimiento` solo lo tienen los videos anteriores, y `texto` puede ir vacío salvo en el gancho. *Desde el ADR 0026 (`V14`):* también correcciones (hasta 300 caracteres) y correccionesAplicadas (si la toma actual ya las tiene en cuenta).
- **PistaMusical:** id, nicho, estilo, nombre, claveS3, duracion, licencia.
- **CuentaInstagram:** id, negocio, idUsuarioInstagram, nombreUsuario, tokenCifrado, venceToken. *(Futuro, fuera del MVP desde el 2026-11-25, ADR 0026.)*
- **Publicacion:** id, video, red, estado, fechaProgramada, fechaPublicada, idPublicacionExterna, enlace, motivoError. *(Futuro, fuera del MVP desde el 2026-11-25, ADR 0026.)*
- **RegistroCosto:** id, negocio, video, proveedor, concepto, cantidad, costoUsd, fechaHora.

### 9.2 Estados del video

```mermaid
stateDiagram-v2
    [*] --> GUION_PENDIENTE : chat completo
    GUION_PENDIENTE --> STORYBOARD : guion válido
    GUION_PENDIENTE --> ERROR : sin guion con IA (desde el 2026-11-12)
    ERROR --> GUION_PENDIENTE : Reintentar si falló el guion (no consume)
    ERROR --> GENERANDO : Reintentar si falló la generación (consume)
    STORYBOARD --> GENERANDO : usuario aprueba
    GENERANDO --> COMPONIENDO : clips listos
    COMPONIENDO --> LISTO
    LISTO --> GENERANDO : regenera un plano
    LISTO --> COMPONIENDO : edita un texto
    LISTO --> APROBADO : usuario aprueba
    APROBADO --> PROGRAMADO
    APROBADO --> PUBLICADO
    PROGRAMADO --> PUBLICADO
    GENERANDO --> ERROR
    COMPONIENDO --> ERROR
    STORYBOARD --> DESCARTADO
    LISTO --> DESCARTADO
```

---

## 10. Reglas de negocio

### 10.1 Cuentas y acceso

- **RN-01.** Solo el administrador crea negocios. Cada negocio tiene un único usuario, y el correo es único en toda la plataforma.
- **RN-02.** La contraseña temporal tiene 12 caracteres aleatorios, se muestra una sola vez y vence a las 48 horas. Solo se guarda su hash.
- **RN-03.** Con una contraseña temporal, el usuario solo puede acceder a la pantalla de cambio de contraseña.
- **RN-04.** La contraseña nueva tiene al menos 8 caracteres, con al menos una letra y un número, debe confirmarse escribiéndola dos veces y no puede ser igual a la temporal.
- **RN-05.** Reiniciar la contraseña invalida la anterior y las sesiones abiertas de ese usuario.
- **RN-06.** El administrador entra a `/admin`; el usuario del negocio, a su negocio. Ninguno puede acceder a las rutas del otro.
- **RN-07.** Un negocio suspendido no puede iniciar sesión.
- **RN-08.** La sesión dura 8 horas. Después de 5 intentos fallidos de inicio de sesión, la cuenta se bloquea durante 15 minutos.

### 10.2 Onboarding y catálogo

- **RN-09.** Mientras el onboarding no esté completo, el negocio no puede crear videos.
- **RN-10.** El logo debe ser PNG de hasta 5 MB.
- **RN-11.** Las fotos de productos deben ser JPG, PNG o WebP, de hasta 10 MB, con el lado menor de al menos 720 píxeles (lo que pide el clip de IA en 720p; antes 1080, cambio del 2026-11-06). *La foto del local, que solo es el fondo oscurecido del cierre, acepta desde 480 píxeles (cambio del 2026-11-12).* Las horizontales se aceptan con un aviso de que se recortarán al formato vertical. *Cambio del 2026-11-25: las fotos ya no tienen medidas mínimas; solo se revisan el tipo de archivo y el peso (`FOTO_RESOLUCION_INSUFICIENTE` ya no existe).* *Cambio del 2026-11-25 (ADR 0026):* cada producto tiene **una sola foto** (`FOTO_1`). El **comprobante de pago** que adjunta el administrador sigue las mismas reglas de tipo (JPG, PNG o WebP), con un máximo de **5 MB**; el navegador convierte a JPG cualquier otra imagen que pueda abrir.
- **RN-12.** Un producto solo puede usarse en un video si tiene sus tres fotos. *Cambio del 2026-11-25 (ADR 0022):* un producto puede usarse en un video si tiene su **Foto 1** (la principal); la Foto 2 y la Foto 3 son opcionales. *Cambio del 2026-11-25 (ADR 0026):* un producto puede usarse en un video si tiene **su foto**, la única que admite (`FOTO_1`); una segunda foto se rechaza.
- **RN-13.** Un producto archivado no aparece en el chat, pero sus videos anteriores se conservan.
- **RN-14.** Un producto subido desde el chat solo se guarda en el catálogo si el usuario lo acepta; si no, queda asociado únicamente a ese video.
- **RN-15 (S).** Las fotos con personas o caras se rechazan automáticamente, usando un servicio de detección de rostros (Amazon Rekognition).

### 10.3 Chat

- **RN-16.** Las preguntas, su orden y su tipo los define el paquete de nicho.
- **RN-17.** Los mensajes enviados con menos de 4 segundos de diferencia se agrupan en una sola respuesta.
- **RN-18.** Si la respuesta contiene "?" o "¿", se muestra el mensaje fijo de la sección 7.3 y se repite la pregunta.
- **RN-19.** Cada negocio tiene como máximo una conversación EN_CURSO.
- **RN-20.** Si el tipo de video es Promoción, la pregunta del precio o la promoción es obligatoria.

### 10.4 Guion

- **RN-21.** El guion respeta la plantilla: 4 planos, las fotos y los movimientos permitidos, y las longitudes máximas de texto. *Desde el 2026-11-12 (ADR 0021):* al menos 2 de los 3 planos usan un movimiento de cámara 3D, los tres no repiten el mismo movimiento, y el cierre trae una frase y, si corresponde, el precio y la ubicación (sección 8.1). *Cambio del 2026-11-25 (ADR 0022):* el guion respeta **la estructura que eligió** (que exista, con tantas tomas como pide), un nivel de creatividad que exista, una foto que el producto tenga en cada toma, la toma y su descripción en cada plano, el texto del gancho y los máximos de palabras de la estructura. Se quitaron la lista cerrada de movimientos, el mínimo de cámara 3D y la regla de no repetir el movimiento. Las reglas del cierre siguen igual.
- **RN-22.** El guion nunca contiene precios, promociones, ingredientes, sabores ni datos que el usuario no haya escrito en el chat, el perfil o la descripción del producto. *Desde el 2026-11-12:* el precio del cierre solo usa los números y la moneda de la respuesta del precio, la ubicación del cierre solo usa palabras del negocio, y una instrucción del negocio ("no menciones precio") nunca se muestra.
- **RN-23.** El guion no contiene palabras prohibidas por el paquete ni por el negocio.
- **RN-24.** La descripción de la publicación tiene como máximo 600 caracteres, e incluye entre 5 y 8 hashtags, con al menos uno del distrito.
- **RN-25.** Si el guion no es válido después de 2 reintentos, se usa el guion de respaldo. *Cambio del 2026-11-12 (ADR 0021):* **ya no hay guion de respaldo.** Un guion inválido después de 2 reintentos deja el video en `ERROR`. Si falla el proveedor, el guion se reintenta solo cada 45 s durante 5 minutos y luego queda en `ERROR`. En los dos casos, "Reintentar" vuelve a escribir el guion sin consumir el video del día. No se ofrece si el error no se arregla reintentando (por ejemplo, el producto ya no tiene fotos).

### 10.5 Generación y consumo

- **RN-26.** Generar un video consume 1 video del día, en el momento en que el usuario aprueba el storyboard. El día es el calendario de Lima y los videos no usados no se acumulan. Si ya usó los videos del día, no puede aprobar y ve cuándo vuelve a tener disponible.
- **RN-27.** Si el video termina en ERROR por una falla del sistema, se devuelve el video consumido. *Desde el 2026-11-12:* un video que falló al generarse se puede reintentar, y vuelve a consumir el video del día; uno que falló al escribir su guion se reintenta sin consumir (RN-25).
- **RN-28.** Cada video permite las regeneraciones de plano que define su plan (3 en Lite). Agotadas, no se puede regenerar, pero sí editar textos. *Cambio del 2026-11-25 (ADR 0026):* se regenera desde la edición del plano. Si la toma tiene correcciones nuevas, antes se reescribe con el modelo de texto; si eso falla, no se regenera y la regeneración no se descuenta (503 `CORRECCION_NO_DISPONIBLE`). Una segunda regeneración con las mismas correcciones no vuelve a reescribir la toma.
- **RN-29.** Editar un texto no consume videos ni regeneraciones. *Cambio del 2026-11-25 (ADR 0026):* guardar correcciones tampoco consume nada ni recompone el video. Reescribir la toma con ellas registra el costo de un guion (RN-32), también si la respuesta no sirve.
- **RN-30.** Un plano tiene dos intentos; si los dos fallan, se aplica la sección 8.5 (sin respaldo sin IA desde el 2026-11-06, ADR 0020).
- **RN-31.** El video final dura exactamente 15 segundos y cumple las especificaciones de la sección 7.4.
- **RN-32.** Cada llamada a un proveedor de IA registra su costo estimado.

### 10.6 Publicación

- **RN-33.** Solo se publica un video APROBADO.
- **RN-34.** Para publicar se necesita una cuenta profesional de Instagram conectada y con el token vigente; si venció, se pide reconectar.
- **RN-35.** La descripción y los hashtags pueden editarse antes de publicar, respetando la RN-24.
- **RN-36.** Una publicación programada debe ser al menos 10 minutos a futuro y como máximo 30 días.
- **RN-37.** Antes de publicar se consulta el límite de publicaciones de Instagram; si está agotado, se informa y se sugiere programar.
- **RN-38.** Un video publicado no puede volver a editarse ni a publicarse en la misma cuenta.

### 10.7 Administración

- **RN-39.** El administrador ve los datos de todos los negocios, pero nunca sus contraseñas ni sus tokens de Instagram.
- **RN-40.** Al crear el negocio, el nicho elegido no puede cambiarse después.

### 10.8 Planes, suscripciones y pagos

- **RN-41.** Cada negocio tiene exactamente una suscripción, con su plan, su monto mensual, su fecha de inicio y su próxima fecha de pago. El plan, el monto y la fecha del primer pago son obligatorios al crear el negocio.
- **RN-42.** Al registrar un pago, la próxima fecha de pago avanza un mes, conservando el día. Si ese día no existe en el mes siguiente (por ejemplo, el 31), se usa el último día del mes.
- **RN-43. Estado de pago**, calculado cada día:
  - **AL_DIA:** faltan más días que los días de aviso (5 por defecto).
  - **POR_VENCER:** faltan entre 1 y los días de aviso.
  - **VENCE_HOY:** la fecha de pago es hoy.
  - **VENCIDO:** la fecha de pago ya pasó y no se registró el pago.
- **RN-44. Notificaciones del administrador.** Una tarea diaria crea una notificación al entrar en POR_VENCER, VENCE_HOY y VENCIDO, y nunca repite el mismo tipo para el mismo negocio y el mismo período.
- **RN-45.** Un pago vencido **no suspende automáticamente** al negocio en el MVP. A los 7 días de vencido, se crea una notificación que sugiere suspenderlo, y el administrador decide.
- **RN-46. Plan Lite**, el único del MVP: 1 video por día, 3 regeneraciones de plano por video, Gemini como modelo de texto, Veo 3.1 Lite como modelo de video, sin personas y con las opciones de producción fijas de la sección 8.6. *Desde el 2026-11-05 (ADR 0017), el plan Lite usa Gemini Omni Flash (`GEMINI_OMNI`, Google AI Studio, unos 0,07 dólares por segundo a 720p) con la misma clave que el guion; Veo 3.1 Lite (Google Cloud) queda listo e inactivo.* *Cambio del 2026-11-25 (ADR 0022, `V11`): el plan Lite vuelve a usar Veo 3.1 Lite (Google Cloud) para el video; Gemini Omni Flash queda sin plan.*
- **RN-47.** Todo plan debe tener un modelo de texto y un modelo de video, ambos ACTIVOS y del tipo correcto.
- **RN-48.** No se puede desactivar un modelo que esté asignado a un plan activo, o a un plan inactivo que todavía tenga negocios; antes hay que asignar otro a ese plan.
- **RN-49.** Un cambio de plan aplica a los videos que se creen desde ese momento; los videos en proceso terminan con el plan con el que empezaron.

### 10.9 Beneficios temporales

- **RN-50. Plan efectivo.** Si el negocio tiene un beneficio temporal vigente, se usa el plan del beneficio; si no, el plan de su suscripción. *Cambio del 2026-11-25 (ADR 0026):* un beneficio está vigente mientras no esté terminado y le queden usos. El video guarda el beneficio con el que nació. **Un uso** es un video creado con el beneficio y aprobado con "Crear mi video" (o reintentado después de un error de generación); si el video falla y se devuelve el video del día (RN-27), también vuelve el uso.
- **RN-51.** Un beneficio tiene fecha y hora de inicio y de fin, un motivo obligatorio y una duración máxima de 30 días. Un negocio puede tener solo un beneficio vigente a la vez. *Cambio del 2026-11-25 (ADR 0026):* en lugar de fechas, un beneficio tiene una **cantidad de usos, de 1 a 30**, y un motivo obligatorio. Un negocio puede tener solo un beneficio vigente a la vez (`BENEFICIO_VIGENTE`).
- **RN-52.** Al terminar el beneficio, el negocio vuelve solo a su plan, sin intervención del administrador. *Cambio del 2026-11-25 (ADR 0026):* el beneficio termina al gastarse sus usos (queda **Agotado**) o cuando el administrador lo termina (**Terminado**). Un video creado con el beneficio que todavía no se aprobó ya no se puede aprobar si el beneficio se agotó (409 `BENEFICIO_AGOTADO`) o terminó (409 `BENEFICIO_TERMINADO`): el negocio lo descarta y crea otro con su plan.
- **RN-53.** El beneficio cambia los modelos, las regeneraciones y los videos por día del plan, pero no el monto de la suscripción ni la fecha de pago. *Desde el 2026-11-25 (ADR 0026)* sigue igual: los videos por día del plan del beneficio limitan cuántos usos se pueden gastar cada día.
- **RN-54.** Cada video guarda el plan y los modelos con los que se generó, para que el consumo y los costos queden bien registrados aunque el beneficio termine durante la generación.

### 10.10 Integraciones de IA

- **RN-55.** Las credenciales de los proveedores **nunca se guardan en la base de datos ni se vuelven a mostrar**: se guardan en AWS Secrets Manager (en desarrollo, en un archivo fuera del repositorio), y el modelo solo indica el nombre del secreto. *Cambio del 2026-11-06 (ADR 0018):* el administrador puede pegarlas o reemplazarlas en **Ajustes → Integraciones y claves**; después, el panel solo muestra una pista (los últimos 4 caracteres o el correo de la cuenta de servicio), si está configurada y de dónde viene, y permite probar la conexión.
- **RN-58 (agregada el 2026-11-06, ADR 0019).** El administrador puede **entrar como un negocio** desde su detalle y verlo tal como lo ve su usuario, con acceso completo salvo cambiar su contraseña. Un aviso fijo lo indica y permite volver al panel; cada entrada queda en el registro de la aplicación.
- **RN-56.** Un modelo solo puede usar un adaptador que exista en el código (hoy `GEMINI`, `GEMINI_CLOUD`, `GEMINI_OMNI` y `VEO`). Un modelo nuevo de un proveedor ya integrado (por ejemplo, Veo 3.1 Fast) se agrega desde el panel, sin programar; un proveedor nuevo (por ejemplo, Runway) requiere programar su adaptador.
- **RN-57.** Si una llamada a un modelo falla por un error del proveedor (credencial inválida, servicio caído), se crea una notificación INTEGRACION_CON_ERROR para el administrador.

---

## 11. Integraciones externas

### 11.1 Google: Gemini y Veo

En el MVP, una sola integración con la API de Gemini, con una sola clave, cubre los dos modelos.

*Cambio del 2026-11-28 (estado final, por los ADR 0015, 0017 y 0022):* Veo ya no está en la API de Gemini, así que hacen falta **dos credenciales de Google**: la clave de Google AI Studio para el guion con Gemini y la de Google Cloud (Vertex AI) para los clips con Veo: el JSON de una cuenta de servicio o una clave de API de Google Cloud con el ID del proyecto en los parámetros del modelo.

**Veo (video).** 
Se usa en modo imagen a video. Veo 3.1 Lite cuesta 0,05 dólares por segundo a 720p, y Veo 3.1 Fast entre 0,10 y 0,12 dólares por segundo. La generación es asíncrona: se crea la tarea, se consulta su estado y se descarga el clip. *Cambio del 2026-11-25 (ADR 0022, `V11`):* hay tres modelos de Veo registrados en Google Cloud, con la misma configuración (720p, 9:16, sin audio, clips de 4, 6 u 8 s): **Veo 3.1 Lite** (`veo-3.1-lite-generate-001`, el del plan Lite), **Veo 3.1 Fast** (`veo-3.1-fast-generate-001`, costo de referencia 0,10 dólares por segundo) y **Veo 3.1** (`veo-3.1-generate-001`, 0,40 dólares por segundo). Los costos de Fast y estándar son conservadores (con audio) y se ajustan desde el panel con la factura real.

### 11.2 Gemini (texto)

Genera el guion en formato JSON. El costo por guion es de unos pocos centavos. Más adelante pueden agregarse otros proveedores de texto (por ejemplo, Claude) con su propio adaptador.

### 11.3 Instagram

*Cambio del 2026-11-25 (ADR 0026): la publicación en Instagram queda **fuera del MVP** (futuro).* El negocio descarga su video y lo sube a mano. Lo que sigue describe cómo se integrará cuando se retome la fase 6.

- Se usa la **API de Instagram con inicio de sesión de Instagram**, que solo requiere una cuenta profesional (empresa o creador), sin página de Facebook.
- Permisos: `instagram_business_basic` e `instagram_business_content_publish`.
- **Publicación de un Reel en dos pasos:** se crea un contenedor con `media_type=REELS` y la dirección del video (`video_url`); cuando su estado es `FINISHED`, se publica con `media_publish`.
- **El video debe estar en una dirección pública** en el momento de la publicación: se usa un enlace prefirmado de S3 con vencimiento de una hora.
- **Formato aceptado:** MP4 con video H.264 y audio AAC.
- **Revisión de la app:** para usarse con cualquier cliente, la app debe aprobar la revisión de Meta. Mientras tanto, en modo de desarrollo, solo funciona con cuentas registradas con un rol en la app; esto alcanza para el curso.
- Los tokens de larga duración se renuevan automáticamente antes de vencer.

### 11.4 AWS

- **S3:** fotos, logos, clips, música y videos finales, en un bucket privado. El frontend sube las fotos directamente a S3 con enlaces prefirmados que genera el backend.
- **RDS:** PostgreSQL.
- **EC2** (o Elastic Beanstalk con Docker): el backend y FFmpeg, detrás de un balanceador con HTTPS.
- **S3 + CloudFront:** el frontend de React, con la ruta `/api/*` dirigida al backend, para que ambos compartan dominio y la cookie de sesión funcione.
- **Secrets Manager o Parameter Store:** las credenciales.
- **CloudWatch:** los registros.
- **Rekognition (S):** detección de rostros en las fotos.

*Cambio del 2026-11-25 (ADR 0027):* para la demostración se usa solo lo necesario, en `us-east-1`. Un **Application Load Balancer** con certificado de ACM (`autoreel.sapps.lat`) reemplaza a CloudFront y envía todo a **una EC2 con Docker**, donde el **backend sirve también el frontend compilado**: no hay S3 para el frontend. Las credenciales van en **Secrets Manager** (no Parameter Store). No se usan CloudWatch Logs, ECR ni NAT. En resumen, lo que se usa es:

- **EC2 con Docker:** un solo contenedor con el backend, FFmpeg 7.1 y el frontend compilado, que sirve el mismo backend.
- **Application Load Balancer + ACM:** HTTPS para `https://autoreel.sapps.lat`; el 80 redirige al 443.
- **RDS:** PostgreSQL 17, privada.
- **S3:** un bucket privado para los archivos, con CORS y la regla que expira `subidas/` a 1 día.
- **Secrets Manager:** `autoreel/app` (lo carga `SecretosDeArranque` al arrancar) y las claves de IA (`SecretosDeAws`).
- **Registros:** en Docker, en la instancia (sin CloudWatch Logs).

Detalle en `docs/proyecto/despliegue-aws.md`.

*Cambio del 2026-11-28:* AutoReel corrió en `https://autoreel.sapps.lat` para la demostración del 2026-11-26. Después de la presentación, el 2026-11-28, se borraron todos los recursos de AWS para no generar costos; la dirección ya no responde. El código del despliegue y la guía se conservan como referencia para volver a desplegar.

### 11.5 Integraciones administrables

Cada modelo de IA es un registro de la tabla `ModeloIA`, que el administrador ve en **Ajustes → Integraciones**. El código tiene un **adaptador por proveedor** (`GEMINI` para texto, `VEO` para video), y cada adaptador lee de su registro el identificador exacto del modelo y sus parámetros. Por eso:

- **Pasar de Veo 3.1 Lite a Veo 3.1 Fast** es crear un registro nuevo con el mismo adaptador y otro identificador de modelo, y asignarlo a un plan.
- **Agregar Runway** es programar un adaptador `RUNWAY` y luego registrar sus modelos.

Al generar un video, una **fábrica de proveedores** obtiene el plan efectivo del negocio, lee sus modelos y entrega la implementación correspondiente. El resto del proceso no sabe qué proveedor se está usando.

---

## 12. Arquitectura

### 12.1 Decisión

**Backend API REST en Spring Boot y frontend en React**, por cuatro razones:

1. **Experiencia de usuario:** el chat, el carrusel de productos, el storyboard editable y el aviso de "tu video está listo" necesitan una interfaz interactiva que Thymeleaf no resuelve bien.
2. **Crecimiento:** la misma API servirá mañana a una aplicación móvil, sin rehacer el backend.
3. **Despliegue:** el frontend se sirve como archivos estáticos desde S3 y CloudFront, que es barato y escala solo; el backend escala por separado. *Cambio del 2026-11-25 (ADR 0027):* en el despliegue de la demostración, el mismo backend sirve los archivos estáticos detrás de un balanceador.
4. **Producto real:** es la arquitectura habitual de un SaaS, y facilita incorporar desarrolladores.

### 12.2 Backend: monolito modular

Un solo servicio Spring Boot, organizado **por módulos de negocio**. Cada módulo tiene sus capas internas: `api` (controladores y DTO), `aplicacion` (servicios), `dominio` (entidades, enumeraciones y reglas) e `infraestructura` (repositorios y adaptadores externos).

```text
backend/src/main/java/com/autoreel/
├── AutoReelApplication.java
├── compartido/      errores, seguridad, configuración, utilidades de JSON
├── auth/            inicio de sesión, JWT, cambio de contraseña
├── admin/           gestión de negocios
├── facturacion/     planes, suscripciones, pagos, beneficios y notificaciones del administrador
├── ia/              modelos de IA, fábrica de proveedores y adaptadores (Gemini, Veo)
├── negocio/         perfil y onboarding
├── nicho/           interfaz PaqueteNicho, registro de paquetes
│   └── pasteleria/  PaquetePasteleria
├── catalogo/        productos y fotos
├── chat/            conversación guiada y agrupación de mensajes
├── video/           guion, storyboard, generación, composición, estados
├── publicacion/     Instagram, programación (futuro, fuera del MVP)
├── almacenamiento/  puerto de archivos y adaptador S3
└── costos/          registro de costos
```

**Puertos y adaptadores:** cada proveedor externo se usa a través de una interfaz del dominio, con su implementación en `infraestructura`:

- `GeneradorDeClips` → `VeoGeneradorDeClips` (después, `RunwayGeneradorDeClips`).
- `Guionista` → `GeminiGuionista` (después, otros proveedores de texto).
- `ComponedorDeVideo` → `FfmpegComponedor`.
- `AlmacenDeArchivos` → `S3Almacen`.
- `PublicadorSocial` → `InstagramPublicador` (futuro, fuera del MVP desde el ADR 0026).

La implementación que se usa en cada video la elige la fábrica de proveedores según el plan efectivo del negocio (sección 11.5).

**Tareas en segundo plano:** una tabla de tareas en PostgreSQL y un procesador programado (`@Scheduled`) que cada 10 segundos avanza los videos pendientes: envía los clips, consulta su estado, compone y publica los programados. Otra tarea diaria, a las 00:10 hora de Lima, calcula los estados de pago y crea las notificaciones del administrador. Es simple, sobrevive a reinicios y, cuando el volumen lo exija, puede reemplazarse por Amazon SQS sin cambiar el dominio.

**Tecnologías del backend:** Java 21, Spring Boot 3 (versión estable actual), Spring Web, Spring Security con JWT, Spring Data JPA, PostgreSQL, Flyway, Bean Validation, AWS SDK for Java v2, `RestClient` de Spring para las APIs externas, springdoc-openapi para documentar la API, y FFmpeg instalado en la imagen Docker.

### 12.3 Frontend

React con TypeScript y Vite, React Router, TanStack Query para los datos del servidor y Tailwind CSS. Diseño móvil primero.

```text
frontend/src/
├── api/          cliente HTTP y funciones por módulo
├── auth/         inicio de sesión, cambio de contraseña, rutas protegidas
├── admin/        lista, detalle y creación de negocios
├── onboarding/   asistente de tres pasos
├── chat/         pantalla principal
├── catalogo/     productos y subida de fotos
├── videos/       storyboard, revisión e historial
├── ajustes/      perfil, contraseña y "¿Olvidaste tu contraseña?" (Instagram, futuro)
└── componentes/  piezas reutilizables
```

---

## 13. API REST

**Autenticación**

- `POST /api/auth/login`, `POST /api/auth/logout`, `POST /api/auth/cambiar-contrasena`, `GET /api/auth/yo`.
- `POST /api/auth/volver-al-panel`: el administrador que entró como un negocio vuelve a su sesión (ADR 0019).
- `POST /api/auth/solicitar-reinicio`: el negocio que olvidó su contraseña le avisa al administrador (desde el 2026-11-25, ADR 0026).

**Administración** (rol ADMIN)

- `GET /api/admin/negocios`, `POST /api/admin/negocios`, `GET /api/admin/negocios/{id}`.
- `POST /api/admin/negocios/{id}/reiniciar-contrasena`.
- `POST /api/admin/negocios/{id}/suspender`, `POST /api/admin/negocios/{id}/reactivar`, `PUT /api/admin/negocios/{id}/plan`.
- `GET /api/admin/nichos`, `GET /api/admin/costos?mes=` y, desde el 2026-11-25, `GET /api/admin/costos/diario?mes=` (el gráfico por día).
- `GET /api/admin/negocios/{id}/pagos`, `POST /api/admin/negocios/{id}/pagos` y, desde el 2026-11-25, `POST /api/admin/negocios/{id}/pagos/url-subida-comprobante`.
- `GET /api/admin/notificaciones`, `POST /api/admin/notificaciones/{id}/leida`, `POST /api/admin/notificaciones/leidas`.
- `GET`, `POST /api/admin/planes`, `PUT /api/admin/planes/{id}`.
- `GET /api/admin/integraciones` (modelos, credenciales y adaptadores), `POST /api/admin/modelos-ia`, `PUT /api/admin/modelos-ia/{id}`, `POST /api/admin/modelos-ia/{id}/probar`, `POST /api/admin/modelos-ia/{id}/activar`, `POST /api/admin/modelos-ia/{id}/desactivar`.
- `PUT /api/admin/credenciales` (pegar una clave) y `DELETE /api/admin/credenciales?nombre=` (ADR 0018).
- `GET`, `POST /api/admin/negocios/{id}/beneficios`, `DELETE /api/admin/negocios/{id}/beneficios/{idBeneficio}`.
- `POST /api/admin/negocios/{id}/entrar`: entrar como el negocio (ADR 0019).

**Negocio** (rol NEGOCIO)

- `GET /api/nicho/configuracion`: preguntas del onboarding, temporadas y estilos del paquete.
- `GET` y `PUT /api/perfil`, `POST /api/perfil/completar-onboarding`.
- `POST /api/archivos/url-subida`: enlace prefirmado para subir una foto o el logo.
- `GET`, `POST`, `PUT /api/productos`, `POST /api/productos/{id}/archivar`, `POST /api/productos/{id}/reactivar`.
- `POST /api/chat/conversaciones`, `GET /api/chat/conversaciones/actual`, `POST /api/chat/conversaciones/{id}/mensajes`.
- `GET /api/videos`, `GET /api/videos/{id}`.
- `PUT /api/videos/{id}/planos/{orden}`: editar texto o cambiar foto en el storyboard y en la revisión (en la revisión, una foto nueva pide un clip nuevo). *Desde el 2026-11-25 (ADR 0026):* texto o correcciones; ya no cambia la foto.
- `POST /api/videos/{id}/aprobar-storyboard`, `POST /api/videos/{id}/planos/{orden}/regenerar` (desde el 2026-11-25, con un `{texto}` opcional), `POST /api/videos/{id}/aprobar`, `POST /api/videos/{id}/descartar`.
- `GET /api/videos/{id}/descarga`.
- `GET /api/instagram/conectar`, `GET /api/instagram/callback`, `DELETE /api/instagram` (**futuro, fuera del MVP** desde el 2026-11-25, ADR 0026).
- `POST /api/videos/{id}/publicar` (ahora o programado) (**futuro**, igual).

Todas las respuestas de error tienen la forma `{"codigo": "...", "mensaje": "..."}`, con mensajes en español listos para mostrar.

---

## 14. Pantallas

**Administrador**

- **Inicio de sesión.**
- **Barra superior con campana de notificaciones**, con el número de notificaciones sin leer. Cada notificación de pago tiene el botón "Registrar pago". *Desde el 2026-11-25*, la solicitud de contraseña de un negocio tiene "Ir a reiniciar contraseña".
- **Lista de negocios:** tabla con búsqueda, filtro por estado de pago, la próxima fecha de pago con un color según su estado (verde al día, amarillo por vencer, naranja hoy, rojo vencido) y el botón "Crear negocio".
- **Crear negocio:** nicho (Pastelería marcado), nombre, correo, plan (Lite marcado), monto mensual y fecha del primer pago. Al confirmar, una ventana muestra la contraseña temporal y el enlace, con un botón "Copiar mensaje para el cliente".
- **Detalle del negocio:** datos, suscripción con el plan que rige hoy y sus modelos de video y de texto, historial de pagos con el botón "Registrar pago", consumo del mes, costo estimado (del mes y de cada video), beneficios con el botón "Otorgar beneficio", catálogo y videos, y los botones "Entrar como el negocio", reiniciar contraseña, suspender y cambiar plan. *Desde el 2026-11-25:* "Registrar pago" permite adjuntar el comprobante (y el historial, "Ver comprobante"), y cada beneficio muestra sus usos ("3 de 5 usos").
- **Costos:** costo estimado de IA por negocio en el mes elegido (clips y guiones). *Desde el 2026-11-25:* entre las cifras y la tabla, un gráfico de líneas con el costo acumulado de cada negocio por día del mes.
- **Ajustes → Planes:** lista de planes con sus videos por día, regeneraciones, modelos y precio; crear y editar planes.
- **Ajustes → Integraciones y claves:** las claves de cada proveedor (pegar o cambiar; solo se ve una pista y su origen) y la lista de modelos de IA con su proveedor, tipo, identificador, costo de referencia, estado y planes que lo usan, más los botones "Probar conexión", "Activar", "Desactivar", "Editar" y "Agregar modelo".
- **Dentro de un negocio:** una franja fija "Estás viendo AutoReel como …" con el botón "Volver al panel".

**Negocio**

- **Inicio de sesión** y **creación de contraseña.**
- **Onboarding:** ventana de pantalla completa en tres pasos, con barra de progreso. Especialidad, clientes y canales tienen un chip "Otros" con texto de hasta 40 caracteres.
- **Chat (pantalla principal):** centrado, con burbujas de conversación, botones de respuesta rápida, caja de texto (también en la primera pregunta) con un ejemplo de respuesta, carrusel de productos, subida de fotos con ejemplos y el aviso en un botón "?".
- **Storyboard:** cuatro tarjetas verticales con la foto, el movimiento descrito en palabras simples y el texto editable, más el botón "Crear mi video" y el consumo del plan. *Cambio del 2026-11-25 (ADR 0022):* arriba, "La idea" con el nombre de la estructura y de la creatividad y la idea del video; luego una tarjeta por toma (de 1 a 4: "Gancho", "Toma 2"…) con su foto, sus segundos, "Toma: …" (la descripción en español) y el texto, que puede decir "Sin texto en pantalla" y "Agregar texto" fuera del gancho; y al final el cierre. *Cambio del 2026-11-25 (ADR 0026):* cada toma tiene "Editar texto y correcciones" (el texto en pantalla y "¿Qué no quieres que aparezca?"), sin "Cambiar foto".
- **Generando:** pantalla de espera con mensajes amables; el usuario puede salir y recibe el aviso cuando está listo.
- **Revisión:** reproductor vertical, botones "Regenerar este plano" y "Editar texto", y "Aprobar". *Cambio del 2026-11-25 (ADR 0026):* debajo del reproductor, el texto de la publicación; en cada toma, "Editar texto y correcciones" ("Regenerar plano" aparece dentro, después de guardar).
- **Publicar:** descripción y hashtags editables, y las opciones "Publicar ahora", "Programar" y "Descargar". *Desde el 2026-11-25, fuera del MVP: solo "Descargar".*
- **Mis videos:** historial con miniatura y estado.
- **Catálogo:** productos con sus fotos (sin temporadas en el MVP).
- **Ajustes:** perfil, contraseña e Instagram. *Cambio del 2026-11-25 (ADR 0026):* perfil y contraseña, con el botón "¿Olvidaste tu contraseña?". Sin Instagram.

---

## 15. Costos y planes

### 15.1 Costo por video

Con 3 clips de 4 segundos (12 segundos de IA):

- **Veo 3.1 Lite:** 12 × 0,05 = **0,60 dólares**.
- **Gemini Omni Flash a 720p (el del plan Lite desde el 2026-11-05 hasta `V11`, el 2026-11-25; hoy, Veo 3.1 Lite):** 12 × 0,07 ≈ **0,84 dólares**.
- **Veo 3.1 Fast a 1080p:** 12 × 0,12 = **1,44 dólares**.
- A eso se suman el guion (centavos), la composición con FFmpeg (sin costo por video) y las regeneraciones.

*Cambio del 2026-11-25 (ADR 0022):* los segundos de IA dependen de la estructura, porque cada toma pide la duración más corta de Veo que la cubre (4, 6 u 8 s):

| Estructura | Clips pedidos | Segundos de IA | Veo 3.1 Lite (0,05) | Veo 3.1 Fast (0,10) | Veo 3.1 (0,40) |
|---|---|---|---|---|---|
| Rápida | 4 de 4 s | 16 | 0,80 | 1,60 | 6,40 |
| Clásica | 3 de 4 s | 12 | 0,60 | 1,20 | 4,80 |
| Historia | 2 de 6 s | 12 | 0,60 | 1,20 | 4,80 |
| Plano único | 1 de 8 s | 8 | 0,40 | 0,80 | 3,20 |

La estructura Rápida paga 16 segundos para 12 segundos de video. El guion cuesta algo más que antes, porque lleva las fotos del producto como imágenes.

### 15.2 Plan del MVP: Lite

- **Contenido:** 1 video por día, con 3 regeneraciones de plano por video.
- **Modelos:** Gemini para el texto y Gemini Omni Flash para el video (antes Veo 3.1 Lite; ADR 0017). *Cambio del 2026-11-25 (ADR 0022, `V11`):* de nuevo Veo 3.1 Lite (Google Cloud) para el video; con él, un video cuesta entre 0,40 y 0,80 dólares según la estructura (sección 15.1).
- **Restricciones:** sin personas, sin voz, opciones de producción fijas.
- **Costo para nosotros**, si el cliente usa todos los días: 30 videos × 0,60 = **18 dólares al mes**. Si además usa todas sus regeneraciones (3 planos más de 4 segundos cada uno), el máximo teórico sube a unos 36 dólares. En la práctica se espera entre 20 y 27 dólares, y menos si el cliente no crea un video todos los días.
- **Precio sugerido a validar:** entre 49 y 59 dólares mensuales, para mantener un margen razonable incluso con uso intensivo.

### 15.3 Planes futuros (ejemplo)

- **Pro:** el mismo video por día, con Veo 3.1 Fast a 1080p (12 × 0,12 = 1,44 dólares por video) y más regeneraciones.
- **Premium:** Veo 3.1 estándar o Runway, y opciones de producción personalizables.

Con el plan Pro creado, el administrador también podrá ofrecerlo como **beneficio temporal** a un cliente del plan Lite.

---

## 16. Datos iniciales

- Un **administrador**, con correo y contraseña definidos por variables de entorno.
- Los **modelos de IA** (migraciones V2 y V7): Gemini (texto, `GEMINI`) y Gemini Omni Flash (video, `GEMINI_OMNI`), activos con el secreto `autoreel/gemini`; Gemini en Google Cloud (`GEMINI_CLOUD`) y Veo 3.1 Lite (`VEO`), inactivos con el secreto `autoreel/google-cloud`. *Cambio del 2026-11-25 (ADR 0022):* `V10` agrega a Veo el parámetro `duracionesClip` (4, 6 y 8 s), y `V11` activa Veo 3.1 Lite, lo pone en el plan Lite y agrega, activos y con su misma configuración, Veo 3.1 Fast y Veo 3.1. *Estado final (2026-11-28), en una instalación nueva:* Gemini (AI Studio) para el texto y Veo 3.1 Lite (Google Cloud) para el video, en el plan Lite; Veo 3.1 Fast, Veo 3.1 y Gemini Omni Flash, activos y sin plan; Gemini (Google Cloud), inactivo.
- El **plan Lite** de la sección 15.2.
- Una **biblioteca de música** con al menos tres pistas libres de derechos por estilo (casero, elegante y divertido), con su licencia registrada.
- En el perfil de desarrollo, un **negocio de ejemplo** ("Pastelería Dulce Encanto", Miraflores) con su perfil completo y tres productos con fotos.

---

## 17. Casos de verificación

**Administración y acceso**

- **V01.** El administrador crea un negocio: ve la contraseña temporal una sola vez, y el negocio aparece en la lista.
- **V02.** Crear un negocio con un correo ya registrado muestra un error.
- **V03.** El usuario inicia sesión con la contraseña temporal y solo puede ir a crear su contraseña.
- **V04.** Una contraseña nueva de 7 caracteres, sin número o con confirmación distinta, se rechaza.
- **V05.** Una contraseña temporal de hace más de 48 horas se rechaza.
- **V06.** Después de reiniciar la contraseña, la anterior deja de funcionar y la sesión abierta se cierra.
- **V07.** El usuario de un negocio no puede abrir `/admin` ni llamar a `/api/admin/...`.
- **V08.** Un negocio no puede ver los productos ni los videos de otro.
- **V09.** Un negocio suspendido no puede iniciar sesión.

**Onboarding y catálogo**

- **V10.** Sin completar el onboarding, el chat no deja crear videos.
- **V11.** Un producto con solo dos fotos no aparece para elegir en el chat. *Cambio del 2026-11-25 (ADR 0022):* un producto sin su Foto 1 no aparece; uno con solo su Foto 1 sí aparece y se puede usar.
- **V12.** Una foto de 800 píxeles en su lado menor se rechaza.
- **V13.** En verano, el carrusel muestra primero los productos etiquetados como "verano".
- **V14.** Un producto subido desde el chat sin aceptar guardarlo no aparece en el catálogo.

**Chat**

- **V15.** Tres mensajes enviados en 3 segundos se registran como una sola respuesta.
- **V16.** Una respuesta con "¿" recibe el mensaje fijo y la misma pregunta otra vez.
- **V17.** En un video de tipo Promoción, responder "no" a la pregunta del precio se rechaza.

**Guion y storyboard**

- **V18.** El storyboard tiene 4 planos con las fotos y los textos dentro de sus límites. *Cambio del 2026-11-25 (ADR 0022):* tiene las tomas de la estructura que eligió la IA (de 1 a 4) más el cierre, con fotos del producto, la idea del video, el texto del gancho y los textos dentro del máximo de la estructura; los segundos suman 15.
- **V19.** Si el usuario no escribió un precio, el guion no muestra ninguno. *Desde el 2026-11-12:* si escribió una instrucción en lugar de un precio ("no menciones precio, solo que están recién salidas del horno"), el cierre no tiene precio y muestra una frase de la IA ("Recién salidas del horno"), nunca la instrucción. Si escribió un precio real, el cierre lo muestra con sus mismos números y moneda.
- **V20.** Si el modelo devuelve un guion inválido tres veces, se usa el guion de respaldo y el usuario igual ve su storyboard. *Cambio del 2026-11-12:* el video pasa a `ERROR` sin consumir el video del día, y "Reintentar" lo devuelve a "Preparando propuesta" sin consumirlo. Sin credencial de texto, el guion se reintenta solo durante 5 minutos y luego pasa a `ERROR`.
- **V21.** Editar un texto del storyboard por encima del límite muestra un error.

**Generación**

- **V22.** Aprobar el storyboard consume el video del día; un segundo video el mismo día no se puede aprobar, y al día siguiente sí.
- **V23.** El video final dura 15 segundos, es vertical de 1080 × 1920 y tiene música.
- **V24.** *Cambio del 2026-11-06:* si un clip falla dos veces, el video pasa a ERROR y se devuelve el video del día; en una regeneración, el plano conserva su clip anterior y la regeneración no se descuenta.
- **V25.** Editar un texto después de generado no consume regeneraciones. *Cambio del 2026-11-25 (ADR 0026):* guardar correcciones tampoco consume regeneraciones ni recompone. Al regenerar ese plano, el modelo de texto reescribe la toma con las correcciones una sola vez (se registra el costo del guion) y el clip nuevo usa la toma nueva; si la reescritura falla, la regeneración no se descuenta.
- **V26.** Después de 3 regeneraciones, el botón de regenerar se desactiva, pero se pueden seguir editando textos. *Cambio del 2026-11-25 (ADR 0026):* el botón "Regenerar plano" vive dentro de la edición y deja de aparecer al agotarse ("Ya usaste las regeneraciones de este video."); el texto y las correcciones se siguen editando.
- **V27.** Un video en ERROR por falla del sistema devuelve el video consumido.

**Publicación**

- **V28.** Sin Instagram conectado, el botón "Publicar ahora" lleva a conectar la cuenta.
- **V29.** Un video aprobado se publica como Reel y queda el enlace a la publicación.
- **V30.** Programar para dentro de 5 minutos se rechaza; para dentro de 1 hora, se publica a esa hora.
- **V31.** Un video ya publicado no puede volver a publicarse.

**Costos**

- **V32.** Cada video registra el costo estimado de sus clips y su guion, y el administrador lo ve en el detalle del negocio.

**Planes, pagos y notificaciones**

- **V33.** Crear un negocio sin plan, sin monto o sin fecha de pago muestra un error.
- **V34.** Con la fecha de pago el 15 y 5 días de aviso, el día 10 aparece la notificación "por vencer"; el día 15, "vence hoy"; el día 16, "vencido". Ninguna se repite.
- **V35.** Al registrar el pago del 15 de enero, la próxima fecha pasa al 15 de febrero; un pago con fecha el 31 de enero pasa al 28 de febrero (o al 29 en año bisiesto).
- **V36.** A los 7 días de vencido aparece la sugerencia de suspender, y el negocio sigue activo hasta que el administrador lo suspenda.

**Integraciones y beneficios**

- **V37.** En Integraciones aparecen Gemini, Gemini Omni Flash y Veo 3.1 Lite, y "Probar conexión" informa si la credencial funciona. *Desde el 2026-11-25 (`V11`)* también Veo 3.1 Fast y Veo 3.1.
- **V38.** Desactivar Veo 3.1 Lite mientras el plan Lite lo usa muestra un error.
- **V39.** Un video del plan Lite registra Gemini y Veo 3.1 Lite como modelos usados.
- **V40.** Con un plan Pro de prueba que use otro modelo de video, un beneficio temporal de un día hace que los videos de ese día usen el modelo del Pro, y al día siguiente el negocio vuelve al Lite solo. *Cambio del 2026-11-25 (ADR 0026):* un beneficio de 2 usos del plan Pro hace que los videos nuevos usen el modelo del Pro; al aprobar dos videos, el beneficio queda **Agotado** y el negocio vuelve solo al Lite (un tercer video creado con el Pro no se aprueba: 409 `BENEFICIO_AGOTADO`). Si un video del beneficio falla, vuelven el video del día y el uso. El beneficio no vence por fecha: 40 días después sigue vigente si le quedan usos.
- **V41.** Un beneficio sin motivo, o de más de 30 días, se rechaza. *Cambio del 2026-11-25 (ADR 0026):* se rechaza un beneficio sin motivo, con 0 o más de 30 usos, con el mismo plan de la suscripción o si el negocio ya tiene uno vigente (409 `BENEFICIO_VIGENTE`).

---

## 18. Pruebas automatizadas recomendadas (sin TDD)

Pocas y enfocadas en lo que más puede fallar:

- Validador del guion: longitudes, listas permitidas, palabras prohibidas y que el precio coincida con el escrito. Desde el 2026-11-12, también el cierre (precio frente a instrucción, frase y ubicación) y la variedad de movimientos. *Desde el 2026-11-25 (ADR 0022)*, en lugar de la variedad: la estructura, la creatividad, la cantidad de tomas, las fotos, la toma y su descripción, y el texto opcional fuera del gancho. También la duración del clip que se pide para cada plano.
- Agrupación de mensajes del chat y detección de preguntas.
- Transiciones de estado del video.
- Cálculo de consumo diario y regeneraciones.
- Estado de pago, avance de la fecha de pago y generación de notificaciones.
- Resolución del plan efectivo con y sin beneficio temporal.
- Reglas de contraseña y de la contraseña temporal.
- Cálculo de temporadas y fechas especiales.

---

## 19. Plan por fases

1. **Base:** repositorio, backend y frontend, Docker, Flyway, autenticación, roles y panel de administración (crear negocio con plan y fecha de pago, contraseña temporal, reinicio).
2. **Negocio:** onboarding, perfil, subida de archivos a S3 y catálogo.
3. **Chat:** conversación guiada con la agrupación de mensajes y la detección de preguntas.
4. **Guion y storyboard:** modelos de IA en base de datos, fábrica de proveedores, adaptador Gemini, validador y guion de respaldo (quitado el 2026-11-12, ADR 0021).
5. **Generación:** adaptador Veo, procesador de tareas, composición con FFmpeg, plan de respaldo y revisión.
6. **Publicación:** conexión con Instagram, publicación y programación.
7. **Facturación:** pagos, estados de pago, notificaciones del administrador, gestión de planes, pantalla de integraciones, beneficios temporales y costos.
8. **Despliegue en AWS.**
9. **Opcional:** detección de rostros con Rekognition y calendario de fechas especiales.

Las fases 1 a 5 son el corazón del MVP: con ellas, una pastelería ya puede crear y descargar su video.

---

## 20. Guion de demostración

1. **Administrador:** crea "Pastelería Dulce Encanto" con el plan Lite y su fecha de pago, y copia la contraseña temporal y el enlace.
2. **Primer ingreso:** el negocio entra, crea su contraseña y completa el onboarding.
3. **Catálogo:** registra la "Torta Tres Leches de Fresa" con sus tres fotos y la etiqueta "verano". *Desde el 2026-11-25*, con su foto principal y, si quiere, dos fotos más de otros ángulos. *Desde el ADR 0026*, con su única foto.
4. **Chat:** elige "Producto estrella" y el producto del catálogo, y escribe dos mensajes seguidos sobre lo que lo hace especial (se agrupan). Escribe una pregunta y el chat le recuerda que solo recibe respuestas.
5. **Storyboard:** ajusta una frase y aprueba.
6. **Video:** recibe el Reel de 15 segundos, regenera un plano y aprueba. *Desde el 2026-11-25*, escribe una corrección ("que no tenga hojas de menta") y regenera el plano con ella.
7. **Publicación:** lo publica en una cuenta de Instagram de prueba y se abre la publicación. *Desde el 2026-11-25 (ADR 0026), fuera del MVP:* lo descarga.
8. **Administrador:** ve el video consumido, los modelos usados y el costo estimado de ese cliente, revisa una notificación de pago por vencer y registra el pago.

---

## 21. Fuera del alcance del MVP

- Registro público, pagos en línea y emisión de comprobantes (el cobro es manual).
- Planes distintos de Lite (el sistema queda preparado, pero no se crean en el MVP).
- Escribir las credenciales de los proveedores desde el panel. *Hecho en la fase 7 (ADR 0018):* las claves se pegan en Ajustes → Integraciones y claves y se guardan fuera de la base de datos.
- Publicación en Facebook (RF-30).
- Opciones de producción personalizables, voz en off y personas (sección 8.6).
- Otros nichos.
- Métricas de rendimiento de las publicaciones.
- Aplicación móvil nativa.
- Correos automáticos de bienvenida o de recuperación de contraseña. *Desde el 2026-11-25 (ADR 0026)*, el negocio pide una contraseña temporal desde Ajustes y el administrador recibe el aviso en la campana (RF-04, RF-15).
- **Publicación en Instagram** (RF-27 a RF-29, sección 11.3, `/api/instagram/**` y `POST /api/videos/{id}/publicar`), por decisión del usuario del 2026-11-25 (ADR 0026): el negocio descarga su video y lo sube a mano. Queda como trabajo futuro (fase 6).
- **Despliegue permanente en la nube.** *Cambio del 2026-11-28:* el despliegue en AWS de la fase 8 fue solo para la demostración y sus recursos se borraron; AutoReel se usa en local siguiendo el `README.md`.

---

## 22. Pendientes de definir

- **P-01.** Nombre definitivo del producto y dominio.
- **P-02.** Fuente de la biblioteca de música libre de derechos.
- **P-03.** Creación y verificación de la app en Meta, con las cuentas de Instagram de prueba.
- **P-04.** Precio del plan Lite, a validar con pastelerías reales.
- **P-05.** Tipografías por estilo (deben tener licencia de uso comercial).

---

## 23. Documentación del repositorio

El repositorio mantiene esta documentación, que se crea en la fase 1 y se actualiza al terminar cada fase:

*Cambio del 2026-11-28:* `docs/` se reorganizó. En `docs/` queda la documentación de **uso** (`README.md`, `funcionalidades.md` y los dos manuales); el resto pasó a `docs/proyecto/`. `CLAUDE.md` es local y no se versiona (ADR 0008).

- **`README.md`:** qué es AutoReel, tecnologías, requisitos, cómo ejecutar el backend y el frontend en local con Docker Compose, cuentas de prueba y enlaces al resto de la documentación. *Desde el 2026-11-28*, es una guía paso a paso para instalar y usar AutoReel en una PC con Windows.
- **`docs/README.md`:** índice de la documentación.
- **`docs/proyecto/README.md`:** índice de la documentación del proyecto, con la guía de lectura (por ejemplo, para el informe).
- **`docs/funcionalidades.md`:** las funcionalidades del software, explicadas para quien lo usa.
- **`docs/proyecto/resumen-del-proyecto.md`:** resumen del proyecto completo (problema, solución, alcance, arquitectura, tecnologías y resultados), como base para el informe.
- **`docs/proyecto/contexto-vision.md`** y **`docs/proyecto/plan-de-desarrollo.md`**, con los planes de las fases 2 a 5 (`docs/proyecto/plan-fase-N.md`).
- **`CLAUDE.md`:** las reglas de trabajo de la sección 0, para que cada sesión de Claude Code las respete.
- **`.env.example`:** todas las variables de entorno necesarias, con valores de ejemplo y sin credenciales reales.
- **`docs/proyecto/especificacion.md`:** este documento.
- **`docs/proyecto/arquitectura.md`:** módulos, capas, puertos y adaptadores, fábrica de proveedores y procesador de tareas, con diagramas Mermaid.
- **`docs/proyecto/modelo-de-datos.md`:** diagrama entidad-relación en Mermaid y descripción de cada tabla, actualizado con cada migración de Flyway.
- **`docs/proyecto/decisiones/`:** un registro de decisiones de arquitectura (ADR) por cada decisión importante, con contexto, decisión y consecuencias. Como mínimo: API REST con React, monolito modular, dos modelos de IA con plantilla fija para el video, tareas en base de datos en lugar de colas, y credenciales en Secrets Manager.
- **`docs/proyecto/api.md`:** cómo acceder a la documentación OpenAPI que genera springdoc, y cómo autenticarse para probarla.
- **`docs/proyecto/guias/nuevo-nicho.md`:** paso a paso para crear un paquete de nicho nuevo.
- **`docs/proyecto/guias/nuevo-proveedor-ia.md`:** paso a paso para agregar un modelo de un proveedor existente desde el panel, y para programar el adaptador de un proveedor nuevo.
- **`docs/proyecto/despliegue-aws.md`:** recursos de AWS, configuración de secretos, despliegue, actualización y vuelta atrás. *Desde el 2026-11-28*, solo como referencia: los recursos se borraron.
- **`docs/manual-administrador.md`:** cómo crear negocios, registrar pagos, atender notificaciones, gestionar planes e integraciones y otorgar beneficios.
- **`docs/manual-negocio.md`:** guía sencilla, con capturas, para el usuario del negocio: primer ingreso, onboarding, catálogo, cómo tomar buenas fotos, crear un video y publicarlo. *Desde el 2026-11-25 (ADR 0026)*, descargarlo y subirlo a Instagram a mano. *Al 2026-11-28, las capturas siguen pendientes.*
- **`CHANGELOG.md`:** los cambios de cada fase.

