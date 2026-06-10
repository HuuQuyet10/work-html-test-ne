---
name: deploy-github-pages
description: >
  Skill giúp triển khai (deploy) các file tĩnh (HTML, CSS, JS) lên GitHub Pages một cách tự động.
  AI Agent sẽ hỏi người dùng thông tin dự án, khởi tạo Git, đẩy code lên GitHub và kích hoạt GitHub Pages.
---

# Deploy GitHub Pages

Skill này cung cấp kịch bản (workflow) để AI Agent tự động hóa quá trình đưa một trang web tĩnh từ thư mục hiện tại (gồm HTML, CSS, JS) lên GitHub Pages và trả về link hoạt động.

## Các bước thực hiện

### Bước 1: Hỏi thông tin từ người dùng
Ngay khi kích hoạt skill, AI Agent PHẢI dừng lại và hỏi người dùng 2 câu hỏi sau:
1. **Tên dự án là gì?** (Tên này sẽ được dùng để tạo repository trên GitHub).
2. **URL path muốn đặt là gì?** (Tên đường dẫn trên url, thường sẽ được dùng làm tên repo luôn để tạo thành dạng `username.github.io/url_path`).

*Lưu ý: Chỉ chuyển sang Bước 2 khi người dùng đã trả lời đầy đủ.*

### Bước 2: Khởi tạo và chuẩn bị Code
Dùng command line để thực hiện tại thư mục hiện tại:
1. Đảm bảo thư mục có chứa file html, css, js.
2. Chạy `git init` để khởi tạo git repository (nếu chưa có).
3. Chạy `git add .` để thêm toàn bộ file.
4. Chạy `git commit -m "Deploy to GitHub Pages"` để commit code.
5. Chạy `git branch -M main` để đổi tên nhánh mặc định thành `main`.

### Bước 3: Đẩy code lên GitHub
Sử dụng GitHub CLI (`gh`) - công cụ này giả định đã được cài đặt và login trên máy người dùng:
1. Lấy username hiện tại bằng lệnh: `gh api user -q .login`
2. Tạo repository mới trên GitHub và thiết lập remote:
   `gh repo create <tên_dự_án_hoặc_url_path> --public --source=. --remote=origin --push`
   *(Thay bằng tên dự án / url path người dùng đã cung cấp ở Bước 1)*

### Bước 4: Chuyển sang dạng GitHub Pages
Để website chạy được trên GitHub Pages, cách đơn giản và phổ biến nhất với web tĩnh là đẩy code sang nhánh `gh-pages`:
1. Chạy `git checkout -b gh-pages` để tạo và chuyển sang nhánh `gh-pages`.
2. Chạy `git push -u origin gh-pages` để đẩy code của nhánh này lên GitHub. GitHub sẽ tự động nhận diện nhánh `gh-pages` để host website tĩnh.

*(Ngoài ra có thể dùng API của GitHub để cấu hình trực tiếp: `gh api --method POST -H "Accept: application/vnd.github+json" /repos/<username>/<tên_dự_án>/pages -f source[branch]=main -f source[path]=/` nếu nhánh chính là main)*

### Bước 5: Trả về kết quả
1. Tạo đường link GitHub Pages theo format: `https://<username>.github.io/<url_path>`
2. Thông báo cho người dùng rằng quá trình deploy đã thành công.
3. In ra link của trang web để người dùng có thể click vào xem trực tiếp.
   *Lưu ý nhỏ với người dùng: GitHub Pages có thể mất khoảng 1-2 phút ở lần đầu tiên để build và hiển thị giao diện, nếu vào link bị lỗi 404 thì hãy đợi một chút và reload.*
