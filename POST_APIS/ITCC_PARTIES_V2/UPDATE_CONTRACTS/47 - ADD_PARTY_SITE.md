 # `UPDATE_OBJECT`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | |
| Base URI | |
| Authentication | |

**Credentials:**
- **User:**
- **Password:**
- **API Token:**

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | header |
| `authorization` | Authentication username and password | |
| `PARTY_NAME` | The party name – unique | |
| `SITE_NAME` | The site name | |
| `SITE_STATUS` | The site status: Active/ Inactive | |
| `CUSTOMER_TYPE` | The party type<br>(you can see/set party type via Administration > Party Type) | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `ROLE` | Customer/ Partner/ Prospect |
| `PARTNER_SITE_NAME` | The partner site name |
| `ADDRESS` | Party address |
| `DOMAIN` | Party domain. If multiple, then add an operator ':' |
| `ATT1` | Additional attribute value |
| `ATT2` | Additional attribute value |
| `ATT3` | Additional attribute value |
| `ATT4` | Additional attribute value |
| `ATT5` | Additional attribute value |
| `ATT6` | Additional attribute value |
| `ATT7` | Additional attribute value |
| `ATT8` | Additional attribute value |
| `ATT9` | Additional attribute value |
| `ATT10` | Additional attribute value |

---

## Example