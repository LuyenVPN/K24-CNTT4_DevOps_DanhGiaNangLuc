# Bài làm DevOps – ShopLite

Họ tên: Đặng Văn Luyện
Mã sinh viên:
Lớp:Cntt4
Repository: https://github.com/LuyenVPN/K24-CNTT4_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` lỗi khởi tạo hoặc sai mật khẩu (`docker compose -f junior/docker-compose.yml logs db` báo `POSTGRES_PASSWORD` rỗng) | `junior/docker-compose.yml` dùng `${POSTGRES_PASSWORD}` cho `db` trong khi `junior/.env.example` chỉ khai báo `DB_PASSWORD` | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD}` trong dịch vụ `db` | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml logs db` |
| 2 | `app` không kết nối được PostgreSQL (`docker compose -f junior/docker-compose.yml logs app` báo `UnknownHostException: postgres`) | `app` cấu hình `DB_HOST: postgres` nhưng tên dịch vụ CSDL trong compose là `db` | Đổi `DB_HOST: db` và thêm `DB_PORT: 5432` trong `app.environment` | `curl -s http://localhost:8080/actuator/health` trả `db` là `UP` |
| 3 | Container `proxy` sập ngay khi khởi động (`logs proxy` báo `nginx: [emerg] "server" directive is not allowed here in /etc/nginx/nginx.conf:1`) | `junior/nginx/default.conf` là khối `server { ... }` thuộc `conf.d`, nhưng bị mount đè vào `/etc/nginx/nginx.conf` | Đổi mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` thấy `proxy` trạng thái `Up` |
| 4 | `proxy` báo `host not found in upstream "shop-app"` hoặc trả `502 Bad Gateway` (xem ở `logs proxy` / `curl`) | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;` sai tên dịch vụ `app` | Sửa thành `proxy_pass http://app:8080;` | `curl -i http://localhost:8080/api/products` trả HTTP `200` |
| 5 | `app` lỗi kết nối lần đầu trên volume trống rồi dừng vì `db` chưa sẵn sàng | `depends_on: - db` chỉ chờ container khởi động, chưa chờ PostgreSQL sẵn sàng, và thiếu `healthcheck` + `restart` | Thêm `healthcheck` (`pg_isready`) cho `db`, `healthcheck` (`wget` `/actuator/health`) cho `app`, `depends_on` dùng `condition: service_healthy`, thêm `restart: unless-stopped` cho cả 3 dịch vụ và giới hạn `memory: 512M` cho `app` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build` rồi `docker compose -f junior/docker-compose.yml ps` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger sai loại ref**: `on.push.branches: ['release-*']` không chạy khi push tag → sửa thành `on.push.tags: ['release-*']`.
2. **Thiếu quyền ghi GHCR**: thêm `permissions: contents: read` và `packages: write` để `GITHUB_TOKEN` đẩy được image lên `ghcr.io`.
3. **Sai phiên bản Java**: `java-version: '11'` không khớp Java 17 trong `app/build.gradle` → sửa thành `'17'` kèm `cache: gradle`.
4. **Sai thư mục chạy Gradle**: `./gradlew test` ở thư mục gốc gây lỗi không tìm thấy file → đặt `working-directory: app`.
5. **Sai build context Docker**: `context: .` không có `Dockerfile` → sửa thành `context: ./app`.
6. **Tên repository GHCR chứa chữ hoa**: `github.repository_owner` (ví dụ `LuyenVPN`) gây lỗi định dạng tên image OCI → chuyển sang chữ thường bằng `tr '[:upper:]' '[:lower:]'`.
7. **Nâng cao (Junior+)**: tách job `test` chạy trước và job `release` có `needs: test` (chỉ đẩy image khi test xanh); gắn thêm tag `latest`; truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích lỗi trong `junior/docker-compose.yml` và `junior/nginx/default.conf` khi chạy `docker compose up` không lên | Chỉ ra 4 lỗi: sai biến `POSTGRES_PASSWORD`, sai `DB_HOST: postgres`, mount nhầm `/etc/nginx/nginx.conf`, sai upstream `shop-app` trong Nginx | Giữ toàn bộ phần sửa vì khớp với lỗi thực tế của cấu hình và tên dịch vụ trong compose |
| 2 | Cách cấu hình `healthcheck` và `depends_on` để `app` chờ `db` sẵn sàng trên image `eclipse-temurin:17-jre-alpine` | Dùng `pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB` cho `db` và `wget -qO /dev/null http://localhost:8080/actuator/health` cho `app` kèm `condition: service_healthy` | Giữ `wget` thay cho `curl` vì Alpine có sẵn BusyBox `wget`, tránh cài thêm gói; dùng `$$` để Docker Compose không nội suy nhầm biến môi trường của container |
| 3 | Sửa `.github/workflows/release.yml` để build/push lên GHCR khi push tag `release-*`, có `latest` và `/api/version` đúng tên tag | Đổi trigger sang `tags`, thêm `packages: write`, `java-version: '17'`, `working-directory: app`, `context: ./app`, lowercase owner, tách job `needs: test`, truyền `APP_VERSION` qua `build-args` | Giữ các sửa lỗi và cơ chế `ARG APP_VERSION` trong `app/Dockerfile` vì `application.properties` đã đọc sẵn `${APP_VERSION:dev}` |
