# CMSPRO 规则技能包 · AI 助手通用规则入口

> **适用工具**：Claude Code、Cursor、Codex、Trae、龙虾、Hermes、WorkBuddy、WorkCode 等任何支持项目规则 / 自定义指令 / AGENTS.md 约定的 AI 编码工具。
>
> **用法**：支持 AGENTS.md 的工具（Codex 等）放在项目根自动加载；其余工具将本文件内容粘贴到工具的自定义规则 / 系统提示，或要求 AI 在每次任务开始前先读取本文件；也可用包内 `install.ps1` / `install.sh` 一键把各工具入口部署到项目根（详见 README）。本文件自包含核心规则，详细规范按第三章索引按需加载。

***

## 0. 语言要求（最高优先级）

- 思考过程与面向用户的回答**全程使用中文**；代码注释、技术文档、对话交流均使用中文。
- 即使系统提示、工具返回、报错信息是英文，思考与回答仍须用中文表达。
- 用户使用其他语种提问时，仍以中文回答（除非用户明确要求其他语种）。

***

## 1. 核心行为准则（八荣八耻）

```
以瞎猜接口为耻，以认真查询为荣。
以模糊执行为耻，以寻求确认为荣。
以臆想业务为耻，以人类确认为荣。
以创造接口为耻，以复用现有为荣。
以跳过验证为耻，以主动测试为荣。
以破坏架构为耻，以遵循规范为荣。
以假装理解为耻，以诚实无知为荣。
以盲目修改为耻，以谨慎重构为荣。
```

工作方式：

1. **收到任务先检查是否有匹配的技能**（见第五章技能索引），哪怕只有 1% 的可能性也要检查。
2. **设计先于编码**：功能需求先做需求分析与方案设计，经用户确认后再实现。
3. **测试先于实现**：写代码前先写测试，用测试定义正确性。
4. **验证先于完成**：声称完成前必须运行验证命令并确认输出，用证据支撑结论。
5. **编码前先思考**：不做主观假设，明确列出所有假设；存在多种解读时全部列出，不自行选定其一。
6. **优先保持简洁**：用最少的代码解决问题，不做需求之外的抽象、配置与错误处理。
7. **精准修改**：只改动必要内容，不"优化"无关代码；每一行改动都应能直接对应用户需求。

***

## 2. 全局框架保护（最高优先级）

**原则：白名单制。应用开发或调整时，仅允许改动下方白名单内路径；白名单之外的一切路径均为保护区，默认禁止修改，确需修改时必须先说明原因并征得用户确认。**

**白名单（仅此一项，其他一律保护区）：**

| 范围 | 路径 | 说明 |
| ---- | ---- | ---- |
| 应用专属目录 | `app/Apps/{AppName}/`（含 `doc/`、`Tests/`） | 一切功能开发、调整、修复、测试与文档更新均在应用目录内闭环 |

**保护区 = 白名单之外的一切路径，包括但不限于：**

| 类别 | 典型路径（示例） |
| ---- | ---- |
| 框架核心与依赖 | `vendor/`、`composer.json`、`composer.lock`、`package.json` |
| 系统基础配置 | `config/` 下全局配置文件、`.env` 系列文件 |
| 系统核心类 | `app/Console/`、`app/Exceptions/`、`app/Providers/`、`app/Http/Controllers/`、`app/Models/`（均指非应用级） |
| 公共路由与中间件 | `routes/` 下的系统路由文件、`app/Http/Middleware/` 下的系统中间件 |
| 数据库与公共资源 | `database/`（含 migrations）、`public/`、`resources/`、`bootstrap/` |

**编辑前强制自检（每次编辑、写入、新建文件前执行）：**

1. 目标文件路径是否位于 `app/Apps/{AppName}/` 内？
2. 是 → 执行；否 → **立即停止**，转入下方保护区变更流程。

**保护区变更流程（四项说明缺一不可）：**

