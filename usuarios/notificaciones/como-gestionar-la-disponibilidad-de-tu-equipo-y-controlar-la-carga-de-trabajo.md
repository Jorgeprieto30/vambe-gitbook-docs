# Disponibilidad y asignación inteligente de ejecutivos

## Disponibilidad y asignación inteligente de ejecutivos

Evita que tus ejecutivos se saturen y asegúrate de que los tickets siempre lleguen a quien puede atenderlos. Con los estados de disponibilidad, los límites de capacidad y la transferencia automática de tickets, tienes control total sobre cómo se distribuye el trabajo en tu equipo en tiempo real.

***

#### Parte 1: Estados de disponibilidad

**¿Qué es el estado de disponibilidad?**

Cada ejecutivo puede indicar en qué situación se encuentra en Vambe. Esto permite que el sistema sepa a quién puede asignarle un ticket en cada momento, influyendo directamente en las decisiones de las estrategias de asignación automática.

**¿Cómo actualizar tu estado?**

1. Haz clic en tu avatar (arriba a la derecha).
2. Haz clic en **Actualiza tu estado**.
3. Selecciona uno de los estados disponibles y haz clic en **Guardar**.

<figure><img src="../.gitbook/assets/nd-estado.webp" alt="Ventana para elegir el estado, cuándo termina y a quién transferir los tickets activos"><figcaption></figcaption></figure>

Los estados que vienen en todas las cuentas son:

| Estado                     | Descripción                                                                                                        |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| 🟢 **Disponible**          | Activo y listo para recibir nuevas asignaciones.                                                                   |
| 🔴 **Ocupado**             | En Vambe pero temporalmente sin capacidad (ej: reunión). No recibe nuevos tickets, pero los suyos no se reasignan. |
| 🍽️ **Almuerzo**           | Ausencia corta. Los tickets activos pueden reasignarse.                                                            |
| 🏠 **Fuera de la oficina** | Ausencia del día. Los tickets activos pueden reasignarse.                                                          |
| 🌴 **Vacaciones**          | Ausencia extendida. Los tickets activos pueden reasignarse.                                                        |

> ⚠️ Algunos estados no permiten recibir nuevas asignaciones. El sistema te lo indicará en el panel al seleccionarlo.

**Estados personalizados**

Si tu equipo necesita distinguir otras situaciones, como Capacitación, Reunión o Baño, crea tus propios estados en **Configurar estados** con el botón **Agregar estado**. Tus ejecutivos los ven junto a los demás, no reciben tickets nuevos mientras los usan y cada uno se mide por separado.

<figure><img src="../.gitbook/assets/ch-02-estados.webp" alt="Configuración de estados personalizados y cambio por inactividad"><figcaption></figcaption></figure>

En la misma sección puedes ajustar cómo se comportan los estados en tu cuenta:

* **Mostrar el tiempo en el estado:** el ejecutivo ve cuánto lleva en su estado actual, por ejemplo «Ocupado · 12m».
* **Preguntar cuándo termina el estado:** decide si, al cambiar de estado, se le pide elegir cuándo termina. Si lo desactivas, el estado dura hasta que el ejecutivo lo cambie.
* **Cambio por inactividad:** si un ejecutivo Disponible no tiene actividad durante el tiempo que definas, ve un aviso con cuenta regresiva y, si no responde, pasa a Ocupado. Requiere el complemento de Asignaciones.

<figure><img src="../.gitbook/assets/ch-03-expiracion.webp" alt="Opciones para preguntar cuándo termina el estado y mostrar el tiempo transcurrido"><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/ch-04-inactividad.webp" alt="Aviso de cambio de estado por inactividad con cuenta regresiva"><figcaption></figcaption></figure>

**Opciones avanzadas al configurar un estado**

Al seleccionar un estado, puedes configurar opciones adicionales:

* **Quitar después de:** programa cuándo expira el estado (ej: en 1 hora, o hasta una fecha específica).
* **Cambiar a:** define a qué estado vuelve automáticamente al expirar (ej: Disponible el lunes a las 9:00 h).

Si además quieres descansar de los avisos, haz clic en tu avatar y entra a **Notificaciones** o **Llamadas** para pausarlas. Los mensajes siguen registrándose en Vambe, pero no te interrumpen.

> 💡 Desde la app móvil también puedes cambiar tu estado, pero por ahora las opciones de expiración automática y pausa de notificaciones no están disponibles en mobile.

**Indicador de presencia**

Además del estado, cada ejecutivo tiene un **punto verde** visible en su avatar que indica que tiene una pestaña de Vambe activa en su navegador en ese momento. Esto es distinto al estado: un ejecutivo puede estar marcado como "Disponible" pero no tener la app abierta, o viceversa.

**Cambio de estado por un administrador**

Un administrador puede cambiar el estado de cualquier ejecutivo desde **Ajustes → Tu equipo**, haciendo clic en el estado del ejecutivo. Esto es útil cuando alguien no tiene acceso a Vambe en ese momento.

**Ver el estado de todo tu equipo en Workforce**

