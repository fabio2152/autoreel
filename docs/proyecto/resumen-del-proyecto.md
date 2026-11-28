# Resumen del proyecto AutoReel

Este documento reúne en un solo lugar lo que hace falta para escribir el **informe del proyecto**. Cada sección resume un tema y enlaza al documento que tiene el detalle. Las secciones 21 a 34 son complementos para el informe: casos de uso, pantallas, trazabilidad, verificación, patrones, despliegue, riesgos, uso de IA, costos, validación, glosario y referencias. Las cifras se revisaron contra el código, las migraciones y el historial de git el **2026-11-28**.

> Para usar la aplicación, lee [el índice de la documentación](../README.md), [las funcionalidades](../funcionalidades.md) y los manuales ([negocio](../manual-negocio.md) y [administrador](../manual-administrador.md)). Para levantarla en una PC con Windows, sigue el [README del repositorio](../../README.md).

---

## 1. Datos del proyecto

| Dato | Valor |
|---|---|
| Nombre | **AutoReel** (nombre de trabajo; el nombre comercial y el dominio están pendientes, P-01) |
| Autor | Fabio Malpartida (Fabio Ezequiel Malpartida Lema) |
| Curso | Diseño de Software |
| Docente | Jaime Moshe Farfán Madariaga |
| Inicio | 2026-11-03 (primer commit, `83b292f`) |
| Demostración en AWS | 2026-11-26 |
| Presentación final | 2026-11-28 |
| Repositorio | https://github.com/fabio2152/autoreel |
| Tipo | MVP académico con intención comercial: convertirlo después en un negocio |

El docente propuso automatizar con IA el trabajo de una agencia de marketing. El equipo inicial incluía a Piero Anghelo Pittman Tolentino, que ya no participa: el proyecto lo desarrolló una sola persona ([contexto-vision.md](contexto-vision.md), sección 1).

## 2. Problema y oportunidad

Los negocios pequeños dependen de Instagram y del video corto (Reels) para vender, pero:

- no tienen presupuesto para una agencia ni para un community manager;
- no tienen tiempo ni conocimientos para grabar, editar, escribir textos y elegir música;
- las herramientas generales (CapCut, Canva, editores de video con IA) exigen saber qué pedir;
- la IA de video sin control produce manos deformes, caras raras, letras ilegibles y productos que cambian de forma.

El resultado es que publican poco, publican mal o no publican ([especificacion.md](especificacion.md), sección 1; [contexto-vision.md](contexto-vision.md), sección 2).

**La oportunidad:** los modelos de IA ya pueden animar una foto real con buena calidad, si se les da un guion controlado. Un sistema especializado en un solo tipo de negocio puede decidir casi todo por el usuario y entregarle un Reel listo con calidad de agencia.

- **Visión:** que cualquier negocio pequeño muestre sus productos con calidad de agencia.
- **Misión:** convertir las fotos de los productos en Reels listos para publicar, con IA controlada. El negocio completa el chat y aprueba la propuesta en menos de 2 minutos (RNF-01); el video queda listo unos minutos después, mientras la IA trabaja. (La misión original decía "listos en menos de 2 minutos": ver [contexto-vision.md](contexto-vision.md), sección 3.)

## 3. Objetivos

**Objetivo general.** Diseñar y construir una plataforma web que convierta las fotos de los productos de una pastelería en un Reel vertical de 15 segundos, con guion y animación generados por IA de forma controlada, listo para descargar y subir a Instagram.

**Objetivos específicos.**

1. Permitir que un administrador gestione negocios, planes, pagos manuales, integraciones de IA y costos sin programar.
2. Reunir la información del video del día con un chat de preguntas fijas, sin IA, que el negocio complete en menos de 2 minutos (RNF-01).
3. Generar un guion con un modelo de lenguaje que vea la foto del producto y respete reglas del nicho (movimientos permitidos, palabras prohibidas, longitudes).
4. Animar la foto real del producto con un modelo de video, sin personas, manos ni texto generados por IA (RNF-02).
5. Componer el video final con FFmpeg: textos, logo, precio, música y cierre los pone el sistema, no la IA.
6. Dejar los proveedores externos detrás de interfaces para poder cambiarlos sin tocar el resto (RNF-07).
7. Registrar el costo de cada llamada a la IA (RNF-08) y mostrarlo al administrador.
8. Desplegar la plataforma en AWS para la demostración, con las credenciales fuera del código.

## 4. Público y propuesta de valor

**Público del MVP:** pastelerías y negocios de postres independientes, sobre todo en Lima. Se compararon 8 rubros y ganaron las pastelerías por cuatro razones: el producto es muy visual y no necesita personas, el contenido se comparte solo (antojo, cumpleaños), los movimientos de cámara son simples y seguros, y hay muchos negocios en el Perú ([contexto-vision.md](contexto-vision.md), sección 5). Después vendrían cafeterías, otros negocios de comida y florerías.

**Actores** ([especificacion.md](especificacion.md), sección 4):

- el **administrador** de la plataforma, que vende el servicio y da de alta a cada negocio;
- el **usuario del negocio** (exactamente un usuario por negocio);
- los **servicios externos:** Google (Gemini en AI Studio y Veo en Google Cloud). AWS se usó solo en el despliegue de la demostración, hoy retirado (sección 16).

**Propuesta de valor:** "Tu Reel del día, sin saber de marketing": el negocio dedica unos dos minutos (chat y aprobación) y recibe el video listo para descargar unos minutos después. Se diferencia de las herramientas generales por:

- cero curva de aprendizaje: el sistema decide casi todo;
- especialización en un nicho (preguntas, vocabulario y movimientos de pastelería);
- calidad controlada: la IA parte de la foto real y no inventa el producto;
- todo en un lugar: guion, animación, textos, música y cierre.

**Principios del producto** ([contexto-vision.md](contexto-vision.md), sección 4): especialización por nicho; la IA no inventa el producto; la IA solo hace lo que hace bien (textos, logo, precio y música los pone el sistema); el sistema decide casi todo; proveedores intercambiables; crecer desbloqueando, no rehaciendo.

**Modelo de negocio** ([especificacion.md](especificacion.md), secciones 3 y 15): suscripción mensual por plan con **venta asistida** (el administrador crea cada negocio y registra los pagos a mano; no hay pagos en línea). El plan del MVP es **Lite**: 1 video por día y 3 regeneraciones de plano por video. El precio sugerido, US$ 49 a 59 al mes, está por validar (P-04). Los planes Pro y Premium son futuros.

## 5. Alcance del MVP y fuera de alcance

**Dentro del MVP (implementado):**

- **Administrador:** negocios (crear con contraseña temporal, reiniciarla, suspender y reactivar, cambiar plan), pagos manuales con comprobante opcional, notificaciones de pago en la campana, planes, integraciones de IA con sus claves pegadas en Ajustes, beneficios temporales por usos, costos por negocio con gráfico diario y **entrar como el negocio**.
- **Negocio:** primer ingreso con cambio de contraseña obligatorio, onboarding de 3 pasos, perfil, catálogo (una foto por producto), chat del video del día, guion con IA, storyboard editable con correcciones, generación de clips con IA y composición con FFmpeg, revisión, regeneración de un plano (3 por video), aprobación, **descarga del MP4**, historial "Mis videos" y "¿Olvidaste tu contraseña?", que avisa al administrador.

**Fuera del MVP** ([especificacion.md](especificacion.md), sección 21):

- **Publicación en Instagram** (RF-27 a RF-29, fase 6). Se decidió el 2026-11-25 (ADR 0026): el negocio descarga el MP4 y lo sube él mismo. La investigación de la API de Meta quedó en [plan-de-desarrollo.md](plan-de-desarrollo.md), sección 9.1.
- **Temporadas y fechas especiales** (RF-31, ADR 0013). Los productos quedan como "Todo el año" para retomarlo después.
- Facebook, voz en off, personas en el video, opciones de producción personalizables, otros nichos, métricas de publicaciones, app móvil, registro público, pagos en línea y correos automáticos.
- Detección de rostros con Amazon Rekognition (RN-15, fase 9 opcional).

**Pendientes sin definir** ([especificacion.md](especificacion.md), sección 22): P-01 nombre y dominio; P-02 música con licencia (hoy hay 3 pistas **de relleno**: `casero.m4a`, `elegante.m4a` y `divertido.m4a`); P-03 app en Meta; P-04 precio del plan Lite; P-05 tipografías (hoy Nunito, Playfair Display y Fredoka, con licencia OFL).

## 6. Funcionalidades

El detalle, pantalla por pantalla, está en [funcionalidades.md](../funcionalidades.md). En resumen:

| Área | Qué permite |
|---|---|
| Acceso | Iniciar sesión, crear la contraseña propia en el primer ingreso, cambiarla, pedir una nueva al administrador. |
| Onboarding y perfil | Datos del negocio en 3 pasos (estilo, logo, especialidad, público, ubicación, canales de pedido, horario, lo que lo distingue y palabras prohibidas), editables en Ajustes. |
| Catálogo | Productos con nombre, descripción y una foto; editar y archivar. |
| Chat del video del día | 5 preguntas fijas: tipo de video, producto, frase, precio o promoción y algo extra. |
| Storyboard | La idea del video, las tomas y el cierre; editar textos y escribir correcciones por toma. |
| Generación y revisión | Clips con IA, composición, ver el video, regenerar un plano, aprobar y descargar el MP4. |
| Mis videos | Historial con el estado de cada video. |
| Panel del administrador | Negocios, pagos, notificaciones, planes, integraciones de IA, beneficios, costos y entrar como el negocio. |

## 7. Requisitos clave

La especificación define **RF-01 a RF-34**, **RN-01 a RN-58**, **RNF-01 a RNF-09** y los casos de verificación **V01 a V41** ([especificacion.md](especificacion.md), secciones 5, 10 y 17).

