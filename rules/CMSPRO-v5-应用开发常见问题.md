# CMSPRO v5 · 应用开发常见问题

> 本文档汇总 CMSPRO v5 应用（`app/Apps/`）开发过程中遇到并已解决的典型问题，供后续开发与交接参考。每条记录含现象、根因、修复与验证。
>
> 定位：应用开发问题「案例库」，新增问题时请遵循本模板追加，保持结构一致。

***

## 1. 前端 `fetch` 调用应用 API 返回 302 重定向（参数校验失败陷阱）

### 1.1 现象

论坛 AI 助理（`CmsproForum_ai`）发帖页 `/create` 调用以下接口时，浏览器 DevTools 显示全部 **302 Found**，`Location` 指向当前发帖页 `/create`：

```
/api/forum-ai/assist/polish      （内容润色）
/api/forum-ai/assist/titles      （标题生成）
/api/forum-ai/assist/risk        （风险自检）
/api/forum-ai/assist/format      （格式排版）
/api/forum-ai/assist/similar     （相似推荐）
/api/forum-ai/moderation/precheck 等（治理接口）
```

- 响应头为 `text/html; charset=utf-8`，带 `Location: http://<host>/create`。

- 同一路由组下 `/api/forum-ai/assist/summary` 在帖子详情页 `/t/xxx` 却正常返回 **200 JSON**。

> 排查要点：302 与「能否匹配路由」「是否 CSRF」无关（响应头已带 `x-ratelimit-*`，说明请求已进入 Laravel 并按路由命中）。关键差异在请求 **是否命中校验失败分支**。

### 1.2 根因

302 由「参数校验失败 + 请求不被识别为 JSON」触发，具体链路：

1. **控制器强校验**：出问题的接口都用 `$request->validate(['content' => ['required', 'string']])` 等规则进行字段强校验。

   - 发帖页打开时内容为空，`content: ""` 不满足 `required` → 抛出 `ValidationException`。

   - `summary` 只校验 `topic_id`，你传入有效值 → 校验通过 → 正常返回 JSON 200，**因此不受影响**。

2. **前端请求头不满足 JSON 判断**：Laravel 只有 `$request->expectsJson()` 为 `true`（带 `Accept: application/json` 或 `X-Requested-With`）时，才把校验错误序列化为 JSON。

   - `_assistant.blade.php` 用原生 `fetch`，POST 头仅带 `Content-Type: application/json` 与 `X-CSRF-TOKEN`，默认 `Accept: */*`、无 `X-Requested-With`。

3. **fallback 到重定向**：`expectsJson() == false` 时，Laravel 的 `ValidationException` 处理器执行 `redirect()` 回上级页面（发帖页 `/create`）→ 浏览器收到 **302** 而非错误 JSON。

> 一句话：**前端** **`fetch`** **不带 JSON Accept 头 + 控制器** **`validate()`** **校验失败 →** **`ValidationException`** **被 Laravel 转成 302 重定向**，而不是 JSON 错误响应。

### 1.3 为何既有测试未拦截（盲区）

- Laravel 测试 `postJson()` / `getJson()` 自带 `Accept: application/json` → 永远走 JSON 分支，捕获不到 302。

- 以「未登录」为主的回归用例会先被 `requireLogin()` 拦截返回 401，根本到不了 `validate()` 校验步骤。

> 因此，针对「真实浏览器 `fetch`」的回归用例必须用普通 `$this->post()` + **已登录** + **校验失败载荷**来构造，而不是 `postJson()`。

### 1.4 修复方案（应用内，零框架改动）

在应用 API 路由组挂载一个「强制 JSON 响应」中间件，把请求 `Accept` 头强制为 `application/json`，使框架对校验错误统一返回 **422 JSON**，消除 302：

```php
namespace App\Apps\CmsproForum_ai\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class ForceJsonResponse
{
    public function handle(Request $request, Closure $next)
    {
        $request->headers->set('Accept', 'application/json');
        return $next($request);
    }
}
```

在 `ServiceProvider::registerRoutes()` 的每个 API 分组中间件数组中加入该中间件（置于 `web` / `throttle` 之间即可）：

```php
->middleware(['web', ForceJsonResponse::class, 'throttle:60,1'])
```

> CSRF 豁免（`withoutMiddleware(PreventRequestForgery::class)`）与本问题无关，无需改动；两者都保留可以覆盖「419→302」与「校验失败→302」两类跳转。

### 1.5 验证

新增针对性回归用例（对齐真实 `fetch` 形态）：

```php
public function test_format_empty_content_returns_json_not_redirect(): void
{
    $user = $this->createUser();
    $response = $this->actingAs($user)->post('/api/forum-ai/assist/format', ['content' => '']);

    $this->assertNotEquals(302, $response->getStatusCode());   // 非 302
    $this->assertNotEquals(3, intdiv($response->getStatusCode(), 100)); // 非任何 3xx
    $decoded = json_decode($response->getContent(), true);
    $this->assertIsArray($decoded);                             // 必须为 JSON
}
```

- 修复前：该用例对普通 `post()` 断言失败（实际返回 302）。

- 修复后：`Route302RegressionTest`（27 例）、`AssistAuthTest`（13 例）全部通过。

### 1.6 通用经验（新接口须遵循）

- 应用对外 API 若使用 `fetch` 前端，应通过「强制 JSON 中间件」保证 `expectsJson()` 恒为真，统一错误响应为 JSON。

- 控制器 `validate()` 校验失败时，接口应返回 `422 JSON`（`{code,message,data,timestamp}`），**绝不应该** **`302`** **跳转**。

- 写回归测试时，务必覆盖「已登录 + 空/非法载荷 + 普通 `POST`（不带 JSON Accept）」这一真实线上形态；仅靠 `postJson` 无法暴露该 302。

***

## 2. 命名空间与路径常见问题

当应用路由 404、或全站崩溃 500 时，优先核对应用目录命名空间、目录名与 `app_id_to_class_name()` 输出是否完全一致。

| 问题                        | 现象                                                      | 排查方法                                                                       | 解决方案                                          |
| ------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------- | --------------------------------------------- |
| 目录名与 app\_id 大小写不一致       | 路由 404，`class_exists()` 返回 false                        | 检查 `AppServiceProvider::registerEnabledApps()` 日志，会输出 `CLASS_NOT_FOUND` 信息 | 目录重命名为 `ucfirst(app_id)` 的结果                  |
| 数据库 path 为绝对路径            | 路由加载报错 `require(): Failed to open stream`               | 查询 `SELECT id,app_id,path FROM apps WHERE app_id='xxx'`                    | 更新为相对路径 `app/Apps/{AppName}`                  |
| ServiceProvider 中硬编码了错误路径 | 路由加载报错文件不存在                                             | 检查 `ServiceProvider.php` 中 `base_path()` 参数                                | 改为正确的相对路径                                     |
| Windows 正常但 Linux 全站 500  | 全站 500，管理后台无法访问，错误日志 `require(): Failed to open stream` | 用 `php -r "echo app_id_to_class_name('你的app_id');"` 输出目录名，对比目录名与命名空间声明完全一致 | 将目录名、命名空间声明、ServiceProvider 中所有路径引用统一切换为同一大小写 |

**原则**：数据库中的路径字段一律存储**相对路径**，禁止绝对路径。读取时经 `AppPathHelper::appDir()` / `AppPathHelper::storage()` 解析；入库前用 `toAppDirRelative()` / `toStorageRelative()` 转换，换服务器后数据库无需再修改。

> **排查命令**：应用路由 404 时，可临时在 `AppServiceProvider::registerEnabledApps()` 中加日志输出 catch 异常，定位是「类找不到」还是「路径错误」；全站崩溃无法进入后台时，通过 SSH 或文件管理直接核对应用目录命名空间与目录名是否一致。

***

## 3. API 响应类命名空间常见错误

`ApiResponse` 类位于 `App\Http\Responses` 命名空间，**不是** `App\Services`：

| 错误命名空间                     | 正确命名空间                           |
| -------------------------- | -------------------------------- |
| `App\Services\ApiResponse` | `App\Http\Responses\ApiResponse` |

> AI 代码生成工具可能生成错误的命名空间，引入时需核对（否则会解析到错误的类而报错）。

**路由参数禁止** **`int`** **类型提示**：Laravel 从 URL 提取的路由参数始终为字符串，使用 `int` 类型提示会抛 `TypeError`：

```php
// ❌ 错误：Argument #1 ($id) must be of type int, string given
public function show(int $id) { ... }
```

***

## 4. API 数据验证：空字符串转 null 陷阱（强制）

**核心原则**：所有写操作接口（创建/更新）的必填字段必须先验证再入库；验证失败返回 `4xxxx` 业务错误码 + 字段级提示，**禁止把未校验的数据直接写库触发程序级异常（500）**。

**现象**：数据库 NOT NULL 列（仅设 default）被写入 null。

**根因**：Laravel 默认中间件 `ConvertEmptyStringsToNull` 会把请求中的**空字符串**自动转为 `null`。而 Eloquent **显式**写入 null 时绕过列默认值，直接触发完整性约束异常：

```
SQLSTATE[23000]: Integrity constraint violation: 1048
Column 'upstream_protocol' cannot be null
→ 未验证直达用户，变成 50001 服务器内部错误（500）
```

> 原理：`insert into t (col) values (null)` 显式出现的 null 不走列默认值；只有 SQL 中**省略**该列时 default 才生效。前端表单「未选择/留空」的合法场景（如跟随供应商、暂无标签）都会以空字符串提交，必然命中。

**解决方案**：

1. **Controller 层验证（首选）**：使用 `$request->validate([...])`，失败自动抛 `ValidationException`，框架统一转为 422 + 字段级错误。
2. **Service 层兜底验证**：同一 Service 方法被控制器、任务、钩子等多处调用时，Service 层必须自带验证，`trim((string)($data[$field] ?? '')) === ''` 即判缺失。
3. **空值规范化**：验证通过后、入库前，对「合法的空值」做规范化，避免 NOT NULL 列被写 null——无 default 字符串列回落 `''`；有 default（枚举类）/数值列空值时 `unset` 让 create 走默认值、update 保留原值。

> 局部更新语义：`update` 接口若支持 PATCH 式局部更新，只校验请求中出现的必填字段；字段出现时只看请求值（空=缺失），不得回落取库中旧值放行。

***

## 5. 数据库迁移常见错误

