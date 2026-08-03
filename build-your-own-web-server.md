# 🔧 从零理解 Web 服务器

> 写完你会明白：浏览器输入网址后到底发生了什么。以及你每天都在写的 FastAPI/uvicorn 底层在干什么。

---

## 一、先搞清楚：Web 服务器到底是什么？

### 用一句话说

**Web 服务器就是一台"永远不挂电话的接线员"。** 它坐在那里等，有人来问（发 HTTP 请求），它回答（返 HTTP 响应），然后继续等下一个人。

### 用打电话来类比

```
你打电话给 10086（Web 服务器）:
  1. 你拨号 10086                   →  你的浏览器输入 http://xxx.com
  2. 电话接通                        →  TCP 连接建立
  3. 你说"帮我查话费"                 →  浏览器发 GET /balance HTTP/1.1
  4. 客服说"您的余额是 50 元"         →  服务器返回 200 OK + 数据
  5. 挂电话                         →  TCP 连接断开
```

**每一轮"请求→响应"就是一个完整的通话。**

---

## 二、四个核心概念

### 1. TCP 连接——"电话线"

TCP 是一种**可靠传输协议**。什么叫可靠？你发的数据，对方一定能收到，而且顺序不乱。

就像打电话——你说的话对方按顺序听到，不会漏字、不会乱序。微信语音用的是 UDP（不可靠），所以有时候会卡、会掉字——但直播能接受，网页不能。

### 2. Socket——"电话机"

Socket 是操作系统提供的一个工具，用来建立 TCP 连接、收发数据。

**socket 就是你的电话机。** 创建 socket = 拿起电话。bind = 插上电话线。listen = 开始等电话。accept = 接电话。send/recv = 说话/听。

### 3. HTTP 请求——"你说的话"

浏览器发给服务器的数据长这样：

```
GET /hello HTTP/1.1          ← 我要什么
Host: localhost:8888          ← 我要找谁
User-Agent: Chrome/120        ← 我是谁
                              ← 空行表示"话说完了"
```

三部分：**请求行**（要什么）、**请求头**（附加信息）、**空行**（结束标记）。

### 4. HTTP 响应——"对方的回答"

服务器返回的数据：

```
HTTP/1.1 200 OK               ← 状态行（200 = 成功）
Content-Type: text/html       ← 响应头（返回的是什么类型）
                              ← 空行（分隔）
Hello, World!                 ← 响应体（真正的内容）
```

**200 = 成功，404 = 找不到，500 = 服务器崩了。**

---

## 三、整个过程，一步步走

```
步骤1: 服务器启动
  ├── 创建 socket（买电话机）
  ├── bind 到 0.0.0.0:8765（插电话线，这是你的 rp_server 端口）
  └── listen（开始等电话）

步骤2: 浏览器访问 http://server:8765/health
  ├── 浏览器解析 URL：主机=server，端口=8765，路径=/health
  └── 建立 TCP 连接到 server:8765

步骤3: 服务器 accept（接电话）
  └── 拿到一个新的 client_connection，专门跟这个浏览器通话

步骤4: 浏览器发送 HTTP 请求
  └── "GET /health HTTP/1.1\r\nHost: server:8765\r\n\r\n"

步骤5: 服务器 recv（听对方说话）
  └── 收到上面的文本

步骤6: 服务器处理
  └── 看路径是 /health → 返回 {"status":"ok"}

步骤7: 服务器 send（回答）
  └── "HTTP/1.1 200 OK\r\n\r\n{\"status\":\"ok\"}"

步骤8: 服务器 close（挂电话）
  └── 断开连接

步骤9: 浏览器收到响应
  └── 看到 {"status":"ok"}，显示在屏幕上

步骤10: 服务器回到步骤2（等下一个人）
```

---

## 四、跟你写的 rp_server 对照

你在 `roboparty_rp_server` 里写的是：

