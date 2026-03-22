 # `UPDATE_OBJECT`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | |
| Base URI | |
| Authentication | Basic Auth |

**Credentials:**
- **Username:** `<username>`
- **Password:** `<password>`

---

## Request Headers

| Property | Value |
|----------|-------|
| `ITCCSECKEYCASES` | `<API Token>` |

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description |
|-----------|-------------|
| `USERNAME` | |
| `CELLPHONE` | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| | |

---

## Body

Raw (Json):

```json
{
    "USERNAME" : "ITCC",
    "CELLPHONE" : "1234567890" 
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

## Status Codes

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1300 USERNAME must not be blank** – USERNAME must have a value.
- **1200 INVALID USERNAME** - USERNAME does not exist in the ITCC.
- **1400 PARTY SITE NAME is invalid** - party name does not exist in the ITCC.