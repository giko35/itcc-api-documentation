 # `UPDATE_OBJECT`

## Overview

Update an existing object in the system with the provided case and user information.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | `/api/v1/update_object` |
| Authentication | Basic Auth |

**Credentials:**
- **User:** `application_user_id`
- **Password:** `application_user_name`
- **API Token:** `case_user_id`

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `case_user_id` | Unique identifier for the case user | body/header |
| `case_id` | Numeric identifier for the case | body/header |
| `application_user_id` | Numeric identifier for the application user | body/header |
| `application_user_name` | Username for the application user | body/header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `status_flag` | HTML-encoded status flag with image reference |
| `title` | Title of the case |
| `end_user` | Name of the end user |
| `initial_type` | Initial type classification (e.g., "Incident") |
| `current_status` | Current status of the case (e.g., "Reopened") |
| `current_type` | Current type classification |
| `days_open` | Number of days the case has been open |
| `severity` | Severity level (e.g., "Low") |
| `submitter` | Name of the submitter |
| `category_id` | Numeric identifier for the category |
| `full_category` | Full hierarchical category path |
| `parent_category` | Parent category name |
| `category` | Category name |
| `sub_category` | Sub-category name |
| `project_name` | Name of associated project |
| `plan_start_date` | Planned start date in ISO 8601 format |
| `plan_end_date` | Planned end date in ISO 8601 format |
| `asset_code` | Code for associated asset |
| `q_name` | Queue name |
| `internal_priority` | Internal priority level |
| `type_name` | Type name |
| `case_type_id` | Numeric identifier for case type |
| `first_name` | First name of user |
| `last_name` | Last name of user |
| `current_que_id` | Numeric identifier for current queue |
| `parent_case_id` | Numeric identifier for parent case |
| `open_flag` | Flag indicating if case is open ("Y"/"N") |
| `current_status_id` | Numeric identifier for current status |
| `priority_id` | Numeric identifier for priority |
| `module_id` | Numeric identifier for module |
| `case_cycle` | Numeric case cycle value |
| `is_support` | Flag indicating if support case ("Y"/"N") |
| `user_site` | Site location of user |
| `user_country` | Country of user |
| `user_phone` | Phone number of user |
| `creation_date` | Creation date in ISO 8601 format |
| `owner` | Name of case owner |
| `owner_supervisor` | Name of owner's supervisor |
| `is_my_case` | Flag indicating if case belongs to current user ("Yes"/"No") |
| `closed_or_open` | Status indicator ("Closed" or "Open") |
| `resolution_state` | Current resolution state |
| `case_source` | Source of case (e.g., "Agent") |
| `customer_user_id` | Numeric identifier for customer user |
| `owner_id` | Numeric identifier for owner |