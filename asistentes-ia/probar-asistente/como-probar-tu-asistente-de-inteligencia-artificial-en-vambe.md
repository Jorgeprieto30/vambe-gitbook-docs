# ¿Cómo probar tu asistente de inteligencia artificial en Vambe?

## ¿Cómo probar tu asistente de inteligencia artificial en Vambe?

Antes de probar, su asistente debe estar completamente creado y configurado.

En Vambe existen varias formas de probar cómo responde su IA, dependiendo de si quiere evaluar una sola inteligencia artificial, todo el embudo o hacer simulaciones avanzadas. A continuación, le explicamos cada una.

***

{% stepper %}
{% step %}
**Probar una inteligencia artificial individual**

Esta opción sirve cuando quiere evaluar solo un asistente en particular, aislado del resto del embudo.

**¿Cómo hacerlo?**

[Debe ingresar al asistente](https://academy.vambe.ai/asistentes-ia/como-armar-los-bloques/como-ingresar-al-asistente-de-inteligencia-artificial)

**Probar el asistente**

Una vez dentro del asistente, haga clic en el **ícono de chat**, arriba a la derecha.

<figure><img src="../.gitbook/assets/nd-asistente-chat.webp" alt="Chat de prueba dentro del asistente, con el ícono de chat destacado"><figcaption></figcaption></figure>

Al hacer clic:

* Podrá enviar mensajes de prueba directamente a ese asistente.
* Simulará conversaciones como si ese asistente estuviera atendiendo un cliente real, pero solo dentro de esa etapa.

**Consideraciones importantes**

* Esta prueba sirve únicamente para asistentes aislados.
* Si su embudo usa varias inteligencias artificiales, esta prueba NO muestra cómo fluyen los clientes entre etapas.
* Es ideal para revisar errores puntuales, lógica interna o bloques específicos, así como para validar que los `guard rails` del asistente funcionan según lo esperado.
{% endstep %}

{% step %}
**Probar todo el embudo completo (sección Probar)**

Esta es la prueba más representativa del mundo real. Simula a un cliente entrando por primera vez a su embudo y avanzando etapa por etapa.

**Cómo acceder**

{% stepper %}
{% step %}
En el menú izquierdo, entre a **Construir**.
{% endstep %}

{% step %}
Seleccione la opción **Probar**.
{% endstep %}

{% step %}
En **Selecciona para probar**, elija el embudo que quiere revisar. Desde aquí mismo también puede probar un asistente específico, sin entrar a editarlo.
{% endstep %}

{% step %}
Escriba un mensaje para comenzar la prueba. A la derecha verá la información que se va recopilando, igual que en un chat real.
{% endstep %}
{% endstepper %}

<figure><img src="../.gitbook/assets/nd-construir-probar.webp" alt="Sección Probar dentro del menú Construir"><figcaption></figcaption></figure>

**¿Qué puede probar aquí?**

* El flujo completo del cliente.
* Cómo interactúan todas las inteligencias artificiales entre sí.
* Si las funciones (cambio de etapa, agendamientos, búsquedas, etiquetas, etc.) están operando correctamente.
* Qué ocurre cuando el cliente cumple ciertas condiciones dentro del proceso.
* La efectividad de los `guard rails` configurados para prevenir respuestas no deseadas o **alucinaciones**.

**Cada persona prueba en su propio chat**

* Varias personas de su equipo pueden probar al mismo tiempo sin interferir entre sí: cada usuario tiene su propia conversación de prueba.
* El asistente le habla por su nombre, el del usuario que está probando.
* Puede probar automatizaciones que usan WhatsApp Flows y plantillas.
* Los tickets de prueba aparecen en el embudo solo para quien hizo la prueba.

Es la prueba ideal cuando:

* Está revisando un embudo nuevo.
* Hizo cambios recientes en pasos a seguir o casos posibles.
* Necesita validar la experiencia completa del usuario, incluyendo el comportamiento de los `guard rails`.
{% endstep %}

{% step %}
**Evaluaciones (pruebas automatizadas)**

Las evaluaciones simulan conversaciones con su asistente para revisar si responde bien, sin que tenga que escribir cada mensaje a mano. Son ideales para ejecutarlas después de cada cambio y detectar errores que podrían pasarse por alto en una prueba manual.

**Cómo acceder**

En el menú izquierdo, entre a **Construir → Evaluaciones** y quédese en la pestaña **Evaluar**.

<figure><img src="../.gitbook/assets/nd-evaluaciones.webp" alt="Sección Evaluaciones con la calidad del asistente y sus categorías de pruebas"><figcaption></figcaption></figure>

**Cómo ejecutar las pruebas**

1. En **Selecciona un asistente**, elija el que quiere revisar.
2. Verá sus pruebas agrupadas por categoría, por ejemplo Ecommerce o Google Calendar.
3. Haga clic en **Ejecutar** en la categoría que quiera probar.

**Cómo leer los resultados**

* **Calidad:** cuántas pruebas pasan sobre el total.
* **Falla:** el asistente no responde lo esperado. Abra la prueba para ver la conversación.
* **A veces falla:** en algunos intentos responde bien y en otros no; suele indicar que la instrucción es ambigua.
* **Sin ejecutar:** pruebas que todavía no se han corrido.

Si hay fallas, puede pedirle a **PandAI** que las arregle desde el mismo panel. En la pestaña **Historial** quedan las ejecuciones anteriores.
{% endstep %}

{% step %}
**IA VS IA Masivo: Comparación y optimización a escala**

Esta funcionalidad es la herramienta más avanzada para asegurar la máxima calidad y precisión de sus asistentes de IA. Permite comparar y optimizar diferentes modelos y configuraciones de forma masiva, superando las limitaciones de las pruebas manuales unitarias. Con IA VS IA Masivo, puede enfrentar sus inteligencias artificiales entre sí para identificar la versión con mejor rendimiento.

Con la implementación de nuevos **`guard rails`** para los asistentes de IA, esta herramienta cobra aún mayor relevancia para la evaluación de las **métricas de alucinaciones**. Aunque la adición de más `guard rails` pueda, paradójicamente, hacer que las métricas de alucinaciones "parezcan" empeorar inicialmente al cubrir un espectro más amplio de incidentes, en realidad se está logrando una mejor detección y prevención de respuestas no deseadas.

**¿Cómo funciona?**

1. **Configure sus versiones de IA**: Defina las distintas configuraciones o modelos de asistente que desea poner a prueba, incluyendo variaciones en sus **`guard rails`**.
2. **Ejecute la comparativa**: Vambe enfrentará a sus asistentes en miles de interacciones simultáneas.
3. **Analice los resultados**: Acceda a nuevas interfaces en el Dashboard de Vambe, diseñadas para visualizar claramente qué versión de la IA está "ganando" y por qué, basándose en métricas de éxito predefinidas. Podrá identificar patrones, fortalezas y debilidades de cada configuración, y **evaluar cómo los `guard rails` influyen en la reducción de las alucinaciones y la cobertura de incidentes**.

**Beneficios clave para sus asistentes**

* **Mayor Calidad y Precisión**: Al comparar cientos de interacciones, se asegura que el cliente reciba la respuesta más exacta y refinada, **minimizando alucinaciones gracias a `guard rails` robustos y una definición de incidentes más completa**.
* **Implementaciones más rápidas**: Reduzca drásticamente los tiempos de validación para nuevas funcionalidades de IA, pasando de días a minutos y entregando valor al cliente mucho más rápido, **con la confianza de que los `guard rails` están protegiendo el comportamiento de la IA**.
* **Consistencia Garantizada**: Detecte posibles fallos antes de que lleguen a producción, garantizando un servicio más estable y confiable, y **entendiendo el impacto real de los `guard rails` en la prevención de alucinaciones**.

**¿Cuándo usar IA VS IA Masivo?**

* Al desarrollar nuevas funcionalidades o estrategias para sus asistentes, **especialmente cuando se implementan o ajustan `guard rails`**.
* Para validar cambios en los prompts o la lógica interna de la IA, **y su efecto en las métricas de alucinaciones**.
* En la búsqueda constante de la máxima eficiencia y rendimiento de sus modelos de IA, **aprovechando la visibilidad que ofrecen los `guard rails` sobre el comportamiento de la IA**.
{% endstep %}

{% step %}
**Probar con código QR**

Esta opción le permite llevar la experiencia de prueba directamente a su dispositivo móvil, simulando la interacción real de un cliente a través de WhatsApp.

**¿Cómo hacerlo?**

1. En el menú lateral izquierdo, vaya a **Atender → Embudo**.
2. Haga clic en **Probar embudo**, en la parte superior derecha de la pantalla.
3.  En el panel que se abre a la izquierda, elija **Probar con QR**. Verá un código QR único para ese embudo.\
    <br>

    <figure><img src="../.gitbook/assets/nd-probar-qr.webp" alt="Panel Prueba tu embudo con la opción Probar con QR"><figcaption></figcaption></figure>
4. Escanee el código con la cámara de su teléfono o compártalo mediante el enlace generado.
5. **Importante**: Al escanearlo, se abrirá un chat de WhatsApp con un mensaje predeterminado. Debe enviar ese mensaje exacto para iniciar la simulación del embudo.

**Consideraciones importantes**

* Este método sirve única y exclusivamente si el embudo no tiene todavía un canal oficial (como un número de API de WhatsApp) conectado.
* Permite que hasta 20 contactos diferentes prueben el flujo simultáneamente para validar la experiencia de usuario.
* Es la forma más fiel de ver cómo se visualizan los mensajes, botones y tiempos de respuesta en la interfaz real de WhatsApp, **y para observar el comportamiento del asistente bajo los `guard rails` configurados en un entorno de comunicación real**.
{% endstep %}
{% endstepper %}

***

## Historial de pruebas

Cada prueba que haces queda guardada para que puedas retomarla cuando quieras. Al hacer clic en **Nueva prueba**, Vambe conserva la conversación anterior y abre una conversación en blanco, de modo que ni tus pruebas ni las de tu equipo se pierden al probar otro escenario.

El historial está disponible en la sección **Probar**, en el test de embudo y en el test del asistente. Para abrirlo, haz clic en el ícono de historial que aparece junto a **Selecciona para probar**; desde ahí puedes alternar entre las pestañas **Embudos** y **Asistentes** según lo que quieras revisar.

<figure><img src="../.gitbook/assets/probar-asistente-02-historial-pruebas.webp" alt="Historial de pruebas del asistente con la lista de pruebas guardadas, su fecha y la prueba activa"><figcaption></figcaption></figure>

### Qué puedes hacer con cada prueba

Cada prueba del historial muestra su nombre, la fecha de su última actividad y quién la creó, lo que resulta útil cuando varias personas de tu equipo prueban el mismo embudo. Desde la lista puedes:

* **Volver a una prueba anterior y seguir conversando** con ella, retomando justo donde la dejaste.
* **Renombrarla**, para identificarla fácilmente más adelante.
* **Eliminarla**, cuando ya no la necesites.

Estas opciones están disponibles en el menú de tres puntos que aparece junto a cada prueba.

### Nombres automáticos con IA

No necesitas ponerle nombre a cada prueba: Vambe la nombra sola con IA a partir del primer mensaje de la conversación, por ejemplo "Agenda una cita" o "Cotización de auto". Así encuentras rápidamente la prueba que buscas, y puedes cambiar el nombre cuando quieras.

### Convierte una prueba en un test

Si durante una prueba el asistente responde algo que quieres cuidar o corregir, puedes guardar ese momento como un test y volver a ejecutarlo cada vez que hagas cambios. Haz clic en el ícono de la huella de **PandAI** junto al mensaje y elige **Evitar que vuelva a cometer este error**. Revisa el detalle en [Tests desde conversaciones](tests-desde-conversaciones-asegura-que-tu-asistente-no-repita-un-error.md).

***

#### Resumen general

| **Método**                  | **Para qué sirve**                      | **Cuándo usarlo**                                                                                                                 |
| --------------------------- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Probar asistente individual | Testear solo un asistente               | Revisar lógica interna o bloques específicos, validar **`guard rails`**                                                           |
| Probar (flujo completo)     | Simular el recorrido de un cliente real | Validar que el embudo completo funciona y que los **`guard rails`** operan correctamente                                          |
| Evaluaciones                | Pruebas automatizadas del asistente     | Buscar errores complejos, validar robustez y la efectividad de los **`guard rails`**                                              |
| IA VS IA Masivo             | Comparar y optimizar modelos de IA      | Escalar la calidad, velocidad y consistencia de sus IA, **evaluando el impacto de `guard rails` y las métricas de alucinaciones** |
| Código QR                   | Prueba real en WhatsApp móvil           | Validar la experiencia final antes de conectar un canal, observando el comportamiento con **`guard rails`**                       |
