# `~/projects/` 最近半个月活跃项目 Harness 情况报告

- 扫描时间：2026-12-27（CST）
- 时间窗口：2026-12-12 至 2026-12-27（最近 15 天，12 月 12 日为边界日，相关项目一并列入）
- 范围：`~/projects/` 一级目录中在窗口内有文件改动或 Git 提交的项目；包含 Git 仓库、Git worktree、非 Git 目录
- 说明：以下只记录文件内容、文件存在情况、提交记录和目录结构事实

## 总览

| 项目 | 类型 / Git 状态 | 窗口内活动 | 根目录 AGENTS.md | `.agent` / `.agents` / 其他 harness 文件 |
|---|---|---|---|---|
| `monk-by-the-sea` | Git 仓库，分支 `creative-reset` | 145 个提交（12-15 至 12-21）；`direction.md` 有未提交改动 | 有 | `.agents/diff.py`、`.agents/skills/sea-music/SKILL.md` |
| `lantian-law-course` | Git 仓库 | 2 个提交（12-13） | 有 | 无 |
| `Sanctuary-server-declarative` | Git worktree，分支 `plan/scoped-releases-and-modular-apply` | 35 个提交（12-13 至 12-23）；22 项未提交改动 | 有 | `agents/README.md`（目录名是 `agents/`，不是 `.agent/`） |
| `Sanctuary-backup-20261227` | Git worktree，分支 `backup/rebuild-capture-20261227` | 37 个提交（含继承自 declarative 的 35 个，另有 12-27 的 2 个新提交） | 有（与 declarative 相同） | `agents/README.md`（与 declarative 相同） |
| `Sanctuary-server-rebuild` | Git worktree，分支 `rebuild` | 3 个提交（12-23）；`README.md`、`memory.md` 有未提交改动，`docs/` 未跟踪 | 有 | `memory.md`、`docs/`、`reference/`、`artifacts/` |
| `Sanctuary-server.bak` | Git 主仓库（上述三个 worktree 共享其 `.git`），分支 `ansible-ai-dev-nspawn-refactor` | 窗口内无自身提交（最后提交 08-22）；`.git` 因 worktree 操作在窗口内更新 | 有（旧版） | 无 `agents/README.md` |
| `case-apprentice` | Git 仓库 | 2 个提交（12-23） | 无 | 仓库根目录即 Pi Skill：`SKILL.md`、`references/workbench.md` |
| `doublecheck` | 非 Git 目录 | 12-27 有文件改动 | 无 | `.agents/skills/frontend-design/`、空的 `.agents/skills/doublecheck/` |
| `christmas-vibecoding-workshop` | Git 仓库 | 2 个提交（12-12） | 无 | `playground/`、`play3/`、`play4/` 下各有 `.opencode/skills/` |
| `christmas-santa` | Git 仓库 | 4 个提交（12-12） | 无 | 无 |
| `2026-year-report` | 非 Git 目录 | 12-21 有文件改动 | 无 | 无 |
| `pi-auto-proxy` | 非 Git 目录 | 12-21 有文件改动 | 无 | 无 |
| `law-study` | 非 Git 目录 | 12-13 有文件改动 | 无 | 无 |
| `Sanctuary-server` | 非 Git 目录 | 12-21 生成 `.ansible/galaxy_cache` | 无 | 无 |
| `gugu-harness-template` | 空目录 | 12-27 创建/更新 | 无 | 无 |

---

## 1. `monk-by-the-sea`

### 项目与活动事实

- Git 仓库，当前分支 `creative-reset`。
- 窗口内 145 个提交，提交时间从 2026-12-15 11:57 到 2026-12-21 14:51。
- 工作区有未提交改动：`direction.md`。
- `.github/workflows/check.yml` 包含两个 job：`test`（Python 单元测试）和 `worlds-browser`（Playwright/Chromium 校验 Worlds 页面）。

### `AGENTS.md` 内容

1. 开头要求所有 Agent（含子代理）先读 `production/memory.md`（项目记忆），核对分支与当前认可版本，再读 `MINIMAL_EXAMPLE.md`（制作流程）中的阶段关系和本轮负责的一节；之后核对 `direction.md`（导演方向）、本轮输入与交付要求，并查阅参考实现源码和工具入口。
2. “每次生成前，先与导演确认技术管线”：每轮新作、改版或试渲前向导演说明生成内容、沿用 Demo 的哪些做法、逐项差异及影响；得到明确确认后才动手；默认方案不等于已获授权；执行中变更管线需重新确认；主代理把确认范围、差异和导演原话交给子代理，子代理遇到新差异交回主代理询问。
3. “分工”：
   - Music Agent 使用 `.agents/skills/sea-music/SKILL.md`。
   - World Agent 读 `production/roles/world.md`，一个会话专注一幅画。
   - Sequence Agent 读 `production/roles/sequence.md`，一个会话负责一段。
   - Critic 仅在导演邀请时观看，先独立描述观感，再对照创作意图，没有否决权。
   - 在仓库根目录用 `./sea` 运行项目命令；`./sea doctor` 做环境检查；`python …` 可用 `./sea python …` 执行。
   - 工具构建、审阅包和格式见 `studio/README.md`（`./sea studio`）；渲染命令见 `film/README.md`（`./sea film`）；浏览器查看 diff 用 `./sea python .agents/diff.py`（可追加 `--cached` 或提交范围），结果存入 `build/diffs/`。
