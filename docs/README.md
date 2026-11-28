# Documentación de AutoReel

AutoReel convierte la foto de un producto de una pastelería en un Reel vertical de 15 segundos con inteligencia artificial: Gemini escribe el guion, Veo anima la foto en clips y FFmpeg arma el video final con los textos, el logo y la música. El negocio revisa su video, lo aprueba y lo descarga en MP4 para subirlo a Instagram él mismo.

> **Estado al 2026-11-28.** El MVP está completo y se presentó con éxito. La aplicación se usa **en local** (ver el [README principal](../README.md)). El despliegue en AWS de la fase 8 se usó para la demostración del 2026-11-26 y **se borró por completo el 2026-11-28** para no generar costos: la dirección pública ya no existe. El código del perfil `aws` y la carpeta `deploy/` se conservan para volver a desplegar. La publicación automática en Instagram quedó **fuera del MVP** (ADR 0026).

La documentación tiene dos partes:

- **Uso de la aplicación** (esta carpeta): qué hace AutoReel y cómo se usa, pantalla por pantalla.
- **Documentación del proyecto** (`proyecto/`): cómo se pensó, se diseñó, se construyó y se desplegó.

Para **instalar y ejecutar AutoReel en tu PC** (Windows), sigue el [README principal](../README.md). El historial de cambios por fase está en [`CHANGELOG.md`](../CHANGELOG.md).

