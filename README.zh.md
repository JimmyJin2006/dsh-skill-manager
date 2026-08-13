# dsh-skill-manager

DSH（DeepSeek Harness）Web GUI 的**技能管理器**：直接在设置里浏览全部已安装技能——默认在侧边栏的**「技能」**一级入口，一键可移入插件分区。

## 功能

- **设置 → 技能**（一级入口，默认）：只读列出会话目录可加载的全部技能，扫描自用户技能根（`$DSH_HOME/skills`、`~/.agents/skills`）。
- 每张卡片显示：技能名、调用类型徽标（**模型 + 用户** / **仅用户** / **仅模型**）、描述；展开可见来源根与文件路径。
- 搜索框按名称/描述过滤。
- **一键移动入口**：「移到插件分区」让技能入口从左侧导航消失、改到 设置 → 插件 内的「技能」标签页；「移回左侧导航」反向移动。选择持久化在 `localStorage`——**同一时刻只存在一个入口**。
- 只读插件：不修改任何技能文件。

## 安装

```bash
dsh plugin --profile web add dsh-skill-manager
```

或从本地源码安装：

```bash
dsh plugin --profile web add /绝对路径/dsh-skill-manager
```

若包已作为依赖装进 profile（如已 `dsh plugin add`），只需在
`~/.dsh/profiles/web/cordis.patch.yml` 加一行 insert（配置 watcher 秒级热加载，无需重启）：

```yaml
- insert:
    - id: ui-skill-manager
      name: dsh-skill-manager
```

> **不要**同时把同一插件放在 `dsh.profile.bundles` 和 patch insert 里——会重复挂载。

## 结构

- `lib/index.js` — host 半：扫描技能根、解析 `SKILL.md` frontmatter、提供同源 API `GET /api/skill-manager/list`。
- `lib/client.js` — 浏览器半：注册 `settings.section`（侧边栏，order 12）与 `settings.plugins.tab` 两个入口，运行时通过 `ctx.slots.register` 的 disposer 在两个入口间移动。
- `cordis.patch.yml` — bundle patch，插入 `ui-skill-manager` 行。

## 许可

MIT
