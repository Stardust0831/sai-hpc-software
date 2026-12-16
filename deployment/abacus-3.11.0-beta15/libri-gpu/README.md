# In-place SAI ABACUS beta15 module upgrade

Keep `abacus/3.11.0-beta15-auto`. Use the new LibRI GPU build on 4V100, 16V100 and 8V100V0. Keep the original CPU prefix and dependencies on DSPRHBM. Retain the old binaries for rollback. A100 is outside this qualification.

## Usage

After the administrator switch, load the same module in a fresh Slurm job and launch abacus with the site mpirun.

```bash
module use /opt/modules/modulefiles/apps
module load abacus/3.11.0-beta15-auto
```

Use the following settings in an existing LCAO hybrid functional case.

```text
basis_type lcao
device gpu
device_exx gpu
```

The upstream default is `device_exx cpu`. Setting only `device gpu` may leave exact exchange contractions on the CPU. The independent `device_xc gpu` setting selects GPU Libxc. These small cases check correctness and execution paths. They do not establish a speedup for larger systems.

## Administrator upgrade

Use a job changeover window. Check the handoff manifest SHA-256 first. Retain the entire directory, including previous, images, evidence and manifests. The installer checks the four previous binaries and module, stages and verifies all files under three new GPU prefixes, then atomically replaces the same module. It stops on unrecognized content. Existing processes keep their loaded environments.

```bash
cd /org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1
sha256sum -c SHA256SUMS
bash install.sh --check
bash install.sh --install
bash install.sh --verify
```

Check `ABACUS_ROOT` on all four partitions and run an HSE case with the settings above on the GPU partitions. The GPU prefix is `/opt/apps/abacus/abacus-release-v3.11.0-beta15-ge592db8e9651-rd8d7fe11ff7b-d024c69bee0af/<PARTITION>`. DSPRHBM uses `/opt/apps/abacus/abacus-release-v3.11.0-beta15-ge592db8e9651-r0c1edb01046c/DSPRHBM`.

## Administrator rollback

Restore the original module in a changeover window and keep both builds. Check the restored hash against `976e23971ffe126894cca8fbd8783ffbe1d35ddb74ad6a34981b8d82db50ed62`. For new jobs, load the module in a clean environment and remove `device_exx gpu` or change it to `device_exx cpu`.

```bash
cd /org/org-open-sai/proj-sai-hpc-software/tasks/abacus-beta15-libri-20261216/admin-v100-r1
bash install.sh --rollback
sha256sum /opt/modules/modulefiles/apps/abacus/3.11.0-beta15-auto
```