4. 会话结束规则：只更新 `production/memory.md` 中当前生效版本与状态的索引；每项指向权威文件位置，并附最后更新提交、日期时间和会话 ID；历史版本留在 git 与快照中；决定、导演原话和理由留在对应文档，不写入项目记忆；新决定写回对应文档，段落进度写入该段唯一的 `handoff.md`；只记录已发生的事；保留导演原话、历史版本及可重新取得的素材位置；不要把聊天记录或本机 build 路径当作唯一交接。
5. 工作室协作规则：导演在外部文档或对话中表达意图和决定；三个 Studio 只展示当前提案并收集标注；Agent 负责整理计划、核对标注对应的素材与版本、执行修改和文件回滚；按 `studio/README.md` 记录快照与提交；导演没有明确表态时保持待审。
6. 展示规则：说明画面改动或提出视觉构想时，优先给实图或短片，方便打开就直接打开并附可重开的路径；渲染器实验展示实际输出并注明测试/已正式实现；未提供视觉示例时询问是否需要预览；Music、Sequence 或 Worlds 提案准备好后，直接在本机浏览器打开对应提案。

### `.agents/` 内容

- `.agents/diff.py`：把当前 `git diff` 渲染为 HTML 并在浏览器打开；按文件和 hunk 分块，用行内高亮显示增删；输出到 `build/diffs/<HEAD>-<diff哈希前12位>.html`。
- `.agents/skills/sea-music/SKILL.md`：Music Agent 技能说明。包含 7 步流程：读本轮 brief 关联的导演文档；核对演奏来源、授权、时长和音频哈希并完整聆听；在 `studio/catalog/music.json` 或独立清单中写 `id`、`version`、`brief`、`briefTitle`、`reading`、`plan`、`sections`；用 `python -m studio music --manifest … --snapshot …` 生成提案并交导演标注；收到 `music-notes.json` 后核对 `groups[].ref` 哈希并按整曲绝对秒数回听；只有导演明确认可分段后才生成 `production/master-score.json` 并用 `python -m studio.soundtrack` 检查交接；交接后结束。

### `AGENTS.md` 提到的文件及其作用

| 文件 / 路径 | 作用 |
|---|---|
| `production/memory.md` | 项目记忆，只存当前生效版本与状态指针；包含当前分支、最后更新提交/时间/会话 ID，以及导演方向、音乐总谱、各画作世界提案、画面基线、原画资料与已认可世界的条目。 |
| `MINIMAL_EXAMPLE.md` | 制作流程说明，以《洪水之夜》→《海边僧侣》为例列出音乐分析、世界生成、连续编排三个阶段的关系、输入、Agent 工作、交付物和参考实现。 |
| `direction.md` | 导演方向原文，包含水/海水、becoming、ASCII 动画、钢琴曲、画作顺序与分镜头计划等。 |
| `.agents/skills/sea-music/SKILL.md` | Music Agent 技能说明。 |
| `production/roles/world.md` | World Agent 工作规范：读导演方向、原画和 world 标注，核对版本/哈希，做分层、空间与运动设计，交付可实时重绘的 WebGL 2 提案。 |
| `production/roles/sequence.md` | Sequence Agent 工作规范：按音乐总谱连续区间接续，继承相机/粒子状态，做连续编排，写 `production/sequences/<ID>/handoff.md`。 |
| `README.md` | 项目说明与命令入口；`AGENTS.md` 指向 `README.md#project-commands`。包含 `./sea doctor`、`./sea studio`、`./sea film`、`./sea unittest` 等用法和构建/查看说明。 |
| `./sea` | 项目启动器，定位 Python 3.12 环境并转发 `doctor`、`studio`、`film`、`film.inspect_world`、`unittest`、`python` 子命令。 |
| `studio/README.md` | 提案与标注说明：给导演的流程、给 Agent 的流程，Music/Sequence/Worlds 提案、`publish-world`、手动打包、文件交接与回滚、验证。 |
| `film/README.md` | 影片引擎说明：复现影片、检查独立世界、按声音导演/按帧审阅、扩展引擎、来源。 |
| `.agents/diff.py` | 浏览器查看工作区 diff 的工具。 |
| `production/master-score.json` | 已认可的音乐总谱，供编排定位；`sea-music` 技能中规定只有导演认可分段后才写入。 |
| `production/worlds/` | 世界提案目录；其中有各画作的版本目录（如 `square-v001`、`ophelia-v004`、`kelp-v008` 等）和 `README.md`（原画资料与已认可世界索引）。 |
| `film/score.py`、`film/score.json` | `MINIMAL_EXAMPLE.md` 中列出的音频特征/候选起音工具和短片时间标记参考实现。 |
| `film/worlds/deluge/`、`film/worlds/monk/` | `MINIMAL_EXAMPLE.md` 中列出的参考世界实现目录，包含 `analyze.py`、`world.json`、`world.glsl`。 |
| `film/transitions/passage.glsl` | `MINIMAL_EXAMPLE.md` 中列出的槽位分配、格内重生与转场参考实现。 |
| `film/engine.vert` | `MINIMAL_EXAMPLE.md` 中列出的投影、字号与翻转参考实现。 |
| `shaders/ink.frag` | `MINIMAL_EXAMPLE.md` 中列出的字形与字外填色参考实现。 |
| `glyphs.py` | `MINIMAL_EXAMPLE.md` 中列出的字库与编号工具。 |

---

## 2. `lantian-law-course`

### 项目与活动事实

- Git 仓库，工作区干净。
- 窗口内 2 个提交，时间均为 2026-12-13。
- 根目录有 `AGENTS.md`；无 `.agent` / `.agents` 目录。

