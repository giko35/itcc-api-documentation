 # `UPDATE_BUDGET_ITEM`

## Overview

Update an existing budget item.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | `https://<your-server>/api/` |
| Authentication | Required |

**Authentication Credentials:**
- User: `<username>`
- Password: `<password>`
- API Token: `<API Token>`

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `BUDGET_ITEM_CODE` | The unique code of the budget item to update. | Body |
| `BUDGET_ITEM_NAME` | The name of the budget item. | Body |
| `BUDGET_ITEM_TYPE` | The type of the budget item. | Body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `BUDGET_ITEM_STATUS` | The status of the budget item (Active/Inactive). |

---

## Request Example

```json
{
    "BUDGET_ITEM_CODE": "34567",
    "BUDGET_ITEM_NAME": "Finance",
    "BUDGET_ITEM_TYPE": "Expense"
}
```

---

## Response Example

### Success

```json
{
    "ITCC_STATUS": "OK"
}
```

---

## API Output

### Success

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1000** - BUDGET_ITEM_CODE must have a value.
- **1100** - BUDGET_ITEM_CODE already exists and must be unique.
- **1200** - BUDGET_ITEM_NAME must have a value.
- **1400** - BUDGET_TYPE does not exist or is not active.
- **1500** - BUDGET_TYPE must have a value.