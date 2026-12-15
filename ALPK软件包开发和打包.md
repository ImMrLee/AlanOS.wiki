# ALPK / alpg 开发文档

本文介绍 AlanOS 的 `.alpk` 软件包格式、外部 ELF 程序编写、打包、安装和测试流程。
当前以 **QEMU + virtio-blk + FAT32** 为测试环境。

---

## 1. 基本概念

- **ELF**：编译后的可执行程序，内核实际加载运行的二进制。
- **`.alpk`**：软件包容器，包含元数据、一个或多个文件、SHA-256 校验和。
- **`alpg`**：AlanOS Package Manager，内核内置程序，由 shell 的 `alpg` 命令调用。
- **外部程序**：不嵌入内核，安装到磁盘后由内核按程序名找到并加载的 ELF。

流程：

```text
源文件 .rs
  -> cargo build（user workspace）
ELF 文件 <name>
  -> scripts/mk-alpk.py
<name>-<version>.alpk + alpg.idx
  -> 放到 FAT32 的 /alpg/repo/
alpg install <name>
  -> /alpg/apps/<name>/<name>.elf
内核 spawn/exec(name)
  -> 从磁盘读取 ELF -> 加载到用户地址空间 -> 运行
```

---

## 2. 存储布局

### 有 FAT32

FAT32 分区直接挂载为根文件系统 `/`，包管理数据在 `/alpg`：

```text
/alpg/
├─ db.txt                 已安装列表：每行 "name version"
├─ tmp/
├─ repo/                  离线仓库
│  ├─ alpg.idx            仓库索引（由 mk-alpk.py 维护）
│  ├─ demo-1.0.0.alpk
│  └─ ...
├─ apps/
│  └─ <name>/
│     ├─ <name>.elf       入口 ELF（固定命名）
│     ├─ manifest.txt     安装时由 alpg 生成
│     └─ ...              包内其他文件
└─ data/
   └─ <name>/             应用数据，alpg remove 不删除
```

### 无 FAT32（ramfs，易失）

根 `/` 自动回退为 ramfs，`/alpg` 目录结构相同，重启丢失：

```text
/alpg/
├─ db.txt
├─ repo/
├─ apps/<name>/...
└─ data/
```

安装时会提示：

```text
No FAT32 filesystem detected, installed package will be lost at next boot
```

重启后 ramfs 清空，外部程序消失，只剩内核内置程序。

### 内核查找程序顺序

```text
spawn/exec(name) / spawn_task(name)
  1. 内核内置 PROGRAMS 表（shell、alpg、files、games、edit、osconf 等）
  2. /alpg/apps/<name>/<name>.elf
  3. 失败
```

内置程序优先，不能通过安装包覆盖 `shell`、`alpg` 等内置名字。

---

## 3. 编写外部程序

### 3.1 源码位置

在 `user/src/bin/` 下新建文件，例如 `user/src/bin/mytool.rs`，文件名即命令名。

最小命令行程序：

```rust
//! mytool：外部命令行软件包示例。

#![no_std]
#![no_main]

use user::sys;

#[unsafe(no_mangle)]
#[unsafe(link_section = ".text.entry")]
pub extern "C" fn _start() -> ! {
    sys::print(b"Hello from mytool!\r\n");
    sys::exit(0);
}
```

必须遵守：

- `#![no_std]`、`#![no_main]`
- 入口函数 `_start` 放在 `.text.entry` 段
- 退出用 `sys::exit(code)`，不要从 `_start` 返回
- 链接地址由 `user/user.ld` 固定在 `0x8000000000`（`USER_BASE`）
- 只能使用 `user` crate / `shared` 定义的 AlanOS syscall ABI
- 不支持 libc、Linux syscall、动态库、动态链接器
- 只能是 ELF64 x86_64、static PIE、链接地址 `USER_BASE`
- 不能直接运行普通 Linux x86_64 ELF

