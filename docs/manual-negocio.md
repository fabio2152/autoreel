# Manual del negocio

Guía sencilla, paso a paso, para la persona que usa **AutoReel** en el negocio (la pastelería). AutoReel convierte la foto de tu producto en un Reel de 15 segundos, listo para descargar y subir a tu Instagram.

> **Estado del documento:** al día al 2026-11-28, con la versión final del MVP.
> - Cubre todo el recorrido del negocio: primer ingreso, perfil (onboarding), catálogo, guía de fotos, Ajustes, el chat del video del día, la propuesta (storyboard), la creación del video, su revisión, la aprobación, la descarga y Mis videos.
> - **La publicación en Instagram queda fuera del MVP** ([ADR 0026](proyecto/decisiones/0026-edicion-con-correcciones-y-mejoras-del-admin.md)): descargas tu video y lo subes a Instagram a mano (sección 15).
> - El despliegue en AWS que se usó para la demo ya no existe: hoy AutoReel se prueba **en local**, en tu propia computadora (sección 1.1).
> - Las capturas de pantalla no se incluyen; donde irían hay una nota *Captura pendiente*.
>
> Otros documentos: el [índice de la documentación](README.md), las [funcionalidades](funcionalidades.md), el [manual del administrador](manual-administrador.md) y, para instalar AutoReel en tu PC, el [README del repositorio](../README.md). Los documentos técnicos están en [`proyecto/`](proyecto/).

---

## Índice

