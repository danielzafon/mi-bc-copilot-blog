---
title: "Radar de Tips de Copilot: dos agentes que descubren, revisan y no repiten casos de uso"
date: 2026-11-23 10:00:00 +0100
categories: [Copilot, Productividad]
tags: [copilot, microsoft-365, agentes, sharepoint, adopcion, ia]
description: Cómo diseñar un agente que cada día descubre casos de uso prácticos de Copilot, evita duplicados usando una lista de SharePoint como memoria y cuenta con un segundo agente que revisa y corrige su calidad.
image:
  path: 01-agente-radar-copilot-studio.png
  alt: Agente Radar Copilot en Copilot Studio con sus instrucciones, el modelo, el canal de Teams y Microsoft 365, las herramientas de SharePoint y la búsqueda web
media_subpath: /assets/img/posts/agente-radar-tips-copilot-sharepoint/
mermaid: true
---

Encontrar un tip de Copilot no cuesta nada. Basta con abrir LinkedIn o el blog de Microsoft 365 para ver diez en una mañana. Lo difícil es otra cosa: mantener un flujo continuo de ideas que de verdad sirvan en el trabajo diario de la organización, sin repetir las que ya se compartieron hace dos semanas y con algún criterio sobre a quién le aplica cada una.

Cuando el objetivo es impulsar la adopción, ese flujo no puede depender de que alguien se acuerde de buscar. Por eso planteé el problema como un caso de uso de agente: un **Radar de Tips de Copilot** que busca, filtra, clasifica, recuerda lo que ya tiene y deja cada propuesta en un repositorio preparado para revisarla antes de publicarla.

## El reto no es buscar, es curar

Un agente que "busca cosas en Internet" es fácil de montar y casi igual de fácil de convertir en una fuente de ruido. Si no le pones reglas, te devuelve definiciones genéricas, novedades sin aplicación práctica y el mismo tip redactado de cinco formas distintas.

Lo que hace falta es un **curador**, no un buscador. Uno que:

- Busque propuestas concretas y accionables.
- Descarte lo genérico.
- Clasifique cada caso por área o departamento, y marque como transversal lo que sirve a varias.
- Compruebe que no lo tiene ya antes de guardarlo.
- Deje constancia de la fuente para poder validarlo después.

Y que pueda ejecutarse cada día sin que nadie lo lance a mano.

## La arquitectura

La solución tiene pocas piezas, y cada una con una responsabilidad clara:

| Pieza | Responsabilidad |
|---|---|
| Agente de radar | Recibe una instrucción estable y busca hasta 10 tips útiles por ejecución |
| Fuentes preferentes | Documentación oficial de Microsoft, Microsoft Learn, blogs de producto y otras fuentes seleccionadas |
| Lista de SharePoint "Tips Copilot" | Memoria del sistema y repositorio editorial |
| Control de duplicados | Compara cada propuesta con lo que ya existe antes de crear el registro |
| Clasificación | Asigna área, aplicación y marca Transversal |
| Agente revisor | Un segundo agente valida y corrige calidad, exactitud, seguridad y clasificación de los tips |

```mermaid
flowchart LR
    A[Fuentes preferentes<br/>y búsqueda web] --> B[Agente de radar]
    B --> C{¿Existe ya<br/>en la lista?}
    C -- Sí --> D[Descartar]
    C -- No --> E[Lista Tips Copilot<br/>Estado: Nuevo]
    E --> F[Agente revisor]
    F --> G[Revisado / Publicado]
    F --> H[Descartado]
```

La decisión de diseño que más pesa es la tercera fila: **la lista de SharePoint es la memoria del agente**. El agente no debe depender de lo que recuerde entre ejecuciones; lo que evita que repita contenido es que, antes de escribir, consulta lo que ya hay.

## Cómo lo he montado en Copilot Studio

El agente, al que he llamado **Radar Copilot**, está creado y publicado en Copilot Studio. La configuración es deliberadamente sencilla:

![Agente Radar Copilot en Copilot Studio con instrucciones, modelo, canal, herramientas y conocimiento configurados](01-agente-radar-copilot-studio.png){: w="1906" h="884" .shadow }
*El agente Radar Copilot en Copilot Studio; la URL de la lista de SharePoint aparece difuminada.*

| Ajuste | Configuración |
|---|---|
| Modelo | Claude Haiku 5.5 |
| Canal | Teams + Microsoft 365 |
| Herramientas | Conector de SharePoint con dos acciones, **Obtener elementos** y **Crear elemento** |
| Conocimiento | **Buscar en todos los sitios web** |
| Memory (preview) | Desactivada |