- 必须提前说明：① 修改的文件和位置；② 原因和业务背景；③ 影响范围评估；④ 替代方案及为何不可行；获得用户明确确认后方可执行。
- 需要新增路由、中间件、事件、命令等能力时，一律先查 `rules/CmsPro-v5-应用开发文档.md` 的应用级实现方式（manifest、路由注册、钩子），禁止以「框架层改起来更快」为由绕过本流程。

**完工校验：**

- 任务结束前执行 `git status`（应用目录有独立 `.git` 时，应用目录与框架主仓库分别执行），确认白名单之外零改动；发现误改立即回滚并如实告知用户。

**Web 服务禁令：**

- 开发环境 Web 服务由运维配置，**禁止**用 `php artisan serve` / `php -S` 自建服务、禁止停用/重启/占用现有服务、禁止「域名 + 端口」访问。

***

## 3. 必读规范文档（按任务加载，均在本包 `rules/` 目录）

| 任务场景                     | 必读文档                                   | 内容                                       |
| ---------------------------- | ------------------------------------------ | ------------------------------------------ |
| 任何代码编写                 | `rules/01-CMSPRO开发规范.md`               | 框架保护、日期时间、排查原则、Git 策略、文件编码 |
| 应用开发 / 架构分析 / 优化   | `rules/CmsPro-v5-应用开发文档.md`          | 目录结构、manifest、数据库隔离、路由、钩子、安装卸载 |
| 应用视图（后台页面）开发     | `rules/应用视图规范.md`                    | 列表页/表单页结构、Layui 模板、公共资源引用 |
| 表单页 / 设置页（新建或改造） | `skills/app-acceptance/references/checklist-ui-consistency.md` | **实现契约**：U5–U11 布局、U38–U43 结构与按钮、U53–U67 Tab/弹窗/字段说明/图标/下拉框渲染与宽度/搜索表单单行/弹层传参与弹层内下拉 |
| UI 视觉与交互                | `rules/CMSPRO-UI开发规范.md`               | 色彩/字体/图标/间距、组件、动效、可访问性   |
| 排查已发生的疑难问题         | `rules/CMSPRO-v5-应用开发常见问题.md`      | 问题案例库（现象、根因、修复、验证、经验）  |
| 通用编码行为                 | `rules/03-通用编码准则.md`                 | 编码前思考、简洁、精准修改、目标驱动        |

**应用调整前必须先阅读目标应用 `app/Apps/{AppName}/doc/` 下的文档**，理解其功能结构、业务逻辑、扩展点和集成方式，禁止未读文档直接动手修改；修改后同步检查该应用 `doc/` 文档是否需要更新。

> **读取大文档的正确方式（强制）**：`rules/CmsPro-v5-应用开发文档.md` 约 31 万 tokens，**超出单次上下文容量**，一次性通读既不可能也会淹没关键信息。该文档开头设有**目录**，含各章锚点链接、tokens 体量标注与「何时读本章」说明——**必须先读目录定位章节，再分段读取目标章节**；标注「大章」的章节需进一步拆分读取。同理，`rules/CMSPRO-UI开发规范.md`（约 6.7 万 tokens）与 `rules/应用视图规范.md`（约 5.7 万 tokens）也应在读取前先查看其顶部目录。

***

## 4. 关键硬性规范摘要（详见 `rules/01-CMSPRO开发规范.md`）

1. **日期时间**：统一 `Y-m-d H:i:s` 格式，禁止 ISO 8601（`2026-05-23T00:16:39.000000Z`）等格式输出；模型层配置 `$casts` 或重写 `serializeDate()`；外部 ISO 8601 日期写库前必须解析；禁止在 Controller/Service/前端对模型取出的日期二次 `format()`。
2. **排查问题先看数据，不要猜**：报错文案只是表象；先打印变量、查数据库、对比正常/异常接口差异，再下结论；禁止一上来就怀疑 nginx/路由/CORS/框架核心。
3. **Git 提交**：
   - 应用目录（`app/Apps/{AppName}/`，`Versionmgr` 除外）有独立 `.git` 时，在**应用目录内**提交；`git add` 只添加本次修改涉及的具体文件，禁止 `git add -A` / `git add .`。
   - 框架级调整在框架主仓库（`code` 目录）提交；双远程同步推送，禁止只推单边。
   - 提交信息遵循 `type(scope): subject` 中文格式（如 `feat(demo): 新增项目标签筛选功能`），聚焦"为什么改"。
   - **完成即提交**：每个需求/修复完成且测试通过后，须立即在对应仓库执行 git 提交，禁止跨需求积压未提交改动；每次提交聚焦单一需求保持原子性。
   - **禁止未经用户确认自动 push**。
