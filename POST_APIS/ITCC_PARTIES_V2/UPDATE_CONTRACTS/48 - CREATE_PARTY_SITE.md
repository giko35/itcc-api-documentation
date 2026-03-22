 # `NEW_PARTY`

## Overview

Create a new party in the system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | *Not specified in source* |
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

> All parameters can be submitted in the request body.

### Required Parameters

| Parameter | Description |
|-----------|-------------|
| `PARTY_NAME` | The name of the new party. Must not be blank. |
| `SITE_NAME` | The name of the site. Must not be blank. |
| `SITE_STATUS` | The status of the site. |
| `CUSTOMER_TYPE` | The type of customer. |

### Optional Parameters

*None specified in source.*

---

## Request Body Example

```json
{
    "PARTY_NAME": "NEW_PARTY",
    "SITE_NAME": "NEW_PARTY",
    "SITE_STATUS": "Active",
    "CUSTOMER_TYPE": "Supplier"
}
```

---

## API Output

### Success Response

```json
{
    "ITCC_STATUS": "OK",
    "PARTY_SITE_ID": "1281"
}
```

---

## Status Codes

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1300** PARTY_NAME must not be blank – PARTY_NAME must have a value.
- **1400** SITE_NAME must not be blank - SITE_NAME must have a value.
- **1500** PARTY_NAME already exists and must be unique.
- **1600** ROLE Customer/ Partner/ Prospect - ROLE has to be Customer/ Partner/ Prospect
- **1700** PARTY_SITE_NAME does not exist or is not an active partner.