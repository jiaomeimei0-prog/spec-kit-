<div align="center">
    <img src="https://raw.githubusercontent.com/github/spec-kit/main/media/logo_large.webp" alt="Logo Spec Kit" width="200" height="200"/>
    <h1>🌱 Spec Kit</h1>
    <h3><em>Xây dựng theo đặc tả, sửa lỗi, hoặc đánh giá ý tưởng — cùng trợ lý lập trình AI của bạn.</em></h3>
</div>

<p align="center">
    <a href="https://github.com/github/spec-kit/releases/latest"><img src="https://img.shields.io/github/v/release/github/spec-kit" alt="Bản phát hành mới nhất"/></a>
    <a href="https://github.com/github/spec-kit/stargazers"><img src="https://img.shields.io/github/stars/github/spec-kit?style=social" alt="GitHub stars"/></a>
    <a href="https://github.com/github/spec-kit/blob/main/LICENSE"><img src="https://img.shields.io/github/license/github/spec-kit" alt="Giấy phép"/></a>
    <a href="https://github.github.io/spec-kit/"><img src="https://img.shields.io/badge/docs-GitHub_Pages-blue" alt="Tài liệu"/></a>
</p>

<p align="center">
    <a href="./README.md">English</a> ·
    <a href="./README.zh-CN.md">简体中文</a> ·
    <a href="./README.ja.md">日本語</a> ·
    <a href="./README.ko.md">한국어</a> ·
    <strong>Tiếng Việt</strong>
</p>

Spec Kit là bộ công cụ mã nguồn mở cung cấp quy trình có cấu trúc, mẫu dùng lại được
và kết quả có tài liệu cho các trợ lý lập trình AI. Bạn có thể bắt đầu với quy trình
có sẵn, tùy chỉnh theo nhu cầu, hoặc mang quy trình riêng của mình vào.

## Chọn quy trình

