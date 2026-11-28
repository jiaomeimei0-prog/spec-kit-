# Cài đặt Spec Kit trên Windows (máy Dell) — chuẩn Việt hoá

Hướng dẫn từng bước để cài **Spec Kit** (`specify-cli`) trên máy tính Dell chạy
**Windows 10** hoặc **Windows 11**, sẵn sàng dùng với trợ lý lập trình AI.
Nội dung tuân theo chuẩn Việt hoá: tiếng Việt có dấu đầy đủ, thuật ngữ thống nhất,
và cấu hình locale **vi-VN** / UTF-8 cho terminal.

> [!TIP]
> Bạn không bắt buộc dùng WSL. Spec Kit hỗ trợ PowerShell (`.ps1`) trên Windows.

## Thuật ngữ (bảng đối chiếu)

| Tiếng Việt | Thuật ngữ gốc |
| --- | --- |
| Đặc tả | Specification / Spec |
| Phát triển dựa trên đặc tả | Spec-Driven Development (SDD) |
| Trợ lý lập trình AI | AI coding agent / Integration |
| Khởi tạo dự án | `specify init` |
| Tiện ích mở rộng | Extension |
| Bản phát hành | Release |

## Yêu cầu trước khi cài

| Thành phần | Phiên bản tối thiểu | Ghi chú trên máy Dell |
| --- | --- | --- |
| Windows | 10 hoặc 11 | Kiểm tra: **Cài đặt → Hệ thống → Giới thiệu** |
| Python | 3.11 trở lên | Cài qua `winget` hoặc python.org |
| Git | Khuyến nghị | Bắt buộc nếu bật git extension |
| uv | Mới nhất | Trình quản lý gói Python (khuyến nghị) |
| Trợ lý AI | Một trong các [integration](../integrations/index.md) | Ví dụ: GitHub Copilot, Cursor, Claude |

Ổ cứng trống khoảng **500 MB** là đủ cho Python, uv và Spec Kit.

---

## Bước 0 — Chuẩn bị PowerShell (UTF-8 / tiếng Việt)

1. Mở **Windows PowerShell** hoặc **Terminal** với quyền người dùng thường
   (chỉ cần **Chạy với tư cách quản trị viên** nếu `winget`/`ExecutionPolicy` yêu cầu).
2. Bật UTF-8 cho phiên làm việc hiện tại để tiếng Việt và đường dẫn Unicode hiển thị đúng:

```powershell
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new()
$OutputEncoding = [System.Text.UTF8Encoding]::new()
chcp 65001 | Out-Null
```

3. (Tuỳ chọn, Windows 11) Bật UTF-8 toàn hệ thống:
   **Cài đặt → Thời gian và ngôn ngữ → Ngôn ngữ và khu vực → Ngôn ngữ quản trị**
   → **Thay đổi cài đặt hệ thống khu vực** → đánh dấu
   **Beta: Sử dụng Unicode UTF-8 cho hỗ trợ ngôn ngữ toàn cầu** → khởi động lại máy.

4. Nếu PowerShell chặn script cài đặt, cho phép script ký/remote ở phạm vi người dùng:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## Bước 1 — Cài Python 3.11+

Cách nhanh nhất trên máy Dell (Windows Package Manager có sẵn trên Windows 11):

```powershell
winget install --id Python.Python.3.12 -e --accept-package-agreements --accept-source-agreements
```

Đóng rồi mở lại PowerShell, kiểm tra:

```powershell
python --version
# Kỳ vọng: Python 3.12.x (hoặc 3.11.x trở lên)
```

