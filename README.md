<div align="center">

# RustLogin

### Trình duyệt Antidetect & Bộ tự động hóa Native — viết 100% bằng Rust

**Quản lý hàng trăm hồ sơ trình duyệt độc lập, chống phát hiện vân tay, tự động hóa bằng workflow kéo-thả, đồng bộ nhiều cửa sổ — nhẹ, nhanh, chạy đa nền tảng.**

[![Tải về](https://img.shields.io/badge/⬇_Tải_về-Releases-2563eb?style=for-the-badge)](https://github.com/vuisme/RustLogin-Releases/releases/latest)
&nbsp;
![Windows](https://img.shields.io/badge/Windows-x64_|_ARM64-0078D6?style=flat-square&logo=windows)
![macOS](https://img.shields.io/badge/macOS-Apple_Silicon_|_Intel-000000?style=flat-square&logo=apple)
![Linux](https://img.shields.io/badge/Linux-x64-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

---

## Video giới thiệu

<p align="center">
  <a href="docs/media/rustlogin-demo.mp4?raw=true"><img src="docs/media/rustlogin-demo.gif" width="270" alt="RustLogin demo"></a>
  <br>
  <sub>Bấm vào ảnh để tải video MP4 có âm thanh (42 giây, 4 MB).</sub>
</p>

---

## RustLogin là gì?

**RustLogin** là ứng dụng Desktop giúp bạn tạo và vận hành **nhiều hồ sơ trình duyệt hoàn toàn tách biệt** trên cùng một máy: mỗi hồ sơ có cookie, phiên đăng nhập, proxy và **vân tay (fingerprint) riêng biệt** như một thiết bị độc lập — phù hợp để quản lý nhiều tài khoản mạng xã hội, MMO, thương mại điện tử, tiếp thị liên kết và mọi công việc cần chạy song song nhiều danh tính mà không bị liên kết với nhau.

Khác với các công cụ dựng trên Electron, RustLogin được viết **hoàn toàn bằng Rust** và điều khiển trình duyệt trực tiếp qua **Chrome DevTools Protocol (CDP) gốc**, nên **nhẹ RAM, khởi động nhanh và mở được nhiều hồ sơ cùng lúc** hơn đáng kể.

---

## Vì sao chọn RustLogin?

| | |
| :-- | :-- |
| ⚡ **Hiệu năng Native** | Lõi Rust (`tokio` + `axum`), không gánh nặng Electron. Tiêu thụ RAM thấp, mở được nhiều hồ sơ song song. |
| 🛡️ **Chống phát hiện thật sự** | Nhân Chromium antidetect riêng (RustChromium) vá fingerprint ở tầng C++ — không phải "ghi đè bằng JavaScript" dễ bị lật tẩy. |
| 🧩 **Tương thích GemLogin** | Nhập thẳng hồ sơ, workflow (`.gemlogin`) và dùng được nhân Chromium của GemLogin. Chuyển qua RustLogin không mất dữ liệu. |
| 🤖 **Tự động hóa không cần code** | Workflow Studio kéo-thả với 102 khối (block), chọn phần tử trực quan ngay trên trình duyệt. |
| 🖥️ **Đa nền tảng** | Một sản phẩm cho Windows (x64 & ARM64), macOS (Apple Silicon & Intel) và Linux. |
| 🔌 **Mở cho tích hợp** | Local REST API + chế độ headless để chạy trên VPS, và MCP Server để AI CLI điều khiển trực tiếp. |
| 🔄 **Tự cập nhật an toàn** | Cập nhật trong app qua GitHub Releases, xác thực **SHA-256** trước khi cài. |

---

## Giao diện

<sub>Ảnh chụp thực tế từ ứng dụng (v0.1.1). Tên hồ sơ, proxy, tài khoản và các thông tin cá nhân đã được làm mờ.</sub>

<table>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/profiles.png"><img src="docs/screenshots/profiles.png" alt="Quản lý hàng trăm hồ sơ: lọc nhóm, trạng thái, nhân Chromium"></a><br><sub>Quản lý hàng trăm hồ sơ: lọc nhóm, trạng thái, nhân Chromium</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/create-profile.png"><img src="docs/screenshots/create-profile.png" alt="Tạo hồ sơ với vân tay chống phát hiện và xem trước"></a><br><sub>Tạo hồ sơ với vân tay chống phát hiện và xem trước</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/workflow-editor.png"><img src="docs/screenshots/workflow-editor.png" alt="Workflow Studio: kéo-thả khối, chỉnh thuộc tính từng khối"></a><br><sub>Workflow Studio: kéo-thả khối, chỉnh thuộc tính từng khối</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/workflows.png"><img src="docs/screenshots/workflows.png" alt="Thư viện quy trình: chạy, sửa, xuất, mã hoá"></a><br><sub>Thư viện quy trình: chạy, sửa, xuất, mã hoá</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/proxies.png"><img src="docs/screenshots/proxies.png" alt="Kho proxy: nhập hàng loạt, check live, proxy xoay, IPv6"></a><br><sub>Kho proxy: nhập hàng loạt, check live, proxy xoay, IPv6</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/store.png"><img src="docs/screenshots/store.png" alt="Cửa hàng kịch bản mẫu, cài bằng một cú nhấp"></a><br><sub>Cửa hàng kịch bản mẫu, cài bằng một cú nhấp</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/settings-core.png"><img src="docs/screenshots/settings-core.png" alt="Quản lý nhân Chromium, tải lại nhân trong một nút"></a><br><sub>Quản lý nhân Chromium, tải lại nhân trong một nút</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/api-docs.png"><img src="docs/screenshots/api-docs.png" alt="Local API v1 kèm playground thử trực tiếp"></a><br><sub>Local API v1 kèm playground thử trực tiếp</sub></td>
</tr>
</table>

---

## Nền tảng hỗ trợ

| Nền tảng | Kiến trúc | Định dạng cài đặt |
| :--- | :--- | :--- |
| **Windows** | x64 | `.exe` (NSIS) / `.msi` |
| **Windows** | ARM64 (Snapdragon X, Surface ARM, Parallels) | `.exe` (NSIS) / `.msi` |
| **macOS** | Apple Silicon (M1–M4) | `.dmg` |
| **macOS** | Intel | `.dmg` |
| **Linux** | x64 | `.AppImage` / `.deb` |

---

## Tính năng chi tiết

### 1. Quản lý hồ sơ & chống phát hiện vân tay
- Mỗi hồ sơ là một trình duyệt **độc lập hoàn toàn**: User Data Dir riêng, giữ nguyên cookie và phiên đăng nhập giữa các lần mở.
- Hỗ trợ proxy **HTTP / HTTPS / SOCKS4 / SOCKS5 có user/pass**, tự xác thực proxy không cần nhập tay, kiểm tra 50 proxy song song.
- Gắn tài khoản cho hồ sơ (username, password, email, 2FA...) và **tự sinh mã TOTP 2FA** khi chạy automation.
- **Vân tay nhất quán & giống thật**: User-Agent, GPU/CPU/RAM, độ phân giải, timezone, ngôn ngữ, WebGL/WebGPU, font, pin, mạng, WebRTC... đều khớp nhau và theo IP thoát của proxy, tránh cảnh báo "cấu hình không đồng nhất".
- Tự sắp xếp cửa sổ theo lưới (Grid) và giới hạn số hồ sơ mở đồng thời.

### 2. Nhân Chromium Antidetect (RustChromium)
- Nhân Chromium được **vá chống phát hiện ở tầng C++** thay vì chèn script — khó bị website lật tẩy hơn hẳn.
- Canvas: mỗi hồ sơ vẽ chữ với gamma/độ tương phản riêng (không chèn nhiễu pixel thô). Audio nhiễu nhẹ ngay tại nguồn tín hiệu.
- TLS/JA4 giống hệt Chrome tiêu chuẩn; che dấu vết điều khiển tự động (CDP).
- Dùng được cả nhân RustChromium lẫn nhân Chromium của GemLogin (chọn phiên bản ngay trong Cài đặt).

### 3. Visual Workflow Studio (102 Block)
- Dựng kịch bản tự động bằng cách **kéo-thả trực quan**, không cần lập trình.
- **Chọn phần tử trực tiếp** trên trình duyệt đang chạy (Pick Element) và **kiểm tra selector** (CSS/XPath) trước khi chạy.
- Hỗ trợ điều kiện rẽ nhánh, vòng lặp, JavaScript sandbox, biến, HTTP/Webhook, Excel/CSV/Google Sheets/Drive, OCR, Telegram, đọc email IMAP/Hotmail...
- Nhập/xuất kịch bản `.rustlogin` (có mã hóa AES), nhập ngược từ `.json` và `.gemlogin`.
- Chạy workflow hàng loạt trên nhiều hồ sơ cùng lúc.

### 4. Đồng bộ nhiều cửa sổ (Synchronizer) & thao tác hàng loạt
- Thao tác trên **một cửa sổ Master → lặp lại đồng thời trên nhiều Slave**: di chuột, cuộn, gõ phím.
- Hoạt động trên Windows, macOS và Linux; kèm chế độ **Batch Actions qua CDP** để mở URL / click / gõ text đồng loạt.

### 5. Local REST API & chế độ Headless
- Mặc định lắng nghe cục bộ trên `http://127.0.0.1:1010` (`apiAllowExternal = false`; bật truy cập LAN trong **Cài đặt** khi cần), gọi được từ Python / Node / Go / curl.
- Bắt buộc xác thực `Authorization: Bearer <API_KEY>` trên toàn bộ `/api/*`, whitelist chặt tham số khởi chạy Chromium, tách riêng các thao tác quản trị chỉ cho phép từ Desktop UI.
- Chạy không cần giao diện (`--standalone --no-gui --host 127.0.0.1`) để làm node automation trên VPS/server.

### 6. MCP Server cho AI CLI
- Kết nối trực tiếp với các AI CLI (Claude Code, Codex, Gemini CLI, Cursor) qua MCP (`Authorization: Bearer <MCP_TOKEN>`) để điều khiển hồ sơ và tạo/sửa/chạy thử workflow an toàn (chặn các khối shell hệ thống).
- Proxy CDP (`/cdp/<id>/...`) mặc định tắt, yêu cầu mức quyền `full` và xác thực qua header `Authorization: Bearer` (không chấp nhận `?token=` trên URL).
- Có tài liệu đầy đủ các khối workflow kèm quy tắc sandbox tệp/URL để AI agent tự sinh kịch bản chuẩn xác.

### 7. Tự động cập nhật
- Kiểm tra & tải bản mới ngay trong app từ GitHub Releases, **xác thực SHA-256** trước khi cài, chọn đúng bộ cài theo hệ điều hành/kiến trúc.

---

## Bản quyền & gói sử dụng

| | **Miễn phí** | **Bản quyền (Pro)** |
| :-- | :-- | :-- |
| Số hồ sơ mở được | Tối đa **5 hồ sơ** (tự chọn 5 hồ sơ nào được mở) | **Không giới hạn** |
| Toàn bộ tính năng automation, workflow, sync, API | ✅ | ✅ |
| Kích hoạt | — | Nhập key, **offline**, không cần server |
| Thời hạn | Vĩnh viễn | **Vĩnh viễn**, buộc theo máy |

> Kích hoạt trong **Cài đặt → Bản quyền**: sao chép **mã máy** gửi cho nhà cung cấp để nhận key, rồi dán key để mở khóa không giới hạn.

---

## Cài đặt

Tải bộ cài tương ứng với máy tại trang **[Releases](https://github.com/vuisme/RustLogin-Releases/releases/latest)**.

### Windows
- Máy x64: tải `RustLogin_*_x64-setup.exe` (hoặc `.msi`).
- Máy ARM64 (Snapdragon X, Surface ARM, Parallels): tải bản `arm64-setup.exe`, hoặc chạy bản x64 qua emulation.

### macOS
- Chọn đúng bản: `darwin-aarch64_*.dmg` cho Apple Silicon, `darwin-x86_64_*.dmg` cho Intel.
- Kéo **RustLogin.app** vào thư mục **Applications**.
- Nếu macOS báo app chưa ký (Gatekeeper), mở Terminal chạy:
  ```bash
  xattr -cr /Applications/RustLogin.app
  ```
- Để dùng **Synchronizer**: cấp quyền tại `System Settings → Privacy & Security → Accessibility → RustLogin`.

### Linux
- Ubuntu/Debian (`.deb`):
  ```bash
  sudo dpkg -i rustlogin_*.deb && sudo apt-get install -f
  ```
- AppImage (mọi distro):
  ```bash
  chmod +x rustlogin_*.AppImage && ./rustlogin_*.AppImage
  ```
- Gói bổ trợ (tùy chọn): `sudo apt install xdotool wl-clipboard xclip tesseract-ocr`.

---

## Bắt đầu nhanh

1. **Tải nhân trình duyệt (bắt buộc)**: vào **Cài đặt → Quản lý & Tải Nhân Trình Duyệt (Antidetect Cores)**, danh sách hiện theo nền tảng của máy:
   - **Windows** → tải **`Chromium 159 (RustChromium)`** — nhân antidetect chính (khuyên dùng).
   - **macOS** → tải **`Chromium 141 (GemLogin)`** — dùng trên Mac vì RustChromium chưa có bản macOS.
   - Đợi cột trạng thái chuyển sang *Đã cài*. Có thể cài nhiều nhân và chọn nhân cho từng hồ sơ khi tạo/sửa.
2. **Tạo hồ sơ**: **Hồ Sơ → + Tạo Hồ Sơ** → chọn nhân, gắn proxy, thêm tài khoản → **Mở**.
3. **Tạo workflow**: **Quy Trình → Tạo mới** (hoặc nhập `.rustlogin` / `.json` / `.gemlogin`), dùng **Pick Element** để lấy selector, chạy thử rồi gán chạy hàng loạt.
4. **Đồng bộ**: mở các hồ sơ → tab **Đồng Bộ** → chọn Master + Slave → **Bắt đầu**.

Ví dụ gọi Local API (lấy `API_KEY` trong **Cài đặt → Bố cục & Bảo mật**):
```bash
export RUSTLOGIN_API_TOKEN="rlk_..."

# Mở hồ sơ ID 1
curl -s -X POST http://127.0.0.1:1010/api/v1/profiles/1/start \
  -H "Authorization: Bearer $RUSTLOGIN_API_TOKEN"

# Đóng hồ sơ ID 1
curl -s -X POST http://127.0.0.1:1010/api/v1/profiles/1/stop \
  -H "Authorization: Bearer $RUSTLOGIN_API_TOKEN"

# Chạy workflow (lấy id từ GET /api/v1/workflows) trên hồ sơ ID 1, useProxy=none = IP trực tiếp
curl -s -X POST http://127.0.0.1:1010/api/v1/workflows/<workflowId>/run \
  -H "Authorization: Bearer $RUSTLOGIN_API_TOKEN" \
  -H "Content-Type: application/json" -d '{"profileIds":[1],"useProxy":"none"}'
```

Tài liệu API đầy đủ (mọi endpoint, tham số, ví dụ curl/PowerShell, mã lỗi và đánh dấu endpoint chỉ Desktop UI) nằm ngay trong ứng dụng, mục **Tài Liệu API**.

Đặc tả **OpenAPI 3.1**: `GET http://127.0.0.1:1010/api/v1/openapi.json` (kèm header `Authorization: Bearer <API_KEY>`) để AI Agent (ChatGPT, Claude, Cursor...) đọc toàn bộ schema API.

---

## Lịch sử phiên bản (Changelog)

### `v0.1.9`
- **Nhân bản Hồ sơ giữ nguyên Cookie & phiên đăng nhập**: nhân bản trình duyệt nay sao chép trọn vẹn Cookie, Local Storage, IndexedDB, Login Data, Preferences và giữ đồng nhất thông số OS/User-Agent/GPU giúp giữ nguyên phiên đăng nhập không bị đăng xuất lại (hỗ trợ cả trích xuất live cookie khi hồ sơ nguồn đang mở).
- **Thanh công cụ Hồ sơ 1 hàng tinh gọn & gom nhóm thao tác**: đưa toàn bộ cụm thao tác khi chọn hồ sơ (`Mở`, `Đóng`, `Chạy`, menu gom nhóm `Tác vụ`, nút `Xóa`) lên cùng một hàng với menu hợp nhất **Hiển thị & Sắp xếp** (Sắp xếp danh sách + Cột hiển thị + Sắp xếp cửa sổ Grid), `Khôi phục` và `Tạo Hồ Sơ`; tự thu gọn sang icon khi cửa sổ hẹp để nút **Xóa** luôn nằm sẵn trong tầm mắt mà không cần cuộn ngang, kèm menu `...` nhanh trên từng dòng hồ sơ.
- **Nhân bản Quy trình**: bổ sung chức năng **Nhân bản** ngay trong danh sách Quy trình và trên thanh công cụ trình dựng luồng trực quan (Visual Flow Studio).
- **Sửa lỗi macOS — Xóa hồ sơ & Tắt nóng trình duyệt**: thay toàn bộ hộp thoại xác nhận hệ thống bằng hộp thoại nội bộ Carbon Minimalist (khắc phục lỗi không xóa được hồ sơ/quy trình trên macOS); tự động nhận diện trình duyệt tắt nóng hoặc đóng toàn bộ cửa sổ trên macOS để chuyển nút **Đóng → Mở** ngay lập tức.
- **Gia cố bảo mật & Cập nhật tài liệu**: hoàn thiện bảo mật Local API/MCP/Workflow Sandbox/CSP, đồng bộ đầy đủ hướng dẫn 103 khối lệnh (Blocks) & OpenAPI 3.1, và tinh gọn thông tin liên hệ chỉ hiển thị Email hỗ trợ (`me@vutn.net`).

### `v0.1.6`
- **Sao lưu & Khôi phục Toàn bộ hệ thống 1 File (`.rlbak` — Backup All)**: đổi mục nhập dữ liệu cũ trong Cài đặt thành trung tâm **Sao lưu & Khôi phục dữ liệu**; bổ sung tính năng **Sao lưu toàn bộ (1 File)** đóng gói toàn bộ CSDL, Quy trình (Workflows), tất cả Hồ sơ + thư mục Session/Cookie, Nhóm, Kho Proxy, Gói Node (Packages), Biến toàn cục, Bảng dữ liệu, Lịch chạy và Tiện ích mở rộng vào **1 tệp `.rlbak` duy nhất** — mang sang máy mới chỉ cần chọn tệp đó để khôi phục toàn bộ dữ liệu (hỗ trợ cả gộp an toàn lẫn khôi phục nguyên bản 1:1).
- **Thanh trạng thái Processing thời gian thực**: bổ sung bảng theo dõi tiến độ trực tiếp (`%`, giai đoạn hiện tại, hồ sơ đang xử lý, số tệp, dung lượng MB và thời gian chạy, hỗ trợ thu gọn xuống góc màn hình) cho toàn bộ tiến trình Sao lưu toàn bộ, Khôi phục toàn bộ, Sao lưu/Khôi phục hồ sơ và Chuyển dữ liệu từ GemLogin.
- **Nút riêng "Nhập từ nền tảng khác..."**: mở hộp thoại chọn nền tảng nguồn (**GemLogin `.gemlogin`**) với 2 chế độ **Sao chép toàn bộ độc lập** hoặc **Đồng bộ nhanh CSDL & Quy trình**.
- **Chọn nhanh loại Proxy / SOCKS kèm Demo & Tooltip hướng dẫn**: hỗ trợ chọn nhanh `SOCKS5`, `HTTP`, `HTTPS`, `SOCKS4` tự điền mẫu chuẩn tại màn hình Tạo/Sửa Hồ sơ và Gán Proxy hàng loạt, bổ sung hệ thống chú giải hướng dẫn chi tiết, khắc phục lỗi trang trắng màn hình Tạo Hồ sơ ở bản phát hành và tinh gọn gói cài đặt.

### `v0.1.5`
- **Workflow Studio thế hệ mới (103/103 Blocks)**: nâng cấp toàn diện giao diện cấu hình từng block — cửa sổ soạn mã lớn `CodeEditorModal` hỗ trợ format & highlight cho JavaScript / JSON / HTML / CSS (kèm Preload Scripts & helper `NextBlock`, `SetVariable`, `RefData`), chèn biến & cột bảng nhanh (`VariableDataPicker`, `ExprInput`), trình dựng điều kiện trực quan (`conditions`, `while-loop`), trình thiết lập `Insert Data`, `Data Mapping`, `HTTP Request`, ghi tổ hợp phím trực tiếp và 153 thiết bị chuẩn Puppeteer cho block `emulate`.
- **Thanh công cụ Workflow Studio tinh gọn & tự co giãn**: đưa bộ chọn Profile có tìm kiếm nhanh ra thanh công cụ dùng chung cho Chạy, Pick Element và Verify Selector (bỏ chọn lặp lại trong từng node); hợp nhất nút **Chạy (`Chạy | ▾`)** hỗ trợ chạy ngay 1 luồng kèm Live Log hoặc chạy hàng loạt đa luồng; tự chuyển các nút `Dữ liệu`, `AI tạo luồng`, `Logs`, `Export` sang icon khi thu hẹp cửa sổ.
- **Lọc đa nhóm Hồ sơ & Đồng bộ 100% Dropdown**: Quản lý hồ sơ, Chạy hàng loạt và Lịch chạy cho phép chọn đồng thời nhiều nhóm (gồm cả `Chưa phân nhóm`) kèm đếm số lượng và lọc tức thì (`GET /api/v1/profiles?groupId=noGroup,1,2`); đồng bộ toàn bộ dropdown trên toàn ứng dụng sang giao diện tối giản thống nhất, tích hợp tìm kiếm nhanh cho mọi danh sách dài (Workflow, Nhóm, Timezone, GPU Preset, Độ phân giải, Nhân Chromium, Cột bảng, Vòng lặp & Block đích, Sự kiện DOM, Toán tử điều kiện) và chọn nhiều luồng cần dừng trong `workflow-state`.

### `v0.1.4`
- **API, MCP & Lịch hẹn tuân thủ bố cục cửa sổ Cài đặt**: khi chạy Workflow qua Local API (`POST /api/v1/workflows/:id/run`, `POST /api/scripts/execute/:id`), MCP (`workflow_run`, `workflow_test`), Lịch hẹn hoặc mở hàng loạt (`batch-start`) mà không truyền cấu hình cửa sổ riêng, trình duyệt tự kế thừa đúng lưới chia cột, tỷ lệ thu phóng và khoảng cách đã lưu trong Cài đặt.
- **Giao diện Cài đặt thu gọn thông minh & nhớ trạng thái**: gộp **Ngôn ngữ** và **Khởi động cùng Windows** chung 1 hàng 2 cột gọn gàng; toàn bộ thẻ cấu hình có thể thu gọn và tự ghi nhớ trạng thái; **MCP Server**, **Cập nhật ứng dụng** và **Nhập dữ liệu `.gemlogin`** tự thu gọn mặc định (chỉ tự mở khi bật MCP hoặc khi có bản cập nhật mới).
- **Bản quyền gọn gàng & Bảng giá tích hợp**: sau khi kích hoạt key sẽ tự ẩn ô nhập key và mã máy (chỉ giữ thời hạn & nút hủy kích hoạt); tích hợp bảng giá bản quyền (`199k/tháng` · `499k/năm` · `999k lifetime`) trực tiếp trong mục Bản quyền (tự ẩn khi đang dùng gói Vĩnh viễn) và chuyển mục Liên hệ & Hỗ trợ (`me@vutn.net`) xuống phần Thông tin cuối trang.

### `v0.1.3`
- **Sửa chia cột cửa sổ trình duyệt (Grid Layout)**: khôi phục đúng chiều cao đầy đủ cho lưới chia cột (`3×1`, `2×1`...), tự gỡ trạng thái phóng to cũ trong `Preferences` và tách 2 bước `Browser.setWindowBounds` qua CDP để cửa sổ từng phóng to vẫn vào đúng cột; đồng bộ chung bộ đếm ô lưới giữa mở đơn lẻ, mở hàng loạt, sắp xếp cửa sổ và chạy Workflow.
- **Loại bỏ các gói Extension mặc định**: gỡ hoàn toàn 4 tiện ích mặc định cũ từ GemLogin (`Google Translate`, `CRX Extractor`, `Cookie-Editor`, `MetaMask`), tự dọn sạch khi khởi động mà vẫn giữ nguyên tiện ích do người dùng tự cài.
- **Giao diện Cài đặt toàn màn hình**: gỡ giới hạn chiều rộng `1040px` để toàn bộ thẻ trong trang Cài đặt tự giãn đầy khung khi phóng to cửa sổ ứng dụng.
- **Tối ưu tốc độ build đa nền tảng**: bổ sung bộ nhớ đệm biên dịch Rust (`rust-cache`) cho hệ thống phát hành tự động.

### `v0.1.2`
- **Nhân RustChromium 159 `antidetect-v5` (Windows x64 & ARM64)**: nâng cấp toàn diện chống phát hiện vân tay 5 hệ điều hành (Windows / macOS / Linux / Android / iOS) — đồng bộ Canvas AA, WebGL/ANGLE shader & context params, WebGPU limits, bộ lọc Font theo OS, Audio noise deterministic, khung cửa sổ & taskbar (`outerWidth/outerHeight` khớp lưới Grid không lộ chênh lệch màn hình), trạng thái quyền Geolocation theo phiên và dọn dẹp IP WebRTC khi chạy không proxy; vượt kiểm tra `iphey`, `pixelscan` và các cổng thương mại điện tử khắt khe. Phát hành đồng bộ cả bản **Windows x64** và **Windows ARM64** native.
- **Tự động hóa CDP ẩn danh (Isolated World)**: thực thi script, chọn phần tử (Pick Element) và thao tác DOM trong môi trường cách ly (`Page.createIsolatedWorld`), không để lộ dấu vết `Runtime.enable` trên trang chính.
- **Hộp thoại xác nhận cập nhật kèm Changelog trực tiếp**: khi bấm cập nhật ở thanh trên cùng hoặc trong Cài đặt, ứng dụng hiển thị đầy đủ nội dung thay đổi của phiên bản mới từ GitHub Releases để xem trước và xác nhận trước khi tải & cài đặt; bổ sung thông tin liên hệ hỗ trợ nhanh (`me@vutn.net`).
- **Hiệu năng, Bảo mật & Workflow**: phân trang danh sách hồ sơ mượt với 500+ hồ sơ, thanh theo dõi tiến trình Workflow đang chạy trực tiếp, sửa kéo-thả & nối nhánh nhiều đầu ra trong Workflow Studio, đồng thời gia cố bảo mật cho Local API, MCP Server và kho lưu trữ.

### `v0.1.1`
- **Sao lưu & khôi phục hồ sơ**: xuất hồ sơ ra file `.rlbak` để chuyển sang máy khác, giữ nguyên đăng nhập, cookie, mật khẩu đã lưu và vân tay.
- **Đổi nhân GemLogin sang RustChromium không bị đăng xuất**: nhân RustChromium nay đọc và lưu dữ liệu đăng nhập giống GemLogin; nhân tự cập nhật khi mở app.
- **Cảnh báo khi đổi sang nhân cũ hơn** để tránh hỏng hồ sơ.
- **Workflow builder**: khối mới thêm hiện đủ tuỳ chọn; kéo-thả khối vào canvas hoạt động.

### `v0.1.0`
- **Giữ đăng nhập Google trên nhân RustChromium**: sửa lỗi hồ sơ nhân 159 bị đăng xuất tài khoản Google mỗi lần mở lại — giờ đăng nhập một lần là dùng mãi, như các trang khác.

### `v0.0.9`
- **"Theo IP" chuẩn trên mọi nhân**: timezone, ngôn ngữ và vị trí tự khớp theo IP proxy cho cả nhân GemLogin (trước chỉ RustChromium) — hết lệch múi giờ khi dùng proxy nước ngoài.
- **Chọn múi giờ bằng danh sách**: form hồ sơ có selectbox timezone (kèm offset UTC), tránh gõ sai.
- **Đa ngôn ngữ**: giao diện hỗ trợ Tiếng Việt / English / Français / 中文, đổi trong Cài đặt.

### `v0.0.8`
- **Bản quyền**: bản miễn phí tối đa 5 hồ sơ (tự chọn 5 hồ sơ được mở); nhập key để mở không giới hạn — kích hoạt offline, buộc theo máy, vĩnh viễn.
- **Giao diện**: thanh thao tác hàng loạt cuộn ngang riêng; cột proxy bỏ tiền tố, hiện icon theo loại và bấm để copy; khóa chuột phải/DevTools ở bản phát hành.

### `v0.0.7`
- **macOS dùng được nhân GemLogin**: nhận diện, giải nén giữ quyền & symlink, gỡ cờ quarantine; chọn GemLogin 132–141 trong Cài đặt.
- Cài đúng thư mục phiên bản (không còn cài nhầm), tự sửa thư mục nhân bị gắn sai phiên bản.
- Không tự ý dùng Chrome của máy khi thiếu nhân (phải bật tùy chọn mới cho phép).
- macOS ký ad-hoc: hết báo "ứng dụng bị hỏng".

### `v0.0.6`
- **MCP Server cho AI CLI** (Claude Code, Codex, Gemini CLI, Cursor): điều khiển hồ sơ, tạo/sửa/chạy workflow, kèm tài liệu đầy đủ các khối để AI tự dựng workflow; proxy CDP có xác thực cho agent ở máy khác.
- **Engine workflow**: xử lý delay/khoảng ngẫu nhiên đúng chuẩn GemLogin, áp dụng cài đặt chung (delay/onError/timeout), sửa retry & fallback theo từng khối.

### `v0.0.5`
- **Nhân RustChromium 159**: tự xác thực proxy HTTP/HTTPS & SOCKS5; đồng bộ timezone/ngôn ngữ cho cả trang lẫn Worker; vá pin, mạng, storage, định vị, media, font, WebGL/WebGPU; canvas vẽ chữ theo gamma riêng; audio nhiễu tại nguồn; WebRTC theo IP proxy; TLS/JA4 giống Chrome thật.
- **Bộ sinh vân tay**: UA/GPU/CPU/RAM/độ phân giải khớp nhau và giống thật; timezone/ngôn ngữ/định vị/WebRTC theo IP proxy; hồ sơ cũ giữ nguyên danh tính.
- **Giao diện**: thanh tiêu đề tự vẽ; đóng xuống khay hệ thống có quick menu; khởi động cùng Windows; chỉ chạy một bản.

### `v0.0.4`
- Thư mục dữ liệu `~/.rustlogin` trên mọi hệ điều hành, tự chuyển dữ liệu từ bản cũ.
- Quản lý extension theo từng hồ sơ (bật/tắt hàng loạt), sửa lỗi không nạp extension.
- Form sửa hồ sơ đầy đủ như tạo mới, có xem trước vân tay & random vân tay.

### `v0.0.3`
- Giao diện mới (design token, header dính, skeleton, empty state).
- Fingerprint RustChromium dùng chung dữ liệu với GemLogin để ra cùng kết quả.

### `v0.0.2`
- Nhân Antidetect RustChromium `159.0.8154.34`, bản runtime gọn nhẹ.
- Tách RustLogin độc lập khỏi GemLogin, bộ chọn nhân Chromium trong Cài đặt.

### `v0.0.1`
- Bản phát hành đầu tiên: Visual Workflow Studio (102 block), Native CDP Engine, Browser Synchronizer, Local REST API v1, Headless CLI, Auto-Update SHA-256.

---

<div align="center">

**[⬇ Tải bản mới nhất](https://github.com/vuisme/RustLogin-Releases/releases/latest)**

</div>
