# PortManager

基于 **Rust + Tauri 2 + React** 的 Windows 端口监控与进程管理桌面工具。

当前主版本为 **v0.2.0**，核心实现位于 [`portmanager-rust/`](./portmanager-rust/)。仓库根目录中的 Python/PySide6 代码为早期版本，仅作历史参考。

## 下载

前往 [PortManager v0.2.0 Release](https://github.com/FeiJiZai/PortManager/releases/tag/v0.2.0) 下载 Windows 版本：

| 文件 | 用途 |
|---|---|
| `PortManager_0.2.0_x64-setup.exe` | NSIS 安装程序，推荐普通用户使用 |
| `PortManager_0.2.0_x64_en-US.msi` | MSI 安装包，适合标准化安装或企业部署 |
| `PortManager_0.2.0_x64-portable.exe` | 便携版，无需安装即可运行 |

> 查看或结束部分系统进程需要管理员权限。由于安装包暂未进行代码签名，Windows 可能显示安全提示。

## 核心功能

- 扫描 Windows TCP/UDP 端口，支持 IPv4 与 IPv6
- 查看端口关联的 PID、进程名称、本地地址、远程地址和连接状态
- 查看进程完整路径、命令行、CPU、内存及启动时间
- 结束端口占用进程，并保护系统关键进程
- 检测管理员权限，支持无 CMD 黑窗提权重启
- 支持手动刷新及可选自动刷新，自动刷新默认关闭
- 支持全文搜索、仅端口搜索、协议和状态过滤
- 支持点击表头排序、右键菜单和快捷键
- 支持拖动调整表格列宽及进程详情面板高度
- 减少刷新时工具栏和结果列表的视觉闪烁

## 技术栈

| 模块 | 技术 |
|---|---|
| 桌面壳 | Tauri 2 |
| 后端 | Rust、netstat2、sysinfo、Windows API |
| 前端 | React 18、Vite、HTML、JavaScript、原生 CSS |
| 安装包 | Tauri Bundler、WiX MSI、NSIS |

## 从源码运行

### 环境要求

- Windows 10/11 x64
- Node.js 18 或更高版本
- Rust stable（MSVC 工具链）
- Visual Studio Build Tools（使用“使用 C++ 的桌面开发”工作负载）
- Microsoft Edge WebView2 Runtime（Windows 10/11 通常已安装）

### 启动开发版

```bash
git clone https://github.com/FeiJiZai/PortManager.git
cd PortManager/portmanager-rust
npm install
npm run tauri:dev
```

### 生产构建

```bash
cd portmanager-rust
npm install
npm run tauri:build
```

构建产物位于：

```text
portmanager-rust/src-tauri/target/release/
├── portmanager.exe
└── bundle/
    ├── msi/
    └── nsis/
```

## 项目结构

```text
PortManager/
├── portmanager-rust/             # 当前 Rust + Tauri 主版本
│   ├── index.html                # Vite 页面入口
│   ├── package.json              # 前端依赖与构建脚本
│   ├── src/
│   │   ├── App.jsx               # 主界面与交互逻辑
│   │   ├── api.js                # Tauri command 调用封装
│   │   ├── main.jsx              # React 入口
│   │   └── styles.css            # 界面样式
│   └── src-tauri/
│       ├── Cargo.toml             # Rust 依赖与构建配置
│       ├── tauri.conf.json        # Tauri 应用与安装包配置
│       └── src/
│           ├── scanner.rs         # TCP/UDP 端口扫描
│           ├── process.rs         # 进程详情、结束进程与保护逻辑
│           ├── admin.rs           # 管理员检测与提权重启
│           └── lib.rs             # Tauri commands 注册
├── main.py                        # 旧 Python/PySide6 版本入口
├── scanner.py                     # 旧版扫描逻辑
├── port_model.py                  # 旧版 Qt 表格模型
└── utils.py                       # 旧版公共工具
```

Rust 子项目的详细开发说明见 [`portmanager-rust/README.md`](./portmanager-rust/README.md)。

## 版本说明

- **v0.2.0**：Rust + Tauri 2 + React 桌面版
- **v0.1.0**：Python + PySide6 MVP

## 许可证

MIT
