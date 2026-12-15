---
title: Connect API Reference
sidebar_label: Endpoint reference
---

# Endpoint reference

Base URL: `https://app.tpastream.com/connect/v1`

Every request needs the headers described in
[Authentication](/connect-api/authentication#headers). Every request
except `POST /bootstrap` must also
[identify the member](/connect-api/authentication#identifying-the-member).

All successful responses are wrapped in a `data` envelope:

```json
{ "data": { } }
```

## Endpoints at a glance

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/bootstrap` | Bootstrap the member; list carriers |
| `GET` | `/payer/{employer_id}/{payer_id}` | Carrier detail and credential schema |
| `GET` | `/terms_of_service` | Current terms of use HTML |
| `POST` | `/policy_holder` | Submit credentials, start validation |
| `PUT` | `/policy_holder/{id}` | Resubmit credentials for an existing connection |
| `GET` | `/policy_holder/{id}` | Connection status |
| `GET` | `/validate-credentials/{ph_id}/{task_id}` | Validation state |
| `PUT` | `/validate-credentials/{ph_id}/{task_id}` | Supply an MFA method or code |
| `GET` | `/fix-credentials` | All of the member's connections |
| `GET` `POST` | `/interop` | Start and poll a Patient Access API (OAuth carrier) connection |

---

## POST /bootstrap

Creates or resolves the member, attaches them to the employer, and
returns the carriers available to them. The only endpoint that may
reference a member who does not exist yet.

**Body**

| Field | Type | Required | Notes |
|---|---|---|---|
| `system_key` | string | Yes | Your identifier for the employer. |
| `vendor` | string | Yes | Your vendor label. |
| `employer_name` | string | Yes | Display name; used if the employer is being created. |
| `user_email` | string | Yes | The member's email. Becomes their identity for every later call. |
| `user_first_name` | string | Yes | |
| `user_last_name` | string | Yes | |
| `date_of_birth` | string | No | `YYYY-MM-DD`. |
| `phone_number` | string | No | |
| `member_system_key` | string | No | Your identifier for the member. |

**Response** — `data.user`, `data.employer`, `data.tenant`,
`data.payers` (array of `{id, name, logo_url}`).

Safe to call repeatedly for the same member; it resolves rather than
duplicating.

---

## GET /payer/\{employer_id\}/\{payer_id\} {#get-payer}

Carrier detail, including the schema for its credential form.

**Query** — `email` (required), `referer` (optional). `referer` is
used only by [Patient Access API](#patient-access-api) carriers: it is
the absolute URL of the page the member's browser returns to after they
sign in at the carrier. See [The return page](#interop-return-page).

**Headers** — for a Patient Access API carrier, send the
`X-Connect-State-Id` you also send to [`/interop`](#patient-access-api).
The sign-in URL in the response is tied to that state id.

**Response**

| Field | Notes |
|---|---|
| `id`, `name`, `logo_url` | Display basics. |
| `onboard_form` | JSON Schema for the carrier's credential fields. |
| `onboard_ui_schema` | Presentation hints for those fields. |
| `has_security_questions` | Whether the carrier may ask security questions. |
| `supports_interoperability_apis` | `true` means OAuth redirect, not credentials. See [Patient Access API](#patient-access-api). |
| `interoperability_authorization_url` | Present only when `supports_interoperability_apis` is `true`. The carrier sign-in page to send the member's browser to. |
| `register_url` | Where a member with no carrier account should sign up. |
| `website_home_url_netloc` | The carrier's portal host, for display. |
| `redirect_vendor_name` | Set when the carrier authenticates through a third party. |
| `blogs` | Optional help articles: `id`, `title`, `article`. |

Drive your form from `onboard_form` rather than hard-coding per-carrier
fields, so carrier changes don't require a deploy.

---

## GET /terms_of_service

**Query** — `email` (required).

**Response** — `data.html_string`, the current terms of use as HTML.

Fetch and render this rather than reproducing the text. The member's
acceptance is recorded through `accept` and `tenants_accept` on the
credential submit.

---

## POST /policy_holder

Submits credentials, creates the connection, and dispatches a validation
against the carrier.

**Body**

| Field | Type | Required | Notes |
|---|---|---|---|
| `user_email` | string | Yes | Identifies the member. May be supplied as `user.email` instead. |
| `employer_id` | integer | Yes | From the bootstrap response. |
| `payer_id` | integer | Yes | May also be supplied as `payer.id`. |
| `username` | string | Usually | Whatever the carrier calls it. |
| `password` | string | Usually | |
| `date_of_birth` | string | Carrier-dependent | `YYYY-MM-DD`, or `null`. |
| `member_id` | integer | No | Attach to a specific member record. |
| `accept` | boolean | Yes | Member accepted the terms of use. Falsy returns `403`. |
| `tenants_accept` | array | Yes | Non-empty array of tenant ids the member consented to. A string is rejected. |

Any additional fields declared by the carrier's `onboard_form` go at the
top level of the same object. They are validated against that schema;
failures return `422` with per-field detail.

**Response**

| Field | Notes |
|---|---|
| `policy_holder_id` | The connection. Persist this. |
| `task_id` | The running validation. Poll it. |
| `task_token` | Only needed for the [event stream](/connect-api/two-factor#watching-progress-server-sent-events). |

---

## PUT /policy_holder/\{policy_holder_id\}

Identical body and response to the `POST`. Use when the member is fixing
credentials on a connection that already exists rather than making a new
one.

Changing `username` to one already used by another connection at the same
carrier returns `403`.

---

## GET /policy_holder/\{policy_holder_id\}

**Query** — `email` (required), `employer_id` (required).

**Response**

| Field | Notes |
|---|---|
| `policy_holder_id`, `uuid` | Identifiers. |
| `payer_id` | The carrier. |
| `login_problem` | `null` when healthy; otherwise names the issue. |
| `login_needs_correction` | `true` when the member must act. |
| `login_correction_message` | What to tell them. |
| `last_successful_crawl_end` | Timestamp of the last successful data pull, or `null`. |
| `claims_synced_count` | Claims retrieved so far. |
| `most_recent_claim_date` | Date of the newest claim. |
| `members` | `id`, `first_name`, `last_name`. |

Note that `login_problem` and its siblings read as `null` while a
validation is still running. Do not interpret an all-null response
mid-validation as success — drive off the validation task instead.

---

## GET /validate-credentials/\{policy_holder_id\}/\{task_id\} {#get-validate-credentials}

Point-in-time validation state — the polling alternative to the
[event stream](#event-stream). See
[Multi-factor authentication](/connect-api/two-factor) for the full state
machine.

**Query** — `email` (required).

**Response**

| Field | Notes |
|---|---|
| `id` | The task id. |
| `state` | See the [state table](/connect-api/two-factor#the-state-machine). |
| `info` | Present on MFA states. Carries `method_list` on `WAITING_FOR_METHOD_CHOICE`. |
| `credentials_are_valid` | On terminal states. `true` means the carrier accepted the login. |
| `pending` | `true` means no verdict yet and we will keep trying. |
| `message` | Member-safe explanation on failures and code rejections. |

`message` is always safe to show a member. Internal error detail is never
returned here.

---

## PUT /validate-credentials/\{policy_holder_id\}/\{task_id\}

Supplies one piece of MFA input. Send exactly one of `method` or `code`
per call.

**Body**

| Field | Type | Notes |
|---|---|---|
| `user_email` | string | Required. |
| `method` | string | The exact string from `info.method_list`. |
| `code` | string | The one-time code the member received. |

Keep watching the state after each call; this endpoint acknowledges the
input rather than reporting the outcome.

---

## Event stream {#event-stream}

```
GET https://app.tpastream.com/v3/connect/progress/{task_id}/stream?token={task_token}
```

Server-sent events for one validation task. Note the base URL: this
endpoint lives under `/v3/connect`, not under the Connect API prefix, and
authenticates with the `task_token` from the credential submit instead
of the usual headers.

Events: `state` (task status + stage data), `ping` (heartbeat,
~15s), `timeout` (per-connection ~10-minute cap reached — re-fetch the
policy holder for a fresh `task_token` and resubscribe). The stream
closes itself after a terminal state. A subscribe attempt that returns
`401` `Task not available` means the validation already finished; read
the result via the GET above.

Full usage, including the reattach loop:
[Multi-factor authentication](/connect-api/two-factor#watching-progress-server-sent-events).

## GET /fix-credentials

Every connection belonging to the member, with current status. This is
what a "manage my carriers" screen is built from.

**Query** — `email` (required).
**Headers** — requires
[`X-Connect-Access-Token`](/connect-api/authentication#your-two-keys).

**Response** — `data.user` with the member's policy holders and their
status fields.

---

## Patient Access API

Carriers with `supports_interoperability_apis: true` authenticate through
their own OAuth flow instead of accepting credentials. The member signs
in on the carrier's website, and the carrier hands the result to
TPA Stream. Your server learns the outcome by polling `GET /interop`.

**This step requires a browser.** There is no server-to-server
equivalent, because the member authenticates directly with the carrier.

Every call in this flow sends the same `X-Connect-State-Id` header: an
opaque string you generate per member session and reuse across the
flow. `/interop` returns `400` without it.

### The flow {#interop-flow}

1. **Start the flow.** Call [`POST /interop`](#post-interop).
2. **Get the sign-in URL.** Call
   [`GET /payer/{employer_id}/{payer_id}`](#get-payer) with the same
   `X-Connect-State-Id`, and with `referer` if you want the member
   returned to your own page. Read `interoperability_authorization_url`
   from the response.
3. **Send the member's browser to that URL.** Open it in a new window,
   or navigate the current tab to it. The member signs in at the carrier
   and approves access.
4. **Poll [`GET /interop`](#get-interop)** until `status` is `SUCCESS`
   or `FAILURE`. On `SUCCESS`, `ph_id` is the new connection: treat it
   like any other `policy_holder_id`. On `FAILURE`, `error` may hold a
   message that is safe to show the member.

Fetch a fresh `interoperability_authorization_url` for each attempt
rather than storing one. If a carrier reports
`supports_interoperability_apis: true` but the URL is missing, its setup
is incomplete on our side; contact support rather than retrying.

### POST /interop {#post-interop}

**Body** — `user_email` (required).

Marks the flow as started for this state id. It does not return a
sign-in URL; that comes from
[`GET /payer/{employer_id}/{payer_id}`](#get-payer).

**Response**

| Field | Notes |
|---|---|
| `status` | `IN_PROGRESS`. |
| `redis_key` | Internal. Ignore it. |

### GET /interop {#get-interop}

**Query** — `email` (required).

Reports where the flow stands.

**Response**

| Field | Notes |
|---|---|
| `status` | `IN_PROGRESS`, `SUCCESS` or `FAILURE`. `null` when no flow is known for this state id. |
| `ph_id` | On `SUCCESS`: the new connection's `policy_holder_id`. Otherwise `null`. |
| `error` | On `FAILURE`: a member-safe explanation, when the carrier gave one. Otherwise `null`. |
| `redis_key` | Internal. Ignore it. |

A started flow stays `IN_PROGRESS` for up to two hours while the member
signs in. Once the sign-in finishes, `SUCCESS` or `FAILURE` stays
readable for ten minutes. Poll every few seconds while the member is
signing in, and stop after a time limit of your choosing.

### The return page {#interop-return-page}

After the member signs in, the browser ends on one of two pages:

- **With no `referer`**, a TPA Stream page that shows the outcome. This
  suits a sign-in opened in a new window, which the member then closes.
- **With a `referer`**, your page. A successful sign-in appends
  `interop_connected=true` and `interop_payer_name=<carrier name>` to
  the URL. A failed one appends `interop_error=true`, plus
  `interop_error_message` when the carrier gave a reason.

The return URL never carries a token or credential. Its parameters are
a convenience for your page, for example to confirm the connection by
carrier name straight away. `GET /interop` is the authoritative result
in both cases.

If your key's
[embed origin allowlist](/connect/origin-policy#per-key-allowlist-optional)
is in `enforce` mode, the `referer` must be an absolute URL whose origin
is on that list. A `referer` that is not on the list is ignored, and the
member ends on the TPA Stream page instead. Polling reports the result
either way.

---

## Response headers worth reading

| Header | Notes |
|---|---|
| `X-Request-Id` | Log this. It is how we find your request in our logs. |
| `X-Set-Connect-Access-Token` | A rolling replacement connect access token. Use it on subsequent requests instead of re-minting. |