```python
app = FastAPI()
uvicorn.run(app, host='0.0.0.0', port=8765)
```

**这行代码背后，uvicorn 在做什么？** 就是上面那 10 个步骤——创建 socket、bind、listen、accept、recv、解析 HTTP、调你的 `@app.get("/health")`、send、close。

FastAPI 只是帮你省掉了 socket 和 HTTP 解析的脏活。理解底层后，你 debug 的时候就知道问题出在哪一层。

---

## 五、完整代码（逐行拆解在下半部分）

### 🏃 先跑起来

```bash
python webserver.py
# 输出: Serving HTTP on port 8888 ...

# 另一个终端
curl http://localhost:8888/hello
# 输出: Hello, World!
```

---

### 代码 + 逐行解释

```python
# 第1行: 导入 socket 库。这是 Python 自带的，不需要安装。
# socket = 电话机。Python 通过 socket 跟网络打交道。
import socket

# 第2行: HOST 是监听地址。''（空字符串）= 监听所有网卡。
# 填 '127.0.0.1' 就只能本机访问，填 '0.0.0.0' 就是任何人都能连。
# PORT 是端口号——就像一个 IP 地址上可以跑很多服务，端口号区分是哪一个。
HOST, PORT = '', 8888

# 第3行: 创建一个 TCP socket。
# AF_INET = 用 IPv4 地址（比如 192.168.1.1）
# SOCK_STREAM = 用 TCP 协议（可靠的、有序传输）
# 如果用 SOCK_DGRAM 就是 UDP——像写信，发了不管对方收没收到。
listen_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# 第4行: 防坑设置。如果按 Ctrl+C 停了服务器立刻重启，
# 操作系统还没释放端口，会报 "Address already in use"。
# SO_REUSEADDR 告诉系统："让我用，别拦着。"
listen_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)

# 第5行: 绑定地址。把 socket 跟 IP+端口绑定。
# 注意是双括号——外面是 bind() 的括号，里面是元组的括号。
listen_socket.bind((HOST, PORT))

# 第6行: 开始监听。参数 1 = 最多允许 1 个人排队等待。
listen_socket.listen(1)

print(f'Serving HTTP on port {PORT} ...')

# 第7行: 死循环。服务器永远运行，处理完一个请求等下一个。
while True:
    # 第8行: accept() 是关键——"接电话"。
    # 程序会卡在这里，直到有人连接进来。
    # 返回两个东西:
    #   client_connection → 跟这个客户端专用的"专线电话"
    #   client_address → 来电显示（对方的 IP 和端口）
    client_connection, client_address = listen_socket.accept()

    # 第9行: recv(1024) = "听对方说话"，最多收 1024 字节。
    # 浏览器发来的原始数据: "GET /hello HTTP/1.1\r\nHost: ..."
    request_data = client_connection.recv(1024)
    print(request_data.decode('utf-8'))

    # 第10行: 准备回复。b"""...""" = 字节字符串。
    # HTTP/1.1 200 OK = 状态行（200 表示成功）
    # 中间的空行是必须的——分隔"头部"和"正文"
    http_response = b"""\
HTTP/1.1 200 OK

Hello, World!
"""
    # 第11行: sendall() = "把话说出去"，确保全部发完。
    client_connection.sendall(http_response)
    
    # 第12行: close() = "挂电话"。HTTP 是无状态协议，一次一断。
    client_connection.close()
```

---

## 六、这个版本的问题

| 问题 | 为什么 |
|------|--------|
| 一次只能处理一个人 | 没有多线程/多进程，当前请求没处理完，别人等着 |
| 不管请求什么路径 | `/hello`、`/goodbye`、`/whatever` 都返回同一句话 |
| 不能跑 Flask/Django | 没有实现 WSGI 协议 |

Part 2 解决 WSGI（让你的服务器能跑 Flask），Part 3 解决并发。需要的话继续推。

---

*— mustaf-osman · 学习笔记*
