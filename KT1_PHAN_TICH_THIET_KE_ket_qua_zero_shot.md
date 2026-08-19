# BAOHANHAI — XÁC ĐỊNH ACTOR VÀ CHỨC NĂNG BẰNG ZERO-SHOT (KT1)

> **Kết quả thực thi prompt "Xác định actor và chức năng bằng Zero-Shot"**, với đề tài: **Hệ thống quản lý bảo hành sản phẩm có tích hợp AI (BaoHanhAI)**.

| Thông tin | Giá trị |
|---|---|
| Đề tài | Xác định actor và chức năng chính của BaoHanhAI |
| Kỹ thuật prompt | **Zero-Shot Prompting** — yêu cầu trực tiếp, không cung cấp ví dụ mẫu |
| Loại tài liệu | Phân tích actor + chức năng (đầu vào cho thiết kế use case) |
| Ngày | 09/08/2026 |
| Liên hệ | Nhất quán với `KT1_PHAN_TICH_THIET_KE.md` (actor, RBAC, 5 trạng thái, 3 chức năng AI) |

---

## 0. Cấu trúc prompt đã sử dụng (Zero-Shot)

> **Zero-Shot Prompting**: mô hình nhận nhiệm vụ **trực tiếp, không có bất kỳ ví dụ mẫu nào** — dựa hoàn toàn vào mô tả bối cảnh và hiểu biết sẵn có của mô hình. Ràng buộc "Không tự thêm actor hoặc chức năng" là **lời chặn hallucination** quan trọng trong kỹ thuật này.

```text
Bạn là chuyên viên phân tích hệ thống. Dựa trên mô tả sau, hãy xác định actor và
chức năng chính cho hệ thống quản lý bảo hành sản phẩm có tích hợp AI.

Bối cảnh:
- Doanh nghiệp bán thiết bị cần quản lý phiếu bảo hành, sản phẩm, khách hàng,
  trung tâm xử lý, trạng thái sửa chữa và lịch sử lỗi.
- Người dùng gồm quản lý, nhân viên tiếp nhận và kỹ thuật viên.
- Hệ thống có các chức năng quản lý: đăng nhập, phân quyền, quản lý sản phẩm và
  thời hạn bảo hành, quản lý khách hàng, tạo phiếu bảo hành và kiểm tra điều
  kiện, phân công kỹ thuật viên, cập nhật trạng thái, tra cứu lịch sử bảo hành,
  thống kê lỗi phổ biến, xuất báo cáo.
- Hệ thống có chức năng AI: phân loại lỗi từ mô tả của khách, tóm tắt lịch sử
  bảo hành, sinh thông báo cập nhật tiến độ.
- Kỹ thuật viên đánh giá phạm vi bảo hành (BR5) và đề xuất từ chối (REJECTED)
  kèm lý do khi lỗi ngoài phạm vi bảo hành.
- Đề xuất từ chối cần Human Review của quản lý hoặc nhân viên tiếp nhận.
- Nhân viên tiếp nhận bàn giao sản phẩm cho khách (phiếu COMPLETED/REJECTED)
  và ghi nhận thời điểm bàn giao thực tế (handed_over_at).

Yêu cầu:
1. Liệt kê actor.
2. Với mỗi actor, liệt kê các chức năng phù hợp.
3. Chỉ ra chức năng nào cần phân quyền chặt chẽ.
4. Không tự thêm actor hoặc chức năng ngoài bối cảnh trên.

Định dạng đầu ra:
- Bảng actor - mục tiêu - chức năng.
- Danh sách chức năng cần bảo vệ quyền truy cập.
```

---

## 1. Bảng actor – mục tiêu – chức năng

> Chỉ sử dụng đúng 3 actor và các chức năng đã nêu trong bối cảnh, **không thêm mới**.

| Actor | Mục tiêu | Chức năng phù hợp |
|---|---|---|
| **Quản lý** (MANAGER) | Giám sát toàn bộ hoạt động bảo hành, ra quyết định dựa trên số liệu thống kê | Đăng nhập; phân quyền; quản lý sản phẩm và thời hạn bảo hành; xem thông tin khách hàng; phân công kỹ thuật viên; tra cứu lịch sử bảo hành; thống kê lỗi phổ biến; xuất báo cáo; Human Review đề xuất từ chối (BR5) |
| **Nhân viên tiếp nhận** (RECEPTIONIST) | Tiếp nhận sản phẩm, tạo phiếu bảo hành nhanh và chính xác, giữ khách hàng cập nhật tiến độ | Đăng nhập; tạo phiếu bảo hành và kiểm tra điều kiện; quản lý khách hàng; phân công kỹ thuật viên; bàn giao sản phẩm (ghi `handed_over_at`); tra cứu lịch sử bảo hành; phân loại lỗi (AI — review); sinh thông báo cập nhật tiến độ (AI — review/chỉnh sửa rồi sử dụng nội dung); Human Review đề xuất từ chối (BR5) |
| **Kỹ thuật viên** (TECHNICIAN) | Kiểm tra và sửa chữa đúng kỹ thuật, ghi nhận kết quả xử lý chính xác | Đăng nhập; cập nhật các trạng thái kỹ thuật hợp lệ (kiểm tra → sửa chữa → hoàn tất); ghi repair log; đánh giá BR5; đề xuất REJECTED kèm lý do; tra cứu lịch sử bảo hành; xem tóm tắt lịch sử (AI) |