| 问题                                       | 原因                             | 解决                                                  |
| ---------------------------------------- | ------------------------------ | --------------------------------------------------- |
| `General error: 1 near "MODIFY"`         | SQLite 不支持 MODIFY COLUMN       | 用驱动判断跳过，或用 `change()`                               |
| `General error: 1 no such table`         | 测试环境缺少系统表迁移                    | 添加 `2026_05_28_000000_create_system_core_tables` 补建 |
| `General error: 1 near "SHOW"`           | 原生 `SHOW COLUMNS` 在 SQLite 不支持 | 改用 `Schema::hasColumn()`                            |
| `Base table or view already exists`      | 迁移前未检查表是否存在                    | 加 `Schema::hasTable()` 判断                           |
| `Unknown column 'xxx' in 'where clause'` | 迁移未在 MySQL 执行，代码已引用新字段         | 先 `php artisan migrate` 再访问                         |

***

## 6. 卸载后数据库表残留（Windows 回滚不执行）

**现象**：应用卸载后数据库表和旧数据残留，重装时 `Schema::hasTable()` 发现表已存在而跳过，旧数据原封不动保留。

**根因**：卸载流程的 `rollbackMigrations()` 使用 `Artisan::call('migrate:rollback')`，依赖 `migrations` 表记录与路径解析，在 Windows 等环境下可能因路径分隔符、大小写问题导致 `down()` 未执行。

**解决方案**：在 `uninstall()` 中增加迁移回滚兜底，直接 `require` 迁移文件并调用 `down()`，同时删除 `migrations` 表中的对应记录（系统后续再调 `migrate:rollback` 时因记录不存在而跳过，不冲突）。`down()` 必须使用 `Schema::dropIfExists()` 等幂等方法，保证重复调用不报错。

***

## 7. 迁移兜底机制（Windows 路径分隔符导致迁移未执行）

**现象**：安装应用后部分表/字段缺失。

**根因**：系统安装流程自动执行 `Migrations/` 目录下的迁移文件，但在某些环境（如 Windows 路径分隔符问题）下迁移可能未正确执行。

**解决方案**：在 `Install::install()` 中增加迁移兜底逻辑（`runMigrations()`），确保表一定被创建后再执行其他初始化逻辑。

***

## 8. group\_code 与 manifest 不一致导致唯一键冲突

**现象**：升级应用时失败，报唯一键冲突 `config_items_group_code_unique`，错误形如：

```
SQLSTATE[23000]: Integrity constraint violation: 1062 Duplicate entry
'20-app_cmspro_domainmanager_dns_provider_type' for key 'config_items_group_code_unique'
```

**根因**：应用自定义代码（如 `SettingsApiController`）直接写库 `config_items` 时，使用了与 `manifest.json` `config_groups[].name` 经前缀化后不一致的 group\_code，形成两套并存；再经 `updateOrCreate(['code'=>...], ['group_id'=>...])` 把已有记录改写到自己创建的 group，长期累积成脏数据后触发唯一键冲突。

**正确做法**：应用层保存配置时，group\_code 必须用 `app_{应用id}_{group_name}` 与 manifest 完全一致；或 `updateOrCreate` 同时以 `code + group_id` 作为匹配条件；写入前先清理其他 group 下相同 code 的历史残留。

> **踩坑提醒**：早期版本 `SettingController::update()` 直接写 `'group_id' => 0`，导致配置项脱离 manifest 声明的 group，升级时可能触发唯一键冲突。应通过 `resolveConfigGroupMap()` 查询 `config_groups` 表得到正确的 `group_id`。

***

## 9. 配置设置页常见问题

| 问题                                                                  | 原因                                                           | 解决                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------ | -------------------------------------------------------------- |
| 保存后页面刷新值未变                                                          | 后端 `index()` 读取时未从 `ConfigItem` 取值，而是从 `config()` 取          | 确认 `index()` 优先查 `ConfigItem` 表                                |
| 开关保存为 `on` 字符串                                                      | 未单独收集开关字段，被 jQuery 序列化为 `on`                                 | 在 `switchFields` 中显式列出并用 `:checked` 转为 `'1'/'0'`               |
| 升级时报 `Duplicate entry ... for key 'config_items_group_code_unique'` | `update()` 写入时 group\_id 与 manifest 声明不一致，配置项被改写到非标准组        | `update()` 中通过 `resolveConfigGroupMap()` 取正确 group\_id，禁止写 `0` |
| 修改 `access_mode` 后路由不生效                                             | 未执行 `route:clear`                                            | `update()` 末尾调用 `Artisan::call('route:clear')`                 |
| AJAX 返回 419                                                         | 未配置 CSRF Token                                               | 在 `$.ajaxSetup` 注入 `X-CSRF-TOKEN: {{ csrf_token() }}`          |
| 设置页面无后台菜单入口                                                         | `manifest.json` 的 `menus` 未声明 `/admin/{app_id}/settings` 菜单项 | 在 `menus.children` 中添加设置菜单项并配 `code`                           |
| 数据库无配置记录时页面报错                                                       | 视图未对 `$configs['key']` 做空值兜底                                 | 使用 `$configs['key'] ?? '默认值'` 输出                               |

***

## 10. Blade 注释中 @verbatim 关键字导致 script 块被移除

**现象**：Layui 表格操作列按钮完全不显示，且没有任何 JS 报错。

**根因**：Blade 注释 `{{-- ... --}}` 中如果包含 `@verbatim` 字样，Blade 编译器扫描整个文件时会把它误认为是指令开始，与后续真正的 `@verbatim` / `@endverbatim` 匹配错位，导致整个 `<script type="text/html">` 块在编译时被**静默移除**。

```html
{{-- ❌ 错误：注释中包含 @verbatim 关键字, 会导致整个 script 块被移除 --}}
{{-- 操作列模板: 必须用 @verbatim 包裹 --}}
<script type="text/html" id="planBar"> @verbatim ... @endverbatim </script>
```

**解决方案**：Blade 注释中**禁止**出现 `@verbatim`、`@endverbatim`、`@section`、`@yield`、`@extends` 等任何 Blade 指令关键字。需要说明某段代码用了 `@verbatim` 时，注释中写中文「原样输出」「不解析」即可，不要写指令原文。

**排查方法**：操作列按钮不显示且无 JS 报错时，在 tinker 或临时脚本执行 `view('yourapp::Admin.xxx.index')->render()` 后 `strpos($html, 'id="yourBar"')`，返回 false 即说明模板被编译器移除。

***

## 11. 配置存储一致性：切换访问模式不生效

**现象**：后台将访问模式切换为「子域名」或「前端模式」并保存后，访问子域名/根路径仍是首页（path 模式），切换不生效。

**根因**：CmsPro 应用的配置可能同时存储在两处，而**路由注册读取的配置表**与**设置页写入的配置表**不一致：

| 存储    | 表                                     | 作用                                                                                                      |
| ----- | ------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 框架配置表 | `config_items`（code 前缀 `app_{应用id}_`） | 安装时由 manifest `config_groups` 自动创建；`ServiceProvider::getConfigValue()` 从这里读取 `access_mode` 决定**路由注册方式** |
| 应用配置表 | `app_{应用id}_settings`（应用自定义）          | 设置页读写、运行时 `overrideConfigFromDatabase()` 覆盖 `config()`                                                  |

**解决方案**：设置页保存时必须**同步写入两个表**，保持两者一致（写 `app_{应用id}_settings` 的同时，将 `config_items` 中对应 `app_{应用id}_access_mode` 一并更新）；修改访问模式后执行 `php artisan route:clear && php artisan config:clear && php artisan cache:clear`。

> 附注：`frontUrl()` 等辅助函数读取 `config('apps.{appId}.access_mode')`，该值由 `overrideConfigFromDatabase()` 从应用配置表覆盖。若两表不一致，切换模式后路由变了但链接生成仍按旧模式。自测：切换每种模式后分别验证「路由注册」（`route:list`）、「页面访问」、「链接生成」（`frontUrl()` 输出）三项。

***

## 12. domain 绑定子域名下调用应用全局 API 返回 404（catch-all 拦截）

### 现象

论坛应用以子域名模式绑定 `bbs.cmspro.com` 后，论坛页面（个人设置安全 tab）调用统一登录应用的全局 API `/api/cmspro/sso/user/bindings` 返回 404：

```json
{"code":40401,"message":"请求的资源不存在","data":null,"timestamp":1788395325}
```

同一接口在主域名 `www.cmspro.com` 下正常命中（未登录时返回 401）。其他以 path 模式运行的应用全局 API 在任何 domain 绑定子域名下均会遇到同类问题。

### 根因

1. 框架 `AppServiceProvider::registerDomainRoutesEarly()` 为 domain 绑定子域名注册了 catch-all 路由（`Route::domain($domain)->any('{any}')` → `abort(404)`），拦截子域名下所有未放行的请求。
2. 应用 Provider 的 `boot()`（应用 API 路由在此注册）被框架延迟到 `booted` 阶段执行，注册时机上**晚于** catch-all（实测路由序号：catch-all 181 vs SSO API 1428）。
3. Laravel 按注册顺序匹配路由，子域名下 `api/cmspro/sso/*` 请求先被 catch-all 命中 → 404。主域名不受影响（catch-all 只绑定子域名）。

> 排查方法：`php artisan route:list --path=api/cmspro/sso` 确认路由已注册后，用运行时脚本模拟子域名请求并对比路由集合中 catch-all 与目标路由的注册顺序，即可实锤。

### 修复方案

catch-all 的约束正则改为负向前瞻，通用放行 `api/` 前缀（`app/Providers/AppServiceProvider.php`）：

```php
Route::domain($domain)
    ->middleware(['web'])
    ->any('{any}', function () {
        abort(404);
    })
    // 放行 api/ 前缀：应用全局 API 均以 api/ 注册且不带 domain 约束，
    // catch-all 只隔离子域名下的页面类请求，API 交由路由表自然匹配。
    ->where('any', '^(?!api/).*');
```

要点：这是**通用规则**而非单应用特例——各应用全局 API 均以 `api/` 为前缀且不带 domain 约束（本就全域名可访问），未匹配的 `api/` 路径仍由框架返回 404，无新增安全暴露面；以后新增应用的 API 无需再改框架。

### 验证

- 子域名 SSO 接口 → HTTP 401（命中路由，认证中间件正常工作）
- 子域名未匹配的 `api/not-exist` → HTTP 404（兜底不变）
- 子域名页面类请求 `/admin/login` → HTTP 404（隔离不变）
- 子域名应用首页 → HTTP 200；主域接口 → HTTP 401（不受影响）
- `php artisan test --testsuite=Apps` 全量回归通过

### 通用经验

