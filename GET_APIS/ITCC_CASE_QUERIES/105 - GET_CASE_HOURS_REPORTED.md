 # `GET_CASE_HOURS_REPORTED`

## Overview

Use this API to get hours reports within the ITCC.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Get |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_QUERIES/GET_CASE_HOURS_REPORTED` |
| Authentication | Basic Authentication |

- User: ITCC application user
- Password: ITCC user's password
- API Token: ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All parameters data types are strings.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Must be sent via header |
| `authorization` | Authentication username and password | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASEID` | Filter the query with a case number |
| `USERNAME` | Filter the query with the username of the hours reporter |

---

## Example

```bash
curl --location --request GET \
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CASE_HOURS_REPORTED' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'CASEID: 115643' \
--header 'USERNAME: AMIRT' \
--data-raw ''
```