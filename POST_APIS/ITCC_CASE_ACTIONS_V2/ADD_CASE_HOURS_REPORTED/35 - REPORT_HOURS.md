 # `UPDATE_OBJECT`

## Overview

Update an object with the provided parameters.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | *Not specified in source* |
| Authentication | User credentials and API Token |

**Credentials:**
- **User:** `ADMIN`
- **Password:** *Not specified in source*
- **API Token:** *Not specified in source*

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `USERNAME` | The username of the user reporting hours | *Not specified* |
| `HOURS_REPORTED` | The number of hours reported | *Not specified* |
| `DATE_OF_REPORT` | The date of the report in DD-MMM-YYYY format | *Not specified* |
| `FROM_HOUR` | The start time in HH:MM format | *Not specified* |
| `TO_HOUR` | The end time in HH:MM format | *Not specified* |
| `ACTIVITY` | The activity performed | *Not specified* |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| *None specified* | |

---

## Request Example

```json
{
    "USERNAME": "ADMIN",
    "HOURS_REPORTED": "8",
    "DATE_OF_REPORT": "09-AUG-2025",
    "FROM_HOUR": "08:00",
    "TO_HOUR": "12:00",
    "ACTIVITY": "Drive"
}
```

---

## Response Example

```json
{
    "ITCC_STATUS": "OK",
    "ITCC_CASE": "119313"
}
```

---

## API Output

### Success

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1301 Invalid CASEID** – Provided CASEID is not found.
- **1302 Invalid USERNAME** – The provided user is invalid.
- **1300 HOURS_REPORTED is Mandatory** – HOURS_REPORTED must have a value.