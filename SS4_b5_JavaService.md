# Phần 1 – Thiết kế API Spec

| Method | Endpoint | Mô tả | Request Body / Param | Response |
|---|---|---|---|---|
| GET | `/api/v1/trips` | Truy xuất toàn bộ danh sách chuyến xe | Không yêu cầu tham số | Mảng các chuyến xe |
| GET | `/api/v1/trips/{tripId}` | Xem thông tin chi tiết của chuyến xe theo ID | `tripId` (`@PathVariable`) | Đối tượng chuyến xe |
| GET | `/api/v1/trips/search?from=HaNoi&to=HCM` | Tra cứu chuyến xe dựa trên tuyến đường | `from`, `to` (`@RequestParam`) | Danh sách chuyến xe khớp điều kiện |
| POST | `/api/v1/trips/{tripId}/tickets` | Tạo mới một vé cho chuyến xe đã chọn | Dữ liệu hành khách | Vé vừa được khởi tạo |
| DELETE | `/api/v1/tickets/{ticketId}` | Hủy bỏ vé đã đặt trước đó | `ticketId` (`@PathVariable`) | Phản hồi xác nhận hủy |
| PUT | `/api/v1/tickets/{ticketId}` | Sửa lại thông tin của hành khách trên vé | Họ tên, số điện thoại | Vé sau khi đã được cập nhật |

---

# Phần 2 – Giải thích thiết kế

## 1. GET `/api/v1/trips`
Lựa chọn `GET` ở đây là hợp lý vì API chỉ thực hiện việc đọc dữ liệu, hoàn toàn không tác động đến trạng thái lưu trữ trên server.

---

## 2. GET `/api/v1/trips/{tripId}`
Sử dụng `GET` kết hợp với `@PathVariable` bởi `tripId` đóng vai trò là định danh duy nhất, trỏ đến một chuyến xe cụ thể.

---

## 3. GET `/api/v1/trips/search`
Dùng `GET` đi kèm `@RequestParam` vì bản chất của endpoint này là phục vụ cho việc tìm kiếm và lọc dữ liệu.

Ví dụ minh họa:

```http
/api/v1/trips/search?from=HaNoi&to=HCM
```

---

## 4. POST `/api/v1/trips/{tripId}/tickets`
Chọn `POST` vì hành động ở đây là phát sinh một vé mới trong hệ thống.

Có thể có chút lưỡng lự giữa `POST` và `PUT`, tuy nhiên `POST` được ưu tiên với hai lý do:
- `ticketId` do server chủ động sinh ra
- Phía client chưa hề biết ID của vé trước khi gọi API

---

## 5. DELETE `/api/v1/tickets/{ticketId}`
Dùng `DELETE` là cách thể hiện rõ ràng nhất cho hành động loại bỏ hay hủy một vé đã tồn tại.

---

## 6. PUT `/api/v1/tickets/{ticketId}`
`PUT` được sử dụng vì mục đích của endpoint là cập nhật lại nội dung của một vé đã có trong hệ thống.
