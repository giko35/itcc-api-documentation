 # `UPDATE_OBJECT`

## Overview

Update an existing party site status.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | *(not specified in source)* |
| Authentication | Basic Auth |

**Credentials:**
- Username: `<username>`
- Password: `<password>`

---

## Request Headers

| Header | Value |
|--------|-------|
| `ITCCSECKEYCASES` | `<API Token>` |

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `PARTY_NAME` | The name of the party to update | Body |
| `SITE_STATUS` | The status to set for the party site. Accepted values: `Active`, `Inactive` | Body |

### Optional Parameters

*(none specified in source)*

---

## Request Body

```json
{
    "PARTY_NAME" : "PARTY",
    "SITE_STATUS" : "Inactive"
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
- **1300 PARTY NAME MOST NOT BE NULL** – `PARTY_NAME` must have a value.
- **1400 INVALID PARTY_NAME** - the party name provided does not exist in the ITCC.
- **1500 ROLE Customer/ Partner/ Prospect** - `ROLE` has to be Customer/ Partner/ Prospect.
- **1700 PARTY_SITE_NAME does not exist or is not an active partner.**