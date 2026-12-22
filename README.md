# Brainerce Store Manager

Run your [Brainerce](https://brainerce.com) store from Claude. Brainerce is a headless commerce platform: products, stock, orders, customers, discounts, shipping, tax, content and reports behind one account. This plugin connects Claude to your store and teaches it how to work in it.

## Install

In Claude Code:

```
/plugin marketplace add brainerce/claude-plugin
/plugin install brainerce-store-manager@brainerce-claude
```

In Claude (claude.ai or Desktop), add it from the plugin directory. The first time Claude uses the connection, it opens a Brainerce sign-in in your browser. You choose the store and the permissions to grant. There is no API key to copy.

## What it does

The connection lists 33 tools. Products and stock, orders and fulfilment, customers, coupons and discount rules, the store, shipping zones, tax rates and sales reports each have a named tool. Everything else the store can do (content and the blog, email campaigns, loyalty, returns, automations, SEO, gift cards, suppliers and more) is reached through the store's GraphQL schema, one authorised field at a time. It can also search the Brainerce documentation and help centre.

The plugin adds one skill, `brainerce-store-management`: written instructions Claude loads when a request matches, so it picks the right tool and asks before changes that shoppers or customers will see.

## What it sends, and what it will not do

- **`brainerce` (mcp.brainerce.com/api/mcp/claude-full):** your store, behind a Brainerce sign-in. It receives the actions Claude takes in the store you chose, and acts only with the permissions you approve on the consent screen. The connection is bound to one store and cannot reach another merchant's store.
- The plugin runs no scripts or local programs, fetches nothing else, and contains no credentials or API keys.
- Tools that change or remove something are marked, so Claude asks before running them.
- Refunds, recording an order as paid, payment links, taking a payment, buying a shipping label, changing a payment method and connecting a payment provider stay in the Brainerce dashboard, with or without this plugin.

## Support

Help centre: https://brainerce.com/help/mcp. Contact: https://brainerce.com/support.

## License

MIT, see `LICENSE`.
