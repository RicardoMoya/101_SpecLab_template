# SpecLab — Asistente para definir productos de software

SpecLab es un asistente conversacional que ayuda a transformar una idea inicial en documentación para desarrollar un producto de software. A través de una conversación, aclara qué se quiere construir y propone cómo abordarlo técnicamente.

Este repositorio es la **plantilla de la práctica**. Incluye un corpus técnico y archivos Python que orientan la implementación. No contiene una aplicación terminada.

## Qué se debe construir

La aplicación mantendrá una única conversación y generará dos documentos:

- **PRD:** documento de requisitos del producto. Describe su finalidad, objetivos, casos de uso e historias de usuario con criterios de aceptación.
- **Documento técnico:** propuesta de tecnologías, justificación, organización de componentes, reglas de desarrollo, fuentes y decisiones pendientes.

Ambos documentos deben mostrarse en la interfaz y descargarse en Markdown. Como ampliación opcional, se podrán exportar las historias del PRD a un CSV preparado para su importación en Jira. No es necesario conectarse a la API de Jira.

La práctica termina en la definición del producto y su propuesta técnica. La implementación automática del código del producto no forma parte del alcance.

## El corpus técnico

El corpus es una colección de **46 documentos Markdown**, organizados en diez áreas:

1. Lenguajes y fundamentos web.
2. Backend.
3. Frontend.
4. Persistencia y modelado de datos.
5. Búsqueda y recuperación de información.
6. APIs y comunicación.
7. Arquitectura.
8. Seguridad.
9. Calidad y operación.
10. Selección e integración de tecnologías.

Las fichas explican capacidades, limitaciones, criterios de elección, convenciones, buenas prácticas e integración. Incluyen fuentes y fechas de revisión. Son genéricas: no describen exclusivamente un tipo de aplicación y no obligan a utilizar todas las tecnologías recogidas.

**Cada Markdown se indexará como un documento completo, sin fragmentación ni solapamiento.** El indexador generará sus embeddings y almacenará el texto y su procedencia en ChromaDB. La carga con Unstructured interpreta el Markdown; el texto indexado no tiene por qué conservar su sintaxis literal.

El asistente utilizará recuperación aumentada por generación, o **RAG**, para aportar documentación relevante al modelo cuando genere el documento técnico. La recuperación debe ser selectiva: aclarar objetivos o exportar archivos no requiere buscar en el corpus. Las guías de comportamiento y los prompts se proporcionan directamente a las cadenas.

La documentación recuperada fundamenta propuestas, pero no garantiza su corrección ni cubre cualquier tecnología. Cuando falte información, el asistente debe indicarlo y dejar explícitas las decisiones pendientes.

## Objetivos de la práctica

El objetivo es construir un asistente comprensible que combine conversación, generación estructurada y recuperación documental. Al completar la práctica, el alumnado deberá ser capaz de:

- Diseñar cadenas de LangChain con responsabilidades diferenciadas.
- Mantener el historial, la fase y los resultados durante una sesión de Streamlit.
- Redactar prompts de aclaración y generación que aprovechen el contexto disponible.
- Utilizar Pydantic para estructurar los documentos y gestionar errores de validación.
- Cargar Markdown, generar embeddings e indexar y consultar ChromaDB.
- Incorporar el contexto recuperado a la generación e identificar las fuentes utilizadas.
- Exportar resultados validados sin nuevas llamadas al modelo.
- Gestionar correcciones, fallos y documentos pendientes de actualización.

Se evalúa la construcción del asistente, su flujo y su tratamiento de resultados. La validación de tipos con Pydantic no sustituye la revisión de la coherencia de las historias, sus relaciones o las recomendaciones técnicas.

## Estructura de la plantilla

Los módulos separan interfaz, conocimiento y generación para facilitar el desarrollo por etapas:

| Archivo o carpeta | Responsabilidad |
|---|---|
| `app.py` | Interfaz Streamlit, estado de sesión y coordinación de acciones. |
| `config.py` | Rutas y parámetros compartidos. |
| `esquemas.py` | Estructuras de `PRD` y `DocumentoTecnico`, con clases auxiliares internas. |
| `prompts.py` | Instrucciones y entradas de las cadenas. |
| `cadenas.py` | Conversación y generación estructurada de documentos. |
| `indexador.py` | Preparación de la base documental, separada de la interfaz. |
| `rag.py` | Recuperación de contexto y fuentes desde ChromaDB. |
| `exportadores.py` | Conversión de documentos a Markdown y de historias a CSV. |
| `corpus/` | Documentación técnica de referencia. |

La configuración y los esquemas proporcionan una base. Otros módulos incluyen definiciones de funciones, instrucciones, etc. como referencia para construir una aplicación funcional.

## Flujo esperado

