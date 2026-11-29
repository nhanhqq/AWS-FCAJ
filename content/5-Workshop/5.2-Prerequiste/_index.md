---
title: "Preparation and Local Run"
weight: 2
chapter: false
pre: " <b> 5.2 </b> "
---

## 1. Prepare the tools

| Tool | Purpose | Check |
| --- | --- | --- |
| Git and Git Bash on Windows | Clone and Bash scripts | `git --version` |
| Python 3 | Server and backend tests | `py -3 --version` or `python3 --version` |
| Node.js 22+ and npm | CDK and browser smoke | `node --version`, `npm --version` |
| AWS CLI v2 | Target account access | `aws --version` |
| jq and curl in Git Bash | Trial JSON and HTTPS checks | `jq --version`, `curl --version` |
| Chromium, Chrome or Edge | Interactive and headless checks | Record the browser version |

Install tools from their official distributions. The CDK package versions are fixed in `infra/cdk/package-lock.json`; Lambda is configured for Python 3.14 on ARM64. Include your local Python version in the results.

## 2. Clone the source

Open PowerShell in the directory where you want the project folder created.

```powershell
git clone https://github.com/nhanhqq/LabelVoice.git
Set-Location LabelVoice
git rev-parse HEAD
Get-ChildItem
```

The repository's key paths include Python handlers in `backend/src/labelvoice/`, the PWA under its `web/` folder, plus `backend/tests/`, `infra/cdk/`, `scripts/` and `docs/`.

> **Image to add LV-02**  
> Capture the commit and repository directories in the terminal. Suggested file `5-2-repository.png`.

## 3. Start the local site

Run the following PowerShell commands from the repository root.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_OFF_ENABLED = "false"
$env:LABELVOICE_GOOGLE_TTS_ENABLED = "false"
py -3 -m labelvoice.server
```

Or use Git Bash.

```bash
LABELVOICE_OFF_ENABLED=false LABELVOICE_GOOGLE_TTS_ENABLED=false \
PYTHONPATH=backend/src python3 -m labelvoice.server
```

Visit `http://127.0.0.1:8080/` and leave this terminal running. Use another terminal for the remaining checks. If port 8080 is occupied, restart with `LABELVOICE_PORT=8081` and point the test requests at the new port.

## 4. Check health and the synthetic fixture

From a second PowerShell window at the repository root, query the health endpoint and fixture.

```powershell
Invoke-RestMethod http://127.0.0.1:8080/v1/health
$product = Invoke-RestMethod http://127.0.0.1:8080/v1/products/000000000000
$product | ConvertTo-Json -Depth 10
curl.exe -i http://127.0.0.1:8080/v1/products/123
curl.exe -i http://127.0.0.1:8080/v1/products/4006381333931
```

The expected responses are `mode=local-fixtures`, a product marked `synthetic_fixture`, HTTP 400 for `123`, and HTTP 404 with `LOCAL_DEMO_NOT_FOUND` when a valid code is absent from the local catalogue.

Enter `000000000000` in the interface. Its name should indicate that it is test data. In the API, ingredient, allergen and nutrition fields without values should still show their evidence states.

> **Image to add LV-03**  
> Capture the fixture, TEST ONLY label and health response. Suggested file `5-2-local-home.png`.

## 5. Run local checks

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -v
py -3 -m unittest discover -s scripts/finops -p "test_*.py" -v
py -3 scripts/smoke_local.py
```

Write down the observed number of passes and any failed cases. Section 5.5 describes the extra OFF and browser requirements for the complete browser review.

## 6. Prepare AWS access

In Git Bash, select your project's profile, sign in through its usual process and confirm the AWS identity.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
aws sts get-caller-identity --profile "$AWS_PROFILE"
(cd infra/cdk && npm ci && npm test)
```

Substitute your assigned profile for the sample name. If it relies on IAM Identity Center, finish SSO login before running STS. Deployment steps later in the workshop create resources that may incur fees.

**Checkpoint** includes a working local site, completed API scenarios and local checks, plus the confirmed AWS profile and region.

[Repository setup guide](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/README.md)
