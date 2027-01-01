# vortex-toolchain-prebuilt

Prebuilt binaries (LLVM, POCL, chipStar, libc/libcrt, riscv-gnu-toolchain,
verilator, yosys, sv2v, sta, CIRCT, Foldsim, Beacon, the Khronos Vulkan loader, and optionally SLASH) for the [Vortex GPGPU](https://github.com/vortexgpgpu/vortex).
Pulled by `ci/toolchain_install.sh` from the Vortex repo via the
`TOOLCHAIN_REV` tag pin.

## Installation

    $ git clone --depth=1 https://github.com/vortexgpgpu/vortex-toolchain-prebuilt.git

Or use the Vortex repo's installer (recommended):

    $ cd vortex && ./configure && cd build && ./ci/toolchain_install.sh --all

## Releases

### v3.0.19 (2027-01-01)

v3.0.18 with Yosys 0.72 and a Foldsim discovery fix. Changed bundles, on `ubuntu/focal` and `rhel/9`: `yosys` and `foldsim`.
Every other bundle is byte-identical to v3.0.18 (`547e2fd`).

- **Yosys**: `YosysHQ/yosys` `v0.72` @ `fef57373c` (v3.0.18's was 0.69, `9f75ca1f9`). It carries the yosys-slang frontend at `2cfcfbe` (slang `v12.1`). `yosys -V` prints `Yosys 0.72 (git sha1 fef57373c, ...)`.
  - It includes `abacb703` (YosysHQ/yosys#6459), the fix for multithreaded `opt_clean` racing after `opt_hier` (YosysHQ/yosys#6418). Vortex's unique-module flow therefore runs multithreaded again, without `YOSYS_MAX_THREADS=1`.
  - Two changes need flow updates, which land in Vortex together with this pin:
    - `write_rtlil` writes interned names (`module $pub@N`) unless `-readable` is passed.
    - `read_verilog` stops a generate loop whose variable passes `-unroll-limit` (4000 by default).
  - Built without Tcl, readline or editline. v3.0.18's was built without readline and editline but with Tcl. The bundle no longer needs `libtcl8.6`; it needs `libffi.so.8`, `libz`, `libstdc++` and `libgcc_s`.
  - Static `libyosys`, with the bundled fmt, toml++ and boost regex.
  - The same `bin/` as v3.0.18: `yosys`, `yosys-abc`, `yosys-config`, `yosys-filterlib`, `yosys-smtbmc` and `yosys-witness`. `sn`, yosys-slang's standalone netlist tool, is left out because no flow runs it.
  - `share/yosys` changes in three places: it gains `fabulous/cells_bb.v`; in the plugin headers, `kernel/hashcons{,_impl}.h` replaces `kernel/binding.h`.
- **Foldsim**: `orcaslab/foldsim` @ `521b622`, which is v3.0.18's `7af95e95b` plus one commit. Its Beacon submodule is at `34a5c2b`, as in v3.0.18. `share/foldsim/REVISIONS` reads `foldsim 521b622 (beacon submodule 34a5c2b, pin 63b0c55)`. `foldsim-opt --version` prints `CIRCT 2e9d2577b` and `foldsim 521b622…`.
  - Discovery keeps every class under one parent class, as nest mode requires. A module whose instances sit in instances of different classes is no longer a class, and `discovery.json` gives the reason. Before the fix, compose rejected the design: "nest: the instances of ... have parents of different classes". Vortex's folded 2-socket `fullgpu64` image hit this with `VX_fp_rcp`: six instances in the sockets' ray-tracing cores and one in the geometry setup.
  - The same files as v3.0.18.
- **Beacon** and **CIRCT** are unchanged (Beacon `34a5c2b`, CIRCT `2e9d2577b`). CIRCT was Foldsim's build dependency: v3.0.18's per-OS builds.
- How it was built: as v3.0.18, GCC from an OS sysroot.
  - `ubuntu/focal`: Ubuntu 22.04 sysroot, GCC 11.4.0, glibc 2.35.
  - `rhel/9`: AlmaLinux 9 sysroot, GCC 11.5.0, glibc 2.34.
  - Yosys: CMake 3.31, Ninja, release.
  - Packed by `ci/toolchain_prebuilt.sh --foldsim --yosys`.
- Checks, on each OS:
  - Every archive tests intact (`bzip2 -t`).
  - GLIBC maxima over every ELF: 2.35 (`ubuntu/focal`) and 2.34 (`rhel/9`).
  - `yosys`, `foldsim-opt` and `beacon-opt` run under the OS sysroot's own loader and libraries (`ld-linux-x86-64.so.2 --library-path`) and print the revisions above.
  - Yosys, under the loader: `read_slang` and `synth` of a small design, with ABC run through the loader too.
  - `foldsim` and `fsim` answer `--help`.
  - Foldsim discover and compose, on a small design with a module in two class instances and in the top: this bundle composes it (`Socket x2, Top_model x1`). As negative controls, v3.0.18's fails in compose, and a copy of this bundle without `foldsim-opt` fails too.
  - Foldsim `check-foldsim` on `521b622` (a host build of the same source, lit 23.1.8, Verilator 5.050): 424 passed, 70 unsupported, 0 failed. 69 of the unsupported tests need the `profile` or `hbm-lanes` build options, which are off by default.
  - Vortex master (`c80fba174`), XLEN 32, with v3.0.18's other bundles and these:
    - rtlsim `sgemm` on `SIM_TOOL=fsim` gives instrs=330752 and cycles=511097, the same as Verilator on the same tree.
    - The negative control `ctl_tex_desc_csr-late-latch` fails on fsim, as it must, by the RTL's assertion (`[1515] %Error: VX_tex_desc.sv:609: Assertion failed ... a resolved head changed or left before it fired`).
  - Yosys 0.72 on Vortex's ASIC gate, against 0.69 on the same RTL:
    - Fmax moved -1.4 % to +1.5 % and area -1.7 % to +0.6 % over core_simt, fpu_block, tcu_fedp, tex, cache, tfu and raster.
    - fpu_block's unique-module synthesis ran multithreaded five times, with byte-identical netlists and no crash.
    - The `opt_clean` repro that crashed 0.69 in one run of six ran 12 of 12 clean.

### v3.0.18 (2026-12-31)

v3.0.17 with the Foldsim and Beacon bundles refreshed. Changed bundles, on `ubuntu/focal` and `rhel/9`: `foldsim` and `beacon`.
Every other bundle is byte-identical to v3.0.17 (`bc29636`).

- **Foldsim**: `orcaslab/foldsim` `main` @ `7af95e95b`, built with its Beacon submodule at `34a5c2b`, not at the commit it pins (`63b0c55`). `34a5c2b` is `63b0c55` plus `beacon-interface-check`. `share/foldsim/REVISIONS` records this: `foldsim 7af95e95b (beacon submodule 34a5c2b, pin 63b0c55)`. `foldsim-opt --version` prints `CIRCT 2e9d2577b` and `foldsim 7af95e95b`.
  - New since v3.0.13's `d924708d0`: fsim's CPU backend builds the wide classes (XLEN 64, 32 lanes) in minutes.
    - A `comb.replicate` wider than 64 bits is one negation.
    - `foldsim-merge-bit-slices` merges per-bit logic back into words before arcilator.
    - The batched backend's lockstep test walks port-word tables.
    - A class holding an integer wider than 4096 bits is optimized without SLP vectorization.
  - 205 files: v3.0.16's 199, plus `bin/beacon_devices.py`, `bin/calibrations/{devices,kv260_learned,kv260_region,kv260_timing}.json` and `share/foldsim/REVISIONS`.
- **Beacon**: `orcaslab/beacon` `main` @ `34a5c2b`, built on CIRCT `2e9d2577b` (v3.0.16's was `bf6d2b5ac` on CIRCT `90c5fd313`). `beacon-opt --version` prints `CIRCT 2e9d2577b` and `beacon 34a5c2b45`.
  - New: `beacon-interface-check`, the structural check of Vortex's `xilinx_interface_check.tcl` on the CIRCT netlist. The request ports of the container modules' instances, and of their direct children, must be driven from a register, a memory read or a constant. Each failure is named by the module holding the combinational logic.
  - The same 14 files as v3.0.16.
- **CIRCT** is unchanged (`2e9d2577b`, since v3.0.13). It was built again for each OS only as Foldsim's and Beacon's build dependency.
- How it was built:
  - Without containers: GCC from an OS sysroot (`--sysroot`), with the OS's own binutils and libraries. `ubuntu/focal` uses an Ubuntu 22.04 sysroot (GCC 11.4.0, glibc 2.35), as every focal bundle since v3.0.9. `rhel/9` uses an AlmaLinux 9 sysroot (GCC 11.5.0, glibc 2.34).
  - CIRCT+MLIR+LLVM: release, `host` target, static libstdc++, slang frontend from source, no zlib/zstd/libxml2/terminfo, no Python bindings. CMake 3.31.
  - Packed by `ci/toolchain_prebuilt.sh --foldsim --beacon`.
- Checks, on each OS:
  - Every archive tests intact (`bzip2 -t`).
  - GLIBC maxima over every ELF: 2.35 (`ubuntu/focal`), 2.34 (`rhel/9`).
  - `foldsim-opt` and `beacon-opt` run under the OS sysroot's own loader and libraries (`ld-linux-x86-64.so.2 --library-path`), a stand-in for a clean install, and print the revisions above. `foldsim`, `fsim` and `beacon` answer `--help`.
  - Vortex master (`4bd0cfa0e`), XLEN 32, with v3.0.15's other bundles and these:
    - rtlsim `sgemm` on `SIM_TOOL=fsim` gives instrs=333824 and cycles=515622, the same as Verilator on the same tree.
    - The negative control `ctl_tex_desc_csr-late-latch` fails on fsim, as it must, by the RTL's assertion (`[1511] %Error: VX_tex_desc.sv:609: Assertion failed ... a resolved head changed or left before it fired`).

### v3.0.17 (2026-12-31)

v3.0.16 with a newer `llvm-vortex`. The changed bundles are `llvm-vortex`, `pocl`, `chipstar` and `mesa-vortex` on
`ubuntu/focal` and `rhel/9` (pocl, Mesa and chipStar are rebuilt from v3.0.16's sources against the new LLVM), and the
OS-independent `libc32`, `libc64`, `libcrt32` and `libcrt64` (rebuilt by the new clang). Every other bundle is
byte-identical to v3.0.16 (`534c7f1`). llvm-vortex stays in three 50 MB parts (`llvm-vortex.tar.bz2.parta{a,b,c}`).

- **llvm-vortex** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/llvm` `vortex_3.x` @ `25ebd4d80ee7`, the merge of
  vortexgpgpu/llvm#22. Since v3.0.16's `f259d07b8e09` it carries #18, #19, #20, #21 and #22.
  `clang --version` prints `25ebd4d80ee74892326ae4ee0965bf9fa4b4823c`.
  - MachineLateInstrsCleanup treats a read of a register the target defines as constant (x0) like an immediate, so
    a repeated copy of zero or a small `li` is removed: the 32 accumulators of a `sgemm_tcu_wg` dxa tile are zeroed
    once instead of twice (`wgmma-dxa-mcast` x64 -5.9 % instructions, -2.4 % cycles) (#18, `8d2ae550cb2d`).
  - UnifyLoopExits rebuilds the dominator tree once per function instead of updating it after each loop, and
    verifies once per function: llc on a function of 4,000 loops goes from minutes to under a second, with
    byte-identical output (#18, `5c2b360c16ac`).
  - Register-group widening follows PHIs: a tensor-core A fragment carried around a loop is widened together with
    its PHI, so the loop no longer copies it (8 moves per iteration) (#18, `c6001d83c39c`).
  - TP-relative accesses stay unrelaxed in outlined functions and in functions that call or tail-call one, so the
    linker cannot delete half of an access the machine outliner split (#18, `0fe3322197c2`).
  - Packed tensor-core fragments at XLEN 64 (vortexgpgpu/vortex#1098): `vx_wmma`/`vx_wgmma` forms, builtins and
    register classes on 64-bit lanes (two fragment words per register) and `vx_ldm`/`vx_stm` of packed fragments,
    with assembler and disassembler support; RV32 rejects them with a message. Code that does not use them compiles
    as before (#19, `2fc652b4e461`).
  - `vx_wmma` below 64 registers per thread (`-riscv-vortex-max-regs=32`) stops with "vx_wmma needs at least 64
    registers per thread", like WGMMA and TMEM, instead of failing in the register allocator (#20, `944aeadd4db0`).
  - With C, the window registers x32-x255 cost as much per use as x16-x31, so the allocator fills x16-x31 and then
    the windows from x32 up instead of taking the top register: kernels built for 128 or 256 registers name what
    they use (fullgpu64 at 256 registers: `amo` 256 -> 64, 8 -> 32 resident warps). Without C nothing changes
    (#21, `e149cc00341e`).
  - A lane of a bitcast between register groups of the same lane count, one of them an illegal type, is extracted
    from the source and bitcast alone: on RV64 Zdinx the i32 lanes of a `vx_tmem_ld` no longer go through the stack
    (8 `sw` + 8 `lw` and a realigned frame per load), and a lane of a loaded vector is still loaded alone
    (#22, `99e0b3832226`).

  `llvm-spirv` is SPIRV-LLVM-Translator `df411ebb6635` (headers `b8a3296`), rebuilt against this LLVM.
- **libc32, libc64, libcrt32, libcrt64** (OS-independent): v3.0.16's musl v1.2.5 and compiler-rt, rebuilt by this
  clang with the same targets and ABIs (`rv32ima_zfinx`/`ilp32`, `rv64ima_zdinx`/`lp64`).
- **pocl** (`ubuntu/focal`, `rhel/9`): v3.0.16's source, `vortexgpgpu/pocl` `vortex-v3013-zfinx-max-regs` @
  `5e1edf49d`, rebuilt against this LLVM. It carries pocl's CL headers on both OSes, as v3.0.16 does.
- **mesa-vortex** (`ubuntu/focal`, `rhel/9`): v3.0.16's source, `vortexgpgpu/mesa` `vortex_3.1` @ `13d7880eba7`
  (mesa#13 + mesa#15), rebuilt against this LLVM and Vortex master `9f2ee6031` (its `vx_start.S` is in Mesa's embedded
  graphics front end, compiled by this clang).
- **chipstar** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/chipStar` `vortex_3.x` @ `1673eaad2fcb`, unchanged, rebuilt
  against this LLVM.
- How it was built: as v3.0.16 (`ubuntu:22.04`, GCC 11.4.0, glibc 2.35; `rockylinux:9`, GCC 11.5.0, glibc 2.34),
  same configurations, packed by `ci/toolchain_prebuilt.sh`.
- Checks:
  - Every bundle tests intact; file lists, `NEEDED` lists and GLIBC/GLIBCXX ceilings match v3.0.16.
  - Clean `ubuntu:22.04` with Vortex's `ci/install_dependencies.sh --vulkan`: `ci/toolchain_install.sh` installs the
    eight new bundles into an empty `TOOLDIR`, and Vortex master `9f2ee6031` (with vortexgpgpu/vortex#1095 merged)
    passes on SimX: at XLEN 32 at 64, then 256, then 64 registers with no clean in between (`sgemm`, OpenCL `sgemm`,
    HIP `sgemm`, Vulkan `compute`); `vecadd` and `sgemm_tcu` at XLEN 32 and 64; `sgemm` at XLEN 64 at 64 and 256
    registers; OpenCL `vecadd`. `rockylinux:9` passes the same runs without Vulkan. `clang --version` prints the
    commit on both.
  - The switch proof passes at XLEN 32 on the build host.
  - This LLVM still writes version 1 of `.note.vortex`: master's own `vxbin.py` packs its kernels (a 256-register
    XLEN 64 `sgemm_tcu`, and Mesa's embedded front end).

### v3.0.16 (2026-12-30)

v3.0.15 with a new LLVM and the Vortex graphics driver work in `mesa-vortex`. Changed bundles:
- On `ubuntu/focal` and `rhel/9`: `llvm-vortex` and `mesa-vortex`.
- Rebuilt against the new LLVM from v3.0.15's sources: pocl, chipStar, libc32/64 and libcrt32/64.

Every other bundle is byte-identical to v3.0.15 (`a640190`).

- **llvm-vortex**: `vortexgpgpu/llvm` `vortex_3.x` @ `f259d07b8e09`. That is v3.0.15's `a3fd5603232f` plus two merged pull requests:
  - **llvm#15** (`54520bb72a3e`): the Vortex schedule spaces AMOs three issue slots apart. `WriteAtomicW`/`WriteAtomicD` take an unbuffered AMO resource for 3 slots and the LSU for 1, so independent work fills the gap between two AMOs.
    - v3.0.15 issued a run's AMOs back to back. Vulkan `atomic_shared` ran 4.1 % (XLEN 32) and 5.0 % (XLEN 64) slower than with the v3.0.13 compiler.
    - Kernels with fewer than two AMOs in a region compile to the same code.
  - **llvm#17** (`f259d07b8e09`): a loop exit's `vx_pred[_n]`s and its branch stay together through register allocation.
    - In v3.0.15, PHI elimination and the register allocator could place an exit's phi copies, spills and reloads between the `vx_pred` and the exit branch. Every thread of the loop then ran them, including threads that had already left by another exit. A divergent loop with two exits meeting in one phi got wrong values. This was found in the RTU BVH builder's leaf insertion sort, which dropped triangles.
    - The `vx_pred`s and the branch are now one pseudo-terminator from SSA until the pre-emit passes.
    - Vortex `tests/regression/diverge_loop` showed 175 (XLEN 32) and 472 (XLEN 64) errors with v3.0.15. It passes with this LLVM on SimX and rtlsim.
  - The llvm-spirv pin is unchanged (`df411ebb6635`, headers `b8a3296`).
  - `clang --version` names the commit: `(https://github.com/vortexgpgpu/llvm.git f259d07b8e0989fabcc5a9fab1c92b5e48a10dc5)`.
- **pocl** (`5e1edf49d`), **chipStar** (`1673eaad2fcb`), **libc** (musl v1.2.5) and **libcrt** (compiler-rt of this LLVM): the same sources as v3.0.15, rebuilt against this LLVM.
  - pocl carries the riscv32 and riscv64 kernel libraries and is ICD-only (`libpocl.so` + `etc/OpenCL/vendors/pocl.icd`) on both OSes, as in v3.0.15.
  - chipStar's SPIR-V tools are `CHIP-SPV/SPIRV-Tools` `main` frozen at `2d579aea0665` (2025-06-20). chipStar fetches that branch at build time; its `utils/git-sync-deps` pins the rest.
- **mesa-vortex** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/mesa` `vortex_3.1` @ `13d7880eba7` = mesa#13 + mesa#15, built against this LLVM.
  - **mesa#13**: the driver work of vortexgpgpu/mesa#3-#12, merged with v3.0.15's Zfinx vortexpipe (`vortexpipe-v3013-zfinx-only` @ `d43e187`):
    - Descriptor-mode TEX at XLEN 64, uniform-handle samples, gather and texelFetch on the TEX unit, and Zfhmin kernels (Zhinxmin under Zfinx) (mesa#3).
    - `vx_tex` as the `llvm.riscv.vx.tex` intrinsic, so the scheduler fills the TEX latency (mesa#4).
    - Wide formats with an 8-bit border colour stay on the unit, and min/max filtering for the 8-bit colour formats (mesa#5).
    - RGB10A2 / RGBA16 unorm on the unit when the device reports `VX_TEX_FEATURE_FMT_UNORM` through `VX_CAPS_TEX_FEATURES` (0x1B). Otherwise they use the software sampler, as on every device before.
    - 3D textureLod on the unit by default, and leaner 3D and cube arms (mesa#6, #9).
    - textureGrad with its own anisotropic footprint (mesa#7).
    - Descriptor-mode depth compare on the unit (`VX_ISA_EXT_TEX_DESC_CMP`) (mesa#8).
    - Ray-query code emitted in query order (mesa#10-#12).
    - The device check refuses an RV64 device without Zdinx.
    - Descriptor-mode texelFetch sends an NPOT view, and any warp with a lane outside the view, to the software fetch. Robust access then reads zero, and NPOT texel centres are exact. A power-of-two fetch inside the view stays on the unit.
  - **mesa#15**: launch bounds.
    - A compute, ray-tracing, task or mesh workgroup's kernel compiles for the largest register count in {32, 64, 128, 256} at which all its warps fit the device's register file.
    - On a device whose file holds every warp at its full count, nothing changes. Before, a large workgroup on a smaller register file was refused (`VX_ERR_OUT_OF_RESOURCES`).
- How it was built:
  - Images: `ubuntu:22.04` (GCC 11.4.0, glibc 2.35) and `rockylinux:9` (GCC 11.5.0, glibc 2.34), as v3.0.15. The network is off; the git and meson sources are fetched beforehand.
  - LLVM: clang and lld, `RISCV;X86` targets, shared libraries, release.
  - Mesa: `ci/mesa_install.sh`'s options (`llvmpipe,vortexpipe`, `swrast`, `x11,wayland`, release, no RTTI) with a relative ICD `library_path`. Built against Vortex master `80ab2d491` (build32 and build64).
  - Every bundle is packed by `ci/toolchain_prebuilt.sh`.
- Checks:
  - Every bundle tests intact (`bzip2 -t`). The `llvm-vortex` parts concatenate to an archive with the install's 3961 entries.
  - Each component's installed file list matches v3.0.15's on both OSes: `llvm-vortex` 3961, pocl 59, chipStar 157, mesa-vortex 148, libc32/64 245 each, libcrt32/64 6 each. The `mesa-vortex` and focal `llvm-vortex` archive listings match v3.0.15's archives.
  - The shared libraries of pocl, chipStar and mesa-vortex need the same system libraries (`NEEDED`) as v3.0.15's on both OSes. On `ubuntu/focal`, mesa-vortex's `libvulkan_lvp.so` and `libgallium` need `libunwind.so.8` (package `libunwind8`), as before.
  - Smoke, on each OS in its image:
    - `ci/toolchain_install.sh` installs these bundles into an empty `TOOLDIR`, with v3.0.15's riscv toolchains and vulkan-loader.
    - Vortex master is then built against it at XLEN 32 and 64.
    - On SimX, at each XLEN: regression `vecadd` and `basic`, OpenCL `vecadd`, HIP `vecadd`, and Vulkan `compute`, `draw3d` and `textured`. All 14 runs (7 per XLEN) pass on both OSes. The `textured` app checks 21 advertised formats and samples 15.

### v3.0.15 (2026-12-29)

v3.0.14 with a newer `llvm-vortex`. The changed bundles are `llvm-vortex`, `pocl`, `chipstar` and `mesa-vortex` on
`ubuntu/focal` and `rhel/9` (pocl, Mesa and chipStar are rebuilt from v3.0.14's sources against the new LLVM), and the
OS-independent `libc32`, `libc64`, `libcrt32` and `libcrt64` (rebuilt by the new clang). Every other bundle is
byte-identical to v3.0.14 (`65446d9`). llvm-vortex stays in three 50 MB parts (`llvm-vortex.tar.bz2.parta{a,b,c}`).

- **llvm-vortex** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/llvm` `vortex_3.x` @ `a3fd5603232f`, the merge of
  vortexgpgpu/llvm#14, on v3.0.14's `87897fed96fb`. `clang --version` prints `a3fd5603232f58720bdb0635dbcdb2dbd8827717`.
  - Debug information no longer changes the generated code: a region with debug instructions now gets the same
    keep-the-original-order check as without `-g` (`11b4a994791d`).
  - MachineSink updates a block's cached register pressure as it sinks instructions into it, so a chain of
    loop-carried FMAs is no longer moved into the loop latch past the pressure limit and then spilled
    (`ee0c68aa47d3`).
  - SlotIndexes can checkpoint and restore a range of instructions, so a region put back in its original order no
    longer changes the register allocation of the rest of the function; no code change by itself (`fc345d3ea19c`).
  - The scheduler keeps a region's original order when its schedule raises integer pressure while TCU register
    groups (octets, quads) are live, which removes spills from the 64-register `sgemm_tcu` K loop (`a14d5d3c4158`).
  - The scheduling model gives latencies in issue slots of a warp (about 5.5 cycles each) instead of cycles, so
    loaded values are no longer kept live for nothing and dependent ALU operations are no longer treated as free
    (`a5ffcb6fff3a`).
  - Early tail duplication keeps empty loop preheaders on structured-CFG targets, so MachineLICM can hoist again
    (e.g. the FP constants of the `mixfu` loop; changed kernels up to -14 % cycles) (`a5d17a52b0a5`).
  - The fetch-parity 8-byte alignment is planned only in functions that have window writes; window-free functions
    keep their plain layout (`c383d7f30cf3`).
  - The register-window reorder keeps a region's order when its own result would issue later (wsync at XLEN 64
    back to its master cycle count) (`dad2149a882b`).
  - While an instruction waits on a latency, the scheduler picks the candidate with the longest remaining path
    first (regression `sgemm` K loop 41 -> 38 issue slots per warp) (`5a584b39eb02`).
  - Loads go first when the latency model cannot tell two orders apart, and ready loads go before ready readers
    of other loads, so cache misses overlap (`rp_fft` x32 -9.4 %); `-riscv-vortex-sched-load-first=0` restores the
    previous order (`1c095775103c`).
  - After register allocation, dead definitions move off the register the next write takes, so they no longer
    hold it on the scoreboard (`hip-histogram` x64 -1.0 %) (`15a3dfc03d49`).
  - On RV64 the zero extension of the tensor-core (UMMA) scalar operands is dropped in the DAG combine, as these
    instructions read only the low 32 bits (`sgemm_tcu_umma` x64 -5.0 % at 64 registers) (`ce341ccb43e4`).
  - InstCombine narrows the demanded bits of the same UMMA operands, so masks hidden by constant hoisting leave
    the loop too (`sgemm_tcu_umma` x64 another -3.1 %) (`35e3303ddc17`).

  `llvm-spirv` is SPIRV-LLVM-Translator `df411ebb6635` (headers `b8a3296`), rebuilt against this LLVM.
- **libc32, libc64, libcrt32, libcrt64** (OS-independent): v3.0.14's musl v1.2.5 and compiler-rt, rebuilt by this
  clang with the same targets and ABIs (`rv32ima_zfinx`/`ilp32`, `rv64ima_zdinx`/`lp64`).
- **pocl** (`ubuntu/focal`, `rhel/9`): v3.0.14's source, `vortexgpgpu/pocl` `vortex-v3013-zfinx-max-regs` @
  `5e1edf49d` (v3.0.13's `7ce9eaadd59f` plus the Zfinx ABI and register-count commit), rebuilt against this LLVM.
- **mesa-vortex** (`ubuntu/focal`, `rhel/9`): v3.0.14's source, `vortexgpgpu/mesa` `vortexpipe-v3013-zfinx-only` @
  `d43e187` (v3.0.13's `530f10e87d96` plus the Zfinx ABI/register-count and RTU `a0`-`a7` commits), rebuilt against
  this LLVM; its embedded graphics front end is compiled by this clang.
- **chipstar** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/chipStar` `vortex_3.x` @ `1673eaad2fcb`, unchanged, rebuilt
  against this LLVM.
- How it was built: as v3.0.14 (`ubuntu:22.04`, GCC 11.4.0, glibc 2.35; `rockylinux:9`, GCC 11.5.0, glibc 2.34),
  same configurations, packed by `ci/toolchain_prebuilt.sh`.
- Checks:
  - Every bundle lists and extracts; file lists, `NEEDED` lists and GLIBC/GLIBCXX ceilings match v3.0.14.
  - Clean `ubuntu:22.04` with Vortex's `ci/install_dependencies.sh --vulkan`: `ci/toolchain_install.sh` installs the
    eight new bundles into an empty `TOOLDIR`, and Vortex passes on SimX at XLEN 32 at 64, then 256, then 64
    registers with no clean in between (`sgemm`, OpenCL `sgemm`, HIP `sgemm`, Vulkan `compute`), and `sgemm` at
    XLEN 64 at 64 and 256 registers. `rockylinux:9` passes the same runs without Vulkan.
  - The switch proof passes at XLEN 32 on the build host.
  - Vortex's suites (regression, OpenCL, HIP, Vulkan) are validated with this toolchain on the Vortex change that
    moves to `TOOLCHAIN_REV=v3.0.15`.

### v3.0.14 (2026-12-27)

v3.0.13 with the Vortex register windows: kernels are compiled for the device's register count (64, 128 or 256
registers per thread, `VX_CFG_NUM_RV_REGS`) with the integer register file holding the floating-point values too
(Zfinx on RV32, Zdinx on RV64). The changed bundles are `llvm-vortex`, `pocl`, `chipstar` and `mesa-vortex` on
`ubuntu/focal` and `rhel/9`, and the OS-independent `libc32`, `libc64`, `libcrt32` and `libcrt64`. Every other bundle
is byte-identical to v3.0.13 (`71ef312`). Vortex needs this version from `TOOLCHAIN_REV=v3.0.14` on: its kernels are
built `rv32ima_zfinx`/`ilp32` and `rv64ima_zdinx`/`lp64` with `-mllvm -riscv-vortex-max-regs=<count>`, which v3.0.13's
compiler does not have, and its libraries use the hard-float ABI that these kernels no longer link with. The other
way round, these libraries do not link with kernels built by an older Vortex. llvm-vortex stays in three 50 MB parts
(`llvm-vortex.tar.bz2.parta{a,b,c}`).

- **llvm-vortex** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/llvm` `vortex_3.x` @ `87897fed96fb`, the merge of
  vortexgpgpu/llvm#13, 100 commits (merges included) on v3.0.10's `16fe15343965` through PRs #7 to #13 (#11 is
  `feature/256-registers`). `clang --version` prints `87897fed96fb678d7f4b6e24fb3114031e848a91`.
  - `-mllvm -riscv-vortex-max-regs=N` (64, 128 or 256 on Vortex) allocates up to N integer registers per thread
    through the Vortex register windows (`vx_rwin`, `vx_rpfx`). Each object records its count in a `.note.vortex`
    note (`.vortex_max_regs N` in `-S` output). lld merges the notes into one: "built for" is the largest input count;
    "named" is counted from the window writes of the linked code itself, so it accounts for relocations and leaves
    out code removed by `--gc-sections` or ICF. The Vortex loader sizes a kernel's registers from it and refuses a
    kernel that names more registers than the device has.
  - The tensor core (`+xvortextcu`) and the wide and matrix loads and stores (`+xvortexldstwide`) work on register
    groups, which are allocated in the windows like any other value.
  - Fixes since v3.0.10:
    - a cascaded floating-point `select` no longer crashes `llc` under Zfinx/Zdinx (#8);
    - interprocedural register allocation keeps the full clobber mask on calls to a `returns_twice` function such as
      `setjmp` (#9);
    - `__builtin_bit_cast` of a vector element reads that element, not element 0 (#10).
  - `vx_tex` is an intrinsic with the TEX unit's latency, so the scheduler fills its shadow (#7).
  - Loop-carried values are scheduled by their next-iteration reader (#12). In a single-block loop, a value read by
    the next iteration no longer counts as read right after the loop body. Without this, an accumulator's FMA sat right
    behind its loads and HIP and OpenCL kernels lost 10-17 % cycles once more than 32 registers were allowed.
    `-mllvm -riscv-vortex-sched-loop-carried-latency=false` turns it off.
  - Register-window code costs no more than 32-register code where the hardware allows it (#13):
    - direct calls are relaxed to `jal` (calls run at window 0);
    - accesses to a thread-local are relaxed when no `vx_rpfx` names their `lui`/`add` and the base register is in
      `x0`-`x31`;
    - window writes are placed for fetch-word parity over the whole layout, so a loop header no longer pays an
      unfused write on every iteration;
    - 8-register `vx_ldm`/`vx_stm` fragments may sit at any even base in their window, so a fragment loaded for
      `vx_wmma` coalesces with its A operand instead of costing eight moves.

  `llvm-spirv` is SPIRV-LLVM-Translator `df411ebb6635` (headers `b8a3296`), rebuilt against this LLVM.
- **libc32, libc64** (OS-independent): musl v1.2.5, built `rv32ima_zfinx`/`ilp32` and `rv64ima_zdinx`/`lp64` by this
  clang with `+xvortex` and `+zicond`. They stay in `x0`-`x31` (no `-riscv-vortex-max-regs`), so one build serves
  every register count. Same 245 entries as v3.0.13.
- **libcrt32, libcrt64** (OS-independent): compiler-rt builtins and crt of this LLVM, same targets and ABIs.
- **pocl** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/pocl` `vortex-v3013-zfinx-max-regs` @ `5e1edf49d`: v3.0.13's
  pocl `7ce9eaadd59f` plus one commit, `026544de8` cherry-picked ("vortex: Zfinx ABI and the device's register
  count"). It is required because the device has no `f` registers: the driver must compile kernels and its kernel
  library `rv32ima_zfinx`/`ilp32` and `rv64ima_zdinx`/`lp64`, since an F-ABI kernel (`flw`/`fsw`/`fmv`, `f`-register
  operands) is wrong on the device. It also passes the device's register count (`-riscv-vortex-max-regs`) ahead of
  the user's flags, and puts the count in the kernel cache key, so a device with another count never reuses a
  binary. Nothing else changes from v3.0.13. ICD-only, relative `.icd`, SPIR-V, rv32 and rv64 kernel bitcode.
- **mesa-vortex** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/mesa` `vortexpipe-v3013-zfinx-only` @ `d43e187`: v3.0.13's
  `530f10e87d96` plus two commits, both required by Zfinx:
  - `137ab99` (`f267927` cherry-picked without the Zfhmin change before it). `vortexpipe` compiles shaders, its image
    helpers and the embedded graphics front end `rv32ima_zfinx`/`ilp32` and `rv64ima_zdinx`/`lp64`, since an F-ABI
    kernel is wrong on a device without `f` registers. It compiles shaders for the device's register count, which is
    part of its shader-cache key, and refuses a device without the FPU as it refuses one without A.
  - `d43e187` (`e05f9e7` cherry-picked): the RTU's eight ray floats are bound to `a0`-`a7` (the RTU's ray window
    under Zfinx) instead of `f0`-`f7`. Without it the compiler cannot allocate those operands on a Zfinx target, and
    every ray-tracing shader falls back to llvmpipe or fails.
  Nothing else changes from v3.0.13.

  The front-end kernels `vortexpipe` embeds come from Vortex `build/toolchain-bump-dw` (`4d9912a85`).
  `ci/mesa_install.sh`'s options (`x11,wayland`, relative ICD `library_path`).
- **chipstar** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/chipStar` `vortex_3.x` @ `1673eaad2fcb`, the source of v3.0.9 to v3.0.13, unchanged and
  only rebuilt against this LLVM: its four `lib/llvm` pass plugins load into this LLVM's `opt`. As `ci/chipstar_install.sh`:
  `CHIP_TARGET_POINTER_WIDTHS="32;64"`, `CHIP_NATIVE_FAST_INTRINSICS=ON`, no tests, samples or docs.
- How it was built: each OS in its own container, from clones of exactly these commits.
  - `ubuntu/focal` was built in `ubuntu:22.04` with GCC 11.4.0, binutils 2.38 and glibc 2.35.
  - `rhel/9` was built in `rockylinux:9` with GCC 11.5.0 and glibc 2.34.
  - The libraries were built once, by the `ubuntu/focal` clang.
  - LLVM has v3.0.13's configuration on each slot. Both slots use `clang;lld`, `RISCV;X86`, shared libraries and no
    assertions. `ubuntu/focal` has no zlib, zstd or libedit; `rhel/9` has zlib and libedit.
  - pocl, chipStar and Mesa were built against the Vortex SDK of `build/toolchain-bump-dw`.
  - Each OS was packed by `ci/toolchain_prebuilt.sh --llvm --pocl --chipstar --mesa` (plus `--libc32 --libc64
    --libcrt32 --libcrt64`).
  - The distributions' OpenCL loaders (ocl-icd 2.2.14 on `ubuntu/focal`, 2.2.13 on `rhel/9`) are older than pocl's
    OpenCL 3.0 check, so pocl is configured with `ENABLE_ICD=ON` explicitly, without tests or examples, as pocl allows
    for such loaders. The runners load it through the same loaders.
- Checks:
  - Every bundle lists and extracts. On each slot, the file lists and every ELF's `NEEDED` list match v3.0.13:
    - `llvm-vortex`: 3961 entries;
    - `pocl`: 36 entries (`ubuntu/focal`) and 59 (`rhel/9`);
    - `chipstar`: 157 entries;
    - `mesa-vortex`: 148 entries;
    - `libc32`/`libc64`: 245 entries each;
    - `libcrt32`/`libcrt64`: 6 entries each.
  - The GLIBC/GLIBCXX ceilings are v3.0.13's:
    - `GLIBC_2.35` only in `libLLVMExegesis` on both slots;
    - otherwise at most `GLIBC_2.34`;
    - `GLIBCXX_3.4.30` (`ubuntu/focal` `llvm-vortex`), and `GLIBCXX_3.4.29` everywhere else.
  - Clean `ubuntu:22.04` with Vortex's `ci/install_dependencies.sh --vulkan`: Vortex's own `ci/toolchain_install.sh`
    installs the eight new bundles from these files into an empty `TOOLDIR`. With v3.0.13's RISC-V GNU toolchains and
    Vulkan loader, a copy of Vortex `build/toolchain-bump-dw` (`4d9912a85`) then passes on SimX:
    - at XLEN 32, at 64, then 256, then 64 registers with no clean in between, 12/12 runs: `sgemm`, OpenCL `sgemm`,
      HIP `sgemm` and Vulkan `compute`;
    - at XLEN 64, `sgemm` at 64 and at 256 registers.
  - `rockylinux:9`: the `rhel/9` bundles, installed the same way, pass the same runs without Vulkan (that image has no
    `glslc`), 11/11. Instruction and cycle counts are identical to `ubuntu/focal`.
  - On the build host (Ubuntu 24.04), from the installed tree:
    - The switch proof passes 12/12 at XLEN 32 (`ci/blackbox.sh` on SimX at 64, then 256, then 64 registers, no clean
      in between): `sgemm`, OpenCL `sgemm`, HIP `sgemm` and Vulkan `compute`. Every step rebuilt what the count
      changes. The regression kernel's image records "built for" 64/256/64. pocl's and chipStar's JIT compile line
      carries `-riscv-vortex-max-regs` 64/256/64. `vortexpipe`'s shader images record 64/256/64.
  - Vortex's suites (regression, OpenCL, HIP, Vulkan) are validated with this toolchain on the Vortex change that
    moves to `TOOLCHAIN_REV=v3.0.14`.

### v3.0.13 (2026-12-20)

v3.0.12 with new CIRCT and Foldsim bundles: the Foldsim bundle carries fsim, the CPU RTL simulation engine of Vortex
`SIM_TOOL=fsim`, with the tools it compiles each class with (`libexec/foldsim_cpu`), and both are built on the same
CIRCT. Only `circt` and `foldsim` change, on `ubuntu/focal` and `rhel/9`. Every other bundle is byte-identical to
v3.0.12 (`8141c1a`). The Foldsim bundle is three parts again (50 + 50 + 22 MB on `ubuntu/focal`, 50 + 50 + 18 MB on
`rhel/9`); the CIRCT bundle stays one part (48 MB, 45 MB).

- **CIRCT** (`ubuntu/focal`, `rhel/9`): `orcaslab/circt` `feature/fsim-ci` `2e9d2577b` (`main` `a1a895f7e` plus the
  arcilator passes and fixes the CPU backend needs), on LLVM `a2ff16f7` plus two backend fixes (`423810778`).
  `circt-verilog --version` prints `CIRCT 2e9d2577b`. Same three files as before: `circt-verilog`, `circt-opt`,
  `firtool`.
  - New since the first v3.0.13 build (`1dd845a2b`): `circt-verilog -E --line-directives` keeps every token on its
    source line and emits `` `line `` directives, so diagnostics and debug locations of a preprocessed copy name the
    original file and line. fsim preprocesses with it.
- **Foldsim** (`ubuntu/focal`, `rhel/9`): `orcaslab/foldsim` `feature/fsim-ci` `d924708d` (`main` `d335106e` plus the
  CPU backend, fsim and its class cache). `foldsim-opt --version` prints `CIRCT 2e9d2577b` and `foldsim d924708d0`.
  - 199 files: the 184 of v3.0.12 plus `bin/fsim`, `bin/fsim_ports.py`, `bin/foldsim_cpu*.py` (4),
    `bin/foldsim_discover.py`, `libexec/foldsim_cpu/{arcilator,circt-opt,opt,llc}`,
    `share/foldsim/shell/cpu/foldsim_cpu_host.cpp` and
    `share/fsim/{include/fsim_model.h,include/fsim_checks.h,src/fsim_runtime.cpp}`.
  - New since the first v3.0.13 build (`5b7a6f24`): fsim evaluates the `$display`/`$write`, `$info`/`$warning`/
    `$error`/`$fatal` and immediate `assert`/`assume` of clocked procedures every cycle, and those of initial
    procedures that constants decide (parameter checks) at the first evaluation. A failed assertion or `$error`
    prints the message with the source file and line, stops the simulation and exits with status 1, as Verilator
    with `--assert` does. `fsim --no-checks` (or `FSIM_CHECKS=0`) leaves them out. The batched CPU backend accepts the
    resulting clocked DPI calls.
  - fsim takes `circt-verilog` from the CIRCT bundle (`$TOOLDIR/circt/bin`, `CIRCT_BIN`). Its class cache is
    `FOLDSIM_CPU_CACHE=<dir>`; `FOLDSIM_CPU_MARCH` fixes the target CPU so a cache can be shared across runners.
- How it was built: each OS in its own container from clones of exactly these commits, CIRCT and LLVM in one tree
  with `ci/circt_install.sh`'s configuration, Foldsim with `ci/foldsim_install.sh`, packed by
  `ci/toolchain_prebuilt.sh --circt --foldsim`:
  - `ubuntu/focal` in `ubuntu:22.04` (GCC 11.4);
  - `rhel/9` in `rockylinux:9` (GCC 11.5).
- Checks:
  - Both bundles list and extract; every ELF needs at most `GLIBC_2.35` (`ubuntu/focal`) and `GLIBC_2.34` (`rhel/9`),
    with libstdc++ linked statically.
  - Clean `ubuntu:22.04` and `rockylinux:9`: Vortex `ci/toolchain_install.sh --circt --foldsim` installs them;
    `fsim --help`, `foldsim --help`, `foldsim-opt --version` and `circt-verilog --version` run; `fsim build` of a
    small SystemVerilog design, linked with the system `g++`, gives the expected memory contents.
  - `check-foldsim` 418 passed, 71 unsupported, 0 failed at `d924708d`. For CIRCT, `check-circt` 1509 passed,
    7 expectedly failed, 0 failed at `1dd845a2b`; `2e9d2577b` changes only `circt-verilog`'s preprocessor output,
    and its `circt-verilog` and `ImportVerilog` tests pass (77 passed, 1 expectedly failed). Host builds.
  - Vortex rtlsim with `SIM_TOOL=fsim` from these bundles (`ubuntu/focal`):
    - sgemm (default configuration) passes with instrs=334864 and cycles=550619, the same as Verilator on the
      same tree;
    - CI's `config1` `dogfood-2` case passes at XLEN 64;
    - the negative control `ctl_tex_desc_csr-late-latch` fails, as it must, by the RTL's assertion at the same
      cycle as Verilator (`[2197] %Error: VX_tex_desc.sv:595: Assertion failed ...`).

### v3.0.12 (2026-12-18)

This is v3.0.11 with a new Foldsim bundle whose shell (version 8) accepts AXI4 INCR bursts on the target memory port.
Only `foldsim` changes, on `ubuntu/focal` and `rhel/9`. Every other bundle is byte-identical to v3.0.11 (`92faa98`).
Each Foldsim bundle is still a single 11 MB part.

- **Foldsim** (`ubuntu/focal`, `rhel/9`): `orcaslab/foldsim` `533d31bcb`, the merge of orcaslab/foldsim#6 into
  `feature/auto-discovery`. The same change is on `main` through orcaslab/foldsim#7. `foldsim-opt --version` prints
  `CIRCT 90c5fd313` and `foldsim 533d31bcb`.
  - The shell is version 8 (`FOLDSIM_VERSION` 8). With SPEC 0, the default, the memory endpoint (`foldsim_mem`) takes
    AXI4 INCR bursts of AxLEN 0..255:
    - Each beat is one DRAM access of its line through the unchanged per-beat bank model. A burst therefore costs the
      same as its beats issued back to back, one per target cycle.
    - Single-beat traffic is cycle-identical to v3.0.11, in both target and host cycles.
    - One B is returned per burst, after its last beat is written.
    - R returns each ID's beats in request order, with RLAST on the last beat.
    - A burst that crosses 4 KiB, or a WLAST that does not match the burst length, sets `MEM_ERR`, and none of the
      transaction reaches HBM.
    - SPEC 1/2 stay single-beat: a burst there is an error, as in v3.0.11.
  - A Vortex tree built against v3.0.12 compiles its runtime with the version 8 header, so its version check passes.
    A tree that issues only single-beat requests runs unchanged.
  - The bundle has the same 184 files as v3.0.11. Eight differ: `foldsim-opt` (revision), and `foldsim_mem.sv`,
    `foldsim_regs.vh`, `foldsim_regs.h`, `dram_bank_model.h` and the `foldsim_mem` unit test, counting their copies
    in `bin/rtl/kernel/` and `share/foldsim/shell/`.
- How it was built: the same way as v3.0.11. Each bundle came from a clean clone of exactly that commit, built against
  its OS's CIRCT `90c5fd313` build tree, and was packed by `ci/toolchain_prebuilt.sh --foldsim` without `libexec/`:
  - `ubuntu/focal` in `ubuntu:22.04` (GCC 11.4);
  - `rhel/9` on RHEL 9.8 with gcc-toolset-13 (GCC 13.3).
- Checks:
  - Both bundles list and extract, and their file lists are identical to v3.0.11's.
  - `foldsim-opt` needs at most `GLIBC_2.34`.
  - `check-foldsim` (lit) on `rhel/9`: 374 passed, 74 unsupported, 0 failed. On `ubuntu/focal`: 372 passed, 74
    unsupported, 2 failed; both failures (`Driver/profile-stacks-dwarf*.test`) are the builder image lacking `llvm-nm`.
  - `check-foldsim-shell` passes on both, including the burst cases of the `foldsim_mem` unit test.
  - Vortex `Vortex_gpu` on Foldsim (`rhel/9`): vecadd and sgemm pass; parity against rtlsim on the matched topology is
    0.48% (demo) and 0.02% (sgemm) in cycles, instruction counts equal.

### v3.0.11 (2026-12-18)

v3.0.10 with a new Foldsim bundle: shell version 7, and no CPU backend. Only `foldsim` changes, on `ubuntu/focal` and
`rhel/9`. Every other bundle is byte-identical to v3.0.10 (`c51d6b5`), including `circt` (`90c5fd313`) and `beacon`.
Each Foldsim bundle is now a single 11 MB part (`foldsim.tar.bz2.partaa`). The 50 MB parts `partab` and `partac` are
gone.

- **Foldsim** (`ubuntu/focal`, `rhel/9`): `orcaslab/foldsim` `39017b838`, which merges orcaslab/foldsim#4 into
  `feature/auto-discovery`, the branch of v3.0.8 to v3.0.10. Its `third_party/beacon` submodule stays at `f28fec7`.
  `foldsim-opt --version` prints `CIRCT 90c5fd313` and `foldsim 39017b838`.
  - The shell is version 7 (`FOLDSIM_VERSION` 7). It can host a whole device, not only a bare kernel:
    - `s_axi_ctrl`, a target-control endpoint (`foldsim_tctl`), serves the shell's TGT register window
      (0x8000-0xFFFF) as AXI4-Lite transactions on the target.
    - `m_axi_host`, a host-memory endpoint (`foldsim_hmem`), answers the target's host master from host memory.
    - `foldsim_flow.py` binds these ports by name and emits `FOLDSIM_HOST_PORT`. `gen_platform.py xrt-link`
      takes `--host`.
    - A bare kernel, as in v3.0.10, still binds as before.
  - Also in: `a543bbd`, a FAME5 fix for a region write term left dangling when its enable register is converted.
  - The CPU backend is not packaged, as Vortex removed Foldsim-CPU (`TARGET=cpu`): `libexec/foldsim_cpu/`
    (`circt-opt`, `arcilator`, `opt`, `llc`), `bin/foldsim_cpu.py` and `share/foldsim/shell/cpu/`. A Vortex tree
    that still has the cpu target cannot run it on this release. `hw` and `avedsim` are unaffected.
  - The bundle has 184 files: v3.0.10's 186, less the 6 of the CPU backend, plus the 4 files of the two new endpoints
    (`foldsim_tctl.sv` and `foldsim_hmem.sv`, each in `bin/rtl/kernel/` and `share/foldsim/shell/rtl/`).
- How it was built: from a clean clone of exactly that commit, with `ci/foldsim_install.sh`'s configuration (Release,
  libstdc++ static, lld). Each OS was built against its own CIRCT `90c5fd313` build tree, the one v3.0.8 to v3.0.10
  used. The bundles were packed by `ci/toolchain_prebuilt.sh --foldsim` without `libexec/`:
  - `ubuntu/focal` in `ubuntu:22.04` (GCC 11.4);
  - `rhel/9` on RHEL 9.8 with gcc-toolset-13 (GCC 13.3).
- Checks:
  - Both bundles list and extract. Their file lists differ from v3.0.10 only as described above.
  - `foldsim-opt` and `beacon-opt` need at most `GLIBC_2.34`. On `rhel/9` they also need `liblzma.so.5`, which
    comes from `xz-libs`, part of every EL9 base install.

### v3.0.10 (2026-12-17)

v3.0.9 with TFU fixes in llvm-vortex and pocl. The changed bundles are `llvm-vortex` and `pocl`, on `ubuntu/focal` and
`rhel/9`. Every other bundle, `mesa-vortex` and `chipstar` included, is byte-identical to v3.0.9 (`db2e759`).
llvm-vortex stays in 50 MB parts (`llvm-vortex.tar.bz2.parta*`). Vortex's `isa:tfu-fastmath` test checks the code the
compiler emits for `sqrtf`, which changes here: move `TOOLCHAIN_REV` to `v3.0.10` together with the matching test.

- **llvm-vortex** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/llvm` `vortex_3.x` @ `16fe15343965`, eight commits on
  v3.0.9's `33b683372de4`, all in the RISC-V backend. `clang --version` prints
  `16fe15343965bb2def799b315a85cf926f1899c2`.
  - Under `xvortextfu`, `sqrtf` is always `fsqrt.s`. v3.0.9 used `x * rsqrt(x)` with `-mrecip=sqrt`, which is slower.
    `1 / sqrtf(x)` still uses `vx_rsqrt.s`.
  - Under `xvortextfu`, fast-math `expf` and `exp10f` of a large negative input return 0. v3.0.9 returned NaN for `x`
    below about -2.36e38 (`expf`) and -1.02e38 (`exp10f`).
  - `__builtin_readcyclecounter` reads `mcycle` on Vortex and now runs, at both XLENs. v3.0.9 compiled it to the `cycle`
    CSR, which Vortex does not have, and the program aborted. `__builtin_readsteadycounter` is a compile-time error:
    Vortex has no such clock.
  - The cost model prices TFU sequences and the rounding functions by their real length, which can change what the
    optimizer speculates or unrolls around them. The TFU instructions have a scheduling class, for `llvm-mca`.

  `llvm-spirv` is v3.0.9's binary (SPIRV-LLVM-Translator `df411ebb6635`).
- **pocl** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/pocl` `vortex_3.1` @ `7ce9eaadd59f`, four commits on v3.0.9's
  `c3056c91ba18`.
  - With `-cl-fast-relaxed-math` or `-cl-unsafe-math-optimizations` on a device with a TFU, scalar `tan`, `pow` and
    `powr`, and the vector forms of every function that has a TFU version, run on it. v3.0.9 ran them in software.
    Builds without these options, and devices without a TFU, do not change. SPIR-V programs do not get this.
  - A SPIR-V program that calls a builtin on vectors, such as `sin(float4)`, links.
  - A SPIR-V module with an unsupported extension, an unknown instruction set or a newer version fails in
    `clBuildProgram` with the reason in the build log. v3.0.9 called `exit()` inside the application, which could hang a
    HIP program.
  - The kernel library has the driver's target triple, so `-Werror` builds of SPIR-V programs no longer fail on a
    triple warning.
  Configuration and file list as in v3.0.9.
- **Not rebuilt:**
  - `mesa-vortex` (`530f10e87d96`). Every installed LLVM header is the same except the revision stamp, no intrinsic ID
    moves, and only `libLLVMRISCVCodeGen` exports other symbols, which are internal to it. The only device code compiled
    when Mesa is built is its front-end kernel, one per XLEN, with `xvortex` but not `xvortextfu`. Compiled with each
    OS's new clang, both images are byte-identical to the embedded ones; v3.0.9's clang reproduces them too. Shaders are
    compiled at run time by the installed clang, so they get the new code generation. Mesa's shader cache does not
    notice a new compiler at the same `TOOLDIR`: clear `~/.cache/vortexpipe` after an upgrade in place.
  - `chipstar` (`1673eaad2fcb`). Its device libraries are SPIR-V and its host libraries x86-64, so no RISC-V code
    generation is in it. Its four `lib/llvm` pass plugins load into this LLVM's `opt`. `libCHIP.so` still names
    `33b683372de4` as the compiler that built it.
  - `libc32`, `libc64`, `libcrt32`, `libcrt64`. They do not enable `xvortextfu`. The other changes only affect rounding
    functions, which aborted the compiler that built these libraries (`a0df07abbec2`), and the cycle and steady
    counters, which they do not read.
- Known limits, all as in v3.0.9:
  - `mesa-vortex`: a Vulkan draw on a device built with `VX_CFG_VM_ENABLE` page faults, as the driver creates its buffers
    without write access (`vortexgpgpu/mesa#2`, fixed on `vortex_3.1` after this build).
  - `pocl`: without relaxed math, single-precision `exp10` errs by up to 3.88 ULP where OpenCL C allows 3, and `sinpi`,
    `cospi` and `tanpi` exceed their limits from `|x|` of about 0.83, 0.42 and 0.41, with an error that grows with `|x|`.
    HIP's `exp10f`, `sinpif` and `cospif` call them.
- How it was built: as v3.0.9, incrementally from its build trees; pocl against a Vortex `a506bf3aa` SDK built with each
  OS's new llvm-vortex. `ubuntu/focal` uses Ubuntu 22.04 GCC 11.4.0, binutils 2.38 and glibc 2.35; `rhel/9` AlmaLinux 9
  GCC 11.5.0, binutils 2.35.2 and glibc 2.34, each from a sysroot of its OS's packages.
- Checks:
  - Every bundle lists and extracts to its staged tree. File lists match v3.0.9 on both slots: 3961 entries in
    `llvm-vortex`, 148 in `mesa-vortex`, 157 in `chipstar`, and 36 (`ubuntu/focal`) and 59 (`rhel/9`) in `pocl`.
  - Every ELF has v3.0.9's `NEEDED` list and needs no newer `GLIBC`/`GLIBCXX` version than its v3.0.9 counterpart. The
    ceilings are v3.0.9's: `GLIBC_2.35` / `GLIBCXX_3.4.30` (`ubuntu/focal`) and `GLIBC_2.35` / `GLIBCXX_3.4.29`
    (`rhel/9`) in `llvm-vortex`, `GLIBC_2.34` / `GLIBCXX_3.4.29` in `pocl`. Every ELF loads with nothing undefined
    through its OS's `ld.so`, except chipStar's four pass plugins, which take LLVM's symbols from `opt`.
  - `llvm-objdump` decodes all seven TFU instructions.
  - All four bundles, installed by Vortex's `ci/toolchain_install.sh` into an empty `TOOLDIR` on each OS slot, pass 31
    cases on SimX at XLEN 32 and 64, with Vortex `021eed41a` (master `c6ee66cc5` plus the matching `isa:tfu-fastmath`
    test): four `isa:tfu` cases, one OpenCL, one Vulkan and one HIP suite case, and OpenCL and HIP math programs on a
    device with and without a TFU. New since v3.0.9: the cycle counter runs, and relaxed `tan`, `pow` and `float4`
    `sin` run on the TFU, `pow` and `sin` within OpenCL's relaxed error limits and `tan`, which has none, within 2^-10.
    On v3.0.9 both of these checks fail.
  - Not run: RTL simulation. The `rhel/9` bundles ran on Ubuntu 24.04 with EL9's `libedit.so.0`, not on an EL9 host.

### v3.0.9 (2026-12-17)

v3.0.8 with the Vortex TFU: llvm-vortex adds the TFU instructions as the RISC-V vendor extension `xvortextfu`, and
pocl, Mesa and chipStar are rebuilt against it with TFU support. The changed bundles are `llvm-vortex`, `pocl`,
`mesa-vortex` and `chipstar`, on `ubuntu/focal` and `rhel/9`. Every other bundle is byte-identical to v3.0.8
(`e310857`). llvm-vortex stays in 50 MB parts (`llvm-vortex.tar.bz2.parta*`). Vortex needs this version from
`TOOLCHAIN_REV=v3.0.9` on for its TFU fast-math kernels and their disassembly check: v3.0.8's clang ignores
`xvortextfu` with a warning, and its `llvm-objdump` cannot decode the instructions.

- **llvm-vortex** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/llvm` `vortex_3.x` @ `33b683372de4`, seven commits on
  v3.0.4's `a0df07abbec2`. The first four add the seven TFU instructions (`vx_rcp.s`, `vx_rsqrt.s`, `vx_ex2.s`, `vx_lg2.s`,
  `vx_sinpi.s`, `vx_cospi.s`, `vx_tanh.s`) to the assembler and `llvm-objdump` as `xvortextfu`, with their
  intrinsics and clang builtins, lower `afn` f32 transcendentals to the TFU and use the TFU `rcp` and
  `rsqrt` for divide and square-root estimates (`-mrecip`), all gated on `xvortextfu`, which Vortex
  enables only for TFU kernels. The other three fix compiler aborts that v3.0.8 has too: every `floorf`, `ceilf`,
  `truncf`, `rintf`, `roundf` and `roundevenf` (and their `double` forms on RV64), now 13 instructions without a
  branch, and `__builtin_readcyclecounter` on RV32. That builtin compiles now but still does not run on Vortex, at
  either XLEN: it reads the `cycle` CSR, and Vortex has only `mcycle`; use `vx_rdcycle()`. `clang --version` prints
  `33b683372de44ad571b49bba353a5652aa0e9411`. The 7 new
  RISC-V intrinsics renumber the later targets' intrinsic IDs, so pocl, Mesa and chipStar are rebuilt against it.
  `llvm-spirv` is still SPIRV-LLVM-Translator `df411ebb6635`, rebuilt against this LLVM.
- **pocl** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/pocl` `vortex_3.1` @ `c3056c91ba18`, eight commits on v3.0.8's
  `6b98cc8d4f5c`. On a device with a TFU, f32 `native_*` and `half_*` transcendentals, and `exp*`, `log*`, `sin`,
  `cos` and `tanh` in fast-math code, run on it. Fast-math divides and the `rsqrt` functions do too where the device
  reports that its TFU keeps pace with the FPU. `sqrt`, default divides and correctly-rounded builds stay on the FPU.
  The TFU variant of the kernel library is in two new files, `share/pocl/kernel-riscv{32,64}-tfu.bc`; the driver
  needs them on a TFU device. Without a TFU the program binaries do not change. `CL_DEVICE_SINGLE_FP_CONFIG` now
  describes the device's FPU, not the build host's, and `native_*` calls from SPIR-V link. The last five commits fix
  programs that did not build with v3.0.8 either: `half_*` on a device without a TFU; `erf`, `modf`, `remquo`,
  `tgamma` and 13 more `libm` builtins, `lgamma_r` and `double` `nextafter`; and, from SPIR-V (HIP), `fma`,
  builtins with an out-pointer such as `sincos`, and indexed `__local` arguments.
  Configuration as in v3.0.4: ICD-only, relative `.icd`, SPIR-V, rv32 and rv64 kernel bitcode, `lib/`.
- **mesa-vortex** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/mesa` `vortex_3.1` @ `530f10e87d96`, one commit on
  v3.0.4's `d6393456d15`, which is now published there too. On a device whose capability bits report a TFU,
  `vortexpipe` takes `exp2`, `log2`, `pow`, `sin` and `cos` from it, and 32-bit divide, reciprocal and
  `inversesqrt` where the device reports that its TFU keeps pace with the FPU (`VX_ISA_TFU_RCP_FAST`,
  `VX_ISA_TFU_RSQRT_FAST`). Exact (`NoContraction`) and 64-bit operations and `sqrt` stay on the FPU. Without a TFU
  the shader binaries do not change. The front-end kernels `vortexpipe` embeds are compiled from Vortex
  `a506bf3aa`. `ci/mesa_install.sh`'s options, relative ICD `library_path`, `libvulkan_lvp.so` linked with
  `-z nodelete`.
- **chipstar** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/chipStar` `vortex_3.x` @ `1673eaad2fcb`, two commits on
  v3.0.8's `3929f054ecc1`. `hipcc` passes `-ffast-math` and `--use_fast_math` to the device compile, where they
  turn float math functions into OpenCL `native_*` and let a divide use a reciprocal. Configured with
  `CHIP_NATIVE_FAST_INTRINSICS=ON`, CUDA's fast intrinsics (`__expf`, `__fdividef`, ...) use `native_*` in every
  build. Intrinsics with a stated rounding (`__fdiv_rn`, `__fsqrt_rn`, ...) stay exact under either option.
  Built as `ci/chipstar_install.sh` does (`CHIP_TARGET_POINTER_WIDTHS="32;64"`, no tests or docs) with this
  llvm-vortex's clang; its four `lib/llvm` pass plugins load into this LLVM's `opt`.
- **Not rebuilt:** `libc32`, `libc64`, `libcrt32`, `libcrt64`. The new LLVM changes the code only under
  `xvortextfu`, which they do not enable, and where v3.0.8's aborts. With v3.0.8's LLVM and `b2e45a7f3b55`, all 101 test kernels of Vortex
  `c7f5340f8` per XLEN are byte-identical, and `libvortex.a` differs only in `.comment`.
- How it was built: pocl, Mesa and chipStar against a Vortex `a506bf3aa` SDK, and each OS's llvm-vortex above.
  Neither slot could use a container on the build host, so each one is built with its OS's toolchain from a
  sysroot of that OS's packages:
  - `ubuntu/focal`: Ubuntu 22.04 GCC 11.4.0 (`11.4.0-1ubuntu1~22.04.5`), binutils 2.38, glibc 2.35;
  - `rhel/9`: AlmaLinux 9 GCC 11.5.0 (`11.5.0-17.el9_9.alma.1`), binutils 2.35.2, glibc 2.34.
  chipStar is compiled by clang against the same sysroots. The baked install prefixes are v3.0.8's.
- Checks:
  - Every bundle lists and extracts to its staged tree. Except for pocl's two new files, file lists match v3.0.8:
    `llvm-vortex` 3961 entries on both, `pocl` 36 (`ubuntu/focal`) and 59 (`rhel/9`), `mesa-vortex` 148 and
    `chipstar` 157 on both. `pocl` adds `kernel-riscv32-tfu.bc` and `kernel-riscv64-tfu.bc`, its libraries for TFU
    devices.
  - Every ELF has v3.0.8's `NEEDED` list and needs no newer `GLIBC`/`GLIBCXX` version than its v3.0.8
    counterpart: at most `GLIBC_2.34` / `GLIBCXX_3.4.29`, except the `GLIBC_2.35`/`GLIBCXX_3.4.30` symbols that
    v3.0.8's `libLLVMSupport` and `libLLVMExegesis` already need. Every ELF loads with nothing undefined through
    its OS's `ld.so` (`LD_BIND_NOW`, sysroot and bundle libraries only), except chipStar's four pass plugins, which
    take LLVM's symbols from `opt`, as in v3.0.8.
  - clang accepts `-march=rv32imaf_xvortextfu` and `rv64imafd_xvortextfu`; `llvm-objdump` decodes all seven
    TFU instructions, and a Vortex TFU kernel compiles, links and disassembles with its TFU instructions named.
  - llvm-vortex installed by Vortex's `ci/toolchain_install.sh` into an empty `TOOLDIR` (`ubuntu/focal`, at `b2e45a7f3b55`,
    before the three fixes): the `isa:tfu` cases pass for XLEN 32 and 64 on SimX, rtlsim and xrtsim, and the TFU cycle-parity cases for
    XLEN 32 (the only XLEN they run at).
  - All four bundles, installed the same way on each OS slot, pass 29 cases on SimX with Vortex `a506bf3aa` (the
    `isa:tfu` cases with the TFU branch `850be5097`), at XLEN 32 and 64: four `isa:tfu` cases, one OpenCL, one Vulkan and one HIP
    suite case, and OpenCL and HIP math programs on a device with and without a TFU (rounding, `fract`, `half_*`,
    `fmaf`, `sincosf`). On a TFU device the OpenCL, HIP and Vulkan (XLEN 32) programs contain TFU instructions; on one without, none
    do. The `rhel/9` bundles ran on Ubuntu 24.04 with EL9's `libedit.so.0`, not on an EL9 host.

### v3.0.8 (2026-12-11)

v3.0.7 with a new Foldsim bundle that finds a design's classes itself. Only `foldsim` changes, on `ubuntu/focal`
and `rhel/9`. Every other bundle is byte-identical to v3.0.7 (`27b2c83`), including `beacon` (`bf6d2b5`) and
`circt` (`90c5fd313`). The Foldsim bundles stay in 50 MB parts (`foldsim.tar.bz2.parta*`).

- **Foldsim** (`ubuntu/focal`, `rhel/9`): `orcaslab/foldsim` `04246e3c4` (branch `feature/auto-discovery`, on
  `main` `08d5bf80`). `foldsim --discover` runs `foldsim-lift --discover` on the design and folds the classes and
  lift units it finds, so a design needs no class or lift list. `foldsim_flow.py` binds the kernel's control
  endpoint by port name when there is no manifest. A manifest still works, as an optional override. Vortex's
  Foldsim flow needs this version from `TOOLCHAIN_REV=v3.0.8` on. Its `third_party/beacon` submodule stays at
  `f28fec7`. `foldsim-opt --version` prints `CIRCT 90c5fd313` and `foldsim 04246e3c4`. The bundle has 186 files,
  as in v3.0.7.
- How it was built: from a clean clone of exactly that commit, with Vortex's `ci/foldsim_install.sh` and
  `ci/toolchain_prebuilt.sh --foldsim`, against v3.0.7's CIRCT `90c5fd313` installation:
  - `ubuntu/focal` in `ubuntu:22.04` (GCC 11.4, Python 3.10);
  - `rhel/9` in `rockylinux:9` (GCC 11.5, Python 3.9).
- Checks: packaging only. No lit suite ran for this refresh; Foldsim's suites ran on the branch.
  - Both bundles list and extract.
  - `foldsim-opt`, `beacon-opt` and `arcilator` need at most `GLIBC_2.34`, with no library missing on a clean
    `ubuntu:22.04` and `rockylinux:9`.
  - `foldsim --help` runs in both build images.
  - `foldsim-lift --discover` and `foldsim --discover` run on a small design (with a Python that has pyslang).

### v3.0.7 (2026-12-10)

v3.0.6 with new Beacon and Foldsim bundles for the KV260 and U55C targets. The changed bundles are `beacon` and
`foldsim`, on `ubuntu/focal` and `rhel/9`. Every other bundle is byte-identical to v3.0.6 (`4188cf2`), including
`circt` (`90c5fd313`). The Foldsim bundles stay in 50 MB parts (`foldsim.tar.bz2.parta*`).

- **Beacon** (`ubuntu/focal`, `rhel/9`): `orcaslab/beacon` `bf6d2b5`, which fast-forwards `main` (`f28fec7`) and
  adds `73a0257` and `1d94b5f`. It adds device profiles: `calibrations/devices.json`, `bin/beacon_devices.py`,
  `beacon capacity --device <profile|part> [--shell]` (does the run fit the die or the shell's region) and
  `beacon run --device`. It adds the KV260 (xck26) calibrations `calibrations/kv260_{timing,region,learned}.json`,
  generic term fitting, and `beacon_db` fixes. `beacon-opt --version` prints `CIRCT 90c5fd313` and
  `beacon bf6d2b5ac`. The bundle is v3.0.6's 11 files plus these 5: `beacon_devices.py`, `devices.json` and the
  three `kv260_*.json` files.
- **Foldsim** (`ubuntu/focal`, `rhel/9`): `orcaslab/foldsim` `08d5bf80`, which fast-forwards `main` (`ee63782b9`)
  by one commit. It adds the U55C with an XRT host flow, `gen_platform --target-bytes`, the KV260 as a region
  (`bin/foldsim_kv260.json`), the manifest's `[platform] axi_cache` / `axi_prot` keys (a kernel with AXI attributes),
  and the SLL-check fix. Its `third_party/beacon` submodule stays at `f28fec7`. `foldsim-opt --version` prints
  `CIRCT 90c5fd313` and `foldsim 08d5bf802`. The bundle is v3.0.6's 185 files plus `foldsim_kv260.json`.
- How they were built: from clean clones of exactly those two commits. Vortex's `ci/beacon_install.sh`,
  `ci/foldsim_install.sh` and `ci/toolchain_prebuilt.sh --beacon --foldsim` (Vortex `master` `37da6cac3`) ran
  against v3.0.6's CIRCT `90c5fd313` installation:
  - `ubuntu/focal` in `ubuntu:22.04` (GCC 11.4, Python 3.10);
  - `rhel/9` in `rockylinux:9` (GCC 11.5, Python 3.9).
- Checks: packaging only. No lit suite ran for this refresh.
  - Every bundle lists and extracts.
  - `foldsim-opt`, `beacon-opt` and `arcilator` need at most `GLIBC_2.34`, with no library missing on a clean
    `ubuntu:22.04` or `rockylinux:9`.
  - `beacon version`, `beacon capacity --help`, `beacon run --help` (`--device`) and `foldsim --help` run on
    Python 3.10 and 3.9.
  - `beacon version`'s driver line still reads `beacon unknown`, as in earlier releases: Beacon does not install
    its `beacon_version.txt`. `beacon-opt` names the revision.

### v3.0.6 (2026-12-08)

v3.0.5 with the Foldsim bundles of Foldsim's CPU backend, now in 50 MB parts (`foldsim.tar.bz2.parta*`, which Vortex's
`ci/toolchain_install.sh` fetches until a 404, as `circt`). Every other bundle is byte-identical to v3.0.5 (`8502b9a`).

- **Foldsim** (`ubuntu/focal`, `rhel/9`): `orcaslab/foldsim` `ee63782b9` on CIRCT `90c5fd313`: `orcaslab/foldsim`
  `0c59d5d5` (main) with the CPU backend (`feature/cpu`), `foldsim-lift` installed from the flow's lift (`sets`,
  `--max-generate-steps`) and the profile tools reading TOML on Python 3.10 (`tomllib`, else `tomli`). Published on
  `orcaslab/foldsim` main. The CPU backend compiles a design's classes into a C++ simulator with the
  kernel's host interface: `bin/foldsim_cpu.py`, the shell's `cpu` host (`share/foldsim/shell/cpu`), and in
  `libexec/foldsim_cpu` the `circt-opt`, `arcilator`, `opt` and `llc` of the CIRCT Foldsim is built on (so the CIRCT
  bundle stays v3.0.5's). `foldsim-opt --version` prints `CIRCT 90c5fd313` and `foldsim ee63782b9`.
  - `ubuntu/focal`: built in `ubuntu:22.04` (GCC 11.4, Python 3.10) with Vortex's `ci/foldsim_install.sh`.
  - `rhel/9`: built in `rockylinux:9` (GCC 11.5, Python 3.9) with the same script, on CIRCT `90c5fd313` built there
    with `ci/circt_install.sh`.
  - Both: check-foldsim without Verilator: 165 passed, 277 unsupported, 0 failed. Needs at most `GLIBC_2.34`; no
    library missing on a clean `ubuntu:22.04` / `rockylinux:9`; every Python tool parses on 3.9 and 3.10 and
    `foldsim_cpu.py --help` runs. 185 files.
  - Vortex `foldsim` driver, `cpu` target, `h100` profile, 1 core, on the `ubuntu/focal` bundle: `sgemm_tcu` PASSED
    (13,518 target cycles, 723 target cycles/s); `raycast` PASSED (1,014,308 target cycles, 672 target cycles/s) on
    the bundle of Foldsim `93f5426a`, which differs from `ee63782b9` only in how `foldsim_cpu.py` writes an output
    port's name (no backslash in an f-string expression, for Python < 3.12).

### v3.0.5 (2026-12-01)

v3.0.4 with the Foldsim, Beacon and SLASH bundles of the Foldsim sign-off. Every other bundle is byte-identical to
v3.0.4 (`dcb1da8`); `circt` stays at `ab733d13d` (Beacon's gate baselines key on its version line, as in v3.0.4).

- **Foldsim** (`ubuntu/focal`, `rhel/9`): `orcaslab/foldsim` `6505fb20e` on CIRCT `90c5fd313`, Beacon submodule
  `f28fec7c9`. **Not yet published on `orcaslab/foldsim`.** Since v3.0.4's `5f4df13`: the virtual-memory kernel shell
  (pools, groups, static ports), link engines, the kernel drain-then-reset (`foldsim_axi_drain`, `foldsim_afu_reset`,
  its status registered at the sequencer by `foldsim_drain_rx`, the drain gates floorplanned beside the memory
  endpoint), the registered memory-endpoint boundary, the control endpoint's start/busy fix, `foldsim --help` (a bare
  `%` in one help string), the endpoint's shorter logic paths, the V80 image hooks (per-SLR pblocks,
  `FOLDSIM_STOP_AFTER`, `escape_pblock.tcl`, `kernel_fanout.xdc`), per-read-port ultra RAM copies.
  `foldsim-opt --version` prints `CIRCT 90c5fd313` and `foldsim 6505fb20e`.
  - `rhel/9`: native EL9 (gcc-toolset-13, lld, static libstdc++). check-foldsim (Verilator 5.050): 346 tests, 345
    passed, 1 unsupported, 0 failed; check-beacon 28/28.
  - `ubuntu/focal`: built in `ubuntu:22.04` (GCC 11.4, Python 3.10) with Vortex's `ci/foldsim_install.sh`. check-foldsim
    without Verilator: 152 passed, 194 unsupported, 0 failed. Needs at most `GLIBC_2.34`; no library missing on a clean
    `ubuntu:22.04`.
  - The file lists add the new flow hooks and kernel RTL (152 -> 180 entries); nothing is removed.
- **Beacon** (`ubuntu/focal`, `rhel/9`): `orcaslab/beacon` `f28fec7c9` (**not yet published**): a block ROM's registered
  read priced as block RAM (`beacon-block-roms`), and `beacon-validate-rom.test` requires numpy as `beacon validate`
  does. check-beacon: 28/28 on `rhel/9`; 27 passed + 1 unsupported (no numpy) in `ubuntu:22.04`.
- **SLASH** (`ubuntu/focal`): `orcaslab/slash` `7362fa0d` (**not yet published**), packaged as v3.0.3's: the
  control-path firewall in front of every kernel, the RM drain contract (`drain=` in the link config, vrtd's
  drain-then-reset before a design write over a live RM), vrtd keeping the clock at the last client's exit, and
  libvrt's read-only open (no clock change). 344 entries (v3.0.4: 334).
- **16-SM result**: the card-verified 16-SM image is the k16f image at 100 MHz (routed at 10.000 ns, WNS +0.024 ns,
  0 routing errors): 31 of 32 V80 card runs EXACT, `demo` froze at the launch timeout. It **predates the release
  kernel** (no drain-then-reset); a 16-SM image of the release kernel is a follow-up. See Foldsim's `docs/results.md`.

### v3.0.4 (2026-11-26, updated 2026-11-28)

**Update (2026-11-28).** The `v3.0.4` tag moved from the original release
(`22005d5`) to this commit. The mesa-vortex and pocl bundles are rebuilt, and
llvm-vortex's SPIR-V translator is rebuilt. Every other bundle is
byte-identical to the original v3.0.4.

- **pocl** (`ubuntu/focal`, `rhel/9`): `vortexgpgpu/pocl` `vortex_3.1` @
  `6b98cc8d4f5c`. That is `vortex_3.1`'s `e6df1d510` plus the three
  `vortex_3.x` commits `vortex_3.1` lacked, forward-ported with identical
  patches: `49593dcdc` (atomic_cmpxchg under contention, float
  `atomic_xchg`, `atom_*`), `7fac914a7` (barrier and fence lowering) and
  `471f88096` (TEX descriptor written only when it changes). Its tree is
  identical to `vortex_3.x` `471f88096` plus `e6df1d510`, so `vortex_3.1`
  holds everything `vortex_3.x` has. The Vortex device
  driver now writes the mip-0 width and height in texels to the TEX unit's DCR
  `0x042` (`VX_DCR_TEX_DIM`), which is how Vortex has read that DCR since
  `f2d4c7edc`. v3.0.3 and the original v3.0.4 wrote their log2
  (`VX_DCR_TEX_LOGDIM`) instead. A 16x16 image was therefore sampled as a 4x4
  texture, and `tests/opencl` `image_ff`, `image_ff_linear`, `image_ff_bgra`
  and `image_hwsw` failed on SimX and rtlsim.
  - `e6df1d510` is the only `vortex_3.1` commit since the branches split at
    `5e06f2f44`. Without the three forward ports, `vortex_3.1`'s kernel
    library lacks 47 symbols, among them the 44 `atom_*` functions and the
    float `atomic_xchg`, so kernels that use them fail to build.
    No other Vortex ABI that PoCL hardcodes (TEX DCRs, `vx_tex` encoding,
    coordinate format) differs from Vortex `06c3635be`.
  - Configuration is the same as the original v3.0.4: ICD-only, relative
    `.icd`, SPIR-V, rv32 and rv64 kernel bitcode, `lib/`.
  - Built against each OS's updated llvm-vortex (below; PoCL links the
    translator library statically) and a Vortex `46012cc0f` SDK, identical to
    `06c3635be`'s apart from the install prefix. `rhel/9` is
    native EL9 (GCC 11.5). `ubuntu/focal` is built in `ubuntu:22.04` (GCC
    11.4); until this update that slot held the 2026-11-18 build.
  - File lists are unchanged: `rhel/9` has 57 entries including
    `include/CL`, `ubuntu/focal` has 34.
  - The kernel bitcode is byte-identical in the two bundles. Against the
    original v3.0.4's, it differs only in inline-asm source-location metadata.
  - Both need at most `GLIBC_2.34` / `GLIBCXX_3.4.29`, `ldd -r` reports
    nothing undefined, and `libpocl` loads under `LD_BIND_NOW`.
- **llvm-vortex** (`ubuntu/focal`, `rhel/9`): the original v3.0.4's
  `a0df07abbec2` build, with only `llvm-spirv` and the translator library
  rebuilt (`bin/llvm-spirv`, `lib/libLLVMSPIRVLib.a`, `include/LLVMSPIRVLib/*`).
  - The translator is now SPIRV-LLVM-Translator `llvm_release_200` @
    `df411ebb6635`, the one v3.0.3's `ubuntu/focal` bundle ships, instead of
    branch head `33bd8b8a`.
  - Why: clang's HIP-on-SPIR-V link, which chipStar's `hipcc` drives, runs
    `llvm-spirv --spirv-max-version=1.1 --spirv-ext=+all`. Translators from
    `2a0cfc1b` on (`SPV_KHR_float_controls2`, committed 2026-10-12) decorate
    fast-math operations with that extension, which needs SPIR-V 1.2. Every
    `tests/hip` build then failed in hipspv-link with exit 17 ("restricted
    to at most 1.1 ... requires SPIR-V version 1.2"). This affected the
    original v3.0.4 on both OSes, and v3.0.3's `rhel/9` bundle.
  - Built as the original v3.0.4's was: Release, against each OS's installed
    `a0df07abbec2`.
  - The file list is unchanged (3961 entries). Everything outside those 5
    files is byte-identical.

- **mesa-vortex** (`ubuntu/focal`, `rhel/9`): built from Mesa commit
  `d6393456d15`. **That commit is not yet published on `vortexgpgpu/mesa`.**
  It is a fast-forward (83 commits) of `vortexgpgpu/mesa` `vortex_3.1`
  `f14e52d6aaf`, which contains every `vortex_3.x` commit, up to
  `fc5b07ad81d`; until it is pushed there, this bundle's source is not on
  GitHub. It has the current
  `vortexpipe` driver, `libvulkan_lvp.so` linked
  with `-z nodelete`, and descriptor-mode TEX. The original v3.0.4 still
  shipped the 2026-10-11 build, whose driver predates the Vortex runtime and
  device interface of the current Vortex tree: on it the Vulkan SimX `rtquery`
  test gets 522 of 4096 pixels wrong. That build's ICD is also not `nodelete`,
  so with a loader older than `v1.4.333` (EL9 ships 1.4.328) an allocation
  failure in `vkCreateInstance` unmaps the ICD under a live instance.
  `ci/vk_loader_check.sh` now reports `nodelete=yes`.
  Built with `ci/mesa_install.sh`'s options (`platforms=x11,wayland`,
  `llvm=enabled`, `cpp_rtti=false`, `gallium-drivers=llvmpipe,vortexpipe`,
  `vulkan-drivers=swrast`) against each OS's `a0df07abbec2` llvm-vortex.
  `rhel/9` is now a native EL9 build (`almalinux:9`, GCC
  11.5); until this update that slot held the focal binary. `ubuntu/focal` is
  built in `ubuntu:22.04` (GCC 11.4). Both need at most `GLIBC_2.34` and
  `GLIBCXX_3.4.29`, and resolve every import (`ldd -r`). The front-end
  kernels `vortexpipe` embeds are compiled from Vortex `459df51e2`
  (`sw/gfx`, `sw/common`, `sw/kernel` and its generated config headers) and
  are byte-identical in the two bundles; rebuilt from Vortex `06c3635be`
  they are byte-identical again. The
  bundles have the original v3.0.4's file list (148 entries) and a relative ICD
  `library_path`. Compared with the original v3.0.4, the ICD also links
  `libzstd.so.1` (shader-cache compression). The `rhel/9` ICD no longer needs
  `libunwind.so.8`; the `ubuntu/focal` one still does, as in the original
  v3.0.4 (Vortex's `ci/install_dependencies.sh --vulkan` installs `libunwind8`).

Checked on a `rhel/9` install of these bundles, with Vortex `06c3635be` and
no `POCL_PATH` or `MESA_PATH` override:
- `image_ff`, `image_ff_linear`, `image_ff_bgra` and `image_hwsw` pass on
  SimX and rtlsim, x32 and x64. SimX and rtlsim retire the same instructions.
  With the original v3.0.4's pocl, all four fail.
- `vecadd`, `sgemm`, `image_copy`, `image_linear` and `hybridsort` (SimX x32)
  pass with the same instruction and cycle counts as the original v3.0.4's
  pocl.
- `tests/hip` `hip-1` passes on SimX x32 and x64, and `hip-4` on xrtsim x32.
  With the original v3.0.4's translator they fail in hipspv-link.
- `ubuntu/focal` (`ubuntu:22.04`): `ldd -r` reports nothing undefined, and
  `tests/hip` vecadd builds for x32.

Checked again with the `vortex_3.1` pocl installed (`rhel/9`), with Vortex
`46012cc0f` and no `POCL_PATH` or `MESA_PATH` override. Every count equals the
`742664ac0615` build's (the same pocl tree, built earlier):
- SimX x32: `image_ff` 8,456, `image_ff_linear` 8,712, `image_ff_bgra` 8,584,
  `image_hwsw` 934,832, `vecadd` 448, `sgemm` 334,864 instructions; `tests/hip`
  `hip-1` passes (its vecadd 1,511, sgemm 593,111); the Vulkan `triangle`
  passes with 67,468 (`nodelete=yes`).
- rtlsim x32: `image_ff` passes with 8,456 instructions.
- `ubuntu/focal`, end to end in a CI-like `ubuntu:22.04` container (Vortex's
  `ci/install_dependencies.sh --vulkan`, then `ci/toolchain_install.sh` from
  this commit), SimX x32: `image_ff` 8,456, `vecadd` 448, `hip-1` (vecadd
  1,511, sgemm 593,111) and the Vulkan `triangle` 67,468 pass, with the same
  counts as on `rhel/9`.

**Original release (2026-11-26, `22005d5`).**

v3.0.3 (`d3d3390`) plus a fixed llvm-vortex, the bundles built with it
(libc, libcrt, `rhel/9` pocl), fixed Foldsim and Beacon, and a new Vulkan
loader bundle. Every other bundle is byte-identical to v3.0.3: CIRCT
(`orcaslab/circt` `90c5fd313`), verilator, yosys, sta, riscv-gnu, chipStar,
mesa-vortex, the `ubuntu/focal` pocl, sv2v, gem5 and SLASH.

- **llvm-vortex** (`ubuntu/focal`, `rhel/9`): `vortex_3.x` @
  `a0df07abbec2` ("A join is never duplicated": `VX_JOIN` is not
  duplicable), built as before (`ubuntu:22.04` GCC 11.4; EL9 system GCC 11),
  with `llvm-spirv`. v3.0.3's `a81a5957f406` duplicated `vx_join` blocks,
  which emptied the IPDOM stack at run time ("IPDOM stack is empty!") and
  crashed the register allocator. It also crashed on musl's `wordexp.c`,
  `lookup_serv.c` and `resolvconf.c` (invalid `vx_split`/`vx_join` dominance
  after instruction selection) and never finished `getgr_a.c`. With
  `a0df07abbec2` all four compile in about a second and pass
  `-verify-machineinstrs`. Same installed file list as v3.0.3 (the focal
  bundle drops a stale `include/llvm/IR/IntrinsicsRISCVXVortex.td`, deleted
  upstream).
- **libc32/libc64**: musl v1.2.5 rebuilt with `a0df07abbec2`. The previous
  libc was compiled on 2026-05-17 by llvm-vortex `87f0227cb`, whose
  divergent-branch lowering turned a `>=` select into `>` (fixed by
  llvm-vortex `69af3fd0084d`): musl's `rint`, and `nearbyint` through it,
  returned `-0.0` for `+0.0` on RV64. Same 245 files and 1346 objects as
  before. riscv32 `setjmp`/`longjmp` use `fsw`/`flw` under `ilp32f` (as in
  v3.0). No per-file workaround is needed any more.
- **libcrt32/libcrt64**: compiler-rt builtins and crtbegin/crtend from the
  `a0df07abbec2` sources, built with that compiler (the old ones were also
  `87f0227cb`). Same 155 (rv64) and 156 (rv32) archive members as before.
- **pocl** (`rhel/9`): `vortex_3.x` @ `471f88096` (the source of both
  v3.0.3 bundles) built natively on EL9 (system GCC 11) against the `rhel/9`
  `a0df07abbec2`. v3.0.3's `rhel/9` slot held a focal binary linked against
  `a81a5957f406`, which imports the old `createLoadStoreVectorizerPass()` and
  does not load with the new LLVM. Same ICD layout as the focal bundle
  (`lib/libpocl.so*`, `etc/OpenCL/vendors/pocl.icd`, rv32 and rv64 kernel
  bitcode) plus `include/CL`, since EL9 ships no OpenCL headers. libpocl
  resolves all of its LLVM imports and loads under `LD_BIND_NOW`. The
  `ubuntu/focal` pocl, chipStar and mesa-vortex resolve all of theirs
  against the new LLVM and are unchanged.
- **Beacon** (`ubuntu/focal`, `rhel/9`): `orcaslab/beacon` `main` @
  `134d03b`, three fixes to the depth mapping. Module bodies that two
  instances share are now mapped in context (`beacon-inline-shared`, at most
  25 % more ops). `(N-1) - i` index reversals are no longer timed as carry
  chains (`beacon-lower-complement`). `a[i][w] <= 1` updates no longer keep a
  read mux under the write (`beacon-inject-in-place`). The area mapping is
  unchanged. `check-beacon` 26/26 on both OSes.
- **Foldsim** (`ubuntu/focal`, `rhel/9`): `orcaslab/foldsim` `main` @
  `5f4df13` = `7b990bb` (lane-scan crash fix: the v3.0.3 `foldsim-opt`
  segfaulted in `Scan::matchPatterns` on every design with a rotated chain,
  because GCC treats a for-condition variable read in the loop step as dead)
  with its `third_party/beacon` moved to `134d03b`, so Foldsim's built-in
  depth model matches the Beacon above. CIRCT `90c5fd313`, built as in
  v3.0.3. `check-foldsim` with Verilator 5.050: 289 passed, 1 unsupported,
  0 failed on both OSes.
- **vulkan-loader** *(new)*: Khronos Vulkan-Loader `v1.4.369`
  (`lib/libvulkan.so*`), `ubuntu/focal` built in `ubuntu:22.04`, `rhel/9` in
  `almalinux:9` (glibc <= 2.34, only libc/libm linked), with the XCB, Xlib,
  Xrandr and Wayland WSI and the distribution search paths
  (`SYSCONFDIR=/etc`). Its own test suite: 702/702 on both. Loaders before
  `v1.4.333` (EL9 ships 1.4.328.1) close the ICD twice when an allocation
  fails in `vkCreateInstance` (upstream `dc509c2de`); CTS
  `api.device_init.create_instance_device_intentional_alloc_fail` crashed
  with the EL9 loader and passes with this one, and `api.device_init`
  gives 241 Pass, 11 NotSupported, 0 Crash. Installed by Vortex
  `ci/toolchain_install.sh --vulkan-loader` (needs the Vortex change that
  moves `TOOLCHAIN_REV` to v3.0.4).

Checked on SimX with the new compiler, libc, libcrt and pocl:
- `rhel/9` (staged tree; installed tree byte-identical): rint, nearbyint,
  rintf and nearbyintf on +-0, +-0.5, +-1.5, +-2.5, NaN and +-inf, one
  thread and one input per lane: all pass on RV64 and RV32 (with the v3.0.3
  libc64, RV64 returned `-0.0` for `+0.0`). OpenCL `tests/opencl` run-simx
  (33 tests): 33/33 on x64 and x32. Vulkan rtquery, tex_fetch, blend and tess
  on x64 and x32: all pass, no device-compiler failure, no IPDOM-stack error.
- `ubuntu/focal`, installed in a clean `ubuntu:22.04`: rint all pass on RV64
  and RV32; OpenCL run-simx 33/33 on x64 and x32. `clang`, `foldsim-opt`,
  `beacon-opt` and `libvulkan.so.1` need at most glibc 2.34.

### v3.0.3 (2026-11-25, CIRCT/Beacon/Foldsim refreshed and rhel/9 added the same day)

**Refresh.** CIRCT, Beacon and Foldsim are rebuilt on `orcaslab/circt`
`main` @ `90c5fd313`. That commit fixes the memory use of CIRCT's cut-based
mapping (Synth `CutRewriter`), which `circt-opt`, Beacon's `beacon-opt` and
Foldsim use. The enumerator now frees the cuts nothing reads any more.
Before, it kept every candidate cut of every node until the module was done.
Results are byte-identical. `beacon run` max RSS: core 3.57 -> 0.73 GB,
gpu32_full 30.3 -> 7.27 GB, gpu_rtx5080 > 64 GB (OOM-killed) -> 26.4 GB.
The Beacon (`4060e3af4`) and Foldsim (`50551085`) sources are unchanged.
`circt-verilog` now prints `CIRCT 90c5fd313`. Vortex's Beacon gate keys its
baselines on that line, so baselines recorded with `ab733d13d` read STALE
until they are re-recorded.

- `ubuntu/focal`: `circt`, `beacon` and `foldsim` rebuilt in `ubuntu:22.04`
  (GCC 11.4), as before. `circt` is still one part.
- `rhel/9` *(new for these three)*: built natively on RHEL 9.8 with
  gcc-toolset-13 (libstdc++ static, glibc <= 2.34). EL9 hosts no longer need
  to patch the focal `circt-verilog`, which binds `hypot@GLIBC_2.35`.

**Original release:**

v3.0.2 plus CIRCT, Foldsim, Beacon (new) and SLASH from their
[orcaslab](https://github.com/orcaslab) `main` branches, the organization the
forks moved to. Every other bundle is unchanged from v3.0.2. All four are built
in an `ubuntu:22.04` container (GCC 11.4, glibc 2.35, Python 3.10), the CI
runners' release, and sit in the `ubuntu/focal` folders that Vortex's
`configure` selects on 20.04, 22.04 and 24.04. The v3.0.2 tag is unchanged.

- **CIRCT**: `circt-verilog`, `circt-opt` and `firtool` from `orcaslab/circt`
  `main` @ `ab733d13d`, built as Vortex `ci/circt_install.sh` builds it
  (Release, slang frontend, libstdc++ static). Only glibc is linked
  dynamically. One 50 MB part.
- **Foldsim**: `orcaslab/foldsim` `main` @ `50551085`, built on that CIRCT.
  Ships `bin/` (the `foldsim` driver, `foldsim-opt`, `foldsim-lift`) and the
  FPGA shell (`share/foldsim`). The Beacon passes left it for Beacon. This
  build includes the fixes for GCC and Python 3.10: a crash of `foldsim-opt`
  on folds with pages in HBM (a read of freed stack), compiler-dependent op
  order in the `fame5` pass, and `--manifest` reading TOML with `tomli` on
  Python 3.10 (`apt install python3-tomli`). `check-foldsim` passes.
- **Beacon** *(new)*: `orcaslab/beacon` `main` @ `4060e3af4`, built on that
  CIRCT: the `beacon` driver, `beacon-opt`, the gate summary and path tools,
  and the calibrations (`bin/`). It replaces Vortex's in-tree `ci/beacon.py`.
  Install it with `toolchain_install.sh --beacon`. `check-beacon` passes.
- **SLASH 1.0.0** *(optional, manual install)*: the Alveo V80 userspace from
  `orcaslab/slash` `main` @ `29eb84fb`, packed from its Debian packages
  without the Vivado static shell. The code is the v3.0.2 bundle's, from the
  orcaslab history; `29eb84fb` lets its Debian packaging build on 22.04
  (`dh-dkms | dkms (<< 3.0)`). Built on 22.04 now, so the Python package moves
  to `lib/python3.10/dist-packages`. Needs `libjsoncpp25`, `libxml2`, `libzmq5`,
  `libinih1`, `python3-jinja2`. Not used by CI or `toolchain_install.sh`.

Checked from the extracted tarballs on a clean `ubuntu:22.04`: the CIRCT and
Beacon binaries load with glibc alone and run; `v80-smi`, `vrtd` and `slashkit`
run with the libraries above. Vortex's Beacon gates (14 Xilinx and 14 ASIC
builds) run with these CIRCT and Beacon bundles and pass against baselines
re-recorded with them.

### v3.0.2 (2026-11-08, pocl refreshed 2026-11-18)

v3.0.1 plus a new LLVM, the pocl rebuilt on it, and two new tools. The LLVM
changes code generation, so instruction and cycle counts move against
baselines recorded with v3.0.1. The v3.0.1 tag stays on its 2026-11-02 refresh.

- **LLVM** (`ubuntu/focal`): llvm-vortex rebuilt at `vortex_3.x` @
  `f44a6bb2af4c`. Adds the XVortex wide loads and stores (`vx_flw.d/.q`,
  `vx_fsw.d/.q`) behind the new `+xvortexldstwide` target feature, and 64-bit
  atomics on RV32 register pairs behind `+xvortexamod`. Also register-group
  and divergence codegen fixes. A `__UNIFORM__` local is promoted to a
  register instead of being reloaded from the stack. With `+xvortex` alone no
  new instruction is emitted. `llvm::createLoadStoreVectorizerPass` now takes
  an optional function filter. The `rhel/9` bundle is still `a81a5957f406`.
- **pocl** (`ubuntu/focal`): the same source (`vortex_3.x` @ `5e06f2f44`) and
  configuration, rebuilt against that LLVM. libpocl now resolves every LLVM
  symbol it imports. The previous build referenced the old
  `createLoadStoreVectorizerPass()` and failed to load under `LD_BIND_NOW`.
- **pocl refresh (2026-11-18)**: rebuilt at `vortex_3.x` @ `471f88096` with
  the same configuration and LLVM. `barrier()` and `mem_fence()` now emit the
  fence their memory scope needs. `atomic_cmpxchg` is correct under contention
  within a warp. `atomic_xchg` on `float` and the `atom_*` names of the
  `cl_khr_*_int32_*_atomics` extensions are added. An image's texture
  descriptor is rewritten only when it changes.
- **CIRCT** *(new)*: `circt-verilog`, `circt-opt` and `firtool` from
  `vortexgpgpu/circt` `vortex_3.x` @ `892a65a01`. These are the SystemVerilog
  frontend of the Vortex synthesis flows. They lower processes that drive
  several interface ports, fold zero-width comparisons, keep RAM initial
  contents and keep port attributes. libstdc++ is linked statically.
- **Foldsim** *(new)*: `vortexgpgpu/foldsim` @ `d8350bc`, built on that CIRCT.
  Ships the `foldsim` driver, `foldsim-opt` (Beacon `foldsim-estimate-timing`
  and `foldsim-estimate-area`), `foldsim-lift` and the FPGA shell
  (`share/foldsim`). Install it with `toolchain_install.sh --foldsim`.
- **SLASH 1.0.0** *(optional, manual install)*: the Alveo V80 userspace
  (`slashkit`, VRT, `vrtd`, `v80-smi`, headers and CMake configs) from
  `vortexgpgpu/SLASH` `vortex_3.x` @ `720754bb`. `vrtd` no longer writes a
  design the card already holds, as XRT does for an xclbin: `slashkit`
  stamps a UUID into each vbin, `vrtd` remembers the UUID it wrote,
  `VRT_FORCE_PROGRAM=1` writes anyway, `v80-smi forget-design` reports a
  design loaded over JTAG, and a design another client uses cannot be
  replaced. The daemon's request format and the client libraries' ABI
  changed while their SONAMEs did not: the daemon and the libraries must
  come from the same build, and a program built against an earlier SLASH
  must be rebuilt. Built on Ubuntu 24.04 (glibc 2.38, Python 3.12); not used
  by CI or `toolchain_install.sh`. See Vortex `docs/xilinx_slash_setup.md`.

### v3.0.1 (refreshed 2026-11-02)

- **RHEL 9 (`rhel/9`)**: new per-OS slot for EL9 hosts (RHEL, Rocky, AlmaLinux,
  CentOS Stream 9). The `ubuntu/focal` builds need glibc 2.35 / `GLIBCXX_3.4.30`
  and do not load there. Built natively on RHEL 9.8 (glibc 2.34, GCC 11):
  llvm-vortex (`vortex_3.x` @ `a81a5957f406`, + `llvm-spirv`), verilator 5.050,
  yosys 0.69 and sta (OpenSTA `2f6ccdae`). The pocl, chipstar and mesa-vortex
  focal binaries are copied unchanged, because they already fit EL9 and link the
  `rhel/9` LLVM ABI. The Vortex installer reuses the `ubuntu/focal` riscv-gnu and
  sv2v bundles for `rhel/9`. No gem5 bundle.

### v3.0.1 (refreshed 2026-10-04)

- **LLVM**: llvm-vortex rebuilt at `vortex_3.x` @ `cd5be82eb447`: divergence
  lowering in large kernels, SimplifyCFG/LowerSwitch order, register-group
  copies, late vector-op legalization.
- **mesa-vortex**: rebuilt at `vortex_3.x` @ `a5650eba435` against Vortex
  master `6f372b0ae` (Vulkan ray-tracing pipelines on the RTU).
- **POCL**: rebuilt at `vortex_3.x` @ `5e06f2f44` against Vortex master
  `6f372b0ae` (both XLEN kernel libraries): by-value struct kernel
  arguments passed inline, single-precision `exp` in float arithmetic.
- **FireSim and SLASH removed.** Both are platform stacks an administrator
  installs once per machine — like XRT, which was never packaged here — and CI
  never consumed either. The matching `toolchain_install.sh --firesim` /
  `--slash` flags are gone from the Vortex repo; install instructions live in
  `docs/building_toolchain.md` (FireSim) and `docs/xilinx_slash_setup.md`
  (SLASH).

### v3.0 (2026-05-15)

- **LLVM**: LLVM 20.1.8 (Vortex fork, RISC-V + X86 + clang + lld). Bundles
  `llvm-spirv` (SPIRV-LLVM-Translator `llvm_release_200`).
- **POCL**: pocl_vortex on top of upstream `release_7_0`. KMU dispatch
  model. ENABLE_ICD=ON (ships `libpocl.so` + `libOpenCL.so` + `pocl.icd`).
  ENABLE_SPIRV=ON.
- **chipStar** *(new)*: HIP-on-Vortex via SPIR-V. `bin/hipcc`,
  `lib/libCHIP.so`, `lib/llvm/libLLVMHipSpvPasses.so`, device-libs.
- **libcrt32/libcrt64**: compiler-rt builtins rebuilt against LLVM 20.
  libcrt64 previously shipped ELF32 `.S` objects (v2 toolchain defaulted
  to riscv32 so `.S` files never got `-march=rv64`) — now correct ELF64.
- **libc32/libc64**: musl v1.2.5 rebuilt against LLVM 20. riscv32
  setjmp/longjmp patched `fld/fsd` → `flw/fsw` for the ilp32f ABI.

#### Known limitations

- **chipStar HIP is rv64-only.** chipStar's `hipcc` emits SPIR-V with
  `OpMemoryModel Physical64`; POCL checks SPIR-V address bits against
  the device's `address_bits` and refuses to compile Physical64 SPIR-V
  on a 32-bit Vortex device (`CL_INVALID_OPERATION: No device in context
  supports SPIR`). HIP works on rv64 (verified: vecadd, sgemm). For HIP
  on rv32 the upstream chipStar would need a `--offload=spirv32` mode,
  or the native HIPVortex toolchain (see
  [`hip_support_proposal.md`](https://github.com/vortexgpgpu/vortex/blob/master/docs/proposals/hip_support_proposal.md)).
  OpenCL is fully supported on both XLENs.

### v2.3

Prior release (LLVM 21 line, POCL pre-7.0, no chipStar). Kept for users
on the v2.x branch.