- 应用全局 API 路由必须以 `api/` 为前缀注册且不加 domain 约束，即可在所有 domain 绑定子域名下被页面同源调用（框架 catch-all 已统一放行该前缀）。
- `SESSION_DOMAIN=.cmspro.com` 使主域与子域共享 session，页面 JS 用相对路径调用即可（CSRF token 与登录态天然一致），无需跨域处理。
- 切勿为单个应用在框架 catch-all 中硬编码放行前缀，保持通用规则的扩展性。

***

## 13. 后台列表分页参数名不匹配导致每页条数设置不生效

### 现象

后台列表页（如前台用户管理 `/admin/front-user`）的分页选项选择 **100 条/页**后，表格实际只显示 **15 条**；选择其他条数（10/20/50）同样不生效。数据总量超过 15 条的列表页均会触发。

### 根因

**前后端分页参数名不一致**，逐层证据：

1. **前端**：Layui `table.render` 分页请求默认发送的参数名是 `page` 和 `limit`，切 100 条/页时实际请求为：

   ```
   GET /api/admin/front-users?page=1&limit=100
   ```

2. **后端**：框架各 Service 统一读取的却是 `per_page` 参数，取不到时回退默认值 15：

   ```php
   // FrontUserService::index()
   $perPage = $params['per_page'] ?? config('cmspro.pagination.per_page', 15);
   $users = $query->orderBy('id', 'desc')->paginate($perPage);
   ```

3. **结果**：`per_page` 永远不存在于请求中 → 后端始终按默认 15 条返回 → 无论前端选多少条/页，列表最多只显示 15 条。

> 排查方法：打开浏览器 DevTools 的 Network 面板，切换每页条数后对比「请求实际发送的参数名」与「后端 Service 读取的参数名」即可实锤，无需猜测路由/中间件/框架层问题。

### 修复方案

前端声明 `request` 配置把 Layui 的 `limitName` 改为 `per_page`，与后端全部 Service（UserService、RoleService、ContentService、AttachmentService 等 10+ 处）的统一惯例对齐，后端零改动：

```js
table.render({
    elem: '#user-table',
    url: '/api/admin/front-users',
    request: { pageName: 'page', limitName: 'per_page' },   // 对齐后端 per_page 惯例
    page: {
        layout: ['count', 'prev', 'page', 'next', 'limit'],
        groups: 5,
        limit: 20,
        limits: [10, 20, 50, 100]
    },
    // ...
});
```

共修复 10 个后台列表视图（`resources/views/admin/` 下）：前台用户、用户管理、用户组、角色、内容、内容模型、附件、操作日志、应用日志、菜单终端。

> **例外**：`database/check`（数据表查看页）后端 `DatabaseController::check()` 读取的就是 `limit`，本就正常，**不在修改范围**——统一修复前必须逐个确认后端实际读取的参数名，避免把正常的改坏。

### 验证

1. **后端验证**（临时脚本，跑完即删）：直接调用 Service 传入 `per_page => 100`，断言返回条数与分页元信息：

   ```
   UserService: total=22 本页条数=22 分页per_page=100   （修复前本页只会返回 15 条）
   ```

2. **浏览器验证**：切 100 条/页后，Network 面板确认请求变为 `?page=1&per_page=100`，分页栏显示「共 N 条」且表格渲染完整。

3. **回归测试**：`php artisan test` 全量通过（存量无关失败经 `git stash` 前后对比确认与本次改动无关）。

### 通用经验

- **新增后台列表视图必须带** `request: { pageName: 'page', limitName: 'per_page' }` 配置，这是框架级强制约定；后端新增分页接口一律读 `per_page`，不得读 `limit`。
- 前端组件默认参数名与后端 API 约定不一致时，在**前端入口处统一声明映射**，而不是让后端逐个兼容两套参数名。
- 批量修复同类问题时，先全局确认各处后端实际读取的参数名（`rg "per_page|params\['limit'\]"`），把例外页排除，防止误伤。

***

## 14. 应用升级采用解压覆盖，新版本删除的旧文件残留

### 现象

应用新版本删除了某个旧文件（如 `a.php`）或调整了目录结构，升级后检查发现旧文件仍留在 `app/Apps/{AppName}/` 目录中；若旧文件与新版类名冲突或被 autoload 命中，可能引发难以排查的异常行为。

### 根因

升级流程（`AppInstallerService::executeUpgrade()`）使用 `$zip->extractTo($appPath)` 将新版本包**直接解压覆盖**到现有应用目录。`extractTo` 的语义是：包内同名文件覆盖、新增文件写入，**不删除**包中不存在的旧文件。

| 位置 | 升级行为 |
| --- | --- |
| `app/Apps/{AppName}/` 源码目录 | 解压覆盖，新版本已删除的旧文件**残留** |
| `public/apps/{appId}/` 资源侧 | 先删旧（`removeAssetSymlink()`）再重新发布，**不残留** |

只有卸载/彻底删除（`File::deleteDirectory($appPath)`）才会清空应用目录，升级不走该路径。

### 修复方案（应用内，零框架改动）

在应用 `Install.php` 中实现 `upgrade($fromVersion, $toVersion)` 方法，维护「废弃文件清单」执行清理：

```php
public function upgrade(string $fromVersion, string $toVersion): void
{
    $appPath = __DIR__;
    $obsolete = [
        'Services/OldService.php',  // 新版本已废弃的文件
    ];
    foreach ($obsolete as $rel) {
        $path = $appPath.'/'.$rel;
        if (is_file($path)) {
            @unlink($path);
        }
    }
}
```

执行时序安全：此时新版文件已解压就位、数据库事务尚未提交，且应用处于禁用状态（运行时未加载应用代码），删除旧文件不会误删新版文件、不会遇到文件锁。

### 验证

升级完成后确认废弃文件已清理：

```bash
# 应提示文件不存在
ls app/Apps/{AppName}/Services/OldService.php
```

应用测试中可断言（测试须位于应用自身 `Tests/` 目录）：

```php
$this->assertFileDoesNotExist(app_path('Apps/{AppName}/Services/OldService.php'));
```

### 通用经验

- 应用代码结构变更（文件删除/重命名/目录调整）必须在 `Install::upgrade()` 中维护「全量废弃清单 + 版本判断」，任何升级路径都收敛到正确状态；不要依赖升级自动清理旧文件。
- 只有 `public/apps/{appId}/` 资源侧由系统先删后发；`storage/`、`public/uploads/` 等运行时数据不在覆盖范围，禁止列入废弃清单。
- 彻底干净的替代路径是「卸载后重装」（清空应用目录），但会丢失运行时数据，仅在可接受时使用。

***

## 15. 安装报错 50008：Undefined array key "title"（菜单声明缺 title / 误用 divider）

### 现象

调用 `/api/admin/apps/{appId}/local-install` 安装应用，返回：

```json
{ "code": 50008, "message": "安装失败：Undefined array key \"title\"", "data": null }
```

### 根因

- `manifest.json` 的 `user_menus`（或 `menus` / `home_menus`）中存在一项**缺少 `title` 字段**的菜单声明，典型是误用了框架不支持的分隔符类型：

```json
{ "type": "divider", "order": 5 }
```

- 框架安装流程 `AppManagerService::install()` → `registerMenus()` 会遍历 `menus`、`user_menus`、`home_menus`，对每一项调用 `createMenuRecord()`；该方法在新建 / 更新菜单记录时**无条件读取 `$data['title']`**（见 `app/Services/AppManagerService.php` 约 L593、L601）。
- 遇到无 `title` 的项即抛出 `Undefined array key "title"`，被安装流程捕获后统一包装为业务错误码 **50008「安装失败」**。
- 本质：框架菜单注册机制**不支持 `divider` 等无 title 的菜单类型**——每个声明项都会被注册为一条 `AdminMenu` 记录，`title` 为必填字段（用作菜单名称）。

### 修复方案（应用内，零框架改动）

- 删除 `manifest.json` 中所有缺少 `title` 的菜单项（如 `divider` 分隔符）。
- 确保 `menus` / `user_menus` / `home_menus` 的每一项（含 `children` 子项）都含 `title`。
- 菜单视觉分隔应通过前端样式 / 模板实现，而非在 manifest 中声明 divider。

### 验证

- 校验 manifest JSON 合法，并递归检查 `menus` / `user_menus` / `home_menus` 全部菜单项（含 children）均含 `title`，预期输出 `OK: all menu items have title`。
- 重新调用 `local-install` 安装，预期成功、不再返回 50008。

### 通用经验

- manifest 的 `menus` / `user_menus` / `home_menus` 每一项 `title` 必填；框架不支持 `divider` 类型菜单项，声明即导致安装崩溃（50008）。
- 排查 50008「Undefined array key "xxx"」类安装错误，优先核对 manifest 各声明项的必填字段完整性（先看数据），而非猜测框架逻辑。
- 菜单分隔通过前端 CSS / 模板实现，不要写入 manifest。

***

## 16. Windows 正常但 Linux 报 View not found（视图目录名大小写不一致）

### 现象

本地 Windows 开发一切正常，应用导出后在 Linux 主机安装，访问某个后台页面报服务器内部错误：

```
InvalidArgumentException
View [Admin.Settings.index] not found.
在 .../vendor/laravel/framework/src/Illuminate/View/FileViewFinder.php 第 138 行
```

特征：**只有个别页面炸，其余页面全部正常**；本地无论如何都复现不出来。

### 根因

Windows NTFS 文件系统大小写不敏感，Linux ext4 大小写敏感。视图名与磁盘实名大小写错位时，Windows 能命中、Linux 命中不了：

| 位置         | 值                                            |
| ---------- | -------------------------------------------- |
| 代码引用       | `view('inkblog::Admin.Settings.index')`（大写 `S`） |
| 磁盘实名       | `Views/Admin/settings/index.blade.php`（小写 `s`）  |

Windows 下二者等价，页面正常渲染；Linux 下 `FileViewFinder` 找不到 `Settings/` 目录，抛 `InvalidArgumentException`。

**为何第 2 章的排查方法在此不适用**：视图不走 PSR-4 自动加载，走 Laravel 的 `FileViewFinder`。所以报错是 `View [...] not found` 而非 `require(): Failed to open stream`，`app_id_to_class_name()` 与 `AppServiceProvider::registerEnabledApps()` 日志都查不出问题。这是**同根因、不同层**的两回事，第 2 章管类加载层，本章管视图层。

**离群项识别**：出问题应用的 `Views/Admin` 下有 8 个子目录，其中 7 个是 PascalCase（`About` / `Dashboard` / `Importer` / `JournalCategory` / `Nav` / `Note` / `Tag`），只有 `settings` 是小写。**同一目录下命名风格离群的那个，就是嫌疑犯**。

### 修复方案（应用内，零框架改动）

