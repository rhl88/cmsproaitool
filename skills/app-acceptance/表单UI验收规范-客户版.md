# CMSPRO 应用表单界面验收规范（客户版）

> 适用范围：CMSPRO 平台全部应用（`app/Apps/{AppName}/`）的后台表单页、设置页、弹窗表单。
> 判定级别：本规范三条均为**强制项**，任一条不满足即验收不通过，须整改后复验。
> 参照实现：框架系统设置页 `resources/views/admin/setting/index.blade.php` 同时满足本规范三条，可作为目视比对基准。

---

## 一、表单名称（标签）控制在 5 个汉字以内

### 1.1 要求

- 表单标签（`.layui-form-label` 内的文字）**不得超过 5 个汉字**，建议 4 个汉字。
- 设置页中由配置项动态渲染的标签，其**配置项名称**同样受本条约束（名称会原样渲染为表单标签）。
- 含英文、数字、符号的混合标签，以页面实际渲染不换行为准。

### 1.2 原因

`.layui-form-label` 内容区固定 80px，正文 14px 字号下约容纳 5 个汉字；第 6 个汉字必然换行掉到第二行，标签被表单行遮挡、整表对齐被破坏。

### 1.3 正确示例

```html
<div class="layui-form-item">
    <label class="layui-form-label">队列任务</label>
    <div class="layui-input-block">
        <input type="checkbox" name="task_advance" lay-skin="switch" lay-text="开启|关闭">
        <div class="form-tips">开启后站点任务由后台调度自动推进，关闭则浏览器也会继续执行</div>
    </div>
</div>
```

### 1.4 错误示例

```html
<label class="layui-form-label">队列推进任务</label>  <!-- 7 个汉字，第 6 字起换行被遮挡 -->
<label class="layui-form-label">开启后订单支付成功立即创建</label>  <!-- 把描述塞进标签，严重超宽 -->
```

### 1.5 整改方法

文案精简为第一道防线（如「启用短信通知」→「短信通知」、「预约提交模板」→「提交模板」）；被精简掉的补充说明改放字段下方灰色小字描述（见第二条）或输入框 `placeholder`。`white-space: nowrap` 仅为样式兜底，不得以「已加 nowrap」为由放任超长文案。

### 1.6 自检方法

1. 逐个打开应用全部表单页 / 设置页 / 弹窗表单，目视每个标签是否单行显示、无折行；
2. 对标签文案逐条数字数（设置页核对配置项名称清单），超过 5 个汉字即记录整改。

---

## 二、字段描述使用灰色小字、在控件下方独立成行

### 2.1 要求

- 表单字段如有描述（辅助说明文字），必须显示在**表单控件下方、独立成行**；
- 样式为**灰色小字**：12px、`#999`（或使用 `layui-word-aux` 灰字类），行高 1.5，与控件间距 4px 左右；
- 禁止描述文字与开关、单选、复选等控件**同行**显示。

### 2.2 正确示例

```html
<style>
    .form-tips { font-size: 12px; color: #999; margin-top: 4px; line-height: 1.5; }
</style>

<div class="layui-form-item">
    <label class="layui-form-label">自动开通</label>
    <div class="layui-input-block">
        <input type="checkbox" name="auto_open" lay-skin="switch" lay-text="开启|关闭" checked>
        <div class="form-tips">开启后订单支付成功立即创建开通任务，关闭则需管理员手动触发</div>
    </div>
</div>
```

也可使用 Layui 灰字类，但必须加 `clear:both` 保证独立成行：

```html
<div class="layui-word-aux" style="clear:both;padding-top:4px;">开启后订单支付成功立即创建开通任务，关闭则需管理员手动触发</div>
```

### 2.3 错误示例

```html
<div class="layui-input-block">
    <input type="checkbox" name="auto_open" lay-skin="switch" lay-text="开启|关闭" checked>
    <div class="layui-form-mid layui-word-aux">开启后订单支付成功立即创建开通任务，关闭则需管理员手动触发</div>
</div>
```

**错误现象**：开关按钮显示在描述文字后面、与描述挤在同一行（描述长于一行折行后与开关错位更明显），破坏「标签—控件—描述」的纵向阅读顺序。

**错误原因**：`.layui-form-mid` 在 layui.css 中为 `float:left`，而 Layui 渲染出的开关 `.layui-form-switch` 为 `inline-block`，二者相邻时浮动与行内元素同处一行。

### 2.4 自检方法

1. 打开含描述文字的全部表单页 / 设置页，目视每处描述：位于控件正下方、独立成行、灰色小字；
2. 开关、单选、复选控件的右侧与同一行内不得出现描述文字；
3. 代码自查：搜索 `layui-form-mid`，凡紧跟在 `lay-skin="switch"` / radio / checkbox 控件之后且未加 `clear:both` 的，均为本条反例。

---

## 三、表单 Tab 与正文使用白色卡片背景

### 3.1 要求

- 表单页 / 设置页的正文必须包裹在**白色卡片容器**内：`layui-card` + `layui-card-body`，或自定义白色卡片（`background:#fff` + 圆角 + 内边距）；
- Tab（`layui-tab`）位于白色卡片**内部**；
- 禁止 `<body>` / `<form>` 直接裸露在页面灰底（whitesmoke）上、Tab 与表单项无白色卡片包裹。

### 3.2 正确示例（页面骨架）

```html
<style>
    .setting-card { background: #fff; border-radius: 6px; padding: 20px 24px 10px; }
</style>

<div class="pear-container" style="padding: 12px;">
    <div class="layui-row layui-col-space15">
        <div class="layui-col-md12">
            <div class="setting-card">
                <form class="layui-form" lay-filter="settingForm">
                    <div class="layui-tab layui-tab-brief" lay-filter="settingTab">
                        <ul class="layui-tab-title">
                            <li class="layui-this">基础设置</li>
                            <li>高级设置</li>
                        </ul>
                        <div class="layui-tab-content">
                            <div class="layui-tab-item layui-show"><!-- 表单项 --></div>
                            <div class="layui-tab-item"><!-- 表单项 --></div>
                        </div>
                    </div>
                </form>
            </div>
        </div>
    </div>
</div>
```

### 3.3 错误示例

```html
<body>
<form class="layui-form" lay-filter="settingForm">   <!-- 表单直接挂在 body 下，无白色卡片 -->
    <div class="layui-tab layui-tab-brief">…</div>    <!-- Tab 与表单项直接贴页面灰底 -->
</form>
</body>
```

**错误现象**：Tab 栏与表单正文直接落在页面灰底上，无白色卡片衬托，与系统其它页面（列表页卡片、系统设置页白卡片）视觉不一致。

### 3.4 自检方法

1. 打开应用全部表单页 / 设置页，目视：Tab 栏与表单正文整体落在白色卡片内，卡片外为页面灰底；
2. 代码自查：页面根容器 `pear-container` 内应存在 `layui-card` / `layui-card-body` 或 `background:#fff` 的卡片容器，且 `layui-tab` 位于其内部。

---

## 四、验收结论判定

| 结论 | 条件 |
| ---- | ---- |
| 通过 | 三条全部满足 |
| 不通过 | 任一条不满足，记录问题位置与现象，整改后复验 |

验收时建议同时打开框架系统设置页（后台「系统设置」菜单）作为基准页比对：其标签均 ≤5 汉字、描述为控件下方灰色小字、Tab 与正文位于白色卡片内。
