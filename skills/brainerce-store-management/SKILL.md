---
name: brainerce-store-management
description: 'Run a Brainerce store from Claude. Products, stock, orders, fulfilment, customers, coupons, discount rules, shipping, tax and reports each have a named tool; everything else (loyalty, bundles, returns, blog and pages, email campaigns, segments, automations, SEO, regions, purchase orders, gift cards, digital downloads, events, webhooks) is a GraphQL field you look up in the schema and run. Also use when the merchant asks what the store can do or how a feature works. For store owners.'
compatibility: Claude
maintainer: Brainerce
metadata:
  author: Brainerce
  version: '1.0.0'
---

This connection lists 33 tools: a named tool for each everyday operation, and three GraphQL tools for the rest of the store.

| Tools                                                                                                                                                          | What they do                                                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_products`, `get_product`, `count_products`, `create_product`, `update_product`, `set_product_stock`, `set_variant_stock`, `list_categories`, `list_tags` | The catalogue and its stock.                                                                                                                                     |
| `list_orders`, `get_order`, `update_order_status`, `fulfill_order`, `list_customers`, `get_customer`                                                           | Orders, fulfilment and customers.                                                                                                                                |
| `create_coupon`, `list_coupons`, `create_discount_rule`, `list_discount_rules`                                                                                 | Coupons and automatic discounts.                                                                                                                                 |
| `get_store`, `get_store_analytics_summary`, `list_shipping_zones`, `list_tax_rates`                                                                            | The store, its sales summary, shipping zones and tax rates.                                                                                                      |
| `graphql_schema`, `graphql_query`, `graphql_mutation`                                                                                                          | **The fallback**, for work no named tool covers (suppliers, gift cards, reviews, content, campaigns, automations, SEO and more). One authorised field at a time. |
| `list_capabilities`                                                                                                                                            | Says what the store can do, grouped by area. Needs no sign-in.                                                                                                   |
| `get_brainerce_overview`, `list_stores`                                                                                                                        | A short overview of the platform, and the stores this connection can reach.                                                                                      |
| `search_docs`, `search_help`                                                                                                                                   | The developer documentation and the merchant help centre.                                                                                                        |
| `use_skill`                                                                                                                                                    | Reads a Brainerce playbook for a larger job (a migration, a tax setup, a campaign).                                                                              |
| `get_ai_insights`                                                                                                                                              | Store insights written by AI. It spends the merchant's AI credits, so run it only when asked.                                                                    |

## The order of work

1. **Say what you are about to do** in the merchant's words, not field names.
2. **Use the named tool when there is one.** Only when none covers the work, use GraphQL.
3. **Look the field up before writing a GraphQL document.** `graphql_schema` with no arguments lists every field name. With `search` it finds a field by what it does, and with `field` it shows one field with its arguments and enum values. Never guess a field name or an argument.
4. **`graphql_query` reads, `graphql_mutation` writes, and a mutation document carries exactly one write.** To change several records, send one call per change, or use the bulk field made for it. Do not loop over guesses.
5. **Report what the result says**, and read the change back when the merchant will rely on it. A refusal names the field it refused: pass that on and do not use a different field in its place.

## Merchant words to platform nouns

| The merchant says                            | Look up                                      |
| -------------------------------------------- | -------------------------------------------- |
| "VIP club", "members club", "loyalty levels" | loyalty tier                                 |
| "three for two", "buy two get one"           | bundle offer                                 |
| "toppings", "extras on a dish", "add-ons"    | modifier group                               |
| "newsletter", "email my customers"           | campaign                                     |
| "building fund", "fundraising goal"          | donation campaign (never an email campaign)  |
| "an About page", "a banner", "the menu"      | content (a page, a banner, the header block) |
| "an article"                                 | blog post                                    |
| "suggest products in the cart"               | product relation, type CROSS_SELL            |
| "suggest on the checkout page"               | order bump                                   |
| "how do people find me on Google"            | seo score, seo site audit                    |
| "send it to the customer", "tracking"        | shipment, manual tracking                    |
| "customer asked for a return"                | return request                               |
| "rules that run on their own"                | automation                                   |
| "an ebook", "a file they download"           | digital download (see below)                 |
| "a workshop", "tickets", "a class"           | event                                        |

## Rules that protect the merchant

- **A publish, a send or a removal is not undone by saying sorry.** Say exactly what will change and who will see it, and wait for a clear yes before a write that shoppers or customers will see (publishing a page or a post, sending a campaign, changing a price or stock level).
- **Count before a change that touches many records.** Use the preview fields (`previewMergeOrders`, `bulkAffectedCount`, `previewCustomerSegment` and the like) to say how many records change, what cannot be undone and what sends an email, then wait for a yes.
- **A send reaches real people and cannot be recalled.** For an email campaign, resolve the audience first, tell the merchant how many people it reaches, and send only after they confirm that number.
- **Read before you write.** Updates replace the fields they touch. Fetch the current value, change what was asked, and send the whole object when the call replaces rather than merges.
- **A TAG is never a product. An AUTOMATIC DISCOUNT is never a coupon CODE. A GIFT CARD is stored value, never a coupon. "Add a large size" is a variant, never a second product.**
- **A few query fields are not pure reads:** `aiInsights` spends AI credits, and `calculateShipping`, `orderShippingRates` and `seoSiteAudit` call outside services. Run them only when the merchant asked for exactly that.
- **Never repeat a full `vc_` connection id into the conversation** unless the merchant asked for it: it is the credential a storefront authenticates with.
- **Deleting is permanent.** Offer to hide it (unpublish, archive, pause) first, and delete only when the merchant says they want it gone for good.
- If the merchant has more than one store, ask which one and pass the `store` argument on every call.

## Digital products

`create_product` and `update_product` do not take download files. Create the product as usual, fetch the file with the `ingestDownloadFile` mutation (a public direct link, up to 50 MB), then attach it with the `setProductDownloadFiles` mutation. A variable product or a kit takes its files per variant, in the dashboard. Files over 50 MB and plain text files are dashboard tasks.

## What is not done here

State these plainly and point to the dashboard, instead of using a different tool in their place. These fields are not in the schema this connection serves:

- Refunds, recording that an order was paid, changing an order's payment method, sending a payment link, taking a payment from a customer, buying a shipping or return label (it charges the merchant's carrier account; quoting rates is fine), closing a return with a refund, starting a recurring payment, refunding a donation or an event registration.
- Connecting a payment provider, entering its credentials, switching it between test and live, or binding one to a region. `storeSetupStatus` reports whether the store can take money.
- Changing the Brainerce plan.

## When something fails

- **"Sign in" or an authorization prompt:** the merchant has to connect their store. Tell them, and retry after they have.
- **"Insufficient scope":** the connection was approved without that permission. Tell the merchant which permission and that they can approve it again when asked.
- **A refusal that names a field:** it is not available here. Say so and point to the dashboard. Do not guess another field.
- **A tool name you remember from elsewhere that is not in the table above** (for example a supplier or gift-card tool): it is not listed here. The same operation is a GraphQL field, so look it up with `graphql_schema`.
- **A field the schema does not list:** it does not exist here. Search again with a plainer noun, and if there is still nothing, say what could not be found.
