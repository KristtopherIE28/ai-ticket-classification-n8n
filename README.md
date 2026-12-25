# AI Ticket Classification

Sistema de clasificación automática de solicitudes de clientes mediante inteligencia artificial, desarrollado con n8n y Groq.

## 🇪🇸 Español

### 1. Descripción del proyecto

Este proyecto automatiza la clasificación de solicitudes de clientes mediante un flujo de trabajo en n8n que utiliza un modelo de inteligencia artificial para identificar la categoría, prioridad y justificación de cada mensaje.

La solución valida las entradas, verifica la estructura y los valores de la respuesta del modelo, identifica los casos que requieren revisión humana y almacena los resultados en una Data Table de n8n.

Es un prototipo funcional ejecutado localmente, diseñado para demostrar la integración de APIs, automatización de procesos y validación de respuestas de IA.

### 2. Características principales

- Recepción de solicitudes mediante un webhook HTTP POST protegido con autenticación por encabezado.
- Validación de entradas y control de longitud del mensaje.
- Clasificación mediante Groq Cloud y el modelo `openai/gpt-oss-20b`.
- Respuesta estructurada en JSON.
- Validación sintáctica y semántica de la respuesta del modelo.
- Detección de resultados que requieren revisión humana.
- Manejo de errores de comunicación con el proveedor de IA.
- Persistencia de resultados en n8n Data Tables.
- Pruebas funcionales con Postman y evidencias de ejecución.

### 3. Arquitectura y flujo de trabajo

```mermaid
flowchart TD
    A[Postman] --> B[Webhook n8n]
    B --> C[Validate Input]
    C --> D{Input Valid?}
    D -->|No| E[Respond - Invalid Input]
    D -->|Sí| F[Classify with Groq]
    F -->|Success| G[Parse and Validate AI Response]
    F -->|Error| H[Handle Groq Request Error]
    G --> I[Determine Human Review]
    H --> I
    I --> J[Insert Classification Row]
    J --> K[Respond - Classification Result]
    E --> L[HTTP 400]
    K --> M[HTTP 200]
```




### 4. Tecnologías utilizadas
| Tecnología | Función |
|---|---|
| n8n Community | Orquestación y automatización |
| Groq Cloud | Proveedor de inferencia de IA |
| `openai/gpt-oss-20b` | Modelo de clasificación |
| Postman | Pruebas y validación de la API |
| n8n Data Tables | Almacenamiento de resultados |
| JavaScript | Validación y procesamiento de datos |
| Docker | Entorno de ejecución de n8n |

### 5. Requisitos previos

Para ejecutar el proyecto se necesita:

- Una instancia de n8n Community Edition.
- Groq Cloud y una API key propia.
- Postman.
- Una Data Table de n8n llamada `ticket_classifications`.
- Credenciales configuradas en n8n para la autenticación del webhook y Groq.

El proyecto fue desarrollado y probado con n8n Community 2.46.6, ejecutado localmente mediante Docker.

### 6. Instalación y configuración

1. Descarga o clona este repositorio.
2. Importa `workflow/AI_Ticket_Classification.json` en n8n.
3. Crea una Data Table llamada `ticket_classifications` con las columnas descritas en la sección de almacenamiento.
4. Configura una credencial Header Auth para el webhook, utilizando el encabezado `x-api-key`.
5. Configura una credencial HTTP Bearer Auth con tu propia API key de Groq.
6. En el nodo `Classify with Groq`, selecciona la credencial de Groq.
7. En el nodo `Insert Classification Row`, selecciona la Data Table creada en tu instancia.
8. Importa la colección `postman/AI_Ticket_Classification.postman_collection.json` en Postman.
9. Configura localmente la variable `n8n_webhook_key` con el mismo valor utilizado en la credencial Header Auth de n8n.

La copia pública del workflow no incluye credenciales ni el identificador interno de la Data Table. Por ello, es necesario completar esas configuraciones después de importarla.

El workflow se exporta inactivo. Para utilizar la URL de prueba, inicia la escucha de eventos de prueba en n8n. Para utilizar la URL de producción, activa el workflow y configura la URL correspondiente.

### 7. Uso de la API

**Método:** `POST`

**URL de prueba:**

`http://localhost:5678/webhook-test/ai-ticket-classification`

**Encabezados:**

| Header | Valor |
|---|---|
| Content-Type | application/json |
| x-api-key | Tu clave local de autenticación |

**Cuerpo de la solicitud:**