### 3.2 读取命令行参数

参数是 NUL 分隔的原始缓冲区：

```rust
let mut buf = [0u8; 256];
let n = sys::get_argv(&mut buf) as usize;
let data = &buf[..n];

for part in data.split(|&c| c == 0) {
    if part.is_empty() {
        continue;
    }
    // argv[0] 是程序名，之后是参数
}
```

shell 的 `run name a b` 或直接输入 `name a b` 时，按空格拆分参数，不支持引号转义。
总 argv 缓冲区上限 256 字节，包含每个字符串结尾的 NUL。

### 3.3 图形任务程序（`mode=task`）

全屏程序示例：

```rust
#![no_std]
#![no_main]

use user::sys;

#[unsafe(no_mangle)]
#[unsafe(link_section = ".text.entry")]
pub extern "C" fn _start() -> ! {
    let mut info = sys::SysInfo::ZERO;
    sys::sysinfo(&mut info);
    let w = info.fb_width as i32;
    let h = info.fb_height as i32;

    sys::cursor(false);
    sys::fill_rect(0, 0, w as u32, h as u32, 0x101820);
    sys::text(80, 100, 3, 0xE8F0F8, 0x101820, b"My GUI Task");
    sys::text(80, 160, 2, 0x6CC7D8, 0x101820, b"Esc to exit");

    loop {
        let mut key = [0u8; 1];
        let n = sys::read(sys::STDIN, &mut key);
        if n == u64::MAX || n == 0 {
            continue;
        }
        if key[0] == 0x1b || key[0] == 0x03 {
            break;
        }
    }
    sys::exit(0);
}
```

`mode=task` 时：

- 内核分配新的 F 键任务槽位并自动切过去
- 后台时任务冻结，不调度、不接收键盘、不刷新屏幕
- `Ctrl+F1..F12` / `Ctrl+Shift+F1..F12` 切换任务
- 退出时自动切回 shell，槽位回收

可用绘图接口：

```rust
sys::fill_rect(x, y, w, h, rgb);
sys::text(x, y, scale, fg, bg, bytes);
sys::bitmap(x, y, w, h, scale, fg, bg, bits);
```

颜色是 `0xRRGGBB`。

### 3.4 初始化/清理

- 用户栈 16 KiB，没有堆分配器（无 `alloc`），大缓冲区请用 `static mut`
- 用户程序整体（text + rodata + data + bss）必须落在 `USER_BASE .. USER_BASE + 1MiB`
- 包内 ELF 文件大小建议远小于 256 KiB，内核读取外部 ELF 的硬上限为 512 KiB
- 外部 ELF 的临时读取缓冲区在内核堆中分配，当前内核堆 1 MiB

---

## 4. `.alpk` 二进制格式

所有整数为 **小端序**。

```text
偏移  类型        内容
0     [4]u8       magic = "ALPK"
4     u32         format_version = 1
8     u16         name_len
10    [name_len]  package name
...   u16         version_len
      [version_len] version
...   u16         desc_len
      [desc_len]  description
...   u16         mode_len
      [mode_len]  mode = "cmd" 或 "task"
...   u16         file_count
```

随后是 `file_count` 个文件项，按顺序紧挨着存放：

```text
u16              path_len
[path_len]       path（相对路径，如 "demo.elf" 或 "data/icon.bin"）
u32              size（字节数）
[32]u8           sha256（对该文件原始内容计算）
[size]u8         data
```

### 约束

| 项目 | 限制 |
|---|---|
| 包名 | 1–24 字节，ASCII 字母/数字/`-`/`_` |
| 版本 | 1–16 字节，ASCII 字母/数字/`.`/`-`/`_` |
| 描述 | ≤128 字节，不能含 `\n` / `\r` |
| mode | `cmd` 或 `task` |
| 文件数 | 1–16（alpg 限制） |
| 单个相对路径 | ≤80 字节，每级目录名 ≤32 字节 |
| 路径字符 | 字母/数字/`.`/`-`/`_`，不允许绝对路径、`.`、`..` |
| 总包大小 | ≤256 KiB（262144 字节） |
| 入口文件 | 必须包含 `<name>.elf` |
| 校验 | 每个文件必须有正确的 SHA-256 |