Las herramientas encajan con las dos operaciones que el agente necesita sobre la lista. **Obtener elementos** sirve para consultar lo que ya existe antes de proponer nada, y **Crear elemento** para dar de alta los tips nuevos. No tiene acciones para actualizar ni borrar registros: el radar solo añade, y cualquier corrección se hace en la revisión.

En cuanto al modelo, el trabajo consiste en buscar, comparar y clasificar siguiendo unas reglas muy definidas, así que un modelo ligero como Haiku encaja bien en una ejecución diaria.

> Fíjate en que la memoria del agente está **desactivada** a propósito. Las instrucciones lo dicen explícitamente: *"Nunca utilices tu memoria de conversaciones o ejecuciones anteriores como sustituto de la consulta de esta lista"*. Si el agente se fiara de lo que "recuerda", acabaría saltándose la consulta a SharePoint y la deduplicación dejaría de ser fiable. La única fuente de verdad es la lista.
{: .prompt-tip }

## La lista de SharePoint

La lista "Tips Copilot" hace de base de datos y de tablero editorial a la vez. Este es el esquema de partida que propongo:

| Columna | Tipo | Uso |
|---|---|---|
| Título | Texto | Nombre breve y orientado a la acción |
| Descripción | Texto multilínea | Qué puede hacer el usuario con Copilot |
| Área / Departamento | Elección | Ventas, Finanzas, RR. HH., Operaciones, IT, Dirección, etc. |
| Transversal | Sí/No | Indica si aplica a varias áreas |
| Aplicación | Texto o elección | Teams, Outlook, Word, Excel, PowerPoint, Copilot Chat, etc. |
| Fuente | Hipervínculo | Origen utilizado para validar o inspirar el tip |
| Fecha de alta | Fecha | Momento de incorporación |
| Estado | Elección | Nuevo, Revisado, Publicado, Descartado |
| Clave de control | Texto | Valor normalizado para ayudar a evitar duplicados |

Y así la tengo yo en la práctica, adaptada dentro del sitio de la comunidad de Copilot:

![Lista de SharePoint Tips Copilot agrupada por categoría, con vistas por estado y un tip de Copilot Chat desplegado](02-lista-sharepoint-tips-copilot.png){: w="1829" h="820" .shadow }
*La lista Tips Copilot agrupada por categoría; arriba, las vistas filtradas por estado.*

En mi lista, la agrupación principal es la **Categoría** (Agentes, Analyst, Business Central, Copilot Chat…), con columnas de **Área principal** y **Transversalidad** al lado. Encima tengo vistas filtradas por estado, por ejemplo los elementos *Nuevo* ordenados por fecha descendente, que es justo la bandeja de entrada de la revisión. Un ejemplo de tip que ha entrado así: *Programar en Copilot una revisión semanal automática de compromisos pendientes*, en la categoría Copilot Chat, para toda la organización y marcado como transversal.

Dos columnas merecen comentario. **Estado** convierte la lista en un flujo editorial: nada llega a la organización sin pasar de "Nuevo" a "Revisado". Y **Clave de control** es la que hace viable la deduplicación, como verás más abajo.

## Las instrucciones del agente

Aquí está buena parte del valor. Unas instrucciones vagas dan un agente vago.

Empiezan por definir su **rol**: es un radar corporativo de casos de uso prácticos de Copilot, no un recopilador de noticias sobre inteligencia artificial. Su propósito es construir poco a poco una biblioteca de ideas que la gente de la organización pueda descubrir, probar, demostrar, compartir, reutilizar e incorporar a su trabajo diario. Dejar claro desde el principio lo que el agente *no* es filtra mucho ruido.

Después vienen la misión y las reglas operativas. Esta es la base de la que parto:

