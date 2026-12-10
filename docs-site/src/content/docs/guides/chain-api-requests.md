---
title: How to chain API requests
description: "Chain API requests without scripts: pass an ID or token from one response to the next request, log in as several users, and run the whole chain with one command."
---

Chaining API requests means using the result of one request in the next: log
in, create a record, read its ID, call the endpoint you actually wanted to
test. This guide shows how to declare a chain once in Reqloom and have it
resolved for you, using the marketplace sample that ships in the repository.

## The usual way, and where it breaks

In an HTTP client, a chain is a list of requests plus a script on each one
that saves a value for the next — `pm.environment.set(...)` in one request,
read back in another. The order lives in your head or in the folder order.
Run one request out of turn, or let a token expire, and the chain fails in a
way that has nothing to do with the endpoint under test.

Reqloom moves the order into the schema. Each operation says what it needs,
and the engine works out what to run first.

## 1. Extract a value from a response

An operation names the values it produces with `extract`. Here the vendor
creates a product and the response's `data.id` becomes `product_id`:

```yaml title="resources/products.yaml"
name: product
operations:
  create:
    method: POST
    path: /api/v1/vendors/{{vendor.vendor_id}}/products
    actor: vendor
    body:
      name: "Demo Product {{$.uuid}}"
      price: 999
      stock: 50
    expect_status: 201
    extract:
      product_id: $.data.id
```

## 2. Use it in a later request

Any later operation refers to the value as `{{product.product_id}}`, in the
path, the body, a header or a query parameter:

```yaml title="resources/cart.yaml"
name: cart
operations:
  add_item:
    method: POST
    path: /api/v1/cart/items
    actor: customer
    depends_on: [product.publish]
    body:
      product_id: "{{product.product_id}}"
      quantity: 2
    expect_status: 200
    extract:
      cart_item_id: $.data.id
```

The reference is itself a dependency: whatever produces `product_id` has to
run first. `depends_on` is for prerequisites that return nothing you read but
still have to happen — here, publishing the product before it can be bought.
More in [dependency resolution](/concepts/dependencies/).

## 3. Log in as more than one user

Real chains cross identities: a vendor lists a product, a customer buys it, an
admin approves the refund. Each identity is an *actor*, declared once with how
it logs in and what it attaches to its requests:

```yaml title="actors/vendor.yaml"
name: vendor
auth:
  strategy: simple
  method: POST
  path: /api/v1/auth/vendor/login
  body:
    email: "{{env.vendor_email}}"
    password: "{{env.vendor_password}}"
  expect_status: 200
  extract:
    token: $.data.accessToken
    vendor_id: $.data.user.id
session:
  ttl: 15m
inject:
  headers:
    Authorization: "Bearer {{vendor.token}}"
```

An operation picks its identity with `actor:`. The login is not a step you
write; it happens when the first step that needs it runs, and the session is
cached for the rest of the chain. See [actors](/concepts/actors/) and
[sessions](/concepts/sessions/).

## 4. Run one endpoint, get the whole chain

Name the endpoint you care about:

```bash
reqloom run refund.approve --project samples/marketplace
```

```ansi
Loaded project: MarketplaceAPI (3 actors, 5 resources)
Running: refund.approve (chain of 7 steps, env=local)
  [1] Running: product.create (attempt 1)
  [2] Running: product.publish (attempt 1)
  [3] Running: cart.add_item (attempt 1)
  [4] Running: order.create (attempt 1)
  [5] Running: order.pay (attempt 1)
  [6] Running: refund.request (attempt 1)
  [7] Running: refund.approve (attempt 1)

Result: SUCCEEDED
```

Seven requests across three actors, in an order nobody wrote down. Operations
the target does not depend on are not sent.

## 5. When a step in the chain fails

The failing step reports an error code, and everything after it is marked
`BLOCK` instead of being attempted:

```ansi
--- Chain Summary ---
Target: refund.approve   Env: local   Outcome: FAILED
  FAIL   product.create (0ms) err=E_SESSION_REFRESH_FAILED
  BLOCK  product.publish (0ms) err=—
  BLOCK  cart.add_item (0ms) err=—
  BLOCK  order.create (0ms) err=—
  BLOCK  order.pay (0ms) err=—
  BLOCK  refund.request (0ms) err=—
  BLOCK  refund.approve (0ms) err=—
```

Fix the first failure and run again, rather than debugging seven requests.
The codes are listed under [error codes](/reference/error-codes/).

## 6. Run the chain in CI

The same command runs in a pipeline. The exit code is `0` when the chain
succeeds and `1` when it ran and failed, and the result can be written as
JUnit XML or JSON:

```bash
reqloom run refund.approve --format junit --output results.xml
```

Details: [`reqloom run`](/cli/run/).

## Start from what you already have

You don't have to write the schema by hand. `reqloom import` turns an OpenAPI
spec or a Postman collection into a project:

```bash
reqloom import school-api.postman_collection.json --out school-api
```

Then check it with `reqloom lint` and read the review notes the importer
prints for anything it could not resolve cleanly. See [`reqloom import`](/cli/import/) and the [importer
playbook](/ai-importer/playbook/).

## Next

- [5-minute tour](/start/tour/) — run the chain above on the sample
- [Authoring guide](/schema/authoring/) — write your own schema by example
- [Reqloom compared with other API tools](/start/compare/)
- [Coming from Postman](/guides/postman-alternative/) — move a collection over
