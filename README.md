# SCMDB 中文翻译 (SCMDB_zh_cn)

> **[English README →](README_EN.md)** — English version of this document（本说明的英文版，供原作者及英文读者阅读）

[SCMDB](https://scmdb.net)（星际公民任务数据浏览器）社区中文（简体）翻译文件。

## 使用方法

在任意 SCMDB 页面 URL 后附加 `lang` 参数（只需设置一次，偏好保存在浏览器）：

LIVE：

```
https://scmdb.net?lang=https://raw.githubusercontent.com/Walkersifolia/SCMDB_zh_cn/main/lang-zh_CN-live.json
```

PTU：

```
https://scmdb.net?lang=https://raw.githubusercontent.com/Walkersifolia/SCMDB_zh_cn/main/lang-zh_CN-ptu.json
```

在 SCMDB 中选择对应的 LIVE 或 PTU 数据版本。有账号的用户也可以在 Settings 中设置翻译文件的 Raw URL，跨设备同步。

清除翻译：访问 `https://scmdb.net?lang=clear`，或从 Settings 中移除 URL。

## 当前状态

| 版本 | 总 key | 已翻译 | 缺失 | 无 loc key | 占位符回退 |
|---|---|---|---|---|---|
| 5.0.0-live.13486822（LIVE） | 7238 | 7061 | 2 | 1780 | 74 |
| 4.10.3-ptu.13093654（PTU） | 6515 | 6295 | 0 | 1753 | 69 |

说明：
- 覆盖任务、地点、船只、物品、阵营等游戏数据，以及 80 条 `scmdb_ui_*` 界面词条；同一 sidecar 还提供 164 条 `_noloc_*` 名称译文（66 个制作槽位、60 个厂商、28 个属性、8 个开火模式、2 个射程分类）。
- 两个版本均按 `tr != en` 统计已翻译条目；保留英文的条目为 LIVE 177 条、PTU 220 条。
- LIVE 缺失的 2 条（`CriminalGuild_RepUI_Name`、`UDM_LocalDelivery_desc`）为 5.0.0 新增 key，官方中文 `global.ini` 暂未提供对应文本。

5.0.0 LIVE 新增尼克斯（Nyx）星系本地快递/货运、打捞与打捞权收购等合约，以及 Hellion 手枪、Model-K2/Skarnov 步枪、Verdict 轻机枪等新武器与配件、Venture“锈红协会”护甲和维科洛特别版舰船；官方任务标题中的声望奖励标签（`<EM3>…REP</EM3>`）已按规则清除、不显示；旧版部分护航/地点保卫合约随内容轮换移除。

## 更新维护

翻译使用社区汉化 `global.ini`，结合上游 [SCMDB_LANG](https://github.com/KrovaxCode/SCMDB_LANG) 的工具、语言模板和 SCMDB 数据离线生成。

构建工具、语言模板与维护手册保存在维护者本地。翻译文件名固定，更新后继续使用原链接。

## 文件说明

- `lang-zh_CN-live.json` — LIVE 版中文翻译
- `lang-zh_CN-ptu.json` — PTU 版中文翻译
- `scmdb_ui_zh-CN.json` — SCMDB 网站 UI 与 `_noloc_*` 名称的社区中文源（`scmdb_ui_*` 80 条 + `_noloc_*` 164 条；内容已内嵌进翻译文件）

> 版本信息见文件内 `version` 字段。

游戏数据版权归 Cloud Imperium Games 所有。