```json
{
  "message": "No puedo acceder a mi cuenta desde esta mañana y necesito emitir una factura hoy."
}
```

**Respuesta satisfactoria:** HTTP 200.

La respuesta incluye el identificador de solicitud, fecha de recepción, categoría, prioridad, justificación, confianza estimada, indicador de revisión humana, motivo de revisión y modelo utilizado.

Las entradas inválidas devuelven HTTP 400. Las solicitudes sin autenticación válida son rechazadas mediante HTTP 403.

### 8. Taxonomía de clasificación

**Categorías:**

| Categoría | Descripción |
|---|---|
| `soporte_tecnico` | Problemas técnicos, acceso, funcionamiento o errores. |
| `facturacion` | Facturas, pagos, cobros y asuntos financieros relacionados. |
| `ventas` | Consultas comerciales, productos y contratación de servicios. |
| `reclamaciones` | Quejas e inconformidades de los clientes. |
| `consulta_general` | Consultas informativas que no pertenecen a las categorías anteriores. |
| `sin_clasificar` | Mensajes que no pueden clasificarse con suficiente claridad. |

**Prioridades:**

| Prioridad | Criterio |
|---|---|
| `critica` | Incidentes graves, interrupción generalizada o riesgo de seguridad. |
| `alta` | Bloqueo de funciones esenciales o plazo urgente justificado. |
| `normal` | Solicitudes e incidencias habituales. |
| `baja` | Consultas o solicitudes no urgentes. |
| `no_determinada` | Información insuficiente para establecer la prioridad. |

La prioridad se determina considerando el impacto y la urgencia del problema, no únicamente el tono emocional del mensaje.

### 9. Validación y revisión humana

La respuesta del modelo se procesa y valida antes de almacenarse. Se comprueba que el contenido sea JSON válido, que incluya las cuatro propiedades esperadas, que sus tipos sean correctos y que los valores pertenezcan a los dominios permitidos.

El workflow marca una solicitud para revisión humana cuando se presenta alguna de estas condiciones:

- Confianza estimada inferior a 0.70.
- Categoría `sin_clasificar`.
- Prioridad `no_determinada`.
- Mensaje con menos de 10 caracteres.
- Respuesta del modelo inválida, incompleta o con estructura incorrecta.
- Error de comunicación con el proveedor Groq.

Los registros que requieren revisión se almacenan con `review_required = true` y `status = pending_review`. Los registros que superan las validaciones se almacenan con `status = classified`.

El estado `reviewed` queda reservado para una futura resolución humana. Este prototipo registra y señala los casos pendientes, pero no implementa una interfaz de revisión ni un proceso automatizado de aprobación humana.

El valor de confianza es una estimación proporcionada por el modelo y no representa una probabilidad calibrada.

### 10. Estructura de almacenamiento

Los resultados se almacenan en una Data Table independiente denominada `ticket_classifications`.

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | Automático | Identificador interno del registro. |
| `request_id` | Texto | Identificador de ejecución de la solicitud. |
| `received_at` | Texto | Fecha de recepción en formato ISO 8601 UTC. |
| `message` | Texto | Mensaje recibido del cliente. |
| `category` | Texto | Categoría asignada. |
| `priority` | Texto | Prioridad asignada. |
| `justification` | Texto | Justificación generada por el modelo. |
| `model_confidence` | Número | Confianza estimada; puede ser nula ante errores del proveedor. |
| `review_required` | Booleano | Indica si se requiere revisión humana. |
| `review_reason` | Texto | Motivo por el que se solicita revisión. |
| `status` | Texto | Estado de clasificación o revisión. |
| `model` | Texto | Identificador del modelo utilizado. |
| `createdAt` | Automático | Fecha de creación del registro. |
| `updatedAt` | Automático | Fecha de actualización del registro. |

### 11. Pruebas y evidencias

El proyecto fue sometido a seis pruebas de validación de entrada y autenticación, cinco pruebas de revisión humana y cinco pruebas integrales de extremo a extremo.

**Resultados de las pruebas integrales:**

| Prueba | Escenario | Resultado |
|---|---|---|
| E2E01 | Clasificación válida y almacenamiento. | Aprobada - HTTP 200. |
| E2E02 | Solicitud que requiere revisión humana. | Aprobada - HTTP 200. |
| E2E03 | Error de comunicación con Groq. | Aprobada - error gestionado y registrado. |
| E2E04 | Recuperación del proveedor de IA. | Aprobada - HTTP 200. |
| E2E05 | Entrada inválida sin persistencia. | Aprobada - HTTP 400. |

