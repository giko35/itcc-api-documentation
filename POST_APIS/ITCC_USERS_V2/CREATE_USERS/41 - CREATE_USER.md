 # `UPDATE_USER`

## Overview

Update an existing user in the ITCC system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | `/api/v1/users/update` |
| Authentication | Basic Auth |

**Credentials:**
- Username: `<username>`
- Password: `<password>`

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | API Token | Request Headers |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `USERNAME` | New username for the user |
| `FIRST_NAME` | First name of the user |
| `LAST_NAME` | Last name of the user |
| `EMAIL` | Email address of the user |

---

## Request Example

```json
{
    "USERNAME": "NEW_USERNAME",
    "FIRST_NAME": "New",
    "LAST_NAME": "User",
    "EMAIL": "Newuser@thats-it.co.il"
}
```

**Authorization:** Basic Auth

| | |
|:---|:---|
| Username | `<username>` |
| Password | `<password>` |

**Request Headers:**

| Header | Value |
|--------|-------|
| `ITCCSECKEYCASES` | `<API Token>` |

**Body:** raw (Json)

---

## API Output

### Success

```json
{
    "ITCC_STATUS": "OK"
}
```

### Error Statuses

The following statuses can be returned:

- 401 UNAUTHORIZED - The user/password or the security key is incorrect.
- 1300 USERNAME must not be blank – USERNAME must have a value.
- 1301 USERNAME already exists and must be unique.
- 1329 FIRST_NAME must not be blank.
- 1330 LAST_NAME must not be blank.
- 1400 PARTY SITE NAME is invalid - party name does not exist in the ITCC.