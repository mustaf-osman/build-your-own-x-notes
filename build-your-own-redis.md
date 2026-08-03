# 💾 从零理解 Redis

> Redis 是你后端开发最常用的工具——缓存、消息队列、会话存储。写完你会明白它为什么这么快。

---

## 一、Redis 到底是什么？

### 用一句话说

**Redis 就是一个"跑在内存里的巨型字典"，通过网线接收命令、返回结果。**

```bash
$ redis-cli
> SET name mustafa       # 存：把 "mustafa" 放到 "name" 这个格子里
OK
> GET name               # 取：拿 "name" 格子里的东西
"mustafa"
> DEL name               # 删
(integer) 1
```

### 为什么比 MySQL 快 100 倍？

| | MySQL | Redis |
|------|-------|-------|
| 数据在哪 | 磁盘（慢） | **内存**（快） |
| 怎么找数据 | B+树索引 | **哈希表直接定位** |
| 一次读写 | 几毫秒 | **几微秒** |

**本质上 Redis 就是一个"网络版的 Python 字典"。** 你把 `data['name'] = 'mustafa'` 的操作从本地搬到了远程服务器上。

---

## 二、通信协议：客户端和服务器怎么说话？

Redis 用 **RESP 协议**（REdis Serialization Protocol），纯文本，人眼可读：

```
客户端 → 服务器:  *3\r\n$3\r\nSET\r\n$4\r\nname\r\n$7\r\nmustafa\r\n
服务器 → 客户端:  +OK\r\n
```

**解读 `*3\r\n$3\r\nSET\r\n$4\r\nname\r\n$7\r\nmustafa\r\n`：**

```
*3         这个命令有 3 个部分
$3         第一部分长 3 字节
SET        第一部分的内容 = "SET"
$4         第二部分长 4 字节
name       第二部分的内容 = "name"  
$7         第三部分长 7 字节
mustafa    第三部分的内容 = "mustafa"
```

**五种响应格式：**

| 格式 | 例子 | 含义 |
|------|------|------|
| `+字符串\r\n` | `+OK\r\n` | 一切正常 |
| `-错误信息\r\n` | `-ERR unknown\r\n` | 出错了 |
| `:数字\r\n` | `:1\r\n` | 返回整数 |
| `$长度\r\n内容\r\n` | `$7\r\nmustafa\r\n` | 返回字符串 |
| `*数量\r\n元素...` | 见上面的 SET | 数组/命令 |

---

## 三、核心设计

### 1. 数据存储——就是两个字典

```python
data = {}     # {"name": "mustafa", "counter": "42"}
expires = {}  # {"session": 1723456789.0}  ← 过期时间戳
```

### 2. 过期删除——"懒删除"

**Redis 不会定时去扫描哪些 key 过期了**（那样太浪费 CPU）。而是在每次 GET 的时候顺便检查：

```
GET key 的时候：
  if key 有过期时间 and 现在时间 > 过期时间:
      删掉这个 key
      返回 nil
  else:
      返回 data[key]
```

这叫做"懒删除"——只在用到的时候才检查。

### 3. 单线程为什么这么快？

Redis 是**单线程**的（所有命令排队处理）。但为什么还这么快？

| 原因 | 说明 |
|------|------|
| 纯内存读写 | 没有磁盘 IO 等待 |
| 单线程无锁 | 没有线程切换开销、没有死锁问题 |
| 高效数据结构 | 哈希表、跳表、压缩列表都经过极致优化 |

---

## 四、完整代码

```python
import socket, threading, time

data = {}       # 键 → 值
expires = {}    # 键 → 过期时间戳

def parse_resp(sock):
    """读取一个 RESP 命令，返回命令列表。
    输入: *3\r\n$3\r\nSET\r\n$4\r\nname\r\n$7\r\nmustafa\r\n
    输出: ['SET', 'name', 'mustafa']"""
    line = sock.recv(1024).decode()
    if not line: return None
    parts = line.strip().split('\r\n')
    if not parts[0].startswith('*'): return None
    
    count = int(parts[0][1:])  # *3 → 3
    cmd, idx = [], 1
    for _ in range(count):
        if parts[idx].startswith('$'):
            length = int(parts[idx][1:])  # $3 → 3
            idx += 1
            cmd.append(parts[idx])
            idx += 1
    return cmd

def handle_command(cmd):
    """执行单个命令，返回 RESP 格式的结果"""
    if not cmd: return "-ERR empty command\r\n"
    op = cmd[0].upper()
    
    if op == 'PING':
        return "+PONG\r\n"
    
    elif op == 'SET':
        key, val = cmd[1], cmd[2]
        data[key] = val
        # EX = 过期时间（秒）
        if len(cmd) > 3 and cmd[3].upper() == 'EX':
            expires[key] = time.time() + int(cmd[4])
        return "+OK\r\n"
    
    elif op == 'GET':
        key = cmd[1]
        # 懒删除：检查是否过期
        if key in expires and time.time() > expires[key]:
            del data[key], expires[key]
        if key in data:
            val = data[key]
            return f"${len(val)}\r\n{val}\r\n"
        return "$-1\r\n"  # nil
    
    elif op == 'DEL':
        key = cmd[1]
        if key in data:
            del data[key]
            expires.pop(key, None)
            return ":1\r\n"
        return ":0\r\n"
    
    else:
        return f"-ERR unknown command '{op}'\r\n"

def handle_client(sock, addr):
    """处理一个客户端连接"""
    print(f"[连接] {addr}")
    while True:
        try:
            cmd = parse_resp(sock)
            if cmd is None: break
            resp = handle_command(cmd)
            sock.sendall(resp.encode())
        except: break
    sock.close()

def main(host='127.0.0.1', port=6379):
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind((host, port))
    server.listen(5)
    print(f"Redis-lite 运行在 {host}:{port}")
    while True:
        client, addr = server.accept()
        threading.Thread(target=handle_client, args=(client, addr), daemon=True).start()

if __name__ == '__main__':
    main()
```

### 🏃 测试

```bash
# 启动
python redis-lite.py

# 用 nc 测试
echo -e "*3\r\n\$3\r\nSET\r\n\$4\r\nname\r\n\$7\r\nmustafa\r\n" | nc localhost 6379
# +OK

echo -e "*2\r\n\$3\r\nGET\r\n\$4\r\nname\r\n" | nc localhost 6379
# $7
# mustafa
```

---

*— mustaf-osman · 学习笔记*
