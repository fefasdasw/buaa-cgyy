# BUAA Venue Booking Script · Windows Edition (cgyy)

> A Windows-adapted + phone-push version, based on the open-source project [ykeon46/cgyy](https://github.com/ykeon46/cgyy).

## What is this
A small tool that automatically books badminton courts on BUAA's venue system (cgyy) at a configured time: log in → find free courts → solve the click-captcha → submit the order, and push the result to WeChat on your phone.

## Key Features
- **Windows adaptation**: an `fcntl` compatibility shim; force UTF-8 (fixes GBK/UTF-8 garbling of Chinese configs); captcha font switched to Microsoft YaHei; click coordinates scaled by screenshot/element size to avoid mis-clicks.
- **Phone push**: when a court is grabbed / a payment code is generated, push to WeChat via ServerChan (`CGYY_NOTIFY_URL`).
- **Windows run scripts**: `run_web.bat` (web console at 127.0.0.1:8765), `run_daily.bat` / `run_daily_debug.bat`.

## Scheduled Task (Windows Task Scheduler)
Daily auto-booking is done via **Windows Task Scheduler**:
- Open "Task Scheduler" → Create Task → Trigger "Daily 06:00" → Action "Start a program" pointing to `run_daily.bat` (set "Start in" to the project directory).
- Use the **absolute path to python** (a bare `python` may hit the Microsoft Store stub and run nothing); optionally check "Wake the computer to run this task".
- Output is written to `artifacts/daily/task_run.log` for troubleshooting.

## Quick Start (Windows)

### 0. Requirements
- Windows 10 / 11, **Python 3.10+** (tested on 3.13).
- Must run on the **campus network / school VPN** (intranet system, not reachable from the public internet).

### 1. Install dependencies
```bat
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-captcha.txt
python -m playwright install chromium
```
> `requirements-captcha.txt` is for click-captcha recognition (onnxruntime / opencv / Pillow, etc.); `playwright install chromium` is for browser login / the web flow.

### 2. Place the captcha model
Make sure the files are present at:
```
artifacts/Text_select_captcha/
  src/captcha.py
  model/best_v3.onnx
  model/pre_model_v7.onnx
```
(This repo already includes them; add them if missing.)

### 3. Copy and edit the config
```bat
copy artifacts\web\config.example.yaml artifacts\web\config.yaml
```
Main fields:

| Field | Meaning |
|---|---|
| `account_username` / `sso.user` / `sso.passwd` | Student ID / password (env vars recommended) |
| `venue` / `venues` | Full venue name, e.g. `学院路校区-体育馆主馆-羽毛球` |
| `reserve_time` | Hour(s) to book, e.g. `[16]` = 16:00–17:00; multiple values require the **same court free for all of them** |
| `days_ahead` | `2` = day after tomorrow |
| `priority` | Preferred court numbers, e.g. `[12,11,10]` (others by ascending number) |
| `candidates` | Buddy candidate indexes (`[1]` = the 1st buddy); `[]` = no buddy |
| `phone` | Phone number if required |
| `daily_schedule` | Daily `login_at / release_at / stop_at` (e.g. 06:05 / 07:00 / 08:00) |
| `max_pay_amount` | Max payment amount per order |

### 4. Credentials / WeChat push (env vars recommended)
```bat
set BUAA_SSO_USER=YOUR_STUDENT_ID
set BUAA_SSO_PASSWORD=YOUR_PASSWORD
set CGYY_NOTIFY_URL=https://sctapi.ftqq.com/YOUR_SENDKEY.send
```
> `CGYY_NOTIFY_URL` uses **ServerChan** (follow the "方糖" service account to get a SendKey); leave it empty to disable push.

### 5. Self-check first (read-only, no order)
```bat
run_daily_debug.bat
```
You should see a successful login, the target date and free-court info in the logs. Proceed only after it looks right.

### 6. Run for real
- **Manual / debug**: double-click `run_daily_debug.bat` (visible console).
- **Web console**: double-click `run_web.bat` → open `http://127.0.0.1:8765`.
- **Daily auto**: use Task Scheduler to call `run_daily.bat` (see "Scheduled Task" above).

### FAQ
- **Chinese garbling**: ensure it runs in UTF-8 (scripts set `PYTHONUTF8=1`).
- **Nothing happens at the scheduled time**: a bare `python` probably hit the Store stub — use the absolute python path in the task.
- **Captcha recognition fails**: check both onnx files exist under `model/` and the font path `C:\Windows\Fonts\msyh.ttc`.
- **"You have an unpaid order"**: cancel the unpaid order under "My Orders" first.
- **Grabbed but not paid**: unpaid orders auto-release in a few minutes; pay promptly to keep it.

## Attribution & Disclaimer
- Based on [ykeon46/cgyy](https://github.com/ykeon46/cgyy); the original author's credits and LICENSE are retained.
- For personal, legitimate on-campus booking and learning only; follow school rules. Do not use it for abusive/illegal booking or resale.

## License
See [LICENSE](LICENSE).
