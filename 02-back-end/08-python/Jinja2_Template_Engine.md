---
title: Jinja2 模板引擎
tags: [技术, Python, 模板引擎, 后端]
updated: "2026-12-22"
---

# Jinja2 模板引擎

## 简介

Jinja2 是 Pallets 项目维护的 Python 模板引擎：把「模板文本 + 上下文数据」编译成 Python 代码再执行，输出任意文本——HTML、YAML、配置清单，以及当下最常见的 **LLM prompt**。它是 Flask 的默认模板层，也是 Ansible、dbt、SaltStack、Apache Superset、Airflow 的模板标准；PyPI 上 `Jinja2` 月下载量约 7 亿次（页面统计），当前版本 3.1.6（2025-03-05，截至 2026-12-22 仍为最新），BSD-3-Clause，唯一硬依赖是 MarkupSafe。

它解决的核心问题：**把「文本里哪些部分要变」从代码中剥离出来**，让同一份输出结构复用到多份数据上，而不是在 Python 里用 f-string 拼字符串。

对照物：与 f-string / `str.format` 相比，Jinja2 多了控制流、继承、宏与沙箱；与 Django Template 相比，它表达力更强且不绑定框架；与 Mako 相比，它不允许模板里写任意 Python 语句，换来更好的可控性与可审计性。

## 核心概念 / 机制

### 三类定界符

| 语法 | 含义 | 例子 |
|---|---|---|
| `{{ ... }}` | 输出表达式 | `{{ user.name }}` |
| `{% ... %}` | 语句：if / for / set / block / include / macro | `{% for d in docs %}` |
| `{# ... #}` | 注释，渲染时丢弃 | `{# TODO: 换模型 #}` |

### 执行模型：先编译，再渲染

```
Environment（loader / autoescape / undefined 等配置）
  → lexer → parser → AST → 生成 Python 源码 → compile → 执行
```

关键点：

- **不是字符串替换**。`{% if %}`、循环、继承在编译期变成 Python 分支与函数调用，所以表达力接近一门受限的小语言。
- **Environment 是重量级对象**，内部维护模板缓存（LRU）。每次请求新建 `Environment` 等于把编译开销重复付一遍。
- 可选 `BytecodeCache`（如 `FileSystemBytecodeCache`）把编译产物落盘，供多进程复用。

### Loader 与模板继承

| Loader | 用途 |
|---|---|
| `FileSystemLoader` | 从目录读取模板，生产环境最常用 |
| `PackageLoader` | 从已安装包内读取，库/插件分发模板时用 |
| `DictLoader` | 模板放在内存字典里，适合测试 |
| `ChoiceLoader` | 多来源按顺序回退 |

继承是 Jinja 最有价值的设计：`base.j2` 定义骨架与 `{% block content %}`，子模板 `{% extends "base.j2" %}` 只覆盖块。HTML 页面、YAML 清单、prompt 可以共用同一套骨架。

### 过滤器、测试、宏

- 过滤器 `|`：`{{ docs | length }}`、`{{ path | join(' > ') }}`、`{{ data | tojson }}`、`{{ value | default('N/A') }}`
- 测试 `is`：`{% if docs is empty %}`、`{% if x is defined %}`
- 宏 `{% macro %}`：带参的可复用片段，类似函数，但没有 Python 的副作用

`tojson` 值得单独记：往 HTML 或 prompt 里嵌 JSON 时它顺手完成转义，比手拼引号安全。

### Undefined 的三种语义

| 配置 | 未定义变量时 | 适用场景 |
|---|---|---|
| `Undefined`（默认） | 渲染为空字符串，不报错 | 几乎不该用于生产 |
| `StrictUndefined` | 抛出 `UndefinedError` | 配置类、模板类输出，推荐 |
| `DebugUndefined` | 原样保留 `{{ name }}` | 调试 |

默认行为是最常见的坑：变量名拼错，产物「看起来正常」，错误被静默带进下游。

### autoescape

`Environment(autoescape=...)` 控制是否对 `{{ }}` 的输出做 HTML 转义。Flask 只对 `.html/.htm/.xml/.xhtml` 自动开启；裸 `Environment` 默认关闭。

- 输出 HTML → **必须开**，否则用户数据里的 `<script>` 会被浏览器执行（XSS）。
- 输出 YAML / JSON / prompt → **必须关**，否则引号、尖括号被转成 `&quot;` `&lt;`，配置文件被污染。

### 沙箱

`SandboxedEnvironment` 限制属性访问与危险方法，用于「模板部分可信」的场景。但它是**降低风险，不是消除风险**：3.1.4 / 3.1.5 / 3.1.6 三个版本都属于沙箱绕过或转义相关的安全修复。结论：不要用沙箱去承接「用户可编辑模板」这类需求。

## 代码示例

### 基本用法

```python
from jinja2 import Environment, FileSystemLoader, StrictUndefined

env = Environment(
    loader=FileSystemLoader("templates"),
    autoescape=False,            # 输出 YAML / prompt：关闭 HTML 转义
    undefined=StrictUndefined,   # 变量缺失立即报错
    trim_blocks=True,            # 去掉块标签后的换行
    lstrip_blocks=True,          # 去掉块标签前的缩进
)

tpl = env.get_template("rag_answer.j2")
text = tpl.render(
    question="主机证明书需要哪些资料？",
    docs=retrieved,   # list[dict]，字段 title / section_path / content
    max_docs=5,
)
```

