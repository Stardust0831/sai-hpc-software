# SAI 的 ABACUS beta15 GPU 精确交换版本

本包并行安装到独立版本目录。它适用于 4V100、16V100、8V100V0，不修改旧版模块或默认版本。DSPRHBM 继续使用原模块。A100 未列入此次验收。

## 使用

管理员安装完成后，在匹配的 Slurm 作业内加载模块，用集群的 mpirun 启动 abacus。

```bash
module use /opt/modules/modulefiles/apps
module load abacus/3.11.0-beta15-libri-gpu-auto
```

在已有的 LCAO 杂化泛函算例中设置以下选项。

```text
basis_type lcao
device gpu
device_exx gpu
```

上游默认 `device_exx cpu`。只写 `device gpu` 时，LCAO 精确交换张量收缩仍可在 CPU 上执行。`device_xc gpu` 独立选择 Libxc 的 GPU 路径。小算例用于核对正确性与执行路径，不能据此推断大体系的加速比。

## 管理员安装

先核对交接清单的 SHA-256，再依次执行下列命令。需要保留整个包，包括镜像和验收证据。安装脚本只把运行时文件和独立模块放到系统目录，遇到不同内容会拒绝覆盖。

```bash
cd /org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1
sha256sum -c SHA256SUMS
bash install.sh --check
bash install.sh --install
bash install.sh --verify
```

新模块名为 `abacus/3.11.0-beta15-libri-gpu-auto`，依赖集群的 Libxc 7.2.1 CUDA 版本及镜像内置的 LibDDLA。安装后请在三个分区分别确认模块和 `abacus --info`，并用上述参数运行 HSE 算例。

## 回退

在新的作业中恢复旧版模块。请同步删除输入中的 `device_exx gpu` 或改成 `device_exx cpu`。

```bash
module unload abacus/3.11.0-beta15-libri-gpu-auto
module load abacus/3.11.0-beta15-auto
```
