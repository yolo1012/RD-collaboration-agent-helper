# Git / GitHub 协作核心概念详解：Issue、Pull Request 与 CI

> 本文写给几乎没用过 Git 的读者，用 DevFlow AI 这个项目作为落地场景。
> 每一节都按“它是什么 → 在 GitHub 上长什么样 → 在 DevFlow 里对应什么”来组织。

---

## 0. 先看一张全景图

现代软件团队（尤其是开源项目）的日常开发基本都围绕这样一个闭环：

```mermaid
flowchart LR
    A["Issue #12<br/>登录接口 token 过期返回 500"] --> B["新建分支<br/>fix/login-500"]
    B --> C["写代码 + commit<br/>（本地提交快照）"]
    C --> D["push 并开 PR #15<br/>标题写 Fixes #12"]
    D --> E["CI 自动运行<br/>测试 / 构建 / lint"]
    E -->|失败| F["看日志修代码<br/>再 push"]
    F --> E
    E -->|通过| G["队友 Review<br/>行内评论 / 要求修改"]
    G -->|修改后| E
    G -->|Approve| H["Merge 合入 main"]
    H --> I["Issue #12 自动关闭"]
```

四个关键词一句话版：

| 概念 | 一句话解释 | 回答的问题 |
|---|---|---|
| **Git** | 本地版本控制工具，记录代码每一次变化 | “代码改了什么、谁改的、能不能回滚？” |
| **Issue** | 仓库里的任务 / Bug / 需求讨论帖 | “要做什么？为什么做？” |
| **Pull Request (PR)** | 请求把某个分支的改动合并进主分支 | “这次改动对不对？能不能合？” |
| **CI** | 每次推送 / PR 自动跑的构建、测试、检查 | “改完以后代码还能不能跑通？” |

DevFlow AI 做的事，就是把这些原本分散在 GitHub 页面上的信息同步到自己的数据库，再用 LLM Agent 去分析、总结和给建议。

---

## 1. Git 与 GitHub：先分清这两个东西

- **Git** 是装在电脑上的命令行工具，负责管理本地代码仓库的历史版本（`.git` 目录里存着所有提交记录）。
- **GitHub** 是一个网站/平台，用来托管 Git 仓库，并在 Git 之上加了 Issue、Pull Request、Actions（CI）、Review、权限等协作功能。

可以类比：Git 像 Word 的“修订历史”，GitHub 像把文档放到腾讯文档/飞书上多人协作，还附带任务看板、审批流和自动检查。

### 1.1 Git 最小概念表

| 概念 | 解释 |
|---|---|
| **Repository（仓库）** | 一个被 Git 管理的项目文件夹，内含 `.git` 目录 |
| **Commit（提交）** | 一次“存档点”，包含作者、时间、说明文字和一个 40 位哈希 ID，指向上一个 commit |
| **Branch（分支）** | 指向某个 commit 的可移动指针。默认主分支通常叫 `main` 或 `master`。开发新功能时从 `main` 切一个新分支，互不干扰 |
| **Remote / origin** | 远程仓库地址，`origin` 是 `git clone` 时默认给远程起的名字 |
| **clone** | 把远程仓库完整下载到本地 |
| **fetch / pull** | 拉取远程的新提交（`pull = fetch + merge`） |
| **push** | 把本地的新提交上传到远程仓库 |
| **merge** | 把另一个分支的改动合并进当前分支；两边改了同一处会产生 **冲突（conflict）**，需要手动解决 |
| **diff / patch** | 两次提交或两个分支之间的差异；`patch` 是文本格式的差异内容（`+` 新增行，`-` 删除行） |
| **.gitignore** | 告诉 Git 哪些文件不纳入版本管理（如 `.env`、`node_modules/`、`.data/`） |
| **tag** | 给某个 commit 打标记，常用于发布版本（如 `v1.0.0`） |
| **HEAD** | 当前所在分支/提交的指针 |

### 1.2 最常用的几条命令

```bash
# 1. 克隆仓库到本地
git clone https://github.com/owner/repo.git
cd repo

# 2. 从 main 切一个新分支并切换过去
git checkout -b fix/login-500

# 3. 查看改了什么，选择要提交的文件
git status
git diff
git add app/api/login.py

# 4. 提交（保存一个本地快照）
git commit -m "fix: return 401 when token expires"

# 5. 把分支推到 GitHub（首次推送要加 -u）
git push -u origin fix/login-500

# 6. 之后回到 main 并更新最新代码
git checkout main
git pull
```