**Requisitos funcionales**

| Grupo | Ids | Ejemplos |
|---|---|---|
| Administración | RF-01 a RF-12 | Lista de negocios con estado de pago (RF-02); crear negocio con contraseña temporal que se muestra una vez (RF-03); reiniciar contraseña (RF-04); suspender (RF-06); costos (RF-07); registrar pagos, la fecha avanza un mes (RF-08); notificaciones de pago (RF-09); planes sin programar (RF-10); integraciones de IA con "Probar conexión" (RF-11); beneficio temporal de 1 a 30 usos (RF-12). |
| Acceso | RF-13 a RF-15 | Contraseña propia obligatoria; cambio de contraseña y "¿Olvidaste tu contraseña?". |
| Perfil y catálogo | RF-16 a RF-18 | Onboarding, edición del perfil, catálogo con una foto por producto. |
| Video | RF-19 a RF-26 | Chat de preguntas fijas, storyboard, correcciones, generación, revisión, regeneración, descarga e historial. |
| Publicación | RF-27 a RF-30 | **Fuera del MVP** (Instagram y Facebook). |
| Futuro | RF-31 a RF-34 | Calendario de fechas, opciones de producción, nuevos nichos, pagos en línea. |

**Reglas de negocio destacadas**

- RN-02: contraseña temporal de 12 caracteres, se muestra una vez y vence a las 48 horas.
- RN-08: sesión de 8 horas; tras 5 intentos fallidos, bloqueo de 15 minutos.
- RN-17: los mensajes enviados con menos de 4 segundos de diferencia se agrupan.
- RN-26: generar un video consume el video del día al aprobar el storyboard, es decir, al pulsar **Crear mi video** (día calendario de Lima).
- RN-27: si el video falla por el sistema, se devuelve el video del día.
- RN-28: 3 regeneraciones de plano por video en el plan Lite.
- RN-31: el video final dura exactamente 15 segundos.
- RN-32: cada llamada a la IA registra su costo.
- RN-46 y RN-47: todo plan tiene un modelo de texto y uno de video, activos.
- RN-50 a RN-53: plan efectivo con beneficios por usos.
- RN-55: las credenciales nunca se guardan en la base de datos; el modelo solo guarda el nombre del secreto.
- RN-56: un modelo nuevo de un proveedor ya integrado se agrega desde el panel, sin programar.
- RN-58: el administrador puede entrar como un negocio.

**Requisitos no funcionales**

| Id | Requisito |
|---|---|
| RNF-01 | Del chat a la aprobación del storyboard, menos de 2 minutos. |
| RNF-02 | Ningún video muestra personas, manos ni texto generados por IA. |
| RNF-03 | Móvil primero en la interfaz del negocio. |
| RNF-04 | Contraseñas con BCrypt, JWT en cookie `HttpOnly` y `Secure`, permisos verificados en el backend. |
| RNF-05 | Ningún negocio ve ni modifica datos de otro. |
| RNF-06 | Datos personales según la Ley 29733. |
| RNF-07 | Cambiar de proveedor solo requiere un adaptador nuevo. |
| RNF-08 | Cada llamada a la IA registra su costo estimado. |
| RNF-09 | Si la IA falla, no se pierde el video del día ni se cobran regeneraciones fallidas. |

## 8. Arquitectura

**Estilo:** API REST en Spring Boot con una SPA en React (ADR 0001), organizada como **monolito modular** (ADR 0002): una sola aplicación desplegable, dividida en módulos de negocio con límites claros. El detalle está en [arquitectura.md](arquitectura.md).

**Módulos** (paquete `com.autoreel`, con su número de archivos `.java`):

| Módulo | Archivos | Responsabilidad |
|---|---|---|
| `auth` | 13 | Inicio de sesión, JWT en cookie, contraseñas, bloqueo. |
| `admin` | 9 | Gestión de negocios por el administrador. |
| `negocio` | 8 | Negocio y perfil (onboarding). |
| `catalogo` | 9 | Productos y su foto. |
| `chat` | 12 | Conversación de preguntas fijas y agrupación de mensajes. |
| `video` | 37 | Video, planos, guion, storyboard, procesadores en segundo plano y composición. |
| `ia` | 21 | Adaptadores de Gemini, Gemini Omni y Veo; fábrica de proveedores; secretos. |
| `nicho` | 15 | Lectura del paquete de nicho Pastelería. |
| `facturacion` | 28 | Planes, suscripciones, pagos, notificaciones, beneficios e integraciones. |
| `costos` | 7 | Registro y consulta de costos de IA. |
| `almacenamiento` | 10 | Archivos en S3 (SeaweedFS en local) con URLs firmadas. |
| `compartido` | 18 | Errores, reloj de Lima, seguridad y utilidades comunes. |

**Capas:** cada módulo se divide en `api` (controladores REST), `aplicacion` (casos de uso y tareas), `dominio` (entidades, reglas e interfaces) e `infraestructura` (adaptadores a la base de datos y a servicios externos). Las respuestas de error tienen siempre la forma `{"codigo": "...", "mensaje": "..."}` en español.

**Proveedores detrás de interfaces (puertos y adaptadores):** `Guionista` (texto), `GeneradorDeClips` (video), `ComponedorDeVideo` (FFmpeg), `AlmacenDeArchivos` (S3), `ProveedorDeSecretos` y `AlmacenDeSecretos` (credenciales) y `AvisoDeIntegracion`. La `FabricaDeProveedores` elige el adaptador según la fila de la tabla `modelo_ia` (`GEMINI`, `GEMINI_CLOUD`, `GEMINI_OMNI` o `VEO`). Así se cambia de modelo desde el panel sin programar.

**Otros patrones:**

- **Tareas en la base de datos, sin colas** (ADR 0004 y 0014): procesadores con `@Scheduled` que reclaman trabajo en PostgreSQL. El de guiones corre cada 3 s; el de clips y el de composición, cada 10 s; usan un pool de 3 hilos. Una tarea diaria a las 00:10 (hora de Lima) calcula el estado de pago.
- **Subida directa al bucket** con URL firmada, verificación de la imagen y copia a la clave definitiva (ADR 0010).
- **Paquete de nicho en archivos** (ADR 0011): `onboarding.json`, `chat.json`, `plantilla.json`, `movimientos.json`, `vocabulario.json`, `musica.json`, `temporadas.json`, `guion.md` y `correccion-toma.md` (702 líneas en total), más la música y las fuentes.
- **Reloj único** con la zona `America/Lima`.

**Diagrama de componentes**

```mermaid
flowchart LR
    subgraph navegador["Navegador"]
        SPA["Frontend React + Vite<br/>panel del admin y app del negocio"]
    end

    subgraph backend["Backend Spring Boot 4 (monolito modular)"]
        API["Controladores REST<br/>/api/auth · /api/admin · /api/perfil<br/>/api/productos · /api/chat · /api/videos"]
        MOD["Módulos: auth, admin, negocio, catalogo,<br/>chat, video, facturacion, costos, nicho"]
        TAREAS["Tareas @Scheduled<br/>guiones · clips · composición · pagos"]
        PUERTOS["Interfaces: Guionista, GeneradorDeClips,<br/>ComponedorDeVideo, AlmacenDeArchivos,<br/>ProveedorDeSecretos"]
        NICHO["Paquete de nicho Pastelería<br/>JSON + Markdown + música + fuentes"]
        API --> MOD
        MOD --> PUERTOS
        TAREAS --> PUERTOS
        MOD --> NICHO
    end

    SPA -->|"JSON, cookie de sesión + CSRF"| API
    SPA -.->|"PUT/GET con URL firmada"| S3
    MOD --> DB[("PostgreSQL 17<br/>Flyway V1–V19")]
    PUERTOS --> GEM["Google Gemini<br/>(guion)"]
    PUERTOS --> VEO["Google Veo 3.1 / Gemini Omni Flash<br/>(clips)"]
    PUERTOS --> FF["FFmpeg<br/>(composición)"]
    PUERTOS --> S3[("S3 / SeaweedFS<br/>fotos, clips, videos")]
    PUERTOS --> SEC["Secretos<br/>.env y archivo del panel en local,<br/>Secrets Manager en AWS"]
```

**Flujo de generación de un video**

```mermaid
sequenceDiagram
    actor N as Negocio
    participant F as Frontend
    participant B as Backend
    participant G as Gemini
    participant V as Veo
    participant X as FFmpeg

    N->>F: Responde las 5 preguntas del chat
    F->>B: Conversación completa
    B->>B: Crea el video en GUION_PENDIENTE
    B->>G: Procesador de guiones: foto + respuestas + perfil + reglas del nicho
    G-->>B: Guion (tomas en inglés para Veo, textos en español, cierre)
    B->>B: Valida el guion (reintenta si no cumple) → STORYBOARD
    N->>F: Revisa el storyboard, edita textos y correcciones, aprueba
    F->>B: Aprobar (consume el video del día) → GENERANDO
    B->>V: Procesador de clips: un clip de 8 s por toma, desde la foto
    V-->>B: Clips (hasta 2 intentos por plano)
    B->>X: Procesador de composición → COMPONIENDO
    X-->>B: MP4 1080×1920, 15 s, textos, logo, cierre y música
    B->>B: LISTO
    N->>F: Ve el video, regenera un plano (hasta 3) o aprueba
    F->>B: Aprobar → APROBADO
    N->>F: Descarga el MP4 y lo sube a Instagram por su cuenta
```

Los estados del video están en el enum `EstadoVideo`: `GUION_PENDIENTE`, `STORYBOARD`, `GENERANDO`, `COMPONIENDO`, `LISTO`, `APROBADO`, `ERROR` y `DESCARTADO`. `PROGRAMADO` y `PUBLICADO` existen para la publicación en Instagram, que quedó fuera del MVP.

