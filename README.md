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

Para instalarlo en Claude Code, los dos comandos de arriba; después, `/mcp`, elige `katalink` y entra con tu cuenta de
Katalink: eliges la tienda y tocas «Autorizar». En Cowork: Personalizar › Plugins › Agregar, y conecta Katalink en
Conectores, en la página del plugin.

Necesitas una tienda de Katalink en el plan Pro, Empresa o A medida, o en sus días de prueba. Más en
https://katalink.app/conector.