### `AGENTS.md` 内容

- 说明课程在 `gugu-py/lantian-law-course` 中维护；每次网站修改都要同步到这个 GitHub 仓库。
- 发布前运行 `tests/smoke.py`，核对现有部署版本。
- 常规发布由 GitHub Actions 自动完成；手动发布使用 Cloudflare MCP。
- 网站入口为 `worker.js`，正文模块为 `public/index.html`。
- 发布后比对公开首页与已提交文件的 SHA-256。
- 保持旧学习进度和笔记兼容。
- 区分真实案卷、媒体转述与教学假设。
- 甲乙题干只呈现事实，理由和后果放入默认折叠的解析。
- 新增题目或输入区时同时检查明暗主题及按题复制。
- 不要提交凭证、真实学习笔记或浏览器配置。

### `AGENTS.md` 提到的文件及其作用

| 文件 / 路径 | 作用 |
|---|---|
| `tests/smoke.py` | Playwright/Chromium 冒烟测试：启动本机 HTTP 服务，检查主题切换、不同屏幕宽度下的页面、概念卡、题目复制、笔记、对话框、剪贴板内容等，并断言无页面错误。 |
| `worker.js` | Cloudflare Workers 入口，通过模块上传 API 将 `public/index.html` 作为 text/plain 模块随入口一起上传。 |
| `public/index.html` | 课程单文件正文/源码（约 182 KB），包含课程内容、概念库、案件档案、界面和交互脚本。 |
| `.github/workflows/deploy.yml` | GitHub Actions 工作流：在 `main` 分支相关路径变更或手动触发时，先安装 Playwright 并运行 `tests/smoke.py`，再运行 `scripts/deploy.mjs` 上传并校验线上首页。 |
| `scripts/deploy.mjs` | 通过 Cloudflare Workers API 上传 `worker.js` 和 `public/index.html`，随后轮询线上首页并比对 SHA-256。 |
| `README.md` | 项目说明：本地使用方式、测试命令、维护与部署流程、首次启用所需的 Actions secrets。 |

---

## 3. Sanctuary 相关仓库簇

### Git worktree 关系事实

- `Sanctuary-server.bak` 是主仓库，`.git` 被以下三个 worktree 共享：
  - `Sanctuary-server-declarative` → 分支 `plan/scoped-releases-and-modular-apply`（commit `6265255`）
  - `Sanctuary-server-rebuild` → 分支 `rebuild`（commit `dff0271`）
  - `Sanctuary-backup-20261227` → 分支 `backup/rebuild-capture-20261227`（commit `edb432c`）
- `git worktree list` 还列出 5 个位于 `/tmp/tmp.*` 的 prunable worktree。
- 主仓库自身位于分支 `ansible-ai-dev-nspawn-refactor`，最后提交为 2026-08-22；窗口内没有主仓库自身提交，但其 `AGENTS.md` 仍在，内容为旧版工具指引（未包含 `agents/README.md` 引用）。

### 3.1 `Sanctuary-server-declarative`

#### 项目与活动事实

- 窗口内 35 个提交，从 2026-12-13 15:36 到 2026-12-23 22:02。
- 工作区有 22 项未提交改动（`git status --short` 计数），涉及 `config/storage.yml`、`config/system.yml`、`docs/family-storage-architecture.md`、`roles/users_acl/tasks/*`、多个 `scripts/*`、多个 `tests/*` 等。
- 根目录有 `AGENTS.md`；另有 `agents/` 目录（不是 `.agents/`），其中只有 `agents/README.md`。

#### `AGENTS.md` 内容

- 开头指示：开始任务前先读并遵循 `agents/README.md`（项目 SOP、完成条件和 harness 变更需人工批准）。
- “Python control tools”：
  - 使用现有 `venv`，不要把 Ansible 工具装进系统 Python。
  - 用 `venv/bin/python -m pip install -r requirements-control.lock` 复现环境。
  - 从仓库根目录运行 Ansible 和 YAML 命令以便发现 `ansible.cfg`。
  - 在受限环境运行 `ansible-lint`、pre-commit 或 pip 时设置 `XDG_CACHE_HOME=.cache ANSIBLE_HOME=.ansible`；Make 会自动导出两者。
  - 使用 `venv/bin/ansible-playbook`、`venv/bin/ansible-lint`、`venv/bin/yamllint`、`venv/bin/pre-commit` 或先激活 venv。
  - 新增顶层 Python 工具时更新 `requirements-control.in`，验证新环境后重新生成 `requirements-control.lock`。
  - `ansible.cfg` 将 Ansible home 指到被忽略的项目内 `.ansible/` 目录。
- “Long-running commands and logs”：
  - 始终通过 systemd 启动 `make vm-release-cycle` 及其他长任务，使用具名 user service，不用前台 shell、`nohup`、`&` 或 `--scope`；systemd 不可用就停下并报告阻塞。
  - 给出了 `systemd-run --user --unit="$job" --working-directory="$PWD" --expand-environment=no --property=Type=exec bash -c '…'` 模板，日志和退出状态写入 `artifacts/`。
  - 启动和进度报告中给出实际 unit 名、状态路径和可复制的 `tail -n 50 -F <log-path>`。
  - 不反复查看活跃日志或轮询；等待一次最多 600 秒；失败/断开则保留运行并给出 `systemctl --user status <unit>`；重试前检查已有 job；服务启动不等于成功，要检查保存的退出码。
