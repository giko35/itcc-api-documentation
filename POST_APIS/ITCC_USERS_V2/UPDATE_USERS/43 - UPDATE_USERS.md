 # `UPDATE_USERS`

## Overview

Use this API to update existing users in the system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Post |
| Base URI | `https://app_url/ords/schema_name/ITCC_USERS_V2/UPDATE_USERS` |
| Authentication | Basic Authentication |

- **User:** ITCC application user
- **Password:** ITCC user's password
- **API Token:** ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All API parameters can be submitted in the request body or as headers.
> All parameters data types are strings.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `USERNAME` | The username | |
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Must be sent via header |
| `authorization` | Authentication username and password | |
| `USERNAME` | The Username - identifier | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `FIRST_NAME` | The user's first name |
| `LAST_NAME` | The user's last name |
| `EMAIL` | The user's email address |
| `CELLPHONE` | The user's cellphone |
| `ADDRESS` | The user's address |
| `USER_TYPE` | The user's type |
| `USER_GROUP` | The user's group |