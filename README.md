# Bé Tập Nói: Sách Rau Củ

Sách tranh tương tác song ngữ Việt/Anh cho bé 3–6 tuổi: 14 bạn rau củ, mỗi bạn 6 phần (Mọc ở đâu, Vị của tớ, Bên trong, Giúp bé, Nấu cùng tớ, Mùa vụ), giọng đọc, nhạc nền từng trang và 6 trò chơi (Đố Bé Biết, Nghe Đoán, Ghép Bóng, Ghép Hình, Đếm Số, Bỏ Giỏ Đi Chợ).

## Đóng gói app Android

Source web: `index.html` + thư mục `assets/` (chạy offline). Đóng gói bằng WebView + Google Play Billing — xem yêu cầu chi tiết trong `prompt-aistudio.txt`.

- Sản phẩm mua trong app: `sach_rau_cu_full_39k` (non-consumable, 39.000đ, mua một lần)
- Cầu nối JS: `AndroidBilling.purchase(productId)`, `AndroidBilling.restorePurchases()`
- Callback: `window.onPurchaseSuccess()`, `window.onPurchaseFailed()`
- Miễn phí: 3 trang đầu Cà Rốt, Cà Chua, Bông Cải Xanh + trò Đố Bé Biết. Mua gói mở hết 14 bạn + 6 trò + tô màu.
- Icon: `app-icon-v2-512.png`
