# DT WEB — Website bán hàng DT Group

Dự án của Nhóm 1A sử dụng Laravel 12, PHP, Blade, HTML/CSS/JavaScript, Vite và Tailwind CSS.

## Yêu cầu

- Git và Composer 2.
- PHP từ 8.2, có các extension Laravel yêu cầu. Khi dùng SQLite cần bật `pdo_sqlite` và `sqlite3`.
- Node.js: khuyến nghị bản 24 LTS. Vite 7 yêu cầu Node.js 20.19+ hoặc 22.12+ thuộc nhánh được hỗ trợ.
- npm đi kèm Node.js.
- MySQL/MariaDB nếu chọn cấu hình MySQL.

Trên Windows có thể dùng PHP và MySQL/MariaDB của XAMPP. Các lệnh dưới đây dùng **PowerShell**.

```powershell
git --version
php -v
composer --version
node -v
npm.cmd --version
```

Nếu chưa nhận lệnh `php` và XAMPP nằm ở `C:\xampp`, thêm PHP vào PATH của cửa sổ PowerShell hiện tại:

```powershell
$env:Path = "C:\xampp\php;" + $env:Path
```

## 1. Clone dự án

Ví dụ lưu dự án tại `C:\xampp\htdocs\DT_WEB`:

```powershell
cd "C:\xampp\htdocs"
git clone https://github.com/VOVANNAM2812/DT_WEB.git
cd DT_WEB
```

Nếu đã clone, chỉ cần mở PowerShell trong `DT_WEB`. Không chạy lại `composer create-project` trong repo.

## 2. Cài thư viện PHP

Tại thư mục có file `artisan` và `composer.json`, chạy:

```powershell
composer install
```

Composer cài thư viện theo `composer.lock` và tạo thư mục `vendor`.

## 3. Tạo cấu hình môi trường

Trong lần cài đầu tiên:

```powershell
Copy-Item .env.example .env
php artisan key:generate
```

Nếu đã có `.env`, giữ cấu hình đang dùng; không chép đè hoặc tạo lại `APP_KEY` mỗi lần cập nhật code.

Mở `.env` và đặt:

```dotenv
APP_NAME="DT Group"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000
```

Không đưa `.env`, mật khẩu hoặc khóa dịch vụ lên Git. Mỗi thành viên tự tạo `.env` từ `.env.example` trên máy của mình.

## 4. Chuẩn bị database

### Chạy khung dự án bằng SQLite mặc định

Repo hiện có các migration mặc định của Laravel; `.env.example` dùng SQLite. Cách này dùng để chạy bản hiện tại ngay sau khi clone.

Giữ các dòng sau trong `.env`:

```dotenv
DB_CONNECTION=sqlite
SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database
```

Tạo file database nếu chưa có, sau đó tạo bảng:

```powershell
if (!(Test-Path "database/database.sqlite")) {
    New-Item -ItemType File -Path "database/database.sqlite" | Out-Null
}
php artisan config:clear
php artisan migrate
```

Cách này không cần bật MySQL hoặc Apache khi chạy Laravel bằng `php artisan serve`.

### Khi chuyển sang MySQL của nhóm

