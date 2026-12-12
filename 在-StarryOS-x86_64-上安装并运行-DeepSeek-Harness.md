本教程假设宿主机（如果使用 tgoskits Docker 镜像，“宿主机”指的是 Docker 容器）使用 x86_64 Linux 以及 Root 用户（命令中的所有 sudo 均已省略），并已配置必要的工具链，以及可以访问镜像仓库、npm registry 和 Alpine 的网络环境。

## 0. 原理

本教程从镜像仓库拉取 Alpine Rootfs，在仓库外准备一份可写的 Guest 磁盘，然后用当前源码构建 StarryOS 并启动 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）的 Web 界面。好处在于，修改内核源码后，重新编译运行不会影响 DSH 的数据。

## 1. 宿主机准备与启动 Guest

本节的命令都在宿主机执行。

### 1.1 准备 Rootfs 镜像

以下命令将会从镜像仓库拉取 x86_64 Alpine Rootfs 镜像，并扩容为 8 GiB ext4 磁盘（位于 `~/.local/share/starry-dsh/rootfs.img`）：

```bash
export DSH_VM="$HOME/.local/share/starry-dsh"
install -d -m 700 "$DSH_VM" "$DSH_VM/base"

if [ ! -e "$DSH_VM/rootfs.img" ]; then
  TGOS_IMAGE_EXTRACT_DIR="$DSH_VM/base" cargo xtask starry rootfs --arch x86_64 &&
  cargo xtask image resize "$DSH_VM/base/rootfs-x86_64-alpine.img" \
    --size-mib 8192 --output "$DSH_VM/rootfs.img" &&
  chmod 600 "$DSH_VM/rootfs.img"
fi
```

### 1.2 在镜像中安装 DSH

为加快速度，选择在宿主机中运行 npm install，这样 Guest 中只需运行已安装的 DSH JS。

```bash
(
  set -eu
  : "${DSH_VM:=$HOME/.local/share/starry-dsh}"
  mkdir -p "$DSH_VM/npm" "$DSH_VM/mnt"
  cd "$DSH_VM/npm"
  cat > package.json <<'JSON'
{
  "private": true,
  "dependencies": {
    "@deepseek-ai/dsh": "0.3.0-alpha.1"
  }
}
JSON
  npm install --ignore-scripts --no-audit --no-fund \
    --os=linux --cpu=x64 --libc=musl
  test -f node_modules/@deepseek-ai/dsh/lib/bin.js
  test -f node_modules/node-addon-require-builtin-linux-x64-musl/prebuilt/linux-x64-musl-napi-v9.node

  mount -o loop "$DSH_VM/rootfs.img" "$DSH_VM/mnt"
  trap 'umount "$DSH_VM/mnt"' EXIT
  install -d "$DSH_VM/mnt/opt/dsh"
  cp -a package.json package-lock.json node_modules "$DSH_VM/mnt/opt/dsh/"
)
```

如果收到 npm 的 Unsupported engine 警告，不必理会，这是因为宿主机的 Node 版本较低，而执行 DSH 是在 Guest 中，它的 Node 版本是合适的（见 2.1 节）。

### 1.3 准备 QEMU 配置

在宿主机执行以下命令，将 QEMU 配置写入 `$DSH_VM/qemu-x86_64.toml`。值得注意的是：
- 得益于宿主机和 Guest 的架构一致（都是 x86_64），可以使用 KVM 硬件虚拟化功能（只要宿主机支持），避免经过 QEMU 进行指令的翻译；
- `disk0` 的 `file=rootfs.img` 是占位值，启动时将被替换为 `--rootfs` 参数指定的路径。
- 转发 3080 端口，以便访问 DSH Web。

```bash
cat > "$DSH_VM/qemu-x86_64.toml" <<'TOML'
args = [
  "-machine", "q35,accel=kvm:tcg",
  "-nographic",
  "-m", "2G",
  "-device", "nvme,drive=disk0,serial=tgoskits,max_ioqpairs=64,msix_qsize=65",
  "-drive", "id=disk0,if=none,format=raw,file=rootfs.img",
  "-device", "virtio-net-pci,netdev=net0",
  "-netdev", "user,id=net0,hostfwd=tcp:127.0.0.1:3080-10.0.2.15:3080",
]
uefi = true
to_bin = true
timeout = 0
fail_regex = ['(?i)\bpanic(?:ked)?\b']
TOML
```

### 1.4 启动 QEMU

如果未定义 `DSH_VM` 环境变量：

```bash
: "${DSH_VM:=$HOME/.local/share/starry-dsh}"
```

启动！

```bash
cargo xtask starry qemu --preset qemu-x86_64 \
  --qemu-config "$DSH_VM/qemu-x86_64.toml" \
  --rootfs "$DSH_VM/rootfs.img" \
  --rootfs-write-policy persist
```

## 2. Guest 启动 DSH Web

### 2.1 安装依赖（仅在首次启动 Guest 时运行！）

```sh
apk add --no-cache nodejs icu-data-full bash
node --version
node /opt/dsh/node_modules/@deepseek-ai/dsh/lib/bin.js --version
```

下列指令把启动参数保存为 `dsh-web`：

```sh
cat > /usr/bin/dsh-web <<'SH'
#!/bin/sh
set -e
export DSH_HOME=/root/.dsh
mkdir -p -m 700 "$DSH_HOME"

exec node /opt/dsh/node_modules/@deepseek-ai/dsh/lib/bin.js web \
  --no-open --host 10.0.2.15 --port 3080 \
  --public-url http://127.0.0.1:3080/
SH
chmod 755 /usr/bin/dsh-web
```

### 2.2 启动 DSH

```sh
dsh-web
```