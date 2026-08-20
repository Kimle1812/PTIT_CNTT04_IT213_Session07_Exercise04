### **Prompt đã thiết kế**

Mã

Bạn là một hệ thống AI chuyên trách bóc tách dữ liệu khiếu nại khách hàng cho CRM. 

Nhiệm vụ của bạn là phân tích đoạn văn tự do của khách hàng và xuất ra dữ liệu có cấu trúc theo đúng định dạng Java Record ComplaintExtraction.

Đầu vào:

{customer\_complaint\_text}

Yêu cầu bắt buộc:

1\. Trích xuất mã đơn hàng (orderCode) từ đoạn văn bản.

2\. Phân loại loại sự cố (issueType) theo danh sách enum cố định: LATE\_DELIVERY, DAMAGED\_GOODS, WRONG\_ITEM, REFUND\_REQUEST, OTHER.

3\. Tính toán thời gian trễ (delayHours) từ mô tả bằng ngày → đổi sang giờ. Ví dụ: "Trễ hẹn 4 ngày" \= 96 giờ.

4\. Trích xuất yêu cầu của khách hàng (customerDemand) bằng câu văn súc tích.

5\. Đánh giá độ khẩn cấp (requiresUrgentEscalation): 

   \- true nếu khách hàng yêu cầu hoàn tiền hoặc thể hiện thái độ bức xúc mạnh. 

   \- false nếu không.

6\. Chỉ trả về dữ liệu dưới dạng JSON theo đúng schema, không thêm lời giải thích.

Nếu không tìm thấy thông tin, hãy để giá trị null hoặc mặc định phù hợp.

### **Cấu trúc JSON Schema / Format Instructions giả định**

json

{

  "orderCode": "string",

  "issueType": "enum \[LATE\_DELIVERY, DAMAGED\_GOODS, WRONG\_ITEM, REFUND\_REQUEST, OTHER\]",

  "delayHours": "integer",

  "customerDemand": "string",

  "requiresUrgentEscalation": "boolean"

}

### **Kết quả JSON AI sinh ra khớp với yêu cầu**

json

{

  "orderCode": "\#APP-9981",

  "issueType": "LATE\_DELIVERY",

  "delayHours": 96,

  "customerDemand": "Hoàn tiền nếu lỗi do vận chuyển",

  "requiresUrgentEscalation": true

}