优先**改目录名对齐多数派**，而不是改代码迁就离群目录——前者零代码改动且命名恢复一致，后者会让离群项固化下来。

Windows 下纯大小写重命名必须两步，一步会被系统判定为同名而拒绝：

```powershell
Rename-Item "Views\Admin\settings" "_tmp"
Rename-Item "Views\Admin\_tmp"     "Settings"
```

彻底做法是把平铺在端目录下的 Blade 文件一并收进功能子目录，使整个 `Views/Admin` 风格统一。本例最终重构为 17 个功能子目录（`About` / `Album` / `Comment` / `Dashboard` / `Favorite` / `Importer` / `Journal` / `JournalCategory` / `Link` / `Message` / `Moment` / `Nav` / `Note` / `Settings` / `Space` / `Tag` / `Wish`），目录内 `index.blade.php`（列表页）与 `form.blade.php`（表单片段，经 `@include` 注入）分离，同步更新各控制器 `$viewName` 属性、`view()` 调用与 `@include` 路径。

> **命名风格说明（重要）**：本例是**存量应用**，重构时就地对齐了目录内多数派的 PascalCase（`Tag` / `Note` / `Settings`…），目的是「消除混用」，不是「推行命名规范」。**新应用一律用小写复数 + 连字符**（`tags/`、`notes/`、`settings/`、`journal-categories/`），见[《应用视图规范》§1.3](./应用视图规范.md) 与[《CmsPro-v5 应用开发文档》第六章「视图开发」](./CmsPro-v5-应用开发文档.md)。存量应用不强制迁移——本章的关键结论是「**同一层级禁止混用大小写风格**」，而非「必须采用哪一种风格」。

> 🔴 本地重命名不会自动同步到导出包与线上已装实例，必须**重新导出、重新安装或升级**。另需注意 Linux 下解压覆盖与 Git 对纯大小写重命名可能不生效，稳妥做法是先删旧目录再放新目录。

### 验证

本地 Windows **验不出**大小写问题（文件系统本身不敏感），必须靠大小写敏感的全量比对。下面两段脚本一次扫全应用，比逐个点页面可靠得多——视图引用散落在 `$viewName` 属性、`view()`、`@include`、`@extends` 中，人工点查必漏。

两段脚本均已实测可跑，只需改开头的 `$App` 与 `$Ns` 两个变量。

**① 视图名大小写审计**

原理：PowerShell 的 `-ccontains` 是**大小写敏感**比较，`-contains` 是**不敏感**比较，两者相减即可精确分离「大小写错位」与「完全不存在」。

```powershell
$App = "NiurenInkblog"   # 应用目录名
$Ns  = "inkblog"         # loadViewsFrom() 注册的视图命名空间

$root = "code\app\Apps\$App"; $vp = "$root\Views\"
$real = Get-ChildItem "$root\Views" -Recurse -File -Filter *.blade.php | ForEach-Object {
    (($_.FullName.Substring($vp.Length)) -replace '\\','.') -replace '\.blade\.php$',''
}
$refs = @()
Get-ChildItem $root -Recurse -File -Include *.php |
  Select-String -Pattern ($Ns + '::([A-Za-z0-9_.\-]+)') -AllMatches |
  ForEach-Object { $f = $_.Filename; $l = $_.LineNumber;
    $_.Matches | ForEach-Object { $refs += [pscustomobject]@{Name=$_.Groups[1].Value;File=$f;Line=$l} } }
"=== 引用总数: $($refs.Count) / 真实视图数: $($real.Count) ==="
"--- 大小写不匹配（Linux 必炸）---"
$refs | Where-Object { ($real -ccontains $_.Name) -eq $false -and ($real -contains $_.Name) } |
  ForEach-Object { "{0}:{1} -> {2}" -f $_.File, $_.Line, $_.Name }
"--- 完全未命中（可能是动态拼接）---"
$refs | Where-Object { ($real -contains $_.Name) -eq $false } |
  ForEach-Object { "{0}:{1} -> {2}" -f $_.File, $_.Line, $_.Name }
```

修复前本例输出，191 处引用中精确锁定唯一违规点：

```
=== 引用总数: 191 / 真实视图数: 64 ===
--- 大小写不匹配（Linux 必炸）---
SettingController.php:111  ->  Admin.Settings.index
--- 完全未命中（可能是动态拼接）---
```

**预期结果**：修复后两个分组标题下均应为空。若「完全未命中」有输出，说明存在运行时拼接的视图名，需人工核对拼接逻辑。

**② PSR-4 类名大小写审计**

同一根因的另一层，报错形式不同（`class not found` / `require(): Failed to open stream`）但同样只在 Linux 暴露。重构视图目录时顺手一并扫，避免二次踩坑：

```powershell
$App  = "NiurenInkblog"   # 应用目录名
$root = "code\app\Apps\$App"
$bad = @(); $n = 0
Get-ChildItem $root -Recurse -File -Filter *.php | Where-Object { $_.FullName -notlike "*\Views\*" } | ForEach-Object {
  $c = Get-Content $_.FullName -Raw
  if ($c -match '(?m)^\s*namespace\s+([^;]+);') {
    $ns = $Matches[1].Trim(); $cn = $null
    if ($c -match '(?m)^\s*(?:final\s+|abstract\s+)?(?:class|interface|trait|enum)\s+(\w+)') { $cn = $Matches[1] }
    if ($cn) {
      $n++
      $expect = ($ns + '\' + $cn) -replace '\\','.'
      $actual = ('App.Apps.' + $App + '.') + (($_.FullName.Substring($root.Length+1) -replace '\\','.') -replace '\.php$','')
      if ($actual -cne $expect) { $bad += ("{0}`n   声明: {1}`n   路径: {2}" -f $_.Name, $expect, $actual) }
    }
  }
}
"=== 已检查类文件: $n ==="; "--- PSR-4 大小写/路径不一致 ---"; if ($bad) { $bad } else { "(无)" }
```

**预期结果**：`(无)`。本例实测 104 个类文件全部一致。

最后跑应用测试确认重构无回归：

```powershell
cd code; php artisan test app/Apps/NiurenInkblog/Tests --colors=never
```

### 通用经验

- **视图名与磁盘路径必须逐字符大小写一致**。Windows 开发、Linux 部署的项目里，大小写错位是「本地全绿、线上 500」的经典成因，且只炸被错位的那几个页面，极易漏测。
- **改目录名对齐多数派，不要改代码迁就离群目录**：前者零代码改动且恢复一致性，后者让离群项固化。
- **Windows 下纯大小写重命名必须两步**（先改临时名再改目标名），一步会因判定同名而失败。
- **上线前用脚本做大小写敏感全量比对，别靠点页面**。判定标准是「两个分组标题下均为空」，可写进发版检查清单。
- **审计必须覆盖两层**：视图名（`FileViewFinder`）与 PSR-4 类名（自动加载）。二者根因相同、报错不同，只查一层会漏。
- 除视图与类名外，`Assets/` 静态资源路径、`Routes/*.php` 文件名、`@include` 引用的框架视图同样受大小写敏感影响，重构时一并核对。
- 排查此类「本地正常、线上报错」问题，**先看两边文件系统差异，再从报错文案反推**；`FileViewFinder.php` 报 `View [...] not found` 而视图文件确实存在时，几乎必然是大小写问题。

***

## 17. phpunit --no-configuration 跑 RefreshDatabase 测试，真实库被 migrate:fresh 清空

### 现象

为验证某应用的数据导入逻辑，新建了一个使用 `RefreshDatabase` 的功能测试，并用 `vendor/bin/phpunit --no-configuration app/Apps/{AppName}/Tests/XxxSmokeTest.php` 直接运行。测试跑完后，`.env` 指向的真实业务库（MySQL）中**所有业务数据表（系统数据、其它应用数据）全部消失**，仅少数系统表被迁移重建到一半，且事前无任何备份，数据不可逆丢失。

### 根因

1. `RefreshDatabase` 在测试启动时执行 `migrate:fresh`：**先 `DROP` 当前连接数据库的全部表，再重跑迁移**，本质是「毁库重建」。
2. 项目的清库护栏在 `code/phpunit.xml`：`<env name="DB_CONNECTION" value="sqlite"/>` + `DB_DATABASE=:memory:` + `DB_URL=`（空），把测试锁定在内存库。
3. `--no-configuration` 参数**不加载 `phpunit.xml`**，上述 `<env>` 全部失效，DB 连接回退到 `.env` 的真实 MySQL 库。
4. 于是 `migrate:fresh` 作用到真实库，`DROP` 掉全部表；因框架表与应用表迁移依赖顺序问题，重建只跑到一半中断，真实数据尽失。
5. 根本原因是操作决策错误：明知 `RefreshDatabase` 会清库，却在**未确认「当前连的是哪个库」**的情况下，用**绕过配置隔离**的方式运行。

### 修复方案（预防为主，事故本身不可逆）

1. **运行测试统一用 `php artisan test`**（必然加载 `phpunit.xml`，锁定 `sqlite :memory:`）；**严禁 `phpunit --no-configuration`** 或任何绕过 `phpunit.xml` 的运行方式。
2. 运行任何带 `RefreshDatabase` / `DatabaseMigrations` 的测试前，先只读确认当前连接库：
   ```php
   dump(config('database.default'));                                               // 期望 sqlite
   dump(config('database.connections.' . config('database.default') . '.database')); // 期望 :memory:
   ```
3. `migrate:fresh` / `db:wipe` / `migrate:reset` 等破坏性命令执行前，一律先核对目标库名，确认非真实库。
4. 制度兜底：生产/开发库账号回收 `DROP` 权限；重要库常备备份 + 开启 binlog（ROW 格式），事故后可按时间点重放恢复。
5. 已发生的清库属不可逆破坏，**只能靠 binlog 重放或备份恢复，无法用代码「修复」**。

### 验证

- 跑 `php artisan test app/Apps/{AppName}/Tests` 前后，真实库表数量与行数保持不变（测试全程只作用于 `:memory:`）。
- 在测试基类 `setUp` 或首个用例打印当前库名，确认输出为 `:memory:`。

### 通用经验

- **清库类 Trait（`RefreshDatabase`/`DatabaseMigrations`）的安全性 100% 取决于「当前连的是哪个库」**，不是「用没用 Trait」；连到真实库用它，等于亲手 `migrate:fresh` 生产库。
- **`--no-configuration` 是「拆掉护栏」的操作**：它让 `phpunit.xml` 里的 `DB_DATABASE=:memory:` 隔离失效，是最危险的测试运行方式，任何情况下都不应使用。
- **破坏性操作（清库/删表/重置/覆盖）前先「只读确认环境」**：几秒钟的库名核对，能避免不可逆的数据灾难。
- **无备份 + 破坏性命令 = 灾难**：真实库必须常备备份并开启 binlog，否则一次误操作即无法挽回。

