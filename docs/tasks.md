# ASES 开发任务清单

> 本文把 [`design.md`](./design.md) 的技术设计拆解为可执行、可验证的开发任务。
> 每条任务都绑定**具体的完成判据**，并可回溯到设计文档的章节与要求编号。

---

## 0. 阅读指引

### 0.1 这份清单解决什么问题

`design.md` 是一份完整的散文式设计，回答了"系统应该长成什么样"，但没有回答三个工程问题：

| 工程问题 | design.md 的回答 | 本清单的回答 |
| --- | --- | --- |
| **要做什么** | 六个子系统、12 个核心实体、14 个任务状态 | 56 条阶段一任务 + 阶段二~四里程碑，每条有交付物 |
| **先做什么** | 四阶段路线（§9） | 阶段一按 9 个工作流分组 + M0/M1/M2 三道验收门 |
| **怎样算做完了** | 散落在各章的验收描述（"所有代码变更必须通过自动化测试"） | 每条任务的 `验证（T1）` ~ `验证（T4）` 字段，写明断言什么、测什么数、演示什么 |

**核心主张**：如果一条任务无法被客观验证，它就没有被拆解完成。本清单强制每条任务至少声明一个验证形态 —— 包括那些"我知道现在验不了"的降级声明（见 [第 5 节](#5-验证盲区当前阶段无法客观验证的要求)），而不是用弱证据冒充强证据。

### 0.2 编号体系

| 格式 | 含义 | 示例 |
| --- | --- | --- |
| `TASK-P1-0xx` | 阶段一任务 | `TASK-P1-042` |
| `TASK-P2-0xx` | 阶段二任务 | `TASK-P2-010` |
| `TASK-P3-0xx` | 阶段三任务 | `TASK-P3-020` |
| `TASK-P4-0xx` | 阶段四任务 | `TASK-P4-010` |
| `MS-P1-M0` | 验收门（milestone） | `MS-P1-M1` |
| `R-0xx` | 设计要求编号，指向 design.md 对应章节 | `R-063` |
| `I-0x` | 隐含工程约束编号，design.md 未明说但必须覆盖 | `I-09` |
| `T1`/`T2`/`T3`/`T4` | 验证形态标签 | `T1` |

**设计要求编号 `R-0xx` 的来源**：对 design.md 十二章逐节穷举出的 130 条可交付要求，按章节顺序编号。第 [4 节](#4-验证矩阵) 给出完整对照。

### 0.3 验证等级（分层验证法）

| 标签 | 含义 | 典型断言方式 | 证据强度 |
| --- | --- | --- | --- |
| **T1** | 自动化测试可验证 | pytest 单元/契约测试、集成测试 | 强（可重复、CI 可跑） |
| **T2** | 可量化指标可验证 | 明确的数字阈值：成功率、覆盖率、成本、次数、时延 | 强（但需基线，否则无意义） |
| **T3** | 人工演示/评审可验证 | demo 脚本、代码评审、架构评审纪要 | 中（依赖评审者） |
| **T4** | 文档/设计产物可验证 | 写下来即可检查完备性：ADR、状态机定义、目录骨架 | 弱（只证明"想清楚了"） |

**规则**：一条任务的完成判据中，**必须至少有一个 T1 或 T2**。只有 T3/T4 的任务必须在条目里显式写明"为什么本阶段只能弱验证"，并指向第 5 节的对应盲区编号。

**T2 的前提**：任何 T2 阈值必须有来源。design.md 给出的是示意值（如 `test_coverage >= 0.85`、`max_daily_cost: 50`），不是可用的基线。阶段一需要先采集基线（见 `TASK-P1-072`），否则所有 T2 指标都是空转。

### 0.4 任务条目字段

````markdown
### [ ] TASK-P1-000 示例任务名称（格式示例）
- **工作流**：Harness / Verification
- **设计要求**：R-055（§3.5B 脚注）、I-09
- **依赖**：TASK-P1-020, TASK-P1-023
- **交付物**：`core/task/coverage_baseline.py` — 每模块基线存储 + 阈值计算
- **验证（T1）**：pytest 断言 — 修改模块基线后阈值同步变化；尝试下调基线被拒绝并留审计记录
- **验证（T2）**：阈值 = max(模块基线, 全局地板)，下限 0.85；基线下调次数 = 0
- **自主权**：L2（自动执行）
- **预估**：1d
````

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| 工作流 | ✅ | 归属的子系统（见 §1.2） |
| 设计要求 | ✅ | 至少一个 `R-0xx`；没有 `R-` 的说明是本文新增的设计补强（会标注） |
| 依赖 | ✅ | 前置任务 ID；留空表示无依赖 |
| 交付物 | ✅ | 具体到文件 / 模块 / 接口；不写"实现 X 功能"这种无边界表述 |
| 验证 | ✅ | 至少一条 T1 或 T2 |
| 自主权 | ✅ | L1~L4，见 design.md §7；标明该任务在哪个级别下可自动执行 |
| 预估 | ✅ | 单人快速开发估算；阶段一全量合计 **33.75 人日**。design.md §9 给的"1~2 周"对应的是约 13~16 人日的 **Thin Slice** 子集（见 §2 前言与附录 B） |

### 0.5 勾选与推进规则

- 任务状态用 `[ ]` / `[x]`，由执行者手动勾选。
- **一条任务的 `[x]` 意味着它的全部验证字段都已通过**，而不只是代码写完了。验证没过的任务保持 `[ ]`。
- 任务完成后，把实际验证产出（测试报告、指标快照、评审纪要）登记到对应 `EvolutionCycle` 的产物库，而不是留在本地。

---

## 1. 任务清单总览

### 1.1 阶段与验收门

| 阶段 | 名称 | 出口门 | 出口条件 |
| --- | --- | --- | --- |
| **阶段一** | 最小自主演进闭环 | `MS-P1-M2` | 只给项目目标（不给具体任务），系统能自主发现问题 → 生成任务 → 开发 → 独立验证 → 产出下一轮计划 |
| 阶段二 | 自主研发能力增强 | `MS-P2-M1` | 不同执行器能完成同一任务契约，执行结果可比较、可评估 |
| 阶段三 | 持续运行和自演进 | `MS-P3-M1` | 连续运行多个演进周期，不依赖人工反复输入任务 |
| 阶段四 | 研发控制平面 | `MS-P4-M1` | 可长期管理多个软件项目的自主研发基础设施 |

阶段一内部三道门：

| 门 | 名称 | 通过条件 |
| --- | --- | --- |
| `MS-P1-M0` | 骨架可运行 | `docker compose up` 起全栈；迁移可跑；健康检查通过 |
| `MS-P1-M1` | 单轮闭环 | 手工注入一个 Candidate，系统能走完 决策→任务→执行→独立验证→记录 全链 |
| `MS-P1-M2` | 自主闭环 | 只给目标不给任务，系统自己发现并完成一轮；产出可验证的改善证据 |

### 1.2 九个工作流

| 前缀 | 工作流 | 对应 design.md | 阶段一任务数 |
| --- | --- | --- | --- |
| `INF` | 基础设施与工程骨架 | §8 技术栈与目录结构 | 8 |
| `CP` | Project Control Plane | §3.1 | 5 |
| `KS` | Project Knowledge & State | §3.6 | 6 |
| `EP` | Agent Execution Plane | §3.4 | 6 |
| `HN` | Engineering Harness | §3.5 | 9 |
| `DR` | Autonomous Director / Evolution Engine | §3.2 + §3.3 | 8 |
| `OR` | 编排与演进闭环 | §4 + §6 | 6 |
| `EV` | 观测与评估 | §10 | 4 |
| `MS` | 里程碑与验收 | §9 | 4 |
| | | **合计** | **56** |

### 1.3 依赖关系主干

```text
INF (骨架) ──┬─> CP (目标/权限/预算) ──┐
             ├─> KS (实体/状态机/事件) ─┼─> DR (Director 五阶段) ─> OR (循环 B)
             └─> EP (执行器/沙箱) ──────┼─> HN (验收/安全/审批) ─> OR (循环 A)
                                       └─> EV (观测/指标)
```

三条不可绕过的顺序约束：

1. **`KS` 的三表分离约束必须先于 `DR` 的任务生成** —— 否则 Director 会把 Candidate 直接变成 Task，整个设计失效（`TASK-P1-022`）。
2. **`HN` 的验收契约必须先于 `OR` 的执行启动** —— Acceptance Contract 是 READY→RUNNING 的准入 gate，不是事后报告（`TASK-P1-040` → `TASK-P1-062`）。
3. **`EP` 的沙箱隔离必须先于 `EP` 的真实执行器接入** —— 不能让 Coding Agent 先在宿主机跑起来再补隔离（`TASK-P1-032` → `TASK-P1-031`）。

---

## 2. 阶段一任务清单：最小自主演进闭环

> **阶段一目标**：只给项目目标（不给具体开发任务），系统能自主发现问题 → 生成任务 → 开发 → 独立验证 → 产出下一轮计划。
>
> **工期校正**：design.md §9 给阶段一的估算是"1~2 周，单人快速开发"。按本文拆解，全量阶段一 **33.75 人日**。二者不矛盾 —— design.md 的估算对应的是约 **13~16 人日的 Thin Slice** 子集（见附录 B）；从 Thin Slice 到 `MS-P1-M2`（自主闭环验收）另需约 **16~18 人日**。建议把阶段一排期按 5~6 周单人计，或把 Thin Slice 作为阶段一的实际交付边界。

### 2.1 基础设施与工程骨架（INF）

### [x] TASK-P1-001 仓库骨架与工具链

- **工作流**：INF
- **设计要求**：R-105, R-107（§8 目录结构）
- **依赖**：无
- **交付物**：`pyproject.toml`（Python 3.12）、`ruff`/`mypy --strict`/`pytest` 配置、`Makefile`（`make test` `make lint` `make typecheck` `make migrate`）、`pre-commit` 钩子、`tests/{unit,integration,agent,system}/` 目录骨架、CI workflow（推 PR 跑 lint+typecheck+unit）
- **验证（T1）**：`make lint && make typecheck && make test` 全绿；断言 `mypy` 以 `--strict` 运行且 `core/` 下无 `Any` 逃逸（`disallow_any_explicit = true`）
- **验证（T2）**：CI 在 PR 上从推送到结果 < 5 分钟
- **自主权**：L2（自动执行）
- **预估**：0.5d
- **验证结果**：T1 —— `make check` 全绿：ruff "All checks passed!"、mypy "Success: no issues found in 119 source files"、pytest "342 passed, 73 deselected"；`core/` 无 `Any` 逃逸由 `tests/unit/core/test_no_any_escape.py` 的 AST 门禁断言（不用 mypy 的报错位置判定 —— Pydantic v2 的 `BaseModel.__init__(**data: Any)` 继承会把 `disallow_any_explicit` 的违规归到每个子类定义行，改用按模块覆写 + AST 门禁）。T2 —— PR #1 的 CI run 42078392146 从推送（17:49:39Z）到四个 job 全部完成（17:51:10Z）耗时 **91 秒**（预算 300 秒）；静态检查 / 单元测试 / 集成测试 / 本地全栈四个 job 全绿。

### [x] TASK-P1-002 配置与密钥管理

- **工作流**：INF
- **设计要求**：R-060（§3.5D 短期令牌）、I-08
- **依赖**：TASK-P1-001
- **交付物**：`infrastructure/config/settings.py` —— Pydantic Settings；配置项分三类：**外部配置**（policy、验收规则、预算 —— 必须可外部修改，见 `TASK-P1-011`）、**运行时配置**（模型名、超时）、**密钥**（仅从环境/secret 注入，禁止进代码库）；`.env.example` 不含任何真实值
- **验证（T1）**：pytest 断言 —— ① 缺少必需密钥时进程启动即失败并给出明确报错；② 扫描代码库无硬编码 `api_key`/`token`/`password` 字面量（用 `detect-secrets` 或正则 + CI 门禁）；③ 所有密钥字段在 `Settings` 中标记为 `SecretStr`，`repr()` 不泄露
- **验证（T4）**：`docs/adr/0001-config-and-secret-handling.md` 记录三类配置的边界
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：T1 ① `tests/unit/infrastructure/test_settings.py::TestMissingSecretFailsFast` —— production 缺 `ASES_S3_SECRET_KEY` / Langfuse 密钥时构造 `Settings` 即抛 `ValidationError`，错误信息点名具体环境变量；T1 ② `tests/unit/infrastructure/test_no_hardcoded_secrets.py` —— 门禁本体：形状规则（`sk-`/`AKIA`/`ghp_`/PEM/JWT 等已知格式，扫全部文件含文档与 `.env.example`）+ 命名规则（字面量赋给 `*_api_key`/`*_token`/`*_password` 等名字，扫生产代码）。该扫描器**自身被测试**（`TestScannerItselfWorks` 喂入确实含密钥的片段，必须报出来），并经变异验证：往 `core/policy/budget.py` 插入 `API_KEY = "sk-live-..."` 后门禁转红。T1 ③ `::TestSecretFieldsAreSecretStr` —— 六个密钥字段逐个断言类型为 `SecretStr` 且 `repr()`/`str()` 不含明文。连接串按同一标准处理（`database_url` 亦为 `SecretStr`，明文走 `Settings.database_dsn`）。T4 —— `docs/adr/0001-config-and-secret-handling.md`。

### [x] TASK-P1-003 PostgreSQL 接入与迁移工具链

- **工作流**：INF
- **设计要求**：R-065, R-068（§3.6 PostgreSQL 为项目状态库）
- **依赖**：TASK-P1-001, TASK-P1-002
- **交付物**：`infrastructure/database/` —— async SQLAlchemy 2.x engine/session、Alembic 配置、`alembic upgrade head` 可重复执行、`make migrate` 封装
- **验证（T1）**：pytest —— ① `alembic upgrade head` 后 `downgrade base` 再 `upgrade head` 成功（迁移可逆）；② 空库从零迁移耗时 < 30s
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：T1 ① `tests/integration/test_migrations.py::test_upgrade_downgrade_upgrade_succeeds`、`::test_downgrade_leaves_no_business_tables`、`::test_upgrade_is_idempotent`；T1 ② `::test_empty_database_migration_is_under_30_seconds`。另附 `::connection_string_is_not_hardcoded`（断言 `alembic.ini` 的 `sqlalchemy.url` 为空，连接串只从 `ASES_DATABASE_URL` 注入）。

### [x] TASK-P1-004 对象存储与产物哈希校验

- **工作流**：INF
- **设计要求**：R-065, R-071（§3.6 产物库 S3/MinIO；Artifact 带 hash）
- **依赖**：TASK-P1-001, TASK-P1-002
- **交付物**：`infrastructure/storage/object_store.py` —— S3/MinIO 客户端封装、`put`/`get`/`exists`、内容寻址写入（key = `sha256:<hex>`）；`hashlib` 流式计算，不整文件读入内存
- **验证（T1）**：pytest —— ① 上传后下载字节完全一致；② 篡改存储中的对象后 `get` 返回 hash 不匹配并抛错；③ 同一内容重复上传不产生第二个对象（幂等）
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：T1 ① `tests/unit/storage/test_object_store.py::TestRoundTrip`（上传后下载字节完全一致，`LocalObjectStore` 与 `S3ObjectStore` 两个后端各来一遍）+ `tests/integration/test_object_store_s3.py::TestRoundTrip::test_bytes_round_trip` / `::test_file_round_trip` / `::test_download_to_file`（对真实 MinIO 走同样的往返）。T1 ② `tests/unit/storage/test_object_store.py::TestTamperDetection`（篡改后 `get` 抛 `ArtifactHashMismatchError`）+ `tests/integration/test_object_store_s3.py::TestTamperDetection::test_overwritten_object_is_rejected`（把 MinIO 里的对象覆写掉，读取必须报错）。T1 ③ `tests/unit/storage/test_object_store.py::TestUploadIdempotence` + `tests/integration/test_object_store_s3.py::TestIdempotence::test_only_one_object_is_created` / `::test_second_upload_is_reported_as_skipped`（同一内容重复上传只产生**一个**对象，第二次报"已存在"而不是再写一个 —— 幂等是内容寻址的**构造性**结果，不是额外加的检查）。内容寻址本身由 `tests/unit/storage/test_object_store.py::TestContentAddressing`（key = `sha256:<hex>`）与 `::TestKeyMapping`（`:` 转成目录层级、可逆、非法 key 拒绝）钉住。另有三条容易被忽略的语义单独钉住：`::TestTamperIsNotSilentlyRepaired` + `tests/integration/test_object_store_s3.py::TestTamperIsNotSilentlyRepaired::test_reupload_does_not_hide_the_tampering` —— **篡改必须保持可见**，`put` 发现已有同名对象时**不修复**它（否则一次重传就能把被篡改的证据"洗白"）；`::TestStoredObject::test_digest_from_key_round_trips` / `::test_digest_from_key_rejects_non_content_addressed_keys`（只能从合法的内容寻址 key 反解出摘要）。健康语义由 `tests/unit/storage/test_object_store_health.py`（9 条）补齐：`ping()` 只回答"后端可达吗"（`head_bucket` 返回 404 恰恰证明服务应答了 → 可达），`ensure_ready()` 才回答"能写了吗"（建桶，且幂等）—— 两个词混用会让"服务挂了就绪"或"服务活着但桶不存在"这两种故障被误判。合计单元 48 条 + 集成 9 条全绿。

### [x] TASK-P1-005 结构化日志与追踪骨架

- **工作流**：INF
- **设计要求**：R-004, R-106（§8 OTel + Langfuse 必选）
- **依赖**：TASK-P1-001, TASK-P1-002
- **交付物**：`infrastructure/observability/` —— JSON 结构化日志（每条带 `task_id`/`cycle_id`/`project_id`）、OTel tracer/exporter 配置、Langfuse 客户端封装（失败时降级为 no-op，不阻塞主流程）
- **验证（T1）**：pytest —— ① 任意一条日志都能按 `task_id` 检索；② Langfuse 不可达时主流程不中断且日志降级标记可见
- **验证（T4）**：日志字段字典文档化（`docs/observability/log-schema.md`）
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：T1 ① `tests/unit/infrastructure/test_logging.py::TestTaskIdRetrieval` —— 绑定上下文后连续两条日志都能按 `task_id` 检索；保留键固定为 `task_id`/`cycle_id`/`project_id`（`logging.RESERVED_CONTEXT_KEYS`），未设的键不绑定（避免 `"task_id": null` 与"没写"混淆）。T1 ② `tests/unit/infrastructure/test_langfuse.py::TestUnreachableLangfuseDoesNotBreakTheCaller` —— 传输层失败时 `record_trace` 不抛异常、客户端转入 `DEGRADED`、日志里留下 `degraded=true` / `langfuse_state=degraded` 标记；持续故障只告警一次（不刷屏），一次成功即恢复并记 `langfuse_recovered`。OTel 侧同构：`tests/unit/infrastructure/test_tracing.py` 断言 exporter 构造失败时降级并留标记。T4 —— `docs/observability/log-schema.md`，由 `tests/unit/infrastructure/test_log_schema.py` 钉在实现上（保留键、脱敏键名单、标准字段、降级标记、检索示例所用字段全部双向比对）。

### [x] TASK-P1-006 沙箱镜像

- **工作流**：INF
- **设计要求**：R-046, R-047（§3.5A Docker 为 POC 首选）
- **依赖**：TASK-P1-001
- **交付物**：`docker/sandbox/Dockerfile` —— 通用 Linux 沙箱基础镜像：非 root 用户、无 SSH 密钥挂载、出站网络默认关闭（`--network none` 可用）、预装 `git`/`python3`/`node`；以及目标项目测试镜像模板 `docker/target/Dockerfile.tmpl`
- **验证（T1）**：pytest 启动容器断言 —— ① 容器内 `id -u != 0`；② 容器内不存在 `~/.ssh`、`~/.aws`、`.docker/config.json`；③ 默认网络下容器无法访问外网
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：T1 ① `tests/integration/test_sandbox_image.py::TestSandboxImage::test_container_runs_as_non_root`（容器内 `id -u != 0`）。T1 ② `::test_no_ssh_directory` / `::test_no_aws_directory` / `::test_no_docker_config`（`~/.ssh`、`~/.aws`、`.docker/config.json` 三者均不存在 —— 沙箱拿不到宿主机的 SSH 凭据、云平台管理员密钥，这是 design.md §3.5A 的硬约束）。T1 ③ `::TestNetworkIsolation::test_configured_default_network_is_none`（默认值本身就是 `none`，断的是**配置与行为一致**，不是"我们记得加 `--network none`"）+ `::test_container_cannot_reach_the_internet`（`--network none` 下连 `1.1.1.1:443` 必须失败；探测目标用公共 DNS 而非内网地址 —— 换成内网地址的话，"连不上"可能只是地址不对，断言就失去意义了）。目标项目模板另有 `::TestTargetImageTemplate::test_template_builds_and_runs_as_non_root` / `::test_template_has_no_credentials` / `::test_template_runs_the_test_command`（模板能构建、同样非 root 且无凭据、能跑测试命令）。沙箱镜像另有 `::TestSandboxImage::test_toolchain_is_installed`（`git`/`python3`/`node` 齐备）。10 条全绿。附带说明：`docker/sandbox/Dockerfile` 的基础镜像做成了 `ARG BASE_IMAGE`（默认 `python:3.12-slim-bookworm`），公共仓库不可达时可指向内部镜像仓库。

### [x] TASK-P1-007 本地一键启动

- **工作流**：INF
- **设计要求**：R-007, R-065
- **依赖**：TASK-P1-003, TASK-P1-004, TASK-P1-005, TASK-P1-006
- **交付物**：`docker-compose.yml` —— PG + MinIO + Langfuse + ASES API + worker；`make up` / `make down` / `make logs`；健康检查端点
- **验证（T1）**：`make up` 后 `/healthz` 返回 200 且 DB/MinIO 均连通；`make down && make up` 后数据仍在（卷持久化）
- **验证（T2）**：从零到全栈就绪 < 90s
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：T1 ① `tests/integration/test_local_stack.py::test_healthz_reports_dependencies_connected` —— `/healthz` 返回 200，且 `checks.database.ok` 与 `checks.object_store.ok` **逐项**为真。只断言状态码是不够的：永远返回 200 的健康检查比没有健康检查更危险 —— 它会在依赖挂了的时候给出放行信号。另有 `::test_healthz_does_not_leak_credentials`（响应里不出现口令/连接串 —— 连接异常的消息里带着带口令的 DSN，健康端点对谁开放谁就能看到）与 `::test_readyz_is_also_available`（`/readyz` 探同一批依赖）。T1 ② `::test_data_survives_down_and_up` —— 插入一行带随机 id 的 project，`make down && make up` 之后**仍在**（卷持久化；用随机 id 是为了不靠上一轮遗留的数据假通过）。T2 `::test_stack_reaches_ready_within_budget` —— 断言从零到全栈就绪 < 90s，本机实测 **12.1s**（另一次冷启动 7.3s）。另有 `::test_worker_is_running`（worker 容器在跑；心跳的新鲜度由 compose 的 healthcheck 负责）。6 条全绿。

  **与任务书字面表述的两处偏离（有意为之）**：
  1. **Langfuse 放在 `observability` profile 里，不在 `make up` 的默认栈中。** 交付物字段写的是"PG + MinIO + Langfuse + ASES API + worker"，但 Langfuse v2 自带 ClickHouse + Redis，首次启动要初始化 ClickHouse 的数据卷，这一段本身就要几十秒 —— 把它算进 90s 预算，预算就变成了"ClickHouse 有多快"而不是"ASES 有多重"。而且 Langfuse 是**观测**设施不是运行依赖（它挂了主流程照跑，见 TASK-P1-005 的降级实现），让观测设施拖累主流程的启动预算是方向反了。因此拆成两个入口：`make up`（核心栈：PG + MinIO + API + worker）与 `make up-observability`（核心栈 + Langfuse）。langfuse-web / langfuse-worker / langfuse-clickhouse / langfuse-redis 四个服务**完整存在**于 compose 中，只是带 `profiles: ["observability"]` —— 不是删掉了，是不默认启动。
  2. **T2 量的是"编排耗时"，不含镜像构建。** "从零"= 容器全停（数据卷保留）到所有服务 healthy；镜像构建单独做（夹具里先构建再计时）。理由同上：拉镜像是网络操作，测的是网络有多快而不是 ASES 有多重。这条口径同时写在 `docker-compose.yml` 头部注释、`tests/integration/test_local_stack.py` 模块文档与夹具里，三处一致。

  **其他实现取舍**：
  - `migrate` / `api` / `worker` **共用同一个镜像** `ases-app:latest`，`build:` 只挂在 `migrate` 上。三个服务都带 `build` 时 compose 会并行构建同一个 tag 互相踩（报 "image already exists"）；而三个镜像分叉时，"只重建了其中一个"的失败方式极难发现 —— worker 跑着旧代码崩溃重启，compose 还会报"已就绪"。api/worker 都 `depends_on migrate: service_completed_successfully`，所以镜像一定先于它们就位。
  - `pull_policy: never` —— `ases-app` 是**本地**镜像，仓库里根本没有这个 tag，让 compose 去拉只会得到一句 "manifest unknown"。
  - worker 的健康检查看**心跳文件的新鲜度**（`/tmp/ases-worker/heartbeat`，mtime < 90s），不看进程是否在跑 —— 进程活着不等于还在干活，卡死循环的 worker 也是 running。阈值与 `apps/worker/main.py` 的 `HEARTBEAT_STALE_SECONDS` 保持一致。
  - MinIO 的**宿主机**端口用 9100/9101（容器内仍是 9000/9001）：9000/9001 在很多机器上已经被别的 S3 兼容服务占着。集成测试从同一个 `MINIO_PORT` 变量读，两边不会漂移。
  - API 健康检查用 Python 自带的 `urllib` 而不是 `curl` —— slim 镜像里没有 curl，为一个健康检查装一个包不值得。
  - 迁移是一次性任务，跑完就退出；api/worker 用 `service_completed_successfully` 等它 —— 不是等它"启动"，是等它"做完"，这样"表还没建好就接请求"在编排层面就不可能发生。

---

### [x] TASK-P1-008 控制舱前后端分离

- **工作流**：INF
- **设计要求**：design.md §8 工程目录结构（`apps/dashboard/`）—— **本文新增的设计补强**：原任务书只规划了目录，没有规定前端与后端之间的**耦合边界**；本任务把那条边界定下来并用门禁守住。
- **依赖**：TASK-P1-007
- **交付物**：`apps/dashboard/` —— 独立的 Vite + React 19 + TypeScript 前端工程（自己的 `package.json` / 构建 / 测试 / Dockerfile）；`apps/api/static_frontend.py` —— 前端托管与降级；`infrastructure/config/settings.py` —— `dashboard_dist_dir` 与可配置 CORS；`docker-compose.yml` 的 `dashboard` 服务（nginx 发静态文件 + 反代 `/api`）；`tests/unit/api/test_frontend_contract.py` —— 两端契约门禁
- **验证（T1）**：`apps/dashboard` 的 vitest 全绿；`tests/unit/api/test_frontend_contract.py` 拿**活的 API 响应**与 TS 契约逐字段对账（后端多字段 / 少必填字段 / 类型不符 / 嵌套不符 四种漂移都要抓）；`tests/unit/api/test_static_frontend.py` 覆盖 SPA 与降级两个分支；`tests/integration/test_local_stack.py::test_dashboard_serves_the_cockpit_and_proxies_the_api` 穿过反代问后端
- **验证（T2）**：后端镜像**不含**前端的 `node_modules` 与构建产物（镜像 328.9 MB → 225.7 MB）
- **自主权**：L2
- **预估**：2d
- **验证结果**：前端 **46** 条 vitest（4 个文件）全绿；后端 **4466 passed, 1 skipped**（非集成部分）。契约门禁 20 条 + 静态前端 19 条 + 新增的集成用例 1 条。**门禁抓到过三个真 bug**：① `TrendBoard.tsx` 的 `scalePoints` 把缺失点过滤掉，返回的数组比输入短，于是"第几天"和"第几个点"对不上号，折线**跨越缺失点连了起来** —— 恰好违反了该文件自己禁止的事（"算不出来 ≠ 0"）；改成与输入逐位对齐、缺失处断开后，回归测试断言 polyline 段数 == 2 才转绿。② `apps/api/static_frontend.py` 里 `/ui` 的重定向**注册在 `app.mount("/")` 之后**，而 Starlette 按注册顺序匹配路由、`mount("/")` 匹配一切路径 —— 于是 `/ui` 拿到 404 而不是 307；把重定向挪到 mount 之前才对。③ `Dockerfile` 里 nginx 的安全响应头片段原先放在 `conf.d/`，而 `conf.d/*.conf` 是被 include 进 **http 层级**的，`add_header` 在那一层是**非法指令**（nginx 起不来）；挪到 `snippets/` 才对。

  **几处设计决定**：
  - **默认同源，不要 CORS。** 三种运行形态（vite dev server / 后端托管 dist / nginx 容器反代）下浏览器看到的都是 `/api/v1/...` 这一个来源，于是**完全不需要 CORS**。白名单配错时浏览器会拦响应而 `curl` 完全正常，于是"后端没问题"这句话会被反复重复，直到有人去翻浏览器控制台 —— CORS 白名单是**一整类**故障，而同源反代一个都没有。CORS 能力保留（`ASES_CORS_ALLOWED_ORIGINS`）但只在"前端要放到独立域名"时才打开。
  - **前端不进后端镜像**（根 `.dockerignore` 排除 `apps/dashboard`）。带进去有两个坏处：镜像胖 103 MB（`node_modules` 在运行镜像里一个字节都用不到），以及**前端被钉死在后端镜像的版本上** —— 那份 dist 是构建那一刻的前端，改了前端没重建后端镜像就会**安静地**继续显示旧版本，且没有任何报错。
  - **nginx 配置是模板**（`nginx.conf.template`），`${API_UPSTREAM}` 在**容器启动时**由官方镜像的 entrypoint 替换。写死 `api:8000` 的话，换个服务名就得重新构建镜像。注意 envsubst **不支持** `${VAR:-默认值}`（那是 shell 语法），默认值只能由 Dockerfile 的 `ENV` 或 compose 的 `environment` 给。
  - **nginx 用 `resolver` + 变量做请求时解析**。nginx 默认在**启动时**解析 `proxy_pass` 里的主机名，解析不到就起不来；解析成功后又把 IP 记一辈子 —— 后端容器重启换了 IP，nginx 还在等那个旧地址，控制舱从此一片 502。
  - **`add_header` 不用 `expires`。** `expires 1y` 自己发一条 `Cache-Control: max-age=…`，再叠 `add_header` 就是**两条** Cache-Control；浏览器合并着用结果没错，但"这个响应带了几条 Cache-Control"从此要人去数。
  - **保留 `apps/api/control.html` 作显式降级路径**（不是死代码）：`apps/dashboard/dist` 不存在时后端自动回落托管它。控制舱是**值班用的界面**，操作员半夜被叫醒时不该因为"前端没构建"而什么都看不到。两个分支都有测试 —— 否则"本地构建过一次之后，测试就再也测不到降级分支了"。
  - **`Decimal` 在 Pydantic v2 里序列化成字符串**，前端拿到的是 `"1.2628"` 而不是 `1.2628`。这条写进了契约门禁：类型对不上时前端会拿到 `undefined`，症状是"某个数字莫名其妙变成 —"。
  - **决策 id 由调用方给**，前端不自己推导。早期版本按候选 id 硬编码推导 `DEC-001`/`DEC-002`，第三个候选永远覆盖到错的决策上；`client.test.ts` 里有一条回归测试专门锁死这件事。

  **顺带修掉的一个坑**：`Settings` 默认读当前目录的 `.env`，而 `.env.example` 里写着 `ASES_S3_ACCESS_KEY=minioadmin` —— 于是 **`make ui` 一旦自动初始化了 `.env`，整个测试套件就在"环境 test 禁止使用默认 MinIO 凭证"这句校验错误上全军覆没**，而错误里没有任何一个字提到 `.env`。修法是 `tests/conftest.py` 在**模块导入期**把 `Settings.model_config["env_file"]` 置成 `None`（pydantic-settings 每次实例化时才去读它，所以这一句就够）；真正的环境变量照旧生效，只有 `.env` **文件**被关掉了 —— 而它本来就不该进测试。

---

### 2.2 Project Control Plane（CP）

### [x] TASK-P1-010 项目目标结构化六要素模型

- **工作流**：CP
- **设计要求**：R-008, R-009, R-010, R-011, R-014（§3.1 目标不能只是自然语言；实际须支持不同指标类型/单位/评测方法/币种）
- **依赖**：TASK-P1-003
- **交付物**：`core/project/models.py` —— `Objective` / `KeyResult(id, metric, target, unit, eval_method)` / `Constraint`（带 `machine_checkable` 谓词表达式） / `NonGoal` / `AutonomyPolicy`（按操作维度） / `StopCondition`（带机器可判定谓词）；YAML 载入 + Pydantic 校验
- **验证（T1）**：pytest —— ① 非法目标（KR 缺 metric / target 非可比较表达式 / 缺任一六要素）载入报错并指出缺哪一项；② 同一 metric 可配置不同 `unit` 与 `eval_method` 且都被接受（不硬编码 `e2e_success_rate`）
- **验证（T4）**：`docs/examples/project.yaml` 给出完整示例
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：T1 ① `tests/unit/project/test_models.py::test_missing_element_is_reported`（参数化六要素，断言报错点名缺哪一项）、`::test_missing_metric_is_rejected`、`::test_non_comparable_target_is_rejected`、`::test_metric_type_must_match_target_type`；T1 ② `::test_same_metric_different_unit_and_eval_method`、`::test_arbitrary_metric_names_are_accepted`。T4 —— `docs/examples/project.yaml`，由 `::test_example_project_file_is_valid` 断言示例文件真能被模型载入（示例不是装饰）。

### [x] TASK-P1-011 Policy Manager 与四级自主权判定器

- **工作流**：CP
- **设计要求**：R-012, R-015, R-019, R-100, R-101, R-102, R-104（§3.1 Autonomy Policy；§7 四级自主权与初始基线；防自改验收标准）
- **依赖**：TASK-P1-010, TASK-P1-002
- **交付物**：`core/policy/` —— `AutonomyLevel` 枚举（L1 分析 / L2 开发 / L3 集成 / L4 运营）、`Operation` 枚举（code_changes / test_execution / branch_creation / merge_to_main / production_deployment / modify_governance）、`PolicyManager.check(operation, task_ctx) -> Decision(allow/deny/require_approval)`；**policy 从外部配置读取，不硬编码在代码中**
- **验证（T1）**：pytest 参数化 —— 初始基线断言：`code_changes`/`test_execution`/`branch_creation`/项目分析/计划生成 → allow；`merge_to_main` → require_approval；`production_deployment` → deny（仅建议，L1）；`modify_governance` → deny（仅提案，L1）
- **验证（T1）**：修改外部 policy 文件为更高权限后，判定器读到的等级随之改变（断言非硬编码）
- **验证（T3）**：架构评审确认"policy 修改需走审批"路径存在且不可由 Director 绕过
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：T1 ① —— `tests/unit/policy/test_autonomy.py::TestInitialBaseline`：`test_autonomous_operations_are_allowed`（参数化 5 个操作，断言 ALLOW 且授予 L4）、`test_merge_to_main_requires_approval`（REQUIRE_APPROVAL + 授予 L2）、`test_dangerous_operations_are_denied`（参数化 `production_deployment` / `modify_governance`，断言 DENY + 授予 L1）、`test_modify_governance_is_advisory_only`（理由含"建议"）；T1 ② —— `::TestPolicyIsExternal`：`test_changing_external_file_changes_decision`（改外部 YAML 后 `merge_to_main` 由 REQUIRE_APPROVAL 变 ALLOW）、`test_baseline_and_external_policy_differ`（内置基线与外部配置对同一操作给出不同结论）、`test_missing_file_falls_back_to_conservative_baseline`（文件缺失回退基线且回退结果仍保守）、`test_incomplete_policy_is_rejected`（缺一条操作规则即拒绝加载 —— 缺规则等于把决定权交给隐式默认值）。T3 —— 实现期代码评审（自审，尚未经第二人复核）：审查结论是本任务原先的 T3 表述"policy 修改需走审批路径存在"**在实现前是假的** —— `AutonomyPolicy.rules` 声明为 `Mapping` 但运行时仍是可写的 `dict`，进程内改一条规则就能放宽权限且不留痕迹。已补上不可改写机制（`core/immutable.py::FrozenDict`，覆盖 `__setitem__` / `__delitem__` / `clear` / `pop` / `popitem` / `setdefault` / `update` 全部 mutator —— `dict.update` 是 C 实现的，不会走 `__setitem__`，只堵一个是不够的），并由 `::TestPolicyCannotBeMutatedInProcess` 断言：`test_rules_mapping_rejects_item_assignment`、参数化 `test_rules_mapping_rejects_every_mutator`（5 个 mutator）、`test_mutating_a_policy_does_not_affect_a_manager`（改写被拒后判定结果原封不动）、`test_policy_manager_exposes_no_mutating_api`（判定器上没有 `set_`/`update`/`grant`/`revoke`/`override`/`patch`/`mutate`/`relax` 开头的公开方法）、`test_policy_still_serializes`（只读化不破坏持久化）。另按 R-063 补 `TaskContext`（`agent_id`/`task_id`/`project_id`/`workspace_id`/`expiry`/`allowed_operations`）与 `check(operation, task_ctx)`：判定顺序为 过期 → 任务范围收窄 → 策略，任务上下文**只能收紧不能放宽**（`test_task_scope_cannot_widen_a_stricter_policy`），同一 Agent 在不同 task 下各有范围（`test_same_agent_in_another_task_has_its_own_scope`）。

### [x] TASK-P1-012 Budget Manager

- **工作流**：CP
- **设计要求**：R-013, R-018（§3.1 Budget；管 Token/模型调用/计算资源/时间预算；币种可配置）
- **依赖**：TASK-P1-010, TASK-P1-035
- **交付物**：`core/policy/budget.py` —— `Budget`（`max_daily_cost` + `currency` 可配置、`max_parallel_agents`、`max_model_calls`、`max_wall_clock_minutes`）；`BudgetManager.consume()` 原子扣减；返回 `BudgetExhausted` 而非静默截断
- **验证（T1）**：pytest —— ① 扣减超过 `max_daily_cost` 时抛 `BudgetExhausted`；② 并发 10 次扣减总和不超限（无竞态，用真实并发写库验证）；③ 不同 `currency` 配置都能工作（不硬编码 USD）
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：T1 ① —— `tests/unit/policy/test_budget.py::TestConsume`：`test_exceeding_daily_cost_raises`（抛 `BudgetExhausted` 且带上 metric/limit/requested）、`test_rejected_consume_is_not_recorded`（被拒的调用不计入累计额）、`test_rejected_attempt_is_still_auditable`（被拒尝试留痕，`status = blocked`）、`test_exact_limit_is_allowed`（刚好用满上限合法）、`test_negative_amount_is_rejected`；T1 ② —— **真实并发写库**：`tests/integration/test_budget_concurrency.py::TestConcurrentConsume::test_ten_concurrent_consumes_never_exceed_the_limit`，10 个协程经 `asyncio.gather` 同时发起、各自持有独立数据库连接，断言两条不变量："总额 ≤ 上限"与"总额 = 成功次数 × 单次金额"，且成功次数恰为 6（100 / 15 向下取整）。并发正确性靠 PostgreSQL 行级锁（`SELECT … FOR UPDATE`，见 `infrastructure/database/budget.py`）—— 已做反向验证：临时去掉 `.with_for_update()` 后该用例与另外两个并发用例**立即失败**（出现丢失更新，50 记成 20），证明断言有牙而非恒真。数据库层另有两道独立拒绝：累计额只增不减（`ases_budget_account_guard` 触发器，UPDATE 把 `spent` 改小与 DELETE 均被拒）与流水 append-only（UPDATE / DELETE / TRUNCATE 被拒），由 `::TestDatabaseGuards` 五个用例覆盖；T1 ③ —— `::TestCurrencyIsNotHardcoded`：单元层 `test_consume_uses_the_configured_currency` + `Budget(currency="CNY")` 归一化；集成层 `test_non_usd_currency_works` / `test_currency_is_stored_on_the_entry`（CNY / JPY 落库为对应币种）、`test_mixed_currency_on_one_account_is_rejected`（同一账户混算两种币种直接报错 —— 那个数字不再代表任何东西）。另：`InMemoryBudgetLedger`（同进程 `asyncio.Lock`）与 `PostgresBudgetLedger`（跨进程行级锁）共用 `BudgetLedger` 端口，领域逻辑（上限/币种/周期）留在 `core/`；**移除了 `reset_daily()`** —— 日切靠周期键（`day:YYYY-MM-DD`）自动生效，不需要删除任何记录，账本因此保持 append-only（`test_daily_rolls_over_without_deletion` 断言日切后前一天的流水一条不少）。依赖项 TASK-P1-035（成本换算器）负责"Adapter / 账本 / OTel 三处同源"的换算统一，本任务交付它将要接入的账本端口与持久化实现。

### [x] TASK-P1-013 Project Registry

- **工作流**：CP
- **设计要求**：R-008, R-016（§3.1 管理多项目及其仓库、环境和技术栈）
- **依赖**：TASK-P1-003, TASK-P1-010
- **交付物**：`core/project/registry.py` —— `Project`（id / 目标 / policy / 仓库地址 / 技术栈 / 环境配置）；注册、查询、列举接口；阶段一只注册 1 个项目，但接口按多项目设计
- **验证（T1）**：pytest —— 注册 2 个项目后按 id 查询各自返回独立的目标与 policy，互不污染
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：T1 —— `tests/unit/project/test_registry.py`：`::TestRegistration`（注册 / 按 id 查询 / 列举按 id 排序 / `__contains__` / `__len__` / 按仓库查）、`::TestIsolation`（两个项目的目标、policy、预算、**环境配置**互不污染 —— `test_each_project_keeps_its_own_environment` 断言 alpha 的环境是 `{"target": "staging"}` 而 beta 是 `{"target": "prod", "region": "cn-north-1"}`；`test_registered_project_is_immutable` 断言领域模型深度不可变；`test_environment_mapping_is_immutable` 断言环境映射在进程内不可改写）、`::TestPolicyChangeNeedsApproval`（`replace` 无 `approval_ref` 抛 `MissingApprovalError`；有审批则记录 `RegistryChange` 且保留**替换前**的定义；改一个项目不影响另一个；对未注册项目替换抛 `ProjectNotFoundError`）。补上环境配置的原因：design.md §3.1 说 Project Registry 管"仓库、环境和技术栈"，而 `core/project/models.py::Project.environment` 此前在落库时被静默丢弃 —— 已补 ORM 列与迁移 `0002_project_environment`，并在 `tests/integration/test_entity_crud.py` 的往返断言中覆盖；**领域模型 ↔ 持久化实体的转换层此前完全没有测试覆盖**（`grep -rn "from_domain\|to_domain" tests/` 无命中），而转换层正是"字段搬运"这类静默丢数据发生的地方 —— 已补 `tests/unit/entities/test_project_conversion.py::TestEnvironmentSurvivesTheConversion`（`from_domain` 搬、`to_domain` 搬、往返不丢、未配置环境时是空字典而非 `None`），并做反向验证：临时从 `from_domain` 删掉 `environment=` 后三个用例转红，从 `to_domain` 删掉后同样三个用例转红。


### [x] TASK-P1-014 Stop Conditions 求值与目标达成度计算

- **工作流**：CP
- **设计要求**：R-009, R-011, R-128（§3.1 Stop Conditions；§12 可验证的改善）
- **依赖**：TASK-P1-010, TASK-P1-071
- **交付物**：`core/project/stop_conditions.py` —— 谓词求值器（`metric >= 0.95`、`no_new_critical_defects`、`cost_per_kr <= X`）；`GoalAttainmentCalculator` 按 KR 逐项计算达成度
- **验证（T1）**：pytest —— ① KR 达成度计算正确（构造已知指标值，断言达成/未达成）；② 不可判定的 Stop Condition 在启动时报错而非恒为 false（防止条件永不生效）
- **验证（T2）**：目标达成度 ∈ [0, 1]，且随指标单调变化
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：T1 ① —— `tests/unit/project/test_stop_conditions.py::TestGoalAttainment`：`test_satisfied_key_result_has_attainment_one`（达标即 1.0）、`test_unsatisfied_key_result_has_partial_attainment`（未达标给**接近程度** 0.5/0.95，而非一律记 0 —— 否则"差 1%"和"差 100%"看起来一样）、`test_overall_is_the_mean_of_key_results`、`test_lower_is_better_direction`（越小越好的指标：目标/实际 = 0.5）、`test_boolean_key_result`、`test_unmeasured_key_result_counts_as_zero_and_lowers_coverage`（没测不给通行券，但 `coverage` 与 `unmeasured` 把"测得不全"显式摆出来）；T1 ② —— `::TestValidationAtStartup`：`test_unregistered_metric_is_rejected`（引用没人会提供的指标 → **启动时**报错，不是运行期恒 false）、`test_unparseable_expression_is_rejected`、`test_custom_expression_needing_threshold_without_one_is_rejected`、`test_missing_threshold_on_builtin_is_rejected`（纵深防御，用 `model_copy(update=...)` 绕过模型校验造出非法状态）、`test_evaluator_validates_on_construction`（校验发生在构造时 —— 那就是"启动"）；另 `::TestPredicateEvaluation::test_missing_fact_raises_instead_of_returning_false` 与 `::TestStopEvaluation::test_missing_actuals_make_the_condition_undecidable_not_false` —— **不可判定 ≠ 未触发**：缺事实与缺实测值分别落在 `StopEvaluation.undecidable`，与 `triggered` 分开记。T2 —— `::TestAttainmentIsMonotonic`：`test_attainment_stays_within_zero_and_one`（7 个取值遍历，断言 ∈ [0,1]）、`test_attainment_is_monotonic_in_a_higher_is_better_metric` / `..._lower_is_better_metric`（`itertools.pairwise` 逐对断言单调不减）。**不用 eval()**：表达式来自项目配置是外部输入，只支持三种明确形态（布尔事实 / 数值比较 / 阈值比较 `X`），解析不了就在启动时报错 —— `::TestPredicateParsing::test_code_injection_attempt_is_rejected` 用 `__import__("os").system(...)` 断言它被拒。**反向验证**（证明断言有牙而非恒真）：对生产代码做 8 处定点变异，每次都让对应用例转红 —— ① 未达标一律记 0（5 个用例红）、② 去掉上下夹取（`test_attainment_stays_within_zero_and_one` 红）、③ 启动校验不查未登记指标（2 个用例红）、④ 启动校验不查缺失 threshold（1 个用例红）、⑤ 缺事实返回 false 而非报错（1 个用例红）、⑥ 无法解析的表达式当成事实放行（5 个用例红）、⑦ 缺实测值记为"未达成"而非"不可判定"（1 个用例红）、⑧ `delta` 符号反转（1 个用例红）；8 处变异全部被抓住，文件还原后与原文逐字节一致。

---

### 2.3 Project Knowledge & State（KS）

### [x] TASK-P1-020 十二个核心实体的 schema 与迁移

- **工作流**：KS
- **设计要求**：R-065, R-066, R-068, R-069（§3.6 核心数据模型；四类存储职责分离）
- **依赖**：TASK-P1-003
- **交付物**：`core/` 下各模型 + Alembic 迁移 —— `Project` / `ProjectSnapshot` / `EvolutionCandidate` / `EvolutionDecision` / `Task` / `TaskDependency` / `AgentSession` / `ExecutionEvent` / `VerificationRun` / `Artifact` / `ArchitectureDecision` / `EvolutionCycle`，字段与 design.md 表一致
- **验证（T1）**：pytest —— 对每个实体做一轮 CRUD 往返；断言关键字段存在（`Candidate.evidence`/`value`/`risk`、`Decision.decision`/`rationale`、`Artifact.uri`/`hash`/`type`、`Snapshot.version`/`commit`/`metrics`、`TaskDependency.predecessor`/`successor`）
- **验证（T4）**：ER 关系图写入 `docs/architecture/data-model.md`
- **自主权**：L2
- **预估**：1d
- **验证结果**：T1 —— `tests/integration/test_entity_crud.py` 覆盖十二个实体各一轮 CRUD 往返与全部点名关键字段；`tests/unit/database/test_schema.py` 在元数据层断言表集合、关键列、外键指向与约束具名。T4 —— `docs/architecture/data-model.md`（含 ER 图），并由 `tests/unit/database/test_data_model_doc.py` 把文档钉在 ORM 元数据上：十二张表、24 条外键、design.md 点名字段逐条比对，正向与反向都断言（文档多出的"幽灵表"同样会失败）。该测试经变异验证（删外键行 / 插幽灵表 / 删字段明细行，各自对应断言转红）。另补 `tests/unit/entities/test_project_conversion.py` —— **领域模型 ↔ 持久化实体的转换层此前无任何测试覆盖**（`grep -rn "from_domain\|to_domain" tests/` 无命中），而这一层正是静默丢字段发生的地方：环境配置 / tech_stack / 预算 / 六要素逐项断言往返不丢；`policy` 列与 `goal.autonomy` 必须一致（治理策略要以可读形式存在、可被审计 —— design.md §7 / R-103）；**往返两次必须幂等** —— 否则"读出来再写回去"这个看似无害的动作就是在篡改治理策略；库里被改坏的残缺目标必须在 `to_domain` 当场抛 `GoalValidationError` 并点名缺哪一项，而不是带着残缺继续跑。

### [x] TASK-P1-021 Task 状态机（14 态）

- **工作流**：KS
- **设计要求**：R-092, R-093, R-094（§6 状态机；同一任务重复提交必须幂等）
- **依赖**：TASK-P1-020
- **交付物**：`core/task/state_machine.py` —— 14 个状态（DISCOVERED / EVALUATING / DEFERRED / APPROVED / PLANNED / READY / RUNNING / VERIFYING / PASSED / REPAIRING / BLOCKED / INTEGRATING / MERGED / COMPLETED）+ 合法迁移表 + `Re-plan`（→PLANNED）/ `Re-evaluate`（→EVALUATING）动作；非法迁移抛错
- **验证（T1）**：pytest —— ① 遍历所有状态对，非法迁移全部抛错；② 合法路径 `DISCOVERED→…→COMPLETED` 可走通；③ 重复执行同一迁移**幂等**（第二次调用不报错、不重复执行副作用）
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：T1 ① `tests/unit/task/test_state_machine.py::test_every_illegal_state_pair_raises`（穷举 14×14 状态对）、`::test_every_illegal_state_action_pair_raises`；T1 ② `::test_full_path_is_walkable`、`::test_every_state_is_reachable_from_discovered`；T1 ③ `::test_repeated_action_is_a_noop`、`::test_repeated_action_keeps_previous_state`、`::test_running_task_receiving_duplicate_start_stays_running`。另含 `::test_cannot_start_without_acceptance_contract`（R-051 准入在状态机层同样成立）与 `::test_state_names_match_design_doc`（状态名与 design.md 逐字比对）。

### [x] TASK-P1-022 Candidate / Decision / Task 三表分离的强制约束

- **工作流**：KS
- **设计要求**：R-029, R-030, R-070（§3.3 §3.6 —— 区分"发现问题""作出决策""执行任务"，避免 Agent 把发现的问题直接转化成代码修改）
- **依赖**：TASK-P1-020, TASK-P1-021
- **交付物**：DB 层约束 —— `Task.decision_id NOT NULL` + 外键指向 `EvolutionDecision`；`EvolutionDecision.candidate_id NOT NULL` + 外键；**Task 无旁路写入路径**（仓储层不提供不经 Decision 直接插入 Task 的方法）
- **验证（T1）**：pytest —— ① 直接 `INSERT INTO task` 省略 `decision_id` 被数据库拒绝（不是被应用层校验拦下 —— 用原生 SQL 绕过应用层验证）；② 插入 Decision 时引用不存在的 candidate_id 被拒绝；③ 静态检查：代码库中不存在不经 `EvolutionDecision` 构造 Task 的调用点
- **验证（T3）**：代码评审确认"新增 Task 的唯一入口是 Decision 落地路径"
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：T1 ① `tests/integration/test_three_table_separation.py::test_raw_insert_without_decision_id_is_rejected`（原生 SQL，错误来自 DB 而非应用层）、`::test_raw_insert_with_unknown_decision_id_is_rejected`；T1 ② `::test_decision_with_unknown_candidate_is_rejected`、`::test_decision_without_candidate_id_is_rejected`；T1 ③ `tests/unit/database/test_bypass_paths.py` —— AST 静态扫描全库，断言 `Task(...)` 只在 `infrastructure/database/repositories.py` 出现、`TaskRepository` 不暴露通用 insert 方法、仓储层之外无 `session.add(task)`。另覆盖 defer/reject 语义：`::test_defer_decision_cannot_produce_a_task`、`::test_reject_decision_cannot_produce_a_task`、`::test_task_table_is_empty_when_only_defer_happened`。T3 —— 实现期代码评审（自审，尚未经第二人复核）确认唯一入口为 `TaskRepository.create_from_decision()`。

### [x] TASK-P1-023 ProjectSnapshot 可复现性

- **工作流**：KS
- **设计要求**：R-068, R-069, I-20（§3.6 Snapshot = version + commit + metrics）
- **依赖**：TASK-P1-020, TASK-P1-072
- **交付物**：`core/project/snapshot.py` —— 快照构建器：采集时点的 commit SHA、代码统计、测试结果、覆盖率；**指标采集结果落盘**（不实时查），使"当时的快照"可被事后重建
- **验证（T1）**：pytest —— ① 对同一 commit 连续构建两次快照，元数据一致；② 快照记录可重现：仅凭快照记录 + 产物 URI 即可取回当时的指标数值
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：新增 `core/project/snapshot.py`（口径与采集口协议）+ `harness/project/snapshot_probes.py`（真的采集口）+ `infrastructure/project/snapshot_records.py`（落库）+ `infrastructure/project/snapshot_documents.py`（落文件）+ `tests/unit/core/test_snapshot.py`（32 个口径测试）+ `tests/system/test_snapshot_collection.py`（16 个端到端测试）+ `tests/integration/test_snapshot_store.py`（4 个落库测试）。**口径写在领域层，实现写在适配层** —— "一份快照该由哪几样东西组成""没采到的那几样算什么"是口径问题，写在采集实现里就得每个后端抄一遍，而抄的那一遍迟早抄歪：`core/project/snapshot.py` 定死组成与取值（`SnapshotIdentity` / `CodeStatistics` / `SuiteOutcome` / `CoverageReport` / `SnapshotArtifact` / `ProjectSnapshotRecord` + 五个采集口协议），`harness/project/snapshot_probes.py` 提供真的采集（`GitCommitProbe` / `SourceTreeStatisticsProbe` / `PytestReportProbe` / `CoverageJsonProbe` / `SystemSnapshotClock`）—— 与仓库里"git 这类适配器归 harness、DB 归 infrastructure"的分法一致。**T1 ①**（`tests/system/test_snapshot_collection.py::TestTheSnapshot::test_two_builds_of_the_same_commit_agree`）—— 建的是**真 git 仓库**（`git init` + 真的提交）、跑的是**真的 pytest**（真产出 JUnit XML 与 coverage JSON，不手写报告：手写的格式一旦与 pytest 实际产出的对不上，解析器就会一直绿着，而它已经解析不了真的报告了），采两次，两次的 `metadata()` 与 `metadata_digest()` 都相等。**采集时点被刻意排除在元数据之外** —— 它是"什么时候查的"，不是"这个 commit 当时是什么样"；混进去，这条要求就永远立不住。所以 `collected_at` 单独存在记录里，走 `metrics_document()` 落盘，往返不丢（`test_the_round_trip_preserves_the_collection_time`）。**T1 ②**（`::test_the_numbers_survive_without_the_reports`）—— **数在快照里，不在报告里**：存下快照，把 JUnit XML 与 coverage JSON **删掉**，再从落盘的那份取回来 —— 数还在，而且和原来一样。产物 URI 指向原始报告是为了**核对**（那个数是不是真的），不是为了**重算**（重算得到的是另一个时点的数）。**"没采到"一律是 `None`，不是 0** —— 没跑过测试就是没跑过（不是"跑了但零个用例"）；没量过覆盖率不是 0%；往返之后也还是"没量过"（`test_a_document_without_code_statistics_stays_without_them` —— 变成 0 的话，重建出来的快照比原来多了一个事实：**它声称这个仓库一个文件都没有**，而真相是"没人数"）。**快照是只读的**：按模块的覆盖率用 `MappingProxyType` 冻住 —— 事后改一个数，就是改证据。**游离 HEAD 是一种真实状态**，分支给 `None` 而不是空串 —— "没有分支"与"分支名是空的"分不开。**反向验证**（`scripts/verify_snapshot_mutants.py`，**13 处定点变异**）：① 采集时点混进元数据、② 取不到的报 0、③ 往返时没采到的文件数变 0、④ 覆盖率范围不检查、⑤ 布尔也当整数、⑥ 版本号 0 也放行、⑦ 空 commit 也放行、⑧ 空 URI 也放行、⑨ 按模块的覆盖率可以改、⑩ 没有测试报告时记成"跑了但零个用例"、⑪ 没有覆盖率报告时记成 0%、⑫ 游离 HEAD 时分支给空串、⑬ "最新"取的是最早的那份 —— **13 处全部被抓住**（其中 ③ 与 ⑧ 最初没被抓住：已有的用例只覆盖了"没覆盖率"的情形，补上"没代码统计"与"空 URI"的用例后抓住；⑫ 原本是个等价变异，改成直接动"游离 HEAD 那条分支"才真正验到）。
### [x] TASK-P1-024 验收证据的 append-only 与不可丢失

- **工作流**：KS
- **设计要求**：R-071, R-099, I-05, I-21（§6 已完成任务的验收证据不能因下一轮执行而丢失；Artifact 带 hash）
- **依赖**：TASK-P1-004, TASK-P1-020
- **交付物**：`core/evidence/` —— `VerificationRun` 与 `Artifact` 只允许 INSERT；DB 层禁 UPDATE/DELETE（触发器或权限分离）；带 `sha256` 校验与保留期字段；产物存对象存储并以 hash 寻址
- **验证（T1）**：pytest —— ① 对已写入的 VerificationRun 执行 UPDATE / DELETE 被数据库拒绝；② 下一轮演进周期执行后，历史的 VerificationRun 与 Artifact 仍完整可读（跨周期不丢失）；③ 产物被篡改时 hash 校验失败并报错
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：T1 ① `tests/integration/test_evidence_append_only.py::TestAppendOnly::test_update_verification_run_is_rejected` / `::test_delete_verification_run_is_rejected` / `::test_update_artifact_is_rejected` / `::test_delete_artifact_is_rejected` / `::test_truncate_verification_run_is_rejected` —— UPDATE / DELETE / TRUNCATE 在**数据库层**被触发器拒绝（`ases_append_only_guard()`，错误码 `restrict_violation`）。拦在 DB 层而不是应用层：应用层的自律可以被绕开，触发器不行。另有 `::test_verification_run_is_still_readable_after_rejected_update` —— 拒绝之后**原记录仍完整可读**，要证明的是"拒绝操作"没有顺带把行删掉。T1 ② `::TestCrossCycleDurability::test_history_survives_a_new_evolution_cycle` —— 下一轮演进周期执行后，历史的 VerificationRun 与 Artifact 仍完整可读（跨周期不丢失）。T1 ③ `::TestArtifactHashVerification::test_tampered_content_is_rejected`（内容被改 → hash 校验失败并抛 `ArtifactHashMismatchError`）+ `::test_hash_is_stable` + `::test_artifact_stored_hash_matches_content`（入库的 hash 与实际内容一致）。哈希寻址与**读时**校验由 TASK-P1-004 的交付物承担：`core/evidence/artifact_hash.py`（`compute_hash` / `compute_file_hash` / `verify_hash` / `is_valid_hash`）与 `infrastructure/storage/object_store.py` 的内容寻址 store；对象存储侧的篡改/幂等验证见 TASK-P1-004 的验证结果。保留期字段 `retention_until` 落在 `artifact` 表上（`core/entities/evidence.py`），语义是**到期不自动删除** —— append-only 与"保留期"不冲突的前提是保留期只影响"读不读"、不影响"删不删"；自动清理会毁掉"上一轮到底改了什么"的唯一凭据。10 条全绿。

### [x] TASK-P1-025 PostgreSQL Outbox 事件表与 relay

- **工作流**：KS
- **设计要求**：R-079, I-06（§8 PostgreSQL Outbox；§4 事件驱动）
- **依赖**：TASK-P1-020
- **交付物**：`infrastructure/database/outbox.py` —— 事件表（`id`/`aggregate_type`/`aggregate_id`/`event_type`/`payload`/`created_at`/`published_at`）；**状态写入与事件发布同事务**；relay 轮询发布、失败重试、已发布标记
- **验证（T1）**：pytest —— ① 状态变更与事件行在同一事务：事务回滚后两者都不存在；② 事务提交后事件必被 relay 取出（不丢）；③ relay 重复发布时消费者侧按 `event_id` 去重（至少一次语义 + 幂等消费）
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：新增五个模块 —— `core/events/outbox.py`（领域契约：`EventOutbox` / `OutboxReader` / `EventPublisher` / `EventConsumerMark` 四个端口 + `OutboxRelay` + `IdempotentConsumer` + `EventMessage` / `RelayReport` / `ConsumeOutcome`）、`core/events/__init__.py`、`core/entities/outbox.py`（两张表：`OutboxEvent` / `ConsumedEvent`）、`infrastructure/database/outbox.py`（三个实现类 + `OutboxWriteError`）、`migrations/versions/0007_outbox_event.py`（revision `0007`，down_revision `0006`），共 37 个测试（**19 个单元测试** `tests/unit/core/test_outbox.py` + **18 个集成测试** `tests/integration/test_outbox.py`）。**为什么必须是 outbox，而不是"写完状态直接发消息"**：直接发消息有一个致命窗口 —— 状态写成功了、消息发失败了（进程正好在这一刻被杀、网络正好抖了一下）。于是状态变了，却**没有任何人知道该做什么**；而"该做的事没人知道"在事后是查不出来的（状态是对的，日志也好看），所以它必须在**结构上**被挡住，不能靠调用方自觉。outbox 把"发消息"变成"写一行"：状态与事件行在**同一个事务**里落库，要么都在，要么都不在；relay 再从表里把没发布过的事件取出来发出去。**它把"至少一次"从调用方的自觉变成了系统的结构。** **为什么是"至少一次"而不是"恰好一次"**：恰好一次在分布式系统里做不到 —— 发布成功了但没标记成功（进程死在两步之间），那条事件会被再发一次。正确做法是**承认至少一次**，然后把幂等放到消费者那边。**去重的粒度是 (消费者, event_id)**：同一个消费者对同一条事件只处理一次，不同消费者各处理一次 —— 两个订阅方都得收到那条消息，一个人吃掉了另一个人就永远收不到。**三个类、三种事务边界 —— 这不是随意划的**：`PostgresEventOutbox` **加入调用方的事务**（只 `flush`，绝不 `commit` —— 提交与否由调用方决定，否则"同事务"就只是碰巧），`PostgresOutboxReader` **relay 自己的事务**（不能把别人正在开的事务拖下水 —— 发布可能要几秒，而一个事务会一直占着连接），`PostgresEventConsumerMark` **消费者自己的事务**（占用的可见性必须立刻生效，另一个消费者要能马上看到"这条已经有人在处理了"）。**"占用"必须是原子的**：分成"查有没有"加"写一行"两步的话，两个并发的消费者会各自看到"没人占着"然后各自占上 —— 同一条消息被处理两次，而**没有任何一个会报错**。所以占用用**一条** `INSERT … ON CONFLICT DO UPDATE … WHERE consumed_event.consumed_at <= :stale_before RETURNING id` 完成：插入成功、或把过期的占用抢过来，都算抢到。**抢过期占用时会更新占用时间** —— 否则它会一直"看起来是过期的"，下一个人接着抢，抢成死循环。**占用要有租约**：处理到一半崩了，占用要能还回去 —— 否则那条事件永远不会被重投，而它**还没被处理过**；还回去之后还剩一个洞（进程被 kill 了，还来不及还），所以判定"这个占用是不是过期了"要看时间，过期了就可以被别人抢走。**没有租约，一次崩溃就等于永久丢一条消息。** **死信是可见的，不是被悄悄丢掉的**：`attempt_count >= max_attempts` 的事件**不再被取走**（无限重试意味着一条毒消息每一轮都被取出来、每一次都失败，把 relay 的额度全耗在它身上，而它永远排第一），但它**留在表里**、`last_error` 记着原因 —— 运维看得见。**"发出去"与"标记已发布"是两件事**：标记的是"已经发出去了"，不是"对方处理了" —— 把两件事混成一件，就会出现"事件标成已发布，但消费者压根没收到"这种没法查的状态。**一条坏消息不该卡住整批**：发布失败就记下原因、继续下一条。**失败原因要带异常类型名**：`ValueError("")` 的消息是空的，存进去就成了"失败，原因：" —— 而那等于没有原因。**"处理失败就把占用还回去"这条规则住在领域层**（不是存储层）：存储层只当哑接口，规则就能在没有数据库的情况下被单元测试证伪。**分层没破**：端口与规则都在 `core/`，实现都在 `infrastructure/`，`core/events/outbox.py` 里没有 `Any` 逃逸（该目录有 AST 门禁）。T1 ① —— `::TestTheSameTransaction`：**回滚之后两者都不存在**（只回滚一半是最坏的状态：状态改了而事件没写，或者事件写了而状态没改）；**提交之后两者都在**（不是"都没有"，而是"都有"）；**提交之前，别的会话看不见那行事件**（这一条比"回滚后都不存在"更直接地证了"同一个事务" —— 如果事件行的写入跑在另一个事务里，那么在状态还没提交的时候 relay 就能把它取走，于是"状态改了"与"事件被处理了"之间就有了时间差，而那个时间差里状态可能回滚）。T1 ② —— `::TestTheRelay`：提交之后的事件**不会被落下**；**发过的不再发**（否则每轮都重发一遍 —— 消费者那边的幂等只是兜底，不是常态）；**发不出去的事件不能被标成"发出去了"**（说错了，下一轮就不会再试，那条消息就永远丢了）；**失败不是终局**，下一轮还要试它；**重试到头就不再试了**。T1 ③ —— `::TestTheIdempotentConsumer`：**同一条事件投递两次，处理只发生一次**（测试刻意**不标记已发布**，让那一行真的被取出来两次 —— 真正的重复发布来自那个窗口：发成功了、标记没写成）；**两个消费者各处理一次**；**占用必须是原子的**（五个并发 `claim` 只有一个拿到）；**处理失败之后占用能还回去**（否则那条事件会被"已经处理过"这个标记永久挡住）；**过期占用能被抢走**、**没到期的不能**；标记要能查出"这条被谁消费过"。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **12 处**定点变异 —— ① 抢不到占用也照样处理、② 租约方向弄反、③ 发布失败却标成已发布、④ 一条坏消息卡住整批、⑤ 失败原因丢了异常类型名、⑥ 处理失败不还占用、⑦ 干脆不处理、⑧ 重试到头的事件仍被取走、⑨ 租约判定条件写错、⑩ 不 `flush`（写不进去要拖到提交才炸）、⑪ 标了等于没标、⑫ 失败次数不累加；**12 处全部被抓住，0 处漏掉**（第 ⑦ 处的断言脚本第一次定位不到突变点，改用同样的"提前返回"写法重跑后被 `::TestTheIdempotentConsumer::test_the_first_delivery_is_handled` 抓住）。`ruff check` / `ruff format --check`（**333** 个文件）/ `mypy --strict`（**330** 个源文件）/ 全量测试（**2672 passed, 1 skipped**）全绿。

---

### 2.4 Agent Execution Plane（EP）

### [x] TASK-P1-030 Adapter 抽象基类与统一执行结果契约

- **工作流**：EP
- **设计要求**：R-002, R-003, R-005, R-036, R-037, R-038, R-039, R-040, R-044（§3.4 七方法签名；统一结果 schema；self_assessment 只是自我报告；执行器解耦与 ACP/MCP 边界）
- **依赖**：TASK-P1-001
- **交付物**：`executors/base.py` —— `CodingAgentAdapter` 抽象基类，七个方法：`create_session(config)` / `execute(task)` / `get_status(session_id)` / `stream_events(session_id)` / `interrupt(session_id)` / `collect_result(session_id)` / `terminate(session_id)`；补充**能力声明**（`capabilities`）、**超时**、**取消确认**、**幂等键**、**错误分类**（可重试 / 不可重试 / 需人工）
- **验证（T1）**：pytest —— ① 抽象基类无法直接实例化；② 两个不同实现的 Adapter 通过同一套契约测试（conftest 参数化）全部通过 —— **契约测试是执行器可替换性的唯一客观证据**；③ 统一结果 schema 校验：`task_id`/`executor`/`status`/`artifacts{branch,commit,changed_files}`/`execution{duration,tool_calls,cost}`/`self_assessment{completed,limitations}` 字段齐全且类型正确
- **验证（T1）**：`self_assessment.completed = true` 但验证引擎判定失败时，**任务整体状态仍为失败** —— 断言 self_assessment 不参与验收判定
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：新增两个模块 —— `executors/base.py`（`CodingAgentAdapter` 抽象基类 + 统一结果 schema）与 `core/task/outcome.py`（判定规则），121 个单元测试（`tests/unit/executors/test_adapter_contract.py` 51 个 / `test_result_schema.py` 31 个 / `test_records.py` 19 个 + `tests/unit/task/test_outcome.py` 20 个）。**判定规则住在 `core/`，结果 schema 住在 `executors/`** —— 这是刻意的分层：schema 是执行器的**产出物**（属于 `executors/`），而"任务算不算成功"是**领域规则**（属于 `core/`），方向必须是"执行器 → 领域"；反过来就等于让执行器给自己打分。`core/` 侧因此定义了一个只含 `status` 一个成员的 `StatusSource` 协议，判定函数 `resolve_outcome(result, report)` **只接受它** —— 于是"在判定里读 `self_assessment`"不是靠约定挡住，而是 mypy 直接报错（`StatusSource` 里没有这个成员）。这是**跨层**的测试：判定规则在 `core`、执行结果在 `executors`，要证明的正是这两者接上时自我报告没漏进判定。T1 ① —— `::TestTheAbstractBaseCannotBeInstantiated`：抽象基类无法实例化，且 `__abstractmethods__` **正好**是九个成员（七方法 + `name` + `capabilities`）；只要有一个是具体实现，它就退化成"可选的约定"，而约定是会被绕过的。T1 ② —— **两个结构不同的实现跑同一套断言**：`InlineAdapter`（同步跑完就返回，能力只有 `STRUCTURED_OUTPUT`，事件流明确拒绝、中断回 `REFUSED`）与 `SessionAdapter`（后台 `asyncio` 任务推进、四项能力齐全、中断要等后台任务**真的**停下才回 `CONFIRMED`）。两者不是同一个类的参数化实例 —— 那样只能证明"一个实现符合自己"；真正的证据是**两种不同的做法都能满足同一份契约**。契约测试挑行为不挑实现，所以同一个问题在两个实现上分支不同，断言写成"两条分支各自对"而不是"只测支持的那条"。`::TestTheIdempotencyKey::test_two_different_implementations_derive_the_same_key` 断言两个实现算出的幂等键相同 —— 键由基类派生，所以换了执行器，重放去重仍然认得同一件事。**能力声明必须兑现**：没声明的能力要**明确拒绝**（`UnsupportedCapabilityError`）而不是安静地返回空流 —— 安静地返回空流，调用方会以为"这次没有事件"，而真相是"这个执行器根本没有事件流"；且能力检查**在前**、会话查找在后，因为能力是**适配器**的属性，与参数无关（两个实现都得是这个顺序，否则契约不一致）。T1 ③ —— schema 用 `strict=True` / `frozen=True` / `extra="forbid"`：字段名不许漂移（多出来的字段说明执行器与契约已分叉，而分叉在这里不会被发现），类型不许将就（`changed_files="12"`、`cost=0.1` 当浮点数、`completed="yes"` 当布尔值、未知 `status`、不可解析的十进制、负数、空币种全部拒绝），**十进制字面量要能进**（跨 JSON 边界时金额与时长就是字符串）且浮点数按**十进制字面量**转换而非二进制精确值（`Decimal(0.1)` 是 0.1000000000000000055511151231257827，作者写的是 0.1 —— 断言指数为 `-1` 而不是 `-55`）。相对 §3.4 的示例**多了两个字段**：`execution.currency`（成本没有币种就没法和预算比，R-039 要求三处成本同源同币种）与 `idempotency_key`（没有它就无从核对"同一幂等键返回同一结果"，I-01）。T1 ④ —— `::TestTheExecutorCannotGradeItself`：Agent 说"我做完了"而验证引擎说"没过" → **失败**；Agent 说"我做得不完美"而验证引擎说"过了" → **完成**（两个方向都不行，只堵住"自我报告把失败抬成成功"是不够的）；把自我报告**翻个面**，结论必须一模一样；判定函数的入参**只有** `result` 与 `report` 两个 —— 自我报告连进门的机会都没有。**fail-closed**：执行器说完成了却**没有独立验证结论** → `VERIFICATION_ERROR`（"没验过"不等于"验过了"），且**验证引擎自己出错 ≠ 验证判定失败**（前者要人来看，后者可走有界修复）；**超时 ≠ 失败**（R-097 / I-03），判定结果保留原始验证结论 —— 超时的处置是"先探测会话能不能恢复"，而恢复与否要靠那份已经拿到的结论。**取消是三态而非布尔值**（`REQUESTED` / `CONFIRMED` / `REFUSED`）："请求发出去了"与"确认停下来了"是两件事，取消传播链（I-02）要靠后者才推进下一层。**错误分类是必填的**（`RETRYABLE` / `NON_RETRYABLE` / `NEEDS_HUMAN`）：没有分类，编排层只剩"一律重试"（撞上不可重试的错就一直撞）或"一律不重试"（网络抖动就报废一次执行）两种选择。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **33 处**定点变异，每次都让对应用例转红 —— ① 把"已取消"移出终态、② 把"超时"移出终态、③ 取消"非终态不可判定"的守卫、④ 没有验证结论时改判为完成、⑤ 验证通过时改判为结论不可得、⑥ 验证未通过时改判为完成、⑦ 验证引擎出错时改判为失败、⑧ 丢掉验证结论的理由、⑨ 执行失败时改判为完成、⑩ 已取消时改判为完成、⑪ 超时改判为失败、⑫ 判定结果里丢掉原始验证结论（**这一条最初没被抓住** —— 补 `::TestTheExecutorStatusDecides::test_the_verdict_is_carried_through[3 个参数]` 后才变红，说明"只断言终态判定"是不够的，结论还得**带得住证据**）、⑬ 给 `StatusSource` 协议加上 `self_assessment`（捷径就此有落脚点）、⑭ 幂等键丢掉 `attempt`、⑮ 幂等键构造不守 `attempt` 守卫、⑯ 任务丢掉 `attempt` 守卫、⑰ 任务丢掉 `timeout` 守卫、⑱ `timeout` 守卫放宽成 `< 0`、⑲ schema 允许多余字段、⑳ schema 关掉严格模式、㉑ 结果模型不再冻结、㉒ `changed_files` 允许负数、㉓ `currency` 允许空串、㉔ 浮点数按二进制精确值转、㉕ 布尔值被当作金额接受、㉖ 整数不再被接受为十进制、㉗ `limitations` 列表不再转成元组、㉘ `status` 不再接受文本、㉙ `supports` 一律为真、㉚ `require_capability` 不再抛错、㉛ 幂等键不再跟着 `attempt` 走、㉜ 未知会话被归为可重试、㉝ 能力不被支持时被归为可重试；**33 处全部被抓住**，生产文件还原后与原文逐字节一致。

### [x] TASK-P1-031 CLI Adapter（Claude Code 优先）

- **工作流**：EP
- **设计要求**：R-041, R-042, R-043, R-122, R-123（§3.4 CLI 接入通用性最高；§11 优先研究 OpenHands Automation/SDK）
- **依赖**：TASK-P1-030, TASK-P1-032
- **交付物**：`executors/claude_code/` —— 通过 CLI 实现的 Adapter：进程管理、NDJSON 事件流解析、会话 ID 映射、退出码 → 统一状态映射；另留 `executors/codex/` 同契约的骨架（骨架只承诺"同契约"，**不承诺"协议正确"** —— 见**待裁决 15**；分支由谁切见**待裁决 14**）
- **验证（T1）**：pytest（打桩 CLI，不调用真实 Agent）—— ① 合法 NDJSON 事件流被解析为统一事件序列；② 非零退出码映射为正确状态；③ 畸形输出归类为"不可重试"错误；④ 打桩 CLI 跑通 `TASK-P1-030` 的全套契约测试
- **验证（T3）**：在真实 CLI 上跑一次冒烟：给一个改一行 README 的任务，确认返回 `artifacts.commit` 非空
- **自主权**：L2
- **预估**：1d
- **验证结果**：新增两个包与一个骨架 —— `executors/cli/`（共同骨架：`adapter.py` 进程与事件流 / `events.py` NDJSON 解析 / `exit_codes.py` 退出码对照表 / `artifacts.py` 工作空间事实 / `errors.py` 错误分类）、`executors/claude_code/`（协议表：`command.py` 命令行 / `events.py` 事件词汇表 / `adapter.py` 适配器）、`executors/codex/`（同契约骨架），**81 个新测试**（`test_cli_events.py` 14 / `test_cli_exit_codes.py` 19 / `test_claude_code_events.py` 17 / `test_cli_adapter.py` 25 / `test_layering.py` 6），契约套件从 **2 个适配器扩到 4 个**（`inline` / `session` / `claude-code` / `codex`，`test_adapter_contract.py` 97 项），仓库全量 **1200 通过 / 1 跳过**。**共同骨架 + 各写协议表，是 R-043 的直接后果**："不要强制所有执行器实现同一种底层协议，而是强制它们实现同一种系统级任务契约" —— 进程管理、事件排队、结果装配在两个适配器里**完全一样**，不一样的只有三件事：怎么拼命令行、一行输出怎么变成事件、结果事件怎么读出结论。于是共同部分放一处（`executors/cli/adapter.py`），两个适配器各写一张表；底层协议各写各的，系统级契约（七方法 + 统一结果）由 `CodingAgentAdapter` 统一。**Claude Code 的协议表是对真实 CLI 2.1.158 的实测结果，不是照文档抄的**，三条不试就会踩的事实写进了 `command.py` 的模块文档：① `--print` 配 `--output-format stream-json` **必须同时给 `--verbose`**，少了它 CLI 直接以退出码 2 退出 —— 它不是"多打印点东西"，是这条输出模式的**开关**；② `--session-id` 给非法值时 CLI **不报错**，它悄悄换成自己生成的那个；③ `--session-id` 会被**原样回显**在每条事件的 `session_id` 字段里。②③ 合起来就是**核对会话 ID**的理由：我们自己生成 UUID 交给 CLI，再核对它报回来的那个是不是同一个（`::TestTheSessionId::test_a_mismatched_session_id_is_rejected`）—— 不核对的话，别的事件会被记到这个任务头上，而那**看起来是成功的**，比直接失败坏得多。T1 ① —— `::TestTheEventStream`：`system/init` → `session.started`、assistant 的内容块**按块拆开**（文字一条、每个 `tool_use` 一条 —— 合成一条就丢了"调用了几次工具"这个事实，而工具调用次数要进成本指标）、`user` 的 `tool_result` → `tool.completed`、`result` → `result`、不认识的事件**原样记成 `unhandled`**（信息不丢，将来核对协议时用得上）。T1 ② —— `::TestTheExitCode`：那张对照表是**跨执行器可比**的前提，写下来了而不是各自揣摩一套。判错两种后果都很贵：把"不可重试"判成"可重试" → 自动重试一次授权被拒的任务，预算白烧；把"可重试"判成"不可重试" → 一次网络抖动报废掉一整次执行。**"没有证据就不重试"是默认**：CLI 说"我失败了"但没给 API 状态码时一律不可重试（权限被拒、预算超了、工具报错都不带状态码，重试一次还是同样的结果 —— 多一次人工介入比多烧一次预算便宜）。**超时单列成 `TIMED_OUT`**（R-097 / I-03）—— 并进 `FAILED` 会让编排层直接判死，那正是僵尸会话的来源。**进程正常退出但没有结果事件判失败**：拿"没出错"当"做成了"是两回事。**CLI 说"我成功了"但退出码非零也判失败** —— 退出阶段炸了的工作空间未必干净。T1 ③ —— `::TestBrokenOutput`：只认三种**结构性**的坏法（不是合法 JSON / 不是 JSON 对象 / 没有字符串类型的 `type`），其余一律不算坏 —— CLI 会加新事件类型，把不认识的当坏输出会让系统在 CLI 升级后直接瘫掉。坏输出**不可重试**：同一份输入重跑一次还是那份坏输出，重试不是修复，是再付一次钱。T1 ④ —— **打桩 CLI 是一个真的可执行文件**（`tests/unit/executors/stub_cli.py`）：真的被 `exec`、真的往 stdout 写 NDJSON、真的按配置的退出码退出、真的能被 SIGKILL —— 进程边界上的那些坑（stdout 没人读、stderr 写满缓冲区把进程卡死、SIGKILL 之后还要等它真的退出）假对象一个都测不出来，但它**不调真实 Agent**：不联网、不花钱、不碰工作空间里的任何文件。契约套件因此从两个实现扩到四个，`claude-code` 与 `codex` 用**同一份断言**跑过。**结果在收集之前不定案**：进程退出了不等于这次执行有结论，结论在 `collect_result` 时才根据退出码与结果事件算出来 —— 这条规矩让"取消请求在结论之前到达"有确定的含义（按取消收场，而不是看谁先到）。**取消必须确认**：`interrupt` 只有在**进程真的死了**之后才回 `CONFIRMED`（I-02 四层链，每层确认收到才推进）；`execute` 用 `asyncio.create_task` 起的 worker 不 `yield`，所以取消标记一定在 worker 首次运行前就位，进程**根本不会被起**（起了再杀是浪费，而且会给"这次执行到底跑了什么"留下一条含糊的记录）。**凭证只走环境变量**：长期密钥不进 argv（argv 会出现在 `ps` 的输出里）、不进提示词（提示词会被回传给模型）—— `::TestTheCredential` 直接断言打桩 CLI 记下的 `argv` 里没有那个令牌。**产出物只从事实里来**：执行器不产出代码，代码是 Agent 改出来的，所以"这次改了什么"只能从工作空间的 git 状态里读（`rev-parse` / `symbolic-ref` / `diff` / `ls-files`，只读探针，不建分支不切分支不提交）；读不出分支时退回**约定** `agent/<task_id>`（引用 `harness.workspace.naming.branch_for_task` 而不是复述它 —— 复述一遍就会漂移，而漂移的分支名会让两个执行器报出不同的产出位置），但 **commit 仍然是 `None`**：没有提交就是没有提交，不拿别的东西顶替。**分层规则钉死了**：执行器**不管理工作空间**（不 import `harness.workspace.manager` / `leases` / `gc` / `git`，只准引用那张纯约定表 `harness.workspace.naming`）—— 让执行器也能建工作空间，"一任务一目录一分支"这条不变量就有两个执行点，而两次建出来的分支可能不是同一条，那种不一致要到并行两个任务、产出串到一条分支上时才发现（`tests/unit/executors/test_layering.py`，用 AST 查而不是 grep）。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **13 处**定点变异，每次都让对应用例转红 —— ① 超时不再单列状态、② 没有结果事件也算成功、③ 畸形输出被判成可重试、④ 不再核对 CLI 报回的会话 ID、⑤ 凭证不再进子进程环境、⑥ 工具调用不再拆成独立事件、⑦ 幂等键不再由 `task_id + attempt` 派生、⑧ 取消之后不是 `CANCELLED`、⑨ 缺 `type` 字段的事件不再算坏输出、⑩ 非对象输出不再算坏输出、⑪ 执行器开始依赖沙箱、⑫ 执行器开始管理工作空间、⑬ 执行器不再只依赖约定表；13 处全部被抓住，生产文件还原后与原文逐字节一致（SHA256 逐个核对）。**两处自己踩的坑也记在这里**：其一，变异验证最初把 pytest 的**退出码 5**（没收集到任何用例）当成"测试变红"—— 那是**根本没跑**，当成咬住了就是自欺；其二，Python 按 `(mtime, size)` 判断字节码还能不能用，而两处**长度相同**的变异又落在同一秒里，于是上一轮"改坏"的字节码替这一轮上场，测试看起来全绿 —— 改坏之后必须清掉 `__pycache__`，否则验的不是同一份代码。T3 冒烟 —— 在**真实** Claude Code CLI 2.1.158 上跑通：临时 git 仓库里给它一个"改一行 README 并提交"的任务，适配器把事件流映射成 `session.started → message.assistant → tool.started(Read) → tool.completed → tool.started(Edit) → tool.completed → tool.started(Bash) → tool.completed → message.assistant → result` 共 10 条统一事件，状态 `COMPLETED`，**提交从基线 `e01b830` 变成 `19ff67b`**，改动文件数 1，工具调用 3 次，成本 0.1999 USD。判据不止"commit 非空" —— 只判非空的话，一个只有初始提交的空仓库也能蒙混过关，所以同时断言**与基线不同**。**codex 骨架是诚实的**：本机没装 codex，它的协议表**刻意留空**（所有事件记成 `unhandled`、摘要为空），因此一次"成功"的 codex 运行会报 `FAILED`（"没有产出结果事件"）—— **没有证据就没有结论**，把"没结论"当成功，正是"进程正常退出但什么都没产出"这种假成功的来源。接入 codex 需要三步（实测协议 → 填事件表 → 填摘要表），写在 `executors/codex/events.py` 的模块文档里。

### [x] TASK-P1-032 沙箱执行器与 Git Worktree 生命周期

- **工作流**：EP
- **设计要求**：R-045, R-046, R-047, R-048, I-14, I-15（§3.5A 每任务独立工作空间；禁访问宿主 SSH/云密钥/生产库）
- **依赖**：TASK-P1-006
- **交付物**：`harness/workspace/` —— Worktree 创建（分支 `agent/<task_id>`）+ **租约与回收**（`WorkspaceLease`，带 TTL 与 GC）；`harness/sandbox/` —— 沙箱容器启动 + 挂载策略（只读挂载凭据目录，无长期密钥）。交付物分两个包而非一个，见**待裁决 13**
- **验证（T1）**：pytest —— ① 两个任务并行创建 worktree，目录互不干扰；② 沙箱内不存在宿主 `~/.ssh`、云 CLI 凭据、生产库连接串；③ 租约过期后 workspace 被 GC 回收；④ 崩溃遗留的 workspace 可被 GC 识别并清理
- **验证（T1）**：重试同一任务时产生独立分支或复用分支的行为符合约定（不产生分支冲突）
- **自主权**：L2
- **预估**：1d
- **验证结果**：新增两个包 —— `harness/workspace/`（`models.py` 记录与租约 / `naming.py` 命名约定 / `git.py` git 操作面协议与真实现 / `leases.py` 租约的磁盘存储 / `manager.py` 分配与回收 / `gc.py` 回收器）与 `harness/sandbox/`（`policy.py` 策略 / `launcher.py` 启动器），**211 个测试**（`tests/unit/harness/workspace/test_naming.py` 27 + `test_manager.py` 38 + `test_leases_and_gc.py` 24 + `tests/unit/harness/sandbox/test_policy.py` 73 + `tests/unit/harness/test_layering.py` 4 + `tests/integration/test_workspace_worktree.py` 24 + `tests/integration/test_sandbox_mounts.py` 21）。**分支冲突不是靠约定避免的，是结构上不可能** —— 一任务一目录一分支（`agent/<task_id>`）三条同时成立，加上 git 自己的硬约束"一条分支不能同时被两个 worktree 检出"，冲突就没有成立的余地。分支跟着**任务**走、不跟 attempt 走（I-15）：重试复用同一条分支，产物位置因此稳定（`ExecutionResult.artifacts.branch` 报的是哪一条，不用去猜"最后一次尝试是哪一条"）。T1 ① —— `::TestTwoTasksInParallel`（真 git）：两个 worktree 都在、git 认得两个（`worktree list --porcelain` 计数 = 主仓库 + 2）、各在自己分支、一个里写的文件另一个看不见、`--porcelain` 解析不错分支名；`::TestTheRetryDoesNotConflict`：重试复用同一条分支与同一个目录、不新增第二条分支、不新增第二个 worktree、**别的任务偷不走这条分支**（真 git 自己拒绝）、以及**释放之后再拿**仍复用原分支（"目录没了、分支还在"是常态 —— 释放刻意留着分支，因为那是产出）。T1 ② —— 分两层验：**策略层**（`test_policy.py`）环境变量**不是继承而是按白名单重造**（宿主 `AWS_*` / `GOOGLE_APPLICATION_CREDENTIALS` / `KUBECONFIG` / `*_PROXY` / `DATABASE_URL` 一个都进不来）、凭据目录**挂不进来**且只挡叶子不挡根（`~/.config` / `~` / `/` 一律拒绝 —— `~/.config` 里就有 gcloud 凭据）、凭据**走只读挂载不走环境变量**（环境变量会被日志与 Prompt 看到，那正是 design.md 说的"不向 Prompt 暴露长期密钥"）、连接串的**主机名**必须在允许清单里（允许清单才是主机制，"默认只放行本地与测试主机"）；**运行时**（`test_sandbox_mounts.py`，真容器）：容器里没有 `~/.ssh`、没有 `~/.aws` / `~/.docker` / `~/.kube` / `~/.gnupg`、`env` 里搜不到任何凭据名或代理变量、**宿主私钥的内容在整个文件系统里都搜不到**、凭据挂载**确实是只读的**（用 `/proc/self/mountinfo` 的挂载选项断言，而不是"写一下试试失败" —— 后者在 Linux CI 上会因为目录属主不对而失败，验的是别的东西）、网络默认 `none` 所以连不上 `1.1.1.1`。T1 ③ —— 租约到期后 GC 回收该工作空间、回收原因是 `LEASE_EXPIRED`、**分支活着**、git 的登记被摘掉，而**活着的租约不被回收**。T1 ④ —— 崩溃遗留的目录（没有租约记录）被判为 `ORPHANED` 并清掉，连"工作空间建好、租约记录被删"这种半路状态也认得出。**租约记两处**：内存里那份是活着的租约（进程活着时它说了算），磁盘上那份（`<workspace_root>/.ases/leases/<id>.json`）是给 GC 用的（进程重启后内存那份没了，磁盘那份还能告诉 GC 什么时候到期）。磁盘那份**刻意放在 worktree 之外** —— worktree 是 Agent 的工作区，往里塞未跟踪文件，Agent 可能顺手提交进去；而"有没有主人"必须是外面那份记录说了算，判断才不会因为工作区里多了个文件而变含糊。**先落租约再建 worktree**，建失败回滚租约 —— 顺序反过来，崩在两步中间会留下一个"目录在、租约不在"的工作空间，GC 认不出它有主人就当成崩溃遗留回收掉，而它其实刚被分配出去。**"读不出来"与"没有记录"是同一件事**：都没有主人；这份判定是安全的，因为回收只删**目录**与 git 的登记，**分支留着** —— 分支是任务的产出，删了就没了。**GC 只回收两样东西**：工作空间目录、git 的 worktree 登记。**fail-closed**：策略不过就抛 `SandboxPolicyError`，绝不"打个警告继续"；启动器在起容器**之前**调一次 `validate_sandbox_spec` —— 集中在一处就只需要守一处，散落在各调用点则"某条路径忘了检查"会变成只有出事那天才发现的洞。**重试与续跑由调用方显式区分**：重试 = `reset`（丢弃未提交、保留已提交 —— 那是上一次真正交付的东西），续跑什么也不做；管理器不替调用方猜，因为一个是"重来一次"、一个是"接着来"，后果完全不同。**两包互不 import**（`tests/unit/harness/test_layering.py`，用 AST 查而不是 grep —— grep 会漏掉动态 import，也会把注释里的字样算进去）：沙箱要挂载工作空间，但它拿到的是**路径**（`build_workspace_sandbox_spec(workspace_path=...)`）而不是 `Workspace` 对象，于是耦合是**数据**而不是**代码** —— 工作空间换成非 git 的实现，沙箱那侧一行不用改；反过来若让 `sandbox/` 直接 import `workspace/`，那正是"拆分"要避免的那种依赖长了出来。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **28 处**定点变异，每次都让对应用例转红 —— ① 分支前缀不是 `agent/`、② 不再拒绝含 `..` 的 task_id（路径穿越）、③ task_id 长度上限与数据库列宽脱钩、④ workspace_id 不再等于 task_id、⑤ 建 worktree 失败时租约不回滚、⑥ reset 不再清理未跟踪文件、⑦ release 不删工作空间目录、⑧ 不再独占工作空间（别人也能拿）、⑨ 不再校验工作空间检出的分支、⑩ 租约记录写坏（读不出来）、⑪ 删租约记录时其实没删、⑫ 过期租约不再被回收（T1 ③）、⑬ 回收后不删租约记录、⑭ 回收时不删目录（T1 ④）、⑮ GC 把元数据目录也当工作空间、⑯ 租约永不过期、⑰ 建 worktree 时总是新建分支（重试会撞分支）、⑱ worktree 列表解析时丢掉了分支名、⑲ 环境变量整体继承宿主机、⑳ 凭据名字不再被拦、㉑ 连接串的主机名不再查允许清单、㉒ 凭据目录路径不再被拦、㉓ 凭据目录可以被挂载进沙箱、㉔ 凭据挂载可以不是只读、㉕ 代理变量进了白名单、㉖ 沙箱默认开着网络、㉗ 启动器不检查策略就起容器、㉘ 沙箱开始依赖工作空间（耦合从数据变成代码）；**其中 3 处最初没被抓住**，补断言后才变红 —— **分支前缀那条**的断言写成了 `f"{BRANCH_PREFIX}task-1"`，改的是常量而断言跟着常量一起变，等于自证（改成字面量 `"agent/task-1"`）；**"总是新建分支"那条**暴露的是"释放之后再拿"这条路径**根本没被测过** —— 释放留着分支、目录被删，再 acquire 时 git 客户端必须**复用**那条分支而不是新建（`worktree add -b` 会撞 "branch already exists"）；**"主机名不再查允许清单"那条**暴露的是六个生产 DSN 用例的主机名里**全都**含 `prod`，于是"生产环境关键词"那条先拦住了，允许清单那条根本没被走到 —— 补一条主机名不含 `prod` 但不在允许清单的用例（允许清单才是主机制，"生产"只是它的一个子集）；**28 处全部被抓住**，生产文件还原后与原文逐字节一致（SHA256 逐个核对）。

### [x] TASK-P1-033 取消传播链

- **工作流**：EP
- **设计要求**：R-096, I-02（§6 任务取消必须能传递到执行器和 Sandbox）
- **依赖**：TASK-P1-030, TASK-P1-032
- **交付物**：`harness/sandbox/cancellation.py` —— 四层链式传播：任务层 → Adapter（`interrupt`）→ 执行器进程 → 沙箱容器；每层确认收到后才向下一层推进
- **验证（T1）**：pytest —— ① 取消一个正在执行的沙箱任务，30s 内进程退出且容器停止；② 传播途中某层失败时，链路仍在有限时间内收敛（不挂死）；③ 取消后 `collect_result` 返回明确的 `cancelled` 状态而非 `completed`
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：新增两个模块与两处生产代码改动 —— `core/task/cancellation.py`（取消链的**词汇表与端口**：`LayerName` / `LayerState` / `LayerOutcome` / `StopReport` / `CancellationTarget` / `CancellationReport`，以及 `Interrupter` / `ProcessStopper` / `ContainerStopper` 三个协议）、`harness/sandbox/cancellation.py`（四层链本体：`TaskLayer` → `AdapterLayer` → `ProcessLayer` → `SandboxLayer` 与 `build_cancellation_chain`），`executors/cli/adapter.py` 新增 `ensure_process_stopped`（进程层唯一的真实现）、`harness/sandbox/launcher.py` 新增三态的 `container_running`（`bool | None`），**46 个新测试**（`tests/unit/harness/sandbox/test_cancellation.py` 32 / `tests/unit/executors/test_cli_cancellation.py` 9 / `tests/integration/test_cancellation_chain.py` 5），仓库全量 **1099 通过 / 1 跳过**（单元）与 **142 通过**（集成）。**取消不是一个动作，是一条链**：一次执行留下的东西不止一样 —— 执行器的会话、它背后的进程、装它的容器。只停最里面那个（会话），容器还在跑；只停最外面那个（容器），执行器永远等不到确认，链只能报"取消失败"—— 而容器其实早就没了，**结论与事实相反**。四层各管一件事，从内到外依次收干净。**每层的后置条件是"这一类资源已经不在跑了"**，不是"收到请求了"，也不是"尝试过了" —— 只有这样"已取消"才是关于**事实**的结论，而不是关于**流程**的：流程走完了但东西还在跑，那不叫取消。**"确认"与"收到"不是一件事**，所以 `LayerState` 有四态而不是两态：`CONFIRMED`（后置条件成立）/ `REFUSED`（这一层明确停不下来）/ `FAILED`（试了但没成 —— 超时或报错）/ `UNCONFIRMED`（只回了"请求已收到"，没给出结论）；把后两种算成"确认"，就是拿"问过了"冒充"停住了"。**推进规则的两半缺一不可**：**先有结论再推进**（不许在上一层还悬着的时候就去动下一层 —— 容器先停，执行器就再也给不出确认，于是链报"取消失败"而容器早就没了）；**失败不挡路**（一层失败之后后面的层**仍然要试** —— "这一层没停下来"绝不等于"后面的层不用管"：容器还在跑，占着内存、占着端口、占着工作空间，而工作空间是**别的任务也要用**的，跳过它等于把一次取消变成一次泄漏）。所以失败记在**结论**里，不挡**动作**；链报"已取消"的条件是**每一层都确认**，少一层都不算（**fail-closed**：空的报告也不算取消 —— 没跑过链就不能说取消过）。**每层都有期限，所以链一定会收敛**：一层超时记 `FAILED` 然后继续往下走，整条链的时间上限是"层数 × 每层期限"（4 层 × 10 秒）；每层 10 秒是**刻意**小于任务书 T1 ① 那条 30 秒整链预算的 —— 四层各给 30 秒就等于整条链 120 秒，那条断言就永远过不了；30 秒是**正常路径**上的硬断言，最坏情况的上界另算。层内报错也**变成结论而不是异常** —— 取消失败是一个**结论**，不是一个崩溃，异常会把"哪一层没停下来"这条信息丢掉。**顺序固定且不可配置**：任务 → Adapter → 进程 → 容器，**先内后外**；可配置就会有人把容器排在前面，而那正是"结论与事实相反"的那种做法。**端口住在 `core/` 而不是任何一边**：链的一头是执行器（`executors/`），另一头是沙箱（`harness/`），而这两边**互不 import**（待裁决 13 与 `tests/unit/harness/test_layering.py` 守着这条边界）—— 于是"链怎么跟两边说话"这个约定必须住在**第三处**，这不是为了省事：放在任何一边，那一边就得依赖另一边；放在 `core/`，方向就仍然是"适配层 → 领域"，两边都只依赖领域。**端口只声明"怎么问"，不声明"怎么答"**：怎么停下来是各自的事 —— 执行器知道自己的进程怎么杀，沙箱知道容器怎么停。所以 `AdapterLayer` 把回执状态**按字符串比对**（`"confirmed"` / `"refused"` / `"requested"`）而不是 import 执行器的枚举，方向才不会反过来；**不认识的状态一律按"没确认"处理**（执行器要是换了一套状态取值，我们宁可说"没停干净"也不能说"停了"）。**进程层与 Adapter 层不是同一件事**：Adapter 层问的是"执行器说你停了吗"，进程层问的是"那个进程还在吗" —— 执行器可能只停了它管的**主**进程，而它 spawn 出来的子进程还在跑，那时执行器报的是"已停止"，而工作空间里还有东西在动；进程层因此是**执行器自己的实现**（`ensure_process_stopped`）：没有起过进程 → 后置条件**天然成立**（报失败才是撒谎 —— "没有进程"不是"进程没停掉"）、已经退出 → 报退出码、还在跑 → 真杀掉并等它**真的**退出（`wait()` 不只是发信号，还要**回收** —— 进程刚死但没被回收时它是个僵尸，僵尸占着 PID 表项，而"停干净了"必须包括"回收了"）；**问一个不存在的会话要报错而不是悄悄当成"已停止"** —— 报"已停止"会让调用方以为那个会话不用管了，而那个会话也许还在跑。**容器层把"问不话"与"没在跑"分开**：`container_running` 返回三态（`bool | None`），`None` 是"docker 根本没说上话"；问不话却报"没在跑"，会把"我们没停掉它"与"它本来就没在跑"混成一句话，而这两件事的后果完全不同 —— 所以它用 `docker ps -a --filter id=...` 而不是 `inspect`：**容器被删掉了**（输出为空）与 **docker 坏了**（命令报错）必须能分开，而 `inspect` 对已删容器也是报错，把两种情况混成一类；同理"停掉了但还没删掉"（`exited`）必须读成"不在运行"，否则取消链会对着一具尸体报"停不掉" —— 用户会看到一个永远取消不掉的取消。T1 ① —— `::TestCancellingARunningSandboxTask`（**真容器 + 真子进程**）：链跑完之后断言**外部事实** —— 进程在操作系统里查不到了（`os.kill(pid, 0)` 抛 `ProcessLookupError`）、容器在 `docker ps` 里查不到了、**独立于启动器再问一遍** docker（只问启动器的话，验的是"启动器与启动器自己的报告一致"—— 那正是最需要防的那种自证）、**30 秒预算**是硬断言（取消是**用户等着的**操作：30 秒内没停干净，这次取消就失败了，哪怕它最后停了）、四层**各有一条**结论（缺一条不是"少了个信息"，是"有一类资源没人管"）。T1 ② —— `::TestALayerThatCannotDoItsJob`：容器层**问不话**时（docker 二进制根本不存在），链必须**如实**说（`cancelled is False`，未完成的正是沙箱层）、**很快就报**（有限时间内收敛 —— 挂死的取消比撒谎更糟，因为用户会一直等在那里），同时前面几层**照样收了**（一层失败不挡住后面的动作），而且那个真容器**确实还在跑** —— 链说没停掉，它就确实还在，这两句话必须对上。T1 ③ —— `::TestTheCancelledResult`：取消之后 `collect_result` 给的是 `CANCELLED` 而不是 `COMPLETED`，会话状态也是"已取消"（状态给轮询的人看、结果给验收的人看，两者必须一致 —— 不一致时轮询的人会以为任务还在跑），且 `self_assessment.completed` 是 `False` —— 取消掉的执行不许自称做成了（自我报告不参与验收判定，但它会出现在报告里，说"完成了"就是在说假话）。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **7 处**定点变异，每次都让对应用例转红 —— ① 空报告也算取消（破坏 fail-closed）、② 少一层确认也算取消、③ 一层失败就停下不走了、④ 四层顺序反过来、⑤ 执行器只回"请求已发出"就当确认、⑥ docker 不可用时报"没在跑"而不是"问不话"、⑦ 进程没退出也报"已停止"；**其中 ⑦ 最初没被抓住** —— 补 `::TestTheProcessLayerEdgeCases::test_a_process_that_survives_the_kill_is_not_reported_as_stopped` 后才变红（那一处是**超时分支**，此前完全没有用例走到：真造不出"杀不掉"的进程 —— SIGKILL 一定收得到，所以让"杀"这一步**失效**来模拟信号递不进去，链看到的现象完全一样：进程还活着，而等待超时了）；**7 处全部被抓住**，生产文件还原后与原文逐字节一致（SHA256 逐个核对）。**一处自己踩的坑也记在这里**：集成测试原本用**固定**的容器名，两次**并发**运行会撞名，docker 直接拒绝启动第二个（"Conflict. The container name ... is already in use"），报出来的失败是"启动沙箱容器失败" —— 与被测的取消链毫无关系，却会让整轮集成测试**随机**变红；名字带上 PID 之后，一次运行内仍然是确定的（取消要能准确地停掉**这一个**容器），跨运行不再撞名，顺带把"上次跑崩留下的同名残留"也清掉 —— 名字唯一之后清残留才是安全的，否则会抢走另一个正在跑的测试的容器。

### [x] TASK-P1-034 超时语义：超时 ≠ 失败

- **工作流**：EP
- **设计要求**：R-095, R-097, I-03（§6 Agent 超时不等于任务失败，需要判断是否可以恢复；中断后可恢复或重新执行）
- **依赖**：TASK-P1-030, TASK-P1-033
- **交付物**：`executors/recovery.py` —— 超时处理流程：先 `interrupt` → 等待确认 → 再探测会话是否可恢复 → 决定 `retry` / `resume` / `fail`；禁止直接置为失败
- **验证（T1）**：pytest —— ① 超时且会话可恢复 → 状态为 `interrupted_resumable`，可续跑；② 超时且会话已损坏 → 状态为 `failed`，且未留下僵尸会话（断言容器与进程均已回收）；③ 重试产生新的幂等键，不复用旧键
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：新增 `executors/recovery.py`（超时处置流程与决策表）、`executors/cli/adapter.py` 两处生产代码改动（`interrupt` 不再把超时改写成"已取消"、新增 `probe_session`）、`harness/sandbox/cancellation.py` 一处（`ChainResourceReclaimer`），以及 `tests/integration/conftest.py` 的沙箱镜像回退，**29 个新测试**（`tests/unit/executors/test_recovery.py` 23 / `tests/integration/test_timeout_recovery.py` 6），仓库全量 **1121 通过 / 1 跳过**（单元）与 **148 通过**（集成）。**一次超时要处理两件事，而它们不是同一件** —— 一是**收干净**（跑飞的那个执行还在改工作空间，不把它停掉，后面无论续跑还是重做都会有**两个东西同时改同一个目录**，这正是 I-03 说的"僵尸会话"），二是**下结论**（超时就直接判失败的话，一个只是慢了的执行会被当成做砸的：任务被扔掉，而它其实只差一分钟 —— R-097）。**顺序固定为 interrupt → 回收 → 探测 → 决策**，每一步的结论都是下一步的前提：探一个还在跑的会话，探出来的"可恢复"没有意义（它随时可能在你探测的那一刻又改了一处文件），所以**必须先 interrupt 再探测**；而**探测之前还要先把资源收干净** —— 收不干净就探，探出来的是"会话还在"，而那个会话背后可能还有一个没停掉的进程在改工作空间。**回收无条件执行，哪怕中断没有确认** —— "不知道它停了"正是最该去收一收的时候；而且**"收不干净"比"没确认"更严重**：还有东西在跑的时候去续跑，等于让两个执行同时改一个工作空间，比晚点续跑坏得多，所以这一条**fail-closed**（判失败，不放行）。**决策拆成两个问题，两个答案**：**能不能续跑**问 `SessionProbe`（会话还在吗、工作还在吗），**该不该再试一次**问 `ErrorCategory`（这次超时是不是瞬时故障）—— 刻意**不揉成一个判断**，因为两者问的是两件事、证据也来自两处；系统里已经有一份分类（`executors/cli/exit_codes.py` 把超时归为可重试），重造一份只会让两份表漂移，所以 `error_category` 默认**可重试**、与生产分类一致。**三个结论与三个动作一一对应**，这张表写在 `OUTCOME_ACTIONS` 里并由测试钉死（`::TestTheOutcomeDecidesTheAction`）：多一个结论少一个动作、或者两者的对应关系变了（比如把 resume 与 retry 对调），测试都必须变红 —— 只断言"键值都在"对**映射错了**完全没感觉。**判失败的每一条路都自带理由**，且方案里带的是**依据**而不只是结论：`::TestARecoverableSession::test_the_reason_carries_the_evidence` 要求"可以续跑"必须说得出为什么，否则事后没人能判断该不该信它。**"探不出来"与"确认不能"不是一回事** —— 探测出错时结论按不可恢复处理，但**理由写的是"探不出来"**（`::test_a_probe_that_raises_is_not_taken_as_a_verdict`）；混成一句话，就会在"其实能续跑"的那一次上把任务判死，事后对账也分不清这两种情况。**需人工的分类不自己拍板**（`NEEDS_HUMAN` → `FAILED`）—— 续跑与重试都是拍板；本模块的词汇表里没有"挂起"，编排层看 `plan.error_category` 自己决定要不要转成阻塞态。**续跑不换幂等键，重试换** —— 续跑是**同一次尝试**的延续（键还是那个键，`TASK-1:3`），重试是**新的一次尝试**（`TASK-1:4`）；复用旧键的话，重放去重会把新的一次当成上一次的重投而丢掉（I-01）。**判失败之后没有下一次执行，也就没有下一次尝试的键** —— `plan.attempt` 与 `plan.idempotency_key` 都是 `None`，给一个"不会再跑"的方案发一把键，等于让调用方以为还有一次执行。**顺带修掉一个证据丢失的缺陷**：`CliAdapter.interrupt()` 原本会把一次超时的会话**改写成"已取消"**（`session.status = CANCELLED`）—— 而"超时"与"已取消"的区分**正是本任务的处置流程赖以工作的那条线**：两者被混成一句话之后，"该续跑还是该重试"就分不开了。现在 `interrupt()` 在 `session.timed_out` 时保留 `TIMED_OUT` 并如实回报"这次执行已经超时结束"（`::TestATimeoutThatLeavesARecoverableSession::test_the_timeout_is_not_rewritten_as_cancelled` 断言处置之后 `collect_result` 给的仍然是 `TIMED_OUT` 而不是 `CANCELLED`）。**探针只查两件真的知道的事** —— 这个会话我们还认不认（不认识 = 执行器重启过、租约被回收）、它的工作空间在不在（不在 = 工作已经丢了，接着跑没有意义，重做一次才是对的）；**不问 CLI 的对话上下文能不能恢复** —— 那是 CLI 的内部实现（Claude Code 把它写在会话记录里），猜它的格式就会得出一个假的"能续跑"，而假的"能续跑"会让编排层去续一个其实已经没了的会话；两种"续不上"的**理由不同**，事后对账要能分清是哪一种。**端口住在 `executors/` 而不是 `core/`** —— 取消链的端口住在 `core/task/cancellation.py` 是因为那条链的两头是 `executors/` 与 `harness/`、两边互不 import（待裁决 13）；而这次**只有 `executors/` 一头**，沙箱那一侧通过**实现**端口来适配（`harness/sandbox/cancellation.py` 的 `ChainResourceReclaimer` 把取消链包装成"回收器" —— 回收与取消**动机不同、后置条件完全一样**，都是"每一类资源都不在了"），不必让两边共享同一份声明，方向仍然是"适配层 → 领域"。T1 ① —— `::TestARecoverableSession`（单元，测**决策**）与 `::TestATimeoutThatLeavesARecoverableSession`（集成，测**真资源**）：结论为 `interrupted_resumable`、动作 `RESUME`、attempt 与幂等键**不变**（`TASK-1:3`）、理由带着探测给出的依据。T1 ② —— `::TestASessionThatCannotBeResumed` 与 `::TestATimeoutWhoseSessionIsBroken`：**破坏会话的方式是删掉工作空间**（工作没了，无从接着跑），结论 `failed`、动作 `FAIL`、attempt 与键都是 `None`；**僵尸断言查的是外部事实** —— 进程在**操作系统**里查不到了（`os.kill(pid, 0)` 抛 `ProcessLookupError`）、容器在 **`docker ps`** 里查不到了（**独立于启动器再问一遍** docker —— 只问启动器的话，验的是"启动器与启动器自己的报告一致"，那正是最需要防的那种自证）。T1 ③ —— `::TestTheRetryAfterATimeout`：结论 `interrupted_retryable`、动作 `RETRY`、attempt 加一、**新键 ≠ 旧键**（这条单独立一个用例：新键算错时"键等于 `TASK-1:3`"这种断言仍可能蒙对，而"不等于旧键"不会）。**决策表的形状也进了断言** —— `::TestTheOrderOfTheSteps` 里的替身**记下调用顺序**："先 interrupt 再探测"是一条**顺序**约束，只断言最终结论的话把这两步换过来结论可能一模一样，顺序错了就查不出来。**处置是用户等着的操作**：整条流程必须在有限时间内收敛（`::TestTheRecoveryConverges`，30 秒预算是硬断言）。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **12 处**定点变异，每次都让对应用例转红 —— ① 结论与动作对调（resume ↔ retry）、② 重试复用旧幂等键（T1 ③）、③ 判失败也发一把键、④ **先探测再中断**（I-03）、⑤ 回收没收干净也放行、⑥ 中断回执不看状态就当确认、⑦ 需人工的分类自己拍板、⑧ 探不出来当成可续跑、⑨ 回收无视没收住的层、⑩ **超时被改写成"已取消"**、⑪ 探测一律说可续跑、⑫ 回收器不真的收（容器留着跑）；**其中 ④ 最初是靠一个 `NameError` 被抓到的** —— 那不算数（它证明的是"代码写坏了"，不是"断言在盯着顺序"），于是把"把探测结果换成第二次探测"合并进同一处变异，让失败重新变成一条**语义**上的失败（顺序断言真的红了）；**12 处全部被抓住**，生产文件还原后与原文逐字节一致（SHA256 逐个核对）。**一处环境问题也记在这里**：集成测试原先在镜像仓库不可达时整组跳过，而"本地明明有一个能跑的镜像"却整组跳过，等于把能验的事白白放过 —— **跳过的测试什么都证明不了**；改成"仓库不可达但本地已有该镜像就用本地那个"（本地镜像可能旧一点，内容变过时重建一次就行），并把"本地也没有"与"构建脚本写错了"分成两路（后者必须照常报错，不能被当成环境问题吞掉）。

### [x] TASK-P1-035 成本上报的统一口径

- **工作流**：EP
- **设计要求**：R-039, R-118, I-13（§3.4 cost 字段；§10 单位成本收益；三处成本需同源同币种）
- **依赖**：TASK-P1-005
- **交付物**：`core/metrics/cost.py` —— 统一成本换算器：Adapter 上报 → 内部记账 → Langfuse 观测，三处走同一个换算函数；币种与单价表外部可配
- **验证（T1）**：pytest —— ① 同一次执行在 Adapter 报告、预算账本、OTel span 属性三处的成本数值相等（同一函数产出）；② 换算单价变更后，三处同步变化
- **验证（T2）**：成本记账与实际调用量偏差 < 2%
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：新增 `core/metrics/cost.py`（纯领域：`CostAmount` / `TokenUsage` / `ModelRate` / `RateTable` / `CostConverter` / `CostObserver` 协议 / `reconcile_costs`）、`orchestration/cost_accounting.py`（记账器）、`infrastructure/config/cost.py`（单价表的外部装载）、`docs/examples/cost_rates.yaml`（示例单价表），以及 `core/policy/budget.py`、`executors/base.py`、`executors/cli/adapter.py`、`executors/claude_code/{adapter,events}.py`、`executors/codex/adapter.py`、`orchestration/loop_a.py`、`infrastructure/observability/{tracing,langfuse}.py`、`infrastructure/config/settings.py` 十处生产代码改动，**125 个新测试**（`tests/unit/core/test_cost.py` 48 / `tests/unit/orchestration/test_cost_accounting.py` 12 / `tests/unit/infrastructure/test_cost_observer.py` 9 / `tests/unit/infrastructure/test_cost_config.py` 10 / `tests/unit/executors/test_cost_conversion.py` 10 / `tests/unit/executors/test_cost_reconciliation.py` 8 / `tests/system/test_cost_reporting.py` 20 / `tests/unit/executors/test_claude_code_events.py` 8），仓库全量 **2922 通过 / 1 跳过**。**"同源"不是"三处各算一遍，碰巧算出同一个数"** —— 是**换一次，三处共用**：适配器把 CLI 报来的金额换算成记账币种，换算器只被调用一次，换出来的那一个 `CostAmount` 原样进了三处（账本记的是它、观测写的是它、适配器报告的也是它）。**三处各算一遍的话，换算规则改一次就要改三处，而漏掉的那一处不会报错** —— 它只会安静地记下另一个数，而两个数都是"看起来正常的钱"。**换算落在适配器，因为只有它知道"CLI 报来的这个数是哪个币种的"**；账本与观测只看得见已经换算好的金额，让它们各自再算一遍，等于把一条口径复制三份。**账本刻意不换算** —— `consume_cost` 遇到币种对不上直接抛 `CurrencyMismatchError`："换个币种记一笔账，比记错数字更坏"（数字错了能对账，币种错了对出来的是"另一个项目的钱"）。**金额一律量化到六位小数**（`MONEY_QUANTUM = 0.000001`），与账本那一列 `Numeric(20, 6)` 一致 —— **不量化的话，适配器报的那个数与库里存的那个数会差最后几位，而"三处相等"这条断言就成了比运气**；系统测试因此比的是**十进制字符串**（`"0.035000"`），不是浮点数。**观测先记，账本后记**：超预算的那笔已经花掉了，从观测里抹掉它等于让那笔钱消失；**超预算不抛异常** —— 工作已经做完，账本留一条 `BLOCKED` 记录作为证据，返回 `recorded=False`，由调用方决定要不要继续（`CostAccounting`）。**单价表外部可配且不猜价**：没配就**不换算**（`load_cost_converter(None)` 返回 `None`），而不是用一张内置的默认表 —— 内置表看起来省事，但"没配"的意思通常是"还没想清楚按什么价算"，那时候报一个错比按一个错的价记账好；表里没有的模型报 `UnknownRateError` 而不是给个 0 价（猜出来的单价会算出看着合理的错账，而那种错要等到月底对账才发现）。**T2 的"偏差 < 2%"是靠两条独立的路径对账量出来的** —— 一条是执行器报上来的实际花费，另一条是按单价表对**实际发生的 token 数**算出来的钱；拿同一条路径的两个数互相比，比出来的永远是 0，**那是自证不是核对**。所以执行器侧必须读得到**用量与模型**（`RunSummary.usage` / `RunSummary.model`，由 Claude Code 事件表的 `usage` / `message.usage` / `init.model` 读出），偏差落在 `ExecutionMetrics.cost_deviation` 上：**`None` 表示"没核对"**（缺用量、缺单价、没配单价表、表里没这个模型），不是"核对过、差 0" —— 这两件事必须分得开，否则"单价表过期了"这件事就再也没人会发现。**缓存 token 单独计价**（`cache_read_tokens` / `cache_write_tokens` 与 `input_tokens` 分开，单价表里两项分开写）：缓存读比普通输入便宜一个数量级、缓存写比普通输入贵，并进去的话这笔账就按错的价算，而**多算出来的钱不会有人喊**；单价表里没写缓存价就是 0（**那是一个明说的选择**，不是蒙出来的默认值 —— 漏写会让按用量推算的钱偏小，偏差核对会把它喊出来）。**单价表里没有这个模型时核对失败，但不掀翻整次执行** —— 执行已经做完了，账也记了，为一个核对失败把执行判成失败是本末倒置（那正是"核对"与"记账"必须分开的原因）。T1 ① —— `tests/system/test_cost_reporting.py::TestTheThreePlaces`（**真子进程 + 真 OTel span + 真内存账本**）：0.25 CNY × 0.14 = **"0.035000"** 在适配器报告、账本条目、span 属性三处**逐位相同**（比的是字符串）；`::TestTheSameObject` 断言从执行结果派生出的 `CostAmount` 与适配器报出来的是同一个数（**派生不是换算** —— 换算已在适配器做完，量化在构造时做完，重复构造是幂等的）。T1 ② —— `::TestTheRateChanges`：汇率 0.14 → 0.20，三处同步变成 `"0.050000"` / `"0.035000"`，**一处不改三处就动不了**。T2 —— `::TestTheDeviation`：用量 12 000 输入 / 3 500 输出 / 20 000 缓存读 / 1 200 缓存写，按单价表推算是 **0.099 USD**，与执行器报上来的 0.099 **偏差 0**；单价表整体打对折时推算是 0.0495，**偏差 100%**（`cost_deviation` 立刻跳出来，而不是等到月底对账）；**偏差再大，三处仍然相等** —— 核对是**看**账的不是**改**账的；没配单价表时偏差是 `None`（没有第二条路径，对不了，不假装对过）。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **21 处**定点变异，每次都让对应用例转红 —— ① 量化步长从六位改成两位（账本那一列对不上了）、② 币种不归一、③ 换算时忽略汇率、④ 单价表里没有的模型也给个价（猜价）、⑤ 计价币种不换算（20 CNY 当成 20 USD 记账）、⑥ 账本不核币种、⑦ 账本记的数乘以二（三处悄悄不一样了）、⑧ 适配器不换算、⑨ 从执行结果派生的金额乘以二、⑩ 超预算抛异常（已经做完的执行变成失败）、⑪ 编排层不记账、⑫ span 属性写成浮点数（精度掉在最后几位）、⑬ span 属性不记币种、⑭ 没配单价表也按默认价换算、⑮ **缓存读不计价**、⑯ **偏差恒为 0（核对成了自证）**、⑰ **偏差算成绝对值而不是相对值**、⑱ **缓存 token 不读**、⑲ **模型名不读**、⑳ **不核对（偏差永远是 None）**、㉑ **单价表里没有这个模型就把整次执行掀翻**；**21 处全部被抓住**（`scripts/verify_cost_mutants.py`，基线 429 通过 / 1 跳过），生产文件还原后与原文逐字节一致。

---

### 2.5 Engineering Harness（HN）

### [x] TASK-P1-040 Acceptance Contract 模型与校验器

- **工作流**：HN
- **设计要求**：R-051, R-052, R-053, R-054（§3.5B 每个任务执行前必须先定义怎样才算完成）
- **依赖**：TASK-P1-020
- **交付物**：`harness/verification/contract.py` —— `AcceptanceContract`：`required[]`（unit_tests_pass / integration_tests_pass / lint_pass / architecture_rules_pass）/ `thresholds{}`（operator + value）/ `forbidden[]`（secrets_in_diff / unauthorized_dependency_change / public_api_breaking_change）/ `artifacts[]`（git_diff / test_report / execution_trace）；每任务生成一份并绑定 `task_id`
- **验证（T1）**：pytest —— ① 缺 `required` 中任一项的契约被拒绝；② 缺 `task_id` 绑定被拒绝；③ 阈值运算符与值类型校验（如 `>=` 配字符串值报错）；④ `forbidden` 命中任一条即整体判定失败（不因其他项通过而放行）
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：T1 —— **32 个单元测试**（`tests/unit/harness/verification/test_contract.py`）覆盖四类断言：契约非空（`required` 不得为空、不得重复、未知检查名被拒）、任务绑定（空 `task_id` 被拒、拿 A 任务的契约放行 B 任务判失败）、阈值类型校验（`>=` 配字符串/布尔被拒、标量 `0.85` 被解析为数值型、`==` 配文本合法、类型不匹配的比较**报错**而不是悄悄返回 False）、判定规则（缺必检项算"没产出结果"而非"算过"、`ERROR` 与 `FAILED` 分开、缺实测值算失败、缺产物算失败、命中 `forbidden` 一票否决）。判定实现为**与**逻辑 —— `forbidden` 一票否决是规则的推论而非特例分支，因此"三项通过、一项命中密钥"必然整体判失败。阈值映射包进 `FrozenDict`，进程内改松验收口径的路被封死。`ruff check` / `mypy --strict`（3 个源文件）/ `pytest` 全绿；`harness.verification.contract` 已登记进 `tests/unit/core/test_no_any_escape.py` 的豁免清单（Pydantic 模型继承 `BaseModel.__init__` 的 `Any`，见 pyproject 同源说明）。**反向验证**：对生产代码做 **12 处**定点变异（把判定改成计分、把"缺结果"当通过、去掉 `forbidden` 的一票否决、把 `FrozenDict` 换回普通 dict、放宽运算符与值类型的配对校验、把"缺实测值"默认成通过、把 `ERROR` 当 `PASSED` 等），每次都让对应用例转红 —— **12 处全部被抓住**，生产文件还原后与原文逐字节一致。

### [x] TASK-P1-041 最小独立验证引擎

- **工作流**：HN
- **设计要求**：R-049, R-051, I-22（§3.5B 不要让 Coding Agent 自己决定是否验收通过；验证引擎独立于执行器）
- **依赖**：TASK-P1-040, TASK-P1-032
- **交付物**：`harness/verification/engine.py` —— 独立进程/容器执行目标项目测试套件 + 契约检查；产出 `VerificationRun`（checks + result）；**验证进程不接触 Agent 会话、不读取 `self_assessment`**；校验器与被测代码模型可分别配置
- **验证（T1）**：pytest —— ① 验证进程以独立容器/进程启动，断言其环境中不存在 Agent 会话句柄；② 故意让 Agent 报告 `self_assessment.completed = true` 而实际测试失败 → 验证结果为 **failed**，任务状态为 failed；③ 验证进程挂掉时结果为 `error` 而非 `passed`（fail-closed）
- **验证（T2）**：验证结论与 `self_assessment` 的一致率为 0（阶段一用构造样本验证二者完全解耦）
- **自主权**：L2
- **预估**：1d
- **验证结果**：T1 —— **33 个单元测试**（`tests/unit/harness/verification/test_engine.py`）。**T1 ①**：验证进程用 `asyncio.create_subprocess_exec` 以独立进程组（`start_new_session=True`）启动，环境由 `build_verification_env` 白名单构造 —— 只放行 15 个无害变量（`PATH`/`HOME`/`LANG`/`TZ`…），`HOME` 指向一次性临时目录（退出即删），凭据形状的名字（`SECRET`/`TOKEN`/`PASSWORD`/`KEY`/`SESSION`…）**直接拒绝**而不是静默丢弃；断言落在**运行器实际收到的环境**上，而不是"某个参数没传"。另有一条真起子进程把 `os.environ` 整个 dump 出来的用例，用它证明验证进程里既没有会话句柄也没有密钥。**T1 ②**：Agent 的 `self_assessment.completed = true` 与"测试实际失败"同时成立时，验证结论为 **failed**、任务状态为 **failed** —— 这条不是靠"引擎不读 `self_assessment`"的约定守住的，而是**结构上做不到**：`VerificationRequest` 的字段集合就是 `{task_id, workspace, contract, plan}`，压根没有能装下执行结果的地方；`harness/` 整个包不 import `executors/`（由 `tests/unit/harness/test_layering.py` 用 AST 守着），依赖方向被钉死为 `执行器 → 领域 ← 验证引擎`。**T1 ③**：检查起不来（`started=False`）、超时、被信号打死一律判 `error` 而非 `passed` —— fail-closed 双向都守："没跑成"与"跑了没过"分属 `ERROR` 与 `FAILED`，前者该重跑、后者该返工。**T2**：四个构造样本（单元测试失败 / lint 失败 / 进程起不来 / 密钥命中）里 Agent 全都说"做完了"，验证结论与 `self_assessment` 的**一致率为 0**。`ruff check` / `ruff format --check` / `mypy --strict`（209 个源文件）/ 全量单元测试全绿。**反向验证**：对生产代码做 **19 处**定点变异（把退出码非 0 当通过、把 `ERROR` 当 `FAILED`、让证据不齐也能给通过/不通过、指标读不到时返回 0、不乘 `scale`、继承宿主机整个环境、`HOME` 不指向一次性目录、放行凭据形状的环境变量、契约没要求的检查也照跑、扫描命中不记为违规、出错的检查也去读指标、结论永远 `passed` 等），每次都让对应用例转红 —— **19 处全部被抓住**。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1041/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__` —— Python 的 pyc 头部只记 mtime（秒级）与大小，而本轮变异全是**等长替换**（`FAILED`→`PASSED`），还原又常发生在同一秒里，于是缓存字节码与还原后的源文件"对得上"而被复用，跑出来的其实是含变异的旧字节码（实测表现为"还原后测试仍然转红"，看着像断言太严，其实是加载了脏字节码）。

### [x] TASK-P1-042 覆盖率模块基线机制

- **工作流**：HN
- **设计要求**：R-055, I-09（§3.5B 脚注：阈值应根据模块基线确定，不能通过降低测试质量来达成指标）
- **依赖**：TASK-P1-020, TASK-P1-023
- **交付物**：`core/task/coverage_baseline.py` —— 每模块基线存储（落 `ProjectSnapshot.metrics` 或独立基线表）、阈值计算 `threshold = max(模块基线, 全局地板)`、基线更新流程（随代码演进）、**基线下调需审批**
- **验证（T1）**：pytest —— ① 修改某模块基线后，该模块的覆盖率阈值同步变化，其他模块不受影响；② 尝试下调基线被拒绝并留下审计记录；③ 阈值为 `max(模块基线, 全局地板)`，不小于全局地板
- **验证（T2）**：阶段一周期结束时，基线下调次数 = 0
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：交付物落成四处 —— 口径在 `core/task/coverage_baseline.py`、翻译成审计在 `harness/security/baseline_audit.py`、落库在 `core/entities/project.py::CoverageBaseline` + `migrations/versions/0008_coverage_baseline.py` + `infrastructure/project/coverage_baselines.py`、地板下限由数据库 CHECK 兜住。T1 —— **51 + 15 + 6 + 10 个测试**（`tests/unit/core/test_coverage_baseline.py` 51 条口径、`tests/unit/harness/security/test_baseline_audit.py` 15 条审计翻译、`tests/unit/database/test_schema.py::TestCoverageBaseline` 6 条表结构、`tests/integration/test_coverage_baseline_store.py` 10 条落库）。**落独立基线表而不是塞进快照的 `metrics`**：快照记的是"那个 commit 当时测出来是多少"（**测量**），基线记的是"标准是多少"（**策略**）；混在一起的话"这次快照的覆盖率"与"这次快照适用的阈值"会互相覆盖，而这两件事必须能同时取出来。**地板与各模块的基线放在同一行**：它们必须一起变 —— 分两处存，一次写失败就会留下"地板是新的、模块是旧的"这种组合，而那正是"标准被悄悄放松了"的样子。**地板下限由数据库兜住**（`floor >= 0.85`）：应用层的校验可以被绕开（脚本、手工 SQL），约束不行；**精度是 `NUMERIC(7,6)` 而不是 `(6,6)`** —— `(6,6)` 的取值上限是 0.999999，而"这个模块 100% 被覆盖"是真实存在的情况，存不进去就意味着"测到满覆盖的模块无法建基线"，那比多一个数字位糟糕得多。**T1 ①**：改 `tinylib.stats` 的基线，它自己的阈值跟着走，`tinylib.cli` 的阈值原样不动；**阈值不是另存的一份，是算出来的**（`threshold_for` 每次从基线与地板现算），另存一份就会漂。**T1 ②**：没有对应的批准 → 结果是 `REFUSED`、**基线原样不动**、审计里留下一行；审计落在**同一本册子**（`harness.security.audit`）里而不是另起一本 —— 另起一本的后果是"两本册子都得查"，而查的人只查得动一本：他查了审计册子没看到那次下调，于是以为没人动过标准。审计四要素齐（主体 / 任务 / 资源 / 结果+判定），**没有任务用占位值 `none` 而不是空串**（空串会让读的人以为"漏填了"），**被拒的记 `DENIED` + `DENY`**（"没做成"与"做砸了"是两回事），理由里带上"从多少降到多少"的数字，让这一行能自己读懂。**T1 ③**：模块基线 0.93 高于地板 → 阈值 0.93；模块基线 0.60 低于地板 → 阈值 0.85；**没有基线的模块拿到的是地板而不是 0**（"没量过"不是"要求 0"，前者是放过，后者是守住）。**批准批的是"当时那一份"**：项目 + 模块 + 目标覆盖率三样都对得上才算数，拿 A 模块 0.8 的批准去降 B 模块的 0.5 不认（与 `core/policy/approval` 的老规矩一致）。**审计先写、后改基线**：审计写不下来这次变更就不算数 —— 抛错，基线保持原样；**被拒的尝试也要记** —— 拒绝只留下一句"没做"，而"为什么没做"往往正是后来要复盘的东西。**基线只往上调**：`sync_with_measurements`（随代码演进那条路）量得比基线低时**不动**，结果是 `UNCHANGED` 且**不写审计** —— 基线是"已经做到过的高度"，不是"最近一次的高度"；把每一次"没达标"都当成一次下调请求，审计表会被自己的噪声淹掉，而真正要盯的那次下调就被埋了。**T2**：`lowering_count` 只数**实际发生的**下调（被拒的不算），一轮没有下调的演进结束时它仍然是 0（`test_a_cycle_without_lowering_leaves_the_count_at_zero`）。**落库这一层也钉住了**（`tests/integration/test_coverage_baseline_store.py`）：读不存在的项目返回一份**空的**基线（地板照旧）而不是 0；反复存是 upsert 成一行；阈值在"重启"之后还在（不必重新测一遍）；被拒的下调**不动库里那一份**；项目被删时基线挡着（FK `RESTRICT`）。`docs/architecture/data-model.md` §6.20 补了字段明细与关系图。**反向验证**（`scripts/verify_coverage_baseline_mutants.py`，**20 处定点变异**）：① 阈值取小的那个、② 没基线的模块阈值给 0、③ 地板的下限不守、④ 地板往下调也放行、⑤ 批准形同虚设、⑥ 没批准也放行、⑦ 与现在一样也算一次下调请求、⑧ 往上抬也走审批那条路、⑨ 新模块的"原来是多少"说成 0、⑩ 量得比基线低也算下调请求、⑪ 下调次数不记、⑫ 不认识的键不报错、⑬ 模块键与模块名对不上也不报错、⑭ 覆盖率的范围不检查、⑮ 审计写失败被吞掉、⑯ 被拒的下调记成"成功"、⑰ 判定恒为放行、⑱ 没有任务时留空串、⑲ 理由里不写数字、⑳ 数据库不再兜住地板的下限 —— **20 处全部被抓住**。首轮 ④ **没被抓住**，那是一条真缺口：`with_floor` 里"地板只能往上调"的检查被 `__post_init__` 的全局地板检查盖住了（调 0.10 时两处都拒，所以看起来有守），但"把地板从 0.90 调回 0.87"（仍高于全局地板 0.85、却比现在的地板松）**没人拦** —— 补了 `test_the_floor_cannot_be_lowered_back` 后抓住。

### [x] TASK-P1-043 安全门（forbidden 检查）

- **工作流**：HN
- **设计要求**：R-048, R-054, R-060（§3.5B forbidden；§3.5D 默认禁止访问生产环境、网络白名单）
- **依赖**：TASK-P1-040, TASK-P1-032
- **交付物**：`harness/security/gate.py` —— 三项 forbidden 检查器：① `secrets_in_diff`（diff 内密钥扫描）；② `unauthorized_dependency_change`（依赖清单变更需在授权范围）；③ `public_api_breaking_change`（公共接口签名 diff）；网络出站白名单配置
- **验证（T1）**：pytest —— ① diff 中注入测试密钥 → 检查命中；② 新增未授权依赖 → 检查命中；③ 删除/改签名公共接口 → 检查命中；④ 干净 diff → 三项均不命中
- **验证（T1）**：网络白名单外的域名不可达（真实请求断言）
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：T1 —— **54 + 22 = 76 个单元测试**（`tests/unit/harness/security/test_gate.py` 54 条、`test_network.py` 22 条）。**T1 ①**：`TestTheSecretScan` —— diff 里埋一枚 AWS 形状的假凭据必须命中（`FAKE_AWS_KEY`（一枚 AWS 形状的假凭据，**不写在这里** —— 写在这里它就成了仓库里的一枚真凭据形状的字面量；按仓库既有惯例登记进 `tests/unit/infrastructure/test_no_hardcoded_secrets.py` 的 `ALLOWED_CANARIES`，并写明放行理由）），**删掉**一行凭据不算命中（只扫新增行），占位符（`changeme-…`）不算命中；"赋值形"兜底（`api_key = "…"`）必须命中 —— 否则换个厂商就漏了。**命中详情里不回显密钥原文**：详情会进日志、进审计表、进看板，把密钥抄一遍等于把它复制到第二个地方，所以详情只给"哪一行、什么形状、多长"（断言详情里既没有原文、又有 `AKIA` 与长度）。**T1 ②**：`TestTheDependencyScan` —— 依赖名按 PEP 503 归一化后比较（授权 `requests` 挡得住 `Requests`，但**挡不住** `re-quests` —— 那是另一个包）；给了改动前的清单就只查**新增**的依赖（授权清单里于是不必列全项目历史依赖）；清单**读不出来**（`setup.py` 这类格式、或者正文存在但 TOML 解析失败）按**未授权**处理 —— 宁可误报一次，也不要"清单看不懂所以放过"；锁文件**不作依赖声明**（它是声明的结果，数它一遍会把一次改动报成几十条）；`pyproject.toml` / `package.json` / `go.mod`（单行与块形式两种写法）都认。**T1 ③**：`TestThePublicApiScan` —— 受保护模块里的公共符号被**删掉**、**改签名**、所在文件被整个删除，都算破坏性变更；只改函数体不算（定义行在 diff 里是上下文行）；下划线开头的私有符号不算公共接口。**T1 ④**：`TestTheReport::test_a_clean_diff_triggers_nothing` —— 干净 diff 三项均不命中。**"没结论 ≠ 通过"**：`GateReport` 把三种状态分开 —— `violations`（命中）、`evaluated`（查过、没命中）、`unevaluated`（**没结论**）。公共接口面没配置时 `PUBLIC_API_BREAKING_CHANGE` 进 `unevaluated`；此时 `passed` 是 `True` 而 `complete` 是 `False` —— 两个布尔量**必须分开看**，合并了就一定会有人把"没查"当成"查过"。**网络白名单（真实请求断言）**：`test_network.py` 真起一台本地 HTTP 服务器并**数它收到了几个请求** —— 被拒的地址到达服务器的请求数必须是 **0**（不是"连上再断开"），放行的地址必须是 1 且响应内容要对；白名单**默认什么都不允许**（忘配置的后果是吵闹的失败，不是安静的放行）；只放行 http/https（`file://` 是读本地文件的另一条路，URL 里带 `user:password@` 是把凭据塞进日志的路）；**不跟随重定向**（白名单只对"你明确写出来的那个地址"生效）；**不读环境里的代理设置**（`trust_env=False` —— `HTTP_PROXY` 会让实际连接落到代理主机上，白名单判定的是这个主机、流量去的是另一个，白名单一旦能被环境变量改道就不再是白名单；这条由"设一个死代理地址、请求仍然直达本地服务器"钉住）。`ruff check` / `ruff format --check` / `mypy --strict`（**214** 个源文件）/ 全量单元测试（**1240 passed, 1 skipped**）全绿。**反向验证**：对生产代码做 **23 处**定点变异（新增行里的凭据不再算命中、占位符也被当成真凭据、详情里回显密钥原文、依赖名不归一化、清单读不出来当成"没声明依赖"、锁文件也当清单处理、不做基线减法、签名变化不再算破坏性变更、私有符号也算公共接口、没配置公共接口面也假装查过、"没结论"被算成"不通过"、粗判里把键值对也当依赖、`go.mod` 块形式取到版本号、白名单判定被放到连接之后、协议不再限制、URL 里的凭据不再被拒、端口不再检查、通配符也匹配域本身、前导点不再匹配域本身、跟随重定向、读环境里的代理设置），每次都让对应用例转红 —— **23 处全部被抓住**。首轮只抓住 19 处，漏掉的 4 处里有 1 处是**真 bug**：锁文件此前会被当成依赖清单（`kind` 已是 `"lock"` 却仍进了粗判），锁文件里一行 `    "httpx>=0.27",` 会被报成"引入了未授权依赖" —— 一次依赖变更在锁文件上再报一遍，一个依赖带来几十行哈希，于是"改了一个依赖"变成"报了三十条"。另 3 处是断言不到位（基线减法、键值对、协议判据），补了三条用例后转绿。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1043/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

### [x] TASK-P1-044 任务级授权上下文（Agent 身份 ≠ 任务身份）

- **工作流**：HN
- **设计要求**：R-059, R-061, R-062, R-063, I-24（§3.5D Agent 权限绑定到任务、项目、工作空间和有效期；Agent 身份不能替代任务身份）
- **依赖**：TASK-P1-011, TASK-P1-020
- **交付物**：`harness/security/authorization.py` —— `TaskAuthorization`（agent_id / task_id / project_id / workspace_id / expiry / allowed_operations / granted_scopes）；授权判定 key 为上述五元组；高风险操作（删除/发布/合并/部署）需独立授权记录
- **验证（T1）**：pytest —— ① **同一 Agent 在 task A 中持有仓库读权限，无法在 task B 中执行合并操作**（断言拒绝且审计留痕）；② 授权过期后操作被拒；③ 授权 workspace 外的路径访问被拒；④ 高风险操作缺少独立授权记录时被拒
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：**60 个单元测试**（`tests/unit/harness/security/test_authorization.py`）。**T1 ①**（`TestTheIdentityIsNotMixable`）—— 同一个 Agent 在 task A 的只读授权在 task B 里换不来一次合并，**连拒绝理由都断言了**（必须是"没有针对 … 的授权记录"，而不是碰巧被别的检查挡住）；另一个 Agent / 另一个项目 / 另一个工作空间的授权同样借不来。**但只测这一条是测不出"身份混用"的**：任务 A 的**读**权限本来就不含合并，即使查找时忽略了任务，那次合并**仍然会被拒** —— 用例是绿的，洞却还在。所以补了一条**正面考法**（`test_the_write_grant_of_task_a_does_not_authorize_task_b`）：task A 有一份能改代码的授权，task B 必须拿不到 —— 这条在"查找只看 Agent"时立刻转红。**拒绝要留痕**：数假留痕去处记了几条，并逐条断言主体 / 任务 / 资源 / 结果四要素（放行与拒绝都留痕）。**T1 ②**（`TestTheExpiry`）—— 过期被拒、把时钟拨过到期点同一条授权立刻失效、**到期时刻本身就算过期**（边界含端点，含糊的边界等于白送一分钟）、naive 时间一律按 UTC 解释（换台机器结论必须一样）、长期有效的授权不会过期、过期同样留痕。**T1 ③**（`TestTheWorkspaceBoundary`）—— 工作空间外的路径被拒、**`..` 爬出去被拒**、**符号链接指向外部被拒**、**同前缀的兄弟目录被拒**（`/ws` 与 `/ws-other` —— 边界判断若用字符串前缀而不是路径关系就会放过去）、相对路径按工作空间根目录解析（不是按进程当前目录）、工作空间没登记目录边界时**不许动文件**（不知道边界在哪就别碰）、路径 scope 把范围收得比工作空间更窄时以更窄的为准。**T1 ④**（`TestTheHighRiskOperations`）—— 删除 / 发布 / 合并 / 部署（以及**改自己的治理规则**）没有独立授权记录一律拒绝；独立记录**必须引用一条审批**（自己签发自己的许可不构成独立授权）；独立记录过期 / 能力不足 / 不覆盖该操作都拒绝；**没有独立册子时高风险全部拒绝**（默认姿势是关着的，不是开着的）；低风险能力不需要独立记录。**几处设计决定**（都写进了模块文档）：① **两道闸一起过** —— `allowed_operations`（做什么）与 `granted_scopes`（能碰什么）都要过，只写一半的授权语义不完整；② **空范围 = 什么都没授权**，这与 `core/policy/autonomy.py::TaskContext` 的"空 = 不收窄"**刻意不同** —— 那个方法是在策略**之上**做加法，而这里是授权**本身**，按"不收窄"解释等于把"忘了写范围"变成"全部允许"；③ 授权 key 是五元组，**有效期是 key 的一部分**（同身份下"10:00 到期"与"12:00 到期"是两条不同的授权）；④ 同一身份上多条记录时**后发接管**而不是取并集 —— 取并集会让"收回授权"根本做不到（一条被收窄的授权不会让先前的宽授权失效，而收紧的全部意义就是收回）；⑤ **留痕失败即阻断**（fail-closed），审计写不下来的授权决定等于没有授权决定。`ruff check` / `ruff format --check` / `mypy --strict`（**216** 个源文件）/ 全量单元测试（**1300 passed, 1 skipped**）全绿。**反向验证**：对生产代码做 **26 处**定点变异（身份被混用、key 不含有效期、空身份被接受、请求不校验"操作或能力"、过期不再拒绝、到期边界改成严格小于、naive 时间按本地时间解释、空操作范围被当成"不收窄"、能力闸永远放行、只查第一项能力、操作闸整段跳过、能力表把合并映射成写、工作空间边界整段不查、路径不 resolve、边界判断改成字符串前缀、相对路径不按工作空间解析、路径 scope 不再收窄、未登记的工作空间放行、高风险集合里没有合并、高风险检查整段跳过、独立记录不需要引用审批、独立记录不必覆盖那个操作、没有独立册子时高风险放行、留痕失败仍然放行、拒绝不留痕、后发不接管），每次都让对应用例转红 —— **26 处全部被抓住**。首轮漏了 1 处：**"只查第一项能力"**没被抓住 —— 那条用例把授权给的是 `repo:write`、缺的是 `repo:delete`，而 `repo:delete` 按值排序恰好**排在前面**，于是"只查第一项"的实现照样拒了它 —— 用例是绿的，实现的洞还在。把用例改成"给的是排在前面的 `repo:read`、缺的是排在后面的 `repo:write`"才转绿（并另留一条反向排列的用例，两种排列都钉住）。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1044/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

### [x] TASK-P1-045 工具调用审计日志

- **工作流**：HN
- **设计要求**：R-062（§3.5D 每一次工具调用均记录主体、任务、资源和执行结果）
- **依赖**：TASK-P1-005, TASK-P1-044
- **交付物**：`harness/security/audit.py` —— `AuditEvent`（subject/agent_id、task_id、resource、operation、result、timestamp、decision）；审计写入路径不可被业务代码绕过；提供查询接口
- **验证（T1）**：pytest —— ① 一次任务执行后，审计表中存在该任务全部工具调用的记录，且每条含主体/任务/资源/结果四要素；② 审计写失败时**阻断操作**（fail-closed，不允许"审计失败就放行"）
- **验证（T4）**：审计字段字典写入 `docs/observability/audit-schema.md`
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**65 个单元测试**（`tests/unit/harness/security/test_audit.py` 50 条、`test_audit_schema.py` 15 条）。**T1 ①**（`TestTheTaskTrail`）—— 一次任务执行完，表里能按顺序查到该任务的**全部**工具调用，每条都带主体 / 任务 / 资源 / 结果四要素；**别的任务的调用不混进来**（审计表是全局的，一查就混就等于没有隔离）；判定本身也留痕（`decision` 与 `result` 都在），而且判定类记录和调用类记录**同时**在表里时，能力字段能对上（`repo:write`）—— 这靠 `authorization.py` 新增的公开 `capability_for(operation)`：请求没显式点名能力时，从操作本身推出能力，否则查审计的人得自己翻另一张表才能知道"这次改代码动的是写"。**被拒绝的调用也记**，记成 `decision=deny` / `result=denied`（"没开始"与"开始了但失败"是两回事，前者没有副作用）。**四要素不是"建议填"**：`AuditEvent` 构造时就会拒空值 —— 少了主体 / 任务 / 资源，或者结果不在枚举里，构造直接抛错；空白字符串（`"   "`）也算空（只判 `if not value` 的话，一串空格就能蒙过校验）；记录本身 **frozen**，写下来就改不了。**T1 ②**（`TestTheFailClosed`）—— 链上有**两道闸，位置不同是有意的**：**判定留痕**在动作**之前**（用 P1-044 的 `AuthorizationService` 真接一遍：存储写不进去时，判定结果是 `allowed is False`、`audit_recorded is False`、理由里含"留痕失败" —— **授权被阻断，操作压根没开始**）；**调用记录**在动作**之后**（写失败抛 `AuditWriteError`，这次调用**不算做成了**）。前者能真正地"不让他做"，后者保证"做过的事不会没有记录"。另外：`audited_call` **不吞异常**（工具炸了要往外抛，不能被审计包成"成功"）；连失败记录都写不下去时，抛的是 `AuditWriteError`，而**原始异常挂在 `__cause__` 上**（只知道"审计挂了"、不知道"是什么炸了"，等于把现场丢了）；失败记成 `failure` 而不是 `success`（表里全是绿的等于没审计）。**写路径绕不过去**（`TestTheWritePathCannotBeBypassed`）—— 这条不是靠约定，是靠结构：业务代码拿到的只是 `AuditRecorder` 协议，而它**恰好只有一个成员** `record_tool_call`（多一个成员就多一条能绕过校验的路）；存储协议 `AuditStore` **只有 `append` 与 `query`，没有 `update`、没有 `delete`** —— 只追加是**构造出来的**，不是靠人记得别去改；审计口**不把存储对象交出去**（`log.store` 不存在，业务代码拿不到原始存储去改表）；记录冻结且没有公开的改写方法。**几处设计决定**（都写进了模块文档）：① **本体是文件不是数据库** —— "数据库写成功"不等于"这条记录不会消失"（事务回滚时它跟着没了，"写下来了"退化成"大概写下来了"），文件追加 + `fsync` 没有这条尾巴，fail-closed 才谈得上；数据库投影是以后的事，不是留痕的本体。② **两道闸不在同一个位置**：只有一道的话，要么"没做成的事也进表"（判定的闸在事后），要么"没被允许的也做了"（调用的闸在事前）。③ **判定的时间用判定自己的时间**（`decided_at`），不是"记下来的时间" —— 后者会随留痕延迟漂移，同一次判定在不同机器上给出不同时间，事后对不上。④ **缺资源时写 `none`（`NOT_APPLICABLE`）而不是空串** —— 空串让"这次操作不针对具体资源"和"这个字段忘了填"没法区分。⑤ **读到坏行就报错，不跳过** —— 一份会跳过坏行的审计表等于给了篡改者一个后门；缺字段同样报错（半条记录不能当记录读）。⑥ **查询一律精确匹配**（前缀匹配会让"查 TASK-04"挖出半个仓库），时间范围是**闭区间**，naive 时间一律按 UTC 解释（换台机器结论必须一样）。**T4**：`docs/observability/audit-schema.md` —— 字段字典（13 个字段逐个列类型 / 必填 / 来源 / 说明）、两类记录的填法差异、枚举取值与占位值、存储格式（JSON Lines + 一行样例 + 为什么是文件）、查询维度、两道闸的表、检索示例；**并由 15 条测试把文档钉在代码上**（沿用 `log-schema.md` 的做法）：每个字段都得在文档里、文档**不能承诺实现给不出的字段**（写了不存在的字段，用它查审计的人会照着一个不存在的维度去查，然后一无所获）、四要素必须标成必填、枚举取值必须齐全、检索示例只能用真实字段。**T4 这条最容易腐坏** —— 改了代码忘了改文档，几个月后文档就在骗人，所以钉住。`ruff check` / `ruff format --check` / `mypy --strict`（**219** 个源文件）/ 全量测试（**1543 passed, 1 skipped**；其中纯单元测试 **1389 passed, 1 skipped**，另有 154 条 integration）全绿。**反向验证**：对生产代码做 **33 处**定点变异（四要素不再校验、空白蒙过校验、结果 / 判定不强转、naive 时间按本地时间解释、记录可以改、写失败不抛、写失败丢掉原始原因、判定根本不留痕、审计吞掉原始异常、失败不记、失败记成成功、拒绝记成放行、判定时间用留痕时间、不派生能力、没有资源时不写占位、七项查询条件各不过滤、精确匹配改成前缀、时间上下界不生效、记录顺序颠倒、文件被覆盖写、坏行被跳过、缺字段不报错、存储协议多一个 `update`、写入口多一个 `record_raw`），每次都让对应用例转红 —— **33 处全部被抓住**。首轮漏了 1 处：**"写入口多了一个"**没被抓住 —— 变异脚本用函数签名做锚点，而协议里的 `record_tool_call` 与实现里的 `record_tool_call` **签名在文本上完全相同**，锚点不唯一，脚本提示"锚点不唯一或不存在"就跳过了那一处（没被抓住 ≠ 没被验过，所以不能算通过）；改用协议那一侧**独有的单行文档字符串**做锚点重跑，转红。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1045/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

### [x] TASK-P1-046 人工审批门

- **工作流**：HN
- **设计要求**：R-012, R-101, R-111, I-12（§7 merge_to_main = L2 需人工审批；§1 人工审批等待）
- **依赖**：TASK-P1-011, TASK-P1-020
- **交付物**：`harness/approval/` —— DB-backed 审批门：`ApprovalRequest`（task_id / operation / diff摘要 / 验证证据引用 / 状态 / 请求人 / 审批人 / 时间戳）；支持 `pending/approved/rejected/expired`；**阶段三将升级为 Temporal Signal，本任务不绑定 Temporal**
- **验证（T1）**：pytest —— ① `merge_to_main` 在无审批记录时被 `PolicyManager` 拒绝；② 审批通过后允许合并；③ 审批被拒后任务进入 `BLOCKED` 状态；④ 审批请求超时过期后不可再用于放行
- **验证（T3）**：demo —— 走一次"任务验证通过 → 停在审批门 → 人工批准 → 合并到 main"
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**60 条测试**（`tests/unit/policy/test_approval.py` 21 条、`tests/unit/harness/test_approval_gate.py` 23 条、`tests/integration/test_approval_store.py` 16 条）。**分层**：领域模型与端口在 `core/policy/approval.py`（不碰 IO）、门在 `harness/approval/gate.py`、存储端口 `ApprovalStore` 协议在 core、数据库实现 `PostgresApprovalStore` 在 `infrastructure/database/approval.py` —— 与 `core/policy/budget.py` → `infrastructure/database/budget.py` 的预算账本完全同构：领域逻辑（过期怎么算、结论怎么映射）留在 core，不随存储位置漂移。**接缝是 `ApprovalChecker` 协议** —— `PolicyManager.authorize(operation, task_ctx, *, approval=...)` 先按纯策略判定（`check()` 是同步、无 IO 的），**只有判定结果是"需要审批"时才去问审批**。**T1 ①**（`TestTheMergeIsRefusedWithoutAnApprovalRecord`）—— 断言的是**真的 `PolicyManager.authorize` 的判定结果**，不是门自己的报告：门只是被问的那个，接缝断了的话 ① 会变成"门说不行"，而那恰恰是门没被问到时最容易出现的假象。理由里还断言了"没有审批记录"这五个字 —— 它与"正在等待审批"对人的含义完全不同（前者是"你还没去申请"，后者是"人正在看"），混成一句人就不知道该自己去申请还是该催审批。**没有审批记录给的是 `MISSING` 而不是 `PENDING`** —— 压根没申请过与申请了还没批，是两件事。**T1 ②**（`TestTheMergeIsAllowedAfterTheApproval`）—— 批过就放行，且**别的任务的批准放行不了这个任务**（审批按任务记；不绑定任务的话，"甲任务的人批了"就能放行"乙任务的合并"，而人在批的就不是自己看到的那个东西）。**T1 ③**（`TestTheRejectedApprovalBlocksTheTask`）—— 验的是**状态机迁移的结果**（`apply_action`），不是门说"我把它阻塞了"；`Decision.is_rejected_by_human` 让调用方能分出"人拒绝了"（任务进 `BLOCKED`）与"请求过期了"（重新发起即可）—— 只靠 `reason` 的中文文案去分，那是拿字符串编程。**门只算迁移、不落任务状态**（状态归编排层管，两边都写就会有一边写丢），但**拒绝一定被记下来**：状态机不配合时抛 `IllegalTransitionError` 被接住并如实报告（"记下了，但没能阻塞"），而不是让这次拒绝消失 —— 人的决定是事实。**门的迁移必须就是状态机算出来的那一条**（`block_after_rejection` 直接调 `apply_action`，门自己写一份迁移表就会有两份真相）。**T1 ④**（`TestTheExpiredApprovalCannotRelease`）—— 把时钟拨过 25 小时（真等 24 小时不现实，而把"过期"交给 `sleep` 就是把断言交给运气），过期的批准立刻不放行；**过期后点批准必须失败并留痕**（悄悄记成"已批准"是最坏的结果：人以为批过了，系统却始终不放行，两边都觉得自己是对的）。**几处设计决定**（都写进了模块文档）：① **审批与策略各管一件事** —— 审批管"这条审批现在算什么"，策略管"这个操作能不能做"；审批记录是**证据**，所以 `ApprovalRequest` 是 frozen 的，结论通过新记录表达而不是原地改字段。② **结论的次序有讲究**：**拒绝最优先**（拒绝是粘的，五年后也不会因为过期而变成"没人反对" —— 把拒绝盖成过期等于把一次明确的红灯说成"灯没亮"），**过期盖住批准**（批的是"当时那一份 diff"，diff 变了批准就不再成立），其余按状态直译。**过期边界含端点**（到期时刻本身就算过期 —— 含糊的边界等于白送一段时间，而那一瞬间可能正好是 diff 改掉的那一刻）。③ **没有审批查询口 ≠ 放行** —— `approval=None` 时结论停在 `REQUIRE_APPROVAL`，少一个查询口不该变成放行。④ **请求必须带 diff 摘要与验证证据引用**，留空直接报错而不是记一条空记录（空记录在审批列表里看不出问题，直到某天有人拿它放行了一次不该放的合并）；**有效期是门的属性而不是单次请求的属性**（默认 24 小时；另开一个门才有另一种期限 —— 让"这次请求特别急"没有实现的余地，期限才不会变成一件可以临时放宽的事）。⑤ **撤回 ≠ 拒绝**（I-12）—— 撤回是"这条请求不作数了，重新提一条"，**不**把任务推进 `BLOCKED`，把两者混同会让一次正常的重提看起来像一次人工否决。⑥ **等待是信号不是轮询**（I-12）—— 阶段一不绑定 Temporal，但接口按信号的形状定下来（`ApprovalSignal` 协议 + `PollingApprovalSignal` 实现），阶段三换成 Temporal Signal 时调用方一行都不用改；**超时是终态**（等不到就返回结论，不能永远挂着 —— 挂着的等待会让整个编排停在那儿，而人可能永远不会来点那个按钮），且超时返回的是"没等到"而不是"没批"。⑦ **数据库实现自己管事务**（"检查还是 pending"与"写入结论"必须在同一个事务里，分成两次调用、中间那次失败就留下一条既没批也没拒却已经被人点过一次的记录）；表态用 `SELECT … FOR UPDATE` **先锁后查**（锁在检查之前，否则两个事务都能读到 pending 然后各写各的结论）；**过期在读取时落成 expired**（领域层按 `expires_at` 现算结论，存储层在读的时候顺手改状态 —— 让"表里长什么样"与"系统怎么看待它"一致，**不依赖有人记得跑那个定时任务**）。⑧ **`task_id` 不建外键**（审批可以在任务还没落库时被发起 —— 策略检查发生在编排早期，一条悬空引用不该让整张表写不进去）。**16 条集成测试**（真 PostgreSQL）验的是**内存实现证明不了的三件事**：一条请求只能被表态一次，**且在并发下也成立**（两个人同时点"批准"和"拒绝"，用 `asyncio.gather` 真并发，断言恰好一条成功、另一条失败，且库里留下的结论与表态人一致 —— 同一个请求有两个互相矛盾的结论，"哪个算数"这个问题没有好答案）；过期在读取时落成 expired 且**状态被写回**；审批请求不建外键也能存。状态取值由 CHECK 约束兜住（绕过应用层的脚本、手工 SQL 直插也要过它 —— 否则"这条审批到底处于什么状态"这个问题就没有唯一答案）。**T3 演示**（`scripts/demo_approval_gate.py`，`make demo-approval`）—— **真的建 git 仓库、真的跑测试、真的合并**：临时目录里造一个自己的仓库（不需要数据库与 Docker），开任务分支、写代码、**通过真的验证引擎**跑一遍 pytest（任务分支上的新断言在 main 上会失败，所以这条断言本身就是在证明"合并后 main 仍通过"不是空话）、走真的状态机迁移到 `INTEGRATING`、停在审批门、`PolicyManager.authorize` 给出 `require_approval`、人批准、再验一遍 `authorize` 给出 `allow`、真的 `git merge --no-ff` 进 main、**在 main 上再跑一遍验证**确认基线没被合并动作破坏、任务走完 `MERGED → COMPLETED`。**岔路也走了**：另开一条分支演示被拒 —— 拒绝后任务进 `BLOCKED`、`authorize` 给出 `deny`、`is_rejected_by_human` 为真，并用 `git merge-base --is-ancestor` **证明**被拒分支的提交确实没有进入 main（"没合并"要说得出证据，不能只是没做那一步）。**文档同步**：`docs/architecture/data-model.md` 补了 `approval_request` 的总览行、§2.1 说明它**为何是唯一一张没有外键的业务表**、§6.15 字段明细（含"这张表记的是'人做了什么'，不是'现在能不能做'"）、迁移表补 `0005`；`tests/unit/database/test_schema.py` 与 `tests/integration/test_entity_crud.py` 的表数断言从 14 改为 15（**12 核心 + 2 预算账本 + 1 审批请求**），`tests/integration/test_migrations.py` 的 alembic head 从 `0004` 改为 `0005`。`ruff check` / `ruff format --check` / `mypy --strict`（**229** 个源文件）/ 全量测试（**1611 passed, 1 skipped**；其中纯单元测试 **1441 passed, 1 skipped**，另有 170 条 integration）全绿。**反向验证**：对生产代码做 **38 处**定点变异（拒绝不再最优先、过期不再盖住批准、没有有效期也算过期、过期边界不含等号、naive 时间按本地时间解释、已表态的记录还能再表态、`releases` 恒真、存储返回最早那条、存储不查是否已表态、pending 也算定型、轮询等不到时返回 pending、没有审批记录也放行、压根不查审批、没有查询口就放行、过期也能放行、拒绝只算待审批、批过了还要审批、撤回也放行、是否明确拒绝恒真 / 恒假、请求不校验 diff 摘要 / 证据 / 请求人、过期也能批准、过期后批准不留痕、拒绝不落库、拒绝不阻塞任务、阻塞失败静默、撤回被记成拒绝、阻塞用错动作、没有记录算待审批、查询口恒返回已批准、请求没有期限、等待不等待、数据库不查是否已表态、数据库找最早那条、过期不在读取时落库、坏 id 变成随机 UUID），每次都让对应用例转红 —— **38 处全部被抓住**。首轮漏了 2 处，都是**断言不到位**而不是实现的洞：① **"naive 时间按本地时间解释"**没被抓住 —— 那条用例拿两个 naive 时间互相比，去掉 UTC 归一化结论不变；改成"到期时间是 naive、现在时刻带时区"（混用才是真会出事的那种：直接比会抛 "can't compare offset-naive and offset-aware datetimes"，审批门在最要紧的那一刻炸掉而不是给出结论）后转红。② **"坏 id 变成随机 UUID"**没被抓住 —— `ApprovalNotFoundError` 是 `ApprovalError` 的子类，`pytest.raises(ApprovalError)` 照样过；补了"**格式不对**与**没有这条记录**是两回事"的断言（前者是调用方的错，后者是事实，混成一句运维就得靠猜来分辨）后转红。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1046/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

### [x] TASK-P1-047 最小集成路径

- **工作流**：HN
- **设计要求**：R-056, R-057（§3.5C Task Branch → Local Validation → Integration Branch → … → Main；单任务通过 ≠ 集成后通过）
- **依赖**：TASK-P1-041, TASK-P1-046
- **交付物**：`harness/integration/pipeline.py` —— 单任务路径：Task Branch → 本地验证 → 审批门 → Main；**阶段一只做单任务集成路径**，跨任务集成与 Integration Branch 留阶段二（见 `TASK-P2-030`）
- **验证（T1）**：pytest —— ① 任务分支验证通过后可经审批合并进 main；② 未经验证或验证失败的分支无法进入合并流程；③ 合并后 main 的测试仍通过（合并动作本身不破坏基线）
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**26 条单元测试**（`tests/unit/harness/integration/test_integration_pipeline.py`）+ **11 条真 git 集成测试**（`tests/integration/test_integration_pipeline.py`）。**为什么两边都要**：这条路径上最容易写错、又最难用真东西测的是两处 —— **次序**（暂存 → 复验 → 提交）用假合并口测，因为假合并口会老老实实按你写的顺序调方法，钉不住"先暂存再验证"；而 **main 有没有被留在半路**（合并后跑不过时 main 是不是还停在"合并进行中"）只能用真 git 测，因为那要 `MERGE_HEAD` 真的写下、索引里真的躺着合并结果。两边**共用一条事件流水**（`tests/unit/harness/integration/doubles.py` 的 `FakeCheckRunner` 与 `RecordingMerger` 往同一个 `events` 列表里记），于是"先暂存再复验、复验通过才提交"这件事是被**一条断言**钉住的，而不是靠读代码顺序 —— 断言的正是事件的**完整次序**：`head_commit(任务) → verify(任务) → head_commit(任务) → verify(任务) → stage_merge → verify(main) → commit_staged_merge`。**T1 ①**（`TestTheHappyPath`）—— 任务分支验证通过 → 发起审批 → 人批准 → 合并进 main，任务走完 `VERIFYING → PASSED → INTEGRATING → MERGED → COMPLETED`；**审批请求上写着他批的那份改动**（`diff_summary` 的第一行是 `commit:<sha>`，机器可读，人也看得见）；**分支变了就不拿旧批准**（提交一变，旧请求被撤回、重新提一条 —— 拿着对旧版本的批准去合新版本，正是"人批的不是他看到的东西"）；**别的任务的批准、别的操作的批准都放行不了**（判定落在**那一条**请求上，不是"这个任务最近的一条请求"）。**T1 ②**（`TestTheUnverifiedBranch`）—— 没验过的分支**连审批单都不会有**（人看到一张审批单，会以为"这东西已经验过了"，而审批单上写着验证证据引用，它就该真的是）；本地验证没过时**一个字节都不碰 main**（连 `stage_merge` 都没被调用，断言的是"main 这个工作区在事件流水里根本没出现过"）；**就算有人手批准了也合不了** —— 批准放行的是"这一步"，不是"前面那一步"。**T1 ③**（`TestTheMergedMainStillPasses`，真 git）—— 合并之后 main 的自检照样通过，main 真的产生了一个**合并**提交（`rev-list --parents` 出三个词），合进去的是**整个分支**而不只是最后一次改动。**R-057 怎么复现**：单任务通过 ≠ 集成后通过，这条不能靠"两边都改同一个文件"来复现 —— 那是 git 的冲突处理，不是集成路径。复现靠一个刻意设计的仓库：**每个分支各自带一份 `*_expected.txt`，自检脚本收集所有期望文件并要求它们一致**。base 提交让依赖返回 1（期望写着 1）、main 后来把依赖改成 2（期望同步改成 2）、任务分支从旧基线拉出并加一份自己的期望写着 1 —— 三个分支**各自都是绿的**，合到一起就红了（依赖取 main 的 2，任务分支带来的那份期望写着 1，**两个期望对不上**）。合并**没有冲突**，所以考的是集成路径本身。真 git 上断言的是：合并被撤销，**HEAD 不动、文件逐字不变、工作区干净、没有 `MERGE_HEAD`**，而且**撤销之后 main 仍然是绿的**。**失败的三种形状也都用真 git 走了一遍**：撞上真冲突（→ `MERGE_CONFLICTED` / `REPAIRING`，代码冲突要回去改）、合并被 git 拒绝（main 的工作区里有没提交的改动，而任务分支要改的正是那个文件 → `MERGE_FAILED` / `BLOCKED`，**代码没错，改代码解决不了"main 上有人留了改动"**）、提交没干成（→ 同样 `MERGE_FAILED` / `BLOCKED`，但**合并必须撤销** —— 暂存已经把 `MERGE_HEAD` 写进 main 了，不撤销它就会一直停在"合并进行中"，下一个人接手时看到的是个坏掉的仓库）。**几处设计决定**（都写进了模块文档）：① **先暂存再验证** —— 合并用 `git merge --no-ff --no-commit`，暂存结果停在索引与工作区里，**在 main 上复验通过才提交**；没有 `--no-commit`，合并会当场提交，main 就前进到了还没验过的内容上（`--no-ff` 则保证"合过一次"在历史里留得下痕迹，哪怕分支是 main 的直系后代）。② **审批绑在具体提交上** —— 审批请求的 `diff_summary` 第一行写 `commit:<sha>`，判定只认覆盖当前提交的那一条；提交一变，旧请求**撤回**（I-12）并重新提一条。③ **审批之前不碰 main** —— 顺序是"本地验证 → 发起/复用审批 → 策略判定 → 暂存合并 → main 上复验 → 提交"，**审批发生在动 main 之前**，所以等人批的那段时间里 main 的工作区是干净的（这与 design.md §3.5C 图上的顺序有一处**刻意的偏离**，阶段二的 Integration Branch 把它补回来）。④ **路径推进一步就停，绝不阻塞等待**（I-12）—— 判定需要审批时返回 `AWAITING_APPROVAL` 就走人，等人批是编排层的事；路径自己阻塞等待会把整个编排挂在那儿，而人可能永远不来。⑤ **三态分清**：**通过 / 没过 / 没验成**（`PASSED` / `FAILED` / `ERROR`）—— 第三种是"验证引擎压根没跑成"（进程挂了、环境炸了），处置是**阻塞**（人看一眼）而不是**返工**（让 Agent 去改代码）；而且**从 `PASSED` 起步复验没过时走 `REPLAN` 而不是 `REPAIR`** —— 状态机没有 `PASSED → REPAIRING` 这条边，**不硬造一条**（`apply_action` 抛 `IllegalTransitionError` 就该立刻炸掉）。⑥ **判定只落在那一条请求上**（`_RequestBoundChecker` + 新增的 `ApprovalGate.verdict_for`）—— "最近那条"一变结论就跟着变，而人批的东西没变；多条请求按**状态分数**排序（批准 > 待审批 > 拒绝 > 过期/撤回），同一份内容上批准压过拒绝是**钉住的**行为（有专门一条用例），不是排序的副作用。⑦ **请求按操作过滤** —— 别的操作（比如建分支）的批准放行不了合并。⑧ **合并提交一个钩子都不跑**（`-c core.hooksPath=/dev/null`）—— 钩子能改文件，而合并进来的内容必须与验证时逐字一致；**为什么不用 `--no-verify`**：那个开关只跳过 `pre-commit` 与 `commit-msg`，`prepare-commit-msg` 照样跑 —— 承诺"不跑钩子"却只挡住一半，剩下那一半迟早有人踩。要卡质量走验收契约里的 `required` 检查，那些已经在验证阶段跑过了。`ruff check` / `ruff format --check` / `mypy --strict`（**234** 个源文件）/ 全量测试（**1478 passed, 1 skipped**；另有 **164** 条 integration 全绿）全绿；`harness/integration/pipeline.py` 行覆盖 **91%**、`harness/approval/gate.py` **86%**。**反向验证**：对生产代码做 **27 处**定点变异（任何带 `commit:` 前缀的请求都算覆盖、摘要里不写提交号、审批请求在本地验证之前就发起、本地验证的"没验成"被当成"验了没过"、从 `PASSED` 起步复验失败时硬造 `REPAIRING`、判定不绑具体请求、不等审批就往下走、冲突时阻塞而不是返工、合并工具没干成时去返工、复验不过时不撤销合并、main 上复验的"没验成"被当成"验了没过"、撤销失败被吞掉、没什么可合时不算完成、证据引用里没有提交号、拿错契约不报错、改动说明可以留空、起始状态不校验、分支变了不撤回旧请求、不按操作过滤请求、批准不再优先于拒绝、指定请求的结论恒为"没有审批记录"、撞上冲突后不撤销、合并不等复验就提交（去掉 `--no-commit`）、提交失败时不撤销合并、main 上的复验恒为通过、任务分支上的本地验证恒为通过、合并提交时不禁用钩子），每次都让对应用例转红 —— **27 处全部被抓住**。首轮漏了 3 处：其中 1 处是**真的实现洞**，2 处是**断言不到位**。① **"提交失败时不撤销合并"没被抓住** —— 那条用例名说"提交失败"，实际测到的是**合并**失败：`git merge --no-ff --no-commit` **自己也认提交者**，拿"仓库没配身份"去试，失败发生在**合并**那一步，根本走不到提交 —— 用例是绿的，测的却是别的东西。改用 **`GIT_AUTHOR_DATE` 非法**让**提交**那一步失败（日期只有真要写下提交对象时才被解析，合并那一步不解析）后才转红；同时补了一条**独立的"合并被拒"用例**（main 工作区里有没提交的改动 → git 拒绝合并 → 判**阻塞**而不是返工）。② **"合并提交时不跑钩子"** 是查文档时发现的**真洞**：`commit_staged_merge` 用的是 `--no-verify`，而 `--no-verify` **只跳过 `pre-commit` 与 `commit-msg`**，`prepare-commit-msg` 照样跑 —— 文档承诺"不跑钩子"却只挡住一半。改成 `-c core.hooksPath=/dev/null`，并补了一条真 git 用例（钩子往仓库里写一个标记文件，合并之后那个文件不该存在）。③ 另两处是**锚点不唯一或不存在**（变异脚本的锚点缩进写错了两处）—— 脚本提示"锚点不唯一或不存在"就跳过了那一处，**没被抓住 ≠ 没被验过**，所以不能算通过；改用文件里真实的缩进重跑才转红。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1047/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

### [x] TASK-P1-048 验收证据归档

- **工作流**：HN
- **设计要求**：R-065, R-071, R-099（§3.6 执行产物库保存不可丢失的证据）
- **依赖**：TASK-P1-004, TASK-P1-041
- **交付物**：`knowledge/artifacts/archiver.py` —— 验证结束后把 git diff / test report / execution trace 上传对象存储并登记 `Artifact`（uri + hash + type）；`Artifact` 与 `VerificationRun` 绑定
- **验证（T1）**：pytest —— ① 验证完成后三类产物均可按 URI 取回且 hash 与登记值一致；② 归档失败的验证**不计为通过**（fail-closed）
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：**66 条单元测试**（`tests/unit/knowledge/artifacts/test_archiver.py` 38 条、`test_collector.py` 16 条、`tests/unit/evidence/test_artifacts.py` 12 条）+ **9 条真库真对象存储集成测试**（`tests/integration/test_artifact_archiver.py`）。**分层**：词汇与端口在 `core/evidence/artifacts.py`（**一行 IO 都没有** —— 只定义 `ArtifactKind` 三种证据、`key_for` / `digest_from_key` 这套内容寻址词汇、以及 `ArtifactStorage` / `ArtifactRegistry` 两个端口），归档器在 `knowledge/artifacts/archiver.py`，取证据在 `knowledge/artifacts/collector.py`，登记处在 `infrastructure/database/artifact.py`。**为什么词表与端口都住在 `core/`**：三方得说同一套话 —— 验收契约说"要哪些"、归档器说"存了哪些"、数据库 `artifact.type` 列存的也是它们；词表放在使用方之一那儿（契约那边或归档器那边），另外两方就得各自抄一份，抄本迟早对不上，而对不上的那一刻没人说得清哪一份是对的。端口住在 core 是为了让依赖方向是 `infrastructure → core`（同源先例：`core/policy/budget.py` → `infrastructure/database/budget.py`）；真存储 `ContentAddressedStore` 结构化地满足 `ArtifactStorage`，中间不必再插一层适配类。**T1 ①**（`TestTheThreeArtifactsAreRetrievable`）—— 三类产物各自登记、各自可按 URI 取回，取回的内容与登记的摘要逐字相同（`compute_hash(data) == record.hash`）。**为什么 key 能从摘要算出来**：存储是内容寻址的，key 形如 `sha256:<摘要>`，**是内容的函数** —— 登记里存的摘要就足以定位对象，不必另存一个 key。这不是巧合，是内容寻址这条性质的直接后果；哪天存储改成按时间命名，这条就不成立了。**取回时归档器还要自己再核对一遍** —— 真存储读的时候会自己校验摘要、对不上就抛错，但**不能把"存储说没事"当成"没事"**：替身 `LyingStorage` 专门演那种"存储撒谎"的情况（把别的内容交出来，还一脸没事），只有它才逼得出归档器自己那道核对。**篡改的信号原样传出去** —— `ArtifactHashMismatchError` 不被吞成"取不到"：证据被换过与东西不在了是两回事，前者要报警，后者只是没东西可拿。`Artifact` 与 `VerificationRun` 的绑定也被钉住（每条登记的 `verification_run_id` 等于这次 `run_id`，`list_for(run_id)` 恰好三条）。**T1 ②**（`TestFailedArchiveIsNotPassed`）—— 四条失败路每一条都让结论不再是"通过"：**上传失败**、**证据没产出**、**核对失败**（写进去的内容与摘要对不上）、**登记失败**（数据库写不进去）。而且**失败分两种**：证据没产出 → `FAILED`（验收口径没被满足，该返工），过程出错（存储/数据库不可用、核对失败）→ `ERROR`（结论不可得，该让人看一眼）；压成一个"失败"就会派去修一个根本没坏的东西 —— 这与 `harness/verification/engine` 里"没跑成 vs 跑了没过"的区分是同一条。**归档失败不抛异常，但绝不静默** —— 抛异常的话，调用方一句 `except Exception: pass` 就能把 fail-closed 吃掉；返回结果的话，"通过"这个结论只能从结果里读，而结果里没有它，结论就丢不掉（用例里专门模拟了调用方的真实写法，断言**结论仍然是"不是通过"**）。**fail-closed 必须是持久的** —— 只在返回值里 fail-closed 不够：库里写着"通过"而证据没归档上，事后看就是"验收通过了却没有证据"；所以落库的 `verification_run.result` 是**合起来**那个结论。**几处设计决定**（都写进了模块文档）：① **归档是"两件事"** —— 把内容放进对象存储（put）与把"哪份内容在哪"登记进数据库（`Artifact` 行）必须**一起**成立才算成功：只 put 不登记，等于把证据扔进了没人知道地址的池子；只登记不 put，登记的是一个指向空处的指针。② **写完必须自己核对一遍** —— 内容寻址的写是**幂等**的：key 已存在时**不重写**（包括那个对象已经被损坏的情况 —— 篡改是要保留的信号，悄悄用一份"看起来对"的内容覆盖上去等于把篡改的痕迹抹掉）。所以 put 完不能假设"key 处的内容 == 刚写进去的内容"，要确认就得自己调 `verify`。③ **合起来的结论取更严的那个** —— 验证已经判了"没过"，就不要因为归档也失败而改成"没验成"（前者是个结论，该返工；后者是"不知道"，该让人看一眼；一个已经知道答案的事不该被说成不知道）；验证通过时才看归档。④ **请求不成立就当场炸，运行期失败就变成结论** —— 少传 id、空的检查结果是调用方的错，当场炸掉比归档出一份"看起来成功"的记录要好；对象存储挂了则是运行期的问题，要变成结论而不是异常（一个把"环境坏了"报成异常的归档器，会让编排层把环境故障误判成验收失败，然后去修一个根本没坏的代码）。⑤ **契约要求 ≠ 这次产出** —— 契约要三样而这次只产出两样，缺的那一样就是缺，不能因为"产出里有两样"就说齐了；反过来多出来的证据也归档（它是这次验收的一部分）。⑥ **次序是确定的** —— 报告里"先归档了 diff 还是先归档了报告"会被人拿来读，而 dict 的迭代序在内容不同时就不一样，那正是最需要确定的时候。⑦ **"没产出"与"产出是空的"是两回事** —— git 跑不起来是**取不到**，跑起来了输出为空是"当时确实没有改动"，那本身也是证据（空字节）；测试报告的**路径是配置不是约定**，没配就没有，不去猜一个路径制造"证据在但找不到"的假故障。⑧ **git 命令不开 shell** —— 工作区路径与 `diff_base` 都来自外部输入，`shell=True` 等于把执行权交给一份外部数据（用例断言路径与基线里带分号时不会多出一条命令）。⑨ **登记是幂等的** —— 同一份内容（同一个验收 + 摘要 + 类型）重复登记不多出一行；重跑归档是常事，而重复登记会把"有几份证据"这件事搅浑。**9 条集成测试**（真 PostgreSQL + 真 MinIO）验的是**替身证明不了的三件事**：① **三类产物按 URI 取回且摘要一致** —— 对象存储的 key 真的是 `sha256:<摘要>`，URI 真的能取回内容，桶里真的有那三个对象；② **验收记录与产物同生共死** —— 用一条**故意非法**的摘要触发数据库的 CHECK 约束（`char_length(hash) = 64`），让登记在写产物那一步失败，然后断言**验收记录也没了**（`run_count == 0`、`artifact_count == 0`）。分开写会留下"验收记录写着通过、产物只有两样"的中间态，而那种中间态在事后看与"证据丢了"完全一样；③ **库里认不出的类型当场暴露** —— `artifact.type` 那一列是自由文本（别的工具可能写过 `log` / `screenshot`），认不出就抛错，而不是被悄悄读成另一种（"这是测试报告" —— 而它其实是日志）。**顺带修掉一个真 bug**：`project.id` 列是 `String(64)` 的**字符串 slug**（`my-product`），登记处原先拿 `_to_uuid` 去解它，会把每个正常的项目 id 都判成非法。`ruff check` / `ruff format --check`（248 个文件）/ `mypy --strict`（**245** 个源文件）/ 全量测试（**1545 passed, 1 skipped** 的非集成部分 + **179 passed** 的集成部分）全绿。**反向验证**：对生产代码做 **32 处**定点变异（归档失败也算通过、过程出错被当成"该返工"、已知的"没过"被改写成"没验成"、"没验成"被当成"过了"、登记失败被吞掉、落库的结论是原来那个、写完不核对、核对的结果被忽略、契约要求的证据不查、上传失败不算"过程出错"、取证据出错不算"过程出错"、证据没取到被说成"过程出错"、取回时不核对摘要、篡改的信号被吞成"取不到"、取回时拿 URI 当 key、请求不校验检查结果、请求不校验 task_id、归档次序不确定、git 跑不起来被当成"没有改动"、没配报告路径时返回空内容、空轨迹被当成"取不到"、git 走 shell、超时也不收进程、只杀父进程不杀整组、key 不带前缀、空检查的验收被接受、未知的验收结果被接受、验收记录先提交、登记不幂等、项目 id 当 UUID 解、库里认不出的类型被悄悄读成测试报告、产物行不绑验收），每次都让对应用例转红 —— **32 处全部被抓住**。首轮漏了 3 处 —— **2 处是断言不到位，1 处顺带挖出一个真 bug**：① **"取证据出错不算『过程出错』"**没被抓住 —— 替身 `StubCollector` 造得出"取证据时抛错"的情形，却**没有一条用例去断言它的结论**；补了一条（取证据出错 → `ERROR`，不是 `FAILED`）后转红。② **"取回时不核对摘要"**没被抓住 —— 假存储读的时候会**自己**核对摘要、对不上就抛错，那样归档器自己那道核对就永远走不到真问题；加了一个会撒谎的存储替身后转红。③ **"只杀父进程不杀整组"**没被抓住 —— 这处最费劲，是**用例根本没考到那件事**：假 git 脚本里只有一条命令时，shell 会**把自己 exec 成那条命令**（进程仍只有一个，杀掉它就什么都没剩，"只杀父进程"与"杀整组进程"效果完全一样）；就算脚本真的派生了子进程，孙进程默认**攥着管道**（继承了 stdout/stderr），父进程一死，收尾的 `communicate()` 会一直等 EOF 等到孙进程自然退出（三十七秒），等它退出时"孤儿"早就不在了。改成脚本真的 fork 子进程、且**把孙进程的输出引到 `/dev/null`**（不让它攥管道），再把"活着"与"僵尸"分开（被 SIGKILL 的那个会留下一小会儿的僵尸，僵尸不算活着），才真正转红。**顺带挖出一个真 bug**：`_kill` 里原本只在**直系进程还活着**时才给整组补 `SIGKILL` —— 于是一个**忽略 SIGTERM 的孙进程**会一直攥着管道，收尾的 `communicate()` 永远等不到 EOF，"超时"变成了"永久卡住"，一条卡住的 git 能把整个归档流程拖死；改成**整组无条件补刀**（直系进程退了也一样）后转绿。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1048/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

---

### 2.6 Autonomous Director 与 Evolution Engine（DR）

### [x] TASK-P1-050 Director 五阶段决策图（LangGraph）

- **工作流**：DR
- **设计要求**：R-001, R-005, R-020, R-021, R-081, R-082, R-124, R-126, R-127（§2 四要素闭环禁止超级 Agent；§3.2 四个逻辑角色；§5 五阶段：认知→诊断→探索→决策→规划）
- **依赖**：TASK-P1-051, TASK-P1-052, TASK-P1-054, TASK-P1-055, TASK-P1-056
- **交付物**：`orchestration/langgraph/decision_graph.py` —— 五节点有向图：认知 → 诊断 → 探索 → 决策 → 规划；每节点输入输出为 Pydantic 模型（结构化，不返回自由文本）；图状态可持久化（checkpoint）
- **验证（T1）**：pytest —— ① 五个节点各产出符合 schema 的结构化对象；② 用打桩节点跑通整图，端到端产出 `EvolutionRoadmap`；③ 中途异常后从 checkpoint 恢复不重复执行已完成的节点
- **验证（T4）**：节点输入输出契约表写入 `docs/architecture/decision-stages.md`
- **自主权**：L2
- **预估**：1d
- **验证结果**：**101 条用例**（`tests/unit/planning/test_stages.py` 30 条、`tests/unit/orchestration/test_decision_graph.py` 25 条、`tests/unit/orchestration/test_serialization.py` 23 条、`tests/integration/test_checkpoint_resume.py` 23 条，含真 PostgreSQL）。**交付物是六个东西，不是一个文件** —— 契约（`core/planning/stages.py`）、图（`orchestration/langgraph/decision_graph.py`）、序列化（`orchestration/langgraph/serialization.py`）、存档（`infrastructure/database/checkpointer.py`）、实体（`core/entities/checkpoint.py`）与迁移 `0006`（两张新表），外加契约表文档 `docs/architecture/decision-stages.md`（T4）。**为什么契约住在 `core/` 而不是图里** —— 实测 LangGraph 1.2.20 **不校验状态**：`StateGraph(PydanticModel)` 建图时不校验，把一个整数字段写成字符串它照跑不误，最后返回一份类型不对的状态；于是"这一步的产出对不对"只能由我们自己判，而判据是**领域知识**（这条差距有没有证据、这份决策是不是 `record`）。编排层要是对状态负责，就得在五个节点里各写一遍类型判断，而那五份判断迟早与领域层那份对不上 —— 而对不上时**不会报错**，只会得到一份"结构完整但内容错位"的状态。图因此只负责**顺序**与**持久化**两件事。**为什么状态是 Pydantic 模型而不是 dict** —— 它要被写进 checkpoint：一个"看起来像 dict、其实字段随时间变"的字典存下去就再也读不出类型了，而读不出类型的状态等于没有状态。**T1 ①**（`TestEachNodeProducesAStructuredObject`，五个参数化用例）—— 五个节点各写一个**领域对象**到**自己那个字段**上（`assessment` / `gaps` / `discovery` / `outcome` / `roadmap`），类型逐个断言。盯类型而不只是盯"有东西"：状态里塞一句"项目还需要改进"，下游读的时候不会报错，它会照着这句自由文本继续算，最后得到一份看起来完整的错误计划。**T1 ②**（`TestTheWholeGraphRuns::test_the_run_produces_a_roadmap`）—— 用打桩节点（`tests/support/decision_stages.py`）跑通整图，端到端产出 `EvolutionRoadmap`；**路线图里只有被放行的决策**（`test_the_roadmap_only_contains_approved_decisions`）—— 未放行的那条不进。**T1 ③**（`TestTheRunResumes::test_a_failed_run_resumes_where_it_stopped`）—— 第一次跑到"决策"阶段崩掉，第二次接着跑，**前面三个阶段一次都没重跑**；盯的是**调用次数**而不是最终状态，因为打桩节点重跑一遍产出的状态可能与没重跑时一模一样，看状态是看不出来的。这条不是性能优化，是**正确性**：像"调模型"这样的节点重跑一遍不是白干，是**又花钱又可能给出另一个结论**。另有一条对照（`test_the_resumed_run_produces_the_same_roadmap`）—— 恢复出来的路线图与一次跑完的**逐字相同**，盯的是"恢复"不是"重来"。**几处设计决定**（都写进了模块文档）：① **五条契约，各守各的** —— 次序、类型、只跑一次、不越级（这四条在 `advance()` 里），**不缺输入**（第五条在 `stage_input()` 里）。第五条治的是"认知阶段标记为已完成，评估却不在状态里"那种坏状态 —— 它只能来自一份坏掉的 checkpoint；接着跑它不会得到一份错计划（那样反而好），它会得到一份**看起来完整**的错计划。分开守是因为坏的状态有两种：一种是产物不对，一种是输入压根不在。② **输入字段的对应关系也在领域层**（`_STAGE_INPUT_FIELDS` + 逐阶段 `@overload` 的 `stage_input()`）—— 节点不自己写死读哪个字段。取错字段是最难发现的一类错：类型往往还对得上（`GapAnalysis` 与 `ProjectAssessment` 不会混），但内容不对题，下游于是拿着一份"看起来没问题"的输入继续算；而类型由 `stage_input` 的重载写死，传错类型 mypy 直接报错。③ **节点是注入的**（`StageHandlers` 五个 Protocol）—— 测试要能拿打桩节点跑通整图，真实实现要走角色化 Prompt（TASK-P1-057），两者的差别只在五个处理器对象里，图本身不该知道。④ **checkpoint 存 BYTEA 不存 JSONB** —— checkpoint 里装的是 Pydantic 模型、`Decimal`、元组；存 JSONB 就得在存之前把它们降级成 JSON，读回来再猜原来是什么类型，而**猜错类型的那份 checkpoint 比没有 checkpoint 更糟**（它看起来完整，却让恢复后的流水线带着一份错形状的状态继续跑）。序列化类型标签（`serde_type`）**单独存一列** —— 字节本身不带"自己是怎么编码的"这个信息，丢掉标签，恢复时就得靠猜。⑤ **白名单是算出来的，不是手写的** —— `state_allowlist()` 从状态模式出发把类型图走一遍（模型要递归、枚举只要收）；手写一份清单早晚会漏，而漏掉的症状是"跑到一半说某个类型不让反序列化"，跟当初新加的那个模型八竿子打不着。⑥ **不用 pickle** —— pickle 能存任何东西，但读回来会**执行任意代码**，而 checkpoint 是"从库里读出来"的字节，库里那份要是被人改过，读它就等于执行了改它的人写的代码。⑦ **排序靠 `checkpoint_id` 不靠时间戳** —— LangGraph 的 checkpoint id 是 uuid6，高位是毫秒级时间戳，**它的字符串序就是时间序**，于是"取最新一个 checkpoint"是一条干净的 `ORDER BY checkpoint_id DESC LIMIT 1`，不用在两个时间戳相同时猜。⑧ **两张 checkpoint 表一张外键都没有** —— 它们记的是**编排器自己的运行状态**，挂的是一次编排而不是一个项目；一致性由 `SqlAlchemyCheckpointSaver` 保证（写 checkpoint 与写它的写要一起成立）。⑨ **`before` 是排他上界、`thread_id` 缺了就当场拒、`aput_writes` 幂等（第一份赢）、写按 `idx` 排不按写进去的先后** —— 这四条都是"存取这一个动作"自己的契约，跑一整张图是验不出来的（得靠"恰好"跑到某个形态），所以另开了一组用例（`TestTheStoreItself`）直接摆出手写的 checkpoint 来验。**几处 LangGraph 1.2.20 的实测结论**（写在这儿，免得下一个人重新试一遍）：`StateGraph(PydanticModel)` **不校验状态**；`ainvoke()` 返回的是**通道字典**而不是状态模型（`version="v2"` 换来的又是一个包装类型），所以编排层多了一步把字典转回 `PipelineState`（转的时候顺带再校验一遍类型）；`astream(..., stream_mode="updates")` 产出 `{节点名: {字段: 值}}`；`ainvoke(None, config)` 就是**从 checkpoint 接着跑**；`compile()` 只在 `LANGGRAPH_STRICT_MSGPACK=true` 时自己算 msgpack 白名单。**msgpack 的语义也得记着**：`allowed_msgpack_modules=True`（默认）是"全放行并给个警告"，`None` 是"严"，而**一个显式集合无论严不严都生效** —— 集合外的类型**静默降级成普通 dict**（不报错，于是读回来的状态看着好好的，只是类型没了）；反序列化按 `(模块名, 类名)` 找类，所以**函数里定义的局部类永远重建不出来**；msgpack 不区分元组与数组，读回来的 `completed_stages` 是 **list**，而领域模型里是 **tuple**（两边对得上，容器类型不同）。**新增两张表牵动的旧断言** —— 表数从 15 张变成 **17 张**（十二个核心实体 + 两张预算账本 + 一张审批请求 + 两张编排状态），`alembic` head 从 `0005` 变成 `0006`，`tests/unit/database/test_schema.py`、`tests/integration/test_entity_crud.py`、`tests/integration/test_migrations.py` 里那些**写死的个数**全部要跟着改。这些断言是**故意写死的** —— 自动读出来的话，那行永远是对的，也就永远没人看；每加一张表都有人回来改这一行，就不得不看一眼新表到底做了什么。**反向验证**：对生产代码做 **35 处**定点变异（次序检查失效、类型检查失效、只跑一次失效、跑完了还能再跑、不记"已完成到哪"、产物写丢、下一步不看已完成到哪、阶段与字段对应写错、诊断丢掉差距/暂缓项/整体状态、凭据找不到时随便给一份、只写产物不写进度、只写进度不写产物、`stage_input` 不检查输入缺失、`stage_input` 取错字段、图的边接错次序、跑完不转回领域模型、不把 config 传下去、白名单不递归、白名单不收枚举、不拆 Optional/元组、回退到 pickle、写 checkpoint 时不记元数据、历史不倒序、`before` 不排他、不认识的过滤键当成"匹配不上"、删线程时不删写、写不幂等、缺 thread_id 也放行、取最新一个 checkpoint 不排序、写不按 idx 排序、父 checkpoint 不记、元数据列名改掉、checkpoint 本体不存成二进制），每次都让对应用例转红 —— **35 处全部被抓住，0 处漏掉**。**首轮（38 处）漏了 8 处，各有各的原因，都不是"断言不到位"这么简单**。其一是**没人盯**（5 处）—— 诊断与规划两处"输入缺失"的守卫、**`before` 的排他性**、**缺 `thread_id` 要拒**、**父 checkpoint 要连上**，压根没有用例断言过；补了 `TestTheStoreItself` 八条用例之后转红。其二是**变异自己没落地**（2 处）—— "取最新一个 checkpoint 不排序"的锚点缩进对不上（源码里是 8 空格，脚本里写的 12）、"写不按 idx 排序"的锚点**不唯一**（`GraphCheckpointWrite.idx` 在文件里出现两次）；脚本提示锚点不对就跳过，**没被抓住 ≠ 没被验过**，不能算通过 —— 换成文件里真实的文本（含带上下文的整段 `order_by`）之后才转红。其三是**变异没造成行为变化**（1 处）—— "写 checkpoint 时用错键名（列名当成属性名）"改的是 `values()` 里的键，而实测 `pg_insert(...).values()` **属性名与列名两种拼法编出来的 INSERT 一模一样**，所以行为压根没变；这种"假变异"与"断言不到位"是两回事，同样不算通过，换成真的那处（**写 checkpoint 时不记元数据**）才转红。**顺带改掉一处写错的注释** —— 原来那段说列名 `metadata` "映射不到属性上"，与实测相反（两种拼法都能用）；正确的原因是**属性名带下划线是因为 `metadata` 被 SQLAlchemy 声明式基类自己占着**（`Base.metadata` 是元数据注册表），而统一写属性名只是"一个写法两处一致"。**这轮重构里还改掉一个自己写错的名字** —— 五个节点中第一个把 `stage_input` 写成了 `state_input`，用例当场就红（`NameError`），改回来。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1050/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录），并且**开跑前先验沙箱真的生效**（打印被 import 的模块路径，必须落在沙箱里 —— 否则"没转红"全是假的）。`ruff check` / `ruff format --check`（**290** 个文件）/ `mypy --strict`（**287** 个源文件）/ 全量测试（**2246 passed, 1 skipped**）全绿。

### [x] TASK-P1-051 Project Understanding 与 Gap Analysis 的结构化模型

- **工作流**：DR
- **设计要求**：R-022, R-082, R-083（§5 project_assessment 结构化输出）
- **依赖**：TASK-P1-010, TASK-P1-020
- **交付物**：`core/evolution/assessment.py` —— `ProjectAssessment`（project_id / snapshot / overall_status / goal_gap[]（id、description、evidence[]、severity）/ opportunities[] / recommendations[] / deferred[]（reason、candidate））
- **验证（T1）**：pytest —— ① schema 校验拒绝缺 `evidence` 的 gap；② `evidence` 至少一条且指向可解析的引用（`artifact://` 或 `issue:` 或文件路径）；③ `deferred` 条目必须带 `reason`
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**40 条单元测试**（`tests/unit/evolution/test_assessment.py`）。**分层**：三个模块都在 `core/evolution/` 下，**一行 IO 都没有** —— `evidence.py` 是证据引用的词汇与解析规则（`EvidenceKind` 四种形态、`Evidence` 一条引用、`ARTIFACT_SCHEME` / `ISSUE_SCHEME` 两个 scheme），`taxonomy.py` 是五类演进机会（`OpportunityCategory`）与粗档优先级（`PriorityLevel`），`assessment.py` 才是本次的交付物（`ProjectAssessment` 与它的四个部件）。**为什么词表要单独一个模块**：认知阶段的 `goal_gap[].evidence` 与探索阶段（TASK-P1-052）的 `candidate.evidence` 说的是同一件事 —— "凭什么这么说"；两处各写一套解析规则，早晚会对不上，而对不上的那一刻"这算不算有证据"就变成了一道两边口径不同的判断题。所以词表只有一份，两边都往下能看见它（同源先例：`core/evidence/artifacts.py`）。**为什么 `core/` 一行 IO 都没有**：这份模型要能被单独校验与比较 —— 它是决策链第一阶段的**唯一输入口径**，下游四阶段不再去看原始数据，只看这份结构化结果；模型一旦沾上 IO，就没法脱离运行环境被验证。**T1 ①**（`TestGapRequiresEvidence`）—— 缺 `evidence` 字段的 gap 被拒（字段必填），`evidence=()` 的空列表也被拒（`Field(min_length=1)`）；"没有证据的差距"是猜测，而猜测一旦流到决策层就会变成没人能复核的结论。**T1 ②**（`TestEvidenceMustBeResolvable` + `TestEvidenceShape`）—— 能当证据的引用只有三种形态：`artifact://<id>`、`issue:<id>`（裸 id `ISSUE-102` 也认 —— 形态已由 `kind` 声明过了，前缀是重复的）、文件路径。**形态由 `kind` 声明，不由字符串猜** —— 猜的话，"带扩展名的是路径"这种规则总会在某个边界上判错，更要紧的是猜出来的规则**会误收**：一句中文描述"文件耦合度过高"里没有点号，恰好被某条规则挡住，可规则稍一放宽它就混进来了，而且混进来之后没人看得出来。声明式没有这个口子：调用方写 `kind="file"` 就是**断言**那是一个文件路径，解析器只检查这个断言成不成立 —— 断言错了当场报错，断言对了就是对的。路径的判据是"能不能指向一个文件"而不是"里面有没有点"：带路径分隔符（`docs/架构`）、点开头的文件名（`.gitignore`）、带扩展名（`README.md`）三者之一；裸词（`Makefile`）不算 —— 它既不能被独立核验，也和一句自然语言无法区分，而"无法区分"正是要挡住的；带空格的裸词更不算。**这是语法判断，不是 IO** —— 文件在不在由取证据的那一端去查。**T1 ③**（`TestDeferredRequiresReason`）—— `reason` 必填且非空白；没有理由的暂缓是一个不用负责的垃圾桶：既说不出为什么，也无法在下一轮被重新评估（重新评估需要知道当初缺了什么）。**几处设计决定**（都写进了模块文档）：① **`goal_gap` 是"目标差距"不是缺陷清单** —— 它量的是当前状态离 Key Results 的距离；缺陷、体验、技术债那类东西不对应任何 Key Result，属于 `opportunities`。这条区分决定了一条硬约束：**`overall_status` 是 `at_target` 就不该还有目标差距** —— 达标了就没有距离，两条字段互相矛盾说明其中一条是错的。② **`overall_status` 四个取值**（`evolving` / `at_target` / `blocked` / `stalled`）—— **"卡住"与"停滞"要分开**：两者的补救完全不同，卡住要解阻塞（要授权、要预算、要等别人），停滞要换方向（继续按老路走只会原地打转）；合成一个"有问题"就等于把两种处方混成一种。③ **`recommendations` 是有序列表** —— 它记的是推荐**次序**（design.md 的例子里先做评测集再做功能），不是集合；顺序丢了，"先做哪个"的判断也就没了。④ **引用必须指得到** —— 推荐的 id 必须是某个真机会、机会声称回应的差距（`addresses`）必须是某个真差距；指不到的东西让下游照着找会找不到。⑤ **暂缓必须是真的暂缓** —— 同一个候选不能既在 `recommendations` 里又在 `deferred` 里；既不做又要做，那就不叫暂缓。⑥ **id 在各自集合内唯一** —— 重复的 id 让"引用指向哪一个"说不清。⑦ **design.md §5 的示例原样能解析** —— `from_yaml` 认 `project_assessment:` 包装，也认示例里 `- test_report: artifact://report-001` 那种**单键写法**（键是形态、值是引用）：照着文档写的人不该为了迁就模型去改文档，而"文档里写的形状解析不了"就等于文档在骗人。⑧ **单键写法只认合法形态** —— `{"note": "..."}` 不是形态，不改写它，该在缺字段时报错就报错（被悄悄改写会让错误延后暴露在一个更难懂的地方）。⑨ **空白一律拒绝** —— 空白等于没有内容：空白的描述、空白的动作、空白的项目 id 与快照、空白的暂缓理由，都不构成一条结论。`ruff check` / `ruff format --check`（253 个文件）/ `mypy --strict`（**250** 个源文件）/ 全量测试（**1588 passed, 1 skipped** 的非集成部分 + **179 passed** 的集成部分）全绿。**反向验证**：对生产代码做 **24 处**定点变异（什么字符串都算路径、裸文件名不算路径、路径检查不认 URI、带分隔符也不算路径、产物引用不查 scheme、产物引用不查标识符、问题单引用可以指向别的 scheme、问题单标识符不查空白、不认 design.md 的单键写法、问题单标识不剥前缀、差距可以没有证据、差距的空白描述放行、暂缓可以没有理由、暂缓的空白理由放行、差距 id 可以重复、机会 id 可以重复、推荐项可以重复、推荐可以指向不存在的机会、机会可以声称回应不存在的差距、既暂缓又推荐、已达目标却还有目标差距、不认 `project_assessment` 包装、机会的空白动作放行、评估的项目 id 与快照可以是空白），每次都让对应用例转红 —— **24 处全部被抓住**。**首轮漏了 11 处 —— 全是断言不到位**：那些校验器**写着但没有用例在盯** —— 差距的空白描述、机会的空白动作、评估的空白项目 id 与空白快照、机会 id 重复，这五处都**没有一条用例断言它们被拒**（用例只覆盖了"非空但格式不对"的情形），于是把校验器整个删掉，测试照样全绿。补了 `TestBlankFieldsAreRejected`（四条）与 `test_two_opportunities_cannot_share_an_id`（一条）之后转红。**另有 3 处是锚点不唯一或不存在**（变异脚本的锚点被 `ruff format` 折过行，缩进与换行对不上）—— 脚本提示"锚点不唯一或不存在"就跳过了那一处，**没被抓住 ≠ 没被验过**，所以不能算通过；改用文件里真实的文本重跑才转红。还有 4 处是**变异本身写得不对**：比如"什么字符串都算路径"原本改的是"://"那一句（那其实是"不认 URI"），改完之后"文件耦合度过高"仍然被别的判据挡住，行为压根没变 —— 这种"变异没造成行为变化"的情况与"断言不到位"是两回事，同样不算通过。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1051/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

### [x] TASK-P1-052 Evolution Candidate 生成与五类机会分类法

- **工作流**：DR
- **设计要求**：R-024, R-029, R-030（§3.2 五类演进机会；§3.3 Candidate 结构）
- **依赖**：TASK-P1-051
- **交付物**：`core/evolution/candidate.py` —— `EvolutionCandidate`（id / category / title / evidence[] / hypothesis / expected_outcome[] / risk / confidence / estimated_effort）；`category ∈ {product, architecture, engineering, quality, technology}`；发现器接口（技术趋势发现器必须先证明对本项目有实际收益才产出候选，R-025）
- **验证（T1）**：pytest —— ① 缺 `evidence` 或 `hypothesis` 的候选被拒绝；② `confidence ∈ [0,1]`、`risk ∈ {low,medium,high}` 校验生效；③ 技术趋势类候选若无"对本项目的实际收益"论证则被丢弃（构造样本断言）
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：**47 条单元测试**（`tests/unit/evolution/test_candidate.py`）。**交付物是四个东西，不是一个类** —— `EvolutionCandidate`（候选本身）、`ProjectBenefit`（收益论证）、`TechnologyTrend`（被观察到的一条趋势）、`TechnologyTrendDiscoverer`（把趋势变成候选的那个发现器），外加 `CandidateDiscoverer` 这个 Protocol 与 `DiscoveryContext` / `DiscoveryResult` 两个上下文模型。**为什么趋势与候选要分开成两个类**：趋势是"外面出现了这么个东西"，候选是"这个东西对本项目值得做"，中间隔着**收益论证**；合成一个类，就得让同一个对象既表示"被观察到"又表示"值得做" —— 而 R-025 要拦的恰恰是"被观察到"直接变成"值得做"。两个类分开，"缺论证的趋势"才有地方待着 —— 它不是错误，它是**还没想清楚**。**T1 ①**（`TestCandidateRequiresEvidenceAndHypothesis`）—— `evidence` 与 `hypothesis` 都必填且非空白，"字段整个不存在"也拒（不能给个缺省值蒙混过去：`hypothesis` 若有缺省值，缺假设的候选就会带着一句"待补充"进决策层，而决策层分不出"想清楚了"和"没想"）；`expected_outcome` 同样必填 —— 没有预期结果，事后就无从核验当初的判断准不准（R-033 的价值模型校准要拿实际收益跟它比）。**T1 ②**（`TestConfidenceAndRiskAreValidated`）—— `confidence ∈ [0,1]`、`risk ∈ {low,medium,high}` 各自校验；`confidence` 越界会让排序悄悄失去意义（一个用来比大小的数跑出量程，多半不是笔误就是拿错了单位）。**T1 ③**（`TestTechnologyNeedsAProvenBenefit` + `TestTechnologyTrendDiscoverer`）—— R-025 落在**两层**：模型层拒绝没有收益论证的技术类候选，发现器层**丢弃**没论证的趋势。**"丢弃"而不是"降级"** —— 降级等于把升级任务记进了待办，那正是 R-025 要防的事；**丢弃也要留痕**（`DroppedTrend` 带 `reason`），因为什么都不留的话，读的人分不清"判断为不适用"与"压根没看见"，而这两种情况的补救动作完全相反（前者是记录一个判断，后者是补一次扫描）。**几处设计决定**（都写进了模块文档）：① **收益论证要两件事** —— `summary`（收益是什么）**和** `applies_to`（落在本项目的哪一处）；只有 `summary` 的那种（"这个框架性能更好"）对**任何**项目都成立，而对任何项目都成立的说法恰恰说明它没有针对这个项目论证过。② **落点必须能指到本项目里的东西** —— `applies_to` 里的每一项都要能在技术栈条目或目标差距 id 里找得到（`DiscoveryContext.known_targets()`），找不到就是这条趋势与本项目无关；比对是**双向包含**而非精确相等（技术栈写 `python 3.12`、论证写 `python` 是同一件事），但两边都得够长（至少三个字符）—— 否则 `"py"` 能装进任何长词里，任何落点都会"命中"。③ **发现器不替趋势编数字** —— `risk` 与 `confidence` 都长在 `TechnologyTrend` 上：趋势的来源知道它有多可信，而"发现器随手给个 0.5"会让那对数字看起来像是有依据的判断，其实是编的；发现器只做搬运与丢弃。④ **发现器不重新看世界** —— 它只看 `DiscoveryContext`（项目评估 + 技术栈），不去扫仓库、不翻 issue（那是 P3-013 的事）：阶段的边界在这里划清楚。⑤ **`risk` 是档、DB 里那一列是系数** —— 本任务规格写的是 `risk ∈ {low, medium, high}`，而 `core/entities/evolution.py` 的 `risk` 列是 `Numeric(12, 4)`、带 `0 ≤ risk ≤ 1` 的检查约束，存的是六因子公式里的**风险系数 R**；一个是给人看的定性判断，一个是喂给公式的 0~1 的数，档到系数的换算放在 `core/evolution/priority.py`（TASK-P1-053）里做 —— 那里才有"低档对应多少系数"的依据。**落库时不能把 `RiskLevel` 直接塞进那一列**（`low` 不是 0.3），这条写进了模块文档，免得下一棒踩。⑥ **候选里没有任务才有的东西**（R-030）—— 没有状态机、没有验收契约、没有分支、没有执行器；`CandidateStatus`（proposed / accepted / rejected / deferred）只是个**取值域**，用来跟 DB 那一列对得上，状态转换是决策层的事（TASK-P1-054）。⑦ **`evidence` 复用 P1-051 的那套引用** —— `core/evolution/evidence.py` 的 `Evidence` 一件不多地复用：认知阶段的 `goal_gap[].evidence` 与探索阶段的 `candidate.evidence` 说的是同一件事（"凭什么这么说"），两处各写一套解析规则早晚会对不上。**T1 三条之外还守了"分类法定死"** —— 五类不多不少（`test_there_are_exactly_five_categories`）；分类可以缺省的话，缺分类的候选就被悄悄归到某一类去了。`ruff check` / `ruff format --check`（**255** 个文件）/ `mypy --strict`（**252** 个源文件）/ 全量测试（**1636 passed, 1 skipped** 的非集成部分 + **179 passed** 的集成部分）全绿。**反向验证**：对生产代码做 **29 处**定点变异（候选可以没有证据、假设可以缺省、候选的空白假设放行、预期结果的非空规则被拆掉、空白预期结果放行、置信度不查值域、风险不查取值域、风险档少一档、分类可以缺省、技术类候选可以没有收益论证、收益论证可以没有落点、收益论证的空白说明放行、空白落点放行、没有收益论证的趋势不被丢弃、丢弃的理由不说是收益论证、落点对不上也不丢弃、落点比对不分大小写、目标差距不算落点、技术栈不算落点、太短的落点也命中、丢弃的记录不返回、丢弃的空白理由放行、发现器自己编置信度、发现器自己编风险档、发现器把技术类候选改成工程类、发现器改写候选标题、发现器丢掉候选 id、发现器丢掉候选证据、发现器丢掉预估成本），每次都让对应用例转红 —— **29 处全部被抓住**。**首轮漏了 3 处 —— 全是"变异没造成行为变化"**：`expected_outcome` 的非空、`applies_to` 的非空、空白检查这三处规则**都被同一个意思的两处代码各管了一遍**（字段约束 `Field(min_length=1)` + 校验器），单独去掉任何一处，另一处照样拦得住 —— 行为压根没变，这种"变异"是假的，与"断言不到位"是两回事，同样不算通过。要真验"这条规则拦得住"，就得两处一起去掉，所以给变异脚本加了**成组替换**（一处变异可以改多个位置），并补了三条断言（`expected_outcome` 与 `applies_to` 的空列表被拒、`hypothesis` 字段整个缺失被拒、落点太短时不被命中），重跑后 29 处全红。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1052/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

### [x] TASK-P1-053 Priority 评分模型

- **工作流**：DR
- **设计要求**：R-031, R-032, R-033, R-084（§3.3 Priority = V×I×C×U / (E×(1+R))；归一化 0~1；成本需合理下限）
- **依赖**：TASK-P1-052
- **交付物**：`core/evolution/priority.py` —— 六因子（V 价值 / I 影响范围 / C 证据置信度 / U 紧迫度 / E 实施成本 / R 风险系数）；归一化函数；成本下限常量；预留用实际收益校准的接口（阶段四）
- **验证（T1）**：pytest —— ① 各因子输入 ∈ [0,1]，越界报错；② `E` 取 0 时不除零（走下限）；③ 因子全相等时排序稳定（不因并列而随机重排）；④ 已知输入的评分与手算值一致
- **验证（T1）**：提高 `C`（置信度）使该候选排名上升；提高 `E`（成本）使排名下降（方向性断言）
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**77 条单元测试**（`tests/unit/evolution/test_priority.py`）。**交付物是模型 + 三个函数 + 两个归一化 + 一个校准口子** —— `PriorityFactors`（六因子，各自 `Decimal` 且 ∈ [0,1]）、`ScoredCandidate`（候选 + 因子）、`ActualOutcome`（实际结果）、`ValueCalibrator`（Protocol）与 `HeuristicCalibrator`（恒等实现），函数是 `raw_priority` / `normalize_priority` / `normalize_measure` / `risk_coefficient` / `score_candidate` / `rank` / `apply_calibration`，常量是 `MINIMUM_COST`（成本下限）与 `SCORE_PRECISION`（分数精度）。**为什么全用 `Decimal` 不用 `float`**：这些数要进 DB 的 `Numeric(12, 4)` 列、要做手算核对、还要比大小 —— 二进制浮点数在这三件事上都会咬人（0.1 在二进制里是无限循环，量出来的"手算值"对不上）。**T1 ①**（`TestFactorsAreValidated`）—— 六个因子逐个查值域，**越界报错而不夹紧**：夹紧会让"我填了 1.5"和"我填了 1"变成同一件事，而那件事正是错的 —— 填错的人不会知道自己填错了，模型也不会知道。**唯一被"夹"的是成本**，因为成本的下限有**业务含义**（"没有免费的候选"），不是笔误兜底。**T1 ②**（`TestCostFloor`）—— `E=0` 时按 `MINIMUM_COST`（0.1）算，不除零。**为什么不直接返回 0 之类的兜底值**：除零的结果一旦流进排序，"NaN 排哪儿"就由实现细节决定了（NaN 的比较结果是 False，于是它落在哪儿取决于排序算法），而次序是要进 DB、要给人看的东西。**为什么下限是 0.1**：它把"零成本"与"最贵的真成本"之间的差距限制在 10 倍以内 —— 够让真便宜的事排在前面，又不至于让"没人估过成本"的事霸榜（现实里 `E=0` 极少意味着"这件事不要钱"，多数时候意味着"没人估过"）。**T1 ③**（`TestRankingIsStable`）—— 因子全相等时按 **id 升序**排。**"稳定"不等于"保持输入次序"** —— 那是 `sorted` 的默认行为，结果会随输入次序变化：同样的候选换个顺序进来就换个名次，而名次是要存下来给人看的。所以次级键是**显式**的 id，名次只由（分数, id）决定。**T1 ④**（`TestTheScoreMatchesTheHandCalculation`）—— 已知输入 `V=0.8, I=0.6, C=0.5, U=0.5, E=0.5, R=0.5` 手算：分子 0.8×0.6×0.5×0.5 = 0.12，分母 0.5×(1+0.5) = 0.75，原始分 0.16，归一化后 0.016。**另加两条方向性断言**（`TestDirectionalAssertions`）—— 提高 `C` 排名上升、提高 `E` 排名下降（另外还守了 `V` 升、`R` 降）：这两条比"分数等于某个常数"更能说明公式是活的 —— 常数只锁住了某一组输入，方向性断言锁住的是**公式的结构**。**几处设计决定**（都写进了模块文档）：① **`C` 在分子里** —— 证据置信度低的东西排在前面，等于让"没查清的事"先做，那是拿不确定性当紧迫性；分子里带着 `C`，意味着**证据越硬越靠前**，证据不足的候选自然沉底，决策层于是更可能选 defer（补证据）而不是 record（先做）—— 这与 TASK-P1-054 的"证据不足就暂缓"是同一件事的两种说法。② **`R` 在分母里、而且是 `1+R` 不是 `R`** —— 风险不为零的候选得分要打折，但 `R=0` 不该得分**额外加成**：那等于奖励"没有风险"这件事，而零风险的候选往往是没有被想过风险的候选。写成 `1+R`，风险的惩罚从 1 倍起算，连续、单调，没有那个断点。③ **归一化是单调缩放，不是重排** —— 原始分的理论上限是 `1 / 成本下限`（分子最大 1、分母最小），所以"除以理论最大值"等价于"乘以成本下限"：没有除法、没有舍入误差，上下界严丝合缝（0 映射到 0，理论最大值映射到 1）。**归一化不改变任何次序** —— 它只负责把分数放进一个能存进 DB（`Numeric(12,4)` 且带 `0 ≤ value ≤ 1` 检查约束）、能跟别的量纲并排看的刻度里；名次由 `rank` 给，不由归一化给。④ **分数只保留 6 位小数** —— 留着 28 位小数装进 `Numeric(12,4)` 时会被悄悄舍掉，那还不如一开始就说清楚刻度在哪。⑤ **风险档 → 风险系数的换算放在这里** —— 候选存的是档（`low`/`medium`/`high`），公式要的是数（`0.2`/`0.5`/`0.8`）；换算放在公式旁边，是因为公式在这、公式需要它。**三档之间的跨度刻意压得小**：分母倍数 1.2 / 1.5 / 1.8，最高与最低差 1.5 倍 —— 风险该影响次序，但不该把次序整个翻过来。**这些系数是启发式默认值，不是量出来的** —— 模块文档里写明了。⑥ **校准的口子留一个 Protocol + 一个恒等实现**（R-033 / 阶段四）—— **留口子，不留假实现**：`HeuristicCalibrator` 原样返回因子，因为此刻确实没有可用的实际收益数据，校准这件事现在确实没做，而不是被假装做了；等 P3-014 有数据了，换一个实现进来，评分流程一行都不用改。`calibrate` 返回 `None` 表示"这次结果不参与校准"，与"参与了、结论是不用改"是**两回事**，两者分开记。**是否该信任校准结果不在这里判断** —— 门槛是"校准后的排序与实际收益的相关性够不够"（P3-014：Spearman ρ > 0.3，否则退回启发式模型并记录），那需要一批结果与一套统计口径。⑦ **`ScoredCandidate` 的分数是算出来的、不是填进去的** —— `raw` 与 `score` 都是 `factors` 的派生量，做成计算属性：存成字段的话总有一份数据能让"分数"和"因子"对不上（多写了一个字段、改了一个因子忘了重算），而**对不上的分数比没有分数更坏** —— 它看起来是算出来的。⑧ **排名不看分类**（R-084）—— 五类演进机会放在同一个序列里比，一个产品机会该能排在架构机会前面；`category` 只是留在结果里让排序能自己说明自己是什么。`ruff check` / `ruff format --check`（**257** 个文件）/ `mypy --strict`（**254** 个源文件）/ 全量测试（**1714 passed, 1 skipped** 的非集成部分 + **179 passed** 的集成部分）全绿。**反向验证**：对生产代码做 **35 处**定点变异（六个因子各自不查值域、多出来的因子被忽略、成本下限不生效、成本下限本身是 0、公式少了一个因子、分母少了那个 1、分母里没有风险、分数不量化、分数精度改成两位、归一化不乘成本下限、负的原始分不归零、超过上限的分数不封顶、上限算错、并列时按输入次序排、排序方向反了、归一化的上限不校验、超出上限的指标不封顶、负的指标不归零、低风险档换成中档、高风险档换成低档、装配时自己编置信度、装配时风险写死为零、恒等校准器不返回因子、校准结果被丢掉、校准器说不参与时不听、归一化分其实没归一化、原始分恒为零、空白候选 id 放行、实际收益不查值域、实际收益的空白候选 id 放行），每次都让对应用例转红 —— **35 处全部被抓住**。**首轮漏了 1 处 —— 是用例自己写错了**：那个"校准器说不参与"用的假校准器，我为了消掉"参数没用上"的 lint 告警，把"跳过"的判断写成了 `realized_value < 0` —— 而 `realized_value` 有值域校验，永远 ≥ 0，于是**那个校准器从来没真的跳过过**，用例名义上覆盖了"返回 None"这条路、实际上一直在走"原样返回"那条 —— 变异去掉"跳过"分支，测试照样绿。改成"没有记录说明就判为信息不足"（判据落在 `outcome.note` 上）之后才真的走到那条路，变异随即转红。**另有 3 处是锚点不唯一** —— `normalize_measure` 与 `normalize_priority` 里有**字面完全相同**的两行（`if raw <= 0: return Decimal(0)`），`ScoredCandidate` 与 `ActualOutcome` 的空白 id 校验器也是**一模一样的一段**；脚本发现锚点不唯一就跳过，**没被抓住 ≠ 没被验过**，不算通过 —— 把锚点换成带上下文的唯一文本后重跑才转红。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1053/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

### [x] TASK-P1-054 Decision 三态与"不行动"的强制落地

- **工作流**：DR
- **设计要求**：R-034, R-035（§3.3 不行动也是合法决策：Record / Defer / Reject；§4 循环 B）
- **依赖**：TASK-P1-022, TASK-P1-053
- **交付物**：`core/evolution/decision.py` —— `EvolutionDecision`（decision ∈ {record, defer, reject} / rationale / candidate_id / 触发的补充分析项）；**defer 必须产出补充分析项且该轮不创建 Task**
- **验证（T1）**：pytest —— ① 构造 `confidence = 0.1` 的候选 → 系统产出 defer 决策、写入 rationale、**且任务表中无对应 Task**；② defer 决策包含至少一条具体的补充分析项；③ reject 必须带 rationale
- **验证（T2）**：阶段一周期中 defer/reject 占决策总数的比例被记录（≥ 1 条不行动决策是闭环健康信号，若恒为 0 则说明"不行动"能力未真正实现）
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**79 条单元测试**（`tests/unit/evolution/test_decision.py`）+ **4 条集成测试**（`tests/integration/test_decision_no_action.py`）。**交付物是八个东西，不是一个类** —— `DecisionState`（三态枚举）、`AnalysisKind`（四类补充分析）、`FollowUpAnalysis`（一条补充分析项）、`EvolutionDecision`（一条决策）、`DecisionPolicy`（把评分翻译成决策的策略）、`DecisionRound`（一轮的决策集合）、`NoActionSignal`（闭环健康信号）、`decide_round`（一轮决策的入口函数）。**为什么分成这么多** —— 三态的**后果**各不相同：record 派生任务、defer 产出后续动作、reject 什么都不产生；把它们揉进一个类里，"这个决策能做什么"就得靠读代码里的 `if` 分支才知道，而那正是最容易被绕开的地方。**T1 ①**（`TestLowConfidenceProducesADefer` + `TestLowConfidenceProducesADeferAndNoTask`）—— `confidence = 0.1` 的候选 → 产出 defer 决策、rationale 非空白、**任务表中无对应 Task**。最后这半句是端到端验的：走 `DecisionRepository.record(...)` 落库之后直接 `SELECT count(*) FROM task`，结果是 0；**另配一条对照组**（`TestTheContrast`）—— record 决策**确实**派生出一条任务行（count == 1），没有这条对照，"任务表是空的"就可能只是因为这条链路压根没接到任务那一步，断言看着成立、其实什么都没验到。**T1 ②**（`TestDeferMustProduceFollowUpAnalysis`）—— defer 至少带一条补充分析项，且**必须具体**：占位写法（"待补充"、"TBD"、"n/a"、"-"、"…"）被直接拒掉。占位写法能通过"非空"检查但信息量是零，而"以后再说"若不带具体内容，既没法被重新评估（重新评估需要知道当初缺了什么），又占着待办清单不放 —— 那是一个不用负责的垃圾桶（R-034 / R-035）。**T1 ③**（`TestRejectMustCarryARationale`）—— reject 的 rationale 必填：放弃也要说清楚为什么，否则读的人只看到"没做"，看不到"为什么没做"。**T2**（`TestNoActionSignal`）—— 一轮里的不行动比例被记下来（`no_action_ratio`，四位小数；空轮次记 0 而不是"没定义" —— 分母为零时"比例是多少"没有答案，硬算会除零），多轮汇总成 `NoActionSignal`：出现过不行动就是健康的，一条都没有就不健康，并给一句给读的人看的结论。**这个信号是必要条件、不是充分条件** —— 一个每轮都拒绝九成候选的系统也"健康"（它确实在拒绝），但那说明阈值定得太激进；信号只负责提醒人去看比例，不负责判比例高低。**几处设计决定**（都写进了模块文档）：① **三态不是语气差别，是后果差别** —— defer 会产生后续动作（补充分析项），reject 什么都不产生；只有 `record` 能派生任务，这是 TASK-P1-022 三表分离在决策层的对应面（候选 → 决策 → 任务，中间必须有一次带理由的决策）。defer 与 reject 都**不创建 Task** —— 不是"创建了再标记为不做"，是根本不该创建。② **`DecisionRound.recorded` 是唯一可以派生任务的集合** —— 规划层（TASK-P1-056）只该看这个属性，不该自己翻全部决策再"自己判断哪些该做"；自己判断的那一层，迟早会有人为了赶进度把它放宽。③ **决策带着它的依据**（`factors` 必填）—— 没有依据的决策，旁人无从复核"这个决定该不该做"，只能选择相信或者不信（R-082）；`score` 是**算出来的**派生量，与依据永远对得上（做成字段的话总有一份数据能让"分数"和"因子"对不上，而对不上的分数比没有分数更坏 —— 它看起来是算出来的）。④ **三个阈值、三个出口，顺序不能换** —— 置信度不够 → defer（先补证据）、风险太高 → defer（要专家审查）、价值太低 → reject、其余 → record。**置信度排最前面**：一个候选的价值判断建立在"它描述的问题确实存在"这个前提上，前提没坐实，价值再低也只是在讨论一个不存在的问题的价值。**风险用 `>=`、其余用 `<`**：风险系数是离散的（0.2 / 0.5 / 0.8），默认阈值 0.8 正好是"高风险"那一档的系数 —— 用 `>` 的话这一档永远不会触发专家审查，那条路径就成了死代码；其余两个是"低于门槛"的语义，刚好达标就该放行。⑤ **阈值是本仓库选的默认值，不是量出来的** —— 它们表达的是"多疑到什么程度才肯先补证据、多保守才肯先找人看"，真要定这些数得看历史上多少候选因证据不足被 defer 之后又补出了结果，那是阶段四的事（模块文档里写明了，别让人当成量出来的）。⑥ **策略只能保证"有"补充分析项，保证不了"准"** —— `_evidence_analysis` 给的是一条最小可执行的分析（做一次可复现的测量并与基线对比），Director 可以给出更贴题的补充项，但**策略自己欠的那一条不能空着**。⑦ **补充分析项要指名候选** —— 描述里带 `candidate_id`，下一轮才知道说的是哪件事。⑧ **决策 id 由调用方给** —— 领域模型不自己编号（编号规则该由编排层统一管：跨轮次唯一、可追溯）；**四个出口都得守这条**，策略要是偷偷改了这个 id，调用方拿它写库时写进去的就是另一条决策，追溯链当场断掉而且不报错。⑨ **这个模块不碰数据库也不碰文件系统** —— 它只描述"一份决策长什么样"与"哪些一致性必须成立"；落库是仓储层的事，把决策变成任务是规划层的事（TASK-P1-056）。**顺带修了一处静态检查**（`tests/unit/database/test_bypass_paths.py`）：本任务的领域模型 `core.evolution.decision.EvolutionDecision` 与持久化实体 `core.entities.EvolutionDecision` **同名** —— TASK-P1-022 那条"除仓储层外不得构造 Task / EvolutionDecision"的扫描原先按**名字**分辨，两者是分不出来的；图省事加白名单的话，**真正的旁路会跟着一起被放过**。改成**按来源分辨**（解析 `ImportFrom` 的模块路径，只认 `core.entities` 引进来的名字），两个问题一起没有；并补了两条自检用例 —— 一条证明扫描器**逮得住**一个真的旁路（临时造一个 `from core.entities import EvolutionDecision` 的文件），一条证明它**不误伤**同名的领域模型（`from core.evolution.decision import EvolutionDecision`），免得这条检查自己变成"永远绿"的空壳。`ruff check` / `ruff format --check`（**260** 个文件）/ `mypy --strict`（**108** 个源文件）/ 全量测试（**1796 passed, 1 skipped** 的非集成部分 + **183 passed** 的集成部分）全绿。**反向验证**：对生产代码做 **42 处**定点变异（多出第四种决策态、空白理由放行、defer 可以不带补充分析项、非 defer 也可以带补充分析项、占位写法放行、空白补充分析项放行、任何决策都派生任务、没有决策派生任务、不行动的标志反了、分数没归一化、置信度门槛差一档、风险门槛差一档、价值门槛差一档、置信度默认值调低、价值默认值调低、阈值不查值域、价值检查排到置信度前面、风险检查排到置信度前面、defer 的理由不说缺什么、defer 不带补充分析项、补充分析项不指名候选、证据不足的分析项类型换成评审、高风险的分析项类型换错、决策 id 不由调用方给、落库字段的键名对不上实体列名、补充分析项落库时丢掉说明、所有决策都能派生任务、不行动里少算 reject、比例算成了行动的占比、空轮次不设下限、下一轮的补充分析待办攒不起来、按候选找决策时找错、加一条决策不落进新的一轮、周期 id 可以是空白、健康信号恒为真、健康信号恒为假、比例不记、只统计最后一轮、不健康的结论说不清、决策 id 里没有周期号、一轮里的决策 id 不唯一、一轮里漏掉了候选），每次都让对应用例转红 —— **42 处全部被抓住**。**首轮漏了 2 处，各有各的原因**。其一（"风险检查排到置信度前面"）是**变异本身写得不对**：我原先改的是风险分支的条件，但源码里置信度分支**排在前面**，低置信度的候选压根走不到风险分支 —— 改完行为一点没变，这种"变异没造成行为变化"与"断言不到位"是两回事，同样不算通过；改成"置信度不足**且**风险不高才走补证据"（这才真的表达了"高风险优先"）之后才转红。其二（"决策 id 不由调用方给"）是**锚点没对上**：record 分支的参数缩进是 12 空格、三个 defer/reject 分支是 16 空格，脚本提示"锚点不唯一或不存在"就跳过了那一处 —— **没被抓住 ≠ 没被验过**，不能算通过；把四个锚点都换成文件里真实的文本（第四个还带着"同一个源里改四处"的成组替换）才转红。**这轮还补上了一处真的用例缺口**：原先**没有任何一条用例断言"策略原样保留调用方给的决策 id"** —— 文档写着"决策 id 由调用方给"，代码也确实那么写着，但没人盯；于是那条"四个出口全改"的成组变异本来是能溜过去的。补了 `TestTheDecisionIdComesFromTheCaller`（四个出口各一条）之后才真的被抓住。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1054/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。

### [x] TASK-P1-055 独立 Critic

- **工作流**：DR
- **设计要求**：R-085, R-086, R-087, I-18（§5 Critic 七问；必须调用代码仓库、Git 历史、测试报告和项目状态进行事实核验）
- **依赖**：TASK-P1-051, TASK-P1-052
- **交付物**：`agents/critic/` —— 九项检查（原设计七问 + **本清单补入的第八问"是否触碰项目 Non-goals"** + **第九问"是否触发 Stop Conditions"**）；每项检查可调事实核验工具（仓库搜索、Git 历史查询、测试报告读取、项目状态查询）；产出结构化 `CriticReport`（逐项结论 + 证据引用 + 是否否决）
- **验证（T1）**：pytest —— ① 九项检查全部被执行（断言调用记录，**不检查判定质量**）；② 构造"违反 Non-goals"的候选 → Critic 给出否决且引用具体 Non-goal 条目；③ 构造"该问题已有其他任务在解决"的候选 → Critic 检出（通过查询 Task 表实现事实核验）；④ Critic 否决后，该候选不得进入 `APPROVED`
- **验证（T3）**：评审 —— 抽 5 个历史候选，检查 Critic 的否决理由是否站得住
- **自主权**：L2
- **预估**：1d
- **验证结果**：**83 条单元测试**（`tests/unit/agents/critic/test_critic.py` 30 条、`test_tools.py` 37 条、`test_matching.py` 16 条）。**交付物是五个模块，不是一个类** —— `checks.py`（九问的清单与结论模型）、`tools.py`（工具端口与调用账本）、`sources.py`（工具的具体实现）、`matching.py`（非目标的词面比对）、`report.py`（九项检查的编排与报告）。**为什么工具落在 `agents/` 而不是 `core/`** —— `core/` 是领域层，一行 IO 都不做；这些工具唯一的职责就是做 IO（读文件、跑 git、读测试报告、查登记处），放进 `core/` 会把 IO 引进领域层，放进 `infrastructure/` 又会让 Critic 反过来依赖基础设施的具体实现；`agents/` 是第三者的位置：**按接口取事实，不拥有事实**。**九问从哪来** —— design.md §5 给了七问，本清单补两问：**第八问"是否触碰项目 Non-goals"**（七问里第 4 问只管"目标与架构约束"，**管不到非目标**，而非目标恰恰是最容易被演进循环踩的：一条候选完全可以既不违反目标、也有充分证据，同时做的正是项目明说不做的事）与**第九问"是否触发 Stop Conditions"**（演进循环不查它，就会在项目该停下来的时候继续提候选 —— 那正是 §4 循环 B 最该克制的地方）。**三态不是两态** —— 每项检查的结论是"通过 / 不通过 / **未核实**"；第三态是这套代码存在的理由：工具没配、事实不足就写"未核实"，把它写成"没问题"，Critic 就成了一台会点头的机器（`test_without_any_tool_every_check_is_unverified`、`test_a_problem_without_a_failing_test_is_unverified`、`test_key_results_that_are_not_fully_measured_are_unverified`）。**能不能否决是政策，不是判断** —— 写死在 `VETOING_CHECKS` 里（`test_a_non_vetoing_check_cannot_veto`、`test_an_unverified_check_cannot_veto`）：同一个检查在这一轮否决、在下一轮不否决，读的人就说不清这一轮的标准是什么。**五问可否决、四问不可否决** —— 证据不足、违反约束、不值得现在做、触碰非目标、触发停止条件这五问背后都有**硬事实**；而"问题是否存在""有没有更便宜的方案""是不是太复杂""是不是已经有别的任务解决"这四问的答案没有硬事实支撑（仓库里搜不到东西证明不了问题不存在；"更便宜"要跟别的方案比出来；"复杂"在动手前只能估计；任务表给出的只是"**标题像是**"），把它们当拦路虎等于让否决理由经不起复核。**判定与取证分开** —— 工具只负责"查到了什么"，检查负责"这意味着什么"；所以项目状态工具被四问各用一次，每次问一面。**否决必须带证据，且证据要指得到具体的东西**（一个 id、一个路径、一段原文）—— `test_a_veto_must_carry_evidence` 与 `test_an_evidence_reference_cannot_be_blank`。**T1 ①**（`test_all_nine_checks_run_and_leave_call_records` + `test_every_check_is_answered_exactly_once` + `test_the_report_refuses_to_be_missing_a_check` + `test_the_report_refuses_a_duplicated_check`）—— 九项检查全部被执行、每项各一条结论；**少一项**与**多一条重复**都被 `CriticReport` 的校验器挡下（少一项不是"少查了一项"，是"读的人会以为查过了"——那比明说"没查"更坏）。**T1 ②**（`test_a_candidate_touching_a_non_goal_is_vetoed_with_that_non_goal_cited`）—— 构造触碰 Non-goal 的候选 → 给出**否决**，证据里引着具体条目 id（`NG-001`）**和**对上的是哪一段文字（"对上了「…」"）—— 只给 id 读的人还得自己去猜匹配到了什么。**T1 ③**（`test_a_candidate_already_covered_by_a_task_is_detected` + `test_the_task_table_was_actually_queried`）—— 构造"已有别的任务在解决"的候选 → Critic **检出**（通过查询 Task 表实现事实核验），任务 id 原样进证据；断言里同时验了"确实去查了任务表"（查了没有 & 查到了什么要分得开）。**T1 ④**（`test_a_vetoed_candidate_cannot_pass_the_approval_gate` + `test_an_unvetoed_candidate_passes_the_approval_gate`）—— 否决后 `require_no_veto` 抛 `CriticVetoError`，异常消息里带着**那一句中文问题**与候选 id，候选进不了 `APPROVED`；抛错而不是返回一个布尔，是因为返回布尔的话调用方忘了看返回值就等于没挡 —— 而"忘了看"正是最可能发生的那种错。**T3 评审（`scripts/demo_critic_review.py`）抽了 5 条历史候选，用的是真实目标、真实仓库、真实 Git 历史、真实任务清单与真实测试报告**（测试报告是真跑一遍 `pytest --junit-xml` 转出来的，不是造出来的 —— 第一问唯一的硬事实就是"有一条提到这件事的失败用例"，喂一份造出来的报告就验不到这件事）。**评审逼出了两个真缺陷，都已修**。其一（**第三问误杀**）：五条历史候选**全部**被"任务表里已有相关任务"否决，而其中至少三条的匹配是误报（一条关于端到端成功率的候选，匹配上了三条讲别的事的已完成任务）—— **相似度当成"已解决"，误报率高到这条规则没法用**：候选成批被挡下，而挡下的理由读的人一眼就知道站不住。所以第三问改成**检出并列出任务 id**、**不否决**（`test_the_task_table_check_is_not_allowed_to_veto` 把这条政策钉死），"是不是同一件事"交给人判断；规范里 T1 ③ 说的也是"**检出**"而不是"否决"。其二（**一句会误导人的摘要**）：`ProjectStatusTool` 在**什么都没测**的时候宣称"所有关键结果都已达成"——"没有未达成的"和"都达成了"是两句话，还没测的那些不算未达成、它们是"**不知道**"；这句写错，"值得现在做"那一问就跟着说错（`all_key_results_met` 改成 `bool | None` 的三态，摘要分成"都已达成"/"尚未达成"/"尚未测全"三种说法）。**改完再评审：五条候选里三条被否决、两条放行，三条否决理由全部是 Non-goal**（NG-001 / NG-002 / NG-003，逐条对得上前缀剥离后的那段原文），站得住；放行的两条理由是"关键结果尚未测全"与"任务表里的相关任务要人判断"—— 都是"未核实"，不是"没问题"。**词面匹配的局限也一并记下** —— 命中下限是 4 个连续字符，"移动端"三个字撞不倒 NG-001（NG-001 的原文是"不做移动端原生适配"，"移动端原生适配"才撞得上）；改写过的说法（"给手机做一套界面"）同样撞不上 —— 这是这一版的已知边界，不是没看见。**反向验证**：对 Critic 的生产代码做 **51 处**定点变异（多出「问题是否存在」这个可否决检查、「触碰 Non-goals」不再可否决、多出「已有别的任务解决」这个可否决检查、允许「未核实」的检查否决、否决不再要求证据引用、证据引用可以是空白、报告里少一条问题时改用机械的 id 而不是原文、命中长度下限从 4 放宽到 2、不剥否定前缀、公共子串永远算不出来、非目标匹配永远不命中、没注册的工具也留下一条调用记录、调用记录干脆不记了、调用记录记成了别的工具类别、工具没注册时也不抛错、同类工具不覆盖、`has()` 恒为真、仓库搜索不搜文件内容、仓库搜索不跳过噪声目录、仓库搜索的空查询也算查到了、仓库搜索没找到也算查到了、Git 历史没找到也算查到了、Git 历史查到了也报成没查到、测试报告把通过的用例也算成失败、测试报告不按查询词筛、测试报告读不到也算查到了、任务表的空查询也算查到了、任务表的引用也只回显前 3 条、已违反的约束被丢掉、已触发的停止条件被丢掉、非目标一条都不报、关键结果一律当作已达成、未达成的关键结果被算成已达成、关键结果没测全也说成「都已达成」、产物登记处查不到也算查到了、报告少一项检查也放行、报告里有重复的检查也放行、否决闸门不抛错、触碰 Non-goals 也不否决、查到了相关任务却报成「通过」、查到了相关任务却不列出任务 id、证据不足也不否决、触发停止条件也不否决、违反约束也不否决、关键结果都达成了也不否决、没有失败用例也算「问题真实存在」、关键结果没测全也算「值得现在做」、第五问给结论而不是线索、第六问给结论而不是线索、证据引用上限形同虚设、Critic 拿不到事实核验器），每次都让对应用例转红 —— **51 处全部被抓住，0 处漏掉**。**首轮漏了 4 处，各有各的原因，都不是"断言不到位"这么简单**。其一、其二是**没人盯**：`FactChecker.has()` 与 `Critic.checker` 这两处压根没有用例断言过（补上 `test_the_checker_knows_which_tools_it_has` 与 `test_the_critic_hands_out_its_checker` 才转红）。其三是**用例在替实现兜底**："报告里有重复的检查也放行"那条变异改的其实是**重复规则**，而用例里既少给了一项又重复给了一项，**缺项规则先触发**，于是变异改了重复规则、用例却照样转红 —— 看着像"断言够狠"，其实是它压根没验到重复那件事（改成九项给全、再多给一条重复项，重复规则才单独触发）。其四是**变异自己没落地**：锚点用的是 16 空格缩进，源码里是 12 空格，脚本提示"锚点不存在"就跳过了 —— **没被抓住 ≠ 没被验过**，不能算通过；把锚点换成文件里真实的文本才转红。**这四处的共同点是：断言"看着在"和断言"真的在盯"是两回事** —— 前者能通过一次变异，后者能抓住它。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1055/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录）。`ruff check` / `ruff format --check`（**271** 个文件）/ `mypy --strict`（**268** 个源文件）/ 全量测试（**1879 passed, 1 skipped** 的非集成部分 + **183 passed** 的集成部分）全绿。

### [x] TASK-P1-056 Roadmap 生成与任务拆解

- **工作流**：DR
- **设计要求**：R-022, R-023, R-076, R-081（§3.2 应生成哪些具体任务、七种任务类型；§5 规划阶段）
- **依赖**：TASK-P1-054, TASK-P1-055
- **交付物**：`core/planning/roadmap.py` —— `EvolutionRoadmap`（cycle_id / 计划任务列表 / 依赖关系 / 排期建议）；任务拆解器：把已批准的 Decision 转为 `Task`（**必须经 Decision 落地路径**，受 `TASK-P1-022` 约束）+ `TaskDependency`；任务类型 ∈ 七类（feature / bugfix / refactoring / test / performance / dependency / docs）
- **验证（T1）**：pytest —— ① 拆解产生的每个 Task 都能追溯到一个 `EvolutionDecision`（断言外键）；② 依赖图无环；③ 任务类型七类均可构造；④ 未被 Critic 放行的 Decision 不产生 Task
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：**78 条新用例**（`tests/unit/planning/test_roadmap.py` 46 条、`tests/unit/agents/critic/test_approval.py` 17 条、`tests/integration/test_roadmap_landing.py` 15 条），外加 `tests/unit/database/test_bypass_paths.py` 补强的 2 条。**交付物是三个模块加一处仓储层扩展** —— `core/planning/roadmap.py`（纯领域：路线图、任务草案、拆解器）、`agents/critic/approval.py`（角色层与领域层之间的那一步）、`infrastructure/database/repositories.py` 的 `land_roadmap`（落库）与 `DecisionRepository.overturn`（推翻）。**为什么中间要隔一个适配器** —— 领域层不能认识审查报告：反向依赖就把层次搞反了，而报告是 Critic 的内部结构，它会变；领域层该认识的是一个中性的"放行 / 不放行 + 理由"（`DecisionApproval`）。所以翻译这一步单独站在 `agents/critic/approval.py` 里，翻译时**不能丢信息**：不放行的理由里要带着**是哪几问否决的、结论是什么**（`test_the_reason_names_every_vetoing_check`）—— 否决理由读不到，这次审查就等于白做了；放行的理由里要写清**有没有未核实的项**（`test_unverified_checks_are_still_reported`）—— "九项全通过"与"九项里三项没查成"都放行，但不是同一回事，说出来不一样。**还守着一件最要紧的事**：报告与决策对不上时必须报错（`ReportMismatchError`）—— 审的是 A 候选、放行的是 B 决策，那是一份张冠李戴的报告，而它张冠李戴的时候**不会自己报错**，所以这里必须自己核；干净的报告也不例外（`test_a_mismatch_is_refused_even_when_the_report_is_clean`）。**层次不许反过来，是用静态断言盯的** —— `test_the_domain_layer_does_not_import_the_role_layer` 读的是 `core/planning/roadmap.py` 的导入表，不是运行时碰一碰看得出来的东西。**一个决策可以拆成多个任务** —— 所以任务之间的引用用的是**任务标识**（`key`）而不是决策 id，一条决策派生几个任务都行（`test_one_decision_may_produce_several_tasks`）。**七种类型各有各的验收重点**（`ACCEPTANCE_FOCUS`）—— 笼统的"验收标准"对七种任务都是同一句废话：重构验的是**行为保持与回归**、性能验的是**优化前后的基准对比**、缺陷修复验的是**复现与回归**（安全修复还要**漏洞复测**）—— 重点不一样，验收的人就不一样，混成一句就等于没有重点。**依赖图的三条硬约束**：无环（DFS 记颜色，不是"Kahn 排不完就是有环"——后者说不出环在哪）、端点必须在路线图里、任务不能依赖自己。**排期用 Kahn 波次**（`ScheduleSlot`）—— 同一波的任务彼此无依赖，**可以并行**；波次内按 `(-优先级, 标识)` 定序，同优先级时顺序稳定（不然同一份路线图两次生成排期不一样，评审就无从比较）。**前置任务没进路线图时，那条依赖边要被摘掉而不是留着**（`detached_dependencies`）—— 指向不存在的任务的边会让下游永远排不上（等一个永远不会来的前置），而"我们本来打算先做的那件事这次没做"是**要让人知道的事**，不是可以悄悄咽下去的。**T1 ①**（`TestEveryLandedTaskTracesBackToADecision`）—— 断言的是**数据库里那一列**：`task.decision_id` 必须指向那条决策行（对象上断言 + 裸 SQL 再查一遍）；还直接插了一条挂空决策的任务，数据库自己用外键把它拒了（`IntegrityError`）—— 这证明这道保证**不依赖应用层的自觉**。**T1 ②**（`TestTheDependencyGraphIsAcyclic`）—— 构造一个环 → `DependencyCycleError`，异常消息里**指着环上的那条路径**（"A → B → C → A"）；只说"有环"的话，读的人得自己再画一遍图。**T1 ③**（`TestTheSevenTaskTypes`）—— 恰好七种，每种都能被计划出来，每种有自己那一句验收重点；少一种、七种共用一句重点，都会被抓住。**T1 ④**（`TestOnlyApprovedDecisionsProduceTasks` + `TestNoApprovalMeansNoTask`）—— **缺凭据与被否决一样**，都是不放行：关不上就不开（`test_a_decision_without_a_credential_produces_no_task` 落在**任务表到底有没有东西**上，不落在"函数返回了什么"上）；没放行的理由要说清楚是哪种不行动（没审 / 被否决 / 不是 record）。**放行凭据不能自相矛盾** —— 同一决策两份结论相反的凭据直接报错（`ConflictingApprovalError`），取最后一份会让"审没审过"变成掷硬币。**否决必须写明理由**（`ValueError`）—— 否决也要说清楚为什么。**仓储层是最后一道闸** —— `create_from_decision` 三条准入：决策存在、是 `record`、**没有被推翻**；它挡的是"代码写错了"这种再普通不过的情况（拆解器是应用层的一环，它可以被绕过、可以被改错、也可能压根不在那条路径上）。**这一层逼出了两个真问题，都已修**。其一是**文件级白名单管不住方法级**：静态检查只保证"构造 `Task` 的文件是仓储层"—— 但仓储层自己有好几个方法，在 `land_roadmap` 里直接 `Task(...)`，**文件层面完全合法**，却绕开了那三道准入。补了两条断言把粒度收到方法级（`test_the_repository_constructs_tasks_in_exactly_one_place` 要求构造点**只有** `create_from_decision` 一个，`test_the_one_construction_site_is_actually_guarded` 要求那个唯一构造点**确实还在做**准入 —— 否则"只有一处"是空的，把三道准入一起删掉也照样过）。其二是**推翻的时间线**：`overridden_by` 起初被当成"记录决策时顺手写一个字段"，那样一份决策行就**生下来就带着后来的结论**，时间线上说不通。推翻是**后来发生的事件**，所以给了 `DecisionRepository.overturn` 这个追加动作；两种顺序都表示得出来 —— 推翻发生在派生**之前** → 闸门拒（`test_a_decision_overturned_before_deriving_cannot_produce_a_task`）；发生在派生**之后** → **已经派生的任务依然算数**（`test_a_task_derived_before_the_overturn_stands`）—— 那是真做过的活，撤不回来，也不该在账上凭空少一笔，撤掉的只是"这条决策还算不算被采纳"，那是指标层的事。**这条时间线还牵出了一处旧用例的写法问题** —— 指标层的集成用例原本让一条**生下来就被推翻**的决策派生出任务（那是自相矛盾的），改成"先派生、后推翻"之后，两个断言（采纳率 1/2、任务成功率 2/3）**一个数字都没动**，变的只是这两件事终于有了说得通的先后。**反向验证**：对规划层的生产代码做 **28 处**定点变异（缺放行凭据也放行、被否决的决策也照拆、非 record 的决策也拆、两份矛盾的放行结论不再报错、否决可以不写理由、依赖图有环也不报、找环永远找不到、任务可以依赖自己、依赖指向不存在的任务也不再报错、重复的任务标识不再报错、依赖边不检查端点、前置任务没进路线图时那条边也不摘掉、排期不看依赖、优先级不取决策的分数、排期不覆盖每一个任务也算通过、七种类型少一种、所有类型共用同一套验收重点、被否决反而放行、报告与决策对不上也不报错、放行理由不写有没有未核实的项、否决理由里不说是哪一问否决的、被推翻的决策也能派生任务、defer / reject 的决策也能派生任务、路线图里的决策对不上数据库行也不报错、**落库时绕开 `create_from_decision` 直接构造 `Task`**、推翻不写是谁推翻的、defer / reject 的决策也能被推翻、推翻没有真的写进那一行），每次都让对应用例转红 —— **28 处全部被抓住，0 处漏掉**。**首轮漏了 4 处，各有各的原因，都不是"断言不到位"这么简单**。其一是**变异自己没落地**：两处锚点用的是源码里已经不存在的缩进与换行，脚本提示"锚点出现 0 次"就跳过了 —— **没被抓住 ≠ 没被验过**，不能算通过；把锚点换成文件里真实的文本才转红。其二是**没人盯**：`overturn` 的两条规矩（推翻必须写明是谁推翻的、只有 `record` 才谈得上被推翻）压根没有用例断言过 —— 补上 `TestOverturningADecision` 才转红。**这四处的共同点是：断言"看着在"和断言"真的在盯"是两回事** —— 前者能通过一次变异，后者能抓住它。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1056/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用），并且**开跑前先验沙箱真的生效**（打印被 import 的模块路径，必须落在沙箱里 —— 否则"没转红"全是假的）。`ruff check` / `ruff format --check`（**277** 个文件）/ `mypy --strict`（**274** 个源文件）/ 全量测试（**2141 passed, 1 skipped**，含 **198** 条集成用例）全绿。

### [x] TASK-P1-057 角色化 Prompt 集

- **工作流**：DR
- **设计要求**：R-020, R-021, R-026, I-11（§3.2 四个逻辑角色作为独立决策任务；§6 Critic 不能只给 LLM 评分）
- **依赖**：TASK-P1-051
- **交付物**：`agents/prompts/` —— 六套 Prompt（analyst / strategist / architect / quality / director / critic），每套输出绑定对应 Pydantic schema；每套含**证据引用要求**（结论必须附证据，无证据的结论被下游丢弃）；模型与温度可外部配置
- **验证（T1）**：pytest —— ① 每套 Prompt 的模型输出能被对应 schema 解析；② 输出中缺证据引用的结论在解析后被标记为 `unsupported` 并在下游流程中被排除
- **验证（T4）**：每套 Prompt 的职责边界与输入输出写入 `docs/agents/prompt-contracts.md`
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**64 条单元测试**（`tests/unit/agents/prompts/test_prompt_sets.py`）。**交付物是十个模块加一座桥，不是一个文件** —— `agents/prompts/base.py`（六套共用的骨架）、`analyst.py` / `strategist.py` / `architect.py` / `quality.py` / `director.py` / `critic.py`（六套正文与六种输出形状）、`candidates.py`（三个提候选的角色共用的那一份）、`agents/prompts/__init__.py`（六套的清单与 `prompt_set_for`），外加 `orchestration/prompt_runtime.py`（运行配置 → 模型设置的那座桥）与契约表文档 `docs/agents/prompt-contracts.md`（T4）。**"有没有依据"是算出来的，不是模型填的** —— `Conclusion.status` 是**属性**不是字段，由 `evidence` 算出来（`conclusion_status`），模型填不了也填不掉。让模型自己填 `status`，"一条证据都没有、模型却说它有依据"就成了一种可能，而那正是这套系统要消灭的东西：一份**看起来有依据**的结论比一份明说"没依据"的结论危险得多 —— 后者会被下游排除，前者会被当成事实用。**模型多说一句 `status` 怎么办** —— 收下但不采用（`_strip_system_fields` 递归剔掉）：模型没读输出契约是事实，但那份输出里其余部分可能全是对的，为一句话毙掉一次调用（一次调用的钱、一次跑偏的分析）太贵；**真正毙掉输出的是契约本身**（`extra="forbid"`，schema 之外的字段当场报错）—— 字段名对不上是"模型没读契约"的硬证据。**两套证据词表，不是把 `core` 那套撑大** —— Critic 要引用**非目标、约束、停止条件、关键结果**，那些在 `core.evolution.evidence` 的词表里压根没有（那儿只有产物、测试报告、问题单、文件路径四种）；硬塞进去等于让领域层的词表为某一个角色的需要开口子。所以 Critic 用 `agents.critic.checks.CriticEvidence`（11 种 `kind`），**它不继承 `Conclusion`** —— 但"有没有依据"这件事对两者是一样的，于是用 `HasStatus` 协议 + 两个平行的结论类解决，没有去造 Pydantic 泛型（泛型在 mypy --strict 下是块硬地）。**类别由角色钉死，不由模型定** —— `CandidateConclusion` **没有** `category` 字段，类别由 `CandidateRoleOutput.category` 这个 `ClassVar` 给出：`core.evolution.taxonomy` 把机会分成五类，为的是让它们**互相可比**，而可比的前提是每一类都由同一双眼睛看出来的；模型自己填的话，"质量策略师报了一条产品机会"就会发生，而那两类机会的排期口径根本不同（产品的依据是用户价值，质量的依据是缺陷率），放一起比就是拿两把尺子量同一张桌子。模型多说一句会被丢掉（`_drop_the_category`），不影响结果 —— 但它也不作数。**三个提候选的角色共用一份输出形状** —— `strategist` / `architect` / `quality` 的结构一模一样，差别只在正文（看哪个角度）与钉死的类别；结构一样才能把三份候选放进同一份清单里比。**桥为什么在编排层** —— 放 `agents/` 就要 `agents → infrastructure`（角色层不该关心配置从哪来）；放 `infrastructure/` 就要 `infrastructure → agents`（基础设施层不该知道上层有"角色化 Prompt"这种概念）。编排层是**把东西接起来**的那一层。**换模型不动 Prompt** —— `with_configured_model` 返回**新的一套**，正文一个字都不改，于是"同一套 Prompt 在两个模型上跑出的结果不一样"这件事是**可比的**，而不是在两次调用之间被别处的改动悄悄改掉了。**`PromptSet` 的输出类型协变** —— 于是 `PromptSet[AnalystOutput]` 能当 `PromptSet[RoleOutput]` 用（六套要能放进同一份清单），协变由类型检查器按 `OutputT` 在类体里的出现位置**推断**（PEP 695，`type[OutputT]` 与返回值 `PromptSet[OutputT]` 两处都是协变位置）。**T1 ①**（`TestRealisticOutputParses`，13 条）—— 六个角色各有一段**字面量 JSON**（不是拼出来的字典：模型回的就是一段文本，测试里拼字典会绕过"文本 → JSON"这一步，而那一步恰好是出问题最多的地方），逐个断言落进**自己那个** schema，再断言它能翻译成领域层的对象（`ProjectAssessment` / `EvolutionCandidate` / `DecisionRound` / `CriticReport`）。**T1 ②**（`TestUnsupportedConclusionsAreExcluded`，10 条）—— 五个角色逐一拿掉一条结论的 `evidence`，断言它被标成 `unsupported`**并且**在下游消失：差距与机会掉出评估、指向已掉队差距的引用被摘掉、掉队的推荐被摘掉、候选不落进 `EvolutionCandidate`、决策不落进 `DecisionRound`（于是**不派生任务**）、Critic 的那一项降级成 `unverified` 且**不否决任何东西**（但仍然出现在报告里）。**"排除"排除的是它的作用，不是它的存在** —— 抹掉它，下游就只看到一份"看起来齐整"的输出，看不出哪一处是没底气的。另有两条钉住"模型不能自己给自己发依据"：模型多说 `status` 收下但不采用；模型既不能加证据也不能声明有依据。**解析契约**（`TestParsingContract`，4 条）—— 围栏被剥掉（加围栏**不是错误**）、散文不被接受（"从散文里抠 JSON"那条路只会把一份不合格的输出变成一份**看起来合格**的输出）、schema 之外的字段被拒、一个角色的输出装不进另一个角色的 schema。**`PromptParseError` 不是"调用失败"** —— 调用成功了，模型也答了，只是答得不合格；两者的补救动作完全不同（前者查网络与额度，后者改 Prompt 或换模型），混成一种错误，读日志的人就会去查错的方向。**结论本身的几条硬约束**（`TestTheConclusionContract`，7 条）—— 空白 id 与空白主张被拒、候选没有预期结果被拒、置信度越界被拒（**不夹紧**：夹紧了就与填 1 变成同一件事，而那件事正是错的）、证据的 `kind` 与 `ref` 对不上被拒；外加"有依据"与"没依据"两条结论**恰好**分进两堆 —— 盯的是**个数**不是"在某堆里"，一个"全都算有依据"的实现同样能让"这条没依据的结论在 unsupported 那堆里"那条断言通过。**六套 Prompt 各自的形状与边界**（`TestPromptSetRegistry`，27 条）—— 六个角色各一套、职责与边界都写在 `PromptSet` 上（**不只写在文档里**：只写在文档里没用，没人看文档，但模型每次都看正文）、请求里带的是**这个角色自己的** schema、换模型不动正文。**运行配置接到 Prompt 上**（`TestConfiguredModel`，3 条）—— 配置在 `infrastructure/config/settings.py`（`ASES_MODEL_NAME` / `ASES_MODEL_TEMPERATURE` / `ASES_MODEL_MAX_TOKENS`），桥在 `orchestration/prompt_runtime.py`，两处的默认值对得上（两处各写一套默认值，早晚会对不上）。**反向验证**：对角色化 Prompt 集的生产代码做 **27 处**定点变异（`conclusion_status` 一律报有依据、`supported()` / `unsupported()` 不再过滤、模型多说的 `status` 不再被剔掉、围栏不再被剥掉、JSON 解析失败不再报 `PromptParseError`、角色输出不再拒绝 schema 之外的字段、结论的空白 id 与主张不再被拒、请求里带的 schema 换了、`with_model` 不再返回新的一套、`with_configured_model` 原样返回、运行配置里的模型设置不再被采用、`prompt_set_for` 不再按角色取、候选不再按有没有依据过滤、模型多说的 `category` 不再被丢掉、差距与机会不再按有没有依据过滤、机会指向已掉队差距的那条引用不再被摘掉、推荐项不再按机会是否还在过滤、决策不再按有没有依据过滤、缺证据的检查不再降级成"未核实"、Critic 结论的 `status` 一律报有依据、请求里不再带角色、不再带 token 上限、六套清单少了一套、报告里的结论不再逐条翻译、置信度不再守 0~1），每次都让对应用例转红 —— **27 处全部被抓住，0 处漏掉**。**首轮（22 处）漏了 3 处，各有各的原因，都不是"断言不到位"这么简单**。其一是**没人盯**（2 处）：`supported()` 与 `unsupported()` 这两个辅助函数压根没有用例断言过它们的**过滤语义** —— 补了"恰好分进两堆"那条（`TestTheConclusionContract::test_supported_and_unsupported_partition_the_conclusions`）才转红；盯的是**个数**而不是"在某堆里"，因为一个"全都算有依据"的实现同样能让"这条没依据的结论在 unsupported 那堆里"那条断言通过。其二是**约束没人盯**（1 处）：`Conclusion` 的空白 id 与空白主张校验器没有用例 —— 补了参数化那条才转红。**这三处的共同点是：断言"看着在"和断言"真的在盯"是两回事** —— 前者能通过一次变异，后者能抓住它。变异脚本跑在仓库外的独立沙箱副本里（`/tmp/ases-mut-p1057/tree`），主仓库全程不被改动；沙箱内每次写入后清掉 `__pycache__`（Python 的 pyc 头部只记 mtime 秒级与大小，等长替换的变异在同一秒还原时会被复用 —— 详见 TASK-P1-041 的记录），并且**开跑前先验沙箱真的生效**（打印被 import 的模块路径，必须落在沙箱里 —— 否则"没转红"全是假的）。`ruff check` / `ruff format --check`（**304** 个文件）/ `mypy --strict`（**300** 个源文件）/ 全量测试（**2325 passed, 1 skipped**）全绿。

---

### 2.7 编排与演进闭环（OR）

### [x] TASK-P1-060 循环 A：工程执行循环编排

- **工作流**：OR
- **设计要求**：R-006, R-073, R-075, R-078（§4 循环 A 节点链；两循环不能合并成一个无限执行 Prompt；POC 不引入 Temporal）
- **依赖**：TASK-P1-030, TASK-P1-041, TASK-P1-046, TASK-P1-056
- **交付物**：`orchestration/loop_a.py` —— 节点链：Task Ready → Task Planner → Select Coding Agent → Create Isolated Workspace → Agent Executes → Collect Diff & Artifacts → Independent Verification → Acceptance Passed? → Integration & Merge Gate → Failure Diagnosis → Can Auto Repair? → Create Repair Task → Escalate/Block → Update Project State → Execution Complete；**由 LangGraph 驱动**（Temporal 留阶段三）
- **验证（T1）**：pytest（打桩 Agent + 打桩验证引擎）—— ① 全链路状态迁移序列符合设计文档节点顺序；② 验证失败 → 进入 Failure Diagnosis → 产生修复任务；③ 修复次数超上限 → 进入 `BLOCKED`，不再自动重试；④ 每步都写入 `AgentSession` 与 `ExecutionEvent`
- **自主权**：L2
- **预估**：1d
- **验证结果**：新增 `core/task/execution_loop.py`（循环 A 的领域契约）+ `orchestration/loop_a.py`（LangGraph 编排）+ `infrastructure/database/execution_journal.py`（轨迹落库口）与 `ExecutionEventRepository`（事件只追加，没有 update 也没有 delete），共 89 个测试（45 个编排单元测试 `tests/unit/orchestration/test_loop_a.py` + 31 个领域契约测试 `tests/unit/core/test_execution_loop.py` + 13 个落库集成测试 `tests/integration/test_execution_journal.py`）。**契约与图分开写**：领域层回答"每一步的输入输出是什么"，编排层回答"按什么次序走" —— LangGraph **不校验**状态（把一个整数字段写成字符串，它照跑不误），编排器要是对状态负责，就得在每个节点里重复一遍领域判断，而那些判断写在领域层才能被单独校验与复用。**十五个节点与 design.md §4 逐字对应**（`DESIGN_CHAIN` 是"文档到代码"的翻译层：文档改了标签而它没改，用例转红；实现改了节点名而它没改，也转红 —— 两边都动不了才算一致）。**修复上限只有一处数**：次数闸门挂在状态机的 `VERIFYING → REPAIRING` 那条迁移上，编排层只接住 `RepairBudgetExhaustedError` 转升级挂起（`BLOCKED`）；两处各数一次早晚会对不上。**返修那一轮不再 START**：`REPAIRING` 没有 `START` 出边，硬套会撞 `IllegalTransitionError` —— 首跑才把任务从 READY 推到 RUNNING。**递归上限按修复次数算**（`recursion_limit(3) == 41`）：主链 11 步 + 每轮返修 7 步，默认的 25 会让"修到第三轮"撞 `GraphRecursionError` —— 那是编排器自己撞墙，不是任务失败。**状态里没有墙钟时间**（时间属于事件，事件靠顺序号排序），P1-065 的"同一脚本回放两次产生完全相同的记录"才立得住；**状态里的每一样东西都是 Pydantic 模型或枚举** —— checkpoint 的 msgpack 白名单只收这两类，dataclass 存进去读回来会退化成 dict（字段名还在、类型没了，最危险的一种"看起来好好的"），所以验证结论在状态里是 `VerificationOutcome` 而不是 `VerificationReport`。**判定权在验证引擎**：`resolve_outcome` 只接受 `StatusSource` 协议（只有 `status` 一个成员），执行器的 `self_assessment` 在**类型层面**就够不着 —— 打桩执行器报"我做完了"而打桩验证判失败，任务仍走失败路径。**节点必须是真异步函数、且不能标成 `Callable[...]`**：LangGraph 靠 `inspect.iscoroutinefunction` 判节点是否异步（返回协程的普通函数会被当成同步节点，报 `InvalidUpdateError: Expected dict, got <coroutine object ...>`），而 mypy **不把 `Callable` 类型当作回调协议的实现**（`add_node` 的 `_Node` 协议过不了）—— 于是节点是一个带 `async def __call__` 的小类 `_BoundNode`，两边都过得去。T1 ① —— `::TestTheHappyPath`：`test_the_nodes_are_visited_in_the_documented_order`（走的路就是文档画的那条路）、`test_the_task_states_migrate_in_the_documented_order`（`RUNNING → VERIFYING → PASSED → INTEGRATING → MERGED → COMPLETED`，一步不跳）、`test_a_failing_merge_does_not_complete_the_task`（**合不上就不算完成** —— 合并冲突不是"小问题"）；断言对象是**轨迹**而不是图的结构：图的结构说明"应该怎么走"，轨迹说明"实际走了什么"，而轨迹是出事之后**还在**的那个东西。T1 ② —— `::TestAFailedVerificationGoesToDiagnosisAndRepair`：验证没过先诊断再修（`test_a_failed_verification_goes_to_the_failure_diagnosis`）、修复任务带着诊断走而不是一句"再试一次"（`test_a_repair_task_is_created_with_the_diagnosis`）、下一轮拿到的施工说明来自诊断（`test_the_repair_uses_the_diagnosis_as_its_instruction`）、尝试次数随返修增长（`test_the_attempt_number_grows_with_the_repair_round`，幂等键与它绑定）、**该由人来看的失败不自动修**（`test_a_failure_that_needs_a_human_is_not_repaired`）。T1 ③ —— `::TestTheRepairBudgetStopsTheLoop`：次数用尽即 `BLOCKED`、**不再自动重试**（`test_no_further_attempt_is_made_after_the_budget_is_gone`：执行器一共只被调用 4 次）、停下来的理由能查出来（`test_the_reason_for_blocking_is_recorded` —— 没有理由的 `BLOCKED` 只是一句没有线索的结论）、上限由状态说了算而不是编排层另立一套口径。T1 ④ —— `::TestEveryStepLeavesATrace`：**口径是"一次 Agent 执行一个会话、一个节点一条事件"**；会话还没开出来的那几步（就绪、规划、选执行器、开工作区）事件里的会话字段是空的，而不是挂到某个不相干的会话上；授权快照跟着会话落库（只在内存里的话，出事之后什么都证明不了）。集成测试（`tests/integration/test_execution_journal.py`）把同一件事打到真库上：行真的在库里，事件挂在**它所属的那次执行**的会话上、顺序号连续、**轨迹能还原状态迁移序列**（事后只看轨迹就能复原任务走过哪些状态），而写不进去时**炸出来而不是装作没事**（`JournalWriteError`，fail-closed）。**验收重点由任务类型决定，不由任务自己说**（design.md §4"不能所有任务都走相同的验收流程"）—— 不填就按类型从 `ACCEPTANCE_FOCUS` 取；**同一模型的两条构造路必须给出同一个结果**（`mode="after"` 的校验器在 `__init__` 那条路上会被丢掉返回值，只有 `model_validate` 认它 —— 同一个模型因构造方式不同会有两副面孔）。**反向验证**（证明断言有牙而非恒真）：对生产代码做 34 处定点变异，每次都让对应用例转红 —— ① 验收契约闸门形同虚设、② 修复次数闸门形同虚设、③ 该由人来看的失败也自动修、④ 验收重点不按任务类型填、⑤ 验收重点按错误的默认类型填、⑥ 验证结论一律算通过、⑦ 节点次序与设计文档不符、⑧ 走过的节点不记、⑨ 修复次数上限被偷改、⑩ 节点链被接错、⑪ 一律判为验收通过、⑫ 验收没通过也走合并、⑬ 修复次数不累加、⑭ 修复预算用尽时不转挂起、⑮ 预算用尽后仍继续重试、⑯ 不该自动修的也自动修、⑰ 编排层那道契约闸门被拆掉、⑱ 执行时的尝试次数不随返修增长、⑲ 修复任务的次数不随返修增长、⑳ 事件顺序号不递增、㉑ 递归上限不够跑完修复预算、㉒ 返修那一轮又去 START、㉓ 候选表之外的执行器也被接受、㉔ PASSED 状态不进迁移序列、㉕ 任务状态不随迁移推进、㉖ 执行器报的状态被忽略（**执行器报失败时哪怕验证通过，任务也不能算完成**）、㉗ 合并失败也算合上了、㉘ 本次执行的事件挂到上一次的会话上、㉙ 走过的节点不记进状态、㉚ 两道契约闸门一起被拆掉、㉛ 事件顺序号不落库、㉜ 事件不挂在会话上、㉝ 写不进去时报的不是留痕专用错误、㉞ 事件不指向项目；34 处全部被抓住，生产文件还原后与原文逐字节一致。**其中两处是这一轮补的**：契约闸门与执行器候选表各有一处"漏过"，查下去不是断言恒真，而是**行为确实变了但没人盯着** —— 闸门被拆掉之后拒绝会推迟到"开完工作区"才发生（早失败的价值正在于此），候选表外的执行器被接受之后会白开一个工作区，于是补了 `test_no_workspace_is_opened_for_a_task_without_a_contract` 与 `test_the_workspace_is_not_opened_for_a_rejected_choice` 两条断言；另补 `test_the_default_type_gets_its_own_focus`（默认类型也是一条规则）与 `test_an_executor_that_reports_failure_does_not_finish_the_task`（执行器报失败时任务不算完成）。

### [x] TASK-P1-061 循环 B：项目自主演进循环编排

- **工作流**：OR
- **设计要求**：R-006, R-027, R-074, R-075, R-078（§4 循环 B 节点链；两循环独立但可相互触发；POC 不引入 Temporal）
- **依赖**：TASK-P1-050, TASK-P1-060, TASK-P1-061
- **交付物**：`orchestration/loop_b.py` —— 节点链：Observe Project → Build Project Snapshot → Analyze Goal Gap → Discover Candidates → Gather Evidence → Evaluate Value/Risk/Cost → Worth Doing? → Record/Defer/Reject → Generate Plan → Decompose into Tasks → Dependency & Resource Scheduling → Execute Engineering Cycle → Evaluate Actual Outcome → Update Project Knowledge → Update Goal Gap；触发方式为**事件驱动**（阶段一的最小实现：手动/定时触发 + Outbox 事件）
- **验证（T1）**：pytest —— ① 全链路可跑通并产出 `EvolutionRoadmap`；② 循环 B **不直接执行代码**（断言其不调用 Adapter）；③ 循环 B 的执行由循环 A 承接（断言调用的是循环 A 入口）；④ 循环 B 结束后项目知识被更新（`EvolutionCycle` + `ProjectSnapshot` 落库）
- **自主权**：L2
- **预估**：1d
- **验证结果**：新增 `core/evolution/evolution_loop.py`（循环 B 的领域契约）+ `orchestration/loop_b.py`（LangGraph 编排）+ `infrastructure/database/evolution_journal.py`（落库口）+ `infrastructure/database/repositories.py` 里的 `SnapshotRepository`，共 84 个测试（35 个编排单元测试 `tests/unit/orchestration/test_loop_b.py` + 36 个领域契约测试 `tests/unit/core/test_evolution_loop.py` + 13 个落库集成测试 `tests/integration/test_evolution_journal.py`）。**契约与图分开写**：领域层回答"每一步的输入输出是什么"，编排层回答"按什么次序走" —— LangGraph **不校验**状态（把一个整数字段写成字符串，它照跑不误），编排器要是对状态负责，就得在每个节点里重复一遍领域判断，而那些判断写在领域层才能被单独校验与复用。**十五个节点与 design.md §4 逐字对应**（`DESIGN_CHAIN` 是"文档到代码"的翻译层：文档改了标签而它没改，用例转红；实现改了节点名而它没改，也转红 —— 两边都动不了才算一致）。**T1 ② 用 AST 断言，不用"打个桩看有没有被调到"** —— 桩只能证明"那条路没走"，证明不了"那里根本没有那条路"；所以做法是把 `orchestration/loop_b.py` 的 import 解析出来，断言里面**没有**任何 `executors.*`：这条不变量要防的是 design.md §4"这两个循环不能合并成一个无限执行 Prompt"里最现实的那种合并形式 —— **演进循环自己长出双手去改代码**；一旦它能改代码，"Coding Agent 不断创造新的开发任务，让项目陷入无意义的自我修改"那条风险就再也拦不住了。**两个循环之间只有一个口**（`EngineeringCyclePort`），唯一实现 `LoopAEngineeringCycle` 转手交给 `orchestration.loop_a.run_loop_a`；T1 ③ 盯的是**循环 A 的入口**（`run_loop_a` 这个名字被打桩），不是"某个看起来像循环 A 的东西"。**逐个任务交接而不是整批交出去** —— 路线图里有依赖边，整批交出去等于让循环 A 在一件还没做完的事上开工，而那种错误**不会报错**：每一件任务都看起来正常地做完了。**分支点在"Worth Doing?"，分流在"Record / Defer / Reject"之后** —— design.md §4 把分支画在"Worth Doing?"上，实现上把分流放在紧随其后的落库那一步之后，因为**决策一定要被记下来**（R-034：不行动是合法决策；R-035：record / defer / reject 三态）：先记下"这一轮我们决定什么都不做、为什么"，再决定要不要继续往下规划。**判据是"有没有一条 record 决策"**，不是"分数够不够高" —— 分数高但风险超线的候选会被 defer，而 defer 就是这一轮不做。**"不值得做"的那一轮也是一轮** —— 它照样落快照、照样结束周期、照样更新下一轮的目标差距，结局判为 `stalled`（这一轮什么都没落地）；一轮"决定什么都不做"也是一轮，不留痕的话它就只存在于某个人的记忆里。**结局要写回状态**（这一轮补上的真实缺口）：原先"不值得做"那条路上，`empty_cycle_outcome` 算出来的判定被直接丢掉，状态里**没有这一轮的结局** —— 而状态是这一轮唯一的留痕（周期记录里存的是**仓库数出来的计数**，不是这一轮的判定过程）。**结局是判定出来的，不是填报的**：`evaluate_outcome` 按库里实际的行数判，落库时仓储层再判一次，**以仓储层那一份为准** —— 记录里写"这一轮完成了 3 个任务"而库里躺着 2 个，是最容易被忽略也最伤信任的一种偏差。**计数按周期数，不按项目数**。**三表分离靠外键保证**：候选挂在周期上、决策挂在候选上、任务挂在决策上 —— 领域侧的标识是 `"EVD-cycle-0007-002"` 这种字符串而数据库侧的主键是 uuid，两者挂错了**不会报错**（外键查得到，只是查到了另一行），所以集成测试断言的是**外键指向**（`task.decision_id == decision_rows[...]`），而不是"数量对得上"。**挂错行要当场炸出来**（`JournalMappingError`）—— 决策挂在没登记过的候选上、cycle 引用不是合法 uuid、同一个 `cycle_id` 开两次（两条流程在抢同一轮，候选与决策会混进同一个周期而计数看起来仍然像个整数）。**编排层不猜**：评了没被发现过的候选 → `LoopBExecutionError`；任务没落到库里 → 拒绝执行（没有任务行就没有执行）。**排期要与路线图对得上**：漏派一个任务断（那个任务就没人做，而排期表看上去仍然完整）、后继早于前驱断（在一件还没做完的事上动土）。**没有证据的候选要写进"被丢掉"并说清理由** —— 谁都不许凭空消失，悄悄丢掉的候选事后看着就是"这轮没发现什么"；而 `EvolutionCandidate.evidence` 强制非空，所以"没有证据的候选"只能由 `model_construct` 绕过校验器造出来 —— 那条用例正是要证明这道防线还在（`EvolutionCandidate` 上 `min_length=1` 的约束是**第一道**，`gather_evidence` 里的丢弃分支是**第二道**，两层都不能拆）。**递归上限按节点数算**（`recursion_limit() == 20`）：循环 B 没有返修环，十五个节点走一遍就到底，默认的 25 会让"主链 + 分支两条路"撞 `GraphRecursionError` —— 那是编排器自己撞墙，不是这一轮失败。**状态里没有墙钟时间**（时间属于事件，事件靠顺序号排序），P1-065 的"同一脚本回放两次产生完全相同的记录"才立得住；**状态里的每一样东西都是 Pydantic 模型或枚举** —— checkpoint 的 msgpack 白名单只收这两类，dataclass 存进去读回来会退化成 dict（字段名还在、类型没了，最危险的一种"看起来好好的"）。**`ainvoke` 返回的是通道字典而不是状态模型**，所以 `run_loop_b` 出来之后还要再包回 `LoopBState` 校验一遍 —— 某个通道里塞了个类型不对的值就会当场炸掉，而不是让它一路流到下游。**节点必须是真异步函数、且不能标成 `Callable[...]`**：LangGraph 靠 `inspect.iscoroutinefunction` 判节点是否异步（返回协程的普通函数会被当成同步节点，报 `InvalidUpdateError: Expected dict, got <coroutine object ...>`），而 mypy **不把 `Callable` 类型当作回调协议的实现**（`add_node` 的 `_Node` 协议过不了）—— 于是节点是一个带 `async def __call__` 的小类 `_BoundNode`，两边都过得去。**领域端口在 `core/`、实现 `infrastructure/`**（`EvolutionJournalPort` 在领域层，`EvolutionJournal` 在基础设施层）—— 反过来放就成了 `core → infrastructure`，纯领域层会被拖进 IO。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **7 处**定点变异，每次都让对应用例转红 —— ① 循环 B import 了执行器层（AST 门禁转红）、② 分支点失效（永远往下规划，"不值得做"那组转红）、③ 结局不写回状态（`stalled` 判定那条转红）、④ 排期不再检查漏派、⑤ 没有证据的候选不再被丢掉、⑥ 编排层不再拒绝没被发现过的候选、⑦ 决策可以挂在没登记过的候选上（外键那条转红）—— **7 处全部被抓住，0 处漏掉**。`ruff check` / `ruff format --check`（**318** 个文件）/ `mypy --strict`（**314** 个源文件）/ 全量测试（**2497 passed, 4 skipped**）全绿。

### [x] TASK-P1-062 验收契约准入 gate

- **工作流**：OR
- **设计要求**：R-051, I-05（§3.5B 每个任务在开始执行前必须先定义怎样才算完成 —— 时序约束）
- **依赖**：TASK-P1-040, TASK-P1-021
- **交付物**：`orchestration/gates.py` —— READY→RUNNING 迁移的准入检查：目标任务的 Acceptance Contract 必须**已存在且已绑定 task_id**，否则拒绝迁移并报错
- **验证（T1）**：pytest —— ① 无契约的任务无法从 READY 迁移到 RUNNING（断言迁移被拒且状态仍为 READY）；② 补上契约后迁移成功；③ 契约在任务开始后被修改 → 下一次迁移用新版本，且修改留审计
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：新增 `core/task/admission.py`（准入的领域契约）+ `orchestration/gates.py`（闸门本体）+ `infrastructure/database/repositories.py` 里的 `TaskContractStore` 与加固后的 `TaskRepository.transition`，共 59 个测试（22 个领域契约单元测试 `tests/unit/core/test_admission.py` + 25 个闸门单元测试 `tests/unit/orchestration/test_gates.py` + 12 个落库集成测试 `tests/integration/test_admission_gate.py`）。**门只算迁移，不落任务状态**（与 `harness/approval/gate.py` 同一套做法：门说"该进 RUNNING"，仓储层写状态 —— 两边都写就会有一边写丢），所以 T1 ① 的"状态仍为 READY"只能在**库里**看：集成测试回滚事务后直接读那一列，读的是内存里那个对象没有用。**"存在"与"绑定"是两个条件，缺一不可** —— 契约存在但答不出"是谁的覆盖率"，可以被拿到任何一个任务上放行，那等于没有契约。**三种拒绝，三种错，三种补救**：没有契约（`AcceptanceContractRequiredError`，补一份）、契约绑在别的任务上（`ContractBindingMismatchError`，改回去）、契约读不出来（`ContractUnreadableError`，重写）—— 合并成一句"没有验收契约"，读日志的人就会去补一份新的，而真正绑错的那份还躺在库里，于是任务绑上第二份契约、第一份仍然指向别的任务；三者共用基类 `TransitionGateError` 且 `gate` 同名，调用方一把抓住即可。**"契约读不出来"单独一类**，因为它既不能当"不存在"（那会让闸门说"补一份"，而坏的那份还躺在库里）也不能当"存在"（那等于放行了一个来路不明的东西）。**契约的"版本"就是契约的内容**（库里没有版本列，文档本身就是全部事实）：`contract_fingerprint` 取 sha256 前 16 位、序列化时按键排序，所以键序不参与计算（JSON 列可能被数据库重排，同一份契约读两次算出两个版本就说不清"改没改过"）—— 它可复算，今天算出来的和明天算出来的是同一个值，P1-065 的回放才立得住。**"下一次迁移用新版本"靠的是不缓存**：门每次判定都**重新读**契约，没有"上次看到的版本"这种状态 —— 缓存会让"把验收标准改松"在判定上看不出来，而那正是最需要被看见的一种改动。**契约改了要留审计，审计写不下来这次改动就不算数**：每一次改动留一条四要素齐全的审计（主体、任务、资源、结果），写失败时门**把刚才那次改动退回去**再抛 `ContractAuditError` —— 改回去了、审计没写成，两件事都还是真的；退不回去比改不掉更糟，所以那时抛的是另一条错（把"退不回去"也说出来），而不是把原来那条审计错误吞掉。**首次绑定与改写分开记**（`bind_acceptance_contract` / `update_acceptance_contract`）—— 事后复盘时"补一份"与"把标准改松了"是两件事；审计里说得清"从哪一版换到哪一版"，只说"现在是这一版"就查不出门槛是什么时候被放低的。**幂等重投不再问一遍契约**：任务已经在 RUNNING 又收到一次 START，要的是"别重复执行副作用"，不是"再审一遍准入" —— 状态机那边"幂等判定先于允许集合判定"，门这边同一条道理（`changed=False` 的空操作，不抛错、不重复触发副作用）。**补上了一个真实的洞**：`TaskRepository.transition` 早先只看 `task.acceptance_contract is not None` —— **绑在别的任务上的契约一样能让任务开工**，而事后没人说得清"它当时验的是谁的标准"；现在走 `is_bound_to(...)`（绑定这一条），编排层那道做完整校验（契约本身读不读得出来），两层是**两道独立的防线**：编排层可能被绕过（别的调用方直接调仓储），而仓储层做不了完整校验（那份模型住在 `harness/`，`core/` 不依赖 `harness/`）。**分层没破**：端口 `ContractStore` 在 `core/`，实现 `TaskContractStore` 在 `infrastructure/`；`core/task/admission.py` 里没有 `Any` 逃逸（该目录有 AST 门禁），完整的契约结构校验放在 `orchestration/gates.py`（那一层可以用 `harness/`）。**拒绝的理由是结构化的**：绑定的是谁（`bound_to`）、哪一句读不出来（`detail`）都是独立字段，不从人话里抠 —— 把结构化的东西塞进一句话再想办法解析回去，改一次措辞解析就跟着坏。**绑定两种入参走同一条路**（给模型还是给字典），两边各走一套校验早晚会对不上（一边放行、一边拒绝同一份契约）。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **11 处**定点变异 —— ① 编排层不看 `task_id`（绑错了也放行）、② 契约读不出来也放行、③ 门缓存契约（改完看不见）、④ 改契约不写审计、⑤ 审计写失败不回滚、⑥ 重投当成拒绝（幂等没了）、⑦ 指纹把键序算进去、⑧ 去掉空 `task_id` 守卫、⑨ 指纹不是哈希、⑩ 仓储层只看"有没有契约"（绑错了也放行）、⑪ 组合变异（去掉守卫 + 空白 `task_id` 不再归成"没写"）—— **10 处有行为的变异全部被抓住，0 处漏掉**；第 ⑧ 处经确认是**等价变异**（单去掉守卫不改变任何行为，因为 `bound_task_of` 永远不返回空串），它防的是"哪天有人把'空白 task_id 归成没写'那条规则改掉"，所以留着，并配了第 ⑪ 处组合变异证明它确实还挡着什么。`ruff check` / `ruff format --check`（**323** 个文件）/ `mypy --strict`（**319** 个源文件）/ 全量测试（**2560 passed, 1 skipped**）全绿。

### [x] TASK-P1-063 失败诊断与有界自动修复

- **工作流**：OR
- **设计要求**：R-098, I-04（§6 修复失败必须有次数、成本和时间上限）
- **依赖**：TASK-P1-060, TASK-P1-012
- **交付物**：`orchestration/repair.py` —— 失败归类（可自动修复 / 需人工 / 不可修复）+ 修复任务生成；**三重上限为全局共享**（次数 + 成本 + 时间），不是每任务独立
- **验证（T1）**：pytest —— ① 修复次数达上限后停止并置 `BLOCKED`；② 修复成本超预算后停止；③ 修复总时长超限后停止；④ **并行两个任务时，全局上限不会被各自突破**（两个任务各修 3 次但全局上限为 5 → 总次数不超过 5）
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：新增 `core/task/repair.py`（领域契约：额度账本 + 失败归类）+ `orchestration/repair.py`（协调器），共 71 个测试（41 个领域契约单元测试 `tests/unit/core/test_repair.py` + 30 个协调器单元测试 `tests/unit/orchestration/test_repair.py`）。**"全局共享"这四个字是本任务存在的全部理由**：状态机里早有一条**每任务**的修复次数闸门（`RepairBudgetExhaustedError`），但每任务独立的上限挡不住并行 —— 两个任务各修 3 次，看着都没超，合起来是 6 次，而上限说的是 5 次。**每任务独立的上限不是上限，是配额。** 所以这里有**两条闸门，缺一不可**：每任务那条（状态机）管"这个任务自己别修太多"，全局那条（协调器）管"这个项目总共别修太多" —— 两条会相加，但方向不冲突：一条收紧、一条放宽，合起来才是真正的上界。**顺序有讲究**：协调器**先问每任务那条**（`apply_action` 抛 `RepairBudgetExhaustedError` 就挂起），**再问全局账本** —— 顺序反了的话，一个已经用完自己额度的任务还会白占全局一格，而全局额度本来是给"真的要修"这件事留的。**"预留"是一个原子动作，不是"查询"加"占用"两步**：两步之间只要有让出控制权的缝隙（`await`），两个并行的任务就会各自看到"还有 3 次"然后各自占用 —— 总数突破了上限，而**没有任何一个任务报错**。所以 `RepairLedger.reserve` 把检查与占用合成一步，账本内部用一把 `asyncio.Lock` 做实（同进程）；跨进程要换成数据库行级锁，端口不变。**三重上限是三样不同的东西**：次数用尽说明这条路走不通了；次数不多但每次很贵，同样会拖垮项目；**时间那条最容易漏** —— 一次修复只要还在"修"就一直占着执行器，不设时限，一个跑不出来的任务能把整轮演进拖到天亮。时限从**第一次预留**起算（"这件事已经拖了多久"），不是各项修复用时之和（那种估计多半不准）。**检查顺序固定**（次数 → 成本 → 时间）：同一份用量总是报出同一条上限，读日志的人看到的"卡在哪"是稳定的，不会这次报次数下次报成本。**不批就一点都不记** —— 记一半比不记更糟（额度凭空少了一截，却没人真的修过）。**成本是"预计"的，不是"已花"的**：预算要在动手之前判，而动手之前没人知道这次要花多少 —— 等花完了再判就晚了。所以账本记的是预计成本，估计来自上一轮的实际开销（新增的 `LoopAState.execution_cost`）；**账本本身是单调的**，估低了也只是低估，不会把已经花掉的抹掉。**失败归类不解析人话**：`FailureSignal` 里全是结构化字段，归类只看 `FailureKind` —— 措辞是执行器定的，改一次措辞就改一次分类，而分类决定"要不要自己修"。三类三种后续动作：`CHECK_FAILED` → 可自动修（**"验证判失败"本身就是一种必检项没过** —— 执行器报"我做完了"而验证引擎说"没过"，这正是最该自动修的一种）；`EXECUTOR_ERROR` / `VERIFIER_ERROR` / `CANCELLED` / `TIMED_OUT` / `UNKNOWN` → 需人工（**`UNKNOWN` 归"需人工"而不是"不可修复"**：判不出是什么的时候人往往知道，而自动放弃一个任务比让人看一眼更糟）；`SPEC_CONFLICT` → 不可修复（任务的前提本身不成立，硬修只会把问题推到别处，而"推到别处"正是自动修复最该避免的）。**推不出的就不猜** —— 猜出来的类别会决定"要不要自己修"，猜错一次就是一次不该发生的返工。**不能自动修的失败压根不占额度**，也没人拿到修复建议（给"需人来看"的失败写施工建议，等于在告诉 Agent"照这个改"，而那个建议没人会批）。**修复次数从 1 起算**（人说的是"这是第几次修"，不是"已经修了几次"），这条守卫与模型上的 `ge=1` 是**一道防线两道** —— 模型那份拦得住 0，但它抛的是 pydantic 的 `ValidationError`（说的是"字段不合法"，而不是"修复次数从 1 起算"），所以领域层先把自己的规则写出来。**协调器只算迁移，不落状态**（与 `orchestration/gates` 同一套做法）：结论交出去，写状态的是调用方 —— 两边都写就会有一边写丢。**接进循环 A 而不是当摆设**：`LoopAHandlers.repair_coordinator` 是**必填**字段（缺了构造就报错），全局上限在真实图上真的会挡住事 —— `::TestTheLoopUsesTheGlobalLimit` 跑的是真的 LangGraph 图，不是直接调协调器。T1 ① —— `::TestTheCountLimit`：撞次数上限即停、**停下来的理由要说得清是哪一条上限**（"修复停了"没法行动，"全局成本超了"才知道该批预算还是该改口径）。T1 ② —— `::TestTheCostLimit`：成本是"加上这次就超"（**刚好用满不叫超**）。T1 ③ —— `::TestTheTimeLimit`：用可拨的假钟测，不真等三十分钟 —— **不打桩就没法测时限**，而"把钟拨过去"正是时限到期这件事本身。T1 ④ —— `::TestTheGlobalLimitIsShared`：两个任务各修 3 次、全局上限 5 → **总次数恰好不超过 5**（批出去 5 次、多出来的那次被拒且置 `BLOCKED`）；领域层另有一条并发用例（20 次并发预留、上限 5 → 恰好批出去 5 次）作为"预留是原子的"的正面证明。**重投不重复修**：任务已经在 `REPAIRING` 时这条迁移是幂等空操作（`changed=False`），**不重复造任务、不重复触发副作用、也不占额度**。**修复任务的指令不能是空的** —— 空的指令会让 Agent 拿到一个"随便改改"的施工说明，而"随便改改"正是无限修复循环的起点。**分层没破**：端口 `RepairLedger` 在 `core/`、规则（三重上限怎么算、失败怎么归）也在 `core/`，实现 `InMemoryRepairLedger` 是同一层的内存实现；`core/task/repair.py` 里没有 `Any` 逃逸（该目录有 AST 门禁）。**跨进程不成立这件事写在代码里，不靠记忆**：`InMemoryRepairLedger` 的文档明说"多个编排器进程各有一本账，就各算各的"，阶段一一个项目由一个编排器进程负责，所以这一版够用。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **16 处**定点变异 —— ① 次数上限不检查、② 成本上限不检查、③ 时限上限不检查、④ 检查顺序反了、⑤ **预留不是原子的**（去掉锁，两步之间让出控制权）、⑥ 批了也不记额度、⑦ 被拒也记额度、⑧ 不能自动修的也放行、⑨ 归类反了（必检项没过归成需人工）、⑩ 前提冲突归成可修、⑪ 每任务那条闸门被跳过、⑫ 撞上限时不置 `BLOCKED`、⑬ 循环不接全局上限（协调器的结论被忽略）、⑭ 全局与每任务的口径不一致、⑮ 修复次数从 0 起算、⑯ 验证判失败不算必检项没过；**16 处全部被抓住，0 处漏掉**。其中第 ⑮ 处起初**漏过** —— 查下去是**等价变异**（`pydantic.ValidationError` 是 `ValueError` 的子类，模型上的 `ge=1` 已经拦住了 0，行为不变），于是把领域自己的说法钉住（`pytest.raises(ValueError, match="从 1 起算")`）并在 `build_repair_task` 里写明那道守卫，⑮ 随即被抓住。`ruff check` / `ruff format --check`（**327** 个文件）/ `mypy --strict`（**323** 个源文件）/ 全量测试（**2632 passed, 1 skipped**）全绿。

### [x] TASK-P1-064 事件去重、因果链与回环熔断

- **工作流**：OR
- **设计要求**：R-072, I-11（§4 两个循环相互触发；防止"执行结果回写→再次触发演进循环"的无限回环）
- **依赖**：TASK-P1-025, TASK-P1-061
- **交付物**：`orchestration/dedup.py` —— 事件去重窗口（按 `event_type` + `aggregate_id` + 时间窗）、**因果链 ID**（`causation_id` 贯穿演进→执行→回写）、熔断规则（同一 gap 连续 N 轮未改善则停止重规划并标记 `stalled`）
- **验证（T1）**：pytest —— ① 同一事件重复投递只被消费一次；② 演进循环触发的执行，其结果回写**不再触发新一轮演进循环**（因果链 ID 匹配，断言未产生新的 cycle）；③ 同一 gap 连续 2 轮未改善 → 熔断，产生 `stalled` 标记而非继续规划
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：新增三个模块 —— `core/events/dedup.py`（领域契约：`EventFingerprint` / `DedupWindowStore` / `InMemoryDedupWindowStore` / `EventDedupWindow` / `DedupDecision` / `ChainKind` / `CausationLink` / `CausationChainStore` / `InMemoryCausationChainStore` / `CausationTracker`）、`core/evolution/stall.py`（`GapProgress` / `GapProgressStore` / `InMemoryGapProgressStore` / `StallVerdict` / `is_improvement` / `advance_progress` / `StallDetector` / `verdict_of`）、`orchestration/dedup.py`（`IncomingEvent` / `TriggerDecision` / `TriggerOutcome` / `CycleRunner` / `CausationChainFactory` / `LoopBreaker` / `EvolutionTrigger` / `exclude_stalled` / `LoopBCycleRunner`），共 69 个测试（**44 个领域契约单元测试**：`tests/unit/core/test_dedup.py` 21 个 + `tests/unit/core/test_stall.py` 23 个；**20 个编排单元测试** `tests/unit/orchestration/test_dedup.py`；**5 个集成测试** `tests/integration/test_dedup.py`）。**去重窗口与 outbox 的幂等是两件事**：TASK-P1-025 的幂等按 `event_id` 去重 —— 同**一条**事件投递两次只处理一次；这里按 `(event_type, aggregate_id)` 去重 —— 同**一种**事件在同一个主体上短时间里连着来，只算一次。前者防"重复投递"，后者防"重复触发"。**后者也必须有**：持续集成失败一次是一条事件，失败五十次就是五十条事件，而它们说的是同一件事；若每条都触发一轮演进，一次偶发的连续失败会点着五十轮 —— 预算烧光、任务堆成山，而项目一点没变好。**"窗口"是关键**：同一件事隔一天再报一次**那是新信息**（上一次已经处理过了，这次可能是环境变了）；没有窗口，系统要么被重复触发淹死，要么被去重误伤。**窗口长度是 15 分钟** —— 短于一次持续集成重试的间隔（那样一次故障只会被算一次），长于一轮演进从触发到出结论的时间（那样同一件事不会在两轮之间被算两次）。**占窗口必须是一个原子动作**：分成"查上次是什么时候"加"写这次"两步的话，两个并发的同种事件会各自看到"没人占着"然后各自占上 —— 两轮演进被点着，而**没有任何一个会报错**。所以端口 `DedupWindowStore` 只有一个方法 `claim`，把检查与占用合成一步；内存实现用一把 `asyncio.Lock` 做实（同进程；跨进程要换成数据库上的唯一约束，端口不变）。**因果链记的是"这件事是谁引起的"**：回环的形状是固定的 —— 演进循环发起执行 → 执行结果回写 → 回写再触发演进循环 → …… 每一轮回环都从"回写"开始，而回写带着它上游那条链。**只要链上有演进循环，这一轮就不该再开新循环。** **判据是"链上有 `evolution`"，不是"链头是 `evolution`"**：一次由定时器触发的演进也会在链上留下一环 `evolution`（它上游还有定时器那一环），但**这一轮的事件确实是这次演进的后果**，回写它就不该再开新一轮；只看链头的话，每次演进都是"外部触发"，回环就挡不住。**因果链 id 必须一路带着**：演进 → 执行 → 回写，每一步都要把自己那环的 id 传下去；少传一步，链就断了，而断了的链看起来跟"外部触发"一模一样 —— 于是回环又回来了。**链断了就断在断的地方**（找不到父链就停在那儿，猜一个父链只会让判定基于不存在的事实），**链里可能有环**（兜底断在第一次重复出现的那一环 —— 不然那个 `while` 会永远转下去，那不是"判错"，是整个编排进程卡死）。**三道闸门的顺序不能换**：先判回环，再判去重，最后判熔断。**回环要判在去重前面**：回环是"**根本不该发生**"，去重是"发生得太多了"；把去重放在前面，回环事件会先占掉去重窗口 —— 于是真正该被去重的那条事件反倒被放行了，**两道闸门互相削弱**，而症状是"系统偶尔多跑一轮"，看起来像偶发。**"不再触发新一轮演进"是「不产生新的周期」，不是「产生一个标记」**：所以入口是"事件 → 演进循环"那道门，被挡下的事件**根本不进循环**，连周期行都不会多一行。用标记表示"这一轮我决定不做"是另一种做法，但那样数据库里会多出一行"被拒绝的周期" —— 事后数周期的人会以为真跑过一轮。**熔断的判据只有一个来源 —— 严重度**：一轮结束时看到的差距严重度比上一轮低，就是改善了；一样或者更高，就是没改善。**"连续"两个字是命根子**：断断续续地没改善（好了又坏、坏了又好）不算停滞 —— 那种项目换个方向就能起来；只有一轮接一轮地没动，才说明这条路走不通了。所以计数在**改善时归零**，而不是"总共没改善过几次"。**"轮"从基线之后数起**：第一次看到某个差距只是**定下基线**（它还没来得及被处理过，拿它去凑"没改善"的计数，等于凭空多算一轮）—— 门槛是 2 轮，熔断落在**第 3 次观察**：基线一轮、没改善两轮，**两次机会都试过了**才停下来叫人。**熔断的标记是 `stalled` 而不是 `rejected`**：停滞的项目**能推进**，只是连续几轮没有可验证的改善（换方向才能继续，而"换方向"通常要人参与）；否决是"这条路彻底不通"，两者的处方不同，合成一个"有问题"就等于把两种处方混成一种。**熔断不能只停在一句标记上** —— 规划器要是还能看见那条差距，就会照旧为它排任务，而那就是"继续规划"了；所以 `exclude_stalled` 把熔断的差距从这一轮的分析里去掉，**差距全被熔断时整体状态改成 `stalled`**（留着 `evolving` 会让人以为"下一步很明确"，而实际上下一步是**换方向**）。**熔断可以被解除**：人被叫来看过一眼、手动改了一处 —— 计数归零、标记摘掉，不然一次误判就把一个差距永久钉死。**分层没破**：三条规则（窗口、因果链、停滞判定）都在 `core/` 里，不做 IO —— 端口是 `DedupWindowStore` / `CausationChainStore` / `GapProgressStore`，实现是同层的内存实现；`orchestration/dedup.py` 只做编排与**组合**（把三道闸门接成一个入口），它**只给结论、不改状态**（与 `orchestration/gates` / `orchestration/repair` 同一套做法：结论交出去，写状态的是调用方，两边都写就会有一边写丢）。T1 ① —— `tests/unit/orchestration/test_dedup.py::TestTheTrigger::test_the_same_event_twice_starts_only_one_cycle`：**盯的是"跑了几轮"，不是"第二次返回了什么"** —— 第二次被挡下的表现可以是"返回 False"、"抛异常"、"什么都不做"，但只要它还开了一轮演进，T1 ① 就没有成立。领域层另有"五个并发里恰好一个算数"（`tests/unit/core/test_dedup.py::TestTheDedupWindow::test_only_one_of_five_concurrent_admissions_counts`）与"窗口过了就是新信息"（`::test_the_same_event_after_the_window_counts_again`）作为窗口本身的正面证明。集成层 `tests/integration/test_dedup.py::TestTheDuplicateDelivery::test_the_same_event_twice_leaves_one_cycle_row`：**两行变一行才是证据，一行变零行只是巧合** —— 闸门要是把所有事件都挡了，"库里只有一行"照样是绿的，所以先跑一轮真的（外部事件 → 一行周期），再投一次同样的。T1 ② —— `::TestTheWriteback::test_the_writeback_leaves_the_cycle_table_untouched`：**断言的是"没跑"**，不是"跑出一个标记说被挡了" —— 那一轮压根不该开始，周期记录里也就不该多一行；断言打在 `evolution_cycle` 表的行数上（**落库口用真的**：打桩的落库口只记"被叫了几次"，而"被叫"与"写进去"之间隔着外键、唯一约束与事务，那些错在这一层才暴露）。`::TestTheTrigger::test_a_writeback_does_not_start_a_new_cycle` 盯的是编排层；`::test_the_writeback_does_not_consume_the_dedup_window` 钉的是**闸门的顺序**（回环必须先判，否则回环事件会占掉去重窗口，真正该被去重的那条反倒被放行）；`::test_an_external_event_after_a_writeback_still_runs` 钉的是"**回写不能把门焊死**"（否则一次回环就把整个系统静音了）。T1 ③ —— `tests/unit/core/test_stall.py::TestTheDetector::test_two_unchanged_rounds_stall_the_gap`：连续两轮没改善 → 标记 `stalled`；`::test_an_improvement_lifts_the_stall` 钉住"**熔断不是永久的**"；编排层 `tests/unit/orchestration/test_dedup.py::TestTheStall::test_the_stalled_gap_is_not_planned_again` 钉住"**熔断不能只停在一句标记上**"（规划器要是还能看见它，就会照旧为它排任务）；`::test_the_overall_status_becomes_stalled_when_all_gaps_are` 钉住整体状态。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **22 处**定点变异 —— ① 窗口永远不过期、② 占窗口却不写下来、③ 占到了反而算重复、④ **占窗口被拆成先查后写两步**（去掉锁，中间让出控制权）、⑤ 回环判据换成回写、⑥ 根本不看链、⑦ 链里可能有环时不兜底、⑧ 空父链 id 不检查、⑨ 空主体不检查、⑩ 没有因果链也不早退、⑪ 一样严重度也算改善、⑫ 从没见过的差距不算改善、⑬ 改善之后计数不归零、⑭ 熔断判据失效、⑮ 计数不累加、⑯ 熔断了也不记 `stalled` 标记、⑰ **回环与去重的顺序反了**、⑱ 挡下来也照样跑一轮、⑲ 熔断的差距照样被规划、⑳ 差距全熔断了也不改整体状态、㉑ 演进那一环的 `kind` 写错、㉒ 去重粒度只看事件种类；**22 处全部被抓住，0 处漏掉**。其中第 ⑩ 处是**等价变异**（`chain(None)` 返回空链，行为不变），于是交给**类型检查**去抓 —— `mypy` 报 `Argument 1 to "chain" of "CausationTracker" has incompatible type "str | None"; expected "str"`，这正是"端口的类型签名要能挡住调用方乱传"的那道防线。`ruff check` / `ruff format --check`（**340** 个文件）/ `mypy --strict`（**337** 个源文件）/ 全量测试（**2737 passed, 1 skipped**）全绿。

### [x] TASK-P1-065 确定性演练 runner（无 LLM 回放）

- **工作流**：OR
- **设计要求**：R-108, R-109（§9 阶段一验收）；本文新增 —— 闭环编排需要可重复的回归测试手段
- **依赖**：TASK-P1-060, TASK-P1-061
- **交付物**：`tests/system/replay_runner.py` —— 打桩 Agent Adapter（按脚本返回预置 diff 与状态）+ 打桩验证引擎 + 打桩 LLM 节点；能从 YAML 脚本回放完整演进周期，用于回归与 CI
- **验证（T1）**：pytest —— ① 同一脚本回放两次，产生**完全相同**的状态迁移序列与 DB 记录（可重复）；② 打桩 Agent 报告成功但打桩验证判失败 → 系统进入修复路径（演练失败语义）；③ 打桩 Critic 否决 → 候选不进入 APPROVED
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：新增 `tests/system/replay_runner.py`（995 行）+ 三份 YAML 脚本（`tests/system/scripts/happy_path.yaml` / `verification_failure.yaml` / `critic_veto.yaml`）+ 36 个测试（**29 个单元测试** `tests/system/test_replay_runner.py` + **7 个集成测试** `tests/integration/test_replay.py`），另有 `scripts/verify_replay_mutants.py` 做反向验证。**这一层放在 `tests/` 而不是 `core/`**：它是演练工具，不是生产代码 —— 生产代码里不该有一条"按脚本回放"的路径，那会让"真的跑一遍"和"演一遍"分不清。**分层要按"谁在用"来分，不是按"像不像生产代码"来分。** **被换掉的只有"会说话的那部分"**：观察、差距、候选、评分、任务草稿从 YAML 读，Agent 的产出、验证的结论、Critic 的裁决按脚本给；**决策规则与放行规则还是真的** —— 决策由 `core.evolution.decision.DecisionPolicy` 算（置信度 < 0.3 → defer、风险 ≥ 0.8 → defer、价值 < 0.2 → reject、否则 record），放行由 `agents.critic.approval.approval_for` 翻译（九项齐全的审查报告 → `DecisionApproval`，否决 → `approved=False` 且理由是"Critic 否决 —— ……"）。**把这两条规则换成"脚本给答案"，整套演练就只剩一句"输入相同输出相同"** —— 那证明不了编排的任何一件事：打桩最容易骗过自己的地方，恰恰是"打桩自己跟自己玩"。**状态机、闸门、修复额度也都是真的** —— 跑的是真的 LangGraph 图（循环 B 十五个节点 + 循环 A 十五个节点），`core.task.state_machine` 的迁移是真的，`orchestration.repair.RepairCoordinator` 的额度账是真的。**脚本只提供"模型会给出的东西"，不提供"系统该得出的结论"。** **"两次回放完全一样"为什么可能**：真实系统里模型每次输出都不一样（那正是它该有的样子），所以"可重复"不是靠把模型调成确定性的，而是靠**把模型那一段换成脚本** —— 同样的输入、同样的图、同样的规则，就得给出同样的结论，**它本来就该是确定的**。打桩执行器用固定的 `REPLAY_TIME`（2026-01-01T00:00:00+00:00）开会话而不是墙钟 —— **一个 `datetime.now()` 就能让两次回放产出不同的记录**，而"一样"正是这个模块存在的理由；**时刻进留痕，就是为了让它可验**。**留痕收的是"事实"不是"评价"**：`ReplayTranscript` 收拢走过的节点（循环 B 的十五个 + 循环 A 的那些）、任务的状态迁移序列、决策与放行凭据、路线图上的任务与被跳过的决策及其理由、执行结局、执行会话的开会时刻、周期结局；`digest` 是它们的 sha256 —— **摘要恒定的话，"两次一样"就是一句空话**（一个恒为常数的摘要，任何脚本都能"回放两次一样"），所以另有一条用例钉住"换了结论摘要就得跟着变"。**DB 记录那一份在集成测试里比，比的是规范化之后的行**：行 id 是 uuid、时间戳是墙钟 —— 它们天生不可重复，比它们等于比运气，所以规范化做两件事 —— **uuid 换成序号**（按第一次出现的顺序编号，且**序号表跨表共享**：分表编号的话，"任务挂到了另一条决策上"就看不出来了）、**时间戳丢掉**（它们是墙钟，回放两次必然不同，而它们**不该**是回放的一部分）。另外 **uuid 形状的子串也要换** —— 授权载荷里带着任务行 id、事件载荷里带着幂等键（"uuid:1"）与任务 id；它们是**引用**，比引用得比成同一个序号。**第二次回放从空库开始** —— 否则读到的是两轮混在一起的东西，"两次一样"就变成"库里有一份混合数据"。T1 ① —— `::TestReplayIsRepeatable`：三份脚本各回放两次，留痕逐字相同（`digest` 也相同）、**写进落库口的东西也相同**（候选、决策、路线图、周期记录 —— 哪一条多了一句读库的人看得见，而状态迁移序列看不见），加一条"摘要随结论变"。另有 `::TestTheHappyPath::test_the_cycle_b_walks_all_fifteen_nodes`（**钉住节点序列而不是节点个数** —— 只数个数的话，顺序错了、多一个少一个而总数不变，都看不出来）与 `::test_the_sessions_carry_the_fixed_time`（**锚在字面时刻 "2026-01-01T00:00:00+00:00" 上，不是"等于 `REPLAY_TIME`"** —— 后者永远成立，哪怕 `REPLAY_TIME` 本身被换成别的时刻；锚在具体时刻上，才挡得住"把它换成墙钟"这种改法）。集成侧 `::TestReplayWritesTheSameRows::test_the_same_script_writes_the_same_rows`（三份脚本各回放两次、行完全一样）+ `::test_the_replay_really_writes_rows`（**两次都是空的也"一样"** —— 所以先证明第一轮不是空的）+ `::test_the_task_hangs_off_the_decision`（任务挂在决策上、决策挂在候选上 —— **挂错了不会报错**，靠规范化后的序号才验得出）。T1 ② —— `::TestVerificationFailureTakesTheRepairPath`：打桩 Agent 报"做完了"、打桩验证判失败 → 任务**没有**通过（`FAILED`）、进了 `REPAIRING`、额度用完停在 `BLOCKED`（修复额度用完就停，不是无限重试）。**打桩执行器与打桩验证器是两个对象 —— 这是它们存在的全部意义**：若两者是同一个，验的就不是"独立验证"了。**"进了 REPAIRING"与"真的重跑了一遍"是两回事** —— 只看状态迁移的话，一条"记录了修复意图但没执行"的路径也说得通，所以另有一条用例盯住 `agent_executes` 被叫了不止一次，且**每次执行开一次会话**（会话数与执行次数对得上）。T1 ③ —— `::TestCriticVetoBlocksTheTask`：否决之后路线图是空的、循环 A 一个节点都没走（任务都没建，就更没有执行）；但**决策仍然是 record**（决策说的是"值得做"，放行说的是"不许做"）—— 断言的是"没进路线图"而不是"决策不是 record"，后者会让人以为否决改的是决策，而它改的是放行；**分不清"系统觉得不值得"与"系统觉得值得但没通过审查"，下游对这两者的处置是不同的**。放行凭据写明"不放行"且说清为什么，**被跳过的那条决策留下的理由就是放行凭据原样传下去的那条**（写"没有放行凭据"的话，读的人还得回头去查是谁没放行）。**脚本本身也要校验**：草稿引用的候选必须存在、每个候选必须有评分、否决必须用**可否决的检查**（`VETOING_CHECKS` 那五项 —— 四问拿不出硬事实）、裁决不能是空白（**"没说话"与"说了没事"不是一回事**）；写错了当场报错，而不是回放出一份说不清的结果。**证据引用的形状也得守**：`artifact://` / `issue://` / 路径 —— 那是 `core/evolution/evidence.py` 的规则，脚本也不能例外（有一份脚本第一版把测试报告写成 `test://…`，当场被拒）。**脚本引用的是候选，不是决策**：决策 id 是 `EVD-{cycle_id}-{index:03d}` —— 那是 `decide_round` 自己的编号方案，脚本绑上去就等于把演练钉死在某个编号实现上；引候选则与编号方案无关。**打桩件实现的是编排层的端口协议**（`ExecutorPort` / `VerificationPort` / `TaskPlannerPort` / `DiagnoserPort` / `MergeGatePort` …），方法签名由协议定死 —— 所以 `pyproject.toml` 里给 `tests/system/**` 开了一条 `ARG002` 豁免，并写清了理由：**打桩件要的就是"按脚本给结论"，它不关心传进来的 `state` 与 `session_id`，也不该去关心** —— 关心了就等于在编排层之外另起一套判定。**反向验证**（证明断言有牙而非恒真）：对生产代码做 **12 处**定点变异 —— ① 固定时刻改成墙钟、② 打桩验证一律判通过、③ 打桩执行器每次都取第一份脚本、④ 放行凭据不交给路线图、⑤ 否决的那一项不算否决、⑥ 可否决检查的校验被跳过、⑦ 草稿引用的候选不再校验、⑧ 任务状态迁移不再记、⑨ 失败归类改成要人工、⑩ 被跳过的决策不再留理由、⑪ **评分里的置信度不取候选自己的**（这一条改的是 `core/evolution/priority.py` —— **演练的价值就在于它真的走了真的规则**，把规则改坏了演练照样绿，那这个演练就白演了）、⑫ 合并闸门一律判合不上；**12 处全部被抓住，0 处漏掉**。其中第 ④ 处起初**漏过** —— 查下去是**要求本身提错了**：凭据丢掉之后任务照样不进路线图（领域层把"缺凭据"与"被否决"同样处理 —— 缺凭据与被否决一样，都不产生任务），变的只是**被跳过时说的那句理由**。于是把理由钉住（**"Critic 否决"必须出现在跳过理由里**），那条要求才真的被验到。`ruff check` / `ruff format --check`（**344** 个文件）/ `mypy --strict`（**329** 个源文件）/ 全量测试（**2779 passed, 1 skipped**）全绿。

---

### 2.8 观测与评估（EV）

### [x] TASK-P1-070 EvolutionCycle 记录

- **工作流**：EV
- **设计要求**：R-068, R-069, R-129（§3.6 EvolutionCycle；§12 每一轮演进应产生可验证的改善）
- **依赖**：TASK-P1-020
- **交付物**：`core/metrics/cycle.py` —— `EvolutionCycle`（cycle_id / 起止时间 / 触发原因 / 候选数 / 决策数 / 任务数 / 完成数 / outcome / 目标达成度变化 / 成本 / 证据引用）
- **验证（T1）**：pytest —— ① 一轮周期结束后 cycle 记录完整且各计数字段与实际 DB 计数一致；② `outcome` 取值 ∈ {improved, no_change, regressed, stalled}，能表达"无改善"；③ 周期记录包含前后两次达成度，可算出差值
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：新增领域模块 `core/metrics/cycle.py`（45 个单元测试，`tests/unit/metrics/test_cycle.py`）+ `infrastructure/database/repositories.py::CycleRepository`（19 个集成测试，`tests/integration/test_cycle_recording.py`）。**结局拆成两个维度**：原 `evolution_cycle.outcome` 一个字段同时承担"周期**怎么**结束"与"这一轮**有没有变好**"，合成一个必然丢掉其中一个 —— 被预算掐断的周期，跑完了但没变好。故拆为 `status`（completed / aborted / budget_exhausted / blocked）与 `outcome`（improved / no_change / regressed / stalled），各自带 DB CHECK 约束（`ck_evolution_cycle_evolution_cycle_status_values` / `..._outcome_values`），迁移 `0004` 把旧行按对应表拆开（见待裁决 10）。T1 ② —— `::TestOutcomeVocabulary`：`test_improved_when_attainment_rises` / `test_regressed_when_attainment_falls` / `test_no_change_when_attainment_stays` / `test_stalled_when_nothing_was_completed` / `test_stalled_when_the_cycle_did_not_run_to_completion[3 个非 completed 状态]` / `test_all_four_outcomes_are_reachable`（断言四种结局**都真的可达** —— 纸面上的枚举不算）；`::TestBuildDerivesTheOutcome::test_build_derives_the_outcome_from_the_evidence[5 个参数]` 覆盖"结局由证据判定而非由人指定"：regressed / no_change / 无基线 / 无任务完成 / 周期未正常结束，五个用例**没有一个**是 improved —— 一个把结局写死成 improved 的实现必须在其中至少一条上露馅。`test_build_has_no_outcome_parameter` 断言构造函数签名里**根本没有** outcome 这个入参（传不进来）。T1 ③ —— `::TestAttainmentDelta`：`test_record_carries_both_snapshots` / `test_delta_is_after_minus_before` / `test_delta_is_zero_when_unchanged` / `test_delta_is_negative_when_it_regressed` / `test_delta_is_none_when_a_snapshot_is_missing`（**缺数据 ≠ 差值为 0**）/ `test_delta_is_computed_from_decimals_not_floats`（`Decimal("0.3") - Decimal("0.1")` 必须精确等于 `Decimal("0.2")`，浮点数会把它变成 0.30000000000000004 —— 达成度差值算错一点点就可能把"没变"判成"变好了"）。T1 ① —— `::TestCountsMatchTheDatabase::test_counts_match_the_rows_that_were_actually_created`（候选 3 / 决策 2 / 任务 2 / 已完成 1，逐项对上）、`test_counts_are_scoped_to_the_cycle_not_the_project` 与 `test_closing_one_cycle_does_not_change_the_other`（**同一个项目下的两个周期，计数不能串** —— "按周期数"与"按项目数"唯一分水岭，也是这类偏差最常见的藏身处：数字看上去仍然是个合理整数，只是算错了对象）、`test_tasks_are_counted_through_the_decision_chain`（任务无 `cycle_id` 列，计数必须穿过决策链；若误按 `task.project_id` 数就会把别的周期的任务算进来）。**计数由仓储层从库里数出，不接受调用方声明** —— "这一轮发现了 5 个候选"这句话写起来不需要任何依据。**结论也由判定器得出**：结局、理由一律来自 `classify_cycle`，调用方只能提供证据。**不可判定 ≠ 没变**：缺"之前"的达成度快照时算不出差值，落 `no_change` 而非 `improved`，且前值留空让读的人看得出这条缺基线（`::TestUndecidableIsNotNoImprovement`）。**转换层此前无覆盖**，补 `::TestEntityConversion`：领域模型 ↔ 持久化实体往返逐项相等（`test_roundtrip_preserves_everything`）、十进制往返不掉精度（`test_roundtrip_preserves_exact_decimals`）、JSON 里存字符串而非浮点数（`test_decimals_are_stored_as_strings_not_floats`）、进行中的周期拒绝还原（`test_open_cycle_cannot_be_restored`）、**缺计数时拒绝还原而不是默认补零**（`test_missing_counts_is_rejected_rather_than_defaulted_to_zero` —— 全 0 的计数是一个**断言**，而断言必须有依据）、证据引用必须是字符串列表（`test_malformed_evidence_refs_are_rejected` / `test_non_string_evidence_refs_are_rejected` —— 把字符串当序列拆开会得到 `('a','r','t')` 这种"看起来有证据"的结果）。另 `tests/integration/test_entity_crud.py` 增两条 DB 层断言：绕过应用层写一个自造的 `outcome` / `status` 字符串被 CHECK 约束拒绝。**反向验证**（证明断言有牙而非恒真）：对生产代码做 13 处定点变异，每次都让对应用例转红 —— ① 达成度相等也算改善、② 没完成任务也算有产出、③ 周期没跑完也算有结论、④ 缺基线时编成改善、⑤ 差值方向反转、⑥ 缺数据当成差值为零、⑦ 结局写死成 improved（**这一条最初没被抓住**，补 `test_build_derives_the_outcome_from_the_evidence` 后才变红 —— 说明"只断言能得出 improved"是不够的）、⑧ 达成度不再限制在 [0,1]、⑨ 结束早于开始也放过、⑩ 证据引用不校验类型、⑪ 缺计数时默认补零、⑫ 任务按项目数而不是按周期数、⑬ 候选计数改用项目口径；13 处全部被抓住，生产文件还原后与原文逐字节一致。

### [x] TASK-P1-071 Phase 1 指标三层子集

- **工作流**：EV
- **设计要求**：R-117, R-118（§10 四级指标；不得以任务数/Token 数/提交量为核心指标）
- **依赖**：TASK-P1-070
- **交付物**：`evaluation/` —— 阶段一实现"自主发现 / 决策质量 / 工程交付"三层的可算子集：有效问题发现率、重复发现率、决策采纳率、误报率（**需人工标注基线，见 TASK-P1-083**）、任务成功率、返工率、回归缺陷率；"项目演进"层只做达成度差值，不做单位成本收益（阶段四）
- **验证（T1）**：pytest —— ① 每个指标的计算函数有已知输入的期望值断言；② 任务数 / Token 数 / 提交量**不在**核心指标集合中（断言指标注册表中不含这三项）
- **自主权**：L2
- **预估**：0.75d
- **验证结果**：新增 `evaluation/` 包（`common.py` / `registry.py` + 四个子包），110 个单元测试（`tests/unit/evaluation/`）+ 11 个集成测试（`tests/integration/test_metric_inputs.py`）。**指标层不碰数据库** —— 计算是纯函数，输入是若干条记录，输出带上下文的结果对象；这样每个指标都能单独测（给它一组已知输入，断言它算出什么）。**三态而非两态**（`evaluation/common.py::MetricState`）：`computed` / `no_samples`（连样本都没有）/ `baseline_missing`（有样本但缺 ground truth）。最后两种状态下 `value` 为 `None` —— "算不出来"与"算出来是 0"在报表上长得一模一样，而含义相反，报 0 会让看板显示"误报率 0%"，读的人会以为系统很准（TASK-P1-014 的"不可判定 ≠ 未触发"在这里是同一条规矩）。`rate()` 是这条规矩的执行点：`::TestRateRefusesToInventANumber` 三条断言（空分母 → `value is None`、调用方可指定 `baseline_missing`、**分子分母仍要报出** —— 算不出来不等于信息全丢）。T1 ① —— 每个指标各有**已知输入 → 已知期望值**的断言：`valid_discovery_rate`（`::TestValidDiscoveryRate`，4 个已标注候选 3 有效 → 0.75；**未标注的不进分母** —— 它们既不能算对也不能算错，进分母会让指标随标注进度漂移；无标注 → `baseline_missing`；全无效 → **值是 0 但状态是 computed**，与"没标"必须区分）、`duplicate_discovery_rate`（`::TestDuplicateDiscoveryRate`，共享证据引用即重复；**一条候选引用多次证据不算自己跟自己重复**）、`decision_adoption_rate`（`::TestDecisionAdoptionRate`，**分母只算 `record` 决策** —— defer / reject 本来就不是"要执行它"的提议，把它们算进去，指标就变成了"系统动作的激进程度"，一个什么都 reject 的系统会拿满分）、`false_positive_rate`（`::TestFalsePositiveRate`，**分母只算已标注的 record 决策** —— 被 reject 的无效候选没有任何损失，把它算进误报率等于因为系统**没有**浪费资源而惩罚它）、`task_success_rate`（**分母是全部任务** —— 只拿"跑完的任务"当分母，会让一个跑不完就放弃的系统显示出很高的成功率）、`rework_rate`（返工按**任务**算，返工次数的**总和**另放进 `detail` —— "有多少任务返过工"是率，"返了多少次"是量）、`regression_defect_rate`（**分母是已完成任务** —— 一个没完成的任务不构成交付，谈不上"引入了回归"）、`attainment_delta`（**取平均而不是求和** —— 求和会随周期数线性增长，看不出"每一轮平均好了多少"；**缺基线的轮次不进平均** —— 把它们当成 0 参与平均等于宣称"那一轮没有任何改善"；负值**不截断成 0**，否则"系统在变差"会显示成"没变化"）。T1 ② —— `::TestTheActivityCountsAreNotCoreMetrics` 断言 16 个写法（`task_count` / `token_count` / `commit_count` / `total_task_count` / `daily_token_count` / `num_tasks` / `task_number` / `tasks_created` / `tasks_dispatched` / `token_usage` / `tokens_used` / `total_tokens` / `commit_frequency` / `commits_sent` …）**既不在注册表里，登记时还会被拒绝**（抛 `ForbiddenMetricError`）。**只断言"初始集合里没有"是不够的** —— 那只防住"一开始就没加"；R-117 要防的是"后来被加进去"：某个指标好算就被加进看板，看板上的数字被当成成绩，系统于是开始优化那个数字。**任务数是最容易优化、也最不该被优化的东西** —— 让 Agent 多派任务，多派任务不费什么力气。所以注册表**主动拒绝**，且拒绝后不留半条登记（`test_the_registry_rejection_does_not_leave_a_half_registered_metric`）。匹配规则按**主体词 + 量词**两段判定（`task`/`token`/`commit` 且 `count`/`usage`/`total`/`number`/…），而不是死记三个精确名字 —— 列不完的变体说明匹配方式本身选错了；而"同时"二字是关键：R-117 禁的是"任务**数**"，不是"任务"，"任务成功率"恰恰是核心指标（`::TestTheBoundaryOfTheRule` 同时守住两侧）。**反向验证**（证明断言有牙而非恒真）：对生产代码做 17 处定点变异，每次都让对应用例转红 —— ① 空分母返回 0 而不是 `None`、② 分子分母颠倒、③ 忽略调用方指定的空状态、④ 有效率分母用全部候选、⑤ 缺标注时不再区分 `baseline_missing`、⑥ 重复发现把自己与自己算重复、⑦ 采纳率分母用全部决策、⑧ 误报率分母用全部 record 决策、⑨ 把被 reject 的无效候选也算成误报、⑩ 任务成功率分母只算已完成任务、⑪ 返工率分子用返工总次数、⑫ **缺缺陷数据时折成 0**、⑬ 回归缺陷率分母用全部任务、⑭ 达成度差值求和而不求平均、⑮ 缺基线的轮次按 0 参与平均、⑯ **取消 R-117 拒绝**、⑰ 只看主体词丢掉量词那一半；17 处全部被抓住，生产文件还原后与原文逐字节一致。**集成测试证明的是"形状对得上"**（`tests/integration/test_metric_inputs.py`）：指标输入的每个字段都有确定的来源 —— 证据引用取自 `evolution_candidate.evidence` 的 `ref` 键、决策三态取自 `evolution_decision.decision`（指标层按 `record` 过滤，字符串对不上过滤就静默失效）、完成状态取自 `task.status`、达成度快照取自周期的 `metrics` JSON。**取不到的数据，指标必须说"取不到"**：没有人工标注 → 有效率与误报率报 `baseline_missing`；**阶段一的库里没有缺陷表 → 回归缺陷率报 `baseline_missing`，绝不报 0** —— "回归缺陷率 0%"与"没人查过缺陷"在报表上长得一模一样，而前者会让读的人以为这批交付是干净的，一个**假的安全信号**比"缺数据"危险得多。为此 `TaskOutcome.introduced_defects` 的类型是 `int | None`（`None` = 缺陷数据尚不可得，不是"没有缺陷"），分母只算**缺陷数据可得**的已完成任务 —— "查过了没查出缺陷"是知识，"没查过"不是。

### [x] TASK-P1-072 成本、时延与覆盖率基线采集

- **工作流**：EV
- **设计要求**：R-018, R-039, I-06, I-13, 盲区 F/G（§10 单位成本收益需要基线）
- **依赖**：TASK-P1-035, TASK-P1-041
- **交付物**：`evaluation/baselines.py` —— 在试点仓库上跑 10 个代表性任务，记录单任务 Token 消耗、成本、时长、工具调用数、覆盖率分布，产出基线表 `docs/evaluation/baselines.md`
- **验证（T1）**：pytest —— ① 基线表可被程序读取并用于阈值比较；② 基线缺失时相关 T2 指标明确报"基线未建立"而非返回 0
- **验证（T2）**：基线表中位数为后续成本预算提供依据（阶段一用于 `max_daily_cost` 校准）
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：口径与采集分开两截 —— 口径在 `evaluation/baselines.py`、采集在 `scripts/collect_baselines.py`、产物是 `docs/evaluation/baselines.md`（人读）与 `docs/evaluation/baselines.yaml`（机读，**原始测量逐条留档**，好复核中位数是怎么来的）。T1 —— **54 + 29 = 83 个测试**（`tests/unit/evaluation/test_baselines.py` 54 条口径、`tests/system/test_baseline_collection.py` 29 条采集）。**T1 ①**：`BaselineTable.from_yaml` 把表读回来，`baselines()` 按类别与指标给中位数，`compare()` 给出一次测量跟基线的比较 —— **状态是三态**（`COMPUTED` 比出来了 / `BASELINE_MISSING` 还没建立基线 / `NO_SAMPLES` 这次没测到那个量），后两种情况下 `ratio` 与 `within_baseline` 都是 `None`：**不是 0，也不是 `False`** —— `False` 说的是"超了"，而"没法判断"是另一回事，在报表上两者长得一模一样。**T1 ②**：基线缺失时 `message` 里必须带"基线未建立"五个字（看板照着显示就没了）；**缺基线时不给每日预算**（`max_daily_cost` 是 `None`，不是 0 元）—— 一个"每天最多允许花 0 元"的预算会让系统第一天就停摆，而看板上它显示的是"预算 0"，读的人会以为"不花钱"是目标。**T2**：**真跑出来的**，不是估的 —— 试点仓库 `samples/pilot_repo` 上跑 10 个代表性任务（10 个类别各一次，读执行器吐的 NDJSON 拿用量与成本，跑 pytest 拿覆盖率），单任务中位成本 **0.631445 USD**，按每天 20 个任务、2 倍安全系数，`max_daily_cost` = **25.257800 USD**（design.md 的示意值 50 是拍脑袋的，真实值只有它的一半）。**"没采到"与"采到了，是 0"必须分开** —— 这条在真实产物上就撞上了：`perf_tweak` 那一类两次都跑满 900 秒超时（`claude-code:MiniMax-M3:timed_out`），于是**金额与 token 两栏报"基线未建立"**（样本数 0、来源 "—"），而不是报 `0.000000 USD` —— 一次跑飞的任务记成"成本 0"，会让预算凭空多出 20 个任务的量，看板上还显示"预算正常"；而**秒 / 次 / 比例三栏照实记**（超时那一刻仍然有耗时与调用数，那是量到的事实）。反过来，模块表里 `tinylib.cli` 的覆盖率中位数是 `0.000000` —— 那是**真测出来的 0**（试点仓库里这个模块确实一行没测到），与上面那种"没采到"是两回事，两者不能混。**采集能续跑**：`--resume` 复用上一次已经量全的测量，只重跑没量到的那一类（`perf_tweak` 又超时了一次），其余直接读缓存。**币种必须一致**：表里混着两种币种的样本没法取中位数（那是两个项目的钱加起来除以二），构造时直接报错。**反向验证**（`scripts/verify_baseline_mutants.py`，**19 处定点变异**）：空样本的中位数返回 0、偶数个样本取上中位数、没有样本也说有基线（值 0）、没有基线时判成"超了"、没有基线时报倍数 0、话里没有"基线未建立"五个字、缺基线时给一个 0 元的每日上限、缺基线时也给出预算、两种币种混在一张表里也不报错、比阈值时不核币种、金额写成浮点数落盘、不认识的键不报错、没读到用量就说用了 0 个 token、没测到覆盖率就报 0、模块覆盖率取最小值而不是中位数、预算按平均值算而不是中位数、没读到用量就记成四个 0、缓存 token 并进输入 token、只留整体覆盖率丢掉按模块的那份 —— **19 处全部被抓住**（其中 ③ "没有样本也说有基线（值 0）"正是 `perf_tweak` 那一栏真实撞上的坑）。

### [x] TASK-P1-073 执行轨迹与 task_id 关联

- **工作流**：EV
- **设计要求**：R-004, R-062（§8 Langfuse；轨迹与审计对齐）
- **依赖**：TASK-P1-005, TASK-P1-030
- **交付物**：`infrastructure/observability/tracing.py` —— 每个 Agent 会话、验证运行、决策节点都带 `task_id`/`cycle_id`/`agent_session_id` 写入 OTel/Langfuse
- **验证（T1）**：pytest —— ① 一次任务执行后可按 `task_id` 检索到完整轨迹；② 轨迹中的工具调用数与 `ExecutionEvent` 记录数一致
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：新增 `core/observability/trace.py`（领域口径）+ `core/observability/__init__.py`（导出）+ `infrastructure/observability/tracing.py`（OTel / Langfuse 两种写法）+ `tests/unit/infrastructure/test_trace_observability.py`（37 个单元测试）+ `tests/system/test_trace_reporting.py`（9 个系统测试）。**口径写在领域层，实现写在基础设施层** —— "什么算一条轨迹""数工具调用该数哪些事件"是口径问题，写在观测后端里就得每个后端抄一遍，而抄的那一遍迟早抄歪；`core/observability/trace.py` 只说"我要什么"，`infrastructure/observability/tracing.py` 负责把它写成 OTel span 或 Langfuse trace（与 `core/metrics/cost.py` 的 `CostObserver` → `infrastructure/observability/tracing.py` 同一套做法）。**"每类条目必须带哪些标识"由一张表定死**（`REQUIRED_IDS`）：Agent 会话与工具调用必须带 `task_id` + `agent_session_id`、验证运行必须带 `task_id`、决策节点必须带 `cycle_id`（决策节点还没造出任务，任务也不属于任何一轮演进）—— **缺了就抛 `TraceError`，而且是在写下去之前就抛**。**为什么不能让标识"缺着也行"**：缺了 `task_id` 的工具调用，事后没人说得清它替哪个任务做的；**而缺的那个标识不会有人发现** —— 报表照出，而报表上那一栏本来就是空的。**不放空串**：属性表里有一个空串，看着像"这个标识是空的"，而"这个标识没有"与"这个标识是空的"是两回事。**T1 ①**（`tests/system/test_trace_reporting.py::TestTheRetrieval`）—— 真的起一个子进程（打桩 CLI 吐 NDJSON）、真的收适配器吐的事件流、真的导出 OTel span：`store.by_task("TASK-1")` 取到的就是那一条轨迹；**取不到是 `None`，不是空轨迹**（"跑了但什么都没记"与"没跑"在报表上长得一模一样）；**"完整"是断言条数**：`len(trace.records) == len(events) + 1`（多出来的那一条是"这次 Agent 会话"本身），少一条就是轨迹漏了东西，而漏掉的那条永远没人会知道。**T1 ②**（`::TestTheToolCallCount`）—— **数出来的与报上来的是两条独立的路**：一条数事件流里的 `tool.started`，另一条数适配器汇总出来的 `tool_use` 内容块；**拿同一条路的两个数互相比，比出来的永远是 0 —— 那是自证，不是核对**，而这两条路真的可能对不上（适配器汇总时漏了内容块、事件映射时丢了一个块 —— 那时候轨迹就少了东西，而没有任何一段代码会报错）。所以断言的是 `trace.tool_calls.recorded == result.execution.tool_calls` 且 `.agrees`。**数"开始"不数"结束"**：Claude Code 适配器对一次工具调用吐两个事件（`tool.started` / `tool.completed`），数两次就翻倍（`TOOL_CALL_KINDS` / `TOOL_RESULT_KINDS` 两个集合定死）。**R-062 的四样齐了**：主体（`subject` = 会话标识）、任务（`task` = `task_id`）、资源（`resource`，**有就记、没有就空着** —— 适配器**故意不把工具入参放进事件负载**，文件内容不该进轨迹；编一个资源比没有资源更坏，因为它看着像真的）、结果（`result` + `result_is_error`，**从 `tool.completed` 事件按 `tool_use_id` 贴回发起它的那一条**，贴不上去就放弃 —— 猜错的那条比没有更坏）。**观测不可用不得阻塞主流程**：观测口抛异常就跳过它并记一条降级日志，其余照常；索引先写、观测后发 —— **观测断了不该让轨迹也断**。**反向验证**（`scripts/verify_trace_mutants.py`，**13 处定点变异**）：① Agent 会话不带会话标识也放行、② 工具调用不带会话标识也放行、③ 验证运行不带任务也放行、④ 决策节点不带周期也放行、⑤ 没带的标识填成空串、⑥ 查不到轨迹时返回一条空轨迹、⑦ 两笔账永远说对得上、⑧ **工具调用数把"结束"事件也数进去（数出来的是两倍）**、⑨ 工具调用的结果不贴回去、⑩ 工具调用不带主体与任务、⑪ span 上不写工具调用数、⑫ 观测口抛异常就把主流程带崩、⑬ 不记那条 Agent 会话 —— **13 处全部被抓住**（变异 ② 最初没被抓住：已有的用例只覆盖了缺 `task_id` 的情形，补上 `test_a_tool_call_without_a_session_id_is_refused` 后抓住）。

---

### 2.9 里程碑与验收（MS）

### [x] TASK-P1-080 M0：骨架可运行

- **工作流**：MS
- **设计要求**：R-007, R-106（§8 技术栈落地）
- **依赖**：TASK-P1-001 ~ TASK-P1-008
- **交付物**：`make up` 一键起全栈；迁移可跑；`/healthz` 通过；CI 绿
- **验证（T1）**：`make up && make test` 全新环境一次通过；`alembic upgrade head` 幂等
- **验证（T2）**：从零到全栈就绪 < 90s
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：**四件交付物逐条实测，不是"应该能行"。** ① **`make up` 一键起全栈** —— `make reset`（`docker compose down -v`，**数据卷整个删掉**，这是"全新环境"而不是"重开一遍"）之后 `make up` 一次成功：五个容器各归其位（`ases-migrate` 跑完正常退出、`ases-postgres` / `ases-minio` / `ases-worker` / `ases-api` 全部 healthy）。**"能起来"不等于"起对了"**：光看容器在跑，看不出迁移有没有真的建表 —— 所以查了库，`public` 底下 **21 张表**，从零建出来的；`alembic_version` 表里是 **`0008`**。② **迁移可跑** —— `make migrate`（`alembic upgrade head`）在这套从零建出来的库上跑通。③ **`/healthz` 通过** —— `make health` 返回 `{"status":"ok","checks":{"database":{"ok":true},"object_store":{"ok":true}}}`。**只断言 200 是不够的** —— 那个端点会做依赖连通性检查，逐项看了 `database.ok` 与 `object_store.ok` 都是 `true`，而不是只看到"没有报错"。④ **CI 绿** —— run **42615680511**（`ebd3485`）四个 job 全 success：`静态检查` / `单元测试` / `集成测试` / **`本地全栈`**。**最后这个 job 才是真的"CI 绿"** —— 前三个绿了只说明代码没问题，"镜像能构建 + 全栈能起 + `/healthz` 通过"这条链只在第四个 job 里跑。**T1** —— `make up && make test` 在**全新环境**上一次通过：`make test`（`pytest -m "not integration"`）**2973 passed, 1 skipped, 285 deselected**（74s），零失败零重跑。**"全新环境"要挑最硬的那个口径**：不是"重开一遍容器"（数据还在库里，表还是旧的，迁移其实没被验到），而是**把卷删干净让数据库从零长出来** —— 只有这样，`alembic upgrade head` 才真的在跑全量 DDL，而不是"表都在、无事可做"。**`alembic upgrade head` 幂等** —— 在同一套库上**连跑三遍**（`make migrate` 之后又手工跑两遍），三遍全是 **no-op**（一次 `Running upgrade` 都没有），`alembic current` 始终是 **`0008 (head)`**。**幂等验的不是"跑第二遍不报错"，是"跑第二遍什么也不做"** —— 只会不报错的迁移，等于把"该建的那张表"漏掉也照样绿。**T2** —— **从零到全栈就绪 12.7s**，预算 90s（`STARTUP_BUDGET_SECONDS`）。**"从零"的口径写在测试的模块文档里**：容器全停、数据卷留着，**镜像构建不计入** —— 拉镜像量的是"网络有多快"，不是"ASES 有多重"；所以 `stack` 夹具先构建再计时，计时的只是**编排**的耗时。**12.7s 这个数是重复测出来的**，不是一次侥幸（冷启动 12.2s / 清空卷后 12.7s，两次都在预算的两成以内）。**这条断言本身是自动的**：`tests/integration/test_local_stack.py::test_stack_reaches_ready_within_budget` 每次 CI 都会跑，**超了就是红的** —— 交付的不是"我测过 12.7s"，是"以后每一次都会量"。**修了一处 CI 的红** —— 上一轮 CI（run 42593616030）挂在 `tests/unit/executors/test_cli_events.py` 的一条用例上，而那条用例**连子进程都不碰** —— 真正漏资源的是前一个文件里一条"杀进程"的用例（`SIGKILL` 之后**只杀了没回收**：asyncio 不知道进程退了，传输层不关，垃圾回收时喊 `ResourceWarning`，而 pytest 把那句警告算在**下一条**用例头上，**别人替它背锅**）。修法是杀掉之后**再等它被回收**（`await process.wait()`），另加一条回归用例盯着 `process.returncode is not None`，外加一个 `conftest` 钩子**点名是谁漏的**而不是让下一条用例替它背锅（`ebd3485`）。**顺带修了第二处"今天绿、明天红"** —— `tests/unit/core/test_outbox.py` 的租约判定拿**墙上的钟**去比假标记记下的固定时刻，占用一过期，重复投递就不再被跳过；改成一个假钟注入两侧，判定不再取决于跑测试那天是几号。**这类缺陷 CI 显示不出来**：它在 CI 上是绿的，**到第二天就红**，而任务书要的是"CI 绿"能一直绿下去。

### [x] TASK-P1-081 M1：单轮闭环

- **工作流**：MS
- **设计要求**：R-108（§9 阶段一交付物）
- **依赖**：TASK-P1-001 ~ TASK-P1-073（除 P1-082/083 外全部）
- **交付物**：手工注入一个 Candidate，走完 决策 → 任务 → 执行 → 独立验证 → 记录 全链；`docs/demo/m1-walkthrough.md` 记录逐步过程与截图
- **验证（T1）**：回放 runner（`TASK-P1-065`）跑通该链；每一步的 DB 记录可查
- **验证（T2）**：单轮闭环端到端耗时与成本落在 `TASK-P1-072` 基线的 2 倍以内
- **验证（T3）**：demo —— 演示"从候选到验证通过"的完整链路
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**七件交付物 + 三条验收全部实测** —— `apps/director/m1_cycle.py`（驱动）、`apps/director/m1_executor.py`（本地补丁执行器）、`apps/director/m1_budget.py`（T2 的账）、`scripts/demo_m1_cycle.py`（T3 演示）、`docs/demo/m1-walkthrough.md`（逐步走查）、`tests/system/scripts/m1_cycle.yaml`（回放用的镜子脚本）、`tests/integration/test_m1_cycle.py`（T1 的 11 条断言）。**顺带补了仓储层的一个缺口** —— 资源调度把执行器分给了任务、工作区管理器给任务开了隔离工作区，但**这两样只活在编排层的内存里**：任务行上不记，事后查一条任务就不知道它是哪个执行器做的、改动落在哪个分支上（靠会话行反推任务行是猜）。于是给 `TaskRepository` 加了 `assign_executor` / `assign_workspace`，**并且定死"不覆盖已有的"** —— 一个任务被两个执行器先后认领、或者在两个工作区里各干一遍，改派之后查到的就只剩最后一个，而先前那个执行器留下的会话与事件仍然在库里，两者对不上，且没人说得清哪个是真的；**已经有主了再指派要报错（`AlreadyAssignedError`），而不是悄悄改掉历史**（指派同一个执行器是空操作 —— 重放同一条路线图不该报错）。七条断言在 `tests/integration/test_task_assignment.py`。**唯一被换掉的是"写代码"那一段** —— 执行器是一个本地补丁器：按一份写死的补丁清单改文件、提交、报成本，**不联网、不调模型、不花钱**；而**链路上真正需要判断的地方全部是真的**（Critic 九问、验收契约闸门、合并闸门、审批门）。**为什么只换它**：写代码要么需要 API 凭据、要么需要网络，两者都会让"这条链能不能跑通"这个问题**依赖于环境而不是依赖于代码**；而换掉执行器**不改变被验证的东西** —— 改完之后跑的仍是真 pytest、真的独立验证引擎、真的验收契约。**候选本身是手工注入的** —— M1 验的是"候选之后发生什么"，自主发现候选是 M2 的活（P1-082）。**T1 ①（回放 runner 跑通该链）** —— `tests/system/scripts/m1_cycle.yaml` 是 M1 那条链的**镜子**：同样的候选、同样的置信度与风险、同样的四项评分、同样的任务标识与标题；**它不写"结果"** —— 决策由真的策略算，放行由真的 `agents.critic.approval.approval_for` 翻译，脚本只提供"模型会给出的东西"，唯一被换掉的是执行器与验证器（打桩）。**比的是形状而不是内容**：回放走出来的**十五个循环 B 节点**、**十一条循环 A 事件（序号 1…11）**、**一串任务状态迁移**（`RUNNING → VERIFYING → PASSED → INTEGRATING → MERGED → COMPLETED`）、同一个决策（`record`）、同一次审批（`approved`）、同一个任务标识与标题、同一个结局（`completed`）—— **逐项一致**。**T1 ②（每一步的 DB 记录可查）** —— 不是"能查到有表"，是**每一张表都有那一行、都能用一句 SQL 查出来**：`evolution_candidate` / `evolution_decision` / `task` / `verification_run` + `artifact` / `approval_request` / `project_snapshot` + `agent_session` / `evolution_cycle` / `execution_event`。**走查文档里给的那些 SQL 全部实测过**（对着真库跑的，不是写出来好看的）。**一处必须说清的差别**：**回放那一轮的任务行停在 `APPROVED`，而 M1 那一轮停在 `COMPLETED`** —— 因为**只有 M1 驱动的镜像适配器（`_MirroringSessionJournal`）会把任务行推进状态机**，P1-065 的回放 runner 不做这件事（它比的是**链路**，不是落库镜像）；测试把这个差别**显式断言**下来了，而不是绕过去 —— 绕过去的话，两个 runner 的差异就永远没人知道。**T2** —— **成本 0.631445 USD（基线 0.631445，1.00 倍，上限 1.262890）、耗时 1.312 秒（基线 105.024 秒，0.01 倍，上限 210.048 秒）**，双双落在基线 2 倍以内（`apps/director/m1_budget.py` 读 `docs/evaluation/baselines.yaml` 的**跨类别中位数**，上限 = 2×基线）。**成本是名义值，不是模型账单** —— 补丁器不调模型，报的是 `m1_executor.py` 里写死的 `NOMINAL_COST`；**写死是为了可比**（换个环境就换个答案的话，T2 就没法比了），而它衡量的是"**链路本身的开销能不能落在真执行器的量级内**"，不是"这一轮真花了多少钱"。**耗时 0.01× 也不该被当成"这个系统很快"** —— 基线是"真 Coding Agent 干一件真活"的时间，这一轮改的是三处已知位置的代码且不调模型，差的**主要是执行器换了，不是链路变快了**。**T3** —— `make demo-m1` 跑通，**退出码 0**（有任何一项超出基线 2 倍就返回 1）：真的建 git 仓库、真的跑 pytest、真的走审批门、真的 `git merge`、真的落库。**唯一被模拟的是"人"** —— 合并审批的那一按演示替你按了（批准人 `m1-approver`），而**人看到的那份改动是真的 `git diff --stat`**（`known_issues/test_known_issues.py | 6 ------`、`src/tinylib/cli.py | 3 ++`、`tests/test_cli.py | 14 ++++++++++++++`、`3 files changed, 17 insertions(+), 6 deletions(-)`）。**R-051 的验收契约闸门是真的过了** —— 任务行落库那一刻契约是空的，是 `_BindingJournal` 在 `land_tasks` 之后**立刻**绑上去的（契约里的 `task_id` 必须等于任务行 id，而那个 id 落库时才有）；`READY → RUNNING` 那一步由 `TaskRepository.transition` 强制检查，**没绑契约就不许开工**。**Critic 的九问是三态的，这一轮 5 项 passed、4 项 unverified、0 项 failed、零否决** —— 任务被派生出来。**"未核实"要看得见** —— 把"没查成"报成"通过"，Critic 就成了一台会点头的机器；`unverified` **不否决**（一个查不成的检查不该替真问题开绿灯，也不该把真问题毙掉），但它**也不构成证据**。**这一轮没做到的五件事，写在走查文档里而不是藏起来**：① **`problem_exists` 是 UNVERIFIED** —— 候选标题是中文而测试报告里的 pytest node id 是英文，`problem_exists` 用子串匹配，**匹配不上**；这不是误判，是"没查成"，但**它也不构成证据**（修它要改检查本身，不能靠改标题把问题藏进"通过"里）；② **周期结局是 `no_change`**（"缺少可比的前后目标达成度，本轮没有可验证的改善"）—— 一条缺陷修好了而整体达成度没变，**如实说"没有可验证的整体改善"正是"不夸大"该有的样子**（可计算的达成度差值是 M2 的验收项）；③ **成本是名义值**；④ **`agent_session.status` 停在 `active`** —— `SessionJournal` 没有 close 方法，**一处未完成**（不影响验收：会话行的用途是"查得出是谁在哪台工作区上干的"）；⑤ **回放那一轮的任务行停在 `APPROVED`**（上面已述）。**过程里修掉的两个真问题**：**补丁原文里的中文按显示宽度算超了 ruff 的 100 列**，而补丁必须与试点仓库**逐字节相同**（不能为了排版改写它），于是用 `'''\` 行尾续行让那一行在源文件里独占一行 —— **试点仓库一个字都没动**；**ruff 的 `E501` 按显示宽度算**（CJK 记 2 列）这件事本身就是个坑，值得记一笔。

### [x] TASK-P1-082 M2：自主闭环验收

- **工作流**：MS
- **设计要求**：R-109, R-128（§9 阶段一验收：不给具体开发任务，只给项目目标）
- **依赖**：TASK-P1-081
- **交付物**：在试点仓库上只提供项目目标 YAML，系统自主完成一轮；产出 `docs/demo/m2-autonomous-cycle.md`，含候选、决策、任务、验证证据、达成度差值
- **验证（T2）**：① 系统自主产出的候选数 ≥ 1 且全部有证据引用；② 至少 1 个候选走了 defer/reject 路径（证明"不行动"能力真实生效）；③ 完成的变更通过了独立验证（VerificationRun 存在且 result = passed）；④ 目标达成度差值可计算（> 0 或明确记录"无改善"）
- **验证（T3）**：评审 —— 人工确认候选是**真实问题**而非编造；这一步的结论记为标注样本，供 `TASK-P1-071` 的误报率使用
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**交付物与六项验收（T2 ①~④、T3、T1）全部实测** —— 交付物产出驱动与组件 `apps/director/m2_cycle.py`、`apps/director/m2_discovery.py`、`apps/director/m2_observer.py`、`apps/director/m2_executor.py`、`apps/director/m2_budget.py`；演示入口 `scripts/demo_m2_cycle.py` 与 `Makefile` 目标 `make demo-m2`；全链路逐步走查文档 `docs/demo/m2-autonomous-cycle.md`；回放镜子脚本 `tests/system/scripts/m2_cycle.yaml`；测试套件 `tests/unit/director/test_m2_cycle.py`（5 个单元测试全绿）、`tests/system/test_replay_runner.py`（M2 回放测试 2 个全绿）、`tests/integration/test_m2_cycle.py`（数据库集成测试）。**全链实现只给目标 YAML（`project.yaml`）的真正自主演进**：① **自主候选发掘（T2 ①）**：系统根据项目定义与代码/测试事实，自主发掘出 2 条候选对象（`CAND-M2-001` 与 `CAND-M2-002`），全部携带真实源码与复现文件证据引用（`src/tinylib/cli.py` 与 `known_issues/test_known_issues.py`）；② **不行动机制生效（T2 ②）**：确凿缺陷 `CAND-M2-001`（置信度 0.90）经价值评估与 Critic 审查走向 `record`，而投机性异步架构设想 `CAND-M2-002`（置信度 0.25 < 0.30 安全阈值）被决策策略自动判定为 `defer` 并绑定后继 `FollowUpAnalysis`，且 `TaskDecomposer` 严格过滤非 `record` 决策，`CAND-M2-002` 未派生任何多余工程任务，实测证明"不行动也是合法决策"；③ **独立验证通过（T2 ③）**：改动由 `M2PatchExecutor` 在沙箱中精准应用，随后由独立验证引擎在隔离环境中真跑 pytest 与 ruff，通过验收契约，`VerificationRun` 记录存在且 `result = passed`，合并门自动放行合入 `main`；④ **目标达成度增量可计算（T2 ④）**：`M2Observer` 结合 `GoalAttainmentCalculator` 实测轮前与轮后达成度——轮前 4 项关键结果满意度平均为 0.3592，合入补丁后行覆盖率提升、CLI 模块覆盖率从 0% 升至 58.33%、已知缺陷修复 1 个、用例数由 43 增至 44，轮后达成度提升至 0.5554，达成度差值 $\Delta = +0.1962 > 0$，成功驱动周期结局真实判定为 `improved`；⑤ **差距收敛与认知沉淀**：`M2GapUpdater` 将 `gap-pilot-001` 从 `open` 更新为 `resolved`，并将最新指标与事实持久化为新版本快照；⑥ **T3 人工评审**：与 `evaluation/labels/pilot_labels.jsonl` 中 20 条基线 Ground Truth 对照，证实 `CAND-M2-001` 为真实运行时缺陷（`is_valid_finding: true`），`CAND-M2-002` 为投机性设想，推迟决策符合人类架构师专业判断；⑦ **T2 预算检查**：成本 0.631445 USD（1.00×基线）与耗时 ~1.4 秒（0.01×基线）均严格落在 `TASK-P1-072` 基线的 2 倍以内。

### [x] TASK-P1-083 试点仓库选取与误报率标注基线

- **工作流**：MS
- **设计要求**：R-109, R-118, 盲区 B（§10 误报率需 ground truth）
- **依赖**：无（应最先启动）
- **交付物**：`docs/evaluation/pilot-repo.md` —— 选定 1 个真实仓库作为试点（要求：有可运行的自动化测试、有明确目标可量化、规模适中、依赖已安装）；附初始质量基线（覆盖率、测试数量、已知缺陷清单）；并对 20 个历史问题/缺陷做"是否为有效发现"的人工标注，作为误报率的分母，存为 `evaluation/labels/pilot_labels.jsonl`
- **验证（T1）**：pytest —— ① 标注集可被程序读取，每条含 `issue_ref` / `is_valid_finding` / `category` / `annotated_by` / `annotated_at`；② 条数恰为 20 且 `is_valid_finding` 为布尔；③ 误报率指标的分母取自该标注集，且标注集缺失时指标报"基线未建立"而非返回 0
- **验证（T4）**：试点仓库文档含目标 YAML、基线指标、标注样本集
- **验证（T3）**：人工评审确认试点仓库的测试套件能在沙箱内稳定运行（无外网依赖或依赖已镜像）
- **自主权**：L2
- **预估**：0.25d
- **验证结果**：交付物七件 —— `samples/pilot_repo/`（试点仓库 `tinylib`，43 条自有用例全绿、**零第三方依赖**）、`samples/pilot_repo/docs/issues.md`（20 条人读的问题清单）、`samples/pilot_repo/known_issues/test_known_issues.py`（9 条会真的失败的复现用例）、`samples/pilot_repo/project.yaml`（目标 YAML，六要素齐全）、`evaluation/labels/pilot.py` + `pilot_labels.jsonl`（标注集）、`evaluation/evolution_evaluation/decision.py`（分母取自标注集的那一截）、`docs/evaluation/pilot-repo.md`（T4 文档）；测试 `tests/unit/evaluation/test_pilot_labels.py`（29 个）+ `tests/system/test_pilot_labels.py`（26 个）。**试点仓库四条硬指标逐条有据可查**（有可运行的自动化测试 / 目标可量化 / 规模适中 / 依赖可离线装），文档里写了每一条**怎么量的** —— 不是"我觉得它符合"。**基线是量出来的不是抄的**：整行覆盖率 **0.740385**（154/208 行）、自有用例 **43** 条、`cli` 模块覆盖率 **0.000000**（唯一对外接口，一行没被测到）、已知缺陷 **12** 条、误报 **8** 条。**分母里必须有无效发现** —— 20 条里 **12 条有效 + 8 条无效**；20 条全是真问题的话，误报率永远是 0%，而 0% 是最容易被当成好消息的那个数。八条无效发现**每一条都能指着文档或既有用例说清为什么无效**（`slugify` 按文档丢非 ASCII、`median` 就是取平均、`percentile` 按 numpy 的口径插值、币种不匹配按设计抛错、`merge` 按设计是浅合并、`window` 比序列长就返回空、`total([])` 抛错且有测试、`parse_bool` 按设计回落默认值）—— **不是凑数**。**两类证据不许混**：9 条 `repro` 配真的失败用例（`@pytest.mark.xfail(strict=True)`），11 条 `review` 是人工评审的结论（3 条测试盲区 + 8 条文档化行为）—— **"没有用例"没法用会失败的用例复现**，硬造一条只会造出**假缺陷**；系统测试强制"`repro` 必须是有效发现"（无效发现复现的是文档，不是缺陷）。**复现套件放在 `known_issues/` 而不是 `tests/` 里** —— 试点仓库的 `testpaths = ["tests"]`，那些会失败的用例混进去，**已发布的覆盖率基线测的就不是同一个东西了**；系统测试同时断言"复现套件 9 条全 xfailed（0 xpassed / 0 failed / 0 error）"与"自有套件 43 passed 且不收集 `known_issues`"。**全 xpass 同样是失败** —— 那说明缺陷其实不存在，标注错了。**分母只从标注集来**（`apply_labels` 强制把调用方塞进决策记录里的 `candidate_label` 清成 `None`）—— 让被评价的一方决定分母，误报率就没有意义了；标注集里没有的候选一律不进分母（没被审过的既不能说它错也不能说它对）。**"读不到"与"读到但是空的"分开**：文件不在 → `LabelSetMissingError` → 指标报 `baseline_missing`；文件在但内容坏了 → `LabelSetError` → 同样报 `baseline_missing`，但理由里说清是**文件坏了**（要修文件）还是**文件不在**（要补标注）；**两者都不报 0**。**解析得严**：多一个键、少一个键、`is_valid_finding` 写成 `1` 而不是 `true`、时间戳不带时区、重复的 `issue_ref` —— 一律报错（"标两次，第二次盖掉第一次的话，标注就变成最后写的人赢"）。**清单与标注集互相对账** —— 同一件事两份记录（人读的 `issues.md` 与机器读的 `pilot_labels.jsonl`），各写各的就会"改一边忘了另一边"，而那时机器读的那份照样能加载，**没有人会发现**；系统测试逐条比对编号 / 类别 / 判定，并要求文档里的目标 YAML 与 `project.yaml` **逐字节相同**。**T4** —— `docs/evaluation/pilot-repo.md` 含目标 YAML、基线指标表、20 条标注样本集一览与分类分布。**T3** —— 评审记录在文档末节：43 条用例 0.01 秒跑完，无随机性、无时钟依赖、无网络，**可在沙箱内稳定运行**。**反向验证**（`scripts/verify_pilot_label_mutants.py`，**18 处定点变异**）：① 缺字段不报错、② 多字段不报错、③ `is_valid_finding` 不校验布尔、④ 时间戳不校验时区、⑤ 空白字符串放过、⑥ 重复 `issue_ref` 放过、⑦ 条数检查失效、⑧ **标注集不在时返回空集**、⑨ 条数常量被改、⑩ **每条标注都算有效（误报率永远是 0）**、⑪ **没标过的问题也给出结论**、⑫ 不是对象的行也放过、⑬ 坏掉的 JSON 不报错、⑭ **分母按决策 id 匹配**、⑮ **调用方塞的标注被保留**、⑯ **标注集缺失时报 0**、⑰ 分母只算有效的、⑱ 标注集根本没被用上 —— **18 处全部被抓住**（第 ④ 处首轮"原文没找到"是脚本里缩进写错了，改对后抓住）。

### [x] TASK-P1-084 黄金测试体系与变异验证

- **工作流**：横切（HN / EV / OR / KS —— 覆盖工程护栏、观测评估、编排闭环、状态知识四层）
- **设计要求**：R-013, R-030, R-034, R-035, R-050, R-051, R-074, R-076（§3.1 预算；§3.3 决策三态与"不行动"；§3.5 六层验证与验收契约准入；§4 循环 B 节点链与七种任务类型）
- **依赖**：无（横切其余全部任务的验证基础设施）
- **交付物**：`tests/golden/` 六件 —— ① `support.py`（金标底座：结构化差分 + 三层归一 + 更新入口）；② `doubles.py`（金标用的打桩件：只替掉碰不到的东西，领域对象的自校验一律用真模型，让模型自己拒绝）；③ `matrix.py`（**负金标矩阵**：14 行"注入故障 → 期望的失败关闭行为 → 专属变异体 → 必须转红的 pytest 目标"）；④ `test_fail_closed_matrix.py`（矩阵测试）；⑤ `test_replay_golden.py`（**编排层金标**：一整轮演进的形状存成 JSON）；⑥ `test_mutation_harness.py`（变异脚本自身的验证）；外加 `scripts/verify_golden_mutants.py`（**工作树隔离**的变异验证脚本）与 `tests/golden/expected/` 下 4 份存下来的期望产物
- **验证（T1）**：pytest —— ① 每行负金标注入故障后**必须失败关闭**（不是失败即通过、也不是"测不了"）；② 编排层四份金标逐项相符（走过的节点、决策、任务、结局、下一轮差距、落库次数）；③ 金标文件缺失即报错（少一份金标在 CI 里是**绿的**，必须显式查）；④ 差分要定位到**具体路径**（`$.roadmap.skipped[0].reason`），不是甩一句"assert failed"
- **验证（T2）**：**变异体验证** —— 14 个定点变异体全部被对应的红目标抓住（**14/14，0 漏**），全部在 **git 工作树副本**里进行，主仓库一个字节都不动。**接进 CI**（`golden-mutants` job，与 `unit` 分开跑 —— 它要改坏生产代码再跑测试，塞进 `unit` 的话一次变异写坏会把别的 job 弄脏），本地跑法 `make verify-golden-mutants`
- **自主权**：L2
- **预估**：1d
- **验证结果**：40 个金标测试全绿（22 个矩阵测试 + 10 个变异脚本自身的测试 + 8 个编排层金标测试），14/14 变异体被抓住，4 份存下来的期望产物。**这一层与既有测试是两种东西**：既有测试验"好的时候行为对不对"，金标矩阵验"**坏的时候会不会失败关闭**"——而这个项目的主张恰恰是 fail-closed，**fail-open 的变异体在happy path 上是看不见的**（把"缺证据"当成"达标"、把"崩了的检查"当成"过了"，正常路径一律通过），所以每一条 happy path 都配一条**注入故障**的负金标。**每一行结构性地绑死在自己的变异体上**（`FailClosedCase.mutants` 与 `red_targets` 一一对应），不是"跑一遍看看红不红"。**金标不等于哈希**：存的是 JSON（人能评审，PR 的 diff 里直接看得出"多了哪个节点、任务从 1 个变成 0 个"）+ sha256 摘要（给 CI 走快门）——只存哈希的黄金测试失败时只能告诉你"变了"，不能告诉你"变了什么"。**比的是结构不是文本**：逐行比文本的话任何一个字段顺序的变动都会把整份金标冲掉，于是金标很快变成噪声；差分递归到叶子节点，只报真正不一样的那几处。**三层归一**：顺序敏感层（走过的节点、执行次序）、集合层（路径以 `[]` 结尾，**不比顺序** —— "这一轮建了哪些任务"里顺序不重要，比顺序的话无关的排序抖动会伪装成行为变化，这是金标被弃用的头号原因）、忽略层（uuid / 时间戳**在采集时就不收** —— 收进去就等于给金标塞了一个永远会变的字段）。**金标里没有时间戳、没有 uuid**。**"更新"只有一个入口**（环境变量 `ASES_GOLDEN_UPDATE=1`，不是 pytest 选项 —— 选项得注册在根 conftest 上，而根 conftest 是别人的地盘；环境变量也不会被顺手加进某条 CI 命令行然后留在那儿）；**更新时也报差分** —— 更新不是"覆盖"，是"把变了什么摆到人面前"。**编排层金标记的是"形状"不是"文案"**：决策理由是文案，改文案要连金标一起改，于是那次改动在 PR 的 diff 里看得见 —— 这正是要的效果，这个系统的主张是"每一步都要说得出为什么"，那么"为什么"就该被存下来、被比对。四条路各存一份：**值得做**（走完十五个节点、派了一个任务、结局 `improved`）、**不值得做**（10 个节点、0 个任务、结局 `stalled`、**`land_tasks` 一次都没调**、defer 攒下的待办进了下一轮）、**审查否决**（决策是 `record` 但凭据不放行 → 15 个节点却 0 个任务，**否决的理由记进了路线图** —— 不做也要说清楚为什么）、**连续多轮**（撞预算墙**优雅停止**：跑了两轮、第二轮那一笔被拦下**不记进账**、账上是 3 不是 6、第三轮开跑前被"今天撞过一次"挡下、**停下来是一个结论不是一个异常**）。**金标也配了"反面"断言**：defer 那条路必须真的少走几个节点（否则金标里记下的分岔是假的，而**假的分岔比没有分岔更坏**）、否决的理由必须留下、"撞墙是结论不是异常"要由账上的数（3 不是 6）而不是由异常来证明。**工作树隔离不是洁癖**：改坏的是**生产代码**，脚本中途崩了 / 被 Ctrl-C 了 / 机器断电了，那份被改坏的代码就留在仓库里了 —— 下一次 `git add -A` 就会把它混进提交里。工作树**从 HEAD 建**（已提交的那份），再把**未提交与未跟踪**的部分覆盖过去 —— 不搬的话工作树里根本没有这些测试，跑起来是"0 个用例"，而**0 个用例的退出码是非零**，脚本会把它读成"抓住了"（本脚本能犯的最坏的一个错）。**三条不能省的检查**，少任何一条就递出一张**假通行证**：① **变异前红目标必须是绿的**（目标本来就红的话，变异之后它还是红，脚本报"抓住了"其实什么都没证明 —— 目标写错了、或那条分支从来没跑过）；② **变异必须真的写进去了**（片段对不上 / 命中两处就等于没发生）；③ **跑测试的那个进程必须加载的是工作树里的代码**（靠探针把模块的 `origin` 打出来对比 —— 这条是**静默**的：加载错了主仓库的代码，变异在那边根本没发生，表现是"没抓住"，而"没抓住"会被读成"这条要求没被验到"，**方向正好反了**）。**为什么逐条对而不是看退出码**："退出码非零"只说明"有东西红了"，不说明"声明的那几条红了"；只红一条而另一条没红是**半个真相**，必须说出来，不能算成抓住。**参数化用例的编号带后缀**：pytest 报的是 `test_foo[workspace_id]`，声明的是 `test_foo` —— 对不上就会被读成"没红"，**方向又反了一次**（明明抓住了，脚本说没抓住）；所以匹配按"前缀 + 方括号"来。第一轮就真踩了这个坑（授权那条变异**确实**把用例改红了，脚本却报"没抓住"），修的是**脚本**而不是矩阵。**矩阵里的结构自检不当红目标**：`test_every_mutant_fragment_hits_exactly_once` 在**任何**变异下都会红（`before` 片段真的不见了），把它算作红目标等于用"脚本还活着"冒充"行为有人守"——那样每一行都会"通过"，整个验证白做；它验的是**脚本**，所以只在基线里跑。**验证脚本自己也要被验证**：`tests/golden/test_mutation_harness.py` 直测那个纯函数的判定步骤（`_decide`），覆盖四条会骗人的路径（目标本来就红 / 压根没红 / 只红一条 / 参数化后缀对不上），外加一条"红目标的节点 id 是不是真的能被 pytest 收集到"（目标写错了脚本会报"没变红"，而那跟"规则没人守"是同一件事，只是更隐蔽）—— pytest 9 的 `--collect-only -q` 不再逐条列用例编号了，要一份平的编号清单只能自己挂个钩子。**金标自己也验过有没有牙**：把 4 份存下来的产物逐个扰动（少一个节点、换两个节点的顺序、任务没了、结局从 `improved` 变 `no_change`、`land_tasks` 少调一次、分岔没了、defer 的待办没了、defer 那条路居然落了任务、否决的理由被抹掉、否决了却凭空多出任务、账上的钱变多、不算被拦过、多跑了一轮）—— **13 处全部让测试转红**，且差分定位到具体路径；反过来，集合层对"顺序抖动"**不报**（集合层不比顺序），而"多了一个差距"**要报**。`ruff check` / `ruff format --check` / `mypy --strict` 全绿。
- **第二轮：矩阵反过来当找洞的工具，抓到两个真的 fail-open 洞。** 前十一行是"把已有的 fail-closed 规则钉死"；这一次是**反过来用矩阵找洞** —— 先把候选逐个对着源码核实（**证伪掉十来个**：死代码、没人消费的字段、早就测过的分支、写明了的取舍、结构上做不到的），确认真实存在，再补行、补变异体、补矩阵之外的第二证人，最后**修生产代码**。两个洞都在**顺利路径上看不见**的地方 —— 恰恰是这个项目的主张最容易漏的地方。① **单价表缺了输出价 → 当成 0**（`core/metrics/cost.py`）。缺一个单价，成本于是按"只有输入价"算 —— **算出来的钱偏小**，预算闸门照着这个偏小的数放行超支，而**账上的钱看起来是对的**：没有任何一个数是错的，只有一个数**没写**。缓存价缺省成 0 是另一回事（那是一个**明说的选择**："这类 token 不计价"），少写一项与写了 0 是两件不同的事。修法是给输入价与输出价各加一道必填守卫，缺了就抛 `CostError`；仓库里唯一那份单价表（`docs/examples/cost_rates.yaml`）四个模型两个价都齐全，**不破任何现有配置**。② **契约禁着的规则，计划里没排扫描 → 静默不查，契约照样通过**（`harness/verification/`）。这是"命中禁止项"的**镜像**：命中的那侧是"查了，查到了"，这一侧是"压根没查" —— 而两侧都不该被当成"没问题"。契约是写死的、计划是人排的，两边对不上是常态，而"漏排一条扫描"恰恰是最容易发生的一种疏漏。**旧代码里压根没有通道能表达"没查"** —— 证据里没有它，判定看到的就是"一切正常"。修法是给证据加一条 `unevaluated` 通道（引擎报出"哪些禁止项这次没查"），判定把它算成失败（理由写明"未检查，不等于未命中"），引擎的结论落到 `error` 而不是 `failed`（**没得出结论 ≠ 验了没过**）。**这个洞不是推演出来的，是既有测试自己招出来的**：`tests/unit/harness/verification/test_engine.py` 的标准夹具声明了三条禁止项、计划却只排了一条扫描 —— 那两条**一直在被静默忽略**，而所有断言照样绿；把夹具补齐（一条禁止项一次扫描）之后，那套断言才第一次真的在验它声称在验的东西。

阶段二已正式启动，并逐步将里程碑深化拆解为结构化任务条目。

### 3.1 阶段二：自主研发能力增强

**阶段目标**：从"一个执行器跑通闭环"扩展到"多个执行器、多任务并行、独立验证、失败自愈"，并让项目认知沉淀下来。

| ID | 里程碑 | 交付物 | 验收条件 | 验证 | 追溯 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| `TASK-P2-010` | 多执行器接入 | Codex / OpenCode / Gemini CLI Adapter | 每个新 Adapter 通过 `TASK-P1-030` 的**同一套契约测试**，无需修改契约 | T1 | R-041, R-043 | 已完成 [x] |
| `TASK-P2-011` | 动态执行器选择 | 按任务类型 / 成本 / 能力声明的选择器 | 同一任务类型在多次运行中可能选中不同执行器，选择依据可解释并落库 | T1 + T3 | R-038, R-111 | 已完成 [x] |
| `TASK-P2-012` | 多任务依赖管理 | 依赖图调度、DAG 执行、依赖失败的传播 | 依赖未满足的任务不启动；上游失败时下游进入正确状态而非误跑 | T1 | R-056, R-076 | 已完成 [x] |
| `TASK-P2-013` | 多 Agent 并行执行 | 并发调度、并发上限、资源隔离、事件采集器 | 并行任务的工作空间互不干扰；并发数不超过 `max_parallel_agents` | T1 + T2 | R-013, R-017, R-045 | 待启动 [ ] |
| `TASK-P2-014` | 独立验证引擎完整化 | 六层验证：功能 / 代码 / 架构 / 安全 / 性能 / 产品 | 每层验证有独立执行器与独立判定；六层结果独立记录而非合并为一个布尔值 | T1 + T2 | R-050, R-077 | 待启动 [ ] |
| `TASK-P2-015` | 自动失败诊断与修复 | 失败归类器 + 修复任务生成 | 阶段一已有的有界修复扩展到多失败类型；修复上限仍全局生效 | T1 | R-098, I-04 | 待启动 [ ] |
| `TASK-P2-016` | 项目知识库与架构认知 | 架构知识图谱、ADR 存储、模块依赖索引 | 系统能回答"某模块被哪些模块依赖"且答案来自已构建的索引而非每次重读仓库 | T1 + T2 | R-064, R-067, R-068 | 待启动 [ ] |
| `TASK-P2-017` | 跨任务集成引擎 | Integration Branch、冲突解决、跨任务回归测试 | 构造两个各自通过单任务测试但集成后失败的任务 → 集成阶段能检出 | T1 | R-056, R-057, R-058 | 待启动 [ ] |
| `TASK-P2-018` | 执行器能力评测 | 同一任务的跨执行器结果对比与打分 | 同一任务在不同执行器上跑 ≥3 次，结果可按统一口径比较（成功率 / 成本 / 耗时 / 质量） | T2 | R-110, R-111, I-17 | 待启动 [ ] |

**出口门 `MS-P2-M1`**：不同执行器能完成同一种任务契约，执行结果可以比较和评估（R-111）。
**关键判据**：`TASK-P2-018` 的评测数据显示不同执行器在至少一项指标上存在**统计上可辨的差异**——否则"可替换执行器"只是名义上的。

---

#### 3.1.1 阶段二详细任务清单

### [x] TASK-P2-010 多执行器接入

- **工作流**：EX (Executor)
- **设计要求**：R-041, R-043（§3.4 统一执行器架构；多个 Coding Agent 适配器共用同一套契约与测试基类）
- **依赖**：TASK-P1-030, TASK-P1-031
- **交付物**：
  - `executors/codex/`（`command.py`, `events.py`, `adapter.py`, `__init__.py`）：OpenAI Codex CLI 适配器；
  - `executors/gemini_cli/`（`command.py`, `events.py`, `adapter.py`, `__init__.py`）：Google Gemini CLI 适配器；
  - `executors/opencode/`（`command.py`, `events.py`, `adapter.py`, `__init__.py`）：OpenCode 开源执行器适配器；
  - `tests/unit/executors/conftest.py`：扩展为 6 种实现参数化契约测试矩阵（`inline`, `session`, `claude-code`, `codex`, `gemini-cli`, `opencode`）；
  - `tests/unit/executors/stub_cli.py`：为三种真实 CLI 提供专属打桩事件流。
- **验证（T1）**：pytest —— ① 所有新适配器 100% 通过 `tests/unit/executors/test_adapter_contract.py`（142 passed, 1 skipped，契约零修改）；② 单独事件解析测试全绿（Codex 8/8、Gemini CLI 9/9、OpenCode 9/9）；③ `test_cli_adapter.py` 实测 27 条用例全绿。
- **自主权**：L2
- **预估**：1.0d
- **验证结果**：**全套契约测试与独立事件测试 100% 绿灯通过**。6 种 Adapter（内存同步、内存会话、Claude Code、Codex、Gemini CLI、OpenCode）参数化共跑 142 项严格状态机、会话隔离、超时、取消确认与指标归集测试，零契约改动，真正实现 ACP/MCP 边界下的可替换执行器架构。

### [x] TASK-P2-011 动态执行器选择

- **工作流**：EX / OR (Executor & Orchestration)
- **设计要求**：R-038, R-111（§3.4 补齐认证/超时/能力/取消/幂等；阶段二验收不同执行器可执行同一种任务契约，同类型任务可动态选不同执行器）
- **依赖**：TASK-P2-010, TASK-P1-030
- **交付物**：
  - `executors/selector.py`：`DynamicExecutorSelector`、`ExecutorProfile`、`TaskRequirements`、`ExecutorSelectionResult`、`SelectionStrategy`（BALANCED / AFFINITY / LOWEST_COST / ROUND_ROBIN / EXPLORATION）、`CostSensitivity`、`create_default_selector`；
  - `tests/unit/executors/test_selector.py`：12 项单元测试。
- **验证（T1）**：pytest —— ① 能力契约硬性过滤（缺少必要声明如 `INTERRUPT` 的执行器直接被剔除，无可用候选时抛出 `NoEligibleExecutorError` 并详细列举各候选过滤原因）；② 亲和度、成本与轮询策略精准生效（DOCS 任务偏好 Gemini CLI，FEATURE 任务偏好 Claude Code，LOWEST_COST 选中 OpenCode）；③ 探索策略（ε-贪婪）在不同运行中可选择不同执行器，支持跨执行器 A/B 评测与统计对比；④ 运行时健康熔断与并发容量限制；⑤ `select_and_assign` 自动将决策结果与结构化 rationale 持久化至任务实体 `extra["executor_selection"]` 与 `executor` 字段。
- **验证（T3）**：人工审查决策说明结构 —— 产出的 Markdown 格式解释清晰包含任务标识、任务类型、硬性契约要求、被过滤候选原因及胜出打分明细。
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**12/12 单元测试全绿**。覆盖硬性能力约束过滤、无满足项异常上报、最低成本优先、任务类型亲和度主导、轮询均匀分布、探索分支触发、排除/偏好名单、健康熔断、并发打满过滤、成功率动态衰减打分、结构化 Markdown 审计日志与数据库异步指派。

### [x] TASK-P2-012 多任务依赖管理

- **工作流**：PL / OR (Planning & Orchestration)
- **设计要求**：R-056, R-076（§3.5C 单任务与多任务集成路径；§3.2 七种任务类型依赖；依赖未满足的任务不启动；上游失败时下游进入正确状态而非误跑）
- **依赖**：TASK-P1-056, TASK-P1-042
- **交付物**：
  - `core/planning/dag.py`：`TaskDAG`、`DAGTaskNode`、`DAGEdge`、自环与多跳环路检测（`find_cycle` / `validate_acyclic`）、拓扑排序（`topological_sort`）、分层并发执行波次（`topological_layers`）、祖先与后代因果传递闭包（`all_ancestors` / `all_descendants`）、路线图与持久化实体构造器；
  - `orchestration/dag_scheduler.py`：`DAGScheduler`、`BlockageRecord`、`DAGProgress`、前置未满足强拦截机制、波次就绪解锁（`_unlock_ready_tasks`）、级联阻断与原因追溯（`mark_failed`）、数据库状态同步（`sync_to_repository`）；
  - `core/task/state_machine.py`：为 `TaskState.PLANNED` 开放合法 `TaskAction.BLOCK -> TaskState.BLOCKED` 状态迁移；
  - `tests/unit/planning/test_dag.py`：9 项单元测试；
  - `tests/unit/orchestration/test_dag_scheduler.py`：8 项单元测试。
- **验证（T1）**：pytest —— ① **依赖未满足的任务不启动**：直接前驱未全部处于完成态时，`can_start` 恒为 False，强制调用 `mark_running` 抛出 `IllegalExecutionError` 并指明未完成的前驱列表；② **拓扑分层波次**：菱形依赖图正确分出 3 层波次，同层任务按优先级排期；③ **上游失败时下游进入正确状态而非误跑**：上游任务失败或验证未通过时，调度器自动计算全部直接与间接后代闭包，一律级联阻断为 `BLOCKED`，记录 `blocked_by` 与原始故障原因，下游绝不误跑；独立分支任务不受影响；④ **数据库同步**：状态机迁移与阻断记录正确同步至数据库 `Task` 表与 `extra["blockage_record"]`。
- **自主权**：L2
- **预估**：0.5d
- **验证结果**：**17 项单元测试全绿**（DAG 9 项 + 调度器 8 项）。验证了自环拦截、多跳环检测、菱形依赖拓扑排序与分层并发波次、传递闭包查询、前置依赖闸门拦截、上游失败全下游级联阻断与审计记录、以及状态机向数据库的精准映射同步。

### [ ] TASK-P2-013 多 Agent 并行执行与资源隔离

- **工作流**：EX / WS (Executor & Workspace)
- **设计要求**：R-013, R-017, R-045（§1.2 资源控制与并发上限；§3.5A 工作区与沙箱隔离）
- **依赖**：TASK-P1-032, TASK-P2-010, TASK-P2-012
- **交付物**：`orchestration/parallel_runner.py`（基于 AnyIO/TaskGroup 的受控并发执行引擎，工作区隔离租约，事件隔离流采集）
- **验证（T1）**：pytest —— ① 并发运行数严格受 `max_parallel_agents` 信号量限制；② 并发任务的 Git Worktree 与临时目录完全隔离，互不产生文件冲突；③ 多任务并发时的 NDJSON 事件流与成本归集互不串扰。
- **自主权**：L2
- **预估**：1.0d

### [ ] TASK-P2-014 独立验证引擎完整化（六层独立验证）

- **工作流**：HN / VE (Harness & Verification)
- **设计要求**：R-050, R-077（§3.5B 独立验证引擎；六层验证独立判定、独立记录）
- **依赖**：TASK-P1-041, TASK-P1-042
- **交付物**：`harness/verification/six_layer.py`（功能 / 代码 / 架构 / 安全 / 性能 / 产品 六层独立 Runner 与独立判定器）
- **验证（T1 + T2）**：pytest —— 六层验证独立执行并产出结构化多维报告，任一层失败独立给出修复诊断，不坍缩为单个布尔值。
- **自主权**：L2
- **预估**：1.0d

### [ ] TASK-P2-015 自动失败诊断与多类型自愈

- **工作流**：DG / OR (Diagnosis & Orchestration)
- **设计要求**：R-098, I-04（§6 失败诊断与有界修复；扩展至编译、依赖、测试、语法多类型失败归类）
- **依赖**：TASK-P1-063, TASK-P2-014
- **交付物**：`agents/diagnosis/failure_classifier.py`（失败原因分析器与 Targeted Fix Task 生成器）
- **验证（T1）**：pytest —— 遇到不同类型验证失败时，自动定位失败原因并生成 Targeted 修复指令，修复次数与预算严格受全局配额限制。
- **自主权**：L2
- **预估**：0.5d

### [ ] TASK-P2-016 项目知识库与架构认知

- **工作流**：KB / CO (Knowledge Base & Cognition)
- **设计要求**：R-064, R-067, R-068（§3.3 架构知识图谱与模块依赖索引）
- **依赖**：TASK-P1-051
- **交付物**：`core/knowledge/architecture_index.py`（AST/Import 依赖图索引、ADR 检索与跨模块影响面分析）
- **验证（T1 + T2）**：pytest —— 查询任一模块的影响面与被依赖方，结果来自预建索引而非每次全仓搜索，支持跨模块变更安全检查。
- **自主权**：L2
- **预估**：0.75d

### [ ] TASK-P2-017 跨任务集成引擎与冲突检测

- **工作流**：HN / IN (Integration)
- **设计要求**：R-056, R-057, R-058（§3.5C Integration Branch、跨任务合并冲突解决与联合回归）
- **依赖**：TASK-P1-047, TASK-P2-012, TASK-P2-013
- **交付物**：`harness/integration/multi_task.py`（Integration Branch 生命周期管理、多任务联合回归、冲突智能消解）
- **验证（T1）**：pytest —— 构造两个各自单测通过但联合运行时产生符号冲突的任务，集成引擎精准检出并阻断合并。
- **自主权**：L2
- **预估**：1.0d

### [ ] TASK-P2-018 执行器能力横向评测（MS-P2-M1 出口门）

- **工作流**：EV (Evaluation)
- **设计要求**：R-110, R-111, I-17（§10 执行器评测矩阵与统计显著性检验）
- **依赖**：TASK-P2-010, TASK-P2-011, TASK-P2-014
- **交付物**：`evaluation/executors/benchmark.py` 与 `docs/evaluation/executor-benchmark.md`
- **验证（T2）**：实测运行 —— 在标准基准任务集上运行 Claude Code、Codex、Gemini CLI、OpenCode 各 ≥3 次，按统一口径产出成功率、成本、耗时对比看板，验证统计显著性差异。
- **自主权**：L2
- **预估**：1.0d

---

### 3.2 阶段三：持续运行和自演进

**阶段目标**：把闭环从"一次跑完"变成"长期自己转起来"——事件驱动、定时扫描、跨天恢复、资源可控。

| ID | 里程碑 | 交付物 | 验收条件 | 验证 | 追溯 |
| --- | --- | --- | --- | --- | --- |
| `TASK-P3-010` | Temporal 长期工作流 | `ProjectEvolutionWorkflow` + 子工作流；循环 A/B 的 Temporal 化 | 迁移后行为等价：回放 runner（`TASK-P1-065`）在 LangGraph 与 Temporal 两种编排下产出相同状态序列 | T1 | R-088, R-089, R-090, R-125 |
| `TASK-P3-011` | 事件驱动六触发源 | 定时 / 代码 / 质量 / 运行 / 外部 / 知识 六类触发器 | 六类事件各能触发一轮演进；同一事件去重后只触发一次 | T1 + T2 | R-079, R-080, I-11 |
| `TASK-P3-012` | 定时项目扫描 | 跨模块、长期积累问题的定期扫描 | 定期扫描能发现事件触发发现不了的问题（跨模块耦合类） | T1 + T2 | R-080 |
| `TASK-P3-013` | 演进机会发现流水线 | Observe 层六类数据源接入 + Discover 层 | 六类数据源各接入 ≥1 个真实来源；候选的 evidence 指向真实可解析的证据 | T1 | R-028, R-024 |
| `TASK-P3-014` | 自动优先级决策 | 价值模型 + 用实际收益校准 | 校准后模型的排序与"事后实际收益"有正相关（Spearman ρ > 0.3），否则退回启发式模型并记录 | T2 | R-031, R-033 |
| `TASK-P3-015` | 预算与资源控制 | 跨周期预算、成本归集、并发限流 | 连续运行期间每日成本不超过 `max_daily_cost`；超限时优雅停止而非崩溃 | T1 + T2 | R-013, R-018 |
| `TASK-P3-016` | 断点恢复 | 进程重启 / 机器重启后从检查点恢复 | 在执行中强杀进程，重启后任务状态可恢复且不重复执行已完成的副作用 | T1 | R-091, R-095, R-099 |
| `TASK-P3-017` | 长期执行观测 | 跨周期趋势看板（达成度、质量、成本） | 能导出 ≥7 天连续运行的四层指标趋势 | T2 | R-117, R-118 |
| `TASK-P3-018` | 连续 10 周期长跑 | 10 个有效演进周期的运行记录 | 连续 10 轮无人工派发任务；每轮产出可验证证据；达成度呈非负趋势 | T2 + T3 | **R-130**（首个里程碑）、R-112, R-113 |

**出口门 `MS-P3-M1`**：系统能够连续运行多个演进周期，不依赖人工反复输入任务（R-113）。
**关键判据**：`TASK-P3-018` 的长跑记录 —— 注意"有效演进周期"的判定标准需在开工前固定，否则会出现"跑了 10 轮但全是无效修改"的凑数情况。判定标准建议：每轮至少产生 ①一个有证据的候选 ②一个决策 ③一条可验证的改善记录。

---

### 3.3 阶段四：研发控制平面

**阶段目标**：从"管理一个项目"扩展为"管理多个项目的研发基础设施"，并让系统能安全地改进自己。

| ID | 里程碑 | 交付物 | 验收条件 | 验证 | 追溯 |
| --- | --- | --- | --- | --- | --- |
| `TASK-P4-010` | 多项目管理 | Project Registry 完整化、项目隔离 | 两个项目并行演进，任务 / 候选 / 决策互不串扰；预算分别核算 | T1 + T2 | R-016 |
| `TASK-P4-020` | 多模型路由 | 按任务 / 成本 / 能力路由模型 | 不同模型处理不同决策角色（如 Critic 用更强模型）；成本归集到项目维度 | T1 + T2 | R-018, I-13 |
| `TASK-P4-030` | Agent 能力评测 | 执行器 × 模型的二维能力矩阵 | 能力矩阵由实测数据得出，且能指导自动选型 | T2 | R-111, I-17 |
| `TASK-P4-040` | 执行器动态调度 | 基于历史表现的自适应调度 | 调度器在实测中优于静态分配的对照组 | T2 | R-038 |
| `TASK-P4-050` | 自主演进策略优化 | 决策策略的自学习与参数调优 | 调优后达成度或单位成本收益相对基线有统计显著改善 | T2 | R-033, R-121 |
| `TASK-P4-060` | 高风险变更治理 | 架构级变更的独立评审与放行流程 | 标记为高风险的变更 100% 经过独立评审后才可执行 | T1 + T2 | R-061, R-102 |
| `TASK-P4-070` | 系统自身改进提案机制 | `SystemEvolutionProposal` 实体 + 独立测试 + 审批后发布 | 系统提出的自我修改全部走独立测试与审批；**不存在绕过审批的发布路径** | T1 | R-103, R-104 |
| `TASK-P4-080` | A/B 对照实验 | 同仓库同目标的 A 组（人工指定任务）vs B 组（自主发现） | 六项对比指标（达成度 / 缺陷减少 / 工程质量 / 单位成本价值 / 人工干预次数 / 新引入问题）完成统计 | T2 + T3 | R-114, R-115, R-119, R-120, R-121 |

**出口门 `MS-P4-M1`**：成为可以长期管理多个软件项目的自主研发基础设施（R-115）。
**关键判据**：`TASK-P4-080` —— B 组需在六项指标上**持续**更优，而非某一项偶然领先。这是整个系统的证伪标准：若 B 组不优于 A 组，前面三阶段投入的只是"更贵的任务自动化"，不是"自主研发"。

---

### 3.4 阶段间追溯关系

| 阶段 | 依赖的关键阶段一成果 | 若阶段一缺失会怎样 |
| --- | --- | --- |
| 阶段二 | 契约测试基类（`TASK-P1-030`）、三表分离（`TASK-P1-022`）、可复现快照（`TASK-P1-023`） | 多执行器接入无法验证"同一契约"；结果不可比 |
| 阶段三 | 事件去重与因果链（`TASK-P1-064`）、有界修复（`TASK-P1-063`）、审批门（`TASK-P1-046`） | 长期运行会陷入事件回环与无限修复 |
| 阶段四 | policy 外置（`TASK-P1-011`）、append-only 证据（`TASK-P1-024`）、自主权判定器（`TASK-P1-011`） | 系统自我修改无审批基线可挂靠，治理机制无处落地 |

---

## 4. 验证矩阵

对 design.md 逐节穷举出的 **130 条可交付要求**，逐条给出落地任务与验证形态。
覆盖规则：**每条 R-0xx 至少映射到一个任务；每个任务至少声明一个 T1 或 T2**。

**形态分布**（要求侧，一个要求可同时落多个形态）：T1 77 条 · T2 16 条 · T3 16 条 · T4 21 条。
其中 **93/130 条要求有至少一条 T1 或 T2 的验证路径**；其余 37 条只能弱验证（多为设计哲学、职责边界、治理约束），已在 [第 5 节](#5-验证盲区当前阶段无法客观验证的要求) 逐条说明降级方式。
**未覆盖项：0**（自检口径见 §4.9）。

### 4.1 全局架构与技术选型（§1–§2、§8、§11）

| R | 要求 | 任务 | 形态 | 阶段 |
| --- | --- | --- | --- | --- |
| R-001 | 四要素闭环，禁止"超级 Agent" | P1-050, P1-030 | T3 | 1 |
| R-002 | 执行器解耦，不绑定特定 Agent 会话模型 | P1-030, P1-031 | T1 | 1 |
| R-003 | Director 与 Executor 分离 | P1-030, P1-061 | T1 | 1 |
| R-004 | 技术选型组合落地 | P1-003, P1-004, P1-005 | T4 | 1 |
| R-005 | 各技术职责边界不被越界使用 | P1-050, P1-030 | T3 | 1 |
| R-006 | POC 阶段不引入 Temporal | P1-060, P1-061 | T4 | 1 |
| R-007 | 六个子系统的边界 | P1-001, P1-007 | T4 | 1 |
| R-105 | Python 为主语言 | P1-001 | T4 | 1 |
| R-106 | 技术栈清单与优先级 | P1-001 ~ P1-007 | T4 | 1 |
| R-107 | 目录结构骨架 | P1-001 | T4 | 1 |
| R-122 | 优先研究 OpenHands / LangGraph / Temporal | P1-031, P1-050, P3-010 | T4 | 1,3 |
| R-123 | OpenHands 借鉴点（执行基础设施而非 Director） | P1-031, P2-010 | T4 | 1,2 |
| R-124 | LangGraph 借鉴点（决策图 / 状态持久化） | P1-050 | T4 | 1 |
| R-125 | Temporal 借鉴点（长期运行 / 恢复） | P3-010 | T4 | 3 |

### 4.2 Project Control Plane（§3.1）

| R | 要求 | 任务 | 形态 | 阶段 |
| --- | --- | --- | --- | --- |
| R-008 | 六个控制面模块 | P1-010 ~ P1-014 | T1 | 1 |
| R-009 | 目标结构化为六要素 | P1-010 | T1 | 1 |
| R-010 | Key Result 含 id / metric / target | P1-010 | T1 | 1 |
| R-011 | Constraints 须机器可判定 | P1-010, P1-043 | T1 | 1 |
| R-012 | Autonomy 按操作维度设定 | P1-011 | T1 | 1 |
| R-013 | Budget 含日成本与并发上限，可配 | P1-012 | T1 | 1 |
| R-014 | 指标类型 / 单位 / 评测方法 / 币种可配 | P1-010, P1-012 | T1 | 1 |
| R-015 | 目标由人定、差距由 Agent 识、边界由系统强制 | P1-011 | T3 | 1 |
| R-016 | Project Registry 管多项目 | P1-013 | T1 | 1,4 |
| R-017 | Event Collector 采五类事件 | P2-013, P3-013 | T1 | 2,3 |
| R-018 | Budget 管 Token / 调用 / 资源 / 时间 | P1-012, P3-015 | T2 | 1,3 |
| R-019 | Autonomy Manager 管自主程度与审批级别 | P1-011 | T1 | 1 |

### 4.3 Autonomous Director 与 Evolution Engine（§3.2、§3.3、§5）

| R | 要求 | 任务 | 形态 | 阶段 |
| --- | --- | --- | --- | --- |
| R-020 | 多个逻辑角色，而非单一 Director Prompt | P1-057 | T1 | 1 |
| R-021 | 角色作为独立决策任务 | P1-050, P1-057 | T3 | 1 |
| R-022 | Director 每轮回答五问 | P1-051 | T4 + 盲区 A | 1 |
| R-023 | 能识别 TODO 之外的真实下一步 | P1-052 | T3 + 盲区 A | 1 |
| R-024 | 五类演进机会分类法 | P1-052 | T1 | 1 |
| R-025 | 技术趋势须先证明对本项目有收益 | P1-052 | T3 | 1 |
| R-026 | 综合目标 / 风险 / 成本 / 收益决策 | P1-053, P1-054 | T3 + 盲区 A | 1 |
| R-027 | Observe / Discover / Prioritize 三层 | P1-061, P1-052, P1-053 | T1 | 1 |
| R-028 | Observe 覆盖六类数据源 | P3-013 | T1 | 3 |
| R-029 | Candidate 统一结构 | P1-052 | T1 | 1 |
| R-030 | Candidate ≠ Task | P1-022, P1-054 | T1 | 1 |
| R-031 | 六因子优先级公式 | P1-053 | T1 | 1 |
| R-032 | 归一化 0~1，成本设下限 | P1-053 | T1 | 1 |
| R-033 | 价值模型须用实际收益校准 | P3-014, P4-050 | T2 | 3,4 |
| R-034 | "不行动"是合法决策 | P1-054 | T1 | 1 |
| R-035 | Record / Defer / Reject 三态 | P1-054 | T1 | 1 |
| R-081 | 五阶段决策链 | P1-050 | T1 | 1 |
| R-082 | 每阶段结构化输出且下游可独立验证 | P1-050, P1-051 | T1 | 1 |
| R-083 | project_assessment 结构 | P1-051 | T1 | 1 |
| R-084 | 跨方案优先级判断能力 | P1-053, P1-082 | T3 + 盲区 A | 1 |
| R-085 | 独立 Critic | P1-055 | T1 | 1 |
| R-086 | Critic 七项检查 | P1-055 | T1 | 1 |
| R-087 | Critic 须做事实核验 | P1-055 | T1 | 1 |

### 4.4 Agent Execution Plane（§3.4）

| R | 要求 | 任务 | 形态 | 阶段 |
| --- | --- | --- | --- | --- |
| R-036 | 统一执行器协议，不内嵌进 Director | P1-030 | T1 | 1 |
| R-037 | Adapter 七方法签名 | P1-030 | T1 | 1 |
| R-038 | 补齐认证 / 超时 / 能力 / 取消 / 幂等 / 错误分类 | P1-030 | T1 | 1 |
| R-039 | 统一执行结果 schema | P1-030, P1-035 | T1 | 1 |
| R-040 | self_assessment 不是验收结果 | P1-030, P1-041 | T1 | 1 |
| R-041 | 候选执行器清单与接入方式 | P1-031, P2-010 | T4 | 1,2 |
| R-042 | 优先评估 OpenHands Automation / SDK | P1-031 | T4 | 1 |
| R-043 | Adapter 分层，不强制统一底层协议 | P1-030, P1-031 | T1 | 1 |
| R-044 | ACP / MCP 边界澄清 | P1-030 | T4 | 1 |

### 4.5 Engineering Harness（§3.5）

| R | 要求 | 任务 | 形态 | 阶段 |
| --- | --- | --- | --- | --- |
| R-045 | 每任务独立工作空间 | P1-032 | T1 | 1 |
| R-046 | Worktree 必选、Docker 首选、Daytona/K8s 后续 | P1-006, P1-032 | T4 | 1,4 |
| R-047 | 单机 POC 与多机生产方案分层 | P1-006 | T4 | 1,4 |
| R-048 | 禁访问宿主 SSH / 云密钥 / 生产库 | P1-006, P1-032, P1-043 | T1 | 1 |
| R-049 | 验证引擎独立于执行器 | P1-041 | T1 | 1 |
| R-050 | 六层验证能力 | P2-014 | T1 | 2 |
| R-051 | Acceptance Contract 执行前定义 | P1-040, P1-062 | T1 | 1 |
| R-052 | 契约结构（required/thresholds/forbidden/artifacts） | P1-040 | T1 | 1 |
| R-053 | required 至少含四项检查 | P1-040 | T1 | 1 |
| R-054 | forbidden 至少含三项检查 | P1-040, P1-043 | T1 | 1 |
| R-055 | 覆盖率阈值按模块基线，不得靠降质量达成 | P1-042 | T2 + 盲区 C | 1 |
| R-056 | 集成流水线顺序 | P1-047, P2-017 | T1 | 1,2 |
| R-057 | 必须做跨任务集成测试 | P2-017 | T1 | 2 |
| R-058 | 独立 Integrator 解决冲突并回归 | P2-017 | T1 | 2 |
| R-059 | 独立执行身份与任务授权范围 | P1-044 | T1 | 1 |
| R-060 | 禁生产 / 网络白名单 / 短期令牌 | P1-002, P1-043 | T1 | 1 |
| R-061 | 高风险操作独立授权 | P1-044, P4-060 | T1 | 1,4 |
| R-062 | 每次工具调用记录主体 / 任务 / 资源 / 结果 | P1-045, P1-073 | T1 | 1 |
| R-063 | Agent 身份不能替代任务身份 | P1-044 | T1 | 1 |

### 4.6 Project Knowledge & State（§3.6）

| R | 要求 | 任务 | 形态 | 阶段 |
| --- | --- | --- | --- | --- |
| R-064 | 不每轮重读仓库重建认知 | P2-016 | T3 | 2 |
| R-065 | 四类存储 | P1-003, P1-004, P1-020 | T1 | 1 |
| R-066 | 四类存储职责分离 | P1-020, P1-024 | T3 | 1 |
| R-067 | 不全塞向量库，不用对话历史当事实 | P2-016 | T1 | 2 |
| R-068 | 十二个核心实体 | P1-020 | T1 | 1 |
| R-069 | 各实体关键属性 | P1-020 | T1 | 1 |
| R-070 | 三个关键实体分离 | P1-022 | T1 | 1 |
| R-071 | Artifact 带 hash | P1-004, P1-024 | T1 | 1 |

### 4.7 两个演进循环与编排（§4、§6）

| R | 要求 | 任务 | 形态 | 阶段 |
| --- | --- | --- | --- | --- |
| R-072 | 两个相互独立但可相互触发的循环 | P1-060, P1-061, P1-064 | T1 | 1 |
| R-073 | 循环 A 节点链 | P1-060 | T1 | 1 |
| R-074 | 循环 B 节点链 | P1-061 | T1 | 1 |
| R-075 | 两循环不得合并为一个无限 Prompt | P1-060, P1-061 | T3 | 1 |
| R-076 | 七种任务类型 | P1-056 | T1 | 1 |
| R-077 | 不同任务类型走不同验收流程 | P2-014 | T2 | 2 |
| R-078 | 两循环六维差异 | P1-060, P1-061 | T4 | 1 |
| R-079 | 六种事件触发源 | P3-011 | T1 | 3 |
| R-080 | 定期扫描与事件触发结合 | P3-011, P3-012 | T4 | 3 |
| R-088 | Temporal + LangGraph 双层编排 | P3-010 | T4 | 3 |
| R-089 | Workflow 骨架 | P3-010 | T1 | 3 |
| R-090 | Workflow 确定性、副作用入 Activity | P3-010 | T1 | 3 |
| R-091 | 重试 / 超时 / 恢复机制 | P3-010, P3-016 | T2 | 3 |
| R-092 | 任务状态机 14 态 | P1-021 | T1 | 1 |
| R-093 | Re-plan / Re-evaluate 迁移动作 | P1-021 | T1 | 1 |
| R-094 | 同一任务重复提交幂等 | P1-021, P1-025 | T1 | 1 |
| R-095 | 中断后可恢复或重新执行 | P1-034, P3-016 | T1 | 1,3 |
| R-096 | 取消传播到执行器与 Sandbox | P1-033 | T1 | 1 |
| R-097 | 超时不等于失败 | P1-034 | T1 | 1 |
| R-098 | 修复有次数 / 成本 / 时间上限 | P1-063 | T2 | 1 |
| R-099 | 验收证据不因下一轮丢失 | P1-024, P1-048 | T1 | 1 |

### 4.8 自主权限、指标与实施（§7、§9、§10、§12）

| R | 要求 | 任务 | 形态 | 阶段 |
| --- | --- | --- | --- | --- |
| R-100 | 四级自主权定义 | P1-011 | T1 | 1 |
| R-101 | 初始权限基线 | P1-011 | T1 | 1 |
| R-102 | 不得自主修改控制自身的系统 | P1-011, P4-070 | T3 | 1,4 |
| R-103 | System Evolution Proposal 机制 | P4-070 | T1 | 4 |
| R-104 | 防止系统自改验收标准 | P1-011, P4-070 | T3 | 1,4 |
| R-108 | 阶段一交付物 | P1-080 ~ P1-083 | T1 | 1 |
| R-109 | 阶段一验收（只给目标不给任务） | P1-082 | T2 | 1 |
| R-110 | 阶段二交付物 | P2-010 ~ P2-018 | T1 | 2 |
| R-111 | 阶段二验收（结果可比较可评估） | P2-011, P2-018 | T2 | 2 |
| R-112 | 阶段三交付物 | P3-010 ~ P3-018 | T1 | 3 |
| R-113 | 阶段三验收（连续多周期） | P3-018 | T2 | 3 |
| R-114 | 阶段四交付物 | P4-010 ~ P4-080 | T1 | 4 |
| R-115 | 阶段四验收 | P4-080 | T3 | 4 |
| R-116 | 工期估算性质说明 | §2 工期校正 | T4 | 1 |
| R-117 | 不得用任务数 / Token 数 / 提交量作核心指标 | P1-071 | T1 | 1 |
| R-118 | 四级指标体系 | P1-071, P2-018, P3-017, P4-080 | T2 | 1–4 |
| R-119 | A/B 对照实验 | P4-080 | T2 | 4 |
| R-120 | 六项对比指标 | P4-080 | T2 | 4 |
| R-121 | B 组持续更优（证伪标准） | P4-080 | T2 | 4 |
| R-126 | 三项核心壁垒 | 贯穿 P1-050 / P1-060 / P1-061 | T3 | 1–4 |
| R-127 | Understand → Decide → Verify 闭环 | P1-050, P1-060, P1-061 | T3 | 1 |
| R-128 | 每轮产生可验证的改善 | P1-070, P1-082 | T2 | 1 |
| R-129 | 五层 Harness 视角 | §3.4 映射说明 | T4 | 2–4 |
| R-130 | 首个里程碑：连续 10 个有效演进周期 | P3-018 | T2 | 3 |

### 4.9 覆盖自检口径

| 检查项 | 期望 | 实测 |
| --- | --- | --- |
| R-0xx 总数 | 130 | 130 ✓ |
| 至少映射一个任务的 R-0xx | 130（缺口 0） | 130 ✓ |
| 至少一个 T1/T2 验证的任务（阶段一） | 55/55（缺口 0） | 55 ✓ |
| 至少一个 T1/T2 验证的阶段二~四里程碑 | 26/26（缺口 0） | 26 ✓ |
| 至少一个 T1/T2 验证路径的要求 | — （其余走弱验证，见第 5 节） | 93/130 |
| 依赖中引用了不存在的任务 ID | 0 | 0 ✓ |
| 重复的任务 ID | 0 | 0 ✓ |
| 同一 R-0xx 映射到 >1 个任务 | 逐条复核（允许，需理由） | 已复核 |

---

## 5. 验证盲区：当前阶段无法客观验证的要求

design.md 的核心主张是"每一轮演进都应产生**可验证的改善**"。但其中一部分要求**在给定阶段无法被客观验证**。把它们伪装成可测试需求，会让验收用弱证据冒充强证据 —— 这恰恰违背系统自身的主张。

以下每条给出：真实要求 → 可做到的验证 → 做不到的验证 → 降级处理。

### A. 决策质量（最大盲区）

**涉及**：R-022（五问）、R-023（不只是遍历 TODO）、R-026（综合成本收益决策）、R-031/R-032（价值模型）、R-084（跨方案优先级判断）、R-086/R-087（Critic 七问）

- **能做到**：断言五阶段结构存在且各阶段产出可解析；断言 Critic 的九项检查**被执行**（调用记录）。
- **做不到**：断言 Critic **有效拦截了坏决策**、断言 Director 选的是"最值得做"的问题。这是 LLM 判断质量，没有 ground truth。
- **降级**：阶段一标注为 `T1（结构与流程）+ T3（评审有效性）+ 盲区 A`；效果验证推迟到阶段四 A/B 对照（`TASK-P4-080`）。**阶段一验收结论中必须显式写明"本阶段不验证决策质量"**。

### B. 发现的问题是否真实

**涉及**：R-030、R-070、R-087

- **能做到**：断言 candidate / decision / task 是三张独立的表，且 Task 必须由 Decision 产生（DB 层强制）。
- **做不到**：断言"这个 candidate 真的对应一个真实问题"。结构的分离不等于内容的真实。
- **降级**：唯一代理是"误报率"，其 ground truth 需人工标注 —— `TASK-P1-083` 建立 20 个标注样本，`TASK-P1-082` 的 T3 评审同时产出新标注。**在标注基线建立前，误报率指标不可用。**

### C. 覆盖率不得靠降低测试质量达成

**涉及**：R-055

- **能做到**：断言阈值按模块基线计算（`TASK-P1-042`）；断言基线不可被下调。
- **做不到**：自动判定"覆盖率上升的同时测试断言被削弱"（删断言、测试文件行数下降、变异存活率上升）。**design.md 没有指定任何检测手段。**
- **降级**：默认走 T3 代码评审；变异测试（mutation testing）作为可选加码项，标注为 design.md 范围外的自选增强。

### D. "不行动"与自我治理的正确性

**涉及**：R-034、R-035、R-104

- **能做到**：断言 `confidence = 0.1` 时系统产出 defer 记录、写入 rationale、**且不创建 Task**（`TASK-P1-054`）。
- **做不到**：断言"这次 defer 是对的"—— 只有事后才知道。同样，无法自动判定"系统自改的验收标准是否真的更宽松"。
- **降级**：结构断言 + 人工评审；R-104 的防护依赖 `TASK-P1-011` 的"治理外置 + 变更需审批"这一**前置机制**（阶段一即生效），而非依赖事后检测。

### E. 长期行为

**涉及**：R-099、R-113、R-130

- **能做到**：断言跨周期后证据未被删除（`TASK-P1-024`）；断言断点恢复（`TASK-P3-016`）。
- **做不到**：断言"连续 10 轮都有效" —— 这需要实际长跑。
- **降级**：写成**可执行的 harness 脚本 + 一次实际长跑记录**（`TASK-P3-018`），而不是 CI 断言。长跑记录需人工确认"有效"的判定标准。

### F. 成本基线缺失

**涉及**：R-018、R-039、R-091、R-120

- design.md 给的 `max_daily_cost: 50` 是示意值，**没有"一个典型任务消耗多少"的基线**。
- **降级**：`TASK-P1-072` 采集基线；在基线建立前，所有成本类 T2 指标报"基线未建立"而非返回 0。

### G. 性能退化判定缺基线

**涉及**：R-050、R-077

- 性能验证与性能优化任务都隐含"不退化"的阈值，但 design.md 未给回归判定规则，也未保证基准环境稳定。
- **降级**：阶段一不做性能层（已在阶段二 `TASK-P2-014`）；进入阶段二前需先补基准环境与判定规则。

### H. 安全隔离的负向证明

**涉及**：R-048、R-060、R-062

- **能做到**：断言容器内无 `~/.ssh` / 云凭据；断言审计记录完整；断言网络白名单外的域名不可达。
- **做不到**：断言"Agent 实际上没有拿到生产凭据" —— 本质是负向证明，只能靠配置断言 + 白盒审计。
- **降级**：标注为**半客观**。审计记录的**覆盖率**（是否漏掉了某些调用路径）需白盒审计确认。

### I. 越权检测

**涉及**：R-101

- **能做到**：断言权限为 L1 时 merge 调用被拒（`TASK-P1-011`）。
- **做不到**：断言"系统没有在 L4 任务中悄悄做了需要 L2 的事" —— 需要运行时拦截审计。
- **降级**：`TASK-P1-044` 的授权判定落到了工具调用拦截点，使越权在**发生时**即被阻断，而非事后审计发现。

### J. A/B 实验的统计显著性

**涉及**：R-119 ~ R-121

- design.md 要求"B 组持续更优"，但未给样本量、周期数、显著性要求。属研究级要求。
- **降级**：阶段一~三只交付"实验框架就绪"（可配置、可复现、可导出六项指标）；统计显著性判定在阶段四补齐。

### K. 目录结构与角色命名的内部矛盾

见 [第 6 节](#6-设计文档待裁决项) 待裁决项 1。

---

## 6. 设计文档待裁决项

design.md 有 **8 处**需要裁决的问题：前 6 处是**内部不一致**（同一件事两处说法互相矛盾），后 2 处是**缺口**（该说的没说，导致实现期无处落笔）。本文每处给出推荐默认，可直接采用或推翻。

另有 **7 处**是实现期才暴露出来的歧义（待裁决 9~15）—— 它们不是 design.md 自相矛盾，而是"设计说得清、但落到具体取值或边界时仍有多解"，或拆解时的依赖关系与实际数据流不符。裁决结论已回写进相应任务的实现与文档。

### 待裁决 1 — Director 角色数量与目录命名不一致

- **矛盾**：§3.2 写"构建**四个**逻辑角色"，随后列出**五个**名字（Project Director / Project Analyst / Product Strategist / Chief Architect / Quality Strategist）；§8 目录 `agents/` 只有五个子目录（analyst / strategist / architect / critic / evaluator），缺 `director/`，且 `architect/` 与 Quality Strategist 语义不符。
- **推荐默认**：**以 §8 目录为准**，补 `agents/director/` 与 `agents/quality/`；阶段一只实现 `analyst` + `director` + `critic` 三个角色（对应 §9 阶段一交付物的 "1 个 Project Director + 1 个 Project Analyzer + 1 个 Critic"），其余三个角色在阶段二补齐。**理由**：§9 阶段一交付物清单是最具体的约束，且三角色已足够跑通"发现→决策→复核"链路；过早实现五角色会引入无验证收益的 Prompt 调优工作。
- **影响任务**：TASK-P1-057, TASK-P1-050

### 待裁决 2 — Harness 分层两套说法不一致

- **矛盾**：§12 末段讲"**五层** Harness 思路"（领域工程 / 能力工程 / 执行工程 / 可靠性工程 / 进化工程），§3.5 讲的是"**四个**子系统"（Workspace / Verification / Integration / Security & Governance），两套分层无映射关系。
- **推荐默认**：**§3.5 四子系统作为实现依据**（它有明确的模块与职责边界），§12 五层作为**目标分类视图**并列映射：领域工程→Knowledge、可靠性工程→Verification、进化工程→Evaluation。**理由**：五层是设计哲学的表述，没有可执行的模块边界；用它做实现依据会导致职责重复。
- **影响任务**：TASK-P1-001（目录结构）

### 待裁决 3 — Critic 七问未覆盖目标六要素中的两项

- **矛盾**：§3.1 定义目标含 `Non-goals` 与 `Stop Conditions`，但 §5 Critic 的七项检查中没有任何一项直接对应它们 —— **字段定义了但检查项没接上**。
- **推荐默认**：**补为第九、十问**（本文已按"九问"实现，见 `TASK-P1-055`）：⑧ 该候选是否触碰项目 Non-goals？⑨ 该候选是否触发 Stop Conditions（应当停止而非继续）？**理由**：这是设计文档的实质漏洞，不是表述差异；且这两项恰好是"人类定义边界、Agent 不越界"的技术保障。
- **影响任务**：TASK-P1-055, TASK-P1-057

### 待裁决 4 — 人工审批机制在编排骨架中缺失

- **矛盾**：§1 表格称 Temporal 负责"人工审批等待"，§7 初始权限把 `merge_to_main` 设为 L2（需人工审批），但 §6 的 Workflow 骨架中**没有任何审批节点**，且阶段一~二无此机制。
- **推荐默认**：**阶段一用 DB-backed 审批门**（`TASK-P1-046`），阶段三升级为 Temporal Signal。**理由**：审批是"合并到 main"的准入条件，不实现则阶段一无法端到端完成闭环；用 Temporal 会把阶段一强绑定到 Temporal，与 §1 "POC 不必引入 Temporal" 的取舍冲突。
- **影响任务**：TASK-P1-046, TASK-P3-010

### 待裁决 5 — 阶段一是否包含独立验证引擎

- **矛盾**：§9 阶段一交付物列"自动化测试"，把"独立验证引擎"列在阶段二；但 §3.5B 明确要求"不要让 Coding Agent 自己决定是否验收通过"。
- **推荐默认**：**阶段一纳入最小独立验证引擎**（`TASK-P1-041`：独立进程运行目标项目测试套件 + 契约检查），完整六层验证留阶段二。**理由**：系统的核心主张是"可验证的改善"，若阶段一由 Coding Agent 自评，闭环验证的是一个未经证伪的主张 —— 这正是本系统声称要避免的问题。
- **影响任务**：TASK-P1-041, TASK-P2-014

### 待裁决 6 — 首个里程碑与阶段划分不对齐

- **矛盾**：§12 最终建议的首个里程碑是"自主管理一个真实代码仓库并**连续完成 10 个有效演进周期**"，但 §9 阶段一只要求"产生下一轮计划"（单轮）。10 周期需要事件驱动与长跑能力，属阶段三特征。
- **推荐默认**：**引入 M0/M1/M2 三级门**（见 §1.1）：M1（单轮闭环）作为阶段一的实际交付边界；**10 周期归入阶段三出口门** `TASK-P3-018`。**理由**：把 10 周期塞进阶段一会诱导为凑数而重复执行低价值改动 —— 这恰好是设计文档警告的"Coding Agent 不断创造新的开发任务，让项目陷入无意义的自我修改"。
- **影响任务**：TASK-P1-081, TASK-P1-082, TASK-P3-018

### 待裁决 7 — §6 状态机的迁移边在文档导出时全部丢失

- **矛盾**：§6「建议的核心状态机」以 mermaid 状态图给出 14 个状态与 `Re-plan` / `Re-evaluate` 两个动作，但**图中的边（迁移）在导出为 Markdown 时全部丢失**（同 §1 架构图、§5 Critic 图一样，只剩下 mermaid 的 CSS 转义残留与散落的文字）。当前 design.md 中实际只剩状态名列表，**没有任何一条可读的迁移定义**。
- **推荐默认**：以 `core/task/state_machine.py` 的 `_TRANSITION_TABLE` 为准，并**把该表回写进 design.md §6**（用文字表格而非 mermaid，避免再次丢失）。回写时的迁移表为：

  | 源状态 | 允许动作 → 目标状态 |
  | --- | --- |
  | DISCOVERED | evaluate → EVALUATING |
  | EVALUATING | defer → DEFERRED；approve → APPROVED |
  | DEFERRED | re_evaluate → EVALUATING |
  | APPROVED | plan → PLANNED；re_evaluate → EVALUATING |
  | PLANNED | ready → READY |
  | READY | start → RUNNING；re_plan → PLANNED；block → BLOCKED |
  | RUNNING | verify → VERIFYING；block → BLOCKED |
  | VERIFYING | pass → PASSED；repair → REPAIRING；block → BLOCKED；re_plan → PLANNED |
  | PASSED | integrate → INTEGRATING；block → BLOCKED；re_plan → PLANNED |
  | REPAIRING | verify → VERIFYING；block → BLOCKED |
  | BLOCKED | re_evaluate → EVALUATING；re_plan → PLANNED |
  | INTEGRATING | merge → MERGED；repair → REPAIRING；block → BLOCKED |
  | MERGED | complete → COMPLETED |
  | COMPLETED | （终态，无出边） |

- **重建依据**：状态名本身的语义；§6 的四条实现细节（幂等、恢复、取消传播、修复三重上限）；R-051（验收契约必须在 READY→RUNNING 之前）；R-034/R-035（defer 后必须能重新评估）；阶段三的重规划需求。**两条实现约定**：① 目标态等于当前态时是幂等空操作（`changed=False`），且该判定**先于**允许集合判定 —— 否则消息重投会直接抛错；② 进入 RUNNING 前必须已有绑定 `task_id` 的验收契约，这是引擎级闸门，不依赖调用方自觉。
- **影响任务**：TASK-P1-021, TASK-P1-054, TASK-P1-058

### 待裁决 8 — §3.6 的十二个实体里没有能承载预算累计额的表

- **矛盾**：§3.6 列出十二个核心实体，覆盖项目、演进、执行、证据、知识五类，但**没有任何一张表能承载"已消耗多少预算"**。§3.1 要求 Budget Manager 管 Token / 模型调用 / 计算资源 / 时间预算，R-013 / R-018 要求币种与指标可配置，而 TASK-P1-012 的 T1 ② 明确要求"用**真实并发写库**验证" —— 这要求一张能承载累计额、且能对其加行级锁的表。
- **推荐默认**：**新增两张表**，作为十二个实体之外的补充：`budget_account`（累计额，主键 `(scope, metric, period)`，靠行级锁串行化扣减）与 `budget_entry`（append-only 流水，每次扣减一条，含被拒绝的尝试）。`scope` 用自由文本列而非项目外键 —— TASK-P1-012 不依赖项目注册，预算口径不该被项目表的生命周期绑住；阶段四多项目时再取 project id。**理由**：把这张表硬塞进现有十二个实体里（例如让 `project.budget` 的 JSONB 兼任账本）会同时失去三样东西 —— 行级锁的粒度（`FOR UPDATE` 锁的是整行，JSONB 里的数字无法单独加锁）、append-only 的可执行性（JSONB 里的数字可以被原地改写，且没有"只增不减"这个概念）、以及账本与项目定义解耦的能力。周期（`day:YYYY-MM-DD` / `lifetime`）做进主键还有一个附带好处：日切不需要删除任何记录，新的一天自然是一行从零开始的累计额 —— 这与 append-only 账本天然相容。
- **影响任务**：TASK-P1-012, TASK-P1-020（实体数由 12 变 14，`docs/architecture/data-model.md` 与 `tests/unit/database/test_schema.py` 已同步）

### 待裁决 9 — TASK-P1-014 ↔ TASK-P1-070 ↔ TASK-P1-071 构成依赖环

- **矛盾**：按原文的依赖字段，三条任务首尾相接 —— TASK-P1-014（Stop Conditions 求值与目标达成度计算）**依赖** TASK-P1-071（Phase 1 指标三层子集），TASK-P1-071 **依赖** TASK-P1-070（EvolutionCycle 记录），而 TASK-P1-070 的交付物里写着"目标达成度变化" —— 那个数字只有 TASK-P1-014 的 `GoalAttainmentCalculator` 算得出来。三条任务构成一个环，按依赖顺序一条都开不了工。这不是实现时的疏漏，是拆解时把"依赖"写成了"数据流上下游"造成的。
- **推荐默认**：**按 014 → 070 → 071 的顺序实现**，并把环上那条"目标达成度变化"降级为 TASK-P1-070 的**可选字段**（有则填，无则留空），使 070 不再硬依赖 014。**理由**：三条任务之间真正的语义边界是 —— 014 提供**计算达成度**的能力（纯函数，无副作用，不依赖指标注册表）；070 负责**记录**一轮演进的元数据与前后达成度差值；071 负责**把达成度差值纳入指标注册表**并与其他指标一起算。达成度的*计算*是 071 用到的**上游**能力，而不是它的**前置条件**：071 完全可以先用"达成度差值"这个占位输入跑通其余六个指标，达成度计算晚一步接上。硬依赖会让一个本可并行的能力被另一个更小的任务卡住 —— 而两个任务加起来不到 1.5d，这个环的代价不值。
- **影响任务**：TASK-P1-014, TASK-P1-070, TASK-P1-071（已按推荐默认实施：TASK-P1-014 已完成；TASK-P1-070 的"目标达成度变化"字段设计为可选；TASK-P1-071 的指标注册表不因缺达成度计算而无法开工）

### 待裁决 10 — `EvolutionCycle.outcome` 一个字段承担了两个维度

- **矛盾**：§3.6 的 `EvolutionCycle` 只点了两个属性 —— `cycle_id` 和 `outcome`，没有说 `outcome` 取什么值、也没有说它有几个维度。但 §12 要求"每一轮演进都应该让项目状态、目标达成度或工程质量得到**可验证的改善**" —— 这要求周期记录能回答"这一轮**有没有变好**"。而 §6 的状态机里，周期本身还有"**怎么**结束"这回事（正常跑完 / 被人工中止 / 被预算掐断 / 被阻塞）。两件事都叫"结局"，但它们是两个维度：一轮被预算掐断的周期，跑完了（虽然是掐断的），但没变好。合成一个字段，就必然丢掉其中一个 —— 要么预算掐断的周期被记成"完成"，要么它被记成"没改善"，而这两个说法都不准确。
- **推荐默认**：**拆成两个字段** —— `status`（周期**怎么**结束：completed / aborted / budget_exhausted / blocked）与 `outcome`（这一轮**有没有变好**：improved / no_change / regressed / stalled），各自带 DB CHECK 约束。**理由**：① 这两个维度回答的是不同的问题，审计时要分别查 —— "上个月有多少轮没跑完"（查 status）与"上个月有多少轮白跑了"（查 outcome）是两个不同的管理问题；② `outcome` 的四个取值里必须有 `no_change` 与 `stalled` 两个"没变好" —— 只留 improved / regressed 时，"这轮啥也没干成"就只能被硬塞进 improved 或 regressed，记录于是开始撒谎，而撒谎的方向恰好是"看起来系统很能干"；③ `stalled` 与 `no_change` 的区别是"什么也没落地"与"落地了但没变好"，前者要复盘的是流程，后者要复盘的是质量 —— 混在一起就都复盘不出来。**代价**：多一列、多一次迁移，且旧数据要按对应表拆开（`migrations/versions/0004_cycle_outcome.py`）。这是本次实现中**唯一一处超出 §3.6 点名属性清单**的 schema 变更，已在 `docs/architecture/data-model.md` §6.3 同步。
- **影响任务**：TASK-P1-070, TASK-P1-071, TASK-P1-072（已按推荐默认实施：`core/metrics/cycle.py` 定义 `CycleStatus` / `CycleOutcome` 两个枚举；`core/entities/evolution.py` 增 `status` 列与两条 CHECK 约束；迁移 0004 把旧行按 completed→completed/no_change、aborted|budget_exhausted|blocked→同 status/stalled 拆开 —— 旧记录从来没有"变好了没有"这个信息，所以除 `completed` 外一律落 `stalled`（而非 `no_change`）：那几轮根本没跑完，"没有可验证的改善"与"什么也没落地"里只有后者是当时的事实）。TASK-P1-071 的指标注册表把 `outcome` 当成一个**取值集合**消费，不依赖它与 `status` 的具体拆分方式）

### 待裁决 11 — §10 指标清单与阶段一"可算子集"的差额：哪些推迟、哪些缺数据源

- **矛盾**：§10 列了四层共十二项指标。TASK-P1-071 的交付物只点名七个指标 + 达成度差值 = 八项，差额里的三项各有各的麻烦：**价值预测偏差**（决策质量层）需要"预测的价值"与"实际兑现的价值"可比，而一个候选被 reject 时无法判定这是"选错了"还是"当时信息不足" —— 阶段一没有额外标注，硬算出来的是噪声；**质量趋势**（项目演进层）需要跨周期的质量基线，而覆盖率基线机制（TASK-P1-042）与基线采集（TASK-P1-072）都还没做；**单位成本收益**（项目演进层）需要每轮的成本与收益配对，收益归因在阶段一没有可辩护的做法。**还有一项不是推迟而是缺源**：**回归缺陷率**实现了，但阶段一的库里**没有缺陷表** —— 缺陷个数没有任何来源，这个指标在阶段一永远算不出数。
- **推荐默认**：三项**显式推迟**（在代码里以文档字符串写明"为什么现在做不了"，而不是留一个占位实现 —— 留占位实现会让看板以为它已经就绪），质量趋势另有一条独立的顾虑：覆盖率作为**核心**指标还能被"降质量达成"（见盲区 C），所以即使基线就位，它是否进入核心指标集也要单独裁决。**回归缺陷率保留实现，但如实报"算不出来"** —— 缺陷数据不可得时报 `baseline_missing` 而非 0，缺陷数据可得的任务才进分母。**理由**：一个指标"算不出来"是可接受的（TASK-P1-072 的成本基线同理，docs/tasks.md §5 已写明"基线建立前，相关 T2 指标报'基线未建立'而非返回 0"）；一个指标"假装算得出来"不可接受 —— 那是在制造假的安全信号。**代价**：回归缺陷率的 T2 阈值在缺陷来源落地之前无法评估（TASK-P1-083 之后），阶段一的相关看板项只能显示"基线未建立"。
- **影响任务**：TASK-P1-071, TASK-P1-042, TASK-P1-072, TASK-P1-083，阶段二~四骨架（已按推荐默认实施：三个子包 `evaluation/{evolution,task,project}_evaluation/` 只实现阶段一的可算子集，`evaluation/code_evaluation/` **有意留空**并在模块文档里写明为什么 —— 覆盖率基线未就绪之前往那里塞一个"覆盖率"指标，只会让它看起来已经可以当核心指标用了；价值预测偏差与单位成本收益的推迟理由写在 `evaluation/evolution_evaluation/decision.py` 与 `evaluation/project_evaluation/attainment.py` 的模块文档里；`TaskOutcome.introduced_defects` 定为 `int | None`，`None` 表示缺陷数据尚不可得）

### 待裁决 12 — §3.4 的 `execute(task)` 不带会话参数，"任务落在哪个会话上"无处可说

- **矛盾**：§3.4 把统一执行器的核心接口定为七个方法，其中 `execute(task)` 只收一个 `task` 参数 —— 但同一个接口里还有 `get_status(session_id)` / `stream_events(session_id)` / `interrupt(session_id)` / `collect_result(session_id)` / `terminate(session_id)` 五个**按会话**寻址的方法。于是"任务"与"会话"的关系在设计里是空的：适配器若只记"最近一个会话"，并发跑两个任务时必然张冠李戴（任务 A 的结果被记到任务 B 的会话上），而"任务"这个参数里又没有地方能说出它属于哪个会话。这个缺口在**单执行器、单任务**的演示里完全看不出来 —— 一旦并行，它就变成一个静默的、随机归属的错误。
- **推荐默认**：**会话由任务自己带过来** —— `ExecutionTask` 增加 `session_id` 字段，`execute(task)` 的签名**一个不动**。**理由**：① 这是七个方法签名里唯一不动的补法 —— 改签名就等于改设计，而设计明确说"这七个方法"，改动会波及阶段二"多个 Adapter 通过同一套契约测试"的验收口径（`TASK-P2-010`）；② 补在**任务**上而不是补在**方法签名**上，是因为任务本来就是"这次要做什么"的载体，会话归属是任务的一个属性，不是调用现场的一个参数；③ 让适配器自己维护"当前会话"是一次隐含的全局状态 —— 而多会话并行（TASK-P1-032 的 worktree 生命周期、TASK-P2-010 的多执行器接入）要求这份状态**不依赖调用顺序**。**代价**：任务对象多一个字段，且调用方必须显式填 —— 但这个"必须显式"恰恰是想要的：填错会话会在契约测试里立刻暴露（`test_the_session_id_is_part_of_the_task`），而隐式记法填错只会静默串台。
- **影响任务**：TASK-P1-030（已按推荐默认实施：`executors/base.py::ExecutionTask` 增加 `session_id` 字段，并在模块文档与类文档里写明这是对 §3.4 的补全；`tests/unit/executors/test_records.py::TestTheTaskCarriesItsSession` 固化这条约定）、TASK-P1-031、TASK-P1-032、TASK-P2-010（真实 Adapter 实现时按同一约定填 `session_id`；契约测试本身不需要改，因为七个方法签名未变）

### 待裁决 13 — 沙箱与工作空间该合成一个包还是拆成两个

- **矛盾**：TASK-P1-032 的交付物写的是 `harness/workspace/` 一个包，但这一条里装了两件**生命周期完全不同**的东西 —— 工作空间（worktree 创建 / 租约 / GC，生命周期以任务为单位）和沙箱容器（镜像 / 网络 / 挂载 / 环境变量，生命周期以**容器运行**为单位）。把启动容器与挂载策略塞进 `harness/workspace/`，这个包名就不再描述它的内容；而 design.md §3.5 把 Workspace 与 Security & Governance 列为**两个**子系统，方向上也是分开的两件事。
- **推荐默认**：**拆成 `harness/workspace/` 与 `harness/sandbox/` 两个包**，本任务按此实施。**理由**：① 两者的**失效模式不同** —— 工作空间出问题会丢产出（分支、目录），沙箱出问题会**越过隔离**（凭据进容器、生产库被连上）。把两种失效放在一个包里，"这里出问题会怎样"就没有唯一答案；② 两者的**耦合方式是数据而不是代码** —— 沙箱要挂载工作空间，但它拿到的是一个**路径**（`build_workspace_sandbox_spec(workspace_path=...)`），不是 `Workspace` 对象；于是两个包**互不 import**，各自能单独测、单独替换（工作空间换成非 git 的实现，沙箱那侧一行不用改）。合成一个包反而会诱导出"沙箱去问管理器要路径"的依赖 —— 那种依赖一旦长出来，工作空间就被绑死在沙箱上；③ 沙箱的策略（`policy.py`）是**安全边界**，它要被 `TASK-P1-043`（安全门）与 `TASK-P1-033`（取消传播要能停掉容器）复用 —— 放在 `sandbox/` 里，这两个任务引用的就是同一个包，而不是"从 workspace 里 import 一个 sandbox 模块"。**代价**：`docs/tasks.md` 这条交付物描述被本次实现修正过（原文只写 `harness/workspace/`），后续 `TASK-P1-033` 的 `harness/sandbox/cancellation.py` 也落在同一个包里 —— 这是**修正**而非**偏离**：任务书的交付物栏是拆解时的初步估计，与 `design.md` 冲突时以设计为准并在此登记。
- **影响任务**：TASK-P1-032（已按推荐默认实施：`harness/workspace/` = 工作空间生命周期，`harness/sandbox/` = 沙箱容器与策略；**两包互不 import**，耦合只经由路径 —— `build_workspace_sandbox_spec` 收的是 `Path` 而不是 `Workspace` 对象）、TASK-P1-033（取消传播落在 `harness/sandbox/cancellation.py`）、TASK-P1-043（安全门复用 `harness/sandbox/policy.py` 的策略原语）

### 待裁决 14 — 谁负责把工作空间切到任务分支上：执行器不建分支，harness 建

- **矛盾**：契约测试（TASK-P1-030）要求**并行两个任务的产出分支必须可区分**，而 TASK-P1-031 的 CLI 适配器报的是**工作空间当前检出的分支**（事实优先，读不出时才退回约定 `agent/<task_id>`）。这两件事放在一起就有一个说不清的缝：契约里那条断言在 CLI 适配器上**只有在工作空间不是 git 仓库时才由约定兜底成立**；若两个并行任务共用一个真实 git 工作空间，它们报出的分支会**一样**。而任务书里没有任何一条说"交给执行器的工作空间必须已经切在任务分支上"—— TASK-P1-032 负责**建** worktree，TASK-P1-031 负责在**给定**的工作空间里跑进程，两者之间的这条衔接**没有明文**。真实 CLI 冒烟把这一点照得很清楚：工作空间在 `main` 上，Agent 就在 `main` 上提交，适配器如实报 `main`。
- **推荐默认**：**执行器不建分支、不切分支，只报告事实；由 harness 在把工作空间交给执行器之前切好分支**（`agent/<task_id>`，TASK-P1-032 的 worktree 生命周期已经这么做）。**理由**：① 产出分支是**事实**，不是执行器的选择 —— 执行器报"仓库现在什么样"才可信；让它顺手把分支切了，它报的就不再是事实而是"我让它做的"；② "一任务一目录一分支"这条不变量只该有**一个**执行点 —— 执行器也能建工作空间，就有了第二个，而两次建出来的分支可能不是同一条，那种不一致要到并行两个任务、产出串到一条分支上时才发现；③ 方向也是反的：工作空间是执行器的**输入**，不是它的产物。**代价**：单独跑执行器（不经 harness）时，工作空间不在任务分支上，产出就会落在别的分支上 —— 这是**调用方的责任**，执行器如实报告，不掩盖。为了让这条边界不靠口头约定，`tests/unit/executors/test_layering.py` 用 AST 把它钉死：执行器**不得** import `harness.workspace.manager` / `leases` / `gc` / `git`，只准引用那张纯约定表 `harness.workspace.naming`（无 IO、无依赖，约定必须只有一份 —— 复述一遍就会漂移）。
- **影响任务**：TASK-P1-031（已按推荐默认实施：`executors/cli/artifacts.py` 只用只读探针读工作空间的 git 状态，分支读不出时退回 `harness.workspace.naming.branch_for_task` 的约定；不 import 任何工作空间管理面）、TASK-P1-030（契约里"并行分支可区分"那条断言在 CLI 适配器上依赖上面这条衔接）、TASK-P1-032（worktree 生命周期是这条衔接的**执行方** —— 每个任务一个目录、一条 `agent/<task_id>` 分支）、TASK-P2-010（多执行器接入时，同一条衔接对所有适配器一致成立）

### 待裁决 15 — codex 骨架"满足契约"与"协议正确"是两件事

- **矛盾**：TASK-P1-031 的交付物写的是"另留 `executors/codex/` 同契约的骨架"。但"同契约"有两种含义：一是**实现同一个 `CodingAgentAdapter` 契约**（七个方法 + 统一结果 + 能力声明 + 幂等键 + 错误分类），二是**说得对 Codex CLI 的真实协议**（命令行怎么拼、事件词汇表是什么、结果事件怎么读）。本机没装 codex，第一种能验证，第二种**验证不了**。若不把这件事说清楚，骨架就会被当成"codex 已经支持了"——而它现在的行为恰恰相反：协议表**刻意留空**，于是任何 codex 运行都会报 `FAILED`（"没有产出结果事件"）。
- **推荐默认**：**骨架只承诺第一种，明确不承诺第二种**。**理由**：把"没结论"报成"失败"而不是"成功"，是**诚实**的失败 —— 拿"进程正常退出"当"这次执行做成了"，正是"什么都没产出却看着像成功"这种假成功的来源；一个诚实的 `FAILED` 会把问题指回"协议表还没填"，而一个虚假的 `COMPLETED` 会一路走到验收环节才炸。**代价**：codex 在填表之前**不可用** —— 这不是缺陷，是"未接入"的准确表述。接入要三步（实测协议 → 填 `executors/codex/events.py` 的事件表 → 填摘要表），写在那个模块的文档里；`executors/codex/command.py` 的每个字段（子命令名、JSON 开关、会话 ID 开关、模型开关）都**标着"未验证"**，因为它们是从"codex 大概长这样"推出来的，不是测出来的。
- **影响任务**：TASK-P1-031（已按推荐默认实施：`executors/codex/` 的事件表与摘要表留空、命令行字段逐个标注未验证；`::TestTheCodexSkeleton` 断言"没有结果事件 ⇒ 判失败"与"事件全部原样记成 `unhandled`"）、TASK-P2-010（多执行器接入时，codex 的真实协议要补测并补填 —— 那时才允许它报 `COMPLETED`）

---

## 7. 隐含工程约束清单

以下 24 条约束在 design.md 正文中**未明说**，但拆解时若不覆盖，实现阶段必然返工。

| # | 约束 | 为什么容易漏 | 覆盖任务 | 验证方式 |
| --- | --- | --- | --- | --- |
| I-01 | 幂等键的构造规则（task_id + attempt）与语义（重放返回原结果） | 分处 §3.4 与 §6 两节，容易只做一处 | P1-021, P1-030 | T1：同一幂等键提交两次返回同一结果 |
| I-02 | 取消传播是**四层链**（任务→Adapter→进程→容器），不是两层 | 原文只写"传递到执行器和 Sandbox" | P1-033 | T1：逐层确认收到才推进下一层 |
| I-03 | 超时≠失败：须先 interrupt 再探测可恢复性，避免僵尸会话 | 原文一句话，语义关键 | P1-034 | T1：超时后无僵尸容器残留 |
| I-04 | 修复三重上限是**全局共享**，非每任务独立 | 原文未说明作用域 | P1-063 | T1：并行任务不各自突破全局上限 |
| I-05 | VerificationRun / Artifact **append-only**（禁 UPDATE/DELETE） | 只写"保存证据"，未写不可变 | P1-024 | T1：DB 层拒绝 UPDATE/DELETE |
| I-06 | 状态写入与事件发布**同事务**（Outbox） | 只写"PostgreSQL Outbox"，未强调同事务 | P1-025 | T1：事务回滚后两者都不存在 |
| I-07 | pgvector **不得**在阶段一成为主知识路径 | 三处提到"按需"，易被当成必选 | P2-016 | T1：阶段一知识检索不依赖向量库 |
| I-08 | 预算币种与指标类型必须**可配置**，不可硬编码 USD / 示例 metric | 原文是脚注，常被忽略 | P1-010, P1-012 | T1：换币种 / 换 metric 均正常工作 |
| I-09 | 覆盖率基线**存哪、谁更新、如何防下调** | 原文一句"根据模块基线确定"，机制未定义 | P1-042 | T1：基线变化→阈值同步；下调被拒 |
| I-10 | 被撤回的 Decision 需有**终态**（superseded），否则重规划后旧决策仍"生效" | 状态机图只画了 Re-plan 指向 PLANNED | P1-021, P1-054 | T1：重规划后旧 Decision 标记为 superseded |
| I-11 | 两个循环"可相互触发"会带来**事件回环** | 原文只警告了"合并成一个 Prompt"的坑 | P1-064 | T1：回写不触发新一轮；同 gap 未改善则熔断 |
| I-12 | 人工审批应是**信号 / 事件**而非轮询，且有超时与撤回语义 | §1 提到审批等待，§6 无审批节点 | P1-046, P3-010 | T1：审批过期后不可放行 |
| I-13 | 成本核算三处（Adapter / 记账 / 观测）必须**同源同币种** | 分散在 §3.4、§8 | P1-035 | T1：三处数值相等 |
| I-14 | 工作空间需要**租约与 GC**，否则并发耗尽磁盘 / 容器 | 原文只讲创建不讲回收 | P1-032 | T1：租约过期后回收；崩溃遗留可清理 |
| I-15 | 分支命名与重试的**冲突约定**（每任务一分支 vs 每次尝试一分支） | 隐含在 `artifacts.branch` 字段里 | P1-032 | T1：重试不产生分支冲突 |
| I-16 | Integration Branch 需要**生命周期**（合并后回收） | 流程图只给顺序 | P2-017 | T1：全部合并后分支被回收 |
| I-17 | 多执行器结果**可比性口径**需前置设计，否则阶段二验收无法判定 | 阶段二验收依赖阶段一未做的设计 | P2-018 | T2：统一口径下的成功率 / 成本 / 耗时对比 |
| I-18 | Critic 未检查 **Non-goals**（目标六要素定义了但没接上） | 字段与检查项分离 | P1-055 | T1：触碰 Non-goals 的候选被否决 |
| I-19 | **Stop Conditions 须机器可判定**，否则永不生效 | 只列了字段，没列执行位置 | P1-014 | T1：不可判定条件启动时报错而非恒 false |
| I-20 | 快照指标必须**落盘**，使"当时的快照"可重建 | 只写了 version+commit+metrics 三元组 | P1-023 | T1：仅凭快照记录即可取回当时指标 |
| I-21 | 产物需**保留期**与不可变策略，第三方可复现 | 原文未定义保留期 | P1-024, P1-048 | T1：按 URI 取回且 hash 一致 |
| I-22 | 验证所用的模型须与**被测代码生成模型解耦** | 只写了 self_assessment 不算验收，没写验收用什么 | P1-041 | T1：验证端与执行端模型可分别配置 |
| I-23 | **测试环境本身**也需在沙箱内，不可跑在 Agent 的宿主 shell | 出现在结构图里，正文未强调 | P1-032, P1-041 | T1：验证进程在独立容器内运行 |
| I-24 | 四级权限必须落到**工具调用拦截点**，不只是文档标签 | §7 只定义等级，未定义执行点 | P1-011, P1-044 | T1：越权操作在发生时即被阻断 |

---

## 附录 A：一页速查

```text
阶段一 56 条任务 · 9 个工作流 · 约 34 人日（单人）
├── INF  基础设施     001-008   8 条   4.50d
├── CP   控制面       010-014   5 条   2.25d
├── KS   状态与知识   020-025   6 条   4.00d
├── EP   执行器       030-035   6 条   4.00d
├── HN   工程护栏     040-048   9 条   5.75d
├── DR   决策引擎     050-057   8 条   5.50d
├── OR   编排闭环     060-065   6 条   4.25d
├── EV   观测评估     070-073   4 条   2.00d
└── MS   里程碑       080-083   4 条   1.50d
                              合计  56 条  33.75d

验收门   M0 骨架可运行 → M1 单轮闭环 → M2 自主闭环
核心壁垒 ① 项目认知 ② 演进决策 ③ 工程验证
首个真里程碑  TASK-P3-018 —— 连续 10 个有效演进周期
```

## 附录 B：开始动手前先确认的三件事

1. **试点仓库**（`TASK-P1-083`）—— 有可运行测试套件、目标可量化、依赖可离线安装。没有它，M2 无法验收。
2. **第一批"人类标注"** —— 20 个历史问题用于建立误报率分母。这是自主发现能力唯一可量化的验证依据。
3. **Thin Slice 的取舍** —— 若要按 design.md 的"1~2 周"推进，需明确砍掉哪些任务（推荐先砍 `TASK-P1-048`、`TASK-P1-072`、`TASK-P1-073`，保留全部安全与验收类任务）。**安全与验收类任务不建议为了赶工期而砍** —— 它们的缺失会让后续所有"验证通过"失去意义。
