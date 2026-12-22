# Repo Collection

Bộ sưu tập các repo GitHub hữu ích trong dự án tại FOXAI và cá nhân, trình bày dạng trang web tĩnh để dễ tra cứu theo chủ đề, danh mục, thẻ (tag), ngôn ngữ và số sao.

**Xem trực tuyến:** https://hoanglong8.github.io/repo_collection/

## Nguồn dữ liệu

Dữ liệu được tổng hợp từ hai kho repo:

- [Kho Repo của Phan Đông Giang](https://phandonggiang.com/kho-repo) (phandonggiang.com/kho-repo), crawl ngày 14/12/2026, 1.075 repo.
- [Kho Repo của Tuấn IT](https://tuanitz.com/kho-repo) (tuanitz.com/kho-repo), crawl ngày 21/12/2026, 1.224 repo, bổ sung mô tả tiếng Việt, danh mục (34 nhóm) và thẻ lọc.

Hai nguồn được gộp và khử trùng theo `owner/repo` ngày 22/12/2026: tổng **1.256 repo** (181 repo mới từ tuanitz, 1.043 repo trùng được bổ sung metadata, giữ số sao lớn hơn). Mỗi repo gồm tên, liên kết GitHub, mô tả, mô tả tiếng Việt, số sao, ngôn ngữ chính, nhãn chủ đề, danh mục và thẻ. File dữ liệu nằm tại `data/repos.json`.

Trang web lọc được theo chủ đề, danh mục, thẻ, ngôn ngữ, tìm kiếm theo tên/mô tả/thẻ và sắp xếp theo số sao hoặc tên.

## Cập nhật hàng tuần

Danh sách được làm mới tự động hàng tuần: crawl lại trang nguồn, so số lượng và nội dung, sinh lại `data/repos.json` rồi commit và push lên nhánh `main`. GitHub Pages tự động xuất bản lại trang sau mỗi lần push.
