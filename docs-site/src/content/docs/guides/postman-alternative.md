---
title: An open-source Postman alternative for chained API requests
description: "Reqloom is an open-source, local-first Postman alternative for APIs where requests depend on each other. Import your Postman collection and run any endpoint's chain."
---

Reqloom is an open-source, local-first alternative to Postman for one kind of
work: testing endpoints that need other requests to run first. It imports your
Postman collection, replaces the scripts that pass IDs and tokens between
requests with a few lines of YAML, and then runs any endpoint with everything
it depends on.

## When Reqloom is a better fit than Postman

Reqloom is worth trying if your collection looks like this:

- **It only works when run top to bottom.** Run one request on its own and it
  fails, because an earlier request was supposed to set a variable.
- **Most of your test scripts copy values.** `pm.environment.set(...)` in one
  request, `{{order_id}}` in the next.
- **You test as several users.** Admin, vendor and customer, each with a token
  you swap by hand or with a pre-request script.
- **You want the tests in git.** Plain YAML files next to the code, reviewed in
  pull requests, with diffs you can read.
- **You want it local and open.** The engine, CLI and desktop app are Apache 2.0.
  Projects and run history stay on your machine, and secrets stay in your OS
  keychain.

If you mostly send one request at a time to see what comes back, Postman is the
better tool and Reqloom is overhead.

## Postman concepts in Reqloom

| Postman | Reqloom |
| --- | --- |
| Collection | A project (`reqloom.yaml` and its files) |
| Folder | A [resource](/concepts/resources/) |
| Request | An operation |
| Environment | `environments/<name>.yaml`, chosen with `--env` |
| `{{variable}}` from an environment | `{{env.variable}}` |
| `pm.environment.set(...)` in a test script | `extract:` on the operation that produces the value |
| A request that reads a value an earlier one set | A [reference](/concepts/variables/) such as `{{order.order_id}}`, plus `depends_on` |
| Auth settings or a token variable | An [actor](/concepts/actors/) that logs itself in |
| `pm.test(...)` status and body checks | `expect_status` and [`assert`](/schema/advanced-operations/#assertions) |
| Collection Runner | `reqloom run <operation>`, which runs only what that operation needs |
| Running a collection in CI | `reqloom run` with `--format junit` or `--format json` |

## The difference in one example

In Postman, the order ID is global state that a test script sets:

```js
// Postman test script on "Create order"
pm.environment.set("order_id", pm.response.json().data.id);
```

Any later request reads `{{order_id}}`, and it only works if "Create order" ran
first in this session.

In Reqloom, the value belongs to the operation that produces it (shortened from
the marketplace sample):

```yaml title="resources/orders.yaml"
name: order
operations:
  create:
    method: POST
    path: /api/v1/orders
    actor: customer
    expect_status: 201
    extract:
      order_id: $.data.id
```

and the request that needs it says so:

```yaml
  get:
    method: GET
    path: /api/v1/orders/{{order.order_id}}
    actor: customer
    depends_on: [order.create]
    expect_status: 200
```

Now `reqloom run order.get` works on its own. Reqloom runs `order.create` and
everything it needs first, logs the customer in, and passes the ID along. You
never maintain a run order.

## Move a Postman collection over

1. **Export the collection** from Postman as Collection v2.1.
2. **Import it.** Folders become resources, requests become operations, and
   collection variables become environment variables. Tokens found in headers
   move into the project's secrets.

   ```bash
   reqloom import my-collection.postman_collection.json --out my-api
   ```

3. **Check it loads.**

   ```bash
   reqloom lint --project my-api
   ```

4. **Turn scripts into declarations.** Pre-request and test scripts are not
   converted. Every `pm.environment.set(...)` becomes an `extract`, and every
   request that reads that value gets a reference and a `depends_on`.
5. **Replace the token variable with an actor** that logs in, then add
   `actor:` to the operations that use it.
6. **Add `expect_status`.** A collection doesn't record the status it expects,
   so imported operations accept any response, a `500` included, until you add
   one.
7. **Run one endpoint**, for example `order.ship`, and let Reqloom work out the
   rest:

   ```bash
   reqloom run order.ship --project my-api
   ```

Wire only the chains you test, not every request in the collection. The
[Postman import guide](/ai-importer/postman/) covers each step in detail, and
the [AI importer](/ai-importer/playbook/) can propose actors and dependencies
from a script-heavy collection.

## What Reqloom does not replace

- **Hosted workspaces.** There is no shared cloud workspace; teams share the
  project through git.
- **Mock servers and monitors.** Reqloom runs requests and checks responses; it
  does not serve mock responses or run scheduled checks for you.
- **Load testing.** Use k6 or Gatling.

## Next

- [Install Reqloom](/start/install/) — desktop app for macOS, Windows and Linux,
  and the CLI
- [How to chain API requests](/guides/chain-api-requests/) — the model, step by
  step, on the sample project
- [Reqloom compared with other API tools](/start/compare/) — Postman, Bruno,
  Insomnia, Hurl and Stepci side by side
