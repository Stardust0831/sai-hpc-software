# ABACUS beta15 with GPU exact exchange on SAI

This package installs alongside the existing version on 4V100, 16V100 and 8V100V0. It leaves the old module and default version unchanged. Keep the original module on DSPRHBM. A100 is outside this qualification.

## Usage

After administrator installation, load the module in a matching Slurm allocation and launch abacus with the site mpirun.

```bash
module use /opt/modules/modulefiles/apps
module load abacus/3.11.0-beta15-libri-gpu-auto
```

Use the following settings in an existing LCAO hybrid functional case.

```text
basis_type lcao
device gpu
device_exx gpu
```

The upstream default is `device_exx cpu`. Setting only `device gpu` may leave LCAO exact exchange contractions on the CPU. The independent `device_xc gpu` setting selects GPU Libxc. The small cases check correctness and execution paths. They do not establish a speedup for larger systems.

## Administrator installation

Check the SHA-256 of the handoff manifest, then run the commands below in order. Keep the full package, including images and qualification evidence. The installer places only runtime files and a separate module in system directories and refuses to overwrite different content.

```bash
cd /org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1
sha256sum -c SHA256SUMS
bash install.sh --check
bash install.sh --install
bash install.sh --verify
```

The new module is `abacus/3.11.0-beta15-libri-gpu-auto`. It uses the site's Libxc 7.2.1 CUDA build and the bundled LibDDLA. After installation, check the module and `abacus --info` on all three partitions and run an HSE case with the settings above.

## Rollback

Select the previous module for new jobs. Remove `device_exx gpu` from the input or change it to `device_exx cpu`.

```bash
module unload abacus/3.11.0-beta15-libri-gpu-auto
module load abacus/3.11.0-beta15-auto
```
