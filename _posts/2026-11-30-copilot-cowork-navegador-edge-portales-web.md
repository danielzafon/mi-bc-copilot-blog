---
title: "Copilot Cowork con navegador: cinco casos reales en portales y aplicaciones web sin integración"
date: 2026-11-30 10:00:00 +0100
categories: [Copilot, Cowork]
tags: [copilot, copilot-cowork, microsoft-edge, agentes, productividad, crm]
description: Cómo delegar en Copilot Cowork tareas en portales web usando tu propia sesión de Edge; requisitos, activación y cinco casos probados en CRM, portales de soporte, aplicaciones a medida y Microsoft Learn.
image:
  path: 00-portada.png
  alt: Copilot Cowork usa el navegador para completar cinco tareas en portales y aplicaciones web; caso en el CRM, ficha para validar, tiques exportados, informe en Word y resumen de Microsoft Learn
media_subpath: /assets/img/posts/copilot-cowork-navegador-edge-portales-web/
---

En casi cualquier empresa aparece el mismo hueco: la parte del trabajo que vive en portales y aplicaciones web que no tienen API, ni conector, ni nadie dispuesto a pagar una integración para algo que se hace "solo de vez en cuando". El portal del transportista, la web del proveedor para descargar facturas, el CRM a medida del cliente, el portal de soporte de un tercero. Ese "de vez en cuando", sumado, son horas de copiar, pegar y navegar por desplegables.

Copilot Cowork ya puede trabajar en esos sitios por ti, usando tu propio navegador Edge. Lo he probado con casos reales del día a día y en este artículo te cuento cómo funciona, qué hay que activar y, sobre todo, qué he aprendido al dejarle hacer el trabajo.

## Qué hace exactamente Cowork con el navegador

Cuando una tarea necesita una web, Cowork abre una **pestaña oculta en Microsoft Edge** y trabaja ahí. Tú sigues en la conversación y ves el avance con mensajes e indicadores de progreso.

La clave es que esa pestaña corre en **tu propia copia de Edge**: usa tu inicio de sesión único, tus cookies y tus sesiones abiertas. El agente tiene exactamente el mismo acceso que tú cuando navegas a mano, ni más ni menos. Las credenciales y los tokens de sesión se quedan en tu equipo.

Cowork te devuelve el control del navegador cuando hace falta algo que solo debes hacer tú:

- Iniciar sesión, introducir una contraseña o un código MFA.
- Resolver un CAPTCHA o una verificación humana.
- Cambiar la configuración de la cuenta o desbloquearla.

Y para acciones sensibles, como enviar datos personales, muestra una tarjeta de aprobación en el chat que tienes que aceptar o rechazar.

Lo interesante es que en una misma petición mezcla trabajo web y trabajo de Microsoft 365: entra en el portal, descarga o lee datos, los guarda en OneDrive o SharePoint y te prepara un resumen, una tabla o un documento de Word.

## Requisitos y activación

Antes de probarlo, revisa esto:

| Requisito | Detalle |
|---|---|
| Disponibilidad | General para todos los tenants de Microsoft 365 Copilot desde agosto de 2026, tras un periodo en Frontier |
| Licencia | Microsoft 365 Copilot con facturación por uso habilitada (consume Copilot Credits) |
| Activación | Desactivado por defecto; lo activa el administrador del tenant |
| Dónde funciona | Cowork web (`copilot.cloud.microsoft`) abierto en Microsoft Edge |
| Dónde no funciona | App de escritorio de Copilot, móvil, otros navegadores, ventanas InPrivate y perfiles de invitado |
| Versión de Edge | Recomendada 152.0.4191.53 o superior |
| Cuenta | Edge con sesión iniciada con la misma cuenta de trabajo que usas en Cowork |

El administrador lo activa en el Centro de administración de Microsoft 365, en **Copilot > Configuración > Ver todo > Uso del explorador en Microsoft Copilot**:

