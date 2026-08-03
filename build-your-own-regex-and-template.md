# 🔍 从零理解正则引擎 + 模板引擎

> 正则表达式你天天用——`grep`、`sed`、Python `re`。`.*` 怎么匹配任意字符？`a|b` 怎么实现"或"？写完你就明白。

---

## 一、正则引擎的两种实现

| 引擎 | 怎么做的 | 速度 | 限制 |
|------|---------|:--:|------|
| **NFA**（回溯） | 试一条路，不行退回来换一条 | 最坏 O(2ⁿ) | 支持反向引用 |
| **DFA**（状态机） | 把所有可能路径一次性算好 | O(n) 稳定 | 不支持反向引用 |

Python 的 `re` 是 NFA。Google RE2 是 DFA。我们写的是 NFA。

---

## 二、核心算法：回溯

`a*b` 匹配 `aaab`：

```
位置0: 尝试跳过 a* → 用 b 匹配 a → 失败！
位置0: 尝试消耗一个 a → a* 还有效
位置1: 尝试跳过 a* → 用 b 匹配 a → 失败！
位置1: 尝试消耗一个 a → a* 还有效
位置2: 尝试跳过 a* → 用 b 匹配 a → 失败！
位置2: 尝试消耗一个 a → a* 还有效
位置3: 尝试跳过 a* → 用 b 匹配 b → 成功！✅
```

**回溯 = 试 → 失败 → 退一步 → 换条路再试。** 就像走迷宫，死胡同就回头。

---

## 三、极简正则引擎（只支持 `.` 和 `*`）

```python
def match(pattern, text):
    """匹配正则表达式"""
    if not pattern:
        return not text
    
    # 下一个字符是 * 吗？
    has_star = len(pattern) > 1 and pattern[1] == '*'
    
    if has_star:
        # a* 可以匹配 0 次（跳过 a*）或 1+ 次（消耗一个字符继续）
        return match(pattern[2:], text) or \
               (text and (pattern[0] == '.' or pattern[0] == text[0]) 
                and match(pattern, text[1:]))
    else:
        # 普通字符或 .
        if not text:
            return False
        if pattern[0] != '.' and pattern[0] != text[0]:
            return False
        return match(pattern[1:], text[1:])

# 测试
print(match("a.c", "abc"))     # True
print(match("ab*c", "abbbbc")) # True
print(match("a.*b", "axyzb"))  # True
```

**`.` 的实现**：不比较字符内容，直接返回 True——它匹配任何字符。

---

## 🖨️ 从零理解模板引擎

> 就是把 `Hello {{name}}` 变成 `Hello mustafa`。Jinja2、Mustache 都是这个原理。

### 核心：正则替换

```python
import re

def render(template, **context):
    """极简模板引擎"""
    result = template
    
    # 1. 替换 {{变量}}
    for key, value in context.items():
        result = result.replace('{{' + key + '}}', str(value))
    
    # 2. 处理 {% if var %} ... {% endif %}
    def replace_if(match):
        var = match.group(1).strip()
        body = match.group(2)
        return body if context.get(var) else ''
    
    result = re.sub(
        r'\{%\s*if\s+(.*?)\s*%\}(.*?)\{%\s*endif\s*%\}',
        replace_if, result, flags=re.DOTALL
    )
    return result

# 测试
print(render("Hello {{name}}!", name="mustafa"))
# Hello mustafa!

print(render("{% if show %}可见{% endif %}", show=True))
# 可见
```

**模板引擎 = 正则替换 + 条件判断 + 循环 + 继承。** Jinja2 把这些编译成了 Python 代码——模板里的 `{{ name }}` 变成 `__output.append(name)`，执行速度快 100 倍。

---

## 四、Ken Thompson 在 1968 年做了什么

1968 年，Unix 之父 Ken Thompson 在 IBM 7094 上写了第一个正则引擎，**400 行汇编**。

他的天才想法：把正则表达式**编译成机器码**。`a*b` 被翻译成一串 IBM 7094 指令，直接执行。这跟现代 JIT（即时编译）是一模一样的思想——比 Java 的 JIT 早了 30 年。

到今天，grep 还在用这个算法的变体。

---

*— mustaf-osman · 学习笔记*