### Phân bổ chức năng AI theo actor

| Chức năng AI | Quản lý | NV tiếp nhận | KT viên |
|---|:---:|:---:|:---:|
| Phân loại lỗi từ mô tả khách (CLASSIFY) | – | ✅ (review nhãn gợi ý) | – |
| Tóm tắt lịch sử bảo hành (SUMMARIZE) | – | – | ✅ (xem trước khi sửa) |
| Sinh thông báo cập nhật tiến độ (NOTIFY) | – | ✅ (review/chỉnh sửa rồi sử dụng nội dung để thông báo cho khách) | – |

> Ghi chú: **phân công kỹ thuật viên** gán cho cả Quản lý và Nhân viên tiếp nhận (tùy quy trình từng trung tâm — đã nêu trong `KT1_PHAN_TICH_THIET_KE.md`); đây là điểm nhóm cần chốt khi thiết kế chi tiết.

---

## 2. Danh sách chức năng cần phân quyền chặt chẽ (bảo vệ quyền truy cập)

1. **Phân quyền & quản trị người dùng** — chỉ **Quản lý**; ai được phép phân quyền sai có thể phá vỡ toàn bộ RBAC.
2. **Xuất báo cáo / thống kê lỗi phổ biến** — chỉ **Quản lý**; báo cáo tổng hợp có thể chứa thông tin nhạy cảm của khách hàng và trung tâm.
3. **Quản lý khách hàng** — dữ liệu **PII** (SĐT, email, địa chỉ): phân biệt quyền **xem / thêm-sửa**; ghi nhận ai truy cập (audit) — bảng `audit_logs` tổng quát là **Đề xuất mở rộng**.
4. **Tạo phiếu bảo hành và kiểm tra điều kiện** — chỉ **Nhân viên tiếp nhận**; người ngoài vai trò không được tạo phiếu, tránh lạm dụng quy trình bảo hành.
5. **Cập nhật trạng thái phiếu** — phân quyền **theo trạng thái**: kỹ thuật viên chỉ chuyển RECEIVED → INSPECTING → REPAIRING → COMPLETED (và REPAIRING → INSPECTING khi cần đánh giá lại BR5); bàn giao sản phẩm do NV tiếp nhận thực hiện bằng cách ghi `handed_over_at` (không phải chuyển trạng thái); quyết định từ chối (REJECTED) cần **Human Review** bởi Quản lý/NV tiếp nhận — không cho phép một vai trò tự chuyển mọi trạng thái.
6. **Chức năng AI sinh thông báo tiến độ (NOTIFY)** — chỉ **Nhân viên tiếp nhận**, bắt buộc **review/chỉnh sửa nội dung** trước khi sử dụng để thông báo cho khách (đặc biệt thông báo từ chối); hệ thống chỉ sinh nội dung, **không tự gửi SMS/email** (tích hợp gửi tự động là Đề xuất mở rộng).
7. **Phân công kỹ thuật viên** — giới hạn ở Quản lý/NV tiếp nhận (theo quyết định của nhóm); kỹ thuật viên không tự phân công.

> **Nguyên tắc thực hiện:** kiểm tra quyền ở **backend** (không chỉ ẩn nút trên giao diện); mật khẩu băm an toàn; không có tài khoản "super user" dùng chung. **Cơ chế audit cốt lõi hiện tại:** các sự kiện cốt lõi được audit bằng `ticket_status_history`, `ai_results` và các trường Human Review BR5 (`rejection_*`); bảng `audit_logs` tổng quát là **Đề xuất mở rộng**.

---

## 3. Nhận xét về kỹ thuật Zero-Shot

- **Zero-Shot** cho phép lấy kết quả **ngay trong một lượt hỏi**, không cần chuẩn bị ví dụ — phù hợp tác vụ này vì bối cảnh đã liệt kê đầy đủ actor và chức năng.
- **Rủi ro chính:** mô hình có thể tự thêm actor/chức năng ngoài bối cảnh → prompt đã thêm ràng buộc **"Không tự thêm actor hoặc chức năng ngoài bối cảnh trên"** để chặn hallucination.
- **Rủi ro thứ hai:** với bối cảnh phức tạp hơn (nhiều trạng thái, nhiều vai trò), Zero-Shot có thể **thiếu nhất quán** giữa các lần chạy — kết quả ở Mục 1–2 nên được **đối chiếu với tài liệu gốc** `KT1_PHAN_TICH_THIET_KE.md` trước khi dùng.
- Nếu cần độ ổn định cao hơn, nhóm có thể chuyển sang **Few-Shot** (thêm 1–2 ví dụ actor–chức năng mẫu) — xem tài liệu prompt template tái sử dụng.

---

## Kết luận

Kết quả Zero-Shot xác định được **3 actor** (Quản lý, Nhân viên tiếp nhận, Kỹ thuật viên) với phân bổ chức năng và quyền truy cập rõ ràng, phù hợp mô hình RBAC của BaoHanhAI. Kết quả này làm đầu vào cho việc thiết kế use case chi tiết; nhóm cần chốt **ai được phép phân công kỹ thuật viên** và giữ nguyên nguyên tắc **human review với mọi đầu ra AI** như đã thống nhất.

> **Kết thúc tài liệu — Xác định actor và chức năng bằng Zero-Shot (KT1).**
