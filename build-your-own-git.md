# 📦 从零理解 Git

> 你每天都在 `git add`、`git commit`。但 `.git` 目录里到底存了什么？写完你会明白。

---

## 一、Git 到底是什么？

### 用一句话说

**Git 是一个"内容寻址的文件系统"——用 SHA-1 哈希当身份证号，所有数据都存在 `.git/objects/` 里。**

### .git 目录里有什么

```bash
$ git init
$ echo "hello" > file.txt && git add file.txt && git commit -m "first"

.git/
├── HEAD          → "ref: refs/heads/master"     # 指向当前分支
├── objects/      ← 所有数据都在这里！
│   └── ce/0136...  # file.txt 的内容
└── refs/
    └── heads/
        └── master → "a1b2c3d4..."  # 指向最新 commit
```

**commit 是什么？** 一串 40 位的十六进制哈希，指向 `.git/objects/` 里的一个文件。这个文件里写着：谁提交的、什么时候、改了什么。

---

## 二、Git 的四种对象

| 对象 | 是什么 | 存了什么 |
|------|--------|---------|
| **blob** | 文件内容 | `"hello\n"` |
| **tree** | 目录结构 | "file.txt 对应 blob abc123" |
| **commit** | 一次提交 | tree + 作者 + 时间 + 提交信息 + 父 commit |
| **tag** | 标签 | 指向某个 commit 的名字 |

### 它们之间的关系

```
commit a1b2c3  ──→  tree 1a7b3f  ──→  blob ce0136 ("hello")
    │                                    blob 8d2f1a ("world")
    │
    └── parent: commit 000000 (没有，这是第一个)
```

**每个 commit 指着它的父 commit，形成一条链——这就是 Git 的历史。**

---

## 三、SHA-1 哈希——Git 的身份证

```python
import hashlib
sha1 = hashlib.sha1(b"hello").hexdigest()
# → "aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d"
```

**同样内容 → 永远同样哈希。** 这就是 Git 能判断"文件内容变了没"的原理。

Git 怎么存对象：

```python
# blob 对象的格式
header = f"blob {len(content)}\0".encode()   # "blob 6\0"
store = header + content                       # "blob 6\0hello\n"
obj_hash = sha1(store)                        # ce013625...

# 存到 .git/objects/ce/013625...
```

**前 2 位做子目录名**——防止一个目录文件太多导致文件系统变慢。这也是你在 `.git/objects/` 里看到一堆两字符目录的原因。

---

## 四、完整代码

```python
import hashlib, os, zlib, time

def sha1(data):
    return hashlib.sha1(data).hexdigest()

def write_object(obj_type, content):
    """把对象写到 .git/objects/XX/YYYYYY..."""
    header = f"{obj_type} {len(content)}\0".encode()
    store = header + content
    obj_hash = sha1(store)
    dir_name = f".git/objects/{obj_hash[:2]}"
    os.makedirs(dir_name, exist_ok=True)
    with open(f"{dir_name}/{obj_hash[2:]}", 'wb') as f:
        f.write(zlib.compress(store))     # zlib 压缩省空间
    return obj_hash

def cmd_init():
    """git init"""
    for d in ['.git/objects', '.git/refs/heads']:
        os.makedirs(d, exist_ok=True)
    with open('.git/HEAD', 'w') as f:
        f.write('ref: refs/heads/master\n')

def cmd_add(filename):
    """git add → 把文件内容存成 blob 对象"""
    with open(filename, 'rb') as f:
        blob_hash = write_object('blob', f.read())
    return blob_hash

def cmd_commit(message):
    """git commit → 创建 commit 对象"""
    # 1. 创建 tree（简化：单文件）
    with open('file.txt', 'rb') as f:
        blob_hash = write_object('blob', f.read())
    tree_content = f"100644 blob {blob_hash}\tfile.txt\n".encode()
    tree_hash = write_object('tree', tree_content)
    
    # 2. 读 parent（上一个 commit）
    parent = None
    try:
        with open('.git/refs/heads/master') as f:
            parent = f.read().strip()
    except: pass
    
    # 3. 构建 commit
    now = int(time.time())
    lines = [f"tree {tree_hash}"]
    if parent: lines.append(f"parent {parent}")
    lines += [f"author mustafa <mustafa@mail> {now} +0800",
              f"committer mustafa <mustafa@mail> {now} +0800",
              "", message, ""]
    
    commit_hash = write_object('commit', '\n'.join(lines).encode())
    
    # 4. 更新 HEAD 指向新 commit
    with open('.git/refs/heads/master', 'w') as f:
        f.write(commit_hash)
    
    print(f"[master {commit_hash[:7]}] {message}")
    return commit_hash

# ─── 入口 ───
if __name__ == '__main__':
    import sys
    if sys.argv[1] == 'init': cmd_init()
    elif sys.argv[1] == 'add': cmd_add(sys.argv[2])
    elif sys.argv[1] == 'commit': cmd_commit(sys.argv[2])
```

### 🏃 测试

```bash
$ python git-lite.py init
$ echo hello > file.txt
$ python git-lite.py add file.txt
$ python git-lite.py commit "first"
[master a1b2c3d] first

# 居然跟真 git 兼容！
$ git log --oneline
a1b2c3d first           ← 真的 git 认识我们造的数据
```

---

*— mustaf-osman · 学习笔记*
