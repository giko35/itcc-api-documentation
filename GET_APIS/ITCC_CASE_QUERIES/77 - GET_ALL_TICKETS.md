 # `GET_ALL_TICKETS`

## Overview

Retrieves all tickets associated with a specific party name.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `GET` |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_ALL_TICKETS` |
| Authentication | Basic + API Token |

**Credentials:**
- **User:** (base64-encoded in `Authorization` header)
- **Password:** (base64-encoded in `Authorization` header)
- **API Token:** `ITCCSECKEYCASES`

---

## Parameters

> All parameters can be submitted in the request headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `PARTYNAME` | Retrieves all tickets associated with a specific party name | Header |

**Note:** The request must include at least one parameter.

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASEID` | Case identifier |
| `MAXRECORDS` | Maximum records to receive. No Example: |

**Date format:** `YYYYMMDD`

---

## API Output

### Success

```json
{
    "items": [
        {
            "case_user_id": "INC0116551",
            "status_flag": "<!001><img src=\"tiredind.png\" />",
            "case_id": 116551,
            "title": "test",
            "end_user": "test TEST",
            "initial_type": "Incident",
            "current_status": "Cancelled",
            "current_type": "Incident",
            "days_open": 18.9,
            "severity": "Low",
            "submitter": "test TEST",
            "category_id": 3481,
            "full_category": "WhatsApp-WhatsApp-WhatsApp",
            "parent_category": "WhatsApp",
            "category": "WhatsApp",
            "sub_category": "WhatsApp",
            "project_name": null,
            "plan_start_date": "2024-07-04T23:00:00Z",
            "plan_end_date": null
        }
    ]
}
```