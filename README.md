# RustLogin v0.0.2 — Native Antidetect Browser & Automation Suite

**RustLogin** là bộ ứng dụng Desktop đa nền tảng (**Windows**, **macOS Apple Silicon**, **macOS Intel**, **Linux**) được viết hoàn toàn bằng **Rust** (`tokio` + `axum` + `rusqlite` WAL + `tokio-tungstenite` CDP gốc) kết hợp **Tauri v2** và **Vue 3 + VueFlow**.

Mục tiêu thiết kế: hiệu năng cao, tiêu thụ RAM tối thiểu, tự động hóa trình duyệt qua **Chrome DevTools Protocol (CDP)** gốc không qua lớp Electron renderer, hỗ trợ đầy đủ **102 Workflow Blocks**, **Browser Synchronizer**, **Visual Element Picker**, **Local REST API v1 & v2**, và cơ chế **Auto-Update qua GitHub Releases** có kiểm tra **SHA-256**.

---

## Nền tảng hỗ trợ

| Nền tảng | Kiến trúc | Target Rust / Tauri | Định dạng cài đặt | Key Auto-Update (`latest.json`) |
| :--- | :--- | :--- | :--- | :--- |
| **Windows** | x64 | `x86_64-pc-windows-msvc` | `.exe` (NSIS) / `.msi` | `windows-x86_64` |
| **Windows** | ARM64 (Snapdragon / Parallels) | `aarch64-pc-windows-msvc` | `.exe` (NSIS) / `.msi` | `windows-aarch64` |
| **macOS** | Apple Silicon (M1–M4) | `aarch64-apple-darwin` | `.dmg` / `.app.tar.gz` | `darwin-aarch64` |
| **macOS** | Intel | `x86_64-apple-darwin` | `.dmg` / `.app.tar.gz` | `darwin-x86_64` |
| **Linux** | x64 | `x86_64-unknown-linux-gnu` | `.AppImage` / `.deb` | `linux-x86_64` |

---

## Tính năng cốt lõi

1. **Quản lý Hồ sơ & Antidetect Fingerprint Engine**:
   - Tạo và cách ly từng Profile trình duyệt (`Data.mins` + `key.txt` + User Data Dir riêng biệt), giữ nguyên Cookie & Session đăng nhập.
   - Hỗ trợ Proxy `HTTP / HTTPS / SOCKS4 / SOCKS5` có user/pass (`--mins-proxy-auth`), gắn tài khoản (`Resources`: `Username|Password|2Fa|Email|...`) và tự sinh mã **TOTP 2FA** (`generate-2fa`) khi chạy automation.
   - Sắp xếp cửa sổ tự động theo **Grid Layout** (`SPI_GETWORKAREA` trên Windows, `Finder` desktop bounds trên macOS, `xrandr` trên Linux) và giới hạn số luồng mở đồng thời (`maxConcurrentProfiles`).

2. **Visual Workflow Studio (102 Blocks) & Native CDP Engine**:
   - Kéo thả trực quan trên **VueFlow** (`Light/Dark` canvas), hỗ trợ **Visual Element Picker** (chọn phần tử trực tiếp trên trình duyệt đang chạy) và **Verify Selector** (test CSS/XPath trước khi chạy).
   - Thực thi qua WebSocket CDP gốc (`src/cdp.rs`), hỗ trợ multi-edge routing, điều kiện nhánh (`conditions`), vòng lặp (`while-loop`, `loop-data`, `loop-elements`), **JavaScript Sandbox** (`SetVariable`, `GetVariable`, `RefData`, `InsertData`, `DeleteData`, `ResetTimeout`, `Fetch`), HTTP Webhook, Excel/CSV/Google Sheets/Google Drive v3, OCR, Telegram, Hotmail/IMAP.
   - Xuất/nhập kịch bản định dạng **`.rustlogin`** (hỗ trợ mã hóa bảo vệ AES), đồng thời hỗ trợ nhập ngược từ **`.json`** và **`.gemlogin`**.

3. **Browser Synchronizer & Batch Actions**:
   - Đồng bộ thao tác chuột, cuộn trang, bàn phím từ cửa sổ **Master** sang nhiều **Slave**:
     - **Windows**: Win32 Low-Level Hooks (`WH_MOUSE_LL` / `WH_KEYBOARD_LL`) + `PostMessageW` tới `Chrome_RenderWidgetHostHWND` & `Chrome_WidgetWin_1`.
     - **macOS (Intel & Apple Silicon)**: `CoreGraphics` `CGEventTapCreate` + `CGEventPostToPid` (kiểm tra quyền Accessibility `AXIsProcessTrusted()`).
     - **Linux**: X11 `xdotool` (Wayland chặn input xuyên cửa sổ; khuyến nghị dùng **Batch Actions CDP** hoạt động đồng nhất trên cả X11 lẫn Wayland).