**Si tienes 5 minutos:** el [README principal](../README.md) para instalarlo → [`funcionalidades.md`](funcionalidades.md), secciones [1 (qué es AutoReel en una página)](funcionalidades.md#1-qué-es-autoreel-en-una-página) y [6 (ciclo de vida de un video)](funcionalidades.md#6-ciclo-de-vida-de-un-video) → el [recorrido del primer día](manual-negocio.md#12-el-recorrido-completo-de-tu-primer-día) del manual del negocio y el [primer uso paso a paso](manual-administrador.md#14-primer-uso-paso-a-paso) del manual del administrador.

---

## Uso de la aplicación

| Documento | Para qué sirve |
|---|---|
| [`funcionalidades.md`](funcionalidades.md) | Catálogo de todo lo que hace el software, agrupado por actor (negocio, administrador y sistema), con sus reglas y límites, el ciclo de vida de un video y lo que el MVP **no** hace. Es el mejor punto de partida. |
| [`manual-negocio.md`](manual-negocio.md) | Manual de la pastelería, paso a paso: primer ingreso, perfil de marca, catálogo, chat del video del día, propuesta, creación, revisión, aprobación y descarga, con los mensajes que se ven en pantalla. |
| [`manual-administrador.md`](manual-administrador.md) | Manual del administrador de AutoReel: crear negocios, contraseñas temporales, pagos, planes, beneficios, notificaciones, costos de IA, claves de los proveedores y modelos de IA. |

---

## Documentación del proyecto

Todo vive en [`proyecto/`](proyecto/README.md), que tiene su propio índice y la guía de lectura del proyecto.

| Documento | Para qué sirve |
|---|---|
| [`proyecto/resumen-del-proyecto.md`](proyecto/resumen-del-proyecto.md) | Resumen de todo el proyecto en un solo documento: problema, solución, tecnologías, fases, resultados y estado final. |
| [`proyecto/contexto-vision.md`](proyecto/contexto-vision.md) | De dónde nace AutoReel, qué problema resuelve, para quién es, el modelo de negocio, los principios y la hoja de ruta. |
| [`proyecto/especificacion.md`](proyecto/especificacion.md) | La especificación completa: requisitos funcionales (RF) y no funcionales (RNF), reglas de negocio (RN), paquete de nicho, modelo de datos, arquitectura, casos de verificación (V) y fases. Los códigos RF, RN y V que aparecen en el resto de documentos vienen de aquí. |
| [`proyecto/plan-de-desarrollo.md`](proyecto/plan-de-desarrollo.md) | Cómo se trabajó: ramas por fase, pull requests, orden de las fases y qué se entregó en cada una. |
| [`proyecto/plan-fase-2.md`](proyecto/plan-fase-2.md) | Diseño de la fase 2: paquete de nicho, onboarding, perfil, subida de archivos y catálogo. |
| [`proyecto/plan-fase-3.md`](proyecto/plan-fase-3.md) | Diseño de la fase 3: el chat guiado, la agrupación de mensajes y la detección de preguntas. |
| [`proyecto/plan-fase-4.md`](proyecto/plan-fase-4.md) | Diseño de la fase 4: modelos de IA en la base de datos, guion con Gemini, validación y storyboard. |
| [`proyecto/plan-fase-5.md`](proyecto/plan-fase-5.md) | Diseño de la fase 5: generación de clips, procesador de tareas, composición con FFmpeg, revisión y descarga. |
| [`proyecto/arquitectura.md`](proyecto/arquitectura.md) | Arquitectura del sistema: monolito modular, módulos y capas, proveedores detrás de interfaces, seguridad, tareas en segundo plano y flujo de un video. |
| [`proyecto/api.md`](proyecto/api.md) | Referencia de la API REST: cada endpoint con su método, permisos, cuerpo, respuesta y errores (`{"codigo", "mensaje"}`). |
| [`proyecto/modelo-de-datos.md`](proyecto/modelo-de-datos.md) | Las tablas de PostgreSQL, sus columnas y relaciones, y las migraciones Flyway que las crean. |
| [`proyecto/despliegue-aws.md`](proyecto/despliegue-aws.md) | Cómo se desplegó en AWS para la demostración (EC2, RDS, S3 y Secrets Manager), cuánto costó y cómo volver a desplegar. Hoy es **solo referencia**: los recursos se borraron el 2026-11-28. |
| [`proyecto/decisiones/`](proyecto/decisiones/README.md) | Registro de decisiones de arquitectura (ADR 0001 a 0027): qué se decidió, por qué y qué alternativas se descartaron. El `README.md` de la carpeta tiene el índice. |
| [`proyecto/guias/nuevo-nicho.md`](proyecto/guias/nuevo-nicho.md) | Guía para agregar un rubro nuevo (por ejemplo, cafeterías) con su propio paquete de nicho, sin tocar el resto del sistema. |
| [`proyecto/guias/nuevo-proveedor-ia.md`](proyecto/guias/nuevo-proveedor-ia.md) | Guía para agregar un modelo de IA (sin programar, desde el panel) o un proveedor nuevo (programando su adaptador). |

---

## Guía de lectura del proyecto

El orden sugerido para leer la documentación del proyecto de lo general a lo detallado (por ejemplo, para preparar un informe o una exposición) está en [`proyecto/README.md`](proyecto/README.md#guía-de-lectura-del-proyecto), junto con la regla para cuando dos documentos no coinciden.

## Datos de referencia rápida

| Dato | Valor |
|---|---|
| Nicho del MVP | Pastelerías (paquete de nicho Pastelería) |
| Duración del video | 15 segundos, vertical 1080 × 1920, 30 cuadros por segundo, MP4 (H.264 + AAC) |
| Forma del video | 2 tomas de 6 s animadas con IA a partir de **una sola foto** del producto + un cierre de 3 s con el logo |
| IA de texto | Gemini (`gemini-3.8-flash`) en Google AI Studio |
| IA de video | Veo 3.1 Lite (`veo-3.1-lite-generate-001`) en Google Cloud |
| Plan sembrado | Lite: 1 video por día y 3 regeneraciones por video |
| Backend | Java 21, Spring Boot 4, monolito modular, Flyway, PostgreSQL |
| Frontend | React, TypeScript, Vite y Tailwind CSS |
| Archivos | S3 (SeaweedFS en local, Amazon S3 en AWS) |
| Composición | FFmpeg |
| Fechas | Demostración en vivo en AWS: 2026-11-26. Recursos de AWS borrados: 2026-11-28. |
