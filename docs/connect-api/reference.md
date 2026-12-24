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
| `POST` | `/interop` | Start a Patient Access API (OAuth carrier) connection |
| `GET` | `/interop` | Read the Patient Access API result: status and policy holder id |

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

Carrier detail, including the schema for its credential form. An
`employer_id` or `payer_id` of `0` returns `404`.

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
| `onboard_form` | JSON Schema for the carrier's credential fields. `null` when there is no form to fill in, for example when the carrier cannot be connected. |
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

**Errors**

| Status | Meaning |
|---|---|
| `409` (`sign_in_in_progress`) | Someone else is signing in to this connection. `message` says whether your change was saved. |
| `503` | Two cases, listed below. `message` tells them apart, so show it. |

The two `503` cases:

- Nothing was saved. `message`: "We could not save your change right
  now, and nothing was changed. Please try again in a few minutes."
- The login is saved but not checked. `message` says whether we check it
  ourselves later or the member has to submit it again.

---

## PUT /policy_holder/\{policy_holder_id\}

Identical body, response and errors to the `POST`. Use when the member
is fixing credentials on a connection that already exists rather than
making a new one.

If the login details changed while a validation was running, that
validation ends as `REVOKED` and the response has a new `task_id` and
`task_token`. Stop using the old ones. Unchanged details return the
running `task_id`. An empty text counts as no value, so changing one into
the other is no change.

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

Only the person who follows a validation sees its steps. Anyone else gets
`PENDING` with `info: null`, until the validation ends. The member whose
login it is also sees the steps of a validation that staff started.

You can also get this plain `PENDING` for a moment when we cannot tell
who follows the validation. Keep polling.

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

**Status codes**

| Status | Meaning |
|---|---|
| `200` | The answer was accepted. |
| `404` | "This sign-in is no longer waiting for an answer. Please connect to your insurance carrier again." You get the same answer when the validation belongs to someone else or does not exist. |
| `503` | "We could not reach this sign-in right now. Please try again in a moment." No code was used up. Send the same answer again. |

If the validation you answered has ended or was replaced, the answer goes
to your own new validation when that one waits at the same step. The
response then has another `id`. Follow that one from now on. Otherwise you
get the `404`.

A member who answers a validation that staff started takes it over.

Widgets before 0.8 do not know these answers. For a validation that has
ended or was replaced, `PUT` returns `200` with that validation's state and
the answer is not used. For a replaced one, `GET` then reports `FAILURE`
with a message, not `REVOKED`, and the widget offers to try again.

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

A `taken_over` event means that someone else now follows this validation.
The stream ends after this event.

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
TPA Stream. The member's browser then returns to a page you choose.

**This step requires a browser.** There is no server-to-server
equivalent, because the member authenticates directly with the carrier.

Every call in this flow sends the same `X-Connect-State-Id` header: an
opaque string you generate per member session and reuse across the
flow. `/interop` returns `400` without it.

### The flow {#interop-flow}

1. **Start the flow.** Call [`POST /interop`](#post-interop).
2. **Get the sign-in URL.** Call
   [`GET /payer/{employer_id}/{payer_id}`](#get-payer) with the same
   `X-Connect-State-Id`, and with `referer` set to your own return page.
   Read `interoperability_authorization_url` from the response.
3. **Send the member's browser to that URL.** The member signs in at
   the carrier and approves access.
4. **The member returns to your `referer` page.** See
   [The return page](#interop-return-page).
5. **Get the result.** From your server, call
   [`GET /interop`](#get-interop) with the same `X-Connect-State-Id`.
   It returns the status and the policy holder id. See
   [Getting the policy holder id](#interop-policy-holder).

Fetch a fresh `interoperability_authorization_url` for each attempt
rather than storing one. If a carrier reports
`supports_interoperability_apis: true` but the URL is missing, its setup
is incomplete on our side; contact support rather than retrying.

### POST /interop {#post-interop}

**Body** — `user_email` (required).

Marks the flow as started for this state id. It does not return a
sign-in URL; that comes from
[`GET /payer/{employer_id}/{payer_id}`](#get-payer).

**Response** — `status` (`IN_PROGRESS`) and `redis_key` (internal;
ignore it).

[`GET /interop`](#get-interop) reports the result once the member
returns.

### GET /interop {#get-interop}

Reports where the flow stands for one state id. Send the same
`X-Connect-State-Id` you used on `POST /interop`. It takes no body and
no query parameters.

**Response** — a `data` object with `status`, `ph_id` and `error`
(`redis_key` is internal; ignore it). The values are strings or `null`.

| Moment | `status` | `ph_id` | `error` |
|---|---|---|---|
| Member has not returned yet | `IN_PROGRESS` | `null` | `null` |
| Sign-in worked | `SUCCESS` | The policy holder id | `null` |
| Sign-in failed | `FAILURE` | `null` | The carrier's reason, if it is safe to show the member; otherwise `null` |
| Nothing found (never started, or expired) | `null` | `null` | `null` |

For example, after a successful sign-in:

```json
{
  "data": {
    "redis_key": "...",
    "status": "SUCCESS",
    "ph_id": "12345",
    "error": null
  }
}
```

Call it after the member comes back to your return page, not before.
The result is kept for ten minutes after the member returns, so read it
then. Without an `X-Connect-State-Id` header it returns `400`.

### The return page {#interop-return-page}

After the member signs in, the browser goes to your `referer` with
parameters added to it:

- A successful sign-in adds `interop_connected=true` and
  `interop_payer_name` (the carrier's name).
- A failed sign-in adds `interop_error=true`, plus
  `interop_error_message` when the carrier gave a reason that is safe
  to show the member.

The rest of your `referer` is kept as you sent it. To know which member
has just returned, put your own session id in it, for example in the
path: `https://app.example.com/carrier-return/8f2c41`. Do not put it
after a `#`, because the parameters are added to the end of the URL.

The return URL never carries a token or credential.

`referer` must be an absolute URL. If your key's
[embed origin allowlist](/connect/origin-policy#per-key-allowlist-optional)
is in `enforce` mode, its origin must be on that list. A `referer` that
is missing, or not on the list, sends the member to a TPA Stream page
that shows the outcome instead of to your page.

### Getting the policy holder id {#interop-policy-holder}

The connection is a policy holder like any other. There are two ways
to get its id.

**Right after the member returns.** Call
[`GET /interop`](#get-interop) with the same `X-Connect-State-Id`.
`status` is `SUCCESS` and `ph_id` is the policy holder id. The browser
never carries the id, so this call is the way to match the connection to
your member.

**When the first crawl completes.** The id reaches you the same way as
for a credential connection:

- The [First Crawl Completion Webhook](/connect/webhooks-crawl) carries
  `policy_holder.id`, `success` and `members[].id`. See the
  [payload example](/connect/webhook-examples#crawl-webhook).
- The [Events Feed](/connect/events-feed) carries the same moment as a
  `crawl_completion` event with `policy_holder_id`.

Both depend on a first crawl completion webhook URL being configured
for your account.

---

## Response headers worth reading

| Header | Notes |
|---|---|
| `X-Request-Id` | Log this. It is how we find your request in our logs. |
| `X-Set-Connect-Access-Token` | A rolling replacement connect access token. Use it on subsequent requests instead of re-minting. |
