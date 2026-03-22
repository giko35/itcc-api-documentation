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
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | Header |
| `authorization` | Authentication username and password | |
| `CASEID` | The case ID - identifier | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASESUBJECT` | The case subject (Title) |
| `USERNAME` | The end user's username (customer) |
| `NEWSTATUS` | The case status |
| `NEWOWNER` | The case owner/ assignee. Can identify the agent by:<br>• User's email address<br>• User's first and last name<br>• User's last and first name<br>• User's Username |
| `NEWQUEUEID` | The case handling group (ID) |
| `RESOLUTION` | The case resolution |
| `UPDATE_BY` | The user updates the ticket. Can identify the user by:<br>• User's email address<br>• User's first and last name<br>• User's last and first name<br>• User's Username |
| `CUSTOM_ATR_1` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_2` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_3` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_4` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_5` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_6` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_7` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_8` | According to the case type setup – additional attributes |