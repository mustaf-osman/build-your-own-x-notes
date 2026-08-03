# 🧠 从零理解 Lisp 解释器

> 作者 Peter Norvig（Google 研究总监，AI 泰斗）。90 行 Python 代码造出一个编程语言。
>
> 写完你会明白：Python、JavaScript——所有编程语言的"解释器"底层都是同一套逻辑。

---

## 一、先搞清楚：解释器到底在干什么？

### 用一句话说

**解释器就是个翻译——把你写的代码翻译成电脑能执行的动作。**

```python
你写: print("hello")
解释器做的事:
  1. 认出 print 是个内置函数
  2. 认出 "hello" 是个字符串
  3. 调用 print 函数，参数是 "hello"
  4. 屏幕上出现 hello
```

### 所有解释器都走同样的三步（REPL）

```
  ┌──────────┐     ┌──────────┐     ┌──────────┐
  │  Read    │ →  │   Eval   │ →  │  Print   │
  │  读取代码 │     │  计算含义 │     │  打印结果 │
  └──────────┘     └──────────┘     └──────────┘
        ↑                                  │
        └────────────  循环  ──────────────┘
```

**Read**：把字符串 `"(+ 1 2)"` 变成结构化数据 `['+', 1, 2]`
**Eval**：计算 `['+', 1, 2]` → `3`
**Print**：显示 `3`

你在 Python 终端里一行行敲代码，就是 REPL。

---

## 二、为什么要用 Lisp？

Lisp 长这样：

```lisp
(+ 1 2)           ; 1 + 2 = 3
(* 3 (+ 4 5))     ; 3 × (4+5) = 27
(define x 10)     ; 把 10 存到 x
(lambda (x) (* x x))  ; 定义一个平方函数
```

**特点：操作符永远在最前面。** `1 + 2` 写成 `(+ 1 2)`。

这有什么好处？**格式极度统一。** 所有东西都是 `(操作 参数1 参数2 ...)`。解释器看到 `(` 就知道"这是个要执行的表达式"，看到第一个词就知道"这是操作"，剩下的全是参数。

Python 要解析 `1 + 2 * 3` 得处理优先级（先乘除后加减），Lisp 不需要——`(+ 1 (* 2 3))` 括号已经把优先级写死了。

---

## 三、四个核心概念

### 1. 环境（Environment）——"变量的家"

```python
env = {'x': 10, 'y': 20}
```

环境就是一个字典：变量名 → 值。`(define x 10)` 就是往字典里加 `'x': 10`。后面用到 `x` 就去字典里找。

**关键：环境可以嵌套。** 函数调用时创建新环境：

```
全局环境: { square: <函数>, x: 10 }
  └── 调用 (square 5) 时创建: { n: 5 }
       n 从本地环境找，square 本地没有 → 去全局找
```

### 2. eval —— 解释器的心脏

eval 的本质是一个**巨大的 if 语句**：

```
看到数字 → 直接返回
看到变量 → 去环境里找
看到 (define ...) → 存变量
看到 (lambda ...) → 创建函数
看到 (if ...) → 判断条件
看到 (函数 参数) → 调用函数
```

**这是整个解释器最核心的函数。** JavaScript 的 V8、Python 的 CPython，都有这样一个"eval"——只是比我们这个复杂上万倍。

### 3. 闭包（Closure）——"函数记住它的故乡"

```lisp
(define x 10)
(define get-x (lambda () x))   ; get-x 是一个函数, 返回 x
(get-x)                         ; 返回 10，尽管调用时 x 不在本地环境
```

**get-x 被定义时，它"拍了一张照片"——把当时的环境记下来了。** 以后不管在哪调用，都回到这张照片里找变量。

### 4. AST（抽象语法树）——代码的结构化表示

```
源代码:  (+ 1 (* 2 3))
         ↓ 解析
AST:     ['+', 1, ['*', 2, 3]]
```

**AST 就是代码的"骨架"——去掉所有语法糖，只保留结构和含义。**

---

## 四、代码是怎么一步步执行的

以 `(+ 1 (* 2 3))` 为例：

```
步骤1: Read  → tokenize: 把字符串拆成 ['(', '+', '1', '(', '*', '2', '3', ')', ')']
步骤2: Read  → parse: 变成嵌套列表 ['+', 1, ['*', 2, 3]]
步骤3: Eval  → 看到 '+' → 先算后面的参数
步骤4: Eval  → 1 → 直接返回 1
步骤5: Eval  → ['*', 2, 3] → 看到 '*' → 算 2 和 3 → 返回 6
步骤6: Eval  → 1 + 6 = 7
步骤7: Print → 输出 7
```

---

## 五、完整代码

