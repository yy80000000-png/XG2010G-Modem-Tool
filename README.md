# XG2010G Modem Tool

基于 Python、PySide6 与 Qt WebEngine 重写的路由器恢复工作台。项目将协议处理、备份校验、串口传输和桌面界面拆分为独立模块，并提供可生成单文件、无控制台 Windows EXE 的打包脚本。

> 本项目包含可能改变设备启动状态或系统内容的底层操作。请在了解设备状态、具备恢复手段且拥有合法授权的前提下使用。危险操作必须显式确认；设备状态不确定时，程序不会自动重试。

## 功能

- 恢复页与原厂页面识别、设备信息读取
- 七分区备份包清单、长度与 SHA-256 校验
- 从分区目录创建严格校验的备份包
- MTD / UBI 明确分区只读采集，拒绝整片 MTD 备份
- 串口 XMODEM-CRC 传输，支持 128 / 1024 字节块
- 原厂页面登录、VENDOR_CFG 上传和重启
- Wiro FIT 系统卷升级的安全门禁
- 私有 IPv4 地址白名单、长任务取消和危险操作确认
- 内嵌 HTML/CSS/JavaScript 工作台，Python 与网页异步桥接
- 单实例运行、界面防护、固定窗口尺寸与多分辨率图标




## 环境要求

- Windows 10 / 11
- Python 3.11 或更高版本
- 依赖：`PySide6`、`pyserial`、`Pillow`、`pyinstaller`

安装依赖：

```powershell
python -m pip install -r requirements.txt
```

直接运行源码版本：

```powershell
python main.py
```

进行界面截图检查：

[[exe-v7.2-smoke.png](https://github.com/yy80000000-png/XG2010G-Modem-Tool/blob/main/exe-v7.2-smoke.png?raw=true)](https://github.com/yy80000000-png/XG2010G-Modem-Tool/raw/main/exe-v7.2-smoke.png)

```powershell
python main.py --smoke-output dist/gui-smoke.png
```

## 构建独立 EXE

```powershell
python scripts\build_exe.py
```

产物：

```text
dist/XG2010G-Modem-Tool.exe
```

打包结果为单文件、GUI 子系统、无控制台程序，内置 Python、PySide6、Qt WebEngine、网页资源和图标。

重新生成图标：

```powershell
python scripts\build_icons.py
```

图标组包含 16、24、32、48、64、128、256、512 八档，ICO 使用 PNG 帧以保留透明抗锯齿边缘。

## 测试与校验

运行核心测试：

```powershell
$env:PYTHONPATH = "."
python -m unittest discover -s tests -v
```

校验打包程序：

```powershell
python scripts\verify_exe.py dist\XG2010G-Modem-Tool.exe
```

校验内容包括 PE 架构、GUI 子系统、无控制台设置、图标资源数量以及 16–512 各帧是否与源 `app.ico` 一致。

## 安全边界

- 仅允许私有 IPv4 或本机回环地址作为设备地址。
- 不开放 Raw NAND 整片写入。
- 拒绝空目标与整片 MTD 备份。
- 所有备份采集按精确长度与 `application/octet-stream` 类型校验。
- 串口传输校验预期 SHA-256，并处理 CRC、序号、ACK/NAK/CAN 与 EOT。
- 升级任务需要显式确认，超时或回执缺失时视为状态不确定。
- 网页非编辑区域禁用拖拽、文本选择和右键菜单；输入框保留正常文本操作。
- 单实例机制阻止同一用户重复运行或副本并发运行，但不能阻止他人复制 EXE 文件本身。

## 许可证

本项目使用 MIT License，详见 [LICENSE](LICENSE)。

许可证仅覆盖本项目代码。构建产物中包含的第三方依赖与 Qt/PySide6 组件仍受各自原始许可证约束；分发前请自行核对第三方许可要求。
