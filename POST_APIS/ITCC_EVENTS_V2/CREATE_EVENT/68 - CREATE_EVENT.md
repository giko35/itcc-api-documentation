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
- **API Token:** `ITCCSECKEYCASES`

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | Header |
| `authorization` | Authentication username and password | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `EVENT_CODE` | The event code - possible identifier |
| `EXTERNAL_EVENT_ID` | External (source) event ID - possible identifier |
| `EVENT_NAME` | The event name |
| `EVENT_SEVERITY` | The event severity |
| `EVENT_STATUS` | The event status |
| `EVENT_TYPE` | The event type |
| `EVENT_SOURCE` | The event source |
| `USERNAME` | The username creating the event |
| `EVENT_CONTENT` | The event content |
| `ASSET_NAME` | Asset name related - possible identifier (select max record) |
| `ATT1-ATT20` | According to the event type additional attributes |

---

## Example

**Authorization:** Basic Auth

**Request Headers:**
- `ITCCSECKEYCASES`: `<API Token>`

**Body:** raw (Json)