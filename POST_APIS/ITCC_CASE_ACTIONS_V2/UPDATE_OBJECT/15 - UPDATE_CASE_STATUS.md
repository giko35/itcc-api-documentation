 # `UPDATE_OBJECT`

## Overview

The following statuses can be returned:

---

## Response Statuses

| Status | Description |
|--------|-------------|
| `401 UNAUTHORIZED` | The user/password or the security key is incorrect. |
| `1301 INVALID CASEID` | Provided CASEID is not found. |
| `1302 INVALID NEWSTATUS` | The provided status is invalid. |
| `1304 INVALID NEWOWNER` | The provided owner is invalid. |
| `1305 INVALID UPDATE_BY` | The provided user is invalid. |
| `OK` | The record has been created successfully. |
| Other Oracle error messages | Action failed. |