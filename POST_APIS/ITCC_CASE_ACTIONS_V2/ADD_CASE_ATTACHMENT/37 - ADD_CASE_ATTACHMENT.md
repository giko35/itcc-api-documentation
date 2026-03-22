 # `ADD_CASE_ATTACHMENT`

## Overview

Add an attachment to a case.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| **Method** | `POST` |
| **Base URI** | `https://xxxx/ords/schema/ITCC_CASE_ACTIONS_V2/ADD_CASE_ATTACHMENT` |
| **Authentication** | Basic Auth |

**Credentials:**
- **Username:** `<username>`
- **Password:** `<password>`
- **API Token:** `<API Token>` (sent via `ITCCSECKEYCASES` header)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | Header |
| `authorization` | Authentication username and password | Header |
| `CASEID` | The case ID - identifier | |
| `FILENAME` | The file name with the extension | |
| `CONTENT_TYPE` | The content type, for example:<br>• `"image/png"` – for PNG images<br>• `"image/jpeg"` – for JPEG/JPG images<br>• `"image/gif"` – for GIF images<br>• `"text/plain"` – for plain text files<br>• `"text/csv"` – for CSV files<br>• `"application/msword"` – for DOC files<br>• `"application/vnd.ms-excel"` – for XLS files<br>• `"application/pdf"`- for PDF files<br>• `"application/zip"` – for ZIP archives | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `USERNAME` | The user attaching the file (ITCC username - uppercase) |

---

## Request Headers

| Header | Value |
|--------|-------|
| `ITCCSECKEYCASES` | `<API Token>` |

---

## Body

raw file (Binary)