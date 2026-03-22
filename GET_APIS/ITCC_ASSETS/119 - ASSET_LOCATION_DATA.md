 # `UPDATE_OBJECT`

## Overview

Update an existing object in the system with the provided asset and user information.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | `/api/v1/update_object` |
| Authentication | Basic Auth |

**Credentials:**
- **User:** API username provided by administrator
- **Password:** API password provided by administrator
- **API Token:** Bearer token for session authentication

---

## Parameters

> All parameters can be submitted in the request body or as headers. Parameters are case-sensitive.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `asset_location_2` | Secondary location identifier for the asset | body |
| `creation_date` | Date when the object was created, in ISO 8601 format (e.g., `2024-06-23T23:00:00Z`) | body |
| `creation_time` | Time when the object was created, in ISO 8601 format (e.g., `2024-06-23T23:00:00Z`) | body |
| `user_name` | Full name of the user associated with the object (e.g., `User2 End`) | body |
| `user_id` | Unique numeric identifier for the user (e.g., `18889`) | body |
| `current_location` | Current physical location of the asset (e.g., `Heilbronn - Heilbronn`) | body |
| `locator_id` | Numeric identifier for the location record (e.g., `921`) | body |
| `warehouse_code` | Code identifying the warehouse where the asset is stored (e.g., `Heilbronn`) | body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `last_access_date` | Date of last access to the object, null if never accessed |
| `user_on_host` | Username currently logged into the host system, null if not applicable |
| `out_of_service` | Flag indicating if the object is out of service, null if not specified |
| `att_name_1` | Attribute name label 1 (e.g., `OS Name:`) |
| `att_val_1` | Attribute value 1, null if not set |
| `att_name_2` | Attribute name label 2 (e.g., `OS Version:`) |
| `att_val_2` | Attribute value 2, null if not set |
| `att_name_3` | Attribute name label 3 (e.g., `Last Logon:`) |
| `att_val_3` | Attribute value 3, null if not set |
| `att_name_4` | Attribute name label 4 (e.g., `Total Physical Memory:`) |
| `att_val_4` | Attribute value 4, null if not set |
| `att_name_5` | Attribute name label 5 (e.g., `Installed Date:`) |
| `att_val_5` | Attribute value 5, null if not set |
| `att_name_6` | Attribute name label 6 (e.g., `IPAddr:`) |
| `att_val_6` | Attribute value 6, null if not set |
| `att_name_7` | Attribute name label 7 (e.g., `Common User:`) |
| `att_val_7` | Attribute value 7, null if not set |
| `att_name_8` | Attribute name label 8 (e.g., `test:`) |
| `att_val_8` | Attribute value 8, null if not set |
| `att_name_9` | Attribute name label 9, null if not defined |
| `att_val_9` | Attribute value 9, null if not set |
| `att_name_10` | Attribute name label 10, null if not defined |
| `att_val_10` | Attribute value 10, null if not set |
| `att_name_11` | Attribute name label 11, null if not defined |
| `att_val_11` | Attribute value 11, null if not set |
| `att_name_12` | Attribute name label 12, null if not defined |
| `att_val_12` | Attribute value 12, null if not set |
| `att_name_13` | Attribute name label 13, null if not defined |
| `att_val_13` | Attribute value 13, null if not set |
| `att_name_14` | Attribute name label 14, null if not defined |
| `att_val_14` | Attribute value 14, null if not set |
| `att_name_15` | Attribute