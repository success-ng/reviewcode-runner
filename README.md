# ReviewCode Runner

🤖 Một GitHub Actions workflow tự động để review code và scan security cho Pull Requests sử dụng AI.

## 📋 Tổng quan

Workflow này kết hợp hai công cụ mạnh mẽ để tự động hóa quy trình review code:

-  **🤖 PR Agent**: Sử dụng AI để tự động review, mô tả và cải thiện Pull Request
-  **🔒 Trivy Security Scanner**: Scan lỗ hổng bảo mật và upload kết quả lên GitHub Security tab

## ✨ Tính năng

### 🤖 PR Agent (qodo-ai/pr-agent)

-  **Auto Describe**: Tự động tạo mô tả chi tiết cho Pull Request
-  **Auto Review**: Phân tích code và đưa ra feedback chuyên sâu với AI
-  **Auto Improve**: Gợi ý cải thiện code quality và performance
-  **Hỗ trợ Self-hosted LLM**: Có thể sử dụng với custom LLM endpoint

### 🔒 Security Scanning (Trivy)

-  Scan lỗ hổng bảo mật filesystem với mức độ CRITICAL
-  Tự động upload kết quả lên GitHub Security tab
-  Định dạng SARIF cho tích hợp tốt với CodeQL
-  Ignore các lỗi chưa có fix

## 🚀 Cài đặt và Cấu hình

### Bước 1: Thêm Repository Secrets

Vào **Settings** → **Secrets and variables** → **Actions** và thêm:

#### Secrets bắt buộc:

```
OPENAI_KEY          # API key của OpenAI hoặc custom LLM
```

#### Secrets tùy chọn:

```
GITHUB_TOKEN        # Tự động có sẵn, không cần thêm
```

### Bước 2: Copy Workflow File

1. Tạo thư mục workflow trong repository:

```bash
mkdir -p .github/workflows
```

2. Copy file workflow:

```bash
cp pr-review.yml .github/workflows/pr-review.yml
```

### Bước 3: Cấu hình Runner Type

#### Option A: Sử dụng Self-hosted Runner (Khuyến nghị)

```yaml
runs-on: self-hosted
```

#### Option B: Sử dụng GitHub-hosted Runner

```yaml
runs-on: ubuntu-latest
```

## 🔧 Cấu hình Chi tiết

### Cấu hình PR Agent

File workflow hiện tại đã được cấu hình để sử dụng **VNPay GenAI Gateway**:
Hướng dẫn cấu hình khác:
https://docs.google.com/document/d/16I5evHMx-t3r_pwSfYj7EtabL-ia4UoeTw7k8PrjTcY/edit?tab=t.w9juwekrkt84

```yaml
env:
   OPENAI.API_BASE: https://genai.vnpay.vn/aigateway/llm/v1
   config.model: v_chat
   github_action_config.auto_review: "true"
   github_action_config.auto_describe: "true"
   github_action_config.auto_improve: "true"
```

#### Tùy chỉnh cho OpenAI:

```yaml
env:
   OPENAI.API_BASE: https://api.openai.com/v1
   config.model: gpt-4
```

#### Tùy chỉnh cho Azure OpenAI:

```yaml
env:
   OPENAI.API_BASE: https://your-resource.openai.azure.com/
   config.model: gpt-4
   OPENAI.API_TYPE: azure
   OPENAI.API_VERSION: "2023-05-15"
```

### Cấu hình Trivy Scanner

Hiện tại scan với mức độ CRITICAL. Để thay đổi:

```yaml
with:
  severity: "HIGH,CRITICAL"  # Thêm HIGH
  # hoặc
  severity: "MEDIUM,HIGH,CRITICAL"  # Thêm MEDIUM
```

## 📖 Hướng dẫn Sử dụng

### Quy trình Tự động

1. **Tạo Pull Request** trong repository
2. **Workflow tự động trigger** khi PR được tạo hoặc cập nhật
3. **PR Agent chạy song song**:
   -  Phân tích code changes
   -  Tạo description tự động
   -  Review code và comment feedback
   -  Đưa ra gợi ý cải thiện
4. **Trivy Scanner chạy**:
   -  Scan filesystem tìm lỗ hổng bảo mật
   -  Upload kết quả lên Security tab
