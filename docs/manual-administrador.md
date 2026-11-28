# Manual del administrador

Guía de uso del **panel de administración de AutoReel** (`/admin`). Explica cómo crear negocios, entregarles su acceso, cobrarles, configurar la IA y darles soporte.

> **Estado del documento:** al día con el código al **2026-11-28** (migraciones Flyway `V1` a `V19`). Describe todo lo que el administrador puede hacer hoy en AutoReel, revisado contra el código del panel (`frontend/src/admin/`) y del backend (`admin`, `facturacion`, `ia`, `costos` y `auth`).
>
> - **Dónde corre AutoReel hoy:** solo **en local**, en tu PC. Para instalarlo y arrancarlo paso a paso, sigue el `README.md` de la raíz del repositorio. La fase 8 se desplegó en AWS el 2026-11-25 para la demostración del 2026-11-26 (PR #30, ADR 0027), y **todos los recursos de AWS se borraron el 2026-11-28** para no generar costos: la dirección `https://autoreel.sapps.lat` ya no existe. El perfil `aws` y la carpeta `deploy/` se conservan solo como referencia para volver a desplegar (sección 22.2).
> - **Fuera del MVP:** la publicación en Instagram (fase 6, ADR 0026). El negocio descarga su video MP4 y lo sube él mismo (sección 22.1).
> - **Modelos de IA de una instalación nueva:** el plan Lite escribe el guion con **Gemini** (Google AI Studio) y crea los clips con **Veo 3.1 Lite** (Google Cloud). Por eso se necesitan **las dos claves de Google** (sección 15).
> - **Historia de cambios** que afectan al panel: fase 7 (PR #8: notificaciones, pagos, planes, claves, beneficios, costos y entrar como el negocio); sin respaldo sin IA para los clips (2026-11-06) ni para el guion (2026-11-12, ADR 0021); Veo en Google Cloud para el plan Lite (2026-11-25, ADR 0022, `V11`); un solo tipo de video, "Historia con ambiente y movimiento" (ADR 0025); beneficios por usos, comprobante de pago, gráfico de costos, aviso de contraseña olvidada y una sola foto por producto (2026-11-25, ADR 0026).
>
> **Documentos relacionados:** [índice de la documentación](README.md), [funcionalidades de AutoReel](funcionalidades.md), [manual del negocio](manual-negocio.md) y, para lo técnico, la carpeta [`proyecto/`](proyecto/): [arquitectura](proyecto/arquitectura.md), [API](proyecto/api.md), [modelo de datos](proyecto/modelo-de-datos.md) y [decisiones (ADR)](proyecto/decisiones/README.md).

---

## Índice

1. [Antes de empezar](#1-antes-de-empezar)
2. [Iniciar y cerrar sesión](#2-iniciar-y-cerrar-sesión)
3. [Bloqueo por intentos fallidos](#3-bloqueo-por-intentos-fallidos)
4. [Lista de negocios](#4-lista-de-negocios)
5. [Crear un negocio](#5-crear-un-negocio)
6. [Entregar la contraseña temporal](#6-entregar-la-contraseña-temporal)
7. [Detalle de un negocio](#7-detalle-de-un-negocio)
8. [Reiniciar la contraseña de un negocio](#8-reiniciar-la-contraseña-de-un-negocio)
9. [Suspender y reactivar un negocio](#9-suspender-y-reactivar-un-negocio)
10. [Notificaciones (la campana)](#10-notificaciones-la-campana)
11. [Registrar un pago](#11-registrar-un-pago)
12. [Cambiar el plan de un negocio](#12-cambiar-el-plan-de-un-negocio)
13. [Beneficios temporales](#13-beneficios-temporales)
14. [Costos de IA](#14-costos-de-ia)
15. [Ajustes: integraciones y claves](#15-ajustes-integraciones-y-claves)
16. [Ajustes: planes](#16-ajustes-planes)
17. [Entrar como el negocio](#17-entrar-como-el-negocio)
18. [IA del guion: Gemini, reintentos y costos](#18-ia-del-guion-gemini-reintentos-y-costos)
19. [IA del video: Veo, Gemini Omni Flash y FFmpeg](#19-ia-del-video-veo-gemini-omni-flash-y-ffmpeg)
20. [Negocio de ejemplo (perfil dev)](#20-negocio-de-ejemplo-perfil-dev)
21. [Mensajes de error frecuentes](#21-mensajes-de-error-frecuentes)
22. [Fuera del MVP y referencia de despliegue](#22-fuera-del-mvp-y-referencia-de-despliegue)

---

## 1. Antes de empezar

### 1.1 Qué puede hacer hoy el administrador

| Acción | Dónde | Regla |
|---|---|---|
| Iniciar sesión y entrar a `/admin` | Sección 2 | RF-01, RN-06 |
| Ver la lista de negocios, buscar y filtrar por estado de pago; ver su plan, su modelo de video y sus videos del mes | Sección 4 | RF-02, RN-43 |
| Crear un negocio con su plan, monto mensual y fecha del primer pago | Sección 5 | RF-03, RN-41 |
| Ver el detalle de un negocio: datos, suscripción con el plan que rige hoy y sus modelos, pagos, beneficios, videos y costos, perfil y catálogo | Sección 7 | RF-05, RF-07 |
| Reiniciar la contraseña de un negocio, también cuando lo pide desde su Ajustes | Sección 8 | RF-04, RN-05 |
| Suspender y reactivar un negocio | Sección 9 | RF-06, RN-07 |
| Recibir notificaciones de pago, de fallas de la IA y de contraseñas olvidadas (la campana) | Sección 10 | RF-09, RN-44, RN-45, RN-57 |
| Registrar pagos (la fecha de pago avanza un mes), con la imagen del comprobante | Sección 11 | RF-08, RN-42 |
| Cambiar el plan y el monto de un negocio | Sección 12 | RF-06, RN-49 |
| Otorgar y terminar beneficios por cantidad de usos | Sección 13 | RF-12, RN-50 a RN-53 |
| Ver el costo estimado de IA por negocio y por mes, con su gráfico por día | Secciones 14 y 7 | RF-07, RN-32 |
| Pegar las claves de los proveedores, probar la conexión, activar, desactivar, agregar y editar modelos de IA | Sección 15 | RF-11, RN-48, RN-55, RN-56 |
| Crear y editar planes | Sección 16 | RF-10, RN-47 |
| Entrar como el negocio para darle soporte | Sección 17 | RN-58 (ADR 0019) |
| Indicar dónde está FFmpeg para componer los videos | Sección 19.4, con la variable de entorno `FFMPEG_PATH` | — |
| Publicar los videos en Instagram (lo hace el negocio) | **Fuera del MVP** (ADR 0026), sección 22 | RF-27 a RF-29 |

### 1.2 La cuenta del administrador

En el MVP existe **un solo administrador**, y no hay pantalla para crear otros.

- **Cómo se crea.** Al arrancar, el backend (`InicializadorAdministrador`) crea el administrador con las variables de entorno `ADMIN_EMAIL` y `ADMIN_PASSWORD` (sección 16 de la especificación).
- **Cuándo se crea.** Solo lo crea si todavía no existe ningún usuario con rol `ADMIN`. Nunca sobrescribe uno existente.
  - Cambiar esas variables después **no cambia** la contraseña del administrador ya creado.
- **Reglas de `ADMIN_PASSWORD`.** Debe cumplir las mismas reglas que cualquier contraseña (RN-04): entre 8 y 64 caracteres (y como máximo 72 bytes), con al menos una letra y un número. Si no las cumple, el backend no arranca.
- **Si faltan las variables.**
  - En el perfil `dev` (el que se usa en tu PC), el backend solo muestra un aviso en el registro y arranca sin administrador.
  - Fuera de `dev`, el backend no arranca.
- **En tu PC**, los valores están en el `.env` de la raíz, que se crea copiando `.env.example`. Con los valores de ejemplo, entras con el correo `admin@autoreel.local` y la contraseña `cambia-esta-contrasena-1`. Si los cambias en tu `.env`, usa los tuyos.
- **Si se vuelve a desplegar en AWS** (perfil `aws`, ADR 0027), `ADMIN_EMAIL` y `ADMIN_PASSWORD` se leen del secreto `autoreel/app` de Secrets Manager. Para la demostración del 2026-11-26 se copió a AWS la base local, así que el administrador de AWS era el mismo de la PC: el `ADMIN_PASSWORD` de `autoreel/app` no se usa mientras ya exista un administrador ([`proyecto/despliegue-aws.md`](proyecto/despliegue-aws.md), sección 7.3, paso 11). Ese despliegue se borró el 2026-11-28.
- **Cambiar la contraseña del administrador.** Todavía no hay pantalla para hacerlo. La API sí lo permite con `POST /api/auth/cambiar-contrasena`, enviando la contraseña actual, la nueva y su confirmación (ver [`proyecto/api.md`](proyecto/api.md)). La página **Ajustes** del panel solo tiene **Integraciones y claves** y **Planes** (secciones 15 y 16); la página **Ajustes** de la aplicación del negocio (`/ajustes`) es para los usuarios de los negocios.

### 1.3 Dirección del panel

| Entorno | Dirección |
|---|---|
| Tu PC (desarrollo local) | `http://localhost:5173/login`. Vite sirve el frontend y envía `/api` al backend en `http://localhost:8080`. Para levantarlo, sigue el `README.md` de la raíz. |
| AWS | **Ya no existe.** Estuvo en `https://autoreel.sapps.lat` desde el 2026-11-25 (para la demostración del 2026-11-26) hasta el 2026-11-28, cuando se borraron todos los recursos. Para volver a desplegar: [`proyecto/despliegue-aws.md`](proyecto/despliegue-aws.md). |

La dirección del frontend se configura con la variable `APP_URL` (en `.env.example`, `http://localhost:5173`). Con ella se arma también el enlace que se entrega a cada cliente: `APP_URL` + `/login`.

### 1.4 Primer uso, paso a paso

Con AutoReel ya arrancado en tu PC (backend, frontend, base de datos y SeaweedFS, según el `README.md` de la raíz):

1. **Entra al panel** en `http://localhost:5173/login` con el correo y la contraseña del administrador (sección 1.2).
2. **Pega las dos claves de Google** en **Ajustes → Integraciones y claves** (sección 15): la de **Google AI Studio** (para el guion) y la de **Google Cloud** (para los clips de Veo). Si la de Google Cloud es una clave de API, agrega también el `proyecto` en los parámetros de **Veo 3.1 Lite** (sección 19.1).
3. **Prueba la conexión** de **Gemini** y de **Veo 3.1 Lite** (sección 15.4). Las dos deben decir "La conexión funciona."
4. **Comprueba que FFmpeg está instalado** (sección 19.4). Sin FFmpeg no se puede armar ningún video.
5. **Crea un negocio** (sección 5) y **entrégale su contraseña temporal** (sección 6). En el perfil `dev` ya existe un negocio de ejemplo, "Pastelería Dulce Encanto" (sección 20).
6. **Dale soporte** desde su detalle (sección 7): registra sus pagos (sección 11), cambia su plan (sección 12), otórgale beneficios (sección 13) o entra como el negocio (sección 17).
7. **Revisa la campana** (sección 10) y la página **Costos** (sección 14) de vez en cuando.

### 1.5 Reglas y límites en resumen

| Regla | Valor |
|---|---|
| Administradores | Uno solo, creado al arrancar con `ADMIN_EMAIL` y `ADMIN_PASSWORD` |
| Duración de la sesión | 8 horas (`SESION_HORAS`) |
| Bloqueo por intentos fallidos | 5 intentos, 15 minutos (también para el administrador) |
| Contraseña temporal | 12 caracteres, vence a las 48 horas, se muestra una sola vez |
| Contraseñas propias | De 8 a 64 caracteres, con al menos una letra y un número |
| Nombre del negocio | Hasta 120 caracteres |
| Correo | Hasta 254 caracteres, único en toda la plataforma |
| Días de aviso de pago | 5, iguales para todos (no se pueden cambiar desde el panel) |
| Sugerencia de suspender | A los 7 días de vencido; nunca se suspende solo |
| Nota del pago y motivo del beneficio | Hasta 300 caracteres |
| Comprobante de pago | JPG, PNG o WebP, hasta 5 MB |
| Usos de un beneficio | De 1 a 30; un solo beneficio vigente a la vez |
| Plan | Nombre de hasta 40 caracteres; de 1 a 20 videos por día; de 0 a 20 regeneraciones por video |
| Detalle del negocio | Últimos 10 beneficios y últimos 20 videos |
| Campana | Las 50 notificaciones más recientes; se actualiza cada minuto |
| Enlaces a imágenes y comprobantes | Vencen en 1 hora (URLs firmadas) |
| Lo que **no** se puede borrar ni editar desde el panel | No se pueden borrar: negocios, pagos, planes ni modelos de IA (los planes y los modelos solo se desactivan). No se pueden editar: el nombre, el correo y el nicho de un negocio, ni los pagos. Los planes y los modelos **sí** se editan (botón **Editar**). |

---

## 2. Iniciar y cerrar sesión

1. Abre la dirección del panel. Si no tienes una sesión activa, aparece la pantalla **Inicia sesión**.
2. Escribe tu **correo** y tu **contraseña**, y pulsa **Entrar**.
   - El correo no distingue mayúsculas (se guarda en minúsculas). La contraseña sí las distingue.
3. El sistema te lleva a `/admin`, a la lista de **Negocios**.

**La barra superior** tiene, a la izquierda, las tres secciones del panel: **Negocios**, **Costos** y **Ajustes** (en el celular, en una fila debajo del logo). A la derecha están tu correo (en pantallas medianas y grandes), la **campana** de notificaciones (sección 10) y **Salir**.

**Duración de la sesión.** La sesión dura **8 horas** (RN-08; variable `SESION_HORAS`). Al vencer, la próxima acción te lleva a la pantalla **Inicia sesión**, sin ningún mensaje, y debes volver a entrar.

**Cerrar sesión.** Pulsa **Salir**, en la esquina superior derecha.

**Separación de roles (RN-06).**
- Si un usuario de un negocio intenta abrir `/admin`, la aplicación lo devuelve a su propia página de inicio.
- Si llama directamente a `/api/admin/...`, el backend responde "No tienes permiso para acceder a esta sección." (`ACCESO_DENEGADO`).
- Lo mismo te pasa a ti mientras estás [dentro de un negocio](#17-entrar-como-el-negocio): hasta que pulses **Volver al panel**, solo ves la aplicación del negocio.

> **Cómo funciona por dentro:** la sesión es un JWT guardado en la cookie `autoreel_sesion`, que es `HttpOnly` y el JavaScript del navegador no puede leer. Las acciones que modifican datos van protegidas contra CSRF (cookie `XSRF-TOKEN` y cabecera `X-XSRF-TOKEN`). Los permisos se leen de la base de datos en cada petición, por eso reiniciar una contraseña o suspender un negocio cierra su sesión al instante. Detalles en [`proyecto/arquitectura.md`](proyecto/arquitectura.md) y en los ADR [0007](proyecto/decisiones/0007-sesion-jwt-en-cookie-y-csrf.md) y [0019](proyecto/decisiones/0019-entrar-como-el-negocio.md).

---

## 3. Bloqueo por intentos fallidos

Regla RN-08: **después de 5 intentos fallidos de inicio de sesión, la cuenta se bloquea durante 15 minutos.**

- **Qué cuenta como intento fallido.** Cada inicio de sesión con un correo existente y una contraseña incorrecta.
  - Los intentos con un correo que no existe reciben la misma respuesta ("El correo o la contraseña no son correctos.") y, al quinto, el mismo bloqueo de 15 minutos (`CUENTA_BLOQUEADA`) que una cuenta real, para no revelar qué correos están registrados. Ese conteo vive en memoria (`IntentosDeCorreosDesconocidos`) y se vacía si el backend se reinicia.
- **Al quinto intento fallido** la cuenta queda bloqueada 15 minutos.
- **Durante el bloqueo** el sistema rechaza el ingreso **aunque la contraseña sea correcta**, con el mensaje: "Tu cuenta está bloqueada por varios intentos fallidos. Vuelve a intentarlo en 15 minutos." (`CUENTA_BLOQUEADA`).
- **Cuando pasan los 15 minutos** la cuenta se desbloquea sola y el contador empieza de cero.
- **Un ingreso correcto** también pone el contador en cero.

**Cómo saber si un negocio está bloqueado.** En el [detalle del negocio](#7-detalle-de-un-negocio), la tarjeta **Datos** muestra la fila **Acceso: Bloqueado 15 minutos por intentos fallidos**.

**Cómo desbloquear antes de tiempo a un negocio.** [Reinicia su contraseña](#8-reiniciar-la-contraseña-de-un-negocio). El reinicio levanta el bloqueo, pero también le genera una contraseña temporal nueva. Si el cliente recuerda su contraseña, basta con que espere 15 minutos.

**Si el bloqueado es el administrador.** El bloqueo también aplica a la cuenta del administrador, y no hay otro administrador que pueda desbloquearla: hay que esperar los 15 minutos.

---

## 4. Lista de negocios

Es la pantalla principal del panel (`/admin`, sección **Negocios**). Muestra a todos los clientes **ordenados por su próxima fecha de pago**, del más próximo al más lejano. Si dos negocios tienen la misma fecha, se ordenan por nombre.

### 4.1 Columnas

En una computadora se ve como tabla:

| Columna | Contenido |
|---|---|
| **Negocio** | Nombre (enlace al detalle) y, debajo, el correo del usuario. |
| **Nicho** | "Pastelería", el único nicho del MVP. |
| **Plan** | El plan que **rige hoy**: el de la suscripción o, si hay un [beneficio](#13-beneficios-temporales) vigente, el del beneficio, con la marca "(beneficio, quedan *N* usos)" en verde. Debajo, en gris, su **modelo de video** (por ejemplo, "Veo 3.1 Lite"). |
| **Próximo pago** | Fecha del próximo pago y su etiqueta de color (ver 4.3). |
| **Videos del mes** | Videos que el negocio creó en el mes en curso (calendario de Lima). Cuenta cada propuesta aprobada con "Crear mi video" y no cuenta los videos devueltos porque fallaron (RN-27). Es el mismo número de **Videos este mes** del detalle. |
| **Estado** | "Activo" en verde o "Suspendido" en rojo. |
| **Último acceso** | Fecha y hora del último inicio de sesión correcto, en hora de Lima, o "—" si nunca entró. Entrar como el negocio (sección 17) no lo cambia. |

En el celular cada negocio se muestra como una tarjeta con su nombre, correo, etiqueta de estado de pago y una línea con la fecha de pago, el plan (con "(beneficio, quedan *N* usos)" si corresponde), el modelo de video y, si corresponde, la marca "Suspendido". Al tocar la tarjeta se abre el detalle.

### 4.2 Buscar y filtrar

- **Buscar por nombre o correo.** Escribe en el campo **Buscar por nombre o correo**. Encuentra coincidencias parciales y no distingue mayúsculas: "dulce" encuentra "Pastelería Dulce Encanto".
- **Filtrar por estado de pago.** Usa el selector, con las opciones: *Todos los estados de pago*, *Al día*, *Por vencer*, *Vence hoy* y *Vencido*.
- **Combinarlos.** La búsqueda y el filtro se pueden usar a la vez.
- **Si no hay resultados**, aparece "Ningún negocio coincide con la búsqueda.". Si todavía no existe ningún negocio, aparece "Todavía no hay negocios." con la invitación a crear el primero.

### 4.3 Colores del estado de pago

El estado de pago se calcula **cada vez que se abre la lista o el detalle**, con la fecha de hoy en **hora de Lima** (RN-43). Para el cálculo se usan los **días de aviso** de la suscripción, que hoy son 5 para todos los negocios.

| Etiqueta | Color | Cuándo |
|---|---|---|
| **Al día** | Verde | Faltan **más** días que los días de aviso (más de 5). |
| **Por vencer** | Amarillo | Faltan entre 1 y los días de aviso (de 1 a 5 días). |
| **Vence hoy** | Naranja | La fecha de pago es hoy. |
| **Vencido** | Rojo | La fecha de pago ya pasó. |

```mermaid
flowchart LR
    A[Días que faltan<br/>para el próximo pago] --> B{¿Menos de 0?}
    B -->|Sí| V[Vencido · rojo]
    B -->|No| C{¿Es 0?}
    C -->|Sí| H[Vence hoy · naranja]
    C -->|No| D{¿Hasta 5?}
    D -->|Sí| P[Por vencer · amarillo]
    D -->|No| AD[Al día · verde]
```

> **La próxima fecha de pago solo avanza cuando registras el pago** ([sección 11](#11-registrar-un-pago)). Si el cliente te pagó y no lo registras, su negocio pasa a **Vencido** al llegar la fecha.
>
> **Un pago vencido no suspende al negocio** (RN-45). A los 7 días de vencido, la campana te sugiere suspenderlo (sección 10), pero la decisión es tuya: si quieres cortarle el acceso, debes [suspenderlo](#9-suspender-y-reactivar-un-negocio) a mano.

---

## 5. Crear un negocio

Regla RF-03: solo el administrador crea negocios. Cada negocio tiene un único usuario, y el correo es único en toda la plataforma (RN-01).

1. En la lista de negocios, pulsa **Crear negocio**.
2. Completa el formulario. Todos los campos son obligatorios.

| Campo | Qué escribir | Validación |
|---|---|---|
| **Nicho** | Viene marcado **Pastelería**, el único nicho del MVP. | Debe ser un nicho registrado. **No se puede cambiar después** (RN-40). |
| **Nombre del negocio** | Nombre comercial, por ejemplo "Pastelería Dulce Encanto". | Hasta 120 caracteres. |
| **Correo del usuario** | Correo con el que el negocio iniciará sesión. | Formato de correo válido, hasta 254 caracteres y **que no exista ya** en la plataforma. Se guarda en minúsculas. |
| **Plan** | Viene marcado el primer plan activo, **Lite** en el MVP. El selector muestra el nombre, los videos por día y el modelo de video. Solo aparecen los planes **activos** (sección 16). | Debe ser un plan activo (RN-41). |
| **Monto mensual (US$)** | Monto acordado con el cliente, por ejemplo `49.00`. | Mayor que cero y con hasta dos decimales (RN-41). |
| **Fecha del primer pago** | Fecha en la que el cliente debe hacer su primer pago. | Obligatoria (RN-41). Se convierte en la **próxima fecha de pago**, y su día del mes es el que se conserva al registrar los pagos (sección 11). |

3. Pulsa **Crear negocio**.

**Qué crea el sistema, todo en una sola operación:**
- El **negocio**, en estado **ACTIVO** y con el onboarding pendiente (`onboarding_completo = false`).
- Su **perfil vacío** (fila de `perfil_negocio`, creada por `ServicioPerfil.crearVacio`), que el cliente completa en el onboarding.
- Su **suscripción**, con el plan y el monto mensual elegidos:
  - **Fecha de inicio:** el día de la creación, en hora de Lima.
  - **Próxima fecha de pago:** la fecha del primer pago.
  - **Día de pago:** el día del mes de esa fecha (columna `suscripcion.dia_pago`, RN-42).
  - **Días de aviso:** 5.
- Su **usuario**, con una **contraseña temporal** de 12 caracteres que vence a las **48 horas** (RN-02).

Si algo falla, no se guarda nada. Si todo sale bien, la ventana se cierra, el negocio aparece en la lista y se abre la ventana **Negocio creado** con la contraseña temporal (ver la sección 6).

> Si eliges una fecha del primer pago que ya pasó, el negocio aparece de inmediato como **Vencido**.

**Errores posibles:**

| Mensaje | Causa | Qué hacer |
|---|---|---|
| "Ya existe una cuenta con ese correo." | El correo ya pertenece a otro negocio o al administrador (RN-01, V02). | Usa otro correo. |
| "El plan elegido no existe o no está activo." | El plan se desactivó mientras completabas el formulario. | Recarga la página y elige otro plan. |
| "El nicho elegido no existe." | El nicho no está registrado. | Recarga la página. |
| "No pudimos cargar los planes. Recarga la página." | Falló la carga de los planes o de los nichos. | Recarga la página. |
| Mensajes de validación, por ejemplo "El monto mensual debe ser mayor que cero." | Algún campo no cumple su regla. | Corrige el campo indicado. |

---

## 6. Entregar la contraseña temporal

Al crear el negocio, se abre la ventana **Negocio creado** con estos datos:

- **Correo** del usuario.
- **Contraseña temporal**: 12 caracteres aleatorios, con letras y números. No usa caracteres que se confunden al dictarlos, como `0`/`O` o `1`/`l`/`I`.
- **Enlace** para iniciar sesión (`APP_URL/login`).
- **Vence**: fecha y hora de vencimiento, 48 horas después, en hora de Lima.

> **La contraseña temporal se muestra una sola vez (RN-02).** El sistema solo guarda su hash. Al cerrar la ventana ya no hay forma de volver a verla. Si se pierde, [reinicia la contraseña](#8-reiniciar-la-contraseña-de-un-negocio) para generar una nueva.

### 6.1 Copiar el mensaje para el cliente

1. Pulsa **Copiar mensaje para el cliente**. Se copia al portapapeles un texto listo para enviar:

   ```text
   ¡Hola! Ya puedes entrar a AutoReel.
   Enlace: <enlace>
   Correo: <correo>
   Contraseña temporal: <contraseña>
   Al entrar te pediremos crear tu propia contraseña. La contraseña temporal vence en 48 horas.
   ```

2. Aparece la confirmación "Mensaje copiado. Pégalo en WhatsApp o en un correo para el cliente."
3. Pega el mensaje en el canal que uses con el cliente. AutoReel no envía correos automáticos en el MVP (sección 21 de la especificación).
4. Pulsa **Listo** para cerrar la ventana.

**Si el navegador bloquea el portapapeles**, aparece "No pudimos copiar automáticamente. Selecciona el mensaje y cópialo." junto con un cuadro de texto que contiene el mensaje. Al hacer clic en el cuadro se selecciona todo el texto, para copiarlo con `Ctrl+C`.

**Buenas prácticas:**
- Envía el mensaje **antes** de cerrar la ventana.
- No guardes la contraseña temporal en otro lugar: el cliente la reemplaza en su primer ingreso.
- Avísale al cliente que tiene **48 horas** para entrar. Si se le vence, [reinicia su contraseña](#8-reiniciar-la-contraseña-de-un-negocio).

### 6.2 Qué ve el cliente después

El cliente abre el enlace e inicia sesión con su correo y la contraseña temporal. Luego:

1. El sistema lo obliga a crear su propia contraseña (RN-03 y RN-04). Mientras no lo haga, solo puede ver la pantalla **Crea tu contraseña**.
2. Después pasa al **onboarding** de tres pasos (`/bienvenida`, RF-16): su marca (nombre, logo, colores y estilo), su negocio (especialidad, clientes, ciudad, distrito, canales de pedido, WhatsApp y horario; en especialidad, clientes y canales puede escribir su propia opción en **"Otros"**) y su toque (opcional: "¿Qué te diferencia?", palabras prohibidas y foto del local). Mientras no lo complete, no puede usar el resto de la aplicación ni crear videos (RN-09).
3. Al terminar, se le sugiere registrar sus productos en el **catálogo**.

El detalle está en el [manual del negocio](manual-negocio.md). Puedes seguir su avance en el [detalle del negocio](#7-detalle-de-un-negocio): fila **Onboarding** y tarjetas **Perfil** y **Catálogo**. Si necesitas ver exactamente lo que ve el cliente, [entra como el negocio](#17-entrar-como-el-negocio).

```mermaid
stateDiagram-v2
    [*] --> Temporal : el administrador crea el negocio
    Temporal --> Propia : el cliente crea su contraseña
    Temporal --> Vencida : pasan 48 horas sin crear la contraseña propia
    Vencida --> Temporal : el administrador reinicia la contraseña
    Propia --> Temporal : el administrador reinicia la contraseña
    Propia --> Bloqueada : 5 intentos fallidos
    Bloqueada --> Propia : pasan 15 minutos
    Bloqueada --> Temporal : el administrador reinicia la contraseña
```

---

## 7. Detalle de un negocio

Para abrirlo, pulsa el nombre del negocio en la lista (o su tarjeta en el celular). La dirección es `/admin/negocios/{id}` (pantalla `PaginaDetalleNegocio`). Para volver, pulsa **← Negocios**.

De arriba abajo, la pantalla muestra: el encabezado, las tarjetas **Datos** y **Suscripción**, las tarjetas **Pagos** y **Beneficios**, la sección **Videos y costos**, la tarjeta **Perfil** y la sección **Catálogo**.

```mermaid
flowchart TD
    E["Encabezado: nombre, nicho, estado<br/>Entrar como el negocio · Reiniciar contraseña · Suspender / Reactivar"]
    E --> DS["Datos · Suscripción (Cambiar plan · Registrar pago)<br/>(GET /api/admin/negocios/{id})"]
    DS --> PB["Pagos · Beneficios (Otorgar beneficio)<br/>(GET .../pagos y .../beneficios)"]
    PB --> V["Videos y costos: cifras del mes y últimos 20 videos<br/>(campos videos y costoDelMes del primer GET)"]
    V --> P["Perfil: logo, colores, estilo y respuestas<br/>(campo perfil del primer GET)"]
    P --> C["Catálogo: activos y archivados<br/>(GET /api/admin/negocios/{id}/productos)"]
```

**Encabezado:**
- Nombre del negocio, su nicho y su estado (**Activo** o **Suspendido**).
- Botones **Entrar como el negocio** (sección 17), **Reiniciar contraseña** (sección 8) y **Suspender** (sección 9). Si el negocio está suspendido, en lugar de **Suspender** aparece **Reactivar**.

**Tarjeta "Datos":**

| Dato | Significado |
|---|---|
| **Correo del usuario** | Correo con el que el negocio inicia sesión. |
| **Creado** | Fecha y hora de creación del negocio. |
| **Último acceso** | Último inicio de sesión correcto, o "—" si nunca entró. |
| **Onboarding** | "Pendiente" mientras el cliente no termine los tres pasos del onboarding; "Completo" cuando los terminó (`POST /api/perfil/completar-onboarding`, RN-09). Un negocio con el onboarding pendiente no puede crear videos. |
| **Contraseña** | "Temporal, vence …" mientras el cliente no haya creado la suya, o "Propia" cuando ya la creó. |
| **Acceso** | Solo aparece si la cuenta está bloqueada: "Bloqueado 15 minutos por intentos fallidos". |

**Tarjeta "Suscripción":** arriba a la derecha tiene los botones **Cambiar plan** (sección 12) y **Registrar pago** (sección 11).

| Dato | Significado |
|---|---|
| **Plan** | Plan de la suscripción. Si hay un beneficio vigente, debajo dice en verde "Hoy usa *plan* por un beneficio: le quedan *N* usos" (sección 13). |
| **Modelo de video** | El modelo de video del plan que **rige hoy** (el del beneficio, si hay uno vigente). Por ejemplo, "Veo 3.1 Lite". |
| **Modelo de texto** | El modelo de texto del plan que rige hoy, el que escribe el guion. Por ejemplo, "Gemini". |
| **Límites** | Videos por día y regeneraciones por video del plan que rige hoy, por ejemplo "1 video por día · 3 regeneraciones por video". |
| **Monto mensual** | Por ejemplo, "US$ 49.00". Un beneficio no lo cambia. |
| **Inicio** | Día de la creación del negocio, en Lima. |
| **Próximo pago** | Fecha y etiqueta de color, con las mismas reglas que en la lista. |
| **Aviso de pago** | "5 días antes": días de aviso para el estado **Por vencer**. Son 5 para todos los negocios y no se pueden cambiar desde el panel. |

**Tarjeta "Pagos":** el historial de pagos registrados, del más reciente al más antiguo, con **Ver comprobante** en los que tienen imagen (sección 11.3). Si no hay ninguno: "Todavía no hay pagos registrados."

**Tarjeta "Beneficios":** los beneficios del negocio, con el botón **Otorgar beneficio** (sección 13). Si no hay ninguno: "Sin beneficios. Un beneficio da otro plan durante algunos videos, como cortesía o por un inconveniente."

**Sección "Videos y costos"** (solo lectura, RF-05, RF-07):

Viene en los campos `videos` y `costoDelMes` de `GET /api/admin/negocios/{id}`. Sirve para dar soporte cuando un cliente dice que su video no salió bien, y para ver cuánto te cuesta.

- Arriba, cuatro cifras del **mes en curso** (calendario de Lima):
  - **Videos este mes:** el mismo número de la columna **Videos del mes** de la lista. Cuenta cada propuesta aprobada con "Crear mi video" y no cuenta los videos devueltos por una falla (RN-27).
  - **Costo de IA del mes:** la suma estimada de clips y guiones (sección 14).
  - **Clips** y **Guiones:** el costo separado por concepto.
- Debajo, una tabla con sus **últimos 20 videos**, del más reciente al más antiguo, incluidas las propuestas que nunca se aprobaron:

| Columna | Qué muestra |
|---|---|
| **Fecha** | Fecha y hora en que nació el video (al terminar el chat), en hora de Lima. |
| **Estado** | "Preparando propuesta", "Por revisar (propuesta)", "Generando clips", "Componiendo", "Listo", "Aprobado", "Error" o "Descartado". El panel también sabe mostrar "Programado" y "Publicado", pero ningún video llega a esos estados: la publicación en Instagram quedó fuera del MVP (ADR 0026, sección 22.1). |
| **Modelo de video** | El modelo con el que nació ese video. Un video conserva su modelo aunque después cambies el plan o el modelo (RN-54). |
| **Costo** | El costo estimado de IA de ese video: su guion más sus clips, incluidas las regeneraciones (`video.costo_estimado`). |
| **Detalle** | El motivo del error, si el video falló (por ejemplo, "No pudimos crear los clips con IA. Te devolvimos el video del día; inténtalo de nuevo en un rato."); si no, "—". |

- Si el negocio no tiene videos, aparece **"Todavía no tiene videos."**
- Desde el panel no puedes abrir, ver ni descargar el video del negocio. Para verlo tal como lo ve el cliente, [entra como el negocio](#17-entrar-como-el-negocio) y ábrelo en **Mis videos**.

**Tarjeta "Perfil"** (solo lectura):

Viene en el campo `perfil` de `GET /api/admin/negocios/{id}` (`NegocioDetalle.perfil`, de tipo `ServicioPerfil.PerfilParaAdmin`). Desde aquí **no puedes editar** el perfil: solo el negocio lo cambia, desde su onboarding o desde Ajustes (o tú, [entrando como el negocio](#17-entrar-como-el-negocio)).

| Elemento | Qué muestra |
|---|---|
| **Logo** | El logo sobre un fondo gris claro, o "Sin logo" si todavía no lo subió. |
| **Colores** | Dos círculos con el color principal y el secundario. |
| **Estilo** | "Estilo casero", "Estilo elegante" o "Estilo divertido". |
| **Respuestas** | Una fila por cada pregunta respondida del onboarding, con el **texto de la pregunta** y la **respuesta legible** (el backend traduce los valores a su texto, por ejemplo `TORTAS_PERSONALIZADAS` → "Tortas personalizadas", y une las selecciones múltiples con comas). Lo que el negocio escribió en **"Otros"** aparece tal cual entre las opciones elegidas (hasta 40 caracteres). El WhatsApp se ve normalizado como `+519XXXXXXXX`. |

- Si el negocio todavía no respondió ninguna pregunta, aparece **"Todavía no completó el onboarding."**
- Un negocio puede tener el onboarding a medias: verás solo las respuestas que ya guardó, y la fila **Onboarding** de la tarjeta Datos seguirá en "Pendiente".
- **La foto del local no se muestra en la tarjeta**, aunque viene en la respuesta de la API (`perfil.perfil.fotoLocal`). Tampoco se muestra el aviso de logo sin transparencia (`logoSinTransparencia`).
- Revisar lo que los negocios escriben en "Otros" sirve para decidir qué opciones agregar más adelante (plan de desarrollo, sección 10.1).

**Sección "Catálogo"** (solo lectura):

Se carga aparte, con `GET /api/admin/negocios/{id}/productos`, e incluye **todos** los productos del negocio: activos y archivados, del más reciente al más antiguo.

- Cada producto se ve como una tarjeta con su primera foto, su nombre y una etiqueta de estado:
  - **Listo:** activo y con su foto. Puede usarse en videos (RN-12). Desde el 2026-11-25, cada producto tiene una sola foto.
  - **Falta la foto:** activo, pero sin foto. No puede usarse en videos hasta que el negocio la suba.
  - **Archivado:** el negocio lo archivó. No se borra (RN-13) y no aparece al crear videos.
- Si el negocio no tiene productos, aparece **"Todavía no registró productos."**
- Desde aquí no puedes crear, editar ni archivar productos de un negocio.

> **Las imágenes del perfil y del catálogo se leen con URLs firmadas que vencen en 1 hora** (el bucket es privado). Si una foto del catálogo no carga, la pantalla vuelve a pedir el catálogo una vez; el logo de la tarjeta Perfil no se renueva solo. Si una imagen sigue sin verse, recarga la página.

El administrador nunca ve la contraseña ni el hash de un negocio (RN-39). Tampoco vería sus tokens de Instagram, si algún día se conecta (fase 6, fuera del MVP).

**Lo que no puedes hacer desde el detalle:**
- Cambiar el nombre, el correo o el nicho del negocio (no hay pantalla para hacerlo).
- Editar su perfil o su catálogo, salvo [entrando como el negocio](#17-entrar-como-el-negocio).
- Ver o descargar sus videos (también se hace entrando como el negocio, en **Mis videos**).
- Borrar el negocio: no hay pantalla para borrar negocios. Para cortarle el acceso, [suspéndelo](#9-suspender-y-reactivar-un-negocio).
- Cambiar sus días de aviso de pago (siempre son 5).

---

## 8. Reiniciar la contraseña de un negocio

Regla RF-04 y RN-05. **Úsalo cuando:**
- El cliente olvidó su contraseña. No existe la recuperación por correo en el MVP. Desde el 2026-11-25, si el cliente tiene la sesión abierta, te lo puede pedir desde **Ajustes → ¿Olvidaste tu contraseña?**: te llega a la campana un aviso **Solicitud de contraseña** con su correo, su WhatsApp (si lo escribió) y su mensaje, y el botón **Ir a reiniciar contraseña** te lleva a su detalle y marca el aviso como leído (sección 10). Reiniciar la contraseña no marca el aviso por sí solo.
- La contraseña temporal venció antes de que el cliente entrara.
- Se perdió el mensaje con la contraseña temporal.
- La cuenta está bloqueada y el cliente no puede esperar 15 minutos.

**Pasos:**

1. Abre el detalle del negocio y pulsa **Reiniciar contraseña**.
2. Confirma el aviso: "Se generará una nueva contraseña temporal para *{negocio}*. La actual dejará de funcionar y se cerrará su sesión. ¿Continuar?"
3. Se abre la ventana **Nueva contraseña temporal**, igual a la de creación. Entrégala con **Copiar mensaje para el cliente**, siguiendo la [sección 6](#6-entregar-la-contraseña-temporal).

**Efectos del reinicio:**
- La contraseña anterior, sea temporal o propia, **deja de funcionar**.
- **Se cierran todas las sesiones abiertas** del negocio. Su próxima acción le pide iniciar sesión.
- Se levanta el bloqueo por intentos fallidos, si lo había.
- La nueva contraseña temporal vence a las **48 horas**, y el cliente deberá crear una propia otra vez.
- El reinicio **no cambia** el estado del negocio: si estaba suspendido, sigue suspendido.

Es la única forma de cambiar la contraseña de un negocio: ni siquiera [entrando como el negocio](#17-entrar-como-el-negocio) puedes cambiarla.

---

## 9. Suspender y reactivar un negocio

Reglas RF-06 y RN-07. La suspensión es **manual**: el sistema nunca suspende solo, ni siquiera con el pago vencido (RN-45). A los 7 días de vencido, la campana te lo sugiere (sección 10).

### 9.1 Suspender

1. Abre el detalle del negocio y pulsa **Suspender** (botón con borde y texto rojos).
2. Confirma el aviso: "*{negocio}* no podrá iniciar sesión hasta que lo reactives. ¿Suspender?"

**Efectos de la suspensión:**
- La sesión abierta del negocio **se cierra al instante**.
- Si el cliente intenta entrar con su contraseña correcta, ve: "Tu cuenta está suspendida. Comunícate con el administrador de AutoReel." (`NEGOCIO_SUSPENDIDO`).
- En la lista y en el detalle, el negocio aparece como **Suspendido**.
- No se borra ningún dato. La suscripción, el plan y la fecha de pago no cambian.
- **Siguen llegando sus avisos de pago** a la campana (por vencer, hoy y vencido). Solo deja de llegar la sugerencia de suspenderlo (sección 10.1).
- **Tú sí puedes [entrar como el negocio](#17-entrar-como-el-negocio)** aunque esté suspendido, por ejemplo para revisar sus videos o sus datos antes de reactivarlo.

### 9.2 Reactivar

1. Abre el detalle del negocio suspendido y pulsa **Reactivar**. No pide confirmación.

**Efectos de la reactivación:**
- El negocio vuelve a estado **Activo**, y el cliente puede iniciar sesión otra vez **con la misma contraseña** que tenía.
- Las sesiones que se cerraron al suspender no se recuperan: el cliente debe iniciar sesión de nuevo.
- Si el cliente tenía una contraseña temporal y venció mientras estaba suspendido, [reinicia su contraseña](#8-reiniciar-la-contraseña-de-un-negocio).
- Reactivar no registra ningún pago: si el negocio estaba vencido, [registra su pago](#11-registrar-un-pago) aparte.

---

## 10. Notificaciones (la campana)

Reglas RF-09, RN-44, RN-45, RN-57 y, desde el 2026-11-25, RF-04. La **campana** está en la barra superior del panel, junto a **Salir**. Si tienes notificaciones sin leer, muestra un círculo rojo con el número ("99+" si pasan de 99). El panel la actualiza cada minuto.

### 10.1 Qué notificaciones hay

| Tipo | Color del punto | Mensaje (ejemplo) | Cuándo se crea |
|---|---|---|---|
| Pago por vencer (`PAGO_POR_VENCER`) | Amarillo | "El pago de Pastelería Dulce Encanto vence en 3 días." (o "vence mañana.") | El negocio entra en **Por vencer** (de 1 a 5 días antes). |
| Pago hoy (`PAGO_HOY`) | Naranja | "El pago de … vence hoy." | El día de la fecha de pago. |
| Pago vencido (`PAGO_VENCIDO`) | Rojo | "El pago de … está vencido." | Al día siguiente de la fecha de pago. |
| Sugerencia de suspensión (`SUGERENCIA_SUSPENSION`) | Rojo oscuro | "El pago de … lleva 7 días vencido. Puedes suspenderlo desde su detalle." | A los 7 días de vencido, si el negocio no está suspendido (RN-45). |
| Integración con error (`INTEGRACION_CON_ERROR`) | Violeta | "Veo 3.1 Lite: la credencial no funciona. …" (o "el modelo está mal configurado.", "el proveedor no está disponible.") | Falla un proveedor de IA al escribir un guion, crear un clip o, desde el 2026-11-25, ajustar una toma con las correcciones del negocio (RN-57). |
| Solicitud de contraseña (`SOLICITUD_CONTRASENA`) | Celeste | "Pastelería Dulce Encanto olvidó su contraseña y pide una temporal. Correo: … WhatsApp: … Mensaje: …" | Desde el 2026-11-25: el negocio tocó **¿Olvidaste tu contraseña?** en sus Ajustes. Como máximo una por negocio y por día. |

**Cuándo y cuántas:**
- Las de **pago** las crea una tarea diaria (`TareaDiariaDePagos`) a las **00:10 hora de Lima** y también cada vez que arranca el backend. Revisa el estado de pago de cada negocio con la fecha de hoy.
- **Ninguna se repite** (RN-44): hay como máximo una de cada tipo por negocio y por fecha de pago. Por eso un negocio vencido no te avisa todos los días: te avisa una vez por vencido y una vez con la sugerencia de suspender.
- Las de **integración** son como máximo **una por modelo y por día**, aunque fallen muchos videos. El detalle de cada falla sigue quedando en el registro del backend (secciones 18.3 y 19.6). El mensaje **nunca incluye la clave**.

### 10.2 Usar la campana

1. Pulsa la campana. Se abre el panel **Notificaciones** con hasta 50 notificaciones: primero las no leídas y luego las leídas, cada grupo de la más nueva a la más antigua, con su fecha y hora. Las leídas se ven más tenues. Si no hay ninguna: "No tienes notificaciones."
2. En cada notificación tienes estos enlaces:
   - **Registrar pago:** solo en las de pago (por vencer, hoy y vencido) que no has leído. Abre el detalle del negocio con la ventana **Registrar pago** ya abierta (sección 11).
   - **Ver negocio:** abre el detalle del negocio.
   - **Ver integraciones:** en las de integración, abre **Ajustes → Integraciones y claves** (sección 15).
   - **Ir a reiniciar contraseña:** en las solicitudes de contraseña, abre el detalle del negocio, donde está **Reiniciar contraseña** (sección 8).
   - **Marcar leída:** la marca sin abrir nada.
3. **Marcar todas como leídas**, arriba a la derecha del panel, marca todas de una vez.

Abrir una notificación con cualquiera de sus enlaces también la marca como leída. Para cerrar el panel, pulsa fuera de él o la tecla `Esc`.

**Registrar el pago atiende sus avisos.** Al registrar el pago, las notificaciones de pago del negocio de esa fecha y de fechas anteriores que sigan sin leer (por vencer, hoy, vencido y sugerencia de suspensión) quedan como leídas. Las de integración y las solicitudes de contraseña no cambian.

> API: `GET /api/admin/notificaciones`, `POST /api/admin/notificaciones/{id}/leida` y `POST /api/admin/notificaciones/leidas` para marcar todas (ver [`proyecto/api.md`](proyecto/api.md)).

---

## 11. Registrar un pago

Reglas RF-08 y RN-42. AutoReel no cobra: tú recibes el pago por tu canal (transferencia, Yape, etc.) y lo **registras** en el panel. Al registrarlo, la próxima fecha de pago avanza un mes.

### 11.1 Pasos

1. Abre el detalle del negocio y pulsa **Registrar pago**, en la tarjeta **Suscripción**. También puedes llegar desde la campana (sección 10.2).
2. Se abre la ventana **Registrar pago**. Arriba dice qué fecha cubre: "Cubre el pago del *próxima fecha de pago*. La próxima fecha de pago pasará al mes siguiente, el día *N* (o el último día del mes)."
3. Completa:

| Campo | Qué poner | Regla |
|---|---|---|
| **Fecha del pago** | El día en que el cliente te pagó. Viene con la fecha de hoy (Lima). | Obligatoria. **No puede ser futura.** |
| **Monto (US$)** | Viene con el monto mensual de la suscripción; cámbialo si te pagó otro monto. | Mayor que cero, con hasta dos decimales. |
| **Medio de pago** | **Transferencia**, **Yape**, **Plin**, **Efectivo** u **Otro**. | Obligatorio. |
| **Nota (opcional)** | Por ejemplo, el número de operación. | Hasta 300 caracteres. |
| **Comprobante (opcional)** | Desde el 2026-11-25: "La captura de Yape o Plin, o la foto del voucher. Una imagen de hasta 5 MB." Pulsa el recuadro y elige la imagen; puedes quitarla antes de registrar. | JPG, PNG o WebP; el navegador convierte a JPG otras imágenes que pueda abrir (una foto HEIC del iPhone no). Hasta **5 MB**. |

4. Pulsa **Registrar pago**. Mientras sube el comprobante, el botón dice "Subiendo el comprobante…" y no se puede pulsar. La ventana se cierra, la tarjeta **Suscripción** muestra la nueva fecha y su color, y el pago aparece en la tarjeta **Pagos**. Para salir sin registrar, pulsa **Cancelar**.

### 11.2 Cómo avanza la fecha de pago

- **Cada pago cubre una sola fecha de pago:** la próxima fecha que tenía el negocio al registrarlo. Esa fecha avanza **un mes**.
- **Se conserva el día del primer pago** (el día de pago de la suscripción). Si el mes siguiente no tiene ese día, se usa el **último día del mes**, y al mes siguiente se vuelve al día original. Ejemplo con día 31: 31 de enero → 28 (o 29) de febrero → 31 de marzo.
- **Si el negocio debe varios meses**, registra un pago por cada mes: cada registro cubre la fecha pendiente más antigua y la avanza un mes.
- La fecha del pago (el día en que te pagaron) no cambia el cálculo: solo queda en el historial.
- Dos clics seguidos en **Registrar pago** no pagan dos veces la misma fecha.
- Al registrar el pago, sus notificaciones de pago de esa fecha y de fechas anteriores quedan como leídas (sección 10.2).

### 11.3 Historial de pagos

La tarjeta **Pagos** del detalle lista cada pago con:
- El monto y el medio, por ejemplo "US$ 49.00 · Yape".
- "Pagó el *fecha del pago* · cubre el *fecha de pago cubierta*".
- La nota, si la tiene.
- **Ver comprobante**, si le adjuntaste uno: abre la imagen en una pestaña nueva. El enlace vence en una hora; si ya no abre, recarga la página.

No hay pantalla para editar ni borrar un pago. **No modifiques la tabla `pago` a mano.**

**Errores posibles:** "La fecha del pago no puede ser posterior a hoy." (`PAGO_FECHA_FUTURA`), los de validación de los campos y, con comprobante, "El comprobante debe ser una imagen JPG, PNG o WebP.", "El archivo pesa más de 5 MB.", "El comprobante no es una imagen válida o no coincide con su tipo. Sube una imagen JPG, PNG o WebP." o "El comprobante no corresponde a este negocio. Vuelve a subirlo." (este último, si el comprobante subido es de otro negocio; vuelve a elegir la imagen).

> API: `GET` y `POST /api/admin/negocios/{id}/pagos` y, para el comprobante, `POST /api/admin/negocios/{id}/pagos/url-subida-comprobante`.

---

## 12. Cambiar el plan de un negocio

Reglas RF-06 y RN-49.

1. Abre el detalle del negocio y pulsa **Cambiar plan**, en la tarjeta **Suscripción**.
2. En la ventana **Cambiar plan**:
   - **Plan:** elige el nuevo plan. El selector muestra el nombre, los videos por día y el modelo de video, solo de los planes **activos** (y el plan actual, aunque esté inactivo).
   - **Monto mensual (US$):** viene con el monto actual; cámbialo si el nuevo plan tiene otro precio.
3. Pulsa **Guardar** (o **Cancelar**).

**Efectos del cambio:**
- **Rige para los videos que el negocio cree desde ahora.** Los videos en proceso terminan con el plan con el que empezaron (RN-49), y cada video conserva el modelo con el que nació (RN-54).
- **La fecha de pago no cambia.** El nuevo monto se usa desde el próximo pago que registres.
- Si el negocio tiene un [beneficio](#13-beneficios-temporales) vigente, mientras dure sigue usando el plan del beneficio; al terminar, vuelve al plan nuevo.
- Para cambiar solo el monto, deja el mismo plan y cambia el monto.

**Error posible:** "El plan elegido no existe o no está activo." (`PLAN_INVALIDO`): el plan se desactivó mientras tenías la ventana abierta. Recarga la página.

> API: `PUT /api/admin/negocios/{id}/plan`.

---

## 13. Beneficios temporales

Reglas RF-12 y RN-50 a RN-53. Un **beneficio** le da a un negocio **otro plan durante algunos videos**, por ejemplo como cortesía o para compensar un inconveniente. *Cambio del 2026-11-25 (ADR 0026):* el beneficio ya no es por fechas sino por **cantidad de usos**: "5 videos con el plan Pro".

### 13.1 Otorgar un beneficio

1. Abre el detalle del negocio y pulsa **Otorgar beneficio**, en la tarjeta **Beneficios**.
2. En la ventana **Otorgar beneficio**:

| Campo | Qué poner | Regla |
|---|---|---|
| **Plan del beneficio** | Un plan **activo** distinto del plan del negocio. El selector muestra el nombre, los videos por día y el modelo de video. Si no hay otro plan activo, verás "No hay otro plan activo. Crea uno en Ajustes → Planes." | Obligatorio. |
| **Cantidad de usos** | Cuántos videos podrá crear con ese plan. Viene con 5. "Cada video que el negocio crea con el beneficio y aprueba gasta un uso. De 1 a 30." | Obligatoria, **de 1 a 30**. |
| **Motivo** | Por qué lo otorgas, por ejemplo "Cortesía por ser cliente antiguo". | Obligatorio, hasta 300 caracteres. |

3. Pulsa **Otorgar beneficio** (o **Cancelar**).

### 13.2 Qué cambia y qué no

- **Cambia** los modelos de IA, los videos por día y las regeneraciones: mientras está vigente, el negocio usa el plan del beneficio para sus videos nuevos (RN-50). En la lista el plan aparece con "(beneficio, quedan *N* usos)" y la tarjeta **Suscripción** dice "Hoy usa *plan* por un beneficio: le quedan *N* usos".
- **Qué es un uso:** un video creado con el beneficio y aprobado con **Crear mi video**. Las propuestas que el negocio no aprueba no gastan usos. Si el video falla y se le devuelve el video del día, también vuelve el uso; si lo reintenta, lo gasta otra vez.
- **No cambia** el monto mensual ni la fecha de pago (RN-53). Los videos por día del plan del beneficio siguen rigiendo: con 1 video por día, 5 usos son 5 días con video.
- **No vence por fecha:** dura hasta que el negocio gaste sus usos o tú lo termines.
- **Un solo beneficio vigente a la vez** (RN-51): para otorgar otro, termina antes el anterior.
- **Al gastar sus usos, el negocio vuelve solo a su plan** (RN-52). No tienes que hacer nada.
- **Propuestas creadas con el beneficio que todavía no se aprueban:** si el beneficio se agota o lo terminas, esas propuestas ya no se pueden aprobar; el negocio ve "Este video se creó con un beneficio que ya se usó por completo. Descártalo y crea otro con tu plan." (o "…que ya terminó…") y crea otro video con su plan.

### 13.3 La lista de beneficios

La tarjeta **Beneficios** muestra los últimos 10, del más nuevo al más antiguo, cada uno con su plan y su modelo de video, una etiqueta de estado, sus usos ("3 de 5 usos · otorgado el *fecha y hora*") y el motivo. Los beneficios por fechas anteriores al 2026-11-25 muestran "Por fechas: *desde* → *hasta*" y quedaron como **Terminado**.

| Etiqueta | Significado |
|---|---|
| **Vigente** | Le quedan usos: el negocio usa ese plan. |
| **Agotado** | El negocio ya gastó todos sus usos. |
| **Terminado** | Lo terminaste (o es un beneficio por fechas anterior). |

**Terminar antes de tiempo:** pulsa **Terminar** junto al beneficio y confirma "¿Terminar este beneficio ahora? El negocio vuelve a su plan y pierde los usos que le quedan." Queda en la lista como **Terminado**.

**Errores posibles:**

| Mensaje | Qué hacer |
|---|---|
| "La cantidad de usos debe estar entre 1 y 30." | Corrige la cantidad. |
| "El negocio ya tiene ese plan. Elige otro plan para el beneficio." | Elige otro plan. |
| "El negocio ya tiene un beneficio con usos. Termina el anterior antes de otorgar otro." | Termina el beneficio vigente y vuelve a otorgar. |

> API: `GET` y `POST /api/admin/negocios/{id}/beneficios` y `DELETE /api/admin/negocios/{id}/beneficios/{idBeneficio}`.

---

## 14. Costos de IA

Regla RF-07 y RN-32. Pulsa **Costos** en la barra superior (`/admin/costos`). La página **Costos de IA** muestra lo que estimamos que cobran los proveedores por los guiones y los clips de cada negocio, **por mes** (calendario de Lima).

1. Elige el **Mes** arriba a la derecha. Viene con el mes en curso y no permite meses futuros.
2. Arriba ves cuatro cifras del mes: **Total de *mes***, **Clips de video**, **Guiones** y **Videos con costo**.
3. Desde el 2026-11-25, debajo de las cifras, un **gráfico de líneas** con el costo **acumulado** de cada negocio, día por día, en el mes elegido (**Costo acumulado por negocio**):
   - Una línea por negocio, cada una con su color, y arriba la leyenda con su nombre y su total del mes. El último punto de cada línea es el mismo total de la tabla.
   - Pasa el puntero (o toca en el celular) sobre el gráfico para ver el costo de cada negocio ese día. Con el teclado, recórrelo con las flechas; `Esc` lo cierra.
   - En el mes en curso, las líneas llegan hasta hoy.
   - Con más de 6 negocios, solo los **5 más caros** tienen su propia línea de color; el resto se suma en una línea gris "Otros (*N* negocios)".
   - El gráfico solo aparece si en ese mes hubo al menos un negocio con costo.
   - Si el gráfico no carga, verás un aviso de error; la tabla sigue funcionando.
4. Debajo, una tabla con una fila por negocio que tuvo costos ese mes:

| Columna | Qué muestra |
|---|---|
| **Negocio** | Nombre, con enlace a su detalle. |
| **Videos** | Cuántos de sus videos tuvieron algún costo ese mes. |
| **Clips** | Costo de los clips de video, incluidas las regeneraciones. |
| **Guiones** | Costo de los guiones. |
| **Total** | Clips más guiones. |

- Si no hubo costos ese mes: "No hubo costos de IA en *mes*."
- Al pie: "Son estimaciones con el costo de referencia de cada modelo (Ajustes → Integraciones); la factura real del proveedor puede variar un poco."

**De dónde salen los números.** Cada llamada que el proveedor cobra guarda una fila en `registro_costo` (secciones 18.4 y 19.7):
- **Guion:** cada respuesta de Gemini, aunque el guion no sirva, con el costo por guion del modelo (US$ 0.01 en la semilla). Desde el 2026-11-25 también cuenta como guion cada toma que Gemini ajusta con las correcciones de un negocio antes de regenerar un momento.
- **Clip:** cada clip entregado, y también cada tarea enviada que se abandonó (por tiempo o porque el video pasó a error), porque el proveedor la cobra igual. Con **Veo 3.1 Lite**, el modelo del plan Lite, cada segundo cuesta **US$ 0.05**; hoy cada video pide **dos clips de 8 s**, así que sus clips cuestan unos **US$ 0.80** (sección 19.7). En videos viejos hechos con Gemini Omni Flash, un clip de 4 s costaba unos US$ 0.28 (US$ 0.07 por segundo).

**Costo = costo de referencia del modelo × cantidad**, donde la cantidad es 1 solicitud para el guion o los segundos para un clip. El costo de cada modelo se edita en **Ajustes → Integraciones y claves** (sección 15.4). Cambiarlo no recalcula los costos ya registrados. **Probar conexión** no registra ningún costo.

El mismo costo del mes en curso se ve por negocio en su detalle (sección **Videos y costos**, sección 7), junto con el costo de cada video.

> API: `GET /api/admin/costos?mes=AAAA-MM` y, para el gráfico, `GET /api/admin/costos/diario?mes=AAAA-MM`. Un mes mal escrito responde `MES_INVALIDO`: "El mes debe tener el formato AAAA-MM."

---

## 15. Ajustes: integraciones y claves

Reglas RF-11, RN-48, RN-55 y RN-56, y ADR 0017 y 0018. Pulsa **Ajustes** en la barra superior. La página tiene dos pestañas: **Integraciones y claves** (se abre primero) y **Planes** (sección 16). También se puede abrir cada pestaña directo con la dirección: `/admin/ajustes?seccion=integraciones` o `/admin/ajustes?seccion=planes` (el enlace **Ver integraciones** de la campana usa la primera).

La pestaña **Integraciones y claves** tiene dos partes: **Claves de los proveedores** y **Modelos de IA**.

### 15.1 Los dos caminos de Google

AutoReel puede usar Google por dos caminos, y la elección es un dato de la base de datos, sin programar (ADR 0017):

| Camino | Clave | Texto (guion) | Video (clips) | Estado |
|---|---|---|---|---|
| **Google AI Studio** | Una clave de API (secreto `autoreel/gemini`) | **Gemini** (`gemini-3.8-flash`, adaptador `GEMINI`) | **Gemini Omni Flash** (`gemini-omni-1.2-flash`, adaptador `GEMINI_OMNI`) | **Activo**: el plan Lite usa su Gemini para el guion. Gemini Omni Flash está activo, pero sin plan desde el 2026-11-25 |
| **Google Cloud (Vertex AI)** | Una clave de API de Google Cloud más el parámetro `proyecto`, o una cuenta de servicio en JSON (secreto `autoreel/google-cloud`) | **Gemini (Google Cloud)** (`gemini-3.8-flash`, adaptador `GEMINI_CLOUD`) | **Veo 3.1 Lite** (`veo-3.1-lite-generate-001`), **Veo 3.1 Fast** (`veo-3.1-fast-generate-001`) y **Veo 3.1** (`veo-3.1-generate-001`), adaptador `VEO` | Desde el 2026-11-25 (`V11`), **los tres Veo están activos y el plan Lite usa Veo 3.1 Lite** para los clips. Gemini (Google Cloud) sigue inactivo |

*Cambio del 2026-11-25 (ADR 0022, `V11`):* hasta esa fecha bastaba la clave de Google AI Studio, para el guion y los clips con Gemini Omni Flash. Con esa clave solo existe Gemini Omni Flash: Veo salió de la API de Gemini el 2026-10-22 y hoy solo se usa en Google Cloud. Por decisión del dueño del producto, los clips se hacen con Veo en Google Cloud. **Hoy se necesitan las dos claves:** la de Google AI Studio para el guion y la de Google Cloud para los clips (sección 19.1).

### 15.2 Claves de los proveedores

Hay una tarjeta por cada clave que usa algún modelo:

- **Google AI Studio** (`autoreel/gemini`): "La clave de API de aistudio.google.com/apikey (empieza con "AIza"). Sirve para el guion y los clips." En una instalación nueva esta clave se usa para el **guion** (Gemini); los clips solo la usarían con Gemini Omni Flash, que hoy no tiene plan.
- **Google Cloud (Vertex AI)** (`autoreel/google-cloud`): "Una clave de API de Google Cloud (empieza con "AQ." o "AIza"), o el archivo JSON completo de una cuenta de servicio. Con la clave, agrega el ID de tu proyecto como "proyecto" en los parámetros de Veo. Sirve para Veo y Gemini en Google Cloud." En una instalación nueva esta clave se usa para los **clips** (Veo 3.1 Lite).

Cada tarjeta muestra:

- **El origen** de la clave, en una etiqueta de color:

| Etiqueta | Qué significa |
|---|---|
| **Guardada desde Ajustes** (verde) | La pegaste en el panel. **Tiene prioridad** sobre la del `.env`. |
| **Desde el archivo .env** (azul) | No hay clave del panel, y se usa la de la variable de entorno (`GEMINI_API_KEY` o `GOOGLE_CLOUD_CREDENCIAL_ARCHIVO`). |
| **Sin configurar** (rojo) | No hay clave en ninguno de los dos lugares. Los modelos que la usan no funcionan. |

- **Una pista** para reconocerla, nunca la clave: "Termina en …abcd" para una clave de API (o solo "Configurada" si mide menos de 12 caracteres), "Cuenta de servicio *correo*" para un JSON, o "JSON no válido" / "JSON sin cuenta de servicio" si lo que hay no sirve.
- **La usan:** los modelos que usan esa clave.
- Los botones **Pegar clave** (si está sin configurar) o **Cambiar clave**, y **Quitar la de Ajustes** (solo si la pegaste en el panel).

### 15.3 Pegar las claves

**Clave de Google AI Studio (para el guion):**

1. **Consigue la clave** en `https://aistudio.google.com/apikey`. Conviene que el proyecto de Google tenga la **facturación activa**, para no quedarte sin cuota a mitad de una prueba (y es obligatoria si algún día asignas Gemini Omni Flash a un plan, porque no tiene plan gratuito).
2. En **Ajustes → Integraciones y claves**, en la tarjeta **Google AI Studio**, pulsa **Pegar clave** (o **Cambiar clave**).
3. Se abre la ventana **Clave de Google AI Studio**. Pega la clave en **Clave** (el campo la oculta mientras escribes) y pulsa **Guardar clave**.
4. La tarjeta pasa a **Guardada desde Ajustes** con la pista "Termina en …" y los últimos 4 caracteres.
5. **Prueba la conexión**: en **Modelos de IA**, pulsa **Probar conexión** en **Gemini** (sección 15.4). Debe decir "La conexión funciona."

**Clave de Google Cloud (para los clips de Veo):**

1. Consíguela en la consola de Google Cloud: una **clave de API** o el **archivo JSON de una cuenta de servicio** (paso a paso en la sección 19.1).
2. En la tarjeta **Google Cloud (Vertex AI)**, pulsa **Pegar clave** (o **Cambiar clave**). La ventana tiene un cuadro **Clave de API o contenido del archivo JSON** (con el ejemplo `AQ.… o {"type": "service_account", ...}`): pega la clave de API o el archivo JSON completo y pulsa **Guardar clave**.
3. Si pegaste una **clave de API**, edita el modelo **Veo 3.1 Lite** y agrega `"proyecto": "<ID de tu proyecto>"` a sus parámetros (sección 19.1). Con el JSON no hace falta: el proyecto sale del propio archivo.
4. Pulsa **Probar conexión** en **Veo 3.1 Lite**. Debe decir "La conexión funciona."

Si lo que pegas empieza con `{` pero no es un JSON válido, verás "La credencial parece un JSON pero no es válido. Pega el archivo completo de la cuenta de servicio." La clave puede tener hasta 20 000 caracteres.

**No hace falta reiniciar el backend**: el próximo guion o clip ya usa la clave nueva.

**Quitar la clave del panel.** Pulsa **Quitar la de Ajustes** y confirma "¿Quitar la clave guardada en Ajustes? Si hay una en el archivo .env, se usará esa." La tarjeta pasa a **Desde el archivo .env** o a **Sin configurar**.

**Dónde se guarda y reglas (ADR 0018):**
- **Nunca en la base de datos ni en el código.** Los modelos solo guardan el **nombre** del secreto (`autoreel/gemini`, `autoreel/google-cloud`).
- **En desarrollo** se guarda en el archivo `credenciales/secretos-del-panel.json` de la raíz del repositorio (variable `SECRETOS_PANEL_ARCHIVO`), que git ignora. Quien tenga acceso a tu PC puede leerlo, igual que el `.env`.
- **Nunca se vuelve a mostrar**: ni en el panel ni en el registro del backend, que solo anota "El administrador cambió la credencial *nombre*". Si la olvidas, crea otra en Google y pégala.
- **Si se vuelve a desplegar en AWS** con el perfil `aws` (el despliegue de la fase 8 se borró el 2026-11-28), la clave se guarda en **AWS Secrets Manager** (`autoreel/gemini` o `autoreel/google-cloud`). Allí **Quitar la de Ajustes borra el secreto sin recuperación**: no hay `.env` al que volver, y la tarjeta pasa a **Sin configurar**.
- **La otra forma, con el `.env`**, sigue funcionando: `GEMINI_API_KEY=<tu clave>` (sin comillas) para AI Studio, o `GOOGLE_CLOUD_CREDENCIAL_ARCHIVO=<ruta completa del JSON, con barras />` para Google Cloud (la variable anterior, `VEO_CREDENCIAL_ARCHIVO`, sigue sirviendo). El `.env` se lee **al arrancar**: si lo cambias, reinicia el backend. Solo se versiona `.env.example`, con esas variables vacías.
- **Nunca** escribas una clave en el código, en un commit ni en un chat. Si se filtra, bórrala en la consola de Google y crea otra.

### 15.4 Modelos de IA

Los modelos se agrupan en **Video (clips)** y **Texto (guion)**. Cada tarjeta muestra:

- El **nombre** y su estado: **Activo** (verde) o **Inactivo** (gris).
- El proveedor, el adaptador y el identificador del modelo, por ejemplo "GOOGLE · VEO · veo-3.1-lite-generate-001".
- El costo de referencia ("US$ 0.05 por segundo de video" o "US$ 0.01 por guion") y la clave que usa, con "(sin configurar)" en rojo si no hay clave.
- Qué planes lo usan ("Lo usa el plan Lite") o "Ningún plan lo usa".
- "El adaptador *X* no existe en el código." si el modelo apunta a un adaptador que no está programado.
- El resultado de su **última prueba de conexión**, con fecha y hora.

**Modelos de una instalación nueva** (migraciones `V2`, `V6`, `V7`, `V10`, `V11` y `V13`):

| Modelo | Tipo | Adaptador | Identificador | Costo de referencia | Clave | Estado |
|---|---|---|---|---|---|---|
| Gemini | Texto | `GEMINI` | `gemini-3.8-flash` | US$ 0.01 por guion | `autoreel/gemini` | Activo (plan Lite) |
| Gemini Omni Flash | Video | `GEMINI_OMNI` | `gemini-omni-1.2-flash` | US$ 0.07 por segundo | `autoreel/gemini` | Activo, sin plan desde el 2026-11-25 (antes, plan Lite) |
| Gemini (Google Cloud) | Texto | `GEMINI_CLOUD` | `gemini-3.8-flash` | US$ 0.01 por guion | `autoreel/google-cloud` | Inactivo |
| Veo 3.1 Lite | Video | `VEO` | `veo-3.1-lite-generate-001` | US$ 0.05 por segundo (sin confirmar) | `autoreel/google-cloud` | Activo (plan Lite) desde el 2026-11-25 |
| Veo 3.1 Fast | Video | `VEO` | `veo-3.1-fast-generate-001` | US$ 0.10 por segundo | `autoreel/google-cloud` | Activo, sin plan (nuevo, `V11`) |
| Veo 3.1 | Video | `VEO` | `veo-3.1-generate-001` | US$ 0.40 por segundo | `autoreel/google-cloud` | Activo, sin plan (nuevo, `V11`) |

*Desde el 2026-11-25 (ADR 0022):* `V11` creó **Veo 3.1 Fast** y **Veo 3.1** copiando la configuración de Veo 3.1 Lite (proyecto, región, 720p, 9:16, sin audio y clips de 4, 6 u 8 s), para comparar los tres a 720p: Lite, luego Fast y luego el estándar. Sus costos son referenciales y conservadores (los de Google con audio, a 720p; sin audio Google cobra menos): ajústalos en **Editar** con la factura real. Para probar uno en los videos, asígnalo a un plan (sección 16.2).

**Probar conexión.** Pulsa **Probar conexión** en el modelo. Funciona aunque el modelo esté inactivo y **no gasta**: no genera ningún texto ni video, y no registra costo (ADR 0018). Qué hace según el adaptador:
- **Gemini y Gemini Omni Flash** (AI Studio): piden la ficha del modelo.
- **Gemini (Google Cloud):** cuenta los tokens de un texto corto.
- **Veo con una cuenta de servicio (JSON):** pide un token de acceso a Google con la cuenta de servicio.
- **Veo con una clave de API:** exige el parámetro `proyecto` (si falta, responde "El modelo está mal configurado. …") y consulta una tarea que no existe; si Google responde que no la encuentra, la clave y el proyecto funcionan.

El resultado aparece en la tarjeta, en verde o en rojo, y se guarda con su fecha:

| Resultado | Qué significa | Qué hacer |
|---|---|---|
| "La conexión funciona." | La clave y el modelo responden. | Nada. |
| "No hay credencial configurada para *clave*." | La clave del modelo está **Sin configurar**. | Pégala (sección 15.3). |
| "La credencial no funciona. …" | Google rechazó la clave (por ejemplo, está borrada, el proyecto no tiene la API activa o, en Google Cloud, a la cuenta de servicio le falta permiso). | Revisa la clave y pégala de nuevo. |
| "El modelo está mal configurado. …" | Google no reconoce el identificador del modelo o un parámetro. | Revisa el identificador y los parámetros (Editar). |
| "El proveedor no está disponible. …" | Google no respondió a tiempo o hubo un error de red o de límite de uso. | Vuelve a probar en unos minutos. |
| "El adaptador *X* no existe en el código." | El adaptador no está programado. | Elige un adaptador de la lista (Editar). |

**Activar y desactivar.**
- **Activar** exige que el adaptador exista en el código y que la clave del modelo esté configurada; si no, verás "Configura la credencial *clave* antes de activar el modelo." No exige que la prueba de conexión haya salido bien: pruébalo tú antes de activarlo.
- **Desactivar** no se permite si el modelo lo usa un plan activo o un plan con negocios (RN-48): "El plan *Lite* usa este modelo. Asígnale otro modelo antes de desactivarlo." Cambia primero el modelo del plan (sección 16). Esta revisión no tiene en cuenta los beneficios: un plan inactivo y sin negocios puede seguir en un beneficio vigente. Antes de desactivar el modelo de un plan así, revisa que ningún beneficio vigente lo use, porque ese negocio se quedaría con un modelo inactivo (sección 19.5).
- **No se pueden borrar modelos**, solo desactivarlos.
- Un modelo inactivo no se puede asignar a un plan. Si un plan quedara con un modelo inactivo o sin clave, sus propuestas no se podrían escribir (quedarían en error tras 5 minutos de reintentos, sección 18.2) y sus videos no se podrían crear (sección 19.5).

**Agregar o editar un modelo** (RN-56). Sirve para usar un modelo nuevo **de un proveedor que ya tiene adaptador** (por ejemplo, Veo 3.1 Fast), sin programar. Un proveedor nuevo sí requiere programar su adaptador: ver [`proyecto/guias/nuevo-proveedor-ia.md`](proyecto/guias/nuevo-proveedor-ia.md).

1. Pulsa **Agregar modelo** (o **Editar** en un modelo).
2. Completa:

| Campo | Qué poner | Regla |
|---|---|---|
| **Tipo** | Solo al agregar: "Video (clips, se cobra por segundo)" o "Texto (guion, se cobra por solicitud)". | Después no cambia. |
| **Nombre visible** | Cómo lo verás en el panel, por ejemplo "Veo 3.1 Fast". | Obligatorio, hasta 80 caracteres. |
| **Proveedor** | Por ejemplo, `GOOGLE`. | Obligatorio, hasta 30 caracteres. Se guarda en mayúsculas. |
| **Adaptador** | Uno de los que existen en el código para ese tipo ("La implementación en el código. Un proveedor nuevo requiere programar su adaptador."): `GEMINI` o `GEMINI_CLOUD` para texto; `VEO` o `GEMINI_OMNI` para video. | Debe existir para ese tipo. |
| **Identificador del modelo** | "El nombre exacto que exige la API del proveedor", por ejemplo `veo-3.1-fast-generate-001`. | Obligatorio, hasta 120 caracteres. No puede repetirse la pareja adaptador + identificador. |
| **Costo por segundo (US$)** o **Costo por guion (US$)** | El costo de referencia, para estimar los costos (sección 14). | 0 o más, hasta 6 decimales. |
| **Clave que usa** | El nombre del secreto, por ejemplo `autoreel/gemini` o `autoreel/google-cloud` (el campo los sugiere). | Obligatorio, hasta 120 caracteres; solo minúsculas, números y `/ _ . -`. |
| **Parámetros (JSON)** | Un objeto JSON con los parámetros del adaptador, por ejemplo `{"relacionAspecto": "9:16", "resolucion": "720p", "duracionClipSegundos": 4}`. Un modelo de video puede llevar `duracionesClip`, la lista de duraciones que admite (en Veo, `[4, 6, 8]`): cada toma pide la más corta que la cubre. Sin esa lista, todos los clips piden `duracionClipSegundos`. Veo lleva además `recorteInicialSegundos` (1.0) y, con una clave de API, `proyecto` (sección 19.1). | Debe ser un objeto JSON, entre llaves. |

3. Pulsa **Agregar modelo** (o **Guardar**). **Un modelo nuevo nace inactivo:** pruébalo y actívalo después.

**Errores posibles:** "Ya existe un modelo con ese adaptador e identificador.", "Los parámetros deben ser un JSON válido, …", "Los parámetros deben ser un objeto JSON, entre llaves.", "El adaptador *X* no existe para …" y los de validación de cada campo (por ejemplo, "El nombre de la credencial solo admite minúsculas, números, / _ . y -.").

> **Editar el identificador o los parámetros de un modelo en uso afecta a los videos nuevos** de los planes que lo usan. Prueba la conexión después de cada cambio.

> API: `GET /api/admin/integraciones`, las acciones de cada modelo (`probar`, `activar`, `desactivar`, crear y editar) y las de las credenciales (ver [`proyecto/api.md`](proyecto/api.md)).

---

## 16. Ajustes: planes

Reglas RF-10, RN-47 y RN-49. En **Ajustes**, abre la pestaña **Planes**. "Cada plan define cuántos videos por día y regeneraciones permite y qué modelos de IA usa. Un cambio rige para los videos nuevos."

### 16.1 La lista de planes

Cada plan se ve como una tarjeta con su nombre (y la etiqueta **Inactivo**, si lo está), su descripción y estos datos: **Videos por día**, **Regeneraciones** (por video), **Modelo de texto**, **Modelo de video**, **Precio de referencia** ("—" si no tiene) y **Negocios** (cuántos negocios tienen ese plan en su suscripción).

**Hoy existe el plan Lite** (semilla de `V2`, con el modelo de video cambiado en `V7` y en `V11`): 1 video por día, 3 regeneraciones por video, **Gemini** para el texto y **Veo 3.1 Lite** (Google Cloud) para el video. Su precio de referencia está sin definir (P-04). *Cambio del 2026-11-25 (ADR 0022, `V11`):* de `V7` a `V10` su modelo de video era **Gemini Omni Flash**; los videos creados antes conservan el modelo con el que nacieron (RN-54).

> **Veo 3.1 Lite o Veo 3.1 Fast.** El ADR 0025 decidió que el plan Lite use **Veo 3.1 Fast**, y ese cambio se hizo **desde el panel** (un cambio de datos, no de código) en la base usada para la demostración. Una **instalación nueva** empieza con **Veo 3.1 Lite**, porque así lo deja la migración `V11`. Para usar Fast, edita el plan Lite y elige **Veo 3.1 Fast** como modelo de video (sección 16.2), después de agregarle el `proyecto` si usas una clave de API (sección 19.1). Cada video cuesta unos US$ 0.81 con Lite y unos US$ 1.61 con Fast (sección 19.7).

### 16.2 Crear o editar un plan

1. Pulsa **Crear plan** (o **Editar** en un plan).
2. Completa:

| Campo | Qué poner | Regla |
|---|---|---|
| **Nombre** | Por ejemplo, "Pro". | Obligatorio, hasta 40 caracteres, sin repetir el de otro plan. |
| **Descripción** | Opcional. | Hasta 300 caracteres. |
| **Videos por día** | Cuántos videos puede crear el negocio por día. | De 1 a 20. |
| **Regeneraciones por video** | Cuántas veces puede pedir otro clip en cada video. | De 0 a 20. |
| **Modelo de texto (guion)** | Un modelo de texto activo. | Obligatorio (RN-47). |
| **Modelo de video (clips)** | Un modelo de video activo; el selector muestra su costo por segundo. | Obligatorio (RN-47). |
| **Precio de referencia (US$, opcional)** | "Solo de referencia: el monto de cada negocio se acuerda al crearlo." | — |
| **Activo** | "Activo (se puede elegir al crear un negocio o en un beneficio)". | — |

3. Pulsa **Crear plan** (o **Guardar**).

- **Solo aparecen los modelos activos.** Si necesitas otro, actívalo en **Integraciones y claves** (sección 15.4). Al editar, un modelo que el plan ya tenía y ahora está inactivo aparece con "(inactivo)", pero no se puede guardar así: "El modelo *X* está inactivo. Actívalo en Integraciones antes de asignarlo."
- **Un cambio rige para los videos nuevos.** Los videos ya creados conservan su plan y su modelo (RN-49, RN-54).
- **Editar un plan afecta a todos los negocios que lo tienen:** cambian sus límites y sus modelos para los videos nuevos. Su monto mensual no cambia (se acuerda con cada negocio, sección 12).
- **Un plan inactivo** no se ofrece al crear un negocio, al cambiar el plan ni en un beneficio, pero los negocios que ya lo tienen siguen con él.
- **No se pueden borrar planes**, solo desactivarlos (desmarcando **Activo** al editarlos).

**Errores posibles:** "Ya existe un plan con ese nombre.", "El modelo de texto debe ser un modelo de texto." (o de video) y el de modelo inactivo.

> API: `GET`, `POST` y `PUT /api/admin/planes`.

---

## 17. Entrar como el negocio

Regla RN-58 y ADR 0019. Sirve para **ver AutoReel tal como lo ve un cliente** y darle soporte, sin conocer su contraseña.

### 17.1 Entrar

1. Abre el detalle del negocio y pulsa **Entrar como el negocio** ("Ver AutoReel tal como lo ve este negocio").
2. AutoReel te lleva al inicio del negocio: su chat del video del día o, si no terminó el onboarding, su onboarding. Aunque el cliente todavía tenga su contraseña temporal, tú no pasas por **Crea tu contraseña**.
3. Arriba de la pantalla aparece una **franja amarilla fija**: "Estás viendo AutoReel como ***negocio*** · lo que hagas aquí cuenta como del negocio" (en el celular, más corta: "Como ***negocio***"), con el botón **Volver al panel**.

### 17.2 Qué puedes hacer

**Acceso completo:** ves y haces todo lo que hace el negocio: su chat, sus propuestas y videos, su catálogo y sus Ajustes.

> **Todo lo que hagas cuenta como del negocio.** Si creas un video, usa su **video del día**, gasta sus regeneraciones y registra el costo de IA a su nombre. En los datos no queda distinción entre lo que hiciste tú y lo que hizo el cliente: solo el registro del backend anota cada entrada ("El administrador *id* entró como el negocio *id* (*nombre*)").

**La única excepción: no puedes cambiar su contraseña.** En **Ajustes**, la sección **Contraseña** dice "Como administrador no puedes cambiar la contraseña del negocio. Si la olvidó, usa "Reiniciar contraseña" en el panel." Si se intenta por la API, responde 403 (`ACCION_NO_PERMITIDA_COMO_ADMINISTRADOR`). Para eso está [Reiniciar contraseña](#8-reiniciar-la-contraseña-de-un-negocio).

**Mientras estás dentro**, el panel no está disponible: si abres `/admin`, vuelves al inicio del negocio, y la API del panel responde 403.

**Lo que no cambia:** el **Último acceso** del negocio, su sesión (si el cliente está conectado, sigue conectado) y su contraseña.

**También funciona con un negocio suspendido.** La suspensión solo le impide entrar al cliente: tú puedes entrar como el negocio para revisar sus datos o sus videos antes de reactivarlo.

### 17.3 Volver al panel

Pulsa **Volver al panel** en la franja amarilla (dice "Volviendo…" mientras tanto). Vuelves al detalle de ese negocio con tu sesión normal de administrador.

- **No uses "Cerrar sesión"** de los Ajustes del negocio para salir: cierra tu propia sesión y tendrás que volver a iniciar sesión.
- Si cambias tu contraseña de administrador, también se cierra tu sesión dentro de un negocio.

> API: `POST /api/admin/negocios/{id}/entrar` y `POST /api/auth/volver-al-panel`.

---

## 18. IA del guion: Gemini, reintentos y costos

Al terminar el chat de un negocio, AutoReel escribe la propuesta de su video (el guion y el storyboard) con el **modelo de texto** del plan que rige para ese negocio. En el plan **Lite** es **Gemini** (`gemini-3.8-flash`, adaptador `GEMINI`), en Google AI Studio.

### 18.1 La clave

Gemini usa la clave de **Google AI Studio** (secreto `autoreel/gemini`). Los clips del plan Lite usan otra clave, la de Google Cloud (sección 19.1). Pégala en **Ajustes → Integraciones y claves** (sección 15.3) o escríbela en `GEMINI_API_KEY` del `.env`.

**Comprobar que funciona:** pulsa **Probar conexión** en el modelo **Gemini** (sección 15.4). En un video real, la propuesta llega a **Por revisar** en unos segundos y en la base de datos el video tiene `intentos_guion` de 1 a 3 y `motivo_error` vacío.

- No hace falta tocar `GEMINI_URL` (por defecto, `https://generativelanguage.googleapis.com`): existe para que las pruebas apunten a un servidor simulado. Los tiempos de espera son de 5 s para conectar y 30 s para la respuesta (`autoreel.ia.gemini` en `application.yml`).

### 18.2 Sin guion de respaldo: reintentos y error

*Cambio del 2026-11-12 (ADR 0021).* Hasta esa fecha, si Gemini no estaba disponible, la propuesta se armaba con un **guion de respaldo**: textos sencillos copiados de las respuestas del chat, con el aviso "Preparamos una propuesta básica…" y el motivo en `video.motivo_respaldo`. Se quitó porque copiaba al negocio. Hoy **toda propuesta la escribe la IA**. Si Gemini falla:

| Situación | Qué pasa | ¿Aviso de integración? | ¿Costo registrado? |
|---|---|---|---|
| No hay clave de AI Studio en Ajustes ni en `GEMINI_API_KEY` | El video sigue en **Preparando propuesta** y se vuelve a intentar cada **45 s**. Pasados **5 minutos**, pasa a `ERROR` con "No pudimos escribir tu guion con IA. Inténtalo de nuevo en un rato." | Sí (`CREDENCIAL_INVALIDA`) | No |
| Gemini rechaza la clave (401 o 403), responde 400 o 404, no responde a tiempo, hay un error de red, responde 429 o 5xx (por ejemplo, la facturación de AI Studio), o falla algo inesperado en el adaptador | Igual: reintentos cada 45 s durante 5 minutos y luego `ERROR` | Sí, con el tipo del error | Solo las respuestas correctas anteriores |
| El modelo de texto está inactivo, no es de texto, no cobra por solicitud o su adaptador no existe en el código (RN-56) | Igual | Sí (`CONFIGURACION_INVALIDA`) | No |
| Gemini respondió 3 veces (o hasta cumplir 60 s) y ningún guion pasó las reglas RN-21 a RN-24 | `ERROR` con "No logramos escribir un guion que cumpla las reglas. Inténtalo de nuevo." El registro muestra "Guion inválido del video …" en nivel INFO | No | Sí, una vez por respuesta |
| El backend se reinició (o falló) mientras escribía el guion | A los 3 minutos, la tarea vuelve a tomar el video y **llama a Gemini otra vez** | No | Las respuestas anteriores y las nuevas |
| El producto ya no existe o no tiene foto | `ERROR` definitivo (`video.error_definitivo = true`): no se llama a Gemini y no se ofrece **Reintentar** | No | No |
| Falla algo nuestro (no de Gemini) | `ERROR` con "Tuvimos un problema al preparar tu guion. Inténtalo de nuevo." No se reintenta solo. En el registro: "No se pudo escribir el guion del video" | No | Solo las respuestas anteriores |

- **El video del día nunca se consume en esta etapa**: se consume al aprobar el storyboard.
- **El negocio puede tocar Reintentar** en un video con error de guion (salvo el definitivo). Vuelve a "Preparando propuesta" con un plazo nuevo de 5 minutos y **no usa su video del día**.
- La tarea que escribe los guiones (`ProcesadorDeGuiones`) revisa cada **3 segundos** los videos en `GUION_PENDIENTE` cuya espera ya pasó. Ningún video queda esperando para siempre: a los 5 minutos de reintentos termina en `ERROR`.
- **Qué hacer si ves avisos de integración del modelo Gemini:** pulsa **Probar conexión**, revisa la clave y la facturación de AI Studio, y avísale al negocio que reintente su propuesta.

> **Ojo: se necesitan las dos claves.** Sin la clave de **Google AI Studio** no hay propuesta: queda en error tras 5 minutos de reintentos. Sin la de **Google Cloud** no hay clips: el botón **Crear mi video** queda desactivado (sección 19.5).

En los videos creados antes del 2026-11-12, las columnas `video.guion_de_respaldo` y `video.motivo_respaldo` siguen guardadas (motivos `SIN_CREDENCIAL`, `CREDENCIAL_INVALIDA`, `CONFIGURACION_INVALIDA`, `PROVEEDOR_NO_DISPONIBLE`, `MODELO_INACTIVO`, `GUION_INVALIDO` o `PROCESO_INTERRUMPIDO`). Los videos nuevos siempre tienen `guion_de_respaldo = false`.

### 18.3 Avisos de integración

Una falla del proveedor se avisa de dos formas (RN-57):

- **En la campana** del panel, como notificación **Integración con error**, como máximo una por modelo y por día (sección 10). Su enlace **Ver integraciones** te lleva a probar la conexión.
- **En el registro del backend** (la consola donde corre `mvnw spring-boot:run`), en nivel **ERROR**, una línea por cada falla:

```text
ERROR ... AvisoDeIntegracionEnPanel : Integración con error: modelo Gemini (GEMINI), CREDENCIAL_INVALIDA: No hay credencial configurada para el secreto autoreel/gemini
```

- Cada línea dice el modelo, su adaptador, el tipo de falla (`CREDENCIAL_INVALIDA`, `CONFIGURACION_INVALIDA` o `NO_DISPONIBLE`) y el detalle. **Nunca incluye la clave.**
- Busca también "No se pudo escribir el guion del video", que deja la tarea programada si algo falla de forma inesperada, y "Falla inesperada del modelo de texto".

### 18.4 Costos del guion

Cada respuesta correcta de Gemini **se registra como costo aunque el guion no sirva**, porque el proveedor la cobra igual (RN-32). Se guarda una fila en la tabla `registro_costo`:

| Columna | Valor en el guion |
|---|---|
| `negocio_id`, `video_id` | El negocio y el video |
| `proveedor` | `GOOGLE` |
| `concepto` | `GUION` |
| `cantidad` | 1 (una solicitud) |
| `costo_usd` | El costo de referencia del modelo por guion: **US$ 0.01** para Gemini |
| `fecha_hora` | Momento de la llamada (UTC) |

El mismo costo se suma en `video.costo_estimado`, y `video.intentos_guion` cuenta las respuestas. El guion de un video cuesta entre US$ 0 (Gemini no respondió) y US$ 0.03 (tres intentos); cada **Reintentar** de la propuesta puede sumar hasta US$ 0.03 más. Es una **estimación** con el costo de referencia del modelo, no la factura de Google. Las llamadas que fallan (4xx, 5xx, tiempo de espera) o que no se hacen por falta de clave no se registran.

Los costos se ven en la página **Costos** (sección 14) y en el detalle del negocio (sección 7). Para revisar un caso puntual en desarrollo, puedes consultar la base de datos local:

```bash
docker compose exec postgres psql -U autoreel -d autoreel   # desde la raíz; usuario y base del .env
```

```sql
-- Últimos videos: estado, intentos del guion, costo y error
select id, negocio_id, estado, intentos_guion, guion_iniciado_en, error_definitivo, costo_estimado,
       motivo_error, guion_de_respaldo, fecha_creacion
from video order by id desc limit 20;
```

Son consultas de solo lectura. **No modifiques estas tablas a mano.**

---

## 19. IA del video: Veo, Gemini Omni Flash y FFmpeg

Cuando un negocio toca **"Crear mi video"**, AutoReel crea un **clip con IA** para cada toma con foto, con el **modelo de video** de su plan, y luego **compone** el Reel final de 15 segundos con **FFmpeg** (textos, cierre con la marca y música). En el plan **Lite** el modelo es **Veo 3.1 Lite** (`veo-3.1-lite-generate-001`, adaptador `VEO`), en Google Cloud (sección 19.1).

**Cómo es hoy cada video** (ADR 0025): el paquete de nicho Pastelería tiene **un solo tipo de video**, "Historia con ambiente y movimiento" (estructura **Historia** y creatividad **Ambiente**). Cada video tiene:
- **Dos tomas de 6 s**, cada una un clip de IA que parte de la foto del producto: la cámara lo muestra en un lugar bonito (la vitrina, una mesa junto a la ventana) y el producto hace un solo movimiento, sobre una pala para tortas.
- **Un cierre de 3 s**, que arma FFmpeg sin IA: de fondo, la foto del local (o el último cuadro desenfocado) y, encima, el logo, el texto principal, el llamado a la acción en una píldora del color de la marca, la ubicación y el WhatsApp.

Como Veo empieza cada clip con la foto casi quieta, la composición salta el primer segundo (`recorteInicialSegundos` 1.0, `V13`). Por eso, para cada toma de 6 s se le pide a Veo un clip de **8 s** (la duración más corta de `[4, 6, 8]` que cubre 6 + 1 s): **16 s de video por Reel**.

*Historia:* desde el 2026-11-25 (ADR 0022, `V11`) el plan Lite usa Veo 3.1 Lite en lugar de Gemini Omni Flash (sección 19.2), que queda activo pero sin plan. Entre el ADR 0022 y el ADR 0025 la IA elegía entre varias estructuras (de 1 a 4 tomas); los videos de esa época conservan la suya.

### 19.1 Veo y Gemini en Google Cloud

Los tres Veo (Veo 3.1 Lite, Veo 3.1 Fast y Veo 3.1) están **activos** y **Veo 3.1 Lite es el modelo de video del plan Lite**; Gemini (Google Cloud) está inactivo. Veo acepta dos credenciales, que se pegan en la tarjeta **Google Cloud (Vertex AI)**: una **clave de API de Google Cloud** (la más simple) o una **cuenta de servicio** en JSON. Las dos necesitan un proyecto de Google Cloud con la **facturación activa** y la API de **Vertex AI** activada.

**Opción A, clave de API (recomendada):**

1. En la consola de Google Cloud, con el proyecto elegido y la API de **Vertex AI** activa, crea una clave de API (suele empezar con `AQ.`).
2. Pégala en la tarjeta **Google Cloud (Vertex AI)** de **Ajustes → Integraciones y claves** (sección 15.3).
3. En el modelo **Veo 3.1 Lite**, pulsa **Editar** y agrega el ID de tu proyecto a los **Parámetros (JSON)**: `"proyecto": "tu-proyecto-123"` (lo ves arriba a la izquierda, en el selector de proyecto de la consola). No es secreto. Sin él, la prueba responde "El modelo está mal configurado. …". Si vas a usar **Veo 3.1 Fast** o **Veo 3.1**, agrégalo también en ellos. Gemini (Google Cloud) funciona aun sin él.
4. Pulsa **Probar conexión**: consulta una tarea inexistente, así que no gasta. Si Google rechaza la clave o el proyecto, lo dice.

**Opción B, cuenta de servicio:**

En la consola de Google Cloud:

1. Elige o crea un **proyecto** con la facturación activa.
2. Activa la API de **Vertex AI** en ese proyecto.
3. Crea una **cuenta de servicio** y dale permiso para usar Vertex AI (por ejemplo, el rol "Usuario de Vertex AI").
4. En la cuenta de servicio, crea una **clave en formato JSON** y descárgala. El archivo trae `project_id`, `client_email` y `private_key`: AutoReel saca el proyecto del propio JSON, así que no hace falta el parámetro `proyecto`.

En AutoReel:

1. Pega el JSON completo en la tarjeta **Google Cloud (Vertex AI)** de **Ajustes → Integraciones y claves** (sección 15.3). O guárdalo fuera de git (por ejemplo, en la carpeta `credenciales/` de la raíz) y escribe su ruta completa, con barras `/`, en `GOOGLE_CLOUD_CREDENCIAL_ARCHIVO` del `.env`; luego reinicia el backend.
2. Pulsa **Probar conexión** en **Veo 3.1 Lite**.

**Cambiar de Veo.** Para probar Veo 3.1 Fast o Veo 3.1 en los videos, asígnalo al plan en **Ajustes → Planes** (sección 16.2). Es un cambio de datos, sin programar, y los videos ya creados conservan su modelo (RN-54). Para usar Gemini (Google Cloud) en el guion: pruébalo, actívalo y asígnalo al plan como modelo de texto.

**Sobre Veo** (al 4 de noviembre de 2026): Veo 3.1 (`veo-3.1-generate-001`) y Veo 3.1 Fast (`veo-3.1-fast-generate-001`) son de disponibilidad general; **Veo 3.1 Lite** (`veo-3.1-lite-generate-001`) está en vista previa. Veo funciona solo en la región `us-central1`. Sus parámetros son:

| Parámetro | Valor | Desde |
|---|---|---|
| `region` | `us-central1` | `V6` |
| `duracionClipSegundos` | 4 | `V6` |
| `relacionAspecto` | 9:16 | `V6` |
| `resolucion` | 720p | `V6` |
| `generarAudio` | false (sin audio) | `V6` |
| `ajuste` | `crop` | `V6` |
| `duracionesClip` | `[4, 6, 8]`: cada toma pide la duración más corta que la cubre, y FFmpeg recorta lo que sobra | `V10` |
| `recorteInicialSegundos` | 1.0: la composición salta el primer segundo de cada clip | `V13` |
| `proyecto` | El ID de tu proyecto; solo con una clave de API | Lo agregas tú |

Su precio por segundo (US$ 0.05 para Veo 3.1 Lite en la semilla) **no está confirmado** en la página oficial: ajústalo en **Editar** cuando lo confirmes.

**Cómo funciona por dentro:** con una cuenta de servicio, `TokenDeGoogle` firma un JWT con la `private_key` y lo cambia por un token de acceso en `oauth2.googleapis.com/token`; con una clave de API, la clave va en cada llamada. Veo envía cada foto con `predictLongRunning` y consulta el resultado con `fetchPredictOperation`. Gemini en Google Cloud usa el endpoint `global`.

### 19.2 Gemini Omni Flash (Google AI Studio; sin plan desde el 2026-11-25)

Fue el modelo de video del plan Lite entre `V7` y `V11`. Hoy está activo, pero ningún plan lo usa. Si lo asignas a un plan:

- **Usa la misma clave** que el guion: la de Google AI Studio (sección 15.3). El proyecto de la clave necesita **facturación activa**, porque Omni no tiene plan gratuito.
- **Costo:** unos **US$ 0.07 por segundo** a 720p. Cada clip pide 4 s, así que cuesta unos **US$ 0.28**. Si Omni informa cuántos segundos generó (sus tokens de video), el costo usa esos segundos.
- **Parámetros del modelo** (`V7`): `relacionAspecto` 9:16, `resolucion` 720p, `duracionClipSegundos` 4, `tokensPorSegundo` 5792 y `segundoPlano` false.
- **Cómo funciona:** AutoReel llama a la API de interacciones (`POST /v1beta/interactions`) en modo **síncrono**, el que documenta Google para Omni: la llamada devuelve el clip, y puede tardar minutos (tiempo de espera de 5 minutos, `autoreel.ia.omni`). Con `segundoPlano: true` en los parámetros usaría el modo en segundo plano, que Google no documenta para video.
- **Limitaciones** (ADR 0017): Omni no admite prompt negativo ni temperatura (las prohibiciones van en la instrucción) y siempre genera audio, que se paga y se descarta. Por eso los clips se hacen con Veo.

### 19.3 Cómo se procesa un video

La tarea `ProcesadorDeVideos` revisa cada **10 segundos** los videos en `GENERANDO` (clips) y en `COMPONIENDO` (composición), hasta 5 por vez, y toma cada video por 5 minutos para que dos ejecuciones no lo procesen a la vez.

1. **Clips.** Por cada momento con foto, envía la foto (enderezada según su orientación EXIF, recortada a 9:16 y en JPEG) y la instrucción de movimiento del paquete de nicho, y espera el clip. Cada clip listo se guarda en el almacenamiento y registra su costo.
2. **Dos intentos por clip (RN-30).** Si un momento no consigue su clip en dos intentos (o pasan 10 minutos desde el envío sin el clip, o 20 minutos desde su último envío), **se queda sin clip**.
3. **Sin respaldo sin IA** (decisión del 2026-11-06, CHANGELOG "Revisión del flujo del negocio"). Ya no se usa el acercamiento de FFmpeg en lugar del clip:
   - **En un video nuevo**, un momento sin clip deja el video en **Error** con el motivo "No pudimos crear los clips con IA. Te devolvimos el video del día; inténtalo de nuevo en un rato." Se **devuelve al negocio su video del día** (RN-27) y no se piden más clips. Los clips ya pedidos se cobran igual (RN-32).
   - **En una regeneración**, se **conserva el clip anterior**, la regeneración **no se descuenta** y el negocio ve "No pudimos crear el clip nuevo. Dejamos el anterior y no se descontó la regeneración."
4. **Composición.** Con los clips listos (hoy, dos), FFmpeg arma el MP4 (1080×1920, 30 fps, H.264 y AAC, 15 s exactos) y el video queda **Listo** para que el negocio lo revise.
5. **Si la composición falla dos veces** en un video nuevo, el video pasa a **Error** con el motivo "No pudimos armar el video. Te devolvimos el video del día." y se le devuelve el video del día, en el día de Lima del error (RN-27). Si falla al recomponer un cambio de la revisión, el video vuelve a **Listo** con su versión anterior.

En la revisión, el negocio puede pedir otro clip para un momento (**3 regeneraciones por video** en Lite, RN-28). Cambiar un texto o el precio solo recompone y no gasta nada (RN-29).

### 19.4 FFmpeg (`FFMPEG_PATH`)

La composición ejecuta **FFmpeg** como programa externo. Sin FFmpeg no se puede entregar ningún video.

- **En tu PC:** instala FFmpeg (en Windows, `winget install Gyan.FFmpeg`; en Ubuntu, `sudo apt-get install ffmpeg`) y comprueba en una terminal nueva que `ffmpeg -version` responde.
- **`FFMPEG_PATH`** (en el `.env`): déjala en `ffmpeg` si FFmpeg está en el `PATH`; si no, pon la ruta completa al ejecutable, con barras `/` (en Windows, el `ffmpeg.exe` de la carpeta `bin` de la instalación de winget).
- **Al arrancar**, el backend registra la versión: "FFmpeg disponible: ffmpeg version …". Si no lo encuentra, registra "No se encontró FFmpeg en '…'; los videos no se podrán componer". Arranca igual, pero cada video nuevo terminará en **Error** (con el video del día devuelto) hasta que lo corrijas y reinicies.
- Cada composición tiene un tope de **2 minutos** y trabaja en una carpeta temporal que se borra al terminar (`autoreel.ffmpeg` en `application.yml`).
- **Pruebas:** no hay CI (ADR 0023). Las pruebas que usan FFmpeg corren en tu PC con `mvnw verify`, así que también necesitan FFmpeg instalado.
- **Si se vuelve a desplegar en AWS** (ADR 0027), FFmpeg 7.1 va dentro de la imagen Docker del backend y no hay que definir `FFMPEG_PATH`.

**Música y tipografías.** La música sale de la tabla `pista_musical`, que el paquete de nicho llena al arrancar desde `nichos/pasteleria/musica.json` (el registro muestra "Pista de música registrada: …"). Hoy hay **tres pistas de relleno**, una por estilo (casero, elegante, divertido); la música real con licencia comercial está pendiente (P-02). Las tipografías son de Google Fonts con licencia OFL, una por estilo: Nunito, Playfair Display y Fredoka (P-05). Cada video guarda su pista para que una recomposición use la misma.

### 19.5 Sin modelo de video disponible

El modelo de video está **disponible** cuando está activo, su adaptador existe en el código y su clave está configurada (en Ajustes o en el `.env`). Si no lo está (por ejemplo, sin la clave de Google Cloud, en el plan Lite):

- En la propuesta, el botón **Crear mi video** queda **desactivado**, con el texto "Por ahora no podemos crear clips con IA. Inténtalo en un rato: tu propuesta queda guardada." No se usa el video del día.
- En la revisión de un video ya creado, al editar un momento no aparece **Regenerar plano (te quedan N)**; en su lugar dice "Por ahora no podemos crear clips con IA. Inténtalo en un rato." El negocio puede editar los textos y el precio, aprobar y descargar.
- Si se intenta por la API, responde `IA_NO_DISPONIBLE`: "Por ahora no podemos crear clips con IA. Inténtalo en un rato; mientras tanto puedes editar los textos."

"Disponible" no comprueba que la clave **funcione**. Con una clave configurada pero inválida, el video se intenta, falla, pasa a **Error** y devuelve el video del día. Usa **Probar conexión** (sección 15.4) para descartarlo.

**Por qué un momento se quedó sin clip.** El negocio no ve el motivo. El registro del backend lo anota en nivel INFO: "El plano *N* del video *M* se quedó sin clip: *MOTIVO*".

| Motivo | Cuándo ocurre | ¿Aviso de integración? | ¿Costo registrado? |
|---|---|---|---|
| `SIN_CREDENCIAL` | La clave del modelo no está configurada (por ejemplo, la quitaste mientras el video se generaba). | Sí (`CONFIGURACION_INVALIDA`, "No hay credencial configurada para …"), uno por video | No |
| `MODELO_INACTIVO` | El modelo de video está inactivo, no es de video, no cobra por segundo o su adaptador no existe en el código (RN-56). | Sí (`CONFIGURACION_INVALIDA`) | No |
| `CREDENCIAL_INVALIDA` | Google rechaza la clave (401 o 403); con Google Cloud, también si al JSON le falta `private_key`, `client_email` o `project_id`, o Google no entrega el token. | Sí | Solo si la tarea ya se había enviado |
| `CONFIGURACION_INVALIDA` | Google responde 400 o 404 (por ejemplo, el identificador del modelo o un parámetro no existe). | Sí | Solo si la tarea ya se había enviado |
| `PROVEEDOR_NO_DISPONIBLE` | Dos envíos fallidos porque el proveedor no respondió a tiempo, hubo un error de red, o respondió 429 (límite de uso) o 5xx. | Sí (`NO_DISPONIBLE`) | No |
| `CLIP_FALLIDO` | El proveedor terminó dos veces sin clip (por ejemplo, su filtro de contenido lo descartó) o falló algo inesperado dos veces. | No: el registro muestra "El clip del plano … falló" en nivel INFO | No |
| `TIEMPO_AGOTADO` | Pasaron **10 minutos** desde el envío sin el clip, o **20 minutos** desde el último envío del momento. | No | Sí, si la tarea ya se había enviado (Google la cobra igual) |

- Si el proveedor no está disponible al **consultar** una tarea ya enviada, se sigue consultando hasta los 10 minutos.
- Un clip que llega listo se usa y se cobra aunque hayan pasado los 10 minutos.

### 19.6 Avisos de integración

Igual que en el guion (sección 18.3), las fallas del modelo de video llegan a la **campana** (una por modelo y por día) y al **registro del backend**, en nivel **ERROR**, sin la clave:

```text
ERROR ... AvisoDeIntegracionEnPanel : Integración con error: modelo Veo 3.1 Lite (VEO), CONFIGURACION_INVALIDA: No hay credencial configurada para autoreel/google-cloud
```

Busca también "No se pudo avanzar la generación del video", "No se pudo componer el video" y "Falla al generar el plano", que deja la tarea programada si algo falla de forma inesperada.

### 19.7 Costos de los clips

Cada clip que el proveedor entrega **se registra como costo** (RN-32), y también el de una tarea enviada que se abandonó (por tiempo o porque el video pasó a error), porque el proveedor la cobra igual. Se guarda una fila en `registro_costo`:

| Columna | Valor en un clip |
|---|---|
| `negocio_id`, `video_id` | El negocio y el video |
| `proveedor` | `GOOGLE` |
| `concepto` | `CLIP` |
| `cantidad` | Los segundos generados: los que informa el proveedor, si los informa, o los pedidos (con Veo, hoy **8 s** por clip; con Gemini Omni Flash, 4 s) |
| `costo_usd` | `cantidad` × costo de referencia del modelo por segundo: con Veo 3.1 Lite (**US$ 0.05**), **US$ 0.40** un clip de 8 s; con Gemini Omni Flash (US$ 0.07), unos US$ 0.28 un clip de 4 s |
| `fecha_hora` | Momento en que se registró (UTC) |

El mismo costo se suma en `video.costo_estimado`. **Costo aproximado de un video hoy** (dos clips de 8 s más el guion de US$ 0.01):

| Modelo de video | Clips (16 s) | Cada regeneración que entrega clip | Video completo (clips + guion) |
|---|---|---|---|
| Veo 3.1 Lite (plan Lite) | US$ 0.80 | US$ 0.40 | Unos US$ 0.81 |
| Veo 3.1 Fast | US$ 1.60 | US$ 0.80 | Unos US$ 1.61 |
| Veo 3.1 | US$ 6.40 | US$ 3.20 | Unos US$ 6.41 |

Son estimaciones con el costo de referencia de la semilla (ajústalo con la factura real, sección 15.4). Si el guion necesitó varios intentos, o el negocio pidió correcciones de una toma, cada respuesta de Gemini suma US$ 0.01. Las tareas que fallan sin enviarse y las que el proveedor termina sin clip no se registran.

Se ven en la página **Costos** (sección 14) y en el detalle del negocio (sección 7). Para revisar un caso puntual en desarrollo:

```sql
-- Planos de los últimos videos: estado del clip, intentos y regeneraciones
select v.id as video, v.estado, v.regeneraciones_usadas, v.costo_estimado, v.motivo_error, p.orden,
       p.estado as clip, p.intentos
from video v join plano p on p.video_id = v.id
where p.estado is not null
order by v.id desc, p.orden limit 30;
```

Son consultas de solo lectura. **No modifiques estas tablas a mano.**

---

## 20. Negocio de ejemplo (perfil dev)

Solo en **desarrollo local** (perfil `dev`, sección 16 de la especificación), el backend crea al arrancar un negocio de ejemplo ya listo para usar: con su perfil completo y tres productos. Sirve para probar el panel y la aplicación del negocio sin tener que hacer el onboarding ni subir fotos. Para entrar a él sin su contraseña, usa [Entrar como el negocio](#17-entrar-como-el-negocio).

### 20.1 Cómo se activa

Lo crea la clase `DatosDeEjemplo` (`com.autoreel.compartido.datos`, `@Profile("dev")`, `@Order(10)`) con estas variables del `.env` de la raíz (copiadas de `.env.example`):

| Variable | Propiedad | Uso |
|---|---|---|
| `DEMO_NEGOCIO_EMAIL` | `autoreel.demo.correo` | Correo del usuario del negocio de ejemplo. En `.env.example`: `dulce.encanto@autoreel.local`. |
| `DEMO_NEGOCIO_PASSWORD` | `autoreel.demo.contrasena` | Su contraseña **propia** (no temporal). Debe cumplir RN-04: entre 8 y 64 caracteres, con al menos una letra y un número. |

Requisitos: Postgres y **SeaweedFS** levantados con `docker compose up -d`, porque el logo y las fotos se suben al almacenamiento como cualquier otra imagen. Para que cree videos, además, las dos claves de Google (sección 15.3: la de AI Studio para el guion y la de Google Cloud, con el `proyecto` en Veo 3.1 Lite si es una clave de API, para los clips) y FFmpeg (sección 19.4).

### 20.2 Qué crea

Usa los mismos servicios de la aplicación (`ServicioGestionNegocios`, `ServicioPerfil`, `ServicioCatalogo`, `ServicioDeArchivos`), así que sus datos pasan por las mismas validaciones:

- **Negocio:** "Pastelería Dulce Encanto", nicho **Pastelería**, estado **Activo**.
- **Suscripción:** plan **Lite**, **US$ 49.00** al mes, próximo pago a **30 días** del arranque en que se creó (aparece **Al día**).
- **Usuario:** con el correo `DEMO_NEGOCIO_EMAIL` y la contraseña `DEMO_NEGOCIO_PASSWORD`, sin cambio obligatorio: en el detalle, **Contraseña: Propia**.
- **Perfil completo**, con **Onboarding: Completo**:
  - Logo PNG transparente de 512 × 512 px, generado en Java (círculo rosa con las letras "DE").
  - Colores `#be123c` y `#fde68a`, estilo **Casero**.
  - Especialidad: Tortas personalizadas, Postres individuales. Clientes: Familias, Celebraciones y cumpleaños. Lima, Miraflores. Pedidos por WhatsApp (`+51987654321`) y en la tienda. Horario: "Lunes a sábado de 9 a. m. a 8 p. m.". Qué lo diferencia: "Recetas caseras con fruta de temporada".
- **Catálogo:** tres productos activos y **Listos**, cada uno con su foto (desde el 2026-11-25, **3 imágenes de relleno** JPEG de 1080 × 1920 px, generadas en Java con un degradado, el nombre del producto, el texto "Foto del producto" y "Imagen de ejemplo"; antes eran tres fotos por producto): **Torta Tres Leches de Fresa**, **Cheesecake de Maracuyá** y **Alfajores de Maicena**.

En el panel aparece en la lista de negocios como cualquier otro, y su detalle muestra el perfil y el catálogo.

### 20.3 Cuándo se crea y cuándo no

```mermaid
flowchart TD
    A[Arranca el backend con el perfil dev] --> B{¿Están DEMO_NEGOCIO_EMAIL<br/>y DEMO_NEGOCIO_PASSWORD?}
    B -->|No| W1[Aviso en el registro y no crea nada]
    B -->|Sí| C{¿Ya existe un usuario<br/>con ese correo?}
    C -->|Sí| N[No hace nada]
    C -->|No| D[Crea negocio, perfil y productos<br/>en una sola transacción]
    D -->|Todo bien| OK[Registro: Negocio de ejemplo creado]
    D -->|Falla| W2[Aviso en el registro, deshace la base de datos<br/>y el backend arranca igual]
```

- **Es idempotente por correo:** si el correo ya existe, no toca nada, aunque hayas cambiado el perfil o los productos del negocio de ejemplo.
- **Si faltan las variables**, el registro muestra "Sin DEMO_NEGOCIO_EMAIL y DEMO_NEGOCIO_PASSWORD no se crea el negocio de ejemplo." y el backend arranca normalmente.
- **Si algo falla** (por ejemplo, SeaweedFS apagado o una contraseña que no cumple las reglas), el registro muestra "No se pudo crear el negocio de ejemplo: …", los datos de la base no se guardan y el backend arranca igual. Al siguiente arranque lo vuelve a intentar. Las imágenes que alcanzó a subir pueden quedar sueltas en el almacenamiento local.
- **Fuera del perfil `dev`** (pruebas o producción) nunca se crea.

### 20.4 Volver a crearlo desde cero

No hay pantalla para borrar negocios. Para regenerarlo:

- **Opción simple:** cambia `DEMO_NEGOCIO_EMAIL` por otro correo y reinicia el backend. Se crea un negocio de ejemplo nuevo; el anterior queda en la lista.
- **Opción completa:** borra los volúmenes locales con `docker compose down -v` (borra **toda** la base de datos local y los archivos de SeaweedFS), vuelve a levantarlos con `docker compose up -d` y arranca el backend con el perfil `dev`. Flyway recrea las tablas y se vuelven a crear el administrador y el negocio de ejemplo. Las claves pegadas en Ajustes no se borran: viven en `credenciales/secretos-del-panel.json`.

> **Para la demo en vivo** de la sección 20 de la especificación, crea un negocio con **otro correo** desde el panel: el de ejemplo ya tiene la Torta Tres Leches registrada y el onboarding completo.

---

## 21. Mensajes de error frecuentes

Todas las respuestas de error de la API tienen la forma `{"codigo": "...", "mensaje": "..."}`, y el panel muestra el `mensaje`.

| Código | Mensaje | Dónde aparece | Qué hacer |
|---|---|---|---|
| `CREDENCIALES_INVALIDAS` | El correo o la contraseña no son correctos. | Inicio de sesión | Revisa los datos. Al quinto intento fallido, la cuenta se bloquea. |
| `CUENTA_BLOQUEADA` | Tu cuenta está bloqueada por varios intentos fallidos. Vuelve a intentarlo en 15 minutos. | Inicio de sesión | Espera 15 minutos. Si es un negocio, también puedes reiniciar su contraseña. |
| `NEGOCIO_SUSPENDIDO` | Tu cuenta está suspendida. Comunícate con el administrador de AutoReel. | Inicio de sesión de un negocio | Reactívalo, si corresponde. |
| `CONTRASENA_TEMPORAL_VENCIDA` | Tu contraseña temporal venció. Pide una nueva al administrador de AutoReel. | Inicio de sesión de un negocio | Reinicia su contraseña. |
| `CORREO_YA_REGISTRADO` | Ya existe una cuenta con ese correo. | Crear negocio | Usa otro correo. |
| `PLAN_INVALIDO` | El plan elegido no existe o no está activo. | Crear negocio, cambiar plan, otorgar beneficio | Recarga la página y elige otro plan. |
| `NICHO_INVALIDO` | El nicho elegido no existe. | Crear negocio | Recarga la página. |
| `PAGO_FECHA_FUTURA` | La fecha del pago no puede ser posterior a hoy. | Registrar pago | Corrige la fecha. |
| `BENEFICIO_MISMO_PLAN`, `BENEFICIO_VIGENTE` y `DATOS_INVALIDOS` (usos fuera de 1 a 30) | Ver la sección 13.3. Hasta el 2026-11-25 también `BENEFICIO_MUY_LARGO`, `BENEFICIO_FECHAS_INVALIDAS` y `BENEFICIO_CRUZADO`. | Otorgar beneficio | Corrige el plan o los usos, o termina el beneficio vigente. |
| `BENEFICIO_AGOTADO`, `BENEFICIO_TERMINADO` | Este video se creó con un beneficio que ya se usó por completo (o que ya terminó). Descártalo y crea otro con tu plan. | El negocio, al aprobar una propuesta | Explícale que cree otro video; usará su plan. |
| `ARCHIVO_INVALIDO`, `TIPO_NO_PERMITIDO`, `ARCHIVO_DEMASIADO_GRANDE` | Ver el final de la sección 11.3 (incluye "El comprobante no corresponde a este negocio. Vuelve a subirlo."). | Registrar pago con comprobante | Sube otra imagen (JPG, PNG o WebP de hasta 5 MB). |
| `PLAN_YA_EXISTE` | Ya existe un plan con ese nombre. | Crear o editar plan | Usa otro nombre. |
| `MODELO_INVALIDO`, `MODELO_INACTIVO` | El modelo de texto debe ser un modelo de texto. / El modelo *X* está inactivo. Actívalo en Integraciones antes de asignarlo. | Crear o editar plan | Elige otro modelo o actívalo. |
| `SIN_CREDENCIAL` | Configura la credencial *clave* antes de activar el modelo. | Activar un modelo | Pega la clave (sección 15.3). |
| `MODELO_EN_USO` | El plan *X* usa este modelo. Asígnale otro modelo antes de desactivarlo. | Desactivar un modelo | Cambia primero el modelo del plan. |
| `MODELO_YA_EXISTE` | Ya existe un modelo con ese adaptador e identificador. | Agregar o editar modelo | Edita el modelo que ya existe. |
| `ADAPTADOR_INEXISTENTE` | El adaptador *X* no existe para … | Agregar o editar modelo | Elige un adaptador de la lista. |
| `CREDENCIAL_INVALIDA` | La credencial parece un JSON pero no es válido. Pega el archivo completo de la cuenta de servicio. | Pegar una clave | Pega el JSON completo. |
| `NO_ENCONTRADO` | Ningún modelo usa la credencial *X*. | Pegar una clave | Solo se pueden guardar claves que use algún modelo (`autoreel/gemini` o `autoreel/google-cloud`). |
| `MES_INVALIDO` | El mes debe tener el formato AAAA-MM. | Costos (API) | Elige el mes con el selector de la página. |
| `ACCION_NO_PERMITIDA_COMO_ADMINISTRADOR` | Mientras ves el negocio como administrador no puedes cambiar su contraseña. Usa "Reiniciar contraseña" en el panel. (Desde el 2026-11-25, también "…no puedes pedir una contraseña temporal…".) | Dentro de un negocio | Vuelve al panel y reinicia su contraseña. Dentro de un negocio no aparece **¿Olvidaste tu contraseña?**. |
| `NO_AUTENTICADO` | Tu sesión no está activa. Inicia sesión para continuar. | Ninguna: este mensaje solo lo devuelve la API | La sesión venció (8 horas) o se cerró. La pantalla no lo muestra: te lleva a **Inicia sesión** sin mensaje. Vuelve a entrar. |
| `ACCESO_DENEGADO` | No tienes permiso para acceder a esta sección. | API | Un usuario intentó entrar a una sección que no le corresponde (o estás dentro de un negocio). |
| `CSRF_INVALIDO` | Tu sesión de seguridad expiró. Recarga la página e inténtalo de nuevo. | Acciones que modifican datos | Recarga la página. |
| `DATOS_INVALIDOS` | El mensaje del campo que falla, por ejemplo "El monto mensual debe ser mayor que cero." | Formularios | Corrige el campo indicado. |
| `NO_ENCONTRADO` | No encontramos ese negocio. (o ese plan, ese modelo, esa notificación) | Detalle y acciones | El dato no existe: vuelve a la lista. |
| `ERROR_INTERNO` | Ocurrió un error inesperado. Inténtalo de nuevo en unos minutos. | Cualquier pantalla | Reintenta. Si persiste, revisa el registro del backend. |

Los errores que ven los negocios al completar su perfil, subir imágenes o guardar productos (`PERFIL_INCOMPLETO`, `RESPUESTA_INVALIDA`, `IMAGEN_DEMASIADO_GRANDE`, `IMAGEN_ANIMADA`, `LOGO_DEBE_SER_PNG`, `PRODUCTO_NOMBRE_INVALIDO`, etc.) están explicados para el cliente en la sección 10 del [manual del negocio](manual-negocio.md), y con su código en [`proyecto/api.md`](proyecto/api.md). Los de la propuesta del video (`TEXTO_MUY_LARGO`, `PALABRA_PROHIBIDA`, `PRECIO_MUY_LARGO`, `VIDEO_NO_EDITABLE`, `VIDEOS_DEL_DIA_AGOTADOS`, `IA_NO_DISPONIBLE`, etc.) están en la sección 12.10 del mismo manual, y los de la revisión del video (`SIN_REGENERACIONES`, `IA_NO_DISPONIBLE`, `VIDEO_NO_DISPONIBLE` y, desde el 2026-11-25, `CORRECCION_NO_DISPONIBLE` y `CORRECCIONES_MUY_LARGAS`), en la sección 13.10. Sirven para orientar a un cliente que pide ayuda.

---

## 22. Fuera del MVP y referencia de despliegue

### 22.1 Publicación en Instagram (fuera del MVP, fase 6)

*Desde el 2026-11-25 ([ADR 0026](proyecto/decisiones/0026-edicion-con-correcciones-y-mejoras-del-admin.md)), la publicación en Instagram queda **fuera del MVP** y **no existe en el código**:* el negocio no ve Instagram en Ajustes, **descarga su video MP4** y lo sube a Instagram él mismo. Si algún día se retoma (plan de desarrollo, sección 9):

- El negocio conectará su cuenta profesional de Instagram desde Ajustes y podrá **publicar ahora** o **programar** su video aprobado (RF-27 a RF-29).
- Los tokens de Instagram se guardarán cifrados y el administrador nunca los verá (RN-39).
- En el detalle del negocio, los videos podrán llegar a los estados **Programado** y **Publicado** (el panel ya sabe mostrarlos).

### 22.2 Despliegue en AWS (hecho en la fase 8 y borrado el 2026-11-28)

- **Qué se hizo:** en la fase 8 (PR #30, [ADR 0027](proyecto/decisiones/0027-despliegue-minimo-en-aws.md)) AutoReel se desplegó en AWS el 2026-11-25, en `https://autoreel.sapps.lat`, para la demostración del 2026-11-26. El backend servía el panel y la API detrás de un balanceador con HTTPS; la base de datos local y los archivos se copiaron a AWS, así que el administrador era el mismo de la PC.
- **Estado actual:** **todos los recursos de AWS se borraron el 2026-11-28** para no generar costos. Esa dirección ya no existe y hoy AutoReel solo se usa **en local** (sección 1.3).
- **Qué se conserva en el repositorio:** el perfil `aws` del backend (`application-aws.yml`) y la carpeta `deploy/`, solo como referencia para volver a desplegar. La guía completa está en [`proyecto/despliegue-aws.md`](proyecto/despliegue-aws.md).
- **Diferencias si se vuelve a desplegar:** las claves que pegues en Ajustes se guardan en **AWS Secrets Manager** en lugar del archivo `credenciales/secretos-del-panel.json` (sección 15.3), y FFmpeg 7.1 va dentro de la imagen Docker del backend (sección 19.4).

### 22.3 Otros pendientes

- **P-04:** precio de referencia del plan Lite (hoy "—").
- **P-02:** música con licencia comercial (hoy, tres pistas de relleno).
- Confirmar el precio por segundo de Veo 3.1 Lite en la página oficial de Google Cloud.
- Pantalla para que el administrador cambie su propia contraseña (hoy solo por la API, sección 1.2).
- Capturas de pantalla del panel para este manual.
