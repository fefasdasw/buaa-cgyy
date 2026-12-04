# 北航场馆预约脚本 · Windows 版（cgyy）

> 基于开源项目 [ykeon46/cgyy](https://github.com/ykeon46/cgyy) 的 Windows 适配 + 手机推送 版本。

## 这是什么
在北航体育场馆系统（cgyy）上按设定时间自动预约羽毛球场的小工具：到点登录 → 查空场 → 过点选验证码 → 下单，并把结果推送到手机微信。

## 主要特性
- **Windows 适配**：补 `fcntl` 兼容垫片；强制 UTF-8（修复中文配置的 GBK/UTF-8 乱码）；验证码字体改用微软雅黑；点选验证码点击坐标按“截图/元素尺寸”缩放校准。
- **手机推送**：抢到 / 出付款码时，通过 Server酱 推到微信（`CGYY_NOTIFY_URL`）。
- **Windows 运行脚本**：`run_web.bat`（网页控制台 127.0.0.1:8765）、`run_daily.bat` / `run_daily_debug.bat`。

## 定时任务（Windows 计划任务）
每日自动抢用 **Windows「任务计划程序」** 实现：
- 「任务计划程序」→ 新建任务 → 触发器「每天 06:00」→ 操作「启动程序」指向 `run_daily.bat`（工作目录设为项目目录）；
- 建议用 **python 绝对路径**（裸 `python` 可能命中应用商店 stub 导致空跑）；可勾选“唤醒计算机运行此任务”；
- 输出写到 `artifacts/daily/task_run.log`，便于排查。

## 快速开始（Windows）

### 0. 环境要求
- Windows 10 / 11，**Python 3.10+**（本项目在 3.13 实测）；
- 必须在 **校园网 / 学校 VPN** 下运行（内网系统，外网连不上）。

### 1. 安装依赖
```bat
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-captcha.txt
python -m playwright install chromium
```
> `requirements-captcha.txt` 是点选验证码识别所需（onnxruntime / opencv / Pillow 等）；`playwright install chromium` 用于浏览器登录/网页流程。

### 2. 放置验证码模型
确保验证码识别所需文件在：
```
artifacts/Text_select_captcha/
  src/captcha.py            # 识别代码
  model/best_v3.onnx        # 模型1
  model/pre_model_v7.onnx   # 模型2
```
（本仓库已含该目录与模型；若缺失请自行补齐。）

### 3. 复制并编辑配置
```bat
copy artifacts\web\config.example.yaml artifacts\web\config.yaml
```
然后编辑 `artifacts\web\config.yaml`，主要字段：

| 字段 | 含义 |
|---|---|
| `account_username` / `sso.user` / `sso.passwd` | 学号 / 密码（也可改用环境变量，见第 4 步）|
| `venue` / `venues` | 场馆全名，如 `学院路校区-体育馆主馆-羽毛球` |
| `reserve_time` | 想约的小时，如 `[16]`=16:00–17:00；写多个=要求**同一场地连续全空** |
| `days_ahead` | `2`=后天（当天+2）|
| `priority` | 场地号偏好，如 `[12,11,10]`（其余按编号升序）|
| `candidates` | 需要同伴时的候选序号（`[1]`=第1位同伴）；`[]`=不带 |
| `phone` | 需要时填手机号 |
| `daily_schedule` | 每日任务的 `login_at / release_at / stop_at`（如 06:05 / 07:00 / 08:00）|
| `max_pay_amount` | 单笔付款上限 |

### 4. 登录凭据 / 微信推送（用环境变量更安全）
```bat
set BUAA_SSO_USER=你的学号
set BUAA_SSO_PASSWORD=你的密码
set CGYY_NOTIFY_URL=https://sctapi.ftqq.com/你的SendKey.send
```
> `CGYY_NOTIFY_URL` 用 **Server酱**（关注“方糖”服务号拿 SendKey）；不填则不推送。

### 5. 先自检（只读运行，确认能登录/读到空场）
```bat
run_daily_debug.bat
```
看终端日志：应能看到登录成功、目标日期、空场信息。确认无误再正式用。

### 6. 正式运行
- **手动 / 调试**：双击 `run_daily_debug.bat`（可见终端）；
- **网页控制台**：双击 `run_web.bat` → 浏览器打开 `http://127.0.0.1:8765`；
- **每天自动**：按上面“定时任务”一节用「任务计划程序」调用 `run_daily.bat`。

### 常见问题
- **中文乱码**：确保以 UTF-8 运行（脚本已设 `PYTHONUTF8=1`）。
- **到点没反应**：多半是裸 `python` 命中了应用商店 stub —— 任务里改用 python 绝对路径。
- **验证码识别失败**：检查 `model/` 下两个 onnx 是否齐全、字体路径 `C:\Windows\Fonts\msyh.ttc`。
- **提示“存在未支付订单”**：说明账号有未付单，去“我的订单”取消后重试。
- **抢到后没付上**：未支付订单几分钟会自动释放；要保留请及时在收银台/微信完成支付。

## 归属与声明
- 基于 [ykeon46/cgyy](https://github.com/ykeon46/cgyy)，保留原作者署名与其 LICENSE。
- 本项目仅供本人在校正常预约、学习交流；请遵守学校规定，勿用于违规抢票、倒卖或任何滥用。

## License
见 [LICENSE](LICENSE)。