1. En **Permitir el uso del navegador local**, marca **Permitir que las experiencias de Copilot usen el explorador Microsoft Edge local para realizar tareas en nombre de los usuarios**.
2. En **Elegir quién puede usar el acceso al explorador**, elige **Todos los usuarios** o **Usuarios y grupos específicos**.
3. Pulsa **Guardar**.

![Configuración de Uso del explorador en Microsoft Copilot en el Centro de administración de Microsoft 365](01-uso-explorador-admin-center.png){: w="1659" h="909" .shadow }
*Uso del explorador en Microsoft Copilot, limitado a un grupo de usuarios para el piloto*

Fíjate en que el ajuste no es exclusivo de Cowork: se aplica a las experiencias de Copilot que usan el navegador, como Cowork y Chat. Te recomiendo empezar con **Usuarios y grupos específicos** y un grupo de seguridad para el piloto, como en la captura.

> Cowork hereda todas las restricciones que ya aplica tu organización: filtrado web, acceso condicional, políticas de Edge y DLP de Microsoft Purview. Si una política bloquea una acción, te dice en qué paso se ha parado y por qué.
{: .prompt-info }

La primera vez que Cowork necesita el navegador aparece un aviso de consentimiento en la conversación; hay que pulsar **Lo entiendo**. Si no lo aceptas, Cowork sigue con la parte de la tarea que no necesita web y te dice qué pasos se ha saltado.

## Cómo lanzar una tarea

No hay ningún comando especial. Describes la tarea completa y Cowork decide cuándo abrir el navegador:

1. Abre Cowork en Edge con tu cuenta de trabajo (también puedes lanzarlo desde el panel lateral o la nueva pestaña de Edge for Business).
2. Describe la tarea entera: qué sitio, qué datos consultar o descargar, dónde guardarlos y qué quieres recibir al final.
3. Sigue el avance en el chat. Cuando te devuelva el navegador, inicia sesión o confirma la acción y deja que continúe.
4. Revisa el resultado y los ficheros antes de usarlos o enviarlos.

Este es el prompt base que uso para portales de proveedores o transportistas:

```text
Entra en [portal del proveedor/transportista] (ya tengo la sesión iniciada en Edge)
y descarga las facturas [o albaranes / estados de envío] de [periodo].
Guárdalas en [carpeta de OneDrive o SharePoint] con el nombre [proveedor_número_fecha].
Después prepárame una tabla con número, fecha, importe y estado de cada documento,
y señala los que no encuentres o tengan incidencias.
No envíes formularios, no aceptes condiciones ni realices pagos:
si hace falta, pídeme confirmación.
```

La última línea no es decorativa. Marcar desde el principio lo que el agente **no** debe hacer es lo que convierte una prueba curiosa en algo que te atreves a usar con datos reales.

## Caso 1: crear un caso en Dynamics 365 hablando con Copilot

Para ver hasta dónde llegaba con un CRM real, le pasé el enlace a la vista de cuentas de nuestro Dynamics 365 y le pedí: *"crea un caso para el cliente CLIENTE DEMO que se llame PRUEBA DZAFON, pídeme los datos que necesites"*.

Lo que hizo:

1. **Buscó una vía directa y no la encontró.** Intentó crear el registro con un conector de datos, pero el acceso a Dataverse estaba deshabilitado en el entorno. Pasó a trabajar con el navegador, como un usuario.
2. **Eligió la cuenta correcta.** Al entrar apareció una pantalla de cierre de sesión de Microsoft. No cerró ninguna sesión: volvió a la URL original y escogió la cuenta corporativa entre las dos que tenía el equipo.
3. **Encontró el cliente** en la lista de cuentas.
4. **Revisó el formulario antes de preguntarme.** Abrió un caso nuevo, rellenó lo que ya sabía (título y cliente) y comprobó qué campos eran obligatorios y qué valores admitía cada uno: tipo de caso interno, tipo de caso web, tipo de producto, proyecto y contacto encargado.
5. **Me hizo una sola pregunta**, con las opciones reales del formulario, incluidos los proyectos activos del cliente. No tuve que escribir nada a mano.
6. **Se corrigió solo.** Un desplegable cogió "Evolutivo" en lugar de "Consulta". Lo detectó en la siguiente captura y lo arregló antes de guardar.
7. **Comprobó el resultado.** Me devolvió el número de caso generado, el estado inicial (*01 RECIBIDA*), una tabla con los valores guardados y qué campos se habían quedado con el valor por defecto.

