# OSS Browser

简体中文 · [English](README.en.md)

[下载与安装](#下载与安装) · [第一次使用](#第一次使用) · [主要功能](#主要功能) · [验证与限制](#验证与限制) · [开发与发布](#开发与发布)

OSS Browser 是一款面向 Windows x64 的 S3 兼容对象存储桌面客户端。连接存储服务后，你可以像浏览文件夹一样查看存储桶（Bucket）和对象，上传整个目录，并在窗口底部查看进度、取消任务或重试失败的任务。

## 下载与安装

[最新版本](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest) · [历史版本](https://github.com/AthenaKnovesp/OSS-Browser/releases)

| Windows x64 | 下载 | 使用方法 |
| --- | --- | --- |
| 安装版 | [安装 EXE](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest/download/OSS-Browser-windows-x64-setup.exe) | 运行安装程序，按向导安装到当前 Windows 用户。 |
| 免安装版 | [便携 ZIP](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest/download/OSS-Browser-windows-x64-portable.zip) | 解压后运行 `OSS Browser.exe`。 |
| 下载校验 | [SHA256SUMS.txt](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest/download/SHA256SUMS.txt) | 核对安装 EXE 或便携 ZIP 的 SHA-256。 |

两个版本均依赖系统已安装的 Microsoft Edge WebView2 Runtime。若系统缺少该运行时，请先自行安装。当前发布的可执行文件未进行代码签名。免安装版的配置和日志存放在当前 Windows 用户的应用数据目录。

### 第一次使用

1. 新建连接，填写存储服务提供的 Endpoint、Region、Access Key ID 和 Secret Access Key。按服务要求选择是否启用 Path-style 寻址。
2. 连接后选择存储桶，打开目录或通过搜索框查找对象。
3. 使用工具栏或右键菜单管理对象，在底部任务面板查看传输状态。

## 主要功能

### 连接与对象

- 保存多个连接，为每个连接配置 Endpoint、Region、Path-style 寻址和默认存储桶。保存到本地的凭据由当前 Windows 用户的 DPAPI 保护。
- 分页浏览对象，搜索对象、查看元数据，或生成有效期为 1 小时的预签名 URL。

### 文件与传输

- 上传文件或整个目录、下载对象、新建文件夹，以及复制、移动、重命名和删除。支持上传空目录及包含中文或特殊字符的对象键。
- 大文件支持分片上传和分段下载。任务面板显示进度、分片、耗时和错误，可取消任务或重试失败的任务。
- 遇到同名目标时，可以选择覆盖、跳过或自动重命名。

### 设置与诊断

- 可切换简体中文和英文，并调整下载目录、并发数、分片大小和重试次数。
- 可查看日志和诊断信息。应用以单实例运行。

## 验证与限制

| 范围 | 已验证的行为与限制 |
| --- | --- |
| SeaweedFS 4.54 | 已验证小文件及 101 MiB 文件的上传下载、特殊字符对象键、同名文件和目录的处理，以及下载完成后的文件提交。 |
| 空目录复制 | SeaweedFS 4.54 的 CopyObject 对新建空目录有限制。目录合并测试使用了预先创建的目标空目录。 |
| 其他 S3 兼容服务 | 首次连接时，建议先在测试存储桶中验证上传、下载、复制和删除。 |

发布构建的验证记录见 [Release 说明](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest)。

## 开发与发布

### 从源码运行

开发环境需要 Windows x64、Node.js 24 和 npm、Rust stable MSVC 工具链（最低 1.94.1）、Visual Studio C++ Build Tools、Windows SDK 和 WebView2 Runtime。

在仓库根目录运行以下命令。

```powershell
npm ci
npm run dev
```

首次启动会编译 Rust 后端。`npm run dev` 同时启动 Vite 和 Tauri 窗口，完整的 S3 操作需要通过桌面窗口执行。

前端使用 React 19、Ant Design 6、Zustand 5、TypeScript 6 和 Vite 8。桌面端使用 Tauri 2、Rust、Tokio 和 AWS SDK for Rust。

### 检查与测试

```powershell
npm run lint
npm run typecheck
npm run test
npm run check:rust
npm run test:rust
```

`npm run verify` 会执行上述检查和测试，然后构建发布程序。外部 S3 集成测试默认跳过，隔离测试环境的配置见 [AGENTS.md](AGENTS.md)。

依赖审计可运行以下命令。

```powershell
npm run audit
cargo install cargo-audit --locked
npm run audit:rust
```

### 构建与打包

打包前请关闭从构建输出目录启动的应用，避免 EXE 被占用。

| 命令 | 输出 |
| --- | --- |
| `npm run build` | 运行类型检查，生成 `src-tauri/target/release/oss-browser.exe`。 |
| `npm run package:dir` | 验证后生成 `release/win-unpacked/OSS Browser.exe`。 |
| `npm run package` | 验证后在 `release/` 下生成 NSIS 安装包。 |
| `npm run clean:build` | 清理 `dist/` 和 `release/`，保留 Rust 编译缓存。 |

生成免安装目录包后，可将 EXE 和许可证一起压缩。

```powershell
Compress-Archive -LiteralPath 'release/win-unpacked/OSS Browser.exe','LICENSE' `
  -DestinationPath 'release/OSS-Browser-windows-x64-portable.zip' -Force
```

发布新版本时，同步更新 `package.json`、`src-tauri/Cargo.toml` 和 `src-tauri/tauri.conf.json` 中的版本号。

### 项目结构

| 路径 | 内容 |
| --- | --- |
| [src/renderer/](src/renderer/) | React 界面、应用状态及 Tauri 通信适配 |
| [src/shared/](src/shared/) | 共享类型、命令、设置默认值及中英文词条 |
| [src-tauri/](src-tauri/) | Rust 后端、S3 操作、任务调度、配置及 Tauri 权限 |
| [scripts/](scripts/) | 打包与 Rust 依赖审计 |
| [tests/](tests/) | 前端与通信契约测试 |
| [build/](build/) | 应用图标资源 |

## 问题反馈

请在 [GitHub Issues](https://github.com/AthenaKnovesp/OSS-Browser/issues) 中附上应用版本、复现步骤和相关日志。提交前请移除凭据、预签名 URL 和业务敏感信息。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。使用、修改或分发时请保留版权和许可声明。第三方依赖遵循各自的许可证。
