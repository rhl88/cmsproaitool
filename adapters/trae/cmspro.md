***

## alwaysApply: true

# CMSPRO 规则技能包 · Trae 规则入口

> 完整规则与文档以规则包（`{{RULES_ROOT}}/`）为单一来源：核心规则见 `{{RULES_ROOT}}/AGENTS.md`，详细规范见 `{{RULES_ROOT}}/rules/`，技能见 `{{RULES_ROOT}}/skills/`。本文件为核心精简版。

## 语言要求（最高优先级）

思考与回复全程使用中文；代码注释、技术文档、对话交流均使用中文。

## 核心行为准则（八荣八耻）

以瞎猜接口为耻，以认真查询为荣。以模糊执行为耻，以寻求确认为荣。
以臆想业务为耻，以人类确认为荣。以创造接口为耻，以复用现有为荣。
以跳过验证为耻，以主动测试为荣。以破坏架构为耻，以遵循规范为荣。
以假装理解为耻，以诚实无知为荣。以盲目修改为耻，以谨慎重构为荣。

工作方式：收到任务先检查规则包 `{{RULES_ROOT}}/skills/` 是否有匹配技能（触发条件见 `{{RULES_ROOT}}/AGENTS.md` 第五章）；设计先于编码；测试先于实现；验证先于完成；不做主观假设；优先保持简洁；只改必要内容。

## 全局框架保护（最高优先级）

**白名单制：开发/调整应用时仅允许改动 `app/Apps/{AppName}/`（含 `doc/`、`Tests/`）；白名单之外的一切路径均为保护区，默认禁止修改。**

- 保护区包括但不限于：`vendor/`、`composer.json`、`composer.lock`、`package.json`、`config/`、`.env` 系列文件、`routes/`、`app/Http/Middleware/`、`app/Console|Exceptions|Providers|Http/Controllers|Models`（非应用级）、`database/`、`public/`、`resources/`、`bootstrap/` 等一切未列入白名单的路径。
- 编辑前自检：目标路径位于 `app/Apps/{AppName}/` 内才可执行；否则立即停止，说明（文件位置/原因/影响范围/替代方案）并征得用户明确确认。
- 需要新增路由、中间件、事件等能力时，先查 `{{RULES_ROOT}}/rules/CmsPro-v5-应用开发文档.md` 的应用级实现方式（manifest、路由注册、钩子），禁止直接修改框架文件。
- 完工校验：`git status` 确认白名单之外零改动；发现误改立即回滚并告知用户。
- 禁止 `php artisan serve` / `php -S` 自建服务；禁止停用/重启现有 Web 服务；禁止「域名 + 端口」访问。

## 必读规范（按任务加载，位于规则包 `{{RULES_ROOT}}/rules/` 目录）

- 任何代码编写 → `{{RULES_ROOT}}/rules/01-CMSPRO开发规范.md`
- 应用开发/架构分析 → `{{RULES_ROOT}}/rules/CmsPro-v5-应用开发文档.md`
- 应用视图开发 → `{{RULES_ROOT}}/rules/应用视图规范.md`
- 表单页 / 设置页（新建或改造）→ `{{RULES_ROOT}}/skills/app-acceptance/references/checklist-ui-consistency.md`（实现契约：U5–U11、U38–U43、U53–U67；U58/U60/U62 优先于规范旧写法）
- UI 视觉与交互 → `{{RULES_ROOT}}/rules/CMSPRO-UI开发规范.md`
- 疑难问题排查 → `{{RULES_ROOT}}/rules/CMSPRO-v5-应用开发常见问题.md`
- 调整已有应用前，必读该应用 `app/Apps/{AppName}/doc/` 文档；修改后同步更新对应文档。

## 关键硬性规范