`alpg` 安装时解析到 `<name>.elf` 条目即认为存在入口；缺失会报
`package missing entry ELF`。

### manifest.txt

安装时由 `alpg` 自动生成，不需要放进 `.alpk`：

```text
name=demo
version=1.0.0
entry=demo.elf
mode=cmd
description=Demo external package
```

`mode=cmd` / `mode=task` 会被 shell 用来决定直接输入命令时的运行方式。

---

## 5. 打包工具 `scripts/mk-alpk.py`

需要 `python3`，不依赖第三方库。

### 5.1 基本用法

```bash
python3 scripts/mk-alpk.py NAME VERSION ELF \
  [--desc TEXT] [--mode cmd|task] \
  [--repo DIR | --out DIR] \
  [--add REL=PATH ...]
```

- 自动把 `ELF` 打包为 `<name>.elf`
- `--repo DIR`：输出 `DIR/<name>-<version>.alpk`，并更新 `DIR/alpg.idx`
- `--out DIR`：只输出 `.alpk`，不更新索引（默认当前目录）
- `--add REL=PATH`：添加额外文件到包内相对路径 `REL`
- `--mode` 默认 `cmd`

生成索引 `alpg.idx` 每行：

```text
<name> <version> <filename>
```

注意：当前 `alpg install <name>` 实际是通过扫描 `repo/` 目录里以
`<name>-` 开头且以 `.alpk` 结尾的文件来查找，不解析 `alpg.idx`；
同名多版本并存时选择不确定，建议仓库里只保留一个版本，或直接传绝对路径安装。

### 5.2 示例：打包 `demo`

```bash
cd ~/文档/GitHub/AlanOS

# 先编译用户程序（只开发外部包时无需重新编译内核）
./scripts/build.sh

python3 scripts/mk-alpk.py demo 1.0.0 \
  user/target/x86_64-unknown-none/release/demo \
  --desc "Demo external package" \
  --mode cmd \
  --repo /tmp/repo
```

输出：

```text
built /tmp/repo/demo-1.0.0.alpk (9753 bytes, 1 files)
```

目录：

```text
/tmp/repo/
├─ demo-1.0.0.alpk
└─ alpg.idx
```

### 5.3 添加额外文件

```bash
python3 scripts/mk-alpk.py mytool 1.0.0 \
  user/target/x86_64-unknown-none/release/mytool \
  --desc "With assets" \
  --mode task \
  --add data/icon.bin=./assets/icon.bin \
  --add docs/readme.txt=./README.txt \
  --repo /tmp/repo
```

安装后：

```text
/alpg/apps/mytool/mytool.elf
/alpg/apps/mytool/data/icon.bin
/alpg/apps/mytool/docs/readme.txt
/alpg/apps/mytool/manifest.txt
```

程序内访问资源的固定路径示例：

```text
/alpg/apps/mytool/data/icon.bin
```

目前没有“安装根目录”环境变量，也没有 `/proc/self/exe`；如果同时支持 ramfs 回落，
路径固定为 `/alpg/apps/<name>/...`（有盘时在 FAT32，无盘时在 ramfs）。

---

## 6. 放到 FAT32 测试磁盘

FAT32 磁盘镜像布局：MBR + 1 MiB 对齐的 FAT32 分区，用 `mtools` 访问分区用 `img@@1M`。

### 6.1 创建测试磁盘

```bash
./scripts/make-fat-image.sh /tmp/alanos-fat.img
```

### 6.2 创建 `/alpg/repo` 并复制仓库

