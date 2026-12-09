---
title: Coverage Records
sidebar_label: Coverage Records
---

# Coverage Records

`GET /api/v3/policy_holder/<policy_holder_id>/coverage` returns a policy
holder's current coverage records (proof of coverage) as the carrier shows
them on its member site: the plan, group, dates, status and each covered
person's relationship to the subscriber. The full parameter and response
reference is in the [API Reference](/api-reference/tpa-stream-api).

The values are read automatically during the normal crawl, for supported
carriers only. Every tenant can use the route. There is nothing to switch
on.

## When values update

Values update after a successful sync with the carrier that reads coverage.
The carrier's coverage is not re-read on every crawl, so a change on the
carrier's site can take several days to appear here. Each item has two
timestamps that tell you how fresh it is:

- `observed_at` is when a crawl first saw these exact values.
- `last_seen_at` is when a crawl most recently saw them unchanged.

When any value changes, the old item is replaced by a new item with a new
`id`, and its `observed_at` is the time the change was first seen. When a
crawl sees the same values again, only `last_seen_at` moves. Use
`last_seen_at` to judge how recent the data is, and `observed_at` to tell
when it last changed.

If the carrier stops showing a coverage, the item stays in the list and its
`last_seen_at` stops moving. A `last_seen_at` that is much older than the
policy holder's other data can mean the carrier no longer shows that
coverage.

The response holds only the current items. It does not return history.

## Request

```
GET /api/v3/policy_holder/123/coverage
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
      "coverage_kind": "medical",
      "status": "active",
      "period_start": "2026-01-01",
      "period_end": null,
      "relationship": "subscriber",
      "relationship_code": "SUB",
      "member_id": 5001,
      "dependent_id": null,
      "person_index": 1,
      "plan_name": "Example PPO Plan",
      "plan_id": "PLAN-0001",
      "group_name": "Example Employer",
      "group_number": "GROUP-0001",
      "subgroup_number": "0001",
      "subscriber_number": "XYZ000000001",
      "market_segment": "large_group",
      "line_of_business": "commercial",
      "coverage_tier": "family",
      "observed_at": "2026-11-20T12:00:00Z",
      "last_seen_at": "2026-12-05T12:00:00Z"
    },
    {
      "id": 1002,
      "coverage_kind": "medical",
      "status": "active",
      "period_start": "2026-01-01",
      "period_end": null,
      "relationship": "spouse",
      "relationship_code": "SPS",
      "member_id": null,
      "dependent_id": null,
      "person_index": 2,
      "plan_name": "Example PPO Plan",
      "plan_id": "PLAN-0001",
      "group_name": "Example Employer",
      "group_number": "GROUP-0001",
      "subgroup_number": "0001",
      "subscriber_number": "XYZ000000001",
      "market_segment": "large_group",
      "line_of_business": "commercial",
      "coverage_tier": "family",
      "observed_at": "2026-11-20T12:00:00Z",
      "last_seen_at": "2026-12-05T12:00:00Z"
    }
  ]
}
```

Each item is one coverage of one person. A policy holder whose login shows
several people or several coverages returns several items.

## Fields

| Field | Type | Meaning |
|---|---|---|
| `id` | integer | The identifier of this coverage record. It changes when any value the carrier shows changes. |
| `coverage_kind` | string | What the coverage pays for, read from the carrier's product name: `medical`, `dental`, `vision`, `pharmacy`, `life`, `other` or `unknown`. |
| `status` | string | The coverage's status as the carrier shows it: `active`, `cancelled`, `draft` (not yet final), `entered_in_error` (recorded by the carrier in error) or `unknown`. |
| `period_start` | date or null | The coverage's effective date (`YYYY-MM-DD`). `null` when the carrier gives none. |
| `period_end` | date or null | The last day of coverage (`YYYY-MM-DD`). `null` when the carrier gives no end date. |
| `relationship` | string | The covered person's relationship to the subscriber: `subscriber`, `spouse`, `child`, `dependent` (a dependent the carrier does not describe further), `other` or `unknown`. |
| `relationship_code` | string or null | The carrier's relationship code for the person, as given, for example `self`, `spouse`, `SUB` or `DEP`. |
| `member_id` | integer or null | The member this coverage belongs to, on the subscriber's coverage. `null` when the person could not be matched to exactly one member, when the coverage is a spouse's or dependent's, or when the member is not in your tenant. |
| `dependent_id` | integer or null | The dependent this coverage belongs to, on a spouse's or dependent's coverage. `null` when the person could not be matched to exactly one dependent, or when the dependent is not in your tenant. |
| `person_index` | integer or null | A small number (1, 2, 3, ...) that is the same on every item of one person in this response. Use it to group the items of a person who is not matched to a member or dependent. Numbers are given in order of first appearance and are valid only within one response. Do not store them or compare them across responses. `null` when the carrier did not identify the person. |
| `plan_name` | string or null | The plan name the carrier shows. |
| `plan_id` | string or null | The plan identifier the carrier shows. |
| `group_name` | string or null | The group name the carrier shows, usually the employer. |
| `group_number` | string or null | The group number the carrier shows. |
| `subgroup_number` | string or null | The subgroup number the carrier shows. |
| `subscriber_number` | string or null | The subscriber's insurance ID, as printed on the insurance card. |
| `market_segment` | string | Who bought the plan: one person (`individual`), or an employer by size (`small_group`, `large_group`). `unknown` otherwise. |
| `line_of_business` | string | The kind of insurance program: `commercial`, `medicare_advantage`, `medicare_supplement` or `medicaid`. `unknown` otherwise. |
| `coverage_tier` | string | Who the coverage covers besides the subscriber: no one (`subscriber_only`), a spouse (`subscriber_spouse`), children (`subscriber_children`), or a spouse and children (`family`). `unknown` otherwise. |
| `observed_at` | string | When a crawl first saw these exact values (UTC, ISO 8601). |
| `last_seen_at` | string | When a crawl most recently saw these values unchanged (UTC, ISO 8601). |

### Values we do not recognize

`coverage_kind`, `status`, `relationship`, `market_segment`,
`line_of_business` and `coverage_tier` are our reading of the carrier's own
words. `unknown` means the carrier gave a value we do not yet read, or gave
none. We pass `unknown` through as it is. Do not treat it as an error, and
do not assume it means the coverage is invalid. Handle it as a value you
have not seen a rule for, and expect it to change to a specific value when
we add support for the carrier's wording.

### Matching people to your records

Items always belong to the policy holder in the request. Linking an item to
one of your members or dependents is a separate step that we do only when
the match is certain. Expect `member_id` and `dependent_id` to be `null`
for some items, and use `relationship` and `person_index` to group them. A
policy holder can be shared by more than one tenant. You only ever receive
ids of members and dependents in your own tenant.

## Status codes

| Status | Meaning |
|---|---|
| `200` | The request succeeded. The body may hold an empty list. |
| `404` | The policy holder does not exist, or it belongs to another organization. |

Permissions and tenant scoping are the same as reading the policy holder
itself.

## Coverage

Not every carrier provides this data, and carrier support is growing. A
policy holder on a carrier we do not read yet always returns an empty list.

A policy holder with no items returns an empty list: `{"data": []}`. That
means nothing has been read yet. It does not mean that the person has no
coverage. Try again after the policy holder's next sync.