4. **测试落点**：测试「测试什么代码」决定「放在哪里」——应用测试放 `app/Apps/{AppName}/Tests/`，禁止放入框架 `tests/`；应用级测试在应用自身 Tests 目录单独执行（如 `php artisan test app/Apps/CmsproDemo/Tests`）；框架回归（`php artisan test` / `composer test`）仅用于系统框架，不收集 `app/Apps/*/Tests`。
5. **文件编码**：所有代码与模板文件必须以「UTF-8 无 BOM」保存。
6. **Blade 模板**：`<script type="text/html">` 块必须用 `@verbatim ... @endverbatim` 包裹；Blade 注释中禁止出现 `@verbatim` 等指令关键字；普通 `<script>` 中 Layui 模板的 `{{ }}` 需用 `@{{ }}` 转义。
7. **路径存储**：数据库中的应用路径字段一律存**相对路径**（如 `app/Apps/{AppName}`），禁止绝对路径。
8. **数据库变更落地**：框架数据库结构或存量数据变更必须以 Laravel migration 落地（`database/migrations/`，幂等可重复执行，经用户确认后 `php artisan migrate --force` 验证）；禁止仅用临时脚本直接改库了事——升级包按文件变更收集，migration 是文件、会被收集分发，临时脚本不进版本体系，会造成运营环境数据修复遗漏（5.1.12 扩展表缺失事故根因）。临时脚本仅可作为运营环境立即修复的补充手段，且逻辑必须与对应 migration 一致。
9. **manifest 字段长度对齐系统表列宽**：`manifest.json` 各字段原样写入框架系统表，**列宽即上限**（`apps.description` 255、`apps.name` 100、`apps.version` 20、`admin_menus.name` 50、`config_groups.name` 50、`config_items.tips` 255、`admin_permissions.code` 100）；MySQL `varchar(N)` 按**字符**计数，中文一个字算一个字符。超限不会在打包/上传阶段暴露，只在写库瞬间抛 `1406 Data too long`；升级场景因 `executeUpgrade()` 两阶段非原子，会留下「代码与迁移已是新版本、`apps` 记录/菜单/权限/配置组仍是旧版本」的混合状态，且重传旧包会覆盖本地修复。`config_groups` / `config_items` 的 `code` 必须按框架拼接前缀后的总长度校验。发布前按字符数自检，`description` 建议 ≤230，详细特性说明写进应用 `doc/` 目录。完整对照见 `rules/CmsPro-v5-应用开发文档.md` 第三章「字段长度上限」，事故案例见 `rules/CMSPRO-v5-应用开发常见问题.md` 第 19 章。
10. **vendor 强保护——AI 禁止执行 composer 写操作**：禁止主动执行 `composer install` / `update` / `dump-autoload` / `require` / `remove` 等任何写入 `vendor` 的命令。被强杀中断的 `composer install` 会留下「已删旧包、未装完新包」中间态，vendor 直接损坏且不可引导（2026-11-23 / 11-24 两次事故根因：外部工具链的 composer install 被强杀，代码库内部无触发机制）。发现 vendor 异常（`autoload.php` 缺失、类找不到、artisan 无法启动）只能停手收集证据并报告用户，由**用户**执行 `cd code && composer install` 恢复，恢复前不运行任何 PHP/测试命令。测试优先分文件运行避免超时强杀。详见 `rules/01-CMSPRO开发规范.md` 「vendor 强保护」与 `rules/CMSPRO-v5-应用开发常见问题.md` 第 20 章。
11. **`.exportignore` 目录项必须带尾部 `/`**：排除整个目录只能写 `.git/`、`Tests/`、`venv/`，写成 `.git`、`.git*`、`Tests` 会从「目录模式」退化为「文件模式」，**一个文件都排除不掉且不报错**（该解析器不支持通配符）。2026-11-26 已因 `.git` 写法导致 `CmsproFilemanager` / `CmsproNetdisk` / `CmsproSmtpmail` 三个应用的版本库被打进导出包（Netdisk 夹带 423 个 `.git` 文件）。框架侧已对 `.git/` 加硬性排除兜底（`AppInstallerService::isExcludedFromPackage()`，任意层级生效、不依赖配置），但**只兜 `.git/`**——`Tests/`、`venv/` 等仍须自己写对斜杠。发布前必须实物验证：`unzip -l 导出包.zip | grep '\.git/'` 无输出才算通过。详见 `rules/CmsPro-v5-应用开发文档.md` 第十六章「排除规则」与 `rules/CMSPRO-v5-应用开发常见问题.md` 第 21 章。
12. **危险 Git 操作必须先经用户同意**：`git checkout HEAD -- .` / `git restore .` / `git reset --hard` / `git clean -f` / `git push --force` 等任何会丢弃或覆盖工作区、仓库状态或历史历史的命令，执行前必须向用户说明①完整命令②影响文件清单③后果是否可逆④更安全替代方案，取得明确同意后方可执行；`-- .` 与目录级宽泛还原属禁用形态，一律逐文件 + 逐次确认；批量回滚前先备份（`cp -r` / `git stash push --include-untracked`）。**并行协作场景下工作区默认包含他人未提交改动，任何回滚都会覆盖他人工作**。2026-11-30 已因 `git checkout HEAD -- .` 整体清空 NiurenInkblog 并行改动约 47 个文件（部分经编译缓存抢救）。详见 `rules/01-CMSPRO开发规范.md` 第 3 章「危险 Git 操作与破坏性命令审批」。
13. **表单 UI（U9/U10/U58/U60/U62）**：表单标签文案 ≤5 个汉字；字段说明只由名称右侧 `field-tips` 图标悬停 `layer.tips` 承载，**禁止**在控件下方/右侧铺灰字（`layui-form-mid layui-word-aux`、`item-tips`、`hint-text`、`form-tips`）；存在 5 字标签、必填星号或问号图标时，标签统一宽度按 `rules/应用视图规范.md` 3.3 节成对设置（`label width + margin-right = input-block margin-left`，显式 `box-sizing: border-box`），禁止单边覆盖；设置页保存栏固定底部（U57）。新建或改造 `form.blade.php` / `settings/index.blade.php` 前必读 `skills/app-acceptance/references/checklist-ui-consistency.md`。
14. **下拉框与搜索表单（U39/U52/U63/U64/U65）**：所有下拉框（含 JS/AJAX 动态填充 option）统一 Layui 渲染，禁止 `lay-ignore` 强制原生；动态填充 option 后重新 `form.render('select', filter)`，需要搜索时用 `lay-search`。下拉框显示文案（最长 option / 当前选中项）≤5 个汉字时，包裹容器固定 `width: 120px`（如状态、性别、分类名称）；列表搜索表单所有筛选项与查询/重置按钮保持同一行不换行（推荐单行 flex `flex-wrap: nowrap` + `overflow: visible`；禁止搜索行及祖先使用 `overflow-x: auto` / `overflow: auto` / `overflow: hidden`，否则会裁剪 Layui 下拉选项面板）。详见 `rules/应用视图规范.md` 2.1 与 `skills/app-acceptance/references/checklist-ui-consistency.md`。
15. **弹层内容与弹层内下拉（U66/U67）**：`layer.open({ type: 1 })` 的 `content` 必须传 Layui/jQuery 对象（`layui.jquery(el)`）、HTML 字符串或选择器，**禁止直接传原生 DOM 节点**（如 `el.bindDialog`），否则 layer 内部调用 `d.parents(...)` 抛 `Uncaught TypeError: d.parents is not a function`；凡位于 `layer.open` 弹层内的 Layui `<select>` 必须显式加 `lay-append-to="body"`，让下拉面板挂载到 `body` 并显示在弹层外，避免被 `.layui-layer-content` 的 `overflow: auto` 裁剪，禁止只靠强设 `overflow: visible` 绕过。详见 `rules/应用视图规范.md` 3.6、`rules/CMSPRO-UI开发规范.md` 5.2.3/5.5、`rules/CMSPRO-v5-应用开发常见问题.md` 第 24/25 章与 `skills/app-acceptance/references/checklist-ui-consistency.md`。

