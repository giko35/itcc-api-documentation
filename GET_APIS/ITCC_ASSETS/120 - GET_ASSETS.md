 # `GET_ASSETS`

## Overview

Retrieve asset information from the ITCC_ASSETS system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `GET` |
| Base URI | `https://xxxx/ords/schema/ITCC_ASSETS/GET_ASSETS` |
| Authentication | Required |

**Authentication Credentials:**
- User: (as provided)
- Password: (as provided)
- API Token: (as provided)

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `primary_flag` | Filter by primary flag status | Query |
| `mfg` | Manufacturer name (e.g., "Apple") | Query |
| `model` | Model name (e.g., "iPad Pro 12.9-inch (5th generation)") | Query |
| `active_asset` | Filter by active status (e.g., "Yes") | Query |
| `status` | Asset status (e.g., "New - In Stock") | Query |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `purchase_date` | Date of purchase |
| `auth_code` | Authorization code |
| `comments` | Additional comments |
| `owner_department` | Department that owns the asset |
| `owner_site` | Site where asset is located |
| `party` | Associated party |
| `site_name` | Name of the site |
| `party_site` | Party site identifier (e.g., " - ") |

---

## Response Format

### Successful Response

```json
{
    "items": [
        {
            "primary_flag": null,
            "mfg": "Apple",
            "model": "iPad Pro 12.9-inch (5th generation)",
            "active_asset": "Yes",
            "status": "New - In Stock",
            "purchase_date": null,
            "auth_code": null,
            "comments": null,
            "owner_department": null,
            "owner_site": null,
            "party": null,
            "site_name": null,
            "party_site": " - "
        }
    ],
    "first": {
        "$ref": "https://xxxx/ords/schema/ITCC_ASSETS/GET_ASSETS"
    }
}
```

### Failed Responses

**Authentication Error:**

```json
{
    "items": [
        {
            "log_reason": "Authentication Error"
        }
    ]
}
```