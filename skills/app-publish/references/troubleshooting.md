# 发布故障处理

按「先验证事实，再动手」原则处理：先看 `git ls-remote`、`git remote -v`、命令输出与退出码，不根据报错文案猜测原因。

## 1. 凭据问题

### 现象 A：凭据管理器找不到（不影响推送）

```
git-credential-manager.exe ... No such file or directory
```

命令随后仍输出 `* [new branch] master -> master` 且有 `branch 'master' set up to track ...`，说明推送已成功，这只是凭据存储环节的告警，**忽略即可**，不要重复执行或改用其他推送方式。

### 现象 B：认证失败

特征：`Authentication failed`、`could not read Username`、`403`、`401`、`Permission denied`。

1. 确认远程 URL 正确（应用目录内 `git remote -v`）。
2. 不要要求用户把密码、Token 写进代码、脚本或提交信息。
3. 由用户在本地完成认证（GitHub 用 `gh auth login` 或系统凭据管理器；Gitee 使用账号 + 私人令牌），完成后重试同一推送命令。
4. 仍失败则如实报告，不宣称发布成功。

## 2. 仓库不存在

判定：`git ls-remote <url>` 返回 `repository not found`、`404`，且确认 URL 与账号无误。

处理顺序（按可用能力选择，不伪造结果）：

1. **GitHub**：`gh auth status` 确认已登录后，执行 `gh repo create rhl88/{仓库名} --public`（私有仓库用 `--private`），再加远程并推送。
2. **Gitee**：无官方 CLI。存在 `GITEE_TOKEN` 环境变量时，可调用开放平台接口创建：

   ```powershell
   $body = @{ name = '{仓库名}'; private = 'false' } | ConvertTo-Json
   Invoke-RestMethod -Method Post -Uri "https://gitee.com/api/v5/user/repos?access_token=$env:GITEE_TOKEN" `
       -ContentType 'application/json' -Body $body
   ```

3. 无自动创建条件时，请用户先在平台手工创建**空仓库**（不勾选初始化 README / .gitignore / License），创建后再探测并推送。

仓库名与账号以用户确认为准，禁止猜测他人的命名空间。仓库创建成功后必须立即写入仓库简介与主页（GitHub 另写 topics），做法见 `SKILL.md` 步骤 5；新建仓库简介留空视为发布未完成。

## 3. 远程已有提交（非快进）

特征：`! [rejected] ... (fetch first)` / `(non-fast-forward)`。

1. 先 `git fetch <远程>`，用 `git log --oneline master..<远程>/master` 查看远程独有提交。
2. 远程提交是历史遗留（如平台初始化 README）且可丢弃时，征得用户确认后合并：`git pull --rebase <远程> master`（解决冲突后再推送）。
3. 远程提交包含他人改动时，停止并向用户说明差异，由用户决定合并策略。
4. 任何情况下不使用 `--force` / `--force-with-lease`，除非用户明确要求。

## 4. 行尾与编码

- 出现 `LF will be replaced by CRLF` 属 Windows 换行自动转换提示，不影响提交，无需处理。
- 所有文件保持 UTF-8 无 BOM；发现 BOM 或乱码先修正再提交。
- 中文文件名在 PowerShell 中必须用双引号包裹（如 `git add "doc/中文文档.md"`）。

## 5. 提交内容异常

- 误加入 `.env`、密钥、证书、数据库备份、日志、缓存、临时脚本：`git reset HEAD <文件>` 撤出暂存，加入忽略规则后再提交。
- 应用导出规则 `.exportignore` 只影响应用打包导出，不影响 Git 提交范围，两者不要混用。
- 发现提交中包含与本次需求无关的改动时，回退该文件，保持「每行改动对应需求」。

## 6. 官网应用截图核对异常

### 抓不到图片地址

`WebFetch` 抓 `https://www.cmspro.cn/apps/{app_id}` 只能得到「应用截图」文字与版本号，因为图片为动态渲染。改用浏览器工具渲染后提取：

```javascript
Array.from(document.querySelectorAll('img[alt="应用截图"]')).map(i => i.currentSrc || i.src)
```

返回空数组时，先等待页面加载完成再重试；仍为空则判定官网无截图，README 不写截图章节，并如实汇报。

### 截图数量或地址与 README 不一致

以官网当前展示为准：按官网顺序重建截图章节，保留 `![应用截图 N](地址)` 编号连续；同步更新章节顶部的官网标注版本，README 文档版本 `+0.0.1`。

### 图片无法访问

`Invoke-WebRequest -Method Head` 返回 403/404 时，说明该图已失效：剔除失效图片并在发布汇报中说明，不要自行找替代图或伪造地址。

### 页面访问失败

官网不可达或返回 5xx 时，不得跳过核对直接发布：重试一次，仍失败则暂停发布并告知用户，由用户确认是否延后。