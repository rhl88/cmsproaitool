---
name: app-publish
description: 将 CMSPRO 应用代码发布或更新到 GitHub 与 Gitee 双远程仓库，包含标准 README 生成、仓库存在性检查、提交与推送验证。当用户要求发布应用、推送应用到 GitHub/Gitee、更新应用远程仓库或初始化应用独立仓库时调用。
---

# 应用仓库发布技能

把 `app/Apps/{AppName}/` 交付到 GitHub 与 Gitee 双远程仓库，并保证应用根目录存在标准格式 `README.md`。

## 一、核心约定

| 项目 | 规则 |
| --- | --- |
| 改动范围 | 仅 `app/Apps/{AppName}/`；仓库操作只在该应用目录内执行，不触碰框架主仓库 |
| 仓库形态 | 应用目录内独立 `.git`，分支 `master` |
| 双远程 | 必须同时推送 GitHub 与 Gitee，禁止只推单边 |
| 远程命名 | 按 URL 域名识别远程，不按名称识别；新增远程时 `origin` 指 Gitee、`github` 指 GitHub（与既有应用一致）；已有远程保持原命名，不重命名、不重复添加 |
| 默认地址 | 用户未指定时按 `https://github.com/rhl88/{应用目录名}.git` 与 `https://gitee.com/holley/{应用目录名}.git` 推导，**执行前必须让用户确认**；已有 remote 时直接沿用 |
| 强制推送 | 一律禁止 `push --force`；非快进时停下来说明差异并征求处理方式 |
| README | 应用根目录 `README.md` 为发布必检项，缺失必须按 `assets/README-template.md` 创建；其中「应用截图」必须与官网应用页保持一致 |
| 仓库元信息 | 仓库简介与主页为必填项：新建仓库必须写入，更新发布必须校验并回填；GitHub 另需写入 topics。不得留空或写占位内容 |

「仓库存在则更新，不存在则发布」的判定：远程已有提交 → 增量更新发布；远程为空仓库或尚未创建 → 首次发布。

## 二、执行流程

### 步骤 1：参数确认

1. 确定应用目录 `app/Apps/{AppName}/`（用户未指明时先列出候选并确认，禁止猜测）。
2. 确定 GitHub、Gitee 仓库地址：优先用户本次显式给出，其次读应用 `.git/config` 现有 remote，最后按默认地址推导并请用户确认。
3. 明确本次是「首次发布」还是「更新发布」，不确定时以步骤 4 的检查结果为准。

### 步骤 2：发布前检查（全部通过才继续）

| 检查项 | 做法 | 不通过时 |
| --- | --- | --- |
| 应用元数据 | 读取 `manifest.json`，确认 `id`、`name`、`version` | 缺失 `manifest.json` 则停止，告知用户不是合法应用 |
| 版本号 | 本次有功能变更时 `version` 必须已提升 | 提示用户确认版本号，不擅自修改 |
| 敏感信息 | 检查待提交内容是否含密码、Token、私钥、`.env`、数据库备份等 | 停止并列出命中文件，禁止提交 |
| 测试 | 应用存在 `Tests/` 时在 `code` 目录执行 `php artisan test app/Apps/{AppName}/Tests` | 失败则停止，先修复再发布 |
| 文档同步 | `doc/` 是否已覆盖本次改动 | 按 `app-maintenance` 要求先同步文档 |
| 变更清单 | 应用目录内 `git status` / `git diff --stat` | 记录清单，用于后续精确 add |

禁止使用 `curl` + cookie 文件 + 域名端口方式验证，测试一律用 Laravel 内置测试。

### 步骤 3：README.md 检查与生成

1. 目标文件：`app/Apps/{AppName}/README.md`。
2. **不存在**：按 `assets/README-template.md` 生成。内容来源仅限 `manifest.json`、`doc/` 目录文档、实际目录结构，禁止编造功能；`文档版本` 首次取 `1.0.0`。
3. **已存在**：逐项核对并更新
   - 头部：应用 ID、文档版本、应用版本（须等于 `manifest.json` 的 `version`）、依赖
   - 应用截图：每次发布与更新都必须执行第 4 条的核对
   - 应用概述：与当前功能一致，新增/删除的能力同步增删
   - 目录结构：与实际目录一致（新增/删除的目录、关键文件）
   - 应用文档表格：链接指向 `doc/` 中真实存在的文件
   - 本次内容有实质变化时，文档版本按 `+0.0.1` 递增