4. **Local REST API (v1 & v2) & Headless Mode (`--standalone`)**:
   - Lắng nghe mặc định tại `http://127.0.0.1:1010` (tự fallback sang `2010` nếu bận), tương thích gọi từ Python/Node/Go/curl.
   - Chạy không cần giao diện bằng `--standalone --no-gui` để làm automation node trên VPS/server.

5. **Auto-Update qua GitHub Releases**:
   - Tự động kiểm tra `latest.json` từ GitHub Releases, đối chiếu semver, tải bộ cài đúng OS/kiến trúc, xác thực **SHA-256** trước khi mở trình cài đặt.

---

## Hướng dẫn cài đặt

### Cách 1: Cài đặt từ GitHub Releases (Khuyên dùng)

Tải gói cài đặt tương ứng với máy từ trang **Releases** công khai: [`https://github.com/vuisme/RustLogin-Releases/releases`](https://github.com/vuisme/RustLogin-Releases/releases)

- **Windows (x64 & ARM64)**:
  - Máy x64 tải `RustLogin_0.0.2_x64-setup.exe` (hoặc `.msi`).
  - Máy Windows ARM64 (Snapdragon X, Surface ARM, Parallels) tải bản `arm64-setup.exe` (native) hoặc chạy trực tiếp bản x64 qua Prism emulation.
- **macOS (Apple Silicon `M1+` & Intel `x86_64`)**:
  - Chọn đúng bản: `darwin-aarch64_*.dmg` cho Apple Silicon hoặc `darwin-x86_64_*.dmg` cho Intel.
  - Kéo **RustLogin.app** vào thư mục **Applications**.
  - Nếu macOS báo ứng dụng chưa ký Apple Developer (Gatekeeper), mở Terminal chạy:
    ```bash
    xattr -cr /Applications/RustLogin.app
    ```
  - Để dùng **Synchronizer** trên macOS, cấp quyền tại: `System Settings -> Privacy & Security -> Accessibility -> RustLogin`.
- **Linux (x64)**:
  - **Ubuntu / Debian (`.deb`)**:
    ```bash
    sudo dpkg -i rustlogin_*.deb
    sudo apt-get install -f
    ```
  - **AppImage (mọi distro)**:
    ```bash
    chmod +x rustlogin_*.AppImage
    ./rustlogin_*.AppImage
    ```
  - *(Tùy chọn)* Gói tiện ích bổ trợ trên Linux: `sudo apt install xdotool wl-clipboard xclip tesseract-ocr`.

### Cách 2: Build từ mã nguồn (From Source)

**Yêu cầu hệ thống:**
- **Rust** (`stable` toolchain + `cargo`)
- **Node.js** `20+` & `npm`
- **Linux (Ubuntu/Debian)** cần thêm các thư viện Tauri v2:
  ```bash
  sudo apt-get update
  sudo apt-get install -y libwebkit2gtk-4.1-dev build-essential curl wget file \
    libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev libgtk-3-dev patchelf
  ```

**Các bước build:**
```bash
# 1. Build giao diện Vue 3 -> frontend/dist
cd frontend
npm ci
npm run build
cd ..

# 2. Chạy unit tests Rust (18 tests)
cargo test

# 3. Build binary release hoặc đóng gói bộ cài Tauri v2 (.exe/.dmg/.AppImage/.deb)
cargo build --release
npx --yes @tauri-apps/cli@2 build
```

---

## Hướng dẫn sử dụng sơ bộ

1. **Chuẩn bị nhân trình duyệt (Browser Core)**:
   - Mở **Cài Đặt -> Quản lý & Tải Nhân Trình Duyệt Chromium (Antidetect Cores)** để tải nhân Chromium, hoặc cài sẵn Google Chrome / Microsoft Edge / Chromium trên máy để RustLogin tự nhận diện fallback.
2. **Tạo & chạy Hồ sơ (Profiles)**:
   - Vào **Hồ Sơ (Profiles) -> + Tạo Hồ Sơ**, chọn nhân Chromium, gắn Proxy (nếu cần), thêm tài khoản (`Resources`) và bấm **Mở (Start)**.
   - Trong **Cài Đặt**, có thể chỉnh **Giới hạn mở đồng thời (`maxConcurrentProfiles`)** và bật **Tự động xếp lưới cửa sổ**.
3. **Tạo & chạy Workflow (`.rustlogin`)**:
   - Vào **Quy Trình (Workflows) -> Tạo mới** hoặc **Nhập Workflow (`.rustlogin` / `.json` / `.gemlogin`)**.
   - Trong **Workflow Studio**, dùng nút **Chọn phần tử trên trình duyệt (Pick Element)** để click lấy CSS/XPath trực tiếp từ tab đang mở, dùng **Kiểm tra Selector** để verify, rồi lưu hoặc **Xuất `.rustlogin`** (có tùy chọn mã hóa AES).
   - Bấm **Chạy thử & Logs** hoặc gán Workflow chạy hàng loạt trên nhiều Profile.
4. **Đồng bộ nhiều cửa sổ (Synchronizer)**:
   - Mở các Profile cần thao tác -> vào tab **Đồng Bộ (Synchronizer)** -> chọn 1 **Master** + nhiều **Slave** -> bật **Bắt đầu Đồng bộ** (hoặc dùng **Batch Actions CDP** để mở URL / click / gõ text đồng loạt qua CDP).
5. **Chạy chế độ CLI / Headless API Server**:
   ```bash
   # Mở Desktop GUI + Local API cổng 1010
   rustlogin --port 1010

   # Chạy Headless API Server (không mở cửa sổ UI) với thư mục dữ liệu riêng
   rustlogin --standalone --no-gui --port 1010 --data-dir ./data
   ```
   **Ví dụ gọi Local API:**
   ```bash
   # Mở Profile ID 1
   curl -s http://127.0.0.1:1010/api/v2/profiles/start/1

   # Đóng Profile ID 1
   curl -s http://127.0.0.1:1010/api/v2/profiles/close/1

   # Chạy Workflow ID 5 trên Profile ID 1
   curl -s -X POST http://127.0.0.1:1010/api/rustlogin/workflows/5/run \
     -H "Content-Type: application/json" \
     -d '{"profileIds":[1]}'
   ```

---

## Cách thức vận hành & Kiến trúc hệ thống

```mermaid
flowchart LR
    UI["Tauri v2 Desktop UI (Vue 3 + VueFlow)"] -->|HTTP/WS 127.0.0.1:1010| API["Axum Local API Server (v1, v2, /api/rustlogin)"]
    CLI["External Tools / curl / Scripts"] -->|HTTP REST| API
    API --> DB["SQLite WAL (db.db, log.db, desktop_ext.db)"]
    API --> BM["BrowserManager (Process, Proxy Auth, Data.mins, Grid Layout)"]
    API --> WE["WorkflowEngine (102 Blocks, JS Sandbox, Retry/Fallback)"]
    API --> SYNC["Synchronizer (Win32 Hook / macOS CGEventTap / CDP Batch)"]
    BM -->|Launch + DevTools Port| CHROME["Chromium / Antidetect Core"]
    WE -->|WebSocket CDP| CHROME
    SYNC -->|Input / CDP| CHROME
```

### Quy tắc lưu trữ dữ liệu (`data_dir`) theo hệ điều hành
Khi không truyền `--data-dir`, `resolve_default_data_dir()` (`src/platform.rs`) chọn theo thứ tự:
1. `./data` trong thư mục hiện tại (nếu tồn tại).
2. `<thư mục chứa binary>/data` (chế độ portable, nếu tồn tại).
3. Thư mục dữ liệu chuẩn của từng hệ điều hành:
   - **Windows**: `%APPDATA%\RustLogin\data`
   - **macOS**: `~/Library/Application Support/RustLogin/data`
   - **Linux**: `$XDG_DATA_HOME/rustlogin/data` (hoặc `~/.local/share/rustlogin/data`)

Bên trong `data_dir` gồm: `db.db` (hồ sơ, workflows, nhóm, tài khoản), `log.db` (lịch sử thực thi), `desktop_ext.db` (cài đặt app, lịch trình, biến toàn cục, cấu hình auto-update), `browser/` (nhân Chromium đã tải), và `profiles/` (User Data Dir).

---

## Cơ chế Auto-Update qua GitHub Releases

RustLogin tích hợp sẵn kênh cập nhật kéo trực tiếp từ **GitHub Releases** thông qua file manifest `latest.json` và kiểm tra toàn vẹn bằng **SHA-256**.

### 1. Luồng CI/CD tự động build & phát hành (`.github/workflows/release.yml`)
Mỗi khi push tag dạng `v*` (ví dụ `v0.0.2`) hoặc chạy `workflow_dispatch`:
1. GitHub Actions build song song **5 targets**:
   - `windows-latest` -> `x86_64-pc-windows-msvc` (`.exe` / `.msi`)
   - `windows-latest` (ARM64) -> `aarch64-pc-windows-msvc` (`.exe` / `.msi`)
   - `macos-latest` -> `aarch64-apple-darwin` (`.dmg` / `.tar.gz`)
   - `macos-latest` -> `x86_64-apple-darwin` (`.dmg` / `.tar.gz`)
   - `ubuntu-22.04` -> `x86_64-unknown-linux-gnu` (`.AppImage` / `.deb`)
2. Job `publish-release` gom toàn bộ installer, tính mã băm **SHA-256** cho từng nền tảng và tự sinh file **`latest.json`** theo cấu trúc:
   ```json
   {
     "version": "0.0.2",
     "tag": "v0.0.2",
     "notes": "RustLogin v0.0.2 — Windows (x64/ARM64), macOS (Apple Silicon & Intel), and Linux release.",
     "pub_date": "2026-11-30T00:00:00+00:00",
     "platforms": {
       "windows-x86_64": {
         "url": "https://github.com/vuisme/RustLogin-Releases/releases/download/v0.0.2/RustLogin_0.0.2_x64-setup.exe",
         "sha256": "<sha256-hex>",
         "fileName": "RustLogin_0.0.2_x64-setup.exe"
       },
       "windows-aarch64": { "url": "...", "sha256": "...", "fileName": "..." },
       "darwin-aarch64": { "url": "...", "sha256": "...", "fileName": "..." },
       "darwin-x86_64": { "url": "...", "sha256": "...", "fileName": "..." },
       "linux-x86_64": { "url": "...", "sha256": "...", "fileName": "..." }
     }
   }
   ```
3. Publish GitHub Release đính kèm toàn bộ installer + `latest.json`, sau đó tự động mirror sang repo công khai [`vuisme/RustLogin-Releases`](https://github.com/vuisme/RustLogin-Releases).

### 2. Luồng kéo update trong ứng dụng (`src/api.rs`)
1. Trong **Cài Đặt -> Cập Nhật Ứng Dụng (Auto-Update)**, mặc định trỏ tới `https://github.com/vuisme/RustLogin-Releases` (hoặc URL trực tiếp tới `latest.json`, lưu qua `POST /api/rustlogin/update/config`).
2. Khi bấm **Kiểm tra cập nhật** (`POST /api/rustlogin/update/check`), RustLogin tự tải `<repo>/releases/latest/download/latest.json`, so sánh `parse_semver_tuple(latest) > parse_semver_tuple(currentVersion)` và lấy đúng block cho `current_update_target()` (`windows-x86_64`, `darwin-aarch64`, `darwin-x86_64`, `linux-x86_64`).
3. Khi bấm **Tải & Cài đặt** (`POST /api/rustlogin/update/install`), app tải bộ cài về thư mục tạm, đối chiếu **SHA-256** với `latest.json` (từ chối nếu sai hash), rồi tự mở bộ cài đặt phù hợp OS (`msiexec`/`.exe` trên Windows, `open` `.dmg` trên macOS, `chmod +x` + `xdg-open` trên Linux).

### 3. Quy trình phát hành phiên bản mới (Dành cho Maintainer)
```bash
# 1. Nâng version đồng bộ tại 3 file:
#    - Cargo.toml (version = "0.0.2")
#    - tauri.conf.json ("version": "0.0.2")
#    - frontend/package.json ("version": "0.0.2")

# 2. Commit và push tag để kích hoạt GitHub Actions Release
git add .
git commit -m "chore: release v0.0.2"
git tag v0.0.2
git push origin main --tags
```

---

## Lịch sử phiên bản (Changelog)

### `v0.0.2` (2026-11-30)
- **Fix đường dẫn Portable (`./data`)**: Chuyển `--user-data-dir`, `--rust-fp-config`, `--disable-extensions-except` và `--load-extension` sang đường dẫn tuyệt đối (`abs_path_str`) trong `src/browser_manager.rs`, khắc phục lỗi mở trình duyệt / lỗi nạp extension proxy `user:pass` khi chạy chế độ portable `./data` trên Windows/macOS/Linux.
- **Nhân Antidetect RustChromium `159.0.8154.34`**: Đóng gói bản runtime gọn nhẹ (~214 MB) với Tier-1 C++ fingerprint patches (`0001-rust-fp-tier1.patch`) và phát hành qua kênh công khai `chromium-159`.
- **Quản lý nhân & Migration độc lập**: Tách RustLogin độc lập khỏi GemLogin (hỏi xác nhận ở lần chạy đầu tiên nếu phát hiện dữ liệu GemLogin), thêm bộ chọn nhân Chromium tối giản (`+`) trong Settings.
- **Tự động mirror Release công khai**: Workflow `.github/workflows/release.yml` tự động đồng bộ bộ cài + `latest.json` sang `vuisme/RustLogin-Releases`.

### `v0.0.1` (2026-11-29)
- Phát hành bản đầu tiên (Windows x64/ARM64, macOS Apple Silicon/Intel, Linux x64).
- Hỗ trợ Visual Workflow Studio (102 blocks), Native CDP Engine, Browser Synchronizer, Local REST API v1/v2, Headless CLI `--standalone`, và Auto-Update SHA-256.
