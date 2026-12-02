# PDF Knowledge Slide Summary

**Biến file PDF bài giảng dài dòng thành bộ slide kiến thức 16:9 gọn, sắc nét, chuẩn ôn thi — giữ trọn 100% định nghĩa, định lý, công thức, ví dụ có lời giải và đồ thị minh họa.**

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-0F8A7E?style=flat-square)](./SKILL.md)
[![Output](https://img.shields.io/badge/Output-LaTeX_Beamer_16:9-1F77B4?style=flat-square)](./references/beamer-template.tex)
[![Palette](https://img.shields.io/badge/Palette-%230F8A7E_%C2%B7_%231F77B4-1E293B?style=flat-square)](#h%E1%BB%87-th%E1%BB%91ng-thi%E1%BA%BFt-k%E1%BA%BF--file-m%E1%BA%ABu)
[![Bookmarks](https://img.shields.io/badge/PDF_Navigation-Foxit_%2F_Adobe_Bookmarks-0F8A7E?style=flat-square)](#t%C3%ADnh-n%C4%83ng-n%E1%BB%95i-b%E1%BA%ADt)
[![Language](https://img.shields.io/badge/Unicode-Ti%E1%BA%BFng_Vi%E1%BB%87t-1F77B4?style=flat-square)](#y%C3%AAu-c%E1%BA%A7u-m%C3%B4i-tr%C6%B0%E1%BB%9Dng)

[Tính năng](#t%C3%ADnh-n%C4%83ng-n%E1%BB%95i-b%E1%BA%ADt) · [Hệ thống thiết kế](#h%E1%BB%87-th%E1%BB%91ng-thi%E1%BA%BFt-k%E1%BA%BF--file-m%E1%BA%ABu) · [Cài đặt](#c%C3%A0i-%C4%91%E1%BA%B7t) · [Yêu cầu môi trường](#y%C3%AAu-c%E1%BA%A7u-m%C3%B4i-tr%C6%B0%E1%BB%9Dng) · [Cách sử dụng](#c%C3%A1ch-s%E1%BB%AD-d%E1%BB%A5ng) · [Quy trình hoạt động](#quy-tr%C3%ACnh-ho%E1%BA%A1t-%C4%91%E1%BB%99ng) · [Tùy biến](#t%C3%B9y-bi%E1%BA%BFn)

---

## Tại sao cần Skill này?

Slide bài giảng hoặc chương giáo trình gốc thường dài hàng chục đến hàng trăm trang vì chứa nhiều phần dẫn dắt, chứng minh chi tiết, slide lặp hiệu ứng và chữ rời rạc. Nếu chỉ nhờ AI "tóm tắt giúp", kết quả thường bị cắt xén mất định lý, thiếu lời giải ví dụ, mất hình minh họa hoặc trình bày lộn xộn.

`pdf-knowledge-slide-summary` ép Agent tuân thủ một bộ quy chuẩn nội dung, thiết kế Beamer và kiểm định thị giác chặt chẽ:

| Tiêu chí | File bài giảng / giáo trình gốc | Đầu ra từ `pdf-knowledge-slide-summary` |
| :--- | :--- | :--- |
| **Mật độ kiến thức** | Phân tán qua nhiều slide dẫn nhập, chứng minh dài, slide lặp `(1/3)`, `(2/3)` | Cô đọng vào vùng kiến thức thi cử cốt lõi, tự động gộp frame hiệu ứng thừa |
| **Định nghĩa · Định lý · Ví dụ** | Nằm rải rác, nhiều ví dụ chỉ gợi ý hướng làm | Giữ **100%** định nghĩa, định lý, công thức, quy trình và ví dụ giải đủ bước |
| **Giới hạn số trang** | Dài lê thê hoặc bị ép nén quá mức | **Không ép số trang cứng** — tự giãn số slide vừa đủ để chữ thoáng, dễ đọc |
| **Đồ thị & hình minh họa** | Ảnh chụp mờ hoặc thiếu hình bên cạnh bài tập | Vẽ lại bằng vector `pgfplots` / `TikZ` sắc nét trong khung `figbar` đi kèm |
| **Điều hướng nhanh** | Khó tra cứu nhanh một định lý khi ôn tập | Trang bìa + Mục lục bấm nhảy + **PDF Bookmarks 2 cấp** (Foxit / Adobe) + Cheat Sheet cuối |
| **Bố cục & màu sắc** | Nhiều màu rối mắt, hộp bo góc có viền/khe hở thừa | Chuẩn **2 màu chính**, box vuông vức 2 hình chữ nhật liền khít, căn lề chân trang `7mm` |

---

## Tính năng nổi bật

- **Bảo toàn 100% kiến thức trọng tâm:** Giữ nguyên toàn bộ **Định nghĩa**, **Định lý / Hệ quả / Tiêu chuẩn / Quy tắc**, **Bảng công thức**, **Quy trình giải bài** và **Ví dụ tiêu biểu** kèm biến đổi trung gian rõ ràng. Tự động dọn lỗi chính tả, mất khoảng trắng hoặc cột thừa từ slide gốc.
- **Không ép số trang:** Không cắt xén nội dung hay thu nhỏ chữ chỉ để đạt một con số trang cố định. Số lượng slide tự tăng tự nhiên theo lượng kiến thức của file gốc.
- **Hệ màu 2 tông kỷ luật:** Chỉ dùng đúng 2 màu chủ đạo (`#0F8A7E` và `#1F77B4`) trên nền trắng `#FFFFFF`, chữ chính màu than `#1E293B`. Mọi đường gạch ngang (`\rule`) chỉ dùng **một màu duy nhất** (`#1F77B4`), tuyệt đối không chia đôi hai màu trên một đường kẻ.
- **Box vuông vức 2 hình chữ nhật liền mạch:** Tiêu đề nền đậm chữ trắng (công thức toán bên trong tự chuyển sang trắng) áp sát trực tiếp phần thân nền nhạt `~9%` — **không viền ngoài, không bo tròn, không khe hở, không đường kẻ giữa**.
- **Đồ thị & hình minh họa vector (`figbar`):** Tái tạo hình vẽ minh họa từ file gốc bằng `pgfplots` / `TikZ`, đặt trong khung `figbar` đồng bộ thiết kế thanh trái mảnh `2.2pt` như `notebar`. Nền công thức nổi và nhãn đồ thị luôn trong suốt (`fill=none`), không tạo mảng trắng đè lên nền màu hay đường cong.
- **Điều hướng chuẩn PDF reader:** Có Slide 1 (Bìa), Slide 2 (Mục lục 2 cột bấm nhảy tới từng phần), cây **PDF Bookmarks 2 cấp** chuẩn Unicode cho Foxit PDF / Adobe Reader, và Slide cuối tổng kết 1 trang kèm checklist **"Lỗi hay mất điểm"**.
- **Tự kiểm định thị giác (Visual QA 160 DPI):** Agent tự biên dịch `xelatex` 2 lần, kiểm tra log sạch lỗi/tràn khung, kiểm tra outline bookmark và xuất PNG 160 DPI để soi trực tiếp từng trang (đặc biệt soi toàn độ phân giải các slide có đồ thị) trước khi bàn giao PDF.

---

## Hệ thống thiết kế & File mẫu

Skill cung cấp sẵn bộ thành phần Beamer chuẩn hóa trong [`references/beamer-template.tex`](./references/beamer-template.tex) và file PDF mẫu 3 trang đầy đủ mọi thành phần tại [`resources/sample-reference.pdf`](./resources/sample-reference.pdf):

| Thành phần | Môi trường / Lệnh | Màu mặc định | Quy cách thiết kế |
| :--- | :--- | :--- | :--- |
| **Định nghĩa / Công thức / Quy trình** | `defbox` | `#1F77B4` (`BlueMain`) | 2 hình chữ nhật xếp dọc khít nhau: đầu đậm chữ trắng + thân nhạt `9%` |
| **Định lý / Tiêu chuẩn / Quy tắc** | `thmbox` | `#0F8A7E` (`TealMain`) | 2 hình chữ nhật xếp dọc khít nhau: đầu đậm chữ trắng + thân nhạt `9%` |
| **Ví dụ giải bài** | `exbox` | `BlueMain` hoặc `TealMain` | Chọn màu linh hoạt để cân bằng 2 cột liền kề |
| **Ghi chú / Lưu ý nhanh** | `notebar` | `TealMain` hoặc `BlueMain` | 2 hình chữ nhật xếp ngang: thanh trái mảnh `2.2pt` + thân nhạt `9%` |
| **Hình vẽ / Đồ thị minh họa** | `figbar` | `BlueMain` hoặc `TealMain` | Bố cục ngang y hệt `notebar` (thanh trái `2.2pt`), đồ thị `pgfplots`/`TikZ` 2 màu |
| **Tiêu đề slide & Gạch ngang** | `frametitle` | `#0F8A7E` + `#1F77B4` | Badge số mục màu `#0F8A7E`, đường gạch ngang `\rule` đơn sắc `#1F77B4` |
| **Chân trang (Footer)** | `footline` | `#1F77B4` | Căn thẳng hàng tuyệt đối với lề thân bài `7mm` trái/phải, badge số trang `n / N` |

> **Xem nhanh file mẫu:** Mở [`resources/sample-reference.pdf`](./resources/sample-reference.pdf) (3 trang) để kiểm tra trực quan trang bìa, mục lục bấm nhảy, đầy đủ `defbox` / `thmbox` / `exbox` / `notebar` / `figbar`, đường gạch ngang đơn sắc, chân trang `7mm` và cây PDF Bookmarks 2 cấp.

---

## Cài đặt

Bạn có thể cài đặt bằng cách sao chép thư mục `pdf-knowledge-slide-summary` hoặc dùng gói `.skill` đi kèm tùy theo nền tảng Agent đang sử dụng.

### Antigravity

- **Cài dùng chung cho toàn máy (Global):**
  ```powershell
  Copy-Item -Recurse ".\pdf-knowledge-slide-summary" "$HOME\.gemini\config\skills\pdf-knowledge-slide-summary"
  ```
  *(Trên macOS / Linux: `cp -r ./pdf-knowledge-slide-summary ~/.gemini/config/skills/pdf-knowledge-slide-summary`)*

- **Cài riêng theo dự án (Workspace):**
  ```powershell
  Copy-Item -Recurse ".\pdf-knowledge-slide-summary" ".\.agents\skills\pdf-knowledge-slide-summary"
  ```

### Claude Code / Claude Skills (`.skill`)

- Sao chép trực tiếp thư mục skill vào thư mục kỹ năng:
  - Global: `~/.claude/skills/pdf-knowledge-slide-summary/`
  - Theo dự án: `.claude/skills/pdf-knowledge-slide-summary/`
- Hoặc import trực tiếp file đóng gói `pdf-knowledge-slide-summary.skill` trong các giao diện hỗ trợ cài đặt Skill từ tệp `.skill`.

### Agent khác hỗ trợ chuẩn `SKILL.md` (Codex, Cursor, OpenCode, ...)

Sao chép toàn bộ thư mục `pdf-knowledge-slide-summary` vào thư mục `skills/` mà công cụ của bạn cấu hình để quét file `SKILL.md`.

---

## Yêu cầu môi trường

Để Agent tự biên dịch `.tex`, kiểm tra bookmark và chạy QA hình ảnh trơn tru, máy cần cài sẵn:

| Công cụ / Thư viện | Mục đích sử dụng |
| :--- | :--- |
| **TeX Live hoặc MiKTeX** | Chứa `xelatex` cùng các gói `beamer`, `fontspec`, `tcolorbox`, `tikz`, `pgfplots`, `bookmark`, `booktabs` |
| **Poppler (`pdfinfo`, `pdftoppm`)** | Đọc metadata số trang và render toàn bộ slide sang PNG 160 DPI để kiểm định hình ảnh |
| **Python 3 (`pypdf`, `Pillow`)** | Trích xuất văn bản slide gốc, kiểm tra cây PDF Bookmarks tiếng Việt và ghép bảng kiểm tra nhanh |
| **Font Unicode tiếng Việt** | Mặc định dùng `Segoe UI` (có sẵn trên Windows); trên macOS/Linux có thể đổi sang `Noto Sans`, `Inter` hoặc `DejaVu Sans` |

---

## Cách sử dụng

Chỉ cần đính kèm hoặc trỏ đường dẫn tới file PDF cần tóm gọn và gọi bằng ngôn ngữ tự nhiên (tiếng Việt hoặc tiếng Anh):

```text
Tóm gọn file "C:\Users\ADMIN\Documents\Giai tich 1\Calculus1-chapter5-new.pdf" thành slide kiến thức trọng tâm định lý, định nghĩa, ví dụ giải bài và đồ thị minh họa. Lưu PDF đầu ra vào "C:\Users\ADMIN\Documents\Slide_kienthuc".
```

**Đổi cặp 2 màu chủ đạo theo ý muốn:**

```text
Áp dụng skill pdf-knowledge-slide-summary cho file "bai-giang-chuong-3.pdf", dùng cặp 2 màu #1D4ED8 và #0D9488, lưu vào thư mục "Slide_ontap".
```

**Prompt tiếng Anh:**

```text
Condense "lecture-04.pdf" into a 16:9 Beamer study deck using pdf-knowledge-slide-summary, preserving all key definitions, theorems, worked examples, diagrams, and PDF bookmarks.
```

---

## Quy trình hoạt động

Khi được kích hoạt, Agent thực thi lần lượt 6 bước được quy định trong [`SKILL.md`](./SKILL.md):

1. **Khảo sát tài liệu gốc:** Đọc thông số bằng `pdfinfo`, trích xuất text bằng `pypdf` và render các trang có bảng biểu/đồ thị phức tạp sang PNG để nắm trọn nội dung cùng mọi hình vẽ (`Hình ...`).
2. **Lập dàn ý slide & cây Bookmark:** Phân bổ nội dung vào các slide thoáng mắt (không giới hạn số trang), liệt kê danh sách đồ thị `pgfplots` / `TikZ` đi kèm và thiết kế cây mục lục 2 cấp (`\section` / `\subsection`).
3. **Sinh mã nguồn `.tex` từ template:** Dựng file trên nền [`references/beamer-template.tex`](./references/beamer-template.tex) trong thư mục tạm, giữ sạch thư mục đầu ra của người dùng.
4. **Biên dịch 2 lần & kiểm tra log + outline:** Chạy `xelatex` 2 lượt để khớp tổng số trang và PDF Bookmarks, xác nhận log có `0` lỗi và đọc lại `outline` bằng `pypdf` để đảm bảo không lỗi font tiếng Việt.
5. **Kiểm định thị giác (Visual QA 160 DPI):** Xuất toàn bộ trang PDF sang PNG 160 DPI, soi kỹ từng trang có đồ thị bằng ảnh độ phân giải đầy đủ để bắt lỗi chồng chữ, mảng nền trắng (`fill=white`), gạch ngang sai màu hoặc lệch lề footer.
6. **Xuất file PDF sạch:** Chỉ sao chép duy nhất file `.pdf` đã đạt chuẩn sang thư mục đích và báo cáo lại kết quả.

---

## Cấu trúc thư mục

```text
pdf-knowledge-slide-summary/
├── README.md                        # Tài liệu giới thiệu và hướng dẫn sử dụng (tiếng Việt)
├── SKILL.md                         # Hướng dẫn quy trình & quy tắc thiết kế cốt lõi cho Agent
├── references/
│   └── beamer-template.tex          # Mẫu preamble LaTeX Beamer (box, màu, gạch ngang, footer 7mm, bookmark)
└── resources/
    └── sample-reference.pdf         # File PDF mẫu 3 trang chuẩn thị giác cho Agent đối chiếu
```

---

## Tùy biến

Mọi thiết lập giao diện đều tập trung ở phần đầu của [`references/beamer-template.tex`](./references/beamer-template.tex):

- **Đổi cặp 2 màu chính:** Sửa mã hex của `TealMain` và `BlueMain`:
  ```latex
  \definecolor{TealMain}{HTML}{0F8A7E}
  \definecolor{BlueMain}{HTML}{1F77B4}
  ```
- **Đổi font chữ tiếng Việt (nhất là trên macOS / Linux):**
  ```latex
  \setsansfont{Segoe UI}
  \setmainfont{Segoe UI}
  ```
- **Điều chỉnh độ rộng khung hay khoảng cách box:** Chỉnh thông số lề `\setbeamersize{text margin left=7mm, text margin right=7mm}` và lưu ý cập nhật đồng bộ `leftskip`/`rightskip` cùng độ rộng `\rule` trong `footline` để chân trang luôn thẳng hàng.
- **Lưu ý khi chỉnh đồ thị / hộp:** Luôn giữ `fill=none` trên các nhãn chữ và công thức đóng khung (`\fboxhl`) bên trong box nền nhạt để tránh tạo vệt trắng đè lên nền hoặc đường đồ thị.

---

> Chi tiết đầy đủ các quy tắc kỹ thuật và danh sách lỗi LaTeX cần tránh được ghi cụ thể trong [`SKILL.md`](./SKILL.md).
