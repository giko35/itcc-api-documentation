 # `GET_CATEGORIES_ML`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `GET` |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CATEGORIES_ML` |
| Authentication | Basic + API Token |

**Credentials:**
- **User:** (base64-encoded in `Authorization` header)
- **Password:** (base64-encoded in `Authorization` header)
- **API Token:** `<API Token>` (passed in `ITCCSECKEYCASES` header)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `USER_INPUT_STRING` | The user input string to analyze for category matching (e.g., `I have a problem with my monitor`) | Query string |
| `ITCCSECKEYCASES` | API Token for authentication | Header |
| `Authorization` | Basic authentication credentials (base64-encoded) | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `TICKET_TYPE_ID` | The ticket type ID to filter results (e.g., `722`) |
| `DEFAULT_GROUP_ID` | The default group ID for categorization (e.g., `1229`) |

---

## Example Request

```bash
curl --location \
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CATEGORIES_ML?USER_INPUT_STRING=I have a problem with my monitor' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'TICKET_TYPE_ID: 722' \
--header 'DEFAULT_GROUP_ID: 1229' \
--header 'Authorization: Basic {base64-encoded-credentials}'
```

---

## API Output

### Success

```json
{
  "items": [
    {
      "type_name": "Incident",
      "category_triage": "Hardware / Monitor / Not Working",
      "record_score": 739900,
      "category_id": 2852,
      "ticket_type_id": 722
    },
    {
      "type_name": "Request",
      "category_triage": "New Hardware / Peripherals / Monitor",
      "record_score": 6400,
      "category_id": 2916,
      "ticket_type_id": 722
    }
  ],
  "hasMore": false,
  "limit": 25,
  "offset": 0,
  "count": 9,
  "links": [
    {
      "rel": "self",
      "href": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CATEGORIES_ML?USER_INPUT_STRING=I+have+a+problem+with+my+monitor"
    },
    {
      "rel": "describedby",
      "href": "https://xxxx/ords/schema/metadata-"
    }
  ]
}
```