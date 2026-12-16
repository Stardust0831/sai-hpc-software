# SAI ABACUS beta15 同名升级验收

验收截至北京时间 2026 年 12 月 16 日 19:33。

三个 V100 分区的同名模块已在项目私有目录完成原生演练。公共模块仍指向旧版。切换需管理员评估 4V100 的性能结果并批准。

## 试用

在有项目权限的全新 Slurm 作业内加载私有模块，核对 GPU 路径包含 `admin-v100-r1-rehearsal/physical`。管理员切换后只需按原方式加载 `abacus/3.11.0-beta15-auto`。

```bash
module use /org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1-rehearsal/modules
module load abacus/3.11.0-beta15-auto
command -v abacus
```

在已有 LCAO 杂化泛函输入中指定以下参数。上游默认 `device_exx cpu`，`device_xc gpu` 单独控制 Libxc。

```text
basis_type lcao
device gpu
device_exx gpu
```

## 构建与实测

源代码 [v3.11.0-beta15](https://github.com/deepmodeling/abacus-develop/commit/e592db8e9651bd2eb69a571c3cc9728418f03267) · [LibRI v0.3.0.0](https://github.com/abacusmodeling/LibRI/commit/589f6f8c6df3916575a1ba41e840de919d40d345) · [LibDDLA v0.0.7](https://github.com/userchba/LibDDLA/commit/0a65e570d3d3bc70e4d53a7e992b2de60abc884c) · Libxc 7.2.1 CUDA.

控制器 [7883c6ee](https://github.com/Stardust0831/sai-hpc-software/commit/7883c6ee4cd3b37796c51d2c4978ed8bf86aa76c) · 部署脚本 [0f9b2fc2](https://github.com/Stardust0831/sai-hpc-software/commit/0f9b2fc2dac54af4671843836e6b2419b8d51259) · 配方 SHA-256 `d8d7fe11ff7beffa008633788975844168d655cb9b6e4d03c3181db1e45f0bbb`。

| 分区 | 构建 | 双节点冒烟 | GPU 功能 | PW / HSE / DeePKS | 单卡内核追踪 | 同名原生演练 |
|---|---|---|---|---|---|---|
| 16V100 | 3692341 | 3695522 | 3695525 | 3695543 / 3695556 / 3695616 | 3692391 | 3696376 |
| 4V100 | 3692342 | 3695656 | 3695803 | 3695821 / 3695854 / 3695861 | 3692393 | 3696377 (已通过) |
| 4V100 复测 | 3692342 | 同上 | 同上 | 3695874 / 3695894 / 3696001 | 同上 | 同上 |
| 8V100V0 | 3692343 | 3695641 | 3695652 | 3695666 / 3695801 / 3695857 | 3692395 | 3696378 |

三分区单卡 Nsight Systems 跟踪均记录到 GPU 精确交换 240 次 LibDDLA 变批量 GEMM 内核、CPU 对照 0 次。CPU/GPU 最大差为能量 1.251e-12 eV、力 2.001e-10 eV/Å、应力 0 kbar。两组的其余输入相同。PBE、LDA 和 HSE 的独立 Libxc 检查均通过。小体系可验证路径和数值一致性，无法由此推断大体系加速比。

原生演练在每个分区使用两节点、每节点一张 GPU，运行 PW、HSE、DeePKS、cuSOLVERMp、NCCL、LibRI CPU 和 LibRI GPU 七例。逐项检查原生二进制、私有 LibDDLA、Libxc、有效输入、SCF 收敛、能量和卸载。

三分区共 21 例通过，最大参考能量误差 7.14e-8 eV 以下，验收限值为 1e-5 eV。16V100、4V100 和 8V100V0 上原生 LibRI CPU/GPU 能差依次为 2.27e-13、1.02e-12 和 7.96e-13 eV。三处均从各自前缀加载 LibDDLA，并在 GPU 对照中实际读回 `device_exx gpu`。

## 性能与发布限制

按各次 SCF 迭代时间之和的中位数与系统 `abacus/v3.9.0.26-sm70-auto` 比较，PW、HSE、DeePKS 比值在 16V100 为 0.839、1.079、0.700，在 8V100V0 为 0.859、0.985、0.743。4V100 复测为 0.901、1.589、0.567，HSE 超过 1.10 门槛。

4V100 原测 HSE 为 0.89 / 0.55 秒，唯一复测为 0.89 / 0.56 秒。实际参数为 `device cpu`、`device_exx cpu`。旧版 beta15 的 3672222 也测得 0.89 / 0.55 秒。性能差异已经存在，暂不能归因于新 GPU 路径。原始发布判定仍为失败。

4V100 作业 3696408 直接比较新旧 beta15 原生程序。使用与 3695894 完全相同的 CPU HSE 输入，在 4v100n[09,24] 每节点一进程、每进程一线程。预热一对后交替测三对，所有计算均在 49 步收敛，能量最大差小于 5.69e-13 eV。新旧 SCF 时间中位数分别为 0.88 和 0.89 秒，比值 0.989，低于 1.10。总用时中位数分别为 2.166 和 2.116 秒，比值 1.024。首次预热的旧版 SCF 用时 4.68 秒、新版 0.89 秒，两次预热都未计入中位数。同期原生演练 3696377 在相同节点运行，节点有共享负载。这次对照未观察到超过 10% 的回退，不能据此宣称加速或解除对 3.9 的自动发布限制。

## 版本与回退

三个镜像的 SHA-256 如下。

- 16V100 `ae608f9f70e36e6b09220867490328b63e9d7831a0b984c38638e2aaa55366a7`
- 4V100 `56e4fac606ebc0414edc836773e58f63c6ffe45eaf427c38913d5807bd270480`
- 8V100V0 `e536a4e1bfcaf5c7788d6727d6addd71eb292080d1f2ef744340202c3e93eb1b`

同名模块在私有根目录先切换、回退到原文件，再重新切换。旧版 SHA-256 为 `976e23971ffe126894cca8fbd8783ffbe1d35ddb74ad6a34981b8d82db50ed62`，新版为 `711902ac489c362ff5d39063b2f9004d6220d1b33c0738fedb323723ab76cdba`。

DSPRHBM 继续使用原 CPU 二进制、LibRI 2.1.1 和 CPU Libxc 7.2.1。3695809 在卸载时遇到 Lmod 读取未定义的 LD_PRELOAD，初始化后 3695850 核对原路径、哈希、链接和卸载均通过。CPU 只做兼容检查，未重编。

## 既往失败和恢复

- 3690651 链接后因 CMake 误判 3.0.0 中两个零，版本检查失败。仅修构建目录中的版本提取，3691208 和追踪 3691939 通过。
- 3692033 的两组计算均已收敛，检查器误读 INPUT。改为 INPUT.info 后只读复核差值 2.27e-13 eV。保留原失败，并按修订后的配方全部重编。
- 16V100 作业 3695482 在 16v100n[09,11] 报 UCX `Transport retry count exceeded on mlx5_2:1/IB`，同镜像改在 16v100n[49-50] 的 3695522 通过。未据此认定整个分区故障。

## 后续构建

[草稿 #2](https://github.com/Stardust0831/sai-hpc-software/pull/2) 在开发、预发布和正式版 GPU 配方统一要求 `ENABLE_LIBRI_GPU=ON`，保留 CPU 路径。常规版本保留 Libxc 7.0.0，beta15 显式选择 7.2.1。需上游采纳后才会作用于正式流水线。A100 未实测。

开发版 `da61dd59` 在 16V100 的独立私有验证通过，作业 3695489、3696037、3696044、3696085、3696322、3696382 分别覆盖构建、通信、GPU 功能、PW、HSE、DeePKS。镜像未发布，SHA-256 为 `043568a10f5ccb684805d312406f3f9002456b54ed9365b988dc4e95bb96cc28`。

VM 在 `0f9b2fc2` 上执行 1607 项，1517 通过、90 跳过。本地 ABACUS 182 项，174 通过、8 跳过，包含 Tcl 模块选择检查。

## 管理员交接

`/org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1`

包内 `verified` 仅说明 SIF 科学验收和原生导出通过。原始镜像记录与 4V100 自动发布失败同时保留。请按 [管理员说明](README.zh.md) 先检查清单与安装前置条件。只有管理员批准后才可切换并执行 `--verify`。可用 `--rollback` 恢复原名旧模块并保留两版构建。

交接包内的证据入口如下。

- `private-install-acceptance.json` 三分区七例原生验收及回退
- `evidence/audit-native.json` 有效参数、动态库和作业记录
- `evidence/verified-4v100.json` 两轮原始门槛结果和科学验收
- `evidence/bench-original-4v100-hse.json` 旧版 beta15 的 3.9 对照
- `evidence/native-pair-4v100.json` 新旧 beta15 八次原生运行、耗时与输出摘要
- `evidence/private-switch.json` 同名模块回退和再切换
