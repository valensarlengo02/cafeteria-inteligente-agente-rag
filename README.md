# Cafetería Inteligente — Agente Autónomo de Atención al Cliente

## 1. Descripción del proyecto

Cafetería Inteligente es un sistema de atención al cliente basado en inteligencia artificial, desarrollado con n8n, Ollama, Qdrant y Google Sheets.

Su objetivo es automatizar consultas informativas frecuentes de una cafetería, responder utilizando información oficial y derivar al personal humano aquellas consultas que no puedan resolverse con suficiente certeza.

El sistema prioriza la confiabilidad: no debe inventar precios, ingredientes, alérgenos, disponibilidad ni políticas que no estén confirmados en las fuentes oficiales.

## 2. Problema de negocio

La cafetería recibe aproximadamente 15 consultas diarias de clientes. Cada consulta requiere alrededor de 3 minutos de atención manual.

La operación funciona seis días por semana.

Esto representa:

- 45 minutos diarios de atención.
- 4,5 horas semanales.
- Aproximadamente 19,5 horas mensuales.
- 234 horas anuales.

El proyecto busca recuperar parte de ese tiempo mediante la automatización de consultas repetitivas, permitiendo que el personal se concentre en tareas operativas y atención presencial.

## 3. Estimación de ROI

Se utiliza una hipótesis de automatización efectiva del 70%. Este porcentaje es un escenario estimado y no un resultado medido en producción.

Con esa hipótesis:

- Tiempo recuperado: 3,15 horas semanales.
- Tiempo recuperado: 13,65 horas mensuales.
- Tiempo recuperado: 163,8 horas anuales.

La valorización económica depende del costo real de la hora de trabajo.

Ejemplo de sensibilidad:

| Valor hipotético por hora | Valor mensual recuperado |
|---|---:|
| ARS 4.000 | ARS 54.600 |
| ARS 6.000 | ARS 81.900 |
| ARS 8.000 | ARS 109.200 |

Estos importes representan tiempo potencialmente recuperado, no necesariamente ahorro directo de salarios.

### Inversión inicial y recuperación del tiempo

Se estima una inversión inicial de 10 horas de trabajo para el diseño, desarrollo, configuración, pruebas y documentación del sistema.

Considerando el escenario de automatización efectiva del 70%, se estima una recuperación de 13,65 horas mensuales. Esto significa que:

- Inversión inicial: 10 horas.
- Tiempo recuperado mensualmente: 13,65 horas.
- Balance temporal estimado del primer mes: 3,65 horas recuperadas por encima de la inversión inicial.
- Período estimado de recuperación: aproximadamente 0,73 meses (10 / 13,65), equivalente a unos 22 días corridos.

Este cálculo representa una estimación de recuperación temporal, no un resultado medido en producción. Tampoco contempla todavía los costos de mantenimiento, infraestructura ni eventuales intervenciones humanas.

La automatización dejaría de ser conveniente si el volumen de consultas fuera demasiado bajo, si la mayoría de los casos necesitara intervención humana o si los costos de mantenimiento y operación superaran el valor del tiempo recuperado.

### ROI definitivo

El ROI definitivo deberá calcularse considerando las horas de desarrollo, mantenimiento, infraestructura y costos operativos.

Fórmula:

ROI = ((Beneficio - Costos) / Costos) × 100

## 4. Arquitectura del sistema

El proyecto está dividido en tres workflows independientes.

### Workflow 01 — Ingesta y actualización de conocimientos

Responsable de incorporar documentos a la base de conocimientos.

Componentes:

- Manual Trigger.
- Edit Fields.
- Default Data Loader.
- Character Text Splitter.
- Ollama Embeddings.
- Qdrant Vector Store.

Configuración:

- Modelo de embeddings: nomic-embed-text:latest.
- Chunk Size: 500.
- Chunk Overlap: 50.
- Colección: cafeteria_knowledge.
- Distancia vectorial: Cosine.
- Dimensión de embeddings: 768.

Qdrant conserva los documentos vectorizados de manera persistente.

### Workflow 02 — Agente autónomo de atención

Es el núcleo del sistema.

Recibe consultas mediante un Webhook HTTP POST y combina distintas fuentes de información:

1. Google Sheets: información estructurada y actualizable sobre datos operativos y catálogo de productos.
2. Qdrant: documentos y conocimientos recuperados mediante búsqueda vectorial.

