 # `GET_SURVEY_RESULTS`

## Overview

Use this API to get survey results within the ITCC.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | GET |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_QUERIES/GET_SURVEY_RESULTS` |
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
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | header |
| `authorization` | Authentication username and password | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASE_ID` | Filter query with CASE_ID number |
| `END_USER` | Filter query with the customer name (Last name first name) |
| `CASE_TYPE` | Filter query for specific call type (e.g: Incident) |
| `CLOSE_DATE` | Filter query to get tickets closed after a specific date, date format: YYYYMMDD |

---

## Example

```
curl --location --request GET 'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_SURVEY_RESULTS'
```