# SAI ABACUS beta15 原名升级

保留 `abacus/3.11.0-beta15-auto`。4V100、16V100 和 8V100V0 使用带 LibRI GPU 的新构建，DSPRHBM 保持旧 CPU 目录和依赖。保留旧构建以便回退。A100 未列入此次验收。

## 使用

管理员切换后，在新 Slurm 作业内加载原模块，用集群的 mpirun 启动 abacus。

```bash
module use /opt/modules/modulefiles/apps
module load abacus/3.11.0-beta15-auto
```

在已有的 LCAO 杂化泛函算例中设置以下选项。

```text
basis_type lcao
device gpu
device_exx gpu
```

上游默认 `device_exx cpu`。单独设置 `device gpu` 时精确交换张量收缩仍可走 CPU。`device_xc gpu` 独立控制 Libxc。小算例只核对正确性和执行路径，无法据此推断大体系的加速比。

## 管理员升级

请安排在作业切换窗口执行。先核对交接清单的 SHA-256。整个目录需保留，包括 previous、镜像、证据和清单。安装器校验旧版四个二进制和模块，写入三个独立 GPU 前缀并逐文件核验，再原子替换同名模块。遇到未知的现有内容即停止。现有进程继续使用加载时的环境。

```bash
cd /org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1
sha256sum -c SHA256SUMS
bash install.sh --check
bash install.sh --install
bash install.sh --verify
```

确认四个分区上的 `ABACUS_ROOT`，在 GPU 上以以上设置运行 HSE 算例。GPU 前缀为 `/opt/apps/abacus/abacus-release-v3.11.0-beta15-ge592db8e9651-rd8d7fe11ff7b-d024c69bee0af/<PARTITION>`，DSPRHBM 指向 `/opt/apps/abacus/abacus-release-v3.11.0-beta15-ge592db8e9651-r0c1edb01046c/DSPRHBM`。

## 管理员回退

在切换窗口恢复原模块，保留两版二进制。核对恢复后的哈希为 `976e23971ffe126894cca8fbd8783ffbe1d35ddb74ad6a34981b8d82db50ed62`。新作业请从干净环境加载原模块，并删除 `device_exx gpu` 或改为 `device_exx cpu`。

```bash
cd /org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1
bash install.sh --rollback
sha256sum /opt/modules/modulefiles/apps/abacus/3.11.0-beta15-auto
```
