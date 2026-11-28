# Documentación del proyecto

Esta carpeta reúne todo lo que se usó para pensar, diseñar, construir y desplegar AutoReel. La documentación de **uso** (funcionalidades y manuales) está en la carpeta de arriba: [`docs/README.md`](../README.md). Para instalar AutoReel en una PC con Windows, sigue el [README principal](../../README.md).

## Documentos

| Documento | Para qué sirve |
|---|---|
| [`resumen-del-proyecto.md`](resumen-del-proyecto.md) | Resumen de todo el proyecto en un solo documento: problema, solución, requisitos, arquitectura, fases, verificación, resultados y estado final. |
| [`contexto-vision.md`](contexto-vision.md) | De dónde nace AutoReel, qué problema resuelve, para quién es, el modelo de negocio, los principios, los riesgos y la hoja de ruta. |
| [`especificacion.md`](especificacion.md) | La especificación completa: requisitos (RF, RNF), reglas de negocio (RN), paquete de nicho, modelo de datos, arquitectura, casos de verificación (V) y fases. |
| [`plan-de-desarrollo.md`](plan-de-desarrollo.md) | Cómo se trabajó: ramas por fase, pull requests, orden de las fases, qué se entregó en cada una y con qué pruebas se verificó. |
| [`plan-fase-2.md`](plan-fase-2.md) · [`plan-fase-3.md`](plan-fase-3.md) · [`plan-fase-4.md`](plan-fase-4.md) · [`plan-fase-5.md`](plan-fase-5.md) | Diseño detallado de las fases 2 a 5 (escrito antes de construirlas). |
| [`arquitectura.md`](arquitectura.md) | Arquitectura: monolito modular, módulos y capas, proveedores detrás de interfaces, seguridad, tareas en segundo plano y flujo de un video. |
| [`api.md`](api.md) | Referencia de la API REST, endpoint por endpoint. |
| [`modelo-de-datos.md`](modelo-de-datos.md) | Tablas, columnas, relaciones y migraciones Flyway. |
| [`despliegue-aws.md`](despliegue-aws.md) | El despliegue en AWS de la demostración y su costo. **Solo referencia**: los recursos se borraron el 2026-11-28. |
| [`decisiones/`](decisiones/README.md) | Las 27 decisiones de arquitectura (ADR), con su índice. |
| [`guias/nuevo-nicho.md`](guias/nuevo-nicho.md) | Cómo agregar un rubro nuevo con su paquete de nicho. |
| [`guias/nuevo-proveedor-ia.md`](guias/nuevo-proveedor-ia.md) | Cómo agregar un modelo de IA (desde el panel) o un proveedor nuevo (programando su adaptador). |

## Guía de lectura del proyecto

Orden sugerido, de lo general a lo detallado (por ejemplo, para escribir el informe o preparar una exposición):

1. **[`resumen-del-proyecto.md`](resumen-del-proyecto.md)**: la visión de conjunto. Sirve para la introducción y las conclusiones.
2. **[`contexto-vision.md`](contexto-vision.md)**: el problema, los usuarios, la propuesta de valor, los riesgos y la hoja de ruta. Sirve para el planteamiento del problema, los objetivos y el trabajo futuro.
3. **[`../funcionalidades.md`](../funcionalidades.md)**: qué hace el software hoy, de verdad, y qué no hace. Sirve para el alcance y la descripción de la solución.
4. **[`especificacion.md`](especificacion.md)**: requisitos, reglas de negocio y casos de verificación. Sirve para el análisis de requisitos. Ojo: es el documento original; donde el código cambió después (por ejemplo, Instagram, temporadas o una sola foto por producto), manda lo que dicen `funcionalidades.md` y los ADR.
5. **[`arquitectura.md`](arquitectura.md)**, **[`modelo-de-datos.md`](modelo-de-datos.md)** y **[`api.md`](api.md)**: el diseño técnico. Sirven para el capítulo de diseño (arquitectura, base de datos e interfaces).
6. **[`decisiones/`](decisiones/README.md)**: las decisiones importantes y sus razones. Sirven para justificar el diseño y contar cómo cambió el proyecto (por ejemplo, ADR 0013 sin temporadas, ADR 0025 un solo modo de tomas, ADR 0026 Instagram fuera del MVP, ADR 0027 despliegue mínimo).
7. **[`plan-de-desarrollo.md`](plan-de-desarrollo.md)**, los **planes por fase** y el [`CHANGELOG.md`](../../CHANGELOG.md): la metodología y el avance fase por fase.
8. **[`../manual-negocio.md`](../manual-negocio.md)** y **[`../manual-administrador.md`](../manual-administrador.md)**: la documentación de usuario. Sirven para los anexos o el manual de uso.
9. **[README principal](../../README.md)**: cómo instalar y ejecutar en local. Sirve para el anexo de instalación.
10. **[`despliegue-aws.md`](despliegue-aws.md)**: el despliegue en la nube que se usó en la demostración y su costo. Sirve para la sección de despliegue, aclarando que hoy está apagado y borrado.
11. Las **guías** ([nuevo nicho](guias/nuevo-nicho.md) y [nuevo proveedor de IA](guias/nuevo-proveedor-ia.md)): muestran cómo crece el sistema. Sirven para la sección de extensibilidad y trabajo futuro.

**Si dos documentos no coinciden**, el orden de confianza es: el código, luego `funcionalidades.md` y los manuales (revisados contra el código al 2026-11-28), luego los ADR más recientes y, al final, la especificación y los planes por fase, que describen lo que se pensaba antes de construir.