## 9. Tecnologías y por qué

| Capa | Tecnología | Versión | Por qué |
|---|---|---|---|
| Backend | Java | 21 | Versión LTS, records y buen soporte en Spring. |
| Backend | Spring Boot | 4.1.2 | La línea 3.x salió del soporte libre (ADR 0006). Web MVC, Security, Data JPA, Validation, Actuator. |
| Seguridad | Spring Security + JWT HS256 (Nimbus, `spring-security-oauth2-jose`) | — | Sesión sin estado en una cookie, con filtro propio (ADR 0007). |
| Base de datos | PostgreSQL | 17 | Relacional, con `jsonb` para guiones y parámetros de modelos. |
| Migraciones | Flyway | — | Esquema versionado; Hibernate solo valida (`ddl-auto: validate`). |
| Archivos | AWS SDK v2 (S3) + SeaweedFS en local | SeaweedFS 4.48 | El mismo código habla con S3 en AWS y con SeaweedFS en la PC (ADR 0009). |
| Secretos | AWS Secrets Manager | — | Credenciales fuera del código y de la base de datos (ADR 0005). |
| Imágenes | TwelveMonkeys ImageIO | — | Leer WebP y JPEG para verificar las fotos. |
| Video | FFmpeg | instalado en la PC (winget) o en la imagen Docker | Composición fiable como proceso externo (ADR 0016). |
| Documentación de la API | springdoc-openapi | — | Swagger solo en el perfil `dev`. |
| Frontend | React | 19.3.1 | SPA con componentes. |
| Frontend | React Router / TanStack Query | 8.5.1 / 5.105.3 | Rutas y caché de datos del servidor. |
| Frontend | TypeScript / Vite | 7.0.2 / 8.3.5 | Tipos y compilación rápida; proxy `/api` en desarrollo. |
| Frontend | Tailwind CSS | 4.3.4 | Estilos rápidos y móvil primero. |
| Calidad | oxlint | 1.91.0 | Lint del frontend (`npm run lint`, sin advertencias). |
| Pruebas | JUnit, MockMvc, Testcontainers | — | Pruebas de integración contra PostgreSQL real. |
| Entorno local | Docker Compose | — | `postgres:17-alpine` y `chrislusf/seaweedfs:4.48`. |
| IA | Google Gemini y Veo 3.1 | — | Ver la sección 10. |
| Nube | AWS (EC2, ALB, RDS, S3, Secrets Manager, IAM) | — | Ver la sección 16. |

El frontend requiere Node 24 o superior (`frontend/package.json`).

## 10. Inteligencia artificial

**Dos modelos, cada uno en lo que hace bien** (ADR 0003): un modelo de **texto** escribe el guion y un modelo de **video** anima la foto real del producto. La IA nunca genera personas, manos ni texto en la imagen: los textos, el logo, el precio, la música y el cierre los pone FFmpeg.

**Qué hace cada modelo**

- **Gemini (texto)** ve la foto del producto, las respuestas del chat y el perfil, y escribe el guion: la idea del video, cada toma en inglés para Veo y en español para el storyboard, los textos en pantalla, el cierre y la descripción de la publicación con hashtags. También reescribe una toma cuando el negocio escribe correcciones (ADR 0021, 0022 y 0026).
- **Veo 3.1 (video)** anima la foto: un clip por toma, en 720p y 9:16, sin audio. Las correcciones del negocio se suman a los "negativos" que se le envían (migraciones Flyway V14 y V19; no confundir con los casos de verificación V14 y V19).

**Prompts del paquete de nicho** (en `backend/src/main/resources/nichos/pasteleria/`):

- `guion.md`: instrucciones para Gemini (reglas del guion, tono publicitario, cierre).
- `correccion-toma.md`: instrucciones para reescribir una toma con las correcciones.
- `plantilla.json`: estructuras (Rápida, Clásica, Historia, Plano único, Plano extendido) y el modo de tomas.
- `movimientos.json` y `vocabulario.json`: movimientos permitidos y palabras prohibidas.

Desde el ADR 0025 hay **un solo modo**: "Historia con ambiente y movimiento", con **2 tomas de 6 s y un cierre de 3 s**. En cada toma la cámara revela el producto en un lugar creíble y el producto hace un solo movimiento: no gira sobre sí mismo y, si sube o se traslada, lo lleva una pala para tortas, nunca manos.

**Cómo se controla la calidad:** el guion pasa por un validador (estructura, longitudes, movimientos, palabras prohibidas) y se reintenta si no cumple. Cada clip salta su primer segundo (`recorteInicialSegundos` = 1,0, migración V13), porque Veo empieza con la foto casi quieta: por eso cada toma de 6 s pide un clip de 8 s.

**Sin respaldo sin IA** (ADR 0020 y 0021): si un clip falla dos veces, el video pasa a ERROR y se devuelve el video del día. Si el guion falla, se reintenta solo durante unos minutos; "Reintentar" no gasta el video del día.

**Modelos registrados** (tabla `modelo_ia`, sembrada por las migraciones V2, V7 y V11):

| Modelo | Identificador | Adaptador | Costo de referencia (US$) | Secreto |
|---|---|---|---|---|
| Gemini (AI Studio) | `gemini-3.8-flash` | `GEMINI` | 0,01 por solicitud | `autoreel/gemini` |
| Gemini (Google Cloud) | `gemini-3.8-flash` | `GEMINI_CLOUD` | 0,01 por solicitud | `autoreel/google-cloud` (inactivo) |
| Gemini Omni Flash | `gemini-omni-1.2-flash` | `GEMINI_OMNI` | 0,07 por segundo | `autoreel/gemini` |
| Veo 3.1 Lite | `veo-3.1-lite-generate-001` | `VEO` | 0,05 por segundo | `autoreel/google-cloud` |
| Veo 3.1 Fast | `veo-3.1-fast-generate-001` | `VEO` | 0,10 por segundo | `autoreel/google-cloud` |
| Veo 3.1 | `veo-3.1-generate-001` | `VEO` | 0,40 por segundo | `autoreel/google-cloud` |

**Evolución de los proveedores:**

1. Fase 5: Veo 3.1 Lite en Google Cloud (Vertex AI), porque los Veo *preview* de la API de Gemini se cerraron (ADR 0015).
2. 2026-11-05: dos caminos de Google (ADR 0017). AI Studio activo (Gemini y Gemini Omni Flash) y Google Cloud listo.
3. 2026-11-25 (migración V11): el plan Lite vuelve a **Veo 3.1 Lite en Google Cloud** y se agregan Veo 3.1 Fast y Veo 3.1. Gemini Omni Flash queda activo pero sin plan.
4. Para la demostración, el plan Lite se cambió a **Veo 3.1 Fast desde el panel** (cambio de datos, sin migración).

Una base nueva queda con el plan Lite en Veo 3.1 Lite. Para generar clips en local hace falta una credencial de Google Cloud, o cambiar en Ajustes → Planes el modelo de video a Gemini Omni Flash, que funciona con la clave de AI Studio (ver el [README](../../README.md)).

**Costo por video (modo actual: 2 clips de 8 s = 16 s de video)**

| Modelo de video | Clips | Total con el guion (~US$ 0,01) |
|---|---|---|
| Veo 3.1 Lite | 16 × 0,05 = US$ 0,80 | **~US$ 0,81** |
| Veo 3.1 Fast (usado en la demostración) | 16 × 0,10 = US$ 1,60 | **~US$ 1,61** |
| Veo 3.1 | 16 × 0,40 = US$ 6,40 | ~US$ 6,41 |

- Cada corrección aplicada cuesta ~US$ 0,01 más (concepto `GUION`), y cada regeneración vuelve a pedir el clip de esa toma.
- Los costos son de referencia (conservadores, con audio) y se ajustan desde el panel con la factura real.
- La cifra histórica de la especificación, ~US$ 0,60 por video, corresponde al diseño original de 3 clips de 4 s con Veo 3.1 Lite y ya no refleja el modo actual.
- Cada llamada queda en la tabla `registro_costo` (conceptos `GUION`, `CLIP` y `PRUEBA`) y el administrador la ve en **Costos** (RN-32).

## 11. Modelo de datos

La base se versiona con **19 migraciones Flyway** (V1 a V19, 570 líneas de SQL) y tiene **18 tablas**. El diagrama entidad-relación y el detalle de columnas están en [modelo-de-datos.md](modelo-de-datos.md).

| Migración | Tablas | Para qué |
|---|---|---|
| V1 | `negocio`, `usuario` | Negocios y su único usuario; el administrador. |
| V2 | `modelo_ia`, `plan`, `suscripcion` | Modelos de IA, planes y la suscripción de cada negocio. |
| V3 | `perfil_negocio`, `producto`, `foto_producto` | Perfil del onboarding y catálogo. |
| V4 | `conversacion`, `mensaje_chat` | Chat del video del día. |
| V5 | `video`, `plano`, `registro_costo` | Video, sus planos (tomas y cierre) y costos de IA. |
| V6 | `pista_musical`, `consumo_diario` | Música y videos usados por día. |
| V8 | `pago`, `beneficio_temporal`, `notificacion_admin` | Facturación, beneficios y campana del administrador. |

Las demás migraciones solo cambian o siembran datos: V7 proveedores de Google, V9 frase del cierre, V10 guion flexible, V11 modelos Veo, V12 modos de tomas, V13 recorte inicial, V14 correcciones, V15 una foto por producto, V16 beneficios por usos, V17 comprobante de pago, V18 solicitud de contraseña y V19 negativos de correcciones.

## 12. Seguridad