**Resultado global:** 5 de 5 pruebas integrales aprobadas.

**Colección Postman:** [AI Ticket Classification](postman/AI_Ticket_Classification.postman_collection.json). Incluye 6 solicitudes y 11 ejemplos de respuesta.

**Workflow exportado:** [AI Ticket Classification](workflow/AI_Ticket_Classification.json).

**Evidencias de validación de entrada y autenticación:**

- [T01 - Valid Message - 202](<Images/T01_Webhook_ValidMessage_Accepted_HTTP-202.png>)
- [T02 - Empty Message - 400](<Images/T02_Webhook_EmptyMessage_Rejected_HTTP-400.png>)
- [T03 - Message without ownership - 400](<Images/T03_Webhook_MissingMessageField_Rejected_HTTP-400.png>)
- [T04 - Numeric Message - 400](<Images/T04_Webhook_NonStringMessage_Rejected_HTTP-400.png>)
- [T05 - Message Out of Range - 400](<Images/T05_Webhook_MessageExceeds5000Characters_Rejected_HTTP-400.png>)
- [T06 - Without Authentication - 403](<Images/T06_Webhook_MissingAPIKey_Rejected_HTTP-403.png>)

**E2E01 - Clasificación válida:**

- [Respuesta Postman](Images/E2E01_Postman_ValidClassificationResponse_HTTP-200.png)
- [Ejecución n8n](Images/E2E01_n8n_SuccessfulClassificationWorkflowExecution.png)
- [Data Table - Fragmento 1](Images/E2E01_DataTable_ClassificationRecord_Part-01.png)
- [Data Table - Fragmento 2](Images/E2E01_DataTable_ClassificationRecord_Part-02.png)
- [Data Table - Fragmento 3](Images/E2E01_DataTable_ClassificationRecord_Part-03.png)

**E2E02 - Revisión humana:**

- [Respuesta Postman](Images/E2E02_Postman_HumanReviewRequiredResponse_HTTP-200.png)
- [Ejecución n8n](Images/E2E02_n8n_HumanReviewWorkflowExecution.png)
- [Data Table - Fragmento 1](Images/E2E02_DataTable_PendingReviewRecord_Part-01.png)
- [Data Table - Fragmento 2](Images/E2E02_DataTable_PendingReviewRecord_Part-02.png)
- [Data Table - Fragmento 3](Images/E2E02_DataTable_PendingReviewRecord_Part-03.png)

**E2E03 - Error del proveedor Groq:**

- [Respuesta Postman](Images/E2E03_Postman_GroqProviderErrorHandledResponse_HTTP-200.png)
- [Ejecución n8n](Images/E2E03_n8n_GroqProviderErrorHandlingExecution.png)
- [Data Table - Fragmento 1](Images/E2E03_DataTable_GroqProviderErrorRecord_Part-01.png)
- [Data Table - Fragmento 2](Images/E2E03_DataTable_GroqProviderErrorRecord_Part-02.png)
- [Data Table - Fragmento 3](Images/E2E03_DataTable_GroqProviderErrorRecord_Part-03.png)

**E2E04 - Recuperación del proveedor:**

- [Respuesta Postman](Images/E2E04_Postman_GroqProviderRecoveryResponse_HTTP-200.png)
- [Ejecución n8n](Images/E2E04_n8n_ProviderRecoveryWorkflowExecution.png)
- [Data Table - Fragmento 1](Images/E2E04_DataTable_RecoveryClassificationRecord_Part-01.png)
- [Data Table - Fragmento 2](Images/E2E04_DataTable_RecoveryClassificationRecord_Part-02.png)
- [Data Table - Fragmento 3](Images/E2E04_DataTable_RecoveryClassificationRecord_Part-03.png)

**E2E05 - Entrada inválida y ausencia de persistencia:**

- [Respuesta Postman](Images/E2E05_Postman_EmptyMessageRejectedResponse_HTTP-400.png)
- [Ejecución n8n](Images/E2E05_n8n_InvalidInputValidationExecution_HTTP-400.png)
- [Data Table - Sin inserción](Images/E2E05_DataTable_NoRecordInsertedAfterInvalidInput.png)

Los tres fragmentos de las capturas de Data Table son partes complementarias de una misma evidencia y permiten visualizar las columnas de la tabla.

### 12. Seguridad