***

## 18. 应用恢复把应用目录清空：备份夹带只读 `.git` 对象 + 恢复「先删后建」无校验

### 现象

- 在「应用管理 → 备份管理」执行**完整备份**（`POST /api/admin/apps/{appId}/backups/prepare` 三步流程）成功。
- 执行**恢复**（分步恢复 `/backups/restore-prepare` → `/restore-table` → `/restore-finish`）时：
  - 数据库数据**恢复成功**；
  - `app/Apps/{AppName}` 目录**被清空**，只剩一个残缺的 `.git`（只有 `objects`，无 `HEAD`/`config`/`refs`）；
  - 接口返回 `50024`：
    ```json
    {"code":50024,"message":"恢复完成失败：应用目录无法清空，可能被其它进程占用，请稍后重试：E:\\...\\app/Apps/CmsproOpencode"}
    ```
  - 应用代码全丢 → 框架加载该应用时整体报错，**系统级故障**，且**不可逆**（数据库已按新数据覆盖）。

### 根因

两个缺陷叠加，缺一不可：

**① 备份把 `.git/` 一起打进了包（`backupCodeFiles()`）**

备份用 `RecursiveDirectoryIterator` 全量遍历应用目录，**没有排除 `.git/`**，也没读应用自带的 `.exportignore`（而升级打包 `AppInstallerService::exportPackage()` 是读的，两者行为不一致）。

`git` 的对象文件（`.git/objects/**`）在 Windows 下带 **ReadOnly** 属性。证据：

```
ReadOnly, Archive  378703ba9537994c0ce6ef03f23946e2b74752   ← .git/objects/xx/xxxx
```

于是备份包 `code/` 下混入 87 个 `.git` 只读对象（`unzip -l` 可见 `code/.git/objects/...`）。

**② 恢复「先删后建」，且删除不处理只读属性（`restoreCodeFiles()` + `deleteDirectoryReliably()`）**

原实现第一步就是清空应用目录，走 `File::deleteDirectory()` → 内部 `@unlink()`。实测（PHP 8.3 / Windows）：

| 操作 | 结果 |
| --- | --- |
| `@unlink()` 删**只读**文件 | **返回 `false`，文件仍在** |
| 先 `chmod($f, 0666)` 再 `@unlink()` | 返回 `true`，删除成功 |
| `rename()` 移动**含只读文件**的整个目录 | **成功** |

因此实际过程是：**可写的代码文件全被删光，只读的 `.git/objects` 删不掉** → 重试 3 次仍残留 → 抛 `RuntimeException` 退出。此时应用目录已处于「**旧的删完了、新的还没写**」的空洞状态。

> 报错文案「可能被其它进程占用」是**误导性表象**——真实原因是只读属性，与 nginx/php-cgi 占用无关。排查时若只顺着文案查进程占用，会一直查不到。

### 修复方案

改动**框架级服务** `app/Services/AppBackupService.php`（属保护区，需先向用户说明并获确认）：

1. **`backupCodeFiles()`**：新增 `readExportIgnorePatterns()` + `isExcludedPath()`，硬性排除 `.git/`（无论 `.exportignore` 是否声明），并遵循 `.exportignore` 规则；拷贝后 `chmod 0644` 去掉继承来的只读位。
2. **`deleteDirectoryReliably()`**：删除前先 `clearReadOnlyRecursively()` 递归清只读位，再删除 + 重试。
3. **`restoreCodeFiles()`**：重写为「**校验 → 暂存 → 原子替换 → 失败回滚**」四步：
   - 备份代码为空/不存在 → **直接抛错，绝不动现有目录**；
   - 新代码先完整写入同级 `.restore_staging_*` 暂存目录；
   - 用 `rename` 把旧目录整体移到 `.restore_rollback_*`，再把暂存目录落位（**原子**，且 Windows 下可移动只读目录）；
   - 任一环节失败 → 把原目录 `rename` 回来，**绝不留空洞**。

### 验证

测试文件：`code/tests/Feature/Services/AppBackupService/AppBackupServiceCodeFilesTest.php`（9 个用例，22 断言）

```bash
php artisan test tests/Feature/Services/AppBackupService/AppBackupServiceCodeFilesTest.php
```

覆盖：备份排除 `.git/`、排除 `.exportignore` 声明路径、含只读文件目录可删、备份为空不删现有目录、可替换含只读残留的目录、失败不留空洞、**含只读 `.git` 的历史备份包也能安全恢复**、目录不存在可新建、恢复后无临时目录残留。

修复前 6 个用例全红（且精确复现 `应用目录无法清空` 报错）；修复后 9 个全绿。框架全量回归 `php artisan test`：**302 passed**。

### 通用经验

- **备份/导出必须排除版本库与运行时垃圾**：`.git/`、`node_modules/`、`Tests/` 等一律不进备份包，且**必须与应用打包（`exportPackage`）共用同一套排除规则**，避免两处行为不一致。
- **Windows 下「只读」是删除的隐形杀手**：`@unlink` 遇只读文件静默失败（`File::deleteDirectory` 内部就是 `@unlink`），**必须删除前先 `chmod`**。
- **破坏性文件操作一律「先写全、再原子替换」，禁止「先删后建」**：`rename` 原子切换 + 失败回滚，是避免「半途失败 = 数据永久丢失」的唯一可靠姿势。
- **销毁前先校验来源**：恢复/导入前先确认备份内容非空且结构完整，宁可不做，不可做一半。
- **报错文案不等于根因**：「被其它进程占用」这类兜底文案常是误判，务必按「先看数据、不猜」原则实测复现（本例用 5 行 PHP 即证明只读才是元凶）。

***

## 19. 升级失败 `1406 Data too long for column 'description'`：manifest 描述扩写越过 `varchar(255)`

### 现象

- 在「应用管理 → 上传应用包」执行升级，接口返回：

  ```
  升级失败：SQLSTATE[22001]: String data, right truncated:
  1406 Data too long for column 'description' at row 1
  (SQL: update `apps` set `description` = 医疗预约管理一体化应用（…256 字…）,
   `version` = 1.3.0, `manifest` = {…})
  ```

- 应用打包、上传、解压、迁移**全部成功**，报错只在最后一步出现。
- 升级后系统进入**混合状态**：磁盘代码与数据库迁移已是新版本，`apps.version` / 菜单 / 权限 / 配置组仍停留在旧版本。

### 根因

`manifest.json` 的 `description` 被扩写到 **256 个字符**，而框架系统表 `apps.description` 是 `varchar(255)`（见 `database/migrations/2026_05_28_000000_create_system_core_tables.php`），**超限 1 个字符**。

MySQL `varchar(N)` 的 N 是**字符数而非字节数**，中文一个字就算一个字符，因此「再补半句话」就足以越界，且肉眼无法察觉。

写库发生在 `AppInstallerService::executeUpgrade()` 的**事务内**：

```
事务外：解压 ZIP 覆盖应用目录 → fixExtractedPaths → 重建缓存 → 重建 asset symlink → runMigrations
事务内：backupMenusBeforeUpgrade → runInstallScript('upgrade') → updateMenus → updatePermissions
        → registerConfigGroups → $app->update([... description ...]) ← 此处抛 1406 → rollBack
```

**两阶段非原子**是混合状态的来源：事务外的解压与迁移已经落地，事务回滚只能撤销事务内的写入，于是「代码/迁移是新版，`apps` 行、菜单、权限、配置组是旧版」。

> 附带说明两个入口的差异：`AppController::upload()`（上传应用包）在应用已存在时**直接**走 `executeUpgrade()`，**没有**状态前置校验；市场升级 `AppInstallerService::upgrade()` 才会在 `status === ENABLED` 时返回 `50016 请先禁用应用再进行升级操作`。因此应用处于启用状态也能通过上传包升级，本例正是如此。

### 修复方案

改动落在**应用内**（`app/Apps/{AppName}/manifest.json`，白名单内），零框架改动：

1. 精简 `description`，删除堆砌的特性清单，只保留一句话简介 + 关键能力关键词（本例 256 → **214 字符**）；详细特性说明迁移到应用 `doc/` 目录文档。
2. 按框架列定义**全量复核** manifest 其余字段（`name`/`version`/`author`/`icon`、`menus[].name` 50、`config_groups[].title` 50、`config_items.tips` 255、`permissions[].name|code` 100），并特别核对 `config_groups` / `config_items` 的 `code`——它们由框架拼接前缀后落库：

   ```
   config_groups.code = "app_" + str_replace('.', '_', app_id) + "_" + 组名   → varchar(50)
   config_items.code  = "app_" + str_replace('.', '_', app_id) + "_" + 项名   → varchar(150)
   ```

3. 提交 manifest 修复。

**混合状态的收敛（人工动作）**：不要直接重传**旧 ZIP**——`executeUpgrade()` 会先解压覆盖应用目录，把第 1 步的本地修复冲掉，错误照旧。正确做法是用「应用管理 → 导出」基于**当前应用目录**重新生成 ZIP（`export()` 实时打包），再用新包走上传升级。

> 注意：`installFromLocal()` 对已安装应用直接返回 `50005 应用已安装，请使用升级功能`，**不存在**「本地 manifest 重同步」入口；`AppManagerService::enableConfigGroups()` 也只在配置组一个都不存在时才注册，禁用再启用**不会**补齐缺失的配置组。所以补齐缺失菜单/权限/配置组只能靠一次成功的升级。

### 验证

发布前强制自检（PowerShell，字符数口径与 MySQL 一致）：

```powershell
$m = Get-Content -Raw -Encoding UTF8 manifest.json | ConvertFrom-Json
"description = " + $m.description.Length          # 必须 <= 255，建议 <= 230
$m.menus | ForEach-Object { $_.name.Length }      # 每项必须 <= 50
```

升级成功后复核四项指标：`apps.version` 已更新、菜单数与 manifest 声明一致、权限数一致、`config_groups` 含全部声明的组。

### 通用经验

- **manifest 字段的上限就是框架系统表的列宽**，写 manifest 前先查 `create_system_core_tables` 迁移，不要凭感觉估长度。
- **超限错误只在写库瞬间暴露**，打包、上传、解压、迁移全绿也拦不住；必须在发布前用脚本按字符数自检，`description` 留 25 字符余量（≤ 230）。
- **描述类字段只写一句话简介**，特性清单、模块说明一律进应用 `doc/` 文档——`description` 越写越长是这类事故的固定前兆。
- **升级是非原子的**：事务外的解压与迁移无法回滚。任何写库失败都可能留下混合状态，修复后要主动核对 `apps` 行、菜单、权限、配置组四项，不能只看报错消失。
- **修复后必须重新导出打包**，重传旧包会覆盖本地修复；这是升级类问题最容易踩的第二次坑。
- **拼接放大的列要按拼接后长度校验**：`config_groups.code` / `config_items.code` 的实际值比 manifest 里写的长得多，`app_id` 越长余量越小。

