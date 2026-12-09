---
title: Deductible and Out-of-Pocket Progress
sidebar_label: Deductible and Out-of-Pocket Progress
---

# Deductible and Out-of-Pocket Progress

`GET /api/v3/policy_holder/<policy_holder_id>/benefit-progress` returns how
far a policy holder's members have got toward their deductible,
out-of-pocket maximum and benefit maximums, as the carrier shows it on its
member site. The full parameter and response reference is in the
[API Reference](/api-reference/tpa-stream-api).

The values are read automatically during the normal crawl, for supported
carriers only. Every tenant can use the route. There is nothing to switch
on.

## When values update

Values update after the policy holder's next successful sync with the
carrier. Each item has two timestamps that tell you how fresh it is:

- `observed_at` is when a crawl first saw these exact values.
- `last_seen_at` is when a crawl most recently saw them unchanged.

When any amount or date changes, the old item is replaced by a new item
with a new `id`, and its `observed_at` is the time the change was first
seen. When a crawl sees the same values again, only `last_seen_at` moves.
Use `last_seen_at` to judge how recent the data is, and `observed_at` to
tell when it last changed.

The response holds only the current items. It does not return history.

## Request

```
GET /api/v3/policy_holder/123/benefit-progress
```

There are no query parameters. The caller needs the same access as reading
the policy holder itself.

## Response

All values below are made up.

```json
{
  "data": [
    {
      "id": 1001,
      "coverage_type": "medical",
      "kind": "deductible",
      "scope": "individual",
      "network": "in_network",
      "tier_name": "In Network",
      "tier_order": 1,
      "member_id": 5001,
      "dependent_id": null,
      "relationship_code": "SUB",
      "person_index": 1,
      "carrier_policy_id": "POLICY-0001",
      "group_number": "GROUP-0001",
      "plan_year": 2026,
      "period_start": "2026-01-01",
      "period_end": "2026-12-31",
      "limit_amount": "1500.00",
      "spent_amount": "400.25",
      "remaining_amount": "1099.75",
      "remaining_amount_derived": false,
      "observed_at": "2026-11-20T12:00:00Z",
      "last_seen_at": "2026-12-05T12:00:00Z"
    },
    {
      "id": 1002,
      "coverage_type": "medical",
      "kind": "out_of_pocket",
      "scope": "family",
      "network": "in_network",
      "tier_name": "In Network",
      "tier_order": 1,
      "member_id": 5001,
      "dependent_id": null,
      "relationship_code": null,
      "person_index": null,
      "carrier_policy_id": "POLICY-0001",
      "group_number": "GROUP-0001",
      "plan_year": 2026,
      "period_start": "2026-01-01",
      "period_end": "2026-12-31",
      "limit_amount": "8000.00",
      "spent_amount": "1200.00",
      "remaining_amount": "6800.00",
      "remaining_amount_derived": true,
      "observed_at": "2026-11-20T12:00:00Z",
      "last_seen_at": "2026-12-05T12:00:00Z"
    }
  ]
}
```

Each item is one limit for one person (or for the family), one coverage
type, one policy, one plan year and one network tier. A plan with several
limits, people or tiers returns several items.

## Fields

| Field | Type | Meaning |
|---|---|---|
| `id` | integer | The identifier of this value set. It changes when any amount or date changes. |
| `coverage_type` | string | The benefit the limit belongs to, for example `medical`, `dental`, `pharmacy` or `vision`. |
| `kind` | string | What the limit is: `deductible`, `out_of_pocket` (the out-of-pocket maximum), `max_benefit` (a benefit maximum) or `ortho_lifetime_max` (a lifetime orthodontic maximum). |
| `scope` | string | `individual` is one person's progress. `family` is the whole family's progress toward the family limit. |
| `network` | string | The network the limit applies to: `in_network`, `out_of_network` or `combined`. `unknown` when the carrier names only a tier and the tier name does not say which network it is. |
| `tier_name` | string or null | The carrier's label for the network tier, as the carrier shows it, for example `In Network` or `Out of Network`. |
| `tier_order` | integer or null | The position of the tier in the carrier's list. |
| `member_id` | integer or null | The member this item belongs to (the subscriber's own item, or the family item). `null` when the person could not be matched to exactly one member, when the item is a dependent's, or when the member is not in your tenant. |
| `dependent_id` | integer or null | The dependent this item belongs to, on an individual item for a spouse or dependent. `null` when the person could not be matched to exactly one dependent, or when the dependent is not in your tenant. |
| `relationship_code` | string or null | The carrier's relationship code for the person, as given, for example `SUB`, `SPS` or `DEP`. `null` on a family item. |
| `person_index` | integer or null | A small number (1, 2, 3, ...) that is the same on every item of one person in this response. Use it to group the items of a person who is not matched to a member or dependent. Numbers are assigned in order of first appearance and are valid only within one response. Do not store them or compare them across responses. `null` on a family item. |
| `carrier_policy_id` | string or null | The carrier's identifier for the policy. |
| `group_number` | string or null | The group number the carrier shows. |
| `plan_year` | integer or null | The plan year the carrier names. |
| `period_start` | date or null | First day of the benefit period (`YYYY-MM-DD`). |
| `period_end` | date or null | Last day of the benefit period (`YYYY-MM-DD`). |
| `limit_amount` | string or null | The limit, in US dollars. |
| `spent_amount` | string or null | The amount met toward the limit, in US dollars. |
| `remaining_amount` | string or null | The amount left before the limit is met, in US dollars. It is the carrier's value when the carrier shows one. Otherwise it is the limit minus the amount met, never below zero. `null` when neither can be worked out. |
| `remaining_amount_derived` | boolean | `true` when we computed `remaining_amount` from the limit and the amount met, because the carrier showed no remaining amount. |
| `observed_at` | string | When a crawl first saw these exact values (UTC, ISO 8601). |
| `last_seen_at` | string | When a crawl most recently saw these values unchanged (UTC, ISO 8601). |

### Amounts are strings

`limit_amount`, `spent_amount` and `remaining_amount` are strings with two
decimal places, for example `"1500.00"`. Parse them with a decimal type,
not a floating-point number.

### Matching people to your records

Items always belong to the policy holder in the request. Linking an item to
one of your members or dependents is a separate step that we do only when
the match is certain. Expect `member_id` and `dependent_id` to be `null`
for some items, and use `relationship_code` and `person_index` to group
them. A policy holder can be shared by more than one tenant. You only ever
receive ids of members and dependents in your own tenant.

## Status codes

| Status | Meaning |
|---|---|
| `200` | The request succeeded. The body may hold an empty list. |
| `404` | The policy holder does not exist, or it belongs to another organization. |

Permissions and tenant scoping are the same as reading the policy holder
itself.

## Coverage

Not every carrier provides this data, and carrier support is growing. Not
every member on a supported carrier will have items, because some plans
show no progress on the carrier's site.

A policy holder with no items returns an empty list: `{"data": []}`. That
means nothing has been read yet. It does not mean that no amount has been
met. Try again after the policy holder's next sync.
