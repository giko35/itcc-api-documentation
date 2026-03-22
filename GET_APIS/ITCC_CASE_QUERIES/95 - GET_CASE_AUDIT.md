 # `GET_CASE_AUDIT`

## Overview

This API provides a way to access data for all sub-tasks within the system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Get |
| Base URI | https://app_url/ords/schema_name/ITCC_CASE_QUERIES/GET_CASE_AUDIT |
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
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | Header |
| `authorization` | Authentication username and password | |
| `CASEID` | The unique case ID (without prefix) of the ticket, for example, 115684<br><br>The request must include at least one parameter. | |
| `LOG_REASON` | Log reason code, for example: Create, Log (notes), Resolved, Reassign, Status Change, Approve, Update, Auto-Closed…<br><br>The request must include at least one parameter. | |
| `FROMUPDATEDATE` | Retrieves all changes done after a specific date.<br>Date format: YYYYMMDD<br><br>The request must include at least one parameter. | |