4. **应用截图核对（每次发布与更新必做，不得跳过）**
   1. 打开官网应用页 `https://www.cmspro.cn/apps/{manifest.id}` 的「应用截图」区域取图。页面为动态渲染，`WebFetch` 只能拿到文字，必须用浏览器工具渲染后提取：

      ```javascript
      Array.from(document.querySelectorAll('img[alt="应用截图"]')).map(i => i.currentSrc || i.src)
      ```

   2. 与 README「应用截图」章节的图片地址**按顺序**比对：
      - 完全一致 → 通过
      - 有新增、删除或替换 → 以官网为准同步更新截图章节与官网标注版本，文档版本 `+0.0.1`
      - 官网无截图 → README 不写该章节，或注明「官网暂未提供截图」；禁止编造、禁止用本地截图替代
   3. 新增或变更的图片验证可访问（返回 200 且 `Content-Type` 为 `image/*`）：

      ```powershell
      Invoke-WebRequest -Uri <图片地址> -Method Head -UseBasicParsing | Select-Object StatusCode, @{n='Type';e={$_.Headers['Content-Type']}}
      ```

   4. 截图一律引用官网原始外链，不下载到仓库；章节格式：

      ```markdown
      ## 2. 应用截图

      > 截图来源：[官方应用页 · {app_id}](https://www.cmspro.cn/apps/{app_id})（官网标注 {版本}）。每次发布与更新必须核对本节截图与官网「应用截图」是否一致，不一致时以官网为准同步更新。

      ![应用截图 1](图片地址)
      ```

5. README 必须纳入本次提交。

### 步骤 4：本地仓库与远程存在性检查

在应用目录内执行：

```powershell
git rev-parse --is-inside-work-tree   # 判断是否已是 git 仓库
git remote -v                          # 查看已有远程
git ls-remote --heads <仓库地址>       # 探测远程是否存在、是否为空
```

| 检查结果 | 含义 | 处理 |
| --- | --- | --- |
| 退出码 0 且输出 refs | 远程已存在且有提交 | 更新发布：先 `git fetch <远程>` 比对，本地能快进则继续；远程有本地缺失的提交则停止并告知用户 |
| 退出码 0 且无输出 | 远程存在但是空仓库 | 首次发布：直接提交并首次推送 |
| 非 0（repository not found / 认证失败） | 仓库不存在或无权限 | 先按 `references/troubleshooting.md` 创建仓库或修复凭据，重新探测通过后再继续 |

本地无 `.git` 时执行 `git init -b master`；远程缺失时按第一章命名规则补 `git remote add`；仓库为本次新建时，必须执行步骤 5 写入仓库简介与主页。

### 步骤 5：仓库元信息（简介 / 主页 / topics）

**仓库创建后、推送前后都可执行，但本次发布结束前必须完成**，不得留空、不得写「测试描述」之类占位内容。

取值规则（取值只来自 `manifest.json`，禁止编造）：

| 字段 | 取值 | 平台 |
| --- | --- | --- |
| 简介 `description` | `manifest.json` 的 `description`；为空时用 `name` | GitHub + Gitee |
| 主页 `homepage` | `https://www.cmspro.cn/apps/{manifest.id}` | GitHub + Gitee |
| topics | `cmspro`，加上应用专题：`manifest.id` 去掉 `cmspro.` / `niuren.` 前缀，非字母数字转 `-`，转小写 | 仅 GitHub |
| 可见性 `private` | `false`（公开）。Gitee 创建接口不保证生效，创建后必须回读确认，仍为私有立即改公开 | GitHub + Gitee |

仓库名取步骤 4 中实际使用的远程仓库名（老应用仓库名可能不等于应用目录名，以 `git remote -v` 解析结果为准）。

GitHub：

