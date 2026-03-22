 # `ADD_NOTE`

## Overview

Use this API to add new notes to tickets within the ITCC system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Post |
| Base URI | https://app_url/ords/schema_name/ITCC_CASE_ACTIONS_V2/ADD_NOTE |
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
| `CASEID` | The case ID - identifier | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `EXTERNAL_CASE` | The external case number - additional optional identifier |
| `USERNAME` | The user created the note (ITCC username - uppercase) |
| `NOTETITLE` | The note title |
| `NOTEBODY` | The note body |

---

## Example

```
Authorization:  Basic Auth
```