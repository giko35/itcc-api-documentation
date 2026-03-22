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
| `CASEID` | The case ID – identifier | |
| `FILENAME` | The file name | |
| `CONTENT_TYPE` | The content type (MIME type):<br><br>**Text Files:**<br>• Plain Text: text/plain<br>• HTML: text/html<br>• CSV: text/csv<br><br>**Image Files:**<br>• JPEG: image/jpeg<br>• PNG: image/png<br>• GIF: image/gif<br><br>**Audio Files:**<br>• MP3: audio/mpeg<br>• WAV: audio/wav<br><br>**Video Files:**<br>• MP4: video/mp4<br>• AVI: video/x-msvideo<br><br>**Application Files:**<br>• JSON: application/json<br>• PDF: application/pdf<br>• WORD: application/msword | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `USERNAME` | The user uploads the attachment (ITCC username - uppercase)<br><br>Example: |