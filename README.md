# ReviewCode Runner

Một GitHub Actions workflow tự động để review code và scan security cho Pull Requests.

## Tổng quan

Workflow này kết hợp hai công cụ mạnh mẽ:

-  **PR Agent**: Tự động review code và đưa ra gợi ý cải thiện
-  **Trivy Security Scanner**: Scan lỗ hổng bảo mật trong code

## Tính năng

### 🤖 PR Agent

-  **Describe**: Tự động tạo mô tả chi tiết cho Pull Request
-  **Review**: Phân tích code và đưa ra feedback chuyên sâu
-  **Improve**: Gợi ý cải thiện code quality và performance

### 🔒 Security Scanning

-  Sử dụng Trivy để scan lỗ hổng bảo mật
-  Tập trung vào các lỗ hổng mức độ HIGH và CRITICAL
-  Tự động comment kết quả scan lên PR

## Cài đặt

### 1. Thêm Secrets vào Repository

Vào Settings → Secrets and variables → Actions và thêm các secrets sau:

```
OPENAI_KEY          # API key của OpenAI
OPENAI_API_BASE     # Base URL của OpenAI API (nếu dùng custom endpoint)
USER_TOKEN          # GitHub Personal Access Token với quyền repo
```

### 2. Copy Workflow File

Sao chép file `github-action.yml` vào thư mục `.github/workflows/` trong repository của bạn:

```bash
mkdir -p .github/workflows
cp github-action.yml .github/workflows/pr-review.yml
```

### 3. Cấu hình Runner

Workflow này được cấu hình để chạy trên `self-hosted` runner. Nếu bạn muốn sử dụng GitHub-hosted runner, thay đổi:

```yaml
runs-on: ubuntu-latest # thay vì self-hosted
```

## Quyền truy cập

Workflow yêu cầu các permissions sau:

-  `contents: read` - Đọc source code
-  `pull-requests: write` - Comment trên PR
-  `issues: write` - Tạo và cập nhật issues

## Cách sử dụng

1. Tạo Pull Request trong repository
2. Workflow sẽ tự động chạy và thực hiện:
   -  Checkout source code
   -  Chạy PR Agent để analyze và review code
   -  Chạy Trivy security scan
   -  Comment kết quả lên PR

## Cấu trúc Workflow

### Job 1: pr-agent

-  Sử dụng Docker image: `anhdt8490/pr-ai-agent:latest`
-  Chạy các lệnh PR Agent: describe, review, improve

### Job 2: trivy-scan

-  Sử dụng Docker image: `aquasec/trivy:latest`
-  Scan filesystem và tạo report
-  Comment kết quả lên PR

## Tùy chỉnh

### Thay đổi mức độ scan Trivy

Để thay đổi mức độ severity của Trivy scan:

```bash
trivy fs --exit-code 0 --no-progress --severity MEDIUM,HIGH,CRITICAL .
```

### Cấu hình PR Agent

Có thể thêm các biến môi trường để tùy chỉnh hành vi của PR Agent:

```yaml
env:
   config__git_provider: "github"
   pr_reviewer__auto_review: "true"
   pr_code_suggestions__auto_improve: "true"
```

## Troubleshooting

### Lỗi Authentication

-  Kiểm tra các secrets đã được cấu hình đúng
-  Đảm bảo USER_TOKEN có đủ quyền

### Lỗi Runner

-  Nếu dùng self-hosted runner, đảm bảo runner đang hoạt động
-  Có thể chuyển sang `ubuntu-latest` nếu cần

### Lỗi Docker

-  Kiểm tra Docker images có thể pull được không
-  Đảm bảo runner có quyền truy cập Docker

## Đóng góp

Mọi đóng góp và cải thiện đều được hoan nghênh! Hãy tạo issue hoặc pull request.

## License

[MIT License](LICENSE)

---

**Lưu ý**: Workflow này sử dụng AI để review code, kết quả chỉ mang tính tham khảo và cần được developer kiểm tra lại.
