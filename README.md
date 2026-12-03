# TypeRule connectors

The connectors TypeRule publishes to its registry: packages of TypeRule code for another
system, used by projects with `typerule add connector <name>` (see the reference,
`core/docs/reference/connectors.md`).

| Folder | Connector |
|---|---|
| `stripe/` | Stripe: PaymentIntents and Checkout Sessions made by an outbound, the webhooks of payments, refunds and checkouts |
| `shopify/` | Shopify: the orders, products and customers of a store and their webhooks, fulfillments sent back; signed in per store with OAuth |

## A connector

```text
stripe/
  connector.toml        name, version, the connection it needs, its settings
  objects.tr, …         modules: records, enums, functions (relative imports: `from .objects import …`)
  tests/app.tr          a small model the tests run on, through a connection named as the connector
  tests/*.test.tr       tests with the provider's payloads (`receive … file`, `expect sent`, `deliver … reply`)
  tests/payloads/       what the provider sends, as it sends it
  README.md
```

Each connector names what it declares after itself (`StripePaymentIntent`, `shopify_fulfillment`):
a name is declared once in a project, and a project has its own `Order` and `Customer`. A
connector depends on the standard library only.

## Writing and checking one

From this folder, with the `typerule` of the workspace:

```bash
typerule connectors check stripe                      # compiles it alone, runs its tests, compares its API
typerule connectors check stripe --against ../old/stripe   # with the version before it, in a folder
```

`check` refuses a version whose number is not what its changes need: a removal, a type
changed, a required field or a value of an enum added is a new major; an addition a minor;
the same API a patch. Without `--against` it compares with the latest version of the registry
(`typerule cloud login` first).

To try one in a project before it is published:

```bash
cd my-project
typerule add connector ../connectors/stripe          # vendored in connectors/stripe/, pinned by typerule.lock
typerule connectors update stripe                    # after each change of the connector
typerule connectors test stripe
```

## Publishing

Raise the version in `connector.toml`, run `typerule connectors check`, then pack the folder
with its files at the root of the archive and publish it to the registry (TypeRule's staff):

```bash
tar -czf stripe-1.0.0.tar.gz -C stripe .
# POST /admin/connectors with the .tar.gz (the control's admin API)
```

This repository is github.com/typerule/connectors; `q ship` pushes it with the others. The
connectors are under the Apache License 2.0 (`LICENSE`), as the core is: a project that uses one
has its sources in its own `connectors/` folder.