5. **Xem kết quả**:
   -  Comments của PR Agent trên PR
   -  Security findings trong Security tab

### Xem Kết quả

#### PR Agent Results:

-  Mở Pull Request để xem comments tự động
-  Check Description đã được update
-  Review các suggestions trong Comments

#### Security Scan Results:

-  Vào tab **Security** → **Code scanning**
-  Xem chi tiết các lỗ hổng được phát hiện
-  Click vào từng finding để xem code location

## ⚙️ Permissions Cần thiết

```yaml
permissions:
   contents: write # Đọc và ghi source code
   pull-requests: write # Comment và update PR
   issues: write # Tạo và cập nhật issues
   security-events: write # Upload security findings (tự động có)
```

## 🔧 Tùy chỉnh Nâng cao

### Điều chỉnh PR Agent Behavior

Thêm các config sau vào env của PR Agent job:

```yaml
env:
   # Tắt auto functions
   github_action_config.auto_review: "false"
   github_action_config.auto_describe: "false"
   github_action_config.auto_improve: "false"

   # Tùy chỉnh review settings
   pr_reviewer.num_code_suggestions: "5"
   pr_reviewer.inline_code_comments: "true"

   # Tùy chỉnh model settings
   config.model: "gpt-4-turbo"
   config.temperature: "0.2"
```

### Điều chỉnh Trivy Settings

```yaml
with:
   scan-type: "fs"
   format: "sarif"
   output: "trivy-results.sarif"
   severity: "CRITICAL,HIGH"
   ignore-unfixed: true
   exit-code: "0" # Không fail workflow nếu có lỗ hổng
   # exit-code: "1"         # Fail workflow nếu có lỗ hổng
```

## 🔍 Monitoring và Debug

### Xem Workflow Logs

1. Vào tab **Actions** trong repository
2. Click vào workflow run
3. Xem logs của từng job:
   -  **PR Agent Review**: Logs của AI analysis
   -  **Trivy Security Scan**: Logs của security scanning

### Debug Common Issues

#### PR Agent không hoạt động:

```bash
# Check secrets
echo $OPENAI_KEY | wc -c  # Should > 0

# Check API connectivity
curl -H "Authorization: Bearer $OPENAI_KEY" \
     https://genai.vnpay.vn/aigateway/llm/v1/models
```

#### Trivy scan fails:

```bash
# Test Trivy locally
docker run --rm -v $(pwd):/workspace \
  aquasecurity/trivy:latest fs --severity CRITICAL /workspace
```

## 🛠️ Troubleshooting

### ❌ PR Agent Issues

#### Problem: PR Agent không comment trên PR

**Nguyên nhân có thể:**

-  OPENAI_KEY không hợp lệ hoặc hết quota
-  API endpoint không accessible
-  Permissions không đủ

**Giải pháp:**

```bash
# 1. Kiểm tra API key
curl -H "Authorization: Bearer $OPENAI_KEY" \
     -H "Content-Type: application/json" \
     -d '{"model":"v_chat","messages":[{"role":"user","content":"test"}]}' \
     https://genai.vnpay.vn/aigateway/llm/v1/chat/completions

# 2. Kiểm tra permissions trong workflow logs
# 3. Verify repository settings → Actions → General → Workflow permissions
```

#### Problem: PR Agent sử dụng sai model

**Giải pháp:**

```yaml
env:
   config.model: "your-preferred-model" # v_chat, gpt-4, etc.
   OPENAI.API_BASE: "your-api-endpoint"
```

### ❌ Trivy Scanner Issues

#### Problem: Trivy scan fails

**Nguyên nhân:**

-  Không có quyền access GitHub Security tab
-  File system scan lỗi

**Giải pháp:**

```yaml
# Thêm debug để xem log chi tiết
- name: Debug Trivy
  run: |
    trivy fs --debug .

# Hoặc giảm severity để test
with:
  severity: "HIGH"  # thay vì CRITICAL
```

#### Problem: SARIF upload fails

```yaml
# Kiểm tra file SARIF được tạo chưa
- name: Check SARIF file
  run: |
     ls -la trivy-results.sarif
     head trivy-results.sarif
```

### ❌ Runner Issues

#### Self-hosted Runner không hoạt động:

