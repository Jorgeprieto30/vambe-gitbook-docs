---
description: >-
  Define quién contesta cada llamada: la IA o tus ejecutivos, en qué orden, en
  qué horario y qué pasa si nadie responde. Todo desde Llamadas › Ajustes.
---

# Configura tus llamadas: decide quién contesta y en qué orden

En Vambe, las llamadas que atiende la IA y las que atiende tu equipo comparten una sola configuración. Entra una llamada, y las reglas de tu embudo deciden si contesta la IA o una persona, a quién le suena primero y qué ocurre si nadie alcanza a responder.

En esta guía verás cómo se conecta un teléfono con un embudo, cómo escribir las reglas de cada embudo, cómo permitir que tus ejecutivos se pasen llamadas entre ellos y cómo elegir en qué dispositivo le suena a cada uno.

{% hint style="info" %}
**Para entrar:** en el menú de la izquierda, ve a **Llamadas**. En el grupo **Ajustes** encontrarás **Derivación** y **Ejecutivos**. Estas secciones están disponibles en las cuentas con el complemento de Llamadas o de Llamadas IA.
{% endhint %}

***

## El recorrido de una llamada entrante

Toda llamada sigue el mismo camino: teléfono, etapa, embudo y reglas. Tenerlo claro te permite saber siempre quién va a contestar y por qué.

<figure><img src="../.gitbook/assets/ll-01-flujo.webp" alt="Esquema del recorrido de una llamada: teléfono, embudo y reglas"><figcaption></figcaption></figure>

1. **Entra la llamada a un teléfono.** Si el contacto no tiene un ticket abierto, el teléfono define en qué canal se crea y en qué etapa parte.
2. **El ticket está en una etapa, y esa etapa pertenece a un embudo.** Desde ahí, manda el embudo.
3. **El embudo aplica sus reglas:** primero la IA, luego tus ejecutivos y, por último, qué pasa si nadie contesta.

{% hint style="info" %}
La IA solo contesta cuando el ticket está en una etapa con asistente de IA. En las etapas humanas, la llamada siempre le suena a una persona.
{% endhint %}

***

## Paso 1: prepara el teléfono

En **Conexiones › Canales**, la pestaña **Teléfono** reúne todos los canales que pueden hacer o recibir llamadas, tanto los números de **WhatsApp API** como tus **líneas telefónicas**. Cada tarjeta te muestra si tiene activadas la **llamada saliente** y la **llamada entrante**.

<figure><img src="../.gitbook/assets/nd-canales-telefono.webp" alt="Pestaña Teléfono de Canales con los números de WhatsApp API y su estado de llamada saliente y entrante"><figcaption></figcaption></figure>

Aquí solo dejas listo el número. Quién contesta, en qué horario y quién puede usarlo se decide siempre en la sección **Llamadas**, así que tienes un único lugar donde revisar tus reglas.

En una línea telefónica, haz clic en el lápiz para abrir su configuración y activa **Llamadas entrantes** para completar dos datos:

* **Canal para contacto nuevo:** el canal donde se crea el contacto cuando llama alguien que todavía no existe en Vambe.
* **Etapa de ticket nuevo (opcional):** la etapa donde se abre el ticket. Si la dejas en **Automática**, Vambe la define por ti.

<figure><img src="../.gitbook/assets/ll-02-telefono.webp" alt="Panel Configurar teléfono con el canal para contacto nuevo y la etapa de ticket nuevo"><figcaption></figcaption></figure>

Todos los números pueden hacer llamadas salientes, así que no necesitas activar nada más para llamar. Si aún no tienes un número, revisa [Cómo agregar un número a Vambe Phone](como-agregar-un-numero-a-vambe-phone.md).

***

## Paso 2: define las reglas de cada embudo

En **Llamadas › Ajustes › Derivación**, la pestaña **Derivación por embudo** muestra una fila por embudo y dos columnas: **Derivación llamada entrante** (quién contesta cuando entra una llamada) y **Derivación IA → humano** (a quién le suena cuando la IA pasa la llamada).

<figure><img src="../.gitbook/assets/ll-03-derivacion.webp" alt="Tabla Derivación por embudo con las reglas de llamada entrante y de IA a humano"><figcaption></figcaption></figure>

