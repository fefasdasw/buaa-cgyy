# 北航场馆预约脚本 · Windows 版（cgyy）

> 基于开源项目 [ykeon46/cgyy](https://github.com/ykeon46/cgyy) 的 **Windows 适配 + 手机推送** 改造/整理版。
> 原作者做的是 Linux、且包含微信小程序等的完整项目；**本仓库只保留/适配了我实际在 Windows 上使用和改动的部分**，原作者内容已在下方注明，与本人在 Windows 上的使用无关。

## 这是什么
在北航体育场馆系统（cgyy）上按设定时间自动预约羽毛球场的小工具：到点登录 → 查空场 → 过点选验证码 → 下单，并把结果**推送到手机微信**。

## 本人相对原版的改动（重点）
- **Windows 适配**
  - 补 `fcntl` 兼容垫片，让 Web 控制台 / Worker 能在 Windows 上运行；
  - 强制 UTF-8 模式（`PYTHONUTF8` / `-X utf8`），修复中文配置读写的 GBK/UTF-8 乱码；
  - 验证码字体改用 Windows 字体（微软雅黑），适配模型；
  - 点选验证码点击坐标按“截图/元素尺寸”缩放校准，避免点偏。
- **手机推送**
  - 抢到 / 出付款码时，通过 **Server酱** 推到微信（环境变量 `CGYY_NOTIFY_URL`）。
- **Windows 运行脚本**
  - `run_web.bat`（网页控制台 127.0.0.1:8765）、`run_daily.bat` / `run_daily_debug.bat`（终端可见），以及 Windows 计划任务支持。
- 其余流程（登录、验证码、付款等）沿用原项目。

## 非本人所做（原项目 ykeon46/cgyy 的内容，仅随仓库保留）
- 微信小程序端、Linux 部署脚本（systemd / xvfb）等——**均属原作者**，与我在 Windows 上的使用无关。

## 快速开始（Windows）
1. 安装依赖：`pip install -r requirements.txt`（验证码另见 `requirements-captcha.txt`）。
2. 放置验证码模型：`Text_select_captcha` 的两个 onnx 放到 `artifacts/Text_select_captcha/model/`。
3. 复制 `artifacts/web/config.example.yaml` → `artifacts/web/config.yaml`，填学号 / 密码 / 手机等。
4. 运行：双击 `run_web.bat`（网页控制台）或 `run_daily_debug.bat`（可见终端）。
5. 推送：设置环境变量 `CGYY_NOTIFY_URL`（Server酱 SendKey）即可微信通知。

## 定时任务（Windows 计划任务）
Windows 上没有 cron/systemd，**每日自动抢只能用「任务计划程序」实现**（替代原版 Linux 的 systemd/xvfb 方案）：
- 打开「任务计划程序」→ 新建任务 → 触发器「每天 06:00」→ 操作「启动程序」指向 `run_daily.bat`（“起始于/工作目录”设为项目目录）；
- 建议用 **python 的绝对路径**（Windows 上裸 `python` 可能命中应用商店 stub 导致空跑）；可勾选“唤醒计算机运行此任务”；
- 任务输出写到 `artifacts/daily/task_run.log`，可据此排查。

## 归属与声明
- 基于 [ykeon46/cgyy](https://github.com/ykeon46/cgyy)，保留原作者署名与其 LICENSE。
- 本项目仅供本人在校正常预约、学习交流；请遵守学校规定，勿用于违规抢票、倒卖或任何滥用。

## License
见 [LICENSE](LICENSE)。
