 # `GET_CASE_AUDIT`

## Overview

Retrieve audit log entries for a specific case.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| **Method** | `GET` |
| **Base URI** | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CASE_AUDIT` |
| **Authentication** | Basic Auth + API Token |

**Credentials:**
- **User:** (base64-encoded in `Authorization` header)
- **Password:** (base64-encoded in `Authorization` header)
- **API Token:** `<API Token>` (passed in `ITCCSECKEYCASES` header)

---

## Parameters

> All parameters can be submitted in the request headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The unique identifier of the case to retrieve audit logs for | Header |
| `LOG_REASON` | Filter reason for the audit log entry (e.g., `Approve`) | Header |
| `ITCCSECKEYCASES` | API Token for authentication | Header |
| `Authorization` | Basic authentication credentials (base64-encoded) | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| — | — |

---

## Request Example

```bash
curl --location --request GET \
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CASE_AUDIT' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'CASEID: 116607' \
--header 'LOG_REASON: Approve' \
--header 'Authorization: Basic {base64-encoded-credentials}' \
--data-raw ''
```

---

## Response Examples

### Success Response

```json
{
  "items": [
    {
      "log_reason": "Approve",
      "log_date": "2024-07-08T05:00:56Z",
      "created_by": "Test ITCC",
      "case_log_id": 395370,
      "case_id": 116607,
      "log_subject": "APP0116607-1 Approved by XXX",
      "log_info": "Sub-Case APP0116607-1\nmanager approval - Welcome to ITCC New Employee\n Approved by XXX"
    }
  ],
  "first": {
    "$ref": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CASE_AUDIT"
  }
}
```

### Failed Responses

#### Authentication Error

```json
{
  "items": [
    {
      "log_reason": "Authentication Error"
    }
  ]
}
```