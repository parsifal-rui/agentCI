# GitHub Agentic Workflows × 自有模型平台 整合调研

## 三个方向

| 方向 | 要点 |
|------|------|
| **方案一** | 平台提供 OpenAI 兼容 API，用户填 `OPENAI_BASE_URL` + Key，workflow 用我们模型跑日报/Code Review 等。 |
| **方案二** | 提供开箱即用模板（自动翻译 Issue、Code Reviewer 等），把 API 和场景绑定，降低使用门槛。 |
| **方案三** | 提供带 GPU 的 Self-hosted Runner 镜像，用户注册后 `runs-on: self-hosted`，消耗我们算力跑重度任务。 |

当前优先实施**方案一**。

---

## 方案一：已实施步骤与难点

### 操作步骤

1. **安装 gh-aw**  
   - 安装 `gh` 并 `gh auth login`。  
   - 安装扩展：`gh extension install github/gh-aw`（国内可手动下载 [releases](https://github.com/github/gh-aw/releases) 的 `linux-amd64`，拷到 `~/.local/share/gh/extensions/gh-aw/gh-aw` 并 `chmod +x`）。

2. **新建 workflow**  
   - 在 `.github/workflows/` 下建 `.md` 文件（如 `test.md`），写 frontmatter + 自然语言说明。  
   - `engine: codex`（字符串），API 配置放在顶层 `env:`：`OPENAI_API_KEY`、`OPENAI_BASE_URL`（我们平台地址）。

3. **编译**  
   - 在仓库根目录执行 `gh aw compile`，生成 `.lock.yml`。

4. **配置 Secret**  
   - 在 GitHub 仓库 Settings → Secrets → Actions 添加 `DRUN_MAAS_KEY`（平台 API Key）。

5. **提交并触发**  
   - 提交 `.md` 与 `.lock.yml`，在 Actions 页手动 Run 或 `gh aw run <workflow-name>`。

### 难点与注意

- **frontmatter 限制**：本机 gh-aw 的 schema 只允许 `engine: codex`（字符串），不能写 `engine.env`，故 API 配置需放在顶层 `env:`。
- **标题必须 ASCII**：第一个一级标题会变成 job id（如 `workflow-每日仓库活动日报`），含中文会导致 Actions 表达式解析报错，需用英文 id（如 `# daily-repo-status`）。

---

## 当前阻塞：接口不一致

Codex 请求的是 **`/v1/responses`**（OpenAI Responses API），而当前平台只提供 **`/v1/chat/completions`**（Chat Completions），导致 404，Agent 无法拿到模型输出，自然也不会写 JSONL、创建 Issue。

**可选解决**：平台侧支持 `/v1/responses` 或做转发到现有 completions；或等待 gh-aw 提供仅使用 completions 的引擎/配置。
