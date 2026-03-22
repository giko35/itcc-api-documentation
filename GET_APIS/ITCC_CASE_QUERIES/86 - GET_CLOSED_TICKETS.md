 # `GET_CLOSED_TICKETS`

## Overview

This API provides a way to access data for all open tickets currently within the system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Get |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_QUERIES/GET_CLOSED_TICKETS` |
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
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | header |
| `authorization` | Authentication username and password | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASETYPE` | Call type name. for example, Incident |
| `ENDUSER` | The username of the end user associated with the ticket |
| `CURRENT_QUEUE` | The group to which the ticket is currently assigned |
| `CASEID` | The unique case ID (without prefix) of the ticket, for example, 115684 |
| `FROMUPDATEDATE` | Retrieves all tickets updated after a specific date.<br>Date format: YYYYMMDD |
| `PARTYNAME` | Retrieves all tickets associated with a specific party name |