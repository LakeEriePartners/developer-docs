---
title: Insurance Cards
sidebar_label: Insurance Cards
---

# Insurance Cards

`GET /api/v3/policy_holder/<id>/insurance-cards` returns the current
insurance ID card images collected for one carrier login (a policy
holder). The full parameter and response reference is in the
[API Reference](/api-reference/tpa-stream-api).

Cards are collected automatically during the normal crawl, for supported
carriers only. The "current" cards are the cards returned by the most
recent crawl that returned cards.

## Carriers with ID cards today

Last updated: December 4, 2026

- Aetna
- Blue Cross Blue Shield of Arizona
- Blue Cross Blue Shield of Illinois
- Blue Cross Blue Shield of Montana
- Blue Cross Blue Shield of New Mexico
- Blue Cross Blue Shield of Oklahoma
- Blue Cross Blue Shield of Tennessee
- Blue Cross Blue Shield of Texas
- Blue Shield of California
- Cigna
- Horizon Blue Cross Blue Shield of New Jersey
- Premera Blue Cross
- UnitedHealthcare

A card appears after the member's next successful sync with the carrier.
Not every member on a listed carrier will have a card, because some
carriers show no card for some plans. This list will change as carriers
are added.

## Response

```json
{
  "data": [
    {
      "id": "00000000-0000-4000-8000-000000000001",
      "label": "medical_front",
      "name": "medical_front.jpg",
      "mime_type": "image/jpeg",
      "createddate": "2026-11-23T12:00:00Z",
      "url": "https://app.tpastream.com/.../policy_holder/123/tpafile/456.jpg",
      "subscriber_number": "XYZ000000001",
      "group_number": "GROUP-0001"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | The card's own id (a UUID). |
| `label` | The plan type and side, for example `medical_front` or `medical_back`. `null` for a card saved before labels were collected. |
| `name` | The file name. |
| `mime_type` | The image type, for example `image/jpeg`. |
| `createddate` | When we saved the card. |
| `url` | The download link for the image. |
| `subscriber_number` | The member ID printed on the card. `null` when unknown (see below). |
| `group_number` | The group number printed on the card. `null` when unknown (see below). |

## Member ID and group number

`subscriber_number` and `group_number` are filled only when the carrier's
own site gives them to us as text next to the card. We never read them off
the card image. Both sides of one card carry the same values. The names
match the same fields on [Coverage Records](./coverage.md).

Carriers that fill both today:

- Blue Cross Blue Shield of Illinois
- Blue Cross Blue Shield of Montana
- Blue Cross Blue Shield of New Mexico
- Blue Cross Blue Shield of Oklahoma
- Blue Cross Blue Shield of Texas

Premera Blue Cross fills `subscriber_number` only. Its site gives no group
number as text, so `group_number` is `null`.

For every other carrier both fields are `null`. The values are on the card
image itself. Cards saved before December 2026 also have `null` until the
member's next sync with the carrier.

The TPA Stream test carriers return a sample card on every sync, with the
sample member ID `TEST000000001` and group number `TEST-GRP-0001`. Use them
to test both fields without a real member.

The response is not paginated. A policy holder with no collected card
returns an empty list: `{"data": []}`.

Permissions and tenant scoping are the same as reading the policy holder
itself. A policy holder that belongs to another organization returns
`404`.

## Downloading an image

Send a `GET` to `url` with the same credentials you used for the API
call. The link is not public.
