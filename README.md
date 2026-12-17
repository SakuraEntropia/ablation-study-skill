# ablation-study

**一个 Agent Skill：用「删掉」来检验叙事与世界观里每一项东西是否承重。**

---

## 是什么

给定一份作品（大纲、设定集、剧本），**逐条删掉一个组件**——人物、规则、道具、场景、机制、集数——
然后只读删后的版本，判定：

| 判定 | 意思 |
|---|---|
| **LOAD-BEARING** | 删掉就断，不能删 |
| **ORNAMENTAL** | 删掉照旧（可以留，但别当承重） |
| **DUPLICATE** | 删掉后另一条顶得上，合并 |
| **HIDDEN DEPENDENCY** | 删 A 后 B 失效，A 是地基 |

---

## 怎么用

把 `SKILL.md` 装进 Agent 的技能目录，或直接把 `SKILL.md` 与 `references/ablation_protocol.md` 一起贴上。

**一句话触发：**

> 「拿 ablation-study 过一遍这份大纲。」

---

## 文件

```
SKILL.md                              技能本体
references/ablation_protocol.md       协议细则（五种消融、打分表、常见错）
examples/relu_candidates.md           候选清单（未执行，占位）
LICENSE                               MIT
```

---

## 纪律摘要

- **在副本里删，不动正史**
- **一次一个变量**
- **先删，后读，再判**
- **不评价「好不好」，只判「还成不成立」**

---

## 它不做什么

- **不写故事**
- **不给「值不值得」下结论**
- **不替你决定删不删**
- **不碰作者的结局**

---

## MIT

见 `LICENSE`。