- **Sesión con JWT en una cookie `HttpOnly`** (`autoreel_sesion`, `SameSite=Lax`, `Secure` fuera de desarrollo), firmada con HS256 y con duración de 8 horas (ADR 0007). El token no queda al alcance de JavaScript.
- **CSRF** para la SPA: cookie `XSRF-TOKEN` y cabecera `X-XSRF-TOKEN`.
- **Contraseñas con BCrypt.** Contraseña temporal de 12 caracteres que vence a las 48 h; la nueva debe tener al menos 8 caracteres con una letra y un número. Bloqueo de 15 minutos tras 5 intentos fallidos. Reiniciar la contraseña invalida las sesiones abiertas.
- **Roles `ADMIN` y `NEGOCIO`**, verificados en el backend. Cada consulta filtra por el negocio de la sesión (aislamiento, RNF-05, caso V08). El administrador puede entrar como un negocio con un aviso fijo, pero no puede cambiarle la contraseña (RN-58).
- **Secretos fuera del código y de la base de datos** (ADR 0005, 0018; RN-55): la tabla `modelo_ia` solo guarda el nombre del secreto. En local, las claves vienen del `.env` o del archivo `credenciales/secretos-del-panel.json` (ignorado por git), donde se guardan las claves pegadas en Ajustes. En AWS venían de Secrets Manager. Solo se versiona `.env.example` con valores de ejemplo.
- **Archivos privados:** el bucket no es público; el navegador sube y lee con URLs firmadas de corta duración.
- **Errores sin detalles internos:** sin trazas ni mensajes técnicos en las respuestas; solo `{"codigo","mensaje"}`.
- **Actuator** expone solo `health`, y Swagger solo existe en el perfil `dev`.

## 13. Metodología y fases

- **Desarrollo por fases**, en el orden de la sección 19 de la especificación, sin TDD: las pruebas se escriben después del código y cubren la lógica crítica.
- **Una rama por fase o mejora**, integrada a `main` con un pull request. Commits por funcionalidad (`feat: ...`, `docs: ...`).
- Al cerrar cada fase: casos de verificación revisados, `CHANGELOG.md` y `docs/` al día, y en local `mvnw verify`, `npm run lint` y `npm run build` (sin CI en GitHub Actions desde el ADR 0023).
- Desarrollo asistido con Claude Code, siguiendo las reglas del proyecto y la especificación.
- **86 commits** en `main` entre el 2026-11-03 y el 2026-11-26 (conteo del 2026-11-28, antes de integrar la rama de la documentación final).

| Fase o mejora | Rama / PR | Fecha | Resultado |
|---|---|---|---|
| Fase 1: base, autenticación, panel del admin | `fase-1-base` / #1 | 2026-11-04 | Completa |
| Fase 2: onboarding, perfil, fotos y catálogo | `fase-2-negocio` / #2 | 2026-11-04 | Completa |
| Fase 3: chat del video del día | `fase-3-chat` / #3 | 2026-11-04 | Completa |
| Fase 4: guion con IA y storyboard | `fase-4-guion` / #4 | 2026-11-04 | Completa |
| Fase 5: generación del video | `fase-5-generacion` / #5 | 2026-11-04 | Completa |
| Proveedores de Google | #7 | 2026-11-05 | AI Studio y Google Cloud |
| Fase 7: facturación, integraciones, entrar como el negocio | `fase-7-facturacion` / #8 | 2026-11-06 | Completa (adelantada a la 6) |
| Ajustes del flujo del negocio y documentación | #9, #10, #11 | 2026-11-06 | `docs/` pasa al repositorio |
| Calidad del video y mejoras | #12 a #16 | 2026-11-12 y 2026-11-14 | Reintentar, calidad, Veo con clave de API, texto legible |
| Guion flexible y modos de tomas | #17 a #28 | 2026-11-25 | Un solo modo, recorte inicial, producto sin girar, pala |
| Edición con correcciones y mejoras del admin | #29 | 2026-11-25 | Correcciones, una foto, beneficios por usos, comprobantes |
| Fase 8: despliegue en AWS | `fase-8-despliegue` / #30 | 2026-11-25 | Completa; demostración el 2026-11-26 |
| Documentación de la fase 8 | #31 | 2026-11-26 | Completa |
| Fase 6: publicación en Instagram | `fase-6-publicacion` | — | **Fuera del MVP** (ADR 0026) |
| Fase 9: opcional (Rekognition) | — | — | Pendiente |

El plan completo y su estado están en [plan-de-desarrollo.md](plan-de-desarrollo.md); los planes detallados de las fases 2 a 5, en `plan-fase-2.md` a `plan-fase-5.md`.

## 14. Decisiones de arquitectura

Las 27 decisiones están en [decisiones/](decisiones/README.md), una por archivo.

| ADR | Fecha | Decisión |
|---|---|---|
| 0001 | 2026-11-03 | API REST en Spring Boot y frontend en React. |
| 0002 | 2026-11-03 | Monolito modular. |
| 0003 | 2026-11-03 | Dos modelos de IA (texto y video) con plantilla fija. |
| 0004 | 2026-11-03 | Tareas en segundo plano en la base de datos, sin colas. |
| 0005 | 2026-11-03 | Credenciales en variables de entorno y Secrets Manager. |
| 0006 | 2026-11-03 | Spring Boot 4. |
| 0007 | 2026-11-03 | JWT en cookie `HttpOnly`, CSRF para la SPA y filtro propio. |
| 0008 | 2026-11-03 | Documentación local (desde el 2026-11-06, `docs/` se versiona). |
| 0009 | 2026-11-04 | SeaweedFS como S3 local. |
| 0010 | 2026-11-04 | Subida directa con URL firmada y verificación. |
| 0011 | 2026-11-04 | Contenido del nicho en JSON. |
| 0012 | 2026-11-04 | Agrupación de mensajes en el backend (4 s). |
| 0013 | 2026-11-04 | Sin temporadas ni fechas especiales en el MVP. |
| 0014 | 2026-11-04 | Un solo procesador de guiones, con reclamo en la base de datos. |
| 0015 | 2026-11-04 | Veo en Google Cloud (Vertex AI). |
| 0016 | 2026-11-04 | Composición con FFmpeg como proceso externo. |
| 0017 | 2026-11-05 | Dos caminos de Google: AI Studio y Google Cloud. |
| 0018 | 2026-11-06 | Claves pegadas en Ajustes, fuera de la base de datos. |
| 0019 | 2026-11-06 | El administrador puede entrar como un negocio. |
| 0020 | 2026-11-06 | Sin respaldo sin IA para los clips. |
| 0021 | 2026-11-12 | Calidad del video: guion publicitario, cierre de la IA, cámara 3D, fundidos, sin guion de respaldo. |
| 0022 | 2026-11-25 | Guion flexible: la IA ve las fotos y elige la estructura. |
| 0023 | 2026-11-25 | Sin CI en GitHub Actions; se verifica en local. |
| 0024 | 2026-11-25 | Modos de tomas en el chat (reemplazada por la 0025). |
| 0025 | 2026-11-25 | Un solo modo: historia con ambiente y producto en movimiento. |
| 0026 | 2026-11-25 | Correcciones, una foto por producto, beneficios por usos, comprobantes, solicitud de contraseña e Instagram fuera del MVP. |
| 0027 | 2026-11-25 | Despliegue mínimo en AWS: EC2 con Docker, ALB, RDS, S3 y Secrets Manager. |

## 15. Pruebas y calidad

- **28 clases de prueba** en `backend/src/test` más 9 clases de apoyo (servidores simulados de Gemini, Omni y Veo, almacén en memoria, reloj ajustable, configuración de Testcontainers, etc.): 37 archivos y 6.402 líneas.
- **204 métodos `@Test` y 17 `@ParameterizedTest`.** La última ejecución, del **2026-11-28** (`.\mvnw.cmd verify` desde `backend/`, sobre la rama de la documentación final), corrió **290 pruebas en 28 clases, con 0 fallas, 0 errores y 0 omitidas**. El mismo día, `npm run lint` y `npm run build` terminaron sin errores ni advertencias.
- **Tipos de prueba:**
  - **Integración** (8 clases, PostgreSQL real con Testcontainers y MockMvc): autenticación, gestión de negocios, catálogo y perfil, chat, video, generación, facturación y frontend servido por el backend.
  - **Infraestructura real:** `S3AlmacenTest` contra SeaweedFS y `FfmpegComponedorTest` con FFmpeg y ffprobe reales.
  - **Unitarias y de adaptadores:** validador del guion (33 casos), paquete Pastelería (26), Veo (15), Gemini, Omni, verificador de imágenes, reglas de contraseña, cálculo del estado y la fecha de pago, agrupador de mensajes, secretos de AWS, entre otras.
- **Qué cubren:** el validador del guion, la agrupación de mensajes y la detección de preguntas, los estados del video, el consumo diario y las regeneraciones, la fecha de pago y las notificaciones, el plan efectivo con beneficios, las reglas de contraseña y el aislamiento entre negocios (V08).
- **Casos de verificación:** V01 a V41 de la especificación, salvo los de Instagram (V28 a V31) y el de temporadas (V13), que quedaron fuera del MVP. El detalle caso por caso está en la sección 24.
- Las pruebas **no usan claves de IA reales** (los proveedores se simulan), pero sí necesitan Docker y FFmpeg.
- **Frontend:** sin pruebas automatizadas; se verifica con `npm run lint` (oxlint sin advertencias) y `npm run build` (TypeScript + Vite).
- **Evolución del total de pruebas:** 45 (fase 1), 93, 125, 193, 220, 234, 251, 268 y 290 ([CHANGELOG.md](../../CHANGELOG.md)).

## 16. Despliegue en AWS

Para la demostración del 2026-11-26 se hizo un **despliegue mínimo** en `us-east-1` (ADR 0027). La guía paso a paso está en [despliegue-aws.md](despliegue-aws.md).

