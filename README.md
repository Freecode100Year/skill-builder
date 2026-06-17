# Skill Builder

> **在线体验：<https://skill-builder-ady.pages.dev/>**

把一个人编译成可加载的 skill。一个纯静态网页:填几个字段，实时生成符合 **SKILL.md** 规范的个人 skill，可直接加载进 Claude，并可同时导出结构化的 `skill.json`。

## 特性

- **零依赖、零密钥** — 单个 `index.html`，纯客户端运行，不需要后端，不需要 API key。
- **实时预览** — 左侧填表，右侧实时生成，边填边看。
- **双格式导出**
  - `SKILL.md` — frontmatter + Markdown 指令，可直接作为 Claude Agent Skill 加载。
  - `skill.json` — 结构化数据，便于程序读取或二次加工。
- **行为而非装饰** — 生成的 SKILL.md 自带「使用说明」段，把身份、性格、知识转成模型真正会执行的指令，而不是一堆没作用的字段。

## 本地预览

直接用浏览器打开 `index.html` 即可。或起一个本地服务:

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000
```

## 部署到 Cloudflare Pages

**方式一 · wrangler（一条命令）**

```bash
npx wrangler pages deploy . --project-name=skill-builder
```

**方式二 · 连接 GitHub 仓库（推送即部署）**

Cloudflare Dashboard → Workers & Pages → 创建 Pages 项目 → 连接此仓库:

- Build command: 留空
- Build output directory: `/`

之后每次 `git push` 自动部署。

## 输出格式

`SKILL.md`:

```
---
name: <skill-id>
description: <什么时候加载这个 skill>
---

# <显示名称>

## 身份 / 性格特质 / 知识领域 / 兴趣 / 人生经历 / 目标 / 技能
...

## 使用说明
（把上述内容转成行为指令）
```

`skill.json`:

```json
{
  "version": "1.0",
  "identity": { "name": "...", "id": "...", "role": "..." },
  "description": "...",
  "personality": { "traits": ["..."] },
  "knowledge": ["..."],
  "interests": ["..."],
  "experience": "...",
  "goals": ["..."],
  "skills": ["..."]
}
```

## 目录结构

```
.
├── index.html   # 全部逻辑都在这里
└── README.md
```

## License

MIT