![Copilot Cowork tras crear un caso en Dynamics 365 desde el navegador](02-cowork-caso-crm.png){: w="1600" h="900" .shadow }
*Cowork, con el explorador local, completa el caso en el CRM y devuelve un resumen de los valores guardados*

En resumen: sin conector no hay bloqueo, pero es más lento y más frágil. Y como pregunta **después** de revisar el formulario, las preguntas se ajustan a tu configuración y no a un CRM genérico. El fallo del desplegable lo corrigió él, pero deja claro que el registro final siempre hay que mirarlo. Como referencia de coste, crear este caso consumió **235 Copilot Credits**.

## Caso 2: preparar un alta en un CRM web y dejar que la valide yo

Aquí la condición era explícita: abrir la web comercial de un cliente (un CRM web a medida), dar de alta un **posible nuevo cliente** y **no guardar**. Tenía que dejar la ficha completa y devolverme el control. Para no usar datos de terceros, le pedí que diera de alta a mi propia empresa.

1. **Buscó primero los datos públicos** en directorios de empresas: razón social, CIF, domicilio, teléfono, web, CNAE, tamaño aproximado y administrador.
2. **Encontró el formulario** "Posible nuevo cliente" sin que le indicara la ruta.
3. **Rellenó la ficha campo a campo**, usando el buscador de códigos postales de la propia web (que completa población, provincia y país) y eligiendo en los desplegables el cargo más adecuado.
4. **Reaccionó a la lógica de la aplicación.** Al elegir el código postal, la web avisó de que esa zona tiene otro vendedor asignado. Aceptó el cambio y me lo señaló para revisarlo.
5. **Dejó contexto útil** en Observaciones: CIF, web, actividad y administrador.
6. **No decidió lo que no podía saber.** El campo obligatorio "Origen" (campaña, feria, canal) y las líneas de interés los dejó en blanco y me los marcó. Son decisiones de negocio, no datos que se busquen.
7. **Me devolvió el navegador sin guardar**, con un resumen de lo rellenado, la fuente de cada dato y lo que me tocaba revisar.

Este es, para mí, el patrón más sano: **el agente prepara y la persona valida**. El registro solo existe cuando yo pulso "Guardar", y como cada dato venía con su fuente, la revisión fue rápida. Dar de alta un lead parece cosa de dos minutos, pero entre buscar el CIF, comprobar la dirección y pelearte con los desplegables, en un equipo comercial se va mucho tiempo. Preparar esta ficha consumió **123 Copilot Credits**.

## Caso 3: exportar los tiques abiertos de un portal de soporte

Uno de mis clientes gestiona el soporte en su propio portal de Freshdesk, separado de nuestras herramientas. Cada seguimiento empezaba igual: entrar, filtrar los tiques sin resolver y copiarlos a una hoja de cálculo.

Se lo pedí en una frase: entrar al portal, sacar todos los tiques sin resolver y dejarlos en un CSV en mi OneDrive con la fecha en el nombre.

1. **Abrió el portal en mi navegador y el inicio de sesión lo hice yo.**
2. **Leyó los datos directamente del portal** en lugar de ir pantalla por pantalla. Sacó 16 tiques sin resolver, la misma cifra que mostraba el panel.
3. **Hizo los datos legibles**, cambiando códigos internos por nombres de estados, prioridades, origen, grupos y agentes.
4. **Generó un CSV de 47 columnas** pensado para Excel en español y lo guardó en OneDrive con el nombre pedido.

Al ver los datos juntos salieron cosas que no se ven en el portal: 9 de los 16 tiques estaban vencidos, había 6 urgentes del mismo día con el mismo asunto (casi seguro una incidencia duplicada) y solo 5 estaban asignados a nuestra cuenta. La exportación consumió **106 Copilot Credits**.