| Servicio | Configuración | Por qué |
|---|---|---|
| EC2 | Una `t3.medium` con Ubuntu 24.04 y Docker; un solo contenedor con backend, frontend compilado y FFmpeg | Lo más simple para correr el monolito y FFmpeg juntos. |
| Application Load Balancer | HTTPS con certificado de ACM; 80 redirige a 443 | HTTPS sin configurar un proxy en la instancia. Un solo origen: la cookie y el CSRF funcionan sin CORS en la API. |
| RDS | PostgreSQL 17 `db.t4g.micro`, privada | Base de datos administrada, la misma versión que en local. |
| S3 | Bucket privado con URLs firmadas | Fotos, logos, comprobantes, clips, música y videos. |
| Secrets Manager | `autoreel/app`, `autoreel/gemini` y `autoreel/google-cloud` | Credenciales fuera del código, de la base de datos y del disco. |
| IAM | Rol con perfil de instancia | Acceso a S3 y Secrets Manager sin claves en el servidor. |
| DNS | Namecheap (CNAME hacia el balanceador) | El dominio ya estaba ahí; no se usó Route 53. |

- **Lo que no se usó:** CloudFront, ECR (la imagen viajaba por `scp` con `deploy/publicar.sh`), NAT, CloudWatch Logs, Route 53 y Rekognition.
- **Costo estimado:** ~US$ 0,10 por hora (ALB ~0,03, EC2 0,042, RDS 0,016, IPv4 públicas 0,015). Unas horas de demostración cuestan menos de US$ 1; encendido un mes completo, unos US$ 75 a 80. Los costos de Google son aparte.
- **Retiro:** el **2026-11-28**, después de la presentación, se borraron todos los recursos de AWS para no generar costos. La dirección de la demostración ya no existe.
- **Se conservan como referencia** para volver a desplegar: `backend/Dockerfile`, `.dockerignore`, `application-aws.yml`, las clases `SecretosDeAws`, `SecretosDeArranque` y `ConfiguracionFrontend`, y la carpeta `deploy/` (`preparar-servidor.sh`, `docker-compose.yml`, `autoreel.env.example` y `publicar.sh`).
- Hoy la forma de probar AutoReel es **en local**, siguiendo el [README](../../README.md).

## 17. Resultados y métricas

**Resultados**

- MVP funcional de punta a punta: del alta del negocio por el administrador a la descarga de un Reel de 15 s generado con IA.
- Video final: MP4 vertical de 1080×1920, 30 fps, H.264 y AAC, **15 s exactos**, con fundidos de 0,3 s, textos en el tercio inferior, cierre con logo, precio o frase, llamado, ubicación, WhatsApp y web, y música.
- Demostración en AWS el 2026-11-26 y presentación aprobada por el docente el 2026-11-28.
- Costo de IA por video de ~US$ 0,81 (Veo 3.1 Lite) a ~US$ 1,61 (Veo 3.1 Fast), registrado y visible por negocio.
- Cambiar de modelo o crear un plan se hace desde el panel, sin programar (RN-56).

**Métricas del código** (conteo del 2026-11-28)

| Parte | Archivos | Líneas |
|---|---|---|
| Backend Java, código principal | 188 | 15.992 |
| Backend Java, pruebas | 37 | 6.402 |
| Frontend TypeScript y TSX (`frontend/src`) | 59 | 7.210 |
| Migraciones SQL | 19 | 570 |
| Paquete de nicho (JSON y Markdown) | 9 | 702 |

| Métrica | Valor |
|---|---|
| Módulos del backend | 12 |
| Controladores REST / endpoints | 14 / ~62 (detalle en [api.md](api.md)) |
| Páginas del frontend | 12 |
| Tablas / migraciones | 18 / 19 |
| Pruebas automatizadas (última ejecución, 2026-11-28) | 290 en 28 clases, todas en verde |
| Decisiones de arquitectura | 27 ADR |
| Commits en `main` / pull requests | 86 / 31 (al 2026-11-26, antes de la documentación final) |
| Duración del desarrollo | del 2026-11-03 al 2026-11-26 |

## 18. Limitaciones y trabajo futuro

**Limitaciones conocidas**

- **Sin IA no hay video:** el guion y los clips dependen de Google, con facturación activa. No hay respaldo sin IA.
- **Música de relleno:** las 3 pistas no tienen licencia comercial (P-02). El precio del plan Lite está sin validar (P-04).
- **Publicación manual:** el negocio descarga el MP4 y lo sube él mismo a Instagram.
- **Una sola instancia:** las tareas programadas no se coordinan entre varias instancias.
- **Pendientes de revisión** ([plan-de-desarrollo.md](plan-de-desarrollo.md), sección 9.4): editar un modelo activo afecta a los videos en curso; "Probar conexión" de Veo no valida el identificador ni la región; si el negocio elige solo "Otros" en "¿Cómo te piden?", el cierre queda sin llamado; la ruta del archivo de claves del panel es relativa, así que el backend debe arrancar desde `backend/`.
- **Código sin uso** que se conserva: transiciones con `lastFrame`, extensión de clips y columnas de respaldo de videos antiguos.
- **Frontend sin pruebas automatizadas.**

**Trabajo futuro**

- Publicación en Instagram (fase 6) y Facebook.
- Temporadas y calendario de fechas especiales (RF-31).
- Detección de rostros con Rekognition (fase 9).
- Planes Pro y Premium; pagos en línea y registro público.
- Nuevos nichos (cafeterías, comida, florerías), con el paquete de nicho como base ([guias/nuevo-nicho.md](guias/nuevo-nicho.md)).
- Cuenta de agencia, voz en off, app móvil y métricas de las publicaciones.
- **Hoja de ruta** ([contexto-vision.md](contexto-vision.md), sección 7): etapa 0 MVP, 1 piloto con 5 a 10 pastelerías, 2 producto más completo, 3 nuevos nichos, 4 escala y 5 inteligencia propia.

## 19. Conclusiones y lecciones aprendidas

> **Borrador para que Fabio lo ajuste.** Son propuestas basadas en lo que muestran el código, el CHANGELOG y las decisiones; revísalas y cámbialas con tu propia experiencia.

**Conclusiones (borrador)**

1. Es posible entregar a un negocio pequeño un Reel con calidad publicitaria en pocos minutos si la IA trabaja **dentro de reglas fijas**: parte de la foto real, no genera personas ni texto, y el sistema pone todo lo demás.
2. **Especializarse en un nicho** fue clave: las preguntas, los movimientos y el vocabulario de pastelería permiten decidir casi todo por el usuario.
3. El **monolito modular con proveedores detrás de interfaces** permitió cambiar de modelo de video varias veces (Veo Lite, Gemini Omni Flash, Veo Fast) sin reescribir el resto, y hacerlo desde el panel.
4. Guardar planes y modelos en la base de datos, y el contenido del nicho en archivos, hace que el sistema crezca **configurando en vez de programando**.
5. El MVP cumplió su objetivo académico y deja una base clara para un piloto comercial.

**Lecciones aprendidas (borrador)**

1. **Los modelos de IA cambian rápido:** Google cerró versiones *preview* durante el desarrollo. Tener los modelos como datos y los proveedores como adaptadores evitó rehacer el código.
2. **La calidad del video depende más del guion que del modelo:** muchas mejoras (un solo movimiento, sin girar, la pala, el recorte del primer segundo) fueron reglas en el prompt y en la composición.
3. **Simplificar el producto mejora el resultado:** pasar de varios modos a uno solo, de tres fotos a una y dejar Instagram para después hizo el MVP más estable.
4. **Sin respaldo sin IA es más honesto:** es mejor devolver el video del día que entregar un video de baja calidad.
5. **Medir el costo desde el primer día** permitió ver que el modo final cuesta más que el diseño original y decidir con datos.
6. **Un despliegue mínimo y temporal** bastó para la demostración y se pudo borrar sin dejar costos.
7. **Documentar cada decisión** (27 ADR) facilitó retomar el trabajo y explicar el proyecto.

## 20. Índice de documentos de apoyo

**Uso de la aplicación**

| Documento | Contenido |
|---|---|
| [README del repositorio](../../README.md) | Cómo levantar AutoReel en local en Windows, paso a paso. |
| [docs/README.md](../README.md) | Índice de toda la documentación. |
| [docs/proyecto/README.md](README.md) | Índice de la documentación del proyecto y guía de lectura. |
| [funcionalidades.md](../funcionalidades.md) | Funcionalidades detalladas por pantalla. |
| [manual-negocio.md](../manual-negocio.md) | Manual del usuario del negocio. |
| [manual-administrador.md](../manual-administrador.md) | Manual del administrador. |
| [CHANGELOG.md](../../CHANGELOG.md) | Historial de cambios por fase. |

**Documentos del proyecto**

| Documento | Contenido |
|---|---|
| [especificacion.md](especificacion.md) | Especificación completa: requisitos, reglas, paquete de nicho, casos de verificación. |
| [contexto-vision.md](contexto-vision.md) | Contexto, visión, elección del nicho, mercado y hoja de ruta. |
| [plan-de-desarrollo.md](plan-de-desarrollo.md) | Plan por fases y su estado. |
| [plan-fase-2.md](plan-fase-2.md) · [plan-fase-3.md](plan-fase-3.md) · [plan-fase-4.md](plan-fase-4.md) · [plan-fase-5.md](plan-fase-5.md) | Planes detallados de las fases 2 a 5. |
| [arquitectura.md](arquitectura.md) | Arquitectura del backend y del frontend, patrones y flujos. |
| [api.md](api.md) | Referencia de la API REST. |
| [modelo-de-datos.md](modelo-de-datos.md) | Tablas, relaciones y diagrama entidad-relación. |
| [despliegue-aws.md](despliegue-aws.md) | Guía del despliegue en AWS (retirado el 2026-11-28). |
| [decisiones/README.md](decisiones/README.md) | Índice de las 27 decisiones de arquitectura. |
| [guias/nuevo-nicho.md](guias/nuevo-nicho.md) | Cómo agregar un nicho nuevo. |
| [guias/nuevo-proveedor-ia.md](guias/nuevo-proveedor-ia.md) | Cómo agregar un proveedor o modelo de IA. |

