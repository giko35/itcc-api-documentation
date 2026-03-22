 # `Vulnerabilities CVE-2022-31693`

## Overview

Create a vulnerability event with the specified parameters.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | (not specified in source) |
| Authentication | Basic Auth + API Token |

**Credentials:**
- **Username:** `<username>`
- **Password:** `<password>`
- **API Token:** `ITCCSECKEYCASES` (sent via header)

---

## Parameters

> All parameters can be submitted in the request body or as headers. `ITCCSECKEYCASES` must be sent via header.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Header |
| `authorization` | Authentication username and password | — |
| `EVENT_NAME` | The event name | — |
| `EVENT_SOURCE` | The event source | — |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `EVENT_SEVERITY` | The event severity |
| `EVENT_STATUS` | The event status |
| `EVENT_TYPE` | The event type |
| `EXTERNAL_EVENT_ID` | External (source) event ID |
| `USERNAME` | The username creating the event |
| `EVENT_CONTENT` | The event content |
| `ASSET_NAME` | Asset name related |
| `ATT1-ATT20` | According to the event type additional attributes |

---

## Example

**Authorization:** Basic Auth

| | |
|:---|:---|
| Username | `<username>` |
| Password | `<password>` |

**Request Headers**

```
ITCCSECKEYCASES: <API Token>
```

**Body raw (Json)**

```json
{
    "EVENT_NAME" : "Vulnerabilities CVE-2022-31693",
    "EVENT_SOURCE" : "ManageEngine",
    "EVENT_SEVERITY" : "P2",
    "EVENT_STATUS": "New",
    "EVENT_TYPE": "Vulnerability"
}
```