 # `CLOSE_CASE`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | |
| Base URI | |
| Authentication | User, Password, API Token |

**Credentials:**
- **Username:** `<username>`
- **Password:** `<password>`
- **Request Headers:** `ITCCSECKEYCASES` `<API Token>`

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description |
|-----------|-------------|
| `CLOSE_CASE_ID` | |
| `CLOSED_BY` | |
| `RESOLUTION` | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| | |

---

## Request Body

```json
{
"CLOSE_CASE_ID" : "INC0116865",
"CLOSED_BY" : "ITCC",
"RESOLUTION" : "This is my resolution"
}
```

---

## API Output

### Success

```json
{
"ITCC_STATUS":"OK"
,"ITCC_CASE":"116865"
}
```

---

## Response Statuses

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1067 ALREADY CLOSED** – The ticket is already closed.
- **1084 RCA is invalid** – The root cause is invalid (not found in ITCC).
- **No Open Ticket Found** – No open ticket found / other failures.