- “Fedora system tools”：
  - VM harness 使用已安装的 `virsh`、`virt-install`、`qemu-img`、`cloud-localds` 和带 `cloud-init` 的 Fedora cloud guest image。
  - 宿主机准备与验证使用已安装的 Podman、Syncthing、SMART、Btrfs、NetworkManager、firewalld、OpenSSH、ACL、util-linux、Git、Make、jq。
  - 控制宿主机安装了 `wireguard-tools`、`restic`、`cloud-utils-cloud-localds`。
  - 目标主机通过 phase-1 roles 安装 `btrbk`、`restic`、`awscli2`、`jq`、`btrfs-progs`、`util-linux`；`btrbk` 负责只读本地快照及 7-daily/4-weekly 保留，Restic 只备份最新只读快照并独占云端保留/删除（7 daily、4 weekly、12 monthly）。
  - S3 lifecycle JSON 只允许 Standard-to-Standard-IA 转换，禁止 expiration、delete-marker cleanup、non-current-version expiration、abort rules、Archive/Deep Archive。
  - 使用 `make vm-release-cycle` 做干净 P1 VM 验收，证据写到被忽略的 `artifacts/`。
  - 使用 `scripts/hash-tree.sh` 做恢复哈希，`scripts/redact-artifacts.sh` 在分享原始 artifacts 前脱敏，`scripts/collect-prod-facts.sh` 仅用于只读生产发现。
  - 生产变更需要 `scripts/prod-guard.sh`：干净的精确 tag 或精确 `SANCTUARY_PROD_COMMIT`。
  - Jellyfin、ddns-go、qBittorrent 是由各自 role/container 管理的服务负载，不是控制节点必需 CLI 依赖；ffmpeg 通常保留在固定 Jellyfin 容器内。
- “Safety boundaries”：
  - 上述系统包只准备控制/VM 测试宿主机；生产包状态属于 Ansible roles，必须通过分阶段生产 gate 应用。
  - 不要从这个开发机推断真实磁盘 ID、NIC 名、GPU 设备、secrets、公网行为或路由器设置。

#### `agents/README.md` 内容

- 标题 “Sanctuary agent SOP”。
- 核心句：用户决定使用感受；把用户描述的摩擦当作设计要求；推荐能带来该体验的最简单安全设计；约束挡路时解释并给出最接近的安全替代方案。
- 四步：1) 定义完成（用户需要做什么、什么能证明有效、获授权范围）；2) 检查现实（检查当前 worktree 和相关代码/runbook，handoff 只是线索不是实时状态或行动许可）；3) 做最小充分工作（复用已有内容，用日常语言解释复杂度、维护/恢复成本、时间/带宽/存储成本，在批准边界停下）；4) 验证并报告（对照原始标准检查结果，说明改了什么、验证了什么、仍不确定什么、用户如何检查）。
- 每个任务教一个小概念：从用户观察出发，命名概念，说明它在这里为什么重要。
- “Keep production reachable”：优先小的可独立部署变更；从观察到的生产出发；根据操作影响匹配保护；保护数据、访问和恢复；把部署摩擦当缺陷，先修复阻塞路径。
- “When is a task done?”：每个请求结果都需要对应层级的证据；下载不证明离线安装可用，VM 通过不证明生产已部署；检查被阻塞时报告缺口和下一步安全步骤，不声称成功。
- “Changing the harness”：只有用户要求时才用 `/skill:retro`；提出具体改进和预期收益；修改 harness 前等待明确的人工批准；执行任务或 retro 的批准不等于改规则的批准。

#### `AGENTS.md` 提到的文件及其作用

| 文件 / 路径 | 作用 |
|---|---|
| `agents/README.md` | Sanctuary agent SOP：四步工作法、完成标准、保持生产可达、harness 变更需人工批准。 |
| `requirements-control.in` / `requirements-control.lock` | 控制节点 Python 顶层工具依赖清单与锁定文件。 |
| `ansible.cfg` | Ansible 配置，把 Ansible home 指到项目内被忽略的 `.ansible/`。 |
| `.cache/`、`.ansible/` | 被忽略的工作区缓存目录，分别用于 `XDG_CACHE_HOME` 和 `ANSIBLE_HOME`。 |
| `Makefile` | 所有受支持操作的入口；包含 `setup`、`validate`、`resolve`、`static`、`vm-release-cycle`、`vm-scope-test`、`vm-family-*`、`prod-*`、`family-*` 等目标（见目录清单）。 |
| `scripts/hash-tree.sh` | 对目录内所有文件按排序输出 SHA-256 哈希。 |
| `scripts/redact-artifacts.sh` | 用 sed 将 PrivateKey、PresharedKey、password、token、AKID、Serial 等字段替换为 `[REDACTED]`。 |
| `scripts/collect-prod-facts.sh` | 进入仓库根目录并 `exec make prod-facts`，用于只读生产事实收集。 |
| `scripts/prod-guard.sh` | 生产 guard：要求工作区干净（含无未跟踪文件）且 HEAD 为精确 tag 或等于 `SANCTUARY_PROD_COMMIT`。 |
| `config/applications.yml`、`config/ports.yml`、`config/services.yml`、`config/storage.yml`、`config/system.yml` | 声明式配置文件（五个文件）。 |
| `docs/declarative-architecture.md` | `README.md` 指向的声明式架构说明。 |
| `docs/production-runbook.md` | `README.md` 指向的生产 runbook。 |
| `docs/ansible-access-bootstrap.md` | 新主机 Ansible 访问初始化说明。 |
| `docs/family-storage-architecture.md` | 家庭存储架构说明（身份、ACL、Samba、Syncthing、备份模型）。 |
| `docs/vm-acceptance.md` | VM 验收范围和仅生产排除项说明。 |
| `docs/plan/production-resolution-handoff.md` | `README.md` 中指向的生产快照刷新/离线回归说明。 |
| `docs/plan/remote-deployment.md` | `README.md` 中指向的远程部署/VM runner 说明。 |
| `roles/` | 32 个 role 目录：`ai_dev`、`base`、`btrbk_snapshots`、`btrfs_maintenance`、`ddns_go`、`declarative_ports`、`declarative_preflight`、`declarative_storage`、`downloader`、`facts_report`、`forgejo`、`hermes`、`jellyfin`、`mosh`、`network`、`offline_library`、`podman_rootless`、`ports`、`preflight`、`restic_local`、`restic_s3`、`root_growth`、`samba_family`、`smart_monitor`、`ssh_hardening`、`storage`、`syncthing`、`users_acl`、`verify`、`vm_s3_backend`、`wireguard`、`_shared` 等。 |
| `artifacts/` | VM 验收、长任务日志/状态和证据输出目录（被 Git 忽略）。 |

