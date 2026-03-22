 # `CREATE_BUDGET`

## Overview

Use this API to create budgets in the ITCC.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | `https://api.itcc.com/v2/budgets` |
| Authentication | Basic Auth |

**Credentials:**
- **User:** Your API username
- **Password:** Your API password
- **API Token:** Your assigned token

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `BUDGET_NAME` | The name of the budget to be created. Must be unique within the system. | body |
| `FISCAL_YEAR` | The fiscal year for the budget in YYYY format. | body |
| `TOTAL_AMOUNT` | The total allocated amount for the budget. Must be a positive number with up to 2 decimal places. | body |
| `DEPARTMENT_ID` | The unique identifier of the department owning this budget. | body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `DESCRIPTION` | A detailed description of the budget purpose and scope. Maximum 500 characters. |
| `START_DATE` | The effective start date of the budget in ISO 8601 format (YYYY-MM-DD). Defaults to fiscal year start if not provided. |
| `END_DATE` | The effective end date of the budget in ISO 8601 format (YYYY-MM-DD). Defaults to fiscal year end if not provided. |
| `CURRENCY_CODE` | The three-letter ISO 4217 currency code. Defaults to USD if not specified. |
| `APPROVER_EMAIL` | Email address of the budget approver. Used for notification purposes. |
| `BUDGET_TYPE` | Classification of the budget. Accepted values: <br>• `OPERATIONAL` — Regular operational expenses <br>• `CAPITAL` — Capital expenditure projects <br>• `PROJECT` — Project-specific funding <br>• `EMERGENCY` — Emergency reserve funds |
| `PARENT_BUDGET_ID` | Identifier of a parent budget if this budget is a sub-budget. Used for hierarchical budget structures. |
| `NOTIFICATION_THRESHOLD` | Percentage threshold (0-100) at which approval notifications are triggered. Defaults to 80. |
| `TAGS` | Comma-separated list of tags for budget categorization and reporting. |