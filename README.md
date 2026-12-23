# make-knowledge-cards

把粘贴的文章或本地 Markdown / TXT 文件，整理成 5–8 张单知识点知识卡片的可开源 Agent Skill。纯说明文件实现，无需脚本、依赖或外部服务。

## 1. 项目解决什么问题

读长文时，人工摘录容易把整段结论囫囵吞下、重复记录同一观点，或补上原文根本没说的解释。这个 Skill 把「通读 → 筛选真正重要的知识 → 去重 → 一卡一点 → 逐条对照原文」变成可复用的流程，输出便于复习的知识卡片，同时避免编造和凑数。

## 2. 主要功能

- **输入**：用户直接粘贴的文章，或本地 `.md` / `.txt` 文件；处理前通读全文。
- **输出**：目标 5–8 张卡片，每张只讲一个知识点，固定包含：标题、核心知识、简明解释、例子或自测问题。
- **质量约束**：
  - 只提取定义、机制、因果关系、方法、约束、易混淆区别等真正重要的知识，跳过铺垫、过渡和重复表述；
  - 重复内容合并为一张卡片；
  - 所有内容必须能在原文中找到依据，不添加外部背景、自造例子、推断或原文没有的数字；
  - 卡片语言和字段标签跟随原文（中文原文出中文卡，英文原文出英文卡）；
  - 信息不足时按实际独立知识点数量输出，并简短说明；没有实质知识则不生成卡片，绝不强行凑满 5–8 张。
- **明确不支持**：网页抓取、PDF、Anki 卡片包、图形界面。遇到这类输入会简短说明并请用户改为粘贴文本或提供 `.md` / `.txt` 文件。

## 3. 安装方法

项目本身即为 Skill 源码，无需构建或安装依赖：

```text
skills/make-knowledge-cards/
├── SKILL.md              # 触发条件、处理流程与卡片规范
└── agents/openai.yaml    # 界面显示名称、简介与默认提示词
```

在 Codex 中使用，把整个 `skills/make-knowledge-cards` 目录复制到技能发现目录之一：

```bash
# 个人技能目录（$CODEX_HOME 未设置时为 ~/.codex/skills）
cp -R skills/make-knowledge-cards ~/.codex/skills/

# 或项目级技能目录（若所用 Agent 支持 .agents/skills）
cp -R skills/make-knowledge-cards .agents/skills/
```

也可不安装，直接把 `skills/make-knowledge-cards/SKILL.md` 提供给支持 Skill 的 Agent 使用。

可选：用官方 `skill-creator` 的 `quick_validate.py` 校验结构（需要 Python 与 PyYAML，仅校验时使用）：

```bash
python3 <skill-creator>/scripts/quick_validate.py skills/make-knowledge-cards
# 输出：Skill is valid!
```

## 4. 使用方法

1. 粘贴文章内容，或给出本地 `.md` / `.txt` 文件路径；
2. 用 `$make-knowledge-cards` 触发，例如：

```text
请使用 $make-knowledge-cards 把这篇文章整理成知识卡片。
```

```text
请使用 $make-knowledge-cards 把 ./notes/http-cache.md 整理成知识卡片。
```

Skill 会按「通读原文 → 提取重要知识点 → 去重 → 一卡一点 → 核对依据 → 输出」的顺序执行。若提供的是网页链接、PDF 或要求生成 Anki / 图形界面，会提示暂不支持并请用户换用受支持的输入。

## 5. 输入输出示例

**输入**（本地 Markdown 或粘贴文本）：

```markdown
# HTTP 缓存实践笔记

响应在 `Cache-Control: max-age=3600` 指定的时间内被视为新鲜，浏览器可以直接复用本地缓存，不必向服务器发请求。

缓存过期后，客户端可带上上次的 `ETag` 发起条件请求；服务端若判定资源未变化，就返回 304 Not Modified，只传响应头不传响应体。

`Cache-Control: no-cache` 允许存储副本，但每次使用前必须向服务器重新验证；真正禁止存储的是 `no-store`。
```

**输出**（原文只有 3 个独立知识点，因此按实际数量输出，不凑足 5 张）：

```markdown
### 卡片 1：用 max-age 判断缓存是否新鲜

- **核心知识**：响应在 max-age 指定的时长内被视为新鲜，可直接复用本地缓存。
- **简明解释**：`Cache-Control: max-age=3600` 表示 3600 秒内资源有效，命中缓存时无需向服务器发起请求，也就没有网络往返。
- **例子 / 自测问题**：自测：响应带 `Cache-Control: max-age=3600` 且未过期时，浏览器还需要向服务器发请求吗？

### 卡片 2：过期后用 ETag 与 304 重新验证

- **核心知识**：缓存过期后可用 ETag 发起条件请求，未变化时以 304 复用本地副本。
- **简明解释**：ETag 是资源版本标识符；服务端判定资源未变时返回 304 Not Modified，只传响应头不传响应体。
- **例子 / 自测问题**：自测：服务端返回 304 时，响应体是否包含完整资源内容？

### 卡片 3：no-cache 与 no-store 的区别

- **核心知识**：`no-cache` 允许存储但要求每次使用前重新验证，`no-store` 才禁止存储。
- **简明解释**：no-cache 约束的是「使用前必须验证」，no-store 约束的是「不允许保存副本」。
- **例子 / 自测问题**：自测：希望响应完全不被保存时，应使用哪个指令？

原文仅支持 3 个独立知识点，故未凑足 5 张卡片。
```

当原文包含足够多的独立知识点时，输出 5–8 张同样格式的卡片；若原文只有日程安排或闲聊等没有实质知识的内容，则不生成卡片并简短说明原因。

## 许可

MIT License，详见 [LICENSE](LICENSE)。
