# 🎯 XSMB API – Kết quả Xổ Số Miền Bắc JSON API

**XSMB API** là API RESTful miễn phí từ [DuDoanKetQua247.com](https://dudoanketqua247.com), cung cấp kết quả xổ số miền Bắc Việt Nam theo ngày hoặc mới nhất, dưới dạng JSON dễ tích hợp cho website, app, bot và các hệ thống tự động.

## 🚀 Tính năng

- Lấy kết quả XSMB theo ngày (`YYYY-MM-DD`)
- Lấy kết quả mới nhất (/latest)
- Phản hồi JSON đơn giản, hỗ trợ CORS
- Tự động cập nhật hàng ngày
- Mã nguồn mở, miễn phí

## 🔌 Endpoint

**GET** `/api/xsmb?date=YYYY-MM-DD`  
**GET** `/api/xsmb/latest`  

Ví dụ:  
`https://dudoanketqua247.com/api/xsmb?date=2025-10-01`  
`https://dudoanketqua247.com/api/xsmb/latest`

## 📦 Phản hồi mẫu

```json
{
  "date": "2025-10-01",
  "results": {
    "DB": ["12345"],
    "G1": ["56789"],
    "G2": ["11223", "33445"],
    "G3": ["55667", "77889", "99112"],
    "G4": ["11345", "22456", "33567", "44678"],
    "G5": ["11123", "22234", "33345", "44456", "55567", "66678"],
    "G6": ["1234", "2345", "3456"],
    "G7": ["123", "234", "345", "456"]
  }
}