### 3.2 `Sanctuary-server-rebuild`

#### 项目与活动事实

- 窗口内 3 个提交，时间均为 2026-12-23。
- 工作区状态：`M README.md`、`M memory.md`、`?? docs/`。
- 根目录有 `AGENTS.md` 和 `memory.md`；无 `agents/`、`.agents/` 目录。
- 另有 `docs/`（3 个文件）、`reference/`（私有参考快照）、`artifacts/`（脚本与日志/状态）。

#### `AGENTS.md` 内容

- 顶部目标：任何时候都可以放心地重装服务器，而不害怕丢失数据或丢失远程连接；“Make the safe path the easiest path”以及如果今晚系统盘故障，这个改动是否更容易恢复控制权和数据。
- “Start here”：读 `memory.md` 了解定位，读 `README.md` 了解 owner 的目标和恢复标准；检查 worktree、分支和本地改动；记忆只是指针，不是实时状态证明或行动许可。
- “One workflow”：
  1. 理解：把用户对摩擦的体验当需求；只问会改变决策的未知项。
  2. 只读检查：区分 owner 想要什么、服务器上观察到什么、本地代码提议什么、测试证明了什么；联系生产前即使只是发现也要获得授权。
  3. 提交提案并等待用户批准后再实现：说明目标、当前事实、最简单充分方案、权衡、对数据和访问的风险、验收检查和确切停止点；小任务几句话即可；已批准提案的日常实现选择不必重新提交。
  4. 在范围内执行：按批准步骤独立工作；重要假设失败、风险增加或范围扩大时暂停并重新提交修订提案。
  5. 验证并报告：说明改了什么、通过了什么、还有什么未证明、用户如何检查/使用/恢复；通过实际效果解释一个有用概念。
- “Engineering decisions”：优先现有工具和小的独立可部署变更；用时间、存储、带宽和维护者解释复杂度；把部署摩擦当缺陷；按实际影响而非应用名选择保护；未知影响不等于隔离；应用操作与存储、远程访问分开；绝不把失败的窄操作静默升级为全量 reconcile。
- “Approval and recovery boundaries”：
  - 本地实现和隔离测试可在批准提案内进行；昂贵测试或 VM reset 前说明目标和成本。
  - 精确的生产变更、停机或重启需明确批准；删除、格式化或不可逆迁移需单独批准；设计/测试/检查批准不是部署批准。
  - 访问变更需验证独立于被改路径的 fallback；重装会中断会话；需要测试过的独立管理通道或现场控制台；依赖数据或应用前先用全新外部登录证明访问，重建后重启再证明一次。
  - 软件可替换，但可写状态、密钥、身份不可假设可重建；先只读检查幸存磁盘；在冒险动原件前验证不可替代数据的独立副本并恢复到隔离位置；同盘快照和暂存副本不能防磁盘故障。
  - `reference/` 是私有、非活跃快照：只读必要内容；禁止从它部署、提交或在输出/日志中暴露凭证。
- “Long jobs”：所有长任务从一开始就用具名 `systemd-run --user` 服务，日志私有保存在被忽略的 `artifacts/`，退出码单独写 status 文件；保持 release test checkout 干净不变；报告 unit、状态路径和 `tail -n 50 -F <log>`；不查看活跃日志或频繁轮询；一次最多等 600 秒；重试前检查已有 job；检查保存的退出码；完成后只读必要片段。
- “Memory and harness changes”：
  - 只在 handoff 变化时更新 `memory.md`；替换而不是追加；最多 8 行：必要文件链接、一个 UTC 时间戳和会话 ID（`date -u`、`PI_SESSION_ID` 或 `unknown`）、当前进度和一个下一步或阻塞项；丢掉过期链接；不写历史、日志、secrets 或规则。
  - 例行状态更新不是规则变更；只有用户要求时才用 `/skill:retro`；提出最小有用规则变更及收益；修改 harness 前等待明确批准。

#### `memory.md` 内容

当前文件共 5 行：

- 链接行：`[架构](README.md) · [备份计划](docs/system-drive-backup.md) · [工作规范](AGENTS.md)`
- 更新行：`更新：2026-12-27T12:53:40Z · 会话 01a2b726-0c1d-7134-9484-abb0e0c4bdde`
- 状态行：入口、盘点和部分应用状态位于 `~/.local/state/Sanctuary-Recovery/20261227T124017Z/` 与服务器 `/srv/data/@rebuild-backup/20261227T124017Z/`，明文，15 项及清单核对通过。
- 进度行：独立工作树 `../Sanctuary-backup-20261227` 的 `38a6d65` 已通过生产守卫并完成复制；服务器副本仅 root 可访问。
- 下一步行：确认过滤归档与 Samba 账户库的一致性方案；外网新登录与路由器尚未验证；未重装。

