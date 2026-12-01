---
title: "Crear un pedido de venta en Business Central navegando desde Copilot Cowork"
date: 2026-12-01 10:00:00 +0100
categories: [Copilot, Cowork]
tags: [business-central, copilot-cowork, ventas, agentes]
description: Nuevo caso de uso de Copilot Cowork; una sola instrucción en lenguaje natural crea un pedido de venta en Business Central, revisa el stock y envía la confirmación al cliente. Qué funcionó, qué falló y qué reglas añadiría.
image:
  path: 00-pedido-101024-business-central.png
  alt: Pedido de venta 101024 de Adatum Corporation creado por Copilot Cowork en Business Central, con dos líneas y el aviso de saldo vencido
media_subpath: /assets/img/posts/copilot-cowork-pedido-venta-business-central/
---

En el [artículo sobre nóminas](https://danielzafon.github.io/mi-bc-copilot-blog/posts/automatizar-envio-nominas-skill-copilot-cowork/) Copilot Cowork trabajaba con PDF y Outlook, y en el de [Cowork con el navegador](https://danielzafon.github.io/mi-bc-copilot-blog/posts/copilot-cowork-navegador-edge-portales-web/) lo llevé a portales web sin integración. Continuando con ese artículo, me propuse probar qué posibilidades ofrece todo esto con Business Central: que Cowork trabaje directamente en el ERP, con mi sesión de navegador, como lo haría un usuario.

Elegí un pedido de venta porque toca cuatro cosas a la vez: el cliente, los artículos, el stock y la comunicación con él. Si un agente sirve para el día a día comercial, aquí es donde se tiene que notar. Y, como verás, también es donde aparecen sus límites.

## El caso: una sola instrucción

Sin pasos técnicos ni rutas de páginas, solo la petición tal como la haría un comercial:

```text
Accede a Business Central [URL del entorno bcwaves-barcelona] y crea un pedido
para el cliente Adatum Corporation de 5 Escritorio ATENAS y 2 Silla inv. PARÍS, negra.
Confirma la disponibilidad y plazo de entrega y envía la confirmación por email al cliente.
```

El entorno es un sandbox con la empresa de demostración CRONUS ES. Cowork trabajó durante **4 minutos y 1 segundo**, consumió **83 Copilot Credits** y terminó con el pedido creado y el correo enviado.

## Qué hizo Cowork, paso a paso

![Copilot Cowork razonando los pasos para buscar el cliente, consultar productos y crear el pedido de venta](01-cowork-pasos-pedido.png){: w="1920" h="975" .shadow }
*Cowork va dejando en el chat qué está haciendo y por qué en cada paso*

1. **Intentó leer los datos por API.** Detectó el entorno, pero la consulta falló: en Business Central la empresa forma parte obligatoria de la ruta y, sin empresa seleccionada, no hay lectura.
2. **Cambió al navegador.** Abrió Business Central con mi sesión y entró en CRONUS ES.
3. **Buscó el cliente con un filtro en la URL.** Adatum Corporation, n.º 10000, contacto Daniel Almaraz.
4. **Buscó los artículos por descripción.** Encontró 1896-S Escritorio ATENAS (617 uds.) y 1900-S Silla inv. PARÍS, negra (566 uds.), y supo distinguir el «Escritorio PARÍS», que también aparecía en la búsqueda.
5. **Creó el pedido 101024.** Descartó abrir la página 42 directamente (eso abre un pedido existente) y fue a la lista de pedidos de venta para pulsar **Nuevo**. Añadió dos líneas de 5 y 2 unidades: 5.416,40 € más IVA, 6.553,84 € en total.
6. **Vio los avisos.** Business Central mostró que el cliente tenía saldo vencido.
7. **Envió la confirmación** por correo, con una tabla de líneas, importes, disponibilidad y fecha de envío prevista.

![Pedido de venta 101024 en Business Central con las dos líneas añadidas por Copilot Cowork](00-pedido-101024-business-central.png){: w="1920" h="974" .shadow }
*El pedido 101024 en Business Central, con el aviso de saldo vencido en la barra de notificaciones mientras Cowork sigue trabajando*

## Qué funcionó

- **Entendió una petición de negocio**, sin que tuviera que explicarle páginas, tablas ni campos.
- **Navegó usando URLs con `page=` y `filter=`** en lugar de ir haciendo clic por la interfaz. Es más rápido y bastante más fiable.
- **Leyó el email de la ficha del cliente en Business Central**; no lo inventó ni lo dedujo.
- **El resumen final separó lo hecho de lo pendiente**: el pedido sigue en estado **Abierto** (no lo lanzó), hay un aviso de saldo vencido y la comprobación de fechas quedó incompleta. Y terminó preguntando si quería que reintentara la comprobación y lanzara el pedido, en lugar de hacerlo por su cuenta.

![Resumen final de Copilot Cowork y correo de confirmación del pedido 101024 enviado al cliente](03-cowork-resumen-correo.png){: w="1920" h="982" .shadow }
*Resumen de Cowork con lo pendiente de revisar y, a la derecha, el correo de confirmación que envió*

## Qué falló o hay que vigilar

Aquí está la parte que más interesa si piensas usarlo con datos reales:

| Problema | Qué pasó | Por qué importa |
|---|---|---|
| Disponibilidad poco precisa | Usó el inventario total, que no descuenta lo comprometido en otros pedidos | El correo dice «En stock», pero no comprobó la disponibilidad real por línea ni la promesa de entrega (CTP/ATP) |
| Plazo de entrega incompleto | El navegador dejó de responder antes de consultar la fecha de entrega prevista | El correo solo da la fecha de envío, que es la fecha de trabajo del sandbox (01/09/2027) |
| Correo enviado sin revisión | A diferencia del caso de nóminas, no hubo una parada para revisión humana | Un mensaje al cliente con un compromiso de entrega sale sin que nadie lo valide |
| Datos de demo | El email del cliente en la ficha era el mío | En producción, ese correo habría llegado a un cliente real |
| Saldo vencido ignorado | Vio el aviso de riesgo de crédito y lo mencionó al final, pero no paró el flujo | Se creó y se confirmó el pedido a un cliente con 260.880,61 € vencidos |

Lo preocupante no es que fallara algo, sino que **el correo no lo reflejaba**. Cowork me avisó a mí en el chat de que el stock era el total y de que faltaba la fecha de entrega, pero al cliente le dijo «todos los artículos están disponibles en stock». Es un dato que parece bueno y que nadie revisaría a primera vista.

> El fallo más peligroso de un agente no es el que se ve, sino el que suena correcto. El stock total, una fecha de envío que en realidad es la fecha de trabajo o un correo bien redactado pueden hacer pasar por buena una confirmación que no lo es.
{: .prompt-warning }

## Las reglas que añadiría: una skill «pedido-venta-bc»

Con lo visto, si lo convirtiera en una skill de Cowork, le pondría estas reglas:

- **Empresa y entorno siempre explícitos.** Probar primero por API y usar el navegador solo como plan B.
- **La disponibilidad se lee de la línea del pedido** (disponible y reservado) o de *Fechas de entrega comprometidas*, nunca del inventario total.
- **Si hay saldo vencido o se supera el crédito, se para y se pregunta** antes de seguir.
- **El correo de confirmación se crea como borrador**, salvo que se indique lo contrario.
- **No lanzar ni registrar el pedido** sin una orden expresa.
- **Plantilla de confirmación fija**: n.º de pedido, líneas, importes, fecha de entrega y condiciones de pago.

Son las mismas ideas del [artículo del navegador](https://danielzafon.github.io/mi-bc-copilot-blog/posts/copilot-cowork-navegador-edge-portales-web/), aplicadas al ERP: decir qué hacer, dónde dejar el resultado y qué no debe hacer nunca sin tu confirmación.

## Conclusión

Cowork ya es útil como **comercial de back-office**: convierte una petición en lenguaje natural en un pedido de Business Central y se lo comunica al cliente, en unos cuatro minutos, por 83 Copilot Credits y sin que le expliques cómo funciona el ERP.

Está claro que, para llevar esto a un entorno productivo, tenemos que depurar las instrucciones con una skill como la que he descrito. Pero el punto de partida es muy prometedor.

La clave sigue siendo la misma que en los casos anteriores: reglas claras, revisión humana en los puntos de riesgo (crédito y comunicación con el cliente) y no fiarse de un dato que parece bueno, como el stock total. Mi recomendación, si quieres probarlo, es empezar en un sandbox y con el correo siempre como borrador hasta que tengas las reglas afinadas.

El siguiente paso que quiero probar es hacer lo mismo vía MCP o API de Business Central, sin navegador, o que la skill se dispare directamente desde el correo entrante del cliente.
