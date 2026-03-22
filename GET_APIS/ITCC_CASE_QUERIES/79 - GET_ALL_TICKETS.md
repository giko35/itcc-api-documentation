 # `GET_ALL_TICKETS`

## Overview

Retrieves all tickets with their details including SLA status, resolution times, and ticket attributes.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | GET |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_ALL_TICKETS` |
| Authentication | Basic Auth |

**Credentials:**
- User: `TEST`
- Password: `[password]`
- API Token: `[token]`

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `end_user_code` | End user code for authentication | — |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `attribute_string_17` | Custom attribute field 17 |
| `attribute_string_18` | Custom attribute field 18 |
| `attribute_string_19` | Custom attribute field 19 |
| `attribute_string_20` | Custom attribute field 20 |
| `party_name` | Name of the party associated with the ticket |
| `resolved_date` | Date when the ticket was resolved |
| `close_date` | Date when the ticket was closed |
| `sla_status` | Current SLA status (e.g., "Open And Breach") |
| `sla_resolution_time` | Time taken to resolve the ticket in hours |
| `sla_response_status` | SLA response compliance status (e.g., "Non Comply") |
| `sla_response_time` | Time taken to respond to the ticket in hours |
| `target_response_hrs` | Target response time in hours |
| `target_resolution_hrs` | Target resolution time in hours |
| `change_status_list` | List of possible status values (e.g., "In Process,New,Pending 3rd party") |
| `short_title` | Short title or identifier for the ticket |
| `itcc_case` | ITCC case number |
| `is_recurring` | Flag indicating if the ticket is recurring ("Y" or "N") |
| `resolution` | Resolution description for the ticket |

---

## Response Format

### Success Response

```json
{
    "items": [
        {
            "attribute_string_17": null,
            "attribute_string_18": null,
            "attribute_string_19": null,
            "attribute_string_20": null,
            "end_user_code": "TEST",
            "party_name": null,
            "resolved_date": null,
            "close_date": null,
            "sla_status": "Open And Breach",
            "sla_resolution_time": 77.4,
            "sla_response_status": "Non Comply",
            "sla_response_time": 77.4,
            "target_response_hrs": 4,
            "target_resolution_hrs": 12,
            "change_status_list": "In Process,New,Pending 3rd party",
            "short_title": "INC0116551-test",
            "itcc_case": 117153,
            "is_recurring": "Y",
            "resolution": "This is the ticket's resolution"
        }
    ],
    "first": {
        "$ref": "'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_ALL_TICKETS"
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

**Missing Query Parameter:**

The request didn't include at least one query parameter