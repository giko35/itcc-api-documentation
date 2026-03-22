 # `UPDATE_OBJECT`

## Overview

Update an existing case in the ITCC system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | *(not specified in source)* |
| Authentication | User credentials and API Token |

**Authentication Credentials:**
- **User:** `USERNAME`
- **Password:** `<password>`
- **API Token:** `ITCCSECKEYCASES`

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The unique identifier of the case to update | Body |
| `USERNAME` | The username of the user performing the update | Body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `VALUE_TEXT_1` | Sample text field |
| `VALUE_LOV_2` | List of values field, e.g., `Option1` |
| `VALUE_DATE_1` | Date field in format `YYYY/MM/DD`, e.g., `2024/07/17` |

---

## Request Example

```json
{
    "CASEID": "16675",
    "USERNAME": "ITCC",
    "VALUE_TEXT_1": "Sample text",
    "VALUE_LOV_2": "Option1",
    "VALUE_DATE_1": "2024/07/17"
}
```

---

## Response Example

### Success

```json
{ 
    "ITCC_STATUS":"OK" 
}
```

---

## API Output

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1100 INVALID CASEID** – The ticket provided was not found.
- **1200 INVALID USERNAME FOR UPDATES** – The username provided was not found in ITCC.