`git push` 之后，GitHub 仓库页面上会出现一个黄色的 **Compare & pull request** 按钮，点进去就能创建 Pull Request（见第 3 节）。

> 在 DevFlow 里，后端也是用 `git clone --depth 1` 把仓库拉到 `backend/.data/repos/` 下，然后用 `git log` 等命令读取提交信息，但它**不会**替你 commit 或 push，也不会执行仓库里的代码。

---

## 2. Issue：任务单 / Bug 报告 / 需求讨论

### 2.1 它是什么

Issue 是 GitHub 仓库里的一个“帖子”，每个 Issue 有唯一编号（如 `#12`）。它可以是：

- 🐛 **Bug 报告**：某个功能报错了，附上报错信息和复现步骤
- ✨ **功能需求**：希望加一个功能
- ❓ **问题咨询**：使用方式提问
- 📝 **文档 / 重构 / 运维任务**
- 💬 **讨论帖 / 设计提案**

Issue 的状态只有两种：**open（打开/未解决）** 和 **closed（已关闭）**。关闭不等于“已完成”，也可能是“重复”“不修复”。

### 2.2 Issue 常见字段

| 字段 | GitHub API 字段 | 说明 |
|---|---|---|
| 编号 | `number` | 仓库内自增，`#12` |
| 标题 / 正文 | `title` / `body` | Markdown 文本 |
| 状态 | `state` | `open` 或 `closed` |
| 标签 | `labels` | 如 `bug`、`enhancement`、`documentation`，用于分类筛选 |
| 负责人 | `assignees` | 指派给谁处理（可多个） |
| 作者 | `user.login` | 谁提的 |
| 时间 | `created_at` / `updated_at` / `closed_at` | 创建、更新、关闭时间 |
| 评论 | 需另调 `/issues/{number}/comments` | 讨论过程 |
| 里程碑 | `milestone` | 归到某个版本/迭代 |
| 关联 PR | 靠正文里的关键词或时间线 | 例如在 PR 描述里写 `Fixes #12` 或 `Closes #12`，PR 被合入后 Issue 会自动关闭 |

GitHub REST API 获取仓库所有 Issue：

```
GET /repos/{owner}/{repo}/issues?state=all&per_page=30
```

小坑：GitHub 的 `/issues` 接口**也会返回 Pull Request**（在 GitHub 数据模型里 PR 也是 Issue 的一种），可以用返回项里的 `pull_request` 字段区分。

### 2.3 在 DevFlow 里对应什么

**数据表 `issues`**（定义在 [`backend/app/db/models.py`](../../backend/app/db/models.py)）：

```
id, repo_id, github_issue_id, number, title, body, state,
labels(JSON 列表), author, assignees(JSON 列表),
created_at, updated_at, closed_at
```

**同步逻辑**（[`backend/app/services/repos_sync.py`](../../backend/app/services/repos_sync.py)）：调用 GitHub `/issues` 接口，按 `github_issue_id` 做 upsert（存在就更新，不存在就插入）。连接仓库时默认每种类型只同步最近 5 条（`initial_sync_limit`），手动同步/定时同步用 `.env` 里的 `AUTO_SYNC_LIMIT`（默认 50）。

**Issue 分析 Agent**（`IssueAgent`，对应 Skill `issue-triage`，输出契约见 [`backend/app/schemas/analysis.py`](../../backend/app/schemas/analysis.py)）：

| 输出字段 | 含义 |
|---|---|
| `summary` | 一句话摘要 |
| `conclusion` | 处置结论：进入开发 / 等待澄清 / 关闭 / 拆分 / 合并到已有 Issue |
| `conclusion_reason` | 为什么这么判断 |
| `category` | Bug / Feature / Question / Documentation / Refactor / Test / Ops |
| `priority` | P0 ~ P3 |
| `complexity` | S / M / L / XL 工作量估计 |
| `suggested_owner` / `owner_reason` | 建议负责人及理由（只能来自团队成员或已有 assignee） |
| `duplicate_candidates` | 相似/重复的历史 Issue 候选（含相似度分数） |
| `evidence` | 支撑结论的证据（引用 Issue 正文、RAG 检索结果等） |
| `checklist` / `action_items` | 后续行动清单 |
| `drafts` | 给作者的澄清回复草稿 / 任务拆解草稿（只生成草稿，不会自动发到 GitHub） |
| `confidence` | 置信度 0~1 |

