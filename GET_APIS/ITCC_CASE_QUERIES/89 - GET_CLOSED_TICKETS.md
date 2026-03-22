 # `GET_CLOSED_TICKETS`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CLOSED_TICKETS` |
| Authentication | |

**Authentication Credentials:**
- User: 
- Password: 
- API Token: 

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| | | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `is_recurring` | |

---

## Response Examples

### Success Response

```json
{
    "items": [
        {
            "is_recurring": "Y"
        }
    ],
    "first": {
        "$ref": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CLOSED_TICKETS"
    }
}
```

### Failed Responses

**Authentication Error:**

```json
{
    "items": [
        {
            "case_user_id": "Authentication Error",
            "status_flag": null,
            "case_id": null,……………
        }
    ]
}
```