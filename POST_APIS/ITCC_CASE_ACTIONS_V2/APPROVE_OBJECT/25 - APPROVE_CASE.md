 # `APPROVE_CASE`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | (not specified in source) |
| Authentication | User, Password, API Token |

**Credentials:**
- **User:** `ITCC`
- **Password:** `<password>`
- **API Token:** `ITCCSECKEYCASES`

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The ticket ID to approve | Body |
| `USERNAME` | The username of the approver | Body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `REMARKS` | Remarks for the approval request |

---

## Request Body Example

```json
{
    "CASEID" : "113273",
    "USERNAME" : "ITCC",
    "REMARKS" : "This is my remarks for the approval request"
}
```

---

## API Output

### Success

```json
{ 
   "ITCC_STATUS":"OK" 
}
```

---

## Response Statuses

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1100 INVALID CASEID** – The ticket provided was not found.
- **1200 INVALID USERNAME FOR APPROVAL** – The username provided was not found in ITCC.