```powershell
gh api -X PATCH "/repos/rhl88/{仓库名}" -f "description=$desc" -f "homepage=$home"
gh api -X PUT "/repos/rhl88/{仓库名}/topics" -f "names[]=cmspro" -f "names[]=$topic"
```

Gitee（`name` 为必填，缺失报 `name is missing`；body 必须按 UTF-8 字节发送，否则中文变成 `????`）：

```powershell
$json = @{ access_token = $env:GITEE_TOKEN; name = '{仓库名}'; description = $desc; homepage = $home; private = 'false' } | ConvertTo-Json
$bytes = [Text.Encoding]::UTF8.GetBytes($json)
Invoke-RestMethod -Method Patch -Uri "https://gitee.com/api/v5/repos/holley/{仓库名}" `
    -ContentType 'application/json; charset=utf-8' -Body $bytes
```

校验：两端各回读一次（GitHub `GET /repos/{owner}/{repo}`，Gitee 同路径 GET，带 `access_token`），确认 `description`、`homepage`、`private=false` 与写入值一致；Gitee 回读出现乱码说明编码未生效，修正后重写。Gitee 创建仓库时 `private` 参数可能不生效（实际生成为私有），回读为 `private=true` 时按同一 PATCH 接口补写 `private='false'` 直至回读为公开。

元信息写入失败不阻断推送，但必须列入步骤 8 汇报的「未完成事项」，不得静默跳过。

### 步骤 6：提交

1. `git add` 只添加本次变更涉及的具体文件，禁止 `git add -A` / `git add .`。
2. 提交信息遵循 `type(scope): subject` 中文格式，scope 用应用标识（如 `feat(mddoc): 新增品牌设置`），说明「为什么改」。
3. 改动可分解时按 功能 / 测试 / 文档 分组提交，保持原子性。
4. 提交后 `git status` 必须干净（未跟踪的临时文件先清理或排除）。

### 步骤 7：推送

1. 首次推送先 `git push -u origin master`（Gitee 主仓），再 `git push github master`。
2. 更新发布分别执行 `git push origin master` 与 `git push github master`；不要对两个远程都使用 `-u`，最后一次会覆盖本地 upstream 设置。
3. 推送后用 `git ls-remote --heads origin` 与 `git ls-remote --heads github` 验证两端的 commit hash 与本地 HEAD 一致。
4. 任一远程失败时不得宣称发布成功；先按 `references/troubleshooting.md` 处理，再重试该远程。

### 步骤 8：汇报

输出以下信息，用证据说话：

- 应用目录与分支
- 本次提交（hash + 提交信息）
- 两个远程仓库地址
- 两端 `master` 的 commit hash（应一致）
- 两端仓库简介、主页（GitHub topics）的写入与校验结果
- 发布类型（首次发布 / 更新发布）
- 未能完成的事项与原因（如有）

## 三、故障处理

凭据缺失、仓库不存在、非快进、行尾警告、中文路径等问题的判定与处理见 `references/troubleshooting.md`。

## 四、自检清单

- [ ] 应用目录、仓库地址已与用户确认，未猜测
- [ ] `manifest.json` 版本号与 README 头部一致
- [ ] 应用根目录 `README.md` 存在且符合标准格式（概述/目录结构/文档链接与实际一致）
- [ ] README「应用截图」与官网应用页截图逐张一致，新增或变更的图片地址可访问（200 且 image/*）
- [ ] 截图引用官网原始外链，未下载到仓库、未使用编造或本地替代图
- [ ] 无敏感信息进入提交
- [ ] 应用测试通过（存在 `Tests/` 时）
- [ ] `git add` 仅包含本次具体文件，提交信息符合规范
- [ ] 两个远程均已推送，`git ls-remote` 结果与本地 HEAD 一致
- [ ] 两端仓库简介、主页（GitHub topics）已按 `manifest.json` 写入并回读校验一致，未留空
- [ ] 两端仓库均为公开（`private=false`），Gitee 新建仓库已回读确认并改公开
- [ ] 未使用强制推送，未改动 `app/Apps/{AppName}/` 之外的业务文件