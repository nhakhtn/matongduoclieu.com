# Kế hoạch phát triển matongduoclieu.com

**Mục tiêu:** trở thành nguồn thông tin tiếng Việt đáng tin cậy về **mật ong và dược liệu** (sâm, nhung hươu, quế…), thu hút khách từ Google, rồi dẫn khách sang khoảng 10 sản phẩm trên Shopee ở trang Sản phẩm.

**Nguyên tắc:** Google xếp nội dung sức khoẻ vào nhóm YMYL ("Your Money or Your Life"), nên chỉ thắng được nếu nội dung **sâu, chính xác, có nguồn, có người chịu trách nhiệm**. Ưu tiên chất lượng hơn số lượng, nhưng phải đều đặn.

Trạng thái: ✅ xong · 🔄 đang làm · ⬜ chưa làm · 🙋 cần bạn cung cấp

---

## Giai đoạn 1: Nền kỹ thuật SEO

| # | Việc | Trạng thái |
|---|---|---|
| 1.1 | Thẻ `canonical`, Open Graph, Twitter card (chia sẻ Facebook/Zalo có ảnh và tiêu đề) | ✅ |
| 1.2 | Dữ liệu cấu trúc JSON-LD: `WebSite`, `Organization`, `Article`, `BreadcrumbList` | ✅ |
| 1.3 | Chuyển hướng 301: `http` → `https`, `www` → tên miền chính | ✅ |
| 1.4 | Ảnh WebP có `width`/`height` (nhẹ hơn, không giật bố cục) | ✅ |
| 1.5 | Favicon, `lastmod` trong sitemap | ✅ |
| 1.6 | Chuyên mục **Mật ong** / **Dược liệu**: trang `/chu-de/...`, breadcrumb | ✅ |
| 1.7 | Bảng sản phẩm có link Shopee, link mua đi qua `/mua/:slug` để đếm lượt bấm | ✅ |
| 1.8 | Hỗ trợ thẻ xác minh Google Search Console | ✅ |

## Giai đoạn 2: Độ tin cậy (E-E-A-T)

| # | Việc | Trạng thái |
|---|---|---|
| 2.1 | Trang **Giới thiệu** thật: ai đứng sau site, câu chuyện, nguồn hàng | ✅ |
| 2.2 | Tên tác giả, người duyệt chuyên môn (nếu có) hiển thị ở mỗi bài | ✅ |
| 2.3 | Trang **Chính sách biên tập**: cách nghiên cứu, nguồn tham khảo, cập nhật | ✅ |
| 2.4 | Trang **Miễn trừ trách nhiệm y khoa** và **Công khai liên kết tiếp thị** (Shopee affiliate) | ✅ |
| 2.5 | Thông tin liên hệ rõ ràng (số điện thoại/Zalo, email, địa chỉ nếu có) | ✅ |

## Giai đoạn 3: Nội dung

Mô hình **cụm chủ đề**: mỗi chủ đề lớn có một bài trụ cột dài và sâu, xung quanh là các bài vệ tinh trả lời câu hỏi cụ thể, tất cả liên kết qua lại với nhau.