```text
MISIÓN
Buscar casos de uso prácticos y concretos de Microsoft Copilot que ayuden
a empleados de la organización en tareas reales del día a día.

REGLAS
1. En cada ejecución, localizar hasta 10 propuestas nuevas.
2. Priorizar casos accionables. Evitar definiciones generales, novedades sin
   aplicación práctica y variaciones superficiales de un tip ya existente.
3. Consultar primero las fuentes preferentes definidas y conservar la fuente
   de cada propuesta.
4. Antes de crear un registro, consultar la lista Tips Copilot. Si el caso ya
   existe o es sustancialmente equivalente, no añadirlo.
5. Asignar un área: Ventas, Marketing, Finanzas, RR. HH., Operaciones, IT,
   Dirección u otra que resulte necesaria. Marcar Transversal cuando sea útil
   para varias áreas.
6. Indicar la aplicación principal: Copilot Chat, Teams, Outlook, Word, Excel,
   PowerPoint u otra aplicación Microsoft 365.
7. Formular el título como una acción concreta y la descripción explicando el
   problema, cómo usar Copilot y el beneficio esperado.
8. No incluir información confidencial, credenciales, datos personales
   innecesarios ni instrucciones que impliquen eludir controles de seguridad.
9. Guardar únicamente propuestas con una utilidad clara y una fuente
   razonablemente verificable.
10. Si no hay 10 ideas de calidad, guardar menos. Nunca inventar tips para
    completar el cupo.
```

> La regla 10 es la que más me importa. Si le pides a un modelo "10 tips" sin más, te va a dar 10 aunque solo encuentre 4 buenos. Dejar explícito que el cupo es un máximo, no un objetivo, cambia la calidad de lo que entra en la lista.
{: .prompt-tip }

## Fuentes: dar un orden de prioridad

Que el agente pueda buscar en toda la web no significa que deba tratar todo igual. Darle un orden reduce ruido y, sobre todo, permite justificar cada tip después:

1. **Microsoft Learn** y la documentación oficial de Microsoft 365 Copilot.
2. **Microsoft 365 Blog, Microsoft Community Hub** y blogs oficiales de producto, cuando aporten escenarios prácticos.
3. **Documentación oficial de Teams, Outlook, Word, Excel y PowerPoint**, cuando el caso dependa de una capacidad concreta.
4. **Fuentes externas especializadas**, solo como descubrimiento. Si el tip describe una capacidad del producto, se contrasta con una fuente oficial siempre que sea posible.

> Copilot cambia cada pocas semanas. Si el radar se apoya en capacidades recientes, conviene que el agente guarde la URL **y** la fecha de consulta: lo que hoy es cierto puede no serlo dentro de tres meses, y sin esa fecha no hay forma de saber qué revisar.
{: .prompt-warning }

## Cómo evitar duplicados de verdad

Comprobar si el título coincide exactamente no sirve. "Resume una reunión en Teams" y "Genera el resumen de una reunión de Teams" son, casi seguro, el mismo caso.

Lo que funciona es combinar varias cosas:

- **Normalizar el título** para generar la clave de control: minúsculas, sin puntuación innecesaria y sin palabras de relleno.
- **Comparar objetivo + aplicación + área**, no solo el texto literal.
- **Si ya existe un caso equivalente, conservar el anterior** y no crear una versión nueva.
- **Si la nueva fuente aporta una mejora importante**, enriquecer el registro existente durante la revisión, en lugar de duplicarlo.

El último punto es una decisión de proceso, no técnica: el radar no actualiza registros, solo propone. Quien enriquece es la revisión. Así el agente de búsqueda nunca pisa contenido ya validado.

## Qué sale del radar

Así se ven algunos de los tips que el radar ha ido dejando en la lista:

![Vista Todos los elementos de la lista Tips Copilot con dos tips de Outlook y Teams generados por el radar](03-tips-generados-radar.png){: w="1826" h="822" .shadow }
*Dos de los tips incorporados por el radar, cada uno con su categoría, área principal y transversalidad.*

| Título | Categoría | Área principal | Transversalidad |
|---|---|---|---|
| Preparar reuniones con el botón "Prepare for this meeting" de Outlook | Outlook | Toda la organización | Transversal |
| Ponerse al día en chats y canales de Teams preguntando por decisiones y pendientes | Teams | Toda la organización | Transversal |
| Programar en Copilot una revisión semanal automática de compromisos pendientes | Copilot Chat | Toda la organización | Transversal |

Títulos como acciones, una categoría ligada a la aplicación y un área asignada. Es lo que permite, más adelante, filtrar por categoría o área y enviar a cada equipo lo que le sirve.

## Programar la ejecución

