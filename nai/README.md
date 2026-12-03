# nai 分类预设

给 **kira_plugin_nai_studio** 用。每个子目录是一个分类，单独导入即可。

| 目录 | 条目 | 配图 | 配图体积 |
| --- | --- | --- | --- |
| `nai/角色-character/` | 2864 | 2864 | 233.8 MB |
| `nai/衣服-clothing/` | 2678 | 2677 | 231.6 MB |
| `nai/场景-scene/` | 704 | 704 | 66.4 MB |
| `nai/动作-action/` | 571 | 571 | 47.0 MB |
| `nai/物品-item/` | 62 | 62 | 5.1 MB |

目录名是「中文-英文」，英文就是插件里的分类键（`category`）。

## 导入步骤

1. NAI Studio 的预设页 → 从文件夹导入。
2. 选这个分类目录（里面有 `presets.json` 与 `previews/`）。
3. 导入后同名条目会被跳过，不会覆盖你原有的条目。

## 配图

配图在 Releases 的 `分类名.zip` 里，解压到对应目录，让 `previews/` 和 `presets.json` 并排。previews 里的文件名就是条目 id，不要改名。

来源与版权见根目录 README。
