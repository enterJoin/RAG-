# RAG 模块问题总结：verify_node 文档截断问题

## 目录

- [一、问题描述](#一问题描述)
  - [1.1 代码位置](#11-代码位置)
  - [1.2 核心代码](#12-核心代码)
  - [1.3 问题本质](#13-问题本质)
- [二、问题风险分析](#二问题风险分析)
  - [2.1 潜在隐患](#21-潜在隐患)
  - [2.2 示例场景](#22-示例场景)
- [三、当前设计权衡](#三当前设计权衡)
- [四、优化方案](#四优化方案)
  - [4.1 方案一：滑动窗口采样（低成本）](#41-方案一滑动窗口采样低成本)
  - [4.2 方案二：智能摘要（效果最好）](#42-方案二智能摘要效果最好)
  - [4.3 方案三：根据问题动态截取](#43-方案三根据问题动态截取)
  - [4.4 方案四：增大截断长度（快速修复）](#44-方案四增大截断长度快速修复)
- [五、方案对比与推荐](#五方案对比与推荐)
- [六、相关知识点](#六相关知识点)
  - [6.1 关于 `chr(10)`](#61-关于-chr10)
  - [6.2 Self-RAG 验证机制](#62-self-rag-验证机制)

---

## 一、问题描述

### 1.1 代码位置
`src/agent/graph.py` 第 147-150 行

### 1.2 核心代码
```python
sources_text = "\n".join(
    f"[{i+1}] {h['title']}: {h['content'][:300]}"
    for i, h in enumerate(state["hits"])
)
```

### 1.3 问题本质
`h['content'][:300]` 是简单的字符截断，**不是智能摘要**

---

## 二、问题风险分析

### 2.1 潜在隐患
- 如果关键信息出现在文档的第 300 字符之后，会被完全丢失
- 验证节点无法看到完整依据，可能误判回答"没有依据"
- 导致 Self-RAG 的验证机制失效

### 2.2 示例场景
```text
文档内容：
...（前300字符介绍背景）...
关键结论：RAG系统需要使用混合检索策略

截断结果：只保留背景，丢失关键结论
```

---

## 三、当前设计权衡

| 因素 | 当前方案（简单截断） | 完整文档方案 |
|------|-------------------|-------------|
| Token 消耗 | 低 | 高 |
| 推理速度 | 快 | 慢 |
| 实现复杂度 | 简单 | 复杂 |
| 上下文限制 | 安全 | 可能超限 |

---

## 四、优化方案

### 4.1 方案一：滑动窗口采样（低成本）
```python
def sample_content(content: str, max_chars: int = 300, samples: int = 3) -> str:
    """从文档的不同位置采样，确保覆盖关键信息"""
    if len(content) <= max_chars:
        return content
    
    chunk_size = max_chars // samples
    result = []
    for i in range(samples):
        start = i * (len(content) - chunk_size) // (samples - 1) if samples > 1 else 0
        result.append(content[start:start + chunk_size])
    
    return "...\n...".join(result)
```

### 4.2 方案二：智能摘要（效果最好）
```python
def extract_key_points(content: str, llm_client) -> str:
    """调用 LLM 提取关键要点"""
    prompt = f"""请提取以下文档的关键信息，用3-5个要点概括：\n{content}\n要点："""
    resp = llm_client.chat.completions.create(
        model="deepseek-chat",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.1,
        max_tokens=150,
    )
    return resp.choices[0].message.content
```

### 4.3 方案三：根据问题动态截取
```python
def smart_truncate(content: str, question: str, max_chars: int = 500) -> str:
    """根据问题关键词定位相关内容"""
    keywords = extract_keywords(question)
    for keyword in keywords:
        idx = content.lower().find(keyword.lower())
        if idx != -1:
            start = max(0, idx - 150)
            end = min(len(content), idx + max_chars - 150)
            return content[start:end]
    return content[:max_chars]
```

### 4.4 方案四：增大截断长度（快速修复）
```python
# 从 300 增加到 1000
f"[{i+1}] {h['title']}: {h['content'][:1000]}"
```

---

## 五、方案对比与推荐

| 方案 | 适用场景 | 优点 | 缺点 |
|------|---------|------|------|
| 方案一 | 需要快速处理，不想额外调用 LLM | 简单有效 | 可能仍有遗漏 |
| 方案二 | 追求准确性，愿意增加少量延迟 | 效果最好 | 增加一次 LLM 调用 |
| 方案三 | 问题明确，关键词清晰 | 针对性强 | 需要实现关键词提取 |
| 方案四 | 快速修复，Token 预算充足 | 简单粗暴 | 可能超出上下文限制 |

### 推荐建议
- **优先推荐方案二**：智能摘要能最大程度保证验证准确性
- **备选方案一**：如果对延迟敏感，滑动窗口是不错的折中方案

---

## 六、相关知识点

### 6.1 关于 `chr(10)`
- Unicode 码点 10 对应的字符，即换行符 `\n`
- 在 f-string 中使用 `chr(10)` 是更安全的写法

### 6.2 Self-RAG 验证机制
- LLM 自检回答是否有文档依据
- 判定结果：pass（完全有依据）、fail（有明显编造）、uncertain（部分依据不足）
- 验证失败时可触发问题改写和重试机制

---

**创建日期**：2026-06-14  
**分类**：RAG / LangGraph / 验证机制
