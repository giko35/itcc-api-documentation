 # `CREATE_USERS`

## Overview

Use this API to create new users in the system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Post |
| Base URI | https://app_url/ords/schema_name/ITCC_USERS_V2/CREATE_USERS |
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
| `USERNAME` | The Username - Unique | |
| `FIRST_NAME` | The user's first name | |
| `LAST_NAME` | The user's last name | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `EMAIL` | The user's email address |
| `CELLPHONE` | The user's cellphone |
| `ADDRESS` | The user's address |
| `USER_TYPE` | The user's type |
| `USER_GROUP` | The user's group |