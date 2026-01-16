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