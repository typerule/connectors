# Stripe

Payments with Stripe, on API version `2025-09-30.clover` (sent as `Stripe-Version` with every
request).

```toml
[connectors]
stripe = "1.0"

[connections.payments]
connector = "stripe"        # PAYMENTS__API_KEY and PAYMENTS__WEBHOOK_SECRET are its variables
```

| Module | What |
|---|---|
| `objects` | `StripePaymentIntent`, `StripeCharge`, `StripeCheckoutSession`, `StripeIntentStatus`; `stripe_amount(minor, currency)` and `stripe_minor_units(amount, currency)` |
| `events` | the webhooks: `StripePaymentSucceeded` (`payment_intent.succeeded`), `StripePaymentFailed` (`payment_intent.payment_failed`), `StripeChargeRefunded` (`charge.refunded`), `StripeCheckoutCompleted` (`checkout.session.completed`) |
| `requests` | what an outbound posts (Stripe takes forms): `stripe_payment_intent(…)` for `/v1/payment_intents`, `stripe_checkout(…)` and `stripe_checkout_line(…)` for `/v1/checkout/sessions` |

Each event type gets an endpoint of its own in the Dashboard's Webhooks:
`https://<app>/in/payments/<path>`, the path of its `inbound`. The `reference` given to a
request goes in the object's `metadata[reference]`, and comes back in each webhook about it.

```typerule
from connectors.stripe.objects import StripePaymentIntent
from connectors.stripe.events import StripePaymentSucceeded
from connectors.stripe.requests import stripe_payment_intent

outbound PaymentRequested via payments as e:
    reply StripePaymentIntent
    key f"payment-{e.order.number}"
    post("/v1/payment_intents", stripe_payment_intent(e.order.total, "EUR", e.order.number))

inbound PaymentIn via payments path "/payments/succeeded" as m: StripePaymentSucceeded:
    key m.id
    let o = Order.where(x => x.number == (m.intent.reference ?? "")).first() ?? fail "no order"
    o.paid()
```