En **Servicio → Workforce**, disponible con el complemento Workforce, una grilla muestra a cada ejecutivo con su estado, el tiempo que lleva en él, sus tickets y su última actividad. Puedes filtrar por estado para saber, por ejemplo, quiénes están disponibles en este momento.

<figure><img src="../.gitbook/assets/ch-01-grilla.webp" alt="Grilla de Workforce con el estado, los tickets y la última actividad de cada ejecutivo"><figcaption></figcaption></figure>

***

#### Parte 2: Transferencia de tickets al ausentarse

Cuando un ejecutivo elige un estado de ausencia (Almuerzo, Fuera de la oficina, Vacaciones), puede transferir sus conversaciones activas a otros miembros del equipo: en la misma ventana del estado, activa **Transferir tickets activos a otros ejecutivos**. Hay tres estrategias disponibles:

**Directo**

Transfiere todos los tickets a un ejecutivo específico que tú eliges.

**Balanceado**

Distribuye los tickets entre varios ejecutivos priorizando a quienes tienen **menor carga de trabajo activa** en ese momento. El sistema va nivelando la distribución hasta equilibrar las cargas.

**Equitativo**

Reparte los tickets de forma igualitaria entre los ejecutivos seleccionados, sin considerar la carga actual. Por ejemplo, si hay 8 tickets y 4 ejecutivos, cada uno recibe 2.

**Reasignar los tickets de otra persona**

Cuando alguien se ausenta sin transferir sus tickets, puedes hacerlo tú desde **Workforce**: abre el menú **⋯** del ejecutivo y elige reasignar. Seleccionas la estrategia, las etapas que quieres traspasar y quiénes reciben los tickets. El estado del ejecutivo no cambia. Requiere el complemento de Asignaciones.

<figure><img src="../.gitbook/assets/ch-05-reasignar.webp" alt="Reasignación de los tickets de un ejecutivo desde Workforce"><figcaption></figcaption></figure>

Al asignar un ticket a mano, en el Embudo o en el Chat, también verás el estado de cada ejecutivo y cuántos tickets tiene, para elegir a quien realmente puede tomarlo.

<figure><img src="../.gitbook/assets/ch-06-carga.webp" alt="Lista de ejecutivos con su estado y cantidad de tickets al asignar"><figcaption></figcaption></figure>

***

#### Parte 3: Filtrar asignaciones por disponibilidad

Puedes configurar tus asignaciones automáticas para que solo asignen tickets a ejecutivos en estado Disponible, asegurando que los leads solo lleguen a ejecutivos que puedan atenderlos activamente.

**¿Dónde se configura?**

Ve a **Servicio → Asignaciones**, donde ves todas tus asignaciones y en qué etapas se usan. También puedes llegar desde **Atender → Embudo**, con el ícono de configuración de una etapa y la opción **Asignación automática**.

<figure><img src="../.gitbook/assets/nd-asignaciones.webp" alt="Sección Asignaciones con la lista de asignaciones y los embudos asociados"><figcaption></figcaption></figure>

Al crear o editar una asignación, encontrarás estas opciones en **Ajustes avanzados opcionales**:

<figure><img src="../.gitbook/assets/nd-asignacion-avanzados.webp" alt="Ajustes avanzados de una asignación: disponibilidad, control de carga y capacidad por ejecutivo"><figcaption></figcaption></figure>

**Refrescar ejecutivos** Si el cliente vuelve a entrar al embudo, se realiza una nueva asignación de ejecutivos. Por defecto está inactivo.

**Mantener al ejecutivo asignado** Si el contacto ya tiene un ejecutivo, lo conserva y no se agrega a otro, aunque no esté en la lista de la asignación.

**Filtrar por disponibilidad** Cuando está activo, el sistema solo asigna tickets a ejecutivos cuyo estado sea Disponible. Si un ejecutivo pasa a Ocupado o Almuerzo, no recibirá nuevas asignaciones hasta volver a Disponible.

> 💡 Por defecto este filtro está desactivado.

**Respetar el horario de cada ejecutivo** Aparece al activar **Filtrar por disponibilidad**. La regla solo asigna a quienes están dentro de su horario laboral, que se define en **Editar ejecutivo**. Quienes no tienen un horario asignado siguen recibiendo tickets.

<figure><img src="../.gitbook/assets/ch-07-horario.webp" alt="Ajustes avanzados de una asignación con la opción Respetar el horario de cada ejecutivo"><figcaption></figcaption></figure>

**Reasignar por disponibilidad** Si un ejecutivo recibe un ticket y luego pasa a un estado de ausencia (Vacaciones, Almuerzo, Fuera de la oficina), el sistema lo **desasigna automáticamente** cuando el cliente vuelve a escribir y reasigna la conversación a un ejecutivo disponible.

> ⚠️ Esta reasignación **no ocurre si el ejecutivo está en estado Ocupado**, ya que se asume que sigue en Vambe y puede responder después.

También puedes definir en qué **etapas del pipeline** aplica esta lógica. Por ejemplo, puedes activarla solo en la etapa de soporte activo (donde el tiempo de respuesta es crítico) y no en etapas donde estás esperando respuesta del cliente.

***

#### Parte 4: Control de carga de trabajo por ejecutivo