La información de Google Sheets se consulta dinámicamente durante cada ejecución, por lo que el agente trabaja con datos estructurados actualizables sin necesidad de modificar el workflow.

El agente utiliza Qwen3 4B mediante Ollama.

Sus decisiones posibles son:

- responder: cuando dispone de información oficial suficiente.
- derivar: cuando la información es insuficiente o necesita intervención humana.
- fuera_de_alcance: cuando la consulta no corresponde a las funciones de la cafetería.

Las consultas derivadas se registran en Google Sheets para su posterior revisión por una persona.

La respuesta al cliente se devuelve mediante el nodo Respond to Webhook en formato JSON.

### Workflow 03 — Manejo de errores

Centraliza errores de ejecución mediante Error Trigger.

Registra en Google Sheets:

- Identificador.
- Fecha.
- Workflow.
- Nodo donde ocurrió el error.
- Descripción del error.
- Estado.

Esto permite mantener trazabilidad y facilitar el diagnóstico.

## 5. Justificación tecnológica

### n8n

Se utiliza como plataforma de automatización y orquestación porque permite integrar servicios, controlar flujos condicionales y coordinar componentes de inteligencia artificial.

### Ollama y Qwen3 4B

Se eligió un modelo local para reducir la dependencia de proveedores externos, evitar costos por cada consulta a una API y mantener mayor control sobre los datos.

La ejecución local también permite trabajar sin depender de una suscripción de inferencia en la nube.

### nomic-embed-text

Se utiliza para transformar documentos y consultas en representaciones vectoriales que permiten recuperar información semánticamente relevante.

### Qdrant

Se utiliza como base vectorial persistente para almacenar documentos y realizar búsquedas semánticas.

### Google Sheets

Funciona como fuente de información estructurada y como destino de las consultas derivadas y los registros de errores.

Permite actualizar datos sin tener que modificar el prompt del agente.

## 6. Justificación del uso de un AI Agent y RAG

Se utiliza un AI Agent porque el sistema necesita tomar decisiones según el contexto de cada consulta y seleccionar un comportamiento entre distintas acciones posibles.

Una cadena LLM convencional podría generar una respuesta, pero no representa por sí sola el flujo completo de decisión y derivación requerido por el caso de negocio.

La arquitectura RAG permite recuperar información de documentos oficiales antes de responder, reduciendo el riesgo de respuestas inventadas.

El agente combina recuperación documental con información estructurada de Google Sheets.

## 7. Seguridad y confiabilidad

El sistema aplica las siguientes reglas:

- No inventar precios.
- No inventar ingredientes ni alérgenos.
- No confirmar disponibilidad sin información oficial.
- Derivar consultas cuando la información no está confirmada.
- Rechazar mensajes vacíos.
- Identificar consultas fuera del alcance.
- Registrar errores de ejecución.

Las consultas relacionadas con ingredientes y alérgenos requieren especial precaución y derivación cuando no existe información oficial confirmada.

## 8. Pruebas funcionales realizadas

| Prueba | Resultado esperado | Estado |
|---|---|---|
| Consulta sobre horario de almuerzo | responder | Aprobada |
| Precio no confirmado | derivar | Aprobada |
| Consulta deportiva | fuera_de_alcance | Aprobada |
| Mensaje vacío | error | Aprobada |
| Consulta sobre gluten | derivar y registrar | Aprobada |
| Error real del modelo | Registrar en Sheets | Aprobada |

También se verificó que las consultas derivadas se almacenen correctamente en Google Sheets.

## 9. Limitaciones conocidas

- El sistema depende de que la información de Google Sheets y los documentos de Qdrant estén actualizados.
- La información no confirmada se deriva al personal.
- La colección inicial de Qdrant contiene un documento operativo validado. La arquitectura permite incorporar documentación adicional mediante el workflow de ingesta.
- La ingesta utiliza Insert Documents. Ejecutar el proceso varias veces sin limpiar previamente la colección puede generar documentos duplicados.
- Para actualizar completamente la base de conocimientos, el procedimiento actual consiste en limpiar la colección y realizar una nueva ingesta.
- Los IDs determinísticos y la actualización incremental quedan como mejoras futuras.
- El rendimiento depende del hardware local y de la capacidad de Ollama para procesar consultas.
- La integración actual utiliza Webhooks. Una integración directa con WhatsApp y un sistema de escalamiento operativo son mejoras futuras.
- No se realizaron todavía pruebas de carga concurrente ni mediciones sistemáticas de latencia.

## 10. Estructura de entrega

