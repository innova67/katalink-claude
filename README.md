# Katalink for Claude

Your [Katalink](https://katalink.app) store in Claude Code and Cowork: sales, inventory, prices and the catalog, with your
account and the same permissions you have in the dashboard.

## What's included

- **The Katalink connector** (`https://app.katalink.app/mcp`): see the Dashboard summary, search products, see sales and
  costs, create and change products, prices, promotions and the store's design. Big or sensitive changes come back with
  a summary and are only applied if you say yes.
- **Two skills**: `cargar-un-catalogo` (load an Excel file, a PDF or a price list into your store) and `revisar-el-mes`
  (how your store did and what to do this week).

The assistant answers in your language. The connector's screens and results follow the language of your Katalink
account.

## What it can do in your name

The connector's tools act on the store you choose, with your permissions:

- **Publish**: new products, prices, promotions, photos and design changes go live in your public online store right away.
- **Change**: product details, prices, availability (sold out, hidden, featured), brand and category names, and the
  store's design.
- **Delete**: products and photos, permanently. Deleting always needs a second step: the server returns a summary and a
  code, and nothing is deleted until you confirm.
- **Send**: no tool sends messages. If the store uses back-in-stock alerts, marking a product as available makes Katalink
  email the buyers who asked for that alert.

It can't make payments, charge customers, change your plan, manage your team or change anyone's access.

Changes to more than 50 products, prices that drop to less than half and promotions below cost also need confirmation.
Every change is logged, and most can be undone; deleted products and photos can't be recovered.

## Install

In Claude Code:

```
/plugin marketplace add innova67/katalink-claude
/plugin install katalink@katalink
```

Then run `/mcp`, choose `katalink` and sign in with your Katalink account: choose the store and click "Authorize".

In Cowork: Customize › Plugins › Add, and connect Katalink under Connectors, on the plugin's page.

## What you need

A Katalink store on the Pro, Enterprise or Custom plan, or in its free trial.

## More

- Documentation: https://katalink.app/en/conector
- Help: https://katalink.app/en/conector#ayuda
- Privacy: https://katalink.app/privacidad · Terms: https://katalink.app/terminos

---

## En español

Tu tienda de Katalink en Claude Code y Cowork: las ventas, el inventario, los precios y el catálogo, con tu cuenta y los
mismos permisos que tienes en el panel. Trae el conector de Katalink y dos skills: `cargar-un-catalogo` (pasar un Excel,
un PDF o una lista de precios a tu tienda) y `revisar-el-mes` (cómo te fue y qué conviene hacer esta semana).

**Lo que puede hacer en tu nombre**, en la tienda que eliges y con tus permisos:

- **Publicar**: los productos nuevos, los precios, las promociones, las fotos y los cambios de diseño se ven al momento en
  tu tienda pública.
- **Cambiar**: los datos de los productos, los precios, la disponibilidad (agotado, oculto, destacado), los nombres de las
  marcas y categorías y el diseño de la tienda.
- **Eliminar**: productos y fotos, para siempre. Eliminar pide siempre un segundo paso: el servidor devuelve un resumen y
  un código, y no se elimina nada hasta que lo confirmas.
- **Enviar**: ninguna herramienta manda mensajes. Si la tienda usa los avisos de agotado, al marcar un producto como
  disponible Katalink les escribe por correo a los compradores que pidieron ese aviso.

No puede hacer pagos, cobrar a clientes, cambiar tu plan, administrar tu equipo ni cambiar el acceso de nadie. Los cambios
de más de 50 productos, los precios que bajan a menos de la mitad y las promociones por debajo del costo también piden
confirmación. Cada cambio queda anotado y casi todos se pueden deshacer; los productos y las fotos eliminados no se
recuperan.

Para instalarlo en Claude Code, los dos comandos de arriba; después, `/mcp`, elige `katalink` y entra con tu cuenta de
Katalink: eliges la tienda y tocas «Autorizar». En Cowork: Personalizar › Plugins › Agregar, y conecta Katalink en
Conectores, en la página del plugin.

Necesitas una tienda de Katalink en el plan Pro, Empresa o A medida, o en sus días de prueba. Más en
https://katalink.app/conector.