#### `AGENTS.md` / `memory.md` / `README.md` 提到的文件及其作用

| 文件 / 路径 | 作用 |
|---|---|
| `memory.md` | 最多 8 行的会话交接指针：必要文件链接、UTC 时间戳、会话 ID、当前进度、下一步/阻塞项；由 `AGENTS.md` 规定替换式更新。 |
| `README.md` | 重建项目的目标与目标架构说明：Host、Data、Apps、AI House 四部分职责与边界、软件如何使用数据、验收标准（先恢复连接、再接回数据、最后重建服务）、当前边界、本机参考资料说明。 |
| `docs/data.md` | Data 设计文档：文件目录（`private/<user>/` 下 `Backup/`、`Sync/`、`Drive/`、`Restore/` 与 `shared/`）、`config/data.yml` 约定（storage/family/resources/protection）、权限域与 `sanctuary cp/mv/restore`、保护等级。 |
| `docs/apps.md` | Apps 设计文档：`config/apps.yml` 通用字段、应用如何向 Data 申请存储、Rootless Podman/Quadlet、DDNS-Go 例外、`running`/`stopped`/`retired` 状态语义。 |
| `docs/system-drive-backup.md` | 系统盘备份与迁移计划：范围与观察证据、排除 Hermes、目标位置与格式、备份文件索引（manifest/facts/access/state/filesystem/verification）、远程访问精确恢复要求（网络、DDNS-Go、WireGuard、防火墙、SSH）、执行与批准 gate。 |
| `reference/` | 旧工作树的本机私有参考快照，不进入 Git；保留 `config/`、`inventories/prod/`、`.secrets/`、`ansible.cfg` 的相对位置；`AGENTS.md` 要求只读必要内容、禁止从其部署/提交/暴露凭证。 |
| `artifacts/` | 长任务日志和状态文件输出目录；当前包含 `archive_filesystems.py`、`capture_access.py`、`capture_state.py`、`sizing.py`、`survey_root.py` 以及多组 `sanctuary-*.log` / `.status` 文件。 |
| `/skill:retro` | `AGENTS.md` 中提到的 retro 技能命令，仅在用户请求时使用；修改 harness 前需明确人工批准。 |
| `PI_SESSION_ID` | `AGENTS.md` 中会话 ID 的来源之一（另有 `date -u` 或 `unknown`）。 |

### 3.3 `Sanctuary-backup-20261227`

#### 项目与活动事实

- Git worktree，分支 `backup/rebuild-capture-20261227`，继承 `Sanctuary-server-declarative` 的提交历史。
- 窗口内 37 个提交：其中 35 个与 declarative 相同（2026-12-13 至 12-23），另有 2 个 2026-12-27 的新提交：
  - `38a6d65` 2026-12-27 20:53:07 `Copy only the pinned recovery kit to a new root-only Btrfs subvolume`
  - `edb432c` 2026-12-27 21:07:27 `Append verified filesystem and Samba archives without replacing recovery files`
- 新提交各新增一个脚本：`scripts/copy-rebuild-kit.py`、`scripts/append-rebuild-archives.py`。
- `AGENTS.md` 与 `agents/README.md` 和 `Sanctuary-server-declarative` 中的内容逐字节相同（`diff` 无差异）。
- 没有 `memory.md`。
- `artifacts/` 中有 12-27 的日志和状态文件：`sanctuary-kit-20261227T125324Z.log/.status`、`sanctuary-append-20261227T130734Z.log` 等。
- 有 `agents/README.md`（目录名 `agents/`），无 `.agent` 目录。

### 3.4 `Sanctuary-server`

- 目录中只有 `.ansible/galaxy_cache`（12-21 生成），无 `AGENTS.md`、无 `.agent`、无源码文件。

---

## 4. `case-apprentice`

### 项目与活动事实

- Git 仓库，工作区干净；窗口内 2 个提交，时间均为 2026-12-23。
- 根目录没有 `AGENTS.md`，没有 `.agent` / `.agents` 目录。
- 仓库根目录本身就是一个 Pi Skill：有 `SKILL.md`、`README.md`、`references/workbench.md`。

### `SKILL.md` 内容

- YAML frontmatter：`name: case-apprentice`；`description` 说明用一包原始材料带用户跟岗学习：还原工作流程，在关键节点自己做判断，对照真实做法，复盘可迁移的基本功，支持快速体验、深挖和续练；`disable-model-invocation: true`。
- 正文标题 “材料跟岗”，共 5 节：
  1. 接手：先定角色，再开卷。从请求和材料确定材料包、学习流程、角色、已知结局和时间预算；检查目录、索引和代表性原件；原件只读；默认直接开第一轮；用户要求工作台或跨会话存档时按 `references/workbench.md` 执行。
  2. 备课：从流程里选决定，不按文件排课。建立“事情实际如何发生”和“角色何时收到什么信息、做了什么、交给谁”两条时间线；默认选 3–5 个能改变后续行动的决定；出题前用玩家手上的材料试解一次；材料不够时补材料、缩小题目或演示转场。
  3. 带练：每次只交给用户一个决定。第一轮交代角色/流程位置/交付物/可决定事项；发当轮材料和可打开路径/页序/行号；留一个推理动作；每轮末尾显示固定选项行（可直接答，或说：补材料｜提示｜揭晓本关｜快进到〈下一环节名〉）；收到回答后先识别调速指令、兑现调查选择、按需教术语/规则、区分选线索和判断、点名基本功并进入下一轮。
  4. 调速与核验：支持快进、下一环节、跳过、直接到 X、揭晓本关、补材料、快一点、旁观、深挖、卡住等指令；核算或争议字段需检查扫描原图、单位、版本、重复件、明细与合计关系并用可复算公式核对；模拟会议或现场需标明记录/改写。
  5. 复盘：流程地图、一次改判、基本功清单（3–5 项，区分独立完成/提示后完成/仅旁观）、一条下次可直接执行的起手式。