- Las credenciales de Groq y del webhook se almacenan en el gestor de credenciales de n8n.
- Los archivos públicos exportados no contienen referencias a credenciales ni identificadores internos de webhook.
- El identificador interno de la Data Table se elimina de la copia pública del workflow.
- Las variables y claves de Postman deben configurarse localmente y nunca publicarse en el repositorio.
- No se deben incluir claves API, contraseñas, archivos `.env` ni datos personales reales.
- Se recomienda utilizar información ficticia durante las pruebas y demostraciones.

### 13. Limitaciones y mejoras futuras

**Limitaciones actuales:**

- Prototipo ejecutado localmente, no preparado para producción.
- Dependencia de la disponibilidad, cuotas y límites del proveedor Groq.
- Clasificación probabilística mediante una única llamada al modelo.
- Confianza estimada no calibrada.
- La revisión humana se identifica y registra, pero no dispone de una interfaz de gestión.

**Mejoras futuras:**

- Implementar una interfaz para gestionar solicitudes pendientes de revisión.
- Incorporar métricas de precisión y evaluación periódica de las clasificaciones.
- Registrar decisiones humanas para mejorar la taxonomía y los criterios de clasificación.
- Añadir mecanismos de monitoreo y observabilidad.
- Evaluar estrategias de reintento y proveedores alternativos.

### Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para conocer sus condiciones.

## 🇬🇧 English

### 1. Project Overview

This project automates customer request classification through an n8n workflow that uses an artificial intelligence model to identify the category, priority, and justification of each message.

The solution validates incoming requests, checks the structure and values of the model response, identifies cases requiring human review, and stores the results in an n8n Data Table.

It is a functional locally executed prototype designed to demonstrate API integration, process automation, and AI response validation.

### 2. Key Features

- Receives customer requests through an HTTP POST webhook protected by header authentication.
- Validates incoming data and enforces message length limits.
- Classifies requests using Groq Cloud and the `openai/gpt-oss-20b` model.
- Produces structured JSON responses.
- Performs syntactic and semantic validation of model responses.
- Detects results requiring human review.
- Handles communication errors with the AI provider.
- Stores classification results in n8n Data Tables.
- Includes functional tests using Postman and execution evidence.

### 3. Architecture and Workflow

```mermaid
flowchart TD
    A[Postman] --> B[n8n Webhook]
    B --> C[Validate Input]
    C --> D{Input Valid?}
    D -->|No| E[Respond - Invalid Input]
    D -->|Yes| F[Classify with Groq]
    F -->|Success| G[Parse and Validate AI Response]
    F -->|Error| H[Handle Groq Request Error]
    G --> I[Determine Human Review]
    H --> I
    I --> J[Insert Classification Row]
    J --> K[Respond - Classification Result]
    E --> L[HTTP 400]
    K --> M[HTTP 200]
```

### 4. Technology Stack

| Technology | Purpose |
|---|---|
| n8n Community | Workflow orchestration and automation |
| Groq Cloud | AI inference provider |
| `openai/gpt-oss-20b` | Classification model |
| Postman | API testing and validation |
| n8n Data Tables | Classification result storage |
| JavaScript | Data validation and processing |
| Docker | n8n execution environment |

### 5. Prerequisites

The following components are required to run the project:

- An n8n Community Edition instance.
- A Groq Cloud account and personal API key.
- Postman.
- An n8n Data Table named `ticket_classifications`.
- Credentials configured in n8n for webhook authentication and Groq.

The project was developed and tested using n8n Community 2.46.6, running locally through Docker.

### 6. Installation and Configuration

1. Download or clone this repository.
2. Import `workflow/AI_Ticket_Classification.json` into n8n.
3. Create a Data Table named `ticket_classifications` with the columns described in the data storage section.
4. Configure a Header Auth credential for the webhook, using the `x-api-key` header.
5. Configure an HTTP Bearer Auth credential with your own Groq API key.
6. Select the Groq credential in the `Classify with Groq` node.
7. Select the Data Table created in your instance in the `Insert Classification Row` node.
8. Import `postman/AI_Ticket_Classification.postman_collection.json` into Postman.
9. Configure the `n8n_webhook_key` variable locally with the same value used in the n8n Header Auth credential.

The public workflow export does not include credentials or the internal Data Table identifier. These settings must therefore be completed after importing the workflow.

The exported workflow is inactive. To use the test URL, start listening for test events in n8n. To use the production URL, activate the workflow and configure the corresponding URL.

