 # `APPROVE_OBJECT`

## Overview

Use this API to approve an approval task.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Post |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_ACTIONS_V2/APPROVE_OBJECT` |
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
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Must be sent via header |
| `authorization` | Authentication username and password | |
| `CASEID` | The case ID – identifier | |
| `USERNAME` | The approver | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `REMARKS` | The approval remarks (notes) |

---

## Example

```
Authorization:  Basic Auth
Username           <username>
```