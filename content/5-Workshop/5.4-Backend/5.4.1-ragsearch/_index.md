---
title: "Barcode Lookup and Evidence"
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

## 1. Validate the input

Visit the local site and enter each of these codes.

| Code | Purpose | Local result with OFF disabled |
| --- | --- | --- |
| `000000000000` | Synthetic fixture | Test product displayed |
| `123` | Invalid length | UI feedback and HTTP 400 |
| `4006381333931` | Valid checksum, outside the fixture | HTTP 404 `LOCAL_DEMO_NOT_FOUND` |

GTIN values are handled as strings so any leading zero is retained. Numeric-only entry accepts EAN-8, UPC-A and EAN-13. Expanding UPC-E into UPC-A needs symbology metadata. Camera scanning tries BarcodeDetector and can fall back to bundled ZXing.

Block camera access and proceed by typing the code. Then close the scanner or navigate away to confirm that camera capture ends.

> **Image to add LV-08**  
> Capture a successful lookup and invalid-code feedback. Suggested file `5-4-lookup-validation.png`.

## 2. Enable local Open Food Facts

Use Ctrl+C to stop the server. In PowerShell at the repository root, provide a valid project contact before restarting it.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_OFF_ENABLED = "true"
$env:LABELVOICE_OFF_CONTACT_EMAIL = Read-Host "Project contact email"
$env:LABELVOICE_OFF_BASE_URL = "https://world.openfoodfacts.net"
py -3 -m labelvoice.server
```

By default, the adapter points to the `.net` staging host. To deliberately query the production catalogue locally, first review provider-use and attribution requirements, set `LABELVOICE_OFF_BASE_URL` to `https://world.openfoodfacts.org`, then restart the server. The contact email is included in the User-Agent.

Scan or enter a package's complete barcode and compare the returned product name and variant. If the product or a field is absent, continue with label-photo reading. Local cache and limits live in RAM and clear on restart; AWS keeps shared state in DynamoDB.

## 3. Inspect field evidence

In the browser, open **Developer Tools → Network**, choose the product request and view **Response**. For each item under `fields`, check `value`, `evidence_state`, `source_refs`, optional `observed_at` and `warnings`.

| State or warning | Meaning |
| --- | --- |
| `PRESENT` | A source supplies a value |
| `MAY_CONTAIN` | The source records a possible-trace warning |
| `UNKNOWN` | Evidence is missing |
| `CONFLICT` | Sources or package variants disagree |
| `OCR_UNVERIFIED` | Device-recognized text requires review |

Keep declared allergens distinct from possible traces when reviewing the result. An absent field remains marked missing, while conflicting values are shown for comparison with the package.

> **Image to add LV-09**  
> Capture an OFF source, a missing field and the matching JSON. If demonstrating a conflict through tests, label it as test data. Suggested file `5-4-source-evidence.png`.

## 4. AWS HTTP responses

| HTTP | Meaning | Recovery |
| --- | --- | --- |
| 200 | Record available | Show fields and sources |
| 202 `LOOKUP_PENDING` | Another request is resolving the GTIN | Wait using `Retry-After` |
| 400 `INVALID_GTIN` | Invalid code | Correct the digits |
| 404 | No record in the current environment | Read the package photo |
| 429 | Quota reached | Show the wait and offer OCR |
| 503 | Source unavailable | Retry later or use a photo |

## 5. Run source tests

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -p "test_off_adapter.py" -v
py -3 -m unittest discover -s backend/tests -p "test_local_service.py" -v
```

Review the source-resolution, missing-product and allergen scenarios. Keep the test output together with the commit that was checked.

[Lookup and evidence source](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice)
