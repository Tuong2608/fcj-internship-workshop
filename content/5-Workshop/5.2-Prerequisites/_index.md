---
title: "Prerequisites & Local Check"
date: 2026-12-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Prepare a lab environment

Use **PowerShell 7.4 or later on Windows**. Run the blocks in order in one session, starting in a directory where you can create a new clone. Keep the session open through section 5.7 so the resource identifiers remain available.

| Requirement | Check |
|---|---|
| Git and [Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage) | `git --version` and `git lfs version` |
| Python 3.11 or 3.12 for local tests | `python --version`. The Lambda image uses Python 3.12. |
| Docker Desktop with Linux containers | `docker version` shows a running server. The build targets `linux/amd64`. |
| AWS CLI v2 and a configured lab profile | `aws --version`. Use your account's sign-in procedure and a profile such as `fcaj`. |
| A test inbox you control | Confirm both SNS subscriptions. Use only test data in this public demo. |

Use a dedicated environment in **Singapore (`ap-southeast-1`)** with no resources from a previous run under the names in sections 5.3–5.7. The deployer must be allowed to create, configure, inspect and delete the lab's S3, SQS, SNS, DynamoDB, CloudWatch, ECR, Lambda, API Gateway, CloudFront and Budgets resources. It also needs permission to manage the two lab IAM roles and policies and pass the roles to Lambda (`iam:PassRole`). Verify CloudFront availability and Lambda capacity for a 3,008 MB worker. Use a separate deployment profile and keep credentials out of the repository.

### 2. Clone Source Code & Inspect Repository Layout

Clone the repository and switch into the AWS serverless deployment directory:

```powershell
$ErrorActionPreference = "Stop"
$PSNativeCommandUseErrorActionPreference = $true
git lfs install
git clone https://github.com/toane54111/Wirefire_Detect.git
Set-Location -LiteralPath .\Wirefire_Detect\aws-serverless-deploy
git lfs pull

foreach ($name in "unet_sentinel2.onnx", "upernet_sentinel2.onnx") {
    $model = Get-Item -LiteralPath ".\backend\worker\models\$name"
    if ($model.Length -lt 100MB) { throw "Check Git LFS for $name" }
    "{0} ({1:N2} MiB)" -f $model.Name, ($model.Length / 1MB)
}
```

Key directories inside `aws-serverless-deploy/`:
* `backend/worker/models/`: Two single-file ONNX weights — `unet_sentinel2.onnx` (`118.41 MiB`) and `upernet_sentinel2.onnx` (`142.35 MiB`).
* `backend/worker/`: `Dockerfile` (`Python 3.12 AL2023`), `inference_core.py`, `worker_handler.py`.
* `backend/api/`: `api_handler.py`, `sample_manifest.json` (4 selectable scenes and 1 deliberately invalid file).
* `iam/`: Least-privilege IAM policy templates, S3 CORS, and S3 Lifecycle rules.
* `sample_data/`: 4 Copernicus EMS Sentinel-2 L2A GeoTIFFs + 1 real Vietnam wildfire GeoTIFF (`VN_HoangLien_SaPa_20240306_S2L2A.tif`) + 1 invalid 3-band GeoTIFF (`invalid_3band_corrupted.tif`) for DLQ validation testing.
* `frontend/`: Self-contained Web GIS Workbench (Tabler v1.7.5 + Leaflet v1.9.4 + Plotly v2.35.2 vendored locally in `vendor/`) plus precomputed `demo_cache/`.

---

### 3. Check inference locally

Create a clean Python environment without PyTorch. The test calls real ONNX models, mocks AWS clients and refreshes `frontend/demo_cache/`. The wrapper redirects Lambda's Linux `/tmp` path to a temporary directory on Windows for this test only.

```powershell
python -m venv .venv
$PythonExe = (Resolve-Path .\.venv\Scripts\python.exe).Path
& $PythonExe -m pip install -r backend\worker\requirements.txt
@'
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch
from scripts import local_smoke_test as suite
import worker_handler

with TemporaryDirectory() as tmp:
    def local_path(value):
        return Path(tmp) if value == "/tmp" else Path(value)
    with patch.object(worker_handler, "Path", local_path):
        suite.main()
'@ | & $PythonExe -X utf8 -
```

The traceback for `bad-job-99` is expected. Check the final success line.

Expected highlights:
* `EMSR239_AOI01_01`: U-Net `1,187.90 ha`, UPerNet `1,148.51 ha`, V3 `1,113.15 ha`, `alert_triggered=True`.
* `EMSR214_AOI06_04`: U-Net `7.34 ha`, UPerNet `0.00 ha` (completely suppressing V3's `309.93 ha` urban false positive), `alert_triggered=False`.
* `invalid_3band_corrupted.tif`: immediately rejected with `ValidationError`.
* Final output: **`ALL PHASE 1 UPGRADED SMOKE TESTS PASSED!`**.

You can also preview the interactive GIS Dashboard locally using Demo Cache mode:

```powershell
& $PythonExe -m http.server 8080 --bind 127.0.0.1 -d frontend
```

Open [the local preview](http://127.0.0.1:8080/) and press **Ctrl+C** in PowerShell when finished. The preview uses cached files. Live uploads and alerts require the AWS deployment.

### 4. Set up the deployment session

Replace the profile and email below. Review the printed account and region before moving on. Keep your resource IDs, queue URLs and topic ARNs for cleanup. The lab can incur charges.

```powershell
$AWS_PROFILE = "fcaj"
$AWS_REGION = "ap-southeast-1"
$ALERT_EMAIL = "your-email@example.com"
if ($ALERT_EMAIL -eq "your-email@example.com") { throw "Set ALERT_EMAIL first" }

$env:AWS_REGION = $AWS_REGION
$env:AWS_DEFAULT_OUTPUT = "json"
$env:AWS_PAGER = ""
$AWS_ACCOUNT_ID = (aws sts get-caller-identity --profile $AWS_PROFILE --query Account --output text).Trim()
if ($AWS_ACCOUNT_ID -notmatch '^\d{12}$') { throw "Check your AWS profile" }

$DATA_BUCKET = "wildfire-data-$AWS_ACCOUNT_ID-apse1"
$FRONTEND_BUCKET = "wildfire-frontend-$AWS_ACCOUNT_ID-apse1"
$LabDir = [System.IO.Directory]::CreateTempSubdirectory("wildfire-").FullName

Write-Host "Account: $AWS_ACCOUNT_ID | Region: $AWS_REGION"
Write-Host "Buckets: $DATA_BUCKET | $FRONTEND_BUCKET"
Write-Host "Temporary lab files: $LabDir"
```
