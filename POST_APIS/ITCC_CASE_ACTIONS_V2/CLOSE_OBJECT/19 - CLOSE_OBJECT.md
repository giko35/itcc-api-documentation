 # `CLOSE_OBJECT`

## Overview

Use this API to close tickets within the ITCC system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_ACTIONS_V2/CLOSE_OBJECT` |
| Authentication | Basic Authentication |

- User: ITCC application user
- Password: ITCC user's password
- API Token: ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All API parameters can be submitted in the request body or as headers.
> All parameters data types are strings.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | Header |
| `authorization` | Authentication username and password | |
| `CLOSE_CASE_ID` | The case ID – identifier<br>Full case number with prefix (for example: INC0116860) | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CLOSED_BY` | The user closing the ticket (ITCC username - uppercase) |
| `RESOLUTION` | The resolution |
| `RCA` | The root cause |

---

## Example

```
Authorization: Basic Auth
```