La primera fila, **Predeterminado**, contiene las reglas que usan todos los embudos sin reglas propias; los reconoces porque aparecen en gris. Así, varios embudos pueden compartir una misma lógica sin que la repitas en cada uno. Si un embudo necesita comportarse distinto, haz clic en su celda y personalízalo: parte con las reglas predeterminadas y, al guardar, queda con las suyas.

### Contesta la IA

La IA es siempre la primera línea: Vambe revisa si le corresponde atender y, solo si no es así, busca a una persona. En este paso eliges con qué **perfil de llamada** contesta y defines dos condiciones que deben cumplirse a la vez:

* **Teléfonos:** **Todos**, o solo los que elijas.
* **Horario:** **A toda hora**, o en los tramos que marques para cada día. Los bloques en azul son las horas en que contesta la IA.

Si no cambias nada, la IA contesta en todos los teléfonos y a toda hora.

<figure><img src="../.gitbook/assets/ll-04-entrante.webp" alt="Derivación de llamada entrante con el resumen de la configuración y el paso Contesta la IA"><figcaption></figcaption></figure>

Así puedes hacer, por ejemplo, que la IA responda el teléfono de Ventas solo en las noches y los fines de semana, y que en horario hábil las llamadas le suenen directo a tu equipo.

<figure><img src="../.gitbook/assets/ll-05-horario.webp" alt="Condiciones de teléfono y horario para que conteste la IA fuera del horario hábil"><figcaption></figcaption></figure>

**Varias configuraciones en un mismo embudo**

Con el botón **+** agregas otra configuración, por ejemplo una para el teléfono de Ventas y otra para el de Soporte, cada una con su propio perfil. Puedes cambiarles el nombre para reconocerlas. El orden importa: contesta la primera que calza, **de izquierda a derecha**, y puedes arrastrarlas para cambiar la prioridad. Si una configuración nunca llegaría a usarse porque otra anterior ya cubre todas las llamadas, Vambe te lo avisa ahí mismo.

<figure><img src="../.gitbook/assets/nd-ll-configuraciones.webp" alt="Dos configuraciones de Contesta la IA, evaluadas de izquierda a derecha, con el aviso de que la segunda no se usará"><figcaption></figcaption></figure>

{% hint style="info" %}
El perfil define la voz, el saludo, el objetivo y los pasos que sigue la IA. Aprende a crearlos en [Perfiles de llamada](perfiles-de-llamada-dale-a-la-ia-un-objetivo-claro-en-cada-llamada.md).
{% endhint %}

### Suenan tus ejecutivos

Una llamada llega a tu equipo por dos motivos: el ticket está en una etapa humana, o ninguna configuración de la IA calzó con el teléfono y el horario de la llamada.

Aquí armas una lista de reglas que suenan en orden. Dentro de una regla, la llamada les suena **a todos al mismo tiempo** y la toma el primero que conteste. Si nadie responde en el tiempo que definas (por ejemplo, 30 segundos), avanza a la regla siguiente. La configuración parte con dos reglas: primero los **asignados al contacto** y luego quienes tienen **acceso al teléfono**. Puedes cambiarlas o agregar otras con **Agregar regla**. Las opciones son:

* **Asignados al contacto:** los ejecutivos a cargo de ese contacto.
* **Con acceso al teléfono:** quienes tienen acceso al número que recibió la llamada.
* **Todos los ejecutivos.**
* **Equipos o personas:** los que elijas.

### Si nadie contesta

El último paso define el mensaje que escucha el cliente antes de cortar y si se activa el **Buzón de voz** para que deje un recado.

<figure><img src="../.gitbook/assets/ll-06-ejecutivos.webp" alt="Orden en que suenan los ejecutivos y qué pasa si nadie contesta"><figcaption></figcaption></figure>

Al terminar, haz clic en **Guardar reglas**. En la parte superior del panel, **Resumen de esta configuración** te muestra el recorrido completo en una línea, ideal para comprobar que quedó como querías.

***

## Paso 3: decide a quién pasa la llamada la IA

Cuando la IA está atendiendo y necesita derivar a una persona, se aplican las reglas de la columna **Derivación IA → humano**. Se usan, por ejemplo, cuando el ticket pasa a una etapa humana durante la conversación o cuando el cliente necesita que lo atienda una persona. Funcionan igual que las anteriores: una lista de ejecutivos o equipos que suenan en orden. Aquí no hay condiciones para la IA, porque ya está en la llamada.

