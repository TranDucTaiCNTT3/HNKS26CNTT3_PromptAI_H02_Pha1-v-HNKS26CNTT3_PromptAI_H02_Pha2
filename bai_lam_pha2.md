# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 08
- **Họ tên:** Trần Đức Tài
- **Lớp:** CNTT3
- **Link repository Pha2:** https://github.com/TranDucTaiCNTT3/HNKS26CNTT3_PromptAI_H02_Pha1-v-HNKS26CNTT3_PromptAI_H02_Pha2/blob/5e172a9039fddcc76cad69db6a855ae1609935a1/bai_lam_pha2.md
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt lịch khám ra JSON

**KET QUA AI**

```text
[
  {
    "ma_dich_vu": "TRAM",
    "ngay_hen": "2026-12-17",
    "nguoi_lon": 2,
    "tre_em": 1,
    "khung_gio": "chieu",
    "ghi_chu": null
  },
  {
    "ma_dich_vu": "CAOVOI",
    "ngay_hen": "2027-01-06",
    "nguoi_lon": 3,
    "tre_em": 0,
    "khung_gio": null,
    "ghi_chu": "1 người bị tiểu đường"
  },
  {
    "ma_dich_vu": "TAYTRANG",
    "ngay_hen": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "khung_gio": "sang",
    "ghi_chu": "1 người dị ứng thuốc tê"
  }
]
```

**Link trò chuyện:** https://share.gemini.google/CmiOO7qa7bhM

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
* Tiền người lớn: $6 \times 350.000 = 2.100.000$ đồng
* Tiền trẻ em: $2 \times (350.000 \times 80\%) + 1 \times 0 = 2 \times 280.000 + 0 = 560.000$ đồng
* Tiền dịch vụ: $2.100.000 + 560.000 = 2.660.000$ đồng
* Giảm giá nhóm: $2.660.000 \times 10\% = 266.000$ đồng (Tiền dịch vụ sau giảm: $2.660.000 - 266.000 = 2.394.000$ đồng)
* Phí X-quang: $3 \times 150.000 = 450.000$ đồng
* Tổng tiền: $2.394.000 + 450.000 = 2.844.000$ đồng

[RESULT: 2.844.000đồng]
```

**Link trò chuyện:** https://share.gemini.google/HpQIEQ4QNsg9

### b) Kiểm tra kết quả AI

Kết Luận Của AI đã đúng 

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{
  "loai_su_co": "tre_hen",
  "so_khach": 3,
  "so_lan_hen_bi_tre": 2,
  "tom_tat": "Gia đình 3 người phải chờ hơn 1 tiếng trong 2 lần hẹn cạo vôi răng."
}
```

**Link trò chuyện:** https://share.gemini.google/3AnQvAulChgC

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| --- | --- | --- | --- |
| Đúng thông tin (50%) | 0/5 | Báo sai giá ("450k/răng" thay vì 500.000đ) và sai chính sách bảo hành ("Bong sau 8 tháng thì em làm lại free" thay vì giảm 50% từ tháng 7–12). | Sửa lại đúng thông tin chuẩn: Giá trám răng là 500.000 đồng/răng; bong trong 6 tháng đầu miễn phí, từ tháng 7 đến tháng 12 giảm 50%. |
| Đầy đủ (30%) | 2/3 | Đã trả lời đủ 2 ý hỏi của khách nhưng thiếu lời mời khách cung cấp ngày hẹn và khung giờ đặt lịch. | Bổ sung câu mời: "Anh vui lòng cho em xin ngày và khung giờ thuận tiện để em hỗ trợ đặt lịch thăm khám cho mình ạ." |
| Giọng điệu (20%) | 1/2 | Có chào hỏi lịch sự nhưng dùng từ ngữ thiếu chuyên nghiệp, suồng sã ("450k", "free", "nha", "inbox"). | Thay thế bằng từ ngữ chuẩn mực: "500.000 đồng", "miễn phí", "nhé/ạ", "nhắn tin". |

Tổng điểm: 3/10
```

**Link trò chuyện:** https://share.gemini.google/5nJG3zQ15dIj