**相关接口**：

```
GET  /api/repos/{repo_id}/issues              列出已同步的 Issue
GET  /api/issues/{issue_id}                   单个 Issue 详情
POST /api/issues/{issue_id}/analyze           Issue 分析（非流式）
POST /api/issues/{issue_id}/analyze/stream    Issue 分析（SSE 流式）
GET  /api/issues/{issue_id}/similar           查找相似历史 Issue
```

前端对应页面：`/issues`。

---

## 3. Pull Request：请求合并代码 + 代码评审的载体

### 3.1 它是什么

Pull Request（PR，国内也常叫“合并请求”）是：“我在自己的分支上改好了代码，请把它合并进 `main`”。一个 PR 里同时承载了：

- **改动内容**：基于两个分支的差异（diff），改动了哪些文件、加了几行删了几行
- **讨论区**：整体评论 + 针对某个文件某一行的行内评论（review comment）
- **评审结论**：Approve（通过）/ Request changes（要求修改）/ Comment（仅评论）
- **CI 状态**：这个 PR 触发的自动检查是成功还是失败
- **状态**：`open`（待处理）、已合并（`merged`）、被关闭但未合并（`closed`）

### 3.2 核心字段与概念

| 概念 | 说明 |
|---|---|
| **base 分支** | 要合入的目标分支，通常是 `main` |
| **head 分支** | 你开发用的源分支，如 `fix/login-500` |
| **changed files** | 变更文件列表：`filename`、`status`（added/modified/removed/renamed）、`additions`（新增行数）、`deletions`（删除行数）、`patch`（差异文本） |
| **diff / patch** | 类似 `@@ -24,6 +24,8 @@` 的文件差异块，`+` 表示新增，`-` 表示删除 |
| **Draft PR** | 草稿状态，表示“还没写完，别合” |
| **Review** | 队友评审：Approve / Request changes / Comment |
| **Review comment** | 行内评论，带文件路径 `path` 和行号 `line`，这是最常见的评审讨论方式 |
| **Status checks** | 挂在 PR 上的 CI 检查结果，可配置为“必须通过才能合并” |
| **Mergeable / Conflict** | 能否自动合并；如果 `main` 上同一文件被改过可能冲突，需要解决后再推 |
| **合并方式** | Merge commit（保留所有提交）/ Squash and merge（压成一个提交）/ Rebase and merge（线性历史） |
| **关联 Issue** | PR 正文写 `Fixes #12`，合并后自动关闭 Issue #12 |
| **Merge readiness（合入就绪度）** | 综合“有没有阻塞问题、review 是否通过、CI 是否全绿、测试是否足够”判断这个 PR 是否可以合并 |

一个 `patch` 长这样（GitHub `/pulls/{number}/files` 返回）：

```diff
@@ -24,6 +24,8 @@ async def login(request):
     token = create_token(user)
+    if token.expired:
+        raise HTTPException(status_code=401, detail="token expired")
     return {"token": token}
```

### 3.3 在 DevFlow 里对应什么

**三张表**：

| 表 | 关键字段 | 对应 GitHub 数据 |
|---|---|---|
| `pull_requests` | `number`, `title`, `body`, `state`, `author`, `base_branch`, `head_branch`, `merged_at`, `created_at` | `/repos/{owner}/{repo}/pulls` |
| `pr_files` | `filename`, `status`, `additions`, `deletions`, `patch` | `/pulls/{number}/files` |
| `pr_review_comments` | `body`, `path`, `line`, `author`, `created_at` | `/pulls/{number}/comments`（行内评审评论） |

同步时每次会先删掉旧的 files/comments 再重新写入，保证和 GitHub 上最新状态一致。注意：当前实现同步的是**文件变更**和**行内 review 评论**，没有单独存 commit 列表和 Approve/Request changes 这类评审结论。

