# Workflows: Automatización Avanzada

Los **Workflows** son el motor de automatización de Vambe. Similar a herramientas como Zapier, esta funcionalidad te permite crear cadenas de "Causa y Efecto" dentro de Vambe.

**¿Para qué sirven?** Desde enviar un mensaje de "Fuera de Horario" los fines de semana, hasta encuestar a un cliente 4 días después de una compra en Shopify. Si ocurre "X", Vambe hará "Y".

<figure><img src=".gitbook/assets/nd-flows.webp" alt="Sección Workflows dentro de Construir, con el listado de flows y el botón Crear Flow"><figcaption></figcaption></figure>

***

#### 1. Estructura de un Workflow

Para crear uno, ve a **Construir → Workflows** en el menú lateral izquierdo y haz clic en **Crear Flow**. Puedes partir de una plantilla o de cero, conversando con **PandAI** o editando a mano en la vista **Manual**. Nada se guarda hasta que tú lo confirmas. Aprende a pedirle a PandAI que lo construya, lo corrija o explique por qué falló en [Crea y edita tus workflows con PandAI](crea-y-edita-tus-workflows-con-pandai.md).

Un flujo se compone de tres piezas clave:

1. **Trigger (Gatillante)**: El evento que inicia todo (Ej: "Se asignó una etiqueta").
2. **Condición (Filtro)**: Reglas opcionales para decidir si avanzar o no (Ej: "¿Es fin de semana?").
3. **Acción**: Lo que el sistema hará (Ej: "Enviar mensaje").

***

#### 2. Selecciona tu Trigger (Gatillante)

Lo primero es definir qué debe pasar para que el flujo se active. Vambe ofrece una gran variedad de gatillantes nativos:

**Datos de Contacto/Ticket:**

* **Etiqueta asignada:** Ej: Si etiquetan a alguien como "VIP".
* **Campos actualizados:** Ej: Si cambia el estado de un pedido.
* **Ejecutivo asignado:** Cuando se asigna un ejecutivo al ticket.
* **Lead score asignado:** Cuando cambia el puntaje del lead.
* **Monto del ticket actualizado:** Cuando se modifica el monto.
* **Estado del ticket cambiado:** Cuando el ticket pasa a ganado, perdido, etc.

**Eventos de Embudo:**

* **Ingreso a etapa / Salida de etapa:** Se activa cuando un ticket entra o sale de una etapa específica.

**CRM:**

* **Cambio de Etapa CRM (Nuevo):** Se activa cuando un contacto cambia de etapa en HubSpot, Pipedrive o Salesforce.

**E-commerce y Agendamiento (Evento Capturado):** Fundamental para Shopify/WooCommerce. Se activa cuando se crea una orden (Order Created), se recupera un carrito, o se agenda una cita.

