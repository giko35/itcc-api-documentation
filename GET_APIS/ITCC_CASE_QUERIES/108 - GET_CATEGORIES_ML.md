 # `GET_CATEGORIES_ML`

## Overview

Use this API to retrieve the best-matched categories in ITCC based on customer input.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Get |
| Base URI | https://app_url/ords/schema_name/ITCC_CASE_QUERIES/GET_CATEGORIES_ML |
| Authentication | Basic Authentication |

**Authentication credentials:**
- User: ITCC application user
- Password: ITCC user's password
- API Token: ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All parameters data types are strings.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Must be sent via header |
| `authorization` | Authentication username and password | |
| `USER_INPUT_STRING` | Input string from the customer, used to match categories. | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `TICKET_TYPE_ID` | Filters the query by ticket type ID. Example: 722,704 |
| `TICKET_TYPE` | Filters the query by ticket type name. Example: Incident,Request |
| `DEFAULT_GROUP_ID` | Filters the query to categories automatically dispatched to a group. Example: Help Desk |
| `MAX_ROWS` | Limits the maximum number of records returned. |