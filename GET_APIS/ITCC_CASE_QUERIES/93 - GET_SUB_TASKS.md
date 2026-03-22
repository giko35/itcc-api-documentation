 # `GET_SUB_TASKS`

## Overview

Retrieve sub-tasks associated with a case in the ITCC system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `GET` |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_SUB_TASKS` |
| Authentication | Required |

**Authentication Credentials:**
- User: (as provided)
- Password: (as provided)
- API Token: (as provided)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `application_user_id` | The unique identifier for the application user | |
| `application_user_name` | The name of the application user | |
| `is_my_case` | Filter for cases assigned to the user. Valid values: `Yes`, `No` | |
| `closed_or_open` | Filter for case status. Valid values: `Open`, `Closed` | |
| `resolution_state` | The current resolution state of the case | |
| `case_source` | The source of the case creation. Example: `Agent` | |
| `customer_user_id` | The unique identifier for the customer user | |
| `owner_id` | The unique identifier for the case owner. `null` if unassigned | |
| `case_problem_desc` | The description of the case problem | |
| `org_id` | The organization identifier | |
| `change_type` | The type of change associated with the case. `null` if not applicable | |
| `attribute_string_1` | Custom attribute field 1 | |
| `attribute_string_2` | Custom attribute field 2 | |
| `attribute_string_3` | Custom attribute field 3 | |
| `attribute_string_4` | Custom attribute field 4 | |
| `attribute_string_5` | Custom attribute field 5 | |
| `attribute_string_6` | Custom attribute field 6 | |
| `attribute_string_7` | Custom attribute field 7 | |
| `attribute_string_8` | Custom attribute field 8 | |
| `attribute_string_9` | Custom attribute field 9 | |
| `attribute_string_10` | Custom attribute field 10 | |
| `attribute_string_11` | Custom attribute field 11 | |
| `attribute_string_12` | Custom attribute field 12 | |
| `attribute_string_13` | Custom attribute field 13 | |
| `attribute_string_14` | Custom attribute field 14 | |
| `attribute_string_15` | Custom attribute field 15 | |
| `attribute_string_16` | Custom attribute field 16 | |
| `attribute_string_17` | Custom attribute field 17 | |
| `attribute_string_18` | Custom attribute field 18 | |
| `attribute_string_19` | Custom attribute field 19 | |
| `attribute_string_20` | Custom attribute field 20 | |
| `end_user_code` | The end user code identifier. Example: `ITCC` | |
| `party_name` | The name of the party associated with the case. `null` if not applicable | |
| `change_status_list` | Comma-separated list of valid change statuses. Example: `Cancelled,Closed,Completed,Coordinate Installation,Design,In Process,New,Paused,Pending 3rd party,Pending Customer,Reopened,Resolved,Scheduled,Waiting WhatsApp` | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `first` | Reference to the first page of results. Contains `$ref` with URL: `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_SUB_TASKS` |

---

## Response

### Successful Response

Returns a JSON object containing case sub-task information with the following structure:

```json
{
  "application_user_id": 486,
  "application_user_name": "ITCC",
  "is_my_case": "No",
  "closed_or_open": "Open",
  "resolution_state": "Open",
  "case_source": "Agent",
  "customer_user_id": 486,
  "owner_id": null,
  "case_problem_desc": "\nHi, Please fill up the form below \nFirst Name: Last Name: ID Number: Personal Email: \n",
  "org_id": 1,
  "change_type": null,
  "attribute_string_1": null,
  "attribute_string_2": null,
  "attribute_string_3": null,
  "attribute_string_4": null,
  "attribute_string_5": null,
  "attribute_string_6": null,
  "attribute_string_7