Nếu `python` không nhận, đăng xuất/đăng nhập lại Windows hoặc thêm đường dẫn Python vào `PATH`
(thường là `%LocalAppData%\Programs\Python\Python312\` và `...\Scripts\`).

---

## Bước 2 — Cài Git (khuyến nghị)

```powershell
winget install --id Git.Git -e --accept-package-agreements --accept-source-agreements
```

Kiểm tra:

```powershell
git --version
```

Cấu hình cơ bản (thay bằng tên và email của bạn):

```powershell
git config --global user.name "Ten Cua Ban"
git config --global user.email "ban@example.com"
```

---

## Bước 3 — Cài uv

**Cách A — WinGet (khuyến nghị trên Dell/Windows):**

```powershell
winget install --id=astral-sh.uv -e --accept-package-agreements --accept-source-agreements
```

**Cách B — Script chính thức:**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Mở **cửa sổ PowerShell mới**, rồi kiểm tra:

```powershell
uv --version
# Kỳ vọng: uv 0.x.y (...)
```

Nếu lệnh không tìm thấy, thêm `%USERPROFILE%\.local\bin` vào biến môi trường **Path** của người dùng,
sau đó mở lại terminal.

Chi tiết thêm: [Installing uv](./uv.md) (tiếng Anh).

---

## Bước 4 — Cài Spec Kit (`specify-cli`)

### Cách khuyến nghị — từ PyPI

```powershell
uv tool install specify-cli
```

### Ghim phiên bản cụ thể

```powershell
uv tool install specify-cli==1.4.5
```

### Cài từ mã nguồn GitHub (ghim tag phát hành)

Thay `vX.Y.Z` bằng tag từ [Releases](https://github.com/github/spec-kit/releases)
(giữ chữ `v`, ví dụ `v0.12.11`):

```powershell
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@vX.Y.Z
```

### Kiểm tra cài đặt

```powershell
specify version
```

Lệnh này xác nhận `specify` có trên `PATH` và báo phiên bản CLI.
Nó **không** chứng minh bản cài đến từ PyPI hay GitHub.

Kiểm tra có bản mới hơn (chỉ đọc, không sửa cài đặt):

```powershell
specify self check
```

### Nâng cấp sau này

```powershell
uv tool install --force specify-cli
```

---

## Bước 5 — Khởi tạo dự án đầu tiên

Chọn thư mục làm việc (ví dụ ổ `D:` hoặc `Documents`):

```powershell
cd $HOME\Documents
specify init du-an-cua-toi --integration copilot --script ps
cd du-an-cua-toi
```

Giải thích nhanh:

| Tham số | Ý nghĩa |
| --- | --- |
| `du-an-cua-toi` | Tên thư mục dự án (có thể đổi) |
| `--integration copilot` | Tích hợp GitHub Copilot; đổi thành `cursor-agent`, `claude`, … nếu dùng trợ lý khác |
| `--script ps` | Dùng script PowerShell (mặc định trên Windows) |

Khởi tạo trong thư mục hiện tại (đã có sẵn tệp):

```powershell
specify init --here --force --integration copilot --script ps
```

Trong CI hoặc terminal không tương tác:

```powershell
specify init du-an-cua-toi --non-interactive --ignore-agent-tools --integration copilot --script ps
```

---

## Bước 6 — Sẵn sàng sử dụng

1. Mở thư mục dự án trong trợ lý lập trình AI (VS Code + Copilot, Cursor, …).
2. Trong **chat của trợ lý** (không phải PowerShell), gọi lần lượt:

```text
/speckit-constitution Create principles focused on code quality, testing, and maintainability.
/speckit-specify Build a photo organizer with albums grouped by date and a tile preview of each album.
/speckit-plan Use Vite with vanilla JavaScript. Keep images local and store metadata in SQLite.
/speckit-tasks
/speckit-implement
/speckit-converge
```

3. Script tự động nằm trong `.specify/scripts/powershell/` khi chọn `--script ps`.

Tiện ích mở rộng tùy chọn:

```powershell
specify extension add bug      # quy trình sửa lỗi
specify extension add assess   # quy trình đánh giá ý tưởng
```

---

## Danh sách kiểm tra “đã sẵn sàng”

- [ ] `python --version` ≥ 3.11
- [ ] `uv --version` chạy được
- [ ] `specify version` chạy được
- [ ] `specify init ...` tạo được dự án
- [ ] Terminal hiển thị tiếng Việt / Unicode không lỗi font
- [ ] Trợ lý AI mở được thư mục dự án và thấy các kỹ năng `/speckit-*`

---

## Xử lý sự cố thường gặp trên Windows / Dell

### `specify` / `uv` không được nhận

- Đóng hết cửa sổ terminal, mở lại.
- Kiểm tra Path người dùng có `%USERPROFILE%\.local\bin` và thư mục Scripts của Python.
- Chạy `Get-Command specify`, `Get-Command uv` để xem đường dẫn thực tế.

### Lỗi ExecutionPolicy khi chạy script `.ps1`

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Tiếng Việt bị lỗi font / `?` trong terminal

- Chạy lại khối UTF-8 ở [Bước 0](#bước-0--chuẩn-bị-powershell-utf-8--tiếng-việt).
- Dùng Windows Terminal với font hỗ trợ tiếng Việt (ví dụ Cascadia Mono, Consolas).
- Tránh lưu tệp đặc tả bằng encoding ANSI/Windows-1258 khi làm việc với Spec Kit — dùng **UTF-8**.

### `winget` không có hoặc lỗi nguồn

Cập nhật App Installer từ Microsoft Store, hoặc cài Python/Git/uv bằng trình cài đặt chính thức
từ [python.org](https://www.python.org/downloads/), [git-scm.com](https://git-scm.com/downloads),
và [uv](https://docs.astral.sh/uv/getting-started/installation/).

### Môi trường doanh nghiệp / không có Internet tới PyPI

Xem [Enterprise / Air-Gapped Installation](./air-gapped.md).

### Antivirus Dell / Windows Defender chặn script

Cho phép tạm thời thư mục `%USERPROFILE%\.local\` và thư mục dự án, hoặc thêm ngoại lệ theo chính sách IT của bạn.

---

## Tài liệu liên quan

- [README tiếng Việt](../../README.vi.md)
- [Installation Guide](../installation.md) (tiếng Anh, đầy đủ)
- [Upgrade Guide](../upgrade.md)
- [Existing projects](../how-to/existing-projects.md)
- [Integrations](../integrations/index.md)
