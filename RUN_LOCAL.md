# HƯỚNG DẪN CHẠY LOCAL VÀ DOCKER - TEAM IoT (LAB 04)

Tài liệu hướng dẫn triển khai nhanh dịch vụ Smart Campus IoT Ingestion phục vụ kiểm thử Container hóa.

## Yêu cầu tiên quyết
* Docker Desktop / Docker Engine đã khởi động.
* Node.js và npm (để chạy Newman test).

---

## Các bước triển khai nhanh (3-5 bước)

### Bước 1: Khởi tạo tệp môi trường
Sao chép cấu hình từ file mẫu:
```bash
cp .env.example .env