另外项目还提供 **PR snapshot** 能力（`POST /api/pull-requests/{pr_id}/snapshot`、`/worktree`）：把 PR 的 head 分支代码检出到独立的工作目录，方便 Agent 只读地查看该 PR 的完整代码（而不是只看 diff）。

**PR 审查 Agent**（`PRReviewAgent`，Skill `pr-review`）：

| 输出字段 | 含义 |
|---|---|
| `summary` | PR 改了什么 |
| `merge_recommendation` | 合入建议：建议合入 / 修改后合入 / 暂缓 / 拒绝 |
| `recommendation_reason` | 给出建议的理由 |
| `review_findings` | 分级发现，每条含 `severity`（P1/P2/P3）、`title`、`evidence`、`required_action`、`blocking`（是否阻塞合并） |
| `key_changes` | 关键变更 |
| `risk_points` / `blocking_issues` | 风险点 / 阻塞项 |
| `review_checklist` | 人工审查清单 |
| `test_suggestions` | 测试建议 |
| `files_need_attention` | 需要重点关注的文件（敏感文件、大改动、缺少对应测试等） |
| `review_comments` | 针对已有 review comment 的归纳 |
| `confidence` | 置信度 |

Agent 还会参考 Skill 里的检查方向清单（[`backend/app/skills/pr-review/references/risk-checklist.md`](../../backend/app/skills/pr-review/references/risk-checklist.md)）：接口兼容性、权限与安全、并发与状态、测试与发布、可维护性；如果 PR 关联的仓库有失败的 CI（`failed_ci`），会直接影响合入建议。

**相关接口**：

```
GET  /api/repos/{repo_id}/pull-requests         列出已同步的 PR（含 files 和 review_comments）
GET  /api/pull-requests/{pr_id}                 单个 PR 详情
POST /api/pull-requests/{pr_id}/analyze         PR 审查（非流式）
POST /api/pull-requests/{pr_id}/analyze/stream  PR 审查（SSE 流式）
POST /api/pull-requests/{pr_id}/snapshot        为 PR 生成代码快照
POST /api/pull-requests/{pr_id}/worktree        检出 PR 工作树
POST /api/pull-requests/{pr_id}/review-checklist 生成审查清单
POST /api/repos/{repo_id}/pr-snapshots/cleanup  清理 PR 快照
```

前端对应页面：`/pull-requests`。

---

## 4. CI：持续集成与 GitHub Actions

### 4.1 它是什么

CI（Continuous Integration，持续集成）指的是：**每次代码推送或 PR 更新时，自动在云端机器上把代码拉下来、装依赖、跑测试、跑构建、跑代码检查**，然后把结果反馈到 PR 上。好处是问题在合并前就能被发现，而不是合并后炸在线上。

GitHub 自带的 CI 系统叫 **GitHub Actions**。工作流配置文件放在仓库的 `.github/workflows/*.yml` 里，例如：

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:      # 允许在网页上手动点按钮触发

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tests
        run: pytest -q