### `README.md` 与 `references/workbench.md`

- `README.md`：介绍“材料跟岗”的用途；说明在 Pi 中安装方式：`mkdir -p ~/.pi/agent/skills` 后把本仓库符号链接到 `~/.pi/agent/skills/case-apprentice`，在 Pi 中 `/reload` 或开新会话；列出显式调用示例、交互指令表、一轮练习的虚构示例和适用材料类型。
- `references/workbench.md`：工作台与续练规范，仅在用户要求建工作台、存档或恢复进度时使用；定义最小工作台结构：
  - `从这里开始.md`：角色、交付目标、当前卡链接、如何续练；
  - `环节/01/阅读卡.md` 等：背景、原始片段与定位、待办、停读处、两条独立路径（揭晓本关/快进到下一环节）；
  - `记录/进度.md`：当前卡号、角色、节奏、已读范围、已揭晓节点、跳过项、用户决定和依据、未决问题、下一个动作。
  - 还包含验收与恢复规则：逐个验证原件链接/页码/行号、不移动原件、核对新建或变更文件范围、续练先读进度和当前卡、冲突以用户最新说明为准等。

---

## 5. `doublecheck`

### 项目与活动事实

- 非 Git 目录，12-27 有文件改动。
- 没有 `AGENTS.md`。
- `.agents/` 下有两个目录：
  - `.agents/skills/frontend-design/`：`SKILL.md`、`LICENSE.txt`
  - `.agents/skills/doublecheck/`：空目录
- 其他文件：`README.md`（内容为 `# Doublecheck 对拍`）、`index.html`、`docs/market-research.md`、`docs/references/2409.13099v1.pdf`、`demo/`（`annual.pdf`、`brief.md`、`icons.js`、`lucide-LICENSE`、`news.html`、`notes.md`、`p1.jpg`、`p2.jpg`、`p3.jpg`、`regions.png`、`style.css`）。
- `index.html` 标题为 “对拍 Doublecheck · 澜川科技年报”，页面引用 `demo/style.css`、`demo/icons.js` 和 `demo/app.js`；当前 `demo/` 目录下未列出 `app.js`。

### `.agents/skills/frontend-design/SKILL.md` 内容

- frontmatter：`name: frontend-design`、`description`（为新建 UI 或重塑现有 UI 提供独特、有意图的视觉设计指导，涉及美学方向、字体和避免模板化默认样式）、`license`。
- 正文：把设计当作有独特视觉身份的设计工作室；根据 brief 的主题、受众和主要任务确定设计方向；设计原则涉及 hero、字体、排版尺度、避免生成式默认样式（列出的默认样式清单）、视觉结构承载信息、克制非用户触发的动效、文字内容；流程为“计划、对照 brief 审查、构建、批评”；包含 CSS 选择器优先级注意事项、克制与自我批评、设计中的写作指南。
- 该 `SKILL.md` 与 `christmas-vibecoding-workshop/play4/.opencode/skills/frontend-design/SKILL.md`、`christmas-vibecoding-workshop/playground/.opencode/skills/frontend-design/SKILL.md` 的 SHA-256 相同（`d9197063…`）。

### 其他文件

- `docs/market-research.md`：标题 “Attention Director 竞品调研”，包含对产品的理解、最接近的研究和产品（如 Traceable Text、Cite、NotebookLM、Summary Verification Space）等内容；`docs/references/2409.13099v1.pdf` 为参考论文 PDF。
- `demo/brief.md`：标题 “澜川科技 2025 年经营摘要”，正文含营收、盈利、业务结构、研发投入、经营展望等段落，段落内嵌 `<!--dc:...-->` 坐标注释；`demo/notes.md` 为《年度经营会议纪要》。

---

## 6. `christmas-vibecoding-workshop`

### 项目与活动事实

- Git 仓库；窗口边界日 2026-12-12 有 2 个提交。
- 根目录无 `AGENTS.md`，无 `.agent` / `.agents` 目录。
- 三个子目录有 `.opencode/skills/`：`playground/`、`play3/`、`play4/`；`play2/` 下未发现 `.opencode`。

### `.opencode/skills/` 内容

- `playground/.opencode/skills/`：
  - `frontend-design/`：`SKILL.md`、`LICENSE.txt`
  - `algorithmic-art/`：`SKILL.md`、`LICENSE.txt`、`templates/`
- `play3/.opencode/skills/`：上述 `frontend-design`、`algorithmic-art`，以及 `inkworks/`
- `play4/.opencode/skills/`：上述 `frontend-design`、`algorithmic-art`，以及 `inkworks/`
- `inkworks` 目录包含：`SKILL.md`、`LICENSE`、`agents/openai.yaml`、`references/`（`mechanism-api.md`、`look.md`、`lessons.md`、`clips.md`）、`kit/`、`scripts/`。