**Control de carga de trabajo por etapa**

Puedes definir qué etapas del embudo cuentan como "trabajo activo" al calcular la carga de un ejecutivo. Esto es especialmente útil para la estrategia Balanceada y para que la asignación condicional tome decisiones más informadas.

Por ejemplo, si tienes una etapa de "Espera de respuesta del cliente" donde los ejecutivos no están trabajando activamente, puedes excluirla para que no infle artificialmente la carga del ejecutivo.

> Por defecto, el sistema considera todas las etapas.

**Capacidad por ejecutivo**

Puedes definir un **límite máximo de tickets activos** que un ejecutivo puede tener asignados desde un trigger en particular al mismo tiempo.

* Por defecto es sin límite.
* Cuando un ejecutivo alcanza el límite, no recibirá nuevas asignaciones de ese trigger hasta que cierre o mueva alguno de sus tickets activos.
* Este límite es respetado por todas las estrategias de asignación, incluidas las condicionales y de IA.
* Cuando un ticket se mueve de etapa o se desasigna, el sistema automáticamente reasigna los tickets pendientes a los ejecutivos que tengan capacidad disponible.

> 💡 **Buena práctica:** Cuando tu equipo se desconecta en la noche y vuelve al día siguiente, los tickets pendientes se irán asignando en orden de llegada a medida que los ejecutivos se reconecten y liberen capacidad.

**¿Qué pasa si no hay ejecutivos disponibles?**

Si todos los ejecutivos están no disponibles o han alcanzado su límite de capacidad:

* Pueden seguirse haciendo asignaciones manuales.
* Los tickets quedan en una **cola de espera** dentro del trigger.
* En cuanto un ejecutivo vuelva a estar disponible o libere capacidad, el sistema le asigna automáticamente los tickets en espera.

> 💡 La regla por defecto (fallback) en la asignación condicional juega un rol clave aquí. Si todos los ejecutivos de una regla están al límite, el sistema puede recurrir a la regla por defecto para asegurar que ningún ticket quede sin atención.

***

#### Parte 5: Gestión de ejecutivos y equipos

La gestión de tus ejecutivos y equipos está en **Ajustes → Tu equipo**.

<figure><img src="../.gitbook/assets/nd-tu-equipo-ejecutivos.webp" alt="Pestaña Ejecutivos dentro de Ajustes, Tu equipo"><figcaption></figcaption></figure>

**Vista de ejecutivos**

La pestaña **Ejecutivos** muestra todos los ejecutivos de tu cuenta en formato de tarjetas, con su rol, equipos, embudos y canales asignados de un vistazo. Desde cada tarjeta puedes:

* **Ver equipo** — ver a qué equipos pertenece ese ejecutivo.
* **Editar** — modificar sus permisos de canales, embudos y rol.

**Invitar un ejecutivo con permisos desde el inicio**

<figure><img src="../.gitbook/assets/nd-invitar.webp" alt="Formulario Invita a tu equipo con el rol, los embudos y los canales"><figcaption></figcaption></figure>

Al hacer clic en **Invita a tu equipo**, puedes definir desde el mismo formulario de invitación:

* Nombre y apellido
* Alias, si quieres que el cliente vea otro nombre
* Teléfono y correo
* Rol (Super Administrador, Administrador, Ejecutivo o uno propio)
* Embudos disponibles
* Canales a los que tendrá acceso (todos o específicos)

Si vas a sumar a varios a la vez, usa la pestaña **Varias personas**.

**Crear y gestionar equipos**

En la pestaña **Equipos** puedes crear grupos de ejecutivos y agregar miembros directamente al crear el equipo. Desde esta vista también puedes ver los miembros de cada equipo, desasignar miembros y buscar ejecutivos dentro del equipo. Si quieres que un jefe vea y asigne los tickets de su gente, nómbralo [líder del equipo](../gestion-de-usuarios/lideres-de-equipo-que-cada-jefe-vea-y-asigne-los-tickets-de-su-gente.md).

***

#### Resumen

| Funcionalidad                | ¿Qué resuelve?                                                          |
| ---------------------------- | ----------------------------------------------------------------------- |
| Estados de disponibilidad    | El sistema sabe a quién puede asignarle un ticket en cada momento.      |
| Transferencia al ausentarse  | Los tickets no quedan sin atención cuando un ejecutivo se ausenta.      |
| Filtrar por disponibilidad   | Solo asigna a ejecutivos que pueden atender activamente.                |
| Reasignar por disponibilidad | Si el ejecutivo asignado no está, el sistema reasigna al instante.      |
| Control de carga por etapa   | Evita que los ejecutivos se saturen con tickets de etapas activas.      |
| Capacidad por ejecutivo      | Limita el máximo de tickets simultáneos por ejecutivo.                  |
| Cola de espera               | Ningún ticket se pierde aunque no haya nadie disponible en ese momento. |

> 💡 **Buena práctica:** Los ejecutivos deben cerrar sus tickets asignados cuando terminen para que la asignación balanceada funcione correctamente. En la asignación condicional, asegúrate de que los campos usados en las condiciones estén siempre completos para evitar que todos los tickets caigan en el Default.
