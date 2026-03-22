 # `CREATE_BUDGET`

## Overview

Use this API to create new budget items within the ITCC system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Post |
| Base URI | https://app_url/ords/schema_name/ITCC_BUDGETS_V2/CREATE_BUDGETS |
| Authentication | Basic Authentication |

- User: ITCC application user
- Password: ITCC user's password
- API Token: ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All API parameters can be submitted in the request body or as headers.
> All parameters data types are strings.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Must be sent via header |
| `authorization` | Authentication username and password | |
| `BUDGET_ITEM_CODE` | The budget item code – unique | |
| `BUDGET_ITEM_NAME` | The budget item name | |
| `BUDGET_ITEM_TYPE` | The budget item type name | |

---

## Example

```
Authorization: Basic Auth
Username           <username>
Password            <password>
```