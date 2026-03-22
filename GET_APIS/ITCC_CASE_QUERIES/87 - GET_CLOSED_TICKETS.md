 # `GET_CLOSED_TICKETS`

## Overview

This API retrieves closed tickets for a specific case.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| **Method** | `GET` |
| **Base URI** | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CLOSED_TICKETS` |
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
| `ITCCSECKEYCASES` | API Token for authentication | Header |
| `Authorization` | Basic authentication credentials (base64-encoded) | Header |
| `CASEID` | The unique identifier for the case (e.g., `115659`) | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| *None specified* | — |

---

## Example Request

```bash
curl --location --request GET \
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CLOSED_TICKETS' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'CASEID: 115659' \
--header 'Authorization: Basic {base64-encoded-credentials}' \
--data-raw ''
```

---

## Example Response

```json
{
    "items": [
        {
            "case_user_id": "HSR0115659",
            "status_flag": "<!001><img src=\"tiredind.png\" />",
            "case_id": 115659,
            "title": "dan test",
            "end_user": "ITCC Test",
            "initial_type": "HR Request",
            "current_status": "Cancelled",
            "current_type": "HR Request",
            "days_open": 82.9,
            "severity": "Medium",
            "submitter": "ITCC Test",
            "category_id": 2001,
            "full_category": "HR Catalog-Employee-Off Boarding",
            "parent_category": "HR Catalog",
            "category": "Employee",
            "sub_category": "Off Boarding",
            "project_name": null,
            "plan_start_date": "2024-04-30T23:00:00Z",
            "plan_end_date": null,
            "asset_code": null,
            "q_name": "HR",
            "internal_priority": null,
            "type_name": "HR Request",
            "case_type_id": 2550,
            "first_name": "Test",
            "last_name": "ITCC",
            "current_que_id": 889
        }
    ]
}
```

---

## API Output

### Success