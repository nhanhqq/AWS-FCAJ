---
title: "Label Photo OCR and Speech"
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

## 1. Read a photo on the device

Open the local site and start the label-photo workflow.

1. Select a clear Vietnamese label image. The current app checks file type and a 12 MiB size limit.
2. If it finds a barcode, confirm the digits before lookup.
3. Choose text mode and crop to ingredients or nutrition.
4. Start OCR and wait for Tesseract.js and the Vietnamese model.
5. Compare the transcript with the image and correct it before use.
6. Cancel an active recognition task and choose another image to check that stale output is discarded.

OCR files are fetched the first time. Subsequent attempts may use the cached copies. Processing time varies with the device, selected region and photo quality.

> **Image to add LV-10**  
> Capture the original photo, selected region and editable unverified transcript. Suggested file `5-4-ocr-review.png`.

## 2. Review uncertain text

In the current implementation, scores of 70 or higher appear in the editor. Scores from 35–69 can be opened as an optional uncertain draft; for lower scores, try another crop or image. The score is the OCR engine's estimate, so compare the transcript with the package yourself.

Test with one clear photo and one curved or reflective package. Note elapsed time, recognition mistakes and edits. Any local view generated from the transcript must continue to show its unverified status.

## 3. Device speech

For the local server, leave `LABELVOICE_GOOGLE_TTS_ENABLED=false`. Play either a summary or a populated field and exercise pause, resume, repeat, speed and stop.

The browser uses the Web Speech API for device playback, including the button for photo transcripts. If Vietnamese is unavailable, review the operating system's voice settings or test on another device.

> **Image to add LV-11**  
> Capture playback controls, speed and the field being read. Suggested file `5-4-speech-controls.png`.

## 4. Optional local Google TTS

The local Google speech option authenticates through Application Default Credentials. First prepare a Google Cloud project with Text-to-Speech API and billing active, then run these commands from the repository root in PowerShell.

```powershell
py -3 -m pip install -r backend/requirements-tts.txt
gcloud init
gcloud auth application-default login
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_GOOGLE_TTS_ENABLED = "true"
py -3 -m labelvoice.server
```

Shut down the existing server before starting this configuration. Playing audio may send `POST /v1/speech` and return `audio/mpeg`; if cloud playback is unavailable, the player can use device speech instead.

Section 5.4.3 describes the production API key setup in Secrets Manager. The limits are 4,500 UTF-8 bytes per text, 5 requests/minute and 100/day. Google usage may be billable.

## 5. Verify photo handling

Clear the Network log before selecting a photo and starting OCR. Verify that the image itself is not uploaded. A lookup request carries the GTIN, whereas a cloud speech request carries the text to be spoken.

## Checkpoint

Document OCR outcomes for both images and playback on the device; include Google playback if tested. For the difficult image, also save the recovery message or action shown to the user.

[Repository OCR and speech guide](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/backend/README.md)
