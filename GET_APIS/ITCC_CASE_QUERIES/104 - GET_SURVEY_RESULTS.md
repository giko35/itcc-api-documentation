 # `GET_SURVEY_RESULTS`

## Overview

Retrieves survey results for closed Service Desk cases.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | GET |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_SURVEY_RESULTS` |
| Authentication | Basic Auth |

**Credentials:**
- **User:** (your username)
- **Password:** (your password)
- **API Token:** (your API token)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `q_name` | The name of the queue. Example: "Service Desk" | body/header |
| `type_name` | The type of case. Example: "Catalog Request" | body/header |
| `open_flag` | Flag indicating if case is open. Values: "Y" or "N" | body/header |
| `user_site` | The site of the user. Example: "EU- Germany- Teltow" | body/header |
| `user_country` | The country of the user. Example: "Israel" | body/header |
| `user_phone` | The phone number of the user. Example: `null` | body/header |
| `creation_date` | The creation date of the case in ISO 8601 format. Example: "2024-11-17T10:33:11Z" | body/header |
| `owner` | The owner of the case. Example: " " | body/header |
| `owner_supervisor` | The supervisor of the owner. Example: " " | body/header |
| `closed_or_open` | The status of the case. Example: "Closed" | body/header |
| `case_source` | The source of the case. Example: "Agent" | body/header |
| `case_problem_desc` | The description of the problem. Example: "My PC is working very slow" | body/header |
| `resolution` | The resolution of the case. Example: "resolved automatically" | body/header |
| `is_recurring` | Flag indicating if issue is recurring. Example: `null` | body/header |
| `close_date` | The close date of the case in ISO 8601 format. Example: "2025-01-20T08:40:50Z" | body/header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `first` | Reference to the first page of results. Contains `$ref` with URL: `"https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_SURVEY_RESULTS"` |

---

## Response Format

### Successful Response

```json
{
  "items": [
    {
      "q_name": "Service Desk",
      "type_name": "Catalog Request",
      "open_flag": "N",
      "user_site": "EU- Germany- Teltow",
      "user_country": "Israel",
      "user_phone": null,
      "creation_date": "2024-11-17T10:33:11Z",
      "owner": " ",
      "owner_supervisor": " ",
      "closed_or_open": "Closed",
      "case_source": "Agent",
      "case_problem_desc": "My PC is working very slow",
      "resolution": "resolved automatically",
      "is_recurring": null,
      "close_date": "2025-01-20T08:40:50Z"
    }
  ],
  "first": {
    "$ref": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_SURVEY_RESULTS"
  }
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