---
title: "Pegado automático en Business Central v29: rellenar fichas y documentos desde el portapapeles"
date: 2026-12-03 10:00:00 +0100
categories: [Business Central, Copilot]
tags: [business-central, v29, copilot, autofill, productividad, novedades]
description: "Una funcionalidad pequeña de la versión 29; copias un bloque de texto con los datos de un proveedor o cliente y Copilot los reparte en los campos de la ficha para que tú decidas qué conservar."
image:
  path: 01-boton-portapapeles-ficha-proveedor.png
  alt: Ficha de proveedor nueva en Business Central con el botón de portapapeles de Copilot resaltado en la cabecera
media_subpath: /assets/img/posts/pegado-automatico-portapapeles-copilot-business-central-v29/
---

Dar de alta un proveedor o un cliente nuevo sigue siendo, en muchas empresas, un ejercicio de copiar y pegar campo a campo: el nombre desde un correo, la dirección desde una firma, el teléfono desde la web, el correo electrónico desde otro sitio. La versión 29 de Business Central incorpora una pequeña mejora dentro de la funcionalidad **Autocompletar con Copilot** (*Autofill*) que ataca justo eso: el **pegado automático** (*Auto paste*). Copias un bloque de texto con los datos, pulsas un botón y Copilot reparte cada valor en el campo que le corresponde.

## El problema: los datos llegan en bloque, la ficha se rellena campo a campo

La información de un tercero casi nunca llega estructurada. Llega en el cuerpo de un correo, en una firma, en un PDF de presentación o en una tabla que te ha devuelto otra herramienta. El usuario tiene el dato completo delante, pero la ficha de Business Central le obliga a trocearlo: un pegado por campo, y en cada pegado la posibilidad de equivocarse de campo o de arrastrar un espacio de más.