---

# Complementos para el informe

Las secciones 21 a 34 reúnen lo que un informe académico suele pedir y que no estaba en las secciones anteriores. Salen de la especificación, del contexto y visión, del plan de desarrollo, del código y de las pruebas. Lo que no está en el repositorio (costos reales, validación con usuarios) se marca como **pendiente de Fabio** y no se inventa.

## 21. Casos de uso y flujos principales

**Diagrama de casos de uso por actor** (estado real del MVP al 2026-11-28):

```mermaid
flowchart LR
    ADMIN(["Administrador"])
    NEG(["Usuario del negocio"])
    SIS(["Sistema<br/>(tareas en segundo plano)"])

    subgraph AutoReel
        A1["Iniciar y cerrar sesión"]
        A2["Crear negocio con contraseña temporal"]
        A3["Reiniciar contraseña · suspender · reactivar"]
        A4["Registrar pago con comprobante"]
        A5["Cambiar plan · otorgar beneficio por usos"]
        A6["Atender notificaciones (campana)"]
        A7["Ver costos de IA"]
        A8["Gestionar planes, claves y modelos de IA"]
        A9["Entrar como el negocio"]

        N1["Crear su contraseña (primer ingreso)"]
        N2["Completar el onboarding · editar perfil"]
        N3["Gestionar catálogo (una foto por producto)"]
        N4["Responder el chat del video del día"]
        N5["Revisar y editar la propuesta"]
        N6["Crear el video (aprobar la propuesta)"]
        N7["Revisar · regenerar un plano · aprobar"]
        N8["Descargar el MP4"]
        N9["Ver Mis videos"]
        N10["Cambiar contraseña · pedir una nueva"]

        S1["Escribir el guion (Gemini)"]
        S2["Generar los clips (Veo u Omni Flash)"]
        S3["Componer el video (FFmpeg)"]
        S4["Calcular estados de pago y notificaciones"]
    end

    ADMIN --- A1 & A2 & A3 & A4 & A5 & A6 & A7 & A8 & A9
    NEG --- A1
    NEG --- N1 & N2 & N3 & N4 & N5 & N6 & N7 & N8 & N9 & N10
    SIS --- S1 & S2 & S3 & S4
    N4 -.->|incluye| S1
    N6 -.->|incluye| S2
    S2 -.->|incluye| S3
```

**Flujos principales** (detalle en [especificacion.md](especificacion.md), sección 6, y en [../funcionalidades.md](../funcionalidades.md)):

1. **Administrador:** inicia sesión → ve la lista de negocios y la campana → crea un negocio (nicho, nombre, correo, plan, monto y fecha del primer pago) y copia la contraseña temporal → registra pagos (la fecha avanza un mes) → reinicia contraseñas, suspende o reactiva, cambia el plan u otorga un beneficio **por usos** (no por período, ADR 0026) → gestiona planes, claves y modelos de IA en Ajustes.
2. **Primer ingreso del negocio:** entra con la contraseña temporal → crea su contraseña → completa el onboarding en 3 pasos → registra sus productos → llega al chat.
3. **Video del día:** responde el chat (5 preguntas) → el sistema escribe el guion y muestra la propuesta → el negocio edita textos, precio, frase y correcciones → pulsa **Crear mi video** (consume el video del día) → el sistema genera los 2 clips y compone el MP4 → el negocio revisa, regenera un plano si hace falta y aprueba → **descarga** el MP4 y lo sube a Instagram por su cuenta (la publicación directa quedó fuera del MVP, ADR 0026).

## 22. Pantallas

Rutas del frontend (`frontend/src/main.tsx`). Una ruta desconocida lleva a `/`.

| Ruta | Pantalla | Actor |
|---|---|---|
| `/login` | Inicio de sesión | Ambos |
| `/crear-contrasena` | Crear la contraseña propia (primer ingreso o tras un reinicio) | Negocio |
| `/admin` | Lista de negocios, con búsqueda, filtro por estado de pago y "Crear negocio" | Administrador |
| `/admin/negocios/:id` | Detalle del negocio: suscripción, pagos, consumo, costos, beneficios, catálogo, videos y acciones | Administrador |
| `/admin/costos` | Costos de IA del mes, tabla por negocio y gráfico diario | Administrador |
| `/admin/ajustes` | Planes e Integraciones y claves (`?seccion=` abre una pestaña) | Administrador |
| `/bienvenida` | Onboarding en 3 pasos | Negocio |
| `/` | Inicio: chat del video del día | Negocio |
| `/catalogo` y `/catalogo/:id` | Catálogo y ficha de un producto | Negocio |
| `/videos` | Mis videos | Negocio |
| `/videos/:id` | Propuesta (storyboard), creación, revisión y descarga de un video | Negocio |
| `/ajustes` | Perfil, contraseña y "¿Olvidaste tu contraseña?" | Negocio |

Las 12 páginas (`Pagina*.tsx`) más el asistente de onboarding (`AsistenteOnboarding.tsx`) cubren estas rutas. La barra del administrador lleva la campana de notificaciones; cuando el administrador entra como un negocio, aparece una franja fija con "Volver al panel". La especificación original (sección 14) preveía además una pantalla "Publicar", que quedó fuera del MVP.

## 23. Trazabilidad de requisitos

Estado de cada requisito funcional de la [especificación](especificacion.md), sección 5, al 2026-11-28.

| RF | Requisito (resumen) | Estado | Nota |
|---|---|---|---|
| RF-01 | El administrador entra al panel | Implementado | |
| RF-02 | Lista de negocios con plan, pago, consumo y estado | Implementado | |
| RF-03 | Crear negocio con contraseña temporal mostrada una vez | Implementado | |
| RF-04 | Reiniciar la contraseña de un negocio | Implementado | Se complementa con la solicitud desde Ajustes (ADR 0026) |
| RF-05 | Detalle del negocio | Implementado | |
| RF-06 | Suspender, reactivar y cambiar plan | Implementado | |
| RF-07 | Costo de IA por negocio y por mes | Implementado | Con gráfico diario (ADR 0026) |
| RF-08 | Registrar pagos; la fecha avanza un mes | Implementado | Con comprobante opcional (ADR 0026) |
| RF-09 | Notificaciones de pago | Implementado | |
| RF-10 | Gestionar planes sin programar | Implementado | |
| RF-11 | Integraciones de IA con "Probar conexión" | Implementado | Claves pegadas en Ajustes (ADR 0018) |
| RF-12 | Beneficio temporal | Cambiado | Por cantidad de usos (1 a 30), no por período (ADR 0026) |
| RF-13 | Contraseña propia obligatoria en el primer ingreso | Implementado | |
| RF-14 | El negocio entra a su negocio; solo el admin ve el panel | Implementado | |
| RF-15 | Cambiar contraseña en Ajustes | Implementado | Más "¿Olvidaste tu contraseña?" (ADR 0026), solo con la sesión iniciada |
| RF-16 | Onboarding en pantalla completa | Implementado | 3 pasos |
| RF-17 | Editar el perfil en Ajustes | Implementado | |
| RF-18 | Catálogo con tres fotos por producto | Cambiado | Una sola foto, sin temporada (ADR 0013, 0022 y 0026) |
| RF-19 | Chat de preguntas fijas, sin IA | Implementado | |
| RF-20 | Elegir un producto o subir uno nuevo ese día | Implementado | Sin orden por temporada (ADR 0013) |
| RF-21 | Guion y storyboard de 4 planos | Cambiado | 2 tomas de 6 s y un cierre de 3 s (ADR 0022 y 0025) |
| RF-22 | Ajustar textos o cambiar la foto de un plano, y aprobar | Cambiado | Sin cambiar la foto; con correcciones por toma (ADR 0026) |
| RF-23 | Generar los clips, componer y avisar | Implementado | Sin respaldo sin IA (ADR 0020) |
| RF-24 | Ver, regenerar un plano o editar un texto, y aprobar | Implementado | "Regenerar plano" dentro de la edición (ADR 0026) |
| RF-25 | Descargar el video | Implementado | |
| RF-26 | Historial de videos | Implementado | |
| RF-27 | Conectar Instagram | Fuera del MVP | ADR 0026 |
| RF-28 | Publicar el Reel en Instagram | Fuera del MVP | ADR 0026: se descarga y se sube a mano |
| RF-29 | Programar la publicación | Fuera del MVP | ADR 0026 |
| RF-30 | Publicar en Facebook | Futuro (F) | |
| RF-31 | Calendario de fechas especiales | Futuro | ADR 0013 |
| RF-32 | Opciones de producción personalizables | Futuro (F) | El plan ya guarda sus opciones de producción |
| RF-33 | Nuevos paquetes de nicho | Futuro (F) | Arquitectura lista ([guias/nuevo-nicho.md](guias/nuevo-nicho.md)) |
| RF-34 | Pagos en línea y registro público | Futuro (F) | |

**Resumen:** 26 RF dentro del MVP (de ellos, 4 cambiados por decisiones documentadas), 3 fuera del MVP (Instagram) y 5 futuros.

## 24. Resultado de la verificación

Casos V01 a V41 de la [especificación](especificacion.md), sección 17. "Automática" significa que una prueba de `backend/src/test` lo comprueba y pasó en la ejecución del 2026-11-28. El detalle por fase está en [plan-de-desarrollo.md](plan-de-desarrollo.md).

