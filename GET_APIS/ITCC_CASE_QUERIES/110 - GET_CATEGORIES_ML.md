 # `ITCC_CASE_QUERIES`

---

## Overview

API for querying ITCC case categories based on user input string.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | GET |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CATEGORIES_ML` |
| Authentication | Basic Auth |

**Credentials:**
- User: (as provided)
- Password: (as provided)
- API Token: (as provided)

---

## Parameters

> All parameters can be submitted in the request URI as query parameters.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `USER_INPUT_STRING` | The user input string describing the problem or query to categorize | URI query parameter |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| — | — |

---

## Response Structure

### Successful Response

```json
{
    "items": [
        {
            "category_id": "12345",
            "category_name": "Hardware Issues",
            "confidence_score": 0.95
        }
    ],
    "links": [
        {
            "rel": "self",
            "href": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CATEGORIES_ML?USER_INPUT_STRING=I+have+a+problem+with+my+monitor"
        },
        {
            "rel": "describedby",
            "href": "https://xxxx/ords/schema/catalog/ITCC_CASE_QUERIES/item"
        },
        {
            "rel": "first",
            "href": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CATEGORIES_ML?USER_INPUT_STRING=I+have+a+problem+with+my+monitor"
        }
    ]
}
```

### Failed Responses

**Authentication Error:**
```json
{
    "items": [
        {
            "user_name": "Authentication Error"
        }
    ]
}
```

**Missing Required Parameter:**
```json
{
    "items": [
        {
            "type_name": "Query must contain USER_INPUT_STRING"
        }
    ]
}
```

The request didn't include `USER_INPUT_STRING` in the URI.