1. [Lo que necesitas](#1-lo-que-necesitas)
2. [Primer ingreso](#2-primer-ingreso)
3. [Iniciar sesión las siguientes veces](#3-iniciar-sesión-las-siguientes-veces)
4. [Si algo sale mal al entrar](#4-si-algo-sale-mal-al-entrar)
5. [Completa el perfil de tu negocio (onboarding)](#5-completa-el-perfil-de-tu-negocio-onboarding)
6. [Cómo moverte por AutoReel](#6-cómo-moverte-por-autoreel)
7. [Tu catálogo de productos](#7-tu-catálogo-de-productos)
8. [Cómo tomar buenas fotos](#8-cómo-tomar-buenas-fotos)
9. [Ajustes](#9-ajustes)
10. [Mensajes al subir imágenes y guardar datos](#10-mensajes-al-subir-imágenes-y-guardar-datos)
11. [Crea tu video del día](#11-crea-tu-video-del-día)
12. [Revisa tu propuesta (storyboard)](#12-revisa-tu-propuesta-storyboard)
13. [Tu video: espera, revisión y descarga](#13-tu-video-espera-revisión-y-descarga)
14. [Mis videos](#14-mis-videos)
15. [Publica en Instagram](#15-publica-en-instagram)

---

## 1. Lo que necesitas

- **El mensaje de bienvenida de AutoReel.** Te lo envía el administrador, por WhatsApp o por correo, y trae tu enlace, tu correo y una contraseña temporal.
- **Un celular o una computadora con internet.** AutoReel está pensado para usarse cómodamente desde el celular.
- **Tu logo en PNG**, idealmente con fondo transparente. Lo pide el primer paso del onboarding.
- **Fotos de tus productos:** **una foto por producto**, la mejor que tengas. Mira [cómo tomarla](#8-cómo-tomar-buenas-fotos).
- **Para publicar:** descargas tu video y lo subes a Instagram a mano. Publicar desde AutoReel queda fuera de esta versión.

AutoReel **no envía correos ni notificaciones al celular**. Todo lo ves dentro de la página: por ejemplo, el aviso "Tu video está listo" (sección 13.2).

### 1.1 Probar AutoReel en tu computadora (local)

Si estás probando AutoReel en tu propia PC (por ejemplo, para revisar el proyecto), primero levántalo siguiendo el [README del repositorio](../README.md). Después:

1. Abre **http://localhost:5173/login** en el navegador de esa misma computadora. Es el mismo enlace que trae el mensaje de bienvenida en local (sale de `APP_URL` en el archivo `.env`).
2. Entra con el **negocio de ejemplo**, que AutoReel crea solo al arrancar el backend con el perfil `dev`:
   - **Nombre:** Pastelería Dulce Encanto (Miraflores, Lima), con el plan **Lite**.
   - **Correo y contraseña:** los valores de `DEMO_NEGOCIO_EMAIL` y `DEMO_NEGOCIO_PASSWORD` de tu `.env`. En `.env.example` vienen como `dulce.encanto@autoreel.local` y `cambia-esta-contrasena-2`.
   - Se crea solo la primera vez (si ese correo todavía no existe) y solo si las dos variables tienen valor. La contraseña debe cumplir las reglas de la sección 2 (8 caracteres, con letras y números); si no, el backend avisa en su consola que no pudo crearlo.
3. Como esa contraseña ya es propia y el perfil ya está completo, **no pasas** por "Crea tu contraseña" ni por el onboarding: entras directo a **Inicio**, al chat del video del día (sección 11).
4. El catálogo ya trae **3 productos** con imágenes de relleno (un degradado de color con el nombre del producto y los textos "Foto del producto" e "Imagen de ejemplo", no fotos reales): Torta Tres Leches de Fresa, Cheesecake de Maracuyá y Alfajores de Maicena. Para un video que se vea bien, cambia la foto de uno por una foto real de un postre (sección 7.3).

- **Para crear videos necesitas la IA configurada:** el administrador debe tener activos un modelo de texto y uno de video con sus claves (ver el [manual del administrador](manual-administrador.md)). Sin eso, la propuesta no se puede escribir (sección 12.7) o el botón **Crear mi video** se ve desactivado (sección 12.8).
- **Otras cuentas de negocio** las crea el administrador desde su panel; al entrar con ellas sí sigues el [primer ingreso](#2-primer-ingreso) completo.

### 1.2 El recorrido completo de tu primer día

```mermaid
flowchart TD
    A[Abres el enlace del mensaje] --> B[Inicias sesión con la contraseña temporal]
    B --> C[Creas tu contraseña]
    C --> D[Onboarding paso 1: Tu marca]
    D --> E[Paso 2: Tu negocio]
    E --> F["Paso 3: Tu toque (opcional)"]
    F --> G["¡Tu perfil está listo!"]
    G -->|Registrar mi primer producto| H[Catálogo: nuevo producto]
    G -->|Más tarde| I["Inicio: el chat de tu video del día"]
    H --> I
    I --> J["Tu propuesta: revisas los momentos del video"]
    J -->|Crear mi video| K["Creando tu video: puedes salir"]
    K --> L["Tu video está listo: lo revisas"]
    L --> M["Aprobar y descargar"]
```

---

## 2. Primer ingreso

> *Captura pendiente: pantalla "Inicia sesión".*

### Paso 1. Abre el enlace

El mensaje del administrador se ve así:

```text
¡Hola! Ya puedes entrar a AutoReel.
Enlace: ...
Correo: ...
Contraseña temporal: ...
Al entrar te pediremos crear tu propia contraseña. La contraseña temporal vence en 48 horas.
```

Toca el **enlace**. Se abre la pantalla **Inicia sesión**, con el subtítulo "Tu Reel del día, hecho y publicado en dos minutos." (en esta versión el video se descarga y tarda unos minutos en crearse). Al pie dice "¿Olvidaste tu contraseña? Pide una nueva al administrador de AutoReel."

> **Tienes 48 horas** desde que el administrador generó tu contraseña temporal para crear la tuya. Pasado ese plazo, la contraseña temporal deja de servir y tendrás que pedir una nueva.

### Paso 2. Inicia sesión con la contraseña temporal

1. En **Correo**, escribe el correo del mensaje.
2. En **Contraseña**, escribe la contraseña temporal **tal como está**. Respeta las mayúsculas y las minúsculas. Lo más seguro es copiarla y pegarla.
3. Toca **Entrar**.

### Paso 3. Crea tu contraseña

> *Captura pendiente: pantalla "Crea tu contraseña".*

Aparece la pantalla **Crea tu contraseña**, con el subtítulo "Entraste con una contraseña temporal. Elige una propia para *tu correo*." Mientras no la completes, no puedes ir a ninguna otra parte de AutoReel.

1. En **Contraseña nueva**, escribe la contraseña que usarás de ahora en adelante.
2. En **Repite la contraseña**, escríbela otra vez.
3. Mira la lista de **4 requisitos** que está debajo: cada uno se marca con **✓** cuando lo cumples.
4. Toca **Guardar contraseña**.

**Requisitos de tu contraseña:**

| Requisito | Ejemplo que **no** sirve | ¿Se ve en la lista? |
|---|---|---|
| Al menos **8 caracteres** | `dulce12` (tiene 7) | Sí |
| Al menos **una letra** | `12345678` | Sí |
| Al menos **un número** | `tortadefresa` | Sí |
| Las dos contraseñas **coinciden** | Escribir `torta2026` y luego `Torta2026` | Sí |
| Como máximo **64 caracteres** | Una frase muy larga | No: el campo no deja escribir más |
| Debe ser **distinta de la contraseña temporal** | Volver a escribir la temporal | No: se avisa al guardar |

> Si usas muchas tildes o eñes, el máximo real puede ser algo menor que 64, porque esas letras ocupan más espacio al guardarse. Con una contraseña normal no lo notarás.

> **Consejo:** usa una frase fácil de recordar con un número, por ejemplo el nombre de tu postre favorito y un año. No uses la misma contraseña de tu correo ni la de tu banco.

Al guardar, AutoReel te lleva directamente al **onboarding** (sección 5): tres pasos cortos para conocer tu negocio.

Si quieres salir sin crear la contraseña, toca **Salir**. La próxima vez que entres con la temporal, el sistema te volverá a pedir que la crees.

---

## 3. Iniciar sesión las siguientes veces

1. Abre el mismo enlace.
2. Escribe tu correo y **tu contraseña**, la que creaste. La temporal ya no sirve.
3. Toca **Entrar**.

- **Si todavía no terminaste el onboarding**, vuelves a él, en el primer paso que tenga algo pendiente.
- **Si ya lo terminaste**, entras a **Inicio**, donde está el chat para crear tu video del día (sección 11).
- **Duración de la sesión:** **8 horas** (es el valor por defecto; en local se cambia con `SESION_HORAS`). Después, AutoReel te lleva de vuelta a **Inicia sesión**.
- **Para salir:** ve a **Ajustes** y toca **Cerrar sesión**, al final de la página.

---

## 4. Si algo sale mal al entrar

| Mensaje que ves | Qué significa | Qué hacer |
|---|---|---|
| "El correo o la contraseña no son correctos." | El correo o la contraseña tienen un error. | Revísalos con calma. Respeta las mayúsculas de la contraseña. |
| "Tu cuenta está bloqueada por varios intentos fallidos. Vuelve a intentarlo en 15 minutos." | Escribiste mal la contraseña **5 veces**. Por seguridad, la cuenta se bloquea **15 minutos**. | Espera 15 minutos y vuelve a intentarlo. Si no recuerdas tu contraseña, pide una nueva al administrador. |
| "Tu contraseña temporal venció. Pide una nueva al administrador de AutoReel." | Pasaron más de 48 horas desde que el administrador generó tu contraseña temporal (al crear tu cuenta o al reiniciarla). | Pide al administrador una contraseña temporal nueva. |
| "Tu cuenta está suspendida. Comunícate con el administrador de AutoReel." | El administrador suspendió tu cuenta. | Comunícate con el administrador. |
| Vuelves a la pantalla **Inicia sesión** sin ningún mensaje | Tu sesión ya no está activa: pasaron las 8 horas, el administrador te dio una contraseña nueva o cambiaste tu contraseña en otro dispositivo. | Vuelve a iniciar sesión. |
| "Tu sesión de seguridad expiró. Recarga la página e inténtalo de nuevo." | La página estuvo abierta mucho tiempo. AutoReel ya lo reintentó una vez por su cuenta. | Recarga la página. |
| "No pudimos comunicarnos con el servidor. Revisa tu conexión e inténtalo de nuevo." con el botón **Reintentar** | No hay conexión con AutoReel (se cortó internet o, en local, el backend no está encendido). | Revisa tu conexión y toca **Reintentar**. |

**¿Olvidaste tu contraseña?** En esta versión no hay recuperación por correo. Pídele al administrador de AutoReel una contraseña nueva: te enviará otra temporal y, al entrar con ella, crearás tu contraseña otra vez, como en el [primer ingreso](#2-primer-ingreso). Si todavía tienes la sesión abierta en algún dispositivo, puedes avisarle desde **Ajustes → ¿Olvidaste tu contraseña?** ([sección 9.3](#93-olvidaste-tu-contraseña)); si no, escríbele por WhatsApp.

---

## 5. Completa el perfil de tu negocio (onboarding)

La primera vez que entras, después de crear tu contraseña, aparece una pantalla completa con **tres pasos**. Arriba ves **"Paso 1 de 3"** y una barra de progreso. Abajo de cada paso está el aviso **"Podrás cambiar estos datos cuando quieras en Ajustes."**

- **Mientras no termines el onboarding**, AutoReel siempre te trae de vuelta aquí: no puedes ver el catálogo, Ajustes ni Inicio. Tampoco podrás crear videos (regla RN-09).
- **Cada paso se guarda al tocar Siguiente.** Si cierras la página a mitad, la próxima vez retomas en el primer paso que tenga algo pendiente.
- **Para volver a un paso anterior**, toca **Atrás**.
- **Si falta algo obligatorio**, al tocar **Siguiente** aparece abajo un aviso que dice qué falta (por ejemplo, "Sube tu logo." o "Falta responder: Ciudad").
- **Mientras se sube una imagen**, el botón dice **"Subiendo imagen…"** y no se puede tocar. Espera a que termine.

### Paso 1. Tu marca

> *Captura pendiente: onboarding, paso 1 "Tu marca".*

Debajo del título dice: "Así se verán tus videos."

| Campo | Qué poner | ¿Obligatorio? |
|---|---|---|
| **Nombre comercial** | Ya viene escrito, tal como lo registró el administrador. Puedes corregirlo. Hasta 120 caracteres. | Sí |
| **Logo** | Toca el recuadro o **Subir** y elige tu logo. Debe ser **PNG** de hasta **5 MB**; puede tener cualquier tamaño. La vista previa se muestra sobre un fondo a cuadros para que veas si es transparente. Para reemplazarlo, toca **Cambiar**. | Sí |
| **Tus dos colores de marca** | Un color **Principal** y uno **Secundario**. Toca cada círculo para elegirlo; debajo ves su código (por ejemplo `#BE123C`). Vienen con dos colores sugeridos que puedes cambiar. | Sí |
| **Tomar del logo** | Aparece al lado de los colores después de subir el logo. Toca y AutoReel toma los dos colores más fuertes de tu logo. Si tu logo es casi todo blanco o negro, verás "No encontramos colores claros en tu logo. Elígelos a mano." | — |
| **Estilo de tus videos** | Elige uno: **Casero**, **Elegante** o **Divertido**. Define el tono de los textos, la tipografía y la música. | Sí |

> **Logo sin fondo transparente.** Se acepta igual, pero al terminar el onboarding verás: "Tu logo no tiene fondo transparente. Funciona, pero se verá mejor si subes una versión transparente en Ajustes."

Toca **Siguiente**.

### Paso 2. Tu negocio

> *Captura pendiente: onboarding, paso 2 "Tu negocio".*

Debajo del título dice: "Con esto escribimos los textos y el cierre de cada video." Todas las preguntas son obligatorias, salvo el WhatsApp cuando no lo eliges como canal.

| Pregunta | Cómo se responde | Opciones o ejemplo |
|---|---|---|
| **¿Cuál es tu especialidad?** | Toca una o varias opciones. Si no está la tuya, usa **Otros**. | Tortas personalizadas · Postres individuales · Dulces tradicionales · Panadería dulce · Opciones saludables · **Otros** |
| **¿Quiénes son tus clientes principales?** | Toca una o varias opciones. Si no está el tuyo, usa **Otros**. | Familias · Jóvenes · Celebraciones y cumpleaños · Empresas y eventos · **Otros** |
| **Ciudad** | Texto, hasta 60 caracteres. | Lima |
| **Distrito** | Texto, hasta 60 caracteres. Se usa en el cierre del video: "Te esperamos en Miraflores". | Miraflores |
| **¿Cómo te piden?** | Marca **al menos una** opción; puedes combinarlas. Si no está la tuya, usa **Otros**. | Por WhatsApp · Por página web · Por apps de delivery · En la tienda · **Otros** |
| **Número de WhatsApp** | Celular de **9 dígitos que empiece con 9**. El **+51** ya está puesto. Puedes escribirlo con espacios o guiones. Aparece en el cierre del video. | 987 654 321 |
| **Página web** | Obligatoria si marcaste **Por página web**. Escribe la dirección, hasta **80 caracteres**, con o sin "https://" o "www." (se guarda sin ellos ni la barra final). Aparece en el cierre del video. | dulceencanto.pe |
| **Horario de atención** | Texto, hasta 120 caracteres. | Lunes a sábado de 9 a. m. a 8 p. m. |

- **El WhatsApp es obligatorio solo si marcas "Por WhatsApp"**. Si no lo marcas, la pregunta aparece como "(opcional)".
- Debajo de los campos de texto ves un contador, por ejemplo `12/60`, con los caracteres usados.

**La opción "Otros".** En especialidad, clientes y "¿Cómo te piden?", el último botón es **Otros**. Sirve cuando tu respuesta no está entre las opciones:

1. Toca **Otros**. Se marca y debajo aparece un campo que dice "Escríbelo en pocas palabras".
2. Escribe tu opción, **hasta 40 caracteres**: una característica, no una oración. Por ejemplo, "Tortas veganas" o "Por Instagram". El contador (por ejemplo `14/40`) te dice cuántos llevas.
3. Puedes combinarla con las demás opciones. Se escribe **una sola** opción en "Otros" por pregunta.
4. Para quitarla, vuelve a tocar **Otros**: el campo se cierra y lo escrito se borra.

Lo que escribes en "Otros" cuenta como una opción más (por ejemplo, para "Marca al menos una" en "¿Cómo te piden?"), se usa al escribir los textos de tus videos y lo ve el administrador de AutoReel en tu perfil.

Toca **Siguiente**.

### Paso 3. Tu toque (opcional)

> *Captura pendiente: onboarding, paso 3 "Tu toque".*

Debajo del título dice: "Opcional: ayúdanos a que tus videos suenen a ti." Puedes dejar todo en blanco y tocar **Terminar**.

| Pregunta | Cómo se responde | Ejemplo |
|---|---|---|
| **¿Qué te diferencia?** (opcional) | Una frase, hasta 80 caracteres. Lo que te distingue de otras pastelerías. | "Recetas de la abuela con fruta de temporada" |
| **Palabras o temas que nunca quieres en tus videos** (opcional) | Sepáralos con comas, hasta 300 caracteres. | "barato, oferta, dieta" |
| **Foto del local** (opcional) | Tu vitrina o tu fachada, en vertical. La usamos de fondo al final del video. Si no la subes, el fondo del cierre será el final de tu último momento, desenfocado (en la vista previa de la propuesta verás tus dos colores). La pantalla dice "Si no la subes, usaremos tus colores", pero el video final usa ese cuadro desenfocado. Sigue las mismas reglas que las [fotos de productos](#8-cómo-tomar-buenas-fotos): JPG, PNG o WebP de hasta 10 MB, sin tamaño mínimo. Para quitarla, toca **Quitar**. | — |

Toca **Terminar**.

### Al terminar: "¡Tu perfil está listo!"

> *Captura pendiente: pantalla "¡Tu perfil está listo!".*

AutoReel te sugiere registrar tus productos: "Ahora registra tus productos con una foto cada uno. Solo lo haces una vez y luego eliges cuál mostrar en cada video."

- **Registrar mi primer producto:** abre el formulario de un producto nuevo (sección 7).
- **Más tarde:** te lleva a **Inicio**.

Desde ahora puedes cambiar cualquiera de estos datos en [Ajustes](#9-ajustes).

---

## 6. Cómo moverte por AutoReel

> *Captura pendiente: barra de navegación del negocio.*

Con el onboarding terminado, tienes cuatro secciones. En el celular están en una **barra fija abajo**; en una computadora, arriba a la derecha.

| Sección | Qué hay |
|---|---|
| **Inicio** | El **chat para crear tu video del día** (sección 11). Ocupa toda la pantalla. |
| **Mis videos** | Tus propuestas y videos, los más recientes primero (sección 14). |
| **Catálogo** | Tus productos (sección 7). |
| **Ajustes** | Tu perfil, tu contraseña y **Cerrar sesión** (sección 9). |

Si escribes una dirección que no existe, AutoReel te lleva a **Inicio**.

> **Cuando el administrador entra como tu negocio.** Para ayudarte, el administrador de AutoReel puede ver AutoReel tal como lo ves tú. Mientras lo hace, en su pantalla aparece arriba una **franja amarilla** con el botón **Volver al panel**, y no puede cambiar tu contraseña ni pedir una nueva en tu nombre.

---

## 7. Tu catálogo de productos

Registras cada producto **una sola vez**, con **su foto**, y luego lo eliges al crear cada video.

### 7.1 La lista

> *Captura pendiente: catálogo con productos.*

Toca **Catálogo**. Arriba hay dos pestañas:

- **Activos:** los productos que podrás usar en tus videos. Es la que se abre primero.
- **Archivados:** los productos que guardaste aparte (ver 7.4).

Cada producto se muestra como una tarjeta con:

- Su **foto**.
- El **nombre**.
- La etiqueta amarilla **"Falta la foto"** si no tiene foto. Un producto así se guarda, pero **no se podrá usar en un video** hasta que la subas (regla RN-12).

Los productos más recientes aparecen primero. Si no tienes ninguno, verás "Todavía no tienes productos. Registra tu producto estrella con su mejor foto." Si la pestaña **Archivados** está vacía, dice "No tienes productos archivados."

Los productos que subes desde el chat (sección 11.3) aparecen aquí **solo si elegiste guardarlos en tu catálogo**. Puedes editarlos como cualquier otro.

### 7.2 Crear un producto

> *Captura pendiente: formulario "Nuevo producto".*

1. En el catálogo, toca **Nuevo**.
2. Completa el formulario:

| Campo | Qué poner | Reglas |
|---|---|---|
| **Nombre** | El nombre con que lo vendes, por ejemplo "Torta Tres Leches de Fresa". | Obligatorio, hasta **50** caracteres. El contador muestra cuántos llevas. |
| **Descripción** | Sabor, relleno e ingredientes destacados. | Obligatoria, hasta **200** caracteres. **Es lo único que usaremos para hablar de tu producto: no inventamos sabores ni ingredientes.** Escribe aquí todo lo que quieras que se diga. |
| **Foto** | **Foto del producto**, con un dibujo de ejemplo y sus indicaciones. Toca el recuadro o **Subir** para elegirla. | "Una sola foto, la mejor que tengas: la IA crea todas las tomas de tu Reel a partir de ella. Sin foto no puedes usar el producto en un video." Si no la subiste, el texto agrega "Te falta la foto." |

3. Espera a que la foto termine de subir: el recuadro muestra el porcentaje y el botón dice **"Subiendo la foto…"**.
4. Toca **Guardar**. Vuelves al catálogo y el producto ya aparece.

> **¿No tienes la foto ahora?** Puedes guardar el producto sin ella. Aparecerá con **"Falta la foto"** y la subes después.

### 7.3 Editar un producto

1. En el catálogo, toca el producto. Se abre **Editar producto** con sus datos.
2. Cambia lo que necesites:
   - **Reemplazar la foto:** toca **Cambiar** debajo de la foto y elige otra.
   - **Quitar la foto:** toca **Quitar**. El producto quedará con "Falta la foto" hasta que subas otra.
3. Toca **Guardar**.

Para volver sin guardar, toca **← Catálogo**.

### 7.4 Archivar y reactivar

Archiva un producto que ya no vendes, o que no quieres mostrar por un tiempo.

- **Para archivarlo:** abre el producto y toca **Archivar**. No pide confirmación: se mueve a la pestaña **Archivados** y vuelves al catálogo.
- **Un producto archivado no se borra** (regla RN-13): sigue en la pestaña Archivados, no aparecerá al crear videos y sus videos anteriores se conservan.
- **Para reactivarlo:** en la pestaña **Archivados**, abre el producto (verás "Archivado: no aparece al crear videos.") y toca **Reactivar**. Tampoco pide confirmación: vuelve a la pestaña Activos.

En esta versión no se pueden borrar productos.

```mermaid
stateDiagram-v2
    [*] --> FaltaLaFoto : guardas sin la foto
    [*] --> Listo : guardas con la foto
    FaltaLaFoto --> Listo : subes la foto
    Listo --> FaltaLaFoto : quitas la foto
    Listo --> Archivado : Archivar
    FaltaLaFoto --> Archivado : Archivar
    Archivado --> Listo : Reactivar (si tiene su foto)
    Archivado --> FaltaLaFoto : Reactivar (si no la tiene)
```

---

## 8. Cómo tomar buenas fotos

> *Captura pendiente: foto de ejemplo de un producto.*

Las fotos son la materia prima de tu video. Con fotos buenas, el video sale bien a la primera.

### 8.1 La foto de cada producto

Cada producto tiene **una sola foto**: **la que mejor muestra tu producto, completo, bien iluminado y con lo que lo hace especial a la vista**. Por ejemplo, la torta entera sobre la mesa o en la vitrina, con sus fresas y su crema bien visibles.

**Todos los momentos de tu video parten de esa foto.** La IA trabaja mejor con una sola foto buena que con varias distintas. Si la foto muestra una porción o un corte, la IA también puede usarlo; si no, nunca corta el producto para inventar una porción.

### 8.2 Tres reglas para la foto

1. **Con luz natural.** Junto a una ventana, de día. Evita el flash y la luz amarilla de los focos.
2. **Sin personas ni manos.** Solo el producto. En el plan Lite la IA no pone personas ni manos en tus videos, así que una foto con personas puede dar un resultado raro. AutoReel no revisa esto por ti: elige tú una foto sin personas.
3. **Con el celular en vertical.** El Reel es vertical. Una foto horizontal se acepta, pero la recortaremos y verás el aviso "La foto es horizontal: la recortaremos al formato vertical del Reel."

**Consejos extra:**
- Limpia el lente del celular antes de tomar la foto.
- Usa un fondo sencillo, sin objetos que distraigan.
- No uses filtros ni zoom digital: acércate al producto.

### 8.3 Requisitos del archivo

| Requisito | Fotos de productos y del local | Logo |
|---|---|---|
| Formato | **JPG, PNG o WebP** | Solo **PNG** (idealmente con fondo transparente) |
| Peso máximo | **10 MB** | **5 MB** |
| Tamaño mínimo | Ninguno | Ninguno |
| Tamaño máximo | Hasta 8000 px por lado (y 40 megapíxeles) | Hasta 8000 px por lado (y 40 megapíxeles) |
| Animadas | No se admiten | No se admiten |

- **No hay tamaño mínimo:** se acepta cualquier foto, pero una foto chica (recortada mucho o descargada de WhatsApp o de internet) puede verse menos nítida en el video. Usa la original de la cámara: la de cualquier celular actual sirve de sobra.
- **Antes de subir la foto, AutoReel la prepara en tu celular:** la endereza según cómo tomaste la foto, la achica si es muy grande (el lado mayor queda en 2560 px como máximo; nunca la agranda) y la guarda como JPG. Así se sube más rápido. En ese proceso **se borran los datos ocultos de la foto, incluida la ubicación GPS**.
- El logo se sube tal cual, sin cambios, para conservar su transparencia.

### 8.4 Fotos HEIC del iPhone

Los iPhone guardan las fotos en formato **HEIC**, que AutoReel todavía no acepta. Normalmente el iPhone las convierte a JPG solo al elegirlas desde el navegador, pero si ves el mensaje **"Las fotos HEIC del iPhone no se pueden usar todavía…"**, haz una de estas dos cosas:

- **Cambiar el formato de la cámara** (para las fotos que tomes desde ahora): en el iPhone, ve a **Ajustes > Cámara > Formatos** y elige **"Más compatible"**.
- **Compartir la foto como JPG:** desde la app Fotos, compártela o guárdala en Archivos como JPG y súbela desde ahí.

---

## 9. Ajustes

Toca **Ajustes**. La página tiene, de arriba abajo: tu perfil, tu contraseña (con **¿Olvidaste tu contraseña?**) y **Cerrar sesión**. No hay opción de Instagram: publicar desde AutoReel queda fuera de esta versión.

### 9.1 Perfil del negocio

> *Captura pendiente: Ajustes, perfil.*

Son los mismos datos del onboarding, en tres bloques:

- **Tu marca:** nombre comercial, logo, dos colores, **Tomar del logo** (si acabas de subir un logo nuevo) y estilo. Si tu logo no es transparente, verás el aviso "Tu logo no tiene fondo transparente. Se verá mejor si subes una versión transparente."
- **Tu negocio:** especialidad, clientes principales, ciudad, distrito, cómo te piden, WhatsApp, página web (si vendes por web) y horario. En especialidad, clientes y "¿Cómo te piden?" también tienes la opción **Otros** (ver el [paso 2 del onboarding](#paso-2-tu-negocio)).
- **Tu toque:** "¿Qué te diferencia?", palabras prohibidas y foto del local.

Cambia lo que necesites y toca **Guardar perfil**. Si todo está bien, aparece "Guardamos tu perfil."

- **El perfil no puede quedar incompleto.** Si borras algo obligatorio (por ejemplo, el horario o el distrito), al guardar verás qué falta y no se guarda nada.
- El nombre comercial que guardes es el que ve el administrador.

### 9.2 Contraseña

> *Captura pendiente: Ajustes, contraseña.*

1. En **Contraseña actual**, escribe la que usas hoy.
2. En **Contraseña nueva**, escribe la nueva: al menos 8 caracteres, con letras y números (las mismas reglas del [primer ingreso](#paso-3-crea-tu-contraseña)).
3. En **Repite la contraseña nueva**, escríbela otra vez.
4. Toca **Cambiar contraseña**. Si todo está bien, aparece "Cambiamos tu contraseña."

- **Sigues con la sesión abierta en este dispositivo**, pero **se cierran las sesiones de tus otros dispositivos**: allí tendrás que entrar con la contraseña nueva.

| Mensaje | Qué hacer |
|---|---|
| "La contraseña actual no es correcta." | Revisa la contraseña actual. |
| "La contraseña nueva debe ser distinta de la actual." | Elige otra contraseña. |
| "Las contraseñas no coinciden." | Escribe igual la contraseña nueva en los dos campos. |
| "La contraseña debe tener al menos una letra." / "…al menos un número." | Ajusta la contraseña nueva. |
| "La contraseña debe tener al menos 8 caracteres." / "La contraseña puede tener como máximo 64 caracteres." | Ajusta el largo de la contraseña nueva (con muchas tildes o eñes, el máximo puede ser algo menor). |

### 9.3 ¿Olvidaste tu contraseña?

> *Captura pendiente: ventana "¿Olvidaste tu contraseña?".*

Debajo de **Cambiar contraseña** está el botón **¿Olvidaste tu contraseña?**. Sirve cuando no recuerdas tu contraseña actual pero todavía tienes AutoReel abierto en este dispositivo (por ejemplo, para cambiarla o para entrar en otro celular).

1. Toca **¿Olvidaste tu contraseña?**. Se abre una ventana: "Le avisaremos al administrador para que te envíe una contraseña temporal. Con ella entras y creas una nueva."
2. Revisa **Tu correo** (no se puede cambiar).
3. Si quieres, escribe tu **WhatsApp (opcional)**: "Si lo escribes, el administrador puede enviarte la contraseña por ahí." Hasta 20 caracteres: números, y si quieres +, espacios, guiones o paréntesis.
4. En **Mensaje** ya hay un texto ("Olvidé mi contraseña. ¿Me envías una temporal, por favor?"). Cámbialo si quieres; admite hasta 200 caracteres.
5. Toca **Avisar al administrador**. Verás "Le avisamos al administrador; te enviará una contraseña temporal." Toca **Entendido**.

- El administrador recibe el aviso en su panel y te envía una **contraseña temporal**. Al entrar con ella, creas tu contraseña otra vez, como en el [primer ingreso](#2-primer-ingreso). Tu contraseña anterior deja de funcionar y se cierran tus sesiones.
- **Un aviso por día:** si lo envías de nuevo el mismo día, la pantalla te confirma igual, pero el administrador ya tiene tu aviso de hoy y no recibe el segundo mensaje.
- Si ya no puedes entrar a AutoReel en ningún dispositivo, escríbele al administrador por WhatsApp.

### 9.4 Cerrar sesión

Toca **Cerrar sesión**, al final de Ajustes.

---

## 10. Mensajes al subir imágenes y guardar datos

| Mensaje que ves | Qué significa | Qué hacer |
|---|---|---|
| "Las fotos HEIC del iPhone no se pueden usar todavía…" | La foto está en formato HEIC. | Ver 8.4. |
| "Ese archivo no es una foto. Sube una imagen JPG, PNG o WebP." / "Ese tipo de archivo no se admite. Sube una foto JPG, PNG o WebP." | Elegiste otro tipo de archivo (un PDF, un video…). | Elige una foto. |
| "No pudimos abrir la imagen. Prueba con otra foto en JPG o PNG." | El archivo está dañado o tu navegador no lo puede leer. | Prueba con otra foto. |
| "Tu navegador no pudo procesar la foto." | El navegador no logró preparar la foto antes de subirla (sección 8.3). | Prueba con otra foto o con otro navegador. |
| "La foto pesa más de 10 MB. Prueba con otra." / "El archivo pesa más de *N* MB." | La foto pasa del peso máximo. | Usa una foto más liviana. |
| "El archivo no es una imagen válida o no coincide con su tipo. Sube una foto JPG, PNG o WebP." | El archivo dice ser una foto, pero por dentro no lo es o está dañado. | Usa otra foto, de preferencia la original de la cámara. |
| "El logo debe ser una imagen PNG, idealmente con fondo transparente." | El logo no es PNG. | Exporta tu logo como PNG. |
| "El logo pesa más de 5 MB." | El logo es muy pesado. | Expórtalo más pequeño. |
| "La imagen mide *A* × *B* px y es demasiado grande. Usa una de hasta 8000 px por lado." | La imagen pasa de 8000 px por lado o de 40 megapíxeles (fotos y logo). | Usa una versión más pequeña. |
| "Las imágenes animadas no se admiten. Sube una foto fija." | Subiste un PNG o WebP animado. | Usa una imagen fija. |
| "El archivo está vacío." | El archivo no tiene contenido. | Elige otra foto. |
| "No pudimos subir el archivo. Revisa tu conexión e inténtalo de nuevo." | Se cortó la conexión durante la subida (AutoReel ya reintentó una vez). | Revisa tu internet y vuelve a elegir la foto. |
| "No encontramos el archivo subido. Vuelve a subirlo." / "El archivo cambió mientras lo revisábamos. Vuelve a subirlo." | La subida no se completó, o pasó mucho tiempo entre subir la foto y guardar (el permiso para subir dura 10 minutos). | Vuelve a elegir la foto y guarda. |
| "El archivo no corresponde a tu negocio. Vuelve a subirlo." | La foto no se subió desde tu cuenta, o se mezcló con otra subida. | Vuelve a elegir la foto y guarda. |
| "Escribe el nombre de tu negocio." | El nombre comercial está vacío. | Escríbelo. |
| "Escribe un celular de 9 dígitos que empiece con 9." | El número de WhatsApp no es un celular peruano válido. | Escribe los 9 dígitos, sin el +51. |
| "Escribe la dirección de tu página web, por ejemplo dulceencanto.pe." | Marcaste **Por página web** y la dirección está vacía o no es válida. | Escribe la dirección de tu web. |
| "Falta responder: …" / "Sube tu logo." / "Falta tu logo." / "Faltan tus dos colores de marca." / "Elige el estilo de tus videos." / "Falta elegir el estilo de tus videos." | Falta un dato obligatorio del perfil. | Complétalo y vuelve a guardar. |
| "En "…", "Otros" puede tener como máximo 40 caracteres: escribe una característica, no una oración." | Lo que escribiste en **Otros** es muy largo. | Escríbelo en pocas palabras. |
| "En "…" puedes escribir una sola opción en "Otros"." | Escribiste más de una opción en **Otros**. | Deja una sola. |
| "El nombre del producto debe tener entre 1 y 50 caracteres." | El nombre está vacío o es muy largo. | Corrige el nombre. |
| "Describe el sabor, el relleno o los ingredientes en hasta 200 caracteres…" | La descripción está vacía o es muy larga. | Escribe una descripción más corta. |

> **Si una foto no se ve** (aparece el recuadro vacío): los enlaces de las imágenes vencen cada hora por seguridad. En la lista del catálogo, en **Mis videos** y en la propuesta o revisión del video, AutoReel pide un enlace nuevo automáticamente una vez. En las demás pantallas (Ajustes, el formulario del producto y el carrusel del chat), o si la foto sigue sin verse, recarga la página.

---

## 11. Crea tu video del día

Crear un video tiene cuatro momentos:

1. **Chat.** Respondes unas pocas preguntas sobre el video de hoy (secciones 11.1 a 11.7).
2. **Propuesta (storyboard).** Revisas los momentos propuestos, ajustas los textos, las correcciones y el precio si quieres, y tocas **"Crear mi video"** (sección 12).
3. **Video.** AutoReel crea el video. Tarda unos minutos y puedes salir: te avisará cuando esté listo (secciones 13.1 y 13.2).
4. **Revisión.** Miras el video. Si hace falta, tocas **"Editar texto y correcciones"** en un momento y, dentro, **"Regenerar plano"**; luego **"Aprobar mi video"** y **"Descargar"** (secciones 13.3 a 13.8).

**Tu video del día.** Tu plan define cuántos videos puedes crear por día y cuántas regeneraciones tiene cada video. El plan Lite permite **1 video por día** con **3 regeneraciones**.

- El video del día se usa al tocar **"Crear mi video"**. El chat y la propuesta se pueden hacer las veces que quieras.
- El día es el de Lima: a la medianoche tienes un video nuevo. Los videos que no usas **no se acumulan** para el día siguiente.
- Si ya usaste los de hoy, verás "Ya usaste tu video de hoy. Mañana tienes uno nuevo." (con un plan de varios videos por día: "Ya usaste tus *N* videos de hoy. Mañana tienes otros nuevos.").
- Si AutoReel no logra crear o armar tu video, **te devuelve el video del día** (sección 13.10). Si tú descartas un video ya creado, no se devuelve.

### 11.1 Cómo funciona el chat

> *Captura pendiente: chat del video del día.*

Toca **Inicio**. El chat ocupa toda la pantalla y va **centrado**: las preguntas de AutoReel aparecen a la izquierda y tus respuestas a la derecha. Abajo está la zona para responder: los botones, el carrusel o la caja de texto, según la pregunta.

- **El chat recibe respuestas, no preguntas.** Las preguntas son siempre las mismas y solo reúnen la información de tu video. A la izquierda de la caja de texto (en la pregunta del producto, abajo a la derecha, debajo del carrusel) hay un botón **?**: tócalo para ver el aviso "Este chat está diseñado para recibir respuestas, no para recibir preguntas." Vuelve a tocarlo para cerrarlo.
- **Cada pregunta trae un ejemplo** corto de respuesta, debajo de la caja de texto (sección 11.2).
- **Necesitas el perfil completo.** Si no terminaste el onboarding, AutoReel te lleva primero allí (regla RN-09).
- **Todo se guarda al momento.** Si cierras la página, al volver retomas donde quedaste (sección 11.6).

```mermaid
flowchart TD
    A["¿Qué video quieres crear hoy?"] --> B["¿Qué producto mostramos?"]
    B -->|Elegir de tu catálogo| C["¿Con qué frase quieres presentarlo?"]
    B -->|Subir uno nuevo hoy| C
    C --> D["¿Hay precio o promoción que quieras mencionar?"]
    D --> E["¿Algo más que quieras que se diga?"]
    E --> F["¡Listo! Estoy preparando tu propuesta…"]
    F --> G[Tarjeta Tus respuestas]
    G -->|Ver mi propuesta| H["Tu propuesta (sección 12)"]
```

### 11.2 Las preguntas

| Pregunta | Cómo se responde | Ejemplo que ves | ¿Obligatoria? |
|---|---|---|---|
| **¡Hola! ¿Qué video quieres crear hoy?** | Toca un botón: **Producto estrella**, **Promoción** o **Recién salido del horno**. O escríbelo con tus palabras en la caja de texto (ver abajo). | O escríbelo: "Quiero mostrar la torta de fresa que más nos piden". | Sí |
| **¿Qué producto mostramos?** | Elige uno de tu catálogo o sube uno nuevo (sección 11.3). | — | Sí |
| **¿Con qué frase quieres presentarlo?** | Escribe una frase o idea para presentar tu producto; la IA se inspira en ella para el gancho del video. Escribe con tus palabras. Si tocas **Usar la descripción de mi producto**, se copia la descripción del catálogo en la caja de texto para que la ajustes antes de enviarla. | Ej.: "La más pedida de la semana" o "Recién hecha con fresas del día". | Sí |
| **¿Hay precio o promoción que quieras mencionar?** | Escribe el precio o la promoción con sus números. AutoReel lo resume para el cierre con tus mismos números y moneda. También puedes pedir otra cosa: "no pongas precio, solo que están recién salidas del horno" (sección 12.6). | Ej.: "S/ 65" o "2x1 hasta el domingo". | Solo si elegiste **Promoción** |
| **¿Algo más que quieras que se diga?** | Escribe lo que quieras agregar. | Ej.: "Atendemos pedidos hasta las 8 p. m.". | No |

**Escribir en la primera pregunta.** Debajo de los tres botones está la caja de texto, que dice "O escríbelo con tus palabras…". Si ninguno de los botones describe el video que quieres, escríbelo ahí y toca **Enviar**:

- Tu texto se toma **como una sola respuesta** (en esta pregunta los mensajes no se unen) y AutoReel lo usa como idea para los textos de tu video.
- El video sigue como un **Producto estrella**: el precio es opcional.
- Se revisa igual que cualquier respuesta escrita (sección 11.5): si es una pregunta o es muy corta, el chat te pide que respondas de nuevo.

En la pregunta del producto, que se responde con el carrusel, no hay caja de texto. En las preguntas que se escriben, la caja está abajo, con el ejemplo debajo.

### 11.3 Elegir el producto

> *Captura pendiente: carrusel de productos y "Subir un producto nuevo".*

**Desde tu catálogo:**

1. Desliza el carrusel. Solo aparecen los productos **activos y con su foto**, del más reciente al más antiguo. Cada uno se muestra con su foto.
2. Toca el producto: queda marcado.
3. Toca **Usar *nombre del producto***.

Si algún producto no aparece porque le falta la foto, el chat lo dice (por ejemplo, "1 producto no aparece porque le falta la foto.") con el enlace **Completar**, que te lleva al catálogo. Los productos archivados tampoco aparecen.

Si todavía no tienes ningún producto listo, el chat te dice "Todavía no tienes productos con su foto. Súbelo ahora mismo." y solo verás **Subir uno nuevo hoy**.

**Subir uno nuevo hoy:**

1. Toca **Subir uno nuevo hoy**. Se abre **Subir un producto nuevo**.
2. Escribe el **Nombre** (hasta 50 caracteres) y la **Descripción** (sabor, relleno, ingredientes destacados; hasta 200).
3. Sube la **Foto del producto** (obligatoria; si no la subes, verás "Sube la foto del producto."). Sigue la [guía de fotos](#8-cómo-tomar-buenas-fotos).
4. Responde **"¿Lo guardo en tu catálogo?"** con uno de los dos botones:
   - **Sí, usarlo y guardarlo en mi catálogo:** se usa hoy y queda en tu catálogo, para elegirlo en otros videos.
   - **No, usarlo solo para este video:** se usa hoy y **no aparece en tu catálogo** ni en el carrusel de los próximos videos (regla RN-14).
5. Para volver sin subir nada, toca **Cancelar**.

Si falta algo, la ventana te lo dice: "Escribe el nombre y la descripción del producto." o "Sube la foto del producto."

### 11.4 Escribe con calma: tus mensajes seguidos se unen

En las preguntas que se escriben (desde "¿Con qué frase quieres presentarlo?"), puedes responder en **un solo mensaje o en varios seguidos**. Toca **Enviar** o la tecla Enter (con Mayús + Enter haces un salto de línea). En la primera pregunta, lo que escribes se toma de inmediato como una sola respuesta (sección 11.2).

- **Los mensajes que envías con menos de 4 segundos entre uno y otro se unen en una sola respuesta.** Por ejemplo, "Torta de fresa", "con crema" y "recién hecha" se toman como "Torta de fresa con crema recién hecha".
- **Cuando pasan 4 segundos sin que envíes otro mensaje, AutoReel toma tu respuesta** y hace la siguiente pregunta. En ese momento ves "escribiendo…" bajo la conversación.
- Tus mensajes se ven un poco más tenues mientras todavía pueden unirse con el siguiente.
- **Si quieres agregar algo, escríbelo enseguida.** Un mensaje enviado después de esos 4 segundos cuenta como respuesta a la pregunta siguiente.
- **Hasta 500 caracteres por respuesta**, sumando los mensajes que se unen. Debajo de la caja ves cuántos te quedan; si te pasas, dice "Es demasiado largo: resúmelo un poco" y no te deja enviar.

### 11.5 Qué responde el chat

| Si… | El chat… |
|---|---|
| Tu respuesta tiene **una pregunta** ("?" o "¿") | Responde: "Soy un asistente para reunir información, no puedo responder preguntas. Cuéntame todo lo que se te ocurra sobre tu producto y yo me encargo del resto." y repite la pregunta. **No hagas preguntas: cuéntale lo que quieres que se diga.** |
| Una respuesta obligatoria es **muy corta** (menos de 3 caracteres) o es una respuesta negativa (ver abajo) | Responde: "Cuéntame un poco más, con unas palabras basta." y repite la pregunta. |
| La respuesta pasa de **500 caracteres** | Responde: "Es mucho texto para un video de 15 segundos. ¿Me lo resumes en menos de 500 caracteres?" y repite la pregunta. |
| Elegiste **Promoción** y respondes "no" al precio | Responde: "Como es una promoción, necesito el precio o la promoción tal como quieres que aparezca. Por ejemplo: "S/ 65" o "2x1 hasta el domingo"." y repite la pregunta. |
| El producto elegido se archivó o perdió una foto antes de terminar | Responde: "Ese producto ya no está disponible. Elige otro o sube uno nuevo." y vuelve a la pregunta del producto. |

**"No".** Las preguntas opcionales (el precio, cuando el video no es una Promoción, y "¿Algo más…?") tienen el botón **No** sobre la caja de texto. Tócalo para pasar a la siguiente sin escribir. También puedes escribir una respuesta negativa y se entiende igual: "no", "nop", "ninguno", "ninguna", "nada", "no hay", "sin precio", "no gracias" o "-". Si elegiste **Promoción**, el precio no tiene ese botón.

### 11.6 Continuar o empezar de nuevo

Tienes **un solo chat en curso**. Si sales a mitad (cierras la página, cambias de sección o se corta internet) después de haber respondido al menos una pregunta y vuelves a **Inicio**, verás:

> **¿Continuamos donde quedamos?**

- **Continuar:** sigues en la pregunta donde quedaste, con tus respuestas guardadas.
- **Empezar de nuevo:** el chat anterior se descarta y empiezas desde la primera pregunta.

Si tienes el chat abierto en dos pestañas o dispositivos y respondes en uno, el otro queda atrás: cuando intentes responder allí, la pantalla se actualiza sola con la pregunta en la que vas.

### 11.7 Al terminar: tus respuestas

> *Captura pendiente: tarjeta "Tus respuestas".*

Después de la última pregunta, el chat dice **"¡Listo! Estoy preparando tu propuesta…"** y muestra la tarjeta **Tus respuestas**, con cada pregunta y lo que respondiste (las que saltaste aparecen con "—"). Debajo dice: "Guardamos todo. Estoy preparando la propuesta de tu video."

- Toca **Ver mi propuesta** para abrir la propuesta de tu video (sección 12). También la encuentras en **Mis videos**.
- Si vuelves a **Inicio** el mismo día, ves esta tarjeta. Al día siguiente empieza un chat nuevo.
- **Crear otro video** empieza un chat nuevo desde la primera pregunta. La propuesta anterior no se pierde: sigue en **Mis videos**.

### 11.8 Mensajes del chat

| Mensaje que ves | Qué significa | Qué hacer |
|---|---|---|
| "Ese producto no está disponible: necesita estar activo y tener su foto." | El producto se archivó o perdió su foto mientras elegías. | Elige otro o sube su foto en el catálogo. |
| "Para usar el producto en tu video necesitamos su foto." | Al subir un producto nuevo falta la foto. | Súbela. |
| "Esta conversación ya terminó." | El chat se completó en otra pestaña o dispositivo. | La pantalla se actualiza sola. |
| "Completa el perfil de tu negocio para crear tu primer video." | El onboarding no está completo. | Termínalo (sección 5). |
| "Tu negocio no tiene un plan activo. Escríbenos para revisarlo." | Al terminar el chat, AutoReel no encontró un plan asignado a tu negocio. | Escríbele al administrador de AutoReel. |
| Un aviso de error con el botón **Reintentar** en lugar del chat | No se pudo abrir el chat (por ejemplo, se cortó internet). | Toca **Reintentar**. |

Los mensajes del nombre, la descripción y las fotos de un producto nuevo son los mismos del catálogo (sección 10).

---

## 12. Revisa tu propuesta (storyboard)

Al terminar el chat, AutoReel arma la **propuesta** de tu video: la idea del video y los momentos del Reel de 15 segundos, cada uno con su foto, su toma y su texto, más el cierre y el texto de la publicación. Antes de crear el video la revisas y la ajustas a tu gusto.

### 12.1 Cómo llegar

- Desde el chat: toca **Ver mi propuesta** en la tarjeta **Tus respuestas** (sección 11.7).
- Desde **Mis videos**: toca la propuesta que dice **Por revisar** (sección 14).

### 12.2 Mientras se prepara

> *Captura pendiente: "Estoy preparando tu propuesta…".*

Al abrirla recién terminado el chat, verás **"Estoy preparando tu propuesta…"**. Suele tardar unos segundos y la pantalla se actualiza sola cuando está lista: no tienes que recargarla.

- Si tarda más de un minuto, aparece: "Está tardando más de lo normal. Puedes salir: tu propuesta te esperará en Mis videos." Puedes cerrar la página sin perder nada.
- **Si el servicio de IA no responde,** AutoReel vuelve a intentarlo solo, durante unos 5 minutos. Mientras tanto sigues viendo "Estoy preparando tu propuesta…". Si no lo logra, verás un aviso con el botón **Reintentar** (sección 12.7).
- Si no se puede abrir la propuesta (por ejemplo, sin internet al entrar), verás un aviso con el botón **Reintentar**. Si internet se corta mientras esperas, la pantalla sigue en "Estoy preparando tu propuesta…" y se actualiza sola cuando vuelve la conexión.

### 12.3 Los momentos de tu video

> *Captura pendiente: propuesta con la idea y sus tarjetas.*

**Todos los videos tienen la misma forma**, llamada **"Historia con ambiente y movimiento"** ([ADR 0025](proyecto/decisiones/0025-un-solo-modo-de-tomas.md)). El chat no te pregunta por las tomas: AutoReel siempre usa esta.

| Momento | Duración | Qué pasa |
|---|---|---|
| **1. Gancho** | 6 s | Primera toma con tu producto. Siempre lleva texto. |
| **2. Toma 2** | 6 s | Segunda toma con tu producto. Puede ir sin texto. |
| **3. Cierre** | 3 s | Tu logo, el precio o una frase y cómo pedirte (sección 12.6). |

- **Texto en pantalla:** hasta **7 palabras** por momento.
- **Ambiente:** en cada toma, la cámara revela tu mismo producto en un lugar bonito y creíble, como la vitrina de la pastelería o una mesa elegante junto a la ventana.
- **Movimiento:** tu producto hace **un solo movimiento** sobre una **pala para tortas** que entra por el borde de la imagen: se eleva un poco y se acerca a la cámara, o baja a la mesa, y luego se queda quieto. Si tu foto muestra una porción, la porción se levanta sobre la pala y se acerca hasta ver la fruta y el relleno. Solo se ve una parte de la pala: **nunca aparecen manos, brazos ni personas**.
- **Tu producto se respeta:** no gira sobre sí mismo, no cambia de forma ni de decoración, y nunca se corta para inventar una porción. Tampoco aparecen letreros con texto.
- **La foto:** todos los momentos parten de la foto de tu producto.

> La plantilla del nicho trae también otras formas (Rápida, Clásica, Plano único y Plano extendido), pero en esta versión ninguna se usa.

Arriba ves el tipo de video (por ejemplo, "Promoción") y el nombre del producto, y debajo el recuadro **La idea**, que dice "La idea · Historia con ambiente y movimiento · Historia · Ambiente", con la idea del video en una o dos frases. Debajo, una tarjeta por momento, en el orden en que se verán: "1. Gancho · 6 s", "2. Toma 2 · 6 s" y "3. Cierre · 3 s".

Entre un momento y otro, la imagen pasa con un fundido suave. Los textos aparecen en la parte de abajo, sin tapar el producto.

En cada momento con tu producto ves:

- **La foto** que se animará.
- **Toma:** qué pasará en ese momento, en palabras simples. Por ejemplo, "La cámara se acerca a las fresas brillantes" o "La cámara retrocede y revela la torta en la vitrina".
- **El texto** que aparecerá en pantalla. AutoReel lo escribe como publicidad a partir de tus respuestas: no copia tus frases tal cual y corrige las tildes. **El primer momento, el gancho, siempre tiene texto**, pensado para que la gente se detenga a mirar y que tenga sentido con lo que se ve. Los demás pueden ir **sin texto** cuando la imagen se explica sola: la tarjeta dice "Sin texto en pantalla".

Al final está el **Texto de la publicación**: la descripción y los hashtags para acompañar tu Reel en Instagram. Solo se puede leer: cópialo al subir tu video a mano. Cuando tu video ya está listo, este texto aparece justo debajo del video (sección 13.3).

> **AutoReel no inventa datos.** Los textos salen de tus respuestas del chat, de la descripción del producto y de tu perfil. No menciona precios ni promociones que no escribiste, y nunca usa las palabras que marcaste como prohibidas en tu perfil.

### 12.4 Cambiar un texto o escribir correcciones

> *Captura pendiente: formulario "Editar texto y correcciones".*

1. Toca **Editar texto y correcciones** debajo del momento.
2. En **Texto en pantalla**, escribe el nuevo texto. Debajo ves cuántas palabras llevas, por ejemplo **"4 de 7 palabras"**. El máximo es de **7 palabras** (sección 12.3); el campo, además, no deja escribir más de **200 caracteres**. Si te pasas de palabras, el contador se pone en rojo y no puedes guardar.
3. Si quieres, en **¿Qué no quieres que aparezca?** escribe tus **correcciones** (sección 12.5).
4. Toca **Guardar**. Para dejarlo como estaba, toca **Cancelar**.

**Cómo se cuentan las palabras:** cuenta todo lo separado por espacios que tenga al menos una letra o un número. "S/ 65" son 2 palabras; un guion suelto ("—") no cuenta.

**Reglas de los textos:**

- El texto del **gancho** (el momento 1) no puede quedar vacío. En los demás momentos puedes borrarlo y guardar: ese momento queda sin texto.
- Sin emojis ni saltos de línea: no se pueden dibujar en el video.
- Sin las palabras prohibidas de AutoReel (por ejemplo, promesas de salud o superlativos como "el mejor") ni las que marcaste en tu perfil.

### 12.5 Correcciones: lo que no quieres que aparezca

Si en la **Toma** de un momento hay algo que no te gusta, o que tu producto no tiene, escríbelo en **¿Qué no quieres que aparezca?**. Por ejemplo: "que no tenga hojas de menta" o "que la torta no esté sobre una mesa de madera".

- Escribe con tus palabras, en una o dos frases. Admite hasta **300 caracteres**. Sin emojis ni palabras prohibidas.
- **Al crear tu video, la IA ajusta la toma con tus correcciones** antes de crear el clip (debajo del campo dice "La IA ajustará la toma con tus correcciones al crear tu video."). Se aplican una sola vez, antes del primer clip de ese momento. Respeta igual las reglas de siempre: tu producto no cambia de forma ni de decoración, y no aparecen manos ni personas.
- **Si la IA no logra aplicar tus correcciones** al crear el video, el clip sale con la toma original y tus correcciones quedan guardadas: se aplicarán cuando regeneres ese momento en la revisión (sección 13.4).
- Guardar correcciones **no gasta nada**. La tarjeta muestra **Correcciones: …** debajo del texto.
- Para borrarlas, vacía el campo y toca **Guardar**.

> **La foto de un momento no se cambia:** cada producto tiene una sola foto y todos los momentos parten de ella. Si quieres otra foto, cámbiala en el [catálogo](#73-editar-un-producto) antes de crear el video.

### 12.6 El cierre: precio o frase

> *Captura pendiente: tarjeta del cierre.*

El último momento muestra tu logo, un texto grande y cómo pedirte. **El texto grande lo propone AutoReel** a partir de lo que respondiste en el chat:

- **Si escribiste un precio o una promoción,** AutoReel lo resume con **tus mismos números y moneda**. Por ejemplo, de "la torta entera a 65 soles, la porción a 8" puede salir "65 soles la torta entera". Nunca cambia un número ni inventa una promoción.
- **Si no escribiste precio, o pediste no ponerlo,** el cierre no tiene precio y muestra una **frase** corta. Por ejemplo, si escribiste "no menciones precio, solo que están recién salidas del horno", el cierre dice "Recién salidas del horno". **Lo que le pides a AutoReel nunca aparece en el video**: solo el mensaje que quieres dar.

La tarjeta del cierre muestra:

- **El texto grande:** el precio o, si no hay, la frase.
- **Precio:** el precio que va en el video, o "Sin precio". Si hay precio y también frase, debajo dice "Si quitas el precio, se mostrará la frase: …".
- **Llamado:** cómo pedir, según lo que marcaste en "¿Cómo te piden?" de tu perfil. Si tienes varias opciones, se usa la primera de esta lista: "Pide por WhatsApp", "Pide en nuestra web", "Pídelo por delivery", "Te esperamos en *tu distrito*". Si vendes por WhatsApp o por tu web, el cierre muestra también tu número y tu página web.
- **Ubicación:** tu distrito o, si en el chat dijiste dónde estás (por ejemplo, "nuestro local está en Plaza Lima Sur, Chorrillos"), ese lugar: "Plaza Lima Sur, Chorrillos". No se repite si el llamado ya lo dice.
- **WhatsApp:** tu número, si vendes por WhatsApp.
- **Web:** tu página web, si vendes por web.

Al lado ves una vista pequeña del cierre: tu logo, el texto grande y el llamado sobre la foto de tu local o sobre tus dos colores. En el video, si no subiste la foto del local, el fondo es el final del último momento con tu producto, desenfocado y más oscuro, y el llamado va en el color de tu marca.

**Para cambiar el precio o la frase:**

1. Toca **Editar precio y frase**.
2. En **Precio o promoción**, escríbelo tal como quieres que aparezca, por ejemplo "S/ 65". Admite hasta **40 caracteres**. Déjalo vacío para mostrar la frase.
3. En **Frase**, escribe la frase que va cuando no hay precio. Admite hasta **6 palabras** (y 40 caracteres); debajo ves cuántas llevas.
4. Toca **Guardar**.

### 12.7 Si AutoReel no puede escribir tu propuesta

Tu propuesta siempre la escribe la IA: ya no hay "propuesta básica" con textos sencillos.

- **Si el servicio de IA no responde,** AutoReel lo vuelve a intentar solo durante unos 5 minutos. Si no lo logra, verás: "No pudimos escribir tu guion con IA. Inténtalo de nuevo en un rato. Puedes reintentarlo abajo."
- **Si la IA no logra textos que cumplan las reglas** (por ejemplo, sin inventar precios ni usar tus palabras prohibidas), verás: "No logramos escribir un guion que cumpla las reglas. Inténtalo de nuevo. Puedes reintentarlo abajo."
- **Si hubo otro problema inesperado,** verás: "Tuvimos un problema al preparar tu guion. Inténtalo de nuevo. Puedes reintentarlo abajo."

En los tres casos, toca **Reintentar**. Debajo del botón dice "Volveremos a escribir tu propuesta. **No usa tu video de hoy.**" La pantalla vuelve a "Estoy preparando tu propuesta…".

En Mis videos, mientras tanto, la propuesta aparece como **Con problemas**. Si sigue fallando, avísale al administrador de AutoReel.

### 12.8 Crear mi video

> *Captura pendiente: botón "Crear mi video".*

Cuando la propuesta te guste, toca **Crear mi video**, debajo de la propuesta. Debajo del botón ves "Usarás tu video de hoy." (si tu plan tiene más de un video por día: "Usarás 1 de tus *N* videos de hoy.").

- Al tocarlo, **se usa tu video del día** y AutoReel empieza a crear el video (sección 13.1). Desde ese momento la propuesta ya no se puede cambiar; podrás ajustar los textos, las correcciones y el precio en la revisión (sección 13.6).
- **Si ya usaste tu video de hoy**, el botón se ve desactivado con el texto "Ya usaste tu video de hoy. Mañana tienes uno nuevo." (este texto del botón sale así aunque tu plan tenga varios videos por día). Tu propuesta queda guardada en **Mis videos**: al día siguiente la abres y tocas **Crear mi video**.
- **Si tu video usa un beneficio del administrador** (otro plan, por algunos videos) y el beneficio ya se usó por completo o terminó, verás "Este video se creó con un beneficio que ya se usó por completo. Descártalo y crea otro con tu plan." (o "…que ya terminó…"). Descarta la propuesta y crea otro video: usará tu plan de siempre.
- **Si por ahora no se pueden crear clips con IA**, el botón también se ve desactivado, con el texto "Por ahora no podemos crear clips con IA. Inténtalo en un rato: tu propuesta queda guardada." No se usa tu video del día. Vuelve más tarde desde **Mis videos** y toca **Crear mi video**. Si sigue así, avísale al administrador de AutoReel.

No hace falta que la propuesta sea perfecta: en la revisión puedes cambiar los textos sin gastar nada.

### 12.9 Descartar la propuesta

Si no te convence, toca **Descartar propuesta**, al final de la página.

1. Aparece "¿Descartar esta propuesta?" con el aviso "Quedará en Mis videos como descartado y no se podrá editar."
2. Toca **Descartar** para confirmar, o **Volver** para dejarla como está.

Al descartarla, vas a **Mis videos**, donde aparece como **Descartado**. Ya no se puede editar. Para hacer otra propuesta, crea un video nuevo desde **Inicio**. Descartar una propuesta no usa tu video del día.

### 12.10 Mensajes de la propuesta

| Mensaje que ves | Qué significa | Qué hacer |
|---|---|---|
| "Este plano admite hasta 7 palabras, para que se lea en el video." | El texto es muy largo para leerse en pantalla. | Acórtalo. |
| "Este plano admite hasta 200 caracteres." | El texto pasa de 200 caracteres. | Acórtalo. |
| "Escribe el texto de este plano." | Dejaste vacío el texto del gancho (el momento 1). | Escribe algo o toca **Cancelar**. |
| "Quita los emojis, los saltos de línea y los símbolos especiales: no se pueden mostrar en el video." | El texto o el precio tiene emojis, varias líneas o símbolos que las letras del video no tienen. Las tildes, la ñ, ¿, ¡ y el símbolo € sí se pueden usar. | Escríbelo en una sola línea, sin emojis ni símbolos raros. |
| "No podemos usar "…" en tus videos. Escríbelo de otra forma." | El texto o el precio tiene una palabra prohibida (de AutoReel o de tu perfil). | Usa otras palabras. |
| "El precio admite hasta 40 caracteres." | El precio es muy largo. | Acórtalo. |
| "La frase admite hasta 6 palabras y 40 caracteres, para que se lea en el video." | La frase del cierre es muy larga. | Acórtala. |
| "No pudimos escribir tu guion con IA. Inténtalo de nuevo en un rato. Puedes reintentarlo abajo." | El servicio de IA no respondió durante unos minutos (sección 12.7). | Toca **Reintentar**. No usa tu video de hoy. |
| "No logramos escribir un guion que cumpla las reglas. Inténtalo de nuevo. Puedes reintentarlo abajo." | La IA no logró textos que cumplan las reglas (sección 12.7). | Toca **Reintentar**. No usa tu video de hoy. |
| "Tuvimos un problema al preparar tu guion. Inténtalo de nuevo. Puedes reintentarlo abajo." | Hubo un problema inesperado al preparar la propuesta (sección 12.7). | Toca **Reintentar**. No usa tu video de hoy. |
| "Las correcciones admiten hasta 300 caracteres." | Las correcciones son muy largas. | Acórtalas. |
| "Este video se creó con un beneficio que ya se usó por completo. Descártalo y crea otro con tu plan." (o "…que ya terminó…") | El beneficio con el que se creó la propuesta ya no tiene videos (sección 12.8). | Descarta la propuesta y crea otro video. |
| "Este video ya no se puede cambiar." | La propuesta se descartó o ya se está creando el video (por ejemplo, desde otra pestaña). | Recarga la página. |
| "Ya usaste tu video de hoy. Mañana tienes uno nuevo." (o "Ya usaste tus *N* videos de hoy. Mañana tienes otros nuevos.") | Ya creaste el video de hoy (sección 11). | Guarda la propuesta: mañana la abres desde **Mis videos** y tocas **Crear mi video**. |
| "Por ahora no podemos crear clips con IA. Inténtalo en un rato: tu propuesta queda guardada." | En este momento AutoReel no puede crear los clips de tu video (sección 12.8). | Vuelve más tarde. Si sigue así, avísale al administrador. |
| "Descartaste esta propuesta." | La propuesta está descartada. Este mismo aviso aparece también si descartaste un video ya creado. | Toca **Crear otro video** o empieza desde **Inicio**. |
| Un aviso rojo que termina en "Crea otro desde el inicio." (por ejemplo, tal como se ve: "El producto de este video ya no existe o no tiene foto. Crea otro video desde el inicio. Crea otro desde el inicio.", con la última frase repetida) | No se pudo armar la propuesta, y reintentar no lo arreglaría. | Toca **Crear otro video**. |

---

## 13. Tu video: espera, revisión y descarga

Después de tocar **Crear mi video**, AutoReel da vida a tu foto: cada momento con tu producto se convierte en un clip corto con la toma de la propuesta (ajustada con tus correcciones, si escribiste alguna), y luego arma el Reel de **15 segundos**, vertical, con tus textos, el cierre con tu marca y música según tu estilo.

```mermaid
flowchart TD
    A["Crear mi video"] --> B["Creando tu video<br/>(puedes salir)"]
    B --> C["Armando tu video"]
    C --> D["Tu video está listo: revisión"]
    D -->|Editar texto y correcciones → Regenerar plano| B
    D -->|Editar texto y correcciones → Listo, o Editar precio y frase| C
    D -->|Aprobar mi video| E["Aprobado: Descargar"]
```

### 13.1 Mientras se crea

> *Captura pendiente: pantalla "Creando tu video".*

Verás **"Creando tu video"** con mensajes que van cambiando (por ejemplo, "Estamos dando vida a tu foto…") y la lista de los momentos con tu producto, con su avance:

| Lo que ves junto al momento | Qué significa |
|---|---|
| **En espera** | Todavía no empieza. |
| **Creando el clip…** | AutoReel está creando el clip de ese momento. |
| **Listo** | El clip de ese momento ya está. |

Al final de la lista hay una fila más, **"4. Cierre con tu marca"**, que dice **En espera** mientras se crean los clips y **Armando…** cuando se arma el video. (El número de esa fila está fijo en 4: con la forma actual el cierre es el momento 3, así que la lista pasa de "2." a "4.".)

Cuando todos los clips están, la pantalla cambia a **"Armando tu video"**: "Le estamos poniendo los textos, tu logo y la música…".

- **Suele tardar unos minutos.** Cada clip tiene **2 intentos** y AutoReel espera hasta unos **10 minutos** por cada uno; en total, la creación de los clips tiene un plazo de **20 minutos**. La pantalla se actualiza sola cada pocos segundos; no tienes que recargarla.
- **Puedes salir.** Cierra la página o usa otra sección: tu video te esperará en **Mis videos** (sección 14).

### 13.2 El aviso "Tu video está listo"

Si sigues usando AutoReel mientras se crea el video (en cualquier sección: Inicio, el catálogo, Ajustes o Mis videos), cuando termine aparece arriba de la pantalla el aviso **"Tu video de *producto* está listo."** con el enlace **Verlo**. Para cerrarlo, toca **×**. Al abrir el video, el aviso desaparece.

- Si algo salió mal, el aviso dice "No pudimos terminar tu video de *producto*." con el enlace **Ver detalle** (sección 13.10).
- El aviso solo aparece en la pestaña del navegador donde tenías AutoReel abierto. **AutoReel no envía correos ni mensajes al celular.** Si cerraste la página, entra a **Mis videos**: tu video aparece como **Listo**.

### 13.3 Revisa tu video

> *Captura pendiente: revisión del video con el reproductor.*

Al abrir tu video listo verás, de arriba abajo:

1. El mensaje "Tu video está listo. Míralo y, si quieres, cambia un texto o corrige un momento y vuelve a generarlo."
2. El recuadro **La idea** (sección 12.3).
3. El **reproductor** vertical. Toca ▶ para verlo.
4. Justo debajo del video, el **Texto de la publicación** (la descripción y los hashtags), para que lo copies al subir tu Reel a Instagram.
5. Si la última regeneración falló, un aviso rojo (sección 13.4).
6. Las tarjetas de los momentos, igual que en la propuesta, con estas opciones:

| Opción | Qué hace | ¿Gasta algo? |
|---|---|---|
| **Editar texto y correcciones** (momentos con tu producto) | Cambia, agrega o quita el texto en pantalla, o escribe lo que no quieres que aparezca (sección 13.6). | No |
| **Regenerar plano (te quedan *N*)**, dentro de **Editar texto y correcciones** | Pide otra versión del clip de ese momento, con tus correcciones (sección 13.4). Solo aparece si te quedan regeneraciones y se pueden crear clips (sección 13.5). | 1 regeneración |
| **Editar precio y frase** (cierre) | Cambia el precio o la frase del cierre (sección 13.6). | No |
| **Aprobar mi video** | Das el video por terminado (sección 13.7). | No |
| **Descargar** | Guarda el video en tu celular o computadora (sección 13.8). | No |
| **Descartar video** | Lo deja como descartado (sección 13.9). | No se devuelve el video del día |

Si el video no se reproduce, verás "Tu navegador no puede reproducir el video. Descárgalo para verlo." Si dejaste la página abierta mucho tiempo, AutoReel pide un enlace nuevo del video por su cuenta; si sigue sin verse, recarga la página.

### 13.4 Regenerar un momento

> *Captura pendiente: "Regenerar plano" dentro de la edición.*

Si un clip no te convence (por ejemplo, el movimiento se ve raro o aparece algo que tu producto no tiene):

1. Toca **Editar texto y correcciones** debajo de ese momento.
2. Si quieres, cambia el texto y escribe en **¿Qué no quieres que aparezca?** lo que no te gustó, por ejemplo "que no tenga hojas de menta" (sección 12.5).
3. Toca **Guardar**. El formulario sigue abierto y aparecen **Regenerar plano (te quedan *N*)**, **Listo** y **Cancelar**. Guardar las correcciones todavía no cambia tu video.
4. Toca **Regenerar plano**. Si escribiste correcciones nuevas, primero la IA ajusta la toma con ellas; después el video vuelve a **"Creando tu video"**, solo para ese momento. Los demás conservan su clip.
5. Al terminar, el video se arma de nuevo (con el texto nuevo, si lo cambiaste) y vuelve a la revisión.

- Si solo querías cambiar el texto, toca **Listo** en lugar de **Regenerar plano**: el video se arma de nuevo con el texto, sin gastar regeneraciones.
- **Cancelar** cierra el formulario sin aplicar el texto nuevo; las correcciones que guardaste se quedan para la próxima regeneración.
- Si regeneras otra vez sin cambiar las correcciones, la IA no vuelve a ajustar la toma: usa la que ya ajustó.

**Cuántas veces:** cada video tiene **3 regeneraciones** en el plan Lite, en total (no por momento). El botón dice cuántas te quedan; cuando se acaban, en su lugar dice "Ya usaste las regeneraciones de este video.". Todavía puedes editar los textos y el precio.

**Si la IA no puede ajustar la toma con tus correcciones,** verás "No pudimos aplicar tus correcciones; inténtalo en un rato. No se usó ninguna regeneración." Tu video no cambia y no se gasta la regeneración: vuelve a tocar **Regenerar plano** más tarde.

**Una regeneración que falla no se cuenta:** si AutoReel no logra crear el clip nuevo, el momento **conserva el clip que tenía**, te devuelve la regeneración y arriba del video ves el aviso "No pudimos crear el clip nuevo. Dejamos el anterior y no se descontó la regeneración." Puedes volver a intentarlo.

### 13.5 Si por ahora no se pueden crear clips

Cada momento de tu video es un clip creado con IA. Si en este momento AutoReel no puede crear clips nuevos (por ejemplo, porque el servicio de IA no está disponible):

- El botón **Regenerar plano** no aparece al editar un momento; en su lugar dice "Por ahora no podemos crear clips con IA. Inténtalo en un rato."
- **Tu video ya creado está completo:** puedes verlo, editar los textos y el precio, aprobarlo y descargarlo.
- Para pedir otra versión de un momento, vuelve más tarde: los botones aparecen solos cuando se puedan crear clips otra vez.

Si intentas regenerar justo cuando deja de estar disponible, verás "Por ahora no podemos crear clips con IA. Inténtalo en un rato; mientras tanto puedes editar los textos."

### 13.6 Cambiar un texto, las correcciones, el precio o la frase

Se hace igual que en la propuesta (secciones 12.4 a 12.6), con las mismas reglas.

- **Texto de un momento:** en **Editar texto y correcciones**, toca **Guardar** y luego **Listo**: el video se arma de nuevo con el cambio (verás **"Armando tu video"** un momento). **No gasta regeneraciones.** Si en cambio tocas **Regenerar plano**, el texto nuevo se aplica junto con el clip nuevo (sección 13.4).
- **Correcciones:** al guardarlas no cambia nada todavía ("La IA ajustará la toma con tus correcciones cuando regeneres el plano."); se aplican al tocar **Regenerar plano**. Guardarlas no gasta nada.
- **Precio o frase del cierre:** al guardar, el video se arma de nuevo. **No gasta regeneraciones.**
- **Foto:** no se cambia en el video. Si quieres otra foto, cámbiala en el catálogo y crea un video nuevo.

Si el cambio no se pudo aplicar, verás: "No pudimos aplicar tu último cambio; tu video anterior sigue disponible. Inténtalo de nuevo." Tu video anterior no se pierde.

### 13.7 Aprobar

Cuando el video te guste, toca **Aprobar mi video**. **No pide confirmación:** el video queda aprobado al instante.

- La pantalla dice "Aprobaste tu video. Ya puedes descargarlo." y muestra el reproductor y el botón **Descargar**.
- **Un video aprobado ya no se puede cambiar.** Revisa bien antes de aprobar.
- En Mis videos aparece como **Aprobado**.
- Al final de la página aparece el enlace **Crear otro video**, que te lleva a **Inicio**.
- Para publicarlo, [descárgalo](#138-descargar) y súbelo a Instagram a mano, con el texto de la publicación que ves debajo del video. Publicar desde AutoReel queda fuera de esta versión (sección 15).

### 13.8 Descargar

Toca **Descargar** en la revisión o en un video aprobado. Se descarga el archivo **MP4** del Reel, con un nombre como `autoreel-torta-tres-leches-de-fresa-15.mp4`: el nombre del producto (en minúsculas, sin tildes y con guiones) y, al final, el **número del video** en AutoReel (en el ejemplo, el video 15; no son los segundos).

- En el celular, el archivo queda en la carpeta de descargas (o en **Archivos**, en el iPhone). Desde allí lo puedes subir a Instagram a mano o compartir por WhatsApp.
- Cada toque de **Descargar** genera un enlace nuevo, que dura 15 minutos. Si la descarga se corta, vuelve a tocar el botón.

### 13.9 Descartar el video

En la revisión, al final de la página, toca **Descartar video**. Aparece "¿Descartar este video?" con el aviso "Quedará en Mis videos como descartado y no se podrá editar. El video del día que usaste no se devuelve." Toca **Descartar** para confirmar o **Volver** para dejarlo como está.

### 13.10 Si algo falla

- **AutoReel no logró crear los clips de un video nuevo:** cada momento tiene dos intentos; si alguno no consigue su clip, el video no se puede armar. Verás "No pudimos crear los clips con IA. Te devolvimos el video del día; inténtalo de nuevo en un rato. Puedes reintentarlo abajo." En Mis videos aparece como **Con problemas**. Tu video del día se devolvió.
- **AutoReel no logró armar el video:** verás "No pudimos armar el video. Te devolvimos el video del día. Puedes reintentarlo abajo." También aparece como **Con problemas** y tu video del día se devolvió.
- **Reintentar un video que no se pudo crear:** toca **Reintentar**, debajo del aviso. AutoReel pide solo los clips que faltaban; los que ya estaban se conservan. **Este reintento vuelve a usar tu video del día** (y, si el video usa un beneficio, uno de sus videos), porque se te devolvió: debajo del botón ves "Usarás tu video de hoy.".
  - Si ya usaste tu video de hoy, el botón se desactiva con "Ya usaste tu video de hoy. Mañana tienes uno nuevo.".
  - Si por ahora no se pueden crear clips, se desactiva con "Por ahora no podemos crear clips con IA. Inténtalo en un rato.".
  - También puedes crear otro video desde **Inicio**.
- **Reintentar una propuesta que no se pudo escribir:** es la sección 12.7. Ese reintento no usa tu video del día.
- **Una regeneración no se logró:** el momento conserva su clip anterior y no se cuenta la regeneración (sección 13.4). Si lo que falló fue ajustar la toma con tus correcciones, tampoco se cuenta.
- **Un cambio de texto o de precio no se pudo aplicar:** tu video anterior sigue disponible (sección 13.6).

Si el video quedó **Con problemas** mientras usabas otra sección, el aviso de arriba dice "No pudimos terminar tu video de *producto*." con el enlace **Ver detalle** (sección 13.2).

| Mensaje que ves | Qué significa | Qué hacer |
|---|---|---|
| "Ya usaste las 3 regeneraciones de este video. Todavía puedes editar los textos." | Se acabaron las regeneraciones del video. | Edita los textos o el precio, o aprueba el video. |
| "No pudimos crear el clip nuevo. Dejamos el anterior y no se descontó la regeneración." | La regeneración no se logró. | Vuelve a intentarlo, o sigue con el clip que tenías. |
| "No pudimos aplicar tus correcciones; inténtalo en un rato. No se usó ninguna regeneración." | La IA no pudo ajustar la toma con tus correcciones. | Vuelve a tocar **Regenerar plano** en un rato. |
| "Las correcciones admiten hasta 300 caracteres." | Las correcciones son muy largas. | Acórtalas. |
| "Por ahora no podemos crear clips con IA. Inténtalo en un rato; mientras tanto puedes editar los textos." | En este momento no se pueden crear clips con IA (sección 13.5). | Edita los textos, aprueba o descarga tu video. |
| "Tu video todavía no está listo para descargar." | El video se está creando o armando. | Espera a que esté listo. |
| "No pudimos aplicar tu último cambio; tu video anterior sigue disponible. Inténtalo de nuevo." | No se pudo armar el video con tu último cambio. | Vuelve a hacer el cambio. |
| "Este video ya no se puede cambiar." | El video se está creando, ya se aprobó o se descartó (por ejemplo, desde otra pestaña). | Recarga la página. |

---

## 14. Mis videos

> *Captura pendiente: Mis videos.*

Toca **Mis videos** en la barra de navegación. Ves tus propuestas y videos, **los más recientes primero** (hasta los últimos 50). Cada uno muestra la foto del producto, el nombre del producto, el tipo de video, la fecha y hora en que lo creaste y una etiqueta con su estado:

| Etiqueta | Qué significa |
|---|---|
| **Preparando propuesta** | AutoReel está armando la propuesta. Vuelve en unos segundos. |
| **Por revisar** | La propuesta está lista para que la revises, la ajustes y toques **Crear mi video** (sección 12). |
| **Creando video** | AutoReel está creando o armando el video (sección 13.1). |
| **Listo** | El video está listo para revisarlo, aprobarlo o descargarlo (sección 13.3). |
| **Aprobado** | Aprobaste el video. Puedes verlo y descargarlo. |
| **Descartado** | Descartaste la propuesta o el video. Se puede ver, pero no editar. |
| **Con problemas** | No se pudo preparar la propuesta o armar el video. Ábrelo: si ves **Reintentar**, puedes volver a intentarlo (secciones 12.7 y 13.10); si no, crea otro video desde **Inicio**. |

Toca un video para abrirlo. Si todavía no tienes ninguno, verás "Todavía no tienes videos." con el enlace **Crear mi primer video**. Mientras algún video se está preparando o creando, la lista se actualiza sola.

*Fuera de esta versión:* las etiquetas **Programado** y **Publicado** (llegarían con la publicación en Instagram).

---

## 15. Publica en Instagram

**Publicar desde AutoReel queda fuera de esta versión** (decisión del 2026-11-25, [ADR 0026](proyecto/decisiones/0026-edicion-con-correcciones-y-mejoras-del-admin.md)). Para publicar tu Reel:

1. [Descarga tu video](#138-descargar) desde la revisión o desde el video aprobado.
2. Copia el **Texto de la publicación** que ves debajo de tu video (selecciónalo y cópialo: no hay botón de copiar).
3. Abre Instagram, crea un **Reel** con el archivo descargado y pega el texto en la descripción.

Ajustes no muestra ninguna opción de Instagram.

Lo previsto para una versión futura (secciones 6.3 y 11.3 de la [especificación](proyecto/especificacion.md)):

- **Primero, conecta tu cuenta** profesional de Instagram desde Ajustes.
- **Antes de publicar**, edita la descripción y los hashtags si quieres.
- **Elige una opción:**
  - **"Publicar ahora".**
  - **"Programar":** entre 10 minutos y 30 días a futuro.
  - **"Descargar":** ya disponible, en la revisión y en el video aprobado (sección 13.8).