**Nguồn Đông y:** mọi nội dung y học cổ truyền tham khảo từ [Hội Đông y Việt Nam](https://hoidongy.org.vn/), kết hợp sách chuyên ngành (Đỗ Tất Lợi). **Tác giả:** Nguyễn Đoàn Đức Nhã.

**Nhịp độ đề xuất:** 2–3 bài mỗi tuần. Mỗi bài đều qua quy trình: nghiên cứu nguồn → viết → ảnh có giấy phép → xuất bản → liên kết nội bộ.

### Cụm Mật ong (trụ cột: "Mật Ong!" ✅)
- ✅ Mật ong bạc hà Hà Giang (`content/posts/mat-ong-bac-ha.md`)
- ✅ Mật ong hoa vải (`content/posts/mat-ong-hoa-vai.md`)
- ✅ Mật ong kết tinh có phải mật giả? (`content/posts/mat-ong-ket-tinh.md`)
- ✅ Gác kèo ong: nghề ăn ong ở rừng tràm U Minh (`content/posts/mat-ong-u-minh.md`)
- ✅ Mật ong hoa nhãn Hưng Yên (`content/posts/mat-ong-hoa-nhan.md`)
- ✅ Mật ong hoa cà phê Tây Nguyên (`content/posts/mat-ong-hoa-ca-phe.md`)
- ✅ Các mẹo thử mật ong thật giả: mẹo nào đúng, mẹo nào sai (`content/posts/cach-thu-mat-ong-that-gia.md`)
- ✅ Mật ong và trẻ dưới 1 tuổi (`content/posts/tre-duoi-1-tuoi-khong-an-mat-ong.md`)
- ✅ Những chiêu bán mật ong giả ven đường (`content/posts/chieu-ban-mat-ong-gia-ven-duong.md`)
- ✅ Các bài thuốc dân gian từ mật ong (`content/posts/bai-thuoc-dan-gian-tu-mat-ong.md`)
- ✅ Mật ong kỵ gì? (`content/posts/mat-ong-ky-gi.md`)
- ✅ Sâm ngâm mật ong (`content/posts/sam-ngam-mat-ong.md`)
- ✅ Quế và mật ong (`content/posts/que-va-mat-ong.md`)
- ✅ Mật ong trong bào chế Đông y, viên nghệ mật ong (`content/posts/mat-ong-trong-bao-che-dong-y.md`)
- ✅ Mật ong cho người tiểu đường (`content/posts/mat-ong-cho-nguoi-tieu-duong.md`)
- ✅ Ong dú: nuôi ong không kim làm cảnh, mật ong dú (`content/posts/ong-du.md`)
- ✅ Mật ong rừng hay mật ong nuôi (`content/posts/mat-ong-rung-va-mat-ong-nuoi.md`)
- ✅ Sữa ong chúa, phấn hoa, keo ong (`content/posts/sua-ong-chua-phan-hoa-keo-ong.md`)
- ✅ Mật ong pha nước nóng có hỏng không? Mật ong có hết hạn không? (`content/posts/mat-ong-nuoc-nong.md`)

### Cụm Dược liệu (mỗi vị một bài trụ cột)
- ✅ **Nhân sâm**: "Nhân Sâm: Huyền Thoại Của Rễ Cây Hình Người" (`content/posts/nhan-sam.md`)
  - ✅ Vệ tinh: Hồng sâm và bạch sâm (`content/posts/hong-sam.md`)
  - ✅ Vệ tinh: Ngậm sâm giữ hơi, thang bổ nào cũng có sâm (`content/posts/sam-trong-dan-gian.md`)
- ✅ **Nhung hươu**: "Nhung Hươu: Báu Vật Từ Chiếc Sừng Mùa Xuân" (`content/posts/nhung-huou.md`)
- ✅ **Quế**: "Quế: Hương Thơm Của Những Con Đường Gia Vị" (`content/posts/que.md`)
- ✅ **Đông trùng hạ thảo**: "Đông Trùng Hạ Thảo: Con Sâu Đắt Hơn Vàng Và Những Điều Ít Ai Kể" (`content/posts/dong-trung-ha-thao.md`)
- ✅ **Linh chi**: "Nấm Linh Chi: Từ Tiên Thảo Trong Truyền Thuyết Tới Chiếc Nấm Trồng Trên Mùn Cưa" (`content/posts/linh-chi.md`)
- ✅ **Gừng**: "Gừng: Củ Rễ Cay Nồng Đi Khắp Năm Châu" (`content/posts/gung.md`)
- ✅ **Tam thất**: "Tam Thất: Củ Thuốc Vàng Không Đổi Của Núi Cao Phía Bắc" (`content/posts/tam-that.md`)
- ✅ **Nghệ**: "Nghệ: Củ Vàng Đắng Cay Và Những Lời Thổi Phồng Về Curcumin" (`content/posts/nghe.md`)
- Hà thủ ô đỏ, cam thảo, táo đỏ, kỷ tử
- Bài nối hai cụm: ✅ "Mật ong trong bào chế Đông y", ✅ "Sâm ngâm mật ong", ✅ "Quế và mật ong"; còn có thể viết "Gừng mật ong"…

## Giai đoạn 4: Sản phẩm Shopee

> ▶ Đã bắt đầu lại (16/10/2026): thêm dần sản phẩm vào `db/products.sql`.

| # | Việc | Trạng thái |
|---|---|---|
| 4.1 | Chọn khoảng 10 sản phẩm, lấy link affiliate Shopee (nguồn hàng: Shopee) | ✅ 10/10 (9 đang hiện) — danh sách trong `db/products.sql` |
| 4.2 | Thẻ sản phẩm: ảnh, mô tả ngắn, giá tham khảo, nút "Mua trên Shopee" (link `rel="sponsored nofollow"`) | ✅ |
| 4.3 | Gắn sản phẩm liên quan vào cuối từng bài viết | ✅ |
| 4.4 | Thống kê lượt bấm mua theo sản phẩm | 🔄 Đã đếm lượt bấm trong D1, chưa có trang xem thống kê |

## Giai đoạn 4b: Trang quản trị nội dung ✅

Bài viết, chuyên mục, sản phẩm, danh mục sản phẩm, trang tĩnh, lời nhắn, đổi mật khẩu (`/quan-tri`). Database là nơi lưu chính.

## Giai đoạn 5: Đưa lên Google và đo lường

| # | Việc | Trạng thái |
|---|---|---|
| 5.1 | Xác minh site trong Google Search Console, gửi sitemap | 🙋 |
| 5.2 | Theo dõi từ khoá, số lần hiển thị và lượt bấm từ Google mỗi tháng | 🔄 Đã gắn Google Analytics (G-FGW7899KE4, 26/10/2026) |
| 5.3 | Fanpage, nhóm Zalo, chia sẻ bài viết để có người đọc và backlink đầu tiên | 🙋 |

## Kỳ vọng thời gian

- **Tháng 1–2:** Google bắt đầu lập chỉ mục; từ khoá ngách (gác kèo ong, cam thảo chích mật…) có thể xuất hiện.
- **Tháng 3–6:** cụm chủ đề đủ dày (khoảng 30–50 bài) thì thứ hạng ổn định hơn.
- **Từ khoá lớn** ("mật ong", "nhân sâm") cạnh tranh với Long Châu, Vinmec: cần từ một năm trở lên và backlink.
