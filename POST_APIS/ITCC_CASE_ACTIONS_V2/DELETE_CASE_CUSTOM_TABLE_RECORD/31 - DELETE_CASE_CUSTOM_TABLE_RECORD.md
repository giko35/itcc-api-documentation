 # `DELETE_CASE_CUSTOM_TABLE_RECORD`

## Overview

Use this API to delete all records from the ticket tables (forms tables).

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Post |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_ACTIONS_V2/DELETE_CASE_CUSTOM_TABLE_RECORD` |
| Authentication | Basic Authentication |

- User: ITCC application user
- Password: ITCC user's password
- API Token: ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All API parameters can be submitted in the request body or as headers.
> 
> All parameters data types are strings.
> 
> Please note: The table has 5 columns, which can be text, list of values (LOV), or date columns.
> Please choose the relevant data type for the column along with the column number.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Must be sent via header |
| `authorization` | Authentication username and password | |
| `CASEID` | The case ID – identifier | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `USERNAME` | The username adds the table records |

---

## Example

```
Authorization:  Basic Auth
```