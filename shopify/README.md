# Shopify

A Shopify store through its Admin API (`2026-10`), signed in with OAuth per store: from the
cloud with TypeRule's own app, or with an app of your own (its client id and secret are the
settings).

```toml
[connectors]
shopify = "1.0"

[connections.shop]
connector = "shopify"
store = "acme"              # acme.myshopify.com; SHOP__CLIENT_ID and SHOP__CLIENT_SECRET are variables
```

| Module | What |
|---|---|
| `orders` | `ShopifyOrder`, `ShopifyLineItem`, `ShopifyFinancialStatus`: what `orders/create` and `orders/paid` send |
| `products` | `ShopifyProduct`, `ShopifyVariant` (`products/update`); `shopify_variant_by_sku` |
| `customers` | `ShopifyCustomer`, `ShopifyAddress`; `shopify_customer_name` |
| `fulfillments` | `shopify_fulfillment(…)` for `POST /fulfillments.json`, and its answer `ShopifyFulfillment` |

The webhooks are signed with the app's client secret (`X-Shopify-Hmac-Sha256`); subscribe each
topic to `https://<app>/in/shop/<path>`, the path of its `inbound`. The access token goes in
`X-Shopify-Access-Token`.

```typerule
from connectors.shopify.orders import ShopifyOrder

inbound OrderIn via shop path "/orders/create" as m: ShopifyOrder:
    key f"{m.id}"
    Sale(number=m.name, total=m.total)
```