> No escribas "mis tiques" y esperes que lo adivine. Copilot exportó todos los tiques sin resolver que veía la cuenta y me avisó de cuáles eran nuestros. Di el criterio exacto: asignados a mí, a mi grupo o todos.
{: .prompt-tip }

## Caso 4: un informe que la aplicación no tiene

Un responsable de cuentas necesitaba ver cómo se reparten por provincia los clientes de una empresa, en un gráfico circular con porcentajes. Los datos estaban en su aplicación comercial web: el listado de clientes muestra la provincia de cada uno, pero no hay ningún informe que los agrupe así.

En lugar de pedir un desarrollo o exportar y montar el informe a mano, se lo pidió a Copilot con una frase y el enlace de la aplicación:

1. Comprobó que en el módulo de informes no había ninguno que sirviera.
2. Recorrió el listado poniendo 150 registros por página y leyendo las siete páginas, hasta 942 registros.
3. **Contrastó la suma con el total que indica la propia aplicación**, y así detectó y recuperó un registro que se le había saltado al desplazarse.
4. Normalizó casos especiales: agrupó los clientes portugueses (que aparecían como "Fuera España" o con el nombre de un pueblo) e identificó un cliente sin provincia.
5. Generó el gráfico y un documento de Word con resumen, gráfico, tabla completa y notas de metodología, guardado directamente en OneDrive.

El resultado fue un informe listo para compartir: Valencia (21,2 %), Barcelona (14,1 %) y Madrid (7,7 %) reúnen el 43,1 % de la cartera, mientras que 38 provincias tienen menos del 2 % cada una.

Dos lecciones claras. La primera: la validación contra el total debería ser parte fija de cualquier extracción de este tipo; sin ella, el informe habría salido con un registro de menos y nadie lo habría notado. La segunda: los criterios de normalización tienen que quedar escritos en el informe para que se puedan revisar. Ahora bien, leer pantalla a pantalla es lento y caro (este informe consumió **1.160 Copilot Credits**); si el informe va a ser recurrente, lo razonable es incorporarlo a la aplicación o automatizar la extracción.

## Caso 5: resumir mi perfil de Microsoft Learn

El último es el más sencillo, y precisamente por eso lo incluyo: una tarea pequeña del día a día. Le pedí: *"Accede a mi perfil de Microsoft Learn y hazme un resumen de mis emblemas y trofeos"*.

![Copilot Cowork revisando la página de logros de un perfil de Microsoft Learn](03-cowork-perfil-learn.png){: w="1915" h="1001" .shadow }
*Cowork entra en el perfil de Microsoft Learn con la sesión de Edge y revisa la pestaña de logros*

1. **Entró en mi perfil con mi sesión de Edge**, sin pedirme credenciales, y abrió la pestaña de logros.
2. **Leyó los totales**: 177 insignias, 37 trofeos y el nivel actual con los puntos que faltan para el siguiente.
3. **Agrupó los trofeos por área y fecha** en una tabla: IA y Copilot, seguridad y cumplimiento con Purview, arquitectura y datos en Azure, Azure AI, fundamentos de Azure y Power Platform.
4. **Fue honesto con el alcance.** Me dijo que no había repasado las 177 insignias una a una, sino las más recientes y las más antiguas.
5. **Aportó lectura, no solo datos.** Detectó una ruta de Microsoft Fabric con módulos completados pero sin trofeo, es decir, a medias, y que 2026 ha sido mi año más activo.
6. **Me propuso el siguiente paso**: preparar la lista completa de insignias en un Excel, agrupada por área y fecha.

Es el tipo de consulta que nadie se plantearía automatizar, pero que a mano supone un buen rato de scroll. Y es la más barata de todas las pruebas: **60 Copilot Credits**.

## Lo que me llevo de las cinco pruebas