### 7. API Usage

**Method:** `POST`

**Test URL:**

`http://localhost:5678/webhook-test/ai-ticket-classification`

**Headers:**

| Header | Value |
|---|---|
| Content-Type | application/json |
| x-api-key | Your local authentication key |

**Request body:**

```json
{
  "message": "I cannot access my account since this morning and need to issue an invoice today."
}
```

**Successful response:** HTTP 200.

The response includes the request identifier, reception timestamp, category, priority, justification, estimated confidence, human review indicator, review reason, and model used.

Invalid input returns HTTP 400. Requests without valid authentication are rejected with HTTP 403.

### 8. Classification Taxonomy

**Categories:**

| Category | Description |
|---|---|
| `soporte_tecnico` | Technical issues, account access, functionality, or errors. |
| `facturacion` | Invoices, payments, charges, and related financial matters. |
| `ventas` | Commercial inquiries, products, and service purchases. |
| `reclamaciones` | Customer complaints and expressions of dissatisfaction. |
| `consulta_general` | General inquiries that do not fit the other categories. |
| `sin_clasificar` | Messages that cannot be classified with sufficient clarity. |

**Priorities:**

| Priority | Criteria |
|---|---|
| `critica` | Severe incidents, widespread service disruption, or security risks. |
| `alta` | Essential functionality blocked or a justified urgent deadline. |
| `normal` | Routine requests and incidents. |
| `baja` | Non-urgent inquiries or requests. |
| `no_determinada` | Insufficient information to determine priority. |

Priority is determined by considering the impact and urgency of the issue, rather than relying solely on the emotional tone of the message.

### 9. Validation and Human Review

The model response is processed and validated before storage. The workflow checks that the content is valid JSON, includes the four expected properties, uses the correct data types, and contains values within the permitted domains.

A request is flagged for human review when any of the following conditions occurs:

- Estimated confidence below 0.70.
- Category `sin_clasificar`.
- Priority `no_determinada`.
- Message shorter than 10 characters.
- Invalid, incomplete, or incorrectly structured model response.
- Communication error with the Groq provider.

Records requiring review are stored with `review_required = true` and `status = pending_review`. Records that pass validation are stored with `status = classified`.

The `reviewed` status is reserved for a future human resolution process. This prototype records and flags pending cases, but does not implement a review interface or automated human approval workflow.

The confidence value is an estimate provided by the model and does not represent a calibrated probability.

### 10. Data Storage Structure

Results are stored in an independent n8n Data Table named `ticket_classifications`.

| Field | Type | Description |
|---|---|---|
| `id` | Automatic | Internal record identifier. |
| `request_id` | Text | Request execution identifier. |
| `received_at` | Text | Reception timestamp in UTC ISO 8601 format. |
| `message` | Text | Customer message received. |
| `category` | Text | Assigned category. |
| `priority` | Text | Assigned priority. |
| `justification` | Text | Model-generated justification. |
| `model_confidence` | Number | Estimated confidence; may be null when the provider fails. |
| `review_required` | Boolean | Indicates whether human review is required. |
| `review_reason` | Text | Reason why human review is required. |
| `status` | Text | Classification or review status. |
| `model` | Text | Identifier of the model used. |
| `createdAt` | Automatic | Record creation timestamp. |
| `updatedAt` | Automatic | Record update timestamp. |

### 11. Testing and Evidence

The project underwent six input validation and authentication tests, five human review tests, and five end-to-end functional tests.

**End-to-end test results:**

| Test | Scenario | Result |
|---|---|---|
| E2E01 | Valid classification and data storage. | Passed - HTTP 200. |
| E2E02 | Request requiring human review. | Passed - HTTP 200. |
| E2E03 | Communication error with Groq. | Passed - error handled and recorded. |
| E2E04 | AI provider recovery. | Passed - HTTP 200. |
| E2E05 | Invalid input without persistence. | Passed - HTTP 400. |

**Overall result:** 5 out of 5 end-to-end tests passed.

**Postman collection:** [AI Ticket Classification](postman/AI_Ticket_Classification.postman_collection.json). Includes 6 requests and 11 response examples.

**Exported workflow:** [AI Ticket Classification](workflow/AI_Ticket_Classification.json).

**Input validation and authentication evidence:**