```bash
mmd -i /tmp/alanos-fat.img@@1M ::/alpg
mmd -i /tmp/alanos-fat.img@@1M ::/alpg/repo
mcopy -o -i /tmp/alanos-fat.img@@1M \
  /tmp/repo/demo-1.0.0.alpk \
  /tmp/repo/alpg.idx \
  ::/alpg/repo/
```

查看：

```bash
mdir -i /tmp/alanos-fat.img@@1M ::/alpg/repo
```

### 6.3 你的本地测试盘

`/home/arthur/文档/alanos-disk.img` 已经预置了 `demo` 仓库：

```text
/alpg/repo/demo-1.0.0.alpk
/alpg/repo/alpg.idx
```

添加自己的包：

```bash
mcopy -o -i ~/文档/alanos-disk.img@@1M \
  /tmp/repo/mytool-1.0.0.alpk /tmp/repo/alpg.idx \
  ::/alpg/repo/
```

---

## 7. QEMU 中安装和运行

### 7.1 启动

```bash
~/文档/startalanos-fat.sh
```

或手动指定镜像：

```bash
cd ~/文档/GitHub/AlanOS
FAT_IMG=/tmp/alanos-fat.img BOOT_WAIT=45 ./scripts/smoke.sh
```

### 7.2 安装

```text
AlanOS> alpg init
storage: /alpg (persistent)

AlanOS> alpg install demo
installed demo 1.0.0 -> /alpg/apps/demo

AlanOS> alpg list
storage: /alpg (persistent)
demo 1.0.0

AlanOS> alpg info demo
name=demo
version=1.0.0
entry=demo.elf
mode=cmd
description=Demo external package

AlanOS> demo
Hello from installed package (demo)!
This ELF was loaded from the alpg apps directory.
```

- `mode=cmd`：shell 在当前槽位 `spawn` + `wait`，输出直接显示
- `mode=task`：shell 调 `spawn_task`，分配新 F 键槽位并自动切过去
- 也可以显式阻塞运行：`run demo` / `run mytool a b`
- 同名程序已在运行时再次执行会提示：
  `demo: Application is already running at PID <pid>`

### 7.3 重启验证持久化

退出 QEMU，再启动同一块 FAT32 镜像：

```text
AlanOS> alpg list
storage: /alpg (persistent)
demo 1.0.0

AlanOS> demo
...
```

调试日志（`-debugcon file:debug.log`）会出现：

```text
program: external /alpg/apps/demo/demo.elf size=9656
```

说明内核从磁盘加载了外部 ELF，而不是使用内置表。

### 7.4 删除、重装

```text
alpg remove demo
alpg list
demo
```

`remove` 递归删除 `/alpg/apps/<name>/` 并更新 `db.txt`；`data/<name>/` 保留。

`alpg install` 对已安装同名包会先删除旧的 `apps/<name>/` 目录再安装，相当于覆盖安装。

### 7.5 无 FAT32 / ramfs 测试

没有 FAT32 磁盘时，根 `/` 回退到 ramfs，`/alpg` 同样落在 ramfs：

```text
AlanOS> ls /
readme.txt

AlanOS> alpg init
storage: /alpg (ramfs, volatile)

AlanOS> alpg install demo
No FAT32 filesystem detected, installed package will be lost at next boot
alpg: package not found: demo
```

没有磁盘时仓库也在 `/alpg/repo`（ramfs），没有包源时自然找不到包。
如果有包源并能安装，程序可在本次启动内运行，但重启后 ramfs 清空，外部程序消失。

---

## 8. alpg 命令参考

```text
alpg init                 创建 /alpg/{apps,repo,data,tmp}
alpg install <name|path>  从 repo 找 <name>-*.alpk，或按绝对路径安装
alpg remove <name>        递归删除并更新 db
alpg list                 列出已安装包
alpg info <name>          打印 manifest.txt
alpg search [text]        列出 repo 中文件名包含 text 的 .alpk
alpg version
alpg help
```

