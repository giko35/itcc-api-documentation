 # `ADD_CASE_CUSTOM_TABLE_RECORD`

## Overview

Use this API to add new records to ticket tables (forms tables).

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_ACTIONS_V2/ADD_CASE_CUSTOM_TABLE_RECORD` |
| Authentication | Basic Authentication |

**Credentials:**
- User: ITCC application user
- Password: ITCC user's password
- API Token: ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All API parameters can be submitted in the request body or as headers.
> 
> All parameters data types are strings.
> 
> The table has 5 columns, which can be text, list of values (LOV), or date columns. Please choose the relevant data type for the column along with the column number.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The case ID | |
| `TABLENAME` | The name of the table to add the record to | |
| `COLUMN1` | The value for column 1 | |
| `COLUMN2` | The value for column 2 | |
| `COLUMN3` | The value for column 3 | |
| `COLUMN4` | The value for column 4 | |
| `COLUMN5` | The value for column 5 | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `COLUMNTYPE1` | The data type for column 1 (TEXT, LOV, or DATE) |
| `COLUMNTYPE2` | The data type for column 2 (TEXT, LOV, or DATE) |
| `COLUMNTYPE3` | The data type for column 3 (TEXT, LOV, or DATE) |
| `COLUMNTYPE4` | The data type for column 4 (TEXT, LOV, or DATE) |
| `COLUMNTYPE5` | The data type for column 5 (TEXT, LOV, or DATE) |