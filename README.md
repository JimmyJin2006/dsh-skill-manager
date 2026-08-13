# dsh-skill-manager

在 DSH Web GUI 的设置 → 插件 分区新增 **「技能」标签页**，浏览本机已安装的全部技能（名称、描述、调用类型、来源与路径），支持搜索。

## 功能

- **设置 → 插件 → 技能**：只读列出会话目录可加载的全部技能，扫描自用户技能根（`$DSH_HOME/skills`、`~/.agents/skills`）。
- 每张卡片显示：技能名、调用类型徽标（模型 + 用户 / 仅用户 / 仅模型）、描述；展开可见来源根与文件路径。
- 搜索框按名称/描述过滤。
- 只读插件：不修改任何技能文件。

## 安装

```bash
dsh plugin --profile web add dsh-skill-manager
```

或从本地源码安装：

```bash
dsh plugin --profile web add /absolute/path/to/dsh-skill-manager
```

安装后重启 web profile（`dsh web`），在 设置 → 插件 中即可看到「技能」标签页。

## 结构

- `lib/index.js` — host 半：扫描技能根、解析 SKILL.md frontmatter，提供同源 API `GET /api/skill-manager/list`。
- `lib/client.js` — 浏览器半：注册 `settings.plugins.tab` 槽位的「技能」标签页。
- `cordis.patch.yml` — bundle patch，插入 `ui-skill-manager` 行。

## 许可

MIT