| Bạn cần | Quy trình | Kết quả |
| --- | --- | --- |
| Xây dựng tính năng hoặc ứng dụng | [Phát triển dựa trên đặc tả](#phát-triển-dựa-trên-đặc-tả) | Đặc tả xuyên suốt lập kế hoạch, triển khai và hội tụ |
| Chẩn đoán và sửa hành vi lỗi | [Sửa lỗi](#sửa-lỗi) | Nguyên nhân đã đánh giá, phạm vi sửa rõ ràng và xác minh |
| Quyết định ý tưởng có đáng đầu tư không | [Đánh giá ý tưởng](#đánh-giá-ý-tưởng) | Quyết định go / cần làm rõ / dừng dựa trên bằng chứng |

Đây là các **điểm vào độc lập**, không phải các giai đoạn bắt buộc theo thứ tự.
SDD nằm trong lõi; sửa lỗi và đánh giá ý tưởng là tiện ích mở rộng kèm theo, cài khi cần.

## Bắt đầu nhanh

Bạn cần **Python 3.11+**, **[uv](https://github.github.io/spec-kit/install/uv.html)**
và một trợ lý lập trình AI được hỗ trợ, trên Linux, macOS hoặc Windows.

**Máy Dell / Windows (tiếng Việt):** xem hướng dẫn chi tiết
[Cài đặt trên Windows (máy Dell)](./docs/install/windows-vi.md).

**Chỉ các bước cấu hình CLI chạy trong terminal** — cài Spec Kit từ PyPI và tạo dự án:

```powershell
uv tool install specify-cli
specify init du-an-cua-toi --integration copilot
cd du-an-cua-toi
```

CLI chỉ cần cài một lần; dự án chỉ cần khởi tạo một lần. Ba quy trình dưới đây dùng chung bước chuẩn bị này.

Ví dụ dùng **chế độ skills mặc định của GitHub Copilot**.
Với trợ lý khác, thay `copilot` bằng
[khóa tích hợp](https://github.github.io/spec-kit/integrations/index.html) tương ứng.

Đã có mã nguồn? Xem [hướng dẫn dự án hiện có](https://github.github.io/spec-kit/how-to/existing-projects.html).
Ghim phiên bản, cách cài khác, CI và xử lý sự cố: [hướng dẫn cài đặt](https://github.github.io/spec-kit/installation.html);
cập nhật CLI và tệp dự án: [hướng dẫn nâng cấp](https://github.github.io/spec-kit/upgrade.html).

Tiếp theo, **mở trợ lý lập trình trong thư mục dự án**, chọn một quy trình bên dưới.
Trong **chat của trợ lý**, gọi lần lượt các kỹ năng `/speckit-*`, kiểm tra kết quả rồi mới tiếp tục.
Đây là kỹ năng của trợ lý, không phải lệnh terminal. Trợ lý hoặc chế độ khác có thể dùng
[cú pháp gọi khác](https://github.github.io/spec-kit/integrations/cli.html#command-invocation).

## Phát triển dựa trên đặc tả

Làm rõ **làm gì và vì sao**, rồi mới quyết định **làm thế nào**.
Phát triển dựa trên đặc tả (SDD) biến nhu cầu thành đặc tả, kế hoạch kỹ thuật và nhiệm vụ thực thi,
rồi dùng các sản phẩm đó để dẫn dắt việc triển khai.

**Mỗi dự án thiết lập nguyên tắc một lần; mỗi tính năng lần lượt: đặc tả → kế hoạch → nhiệm vụ → triển khai → hội tụ.**

Trong chat của trợ lý:

```text
/speckit-constitution Create principles focused on code quality, testing, and maintainability.
/speckit-specify Build a photo organizer with albums grouped by date and a tile preview of each album.
/speckit-plan Use Vite with vanilla JavaScript. Keep images local and store metadata in SQLite.
/speckit-tasks
/speckit-implement
/speckit-converge
```

Lặp **implement → converge** cho đến khi báo cáo hội tụ trả về **Converged**.
Khi cần kiểm soát chất lượng thêm, dùng làm rõ yêu cầu, checklist và phân tích nhất quán.

[Hướng dẫn SDD](https://github.github.io/spec-kit/quickstart.html) ·
[Tham chiếu lệnh](https://github.github.io/spec-kit/reference/agentic-sdd.html)

## Sửa lỗi

Tách chẩn đoán, sửa và xác minh: trợ lý sửa theo nguyên nhân đã đánh giá và kiểm tra triệu chứng ban đầu.
Không bắt buộc đi qua quy trình SDD trước.

**Cấu hình CLI (terminal)** — trong thư mục dự án, cài tiện ích mở rộng tùy chọn:

```powershell
specify extension add bug
```

Trong chat của trợ lý, gọi lần lượt **assess → fix → test**:

```text
/speckit-bug-assess "Submitting an empty password crashes the login form." slug=login-crash
/speckit-bug-fix slug=login-crash
/speckit-bug-test slug=login-crash
```

Báo cáo nằm tại `.specify/bugs/login-crash/`. Kết luận cuối cùng:
`verified` (đã xác minh), `partial` (một phần) hoặc `failed` (thất bại). Thiếu xác minh thì chưa coi là sửa thành công.

[Hướng dẫn sửa lỗi](https://github.github.io/spec-kit/guides/bugfix.html) ·
[Tham chiếu lệnh](https://github.github.io/spec-kit/reference/agentic-bugfix.html)

## Đánh giá ý tưởng

Thu thập bằng chứng trước khi đầu tư, kể cả khi ý tưởng chưa trở thành phần mềm.
Quy trình độc lập, dùng được cho ý tưởng ngoài phần mềm, kể cả khi chưa có mã nguồn.

**Cấu hình CLI (terminal)** — trong thư mục dự án:

```powershell
specify extension add assess
```

Trong chat của trợ lý, gọi lần lượt **intake → research → define → shape → decide**:

```text
/speckit-assess-intake "Let users work offline and sync when they reconnect." slug=offline-mode
/speckit-assess-research slug=offline-mode
/speckit-assess-define slug=offline-mode
/speckit-assess-shape slug=offline-mode
/speckit-assess-decide slug=offline-mode
```

Sản phẩm nằm tại `.specify/assessments/offline-mode/`, kết thúc bằng quyết định
**go / needs-clarification / kill** (tiến hành / cần làm rõ / dừng).
Khi còn điểm chưa rõ, chỉnh trực tiếp các tệp Markdown hiện có (hoặc nhờ trợ lý), không chạy lại cả giai đoạn.
Nếu quyết định phát triển phần mềm với `go`, thiết lập nguyên tắc dự án nếu cần, rồi đưa phần bàn giao từ
`decision.md` vào `/speckit-specify`. Dừng lại với lý do đã ghi cũng là kết quả hữu ích.

[Hướng dẫn đánh giá ý tưởng](https://github.github.io/spec-kit/guides/assessment.html) ·
[Tham chiếu lệnh](https://github.github.io/spec-kit/reference/agentic-assessment.html)

## Tùy chỉnh hoặc mang quy trình riêng

**Tiện ích mở rộng** thêm năng lực, **preset** điều chỉnh hành vi sẵn có, **workflow** tự động hóa bước,
**bundle** đóng gói cấu hình theo vai trò.
Thay đổi mẫu một lần cho một dự án dùng ghi đè cục bộ; địa phương hóa quy trình hoặc thuật ngữ dùng preset.

[Hướng dẫn tùy chỉnh](https://github.github.io/spec-kit/how-to/customization.html) ·
[Thành phần cộng đồng](https://github.github.io/spec-kit/community/overview.html)

## Tài liệu

Các liên kết dưới đây trỏ tới hướng dẫn tiếng Anh. Nâng cấp công cụ và tiến hóa đặc tả tính năng là hai việc khác nhau:
nâng cấp cập nhật tệp công cụ; thay đổi nhu cầu thì cập nhật sản phẩm trong `specs/`.

- [Tham chiếu CLI](https://github.github.io/spec-kit/index.html#specify-cli) và [lệnh quy trình](https://github.github.io/spec-kit/reference/agentic-sdd.html#command-overview)
- [Triết lý SDD](https://github.github.io/spec-kit/how-to/sdd.html), [phương pháp đầy đủ](./spec-driven.md) và [tiến hóa đặc tả hiện có](https://github.github.io/spec-kit/how-to/evolving-specs.html)
- [Lịch sử dự án](https://github.github.io/spec-kit/overview/history.html)
- [Spec Kit dùng Spec Kit như thế nào](./CONTRIBUTING.md#does-spec-kit-use-spec-kit)

## Hỗ trợ và đóng góp

[Báo lỗi hoặc đề xuất tính năng](https://github.com/github/spec-kit/issues/new) ·
[Hướng dẫn đóng góp](./CONTRIBUTING.md) · [Quy tắc ứng xử](./CODE_OF_CONDUCT.md)

Spec Kit dùng [giấy phép MIT](./LICENSE).