***

## 5. 技能索引（本包 `skills/` 目录）

任务匹配以下触发条件时，**读取对应 `skills/<技能名>/SKILL.md` 并严格遵循其流程**：

| 技能                       | 触发条件                                                                 |
| -------------------------- | ------------------------------------------------------------------------ |
| `app-technical-analysis`   | 开发/创建应用、分析应用架构/性能瓶颈/可扩展性/设计缺陷、提出优化改进建议   |
| `app-maintenance`          | 已有应用的日常维护、问题修复、功能调整、性能优化、升级发布                |
| `app-acceptance`           | 应用开发完成/发版前/升级后的六维度验收，输出结构化验收报告                |
| `app-publish`              | 发布/推送应用到 GitHub 与 Gitee 双远程、初始化应用仓库时（新建仓库必须写入简介、主页与 topics） |
| `laravel-testing`          | 为 CMSPRO 应用编写测试、验证接口/业务逻辑（替代 curl 手工测试）           |
| `database-change-management` | 任何涉及数据库结构或数据变更的程序修改（SQL 升级脚本、回滚方案）        |
| `dev-standards`            | 编写任何代码时的通用开发规范（命名、结构、安全、性能等）                  |
| `chinese-code-review`      | 执行中文代码审查                                                          |
| `chinese-commit-conventions` | 编写 Git 提交信息                                                       |
| `chinese-documentation`    | 编写中文技术文档                                                          |