```python
import math, operator as op

# ═══════════════════════════════════════════
# 第一部分：环境 = 变量字典
# ═══════════════════════════════════════════

def standard_env():
    """创建全局环境：内置函数（加减乘除）+ 数学函数（sin, cos, pi）"""
    env = {}
    env.update(vars(math))  # 导入 math 模块所有函数
    env.update({
        '+': op.add, '-': op.sub, '*': op.mul, '/': op.truediv,
        '>': op.gt, '<': op.lt, '>=': op.ge, '<=': op.le, '=': op.eq,
        'abs': abs, 'max': max, 'min': min,
        'car': lambda x: x[0],
        'cdr': lambda x: x[1:],
        'list': lambda *x: list(x),
        'not': op.not_,
        'number?': lambda x: isinstance(x, (int, float)),
    })
    return env

global_env = standard_env()


# ═══════════════════════════════════════════
# 第二部分：解析器 = 把字符串变成列表
# ═══════════════════════════════════════════

def tokenize(chars):
    """把字符串拆成 token 列表。
    '(+ 1 2)' → ['(', '+', '1', '2', ')']
    原理很简单——在括号两边加空格，然后 split 就行了。
    Lisp 的括号就是天然的分隔符，不需要复杂的解析器。"""
    return chars.replace('(', ' ( ').replace(')', ' ) ').split()

def parse(program):
    """把 token 列表变成嵌套列表（AST）。
    ['(', '+', '1', '2', ')'] → ['+', 1, 2]"""
    return read_from_tokens(tokenize(program))

def read_from_tokens(tokens):
    """递归下降解析。看到 '(' 就递归，看到 ')' 就返回。"""
    if len(tokens) == 0:
        raise SyntaxError('代码不完整')
    token = tokens.pop(0)
    if token == '(':
        L = []
        while tokens[0] != ')':
            L.append(read_from_tokens(tokens))  # 递归！
        tokens.pop(0)  # 抛弃 ')'
        return L
    elif token == ')':
        raise SyntaxError('多余的 )')
    else:
        return atom(token)

def atom(token):
    """把 token 转成对应的 Python 对象。
    '42' → 42（整数）
    '3.14' → 3.14（浮点数）
    'hello' → 'hello'（字符串/变量名）"""
    try: return int(token)
    except ValueError:
        try: return float(token)
        except ValueError:
            return str(token)


# ═══════════════════════════════════════════
# 第三部分：eval = 解释器灵魂
# ═══════════════════════════════════════════

def eval(x, env=global_env):
    """计算一个表达式的值。
    如果是数字 → 直接返回
    如果是变量 → 去环境找
    如果是 (define ...) → 存变量
    如果是 (lambda ...) → 创建函数
    如果是 (if ...) → 分支判断
    如果是 (函数 参数) → 调用函数"""
    
    if isinstance(x, str):         # x 是变量名，比如 'pi'
        return env[x]              # 去环境字典里找
    
    elif not isinstance(x, list):  # x 是数字，比如 42
        return x                   # 直接返回
    
    elif x[0] == 'if':             # (if 条件 真分支 假分支)
        _, test, conseq, alt = x
        exp = conseq if eval(test, env) else alt
        return eval(exp, env)
    
    elif x[0] == 'define':         # (define 变量名 值)
        _, var, exp = x
        env[var] = eval(exp, env)  # 先算值，再存到环境
    
    elif x[0] == 'lambda':         # (lambda (参数) 函数体)
        _, params, body = x
        # 返回一个 Python 闭包——记下了参数、函数体和当前环境
        return lambda *args: eval(body, dict(env, **dict(zip(params, args))))
    
    else:                          # (函数名 参数...)
        proc = eval(x[0], env)     # 先算出函数是什么
        args = [eval(a, env) for a in x[1:]]  # 算出所有参数
        return proc(*args)         # 调用函数


# ═══════════════════════════════════════════
# 第四部分：REPL = 交互循环
# ═══════════════════════════════════════════

def repl():
    """Read-Eval-Print Loop"""
    print("Lispy — 输入代码，Ctrl+D 退出")
    while True:
        try:
            val = eval(parse(input('lispy> ')))
            if val is not None:
                print(val)
        except EOFError:
            break
        except Exception as e:
            print(f'错误: {e}')

if __name__ == '__main__':
    repl()
```

### 🏃 跑一下试试

```bash
lispy> (+ 1 2)
3

lispy> (define square (lambda (n) (* n n)))
lispy> (square 5)
25

lispy> (if (> 3 2) "yes" "no")
yes

lispy> (max 5 2 9 3)
9
```

---

## 六、最核心的一段代码

eval 里处理 `lambda` 的这一行，是整个解释器的精髓：

```python
return lambda *args: eval(body, dict(env, **dict(zip(params, args))))
```

拆开看：

| 部分 | 做什么 |
|------|--------|
| `zip(params, args)` | 把参数名和实际值配对：`[('n', 5)]` |
| `dict(env, **...)` | 创建新环境 = 旧环境 + 新绑定 |
| `eval(body, new_env)` | 在新环境里执行函数体 |
| `lambda *args: ...` | 返回一个 Python 函数，调用时才执行 |

**这就是闭包——函数记住了自己被定义时的环境。**

---

## 七、这个解释器能做什么、不能做什么

**能跑：** 算术、条件、变量、函数、递归（阶乘、斐波那契都行）

**不能跑：** 宏、尾递归优化、错误处理、类型检查。但这 90 行已经包含了所有解释器的核心概念——JavaScript V8、Python CPython，原理都是这个。

---

*— mustaf-osman · 学习笔记*