| Caso | Qué verifica | Resultado | Cómo |
|---|---|---|---|
| V01 | Crear negocio muestra la contraseña una vez | Cumple | Automática: `GestionNegociosIntegracionTest.v01…` |
| V02 | Correo repetido da error | Cumple | Automática: `GestionNegociosIntegracionTest.v02…` |
| V03 | Con la temporal solo se crea la contraseña | Cumple | Automática: `AutenticacionIntegracionTest.v03…` |
| V04 | Contraseña nueva inválida se rechaza | Cumple | Automática: `AutenticacionIntegracionTest.v04…` y `ReglasDeContrasenaTest` |
| V05 | Temporal de más de 48 h se rechaza | Cumple | Automática: `AutenticacionIntegracionTest.v05…` (reloj ajustable) |
| V06 | Tras reiniciar, la anterior no sirve y la sesión se cierra | Cumple | Automática: `GestionNegociosIntegracionTest.v06…` |
| V07 | El negocio no usa `/admin` ni `/api/admin` | Cumple | Automática: `GestionNegociosIntegracionTest.v07…` (y `RutaProtegida` en el frontend) |
| V08 | Un negocio no ve datos de otro | Cumple | Automática: `CatalogoYPerfilIntegracionTest.v08…` y `GeneracionIntegracionTest.v08…` |
| V09 | Negocio suspendido no entra | Cumple | Automática: `GestionNegociosIntegracionTest.v09…` |
| V10 | Sin onboarding no hay videos | Cumple | Automática: `ChatIntegracionTest.v10…` |
| V11 | Producto sin su foto no aparece en el chat | Cumple (cambiado) | Automática: `ChatIntegracionTest.v11…` y `CatalogoYPerfilIntegracionTest.v11…` |
| V12 | Foto de 800 px se rechaza | Cambiado | Desde el 2026-11-25 no hay medida mínima: `CatalogoYPerfilIntegracionTest.v12UnaFotoChicaSeAcepta` |
| V13 | Productos de temporada primero | Fuera del MVP | ADR 0013 |
| V14 | Producto subido en el chat sin guardar no va al catálogo | Cumple | Automática: `ChatIntegracionTest.v14…` |
| V15 | Mensajes en 3 s son una respuesta | Cumple | Automática: `AgrupadorDeMensajesTest.v15…` y `ChatIntegracionTest.v15…` |
| V16 | Una pregunta recibe el mensaje fijo | Cumple | Automática: `EvaluadorDeRespuestaTest.v16…` y `ChatIntegracionTest.v16…` |
| V17 | En una promoción, "no" al precio se rechaza | Cumple | Automática: `EvaluadorDeRespuestaTest.v17…` y `ChatIntegracionTest.v17…` |
| V18 | Storyboard válido y textos dentro del límite | Cumple (cambiado) | Automática: `VideoIntegracionTest.v18…` y `ValidadorDeGuionTest.v18…` |
| V19 | Sin precio escrito, el guion no muestra precio | Cumple | Automática: `VideoIntegracionTest.v19…` y `ValidadorDeGuionTest.v19…` |
| V20 | Tres guiones inválidos | Cumple (cambiado) | Automática: `VideoIntegracionTest.v20…` (queda en ERROR y se reintenta sin gastar el video del día) |
| V21 | Texto por encima del límite da error | Cumple | Automática: `VideoIntegracionTest.v21EdicionDelStoryboard` |
| V22 | Aprobar consume el video del día | Cumple | Automática: `GeneracionIntegracionTest.v22…` |
| V23 | Video de 15 s, 1080 × 1920, con música | Cumple | Automática: `FfmpegComponedorTest.v23…` (FFmpeg real y `ffprobe`) |
| V24 | Clip que falla dos veces | Cumple (cambiado) | Automática: `GeneracionIntegracionTest.v24…` (ERROR y se devuelve el video del día) |
| V25 | Editar un texto no gasta regeneraciones | Cumple | Automática: `GeneracionIntegracionTest.v25YV26…` |
| V26 | Tras 3 regeneraciones se agota el botón | Cumple | Automática: `GeneracionIntegracionTest.v25YV26…` |
| V27 | Video en ERROR devuelve el video del día | Cumple | Automática: `GeneracionIntegracionTest.v27…` |
| V28 a V31 | Publicación en Instagram | Fuera del MVP | ADR 0026 |
| V32 | Costo de clips y guion visible para el admin | Cumple | Automática: `GeneracionIntegracionTest.generaLosClipsComponeYSePuedeDescargar` y `FacturacionIntegracionTest.losCostosDelMesSeConsultanPorMes` |
| V33 | Negocio sin plan, monto o fecha da error | Cumple | Automática: `GestionNegociosIntegracionTest.v33…` |
| V34 | Notificaciones por vencer, hoy y vencido | Cumple | Automática: `FacturacionIntegracionTest.v34…` |
| V35 | El pago avanza la fecha un mes (fin de mes) | Cumple | Automática: `FacturacionIntegracionTest.v35…` y `CalculadoraFechaPagoTest` |
| V36 | Sugerencia de suspender a los 7 días | Cumple | Automática: `FacturacionIntegracionTest.v36…` |
| V37 | Integraciones y "Probar conexión" | Cumple | Automática: `FacturacionIntegracionTest.v37…` |
| V38 | No se desactiva un modelo en uso | Cumple | Automática: `FacturacionIntegracionTest.v38…` |
| V39 | Un video Lite registra Gemini y Veo 3.1 Lite | Cumple | Automática: `GeneracionIntegracionTest.generaLosClipsComponeYSePuedeDescargar` |
| V40 | Beneficio cambia el modelo y vuelve al Lite | Cumple (cambiado) | Automática: `FacturacionIntegracionTest.v40…` y `GeneracionIntegracionTest.v40…` |
| V41 | Beneficio inválido se rechaza | Cumple (cambiado) | Automática: dentro de `FacturacionIntegracionTest.v40ElBeneficio…` (0 y más de 30 usos, sin motivo, mismo plan y `BENEFICIO_VIGENTE`) |

"Cambiado" significa que el caso se reescribió por una decisión posterior (la nota está en la especificación). Además de estas pruebas, el recorrido completo con IA real (Gemini y Veo) se comprobó **a mano** en la demostración del 2026-11-26.

## 25. Patrones de diseño

| Patrón | Dónde se usa |
|---|---|
| **Monolito modular por capas** | 12 módulos de negocio, cada uno con `api`, `aplicacion`, `dominio` e `infraestructura` (ADR 0002). |
| **Puertos y adaptadores (Adapter)** | Interfaces del dominio (`Guionista`, `GeneradorDeClips`, `ComponedorDeVideo`, `AlmacenDeArchivos`, `ProveedorDeSecretos`, `AlmacenDeSecretos`, `AvisoDeIntegracion`) con sus adaptadores: `GeminiGuionista`, `GeminiCloudGuionista`, `OmniGeneradorDeClips`, `VeoGeneradorDeClips`, `FfmpegComponedor`, `S3Almacen`, `SecretosDeConfiguracion`, `SecretosDeAws` y `AvisoDeIntegracionEnPanel`. |
| **Factory** | `FabricaDeProveedores` entrega el guionista o el generador de clips que corresponde a un modelo de IA. |
| **Strategy** | El adaptador se elige en tiempo de ejecución según la columna `adaptador` de `modelo_ia` (`GEMINI`, `GEMINI_CLOUD`, `GEMINI_OMNI`, `VEO`): cambiar de modelo es cambiar un dato, no el código. |
| **Repository** | Repositorios de Spring Data JPA (`*Repositorio`) en la capa de infraestructura. |
| **Máquina de estados en la entidad** | `Video` controla sus transiciones (`GUION_PENDIENTE` → `STORYBOARD` → `GENERANDO` → `COMPONIENDO` → `LISTO` → `APROBADO`, más `ERROR` y `DESCARTADO`) con métodos propios. |
| **Tareas con reclamo en la base de datos** | Los procesadores `@Scheduled` reclaman filas con un plazo (`reclamar`), en lugar de usar colas (ADR 0004 y 0014). |
| **Configuración como datos** | Planes y modelos de IA en la base de datos; el contenido del nicho en JSON y Markdown (ADR 0011). |
| **DTO** | `record` de entrada (`Solicitud…`) y de salida (`…Vista`) en la capa `api`, separados de las entidades. |

## 26. Diagrama de despliegue

**En local (como se usa hoy):**

```mermaid
flowchart LR
    subgraph PC["PC con Windows"]
        NAV["Navegador"]
        VITE["Vite (npm run dev)<br/>:5173, proxy /api"]
        BACK["Backend Spring Boot<br/>(mvnw, perfil dev) :8080"]
        FF["FFmpeg"]
        ENV[".env y credenciales/secretos-del-panel.json"]
        subgraph DOCKER["Docker Desktop"]
            PG[("PostgreSQL 17<br/>:5432")]
            SW[("SeaweedFS (S3)<br/>:8333")]
        end
    end
    GOOG["Google: Gemini (AI Studio)<br/>y Veo (Vertex AI)"]

    NAV --> VITE --> BACK
    NAV -.->|URL firmada| SW
    BACK --> PG
    BACK --> SW
    BACK --> FF
    BACK --> ENV
    BACK -->|HTTPS| GOOG
```

**En AWS (demostración del 2026-11-26, borrado el 2026-11-28):**

```mermaid
flowchart LR
    NAV["Navegador"] -->|HTTPS| DNS["DNS en Namecheap (CNAME)"]
    DNS --> ALB["Application Load Balancer<br/>certificado ACM"]
    subgraph VPC["AWS us-east-1"]
        ALB --> EC2["EC2 t3.medium con Docker<br/>backend + frontend compilado + FFmpeg"]
        EC2 --> RDS[("RDS PostgreSQL 17")]
        EC2 --> S3[("S3 privado")]
        EC2 --> SM["Secrets Manager"]
    end
    NAV -.->|URL firmada| S3
    EC2 -->|HTTPS| GOOG["Google: Gemini y Veo"]
```

