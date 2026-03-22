 # `GET_CASES`

## Overview

Retrieves a list of cases with their associated details and metadata.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `GET` |
| Base URI | `https://api.example.com/v1/` |
| Authentication | Basic Auth |

**Credentials:**
- **User:** (provided by administrator)
- **Password:** (provided by administrator)
- **API Token:** (provided by administrator)

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `USER` | The username for authentication | Header |
| `PASSWORD` | The password for authentication | Header |
| `TOKEN` | The API token for authentication | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASEID` | Filter by specific case ID |
| `STATUS` | Filter by case status |
| `TYPE` | Filter by case type |
| `SEVERITY` | Filter by severity level |
| `CATEGORY` | Filter by category |
| `SUBMITTER` | Filter by submitter name |
| `OWNER` | Filter by case owner |
| `DATE_FROM` | Filter cases created from this date (format: `YYYY-MM-DD`) |
| `DATE_TO` | Filter cases created up to this date (format: `YYYY-MM-DD`) |
| `OPEN_FLAG` | Filter by open/closed status (`Y` or `N`) |
| `PARENT_CASE_ID` | Filter by parent case ID |
| `PROJECT_NAME` | Filter by project name |
| `ASSET_CODE` | Filter by asset code |
| `USER_SITE` | Filter by user site location |
| `USER_COUNTRY` | Filter by user country |
| `MODULE_ID` | Filter by module ID |

---

## Response

### Success Response

```json
{
  "items": [
    {
      "case_user_id": "ADM0116607-1",
      "status_flag": "<!001><img src=\"tiredind.png\" />",
      "case_id": 116610,
      "title": "O365 account - Welcome to ITCC New Employee",
      "end_user": "ITCC Test",
      "initial_type": "Admin",
      "current_status": "In Process",
      "current_type": "Admin",
      "days_open": 16,
      "severity": "Medium",
      "submitter": "MAILER Test",
      "category_id": 1981,
      "full_category": "HR Catalog-Employee-On Boarding",
      "parent_category": "HR Catalog",
      "category": "Employee",
      "sub_category": "On Boarding",
      "project_name": null,
      "plan_start_date": "2024-07-07T12:57:05Z",
      "plan_end_date": "2024-07-07T12:57:05Z",
      "asset_code": null,
      "q_name": "Service Desk",
      "internal_priority": null,
      "type_name": "Admin",
      "case_type_id": 382,
      "first_name": "Test",
      "last_name": "ITCC",
      "current_que_id": 789,
      "parent_case_id": 116607,
      "open_flag": "Y",
      "current_status_id": 198,
      "priority_id": 42,
      "module_id": null,
      "case_cycle": 102,
      "is_support": "Y",
      "user_site": "EU- UK- Basingstoke",
      "user_country": "Israel",
      "user_phone": "09-7323688",
      "creation_date": "2024-07-07T12:57:05Z",
      "owner": " ",
      "owner_supervisor": " "
    }
  ]
}
```

---

## Response Fields

| Field | Description |
|-------|-------------|
| `case_user_id` | Unique identifier combining case ID and user sequence |
| `status_flag` | HTML status indicator image |
| `case_id` | Numeric case identifier |
| `title` | Case title/description |
| `end_user` | Name of the end user associated with the case |
| `initial_type` | Initial case type |
| `current_status` | Current status of the case |
| `current_type` | Current case type |
| `days_open` | Number of days the case has been open |
| `severity` | Case severity level |
| `submitter` | Name of the case submitter |
| `category_id` | Numeric category identifier |
| `full_category` | Complete category path |
| `parent_category` | Parent