***

## 20. `code/vendor` 被外部 `composer install` 中断清空、项目不可引导（2026-11-23 / 11-24 两次事故）

> 记录日期：2026-11-23（首次事故）；2026-11-24 复发并直接观察到肇事进程，根因已确认（见文末「第二次事故与根因确认」小节）。11-23 首次记录时根因未定位，当时的推断（测试代码递归删除 vendor）已被 11-24 的全量排查**否定**，保留原文仅为存证；两版结论冲突时以「第二次事故与根因确认」为准。

### 现象

- 在 `code` 目录执行应用全量测试 `php artisan test app/Apps/CmsproDevtool/Tests`，命令超时返回 `SIGTERM`（进程被强杀）。
- 随后所有 PHP 命令均报：
  ```
  Warning: require(E:\...\code/vendor/autoload.php): Failed to open stream: No such file or directory
  Fatal error: Uncaught Error: Failed opening required 'E:\...\code/vendor/autoload.php'
  ```
- 检查 `code/vendor/`：目录数从完整的数百个骤降到 24 个，且**按字母序被切断**——`composer`、`laravel`、`illuminate`、`guzzle`、`psr`（部分）等 a～d 开头的目录及根目录文件（`autoload.php`、`bin/` 等）全部消失，仅保留 `erusev` 及之后的目录（`nunomaduro`、`overtrue`、`phpunit`、`psr`、`symfony`、`workerman` 等）。项目无法加载框架，完全不可运行。

### 根因

**已确认的事实与证据链：**

1. `vendor` 目录修改时间为 17:35，与后台全量测试任务启动时间吻合，破坏发生在全量测试运行期间；此前单文件、分组测试均正常，`vendor` 完好。
2. 删除边界呈**严格字母序截断**（`composer`～`illuminate` 全没了，`erusev` 之后完好），这是「按目录遍历顺序递归删除、中途被中断」的典型特征。
3. 首次全量测试因超时被 `SIGTERM` 强杀；被强杀的进程若正执行递归删除，会留下「删了一半」的状态。
4. 排查应用测试内的删除调用（`grep 'delete_dir\|unlink\|rmdir'`）：`InstallerServiceTest`、`ReleaseMtimeBuildTest`、`InstallerPackageListTest` 用 `cmspro_devtool_delete_dir()`，`DevEnvApiTest` 用 `@unlink/@rmdir`，传入路径均为 `uniqid()` 临时目录或明确子路径，**未发现直接指向 `vendor` 的删除调用**。

**结论（11-23 当时版本，已被 11-24 排查修订）：**

- 可以确定的是：破坏发生在全量测试进程被强杀期间，形态是「递归删除中途中断」。
- **当时未定位到具体触发点**——曾怀疑测试对临时目录变量的处理或进程中断时的清理逻辑。**该推断已被 11-24 的全量代码排查否定**：应用测试内的删除调用均指向临时目录，与 vendor 无关；真正根因见文末「第二次事故与根因确认」。不得再引用本节推断当作根因。
- 仍然成立的高风险组合：**长流程操作 + 进程强杀 + 对 `vendor` 的批量写删**，三者叠加会造成不可逆破坏。

### 修复方案

1. **恢复依赖**：`vendor` 在 `.gitignore` 中，无法用 git 还原，只能重装：
   ```bash
   cd code
   COMPOSER_ALLOW_SUPERUSER=1 composer install --no-interaction --no-progress
   ```
   恢复成功标志：`vendor/autoload.php`、`vendor/composer/installed.json`、`vendor/laravel/framework/composer.json` 三个文件均存在。
2. **本次由用户手动执行 `composer install` 恢复**（AI 侧不干预进行中的恢复操作）。
3. **避免再次触发**：不要重跑会超时的应用全量测试命令；改为分文件/分组运行（`php artisan test <单文件>`），既能完成验证也不触发长流程。

### 验证

- 恢复后确认三个关键文件存在：
  ```bash
  ls code/vendor/autoload.php
  ls code/vendor/composer/installed.json
  ls code/vendor/laravel/framework/composer.json
  ```
- 恢复后 `php artisan test <本次改动的单文件>` 应全绿（本次功能测试 6 个用例 / 22 断言、页面渲染回归 17 个用例 / 135 断言在事故前已验证通过）。

### 2026-11-24 第二次事故与根因确认

11-24 事故复发，本次**直接观察到了肇事进程**，根因确认。

**关键证据链：**

1. **直接观察到外部 composer 进程**：11:44:06 出现 `composer install --no-interaction --prefer-dist`（PID 1917/1922，经 `/bin/sh` 即 Git Bash 启动），执行中途被强杀——vendor 被删空（`laravel/framework` 0 文件、`autoload.php` 及自动加载文件全部缺失）。
2. **代码库全量排查零命中**：对 `code` 全库（排除 vendor）grep `composer` 及全部进程调用点（`exec/shell_exec/proc_open/Process`），逐一核查业务代码、Laravel 调度（`codexproxy:keepalive`、`opencode:keepalive`、`saas:task-advance`、devtool 定时提交/备份）、`public/install.php`、saas 部署链路（zip 解压方式）、Autobot 部署脚本模板（面向 Linux 远程且手动触发）、Windows 计划任务文件、`.workbuddy/.trae/.codebuddy` 钩子配置——**code 内部不存在任何会执行 composer install 的机制**。
3. **composer 全局配置被外部写入**：`C:/Users/<用户>/AppData/Roaming/Composer/config.json` 修改时间为 11-23 18:45（首次事故时段），内容为新增腾讯云 composer 镜像——这是典型的「下载慢自动配镜像」自动化行为，非人工在本仓库操作。
4. **两次事故均与 testing 测试进程时段吻合**：11-23 18:56（首事故时段）与 11-24 09:01–11:42 均有 testing 环境（sqlite `:memory:`）测试活动；11-24 的测试进程 **09:01 即已启动，早于当天 AI 会话开始时间**，证明属外部进程。

**根因结论：**

- **直接原因**：外部进程执行的 `composer install` 被强杀中断，处于「已删旧包、未装完新包」的中间态，vendor 就此损坏。
- **触发源**：位于代码库之外的 AI 编码工具链/IDE 自动化（依赖健康检查、跑测试前自动装依赖、自动配镜像）。进程特征（`/bin/sh` 启动、`--no-interaction --prefer-dist` 参数、自动配置镜像）均符合 AI 工具行为特征。**具体是哪个工具未能指认**（Windows 未开进程审核，进程已消失无法回溯父进程），不得杜撰指认。
- 与「应用全量测试」的关系是**时段相关而非因果**：测试活动本身不删 vendor、不调 composer。

**抓现场方法（下次复现时立即执行，用于指认肇事工具）：**

```bash
wmic process where "name like '%composer%' or name like '%php%'" get processid,parentprocessid,commandline
```

拿到父进程 PID 后反查启动链；同时检查 IDE（CodeBuddy/Trae 等）PHP 插件设置中的「自动安装依赖 / 环境健康检查」类选项并关闭。

### 通用经验

- **AI 会话禁止主动执行任何会写入 `vendor` 的 composer 命令**（`composer install` / `update` / `dump-autoload` / `require` / `remove` 等）：vendor 属保护区中的最高风险区。11-24 事故中 AI 发现 `autoload.php` 缺失后自行执行 `composer dump-autoload` 与 `composer install` 试图补救，因未先确认依赖包完整性而越补越乱。**发现 vendor 异常（autoload.php 缺失、类找不到、artisan 无法启动）的唯一正确动作：停手，向用户报告现象与证据，由用户恢复。**
- **不要裸跑长流程操作直到超时被强杀**：测试优先分文件/分组运行（`php artisan test <单文件>`、`--filter`）；确需全量时给足超时并在受控环境下执行，避免 `SIGTERM` 打断（自己的或其他会话的）破坏性操作。`vendor` 损坏与全量测试是时段相关而非因果，但长流程强杀仍是高风险窗口。
- **递归删除 + 进程强杀 = 高危**：`cmspro_devtool_delete_dir()` 这类递归删除函数，一旦路径变量异常或进程在删除中途被杀，可能造成不可逆损失。删除路径必须是显式构造、可预期的临时目录，禁止拼接来自配置/外部的路径。
- **`vendor` 被破坏时，先恢复再排查**：`composer install` 是唯一可靠恢复手段（vendor 不入版本库），**由用户手动执行**；恢复前不要运行任何 PHP/测试命令。恢复成功标志：`vendor/autoload.php`、`vendor/composer/installed.json`、`vendor/laravel/framework/composer.json` 三个文件均存在。
- **环境异常先查证再动手，保护区异常只报告**：autoload 缺失只是表象（本次真实原因是外部进程删空 vendor），未确认根因前的任何"修复"都可能扩大破坏。`vendor/`、composer 全局配置等保护区出现异常时，只收集证据（文件时间戳、进程列表、日志时段），不执行修复。
- **如实标注结论边界**：11-23 首次记录时根因未定位就明确写「未定位」，11-24 拿到直接证据后修订结论并否定旧推断——两次都不杜撰。同理，「具体肇事工具未指认」也如实保留，遵守「以假装理解为耻，以诚实无知为荣」。
- **事故记录要与功能交付解耦**：功能代码本身验证通过，事故是环境层面的独立事件；汇报时分开陈述，不混为一谈。

***

## 21. 应用导出后 `.git` 目录仍在包内：`.exportignore` 写成 `.git` 少一个斜杠，规则静默失效

### 现象

- 应用导出安装包（或上传升级包）后，解压可见 `.git/` 整个版本库目录（`config`、`HEAD`、`objects/` 等全部在内）。
- `CmsproFilemanager` 首次被发现，其 `.exportignore` 第二行为 `.git`（无尾部斜杠）。
- 排查全量 103 个应用后确认同类问题共 3 例：`CmsproFilemanager`（`.git`）、`CmsproNetdisk`（`.git`，`.git` 目录含 423 个文件）、`CmsproSmtpmail`（`.git*`）。
- 三个应用分别带 45 / 423 / 47 个 `.git` 文件的版本库内容被打进包。
- **不报错、不告警、无任何提示**，`.exportignore` 文件存在且格式合法，极易被判定为「已配置」。