Tienes dos ajustes adicionales. Con las **restricciones de derivación** puedes excluir las etapas ganadoras o perdedoras, para que la IA no derive tickets que ya se resolvieron. Actívalas según cómo trabaje tu negocio. Y con **La IA retoma la llamada**, si nadie contesta, la IA vuelve con el cliente en lugar de dejarlo esperando; si lo apagas, el cliente escucha un mensaje.

<figure><img src="../.gitbook/assets/ll-07-ia-humano.webp" alt="Reglas de derivación de la IA a un ejecutivo, con sus restricciones y el orden en que suenan"><figcaption></figcaption></figure>

***

## Transferir una llamada entre ejecutivos

A veces otra persona del equipo tiene más contexto para seguir con el cliente. En la pestaña **Derivación entre ejecutivos** creas los grupos, como Ventas o Soporte, a los que se puede pasar una llamada en curso. Estos grupos no dependen del embudo, y cada uno tiene un nombre, sus propias reglas y el mensaje que escucha el cliente si nadie contesta.

Por ejemplo, para que se puedan derivar llamadas al área comercial, haz clic en **Nuevo grupo**, llámalo **Ventas** y agrega como primera regla al equipo Ventas. Si derivas a varias áreas, crea un grupo para cada una.

<figure><img src="../.gitbook/assets/ll-08-grupo.webp" alt="Creación de un grupo de transferencia llamado Ventas"><figcaption></figcaption></figure>

Durante la llamada, el ejecutivo hace clic en el botón de derivar de la barra de llamada y elige el grupo por su nombre. Al hacerlo, sale de la llamada y esta suena en el grupo, regla por regla, hasta que alguien contesta.

<figure><img src="../.gitbook/assets/ll-09-derivar.webp" alt="Barra de llamada con el menú Derivar llamada y el grupo Ventas"><figcaption></figcaption></figure>

***

## Accesos y dispositivos de tus ejecutivos

En **Llamadas › Ajustes › Ejecutivos** resuelves dos preguntas: quién puede usar cada teléfono y dónde le suenan las llamadas a cada persona.

El acceso define dos cosas a la vez: quién puede **llamar** desde un número y a quién le **suenan** sus llamadas cuando una regla usa **Con acceso al teléfono**. Con esto puedes tener teléfonos personales con un solo dueño, teléfonos de un equipo y teléfonos de la empresa que usan todos.

En **Acceso a teléfonos**, haz clic en **Editar acceso** en la tarjeta del número y elige si puede usarlo **Nadie**, **Solo algunos**, **Todos** o **Todos menos algunos**. Puedes dar acceso a personas o a equipos completos; si lo das por equipo, quienes se sumen a ese equipo más adelante también lo tendrán.

<figure><img src="../.gitbook/assets/ll-10-acceso.webp" alt="Selector de acceso a un teléfono por ejecutivos y equipos"><figcaption></figcaption></figure>

En **Recepción de llamadas** activas, para cada ejecutivo, si las llamadas le suenan en el **computador**, en el **celular** o en ambos. Para el celular, activa **Celular** e ingresa el número personal del ejecutivo. La configuración es por persona y vale para todos los teléfonos de la cuenta.

<figure><img src="../.gitbook/assets/ll-11-dispositivos.webp" alt="Tabla para elegir si a cada ejecutivo le suenan las llamadas en el computador o en el celular"><figcaption></figcaption></figure>

{% hint style="warning" %}
Las llamadas que llegan a una línea de WhatsApp solo suenan en el celular de un ejecutivo si él autorizó en su propio WhatsApp las llamadas de ese número. Revisa el detalle en [Entrega de llamadas](entrega-de-llamadas-recibe-las-llamadas-donde-te-acomode.md).
{% endhint %}

***

## En resumen

Conectas el número en Canales y todo lo demás lo decides en Llamadas: el teléfono ubica la llamada en una etapa, la etapa pertenece a un embudo y el embudo define quién contesta. Empieza por ajustar las reglas predeterminadas, que cubren todos tus embudos, y personaliza solo los que necesiten algo distinto. Con los accesos y dispositivos de tu equipo al día, cada llamada llega a quien puede atenderla.