### RAG prompt 模板

```jinja
你是资料检索助手。仅依据下列资料回答；资料不足时回答“无法确定”。

{% for doc in docs[:max_docs] %}
[{{ loop.index }}] {{ doc.title }}{% if doc.section_path %}（{{ doc.section_path | join(' > ') }}）{% endif %}
{{ doc.content }}
{% endfor %}

问题：{{ question }}
```

模板只做「取数 + 排版」：`loop.index` 生成引用编号，`join` 拼章节路径，`if` 处理缺字段。检索、排序、截断阈值这些判断留在 Python 侧。

### LLM 的 chat_template

推理框架（vLLM、TGI、transformers）用 Jinja 模板把 `messages` 数组渲染成模型训练时的对话格式，模板存放在 `tokenizer_config.json` 的 `chat_template` 字段：

```jinja
{{- bos_token }}
{%- for message in messages %}
    {{- '<|' + message['role'] + '|>\n' + message['content'] + eos_token }}
{%- endfor %}
{%- if add_generation_prompt %}
    {{- '<|assistant|>\n' }}
{%- endif %}
```

这是 Jinja 在 AI 栈里最容易被忽视、也最容易出事的地方：模板与模型不匹配（角色标记、BOS/EOS 位置错一个字符），生成质量明显下降，而日志里看不出异常。

## 场景 / 优势 / 局限

### 适合

| 场景 | 说明 |
|---|---|
| Web 页面渲染 | Flask / FastAPI 服务端渲染的默认组合 |
| 配置与基础设施 | Ansible playbook、Salt state、K8s manifest、dbt 模型 |
| Prompt 模板 | 多轮对话、few-shot 拼接、检索片段注入 |
| 文档/报表生成 | Markdown、LaTeX、邮件正文批量产出 |

### 不适合 / 边界

- **一次性短字符串**：`f"{a}-{b}"` 更直接，引入模板属于过度设计。
- **需要内嵌任意 Python**：选 Mako。
- **前端同构或极高并发渲染**：JS 模板或前端框架更合适。
- **业务逻辑复杂**：模板不是编程语言，复杂规则应上移到 Python 并单测。

### 失败模式

| 失败模式 | 触发条件 | 症状 | 规避 |
|---|---|---|---|
| 模板注入（SSTI） | 模板文本来自用户输入 | 可构造属性链读取全局对象，进而执行系统命令 | 模板只来自代码库；用户数据只进 `render()` 上下文 |
| Undefined 静默 | 使用默认 `Undefined` | 变量拼错 → 输出空串，产物「合法但错误」 | 改用 `StrictUndefined` |
| autoescape 错配 | HTML 关闭 / YAML 开启 | XSS，或配置里出现 `&quot;` | 按输出格式显式设置 |
| 空白污染 | 默认保留换行与缩进 | 生成的 YAML 多空行、缩进层级错乱 | `trim_blocks` + `lstrip_blocks`，或 `{%- -%}` |
| 逻辑下沉 | 模板里堆 if/for/宏 | 无法单测，改一处崩三处 | 数据在 Python 侧算好，模板只做映射 |
| 重复编译 | 每次调用新建 `Environment` | 延迟抬高、CPU 空转 | 复用 Environment；必要时开字节码缓存 |
| chat_template 不匹配 | 手写对话模板 | 生成质量下降、停止符失效 | 用模型自带模板 + `apply_chat_template` |

## 实践建议

1. **默认三件套**：`StrictUndefined` + 按输出格式设 `autoescape` + `trim_blocks`/`lstrip_blocks`。
2. **模板进版本库，命名带版本**：`prompts/rag_answer.v3.j2`，与 prompt 版本管理（如 Langfuse）对齐，改动可回滚。
3. **给 prompt 模板写快照测试**：固定上下文渲染一次，结果存为 golden 文件；模板改动必须能解释 diff。
4. **不要把用户输入当模板渲染**。需要「用户可定制」时，暴露受控变量白名单，而不是模板字符串。
5. **大输出用 `generate()`**：流式产出片段，避免把上万条记录拼成一个巨大字符串再写盘。
6. **嵌入 JSON 用 `|tojson`**，不要手拼引号。
7. **记录渲染后的 prompt**（脱敏后）再送模型——排查「模型答错」时，先看它到底看到了什么。
8. **chat_template 不手写**：优先 `tokenizer.apply_chat_template()`；必须自定义时，以官方模板为基线并对比渲染结果。

## 参考资料

- 官方文档：https://jinja.palletsprojects.com/
- 源码仓库：https://github.com/pallets/jinja
- 3.1.6 变更与安全修复：https://jinja.palletsprojects.com/en/stable/changes/#version-3-1-6
- PyPI：https://pypi.org/project/Jinja2/
- Hugging Face Chat Templating：https://huggingface.co/docs/transformers/chat_templating
- Ansible 模板：https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_templating.html
- dbt 与 Jinja：https://docs.getdbt.com/docs/build/jinja-macros

*Last updated: 2026-12-22*
