 # `UPDATE_OBJECT`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | |
| Base URI | |
| Authentication | Basic Auth |

**Credentials:**
- **Username:** `<username>`
- **Password:** |
| **API Token:** |

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | Header |
| `authorization` | Authentication username and password | |
| `CASEID` | The case ID – identifier | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `USERNAME` | The username adds the table records |
| `VALUE_TEXT_1` | Column 1, text |
| `VALUE_TEXT_2` | Column 2, text |
| `VALUE_TEXT_3` | Column 3, text |
| `VALUE_TEXT_4` | Column 4, text |
| `VALUE_TEXT_5` | Column 5, text |
| `VALUE_LOV_1` | Column 1, list of values (LOV) |
| `VALUE_LOV_2` | Column 2, list of values (LOV) |
| `VALUE_LOV_3` | Column 3, list of values (LOV) |
| `VALUE_LOV_4` | Column 4, list of values (LOV) |
| `VALUE_LOV_5` | Column 5, list of values (LOV) |
| `VALUE_DATE_1` | Column 1, date YYYY/MM/DD |
| `VALUE_DATE_2` | Column 2, dateYYYY/MM/DD |
| `VALUE_DATE_3` | Column 3, dateYYYY/MM/DD |
| `VALUE_DATE_4` | Column 4, dateYYYY/MM/DD |
| `VALUE_DATE_5` | Column 5, dateYYYY/MM/DD |

---

## Example

```
Authorization: Basic Auth
Username: <username>
```