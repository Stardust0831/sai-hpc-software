# SAI ABACUS beta15 in-place upgrade qualification

Qualification as of December 16, 2026 at 19:33 China Standard Time.

The same module name passed private native rehearsals on all three V100 partitions. The public module still points to the previous build. An administrator must review the 4V100 performance results and approve the switch.

## Private trial

In a fresh Slurm allocation with project access, load the private module and check that the GPU path contains `admin-v100-r1-rehearsal/physical`. After the administrator switch, load `abacus/3.11.0-beta15-auto` as usual.

```bash
module use /org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1-rehearsal/modules
module load abacus/3.11.0-beta15-auto
command -v abacus
```

Set these options in an existing LCAO hybrid input. The upstream default is `device_exx cpu`. The separate `device_xc gpu` option selects GPU Libxc.

```text
basis_type lcao
device gpu
device_exx gpu
```

## Builds and measurements

Source [v3.11.0-beta15](https://github.com/deepmodeling/abacus-develop/commit/e592db8e9651bd2eb69a571c3cc9728418f03267) · [LibRI v0.3.0.0](https://github.com/abacusmodeling/LibRI/commit/589f6f8c6df3916575a1ba41e840de919d40d345) · [LibDDLA v0.0.7](https://github.com/userchba/LibDDLA/commit/0a65e570d3d3bc70e4d53a7e992b2de60abc884c) · Libxc 7.2.1 CUDA.

Controller [7883c6ee](https://github.com/Stardust0831/sai-hpc-software/commit/7883c6ee4cd3b37796c51d2c4978ed8bf86aa76c) · Installer [0f9b2fc2](https://github.com/Stardust0831/sai-hpc-software/commit/0f9b2fc2dac54af4671843836e6b2419b8d51259) · Recipe SHA-256 `d8d7fe11ff7beffa008633788975844168d655cb9b6e4d03c3181db1e45f0bbb`.

| Partition | Build | Two-node smoke | GPU features | PW / HSE / DeePKS | Single-GPU trace | Private native rehearsal |
|---|---|---|---|---|---|---|
| 16V100 | 3692341 | 3695522 | 3695525 | 3695543 / 3695556 / 3695616 | 3692391 | 3696376 |
| 4V100 | 3692342 | 3695656 | 3695803 | 3695821 / 3695854 / 3695861 | 3692393 | 3696377 (passed) |
| 4V100 retest | 3692342 | same | same | 3695874 / 3695894 / 3696001 | same | same |
| 8V100V0 | 3692343 | 3695641 | 3695652 | 3695666 / 3695801 / 3695857 | 3692395 | 3696378 |

The single-GPU Nsight Systems traces on each partition recorded 240 LibDDLA variable-batch GEMM kernels with GPU exchange and zero with CPU exchange. Maximum CPU/GPU differences were 1.251e-12 eV in energy, 2.001e-10 eV/Å in forces and 0 kbar in stress. Other inputs were identical. Independent PBE, LDA and HSE Libxc checks passed. These small cases establish execution and numerical agreement. They cannot establish a large-system speedup.

The native rehearsal uses two nodes with one GPU each per partition for PW, HSE, DeePKS, cuSOLVERMp, NCCL, LibRI CPU and LibRI GPU. Checks cover the native executable, private LibDDLA, Libxc, effective inputs, SCF convergence, energies and module unload.

All 21 cases passed. The maximum reference energy error was below 7.14e-8 eV against a 1e-5 eV tolerance. Native LibRI CPU/GPU differences were 2.27e-13, 1.02e-12 and 7.96e-13 eV on 16V100, 4V100 and 8V100V0 respectively. Each loaded its own LibDDLA and recorded `device_exx gpu` for the GPU arm.

## Performance and publication limits

Median summed SCF iteration times relative to `abacus/v3.9.0.26-sm70-auto` were 0.839, 1.079, 0.700 on 16V100 and 0.859, 0.985, 0.743 on 8V100V0 for PW, HSE and DeePKS respectively. The 4V100 retest recorded 0.901, 1.589, 0.567. HSE exceeds the 1.10 limit.

The original 4V100 HSE timing was 0.89 / 0.55 s. The single retest gave 0.89 / 0.56 s. Effective settings were `device cpu` and `device_exx cpu`. Job 3672222 for the previous beta15 also measured 0.89 / 0.55 s. The gap predates the new GPU path. Automatic publication remains blocked.

Job 3696408 compared the two native beta15 builds on 4v100n[09,24] with the exact CPU HSE inputs of 3695894 and one single-threaded rank per node. One warmup pair preceded three alternating pairs. All runs converged in 49 iterations with an energy spread of 5.69e-13 eV or less. Median summed SCF times were 0.88 s for the new build and 0.89 s for the previous one, a ratio of 0.989 below 1.10. Median wall times were 2.166 s and 2.116 s respectively, a ratio of 1.024. The first warmup took 4.68 s of SCF time on the previous build and 0.89 s on the new one. Both warmups were excluded. Native rehearsal 3696377 ran concurrently on the same nodes. No regression above 10% was observed in this comparison. Shared load and the different baseline preclude a speedup claim or clearance of the automatic 3.9 gate.

## Versions and rollback

The SIF SHA-256 digests are listed below.

- 16V100 `ae608f9f70e36e6b09220867490328b63e9d7831a0b984c38638e2aaa55366a7`
- 4V100 `56e4fac606ebc0414edc836773e58f63c6ffe45eaf427c38913d5807bd270480`
- 8V100V0 `e536a4e1bfcaf5c7788d6727d6addd71eb292080d1f2ef744340202c3e93eb1b`

The same-name module was switched, rolled back to the original bytes, then switched again under a private root. The previous SHA-256 was `976e23971ffe126894cca8fbd8783ffbe1d35ddb74ad6a34981b8d82db50ed62` and the new digest is `711902ac489c362ff5d39063b2f9004d6220d1b33c0738fedb323723ab76cdba`.

DSPRHBM keeps its original CPU executable, LibRI 2.1.1 and CPU Libxc 7.2.1. Job 3695809 hit an undefined LD_PRELOAD in Lmod during unload. After initialization, 3695850 passed the original path, checksum, loader and unload checks. The CPU build was checked for compatibility and left intact.

## Failures and recovery

- Job 3690651 failed the post-link version check because CMake treated zeros in 3.0.0 as false. A build-overlay fix to version extraction passed 3691208 and trace 3691939.
- Both calculations in 3692033 converged. The checker looked for INPUT. A read-only recheck with INPUT.info found a 2.27e-13 eV difference. The failed record was retained and every GPU target rebuilt under the corrected recipe.
- On 16v100n[09,11], job 3695482 reported UCX `Transport retry count exceeded on mlx5_2:1/IB`. The same image passed 3695522 on 16v100n[49-50]. This observation does not establish a partition-wide failure.

## Future builds

[Draft #2](https://github.com/Stardust0831/sai-hpc-software/pull/2) requires `ENABLE_LIBRI_GPU=ON` for development, prerelease and release GPU recipes and preserves the CPU path. Regular builds keep Libxc 7.0.0. This beta15 deployment selects 7.2.1 explicitly. Upstream adoption is still required for production workflows. A100 was not exercised.

The development build `da61dd59` passed independent private qualification on 16V100. Jobs 3695489, 3696037, 3696044, 3696085, 3696322 and 3696382 covered the build, communication, GPU features, PW, HSE and DeePKS respectively. The unpublished image has SHA-256 `043568a10f5ccb684805d312406f3f9002456b54ed9365b988dc4e95bb96cc28`.

The VM suite at `0f9b2fc2` had 1,517 passes and 90 skips out of 1,607. The local ABACUS suite had 174 passes and 8 skips out of 182, including Tcl module selection checks.

## Administrator handoff

`/org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1`

In the package, `verified` covers SIF science and native export. The original image records and 4V100 automatic publication failure are preserved. Follow the [administrator instructions](README.md) to verify the manifest and prerequisites first. Switch only after administrator approval and then run `--verify`. Use `--rollback` to restore the previous module and retain both builds.

The handoff package includes the following evidence.

- `private-install-acceptance.json` Seven native cases on each GPU partition and rollback
- `evidence/audit-native.json` Effective inputs, loader and accounting records
- `evidence/verified-4v100.json` Both original performance outcomes and scientific checks
- `evidence/bench-original-4v100-hse.json` Previous beta15 versus 3.9
- `evidence/native-pair-4v100.json` All eight native beta15 runs, timings and output digests
- `evidence/private-switch.json` Same-name rollback and reinstallation
