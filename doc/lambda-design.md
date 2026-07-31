# Lambda design

Two entry points — `src/submit/handler.ts` (public) and `src/admin/handler.ts` (owner-only) — over
one shared implementation in `src/shared/`.

## Two handlers, one implementation

Everything that touches data lives in `src/shared/repository.ts`. There is exactly one
implementation of each access pattern, used by both entry points.

The alternative — each entry point talking to DynamoDB directly — produces several slightly different
versions of the same query, and a change to the schema means finding all of them. Worse, when
authorisation is written per-route, one route eventually ships without it. Both failure modes are
avoided structurally here rather than by review discipline.

`src/shared/` also holds `types.ts` (one definition of the stored shape, not one per consumer),
`validate.ts`, `recaptcha.ts`, `secrets.ts` and `response.ts`.

## Storage schema

Single DynamoDB table:

- **Partition key `pk`** — the constant string `"CONTACT"`
- **Sort key `submittedAt`** — ISO 8601, therefore lexicographically sortable
- **GSI `messageId-index`** on the per-submission UUID

One logical partition is correct here. Contact-form volume for a small site is nowhere near a
partition's throughput limit, and a constant partition key is what makes the listing query cheap.

**Listing is a `Query` with `ScanIndexForward: false`, `Limit` and `ExclusiveStartKey`** — newest
first, with real cursor pagination. Not a `Scan` with an in-memory sort and an offset slice, which
reads the entire table on every request and gets slower forever as submissions accumulate.

**Get and delete by id go through the GSI**, then delete against the base table's real key. Both
operations are indexed lookups; neither scans. The index exists because the code uses it.

The `status` attribute (`new` / `spam`) is filterable on the listing query, which is what makes the
spam box reviewable separately from real messages.

## The admin handler contains no authentication code

Its Function URL is configured with `AWS_IAM` authorization, so AWS rejects unsigned and
wrongly-signed requests before the function is ever invoked. The platform is the entire boundary.

This is why the handler can dispatch on method and path without an auth check on each branch: there
is no per-route decision to get wrong, and adding a route cannot accidentally add an unauthenticated
one.

The trade-off is that reading entries requires a SigV4-signed request rather than a plain `curl`.

Note that `AWS_IAM` authorization on a Function URL controls *which* signed requests AWS accepts; it
grants nobody access by itself. Without an explicit `lambda:InvokeFunctionUrl` permission for a
principal, the URL is unreachable by everyone — including the account that owns it. That grant is the
module's `admin_allowed_principal_arns`.

## A bad reCAPTCHA verdict never rejects a submission

**Every submission is stored.** A low score, a wrong action, a missing token, or reCAPTCHA being
unreachable all store the entry tagged `status: 'spam'` — with `recaptchaScore: null` when no
assessment could be made at all — rather than returning an error.

reCAPTCHA has false positives. Rejecting on a bad verdict means a legitimate message disappears with
no record and no way for the site owner to discover it: the visitor believes they made contact, and
nobody has their message. Storing it in a reviewable spam box fails in the direction that loses
nothing.

What *does* fail hard:

| Condition | Result |
| --- | --- |
| Malformed body, missing or invalid fields | 4xx — reCAPTCHA has no opinion on these |
| Configuration or secret fails to load | 500 — an operational fault, not a spam signal |
| Store unreachable | 500 |
| Any reCAPTCHA outcome at all | Stored, tagged appropriately |

The distinction that matters: a **failure to assess** (Google unreachable, no token sent) is a spam
tag, while a **failure to operate** (the secret cannot be read) is a 500. The second must stay
visible as an error rather than quietly filling the spam box with entries nobody knows are
unassessed.

## Validation

`zod` in `validate.ts`, one schema, parsed once.

Field constraints are length caps and shape checks rather than character allowlists. A pattern like
`^[a-zA-Z0-9 ]*$` on a name field rejects `O'Brien` and `José` — it reads as strictness and behaves
as a bug against a large fraction of real people.
