 # `GET_OPEN_TICKETS`

## Overview

This API retrieves open tickets/cases for a specified user.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| **Method** | POST |
| **Base URI** | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_OPEN_TICKETS` |
| **Authentication** | Basic Auth |

**Credentials:**
- **User:** `schema`
- **Password:** `password`
- **API Token:** Required

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `END_USER_CODE` | The end user code to identify the user whose open tickets should be retrieved | Body/Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `ORG_ID` | Organization ID to filter tickets by organization |
| `CASE_PROBLEM_DESC` | Description of the case problem |
| `CHANGE_TYPE` | Type of change for the ticket |
| `ATTRIBUTE_STRING_1` | Custom attribute string field 1 |
| `ATTRIBUTE_STRING_2` | Custom attribute string field 2 |
| `ATTRIBUTE_STRING_3` | Custom attribute string field 3 |
| `ATTRIBUTE_STRING_4` | Custom attribute string field 4 |
| `ATTRIBUTE_STRING_5` | Custom attribute string field 5 |
| `ATTRIBUTE_STRING_6` | Custom attribute string field 6 |
| `ATTRIBUTE_STRING_7` | Custom attribute string field 7 |
| `ATTRIBUTE_STRING_8` | Custom attribute string field 8 |
| `ATTRIBUTE_STRING_9` | Custom attribute string field 9 |
| `ATTRIBUTE_STRING_10` | Custom attribute string field 10 |
| `ATTRIBUTE_STRING_11` | Custom attribute string field 11 |
| `ATTRIBUTE_STRING_12` | Custom attribute string field 12 |
| `ATTRIBUTE_STRING_13` | Custom attribute string field 13 |
| `ATTRIBUTE_STRING_14` | Custom attribute string field 14 |
| `ATTRIBUTE_STRING_15` | Custom attribute string field 15 |
| `ATTRIBUTE_STRING_16` | Custom attribute string field 16 |
| `ATTRIBUTE_STRING_17` | Custom attribute string field 17 |
| `ATTRIBUTE_STRING_18` | Custom attribute string field 18 |
| `ATTRIBUTE_STRING_19` | Custom attribute string field 19 |
| `ATTRIBUTE_STRING_20` | Custom attribute string field 20 |
| `PARTY_NAME` | Name of the party associated with the ticket |
| `SHORT_TITLE` | Short title or summary of the ticket |

---

## Response Format

### Successful Response

```json
{
    "items": [
        {
            "case_user_id": "string",
            "status_flag": "string",
            "case_id": "string",
            "case_problem_desc": "string",
            "org_id": number,
            "change_type": "string",
            "attribute_string_1": "string",
            "attribute_string_2": "string",
            "attribute_string_3": "string",
            "attribute_string_4": "string",
            "attribute_string_5": "string",
            "attribute_string_6": "string",
            "attribute_string_7": "string",
            "attribute_string_8": "string",
            "attribute_string_9": "string",
            "attribute_string_10": "string",
            "attribute_string_11": "string",
            "attribute_string_12": "string",
            "attribute_string_13": "string",
            "attribute_string_14": "string",
            "attribute_string_15": "string",
            "attribute_string_16": "string",
            "attribute_string_17": "string",
            "attribute_string_18": "string",
            "attribute_string_19": "string",
            "attribute_string_20": "string",
            "end_user_code": "string",
            "party_name": "string",
            "short_title": "string"
        }
    ],
    "first": {
        "$ref": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_OPEN_TICKETS"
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
            "case_id": null
        }
    ]
}
```