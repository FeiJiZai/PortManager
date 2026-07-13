# PortManager

Windows 端口监控 GUI 工具 — 实时扫描系统端口占用，一键管理进程。

## 特性

- **实时扫描** — 2 秒自动刷新（可调 1s/2s/5s/手动），`psutil.net_connections('inet')` 覆盖 TCP/UDP + IPv4/IPv6
- **一键杀进程** — 右键菜单杀死占用端口的进程，含系统关键进程保护、二次确认、进程树支持
- **进程详情** — 双击查看进程名称、完整路径、命令行参数、CPU/内存占用、启动时间
- **异步全链路** — qasync 合并 Qt + asyncio 事件循环，`run_in_executor` 隔离阻塞操作，界面永不死锁
- **Diff 更新** — `QAbstractTableModel` 行级增删改，滚动位置/选中行/右键菜单不受刷新干扰
- **权限自适应** — 普通权限可查看端口，管理员权限才能杀进程；提供一键提权重启按钮
- **交互保护** — `RefreshGate` 在右键菜单/确认对话框展开期间自动暂停刷新

## 环境要求

- Python ≥ 3.13
- Windows 10/11

## 快速开始

```bash
# 创建虚拟环境
python -m venv .venv
.\.venv\Scripts\activate

# 安装依赖
pip install PySide6 qasync psutil

# 启动
python main.py
```

## 开发计划 (MVP 路线)

- [x] 实时端口扫描（含轮询 + 线程池）
- [x] 关联任务信息（PID + 进程名 + 详情面板）
- [x] 杀死进程（含系统保护 + 确认框）
- [x] 自动刷新开关/间隔
- [x] 搜索/过滤（端口/PID/协议）
- [x] 排序（Qt 原生）
- [ ] 打包成 exe（PyInstaller --windowed --onefile）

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

## 许可证

MIT