Una vez validado el agente a mano, el siguiente paso es que se ejecute solo. En mi caso la automatización la resuelve un **flujo agéntico** de Copilot Studio, que lanza el agente de forma programada para que haga su búsqueda y escriba siempre en la misma lista. Es la misma pieza que utilicé para automatizar [Billie con un flujo agéntico](https://danielzafon.github.io/mi-bc-copilot-blog/posts/billie-flujo-agentico-copilot-studio-casos-soporte/): el agente aporta el criterio y el flujo marca cuándo actúa.

El flujo, al que he llamado **Copilot Tips**, no puede ser más simple: dos nodos.

![Flujo agéntico Copilot Tips en Copilot Studio con un nodo Periodicidad conectado a un nodo Agente que invoca a Radar Copilot](04-flujo-agentico-periodicidad.png){: w="1846" h="913" .shadow }
*El flujo agéntico: un disparador de periodicidad y un nodo Agente que llama a Radar Copilot con un mensaje fijo.*

- **Periodicidad**: el disparador, configurado para que se ejecute todos los días a las 8:00. Así, cuando empieza la jornada, los tips nuevos ya están en la lista esperando revisión.
- **Agente**: invoca a Radar Copilot y le pasa un mensaje.

Lo interesante está en ese mensaje. No sustituye a las instrucciones del agente: le dice qué hacer en *esta* ejecución y refuerza las reglas que no se pueden saltar:

- Ejecutar el proceso diario completo definido en sus instrucciones.
- Consultar **primero** la lista "Tips Copilot", única fuente de verdad sobre qué casos ya existen.
- Investigar candidatos, verificar funciones y fuentes, aplicar la **deduplicación conceptual** y crear solo los casos realmente nuevos que superen los criterios de calidad.
- Un máximo de 10 registros, **sin mínimo obligatorio**, y sin rebajar la calidad para llegar a 10.
- Fijar el estado con el que debe crearse cada caso.

Hay una regla del mensaje que merece la pena destacar: **no personalizar la investigación según el puesto, el departamento, los intereses o el historial del propietario del agente**. El nodo Agente se ejecuta con la conexión de un usuario concreto, el mío, y sin esa regla el radar podría acabar orientando la búsqueda hacia mi perfil. El catálogo tiene que aportar valor a toda la organización, no solo a quien lo ha montado.

> En la paleta del flujo tienes también un nodo de **Revisión humana**. Es una opción si, además del agente revisor del que hablo más abajo, quieres que ningún tip cambie de estado sin que una persona lo apruebe.
{: .prompt-info }

Mis recomendaciones para arrancar:

- **Empieza con una ejecución diaria** (por ejemplo, cada día laborable) para observar calidad y duplicados.
- **Limita cada ejecución a un máximo de 10 incorporaciones.**
- **Registra la fecha de ejecución y la fuente.**
- **No publiques automáticamente al principio.** Todo entra en estado "Nuevo" y pasa por revisión antes de llegar a "Publicado".

Es el mismo criterio que apliqué con las [indicaciones programadas de Copilot](https://danielzafon.github.io/mi-bc-copilot-blog/posts/indicaciones-programadas-copilot/): primero lo pruebas a mano hasta que devuelve lo que esperas, y solo entonces dejas que se dispare solo.

## Separar descubrimiento y revisión

Este es, para mí, el punto que convierte un experimento en algo que se puede poner delante de la organización. El radar busca y propone; **un revisor —otro agente o una persona— inspecciona los registros en estado "Nuevo"**, corrige lo necesario y decide si pasan a "Revisado" o se descartan.

Los controles que aplica la revisión:

- **Utilidad**: el tip resuelve una tarea reconocible y no es una frase genérica.
- **Exactitud**: la capacidad descrita existe y la fuente respalda el caso.
- **Claridad**: título breve, descripción accionable y lenguaje comprensible.
- **Duplicidad**: no existe otro tip con el mismo propósito.
- **Seguridad**: el escenario no promueve compartir datos sensibles, saltarse permisos ni usar información fuera de su contexto autorizado.
- **Clasificación**: área, aplicación y marca Transversal son coherentes.

Separar los dos papeles tiene una ventaja adicional: puedes ajustar las instrucciones de cada uno por separado. Si entran demasiados tips flojos, endureces el radar; si se cuelan errores de exactitud, endureces la revisión.

### El agente revisor

En mi caso, ese revisor es un segundo agente de Copilot Studio: **Revisor de Tips Copilot**.

![Agente Revisor de Tips Copilot en Copilot Studio con sus instrucciones, el modelo, las herramientas Actualizar elemento y Obtener elementos de SharePoint y la búsqueda web](05-agente-revisor-tips-copilot.png){: w="1843" h="910" .shadow }
*El agente revisor en Copilot Studio; las URL del sitio y de la lista aparecen difuminadas.*

Comparte casi toda la configuración con el radar, salvo un detalle clave en las herramientas:

| Ajuste | Radar Copilot | Revisor de Tips Copilot |
|---|---|---|
| Modelo | Claude Haiku 5.5 | Claude Haiku 5.5 |
| Canal | Teams + Microsoft 365 | Teams + Microsoft 365 |
| Acciones de SharePoint | Obtener elementos, **Crear elemento** | Obtener elementos, **Actualizar elemento** |
| Conocimiento | Buscar en todos los sitios web | Buscar en todos los sitios web |
| Memory (preview) | Desactivada | Desactivada |

El radar puede crear tips, pero no tocarlos. El revisor puede corregir los existentes, pero no crear nuevos. Cada agente tiene solo las acciones que necesita para su papel, y eso, más que cualquier instrucción, es lo que impide que uno invada el terreno del otro.

Las instrucciones del revisor arrancan definiendo su **identidad y misión**: es el revisor corporativo del catálogo, y su trabajo es mantener la calidad, utilidad, coherencia, vigencia, seguridad y trazabilidad de los casos de uso guardados en la lista.

Lo más interesante del revisor es que **no se limita a recomendar**. Si dispone de evidencia clara y el cambio es seguro, acotado y reversible, aplica la corrección directamente. Para hacerlo sigue un procedimiento fijo:

1. Consulta la versión actual del registro.
2. Identifica exactamente el campo afectado.
3. Registra el valor anterior.
4. Determina el nuevo valor.
5. Verifica la evidencia que justifica el cambio.
6. Actualiza únicamente el campo afectado.
7. Conserva los demás campos.

> Los pasos 3, 6 y 7 son los que dan confianza para dejar que un agente modifique datos. Cambiar solo el campo afectado y dejar constancia del valor anterior hace que cualquier corrección se pueda auditar y, si hace falta, deshacer.
{: .prompt-tip }

El revisor también se ejecuta solo, con su propio flujo agéntico, pero con otra cadencia: **una vez a la semana**. El flujo repite el mismo patrón de dos nodos: *Periodicidad* y *Agente*, que en este caso invoca al revisor.

![Flujo agéntico del revisor en Copilot Studio con un nodo Periodicidad conectado a un nodo Agente](06-flujo-agentico-revisor-semanal.png){: w="1850" h="895" .shadow }
*El flujo semanal del revisor: un disparador de periodicidad y el nodo Agente.*

Las dos cadencias tienen sentido juntas. El radar alimenta la lista cada mañana y el revisor pasa una vez por semana sobre todo lo acumulado. Así revisa un lote con perspectiva, en lugar de entrar cada día a corregir tips recién creados.

## Qué medir

Cuando la lista empieza a acumular contenido, deja de ser solo un repositorio y se convierte en un radar de adopción. Con vistas de SharePoint o con Power BI puedes empezar por indicadores sencillos:

- Total de tips por categoría o área.
- Tips nuevos, revisados, publicados y descartados.
- Distribución por aplicación de Microsoft 365.
- Porcentaje de tips transversales.
- Fuentes que generan más casos de calidad.

El último indicador es el que más dice sobre el propio agente: si una fuente produce sobre todo descartes, sobra entre las fuentes preferentes.

## Checklist de puesta en marcha

1. Crear la lista **Tips Copilot** y sus columnas.
2. Configurar instrucciones y fuentes preferentes.
3. Dar a cada agente acceso **únicamente** a las herramientas y datos que necesita.
4. Probar varias ejecuciones manuales.
5. Comprobar deduplicación y clasificación.
6. Activar la ejecución programada.
7. Incorporar el agente revisor y sus controles de calidad y seguridad.
8. Crear vistas o gráficos en SharePoint para seguir la cobertura por categoría.

## Mi recomendación práctica

Lo interesante de este caso no son los agentes en sí, sino el patrón: **descubrir, validar, clasificar y recordar**. La lista de SharePoint guarda el conocimiento, el radar alimenta el sistema y el revisor protege la calidad antes de que nada llegue a los usuarios.

Si vas a montar algo parecido, no empieces por la búsqueda. Empieza por la lista y por las reglas de deduplicación: son las que deciden si dentro de un mes tienes un catálogo útil de ideas de Copilot o un listado de cien variaciones del mismo resumen de reunión.