| Aprendizaje | Por qué importa |
|---|---|
| Sin integración no hay bloqueo | Sirve para aplicaciones antiguas o a medida, muy habituales en cualquier empresa |
| Es más lento y frágil que una API | Úsalo para tareas puntuales; si se repite cada semana, plantéate una integración |
| Pregunta mejor cuando ya ha visto el formulario | Las preguntas se ajustan a tu configuración real |
| Valida contra totales | Detecta registros perdidos en extracciones pantalla a pantalla |
| Pide criterios exactos | "Mis tiques" o "los pendientes" son ambiguos para un agente |
| Deja la decisión final a la persona | Guardar, enviar o pagar debe pasar siempre por ti |

Y una advertencia que no quiero dejar fuera: Cowork actúa con **tu** identidad. Todo lo que haga en un portal cuenta como hecho por ti a efectos del proveedor, del cliente o de la auditoría. Respeta las condiciones de uso de cada portal y no le des credenciales en el chat.

### Ojo con el consumo de Copilot Credits

Todo esto funciona con Copilot Credits, así que medir el uso es un tema que debemos tener en cuenta desde el primer día. El coste de cada tarea depende del modelo, del contexto que recupera, de las herramientas que utiliza y del tiempo de ejecución. Y una tarea de navegador, que recorre páginas, lee pantallas y vuelve a comprobar resultados, suma llamadas a herramientas y minutos de ejecución con facilidad. Para que te hagas una idea, esto es lo que consumió cada caso:

| Caso | Tarea | Copilot Credits |
|---|---|---|
| 1 | Crear un caso en Dynamics 365 | 235 |
| 2 | Preparar la ficha de un posible cliente en un CRM web (sin guardar) | 123 |
| 3 | Exportar los tiques sin resolver de un portal de soporte a CSV | 106 |
| 4 | Informe de 942 clientes por provincia con gráfico y documento de Word | 1.160 |
| 5 | Entrar en mi perfil de Microsoft Learn y resumir insignias y trofeos | 60 |

La diferencia es clara: cuanto más tiene que navegar, leer y consolidar, más gasta. El informe del caso 4, que recorre siete páginas de un listado y genera gráfico y documento, consumió casi once veces más que la exportación de tiques y casi veinte veces más que la consulta del perfil de Learn.

> Antes de extender el uso, mide lo que consumen tus tareas tipo. Escribiendo `/cost` al terminar una tarea, Cowork te dice los créditos que ha usado y cuánto te queda del límite mensual, y desde el Centro de administración puedes seguir el consumo y fijar límites por usuario o por grupo. Si el piloto va bien, esas cifras son las que te dirán si una tarea compensa con el agente o merece una integración.
{: .prompt-warning }

Si quieres entender cómo funciona este modelo de consumo, lo expliqué en [pago por uso en Copilot Cowork](https://danielzafon.github.io/mi-bc-copilot-blog/posts/pago-por-uso-copilot-cowork-creditos/).

## Conclusión

El uso del navegador en Cowork no sustituye a las integraciones, pero llega donde ellas no llegan. En muchos casos la integración ni siquiera es una opción: el portal del proveedor no tiene API, la aplicación a medida no expone datos o no tienes ningún control sobre el sistema de un tercero. Hasta ahora, la única alternativa era hacerlo a mano. También cubre la franja de tareas que nunca iban a justificar una integración aunque fuera posible.

Y, sobre todo, sirve para automatizar las pequeñas tareas del día a día que nadie se plantea automatizar: consultas puntuales, descargas, altas que alguien tiene que revisar, exportaciones para una reunión o pequeños informes que la aplicación no ofrece. Por separado son minutos; sumadas, son una parte importante de la jornada.

Mi recomendación para empezar: activa la función solo para un grupo piloto, elige dos o tres tareas repetitivas en portales que ya uses, mide los créditos que consume cada una y escribe los prompts con tres partes claras: **qué hacer, dónde dejar el resultado y qué no debe hacer nunca sin tu confirmación**. Con eso, el agente se encarga de la parte mecánica y tú te quedas con el criterio.

Documentación oficial: [Usar el explorador local con Copilot Cowork](https://learn.microsoft.com/es-es/copilot/cowork/cowork-local-browser).
