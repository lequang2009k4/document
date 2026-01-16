# GitLab Self‑Hosted (EE) & CI/CD Deployment Guide

Tài liệu này mô tả **quy trình cài đặt GitLab Enterprise Edition (EE)**, **tổ chức repository**, **cài đặt GitLab Runner**, và **xây dựng CI/CD pipeline** theo chuẩn sử dụng trong môi trường doanh nghiệp.

---

## I. Cài đặt GitLab Enterprise Edition (EE)

### 1. Chuẩn bị hệ thống

Cập nhật hệ thống và cài đặt các gói phụ thuộc cần thiết:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl openssh-server ca-certificates tzdata perl
```

---

### 2. Thêm repository GitLab EE

```bash
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.deb.sh | sudo bash
```

Cài đặt GitLab EE với domain chính thức:

```bash
sudo EXTERNAL_URL="https://gitlab.nextx.vn" apt install gitlab-ee -y
```

> ⏳ Thời gian cài đặt: khoảng **5–15 phút** (không tắt tiến trình).

---

### 3. Cấu hình GitLab (Nginx & SSL)

Chỉnh sửa file cấu hình chính:

```bash
sudo nano /etc/gitlab/gitlab.rb
```

Cấu hình đề xuất:

```ruby
external_url 'https://gitlab.nextx.vn'

nginx['enable'] = true
nginx['ssl_certificate'] = "/etc/gitlab/star_nextx.vn-nginx.crt"
nginx['ssl_certificate_key'] = "/etc/gitlab/star_nextx.vn.key"
```

Áp dụng cấu hình:

```bash
sudo gitlab-ctl reconfigure
```

---

### 4. Lấy mật khẩu root ban đầu

```bash
sudo cat /etc/gitlab/initial_root_password
```

> ⚠️ File này chỉ tồn tại **24 giờ** sau khi cài đặt.

---

### 5. Đăng nhập hệ thống

* URL: [https://gitlab.nextx.vn](https://gitlab.nextx.vn)
* Username: `root`
* Password: lấy ở bước trên

---

## II. Tổ chức Repository & Group

### 1. Cấu trúc Group

Tạo các group theo định hướng nghiệp vụ:

| Group       | Mục đích                        |
| ----------- | ------------------------------- |
| `config`    | Chứa pipeline CI/CD dùng chung  |
| `cluster-1` | Source code cụm hệ thống 1      |
| `cluster-2` | Source code cụm hệ thống 2      |
| `rmit`      | Các dự án liên quan RMIT        |
| `full`      | Dự án dùng chung Cluster + RMIT |

---

### 2. Import Repository

* Kết nối GitHub bằng **Access Token**
* Import repository vào **group tương ứng**

| Repository          | Phạm vi dự án               |
| ------------------- | --------------------------- |
| GymService          | Cluster 1+2, Tony, FXCanada |
| ReportService       | Cluster 1+2, Tony, FXCanada |
| GatewayService      | Cluster 1+2, Tony, FXCanada |
| NotificationService | Cluster 1+2, Tony, FXCanada |
| OmnipayService      | Cluster 1+2, Tony, FXCanada |
| EInvoiceService     | Cluster 1+2, Tony, FXCanada |
| DmsService          | Cluster 1+2, Tony, FXCanada |
| CallService         | Cluster 1+2                 |
| GolfService         | Cluster 1+2                 |
| OpenAPI             | Cluster 1+2                 |
| MarketingService    | Cluster 1+2                 |
| ChatServices        | Cluster 1+2                 |
| IdentityService     | Cluster 1+2                 |
| RmitDotNet          | RMIT                        |

---

## III. Cài đặt GitLab Runner

### 1. Cài đặt GitLab Runner trên Ubuntu

Thêm repository:

```bash
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
```

Cài đặt runner:

```bash
sudo apt install gitlab-runner -y
```

Kiểm tra phiên bản:

```bash
gitlab-runner --version
```

---

### 2. Lấy Registration Token

* **Admin** → **CI/CD** → **Runners** → *Registration Token*
* Hoặc **Project** → **Settings** → **CI/CD** → **Runners**

---

### 3. Đăng ký Runner

```bash
sudo gitlab-runner register
```

Thông tin nhập mẫu:

```
GitLab instance URL:
https://gitlab.nextx.vn

Registration token:
<PASTE_TOKEN>

Description:
dev-server

Tags:
docker,linux

Executor:
shell
```

---

### 4. Kiểm tra trạng thái Runner

```bash
gitlab-runner status
```

Hoặc kiểm tra trên GitLab Web (Runner phải ở trạng thái **Active**).

---

## IV. Thiết lập CI/CD Pipeline

### 1. Pipeline dùng chung

Tạo file:

```
config/pipeline_staging/pipeline.yml
```

Nội dung:

```yaml
stages:
  - build
  - deploy

build:
  stage: build
  variables:
    GIT_STRATEGY: clone
  script:
    - docker compose down
    - docker compose up -d
  tags:
    - dev-server
  only:
    - tags

deploy:
  stage: deploy
  variables:
    GIT_STRATEGY: none
  script:
    - docker compose up -d
  tags:
    - dev-server
  only:
    - tags
```

---

### 2. Áp dụng CI/CD cho dự án

Trong từng repository, tạo file `.gitlab-ci.yml`:

```yaml
include:
  - project: 'config/pipeline_staging'
    file: 'pipeline.yml'
```

Khi **tạo Git tag**, pipeline sẽ tự động được kích hoạt.

---

## V. Quy định & Phân quyền

* Chỉ **Maintainer** mới có quyền merge code vào `main`
* CI/CD chỉ chạy khi **tag** được tạo (release-based deployment)
* Pipeline dùng chung giúp:

  * Dễ bảo trì
  * Chuẩn hoá deploy
  * Giảm lặp cấu hình giữa các project

---

## VI. Ghi chú vận hành

* Kiểm tra Runner thường xuyên
* Theo dõi log: `gitlab-ctl tail`
* Backup GitLab định kỳ
* Quản lý secret bằng **CI/CD Variables**, không commit vào repo

---

**Tài liệu này dùng cho môi trường staging/production self‑hosted GitLab EE.**
