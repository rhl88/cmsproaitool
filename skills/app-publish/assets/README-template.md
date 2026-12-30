# {应用名称} 应用文档

> 应用ID：`{app_id}` | 文档版本：{doc_version} | 应用版本：{app_version} | 依赖：PHP ≥ 8.3, CmsPro ≥ 5.0.0{，应用依赖 `依赖应用ID`}

- 官方地址：https://www.cmspro.cn/apps/{app_id}
- 本应用{一句话定位}，基于 CMSPRO 运行，请先安装 [CMSPRO](https://www.cmspro.cn/help/2)

## 1. 应用概述

{一段话说明应用解决什么问题、面向什么场景}

- **{能力分组 1}**：{该分组下的具体能力，用「/」分隔}
- **{能力分组 2}**：{同上}
- **{能力分组 3}**：{同上}

## 2. 应用截图

> 截图来源：[官方应用页 · {app_id}](https://www.cmspro.cn/apps/{app_id})（官网标注 {官网截图版本}）。每次发布与更新必须核对本节截图与官网「应用截图」是否一致，不一致时以官网为准同步更新。

![应用截图 1]({screenshot_url_1})

![应用截图 2]({screenshot_url_2})

{按官网「应用截图」顺序逐张列出，地址使用官网原始外链，不下载到仓库；官网无截图时删除本节并注明「官网暂未提供截图」，禁止编造}

## 3. 目录结构

```
{AppName}/
├── Config/                          # 默认配置值
├── Routes/                          # 路由（admin / home / user / 各 API）
├── Controllers/                     # 控制器（Admin / Home / User / HomeApi 等）
├── Models/                          # 数据模型
├── Services/                        # 业务层
├── Migrations/                      # 应用表迁移（{表前缀}_ 前缀）
├── Tests/                           # 应用功能测试
├── Views/                           # 视图（Admin / Home / User / layouts）
├── Install.php                      # 安装/卸载/升级逻辑
├── ServiceProvider.php              # 路由/视图等注册
├── manifest.json                    # 应用元数据唯一声明源
├── README.md                        # 本文件
└── doc/                             # 应用文档
```

{按实际目录增删条目，不存在的目录不得写入；每个条目后注明用途}

## 4. 应用文档

| 文档 | 说明 |
|------|------|
| [{doc_file_1}](doc/{doc_file_1}) | {该文档的内容与适用场景} |
| [{doc_file_2}](doc/{doc_file_2}) | {该文档的内容与适用场景} |