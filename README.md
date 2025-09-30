API Kết Quả Xổ Số Miền Bắc (XSMB) - Cung cấp bởi DuDoanKetQua247.com
API miễn phí và công khai cung cấp kết quả Xổ số Miền Bắc mới nhất theo thời gian thực, được lấy trực tiếp từ website [dudoanketqua247.com](https://dudoanketqua247.com)

Cách sử dụng
API này không yêu cầu khóa (API key). Bạn chỉ cần thực hiện một yêu cầu GET đơn giản đến các endpoint dưới đây. Chúng tôi cung cấp hai lựa chọn: một endpoint tùy chỉnh, gọn nhẹ (khuyên dùng) và một endpoint mặc định của WordPress.

1. Endpoint Tùy Chỉnh (Khuyên dùng)
Đây là phương pháp được khuyến nghị vì nó chỉ trả về dữ liệu cần thiết, giúp ứng dụng của bạn nhanh hơn và dễ xử lý hơn.

URL:

[https://dudoanketqua247.com/wp-json/xsmb/v1/latest](https://dudoanketqua247.com/wp-json/xsmb/v1/latest)

Cấu trúc dữ liệu trả về (JSON)
Dữ liệu trả về rất gọn gàng, chỉ bao gồm ngày mở thưởng và đối tượng ket_qua chứa các giải.

{
  "ngay": "01/10/2025",
  "ket_qua": {
    "giai-db": ["12345"],
    "giai-nhat": ["67890"],
    "giai-nhi": ["11111", "22222"],
    "giai-ba": ["33333", "44444", "55555", "66666", "77777", "88888"],
    "giai-tu": ["9999", "0000", "1212", "3434"],
    "giai-nam": ["5656", "7878", "9090", "1313", "2424", "3535"],
    "giai-sau": ["464", "575", "686"],
    "giai-bay": ["79", "80", "91", "02"]
  }
}

Ví dụ Lấy Dữ Liệu Bằng JavaScript (Fetch API)
async function getLatestXSMB() {
  try {
    const response = await fetch('[https://dudoanketqua247.com/wp-json/xsmb/v1/latest](https://dudoanketqua247.com/wp-json/xsmb/v1/latest)');
    if (!response.ok) {
      throw new Error(`Lỗi HTTP! Trạng thái: ${response.status}`);
    }
    const data = await response.json();
    
    const giaiDacBiet = data.ket_qua['giai-db'][0];
    
    console.log(`Kết quả XSMB ngày: ${data.ngay}`);
    console.log(`Giải Đặc Biệt: ${giaiDacBiet}`);
    
    // Ví dụ hiển thị lên website của bạn
    // document.getElementById('giai-db-element').innerText = giaiDacBiet;
    
  } catch (error) {
    console.error('Không thể lấy dữ liệu XSMB:', error);
  }
}

getLatestXSMB();

2. Endpoint Mặc Định Của WordPress
Endpoint này trả về toàn bộ thông tin của bài đăng (tiêu đề, nội dung, ngày tháng, v.v.) cùng với dữ liệu kết quả. Nó hữu ích nếu bạn cần thêm thông tin khác ngoài bảng kết quả.

URL:

[https://dudoanketqua247.com/wp-json/wp/v2/ket-qua-xsmb?per_page=1&orderby=date&order=desc](https://dudoanketqua247.com/wp-json/wp/v2/ket-qua-xsmb?per_page=1&orderby=date&order=desc)

Cấu trúc dữ liệu trả về (JSON)
Bạn sẽ nhận được một mảng chứa một đối tượng JSON. Dữ liệu kết quả chi tiết nằm trong [0].meta._dudoan247_lottery_results.

Ví dụ cấu trúc (rút gọn):

[
  {
    "id": 123,
    "date": "2025-10-01T18:30:00",
    "title": {
      "rendered": "Kết quả XSMB ngày 01/10/2025"
    },
    "meta": {
      "_dudoan247_lottery_results": {
        "giai-db": ["12345"],
        "giai-nhat": ["67890"],
        "giai-nhi": ["11111", "22222"]
        // ... các giải khác
      }
    }
    // ... rất nhiều dữ liệu khác của bài viết
  }
]

Lưu ý Chung
Dữ liệu được cập nhật vào khoảng 18h30' mỗi ngày.

API này là công khai và miễn phí. Vui lòng không thực hiện quá nhiều yêu cầu trong một thời gian ngắn để tránh làm quá tải máy chủ.

Nếu bạn sử dụng dữ liệu này trên website của mình, một liên kết trích dẫn nguồn về dudoanketqua247.com sẽ được đánh giá cao.

Cung cấp bởi [Dự Đoán Kết Quả 247](https://dudoanketqua247.com)
