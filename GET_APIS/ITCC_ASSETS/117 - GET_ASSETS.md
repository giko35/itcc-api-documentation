 # `GET_ASSETS`

## Overview

Use this API to retrieve data from assets within the ITCC system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Get |
| Base URI | https://app_url/ords/schema_name/ITCC_ASSETS/GET_ASSETS |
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
| `EQUIPMENT_CODE` | Asset number |
| `DISPLAY_NAME` | Asset serial number/display name |
| `ASSETTYPE` | Asset type |
| `OWNERUSER` | Owner username |
| `OWNERUSERMAIL` | owner email address |

---

## Example