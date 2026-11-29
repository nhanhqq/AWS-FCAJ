---
title: "PWA and User Validation"
weight: 3
chapter: false
pre: " <b> 5.5.3 </b> "
---

## 1. Prepare the session

Open the production HTTPS address or a running `phone` session. In trial, work with fixtures and sample labels; for production, compare against real packages. Log the phone model, OS, browser, network, PWA installation state and source commit.

Bring one clear photo, one curved or reflective package and a barcode that has no entry in the active data source. Before testing, tell participants how they can stop and agree on the observations to capture.

## 2. Camera and manual entry

1. Open the HTTPS site, start scanning and allow camera access.
2. Scan the sample, verify digits and look up the product.
3. Close the camera, leave the tab or background the app, checking capture stops.
4. Revoke camera permission and inspect recovery feedback.
5. Enter the barcode manually and continue.

Note any focusing difficulties, time to recognize the barcode and help the participant needed.

## 3. OCR and speech

Process both photos with OCR and note the crop, processing time, mistakes and edits. Confirm whether the participant notices the unverified status.

Play audio through the phone speaker and test pause, resume and replay. Evaluate Vietnamese pronunciation, numbers, nutrition measurements and ingredient names; also try the speed and large-text settings.

> **Image to add LV-20**  
> Capture phone OCR selection/review plus the device and timing record. Suggested file `5-5-device-ocr.png`.

## 4. PWA and offline

1. While online, open the site and run OCR so its assets are downloaded.
2. Install, close and reopen the PWA from the home screen.
3. Enable airplane mode and select the prepared image.
4. Check OCR using cached resources and the available device voice.
5. Try product lookup and inspect network-required feedback.
6. Reconnect and perform the lookup again.

On desktop, use **Application → Manifest**, **Service Workers** and **Cache Storage** for inspection. Keep each physical-phone result associated with its device model.

> **Image to add LV-21**  
> Capture manifest/service worker and offline lookup feedback. Suggested file `5-5-pwa-offline.png`.

## 5. Additional tools

| Feature | Action | Verify |
| --- | --- | --- |
| Compare | Choose two records available in the environment | Values and per-field sources |
| Recent history | Opt in, look up, reload, clear | Browser storage and deletion |
| Watch phrases | Add a known phrase, search, remove | Text matches and missing-text state |
| TXT summary | Export a result | Displayed fields, units, sources and evidence |
| Keyboard | Tab, Shift+Tab and Enter on desktop | Visible focus and usable primary controls |

> **Image to add LV-22**  
> Capture comparison or exported TXT with sources/evidence. Suggested file `5-5-compare-export.png`.

## 6. Record actual results

| Task | Device | Completion | Duration | Assistance or errors |
| --- | --- | --- | --- | --- |
| Scan and look up | Enter model | Pass/fail | Seconds | Observations |
| Read a label after an incomplete lookup | Enter model | Pass/fail | Seconds | OCR errors |
| Listen to ingredients | Enter model | Pass/fail | Seconds | Voice quality |
| Recognize source/unverified status | Enter model | Pass/fail | Seconds | Feedback |
| Install and reopen PWA | Enter model | Pass/fail | Seconds | Errors |
| Offline and network recovery | Enter model | Pass/fail | Seconds | Feedback |

**Checkpoint** consists of device-specific task records, the requested screenshots and a list of issues for the rollout review.

[Repository phone and participant plan](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
