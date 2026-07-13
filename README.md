# PortManager

Windows 端口监控 GUI 工具 — 实时扫描系统端口占用，一键管理进程。

## 特性

- **实时扫描** — 2 秒自动刷新（可调 1s/2s/5s/手动），`psutil.net_connections('inet')` 覆盖 TCP/UDP + IPv4/IPv6
- **一键杀进程** — 右键菜单杀死占用端口的进程，含系统关键进程保护、二次确认
- **进程详情** — 双击查看进程名称、完整路径、命令行参数、CPU/内存占用、启动时间
- **异步全链路** — qasync 合并 Qt + asyncio 事件循环，`run_in_executor` 隔离阻塞操作，界面永不死锁
- **Diff 更新** — `QAbstractTableModel` 行级增删改，滚动位置/选中行/右键菜单不受刷新干扰
- **排序** — 点击表头按端口/协议/状态/PID/进程名/本地地址/远程地址排序
- **搜索过滤** — 按端口号/PID/协议/状态过滤
- **权限自适应** — 普通权限可查看端口，管理员权限才能杀进程；提供一键提权重启按钮（使用 `pythonw.exe` 无 CMD 黑窗）
- **交互保护** — `RefreshGate` 在右键菜单/确认对话框展开期间自动暂停刷新
- **定制图标** — 深蓝端口插头风格，7 档分辨率 .ico

## 环境要求

- Python ≥ 3.13
- Windows 10/11
- 管理员权限（仅杀进程时需要）

## 快速开始

### 方式一：直接下载 exe（推荐）

从 [Releases](https://github.com/FeiJiZai/PortManager/releases) 下载 `PortManager.exe`，双击运行，免安装。

### 方式二：源码运行

```bash
git clone https://github.com/FeiJiZai/PortManager.git
cd PortManager
python -m venv .venv
.\.venv\Scripts\activate
pip install PySide6 qasync psutil
python main.py
```

### 方式三：自行打包

```bash
pip install pyinstaller
python -m PyInstaller PortManager.spec
# 产物在 dist/PortManager.exe
```

## 项目结构

```
PortManager/
├── main.py              # 入口 + MainWindow UI
├── scanner.py           # PortScanner 异步端口扫描与进程管理
├── port_model.py        # PortTableModel (QAbstractTableModel) + diff 刷新
├── utils.py             # RefreshGate / 管理员检测 / 提权重启 / 安全任务创建
├── pyproject.toml       # 项目配置与依赖
├── PortManager.spec     # PyInstaller 打包配置（可复现构建）
├── assets/
│   ├── icon.svg         # 矢量原稿
│   ├── icon.png         # 256×256 窗口图标
│   ├── icon.ico         # 7 档分辨率 Windows 图标
│   └── generate_ico.py  # 图标生成脚本
└── dist/
    └── PortManager.exe  # 单文件免安装（40MB）
```

## 架构

```
User
  │
  ▼
PySide6 GUI Thread  ←── UI 渲染，永不阻塞
  │
qasync (合并 Qt + asyncio)
  │
Async Worker Thread   ←── ThreadPoolExecutor
  │
  ├── scan_executor  (max_workers=1)  ← 端口扫描，跳忙互斥
  └── detail_executor (max_workers=2) ← 进程详情 + Kill 操作
```

## MVP 完成度

- [x] 实时端口扫描（含轮询 + 线程池 + 跳忙互斥）
- [x] 关联任务信息（PID + 进程名 + 双击详情面板）
- [x] 杀死进程（含系统保护 + 确认框 + 进程名/路径白名单）
- [x] 自动刷新开关/间隔（1s/2s/5s/10s）
- [x] 搜索/过滤（端口/PID/协议/状态）
- [x] 排序（点击表头，7 列全支持）
- [x] 右键上下文菜单 + F5 快捷键
- [x] 管理员提权重启（pythonw.exe 无 CMD 黑窗）
- [x] 打包 exe（PyInstaller --windowed --onefile + UPX 压缩）
- [x] 定制图标
- [x] 异常安全退出（cancel 全部 task + shutdown 线程池 + 日志落盘）

## 已知局限

| 事项 | 说明 |
|------|------|
| 搜索即时过滤 | 搜索/过滤条件在下一轮扫描时生效，非即时过滤当前内存数据 |
| 进程树杀死 | 底层 API 已支持，UI 未添加"结束进程树"复选框 |
| QThread 退出警告 | qasync 内部线程管理问题，关闭窗口时偶尔出现，不影响功能 |

## 许可证

MIT
