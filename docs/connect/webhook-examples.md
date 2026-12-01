---
title: Webhook Payload Examples
sidebar_label: Webhook Examples
---

# Webhook Payload Examples

The example payloads below show the request body TPA Stream sends as
the POST body, with `Content-Type: application/json`.

## Claim webhook

```json
{
  "data": {
    "service_provider_billing_npi_number": null,
    "computed_coinsurance_patient": null,
    "group_name": null,
    "members": [
      {
        "id": 99999999,
        "email": "johnny@appleseed.com",
        "first_name": "Johnny",
        "last_name": "Appleseed",
        "employer": {
          "id": 999,
          "name": "Dunder Mifflin"
        }
      }
    ],
    "group_number": null,
    "eob_date": "2017-07-01T16:51:16.701956",
    "date_column": "2017-07-01T16:51:16.701956+00:00",
    "service_provider_number": "laMhYxXFh",
    "service_provider_billing_number": null,
    "coinsurance_patient": null,
    "modifieddate": "2017-06-01T04:14:29.348875+00:00",
    "service_provider_billing_address": null,
    "status": "Partially Approved",
    "amount_billed": 228,
    "reduction": null,
    "claim_medical_lines": [
      {
        "claim_medical_line_id": 10004,
        "procedure_code": "87254 - VIRUS INOCULATION SHELL VIA",
        "days_supply": null,
        "copayment": null,
        "date_of_service": {
          "bounds": "[]",
          "start": "2020-01-16",
          "end": "2020-01-17"
        },
        "vendor_system_id": "2b7e0936",
        "discount": null,
        "coinsurance_patient": null,
        "amount_allowed": null,
        "national_drug_code": null,
        "prescription_type_id": null,
        "patient_responsibility": 0,
        "procedure_name": "Preventive Visit-Ages 18-39 - see note E23",
        "prescription_type_str": null,
        "amount_billed": 228,
        "reduction": null,
        "amount_paid": null,
        "amount_not_covered": null,
        "diagnosis_code": "M19.172",
        "quantity": null,
        "amount_paid_other": null
      }
    ],
    "amount_paid_other": null,
    "computed_reduction": null,
    "vendor_system_id": "28284fbbaa164d02",
    "discount": null,
    "computed_amount_billed": null,
    "service_provider_npi_number": null,
    "patient_responsibility": 0,
    "dataobject_id": 104,
    "remarks": "leverage ubiquitous users",
    "service_provider_billing_name": null,
    "network": null,
    "amount_not_covered": null,
    "copayment": null,
    "computed_copayment": null,
    "policy_holder": {
      "id": 104,
      "first_name": "Parrish",
      "last_name": "Appleseed"
    },
    "patient_account_number": null,
    "tpafiles": [],
    "date_of_service": {
      "bounds": "[]",
      "start": "2020-01-28",
      "end": "2020-01-28"
    },
    "incurred_value": null,
    "is_incomplete": null,
    "id": 10004,
    "type": null,
    "amount_allowed": null,
    "service_provider_address": "1097 Dicha Garden",
    "claim_requests": [],
    "computed_amount_paid": null,
    "check_number": "8858906",
    "last_updated_status": "2020-02-11T13:56:45.249767+00:00",
    "processed_on": "2017-06-21T00:30:46.791615",
    "createddate": "2016-03-17T07:11:30.580677+00:00",
    "computed_amount_allowed": null,
    "dependents": [
      {
        "id": 999,
        "member_id": 9999,
        "first_name": "Sally",
        "last_name": "Appleseed",
        "email": "sally@appleseed.com",
        "ssn": "999999999",
        "date_of_birth": "1985-06-12",
        "payer_identities": [
          {
            "payer_id": 1697,
            "payer_patient_id": "5a57ae867b66d87bfeaac2c5b98ed8dc"
          }
        ],
        "relationship": "spouse",
        "createddate": "2017-07-01T16:51:16.701956",
        "modifieddate": "2017-07-01T16:51:16.701956"
      }
    ],
    "patient_payer_number": null,
    "service_provider_billing_phone": null,
    "claim_medical_id": 10004,
    "check_date": "2020-01-24T23:49:50+00:00",
    "computed_patient_responsibility": null,
    "amount_paid": null,
    "service_provider": "Salary.com",
    "patient_name": "Abram",
    "patient_date_of_birth": "1985-06-12",
    "payer_patient_id": "5a57ae867b66d87bfeaac2c5b98ed8dc",
    "policy_holder_id": 104
  }
}
```

## Crawl webhook

```json
{
  "data": {
    "crawl_claim_ids": [],
    "members": [
      {
        "id": 63167
      }
    ],
    "policy_holder": {
      "id": 189162,
      "login_correction_message": "The login information you provided for Anthem is invalid. Please re-enter your login information.",
      "login_problem": "invalid"
    },
    "success": false
  }
}
```

On a successful crawl, `crawl_claim_ids` carries the ids of the claims
retrieved by that crawl; on failed crawls it is an empty array. On
[manual replays](/connect/webhooks-crawl#replaying-a-crawl-completion-post)
the field is omitted from the payload entirely.

## Login problem webhook

```json
{
  "data": {
    "members": [
      {
        "id": 63167,
        "employer": {
          "id": 999
        }
      }
    ],
    "policy_holder": {
      "id": 189162,
      "payer": {
        "id": 42,
        "name": "Anthem"
      },
      "login_correction_message": "The login information you provided for Anthem is invalid. Please re-enter your login information.",
      "login_problem": "invalid"
    }
  }
}
```

## Premium webhook

A Part B premium first confirmed from a Medicare.gov crawl. See the
[Premium Webhook](/connect/webhooks-premium) page for every field and
for when `action` is `updated`.

```json
{
  "data": {
    "event": "new_premium",
    "action": "created",
    "premium_id": "4821-medicare_part_b-2026-11",
    "premium_row_id": 99102,
    "member": { "id": 4821, "employer": { "id": 77 } },
    "policy_holder": { "id": 189162 },
    "payer": { "id": 1203, "name": "Medicare" },
    "premium_type": "medicare_part_b",
    "label": "Medicare Part B premium",
    "carrier_name": "Medicare",
    "plan_name": null,
    "coverage_month": "2026-11-01",
    "coverage_month_end": "2026-11-30",
    "amount": "202.90",
    "source": "crawl",
    "status": "confirmed",
    "confidence": "high",
    "confirmed_at": "2026-11-02T09:41:27.118834+00:00",
    "premium_statement_id": null,
    "modified": "2026-11-02T09:41:27.118834+00:00"
  }
}
```
