 # `GET_USER_DETAILS`

## Overview

API endpoint to retrieve user details from the system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | GET |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_USER_DETAILS` |
| Authentication | Required |

**Credentials:**
- **User:** (as provided)
- **Password:** (as provided)
- **API Token:** (as provided)

---

## Parameters Section

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `user_id` | Unique identifier for the user | Query parameter / Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `user_name` | Username of the user |
| `first_name` | First name of the user |
| `last_name` | Last name of the user |
| `middle_name` | Middle name of the user |
| `party_name` | Party/organization name associated with the user |
| `email` | Email address of the user |
| `expires_on` | Account expiration date |
| `vip_flag` | VIP status flag (Y/N) |

---

## API Output

### Success Response

```json
{
    "items": [
        {
            "user_name": "ITCC",
            "first_name": "IT",
            "last_name": " Center",
            "middle_name": "Care",
            "party_name": null,
            "email": "xxx",
            "expires_on": null,
            "vip_flag": "Y",
            "user_id": 1234
        }
    ],
    "first": {
        "$ref": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_USER_DETAILS"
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