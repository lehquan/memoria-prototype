# Memoria — Quản lý dữ liệu & quy trình duyệt nội dung (22/12/2026)

## Nguyên tắc
AI không bao giờ publish trực tiếp. Mọi nội dung đi qua trạng thái:
Ý tưởng → AI soạn nháp → Chờ duyệt nguồn → Chờ duyệt nội dung → Đã duyệt → Đã xuất bản → Cần cập nhật.
Chỉ Quân (hoặc biên tập viên được Quân cấp quyền) mới chuyển sang Đã duyệt/Đã xuất bản.

## Mô hình dữ liệu (structured, không phải bài viết tự do)
- Event (sự kiện): tên VI/EN, loại (chiến tranh/chính trị/văn hóa/nhân vật), ngày bắt đầu/kết thúc, độ chắc chắn của ngày, thời kỳ, địa điểm, tóm tắt 60 giây VI/EN, bài sâu VI/EN theo chương, quick facts, timeline con, nhân vật liên quan, bộ sưu tập, trạng thái duyệt, người duyệt, ngày duyệt.
- Figure (nhân vật): tên, năm sinh/mất, vai trò, thời kỳ, tiểu sử VI/EN, sự kiện liên quan, gia phả, chân dung.
- Era (thời kỳ): tên, khoảng năm, giới thiệu, dấu mốc.
- Collection (bộ sưu tập): tên, mô tả, danh sách sự kiện/nhân vật, giá gói.
- Source (nguồn): tên, nhà xuất bản/tác giả, năm, link, loại (sử liệu gốc/nghiên cứu/bảo tàng/báo), độ tin cậy, ghi chú. Mỗi khẳng định quan trọng trong bài gắn source ID → tự sinh trích dẫn [1]–[n].
- Claim (khẳng định tranh cãi): nội dung, các quan điểm, nguồn từng quan điểm, kết luận của Memoria → myth-versus-evidence.
- Media (hình ảnh): file, loại (illustration/bản đồ/infographic/ảnh tư liệu), tác giả, giấy phép, alt text VI/EN, prompt/phong cách, trạng thái duyệt hình.
- OnThisDay: ngày/tháng, sự kiện, thẻ 60 giây, hình thẻ.
- ReviewLog: ai duyệt, khi nào, ghi chú sửa, phiên bản.

## Lựa chọn platform
### 1. Sanity (khuyến nghị giai đoạn đầu)
- Headless CMS hosted, Studio tùy biến theo schema, visual editing/preview.
- Free: 20 seats, 10.000 documents, 100GB assets; Growth $15/seat/tháng.
- Ưu: không vận hành server, schema linh hoạt cho Event/Figure/Source/Claim, API tốt, AI agent/MCP hỗ trợ nhập nháp.
- Nhược: dữ liệu ở cloud của Sanity (export được), approval workflow tự dựng bằng trạng thái + quyền, free plan vai trò hạn chế.

### 2. Payload CMS (khuyến nghị nếu muốn sở hữu dữ liệu)
- MIT, tự host, cài trong Next.js, dữ liệu Postgres/Supabase của Quân.
- Ưu: sở hữu hoàn toàn, không phí licence, drafts/versions sẵn.
- Nhược: tự vận hành, approval workflow nâng cao thuộc Enterprise; tự dựng bằng trạng thái + hooks.

### 3. Directus
- Admin trên SQL database sẵn có, approval stages qua permissions, free self-host dưới ngưỡng doanh thu.
- Ưu: dữ liệu SQL của mình, workflow duyệt tốt.
- Nhược: tự vận hành, licence BSL.

### 4. Notion/Airtable (chỉ giai đoạn soạn thảo)
- Quân đã có Notion. Dùng làm bàn soạn/duyệt ban đầu, nhưng không làm database chính thức: quan hệ dữ liệu yếu, API chậm, khó versioning/trích nguồn theo claim.

## Kiến trúc đề xuất
- Frontend: Next.js/Astro trên Vercel (Quân đã có Vercel + GitHub).
- CMS: Sanity giai đoạn 1 (nhanh, miễn phí), schema thiết kế để export/migrate sang Payload+Supabase sau nếu cần sở hữu.
- AI (Muse) chỉ ghi vào trạng thái “AI soạn nháp”, kèm nguồn; không có quyền publish.
- Quân duyệt trong Studio với preview đúng giao diện thật; duyệt xong mới publish, website tự cập nhật qua webhook.
- Backup: export dataset định kỳ về GitHub/private storage.

## Quy trình duyệt 1 dossier
1. Chọn sự kiện từ danh sách 58, tạo Event rỗng.
2. AI sưu tầm nguồn → tạo Source records + đề cương + claim tranh cãi.
3. Quân duyệt đề cương/nguồn.
4. AI viết nháp VI, gắn source ID từng đoạn, tạo illustration/bản đồ (Media chờ duyệt hình).
5. Quân đọc preview, sửa/ghi chú, duyệt nội dung + hình.
6. Dịch EN (AI nháp, Quân duyệt thuật ngữ).
7. Publish; sinh infographic 4:5 + thẻ mạng xã hội từ dữ liệu đã duyệt.
8. ReviewLog lưu mọi lần duyệt/sửa.

## Việc cần quyết
- Sanity (nhanh, hosted) hay Payload+Supabase (sở hữu, tự vận hành)?
- Ai duyệt ngoài Quân trong tương lai (biên tập viên/cộng tác viên)?
- Mức độ chi tiết claim-level citation ngay từ đầu hay theo đoạn?
