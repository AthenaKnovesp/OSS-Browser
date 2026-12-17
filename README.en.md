# OSS Browser

[简体中文](README.md) · English

[Download and install](#download-and-install) · [First run](#first-run) · [Features](#features) · [Compatibility and testing](#compatibility-and-testing) · [Development and releases](#development-and-releases)

OSS Browser is a Windows x64 desktop client for S3-compatible object storage. Connect to your storage service to browse buckets and objects in a folder-style view, upload entire directories, and track, cancel, or retry transfers from the task panel.

## Download and install

[Latest release](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest) · [All releases](https://github.com/AthenaKnovesp/OSS-Browser/releases)

| Windows x64 | Download | How to run |
| --- | --- | --- |
| Installer | [Setup EXE](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest/download/OSS-Browser-windows-x64-setup.exe) | Run the installer and follow the prompts to install for the current Windows user. |
| Portable | [Portable ZIP](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest/download/OSS-Browser-windows-x64-portable.zip) | Extract the ZIP and run `OSS Browser.exe`. |
| Checksums | [SHA256SUMS.txt](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest/download/SHA256SUMS.txt) | Verify the SHA-256 checksum of the setup EXE or portable ZIP. |

Both editions require Microsoft Edge WebView2 Runtime. Install it separately if it is missing. The current release binaries are unsigned. The portable edition stores configuration and logs in the current Windows user's application data directory.

### First run

1. Create a connection and enter the endpoint, region, access key ID, and secret access key supplied by your storage provider. Enable path-style addressing if your provider requires it.
2. Connect, select a bucket, and open a folder or search for an object.
3. Use the toolbar or context menu to manage objects. Follow transfers in the task panel at the bottom of the window.

## Features

### Connections and objects

- Save multiple connections, each with its own endpoint, region, path-style addressing, and default bucket. Windows DPAPI protects saved credentials under the current user's account.
- Browse paginated object listings, search for objects, view metadata, or create presigned URLs that expire after one hour.

### Files and transfers

- Upload files or entire folders, download objects, create folders, and copy, move, rename, or delete objects. Uploads support empty folders. Object keys can include Chinese or other special characters.
- Large files use multipart uploads and ranged downloads. The task panel shows progress, parts, elapsed time, and errors. You can cancel a task or retry a failed one.
- If a destination already exists, choose to overwrite, skip, or rename automatically.

### Settings and diagnostics

- Switch between Simplified Chinese and English, and set the download folder, concurrency, part size, and retry count.
- View logs and diagnostic information. The app runs as a single instance.

## Compatibility and testing

| Area | Verified behavior and limitations |
| --- | --- |
| SeaweedFS 4.54 | Testing covered uploads and downloads of small files and a 101 MiB file, object keys with special characters, same-name file and folder handling, and finalizing downloads. |
| Empty folder copies | SeaweedFS 4.54 has a CopyObject limitation involving newly created empty folders. The folder merge test used a destination folder created in advance. |
| Other S3-compatible services | When connecting for the first time, try uploads, downloads, copies, and deletions in a test bucket. |

The [release notes](https://github.com/AthenaKnovesp/OSS-Browser/releases/latest) summarize the checks run for the release build.

## Development and releases

### Run from source

You need Windows x64, Node.js 24 and npm, the stable Rust MSVC toolchain (1.94.1 or later), Visual Studio C++ Build Tools, the Windows SDK, and WebView2 Runtime.

Run these commands from the repository root.

```powershell
npm ci
npm run dev
```

The first run compiles the Rust backend. `npm run dev` starts Vite and the Tauri window. Run S3 operations from the desktop window.

The frontend uses React 19, Ant Design 6, Zustand 5, TypeScript 6, and Vite 8. The desktop backend uses Tauri 2, Rust, Tokio, and the AWS SDK for Rust.

### Checks and tests

```powershell
npm run lint
npm run typecheck
npm run test
npm run check:rust
npm run test:rust
```

`npm run verify` runs these checks and tests, then builds the release executable. External S3 integration tests are skipped by default. See [AGENTS.md](AGENTS.md) for the isolated test setup.

Run the following commands to audit dependencies.

```powershell
npm run audit
cargo install cargo-audit --locked
npm run audit:rust
```

### Build and package

Close any app instance launched from the build output before packaging so the EXE is available to the build tools.

| Command | Output |
| --- | --- |
| `npm run build` | Runs type checking and creates `src-tauri/target/release/oss-browser.exe`. |
| `npm run package:dir` | Runs verification and creates `release/win-unpacked/OSS Browser.exe`. |
| `npm run package` | Runs verification and creates the NSIS installer under `release/`. |
| `npm run clean:build` | Clears `dist/` and `release/` and keeps the Rust build cache. |

To create a portable ZIP, first build the portable directory package, then archive the EXE and license together.

```powershell
Compress-Archive -LiteralPath 'release/win-unpacked/OSS Browser.exe','LICENSE' `
  -DestinationPath 'release/OSS-Browser-windows-x64-portable.zip' -Force
```

When publishing a release, update the version in `package.json`, `src-tauri/Cargo.toml`, and `src-tauri/tauri.conf.json` together.

### Repository layout

| Path | Contents |
| --- | --- |
| [src/renderer/](src/renderer/) | React interface, application state, and Tauri bridge |
| [src/shared/](src/shared/) | Shared types, commands, default settings, and translations |
| [src-tauri/](src-tauri/) | Rust backend, S3 operations, task scheduling, configuration, and Tauri permissions |
| [scripts/](scripts/) | Packaging and Rust dependency audits |
| [tests/](tests/) | Frontend and bridge contract tests |
| [build/](build/) | Application icons |

## Reporting issues

Include your app version, steps to reproduce the issue, and relevant logs in [GitHub Issues](https://github.com/AthenaKnovesp/OSS-Browser/issues). Remove credentials, presigned URLs, and sensitive business data before posting.

## License

OSS Browser is licensed under the [MIT License](LICENSE). Keep the copyright and license notices when using, modifying, or distributing the project. Third-party dependencies are governed by their own licenses.