```bash
# Kiểm tra runner status
sudo systemctl status actions.runner.*

# Restart runner
sudo systemctl restart actions.runner.*

# Check runner logs
journalctl -u actions.runner.* -f
```

#### Chuyển từ self-hosted sang GitHub-hosted:

```yaml
runs-on: ubuntu-latest # thay vì self-hosted
```

### ❌ Authentication Issues

#### GitHub Token Issues:

```yaml
# Đảm bảo sử dụng đúng token
env:
   GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }} # Tự động có
   # Không cần thêm USER_TOKEN nữa
```

#### API Rate Limits:

```yaml
# Thêm delay giữa các API calls
env:
   config.max_requests_per_minute: "10"
```

## 📊 Performance Optimization

### Tối ưu cho Repository lớn:

```yaml
# Giới hạn file types cho Trivy
- name: Run Trivy scan
  with:
     scan-type: "fs"
     scan-ref: "."
     trivy-config: |
        scan:
          skip-dirs:
            - node_modules
            - .git
            - .github
```

### Tối ưu PR Agent:

```yaml
env:
   # Giới hạn số suggestions
   pr_reviewer.num_code_suggestions: "3"
   # Chỉ review diff, không review toàn bộ file
   pr_reviewer.incremental_review: "true"
```

## 📈 Best Practices

### 1. Repository Setup

-  Bật **Branch protection rules** để require PR review
-  Cấu hình **Required status checks** cho security scan
-  Sử dụng **CODEOWNERS** file cho automatic reviewers

### 2. Workflow Optimization

-  Chạy song song để tiết kiệm thời gian
-  Sử dụng caching cho dependencies
-  Set timeout để tránh workflow chạy quá lâu:

```yaml
jobs:
   pr-agent:
      timeout-minutes: 10
   trivy-scan:
      timeout-minutes: 5
```

### 3. Security Best Practices

-  Không log sensitive information
-  Sử dụng least privilege permissions
-  Regularly update action versions

## 🔄 Workflow Examples

### Trigger cho multiple events:

```yaml
on:
   pull_request:
      types: [opened, synchronize, reopened]
   pull_request_review:
      types: [submitted]
```

### Conditional execution:

```yaml
jobs:
   pr-agent:
      if: github.event_name == 'pull_request'
      # ... rest of job
```

## 📚 Advanced Configuration

### Multi-environment setup:

```yaml
env:
   # Development
   OPENAI.API_BASE: ${{ github.ref == 'refs/heads/main' && secrets.PROD_API_BASE || secrets.DEV_API_BASE }}

   # Model selection based on branch
   config.model: ${{ github.ref == 'refs/heads/main' && 'gpt-4' || 'gpt-3.5-turbo' }}
```

### Custom PR Agent prompts:

```yaml
env:
   pr_reviewer.extra_instructions: |
      Focus on:
      - Security vulnerabilities
      - Performance issues  
      - Code maintainability
      Please provide Vietnamese comments when possible.
```

## 🆘 Support & Contact

-  **Issues**: [GitHub Issues](https://github.com/success-ng/reviewcode-runner/issues)
-  **Discussions**: [GitHub Discussions](https://github.com/success-ng/reviewcode-runner/discussions)
-  **Documentation**: [PR Agent Docs](https://pr-agent-docs.codium.ai/)
-  **Trivy Docs**: [Trivy Documentation](https://aquasecurity.github.io/trivy/)

## 📄 License

[MIT License](LICENSE)

---

## ⚠️ Lưu ý quan trọng

1. **AI Review chỉ mang tính tham khảo** - Developer cần review lại
2. **Security scan có thể có false positives** - Verify manually
3. **API costs** - Monitor usage nếu dùng paid LLM services
4. **Rate limits** - Có thể cần throttle cho repo có nhiều PRs

## 🔄 Changelog

### v2.0.0 (Current)

-  ✅ Sử dụng official PR Agent action
-  ✅ Upload security findings lên GitHub Security tab
-  ✅ Cải thiện error handling
-  ✅ Hỗ trợ self-hosted LLM

### v1.0.0

-  ✅ Basic PR Agent integration
-  ✅ Trivy filesystem scanning
-  ✅ Comment-based reporting
