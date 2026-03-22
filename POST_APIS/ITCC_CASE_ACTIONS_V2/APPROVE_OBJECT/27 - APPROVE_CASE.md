 # `APPROVE_CASE`

## Overview

Approve a case in ITCC.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | `https://<ITCC Server>/ITCCAPI/api/CASES/ApproveCase` |
| Authentication | Basic Auth + API Token |

**Credentials:**
- User: `<username>`
- Password: `<password>`
- API Token: `ITCCSECKEYCASES <API Token>`

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The case ID to approve | Body |
| `USERNAME` | The username of the approver | Body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `REMARKS` | Remarks for the approval request |

---

## Request Example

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

### Error Statuses

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1100 INVALID CASEID** – The ticket provided was not found.
- **1200 INVALID USERNAME FOR APPROVAL** – The username provided was not found in ITCC.