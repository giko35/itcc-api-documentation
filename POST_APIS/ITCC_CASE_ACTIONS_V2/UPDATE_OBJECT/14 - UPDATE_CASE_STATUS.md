 # `UPDATE_OBJECT`

## Overview

Update an existing case object with new status and optional custom attributes.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | *(not specified in source)* |
| Authentication | Basic Auth |

**Credentials:**
- **Username:** `<username>`
- **Password:** `<password>`

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The unique identifier of the case to update | Body |
| `NEWSTATUS` | The new status to set for the case | Body |
| `UPDATE_BY` | The email address of the user performing the update | Body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CUSTOM_ATR_9` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_10` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_11` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_12` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_13` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_14` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_15` | According to the case type setup – additional attributes |

---

## Request Headers

| Header | Value |
|--------|-------|
| `Authorization` | `Basic Auth` |
| `ITCCSECKEYCASES` | `<API Token>` |

---

## Request Body Example

```json
{
    "CASEID": "116757",
    "NEWSTATUS": "In Process",
    "UPDATE_BY": "jack@thats-it.co.il"
}
```

---

## API Output

### Success

```json
{
    "ITCC_STATUS": "OK"
}
```