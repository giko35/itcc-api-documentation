 # `GET_CATEGORIES`

## Overview

Use this API to get categories list within the ITCC.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| **Method** | Get |
| **Base URI** | `https://app_url/ords/schema_name/ITCC_CASE_QUERIES/GET_CATEGORIES` |
| **Authentication** | Basic Authentication |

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
| `PARENT_CATEGORY` | Filter with the first level category name |
| `CATEGORY` | Filter with the second level category name |
| `SUB_CATEGORY` | Filter with the third level category name |

---

## Example

```
curl --location --request GET 
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CATEGORIES'\
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'PARENT_CATEGORY: Facilities' \
--header 'Authorization: Basic {base64-encoded-credentials} '\
--data-raw ''
```