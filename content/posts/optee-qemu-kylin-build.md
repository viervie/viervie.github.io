+++
date = '2026-12-11T15:57:53+08:00'
draft = true
title = 'Qemu Optee Build'

# QEMU + OP-TEE 开发环境搭建与故障排查

> **飞腾 D3000 + 银河麒麟** V10 下 QEMU + OP-TEE 开发环境搭建与故障排查

## 0. 从零搭建：安装与运行全流程

本章是适用于 ARM64 Linux 宿主机上搭建 OP-TEE QEMU ARMv8 平台开发环境的标准参考流程。

官方参考：[OP-TEE QEMU v8](https://optee.readthedocs.io/en/latest/building/devices/qemu.html)、[OP-TEE manifest](https://github.com/OP-TEE/manifest)、[OP-TEE build](https://github.com/OP-TEE/build)、[QEMU 构建文档](https://www.qemu.org/docs/master/devel/build-system.html)。

### 0.1 总体流程

```mermaid
flowchart TD
 A[检查宿主机] --> B[安装构建依赖]
 B --> C[安装 repo 并同步源码]
 C --> D[下载交叉工具链]
 D --> E[构建兼容的 QEMU]
 E --> F[构建 OP-TEE OS / Linux / U-Boot / Buildroot / TF-A]
 F --> G[检查启动镜像]
 G --> H[启动 QEMU 并解除暂停]
 H --> I[Guest Linux 登录]
 I --> J[Hello World 与 xtest]
 J --> K[自定义 CA/TA]
```

### 0.2 宿主机检查

```bash
### 检查宿主机信息
uname -m  #预期架构为 aarch64
uname -r	
cat /etc/os-release
lscpu
free -h   #检查一下内存大小，15G 前期可以使用 -j4 编译，后期视情况调整
df -h "$HOME"  #建议预留充足磁盘空间

### 检查各种依赖版本
gcc --version
make --version
git --version
python3 --version
cmake --version
ninja --version
qemu-system-aarch64 --version
```

### 0.3 安装构建依赖

下面是 Ubuntu 系发行版的参考依赖集合，按用途分组。

先执行模拟安装（`-s`），检查是否会移除或升级核心系统组件，再决定是否实际安装。

不要混入 Ubuntu 软件源，也不要直接执行全量升级。

```bash
sudo apt-get update
apt-get -s install \
	build-essential git curl wget ca-certificates \
  bc bison flex cpio rsync xz-utils patch perl pkg-config \
  python3 python3-pip python3-venv python3-setuptools \
  python3-pyelftools python3-cryptography python3-pycryptodome \
  libssl-dev libncurses-dev device-tree-compiler cmake ninja-build \
  autoconf automake libtool texinfo gettext ccache
```

确认模拟结果安全后，才执行实际安装：

```bash
sudo apt-get install \
	build-essential git curl wget ca-certificates \
  bc bison flex cpio rsync xz-utils patch perl pkg-config \
  python3 python3-pip python3-venv python3-setuptools \
  python3-pyelftools python3-cryptography python3-pycryptodome \
  libssl-dev libncurses-dev device-tree-compiler cmake ninja-build \
  autoconf automake libtool texinfo gettext ccache
```

| 依赖 | 用途 |
|---|---|
| gcc/g++/make | 宿主工具编译及构建调度 |
| git/curl/wget/repo | 多仓库及源码包下载 |
| bison/flex/bc/dtc | Linux、U-Boot、设备树构建 |
| cpio/rsync/xz-utils | Buildroot 根文件系统与归档 |
| Python/pyelftools/cryptography | ELF 解析、TA 签名等构建脚本 |
| libssl-dev/libncurses-dev | 宿主工具、配置界面等 |
| cmake/ninja/pkg-config | QEMU 及其他组件的构建工具 |
| ccache | 可选编译缓存（本工程 TF-A 曾遇到前缀解析问题） |

```bash
# QEMU自编译常用额外依赖
apt-get -s install libglib2.0-dev libpixman-1-dev libslirp-dev
# 确认模拟结果后再执行：
sudo apt-get install libglib2.0-dev libpixman-1-dev libslirp-dev
```

旧发行版若缺少某个包，不要强制安装其他发行版的包，先查看 `apt-cache policy 包名`。

Python 依赖若使用 pip，建议放入虚拟环境，不使用 `sudo pip`。

### 0.4 安装 repo 并获取源码

```bash
mkdir -p ~/bin ~/optee-qemu
curl -fL https://storage.googleapis.com/git-repo-downloads/repo -o ~/bin/repo
chmod +x ~/bin/repo
export PATH="$HOME/bin:$PATH"
cd ~/optee-qemu
repo init -u https://github.com/OP-TEE/manifest.git -m qemu_v8.xml --no-clone-bundle
repo sync -c -j4 --no-clone-bundle
repo list
repo status
```

需要固定发布版本时，在 init 中增加 `-b <已确认存在的发布标签或分支>`，不要猜测版本号。同步完成后保存精确版本：

```bash
repo manifest -r -o "$HOME/optee-qemu-manifest-pinned.xml"
```

网络不稳定时使用 `repo sync -c -j1 --no-clone-bundle linux` 单独补齐 Linux，代理及 Git 下载诊断见第 4 章。

### 0.5 下载交叉编译工具链

```bash
cd ~/optee-qemu/build
make toolchains
```

这是常见 OP-TEE build 的工具链总目标，会下载 AArch32、AArch64 等多套工具链；因此先用 `grep -nE '^(toolchains|aarch64-toolchain|aarch32-toolchain):' toolchain.mk qemu_v8.mk common.mk` 核实当前版本。当前项目使用的是：

```bash
make aarch64-toolchain
export PATH="$HOME/optee-qemu/toolchains/aarch64/bin:$PATH"
aarch64-linux-gnu-gcc --version
aarch64-linux-gnu-gdb --version
grep -nE (toolchains|aarch64-toolchain|aarch32-toolchain): toolchain.mk qemu_v8.mk common.mk
```

若配置启用 32 位 TA，再按 Makefile 下载对应工具链。

### 0.6 准备 QEMU

正常情况下可使用 build 支持的自编译 QEMU 路线。先确认 manifest 是否包含 QEMU，以及当前 Makefile 的目标：

```bash
# 检查 manifest 是否包含 qemu
# OP-TEE 的完整运行环境并不是一个单独的 Git 仓库，而是由多个独立项目组成的
# manifest 文件负责描述这些仓库从哪里下载、使用什么分支或提交，以及放在工程的什么目录下
# repo list 列出当前 repo 工程管理的 Git 仓库
cd ~/optee-qemu
repo list | grep -i qemu
ls -ld qemu

# 检查 OP-TEE 的 Makefile
# build 仓库主要负责统一设置交叉编译器、编译参数、平台配置、组件依赖关系、镜像打包以及 QEMU 启动参数
# qemu_v8.mk 主要负责 QEMU ARMv8 平台相关的构建和运行配置，以及虚拟 CPU、GIC、内存、TrustZone、串口和 GDB 等参数
# common.mk 则主要负责不同 OP-TEE 平台共用的构建规则，例如工具链、Buildroot、OP-TEE OS 等公共组件的构建管理
cd build
grep -nE '^(qemu|all|run|run-only):|SELFBUILT_QEMU|QEMU_BUILD|QEMU_TARGET_LIST' qemu_v8.mk common.mk
# Makefile 目标分别的含义
	# qemu：构建 QEMU，前提是当前 Makefile 提供该目标；
	# all：构建当前平台所需的整体环境；
	# run：构建并启动环境；
	# run-only：使用已有构建产物启动环境
```

**通过 OP-TEE 构建系统编译 QEMU**

```bash
make -j4 qemu SELFBUILT_QEMU=y
# SELFBUILT_QEMU参数的含义是设置 Makefile 变量，选择自编译 QEMU
# 系统 QEMU 只有在兼容当前 build 参数时才可用 SELFBUILT_QEMU=n。本工程旧版 4.2.1 已证实不兼容，当前应使用 SELFBUILT_QEMU=y，不要重新切回旧版。
```

### 0.7 构建完整 OP-TEE 系统

```bash
cd ~/optee-qemu/build
make -j4 all SELFBUILT_QEMU=y 2>&1 | tee "～/optee-qemu/optee-build.log"
```

`make all` 根据当前 Makefile 调度各组件并生成启动镜像。首次构建仍需要网络，因为 Buildroot 会下载第三方包。正常情况下不需要分别手工编译每个组件。遇到问题时，可按当前目标规则增量构建：

```bash
make -j4 optee-os
make -j4 u-boot
make -j4 linux
make -j4 buildroot
make -j4 arm-tf
```

以上为常见目标，具体名称和依赖以本地 Makefile 为准；单独构建 TF-A 前须已有 BL32/BL33 等输入镜像；修改 U-Boot 配置片段后，应先执行对应 defconfig 目标再构建，不要用全量 clean 代替诊断。

| 产物 | 作用 |
|---|---|
| bl1.bin / fip.bin | TF-A 启动固件与打包镜像 |
| tee-header/pager/pageable | BL32 OP-TEE OS 输入 |
| u-boot.bin | BL33 非安全世界引导程序 |
| Image / uImage | Linux 内核 |
| rootfs.cpio.gz / rootfs.cpio.uboot | Guest 根文件系统 |
| .ta | OP-TEE 加载的可信应用 |

### 0.8 正常启动 QEMU

```bash
cd ~/optee-qemu/build
make run SELFBUILT_QEMU=y
```

如果镜像已构建并验证，只想启动，不希望触发重新配置和构建：

```bash
make run-only SELFBUILT_QEMU=y
```

本项目的 `run` 会执行 `all` 再执行 `run-only`，运行前可用 `make -n run-only SELFBUILT_QEMU=y` 检查计划命令。QEMU `make` 命令内置 `-s -S`参数，所以启动后必须在 QEMU monitor 输入 `c` 或通过 GDB 执行 `continue`。

### 0.9 启动后的验收及 CA/TA 开发

预期启动顺序为 TF-A → OP-TEE → U-Boot → Linux → Buildroot 登录提示。

登录账号取决于 Buildroot 配置，常见为 root，不应假定一定无密码。

```bash
uname -a
ls -l /dev/tee*  # 通常可看到 /dev/tee0 和 /dev/teepriv0，示例应成功打开 session 并调用 TA
ls /sys/class/tee
ps | grep tee-supplicant
dmesg | grep -i optee
command -v optee_example_hello_world
command -v xtest
optee_example_hello_world
xtest # xtest 用于进一步回归验证。具体设备编号和测试数量依配置而异；若命令不存在，先在宿主检查 out-br/.config 中 OP-TEE 相关包是否启用，并检查 out-br/target 中是否包含 CA 和 TA。
```

先阅读已有 CA/TA 示例：

```bash
cd ~/optee-qemu
ls optee_examples
ls optee_examples/hello_world
find optee_os/out -type d -name 'export-ta*'
find out-br -name tee_client_api.h -o -name libteec.so
```

CA 使用 libteec 的 GlobalPlatform Client API，TA 使用 OP-TEE 导出的 TA dev kit。

构建自定义应用时需根据示例 Makefile 指定 `TA_DEV_KIT_DIR`、`TEEC_EXPORT`及 CA/TA 交叉编译前缀。

推荐先将应用集成到 Buildroot，或在明确 Guest 文件传输机制后部署 CA 到可执行目录、TA 到配置指定的 TA 搜索目录。

---





<font color=red>从此处开始是本工程环境搭建的安装部署和故障排查全过程</font>

## 1. 项目背景

项目目标是在 ARM TrustZone 架构下完成 CA/TA 开发。物理机飞腾 D3000 上内核虽具备 TEE/OP-TEE 驱动，但没有 `/dev/tee*`，没有绑定的 OP-TEE 平台设备；UEFI/ACPI 检查也未发现可用的 OP-TEE 描述。飞腾 FAE 表示完整目标涉及网安版芯片、整机厂固件配合和 NDA。因此先采用 QEMU 模拟 ARMv8 安全世界，不依赖实体机是否已启用 TrustZone。QEMU 的功能验证不等价于实体硬件的安全隔离、性能或远程证明。

```mermaid
flowchart TD
    H[银河麒麟 ARM64 宿主机] --> Q[QEMU virt / TCG]
    Q --> B1[TF-A BL1 / BL2]
    B1 --> B31[BL31 EL3 Secure Monitor]
    B31 --> B32[BL32 OP-TEE OS]
    B31 --> B33[BL33 U-Boot]
    B33 --> L[Linux + Buildroot rootfs]
    L --> CA[CA / libteec / tee-supplicant]
    CA -->|TEE driver / SMC| B31
    B32 --> TA[Trusted Application]
```



## 2. 宿主机与工程环境

| 项目 | 实际情况 |
|---|---|
| CPU | 飞腾 D3000，8 核，aarch64 |
| OS | 银河麒麟桌面 V10 国防版 |
| 内存 | 约 15 G |
| Git / CMake / Ninja | 2.25.1 / 3.16.3 / 1.10.0 |
| 宿主 GCC | 9.3.1 |
| Python | —— |
| 初始 QEMU | 麒麟系统包为4.2.1 |
| 后续 QEMU | 工程内自行构建的 QEMU 11.1.14 |
| 交叉工具链 | Arm GNU Toolchain 14.3.Rel1，GCC 14.3.1 |



## 3. 宿主机依赖问题

- **依赖解析**

网上的官方教程通常会提供一条安装大量依赖的命令，例如下面这条命令：

```bash
sudo apt install \
    build-essential \
    git \
    curl \
    python3 \
    python3-pyelftools \
    libssl-dev \
    libgnutls28-dev \
    libglib2.0-dev \
    libpixman-1-dev \
    bison \
    flex \
    ninja-build \
    cmake \
    device-tree-compiler
```

如果使用的是与教程匹配的 Ubuntu 发行版，通常不会有太大的问题。

但是如本工程使用的是银河麒麟 V10 国防版，属于定制 Linux 发行版，软件包版本、补丁和依赖关系不一定与标准 Ubuntu 一致。

也许原本只想安装编译工具和开发库，但是 APT 在解析依赖时，发现需要连带升级一些系统基础组件，例如 `libssl1.1` 。我们编译程序时需要 `libssl-dev`，但是系统中已经安装的其他程序，在运行时可能依赖 `libssl1.1`。升级 `libssl1.1` 并不意味着一定会破坏系统。但是如果版本来自不匹配的软件源，或者与麒麟定制的软件包存在冲突，就可能产生兼容性问题。因此如麒麟系统这种定制发行版，**不宜为了构建应用随意升级系统核心库或混用 Ubuntu 软件源**，极易遇到**依赖解析**的问题。

- **软件包安装问题**

APT 安装软件包并不是一个瞬间完成的原子操作。如果在下载阶段中断，一般问题不大。但是如果已经进入解包或配置阶段，再按 `Ctrl+C` 中断，就可能出现软件包只安装了一部分的情况，这时系统的软件包管理数据库会记录这些未完成的状态。可能导致后续执行 `sudo apt install PACKAGE`  时，APT 提示存在未满足的依赖关系，要求先修复当前状态。

```bash
# 对于定制发行版，要更谨慎的先模拟修复
apt-get -s --fix-broken install
# 确认 APT 准备进行哪些操作，再决定是否实际执行：
sudo apt-get --fix-broken install

# 后续需要进行软件包异常状态的检查
dpkg --audit
dpkg -l | grep -E '^(iU|iF|iH)'
```

```bash
apt-cache policy PACKAGE 
# 这条命令用于查看指定软件包的版本信息、候选安装版本以及软件源信息
# 需要在安装前确认：
	- 当前系统已经安装了什么版本。
	- APT 准备安装什么版本。
	- 两个版本是否一致。
	- 候选软件包来自哪个软件源。
	- 是否可能涉及非麒麟软件源的软件包。

apt-get -s install PACKAGE 
# 后续安装软件都要换成这条命令
# -s 是 --simulate 的简写，表示模拟安装
# 模拟安装最大的价值，就是让我们在真正修改系统之前知道可能发生什么
# 涉及现有系统库升级，需要进一步检查升级原因、版本及软件源
```

不执行无关的 `upgrade`、`full-upgrade` 或 `autoremove`。

构建依赖问题尽量在工程内解决，尽可能将开发环境与系统基础环境隔离，减少对宿主机的修改。



## 4. Repo 初始化与网络问题

- **Repo 不可从当前 APT 源直接安装**

```bash
mkdir -p ~/bin
curl -fL --connect-timeout 10 --max-time 60 \
  https://storage.googleapis.com/git-repo-downloads/repo -o ~/bin/repo
chmod +x ~/bin/repo
mkdir -p ~/optee-qemu
cd ~/optee-qemu
~/bin/repo init --no-clone-bundle \
  -u https://github.com/OP-TEE/manifest.git -m qemu_v8.xml
```

第一次初始化卡在 Gerrit repo 下载，curl 能取得 HTTP 200，但 Repo 没有明显 git 子进程，中断后的 traceback 位于 `_DownloadBundle` 的 `r.read(8192)`，因此判断是 bundle 下载阻塞，加入 `--no-clone-bundle` 后 repo 本体下载成功。

- **Repo sync 网络失败**

初次 `repo sync -j4 --no-clone-bundle` 出现 GnuTLS -110/-54 等错误，多个仓库未完成。排查时先用 curl 测试 HTTPS，再用真实 git clone 验证 Git 协议路径：

```bash
curl -Iv --connect-timeout 10 --max-time 30 https://github.com/OP-TEE/build
GIT_TERMINAL_PROMPT=0 git clone --depth 1 \
  https://github.com/OP-TEE/build.git /tmp/optee-build-test
```

小仓库 clone 成功，但速度仅约 33 k/s，说明连接可用不代表大仓库传输可靠。

- **科学上网访问仓库**

部分仓库需要用科学上网才能稳定连接，使用同局域网的 MacBook 允许进行代理访问：

```bash
export http_proxy=http://192.168.xx.xx:xx
export https_proxy="$http_proxy"
```

MacBook 代理中断、休眠或地址变化都会影响长时间下载，**谨记，Github 无断点续传功能，大仓库中断就要重新来**！！！

- **Linux 大仓库长时间显示 0%**

Repo 的项目完成百分比并不是当前 Git pack 的下载百分比。Linux 仓库未完成时，单项目进度可以长期显示 0%。通过进程和 I/O 判断是否实际工作：

```bash
pgrep -af 'git fetch|git-remote-https|fetch-pack|index-pack'
cat /proc/$PID/io # 将 $PID 替换为实际进程号
```

多次读取发现 rchar/wchar 等持续增长，说明仍在处理数据。曾因代理中断导致 pack 不完整、校验失败；只清理已确认损坏的临时 pack/救援文件，不删除整个仓库（实际上所有pack都确认了不完整，我真没招[摊手]）。最终单独同步：

```bash
cd ~/optee-qemu
~/bin/repo sync -c -j1 --no-clone-bundle linux
# 此处的 linux 仓库无法通过换清华阿里等源进行网络优化，因为此 Linux 内核是针对 Optee 单独优化过的，阿里清华等镜像源不一定存在此等较为冷门的仓库，只能选择 Github 官方源
```

工程主要包含 build、linux、buildroot、optee_os、optee_client、optee_test、optee_examples、optee_ftpm、trusted-firmware-a、u-boot、mbedtls、hafnium、SCP-firmware、xen 等组件。



## 5. 构建系统与工具链

构建入口为 `~/optee-qemu/build/Makefile`，它链接到 `qemu_v8.mk`。

```bash
cd ~/optee-qemu/build
make aarch64-toolchain
```

不要把宿主机 `/usr/bin/aarch64-linux-gnu-*` 与工程工具链混淆。

**OP-TEE OS 构建缺少 pyelftools**

构建过程中 Python ELF 解析依赖缺失。通过安装 `python3-pyelftools` 解决，再执行 `make optee-os`。成功生成 `tee.elf`、`tee.bin`、header/pager/pageable 镜像以及 fTPM TA。



## 6. QEMU 4.2.1 不兼容

麒麟系统自带的 QEMU 4.2.1 支持 `virt`，`secure=on` 和 `GICv3`，但与较新的 OP-TEE build 默认参数不匹配。

实际遇到 **ACPI 参数不支持**（QEMU Machine 配置中 acpi = off）、**SME 不支持**、**PAUTH 属性不支持** 等属性兼容性问题。

为了排除 TF-A、OP-TEE、U-Boot 等其他组件的影响，单独测试了 QEMU 的最小启动参数：

```bash
timeout 5s qemu-system-aarch64 \
    -machine virt,secure=on,gic-version=3,virtualization=off \
    -cpu max \
    -display none \
    -S
# 这条命令没有加载完整的 OP-TEE 固件，只是尝试创建一台虚拟机器。
# 当时这个最小配置可以正常创建 QEMU 虚拟机，随后由 timeout 终止。
# 这至少证明了：
- QEMU 4.2.1 可以创建 ARM virt 虚拟平台；
- QEMU 4.2.1 支持 secure=on；
- QEMU 4.2.1 支持 GICv3；
- 问题集中在部分新版启动参数上
# 超时退出只说明参数能被接受，不代表完整启动成功。
```

曾尝试备份并修改 `qemu_v8.mk`，移除旧 QEMU 不支持的 machine 属性，例如，将 CPU 配置从：

```bash
QEMU_CPU = max,sme=$(QEMU_SME),pauth-impdef=on
```

简化为：

```bash
QEMU_CPU = max
```

以及移除不支持的 Machine 属性。

但是这种方案存在一个隐患：**启动参数兼容不代表整个虚拟硬件环境兼容。**

新版 OP-TEE 工程中的其他组件也可能依赖新版 QEMU 提供的行为，例如：

| 组件      | 潜在兼容性风险                     |
| --------- | ---------------------------------- |
| TF-A      | CPU 特性检测、异常级别及系统寄存器 |
| OP-TEE OS | 安全状态切换、上下文管理           |
| U-Boot    | 虚拟硬件初始化、内存访问行为       |
| Linux     | 设备树、CPU 特性及虚拟外设         |
| xtest     | 新增架构特性相关测试               |

这些属于潜在风险，并不是当时已经逐项发现的故障。

如果继续使用 QEMU 4.2.1，就可能需要不断修改新版工程来适配旧版模拟器，增加后续维护和排障成本。

**最终解决方案**：保留系统自带的 QEMU 4.2.1，同时在工程内部自行编译新版 QEMU。

```
系统 QEMU
/usr/bin/qemu-system-aarch64
4.2.1 · 保留，不卸载
----------------------------
自编译 QEMU
~/optee-qemu/qemu/build/qemu-system-aarch64
11系列 · OP-TEE 工程使用
```

通过 Makefile 变量 **`SELFBUILT_QEMU=y`** 指定使用自编译的 QEMU。最终启动命令：**`make run SELFBUILT_QEMU=y`**。

`SELFBUILT_QEMU=y` 选择工程内 QEMU；`n` 选择 PATH 中的系统 QEMU。



## 7. U-Boot 构建：GnuTLS 头文件缺失

错误：`tools/mkeficapsule.c:20:10: fatal error: gnutls/gnutls.h: No such file or directory`。

模拟安装 `libgnutls28-dev` 会牵涉基础库更新，分析 `tools/Kconfig` 发现 `CONFIG_TOOLS_MKEFICAPSULE` 在 EFI_LOADER 条件下默认启用，但当前 QEMU 启动流程不需要制作 EFI capsule。

因此采用最小功能裁剪，而不是升级系统库：在 `build/kconfigs/u-boot_qemu_v8.conf` 备份后追加：

```text
# CONFIG_TOOLS_MKEFICAPSULE is not set
```

```bash
cd ~/optee-qemu/build
make u-boot-defconfig
make -j4 u-boot
```



## 8. Buildroot 下载失败与缓存处理

Buildroot 是一套用于构建嵌入式 Linux 系统的自动化构建工具。它能够根据配置自动完成第三方软件源码下载、依赖管理、交叉编译、文件系统组织和镜像生成。即使已经通过 `repo sync` 下载了所有 Git 仓库，Buildroot 在编译过程中仍然可能需要大量网络下载。

在下载阶段遇到多个源码包 404/SSL 错误。在代理 CONNECT、TLS 握手和证书都验证成功之后， `sources.buildroot.net` 对 keyutils 仍返回 HTTP 404，因此选择手工从原始上游下载，而不是一直等待镜像站重试。

**如何找到软件包准确的版本和上游地址的思路**

**查看 curl 的构建配置：**

```bash
cd ~/optee-qemu/buildroot
cat package/libcurl/libcurl.mk
# 关键配置
LIBCURL_VERSION = 8.20.0 #软件包版本
LIBCURL_SOURCE = curl-$(LIBCURL_VERSION).tar.xz #源码压缩包文件名
LIBCURL_SITE = https://curl.se/download #源码下载地址
# 得到完整下载地址
https://curl.se/download/curl-8.20.0.tar.xz
```

**查看 e2fsprogs 的构建配置**

```bash
cat package/e2fsprogs/e2fsprogs.mk
# 关键配置
E2FSPROGS_VERSION = 1.47.3
E2FSPROGS_SOURCE = e2fsprogs-$(E2FSPROGS_VERSION).tar.xz
E2FSPROGS_SITE = $(BR2_KERNEL_MIRROR)/linux/kernel/people/tytso/e2fsprogs/v$(E2FSPROGS_VERSION)
# 得到完整下载地址（BR2_KERNEL_MIRROR需要找定义处）
https://cdn.kernel.org/pub/linux/kernel/people/tytso/e2fsprogs/v1.47.3/e2fsprogs-1.47.3.tar.xz
```

**不能随便下载其他版本**，因为 Buildroot 的构建规则、补丁、配置参数以及 Hash 校验都是针对指定版本设计的。

Buildroot 编译完成后，会根据配置生成根文件系统镜像**rootfs.cpio 和 rootfs.cpio.gz**。



## 9. TF-A 构建失败

**ccache 被误识别为归档器**

`make -j4 all` 最后显示 OpenSSL 链接输出和 Buildroot Error 2，一度误以为 OpenSSL 失败

```bash
cd ~/optee-qemu/build
set -o pipefail
make -j4 all 2>&1 | tee ~/optee-build.log
```

```bash
# 错误日志
AR .../trusted-firmware-a/build/qemu/release/lib/libfdt.a
ccache: error: Could not find compiler "cr" in PATH  # 此处
make: *** [Makefile:266: arm-tf] Error 2
```

**追踪变量而不是重装工具**

`common.mk` 自动检测 ccache，并将其拼入 `CROSS_COMPILE`（交叉工具链的公共前缀）。TF-A 的 `MAKE_LIB` 宏调用 `$($(ARCH)-ar) cr ...`；`ARCH=aarch64`，工具映射 `aarch64-ar-parameter := AR`，TF-A 工具链探测把含 ccache 的前缀错误解析，最终执行效果相当于 `ccache cr ...`，`cr` 本应是 ar 的创建/替换参数，不是编译器。ccache按照自己的参数规则，将 `cr` 解释为编译器名称，然后尝试在 `PATH` 中寻找名为 `cr` 的可执行程序，找不到于是报错。

检查过系统 ar 和 ccache 均存在，故不需要重装， shell 环境没有 AR/CC 等显式覆盖，这说明排查重点应该放在 Makefile 内部的变量传递和工具探测上。

**修复与验证**

修改 `build/qemu_v8.mk` 的 `TF_A_EXPORTS`，TF-A 直接使用交叉工具链，不再给工具前缀附加 ccache，并显式指定 gcc-ar：

```makefile
TF_A_EXPORTS ?= \
    CROSS_COMPILE="$(AARCH64_CROSS_COMPILE)" \
    CC="$(AARCH64_CROSS_COMPILE)gcc" \
    LD="$(AARCH64_CROSS_COMPILE)ld" \
    AR="$(AARCH64_CROSS_COMPILE)gcc-ar"
```

如果直接修改 `common.mk`，可能影响整个工程中的多个组件和平台。

但是这次明确发现问题的是 TF-A，所以我们选择在 QEMU ARMv8 平台的 TF-A 参数传递处修复，而不是全局改变 ccache 的使用方式。

```bash
# 修改完后重新构建TF-A
cd ~/optee-qemu/build
make -j4 arm-tf 2>&1 | tee ~/optee-tfa-build.log
```





## 10. 构建产物与启动链

已观察到 OP-TEE tee.bin/tee.elf、FTPM TA、U-Boot u-boot.bin、Linux Image、Buildroot rootfs、TF-A 固件/FIP，BL1/BL2 加载固件，BL31 负责 EL3，BL32 为 OP-TEE，BL33 为 U-Boot，U-Boot 再加载 Linux 和 rootfs。



## 11. QEMU 启动、串口与 GDB

当前 Makefile 已内置：

```makefile
QEMU_RUN_ARGS += -s -S -serial tcp:127.0.0.1:$(QEMU_NW_PORT) -serial tcp:127.0.0.1:$(QEMU_SW_PORT)
```

- `-s`：开启 GDB stub，默认 TCP 1234；
- `-S`：CPU 启动时暂停；
- `c`/`continue`：在 GDB 中继续运行；也可在 QEMU monitor 使用其 c 命令；
- `run: all` 会重新构建，可能覆盖手动配置；`run-only` 不执行 all，适合已确认镜像的调试

实际进程使用工程内 QEMU、2 CPU、GICv3、串口 54320/54321，GDB 1234；此前希望分配 8G 内存，但当前调试暂时并未采用。

```bash
ss -lntp | grep -E '1234|54320|54321'
pgrep -af qemu-system-aarch64
cd ~/optee-qemu/u-boot
~/optee-qemu/toolchains/aarch64/bin/aarch64-linux-gnu-gdb u-boot
```

```bash
# GDB命令
set pagination off
target remote :1234
info threads
thread 1
```



## 12. U-Boot 启动异常：memcpy 非对齐访问

**问题现象**

QEMU 启动后，U-Boot 无法正常进入 Linux 启动流程，CPU 不断进入异常处理函数，最终表现为异常循环。

**GDB 定位过程**

使用工程交叉工具链中的 GDB 连接 QEMU：

```bash
cd ~/optee-qemu/u-boot
~/optee-qemu/toolchains/aarch64/bin/aarch64-linux-gnu-gdb u-boot
```

连接远程调试端口：

```gdb
set pagination off
target remote :1234
```

最初通过断点确认 U-Boot 已经进入执行入口，随后逐步检查初始栈、global data、UART 初始化，确认这些早期初始化步骤正常。

继续运行发现 CPU 进入异常向量，于是改为在异常入口设置断点，捕获第一次异常现场，重点检查：

```bash
info registers pc sp ESR_EL1 FAR_EL1 ELR_EL1 SPSR_EL1
# PC：当前执行位置；
# ESR_EL1：异常原因；
# FAR_EL1：发生异常的内存地址；
# ELR_EL1：发生异常时的指令地址
```

通过 ELR_EL1 定位到 U-Boot 的 `memcpy` 汇编实现：

```bash
aarch64-linux-gnu-addr2line -e u-boot/u-boot -f -C 0x3718
```

最终定位到：

```text
arch/arm/lib/memcpy-arm64.S
```

进一步检查寄存器发现，U-Boot 正在复制长度为 7 字节的环境变量字符串 `115200\0`，优化版 memcpy 使用了 32 位非对齐访问，触发 ARM64 Alignment fault。

**根本原因**

当前 U-Boot 早期启动阶段尚未启用 MMU，相关内存访问属性与普通内存访问要求不匹配。ARM64 汇编优化版 memcpy 使用了非对齐访问，最终触发异常。

因此，问题并不是环境变量内容损坏，也不是初始栈初始化失败，而是 U-Boot 早期使用的汇编 memcpy 实现与当前执行环境不兼容。

**最终解决方案**

关闭 U-Boot 的 ARM64 汇编优化 memcpy，改用通用 C 实现。

```bash
# 修改：
build/kconfigs/u-boot_qemu_v8.conf
# 追加：
# CONFIG_USE_ARCH_MEMCPY is not set
```

然后使用工程交叉工具链重新生成配置并构建：

```bash
export CROSS_COMPILE="$PWD/toolchains/aarch64/bin/aarch64-linux-gnu-"

make -C build -j4 u-boot \
    UBOOT_COMMON_FLAGS="CROSS_COMPILE=$CROSS_COMPILE"
```

```bash
# 验证配置
grep -E 'USE_ARCH_MEM(CPY|MOVE)' \
    u-boot/.config u-boot/include/config/auto.conf
# 确认两项均未启用，并检查链接结果中不再包含 `memcpy-arm64.o`
```

直接修改 `.config` 曾经出现过被上层 defconfig 覆盖的问题，因此最终将配置写入上层 Kconfig 片段，确保重新构建时仍然生效。

最后重新构建 TF-A/FIP，并通确认 FIP 中的 U-Boot 与新生成的 `u-boot.bin` SHA-256 一致，避免实际启动时仍使用旧镜像。



## 13. Linux 启动异常：FPMR 指令不受支持

U-Boot 修复后，Linux 开始正常加载，但启动过程中出现新的异常：

```text
Undefined instruction
fpsimd_restore_current_state
```

**原因分析**

Linux 检测到 FPMR 特性，并在 FPSIMD 状态恢复过程中执行相关指令，但当时 TF-A 的构建配置没有启用对应的 FPMR 支持。

**解决方案**

在 `build/qemu_v8.mk` 的 QEMU virt 平台配置中增加：

```makefile
ENABLE_FEAT_FPMR=2
```

重新构建 TF-A：

```bash
make -C build -j4 arm-tf \
    BL32_DEPS= BL33_DEPS=
```

第一次构建虽然成功，但发现 BL31 的 SHA-256 没有变化，说明旧构建目录复用了之前的 BL31，新的配置并没有真正应用到最终固件。

因此改用独立输出目录重新构建：

```bash
d=/home/user/optee-qemu/handover-20261214.F3yRZu

make -C build -j4 arm-tf \
    BL32_DEPS= BL33_DEPS= \
    BUILD_BASE="$d/tfa-fresh" \
    TF_A_OUT="$d/tfa-fresh/qemu/release"
```

重新检查 BL31 哈希，确认生成了新的固件，再重新打包并核对 FIP 中的 BL33。

**最终结果：Linux 成功启动。**



## 14. 最终 Guest 环境及功能验收

Linux 启动成功后，**检查 OP-TEE 驱动及设备**：

```bash
ls -l /dev/tee*
dmesg | grep -i optee
ps | grep tee-supplicant
# 检查结果：
- OP-TEE 4.11 初始化成功；
- /dev/tee0 和 /dev/teepriv0 正常创建；
- tee-supplicant 正常运行；
- Guest Linux 7.3.0 正常启动。
```

**Hello World 测试**

```text
# 命令
# optee_example_hello_world  
# Ree输出
Invoking TA to increment 42
TA incremented value to 43
HELLO_RC=0
# TEE输出
太长不放了......
```

CA 成功创建 Session 并调用 TA，TA 正常返回计算结果。

**Xtest 回归测试**

```text
43884 subtests of which 0 failed
158 test cases of which 0 failed
0 test cases were skipped
TEE test application done!
XTEST_RC=0
```

默认 xtest 测试套件全部通过，部分架构专用或条件性功能在原始日志中仍存在跳过记录。

至此 QEMU + OP-TEE 环境完成从 TF-A、OP-TEE OS、U-Boot、Linux 到 CA/TA 的完整启动和调用验证，具备后续 CA/TA 开发条件。

+++