1. 日期时间统一 `Y-m-d H:i:s`，禁止 ISO 8601；模型层配置 `$casts`；外部 ISO 8601 写库前必须解析。
2. 排查问题先看数据（打印变量、查库、对比接口差异），禁止从报错文案反推猜测。
3. Git：应用目录内提交（有独立 .git 时）；`git add` 只加具体文件，禁止 `git add -A`；提交信息 `type(scope): subject` 中文格式；禁止未经确认自动 push；框架级调整在 code 目录提交并双远程同步。
4. 测试：应用测试放 `app/Apps/{AppName}/Tests/`，禁止放入框架 `tests/`；应用级测试单独执行。
5. 文件编码：UTF-8 无 BOM。
6. Blade：`<script type="text/html">` 块用 `@verbatim ... @endverbatim` 包裹；注释中禁止出现指令关键字；Layui 模板 `{{ }}` 用 `@{{ }}` 转义。
7. 数据库中的应用路径字段一律存相对路径。
8. 框架数据库结构或存量数据变更必须以 Laravel migration 落地（`database/migrations/`，幂等可重复执行，经用户确认后 `php artisan migrate --force` 验证）；禁止仅用临时脚本直接改库了事——升级包按文件变更收集，临时脚本不进版本体系，会造成运营环境数据修复遗漏（5.1.12 扩展表缺失事故根因）。临时脚本仅可作为运营环境立即修复的补充手段，且逻辑必须与对应 migration 一致。
9. 完成即提交：每个需求/修复完成且测试通过后，须立即在对应仓库执行 git 提交（应用改动在应用目录内提交，框架改动在 code 目录提交），禁止跨需求积压未提交改动；新建文件用 `git add` 加入具体路径；每次提交聚焦单一需求保持原子性；push 仍须用户确认后方可执行。
10. manifest 字段长度必须对齐框架系统表列宽（`apps.description` 255、`admin_menus.name` 50、`config_items.tips` 255 等）；MySQL `varchar(N)` 按**字符**计数，中文一个字算一个。超限不会在打包/上传阶段暴露，只在写库瞬间报 `1406 Data too long`；升级还会因两阶段非原子留下「代码与迁移已新、`apps`/菜单/权限/配置组仍旧」的混合状态，重传旧包会覆盖本地修复。发布前按字符数自检，`description` 建议 ≤230。完整对照见 `{{RULES_ROOT}}/rules/CmsPro-v5-应用开发文档.md` 第三章「字段长度上限」，案例见 `{{RULES_ROOT}}/rules/CMSPRO-v5-应用开发常见问题.md` 第 19 章。
11. 表单标签文案控制在 5 个汉字以内（建议 4 个汉字）：`.layui-form-label` 内容区固定 80px，正文 14px 下约容纳 5 个汉字，第 6 个汉字必换行掉到第二行，影响 UI 渲染。文案精简为第一道防线（如「启用短信通知」→「短信通知」、「预约提交模板」→「提交模板」）；确需补充说明时，放到**表单名称右侧的提示图标 `field-tips`** 内、悬停用 `layer.tips` 展示（checklist U62），**禁止**在控件下方/右侧铺灰色小字（`layui-form-mid layui-word-aux`、`item-tips`、`hint-text`、`form-tips`）承载字段说明（U60 已废止该写法）；`placeholder` 仅作输入格式引导；`white-space: nowrap` 仅为样式兜底。详见 `{{RULES_ROOT}}/rules/应用视图规范.md` 3.3 节与 `{{RULES_ROOT}}/skills/app-acceptance/references/checklist-ui-consistency.md` U58/U60/U62。
12. 表单类功能（新增/编辑/导入/配置等）一律以 `layer.open` 弹窗打开，禁止 `<a href>` / `location.href` 直接跳转表单整页——跳转后需浏览器返回，列表搜索条件、分页、滚动位置全部丢失，交互繁琐；弹窗交互闭环（关闭取消或保存提交）。弹窗尺寸优先大面积 `area: ['96%', '96%']`，简单小表单可用固定尺寸，但必须显式指定 `area`。详见 `{{RULES_ROOT}}/rules/应用视图规范.md` 第三章。
13. 禁止裸跑长流程全量测试直到超时被强杀：曾发生 `php artisan test app/Apps/{AppName}/Tests` 超时被 `SIGTERM` 强杀后，`code/vendor` 被按字母序递归删除至一半（`autoload.php` 等丢失），项目不可引导；验证改动优先分文件/分组运行（`php artisan test <单文件>`、`--filter`），给足超时避免进程中断。`vendor` 被破坏时只能用 `cd code && composer install` 恢复（git 无法还原），恢复前不运行任何 PHP/测试命令。详见 `{{RULES_ROOT}}/rules/CMSPRO-v5-应用开发常见问题.md` 第 20 章（事故删除触发点未最终定位，勿杜撰根因）。
14. **弹层内容与弹层内下拉（U66/U67）**：`layer.open({ type: 1 })` 的 `content` 必须传 Layui/jQuery 对象（`layui.jquery(el)`）、HTML 字符串或选择器，**禁止直接传原生 DOM 节点**（如 `el.bindDialog`），否则 layer 内部调用 `d.parents(...)` 抛 `Uncaught TypeError: d.parents is not a function`；凡位于 `layer.open` 弹层内的 Layui `<select>` 必须显式加 `lay-append-to="body"`，让下拉面板挂载到 `body` 并显示在弹层外，避免被 `.layui-layer-content` 的 `overflow: auto` 裁剪，禁止只靠强设 `overflow: visible` 绕过。详见 `{{RULES_ROOT}}/rules/应用视图规范.md` 3.6、`{{RULES_ROOT}}/rules/CMSPRO-UI开发规范.md` 5.2.3/5.5、`{{RULES_ROOT}}/rules/CMSPRO-v5-应用开发常见问题.md` 第 24/25 章与 `{{RULES_ROOT}}/skills/app-acceptance/references/checklist-ui-consistency.md`。

## 技能索引（位于规则包 `{{RULES_ROOT}}/skills/`，任务命中触发条件时读取对应 SKILL.md）

- 开发/分析应用 → `{{RULES_ROOT}}/skills/app-technical-analysis/SKILL.md`
- 维护/修复/升级应用 → `{{RULES_ROOT}}/skills/app-maintenance/SKILL.md`
- 应用验收 → `{{RULES_ROOT}}/skills/app-acceptance/SKILL.md`
- 编写测试 → `{{RULES_ROOT}}/skills/laravel-testing/SKILL.md`
- 数据库变更 → `{{RULES_ROOT}}/skills/database-change-management/SKILL.md`
- 通用开发规范 → `{{RULES_ROOT}}/skills/dev-standards/SKILL.md`
- 代码审查 → `{{RULES_ROOT}}/skills/chinese-code-review/SKILL.md`
- 提交信息 → `{{RULES_ROOT}}/skills/chinese-commit-conventions/SKILL.md`
- 技术文档 → `{{RULES_ROOT}}/skills/chinese-documentation/SKILL.md`
