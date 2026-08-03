# 🐳 从零理解 Docker

> Docker 看起来像魔法——一条命令隔离出完整 Linux 环境。但底层就三个 Linux 内核特性。写完你会明白容器不是黑科技。

---

## 一、Docker 到底是什么？

### 用一句话说

**Docker = 给进程单独开一个"房间"——它以为自己独占整台机器，其实只是被隔离了。**

```
宿主机                                容器
──────                              ──────
PID 1 = systemd                     PID 1 = bash
PID 2847 = bash                     (看不到宿主机的进程)
PID 2910 = python server.py
```

### 容器 vs 虚拟机

| | 虚拟机 | Docker 容器 |
|------|:--:|:--:|
| 启动速度 | 分钟级 | **秒级** |
| 占用空间 | GB 级 | **MB 级** |
| 性能 | 有损耗 | **几乎无损** |
| 原理 | 模拟整台电脑 | 共享宿主机内核，只隔离进程 |

**容器不是虚拟机——它跟宿主机用同一个 Linux 内核。** 隔离靠的是内核提供的"障眼法"。

---

## 二、三个核心机制

### 1. Namespace（命名空间）——"你能看到什么"

| Namespace | 隔离什么 | 效果 |
|-----------|---------|------|
| **PID** | 进程 ID | 容器里 `bash` 的 PID 是 1，宿主机上是 28471 |
| **NET** | 网络 | 容器有独立 IP、独立网卡 |
| **MNT** | 挂载点 | 容器看不到宿主机 `/proc`、`/sys` |
| **UTS** | 主机名 | 容器可以叫 `container-01`，宿主机叫 `server` |
| **IPC** | 进程通信 | 容器间不能互相发信号 |
| **USER** | 用户 | 容器里 root ≠ 宿主机 root |

**Namespace 就是"障眼法"——让进程只看到自己被允许看到的东西。**

### 2. Cgroup（控制组）——"你能用多少"

```bash
# 限制某容器最多用 128MB 内存
echo 134217728 > /sys/fs/cgroup/memory/container-xxx/memory.max

# 限制 CPU 使用权为一半
echo 512 > /sys/fs/cgroup/cpu/container-xxx/cpu.weight
```

**Namespace 管"能看什么"，Cgroup 管"能用多少"。** 两者配合才是完整的容器。

### 3. chroot / pivot_root ——"你的根目录在哪"

```bash
# 把根目录"改"成 ./rootfs
sudo chroot ./rootfs /bin/sh
# 现在进程认为 / 就是 ./rootfs。看不到外面的任何文件。
```

**chroot = 换根。** 容器里的 `/` 其实是宿主机上某个目录（比如 `/var/lib/docker/overlay2/xxx/`）。

---

## 三、Docker 镜像的分层存储

```
镜像: ubuntu:22.04
├── Layer 1: 基础文件系统（只读）
├── Layer 2: apt 安装的包（只读）
├── Layer 3: 你的应用代码（只读）
└── Layer 4: 容器运行时修改（可写）
```

**每层都是只读的**（除了最上面一层）。这有什么好处？

- **共享**：10 个容器用同一个 ubuntu 镜像，只需要 1 份基础层
- **快**：改一个文件只需要在最上层写，不用复制整个镜像
- **省空间**：`docker pull` 的时候只下载本地没有的层

这背后的技术叫 **overlayfs**——把多层目录"叠"成一个虚拟文件系统。

---

## 四、完整代码（需 Linux root 权限）

```python
#!/usr/bin/env python3
"""mini-docker: 100行容器运行时。需要 sudo 运行。"""
import os, sys, ctypes

LIBC = ctypes.CDLL('libc.so.6', use_errno=True)

# Linux namespace 常量
CLONE_NEWNS  = 0x00020000  # Mount namespace
CLONE_NEWUTS = 0x04000000  # UTS namespace  
CLONE_NEWPID = 0x20000000  # PID namespace
CLONE_NEWNET = 0x40000000  # Network namespace

def unshare(flags):
    """调用 Linux unshare() 系统调用——创建新 namespace"""
    if LIBC.unshare(flags) != 0:
        raise OSError(ctypes.get_errno(), "unshare failed")

def mount(source, target, fstype):
    """调用 Linux mount() 系统调用"""
    if LIBC.mount(source.encode(), target.encode(), fstype.encode(), 0, b''):
        raise OSError(ctypes.get_errno(), "mount failed")

def run(image_dir, cmd):
    """启动一个容器"""
    # 1. 创建 4 种 namespace（PID + MNT + UTS + NET）
    unshare(CLONE_NEWPID | CLONE_NEWNS | CLONE_NEWUTS | CLONE_NEWNET)
    
    # 2. 设置容器主机名
    os.sethostname('container')
    
    # 3. chroot 切换到镜像目录
    os.chroot(image_dir)
    os.chdir('/')
    
    # 4. 挂载 /proc（容器自己的进程信息）
    os.makedirs('/proc', exist_ok=True)
    mount('proc', '/proc', 'proc')
    
    # 5. 用容器里的 shell 执行命令
    os.execvp(cmd[0], cmd)

if __name__ == '__main__':
    if os.geteuid() != 0:
        print("需要 root 权限！sudo python mini-docker.py run ./alpine-rootfs /bin/sh")
        sys.exit(1)
    run(sys.argv[2], sys.argv[3:])
```

### 🏃 在 RK3588 上跑

```bash
# 先下载 Alpine Linux 最小 rootfs
wget https://dl-cdn.alpinelinux.org/alpine/v3.19/releases/aarch64/alpine-minirootfs-3.19.0-aarch64.tar.gz
mkdir alpine && cd alpine && tar xzf ../alpine-minirootfs-*.tar.gz

# 启动容器
sudo python mini-docker.py run ./alpine /bin/sh
/ # 现在你在容器里了！
```

---

## 五、跟你板子部署的关系

你把 rp_server 部署到 RK3588 时，容器化的好处：

| 问题 | 不用容器 | 用容器 |
|------|---------|--------|
| Python 版本冲突 | 装多个版本互相打架 | 每个容器独立 Python |
| 依赖缺失 | "这个库没装"反复出现 | Dockerfile 写死所有依赖 |
| 环境污染 | 测试搞乱正式环境 | 独立容器，用完就删 |
| 快速回滚 | 手动恢复 | `docker run 上一个版本` |

---

*— mustaf-osman · 学习笔记*
