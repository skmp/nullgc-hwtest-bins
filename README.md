# nullgc-hwtest-bins

Prebuilt [nullGC](https://github.com/skmp/nullGC) hw-tests DOLs. nullGC has them as a submodule at `hw-tests/bins`, so its ctest can run the `hw_*` tests without a PowerPC cross compiler.

| File | Source |
|---|---|
| `smoke_*.dol`, `ext_*.dol` | `hw-tests/tests/smoke_*.S`, `ext_*.S`, the phase 1 tests |
| `int_*.dol` | integer arithmetic, logic, compares, divides, traps |
| `ls_*.dol` | loads/stores, FP loads/stores, cache ops, locked cache and DMA |
| `br_*.dol` | branches, CR ops |
| `sys_*.dol` | exceptions, rfi, decrementer, SPRs, time base |
| `fp_*.dol` | scalar FP and FPSCR |
| `ps_*.dol` | paired singles, psq quantization, HID2 gating |
| `pi_*`, `vi_*`, `si_*`, `exi_*`, `dsp_*`, `ai_*`, `di_*`, `boot_*` `.dol` | phase 3 hardware blocks (interrupts, video timing and XFB, pads, EXI devices, DSP/ARAM, audio, disc drive, HLE disc boot) |
| `di_read.gcm`, `boot_disc.gcm` | disc images of the `//ngc-gcm` tests, built by `hw-tests/tools/mkgcm.py` with the hw-tests apploader |

## How they are made

From a nullGC checkout, on Ubuntu 24.04 with `gcc-powerpc64-linux-gnu` (13.x) and python3:

    scripts/update_hwtest_bins.sh

It builds `hw-tests/` (crt0 + test body, linked by `gc.ld`, then `tools/elf2dol.py`) in a temp dir and copies the DOLs here. Then commit here and bump the submodule in nullGC.

The build is reproducible: the same toolchain gives byte-identical DOLs from any checkout path. nullGC's CI job `hwtest-bins-fresh` rebuilds them and fails if they differ from the submodule.

The ELFs are not kept. The DOLs hold only the loaded sections, and the result block layout is in `hw-tests/test.h`.