Hasta ahora, **Autocompletar con Copilot** —que vimos en el artículo sobre [lo que Copilot en Business Central ya trae sin coste](https://danielzafon.github.io/mi-bc-copilot-blog/posts/funcionalidades-copilot-business-central-sin-coste/)— permitía pedir sugerencias desde un campo concreto (con datos de la propia empresa, generación con IA o búsqueda web). Lo nuevo es que la fuente de las sugerencias puede ser **lo que tienes en el portapapeles**, y que no importa en qué campo esté el cursor: Copilot interpreta el texto copiado y decide a qué campos de la página corresponde cada dato.

## Requisitos previos

Según la documentación de Microsoft, para usar el pegado automático se necesita:

- Que **Autocompletar con Copilot** esté activado en la página **Capacidades de Copilot y agente**.
- Que el usuario tenga el conjunto de permisos **Copilot Sys Features**, o permiso de ejecución sobre el objeto de sistema 9700 **Allow Copilot Autofill**.
- Que el navegador permita a Business Central **leer el portapapeles** (lo vemos en el primer paso).

## Cómo funciona, paso a paso

Lo he probado creando un proveedor nuevo. Al abrir la ficha en modo edición aparece un botón nuevo en la cabecera, junto al indicador de guardado.

![Ficha de proveedor nueva en Business Central con el botón de portapapeles de Copilot resaltado en la cabecera](01-boton-portapapeles-ficha-proveedor.png){: w="1814" h="900" .shadow }
*El botón de portapapeles aparece en la cabecera de la ficha, junto al indicador de guardado.*

### 1. Permitir el acceso al portapapeles

La primera vez, el navegador pide permiso para que Business Central pueda leer el texto y las imágenes copiadas en el portapapeles. Sin ese permiso no se puede usar el pegado automático, así que hay que pulsar **Permitir**.

![Aviso del navegador solicitando permiso para que Business Central vea el contenido del portapapeles](02-permiso-portapapeles-navegador.png){: w="856" h="448" .shadow }
*El navegador pide permiso para que Business Central lea el portapapeles.*

> Si en algún momento bloqueas el permiso, el botón seguirá indicando que hace falta acceso al portapapeles. Para volver a permitirlo tienes que cambiar el permiso en la configuración del sitio de tu navegador.
{: .prompt-warning }

### 2. El panel Portapapeles

Al pulsar el botón se abre el panel **Portapapeles**. Si no has copiado nada aprovechable, te lo dice y el botón **Pegado automático** queda deshabilitado. El panel tiene un interruptor **Mostrar contenido** para ver u ocultar el texto copiado; ocultarlo solo afecta a lo que ves, no impide que Copilot lo use al pegar.

![Panel Portapapeles en Business Central indicando que no hay nada que pegar y con el botón Pegado automático deshabilitado](03-panel-portapapeles-vacio.png){: w="841" h="393" .shadow }
*Sin texto en el portapapeles, el botón Pegado automático aparece deshabilitado.*

### 3. Copiar los datos desde cualquier sitio

Para la prueba le pedí a Copilot los datos fiscales de una empresa y copié la tabla que me devolvió. Podría haber sido igual de válido un correo, una firma o una web: lo único que necesita el pegado automático es **texto**.

> Partir de lo que te devuelve Copilot o de lo que te llega de Cowork no tiene por qué ser el mejor ejemplo de uso. Aquí la idea es explorar posibilidades y ver cómo se comporta la funcionalidad.
{: .prompt-info }

![Copilot devolviendo una tabla con los datos fiscales de una empresa](04-copilot-datos-fiscales.png){: w="1073" h="805" .shadow }
*Origen de los datos de la prueba: una tabla de datos fiscales devuelta por Copilot.*

### 4. Pegado automático

De vuelta en la ficha, el panel ya muestra el contenido copiado y avisa de que está listo para pegarse. Basta con pulsar **Pegado automático**.

![Panel Portapapeles mostrando los datos fiscales copiados y el botón Pegado automático habilitado](05-panel-portapapeles-pegado-automatico.png){: w="1788" h="908" .shadow }
*Con texto en el portapapeles, el panel muestra el contenido y habilita el Pegado automático.*

### 5. Revisar las sugerencias

Como en el resto de **Autocompletar con Copilot**, no se guarda nada automáticamente: los valores aparecen en cursiva y resaltados, con un icono de detalle en cada campo, y cada grupo de campos indica cuántas sugerencias contiene. En la cabecera, el botón de guardado se convierte en **Conservar todo**, con el número de sugerencias pendientes.

![Ficha de proveedor con nombre, dirección, población, correo electrónico y página web sugeridos por Copilot y resaltados](06-sugerencias-ficha-proveedor.png){: w="1793" h="907" .shadow }
*Los valores sugeridos aparecen resaltados en la ficha, a la espera de que los valides.*

Desde el desplegable de **Conservar todo** puedes ver la lista completa de sugerencias, desmarcar las que no te convenzan y quedarte con **Mantener seleccionadas**, o bien **Descartar todo**.

![Lista de sugerencias de Copilot con casillas para mantener seleccionadas o descartar todo](07-mantener-sugerencias.png){: w="1815" h="892" .shadow }
*Antes de guardar, revisas las sugerencias una a una y conservas solo las que quieras.*

## Lo que he visto en las pruebas

En la ficha de proveedor, Copilot repartió siete valores: nombre, dirección, población, código postal, teléfono, correo electrónico y página web. Todos en su sitio y sin necesidad de seleccionar ningún campo antes. Pero hay dos detalles que me parecen relevantes para quien lo vaya a usar en un alta real:

- **El CIF/NIF se quedó vacío.** Estaba en el texto copiado, pero no apareció entre las sugerencias. Para un alta de proveedor en España es precisamente el dato que menos se puede dejar al azar, así que conviene revisarlo siempre a mano. Curiosamente, en el [artículo sobre las funcionalidades sin coste](https://danielzafon.github.io/mi-bc-copilot-blog/posts/funcionalidades-copilot-business-central-sin-coste/) el autocompletado con búsqueda web sí me propuso el CIF de un cliente.
- **Eligió el correo general, no el de facturación.** El texto tenía las dos direcciones y Copilot propuso la genérica. No es un error como tal, pero es exactamente el tipo de decisión que el usuario debe validar.

### También en documentos: un pedido de venta

Quise ver si funcionaba fuera de las fichas, así que copié únicamente el nombre de un cliente, «Adatum Corporation», y usé el pegado automático en un pedido de venta nuevo. Copilot propuso una sola sugerencia: **N.º de cliente 10000**. Es decir, no se limitó a pegar el texto: lo relacionó con el cliente existente y propuso su número.

![Pedido de venta nuevo con la sugerencia de Copilot N.º de cliente 10000 tras usar el pegado automático](08-pegado-automatico-pedido-venta.png){: w="1821" h="898" .shadow }
*Con solo el nombre del cliente en el portapapeles, Copilot sugiere el N.º de cliente en el pedido de venta.*

> Según la documentación de Microsoft, esta funcionalidad está en versión preliminar lista para producción y solo está validada en inglés. Que en mis pruebas en español diera buenos resultados no garantiza el mismo resultado con cualquier texto, así que conviene probarla con los formatos reales que recibe tu equipo.
{: .prompt-info }

Otros puntos que recoge la documentación y que conviene tener en cuenta:

- Funciona en páginas de **ficha y de documento** compatibles, como acabamos de ver con el pedido de venta.
- Puede sugerir valores en **campos de fecha, hora y código de divisa**, aunque esos campos no muestren el icono de Copilot.
- También rellena campos de **fichas desplegables (FastTabs) contraídas** o de los que quedan ocultos tras **Mostrar más**; para revisarlos hay que expandirlos.
- **No está disponible** en páginas de lista, hojas de trabajo, páginas de configuración y de configuración asistida, ni en diálogos de tareas.
- **Nunca rellena** campos no editables, campos del panel **Cuadro informativo** (FactBox), campos en filas y columnas, campos de texto multilínea, campos enmascarados (contraseñas y secretos), campos que identifican de forma única el registro (como los identificadores o los números asignados desde una serie numérica) ni interruptores.
- Si otra funcionalidad que no usa IA —una plantilla de cliente o la validación que rellena campos relacionados, como el código postal— asigna valor al mismo campo, **ese valor prevalece** y descarta la sugerencia de Copilot.
- **No extrae información de imágenes**: si copias una captura sin texto, no hay nada que pegar.
- Al pulsar **Pegado automático**, **el texto del portapapeles se envía al servicio de Copilot** para generar las sugerencias. La propia documentación recomienda copiar solo el texto que quieras usar con Copilot. Si en tu organización hay restricciones sobre qué datos pueden salir hacia servicios de IA, es un punto a revisar con quien gestione la configuración de Copilot.

## Por qué importa en el día a día

No cambia ningún proceso, pero sí el esfuerzo de una tarea que se repite constantemente en cualquier implantación: altas de clientes, proveedores, contactos o datos de cabecera de documentos que llegan por correo. Donde más se nota:

- **Departamentos de compras y administración** que dan de alta terceros a partir de correos o formularios.
- **Equipos comerciales** que reciben los datos de un cliente nuevo en un mensaje y tienen que pasarlos a la ficha.
- **Migraciones parciales o altas puntuales**, donde no compensa montar una plantilla de importación para cuatro registros.

Y, sobre todo, mantiene el patrón que más me gusta de **Autocompletar con Copilot**: la IA propone y el usuario decide. Nada se guarda sin una validación explícita.

## Conclusión y recomendación

El pegado automático es de esas mejoras pequeñas que se entienden nada más ver el botón. Te recomiendo probarlo en un entorno de pruebas con los textos reales que reciben tus usuarios (correos, firmas, formularios) e insistir en una regla sencilla al formarles: **revisar siempre los datos fiscales y de facturación antes de pulsar Conservar todo**. La comodidad está en no teclear; la responsabilidad del dato sigue siendo de quien lo guarda.

Más información en la documentación oficial: [Rellenar campos automáticamente con Copilot](https://learn.microsoft.com/es-es/dynamics365/business-central/autofill-fields-with-copilot), [Preguntas frecuentes sobre IA responsable para el autocompletado](https://learn.microsoft.com/es-es/dynamics365/business-central/faqs-autofill) y [Configurar Copilot y funcionalidades de agente](https://learn.microsoft.com/es-es/dynamics365/business-central/enable-ai#granting-user-access).
