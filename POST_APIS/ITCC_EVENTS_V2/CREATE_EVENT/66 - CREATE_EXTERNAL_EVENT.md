 # `EXTERNAL_EVENT_ID`

## Overview

API for submitting external events with vulnerability information and receiving status confirmation.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | *(not specified in source)* |
| Authentication | *(not specified in source)* |

---

## Request Body

```json
{
    "EXTERNAL_EVENT_ID": "123456",
    "EVENT_CONTENT": "Vulnerabilities CVE-2022-31693 are affected in vmware tools (x64) 12.1.4"
}
```

---

## Response Body

```json
{
    "ITCC_STATUS": "OK",
    "EVENT_CODE": "EV000009126",
    "EVENT_ID": "9126"
}
```

---

## API Output

### Success

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1301 ERROR ON EVENT_SOURCE VALIDATION** - EVENT_SOURCE must have a value.
- **1401 ERROR ON ASSET_NAME VALIDATION** - Asset name does not exist.