### 根因

`AppInstallerService::exportPackage()`（`code/app/Services/AppInstallerService.php`）的规则解析只分两种：

```php
// 目录模式（以 / 结尾）：匹配路径中任意位置的同名目录
if (str_ends_with($pattern, '/')) {
    $dirName = rtrim($pattern, '/');
    if (str_starts_with($relativePath, $dirName . '/') || str_contains($relativePath, '/' . $dirName . '/')) {
        continue 2;
    }
} else {
    // 文件模式：匹配精确文件名
    if ($relativePath === $pattern || str_ends_with($relativePath, '/' . $pattern)) {
        continue 2;
    }
}
```

写 `.git` 时走 `else` 分支，即**文件模式**，只与 `$relativePath === '.git'` 或结尾为 `/.git` 的**文件**比对。而遍历器 `RecursiveIteratorIterator::LEAVES_ONLY` 只会产出 `.git/config`、`.git/objects/xx` 这类路径，**永远不会产出 `.git` 本身**，因此匹配恒为 `false`。

实测三种写法对 `.git/config` 的匹配结果：

| 写法 | `.git/config` 被排除 | `.git/objects/ab` 被排除 |
|------|----------------------|--------------------------|
| `.git` | ❌ | ❌ |
| `.git*` | ❌ | ❌ |
| `.git/` | ✅ | ✅ |

`.git*` 同样失效：这套解析器**不支持通配符**，`*` 被当作普通字符参与精确比对。

> **为什么长期未被发现**：规则写错没有任何校验或告警；文档第十六章虽写了「必须配置 `.git/`」，但只描述「正确写法」，未强调「写错会静默失效」，也未给出失败特征。`.exportignore` 本身不在验收 F39/S31 的自动检查范围之外——检查项只确认「存在 `.git/` 字符串」，人工复述时容易写成 `.git` 而通不过语法层校验。
>
> **另一条链路当时不受影响**：`AppBackupService::isExcludedPath()` 对 `.git` 做了**硬性排除**（不依赖 `.exportignore`），所以备份包不会夹带 `.git`。问题只出在导出/升级打包这条链路——两条链路的排除强度不一致，这也是问题能潜伏这么久的间接原因。

### 修复方案

分两步：应用侧修正写法（治标），框架侧加硬性兜底（治本）。

#### 第一步：应用侧修正 `.exportignore`（白名单内）

```diff
# CmsproFilemanager/.exportignore、CmsproNetdisk/.exportignore
- .git
+ .git/

# CmsproSmtpmail/.exportignore（`.git*` 通配符同样无效，且不需要，`.gitignore` 已单独成行）
- .git*
+ .git/
```

修复后全量复查 103 个应用，`.git/` 覆盖率达到 100%。

#### 第二步：框架侧硬性排除（保护区变更，已完成）

导出/备份共用同一原则：**`.git/` 无论 `.exportignore` 是否声明、写法是否正确，一律排除**。

| 位置 | 改动 |
|------|------|
| `app/Services/AppInstallerService.php` | `export()` 打包循环改调新增的 `isExcludedFromPackage()`；该方法先硬性排除 `.git/`，再按 `.exportignore` 原语义匹配 |
| `app/Services/AppBackupService.php` | `isExcludedPath()` 的硬性排除补充嵌套层级（与上者对齐） |

硬性排除的判定（两边完全一致）：

```php
if ($relativePath === '.git'
    || str_starts_with($relativePath, '.git/')
    || str_contains($relativePath, '/.git/')) {
    return true;
}
```

第三行是关键：只判前两行时，`Sub/.git/HEAD`、`PythonAsr/.git/objects/xx` 这类**嵌套版本库**仍会漏掉——这一点由测试发现并修正。

`.exportignore` 原有匹配语义**完全不变**（目录模式 / 文件模式的判定分支保持原样），`Tests` 少写斜杠仍会失效，硬性排除只兜底 `.git/` 这一类风险最高的目录。

> **不误伤**：`.gitignore`、`.gitattributes` 是普通文件，不受影响，仍正常入包（已由测试锁定）。

<!-- ===== 加固完成标记 ===== -->

### 验证

```bash
# 1. 全量检查写法（应输出 0 个未包含 .git/ 的应用）
python -c "
import os
root = 'code/app/Apps'
bad = [d for d in os.listdir(root)
       if os.path.isfile(os.path.join(root, d, '.exportignore'))
       and '.git/' not in [l.strip() for l in open(os.path.join(root, d, '.exportignore'), encoding='utf-8')]]
print('未包含 .git/ 的应用:', bad)
"

# 2. 导出包实物验证（无输出即通过）
unzip -l <导出包>.zip | grep '\.git/'
```

**回归测试**（框架侧加固的自动化保护）：

```bash
php artisan test tests/Feature/Services/AppInstallerService/AppExportExclusionTest.php
php artisan test tests/Feature/Services/AppBackupService/AppBackupServiceCodeFilesTest.php
```

覆盖场景：`.exportignore` 写 `.git`、写 `.git*`、完全缺失、嵌套 `Sub/.git/`；以及不误伤 `.gitignore` / `.gitattributes`、不改变 `.exportignore` 原有目录/文件模式语义。

**验证有效性**（反向确认测试能捕捉回归）：临时把硬性排除改成 `if (false)` 重跑，应有 4 个用例失败；改回后全绿。

### 通用经验

- **排除目录必须带尾部 `/`**：`.git/`、`Tests/`、`venv/`、`node_modules/` 一律带斜杠；`.git`、`.git*`、`Tests` 都会退化为文件匹配而静默失效。
- **该解析器不支持通配符**：不要把 `.gitignore` 的习惯带进来。`.git*` 不是「所有 .git 开头」，只是一个字面量文件名。
- **「配置了」不等于「生效了」**：排除规则类配置必须做**实物验证**（打包后 `unzip -l | grep`），不能只靠肉眼确认文件里有没有那一行。
- **批量体检优于逐例修复**：本例先发现 1 个，全量扫描后实际 3 个。同类配置错误应当一次扫全，避免改一个漏两个。
- **同一语义的排除规则不要在两处实现**：导出与备份曾对 `.git` 用两套强度（一个靠配置、一个硬编码），是问题潜伏的间接原因。现已统一为「硬性排除 + `.exportignore` 扩展」的结构，两边判定条件逐字一致。
- **风控类规则要放到代码里，不能只写在文档里**：正确写法写进文档仍会被写错，而写错不报错。对「一旦漏掉后果严重」的路径（版本库、`.env`），一律代码兜底，文档只作说明。
- **硬性排除要覆盖嵌套层级**：只判根层 `.git/` 会漏掉 `Sub/.git/`、`PythonAsr/.git/`。本例的嵌套漏判正是被测试发现的——写完后跑一遍带嵌套场景的用例，比肉眼复查可靠。
- **测试要能反向证明自己有效**：改完代码顺手把实现临时改坏一次，确认测试确实会红，否则「全绿」可能只是用例没覆盖到。

***

## 22. 后台设置保存偶发「页面已过期，请刷新后重试」（419）：前台操作轮换了共用的会话 CSRF Token

### 现象

- 后台应用设置页（如 `POST /admin/niuren/inkblog/settings`）点「保存设置」，偶发弹出**「页面已过期，请刷新后重试」**（统一 419 响应 41901）。
- 固定模式：**刷新页面后首次保存必成功，之后只要在前台做过操作就再坏**。用户视角是「保存总是提示页面已过期，刷新一次就正常」。
- 访问日志（nginx）的铁证：**所有 419 全部紧跟在前台页面访问（`GET /`）之后**；同会话连续保存从不失败。
- 奇特对照：同一页面里走 `XSRF-TOKEN` cookie 的请求（如访问统计采集）从不 419，只有页面固化 Token 的请求失败。

### 根因

三层机制叠加，单看任何一层都「没问题」：

1. **后台与前台共用同一个会话**（`SESSION_DRIVER=redis`、`SESSION_DOMAIN=.cmspro.com` 同域共享）。会话里同时存在 `login_admin_*` 与 `login_web_*` 两个登录态。
2. **CSRF Token 存在会话里，且会被轮换**。Laravel 里 `SessionGuard::login` 会 `session()->migrate()` + `regenerateToken()`；全项目 grep 有**十余处**轮换入口：前台登录/登出（`User/ViewController`、`Api/UserAuthController`）、SSO 登录流（`CmsproSso` 多处 `login()` + `regenerate()`）、小号切换（`CmsproAltaccount`）、被禁用前台用户回收（`CheckFrontUserStatus`）、后台登录登出等。**前台任何一个登录/登出/切换动作都会让 `_token` 变新**。
3. **后台页面把 Token 固化在渲染时的 HTML 里**（`$.ajaxSetup({headers: {'X-CSRF-TOKEN': '{{ csrf_token() }}'}})`）。页面打开期间会话被前台操作轮换后，页面里的旧 Token 提交即命中 `PreventRequestForgery` 校验失败 → `HttpException(419)` → 统一响应「页面已过期」。

为什么难以复现：curl 脚本只模拟「打开后台页 → 连续保存」，不会执行用户真实的前台登录/登出链路，所以 Token 永不轮换，怎么测都是 200。**复现的关键不是接口本身，而是两条链路共享的会话状态**。

为什么 cookie 版请求不失败：每次响应都会把当前 Token 重写进 `XSRF-TOKEN` cookie，cookie 消费者拿到的永远是最新值；只有「页面渲染时固化」的消费方式会过期。

### 修复方案

**方向：不逐个排查十余处轮换入口（改不完、还会新增），让写请求对任何轮换来源免疫。** 框架已有现成的会话恢复接口 `GET /api/admin/csrf-token`（`routes/web.php` → `AuthController::csrfToken()`，为 WebOS 桌面重新登录预留，GET 不受 CSRF 校验限制，返回当前会话最新 Token）。

改动落在应用视图 JS（`app/Apps/{AppName}/Views/Admin/Settings/index.blade.php`，白名单内），零框架改动：

```javascript
var CSRF_TOKEN_URL = '{{ url("api/admin/csrf-token") }}';

/* 取最新 Token 后执行回调；取失败时沿用页面现有 Token */
function withFreshToken(next) {
    $.ajax({ url: CSRF_TOKEN_URL, type: 'GET', dataType: 'json' })
        .done(function (res) {
            if (res && res.data && res.data.token) {
                $.ajaxSetup({ headers: { 'X-CSRF-TOKEN': res.data.token } });
            }
        })
        .fail(function () { /* 静默降级 */ })
        .always(function () { next(); });
}
```

保存 / 图片上传 / AI 拉模型三类写请求统一前置刷新：

