---
title: Reqloom vs Postman, Bruno, Insomnia, Hurl and Stepci
description: "How Reqloom differs from HTTP clients and scripted API test runners: request dependencies are declared on the endpoint, so the chain is resolved for you."
---

Reqloom is an open-source API testing tool for endpoints that have
prerequisites. The other tools on this page are good at what they do; the
difference is where the *order* of requests lives.

## The short version

| If you want to… | Use |
| --- | --- |
| Compose and send one request at a time | An HTTP client: Postman, Bruno, Insomnia |
| Script one scenario from top to bottom | A linear runner: Hurl, Stepci |
| Run any endpoint and have its logins and setup calls resolved for you | Reqloom |

## Feature by feature

|                                | Postman | Bruno | Insomnia | Reqloom |
| ------------------------------ | ------- | ----- | -------- | ------- |
| Send a single request well     | <span class="yes">yes</span> | <span class="yes">yes</span> | <span class="yes">yes</span> | <span class="yes">yes</span> |
| Auto-resolved request chains   | <span class="no">no</span> | <span class="no">no</span> | <span class="no">no</span> | <span class="yes">yes</span> |
| First-class actor abstraction  | <span class="no">no</span> | <span class="no">no</span> | <span class="no">no</span> | <span class="yes">yes</span> |
| Importer for arbitrary specs   | <span class="partial">partial</span> | <span class="no">no</span> | <span class="partial">partial</span> | <span class="yes">yes</span> |
| Git-friendly schema files      | <span class="partial">partial</span> | <span class="yes">yes</span> | <span class="partial">partial</span> | <span class="yes">yes</span> |
| Open source                    | <span class="no">no</span> | <span class="yes">yes</span> | <span class="partial">partial</span> | <span class="yes">yes</span> |
| Local-first by default         | <span class="no">no</span> | <span class="yes">yes</span> | <span class="no">no</span> | <span class="yes">yes</span> |
| CLI built for CI               | <span class="partial">partial</span> | <span class="yes">yes</span> | <span class="partial">partial</span> | <span class="yes">yes</span> |

## Reqloom vs Postman, Bruno and Insomnia

Postman, Bruno, and Insomnia are HTTP clients. They model an API as a list of
requests, so anything about order lives in hand-written scripts —
`pm.environment.set(...)` in one request, read back in the next. That works,
and it stops working when someone runs the requests out of order or the
collection grows past what one person maintains.

Reqloom is a workflow engine that happens to speak HTTP. Each operation states
which actor runs it and what it needs:

```yaml title="resources/refunds.yaml"
name: refund
operations:
  approve:
    method: POST
    path: /api/v1/admin/refunds/{{refund.refund_id}}/approve
    actor: admin
    depends_on: [refund.request]
    expect_status: 200
```

Running that one operation runs the six requests before it, across three
logins, in order:

```bash
reqloom run refund.approve
```

You don't have to start over to try it. The importer turns a Postman
collection or an OpenAPI spec into a runnable schema. Coming from Postman? See
[Reqloom as a Postman alternative](/guides/postman-alternative/) for how each
Postman concept maps across and how to move a collection over.

## Reqloom vs Hurl and Stepci

Hurl and Stepci model workflows properly, but linearly: you author a full
script per scenario, and twenty endpoints means twenty scripts with duplicated
setup.

In Reqloom, dependencies are declared on the endpoint, not scripted per
scenario. Declare that `refund.approve` needs `refund.request` once, and every
chain that passes through it gets the ordering for free. Change the schema and
the chains re-derive themselves.

## When Reqloom is the wrong tool

- **One request at a time.** If nothing you test has prerequisites, an HTTP
  client is the right tool and Reqloom is overhead.
- **Load testing.** Use k6 or Gatling.
- **A hosted collaboration workspace.** Git is the sharing model — the schema
  is plain YAML that diffs and merges.

## Next

- [What is Reqloom?](/start/overview/) — the problem and the model in one page
- [5-minute tour](/start/tour/) — watch a seven-step chain resolve on the sample
- [Chain API requests](/guides/chain-api-requests/) — the declarative way, step by step