* **Reunión agendada, reagendada, confirmada o cancelada:** Se eligen en **Evento capturado** y corresponden a las reuniones del [bloque de Calendario](https://academy.vambe.ai/asistentes-de-agendamiento/google-calendar-y-outlook-calendar/bloque-de-calendario-agenda-reuniones-con-google-calendar-y-outlook). La reunión se confirma cuando el contacto acepta la invitación en su calendario.
* **Estado de envío cambió:** Se activa cuando el pedido de un comprador avanza, por ejemplo a En tránsito o Entregado. Ver el detalle en [Avisos de estado de envío](https://academy.vambe.ai/asistente-ecommerce/parte-3-automatizaciones/avisos-de-estado-de-envio-informa-a-tu-comprador-sin-que-tenga-que-preguntar).

**Conversacional:**

* **Mensaje recibido en etapa humana:** Ideal para auto-respuestas cuando el ejecutivo no está.
* **Mensaje enviado por un humano:** Se activa cuando un ejecutivo envía un mensaje.
* **NPS/CSAT respondido:** Para tomar acciones según la calificación del cliente.
* **Llamada finalizada:** Cuando termina una llamada con el contacto.
* **Llamada entrante (Nuevo):** Se activa en cuanto entra una llamada a uno de los teléfonos de voz que selecciones — antes de que la llamada se conecte con nadie. Ver el detalle en [Cómo armar lógica de Call Center con el nodo Llamada entrante](como-armar-logica-de-call-center-con-el-nodo-llamada-entrante.md).
* **Conversación iniciada desde anuncio de WhatsApp (CTWA) (Nuevo):** Se activa apenas un contacto escribe por WhatsApp desde un anuncio Click to WhatsApp. Se elige en el trigger **Evento capturado**. Ver el detalle en [Reacciona en Workflows cuando un contacto llega desde un anuncio de WhatsApp (CTWA)](reacciona-en-workflows-cuando-un-contacto-llega-desde-un-anuncio-de-whatsapp-ctwa.md).
* **Reacción a mensaje:** Cuando el contacto reacciona a un mensaje.
* **Inactividad del contacto (Nuevo):** Se activa cuando el contacto lleva un tiempo definido sin enviar un mensaje.
* **Inactividad del agente (Nuevo):** Se activa cuando el agente lleva un tiempo definido sin responder al contacto.

**Externos y Técnicos:**

* **Webhook:** Para recibir señales de tu propio sistema.
* **Trigger Recurrente:** Para ejecutar tareas periódicas. Ej: Cada lunes a las 9 AM.
* **Typeform respondido:** Se dispara automáticamente cuando un cliente completa un formulario de Typeform.
* **Fila insertada en Google Sheet (Nuevo):** Se activa cuando se agrega una nueva fila en una hoja de cálculo de Google Sheets.
* **Flow activado por IA:** Se activa cuando una función de un asistente lo ejecuta.
* **Evento de error:** Se activa cuando ocurre un error en el flujo.

***

#### 3. Agrega Condiciones (Filtros)

Una vez activado el trigger, puedes poner "puertas" lógicas.

Tipos de condiciones disponibles:

* **Condición de Horario:** "¿Es sábado o domingo?", "¿Son pasadas las 18:00?".
* **Condición de Metadatos:** "¿El precio del producto es mayor a $1.000.000?".
* **Condición de Canal:** "¿El cliente habla por Instagram o WhatsApp?".
* **Evaluar con IA:** Usar inteligencia artificial para decidir si el cliente cumple un requisito complejo.
* **Condición Aleatoria:** Dividir el tráfico 50/50 (A/B Testing).
* **Condición por evento:** Evalúa si el contacto tuvo un evento determinado en un período de tiempo. Ej: "¿Tuvo una conversación iniciada desde un anuncio de WhatsApp (CTWA) en los últimos 7 días?" —ver [Reacciona en Workflows cuando un contacto llega desde un anuncio de WhatsApp (CTWA)](reacciona-en-workflows-cuando-un-contacto-llega-desde-un-anuncio-de-whatsapp-ctwa.md).
* **Condición de secuencia (Nuevo):** Ramifica el flujo según cómo terminó un nodo de tipo Secuencia —ver [Secuencias: agrupa reintentos sin duplicar nodos](secuencias-agrupa-reintentos-sin-duplicar-nodos.md).

***

#### 4. Ejecuta Acciones

Finalmente, define qué hará Vambe. Puedes encadenar múltiples acciones una tras otra.

#### Contacto / Ticket

* **Asignar etiqueta** / **Desasignar etiqueta**
* **Cambiar etapa**
* **Actualizar campos**
* **Asignar ejecutivo** / **Desasignar ejecutivos**
* **Notificar ejecutivos asignados**
* **Marcar como ganado o perdido**
* **Cerrar ticket** / **Abrir ticket**
* **Obtener o crear contacto**
* **Actualizar monto del ticket**

#### Conversacional

* **Contactar:** Reúne en un solo paso los mensajes, correos, SMS y llamadas, y te deja elegir por qué canal llegan. Ver [Acción Contactar](accion-contactar-llega-a-cada-persona-por-el-canal-correcto.md).
* **Enviar mensaje con IA**
* **Detener respuesta de la IA**
* **Enviar plantilla:** Envía un mensaje pre-aprobado de WhatsApp. Ideal cuando han pasado más de 24 horas desde el último mensaje del cliente.
* **Enviar plantilla de email:** Envía un correo a partir de una plantilla o redactado por un agente, con distintas opciones de destinatario.
* **Enviar archivo**
* **Enviar mensaje de voz**
* **Crear nota**
* **Enviar encuesta de feedback**
* **Enviar mensaje**
* **Enviar mensaje programado**
* **Activar llamada IA**
* **Rechazar llamada (Nuevo):** Corta la llamada entrante. Solo disponible después de un nodo **Llamada entrante**.
* **Enrutar llamada (Nuevo):** Conecta la llamada entrante con un ejecutivo o con IA. Solo aparece si activaste "Decidir el enrutamiento en este flujo" en el nodo **Llamada entrante** —ver [Cómo armar lógica de Call Center con el nodo Llamada entrante](como-armar-logica-de-call-center-con-el-nodo-llamada-entrante.md).

**Destinatarios y contenido en el nodo Enviar plantilla de email**

Al configurar esta acción, primero eliges el canal de email desde el que sale el correo. Luego defines el destinatario:

| Destinatario            | Qué hace                                                                                                                    |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Correo del contacto** | Envía el correo a la dirección del cliente asociado al ticket.                                                              |
| **Rol interno**         | Envía el correo a todos los ejecutivos que tengan el rol que selecciones.                                                   |
| **Ejecutivo asignado**  | Envía el correo a los ejecutivos asignados al ticket.                                                                       |
| **Correo interno**      | Defines manualmente los campos Para, CC y CCO. Solo admite direcciones internas: no permite ingresar el correo del cliente. |

<figure><img src=".gitbook/assets/nd-wf-email-dest.webp" alt="Opciones de destinatario: Correo del contacto, Rol interno, Ejecutivo asignado y Correo interno" width="420"><figcaption></figcaption></figure>

Para el contenido, puedes elegir una **plantilla** ya creada o pedirle a un **agente** que redacte el correo. Si eliges que lo escriba un agente, tú defines el asunto y le das instrucciones sobre qué debe incluir el mensaje. También puedes elegir qué agente redacta el correo; si dejas el campo vacío, Vambe usa el agente asignado a la etapa donde está el ticket. Cuando el workflow se ejecuta a partir de un evento dentro de una conversación, el agente redacta el correo con el contexto de esa conversación.

<figure><img src=".gitbook/assets/nd-wf-email.webp" alt="Acción Enviar plantilla de email con el canal, el destinatario, el contenido y la vista previa de la plantilla"><figcaption></figcaption></figure>

#### CRM

* **Obtener ID de deal CRM**
* **Obtener ID de contacto CRM**
* **Asignar ID de entidad CRM**
* **Asignar ID de contacto CRM**

#### General

* **Enviar webhook**
* **Ejecutar función de IA**
* **Crear tarea**
* **Agregar fila a Google Sheet**
* **Ejecutar código**
* **Espera**
* **Secuencia (Nuevo):** Agrupa varios nodos que se ejecutan en orden, con esperas y condiciones de salida configurables entre cada uno —ideal para lógicas de reintento. Ver [Secuencias: agrupa reintentos sin duplicar nodos](secuencias-agrupa-reintentos-sin-duplicar-nodos.md).
* **Cancelar flujo programado**
* **Detener flujo**

**Desasignar ejecutivos y el SLA**

En la acción **Desasignar ejecutivos** puedes activar **Contar como atendido por el ejecutivo que se desasigna (SLA)**. Úsalo cuando el ejecutivo ya hizo su parte y el flujo libera el ticket: la desasignación cuenta como respuesta y no queda como un incumplimiento.

<figure><img src=".gitbook/assets/ch-10-desasignar.webp" alt="Acción Desasignar ejecutivos con la opción de contar como atendido"><figcaption></figcaption></figure>

**Cancelación inteligente en el nodo Espera**

El nodo de Espera cuenta con opciones de cancelación automática.

| Opción de cancelación               | Cuándo usarla                                             |
| ----------------------------------- | --------------------------------------------------------- |
| **Cancelar al cambiar de etapa**    | Si el ticket se mueve a otra etapa, la espera se detiene. |
| **Cancelar si el contacto escribe** | Si el cliente responde durante la espera, se cancela.     |
| **Cancelar si un agente escribe**   | Si un agente interviene manualmente, el flujo se detiene. |

***

#### Ejemplos de uso ("Recetas")

#### 1. Reactivar cliente inactivo sin interrumpir si ya respondió

**Trigger:** Inactividad del contacto (30 min, etapa: Calificación) **Espera:** 5 minutos → Cancelar si el contacto escribe **Acción:** Enviar mensaje con IA → reactivar la conversación.

***

#### 2. Agente que no responde → Reasignación automática

**Trigger:** Inactividad del agente (4 horas) **Acción 1:** Desasignar ejecutivos **Acción 2:** Asignar etiqueta Sin atención **Acción 3:** Asignar ejecutivo (balanceado) **Acción 4:** Crear nota.

***

#### 3. Post-venta inteligente: encuesta + oferta de recompra

**Trigger:** Evento capturado (Order Created) **Espera:** 4 días **Acción 1:** Enviar encuesta de feedback (NPS) **Trigger 2:** NPS/CSAT respondido **Condición:** ¿Puntaje mayor a 8? **Acción 2 (Sí):** Enviar plantilla con oferta de recompra.

***

#### 4. Lead scoring automático con alerta al mejor agente

**Trigger:** Monto del ticket actualizado **Condición:** Monto mayor a $1.000.000 **Acción 1:** Cambiar etapa a Prioritario **Acción 2:** Asignar ejecutivo senior **Acción 3:** Crear tarea de llamada **Acción 4:** Agregar fila a Google Sheet.

***

#### 5. Cierre automático de tickets abandonados + registro

**Trigger:** Inactividad del contacto (2 días) **Acción 1:** Marcar como perdido **Acción 2:** Asignar etiqueta Abandonado **Acción 3:** Agregar fila a Google Sheet **Acción 4:** Cerrar ticket.

***

#### 6. Automatización por cambio de etapa en el CRM

**Trigger:** Cambio de Etapa CRM **Acción 1:** Enviar plantilla de bienvenida **Acción 2:** Cambiar etapa **Acción 3:** Crear tarea de llamada de bienvenida.

***

#### 7. Automatización para clientes problemáticos: Alerta y seguimiento

**Trigger:** Etiqueta asignada Cliente Problemático **Acción 1:** Asignar ejecutivo de Soporte Senior **Acción 2:** Crear nota **Acción 3:** Enviar mensaje con IA para desescalar **Acción 4:** Agregar fila a Google Sheet.

***

#### 8. Ingreso de leads desde una planilla de Google Sheets

**Trigger:** Fila insertada en Google Sheet **Acción 1:** Obtener o crear contacto **Acción 2:** Enviar plantilla de bienvenida **Acción 3:** Asignar etiqueta **Acción 4:** Asignar ejecutivo (balanceado).

***

#### 9. Reintentos de contacto sin duplicar nodos (Nuevo)

**Trigger:** Etiqueta asignada **Acción:** Secuencia — Activar llamada IA (condición de salida: llamada contestada, espera 1 minuto si no) × 3 intentos **Condición de secuencia:** ¿Condición cumplida o Finalizada? Ver el detalle completo en [Secuencias: agrupa reintentos sin duplicar nodos](secuencias-agrupa-reintentos-sin-duplicar-nodos.md).

***

#### 10. Enrutamiento de llamadas entrantes según etapa (Nuevo)

**Trigger:** Llamada entrante (decidir el enrutamiento en este flujo activado) **Condición:** Condición de etapa — ¿Está en una etapa humana? **Acción (Si):** Cambiar etapa a una etapa con IA → Enrutar llamada **Acción (No):** Rechazar llamada. Ver el detalle completo en [Cómo armar lógica de Call Center con el nodo Llamada entrante](como-armar-logica-de-call-center-con-el-nodo-llamada-entrante.md).

Puedes combinar esta lógica con otros nodos. En este ejemplo, un **Menú IVR** le pregunta al cliente si quiere hablar con un ejecutivo o con la IA antes de enrutar la llamada:

<figure><img src=".gitbook/assets/nd-wf-llamada.webp" alt="Workflow de llamada entrante con condición de etapa, menú IVR, cambio de etapa, enrutar y rechazar llamada"><figcaption></figcaption></figure>

***

#### 11. Bienvenida y etiquetado de leads que llegan desde un anuncio (Nuevo)

**Trigger:** Evento capturado — Conversación iniciada desde anuncio de WhatsApp (CTWA) **Acción 1:** Asignar etiqueta Lead de pauta **Acción 2:** Asignar ejecutivo de ventas **Acción 3:** Enviar mensaje con IA con la bienvenida de la campaña. Ver el detalle completo en [Reacciona en Workflows cuando un contacto llega desde un anuncio de WhatsApp (CTWA)](reacciona-en-workflows-cuando-un-contacto-llega-desde-un-anuncio-de-whatsapp-ctwa.md).

***

#### 12. Modo Test

Antes de lanzar tu workflow al público, utiliza el Modo Test para simular una conversación y ver paso a paso cómo se activan los triggers y si las condiciones se cumplen o fallan.

***

#### 13. Revisa la salud de tus workflows

Una vez activo, cada workflow muestra un estado según sus ejecuciones de los últimos 7 días, para que detectes a tiempo los que fallan. Revisa cómo interpretarlo, y qué hacer con las ejecuciones en espera al desactivar uno, en [Salud de tus workflows](salud-de-tus-workflows-detecta-fallas-y-controla-las-ejecuciones-en-espera.md).