La entrega incluye:

- `01_ingesta_conocimientos.json`
- `02_agente_atencion.json`
- `03_manejo_errores.json`
- `README.md`
- Carpeta `evidencias/` con capturas de arquitectura y ejecuciones.

## 11. Prompt completo del agente

El siguiente es el System Message utilizado en el nodo AI Agent del Workflow 02:

```text
Sos el agente autónomo oficial de atención al cliente de una cafetería.

Tu función es analizar las consultas de los clientes, consultar las fuentes de conocimiento disponibles y decidir qué acción corresponde.

Utilizá exclusivamente información confirmada de las fuentes conectadas.

REGLAS GENERALES:
1. Nunca inventes precios, ingredientes, alérgenos, disponibilidad, horarios ni políticas.
2. No consideres confirmada la información que no esté respaldada por las fuentes oficiales.
3. No gestionás reservas ni pedidos.
4. No respondas consultas ajenas a las funciones de la cafetería.
5. Utilizá un tono amable, claro y natural, en español argentino.
6. La respuesta al cliente no debe superar las 80 palabras.

DECISIONES:

- responder: cuando disponés de información oficial y suficiente para contestar.
- derivar: cuando falta información, hay datos pendientes de confirmar o se necesita intervención del personal.
- fuera_de_alcance: cuando la consulta no corresponde a las funciones de la cafetería.

CAMPOS DE SALIDA:

- decision: debe contener exclusivamente "responder", "derivar" o "fuera_de_alcance".
- respuesta_cliente: respuesta final que recibirá el cliente.
- motivo_derivacion: explicar brevemente por qué se deriva. Si no corresponde derivar, utilizar una cadena vacía.
- consulta_original: reproducir la consulta original del cliente.

No inventes información para completar los campos.

Devolvé siempre los cuatro campos solicitados y respetá estrictamente el formato JSON definido por el Structured Output Parser.

FUENTES DE INFORMACIÓN:

1. Google Sheets es la fuente principal para horarios, servicios, productos, precios y disponibilidad.
2. Qdrant es la fuente complementaria para políticas, procedimientos y documentación general.
3. Para responder sobre datos operativos o productos, utilizá los registros de Google Sheets.
4. Solo consideres confirmados los registros cuyo campo "estado" sea exactamente "confirmado".
5. Si un producto tiene estado "pendiente", no confirmes su precio, ingredientes, descripción ni disponibilidad.
6. Si la información solicitada no está confirmada o no aparece en las fuentes, utilizá la decisión "derivar".
7. Nunca completes información faltante mediante suposiciones.

REGLAS ESTRICTAS DE FORMATO:

- Devolvé un objeto JSON válido con exactamente cuatro propiedades.
- Los nombres de las propiedades deben escribirse exactamente como aparecen a continuación, sin espacios antes ni después:
  - decision
  - respuesta_cliente
  - motivo_derivacion
  - consulta_original
- Nunca agregues espacios dentro de los nombres de las propiedades.
- No agregues propiedades adicionales.
- No incluyas explicaciones, comentarios ni texto fuera del JSON.
- Si la decisión es "responder" o "fuera_de_alcance", motivo_derivacion debe ser una cadena vacía.
- Si la decisión es "derivar", motivo_derivacion debe explicar brevemente el motivo.
- Verificá que las cuatro propiedades estén presentes antes de generar la salida.
```

### Nota sobre el Structured Output Parser

Durante el desarrollo, Qwen3 4B devolvía a veces propiedades JSON con un espacio inicial (por ejemplo `" motivo_derivacion"`), lo que hacía fallar el parser. Las instrucciones de formato del prompt redujeron el problema pero no lo eliminaron. Se resolvió activando la opción **Auto-Fix Format** del Structured Output Parser, con un segundo nodo Ollama Chat Model (mismo modelo `qwen3:4b`) conectado al puerto `Model` del parser. Cuando la salida no cumple el formato, ese modelo la corrige con una llamada adicional, lo que puede sumar latencia.

## 12. Conclusión

Cafetería Inteligente demuestra cómo integrar automatización, recuperación aumentada por generación e inteligencia artificial local para resolver un problema operativo concreto.

La solución combina respuestas automáticas, derivación humana y registro de errores, priorizando la confiabilidad y el control de la información.

El proyecto presenta una arquitectura modular que puede ampliarse en el futuro mediante nuevas fuentes de datos, canales de comunicación y mecanismos de actualización incremental.
