---
description: >-
  Conecta Vambe con Envíame para que tu asistente pueda consultar el estado de
  envío de cualquier pedido directamente desde la conversación, usando los
  principales couriers del mercado.
---

# Integración con Envíame: Seguimiento de pedidos en tiempo real

Conecta Vambe con Envíame para que tu asistente pueda consultar el estado de envío de cualquier pedido directamente desde la conversación, usando los principales couriers del mercado.

### ¿Qué es Envíame y por qué integrarlo?

Envíame es una plataforma que conecta e-commerces con múltiples transportistas (couriers), permitiendo **rastrear envíos** en tiempo real desde un solo lugar. Al integrarlo en Vambe, potencias tu sistema de postventa: tu asistente podrá responder preguntas de seguimiento de pedidos con información actualizada, sin que el cliente tenga que salir de la conversación.

**Lo que obtienes con esta integración:**

* **Seguimiento multicarrier:** El asistente consulta el estado del envío a través de la red de couriers de Envíame.
* **Complemento inteligente:** Si Envíame no encuentra el estado, el sistema hace fallback automático al `get_order_status` del e-commerce conectado.
* **Postventa reforzada:** Menos tickets manuales, respuestas más precisas para tus clientes.

***

### Paso 1: Conectar Envíame en Vambe

Ve a **Conexiones → Integraciones** y haz clic en **+ Conectar nuevo**. En la categoría **Ecommerce** encontrarás **Envíame**.

<figure><img src="../.gitbook/assets/nd-conectar-ecommerce.webp" alt="Ventana Conectar integración con Envíame en la categoría Ecommerce"><figcaption></figcaption></figure>

Selecciónalo y haz clic en **Conectar**. En el panel que se abre, haz clic otra vez en **Conectar** para ingresar tus credenciales.

<figure><img src="../.gitbook/assets/nd-enviame.webp" alt="Panel de Envíame con el botón Conectar"><figcaption></figcaption></figure>

***

### Paso 2: Autenticar la conexión

Se abrirá el formulario de autenticación. Debes completar dos campos:

1. **Nombre de la conexión:** Un nombre identificador, por ejemplo `demo-enviame-1`.
2. **Token:** El token de API de tu cuenta en Envíame.

💡 **¿No sabes dónde encontrar tu token?** Envíame dispone de documentación y tutoriales en su plataforma para obtenerlo. También puedes hacer clic en el enlace **"**[**¿Cómo obtener mis credenciales?**](https://app.vambeai.com/token/create?imagePath=/logos/enviame-logo.png\&integrationType=enviame\&description=enviame_description\&fields=name,token\&videoPath=https://assets.vambe.ai/videos/enviame-api-key-demo-2.mp4\&integrationTitle=Enviame)**"** dentro del mismo formulario.

Una vez completados los campos, haz clic en **Siguiente**. La conexión quedará autenticada y lista para usarse.

<figure><img src="../.gitbook/assets/nd-env-token.webp" alt="Formulario para conectar Envíame con el nombre de la conexión y el token" width="400"><figcaption></figcaption></figure>

***

### Paso 3: Vincular Envíame a la función "Get Order Status"

Con la conexión creada, el siguiente paso es asociarla al asistente que consulta el estado de pedidos.

1. En **Construir → Asistentes**, haz clic en **Editar** en tu asistente de e-commerce.
2. En **Casos posibles** o en **Pasos a seguir**, agrega la función **Get order status** (también llamada _Obtener Estado de Orden_) donde el cliente pregunta por su pedido.

<figure><img src="../.gitbook/assets/nd-env-caso.webp" alt="Bloque Casos posibles con la función Get order status cuando el cliente pregunta por su pedido"><figcaption></figcaption></figure>

3. Haz clic en el ícono de configuración (⚙️) junto a **Get order status**.

***

### Paso 4: Configurar el proveedor de seguimiento

Dentro del modal de configuración de la función verás los campos habituales (Nombre, Descripción, E-commerce) y también:

* **Proveedor de seguimiento (opcional):** Selecciona aquí la conexión de Envíame que creaste en el paso anterior (ej. `demo-enviame-1`).

Haz clic en **Guardar**.

<figure><img src="../.gitbook/assets/nd-env-funcion.webp" alt="Función Obtener Estado de Orden con Envíame como proveedor de seguimiento" width="520"><figcaption></figcaption></figure>

***

### ¿Cómo funciona la lógica de consulta?

Una vez configurado, el asistente sigue este orden al recibir una pregunta sobre el estado de un pedido:

1. **Primero consulta Envíame** usando el número de orden y el proveedor configurado.
2. **Si Envíame no tiene datos disponibles**, hace fallback y consulta el estado directamente desde el e-commerce conectado.

Esto garantiza que el cliente siempre reciba la información más precisa posible, aprovechando la red de couriers de Envíame cuando está disponible.

***

### Avisa cada cambio sin que te pregunten

Con Envíame conectado, también puedes escribirle al comprador cuando su pedido está en tránsito, listo para retiro o tuvo un problema en la entrega. Configúralo con un workflow siguiendo la guía de [Avisos de estado de envío](avisos-de-estado-de-envio-informa-a-tu-comprador-sin-que-tenga-que-preguntar.md).