```

把这段保存为 `.github/workflows/ci.yml` 推到 GitHub 后，仓库的 **Actions** 标签页就能看到每次运行的记录。

### 4.2 GitHub Actions 术语表

| 术语 | 解释 |
|---|---|
| **Workflow（工作流）** | 一个 `.github/workflows/*.yml` 文件定义的一套自动化流程，有名字（`name: CI`） |
| **Event（触发事件）** | 什么时候跑：`push`、`pull_request`、`issues`、`schedule`（定时）、`workflow_dispatch`（手动）等 |
| **Job（任务）** | 工作流里的一个任务，如 `test`、`lint`、`build`；默认并行执行，可用 `needs` 声明依赖 |
| **Step（步骤）** | Job 里顺序执行的一步：要么 `run` 一条 shell 命令，要么 `uses` 一个现成 Action |
| **Runner（运行器）** | 执行 Job 的机器，如 `ubuntu-latest`、`windows-latest`，由 GitHub 提供（也可自托管） |
| **Action（动作）** | 可复用的步骤包，比如 `actions/checkout@v4`（拉代码）、`actions/setup-python@v5`（装 Python）、`actions/cache@v4`（缓存依赖） |
| **Workflow Run（运行记录）** | 一次工作流执行，有唯一 ID、`name`、`status`、`conclusion`、`html_url`、时间等 |
| **Job / Step 结果** | 每个 Job 下有多个 Step，各自记录 `name`、`status`、`conclusion`、`number`，能精确定位是“装依赖”失败还是“跑测试”失败 |
| **Logs（日志）** | 每一步输出的控制台日志，失败时最有用（报错信息、堆栈都在里面） |
| **Artifacts** | 构建产物（如测试报告、打包文件），可下载 |
| **Required status checks** | 分支保护规则里可要求某些 CI 检查必须通过才能合并 PR |

### 4.3 两个容易混淆的字段：status vs conclusion

| `status`（当前状态） | 含义 |
|---|---|
| `queued` | 排队中 |
| `in_progress` | 正在跑 |
| `completed` | 已结束（此时才看 conclusion） |

| `conclusion`（最终结论） | 含义 |
|---|---|
| `success` | 全部成功 ✅ |
| `failure` | 有步骤失败 ❌ |
| `cancelled` | 被取消（如新的 push 顶掉了旧运行） |
| `skipped` / `neutral` / `timed_out` / `action_required` | 跳过 / 中立 / 超时 / 需要人工处理 |

所以判断一次 CI 是否失败，要看的是 `status == "completed"` 且 `conclusion == "failure"`，而不是只看 `status`。

GitHub REST API：

```
GET /repos/{owner}/{repo}/actions/runs                工作流运行列表
GET /repos/{owner}/{repo}/actions/runs/{run_id}/jobs  某次运行的 job/step 明细
GET /repos/{owner}/{repo}/actions/runs/{run_id}/logs  某次运行的日志（zip 文本）
```

### 4.4 在 DevFlow 里对应什么

**数据表 `workflow_runs`**：

| 字段 | 说明 |
|---|---|
| `github_run_id` / `name` | 运行 ID 和工作流名称 |
| `status` / `conclusion` | 如 `completed` / `failure` |
| `html_url` | GitHub 上原始运行页面的链接 |
| `jobs`（JSON） | 从 `/jobs` 接口精简保存的 job 与 step 列表：`id, name, status, conclusion, html_url, started_at, completed_at, steps[]` |
| `logs_text` | 日志文本，**只有 `conclusion == "failure"` 的运行才会去拉取并保存**（最长 80000 字符） |

**CI 排障 Agent**（`CIDebugAgent`，Skill `ci-debug`）：

| 输出字段 | 含义 |
|---|---|
| `failure_type` | 失败类型：`test` / `build` / `lint` / `dependency` / `permission` / `environment` / `unknown` |
| `failure_summary` | 失败摘要 |
| `first_error` | 日志里的第一条关键报错 |
| `root_cause` | 推断的根因 |
| `possible_causes` | 可能原因列表 |
| `fix_steps` / `debug_steps` | 修复步骤 / 排查步骤 |
| `related_files` | 日志里出现、值得关注的相关文件 |
| `is_merge_blocking` / `blocking_reason` | 是否阻塞合并及理由 |
| `confidence` | 置信度 |

**相关接口**：

```
GET  /api/repos/{repo_id}/workflow-runs        列出已同步的 CI 运行
GET  /api/workflow-runs/{run_id}               单次运行详情
GET  /api/workflow-runs/{run_id}/failed-jobs   失败 job/step 摘要
POST /api/workflow-runs/{run_id}/analyze       CI 排障分析
POST /api/workflow-runs/{run_id}/analyze/stream
```

前端对应页面：`/ci`。

> 如果仓库本身没有配置 GitHub Actions，`workflow_runs` 就是空的，`/ci` 页面没有数据，这是正常的。

---

## 5. 三者如何串起来，以及 DevFlow 的多 Agent 如何利用它们

### 5.1 数据流

| GitHub 数据 | DevFlow 表 | 对应 Agent / Skill | 前端页面 |
|---|---|---|---|
| Issue | `issues` | `IssueAgent` / `issue-triage` | `/issues` |
| PR + 文件 diff + review 评论 | `pull_requests` / `pr_files` / `pr_review_comments` | `PRReviewAgent` / `pr-review` | `/pull-requests` |
| Actions 运行 + job/step + 失败日志 | `workflow_runs` | `CIDebugAgent` / `ci-debug` | `/ci` |
| 仓库源码 | 本地 checkout（`.data/repos/`） | 工作区工具（只读列表/读文件/搜索） | `/workspaces` |
| 文档 / 讨论等非结构化文本 | `documents` + Milvus 向量 | 混合 RAG 检索 | `/rag`、`/knowledge` |

同步后的 Issue 描述、PR 说明与 Review 评论、失败的 CI 日志也会被切块、向量化进 RAG 知识库，所以对话 Agent 回答问题时可以引用它们作为证据。

### 5.2 多 Agent 工作流怎么用这三个数据

当你在对话里问“这个 PR 现在能不能合并？”“当前有哪些阻塞项？”这类跨领域问题时，`ChatAgent` 会调用 `workflow.run_engineering_review`：

1. **PlannerAgent**：把问题拆成带依赖关系的 `WorkflowSpec`（例如：先做 PR 审查、CI 排障、Issue 检查，再做安全评估）。
2. **WorkflowOrchestrator**：按依赖关系并行执行就绪的任务；每个失败/缺失任务可以触发最多 1~2 轮重规划（replan）。
3. **ObserverAgent**：检查各任务结果里的合并门禁、跨 Agent 冲突、低置信度、证据缺失、是否需要人工确认。
4. **SynthesisAgent**：把结果综合成一份决策备忘录（结论、依据、阻塞项、下一步）。

每个专用 Agent 在执行时会按需加载自己的 `SKILL.md`（例如 `pr-review` 会加载 `risk-checklist.md`），并把使用的工具、加载的 Skill 版本、验证结果写入 trace。

### 5.3 一个串联例子

- Issue #12（`bug`，assignee 空）：登录接口 token 过期报 500
- PR #15：`fix/login-500` → `main`，修改 `backend/app/api/login.py`，正文写 `Fixes #12`
- CI：`backend-test` 工作流在 PR #15 上运行，`pytest` 步骤失败，结论 `failure`

在 DevFlow 里你会看到：

1. `/issues`：看到 Issue #12，点击分析 → 分类 Bug、优先级 P1、建议负责人、行动项、澄清草稿。
2. `/pull-requests`：看到 PR #15 和改动文件，点击审查 → 结合 diff 和失败的 CI，给出“暂缓”或“修改后合入”以及阻塞项。
3. `/ci`：看到失败运行及日志，点击排障 → 判定 `failure_type=test`，给根因和修复步骤。
4. 在 `/` 对话页问“PR #15 能合并吗？” → 多 Agent 工作流综合三方面证据给出答复。

---

## 6. 动手实验：用 15 分钟亲手走一遍 Issue → PR → CI

建议在 GitHub 上新建一个**自己的公开练习仓库**（比如 `devflow-demo`），不要用安全测试类仓库。需要 `GITHUB_TOKEN` 具备 `Contents`、`Issues`、`Pull requests`、`Actions` 的读取权限。

### 第 1 步：创建仓库和 Issue

1. GitHub 首页 → New repository → 公开、勾选 Add a README。
2. 进入仓库 → Issues → New issue，标题写 `登录接口在 token 过期时返回 500`，正文写两句复现描述，加标签 `bug`，提交。

### 第 2 步：通过网页创建分支和 PR

1. 在仓库里点开 `README.md` → 右上角铅笔图标编辑。
2. 随便加一行内容 → 点击 **Commit changes** 时选 **Create a new branch for this commit and start a pull request**，分支名填 `fix/login-500`。
3. 在打开的 PR 页面里，正文第一行写 `Fixes #1`（把 1 换成你的 Issue 编号），标题写 `fix: return 401 when token expires`，点 Create pull request。

（命令行做法等价于第 1.2 节的 `checkout -b` → 改文件 → `add/commit/push`，再在网页点 Compare & pull request。）

### 第 3 步：添加一个会失败的 CI

先用网页在仓库根目录新建文件 `.github/workflows/ci.yml`：

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Run tests
        run: |
          python -c "assert 1 + 1 == 3, 'intentional failure'"
```

可以直接提交到 `fix/login-500` 分支（选 Commit directly to the `fix/login-500` branch），这样 PR 上会出现一个新的提交，同时触发 CI。

### 第 4 步：观察结果

- 打开仓库的 **Actions** 标签：能看到一次 `CI` 运行，先 `queued` / `in_progress`，结束后点进去能看到 `test` job 里的 `Run tests` step 变红（失败），日志里是 `AssertionError: intentional failure`。
- 回到 PR #1，底部看到红色 ❌ 检查。
- （可选）再开一个分支把断言改回 `1 + 1 == 2`，开第二个 PR，查看绿色 ✅ 的 CI 记录。

### 第 5 步：在 DevFlow 里体验

1. 启动后端（`backend` 目录下 `uvicorn app.main:app --reload --reload-dir app`）和前端（`frontend` 下 `npm run dev`）。
2. 打开前端 `/repos` 页面连接你的练习仓库（会自动同步最近的 Issue、PR、CI 记录；也可以在 `/repos` 点同步）。
3. 依次打开 `/issues`、`/pull-requests`、`/ci`，对每条记录点分析，观察 Agent 输出的结构化字段。
4. 打开对话页，问：
   - “列出当前未关闭的 Issue”
   - “PR #1 能不能合并？有什么阻塞项？”
   - “CI 为什么失败，怎么修？”

### 第 6 步（可选）：修好 CI 看对比

把断言改正确、推送到同一个 PR 分支，等 Actions 变绿后再同步 DevFlow，重新分析 PR，对比合入建议和 CI 结论的变化。

---

## 7. 术语速查表

| 中文/英文 | 含义 |
|---|---|
| Git | 本地版本控制工具 |
| GitHub | 托管 Git 仓库并提供协作功能的平台 |
| repository / repo | 代码仓库 |
| commit | 一次提交（存档点） |
| branch | 分支，如 `main`、`fix/login-500` |
| main / master | 默认主分支 |
| origin | 远程仓库的默认别名 |
| clone / push / pull | 克隆 / 推送 / 拉取 |
| merge / conflict | 合并 / 冲突 |
| diff / patch | 差异 / 差异文本 |
| Issue | 任务单、Bug 报告、需求讨论 |
| label | Issue/PR 的标签 |
| assignee | 指派负责人 |
| Pull Request (PR) | 请求将分支改动合入目标分支 |
| base / head branch | PR 要合入的分支 / PR 来源分支 |
| review comment | PR 里针对某文件某行的行内评论 |
| approve / request changes | 评审通过 / 要求修改 |
| draft PR | 草稿状态的 PR |
| merge readiness | 合入就绪度 |
| CI / CD | 持续集成 / 持续交付 |
| GitHub Actions | GitHub 自带的 CI/CD 系统 |
| workflow | 工作流定义（`.github/workflows/*.yml`） |
| event | 触发事件（push、pull_request…） |
| job / step | 工作流中的任务 / 任务中的步骤 |
| runner | 执行 job 的机器 |
| action | 可复用的步骤包（`uses: actions/checkout@v4`） |
| workflow run | 一次工作流运行记录 |
| status / conclusion | 运行状态（queued/in_progress/completed）/ 最终结论（success/failure/…） |
| logs | 运行日志 |
| artifact | 构建产物 |

---

## 8. 自测问题

能用一两句话回答下面这些问题，说明你已经理解了这套协作模型：

1. commit 和分支是什么关系？为什么开发新功能要新建分支而不是直接在 `main` 上改？
2. Issue 的 `open`/`closed` 和“任务是否完成”是一回事吗？
3. PR 里的 `base` 和 `head` 分别指什么？`patch` 里的 `+`/`-` 行是什么意思？
4. PR 正文写 `Fixes #12` 会发生什么？
5. 一次 CI 运行的 `status` 是 `completed`，`conclusion` 是 `failure`，说明什么？只看 `status` 能判断失败吗？
6. Issue、PR、CI 在 DevFlow 里分别存在哪张表？分别由哪个 Agent/Skill 分析？
7. DevFlow 为什么不会直接把 Agent 的分析结果自动发到 GitHub？（提示：SafetyAgent / ActionDraft 只生成草稿，需人工确认）
8. 一个仓库连上 DevFlow 后 `/ci` 页面是空的，可能是什么原因？