- [T01 - Valid Message - 202](<Images/T01_Webhook_ValidMessage_Accepted_HTTP-202.png>)
- [T02 - Empty Message - 400](<Images/T02_Webhook_EmptyMessage_Rejected_HTTP-400.png>)
- [T03 - Message without ownership - 400](<Images/T03_Webhook_MissingMessageField_Rejected_HTTP-400.png>)
- [T04 - Numeric Message - 400](<Images/T04_Webhook_NonStringMessage_Rejected_HTTP-400.png>)
- [T05 - Message Out of Range - 400](<Images/T05_Webhook_MessageExceeds5000Characters_Rejected_HTTP-400.png>)
- [T06 - Without Authentication - 403](<Images/T06_Webhook_MissingAPIKey_Rejected_HTTP-403.png>)

**E2E01 - Valid classification:**

- [Postman response](Images/E2E01_Postman_ValidClassificationResponse_HTTP-200.png)
- [n8n execution](Images/E2E01_n8n_SuccessfulClassificationWorkflowExecution.png)
- [Data Table - Part 1](Images/E2E01_DataTable_ClassificationRecord_Part-01.png)
- [Data Table - Part 2](Images/E2E01_DataTable_ClassificationRecord_Part-02.png)
- [Data Table - Part 3](Images/E2E01_DataTable_ClassificationRecord_Part-03.png)

**E2E02 - Human review:**

- [Postman response](Images/E2E02_Postman_HumanReviewRequiredResponse_HTTP-200.png)
- [n8n execution](Images/E2E02_n8n_HumanReviewWorkflowExecution.png)
- [Data Table - Part 1](Images/E2E02_DataTable_PendingReviewRecord_Part-01.png)
- [Data Table - Part 2](Images/E2E02_DataTable_PendingReviewRecord_Part-02.png)
- [Data Table - Part 3](Images/E2E02_DataTable_PendingReviewRecord_Part-03.png)

**E2E03 - Groq provider error:**

- [Postman response](Images/E2E03_Postman_GroqProviderErrorHandledResponse_HTTP-200.png)
- [n8n execution](Images/E2E03_n8n_GroqProviderErrorHandlingExecution.png)
- [Data Table - Part 1](Images/E2E03_DataTable_GroqProviderErrorRecord_Part-01.png)
- [Data Table - Part 2](Images/E2E03_DataTable_GroqProviderErrorRecord_Part-02.png)
- [Data Table - Part 3](Images/E2E03_DataTable_GroqProviderErrorRecord_Part-03.png)

**E2E04 - Provider recovery:**

- [Postman response](Images/E2E04_Postman_GroqProviderRecoveryResponse_HTTP-200.png)
- [n8n execution](Images/E2E04_n8n_ProviderRecoveryWorkflowExecution.png)
- [Data Table - Part 1](Images/E2E04_DataTable_RecoveryClassificationRecord_Part-01.png)
- [Data Table - Part 2](Images/E2E04_DataTable_RecoveryClassificationRecord_Part-02.png)
- [Data Table - Part 3](Images/E2E04_DataTable_RecoveryClassificationRecord_Part-03.png)

**E2E05 - Invalid input and absence of persistence:**

- [Postman response](Images/E2E05_Postman_EmptyMessageRejectedResponse_HTTP-400.png)
- [n8n execution](Images/E2E05_n8n_InvalidInputValidationExecution_HTTP-400.png)
- [Data Table - No insertion](Images/E2E05_DataTable_NoRecordInsertedAfterInvalidInput.png)

The three Data Table screenshots for each applicable test are complementary fragments of the same evidence, allowing all table columns to be viewed.

### 12. Security

- Groq and webhook credentials are stored in the n8n credential manager.
- Public exported files do not contain credential references or internal webhook identifiers.
- The internal Data Table identifier is removed from the public workflow copy.
- Postman variables and keys must be configured locally and must never be published in the repository.
- API keys, passwords, `.env` files, and real personal data must not be committed.
- Fictional information should be used during testing and demonstrations.

### 13. Limitations and Future Improvements

**Current limitations:**

- Locally executed prototype, not production-ready.
- Dependency on Groq provider availability, quotas, and rate limits.
- Probabilistic classification using a single model call.
- Estimated confidence is not calibrated.
- Human review is identified and recorded, but no management interface is provided.

**Future improvements:**

- Implement an interface to manage requests pending human review.
- Introduce classification accuracy metrics and periodic evaluation.
- Record human decisions to improve the taxonomy and classification criteria.
- Add monitoring and observability mechanisms.
- Evaluate retry strategies and alternative AI providers.

### License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for its terms.
