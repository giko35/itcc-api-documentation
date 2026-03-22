 # `UPDATE_OBJECT`

## Overview

Update the status of a case in ITCC.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | *Not specified in source* |
| Authentication | Basic Auth + API Token |

**Credentials:**
- **Username:** `<username>`
- **Password:** `<password>`
- **API Token:** `<API Token>` (passed in header as `ITCCSECKEYCASES`)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The unique identifier of the case to update | Body |
| `USERNAME` | The username of the ITCC user performing the update | Body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| *None specified* | |

---

## Request Example

```json
{
    "CASEID": "16675",
    "USERNAME": "ITCC"
}
```

---

## Response Example

**Success:**
```json
{ 
   "ITCC_STATUS":"OK" 
}
```

---

## Error Responses

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1100 INVALID CASEID** – The ticket provided was not found.
- **1200 INVALID USERNAME FOR UPDATES** – The username provided was not found in ITCC.