1. Bật **MySQL** trong XAMPP. Nếu dùng phpMyAdmin, bật thêm **Apache** và mở [phpMyAdmin](http://localhost/phpmyadmin).
2. Tạo database riêng, ví dụ `dt_web`, với bảng mã `utf8mb4`.
3. Thay các dòng tương ứng trong `.env`:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=dt_web
DB_USERNAME=root
DB_PASSWORD=

SESSION_DRIVER=file
CACHE_STORE=file
QUEUE_CONNECTION=sync
```

`DB_PASSWORD` chỉ để trống nếu tài khoản MySQL cục bộ chưa đặt mật khẩu. Điền cổng, tài khoản và mật khẩu đúng theo máy của bạn.

```powershell
php artisan config:clear
php artisan db:show
```


## 5. Cài thư viện giao diện

```powershell
npm.cmd install
```

Lưu `package-lock.json` lên Git sau khi cài để các thành viên thống nhất phiên bản thư viện. Khi repo có file khóa này, có thể dùng `npm.cmd ci` để cài đúng các phiên bản đã khóa.

## 6. Chạy dự án

Mở **hai cửa sổ PowerShell**, đều tại thư mục dự án.

**Cửa sổ 1 — Laravel:**

```powershell
cd "C:\xampp\htdocs\DT_WEB"
php artisan serve
```

**Cửa sổ 2 — Vite:**

```powershell
cd "C:\xampp\htdocs\DT_WEB"
npm.cmd run dev
```

Mở **http://127.0.0.1:8000**. Bản hiện tại hiển thị trang chào Laravel mặc định. Giữ hai cửa sổ đang chạy; nhấn `Ctrl+C` trong từng cửa sổ để dừng.

Nếu Laravel chọn cổng khác, mở địa chỉ được in trong terminal. Địa chỉ Vite thường dùng cổng 5173 để phục vụ tài nguyên; địa chỉ website là địa chỉ Laravel.

Để chạy với tài nguyên đã build, thay bước chạy Vite bằng:

```powershell
npm.cmd run build
```

Build thành công thì chạy `php artisan serve`, không cần giữ `npm.cmd run dev`. Khi sửa CSS/JavaScript, chạy lại build hoặc quay về chế độ dev.

## Cập nhật sau khi lấy code mới

Lưu hoặc commit công việc của mình trước khi kéo code. Tại nhánh cần cập nhật:

```powershell
git pull
composer install
npm.cmd install
php artisan config:clear
```

Đối chiếu `.env.example` nếu có cấu hình mới và cập nhật `.env` thủ công. Chỉ chạy migration mới sau khi kiểm tra thay đổi database và thống nhất với người phụ trách backend.

## Lỗi thường gặp

| Lỗi | Cách xử lý |
| --- | --- |
| Không tìm thấy `vendor/autoload.php` | Chạy `composer install` trong thư mục dự án. |
| `No application encryption key has been specified` | Kiểm tra đã có `.env`; với bản cài mới, chạy `php artisan key:generate`. |
| SQLite báo `could not find driver` | Dùng `php --ini` để tìm đúng `php.ini`; bật `pdo_sqlite` và `sqlite3`, rồi khởi động lại tiến trình PHP đang chạy. |
| `no such table: sessions` hoặc thiếu bảng cache | Với SQLite mặc định, chạy `php artisan migrate`; với MySQL dùng cấu hình file ở trên, chạy `php artisan config:clear`. |
| MySQL báo `Connection refused` | Kiểm tra dịch vụ MySQL đã chạy và `DB_HOST`, `DB_PORT` đúng. |
| MySQL báo `Access denied` hoặc `Unknown database` | Kiểm tra tài khoản/mật khẩu và tên database trong `.env`. |
| Không tìm thấy Vite manifest hoặc thiếu CSS | Chạy `npm.cmd install`, rồi `npm.cmd run dev` hoặc `npm.cmd run build`. |
| PowerShell chặn `npm.ps1` | Dùng `npm.cmd` như các lệnh trong hướng dẫn này. |
| Vite báo phiên bản Node.js không phù hợp | Cài Node.js LTS đáp ứng yêu cầu, mở terminal mới rồi kiểm tra `node -v`. |

## Thư mục làm việc chính

| Thư mục | Nội dung |
| --- | --- |
| `routes/web.php` | Các đường dẫn web |
| `resources/views` | Giao diện Blade |
| `resources/css`, `resources/js` | CSS và JavaScript được Vite xử lý |
| `app/Http/Controllers` | Controller xử lý yêu cầu |
| `app/Models` | Model làm việc với database |
| `database/migrations`, `database/seeders` | Thay đổi cấu trúc bảng và tạo dữ liệu mẫu |
| `public` | Tài nguyên công khai |
| `storage` | Log, cache và file do ứng dụng quản lý |

## Tài liệu tham khảo

- [Laravel 12 — Cài đặt](https://laravel.com/docs/12.x/installation)
- [Laravel 12 — Database](https://laravel.com/docs/12.x/database)
- [Laravel 12 — Vite](https://laravel.com/docs/12.x/vite)
- [Composer — Cài đặt trên Windows](https://getcomposer.org/doc/00-intro.md#installation-windows)
