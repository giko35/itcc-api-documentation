 # `GET_CASE_HOURS_REPORTED`

## Overview

API endpoint to retrieve hours reported for a specific case.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | GET |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CASE_HOURS_REPORTED` |
| Authentication | Basic Auth |

**Credentials:**
- User: (your API username)
- Password: (your API password)
- API Token: (your API token)

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The unique identifier of the case | Query parameter |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `DATE_FROM` | Filter results from this date (ISO 8601 format) |
| `DATE_TO` | Filter results to this date (ISO 8601 format) |

---

## API Output

### Success

```json
{
    "items": [
        {
            "reported_by": "first_name last_name username",
            "hours_reported": 2,
            "from_hour": "08:00",
            "to_hour": "10:00",
            "date_of_report": "2024-04-29T23:00:00Z",
            "activity": "Drive",
            "comments": null,
            "source": "Manual",
            "case_id": 115643
        },
        {
            "reported_by": "first_name last_name username",
            "hours_reported": 4,
            "from_hour": "10:00",
            "to_hour": "14:00",
            "date_of_report": "2024-04-29T23:00:00Z",
            "activity": "Installation",
            "comments": null,
            "source": "Manual",
            "case_id": 115643
        }
    ],
    "first": {
        "$ref": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CASE_HOURS_REPORTED"
    }
}
```

### Failed Responses

#### Authentication Error

```json
{
    "items": [
        {
            "user_name": "Authentication Error"
        }
    ]
}
```