Detalle en [despliegue-aws.md](despliegue-aws.md) y en el [README](../../README.md).

## 27. Riesgos y mitigaciones

Resumen de [contexto-vision.md](contexto-vision.md), sección 8, con su situación al cierre del MVP:

| Riesgo | Mitigación prevista | Situación al 2026-11-28 |
|---|---|---|
| Dependencia de Meta (Instagram) | Revisión temprana y descarga siempre disponible | Instagram quedó fuera del MVP (ADR 0026); la descarga es el único camino |
| Cambios de precio o de calidad de los modelos de IA | Proveedores intercambiables, modelos como datos, costo por video | Se cambió de modelo varias veces sin reescribir código (Veo Lite, Omni Flash, Veo Fast) |
| Cierre de modelos *preview* de Google | Adaptadores e identificadores editables | Ocurrió; se resolvió con Veo en Vertex AI (ADR 0015 y 0017) |
| Videos de mala calidad | Plantilla, movimientos permitidos, prohibiciones, storyboard, regeneración por plano | Se sumaron reglas de guion, recorte del primer segundo y correcciones; no hay respaldo sin IA (ADR 0020) |
| Fotos malas del cliente | Guía de fotos y validación | Sin medidas mínimas desde el 2026-11-25; detección de rostros pendiente (fase 9) |
| Publicidad engañosa | La IA no altera el producto ni inventa precios | El validador rechaza precios que el negocio no escribió (V19) |
| Derechos de música y tipografías | Solo material con licencia | Tipografías con licencia OFL; la música es de relleno (P-02 pendiente) |
| Protección de datos (Ley 29733) | Contraseñas cifradas, credenciales fuera del código | Ver la sección 29 |
| Margen insuficiente | Límite diario y de regeneraciones, costo por cliente | Implementado; el costo por video subió con el modo final (~US$ 0,81 con Veo 3.1 Lite) |
| Baja adopción | Flujo corto; recordatorios a futuro | Sin medir: no hubo piloto (sección 32) |

## 28. Indicadores de éxito y preguntas abiertas

Los indicadores de [contexto-vision.md](contexto-vision.md), sección 9 (tiempo del chat a la aprobación, videos aprobados sin regenerar, videos por negocio y por semana, retención, ingreso recurrente, costo de IA por video, margen por plan) **no se midieron con usuarios reales**: el MVP se probó con datos de ejemplo y en la demostración. Lo único que el sistema ya mide es el costo de IA por negocio y por video (pantalla **Costos**). El indicador "videos con respaldo sin IA" quedó obsoleto (ADR 0020).

Siguen abiertas las preguntas de la sección 10 del mismo documento: el precio que pagarían las pastelerías (P-04), la frecuencia real de uso, si Veo 3.1 Lite alcanza la calidad esperada o conviene Veo 3.1 Fast (el usado en la demostración), qué ganchos funcionan mejor, el papel de las agencias y el siguiente nicho.

## 29. Cumplimiento de RNF-03 y RNF-06

**RNF-03, móvil primero.** La interfaz del negocio está escrita con Tailwind CSS en estilo móvil primero: las clases base son para el celular y las variantes `sm:`, `md:` y `lg:` ajustan las pantallas grandes. El navegador reduce las fotos a 2560 px antes de subirlas. El README explica cómo abrir AutoReel desde un celular en la misma red (`npm run dev -- --host`). No hay una app móvil (trabajo futuro).

**RNF-06, Ley 29733 de Protección de Datos Personales.** Lo implementado:

- Se piden pocos datos personales: el correo del usuario, los datos comerciales del negocio y, en la solicitud de contraseña, un WhatsApp opcional.
- Contraseñas con BCrypt, sesión en cookie `HttpOnly` y CSRF (sección 12).
- Aislamiento entre negocios verificado en el backend (RNF-05, V08).
- Archivos en un bucket privado con URLs firmadas de corta duración.
- Credenciales fuera del código y de la base de datos (RN-55).

Lo que **no** tiene el MVP: una política de privacidad o un texto de consentimiento en la aplicación, ni un procedimiento para que el negocio pida borrar sus datos (los negocios no se borran desde el panel). Antes de un uso comercial habría que agregarlos.

## 30. Uso de IA en el desarrollo

El software se construyó con **Claude Code** (asistente de programación con IA) como apoyo, bajo reglas escritas por el autor:

- La especificación empieza con una sección de **instrucciones para Claude Code** ([especificacion.md](especificacion.md), sección 0): proyecto nuevo, sin TDD, respetar la arquitectura, planes y modelos en la base de datos, todo lo del nicho en su paquete, nunca escribir claves en el código, Flyway, nombres en español, trabajar por fases, commits por funcionalidad, documentación al día y **preguntar antes de decidir** lo que no esté definido.
- Un archivo local `CLAUDE.md` (no versionado, ADR 0008) repite esas reglas y agrega las del repositorio: una rama por fase, pull requests, nunca hacer *push* directo a `main` y nunca subir el `.env`.
- Las decisiones de producto las tomó el autor: el plan de desarrollo y los ADR registran como decisión del dueño del producto (Fabio, "el usuario" en los ADR) cambios como sin temporadas (ADR 0013), un solo modo de tomas (ADR 0025), Instagram fuera del MVP (ADR 0026) y el despliegue mínimo (ADR 0027).
- **Control de calidad:** cada fase se cerró con sus casos de verificación, `mvnw verify`, `npm run lint` y `npm run build` en local, y un pull request antes de integrarse a `main`.

> **Pendiente de Fabio:** describir con sus palabras qué partes hizo él y cuáles generó o propuso Claude Code, cómo revisó el código generado y qué aprendió de trabajar así. El repositorio no guarda ese detalle.

Aparte, el **producto** usa IA en tiempo de ejecución (Gemini para el guion y Veo para los clips): ver la sección 10.

## 31. Costos reales del proyecto

| Concepto | Estimado en la documentación | Real |
|---|---|---|
| IA por video | ~US$ 0,81 (Veo 3.1 Lite) a ~US$ 1,61 (Veo 3.1 Fast) (sección 10) | **Pendiente de Fabio** (factura de Google) |
| AWS de la demostración | ~US$ 0,10 por hora; menos de US$ 1 por unas horas (sección 16) | **Pendiente de Fabio** (factura de AWS de noviembre de 2026) |
| Dominio | Ya existía en Namecheap | **Pendiente de Fabio** |

## 32. Validación con usuarios

**Pendiente de Fabio.** El repositorio no registra pruebas con pastelerías reales ni con usuarios externos: el MVP se probó con la pastelería de ejemplo ("Pastelería Dulce Encanto") y en la demostración ante el docente. Si no hubo pruebas con usuarios, conviene decirlo en el informe como limitación y proponerlas como la etapa 1 de la hoja de ruta (piloto con 5 a 10 pastelerías, [contexto-vision.md](contexto-vision.md), sección 7).

## 33. Glosario

| Término | Significado |
|---|---|
| Reel | Video vertical corto de Instagram. AutoReel crea Reels de 15 s. |
| MVP | Producto mínimo viable. |
| Nicho y paquete de nicho | Rubro de negocio (hoy, pastelerías) y el conjunto de preguntas, plantilla, movimientos, vocabulario y prompts de ese rubro. |
| Toma, plano, clip | Toma: cada parte animada del video (2 de 6 s). Plano: el nombre en pantalla y en el código. Clip: el video que genera la IA para una toma. |
| Cierre | Los 3 s finales con el logo, el precio o la frase y los datos del negocio, armados por FFmpeg sin IA. |
| Propuesta o storyboard | La vista previa del video antes de crearlo. Aprobarla es lo mismo que pulsar "Crear mi video". |
| Regeneración | Volver a generar con IA el clip de una toma (3 por video en el plan Lite). |
| Corrección | Lo que el negocio no quiere que aparezca en una toma; se aplica al crear o regenerar. |
| Plan efectivo | El plan que rige hoy: el de la suscripción o el de un beneficio vigente. |
| Beneficio por usos | Videos regalados con otro plan; cada video gasta un uso al crearse. |
| Adaptador | Clase que conecta AutoReel con un proveedor concreto (Gemini, Veo, S3, FFmpeg). |
| ADR | Registro de una decisión de arquitectura. |
| Migración Flyway (V1…V19) | Script SQL numerado que crea o cambia la base de datos. No confundir con los casos de verificación V01…V41. |

## 34. Referencias

Documentación oficial de las tecnologías usadas (conviene anotar la fecha de consulta al citarlas en el informe):

- Spring Boot: https://docs.spring.io/spring-boot/ · Spring Security: https://docs.spring.io/spring-security/reference/
- Flyway: https://documentation.red-gate.com/flyway
- PostgreSQL 17: https://www.postgresql.org/docs/17/
- React: https://react.dev · Vite: https://vite.dev · Tailwind CSS: https://tailwindcss.com/docs · TanStack Query: https://tanstack.com/query
- Google Gemini API (AI Studio): https://ai.google.dev/gemini-api/docs
- Vertex AI (Veo en Google Cloud): https://cloud.google.com/vertex-ai/docs
- FFmpeg: https://ffmpeg.org/documentation.html
- Testcontainers: https://testcontainers.com
- SeaweedFS: https://github.com/seaweedfs/seaweedfs
- Amazon Web Services (EC2, RDS, S3, Secrets Manager): https://docs.aws.amazon.com
- Ley N.° 29733, Ley de Protección de Datos Personales (Perú, 2011), y su reglamento.
- M. Nygard, "Documenting Architecture Decisions" (2011): el formato de los ADR.