存储选择：

- 固定使用 `/alpg`
- 根 `/` 是 FAT32 时 `/alpg` 持久化，`alpg list` 显示 `persistent`
- 无 FAT32 时根和 `/alpg` 回退 ramfs，`alpg list` 显示 `ramfs, volatile`，
  `alpg install` 打印 `No FAT32 filesystem detected...` 警告

错误提示：

```text
alpg: package not found: <name>
alpg: cannot read package
alpg: install failed: sha256 mismatch
alpg: install failed: package missing entry ELF
alpg: not installed: <name>
```

---

## 9. 调试清单

| 现象 | 检查点 |
|---|---|
| `unknown: mytool` | 是否安装成功；`alpg list`；`manifest.txt` 是否存在 |
| `alpg: package not found` | 包是否在 `/alpg/repo/`；文件名是否为 `mytool-*.alpk`；是否传了绝对路径 |
| `cannot read package` | 包超过 256 KiB；路径不对 |
| `sha256 mismatch` | 打包后文件被修改；重新用 `mk-alpk.py` 生成 |
| `package missing entry ELF` | 包内必须有 `<name>.elf` |
| `bad file path in package` | 文件路径含非法字符、绝对路径、`..` 或目录名超过 32 字节 |
| 安装成功但启动失败 | 检查 ELF 是否 x86_64 static-pie、链接地址是否为 `0x8000000000`、入口是否为 `.text.entry` 的 `_start`、是否超过 1 MiB 地址空间限制 |
| 重启后程序消失 | 是否装到了 ramfs；查看 `alpg list` 是否显示 `persistent` |
| 启动后调试日志有 `program: external` | 说明走的是外部 ELF 加载路径 |

主机侧验证镜像：

```bash
mdir -i /tmp/alanos-fat.img@@1M ::/alpg/apps/demo
mtype -i /tmp/alanos-fat.img@@1M ::/alpg/apps/demo/manifest.txt
mtype -i /tmp/alanos-fat.img@@1M ::/alpg/db.txt
```

`mcopy -o` 可以覆盖主机到镜像里的文件；修改镜像前确保 QEMU 已关闭。

---

## 10. 完整示例：从零写一个 `mytool`

```bash
cd ~/文档/GitHub/AlanOS

# 1. 写 user/src/bin/mytool.rs（见第 3 节）

# 2. 编译
./scripts/build.sh

# 3. 打包到仓库
python3 scripts/mk-alpk.py mytool 1.0.0 \
  user/target/x86_64-unknown-none/release/mytool \
  --desc "My tool" \
  --mode cmd \
  --repo /tmp/repo

# 4. 复制到测试盘（包含索引）
mcopy -o -i ~/文档/alanos-disk.img@@1M \
  /tmp/repo/mytool-1.0.0.alpk /tmp/repo/alpg.idx \
  ::/alpg/repo/

# 5. 启动 QEMU 安装运行
~/文档/startalanos-fat.sh
```

```text
AlanOS> alpg install mytool
installed mytool 1.0.0 -> /alpg/apps/mytool
AlanOS> mytool
Hello from mytool!
```

退出 QEMU 再启动，`mytool` 仍然可用。

---

## 11. 当前限制与后续方向

- 没有压缩（包内直接存原始文件）
- 没有依赖关系、版本求解、仓库索引解析
- 没有签名验证；SHA-256 只保证完整性，不保证来源可信
- 没有网络下载；仓库是本机 FAT32 目录
- 包管理器和外部程序都在同一特权级，能执行任意系统调用，只应安装可信包
- 没有安装根目录环境变量；资源路径按约定写死
- 系统调用 ABI 变化后，旧包可能无法运行，需要重新编译
- `alpg` 自身仍为内核内置；未来可以让外部程序替代 `files` / `games` 等功能
