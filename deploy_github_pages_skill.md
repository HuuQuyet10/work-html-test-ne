---
name: deploy-github-pages
description: >
  Skill giúp triển khai (deploy) các file tĩnh (HTML, CSS, JS) lên GitHub Pages một cách tự động.
  AI Agent sẽ hỏi thông tin, tự động cài đặt và cấu hình GitHub CLI (nếu chưa có), khởi tạo Git, tạo repo và đẩy code.
---

# Deploy GitHub Pages

Skill này cung cấp kịch bản (workflow) để AI Agent tự động hóa toàn bộ quá trình đưa một trang web tĩnh từ thư mục hiện tại lên GitHub Pages. Nếu máy người dùng chưa có công cụ GitHub CLI, AI sẽ tự động cài đặt và hướng dẫn đăng nhập.

## Các bước thực hiện

### Bước 1: Hỏi thông tin từ người dùng
Ngay khi kích hoạt skill, AI Agent PHẢI dừng lại và hỏi người dùng 2 câu hỏi:
1. **Tên dự án là gì?** (Dùng làm tên repository trên GitHub).
2. **URL path muốn đặt là gì?** (Thường lấy luôn tên dự án. URL sau này sẽ là `https://<username>.github.io/<url_path>`).

*Chỉ chuyển sang Bước 2 sau khi người dùng trả lời xong.*

### Bước 2: Kiểm tra, Cài đặt và Đăng nhập GitHub CLI (`gh`)
AI Agent sử dụng terminal (PowerShell) để thực hiện:
1. **Kiểm tra cài đặt:** Chạy lệnh `Get-Command gh -ErrorAction SilentlyContinue`.
2. **Cài đặt tự động:** Nếu lệnh trên không trả về kết quả (chưa cài), hãy tự động chạy lệnh:
   `winget install --id GitHub.cli -e --source winget`
   *(Nếu cần, có thể phải restart terminal/session để hệ thống nhận diện lệnh `gh` sau khi cài).*
3. **Kiểm tra đăng nhập:** Chạy lệnh `gh auth status`.
4. **Đăng nhập:** Nếu chưa đăng nhập, chạy `gh auth login -w -p https`. Lệnh này sẽ sinh ra một mã xác thực (One-time code) và mở trình duyệt. Hãy lấy mã xác thực đó, in ra màn hình cho người dùng, và dừng lại yêu cầu người dùng dán mã đó vào trình duyệt để login. Chờ người dùng xác nhận đã login xong mới đi tiếp.

### Bước 3: Khởi tạo và chuẩn bị Code (Git)
Dùng command line thực hiện tại thư mục hiện tại:
1. Chạy `git init` để khởi tạo repository.
2. Chạy `git add .` để thêm toàn bộ file html, css, js vào Git.
3. Chạy `git commit -m "Deploy to GitHub Pages"` để lưu (commit) trạng thái.
4. Chạy `git branch -M main` để đổi tên nhánh mặc định.

### Bước 4: Đẩy code lên GitHub
1. Lấy username của tài khoản hiện tại: `gh api user -q .login`
2. Tạo repository mới và liên kết tự động:
   `gh repo create <tên_dự_án_hoặc_url_path> --public --source=. --remote=origin --push`

### Bước 5: Chuyển sang cấu hình GitHub Pages
Đẩy code sang nhánh `gh-pages` để GitHub tự động sinh ra trang web tĩnh:
1. Chạy `git checkout -b gh-pages` để tạo nhánh `gh-pages`.
2. Chạy `git push -u origin gh-pages` để đẩy lên GitHub.

### Bước 6: Trả về kết quả
1. Thông báo tiến trình deploy thành công.
2. Trả về link website theo dạng: `https://<username>.github.io/<url_path>`
3. Nhắc nhẹ người dùng: "GitHub Pages có thể cần khoảng 1-2 phút ở lần đẩy đầu tiên để build. Nếu bạn click vào mà bị lỗi 404, vui lòng chờ một lát và f5 lại."