```javascript
/* 保存前刷新 CSRF Token，避免前台会话轮换导致的 419 */
withFreshToken(function () {
    postJson(SAVE_URL, 'POST', payload).done(...).fail(...);
});
```

实现要点：
- **回调式封装而非 Promise 链**（`.always(next)`）：layui 内置 jQuery 版本不一（1.x/3.x 混用风险），回调写法全版本行为一致。
- **更新的是全局 `$.ajaxSetup` 头**：一次刷新，同页所有后续写请求都受益。
- **取新 Token 失败静默降级**：沿用旧 Token 继续提交，由后续请求自行暴露错误，不新增失败分支。

### 验证

- phpunit 特性测试**无法复现 419**：`PreventRequestForgery` 的校验链里 `runningUnitTests()` 直接放行，测试环境 CSRF 形同虚设——**不要试图在 feature test 里复现 CSRF 场景**，那是死路。
- 契约测试锁结构：断言页面定义 `CSRF_TOKEN_URL` 指向 `api/admin/csrf-token`、保存提交包裹于 `withFreshToken` 内（`SettingsDependencyTest::test_设置页保存前通过会话恢复接口刷新CSRF令牌`）。
- 浏览器实测（复现即验证）：打开后台设置页 → 去前台登录或退出 → 回后台**不刷新**直接点保存 → 应保存成功（修复前必 419）。

### 通用经验

- **「后台偶发 419、刷新后首次保存正常」= 会话 Token 在页面打开期间被轮换了**，先查共享会话的前台操作，不要怀疑 nginx/路由/框架核心，也不要死磕保存接口本身。
- **前台与后台共用会话是默认架构**（`SESSION_DOMAIN` 同域）：任何前台登录态变化都会牵动后台 CSRF Token，页面固化 Token 的寿命 ≤ 用户下一次前台操作的间隔。
- **复现不了 ≠ 机制不存在**：curl 只重放后台链路时 Token 永不轮换；要用日志（419 与前台访问的时间关联）替代手工复现。
- **「页面固化 Token」是这类问题的固定形态**，cookie 型消费（`XSRF-TOKEN` 每响应重写）天然免疫——同一页面出现「有的请求失败、有的不失败」时先对比两者取 Token 的方式。
- **对轮换源的免疫优于对轮换源的穷举**：轮换入口会随业务增长（新登录方式、新切换功能），写请求前取最新 Token 一次解决所有现在和将来的轮换点。
- **框架的「会话恢复」类接口（返回最新 Token）正是为这种场景预留的**，写后台页面遇到 419 类问题先找现成接口复用，不要自造。

***

## 23. 列表搜索行设置 `overflow-x: auto` 后 Layui 下拉点击无选项、只出现滚动条

### 现象

列表页顶部搜索区改成单行 flex 后，所有 Layui 下拉点击都看不到选项面板；搜索行最右侧出现一条细滚动条，下拉箭头变成展开态，但选项不显示。

### 根因

1. 搜索行内联样式写了 `display:flex; flex-wrap:nowrap; overflow-x:auto;`。
2. CSS 规范规定：只要一轴设为 `auto` / `scroll` / `hidden`，另一轴的 `visible` 会被计算为 `auto`。因此 `overflow-x:auto` 实际让搜索行也成为纵向裁剪容器。
3. Layui 下拉面板 `.layui-form-select dl` 是 `position:absolute; top:42px; z-index:899`，高度超出约 38px 的搜索行，被祖先的裁剪区域截掉；点击后只会撑出滚动条。
4. 与 U64 的 `width:120px` 无关：120px 只控制下拉触发器宽度，不会导致选项面板不可见。

### 修复方案

- 所有列表页搜索行改为 `overflow: visible;`，保留 `display:flex; flex-wrap:nowrap; align-items:center; gap:10px;`。
- 同步更新验收清单 U65、UI 规范 5.2.4、视图规范 2.1 与 `AGENTS.md` / `.trae/rules/CMSPRO.md`：明确禁止在搜索行或其祖先设置 `overflow-x:auto` / `overflow:auto` / `overflow:hidden`。
- 自动化测试断言 11 个列表页搜索表单包含 `overflow: visible` 且不含 `overflow-x: auto`。

### 验证

- `php artisan test app/Apps/CmsproDormitory/Tests`：52 passed（1402 assertions）。
- 浏览器强制刷新后点击 `rooms` 等列表页每个搜索下拉，选项面板正常展开，右侧不再出现滚动条。

### 通用经验

- **Layui 下拉面板是绝对定位在控件内部，任何祖先的 `overflow` 非 `visible` 都可能裁剪它**；不仅仅是 `overflow:hidden`，`overflow-x:auto` 同样会隐式裁剪纵向。
- 验收「单行搜索」不能只检查不换行，必须实际点击搜索区每一个下拉确认面板展开；静态检查同时禁止 `overflow-x:auto`。
- 不要先怀疑「宽度 120px 导致选项被挤掉」，先看触发点击后容器是否出现滚动条——出现滚动条即说明是裁剪问题。

***

## 24. `layer.open` 的 `content` 传入原生 DOM 节点报 `d.parents is not a function`

### 现象

点击列表页「添加电脑」等弹层入口时弹层不出现，浏览器控制台报：

```
layui.js:1 Uncaught TypeError: d.parents is not a function
    at t.pt.vessel (layui.js:...)
    at t.pt.creat (layui.js:...)
    at v.open (layui.js:...)
    at openBindDialog (...)
```

### 根因

`layer.open({ type: 1, content: el.bindDialog })` 中 `el.bindDialog` 是原生 DOM 节点；Layui layer 在 `vessel` 阶段对内容对象调用 `d.parents(...)`（原生 DOM 没有 `.parents()`，jQuery/layui 对象才有），因此在创建弹层 DOM 结构时直接抛错。

### 修复方案

复用页面隐藏容器或页面已有 DOM 时，`content` 必须传 Layui/jQuery 对象、HTML 字符串或选择器：

```javascript
// 反例
content: el.bindDialog

// 正例
content: layui.jquery(el.bindDialog)

// 或由 layer 直接接管选择器/HTML 字符串
content: $('#bindDialog')
content: $('#bindFormTpl').html()
```

- 应用内全部 `layer.open({ type: 1, content: ... })` 统一排查：`content` 传原生节点（如 `el.xxx`、`document.getElementById(...)`）的一律包装为 `layui.jquery(el.xxx)`。
- 修复涉及多处同类弹层时（如 `Views/Admin/devices/index.blade.php` 与 `Assets/js/files.js` 的上传、编辑弹层），一并修正并加静态回归断言：禁止 `content: el.` 形式，必须匹配 `content: layui.jquery(...)`。

### 验证

- `php artisan test app/Apps/CmsproMycomputer/Tests/Feature/MycomputerAcceptanceTest.php` 通过（含弹层传参断言）。
- 浏览器强制刷新后逐个点击弹层入口，弹层正常打开且控制台无 `d.parents is not a function`。

### 通用经验

- **`layer.open` 的 `content` 不是「任何能显示的东西」都能传**：原生 DOM 节点必须包成 `layui.jquery(el)`，或者直接传 HTML 字符串 / 选择器。
- 看到控制台报 `d.parents is not a function`，优先检查 `layer.open` 的 `content` 参数类型，不要从 layui.js 压缩代码或路由层排查。
- 关闭回调 `end` 把原容器还回 `document.body` 的复用弹层，每次重新打开仍必须用 `layui.jquery(el)` 包装。

***

## 25. 弹层内 Layui 下拉框选项被 `.layui-layer-content` 裁剪、看不到面板

### 现象

弹层（如「添加电脑」）内的目标系统下拉框可以点开，但选项列表不显示或只显示一部分，被弹层容器下沿遮挡；弹层内容本身没有下拉选项。

### 根因

1. `layer.open` 的弹层内容区 `.layui-layer-page .layui-layer-content { overflow: auto; }` 是裁剪容器。
2. Layui select 默认把 `.layui-form-select` 的下拉面板以 `position: absolute` 渲染在控件内部，选项列表天然超出约 40px 高的控件区域；超出弹层边界的部分被 `overflow: auto` 截掉。

### 修复方案

给弹层内需要完整显示选项的 Layui `<select>` 加 Layui 原生属性 `lay-append-to="body"`：

```html
<select id="bindPlatform" name="platform" lay-filter="bindPlatform" lay-append-to="body" aria-label="选择目标系统">
    <option value="windows">Windows</option>
    <option value="linux">Linux</option>
    <option value="macos">macOS</option>
</select>
```

- Layui 检测到该属性后把下拉面板挂载到 `document.body`，按控件位置定位，面板显示在弹层之外，不再被 `.layui-layer-content` 裁剪；选择后值仍写入原 select 并参与 `form.render` / 表单提交。
- `form.render('select')`、`form.render('select', filter)` 照常调用，无需额外 JS。
- **不要**给弹层内容区强设 `overflow: visible` 作为长期方案：弹层正文较高时（如生成绑定码后的命令列表）会失去内部滚动，小屏下弹层底部无法访问；且只解决当前弹层，其他弹层仍会复现。
- 排查同页其他弹层内 select，一并补 `lay-append-to="body"`。

### 验证

- `php artisan test app/Apps/CmsproMycomputer/Tests/Feature/MycomputerAcceptanceTest.php` 通过（含 `lay-append-to="body"` 断言）。
- 浏览器强制刷新后打开弹层，点击「目标系统」下拉框：选项面板完整显示在弹层边界之外，不被遮挡；选择平台后生成绑定码 / 提交表单，读取到的平台值正确。

### 通用经验

- **Layui 下拉面板在弹层内被裁剪，不是宽度或 z-index 问题，而是祖先 `.layui-layer-content` 的 `overflow: auto` 裁剪**；先确认面板 DOM 在不在、选项是否已渲染，再定位裁剪容器。
- 弹层内下拉统一使用 `lay-append-to="body"` 把面板挂到 body，是比修改弹层 overflow 更稳妥的原生方案。
- 验收弹层表单时必须逐个点击弹层内下拉确认面板完整可见（U67），不能只看静态 HTML；同时检查 `layer.open` 的 `content` 类型（U66）与弹层内 select 属性。

***

## 追加模板

新问题追加时复制本节，填写即可：

```
## N. <问题名>

### 现象
<用户可见的现象，含 URL / 状态码 / 请求方法>

### 根因
<逐层定位，含证据；遵守「先看数据，不猜」原则>

### 修复方案
<应用内代码改动，说明改动位置与理由>

### 验证
<测试命令 + 用例名 + 预期结果>

### 通用经验
<提炼出的可复用规则>
```

