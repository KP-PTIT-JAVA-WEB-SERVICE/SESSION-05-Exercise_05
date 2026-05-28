<div align="center">

# 🚀 ProductAPI_JPA

**REST API quản lý sản phẩm xây dựng bằng Spring Boot + Spring Data JPA + MySQL + Postman**

![Java 21](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=Hibernate&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

</div>

---

## 📚 Mục lục

* [🌐 Thông tin chung](#-thông-tin-chung)
* [📦 Cấu trúc Response](#-cấu-trúc-response)
* [🧭 Danh sách Endpoint](#-danh-sách-endpoint)
* [📘 Chi tiết API](#-chi-tiết-api)
* [🧪 Postman Testing](#-postman-testing)
* [🧰 Công nghệ sử dụng](#-công-nghệ-sử-dụng)
* [👨‍💻 Tác giả](#-tác-giả)

---

## 🌐 Thông tin chung

> Cung cấp các API cơ bản để thực hiện các thao tác CRUD đối với thực thể **Product**.

* **Base URL:** `http://localhost:8080/api`
* **Content-Type:** `application/json`

**Cấu trúc Product Entity:**

```json
{
  "id": 1,
  "name": "Bút",
  "price": 5000
}
```

---

## 📦 Cấu trúc Response

Tất cả các API đều trả về dữ liệu được gói gọn theo chuẩn `ApiResponse<T>` thống nhất:

```json
{
  "success": true,
  "code": 200,
  "message": "Lấy dữ liệu thành công",
  "timestamp": "2026-05-28T07:19:34",
  "data": { ... }
}
```

---

## 🧭 Danh sách Endpoint

| Method | Endpoint | Mô tả | Status |
| :--- | :--- | :--- | :---: |
| <kbd>GET</kbd> | `/products` | Lấy danh sách tất cả sản phẩm | `200` |
| <kbd>GET</kbd> | `/products/{id}` | Lấy thông vị sản phẩm theo ID | `200` / `404` |
| <kbd>POST</kbd> | `/products` | Thêm mới một sản phẩm | `201` / `400` |
| <kbd>PUT</kbd> | `/products/{id}` | Cập nhật toàn bộ thông tin sản phẩm | `200` / `404` |
| <kbd>PATCH</kbd> | `/products/{id}` | Cập nhật một phần thông tin sản phẩm | `200` / `404` |
| <kbd>DELETE</kbd>| `/products/{id}` | Xóa sản phẩm theo ID | `200` / `404` |

---

## 📘 Chi tiết API

*Nhấn vào từng mục để xem chi tiết Request và Response.*

<details>
<summary><b>1. Lấy tất cả sản phẩm (GET)</b></summary>

### Request
```http
GET /api/products
```

### Response (200 OK)
```json
{
  "success": true,
  "code": 200,
  "message": "Lấy danh sách sản phẩm thành công",
  "timestamp": "2026-05-28T07:19:34",
  "data": [
    {
      "id": 1,
      "name": "Bút",
      "price": 5000
    }
  ]
}
```
</details>

<details>
<summary><b>2. Lấy sản phẩm theo ID (GET)</b></summary>

### Request
```http
GET /api/products/10
```

### Response (200 OK)
```json
{
  "success": true,
  "code": 200,
  "message": "Lấy sản phẩm thành công",
  "timestamp": "2026-05-28T07:19:34",
  "data": {
    "id": 10,
    "name": "Sách Java",
    "price": 30000
  }
}
```

### Response (404 Not Found)
```json
{
  "success": false,
  "code": 404,
  "message": "Không tìm thấy sản phẩm",
  "timestamp": "2026-05-28T07:19:34",
  "data": null
}
```
</details>

<details>
<summary><b>3. Tạo mới sản phẩm (POST)</b></summary>

### Request
```http
POST /api/products
```
**Body:**
```json
{
  "name": "Sách Java",
  "price": 30000
}
```

### Response (201 Created)
```json
{
  "success": true,
  "code": 201,
  "message": "Tạo sản phẩm thành công",
  "timestamp": "2026-05-28T07:19:34",
  "data": {
    "id": 10,
    "name": "Sách Java",
    "price": 30000
  }
}
```

### Response (400 Bad Request)
```json
{
  "success": false,
  "code": 400,
  "message": "Dữ liệu không hợp lệ",
  "timestamp": "2026-05-28T07:19:34",
  "data": null
}
```
</details>

<details>
<summary><b>4. Cập nhật toàn bộ (PUT)</b></summary>

### Request
```http
PUT /api/products/10
```
**Body:**
```json
{
  "name": "Laptop Pro Max",
  "price": 1500
}
```

### Response (200 OK)
```json
{
  "success": true,
  "code": 200,
  "message": "Cập nhật thành công",
  "data": {
    "id": 10,
    "name": "Laptop Pro Max",
    "price": 1500
  }
}
```
</details>

<details>
<summary><b>5. Cập nhật một phần (PATCH)</b></summary>

### Request
```http
PATCH /api/products/10
```
**Body:**
```json
{
  "price": 2000
}
```

### Response (200 OK)
```json
{
  "success": true,
  "code": 200,
  "message": "Cập nhật thành công",
  "data": {
    "id": 10,
    "name": "Laptop Pro Max",
    "price": 2000
  }
}
```
</details>

<details>
<summary><b>6. Xóa sản phẩm (DELETE)</b></summary>

### Request
```http
DELETE /api/products/10
```

### Response (200 OK)
```json
{
  "success": true,
  "code": 200,
  "message": "Xóa sản phẩm thành công",
  "data": null
}
```
</details>

---

## 🧪 Postman Testing

Dự án đi kèm với Collection test tự động trên Postman để đảm bảo chất lượng API.

* **Collection:** `ProductAPI_JPA`
* **Kết quả Postman Runner:** ![Runner Result](./postman_runner_results.png)

### Kịch bản kiểm thử (Test Scripts)

Các bài test tự động thực hiện:

* ✅ Kiểm tra HTTP Status Code chuẩn xác.
* ✅ Kiểm chứng Response Body chứa thuộc tính `data.id`.
* ✅ Lưu trữ `productId` vào Collection Variables để chain request (tái sử dụng cho GET / PUT / PATCH / DELETE).
* ✅ Chạy kiểm thử hàng loạt bằng **Postman Runner**.

**Đoạn script mẫu được sử dụng:**

```javascript
pm.test("Status code is 201", () => {
    pm.response.to.have.status(201);
});

const json = pm.response.json();

pm.test("Response has data.id", () => {
    pm.expect(json.data).to.have.property("id");
});

// Lưu biến môi trường để test các API cập nhật, xóa
pm.collectionVariables.set("productId", json.data.id);
```

### Kết quả chạy Test Runner

```text
Passed: 15
Failed: 0
Errors: 0
```

> 🟢 **Trạng thái:** 100% Request vượt qua kiểm thử thành công.

---

## 🧰 Công nghệ sử dụng

* **Ngôn ngữ:** Java 21
* **Framework:** Spring Boot, Spring MVC
* **ORM:** Spring Data JPA (Hibernate)
* **Database:** MySQL
* **Testing:** Postman REST API Testing
* **Build Tool:** Gradle / Maven

---

<div align="center">
  <b>Được phát triển bởi</b> <br>
  <b>Phan Trung Kiên</b> <br>
  <i>Học viện Công nghệ Bưu chính Viễn thông (PTIT)</i>
</div>