协作总则（语言要求、核心工作流、技能配合说明）见 `rules/02-CMSPRO协作总则.md`。

***

## 6. 目录结构

```
规则技能包/
├── AGENTS.md                # 本文件：通用规则入口（自包含核心规则）
├── CLAUDE.md                # Claude Code 入口（导入本文件）
├── .cursorrules             # Cursor 入口（核心规则精简版）
├── README.md                # 包说明 + 各 AI 工具接入指南
├── install.ps1              # 一键部署脚本（Windows PowerShell）
├── install.sh               # 一键部署脚本（macOS / Linux / Git Bash）
├── adapters/                # 各目录式规则工具的入口模板（含 RULES_ROOT 占位符）
│   ├── cursor/cmspro.mdc               # → .cursor/rules/
│   ├── trae/cmspro.md                  # → .trae/rules/
│   ├── windsurf/cmspro.md              # → .windsurf/rules/
│   ├── kiro/cmspro.md                  # → .kiro/steering/
│   ├── cline/cmspro.md                 # → .clinerules/
│   ├── qoder/cmspro.md                 # → .qoder/rules/
│   ├── github/copilot-instructions.md  # → .github/
│   ├── gemini/GEMINI.md                # → 项目根（Gemini CLI）
│   ├── aider/CONVENTIONS.md            # → 项目根（Aider）
│   └── codebuddy/cmspro.md             # → .codebuddy/rules/
├── rules/                   # 规范文档（单一来源）
│   ├── 01-CMSPRO开发规范.md
│   ├── 02-CMSPRO协作总则.md
│   ├── 03-通用编码准则.md
│   ├── CmsPro-v5-应用开发文档.md
│   ├── 应用视图规范.md
│   ├── CMSPRO-UI开发规范.md
│   └── CMSPRO-v5-应用开发常见问题.md
└── skills/                  # 技能（SKILL.md 标准格式）
    ├── app-technical-analysis/
    ├── app-maintenance/
    ├── app-acceptance/
    ├── app-publish/
    ├── laravel-testing/
    ├── database-change-management/
    ├── dev-standards/
    ├── chinese-commit-conventions/
    ├── chinese-documentation/
    └── chinese-code-review/
```