### 技能文件内容

- `frontend-design/SKILL.md`：与 `doublecheck/.agents/skills/frontend-design/SKILL.md` 内容哈希相同。
- `algorithmic-art/SKILL.md`：指导用 p5.js 和种子随机性创建算法艺术；先写 algorithmic philosophy（`.md`），再实现为交互式 HTML/JS（`.html` + `.js`）；包含哲学创作、实现要求、输出结构等说明。
- `inkworks/SKILL.md`：指导构建交互式 3D “how it works” 机制说明页（Inkworks 风格：白色工程图、墨线描边 three.js 零件、编号气球标签、可暂停/逐步/拖动/环绕的循环）；列出 `kit/`、`kit/js/kit.js`、`kit/js/sheet.js`、`kit/js/mechanisms/starter.js`、`engine.js`、`pump.js`、`kit/tools/smoke.py`、`shoot.py`、`record.py`、`engine_sound.py`、`scripts/new_project.py`、`references/mechanism-api.md`、`look.md`、`clips.md`、`lessons.md`；包含 8 步工作流和 4 条规则（单一 driver 变量、相位诚实、展示内部、颜色表示相位）。
- `inkworks/agents/openai.yaml`：interface 元数据，`display_name: "Inkworks"`，`short_description` 为交互式 3D 工程图风格说明页。

---

## 7. `christmas-santa`

- Git 仓库；窗口边界日 2026-12-12 有 4 个提交（涉及声音开关、HTML audio 播放、3D 圣诞场景和 Cloudflare Workers 部署配置）。
- 无 `AGENTS.md`，无 `.agent` / `.agents`，无 `.opencode`。
- 根目录文件：`README.md`、`index.html`、`style.css`、`script.js`、`sound.js`、`santa-face-data.js`、`santa-face.png`、`santa-face.webp`、`deploy.sh`、`wrangler.jsonc`、`vendor/`、`audio/`、`dist/`、`christmas-santa-source.zip` 等。
- `README.md` 说明为交互式 3D 冬季场景，使用 Three.js r146，无构建步骤；`deploy.sh` 将静态文件复制到 `dist/` 并执行 `npx wrangler deploy`。

---

## 8. 其他窗口内活跃目录（未发现 harness 文件）

| 目录 | 类型 | 窗口内活动 | 内容事实 | AGENTS / `.agent` |
|---|---|---|---|---|
| `2026-year-report` | 非 Git 目录 | 12-21 更新 | `index.html`、`data.js`、`report.js`、`style.css`、`sea.jpg`、`valley.png`；页面标题 “Agent Almanac — Your 2026”，包含 Overview/Activity/Projects/Agents 导航 | 无 |
| `pi-auto-proxy` | 非 Git 目录 | 12-21 更新 | `index.ts`、`proxy-controller.ts`、`footer.ts`、`package.json`、`test/proxy-controller.test.mjs`、`README.md`；README 说明为 Pi 扩展，自动探测本机代理端口并在代理可用时让 Pi 模型请求和 OAuth refresh 走代理，提供 `/autoproxy` 命令和环境变量配置 | 无 |
| `law-study` | 非 Git 目录 | 12-13 更新 | `law-course.zip`、`law-course/index.html` | 无 |
| `Sanctuary-server` | 非 Git 目录 | 12-21 生成 `.ansible/galaxy_cache` | 只有 `.ansible/galaxy_cache` | 无 |
| `gugu-harness-template` | 非 Git 目录 | 12-27 创建/更新 | 空目录 | 无 |
| `Sanctuary-server.bak` | Git 主仓库（worktree 共享源） | 窗口内无自身提交 | 旧版 `AGENTS.md`；无 `agents/README.md`；当前分支 `ansible-ai-dev-nspawn-refactor`；最后提交 `756190e`（2026-08-22） | 有旧版 `AGENTS.md` |

---

## 9. Harness 文件位置汇总（事实清单）

- 根目录 `AGENTS.md` 存在：`monk-by-the-sea`、`lantian-law-course`、`Sanctuary-server-declarative`、`Sanctuary-backup-20261227`、`Sanctuary-server-rebuild`、`Sanctuary-server.bak`（旧版）。
- `.agents/` 目录存在：`monk-by-the-sea`（`diff.py` + `skills/sea-music/SKILL.md`）、`doublecheck`（`skills/frontend-design/` + 空 `skills/doublecheck/`）。
- `.agent/`（单数）目录：扫描范围内未发现。
- `.opencode/skills/`：`christmas-vibecoding-workshop/playground`、`play3`、`play4`。
- `agents/`（目录名无点）：
  - `Sanctuary-server-declarative/agents/README.md`（SOP）
  - `Sanctuary-backup-20261227/agents/README.md`（与前者相同）
  - `christmas-vibecoding-workshop/play3|play4/.opencode/skills/inkworks/agents/openai.yaml`（技能 interface 元数据）
- 仓库根目录即 Skill：`case-apprentice`（`SKILL.md` + `references/workbench.md`）。
- 显式“记忆/交接指针”文件：`monk-by-the-sea/production/memory.md`、`Sanctuary-server-rebuild/memory.md`。
- 无 `AGENTS.md`、无 `.agent` / `.agents` 的窗口内项目：`doublecheck`、`case-apprentice`、`christmas-vibecoding-workshop`、`christmas-santa`、`2026-year-report`、`pi-auto-proxy`、`law-study`、`Sanctuary-server`、`gugu-harness-template`。