La ejecución debe ser explícita y controlada por Python, con un único asistente y un único hilo. Se utilizarán cadenas de LangChain; no se requieren agentes, sistemas multiagente ni LangGraph.

1. **Preparación:** ejecutar el indexador para crear la colección de ChromaDB. Repetir este paso cuando cambie el corpus.
2. **Definición:** recoger la idea y formular preguntas para aclarar funcionalidades.
3. **PRD:** generar una salida estructurada y convertirla a Markdown.
4. **Preferencias técnicas:** recoger restricciones y decisiones del usuario dentro del mismo hilo.
5. **Documento técnico:** recuperar documentación pertinente y generar la propuesta a partir del PRD, las preferencias y las fuentes.
6. **Exportación:** mostrar y descargar los documentos actuales. Generar el CSV opcional a partir del PRD validado.

El estado de sesión debe inicializarse antes de utilizarlo y conservarse entre interacciones. 

Las credenciales no deben incluirse en el repositorio.

Si una corrección afecta a un documento existente, debe actualizarse o marcarse como pendiente. Un fallo de generación debe conservar la última versión válida. Las descargas utilizarán los resultados guardados, sin volver a generar su contenido.

## Conversación de ejemplo

El siguiente diálogo es ilustrativo: las preguntas y decisiones dependerán del producto descrito. Las líneas entre corchetes representan acciones de la interfaz, no mensajes que el modelo deba ejecutar.

**Usuario:** Quiero una aplicación para registrar experimentos de entrenamiento de modelos y comparar sus resultados.

**SpecLab:** ¿Quién la utilizará y qué información necesita registrar de cada experimento?

**Usuario:** La utilizará un pequeño equipo de investigación. Necesitamos nombre, descripción, parámetros, fecha y métricas de evaluación.

**SpecLab:** ¿La aplicación ejecutará los entrenamientos o solo registrará resultados? ¿Los experimentos serán compartidos por todo el equipo?

**Usuario:** Solo registrará resultados. Cada persona iniciará sesión y podrá consultar los experimentos del equipo, pero solo editará los suyos.

**SpecLab:** ¿Cómo queréis comparar los experimentos?

**Usuario:** Seleccionando varios y viendo una tabla con sus parámetros y métricas. También necesitamos filtrar por nombre y fecha.

**[El usuario pulsa «Generar PRD».]**

El documento resultante recogería, entre otras necesidades, registrar experimentos, consultar el listado y comparar resultados. Una historia podría ser:

> **HU-01. Comparar experimentos**  
> Como investigador, quiero comparar los parámetros y métricas de varios experimentos para identificar diferencias entre sus resultados.
>
> **Criterios de aceptación:** se muestran los experimentos seleccionados en una tabla; los valores ausentes se identifican; la consulta respeta los permisos del usuario.

**SpecLab:** Podemos concretar ahora las preferencias técnicas. ¿Tenéis restricciones sobre lenguaje, alojamiento o base de datos?

**Usuario:** Conocemos Python. Queremos una interfaz web y una base de datos relacional. Todavía no hemos decidido dónde desplegarla.

**SpecLab:** ¿Necesitáis una API independiente para otros clientes o la primera versión se utilizará únicamente desde esa interfaz web?

**Usuario:** De momento solo desde la interfaz web. Preferimos mantener la solución sencilla.

**[El usuario pulsa «Generar documento técnico».]**

La aplicación busca documentación relevante en el corpus y la incorpora al contexto de generación. La propuesta debe justificar las tecnologías seleccionadas según estos requisitos, mostrar sus fuentes y dejar el alojamiento como pendiente. No debe incorporar una API independiente ni otras funcionalidades como decisiones confirmadas sin necesidad o acuerdo.

**Usuario:** Finalmente la aplicación debe poder ejecutarse en un servidor del centro.

**SpecLab:** Registraré esa restricción. Necesitamos concretar los recursos y condiciones del servidor para ajustar la propuesta de despliegue.

El documento técnico anterior debe señalarse como pendiente de actualización hasta que se regenere con esa información. Las preguntas pueden continuar antes de producir una nueva versión.

**[El usuario regenera el documento técnico y descarga los Markdown. Opcionalmente, genera y descarga el CSV de historias.]**

## Comprobaciones al finalizar

Antes de entregar, verificad un recorrido completo: iniciar una sesión, aclarar una idea, generar ambos documentos, introducir una corrección y descargar las versiones correspondientes. Mostrad también que las fuentes proceden del corpus y que la recuperación no se ejecuta en cada turno.

Probad los errores relevantes: ausencia de base documental, clave no disponible y salida estructurada inválida. La interfaz debe explicar qué ha ocurrido y conservar el trabajo válido. Documentad las dependencias, la configuración y los pasos necesarios para que otra persona pueda ejecutar vuestra solución.
