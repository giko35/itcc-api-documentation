 # `Authentication Error`

## Overview

The API returned an authentication error response.

---

## Response Details

| Property | Value |
|----------|-------|
| Status | Authentication Error |
| Response Type | JSON |

---

## Response Structure

| Field | Description |
|-------|-------------|
| `items` | Array containing error details |
| `items[].user_name` | Error message indicating authentication failure |

---

## Response Example

```json
{
    "items": [
        {
            "user_name": "Authentication Error"
        }
    ]
}
```