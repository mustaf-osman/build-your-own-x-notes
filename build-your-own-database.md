# 🗄️ 从零理解数据库

> MySQL、PostgreSQL——所有数据库底层都围绕两个问题：怎么存不丢？怎么查得快？

---

## 一、数据库最核心的两个问题

| 问题 | 数据库的回答 |
|------|------------|
| 断电了数据还在吗？ | **持久化**——写磁盘 |
| 100 万条里怎么一秒找到？ | **索引**——B+树 |

### 朴素方案：一个 JSON 文件

```python
# 每次 set 都写整个文件
data = json.load(open('db.json'))
data['name'] = 'mustafa'
json.dump(data, open('db.json', 'w'))
```

**问题：** 100 万条记录，改一条就要把整个文件重写一遍。而且写一半断电——文件就坏了。

---

## 二、追加日志（Write-Ahead Log）——解决持久化

**不覆盖原文件，只追加新操作。**

```
database.log:
  [SET] name mustafa     ← 追加
  [SET] age 25           ← 追加  
  [DEL] name             ← 追加
```

### 好处

| 特性 | 说明 |
|------|------|
| 写入极快 | 只追加到文件末尾，不修改前面的数据 |
| 断电不丢 | 重启时从头"重放"日志，重建内存状态 |
| 可审计 | 日志就是操作历史，谁在什么时候改了什么都看得见 |

### 问题：日志无限增长

**解决：Compaction（压实）** ——定期把最新状态写到一个新文件，删掉旧日志。

```
重放前:  SET name mustafa → SET name ali → DEL name → SET name hasan
压实后:  SET name hasan（中间过程全丢掉）
```

---

## 三、B+树索引——解决"查得快"

100 万条记录，逐条扫描要 100 万次比较。B+树只要 **20 次**。

### B+树长什么样

```
              [50]
             /    \
        [20,30]    [70,80]
        /  |  \    /  |  \
      [10][25][35][60][75][90]
```

**特点：**
- 所有实际数据都在叶子节点（最下面一层）
- 叶子节点之间用指针串起来——范围查询（`WHERE age BETWEEN 20 AND 30`）极快
- 树很"矮胖"——一个节点恰好放满一个 4KB 磁盘页，减少磁盘 IO

### 为什么不用二叉树？

二叉树太高了——100 万条记录树高 20 层，意味着 20 次磁盘 IO。B+树一个节点能存几百个 key，树高只有 3-4 层。

---

## 四、事务（ACID）——"要么全做，要么全不做"

```
转账: A 扣 100 元, B 加 100 元
如果 A 扣完, B 还没来得及加, 服务器崩了——钱凭空消失！
```

**事务保证原子性：**

```python
def transfer(from_acc, to_acc, amount):
    begin()                        # 开始事务
    set(from_acc, get(from_acc) - amount)
    set(to_acc, get(to_acc) + amount)
    commit()                       # 提交——同时生效
    # 如果中间崩了，commit 不会执行，所有修改回滚
```

| ACID | 含义 | 大白话 |
|------|------|--------|
| Atomicity | 原子性 | 要么全做，要么全不做 |
| Consistency | 一致性 | 数据始终符合规则（余额不能为负） |
| Isolation | 隔离性 | 两个人同时转账互不干扰 |
| Durability | 持久性 | 提交了就丢不了 |

---

## 五、完整代码

```python
import os, struct

class LogDB:
    """基于追加日志的数据库"""
    
    def __init__(self, filename='db.log'):
        self.filename = filename
        self.data = {}
        if os.path.exists(filename):
            self._replay()  # 启动时重放日志
    
    def _replay(self):
        """从头读取日志，重建内存状态"""
        with open(self.filename, 'rb') as f:
            while True:
                op = f.read(1)          # 操作类型: 0=SET, 1=DEL
                if not op: break
                key_len = struct.unpack('>I', f.read(4))[0]
                key = f.read(key_len).decode()
                if op[0] == 1:          # DEL
                    self.data.pop(key, None)
                else:                    # SET
                    val_len = struct.unpack('>I', f.read(4))[0]
                    self.data[key] = f.read(val_len).decode()
    
    def set(self, key, value):
        """追加 SET 记录"""
        with open(self.filename, 'ab') as f:
            f.write(b'\x00')
            f.write(struct.pack('>I', len(key)))
            f.write(key.encode())
            f.write(struct.pack('>I', len(value)))
            f.write(value.encode())
        self.data[key] = value
    
    def get(self, key):
        return self.data.get(key)
    
    def delete(self, key):
        """追加 DEL 记录"""
        with open(self.filename, 'ab') as f:
            f.write(b'\x01')
            f.write(struct.pack('>I', len(key)))
            f.write(key.encode())
        self.data.pop(key, None)
```

---

*— mustaf-osman · 学习笔记*
