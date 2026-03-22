 # `GET_ACCESS_TOKEN`

## Overview

Use this API to get API access token.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Post |
| Base URI | `https://app_url/ords/schema_name/ITCC_CUSTOM_APIS_V2/GET_ACCESS_TOKEN` |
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

**Example:**
```
Authorization:  Basic Auth
Username           <username>
Password            <password>
```

---

## API Output

Please note: The new API token generated is only valid for 6 months.