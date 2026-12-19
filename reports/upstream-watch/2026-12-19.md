# Upstream OpenROAD — weekly digest 2026-12-19

- Pinned: `8ba9977455f9` · master: `3300c69540b8` · 916 commits ahead (916 listed, 576 non-merge)
- OpenSTA submodule: `97072f9b0` → `480a5f4e7` (58 commits)
- Window for pull requests and issues: updated since 2026-12-12
- Coverage warning: 12d7eed6c6: 5 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 08d8381f58: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 61145c8454: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: df61c2498a: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: fd80d9da3d: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: e20355015d: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 855cd30c83: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 5bce0e0a27: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: ac26fe69aa: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: aadd5fe0f0: 11 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 0ccf18d264: 30 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: d5167d17c4: 4 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: fa4b1b2236: 3 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: a34ada2c6a: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 957c2f45ec: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 07ebafb6a9: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 53206d2e3d: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 7c4028e8a4: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: bf9a9b1d09: 40 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 7e8224392b: 2 file(s) with no diff returned (too large); their functions and build lines are not read

## Behaviour changes (regression goldens updated)

| Module | Commit | Title | Goldens |
|---|---|---|---|
| ram | `12d7eed6c6` | ram: updating golden test cases | make_7x7_2r1w_nangate45.defok, make_7x7_2r1w_nangate45.lefok, make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.defok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.defok +13 |
| ram | `5d2b13a663` | ram: updated def files to match bazel CI | make_7x7_2r1w_nangate45.defok, make_8x8_2r1w_sky130.defok, make_8x8_sky130.defok |
| par | `ce45898642` | par: account for cut delay in timing-aware refinement | partition_gcd.ok, partition_gcd.vok |
| par | `fe057291b0` | par: enable per-cut timing costs only for explicit delay | partition_gcd.ok, partition_gcd.vok |
| ram | `08d8381f58` | ram: updated mux defok files due to upstream routing changes | make_8x8_mux2_sky130.defok, make_8x8_mux4_sky130.defok |
| ram | `61145c8454` | ram: updated latch ok files for upstream changes | make_8x8_latch_sky130.defok, make_8x8_latch_sky130.lefok, make_8x8_latch_sky130.ok |
| gpl | `d6f104e17c` | gpl: report a missing CUDA device through utl::Logger | mbff_clock_power_on-gpu-off.ok, simple01-gpu-off.ok |
| (top) | `df61c2498a` | ram: regenerated golden files after merge changes | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_latch_sky130.ok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.defok, make_8x8_mux4_sky130.lefok +1 |
| (top) | `6e563bc1a3` | gpl: renumber the missing CUDA device error to GPL-0336 | gcd-gpu-off.ok, mbff_clock_power_on-gpu-off.ok |
| (top) | `b8f6ab9e2b` | gpl: cap the Kokkos OpenMP pool at the OpenMP thread limit | gcd-single-thread.defok |
| (top) | `d5d534af35` | dpl: re-place ripped-up cells in id order | diamond_ripup_order.ok |
| (top) | `68e23a05a6` | web, fsv: add interactive 2D field solver panel with ITF and surface charge visualization | field_solver_backside.ok |
| (top) | `d3555df4f2` | ram: update golden files with sta logs | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.ok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.ok +1 |
| (top) | `7bcf4e4a19` | gpl: Update gcd-single-thread.defok golden file | gcd-single-thread.defok |
| (top) | `5f7818d21e` | rsz: tighten sequential/fanin side-cost and repair-design slew handling | repair_design6.ok, repair_setup_parallel_eval.ok, repair_setup_parallel_eval_default_sequence.ok, repair_setup_parallel_eval_effort.ok, repair_setup_parallel_eval_max_util.ok, repair_setup_parallel_eval_path_group.ok +7 |
| (top) | `3b42269ee0` | dpl: say why negotiation left cells to the diamond search | cell_on_block2.ok, fragmented_row03.ok, report_failures.ok |
| (top) | `bf4120b3fc` | ram: updated golden files for with new OpenSTA power changes | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.ok, make_8x8_sky130.ok |
| (top) | `ab7f5845af` | est: estimate parasitics on ideal clock nets for placement power est | make_parasitics6_ff.spefok, make_parasitics6_ss.spefok, make_parasitics7.spefok |
| (top) | `59df564653` | grt: route tree edges around zero-capacity edges before overflow | bus_route.ok, modeling_instance_obs.guideok, modeling_instance_obs.ok, pin_track_not_aligned.guideok, pin_track_not_aligned.ok |
| (top) | `82caebba88` | odb: keep row stacks of exactly min_row_height in narrow-region cut | cut_rows_narrow_gap_endcap.defok, cut_rows_narrow_gap_endcap.ok, gcd_fakeram.defok, gcd_fakeram.ok, gcd_ripup.defok, gcd_ripup.ok +1 |
| (top) | `48d2ab567c` | est: always collapse series via resistors including in written SPEF | escape_slash.spefok, escape_slash_hier.spefok, write_spef_hier_inst_name.spefok |
| (top) | `c23f86f0d4` | cts: fold pattern logging into createPattern, refine TopoBlockGuard, restore fmt::format | array_max_wl.ok |
| (top) | `1be0dd4b38` | grt: fix BIG_INT sentinel and reverse-branch direction index in assignEdge | congestion1.guideok, congestion1.ok, congestion2.guideok, congestion2.ok, congestion5.ok, congestion6.ok +4 |
| (top) | `072b0911a2` | pex: cut a wire only where a piece's lookups change | pex_extract.ok, pex_python.ok |
| (top) | `ff3c14a047` | par: fix Coverity findings and a fence-mode crash | partition_gcd_fence.ok |
| (top) | `97b85091c6` | drt: derive each layer's worker margins from its rules | layer_safe_dist.ok, ndr_no_auto_taper.defok, ndr_vias3.defok |
| (top) | `b38be7efb6` | drt: close gaps in the derived worker margins | layer_safe_dist.ok, min_area_tile_edge.ok, ndr_vias3.defok |
| (top) | `b81f2ff429` | par: reset properties left by an earlier partitioning run | partition_gcd_rerun.ok |
| (top) | `e5b67262e0` | test: update ram and gcd flow references for the per-layer margins | make_8x8_2r1w_sky130.defok |
| (top) | `b3d61d0599` | rsz: cap fanin side-loss by fanout instead of charging worst-per-net | repair_setup_parallel_eval.ok, repair_setup_parallel_eval_default_sequence.ok, repair_setup_parallel_eval_effort.ok, repair_setup_parallel_eval_max_util.ok, repair_setup_parallel_eval_path_group.ok, repair_setup_parallel_eval_reference_period_modes.ok +4 |
| (top) | `ac26fe69aa` | gpl: replace the cluster_flops goldens with semantic tests | clust01.defok, clust01.ok, clust02.defok, clust02.ok, clust03.ok, clust_sol01.defok +7 |
| (top) | `1f82c8f233` | gpl: update the GPU-off tests and docs for GPL-0337 | gcd-gpu-off.ok, mbff_clock_power_on-gpu-off.ok |
| (top) | `662ce4cdb1` | dpl: error when cells stay illegal or sit off their site's rows | fragmented_row03.ok, report_failures.ok |
| (top) | `0669c527b2` | rsz: add regression test for Rebuffer clock-slew clamp (F2) | rebuffer_clk_data_path_slew.ok |
| (top) | `f2e75adf40` | rsz: add regression test for post-repeater driver slew re-check (#4b) | repair_slew_post_repeater_driver_resize.ok |
| (top) | `aad8b54f92` | rsz: add regression test for repairDriverSlew no-downsize guard (#4a/F1) | repair_slew_driver_no_downsize_vt.ok |
| (top) | `09572cbea0` | drt: copy a marker's victims and aggressors with the marker | ispd18_sample_reroute.defok |
| (top) | `547c5e0597` | dpl: report the diamond search's results once, grouped by reason | cell_on_block2.ok, fragmented_row03.ok, report_failures.ok |
| (top) | `aadd5fe0f0` | gpl: check large designs against QoR limits instead of golden DEFs | large01.defok, large01.ok, large02.defok, large02.ok, macro01.defok, macro01.ok +16 |
| (top) | `ad2931fd2d` | test: update the ram reference for the marker ownership routes | make_8x8_2r1w_sky130.defok |
| (top) | `d5167d17c4` | ram: set DEF units to the tech DBU, set sky130 wells with tapvpwrvgnd_1 | make_7x7_2r1w_nangate45.defok, make_7x7_nangate45.defok, make_8x8_2r1w_sky130.defok, make_8x8_2r1w_sky130.ok, make_8x8_sky130.defok, make_8x8_sky130.ok |
| (top) | `fa4b1b2236` | ram: use tapvpwrvgnd_1 in the remaining sky130 test scripts | make_8x8_latch_sky130.defok, make_8x8_latch_sky130.lefok, make_8x8_mux2_sky130.defok, make_8x8_mux2_sky130.lefok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.defok +2 |
| (top) | `ba83812808` | ram: regenerate mux2 and mux4 sky130 logs against the updated goldens | make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.ok |
| (top) | `a34ada2c6a` | ram: regenerate DEF goldens after merging master | make_7x7_2r1w_nangate45.defok, make_8x8_2r1w_sky130.defok, make_8x8_latch_sky130.defok, make_8x8_mux2_sky130.defok, make_8x8_mux4_sky130.defok |
| (top) | `9354b84ff5` | cts: Run useful skew on root clock trees without child trees | useful_skew_clock_gate.ok |
| (top) | `bcbaebbf68` | cts: Read the useful_skew_clock_gate design from a DEF file | useful_skew_clock_gate.ok |
| (top) | `6029d924f6` | drt: search the per-layer track lattice instead of every grid node | ndr_no_auto_taper.defok, ndr_vias1.defok, ndr_vias2.defok |
| (top) | `8836a366ed` | ram: updated ok files after and selection changes | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.ok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.ok +1 |
| (top) | `1ded7176a8` | syn: acd_resynth: skip a head pin that drives no net | acd_resynth_dangling_head.ok |
| (top) | `2a1bce3dd5` | syn: acd_resynth: skip remap names already in the block | acd_resynth_names.ok |
| (top) | `48234d305e` | pex: count errors under an absolute floor as accurate | pex_errors.ok, pex_extract.ok, pex_patterns.ok, pex_python.ok |
| (top) | `ae76c6fb0a` | dpl: Update diamond_ripup_order golden and fix clang-tidy findings | diamond_ripup_order.ok |
| (top) | `c088554862` | rsz: add Kokkos CPU/GPU PrimalDualPolicy next to GlobalSizingPolicy | repair_setup_invalid_phase.ok |
| (top) | `23d07cb852` | rsz: rename KokkosPrimalDualKernels.hh, add primal_dual Tcl test, and name init constants | primal_dual.ok |
| (top) | `71f9075a81` | rsz: split standalone primal-dual solver from policy wiring and address review | primal_dual.ok, repair_setup_invalid_phase.ok |
| (top) | `f8e77f9aca` | ram: update goldens for the drt lattice search route changes | make_7x7_2r1w_nangate45.defok, make_8x8_2r1w_sky130.defok |
| (top) | `a02b6ee5b6` | rsz: return false from repairDriverSlew when sizing limits leave no candidate | repair_slew_driver_sizing_limit_no_crash.ok |
| (top) | `11d95c464c` | rsz: fix inverted sign of optimistic slack error in Rebuffer::planDriver | rebuffer_size_driver.ok, rebuffer_size_driver_guards.ok, rebuffer_size_driver_passing_leakage.ok |
| (top) | `2bbb284060` | grt: skip disconnected tree edges in routeAroundBlockedEdges | bus_route.ok, pin_track_not_aligned.ok |
| (top) | `1d1a38afe4` | drt: fix null dereferences and other Coverity defects | repair_pdn_unknown_layer.ok, top_level_term_no_tech_via.ok |
| (top) | `c27e21961a` | syn: don't evaluate cell functions that read a non-input pin | acd_resynth_power_pin.ok |
| (top) | `2e91ec4ed0` | syn: drop the handling of cell functions that read a supply pin | acd_resynth_power_pin.ok |
| (top) | `53206d2e3d` | pdn: skip Shape::cut when gap meets max(S1, S2) spacing | core_grid_with_dual_rings.defok, core_grid_with_fixed_pins.defok, core_grid_with_rings_with_straps_rings_over_core.defok, macro_channel_with_secondary_repair.defok, macros_flipped_180.defok, macros_flipped_halo_rings.defok +17 |
| (top) | `00d9c99e0f` | pdn: let vio_rect enforce max(S1, S2) spacing on same-net kPadObs | pads_black_parrot_extend_to_pad_ring.defok |
| (top) | `ec7ace1dfe` | gpl: update gcd-gpu-off golden for GPL-0339 raised in initial place | gcd-gpu-off.ok |
| (top) | `9fd8ceec04` | est: replace wire RC layers in set_wire_rc | clone_flat.ok, repair_fanout7.ok, repair_fanout7_multi.ok, repair_fanout8.ok |
| (top) | `f381d5bc66` | grt: fix region adjustment edge formula, direction, and clamping | region_adjustment.ok |
| (top) | `7c4028e8a4` | pdn: repair the vias of channel repair straps | asap7_macro_covered_partial.defok, macros_cells_via_failure.defok, macros_cells_via_failure.ok, macros_narrow_channel_capped.defok, macros_narrow_channel_capped.ok, polygon_macro_grid.defok |
| (top) | `bf9a9b1d09` | grt, ram, rsz, test: update goldens for 3D A* tie-breaking | clock_route.guideok, clock_route.ok, critical_nets_percentage.guideok, critical_nets_percentage.ok, est_rc1.ok, est_rc2.ok +79 |
| (top) | `5fc74b1fe5` | drt: don't route from one port of a pin to another | weak_port_feedthrough.ok |
| (top) | `26e9348716` | drt: let guides pass through one port of a multi-port pin | weak_port_strong_path.ok |
| (top) | `b0947aa003` | odb: refuse to swap a mod inst with a module it overlaps | replace_hier_mod_overlap.ok |
| (top) | `1f6fe95f4d` | odb: test the overlapping-module refusal in C++ | replace_hier_mod_overlap.ok |
| (top) | `7e8224392b` | drt: place a pin at both ends of a same-port guide edge | make_8x8_mux2_sky130.defok, make_8x8_mux4_sky130.defok |

## Build configuration (compiler flags, toolchain)

- `7c6a743c28` build: enable Kokkos by default in Bazel — MODULE.bazel, bazel/kokkos/0001-add-bazel-build.patch, bazel/kokkos/BUILD
- `06e8ff3596` gpl: replace native OpenMP loops with Kokkos parallel_for — src/gpl/BUILD
- `a284b89137` gpl: fix Clang CUDA compilation and Boost container layouts — bazel/gpu/copts.bzl, src/gpl/BUILD
- `53cf6b287f` build: upgrade Kokkos to 5.2.2 — MODULE.bazel, bazel/kokkos/0001-add-bazel-build.patch
- `dfe63919f2` bazel: Fix Kokkos module with downstream roots — MODULE.bazel, bazel/kokkos/0001-add-bazel-build.patch, bazel/kokkos/BUILD, bazel/kokkos/BUILD.kokkos_host.bazel
- `79c8a2cb7a` gpl: Add tests for threads and serial Kokkos configs — bazel/kokkos/defs.bzl
- `ff89b1a8f6` gpl: Build Kokkos from BCR — .bazelrc, MODULE.bazel, bazel/gpu/archs.bzl, bazel/gpu/copts.bzl, bazel/gpu/kokkos/BUILD, bazel/gpu/kokkos/BUILD.kokkos.bazel +4
- `9e57878f7c` gpl: compile host-only Kokkos TUs with --cuda-host-only — bazel/gpu/copts.bzl
- `5f6f6833bf` bazel: update Kokkos source inside system_gpu.bzl docstring — bazel/gpu/system_gpu.bzl
- `7c6fa78864` bazel: share README and messages checks — bazel/readme_msgs_checker.bzl
- `514cbc3901` bazel: allow libc++ 23 in cuda_placement_new.h — bazel/gpu/cuda_placement_new.h
- `b1f0750c2c` bazel: drive the CUDA target from --@kokkos//:cuda_arch alone — .bazelrc, bazel/gpu/archs.bzl, bazel/gpu/copts.bzl, bazel/gpu/kokkos/BUILD
- `77562f5408` grt: batch CUGR slack sweeps and estimate their parasitics on threads — openroad/grt/BUILD
- `0b0b965daf` bazel: bump zlib to 1.4 — MODULE.bazel
- `fd80d9da3d` meta: Add mutation testing configuration to OpenROAD — .bazelrc, MODULE.bazel, bazel/mull-patches/0001-hermetic-bazel-module.patch, bazel/mull-patches/BUILD, bazel/mull/BUILD.bazel, bazel/mull/BUILD.libirm.bazel +9
- `9dcc64a3c8` rename file triggering false positive on the security scan — MODULE.bazel, bazel/mull/BUILD.irm.bazel
- `736decb330` bazel: the Python extension exports its PyInit_* functions only — bazel/BUILD, bazel/python_extension.lds, bazel/python_wrap_cc.bzl
- `0feb247b7d` bazel: python_extension.lds carries the SPDX header — bazel/python_extension.lds
- `9329b2d732` bazel: tcl_lang stops exporting its vendored zlib headers — MODULE.bazel, bazel/tcl-patches/0001-Tcl-do-not-export-the-vendored-compat-zlib-headers.patch, bazel/tcl-patches/BUILD
- `5e7a36d311` bazel: the version script is a Linux-only linker input — bazel/python_wrap_cc.bzl
- `e20355015d` bazel: take tcl_lang 9.0.4.bcr.1 from the pending BCR entry — .bazelrc, MODULE.bazel, bazel/tcl-patches/0001-Tcl-do-not-export-the-vendored-compat-zlib-headers.patch, bazel/tcl-patches/BUILD
- `855cd30c83` bazel: pin the pending tcl_lang entry to its updated BCR commit — .bazelrc
- `5bce0e0a27` bazel: take tcl_lang 9.0.4.bcr.1 from the BCR — .bazelrc, MODULE.bazel
- `e3ac243d99` ci: move OpenROAD Bazel caching to Buildbarn — .bazelrc
- `2fd5706c17` fix compile issue by using hermetic llvm libc++ — .bazelrc, bazel/mull/BUILD.bazel, bazel/mull/README.md, bazel/mull/cc_wrapper.sh, bazel/mull/mull_runner_wrapper.sh, bazel/mull/mull_toolchain.bzl
- `3ab58f88cd` address openroad review comments — .bazelrc, MODULE.bazel, bazel/mull/cc_wrapper.sh, bazel/mull/mull.yml, bazel/mull/mull_runner_wrapper.sh
- `853a60214e` bazel: allow libc++ 23 in CUDA placement-new shim — bazel/gpu/cuda_placement_new.h
- `489a80bcd5` dbSta: add Kokkos levelized template-indexed NLDM timer — bazel/gpu/kokkos/BUILD.kokkos.bazel, bazel/gpu/kokkos/configure.bzl, openroad/dbSta/BUILD
- `2ff62cfc50` dbSta: address review feedback on LevelizedNldmTimer — MODULE.bazel, bazel/gpu/kokkos/BUILD, bazel/gpu/kokkos/configure.bzl
- `6afcec78c4` mull: default MULL_INCLUDE_PATH to the test's own module — bazel/mull/README.md, bazel/mull/mull_runner_wrapper.sh
- `27f19f620b` mull: make the worker count configurable with MULL_WORKERS — bazel/mull/README.md, bazel/mull/mull_runner_wrapper.sh
- `b85b65d854` Avoid include_prefix virtual includes capnp-cpp for RBE compatibility — MODULE.bazel, bazel/capnp-cpp-patches/0001-avoid-virtual-includes-include-prefix.patch, bazel/capnp-cpp-patches/BUILD.bazel
- `0ccf18d264` Remove unused third-party/mockturtle — third-party/mockturtle/BUILD
- `9e037fb317` bazel: name the root Python wrapper swig-py like every other package — bazel/python_wrap_cc.bzl
- `b364313789` bazel: reuse doc_check_rule_test for README/messages checks — bazel/readme_msgs_checker.bzl
- `7eac351d8f` dpl: parallelize legality scans, grid sync, and sort keys in NegotiationLegalizer — openroad/dpl/BUILD
- `c088554862` rsz: add Kokkos CPU/GPU PrimalDualPolicy next to GlobalSizingPolicy — openroad/rsz/BUILD
- `132cacb0d9` mull: add --config=mull-shard to run test binaries per GoogleTest case — .bazelrc, bazel/mull/README.md
- `b3d23a6c72` mull: name a cc_test in the mull-shard example; match shard dirs exactly — .bazelrc
- `34796de7b0` drc: move the full-design check and report out of TritonRoute — openroad/drc/BUILD
- `d55f15b060` bazel: pin scip 9.2.3.bcr.1 for downstream consumers — MODULE.bazel
- `73f67791ab` bazel: put the repository root on SWIG's include path — bazel/python_wrap_cc.bzl, bazel/swig_common.bzl, bazel/tcl_wrap_cc.bzl
- `0863838447` Use latest openmp, that already declares itself to be kept. — MODULE.bazel

## Commits by module (functions from the diff hunk headers)

### (top) (529)
- `7c6a743c28` build: enable Kokkos by default in Bazel — bazel_dep
- `50f78bf95e` build: install Kokkos for CMake builds — _install_common_dev, _install_eigen, main
- `3c5d1ec293` gpl: share Kokkos initialization between host and GPU backends
- `a284b89137` gpl: fix Clang CUDA compilation and Boost container layouts
- `56b2ec588d` docs: pin KokkosFFT and fix its dependency build instructions — Bazel
- `53cf6b287f` build: upgrade Kokkos to 5.2.2 — bazel_dep
- `7eaa0fa4b6` build: select GCC Toolset 13 for RHEL 8 dependencies — main
- `dfe63919f2` bazel: Fix Kokkos module with downstream roots — alias, bazel_dep
- `6e5a634074` etc: Resolve cmake path in DependencyInstaller.sh during kokkos build — _install_kokkos
- `0f3b061319` ram: update MODULE.bazel.lock
- `79c8a2cb7a` gpl: Add tests for threads and serial Kokkos configs
- `ff89b1a8f6` gpl: Build Kokkos from BCR — _kokkos_fft_config, filegroup, single_version_override
- `9e57878f7c` gpl: compile host-only Kokkos TUs with --cuda-host-only
- `d6f104e17c` gpl: report a missing CUDA device through utl::Logger
- `4f28bbb23b` docs: document Kokkos host backends and update GPU build section
- `5f6f6833bf` bazel: update Kokkos source inside system_gpu.bzl docstring
- `7c6fa78864` bazel: share README and messages checks — exports_files, load, py_test
- `df61c2498a` ram: regenerated golden files after merge changes
- `5e81052dcb` ram: clang-tidy fixes — RamGen::buildDecoder, RamGen::makeAnd, RamGen::makeDecoderColumn
- `6e563bc1a3` gpl: renumber the missing CUDA device error to GPL-0336 — checkKokkosDevice, ensureKokkosInitialized
- `514cbc3901` bazel: allow libc++ 23 in cuda_placement_new.h
- `d7adcfae2b` drt: fix 6 fatals for our pdk — FlexDRConnectivityChecker::finish, FlexDRConnectivityChecker::merge_commit, FlexDRConnectivityChecker::splitPathSegs_commit, FlexDRWorker::endAddNets_merge, FlexDRWorker::endRemoveNets_pathSeg, FlexDRWorker::initMarkers, FlexDRWorker::initNetObjs_pathSeg, FlexDRWorker::initNet_boundary, FlexDRWorker::initNets_initDR, FlexDRWorker::initNets_searchRepair, FlexDRWorker::initNets_searchRepair_pin2epMap, FlexGCWorker::Impl::Impl …
- `62c3e8c3ac` gpl: code refactoring for clarity — BinGrid::getBinSizeY, BinGrid::scatterDensityAreaInPlace, BinGrid::updateBinsGCellDensityArea, BinGrid::updateBinsNonPlaceArea, DeviceState::rebuildInstDensityViews, DeviceState::refreshDensityParams, GCell::isMacroInstance, GCell::print, GCell::setDensitySize, GCell::writeAttributesToCSV, GraphicsImpl::populateMap, Instance::Instance …
- `21b2df51e1` gpl: fix multiple issues during refactoring. — Bin::dy, BinGrid::getBinSizeY, BinGrid::initBins, BinGrid::scatterDensityAreaInPlace, BinGrid::updateBinsGCellDensityArea, BinGrid::updateBinsNonPlaceArea, DeviceState::rebuildInstDensityViews, DeviceState::refreshDensityParams, GCell::isFiller, GCell::print, GCell::setDensitySize, GCell::writeAttributesToCSV …
- `8d12d95549` gpl: rename large instances back to macros — BinGrid::scatterDensityAreaInPlace, BinGrid::updateBinsGCellDensityArea, GCell::isFiller, GraphicsImpl::populateMap, Instance::Instance, Instance::setExtId, NesterovBase::NesterovBase, NesterovBase::estimateTargetDensity, NesterovBase::getInflationArea, NesterovBase::initFillerGCells, NesterovBase::updateTimingDrivenDensity, NesterovDeviceContext::refreshCellDensityParams …
- `17a99be830` gpl: shrink SiteInfo grid, lazy-allocate filler map and snapshots, share grad scratch — NesterovBase::NesterovBase, NesterovBase::checkDivergence, NesterovBase::cutFillerCells, NesterovBase::destroyFillerGCell, NesterovBase::initDensity1, NesterovBase::rebindHandleIndex, NesterovBase::redistributeFillerCells, NesterovBase::restoreRemovedFillers, NesterovBase::saveSnapshot, NesterovBase::swapAndPopParallelVectors, NesterovBase::updateGCellState, NesterovBase::updateGradients …
- `8bb46cef75` gpl: add trailing comma in RemovedFillerState initializer for clang-tidy — NesterovBase::cutFillerCells
- `deae133d15` gpl: speed up PlacerBaseCommon::init, siteGrid fills, and getUniformTargetDensity — Net::Net, Pin::Pin, PlacerBase::initInstsForUnusableSites, PlacerBaseCommon::init, Replace::getTopLevelNB, class Net, class Pin, struct PlacerBaseVars
- `e084741a0d` gpl: add fillSiteRect, share computeUniformTargetDensity, drop net/pin init cache — NesterovBase::initFillerGCells, Net::Net, Pin::Pin, PlacerBase::initInstsForUnusableSites, PlacerBase::isInGroup, PlacerBase::macroInstsArea, PlacerBaseCommon::init, Replace::getUniformTargetDensity, class Net, class Pin, class PlacerBase, class PlacerBaseCommon
- `626fc377d8` gpl: remove duplicate computeUniformTargetDensity declaration in PlacerBaseCommon — class PlacerBaseCommon
- `f5129ff73c` dpl: speed up Grid::markBlocked with via-master caching and stripe band filtering — Grid::markBlocked, Grid::markHopeless, TEST_F
- `93cabef691` dpl: address clang-tidy warnings in Grid::markBlocked — Grid::markBlocked, class LevelWireSubtraction, class StripeCover, class ViaBoxCache
- `b1f0750c2c` bazel: drive the CUDA target from --@kokkos//:cuda_arch alone — config_setting, load, toolkit
- `4f106a362f` test: default OMP_PROC_BIND=false in the regression harness
- `b8f6ab9e2b` gpl: cap the Kokkos OpenMP pool at the OpenMP thread limit — filegroup, hostExecutionSpace
- `35fc625fe4` gpl: test multi-worker placement in a fresh process — kokkos_backend_tests, test_suite
- `95930ced6d` drt: anchor GC patch wires on the patch layer — FlexDRWorker::routeNet, FlexDRWorker::writeGCPatchesToDRWorker
- `5b2b77f1de` drt: use a non-zero min spacing for layers without spacing rules — frLayer::getMinSpacingValue
- `d5d534af35` dpl: re-place ripped-up cells in id order — Opendp::place, Opendp::ripUpAndReplace, filegroup
- `68e23a05a6` web, fsv: add interactive 2D field solver panel with ITF and surface charge visualization — DetectSession::DetectSession, DetectSession::on_read, FieldSolver::readItf, FieldSolver::setPermittivity, Listener::Listener, Listener::on_accept, OpenRoad::init, TEST, WebServer::serve, WebSocketSession::WebSocketSession, cc_binary, checkSolveArguments …
- `e744a06155` web: clang-format new fsv handler files — FieldSolverHandler::ensureSolver, FieldSolverHandler::handleLoadItf, class RequestDispatcher;, parseSolve2DOptions, parseSolve2DRequest
- `91df22896c` gpl: get the uniform density from the top PlacerBase via initPlacerBase — Replace::doIncrementalPlace, Replace::doInitialPlace, Replace::getTopLevelNB, Replace::initIoPinPlace, Replace::initNesterovPlace, class PlacerBaseCommon, class Replace
- `baf9c289ca` web: look inside the DRC marker in DrcMarkersAreDrawn — TEST_F
- `ca680e5c53` grt: add global_route -unguided_only to route only nets without guides — GlobalRouter::repairAntennas, class GlobalRouter, global_route, proc global_route, regression_test
- `9a683d955c` drt: keep the marker-growth helpers in an anonymous namespace — FlexDRWorker::identifyCongestionLevel
- `557370a303` drt: drop the parentheses around ar on the stop flag's serialization — FlexDRWorker::serialize
- `488cefa974` gpl: renumber the missing CUDA device error to GPL-0337 — checkKokkosDevice
- `d3555df4f2` ram: update golden files with sta logs
- `94f1fbd9c3` drt: avoid placing GC area patches toward neighboring shapes — FlexGCWorker::Impl::checkMetalShape_addPatch
- `3694f03e9b` drt: use static_cast in GC patch length — FlexGCWorker::Impl::checkMetalShape_addPatch
- `86baefdfff` drt: skip GC patch blockage query for edges that lose on convexity — FlexGCWorker::Impl::checkMetalShape_addPatch
- `0f6be6844d` drt: include LEF58 end-prl and end-to-end spacing in GC patch reach — FlexGCWorker::Impl::checkMetalShape_addPatch
- `068616101e` drt: count same-net pins as GC patch blockers — FlexGCWorker::Impl::checkMetalShape_addPatch
- `0f10929e4f` drt: check EOL side windows at a GC patch's new line end — FlexGCWorker::Impl::checkMetalShape_addPatch
- `7bcf4e4a19` gpl: Update gcd-single-thread.defok golden file
- `0b5961d3f4` drt: split GC patch placement into helpers — FlexGCWorker::Impl::checkMetalShape_addPatch, FlexGCWorker::Impl::checkMetalShape_lef58Area_rectWidth, class FlexGCWorker::Impl, isConvex
- `2946513eaa` drt: apply EOL keepout only to GC patch ends narrower than eolWidth — FlexGCWorker::Impl::checkMetalShape_addPatch_isBlocked, patchKeepout, patchLength
- `8243003b46` drt: prefer GC patch edges whose patch the route box keeps — FlexGCWorker::Impl::checkMetalShape_addPatch_chooseEdge, class FlexGCWorker::Impl, patchKeepout
- `c885af9f32` drt: count earlier patches of the pass as GC patch blockers — FlexGCWorker::Impl::checkMetalShape_addPatch_isBlocked
- `ab77c7097b` drt: keep EOL keepout for wide GC patch ends facing narrow ends — FlexGCWorker::Impl::checkMetalShape_addPatch_isBlocked, patchKeepout, patchLength
- `940a465278` drt: check min spacing along GC patch sides — FlexGCWorker::Impl::checkMetalShape_addPatch_isBlocked, patchKeepout, patchLength
- `77562f5408` grt: batch CUGR slack sweeps and estimate their parasitics on threads — CUGR::refreshDirtyParasitics, CUGR::refreshNetSlacks, CUGR::refreshParasiticsForDebug, CUGR::setInitialNetSlacks, CUGR::updateNetSlacks, EstimateParasitics::updateGlobalRouteParasitics, class CUGR, class EstimateParasitics : public sta::dbStaState, public Pa, class ParasiticsService, portLoadCap
- `a04649431a` grt: -unguided_only counts the kept routes' overflow and wirelength — FastRouteCore::setIncrementalGrt, GlobalRouter::globalRouteUnguided, class FastRouteCore
- `0a85c2905b` est: require each net at most once in batched updateGlobalRouteParasitics — class ParasiticsService
- `fc4deeab9f` est: remove the unused single-net updateGlobalRouteParasitics — EstimateParasitics::ensureParasiticsForThreads, class EstimateParasitics : public sta::dbStaState, public Pa, class ParasiticsService
- `b9c62f8198` grt: make readNetSlack's pin iterator const — readNetSlack
- `27192e282a` grt: declare the @openmp dependency of fastroute and cugr
- `bd730a90f7` grt: test that timing-driven CUGR routes the same at 1 and 4 threads — regression_test
- `f1633c463b` est: make driverless nets' parasitic networks before the estimate threads — EstimateParasitics::estimateRoutesInParallel, class EstimateParasitics : public sta::dbStaState, public Pa
- `981cd77a13` web: fix server threading and shutdown races (#12524) — DetectSession::DetectSession, DetectSession::on_read, DetectSession::reject, HttpSession::do_close, Listener::Listener, SessionRegistry::waitForClient, TEST, TEST_F, WebServer::stop, WebSocketSession::WebSocketSession, WebSocketSession::do_write, WebSocketSession::on_read …
- `6fb1b72cb0` drt: reviewer feedback — FlexPA::addToInstsSet, FlexPA::filterViaAccess, FlexPA::genPatterns, FlexPA::genPatternsCommit, FlexPA::genPatternsGC, FlexPA::genPatternsHelper, FlexPA::genPatternsPerform, FlexPA::getEdgeCost, FlexPA::prepPatternInstHelper, TEST_F, class FlexPA, namespace drt
- `5f7818d21e` rsz: tighten sequential/fanin side-cost and repair-design slew handling — D, Rebuffer::setPin, RepairDesign::repairDriverSlew, RepairDesign::repairNet, SequentialTimingEstimator::estimate, TEST_F, applyFaninSideLoss
- `ae3124d036` web: harden image rendering, tile dumps and save_image (#12524) — Gui::gifAddFrame, Gui::gifEnd, Gui::saveImage, Painter::stringToColor, TEST_F, TileGenerator::fillPolygon, TileGenerator::generateTile, TileGenerator::getFitBounds, TileGenerator::renderImageBuffer, TileGenerator::renderOverlayPng, TileGenerator::renderTileBuffer, WebServer::addLabel …
- `ff7d17cce2` odb: keep an iterm's preferred access points in a block side table — TEST_F, _dbBlock::collectMemInfo, _dbITerm::collectMemInfo, _dbITerm::getMTerm, class _dbBlock : public _dbObject, class _dbITerm : public _dbObject, dbAccessPoint::destroy, dbITerm::clearPrefAccessPoints, dbITerm::getPrefAccessPoints, dbITerm::setAccessPoint, dbJournal::getAccessPoints, dbJournal::popAccessPoints
- `dbd0fbad38` est: Collapse series via resistors in placement parasitics — EstimateParasitics::estimateWireParasiticSteiner, EstimateParasitics::initBlock, EstimateParasitics::insertViaResistances, EstimateParasitics::parasiticNodeConnectPins, class EstimateParasitics : public sta::dbStaState, public Pa
- `3b42269ee0` dpl: say why negotiation left cells to the diamond search — NegotiationLegalizer::diamondRecovery, class NegotiationLegalizer, filegroup
- `eac9a2a507` grt: -start_incremental routes the unguided nets of a partially guided design — GlobalRouter::endIncremental, GlobalRouter::haveDetailedRoutes, GlobalRouter::removeNet, GlobalRouter::repairAntennas, GlobalRouter::startIncremental, GlobalRouter::updateDirtyNets, GlobalRouter::updateDirtyRoutesFastRoute, class GlobalRouter, global_route, proc global_route, regression_test
- `64d7250d57` rsz: model primary input port drivers in SequentialTimingEstimator — TEST_F, checkMargin, estimateInputTimingForCap, prepareInput, prepareInputDriver, prepareSetupHoldCheck, struct PreparedInputTiming
- `724b505557` est: Clarify via-collapse comments — EstimateParasitics::estimateWireParasiticSteiner, class EstimateParasitics : public sta::dbStaState, public Pa
- `edaae1226b` est: Use contains() for connected pin lookup (clang-tidy) — EstimateParasitics::parasiticNodeConnectPins
- `eaf7ce0376` fsv, web: fix clang-tidy findings — FieldSolverHandler::handleClearItf, FieldSolverHandler::handleGetItf, FieldSolverHandler::handleLoadItf, FieldSolverHandler::handleSolve2D, FieldSolverHandler::~FieldSolverHandler, parseSolve2DRequest, struct Plane
- `8a5400e694` utl: parallelize gzip compression in OutStreamHandler — DefOut::writeBlock, OpenRoad::writeDb, OpenRoad::writeDef, OutStreamHandler::OutStreamHandler, OutStreamHandler::~OutStreamHandler, ScopedTemporaryFile::~ScopedTemporaryFile, TEST, class DefOut, class OutStreamHandler, class ScopedTemporaryFile, generate_unused_filename
- `330ed236b7` est: Walk cut layers with getUpperLayer() instead of caching layer types — EstimateParasitics::initBlock, EstimateParasitics::insertViaResistances, EstimateParasitics::parasiticNodeConnectPins, class EstimateParasitics : public sta::dbStaState, public Pa
- `d9b07dcf7d` utl: harden ParallelGzipBuf flush, drain and close error paths — OutStreamHandler::~OutStreamHandler, class ParallelGzipBuf : public std::streambuf
- `cfb02b05e3` web: renumber the accept-retry warning to WEB-0148 — Listener::on_accept
- `45228f56ac` gpl: merge MBFF pointset OpenMP loops across chunks — MBFF::GetSlots, MBFF::GetTrayCenter, MBFF::Run, MBFF::RunILP, MBFF::RunMultistart, MBFF::displayFlopClusters, TEST_F, class MBFF
- `a61bfe84c0` dpl: reorder countDRCViolations cheapest-first and early-exit in NegotiationLegalizer — NegotiationLegalizer::findBestLocation, PlacementDRC::countDRCViolations, class PlacementDRC
- `8c728d57f3` rsz: parallelize critical-path load-pin scan in RepairTargetCollector — RepairTargetCollector::collectViolatingEndpoints, TEST_F, pathEndpointLess
- `b74bde9317` gpl: parallelize InitialPlace sparse matrix assembly — InitialPlace::createSparseMatrix, InitialPlace::doConjugateGradientPlace, InitialPlace::updatePinInfo, class InitialPlace, isMovableIoPin
- `a14542e276` dpl: flatten row site spans for fast orientation lookup and vertical window scan — Grid::allocateGrid, Grid::clear, Grid::getShortestSite, Grid::markHopeless, NegotiationLegalizer::verticalWindowRows, class Grid
- `0c4faabafe` web: test a save_image label clear of the tile grid — TEST_F, TileGenerator::renderImageBuffer
- `e8b6f58c21` rsz: guard parallel crit-path load scan on empty violating_endpoints_ — RepairTargetCollector::collectViolatingEndpoints, TEST_F
- `83863b3a67` cts: isolate each TechChar topology in its own scratchpad dbBlock — TechChar::create, TechChar::createPatterns, TechChar::createStaInstance, class TechChar
- `8bcf4d7663` dpl: split ++count out of && in countDRCViolations — PlacementDRC::countDRCViolations
- `a129d97d46` utl: finish remaining data in ParallelGzipBuf destructor — class ParallelGzipBuf : public std::streambuf
- `763662da4c` gpl: align per-thread AxisAccum buffers to 64B cache lines — isMovableIoPin
- `f984deb16f` dpl: skip redundant legality checks in NegotiationLegalizer — NegotiationLegalizer::getIllegalNodes, NegotiationLegalizer::isCellLegal, NegotiationLegalizer::legalize, NegotiationLegalizer::negotiationIter, NegotiationLegalizer::numViolations, NegotiationLegalizer::runNegotiation
- `f5723a93ab` est: fetch parasitics pointer after estimateWireParasitics in prima test — TEST_F
- `e98aec55a8` cts: drop unused setupWirelength parameter from TechChar::setParasitics — TechChar::create, TechChar::createStaInstance, class TechChar
- `3acc094c04` dpl: skip unused Network connectivity outside improvePlacement — Opendp::createNetwork, Opendp::importDb, Opendp::improvePlacement, Opendp::initPlacementDRC, class Opendp, orientFlipsY
- `ee2d4114ae` grt: bulk findRequireds and direct VertexPathIterator slack scan in updateSlacks — FastRouteCore::setIncrementalGrt, FastRouteCore::updateSlacks
- `bf4120b3fc` ram: updated golden files for with new OpenSTA power changes
- `e291b6bbf7` drt: include <cstddef> for size_t in FlexDR_maze
- `7a1dfc23ba` dpl: tie countDRCViolations core check count to table at compile time — NegotiationLegalizer::findBestLocation, PlacementDRC::countDRCViolations, class PlacementDRC
- `ab7f5845af` est: estimate parasitics on ideal clock nets for placement power est — EstimateParasitics::estimateWireParasiticSteiner, EstimateParasitics::estimateWireParasitics, EstimateParasitics::isPad, EstimateParasitics::updatePlacementParasitics, TEST_F, class EstimateParasitics : public sta::dbStaState, public Pa
- `9833971ea3` gpl: extract MBFF pointset prepare/solve/apply helpers for reviewability — MBFF::GetSlots, MBFF::Run, MBFF::RunILP, MBFF::displayFlopClusters, class MBFF
- `d07329821e` grt: parallelize Rudy::calculateRudy with deterministic tile-stripe deposits — Rudy::calculateRudy, TEST_F, class GlobalRouter, class Rudy
- `3a0f652c81` web: avoid readability-trailing-comma false positive on empty ConnectionLimits — WebServer::serve
- `2286efd7a4` web: fail loudly on bad fsv solve inputs; drop stale results — TEST, describe, parseSolve2DOptions, parseSolve2DRequest
- `7d2e24d7c2` gpl: satisfy clang-tidy checks on touched lines in RunILP and GetSlots — MBFF::GetSlots, MBFF::RunILP
- `fabadaafad` gpl: verify MBFF 1T vs 8T/16T thread-count determinism in mbff_test — TEST_F, class MBFFTestPeer
- `33a7d5d52e` gpl: verify InitialPlace 1T vs 16T/64T determinism in known_answer_test — TEST_F
- `bd31013c8a` dpl: define kNumCoreDrcChecks from table size and add early-exit unit test — TEST_F, class PlacementDRC
- `59df564653` grt: route tree edges around zero-capacity edges before overflow — FastRouteCore::run, FrNet::reset, class FastRouteCore, regression_test
- `778e463314` grt: fix clang-tidy warnings in routeAroundBlockedEdges — FastRouteCore::blockedPath, FastRouteCore::routeAroundBlockedEdges
- `b342eedfd3` grt: unpack the A* back-pointer with unsigned operands — FastRouteCore::blockedPath
- `50f83114a1` gpl: cache pin offsets per (mterm, orient) in PlacerBaseCommon::init — Pin::Pin, Pin::getDbBTerm, PlacerBaseCommon::init, class Pin, class dbBTerm;
- `4703e893e2` gpl: drop the removed incremental01 from the Kokkos backend tests — test_suite
- `0b0b965daf` bazel: bump zlib to 1.4 — bazel_dep
- `708f9a635a` drt: guard z2 against grid bounds in modInterLayerCutSpacingCost — FlexDRWorker::modInterLayerCutSpacingCost, TEST_F, class FlexDRWorker
- `fd80d9da3d` meta: Add mutation testing configuration to OpenROAD — bazel_dep, register_toolchains, use_repo
- `82caebba88` odb: keep row stacks of exactly min_row_height in narrow-region cut — cutRows, filegroup
- `d8d1572468` drt: narrowed GC ignore to 4-edge rectangles only — FlexGCWorker::Impl::Impl, FlexGCWorker::Impl::checkMetalShape_lef58MinStep, FlexGCWorker::Impl::checkMetalShape_lef58MinStep_minAdjLength, FlexGCWorker::setIgnoreMinArea, FlexPA::genPatternsGC, FlexPA::isPlanarViolationFree, FlexPA::isViaViolationFree, TEST_F, class FlexGCWorker, class FlexGCWorker::Impl
- `9dcc64a3c8` rename file triggering false positive on the security scan — http_archive
- `736decb330` bazel: the Python extension exports its PyInit_* functions only — exports_files, provider, python_wrap_library
- `5a4ceb5cdc` pdn: honor routing and cut OBS keepouts on fixed physical-only row cells — Grid::makeInitialObstructions, InstanceGrid::getGridBoundary, InstanceGrid::getPadObstructions, TEST_F, class InstanceGrid : public Grid, namespace pdn
- `ee6ce6b163` web: lint the viewer's JavaScript with ESLint in CI — create3DViewerWidget, describe, js_library, lint_clang_tidy_aspect, makeContainer, py_test, showPathDialog, test_suite
- `4afe92c2a5` web: lint empty catch blocks and comment the six in grid-layout
- `ae16e1ea74` gpl: restore createSparseMatrix comments and preserve negative maxFanout behavior — InitialPlace::createSparseMatrix, TEST_F, accumulateNetB2b, addB2bEdge
- `6f748c09d6` dpl: keep single authoritative from-scratch legality scan at Opendp boundary — NegotiationLegalizer::getIllegalNodes, NegotiationLegalizer::numViolations, Opendp::detailedPlacement
- `fa2c864a24` dpl: binary-search flat row site spans in Grid::getSiteOrientation — Grid::getShortestSite
- `6998e73792` cts: create topology blocks lazily with RAII cleanup in TechChar::create — TechChar::create, TechChar::largestDiffIter, class TechChar
- `afad4d0354` grt: allocate Maze3DScratch over local routing region — FastRouteCore::addNeighborPoints, FastRouteCore::mazeRouteMSMDOrder3D, FastRouteCore::setGridsAndLayers, FastRouteCore::setupHeap3D, TEST_F, class FastRouteCore, class Maze3DTest : public tst::Fixture, class Maze3DTestPeer, class MinHeap3D, namespace grt, struct Maze3DScratch
- `0feb247b7d` bazel: python_extension.lds carries the SPDX header
- `9329b2d732` bazel: tcl_lang stops exporting its vendored zlib headers — bazel_dep
- `92e43c7cd4` web: asset_gzip.cpp fails to build against a zlib.h older than 1.4
- `982eff1c0d` python: test that _openroad.so keeps its bundled libraries hidden — test_library_mapped_once
- `5e7a36d311` bazel: the version script is a Linux-only linker input — load, python_wrap_library
- `48d2ab567c` est: always collapse series via resistors including in written SPEF — EstimateParasitics::estimateWireParasiticSteiner, EstimateParasitics::insertViaResistances, EstimateParasitics::parasiticNodeConnectPins, class EstimateParasitics : public sta::dbStaState, public Pa
- `d6dcb60f0c` utl: fix OutStreamHandler::close error handling and address gzip review feedback — OutStreamHandler::OutStreamHandler, OutStreamHandler::~OutStreamHandler, TEST, class OutStreamHandler, class ParallelGzipBuf : public std::streambuf, namespace utl
- `e20355015d` bazel: take tcl_lang 9.0.4.bcr.1 from the pending BCR entry — bazel_dep
- `855cd30c83` bazel: pin the pending tcl_lang entry to its updated BCR commit
- `5bce0e0a27` bazel: take tcl_lang 9.0.4.bcr.1 from the BCR — bazel_dep
- `c010f486c3` syn: adding L-IR data model doc
- `1cb577bcb2` syn: doc changing base path from src to openroad
- `0523334af9` syn: doc rephrasing
- `e389832097` grt: use int64_t for min_result in assignEdge layer selection — FastRouteCore::assignEdge, INSTANTIATE_TEST_SUITE_P
- `0ff8f06367` dpl: remove duplicate row_sites_, extract isRowUsable, add span early break — Grid::allocateGrid, Grid::clear, Grid::getShortestSite, Grid::markHopeless, NegotiationLegalizer::isValidRow, NegotiationLegalizer::verticalWindowRows, class Grid, class NegotiationLegalizer
- `c23f86f0d4` cts: fold pattern logging into createPattern, refine TopoBlockGuard, restore fmt::format — TechChar::create, TechChar::createPattern, TechChar::createStaInstance, TechChar::largestDiffIter, class TechChar, namespace cts
- `1be0dd4b38` grt: fix BIG_INT sentinel and reverse-branch direction index in assignEdge — FastRouteCore::assignEdge, TEST_F
- `f5515cfc85` pex: find a wire layer's model tables once, by layer index — Evaluator::Evaluator, Evaluator::evaluate, Model::corners, Model::crossingKept, Model::crossingReach, Model::diagonal, Model::end, Model::lateral, NetEstimate::total, Wire::addBendEnd, Wire::addCorners, Wire::addDiagonals …
- `8714e354fd` pex: reuse lookups within a piece — LayerTables::LayerTables, Model::crossingReach, Model::lateral, Wire::pieceCaps, class LayerTables, class Model, class Wire, partialCover, struct LateralCap
- `d34fe82ecb` pex: scan a piece's cover layers once — Wire::coverOn, Wire::coveredOn, Wire::openTo, Wire::pieceCaps, class Wire
- `3f85e17172` pex: hold couplings in sorted vectors — Extractor::commit, Extractor::evaluateNet, Extractor::unreachedPins, TEST_F, class BlockIndex, class Extractor
- `072b0911a2` pex: cut a wire only where a piece's lookups change — Wire::addCorners, Wire::collect, Wire::extendNeighbors, class Wire
- `9e37f802e9` pex: reuse lateral lookups while a wire's gaps stay the same — Wire::addDiagonals, Wire::addPiece, class Wire
- `ce1f5f268a` web: right-drag up-left zooms out, up-right fits — createHelpWidget, js_test, then
- `b1fb169245` est: centralize ideal clock skip logic, re-estimate incrementally, and use isNonLeafClock RC — EstimateParasitics::estimateWireParasiticSteiner, EstimateParasitics::estimateWireParasitics, EstimateParasitics::hasIdealClocks, EstimateParasitics::isPad, EstimateParasitics::isSkipNet, EstimateParasitics::updateParasitics, EstimateParasitics::updatePlacementParasitics, TEST_F, class EstimateParasitics : public sta::dbStaState, public Pa
- `83607b01e5` drc: move the DRC checking engine out of drt — FlexDRWorker::init, FlexGCWorker::Impl::Impl, FlexGCWorker::Impl::checkMetalShape_addPatch, FlexGCWorker::Impl::checkMetalSpacing, FlexGCWorker::Impl::init, FlexGCWorker::Impl::initDesign, FlexGCWorker::Impl::initPA1, FlexGCWorker::Impl::initRouteObj, FlexGCWorker::Impl::main, FlexGCWorker::Impl::patchMetalShape, FlexGCWorker::Impl::patchMetalShape_cornerSpacing, FlexGCWorker::Impl::patchMetalShape_minStep …
- `3aa08ebafa` ci: skip deleted files in master-push auto-format
- `ff3c14a047` par: fix Coverity findings and a fence-mode crash — Coarsener::ClusterBasedGroupInfo, Coarsener::Contraction, Coarsener::LazyFirstChoice, GoldenEvaluator::CutEvaluator, GoldenEvaluator::GetAvgPlacementLoc, GoldenEvaluator::GetGroupCommunityAttr, GreedyRefine::Pass, KWayFMRefine::Pass, KWayFMRefine::PickMoveKWay, KWayPMRefine::Pass, MultilevelPartitioner::CutOverlayILPPart, MultilevelPartitioner::InitialPartition …
- `0d6ed8ae7f` pex: scan only the wire's layer where an end looks for its neighbors — Wire::addEnd, Wire::boxEnd, Wire::collect, Wire::endJoined, Wire::facingAt, class Wire
- `7becd9ddca` pex: sort a query's candidate ids by radix — BlockIndex::candidates, conductorBoxes
- `e3ac243d99` ci: move OpenROAD Bazel caching to Buildbarn
- `b3bcdee49c` ci: pass clang-tidy's resource dir explicitly for remote execution
- `131cac0bf0` odb: fix incompatible function pointer casts in LEF/DEF unused callbacks — class defrCallbacks, class lefrCallbacks, lefrRead, test_suite
- `97b85091c6` drt: derive each layer's worker margins from its rules — FlexDRWorker::endAddMarkers, FlexDRWorker::endRemoveMarkers, FlexDRWorker::init, FlexDRWorker::initMarkers, FlexDRWorker::initMazeCost_fixedObj, FlexDRWorker::initMazeCost_planarTerm, FlexDRWorker::initNetObjs, FlexGCWorker::Impl::checkMetalShape_lef58Area, FlexGCWorker::Impl::checkMetalShape_minArea, FlexGCWorker::Impl::initDesign, FlexGCWorker::Impl::initNetsFromDesign, FlexGCWorker::Impl::initRouteObj …
- `b36c4a3e4a` utl: compare parallel gzip level 9 against level 0 in compression_levels test — TEST
- `66d48958c7` gpl: routability, allow user editing of new threshold set up for inflation — NesterovPlace::isRoutabilityStepPending, NesterovPlace::reset, NesterovPlace::runRoutability, NesterovPlaceVars::NesterovPlaceVars, class NesterovPlace, getOptions, proc global_placement, struct NesterovPlaceVars, struct PlaceOptions
- `2fd5706c17` fix compile issue by using hermetic llvm libc++ — config_setting, mull_cc_toolchains, rule
- `b38be7efb6` drt: close gaps in the derived worker margins — FlexDR::fixMaxSpacing, TritonRoute::ta, cutRuleReach, io::Parser::initSafeDists, maxCutTableSpacing, metalRuleReach
- `a737b04a8e` par: check evaluate_part_design_solution input and seed cluster placement — Coarsener::ClusterBasedGroupInfo, TritonPart::EvaluateHypergraphSolution, TritonPart::EvaluatePartDesignSolution, class TritonPart
- `b81f2ff429` par: reset properties left by an earlier partitioning run — PartitionMgr::getRents, PartitionMgr::readPartitioningFile, TritonPart::PartitionDesign, TritonPart::ReadNetlist, norm2, package
- `e5b67262e0` test: update ram and gcd flow references for the per-layer margins
- `3ab58f88cd` address openroad review comments — toolchain
- `3720b5f955` dpl: track Network connectivity state and guard DetailedMgr — DetailedMgr::DetailedMgr, Network::clear, Opendp::createNetwork, TEST_F, class Network, class Opendp
- `b3d61d0599` rsz: cap fanin side-loss by fanout instead of charging worst-per-net — D, DelayEstimator::faninSideLoss, TEST_F
- `ac26fe69aa` gpl: replace the cluster_flops goldens with semantic tests — TEST_F, class MBFFTestFixture : public tst::Fixture, class MBFFTestPeer, load
- `bfb2e37cf2` pex: key a piece's cover scans on its neighbor gaps — LayerTables::lateralTable, TEST, Wire::scanOn, class Wire
- `aeedb7a9d4` gpl: check module nets and wire parasitics after clustering — TEST_F, class ClusterFlopsTest : public MBFFToolsFixture
- `8d2db24369` pex: gather only the boxes that can count for a wire — BlockIndex::BlockIndex, Evaluator::Evaluator, Extractor::evaluateNet, TEST, TEST_F, class BlockIndex, class Evaluator, class LayerTables
- `cf2d1e8535` pex: keep each piece's nearest neighbors — Wire::addBendEnd, Wire::addEnd, Wire::addPiece, Wire::collect, Wire::coveredOn, Wire::extendNeighbors, Wire::extension, Wire::pieceAt, Wire::pruneCuts, class Wire, struct PieceSpan
- `1f82c8f233` gpl: update the GPU-off tests and docs for GPL-0337 — ensureKokkosInitialized
- `55261d0e9b` gpl: keep estimate_target_density on the deterministic density scatter — NesterovBase::estimateTargetDensity
- `020488b819` rsz: factor out collectNetDrivers in RepairDesign — RepairDesign::repairDriver, TEST_F, class RepairDesign : sta::dbStaState, class TestResizer : public tst::IntegratedFixture
- `e0d9c2a94c` grt: ensure 3-pin net is routed in LargeRegionDecodeExceedsInt16 — TEST_F
- `b9ac13aca8` gpl: fix gpu FFT bin aspect scaling — NesterovDeviceContext::initDensityDeviceState, PoissonSolver::PoissonSolver, PoissonSolver::initBackend, PoissonSolver::launchDivideByWSquare, PoissonSolver::solveFieldFromAuv, PoissonSolver::solvePoisson, PoissonSolver::solvePoissonField, class PoissonSolver, launchDensityGather, namespace gpl, struct GplField, struct GpuFftBackend::Impl …
- `853a60214e` bazel: allow libc++ 23 in CUDA placement-new shim
- `0c644d5d3e` syn: L-IR fanout index — TEST, TEST_F, namespace
- `2a592370f5` syn: L-IR fanout index improving doc — class FanoutIndex
- `e5f77b3f52` syn: utility library — checksumBytes, checksumCombine, config_setting, python_wrap_cc
- `3f86a0fe2c` syn: fanout index performance improvements and tests — FanoutIndex::FanoutIndex, class FanoutIndexTest : public ::testing::Test
- `dca1017719` syn: L-IR hierarchical names — package
- `19363ac3c8` syn:sparse-sense map performace improvements — class SparseDenseMap, remapFromDense
- `dd92747084` syn: L-IR doc update
- `662ce4cdb1` dpl: error when cells stay illegal or sit off their site's rows — DetailedMgr::paintInGrid, Opendp::detailedPlacement
- `135bb22325` gpl: skip MBFF trays whose site has no rows — MBFF::IsValidTray, MBFF::ReadLibs
- `7f3c75b4be` drt: count rect-width area rules and placed vias in the margins — FlexDR::fixMaxSpacing, TEST_F, cutRuleReach, minAreaLength, routedViaDefs
- `939e549dfb` mpl: move state from HierRTLMP to MacroPlacer — HierRTLMP::HierRTLMP, HierRTLMP::blockMacroChannels, HierRTLMP::calculateChildrenTilings, HierRTLMP::computeWireLength, HierRTLMP::configure, HierRTLMP::floorplanShape, HierRTLMP::init, HierRTLMP::placeChildren, HierRTLMP::placeMacros, HierRTLMP::run, MacroPlacer::addGuidanceRegion, MacroPlacer::run …
- `b6898563dd` mpl: fresh HierRTLMP per run — HierRTLMP::run, HierRTLMP::writeMacroPlacement, MacroPlacer::MacroPlacer, MacroPlacer::configureDebug, MacroPlacer::run, MacroPlacer::setMinChannelSize, class HierRTLMP, class MacroPlacer, class PartitionMgr;, ioDensityFactor, struct PatternParameters
- `c0dfd0498a` mpl: create HierRTLMP only if there are macros to place — HierRTLMP::HierRTLMP, HierRTLMP::configure, HierRTLMP::floorplanShape, MacroPlacer::run, class HierRTLMP, struct PhysicalHierarchy
- `e4c4b57945` mpl: require overlap for global fence — MacroPlacer::run, computeFloorplanShape
- `489a80bcd5` dbSta: add Kokkos levelized template-indexed NLDM timer — _check_backends, _config_library, _desul_config, _kokkos_backend_header, _kokkos_core_config, kokkos_config, load, package
- `2ff62cfc50` dbSta: address review feedback on LevelizedNldmTimer — LevelizedNldmTimer::build, LevelizedNldmTimer::evaluateTemplate, LevelizedNldmTimer::gpuCompiledIn, LevelizedNldmTimer::updateTiming, TEST_F, _config_library, assignVerticesAndLevels, buildEdgesAndTemplates, buildLevelizedNldmGraph, buildNetsAndPinCaps, class LevelizedNldmTimer, class TemplateCacheBuilder …
- `558b6c038c` dbSta: use corner-specific scenePort/sceneCell and clang-format nldm sources — accumulateIncomingCellArcs, assignVerticesAndLevels, buildNetsAndPinCaps, class TemplateCacheBuilder, extractVertexPinCaps, seedBoundaryTiming, struct KokkosTimerState, struct LevelizedNldmTimer::Impl
- `586bfa4945` dbSta: fix clang-tidy-bazel diagnostics in nldm timer — LevelizedNldmTimer::evaluateTemplate, assignVerticesAndLevels, ensureKokkosInitialized, extractCellArcsForEdge, extractWireEdge, isGpuEnvEnabled, mergeAxis, namespace sta, packEdgeCsrs, seedBoundaryTiming, struct LevelizedNldmTimer::Impl
- `3ad5e95a15` dbSta: rename src/nldm to src/levelized_timer and remove impl_ null checks — LevelizedNldmTimer::LevelizedNldmTimer, LevelizedNldmTimer::arrival, LevelizedNldmTimer::backendName, LevelizedNldmTimer::build, LevelizedNldmTimer::evaluateTemplate, LevelizedNldmTimer::gpuRuntimeEnabled, LevelizedNldmTimer::slew, LevelizedNldmTimer::updateTiming, TEST_F, class LevelizedNldmTimer, struct KokkosTimerState, struct LevelizedNldmTimer::Impl
- `41a2af3ba6` syn: L-IR fix fanout index wraparound — FanoutIndex::FanoutIndex, readFanins
- `8dc0096212` dpl: a degenerate special wire still blocks layers in markBlocked — Grid::markBlocked, TEST_F
- `16ee67e780` mpl: update stale comment and misc — HierRTLMP::HierRTLMP, MacroPlacer::MacroPlacer, class MacroPlacer, class TestGlobalFence : public MplTest, struct PhysicalHierarchy
- `b8bd3aceff` gpl: change gpu tests to compare with cpu results
- `80f499c367` ci: pin OpenROAD Review to the v1 tag
- `663ce67559` grt: defer graph2d updates via per-worker buffer in 3D maze — FastRouteCore::getNetSlack, FastRouteCore::mazeRouteMSMDOrder3D, FastRouteCore::newRipup3DType3, FastRouteCore::newRipupCheck, FastRouteCore::recoverEdge, FastRouteCore::updateEdge3DUsage, TEST_F, class FastRouteCore, class Maze3DTestPeer, class MinHeap3D, struct Maze3DScratch
- `5f46e9973b` rsz: address review - block VT-downsize in repairDriverSlew, fix Rebuffer comment — Rebuffer::setPin, RepairDesign::repairDriverSlew
- `6037b3203d` rsz: clamp Rebuffer load-slew checks by the clock slew limit — Rebuffer::bufferSizeCanDriveLoad, Rebuffer::loadSlewSatisfactory, Rebuffer::setPin, class Rebuffer : public sta::dbStaState
- `0669c527b2` rsz: add regression test for Rebuffer clock-slew clamp (F2)
- `f2e75adf40` rsz: add regression test for post-repeater driver slew re-check (#4b)
- `aad8b54f92` rsz: add regression test for repairDriverSlew no-downsize guard (#4a/F1)
- `31f0a1f06f` update latest sta
- `44e2c856ac` grt: update congestion history only on edges it can change — Graph2D::checkDirtyLists, Graph2D::clear, Graph2D::copyRoutingStateFrom, Graph2D::init, Graph2D::updateCongestionHistory, TEST_F, class Graph2D, class Graph2DTestPeer, struct Edge  // An Edge is the routing track holder between 
- `43a618313c` grt: allocate monotonic routing arrays only when an edge is rerouted — FastRouteCore::routeMonotonic, FastRouteCore::routeMonotonicAll
- `664ce46a8b` grt: stop clearing maze region flags over the whole grid per pass — FastRouteCore::clear, FastRouteCore::mazeRouteMSMDSequential
- `3bcbec4044` dpl: pass logger to Grid and Network constructors — Opendp::Opendp, class PixelPt, class PlacementDRC;, class SmallDisplacementHopelessTest : public tst::Nangate45F
- `19632c7bfe` fsv: make box operations members of AlignedBox — TEST, addTargets, anyLeft, baseEps, boxOffset, build, checkCubes, checkNoOverlap, checkShorts, class Geometry2D, class SpatialIndex, equalExcept …
- `fb5c31e629` fsv: split readNetWindow into window helpers — addTargets, checkShorts, readNetWindow
- `01ce2680cf` fsv: split boxOffset and test the face clearance — TEST, boxOffset, equalExcept, exposedPieces, makeGaussianSurface
- `795db3531c` fsv: split stackDielectric into shells and overlap check — stackDielectric, uniformDielectric
- `e88f6a009d` fsv: pass the scene to Walker — cachedTables, class Walker, solveScene, struct Plane, struct Space
- `42de7e2c78` fsv: extract via layer and resistance reading from readVia — Reader::readEtchTable, Reader::readVia, blockName, class Reader
- `657f118dfb` fsv: share one process-wide table cache template — CubeGreens::CubeGreens, LayeredCubeGreens::shared, LayeredSquareGreens::shared, SquareGreens::SquareGreens
- `eb4dc793f2` fsv: fix clang-tidy findings on the refactored lines — Reader::readViaResistance, boxOffset, class Walker
- `f460e8c665` grt: document (x, y)-disjoint precondition on applyPendingGraphUpdates — class FastRouteCore
- `a8c2fe7394` dpl: drop friend test declaration and null-logger branch in DetailedMgr — DetailedMgr::DetailedMgr, TEST_F, class Opendp
- `3f1d7cdf1b` meta: Add mutation testing anlysis skill
- `8c6bdc81dc` grt: test non-unit 2D and 3D edge costs in DeferredUsageUpdatesMatchImmediate — TEST_F, class Maze3DTest : public tst::Fixture, class Maze3DTestPeer
- `18f78b38e3` rsz: repair_design buffers an unplaced netlist without locations — RepairDesign::performEarlySizingRound, RepairDesign::rerouteEnabled, Resizer::repairDesign, TEST_F, class RepairDesign : sta::dbStaState, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `6afcec78c4` mull: default MULL_INCLUDE_PATH to the test's own module
- `21376a4a9e` gpl: Fix clang-tidy — BinGrid::updateBinsGCellDensityArea, NesterovBase::updateDensitySize, NesterovBaseCommon::updateWireLengthForceWA_native, cpuSparseSolve
- `edb924d97f` drt: count only the markers a worker can fix — FlexDRWorker::getRipUpNetsFromMarker, FlexDRWorker::initMarkers, FlexDRWorker::isInDrcBox, FlexDRWorker::route_queue_update_from_marker, class FlexDRWorker, class frMarker : public frFig
- `425e8eb1f1` ppl: search all track patterns in place_pin — IOPlacer::placePin
- `27f19f620b` mull: make the worker count configurable with MULL_WORKERS
- `20cf3e8e8e` dpl: use logger constructors for Grid and Network in dpl_test — TEST_F
- `42583180b1` gpl: clang-format nesterovBase.cpp — BinGrid::updateBinsGCellDensityArea, NesterovBase::updateDensityFieldBin
- `7a9d965736` dpl: construct CountDRCViolationsEarlyExit's Grid and Network with the logger — TEST_F
- `be146c2baf` gpl: address reviews
- `fd972e8858` latest sta
- `093439ac6c` gpl: clang-tidy — NesterovPlace::runRoutability, RouteBase::attributeAndBudgetInflation, RouteBase::collectHotCells, RouteBase::groupByTile
- `37b217ee89` gpl: rework tests to respect new routability methodology — TEST_P, class RoutabilityDrivenTest
- `9dde6afb02` dpl: check the pixels before the region tree in checkPixels — LegalSiteFinder::checkPixels
- `443a2bdeda` dpl: diamond search with an interval per row and a FIFO per step — LegalSiteFinder::LegalSiteFinder, LegalSiteFinder::diamondSearch
- `9a2b5d0743` rcx: value-initialize objects fresh from AthPool — class AthArray, class AthPool, test_suite
- `b8434b0bc2` ppl: snap to all track patterns in place_pin — IOPlacer::movePinToTrack, TEST_F
- `aa28a50a40` ppl: honor corner avoidance in place_pin — IOPlacer::placePin, TEST_F
- `da8304a746` ppl: avoid pins placed by place_pins in place_pin — IOPlacer::placePin, TEST_F
- `1986b68725` rsz: space hold repair's -verbose rows by the endpoint count — RepairHold::repairHold, class RepairHold : public sta::dbStaState
- `09572cbea0` drt: copy a marker's victims and aggressors with the marker — FlexDRWorker::isFixableMarker, class frMarker : public frFig
- `f2f5f38b17` latest sta master
- `33607e878d` test: update after gpl change, full rework with routability mode
- `5fb26bf5aa` gpl: check RUDY congestion only in RUDY routability mode — TEST_P
- `547c5e0597` dpl: report the diamond search's results once, grouped by reason — NegotiationLegalizer::diagnoseOverFixed, NegotiationLegalizer::diamondRecovery, NegotiationLegalizer::legalize, class NegotiationLegalizer
- `9d33b60fb5` ci: switch OpenROAD Review to reusable workflow @v1
- `f542f44a35` Annotate the openmp dependencies to keep.
- `aadd5fe0f0` gpl: check large designs against QoR limits instead of golden DEFs — INSTANTIATE_TEST_SUITE_P, PlacerBaseCommon::init, PrintTo, TEST_F, TEST_P, filegroup, skipIo, struct QorCase, withoutInitialPlace
- `ad2931fd2d` test: update the ram reference for the marker ownership routes
- `12d5b56f5e` lint: run clang-tidy on C++ tests — lint_clang_tidy_aspect
- `d989c0dfea` web: drop an unused variable in the field solver widget
- `445263988a` gpl: average pin density over movable standard cells — PlacerBaseCommon::init, TEST_F, largeCases, namespace
- `c191448903` grt: remove redundant zero-area check in Rudy::makeNetDeposit — class Rudy
- `c35153bfac` grt: fix clang-tidy findings in TestGlobalRouter — TEST_F
- `b85b65d854` Avoid include_prefix virtual includes capnp-cpp for RBE compatibility — cuda_local_repository
- `0ccf18d264` Remove unused third-party/mockturtle
- `a27f12c652` bazel: cts py_wrap depends on cts_impl for CtsOptions.h — genrule, messages_txt
- `9e037fb317` bazel: name the root Python wrapper swig-py like every other package — cc_binary, genrule, python_wrap_cc, python_wrap_library, tcl_wrap_cc
- `d5167d17c4` ram: set DEF units to the tech DBU, set sky130 wells with tapvpwrvgnd_1 — RamGen::generate
- `fa4b1b2236` ram: use tapvpwrvgnd_1 in the remaining sky130 test scripts
- `ba83812808` ram: regenerate mux2 and mux4 sky130 logs against the updated goldens
- `a34ada2c6a` ram: regenerate DEF goldens after merging master
- `b364313789` bazel: reuse doc_check_rule_test for README/messages checks — _doc_check_test_impl, readme_msgs_check_test, rule
- `5b934b8f40` web: track focus and route guide nets by name — SelectHandler::handleContextAction, SelectHandler::handleHover, SelectHandler::handleSetFocusNets, SelectHandler::handleSetRouteGuides, TEST_F, TileGenerator::drawRouteGuides, TileGenerator::renderTileBuffer, TileHandler::handleOverlayTile, TileHandler::handleTile, TileHandler::syncHeatMapsLocked, class SideBySideDiesTest : public TileGeneratorTest, class TileGenerator …
- `9354b84ff5` cts: Run useful skew on root clock trees without child trees — TritonCTS::runLatencyBalancers
- `44d62aba9d` web: fix clang-tidy trailing-comma findings in the F-29 tests — TEST_F, class ViewerClient
- `bcbaebbf68` cts: Read the useful_skew_clock_gate design from a DEF file
- `14ab5113e2` dbSta: serialize rebuilds of the unfolded net maps — class dbNetwork : public ConcreteNetwork, dbNetwork::ensureUnfoldedMapsFresh
- `6029d924f6` drt: search the per-layer track lattice instead of every grid node — FlexGridGraph::expand, FlexGridGraph::expandWavefront, FlexGridGraph::getNextPathCostImpl, FlexGridGraph::getPrevGrid, FlexGridGraph::getTailIdx, FlexGridGraph::init, FlexGridGraph::printExpansion, FlexGridGraph::search, FlexGridGraph::traceBackPath, class FlexGridGraph
- `bcf4ae2767` pex: hold each layer's boxes by track and gather the nearest — Evaluator::Evaluator, Evaluator::reach, Extractor::evaluateNet, Index::Index, TEST, TEST_F, class Evaluator, class ExtractorTest : public tst::DbFixture, class Wire, conductorBoxes, readBlockBoxes, struct IndexBox …
- `72dcc05859` pex: reuse crossing and diagonal lookups along a wire — Model::crossingKept, Model::crossingOneSided, TEST, Wire::addDiagonals, Wire::addPiece, Wire::coverOn, Wire::coversOn, Wire::nearestParallel, Wire::scanOn, class BlockIndex, class Evaluator, class Model …
- `e270424cd2` pex: remove the evaluator's reach rectangles — TEST, TEST_F, class Evaluator, class LayerTables, grown
- `c853615884` drt: skip via spacing cost marks at nodes without a via edge — FlexDRWorker::modMinSpacingCostViaHelper, class FlexGridGraph
- `9ae425e72e` syn: L-IR doc fix sign-sensitive ops — algorithms
- `2f9da65f76` pex: address review of the track index — BlockIndex::Reader::past, Index::Index, Index::past, Index::pastAcrossTracks, Index::pastAlongTracks, TEST, Wire::partialCover, class BlockIndex, class Index, class Tracks, struct BesideQuery, struct Flanks …
- `4f1f8773ee` pex: clang-tidy fixes in the index and model tests — TEST, pastByScan
- `6883ff8478` drt: count route shape cost along a path segment, not beside it — FlexDRWorker::processPathSeg
- `01f3a62cbb` drt: store grid graph nodes only on lines that can carry an edge — FlexGridGraph::init, FlexGridGraph::initEdges, FlexGridGraph::initGrids, FlexGridGraph::isAccessPointLocation, class FlexGridGraph
- `0637664b48` ram: added and3 to error message — RamGen::generate
- `07e4fc684f` ram: select and3 and and4 gates only when needed — RamGen::buildDecoder, RamGen::findMasters, RamGen::findResetPins, RamGen::generate, RamGen::generateTapColumn, class RamGen
- `45301036ec` ram: removed and4 selection and usage entirely — RamGen::buildDecoder, RamGen::findMasters, RamGen::generate, RamGen::makeAnd, class RamGen
- `8836a366ed` ram: updated ok files after and selection changes
- `f211c54d55` drt: test end-of-line route overlap against boxes, not a polygon AND — FlexGCWorker::Impl::checkMetalEndOfLine_eol_hasEol_check, FlexGCWorker::Impl::checkMetalEndOfLine_eol_hasParallelEdge_oneDir, FlexGCWorker::Impl::qualifiesAsEol, class gcNet : public gcBlockObject
- `71fcae91ea` dbSta: use std::scoped_lock in ensureUnfoldedMapsFresh — dbNetwork::ensureUnfoldedMapsFresh
- `1ded7176a8` syn: acd_resynth: skip a head pin that drives no net — Resynthesis::reportStats, regression_test
- `2a1bce3dd5` syn: acd_resynth: skip remap names already in the block — Resynthesis::applySubstitution, Resynthesis::resynthesizePin, class Resynthesis : public sta::dbStaState, regression_test
- `fd698ad5d6` syn: test the head net with ! like the rest of acd_resynth — Resynthesis::resynthesizePin
- `c48c129208` syn: make createRemapNet private and take the block from db_network_ — Resynthesis::applySubstitution, Resynthesis::resynthesizePin, class Resynthesis : public sta::dbStaState
- `30bf76e58d` drt: read each search step's costs from two nodes looked up once — FlexGridGraph::getCostsImpl
- `79586b771b` ram: non-power-of-2 pass/fail tests added — RamGen::generate, proc ram_sim::words_of_flops
- `c0be1c3fb4` ram: and3 selection pass/fail test added
- `48234d305e` pex: count errors under an absolute floor as accurate — Pex::compare, class Pex, extracted, proc compare_pex_fsv, proc write_pex_spef, struct NetComparison, write_spef_cmd, written_nets
- `74a969104f` odb: erase a cleared access point instead of storing an invalid id — TEST_F, dbITerm::setAccessPoint
- `dbaebe3153` odb: drop invalid access point ids when reading an iterm
- `4d874a88b9` gpl: use double for the sqrt2 constant in updateDensitySize — NesterovBase::updateDensitySize
- `c730e00d28` dpl: Replace diamondSearch BFS with lazy O(H) row-frontier search — LegalSiteFinder::diamondSearch, TEST_F, class Opendp
- `cb95913912` syn: L-IR doc moving sign from flag to ops — addModule, algorithms, class RegClass, state, struct DatapathTerm  // +/- operands[a] (* operands[b])
- `3c718d67a5` syn: L-IR replace ObjFlags::is_signed with separate signed/unsigned ops — Editor::add, Editor::addConst, Editor::addLoopIn, Editor::addRegisterIn, Editor::addRegisterOut, Editor::finishAdd, Module::appendObject, Module::objChecksum, Module::record, ModuleBuilder::ModuleBuilder, ModuleBuilder::add, ModuleBuilder::addConst …
- `ae76c6fb0a` dpl: Update diamond_ripup_order golden and fix clang-tidy findings — TEST_F
- `352a4fd88e` drt: ignore shapes touching the GC patch tip box — FlexGCWorker::Impl::checkMetalShape_addPatch_isBlocked
- `8c06b3d523` mpl: erase drawings when HierRTLMP is destroyed — HierRTLMP::HierRTLMP, HierRTLMP::run, class HierRTLMP, ioDensityFactor
- `aaeed0a862` odb: drop the iterm from its access point when clearing it — TEST_F, dbITerm::setAccessPoint
- `da4f7642e7` grt: take CUGR's thread count from GlobalRouter, as FastRoute does — CUGR::refreshDirtyParasitics, CUGR::refreshParasiticsForDebug, CUGR::updateAllNetSlacks, CUGR::updateNetSlacks, GlobalRouter::setNumThreads, class CUGR
- `5e3bcf8ad8` syn: L-IR doc clarity improvements in registers and ranges — class RegClass
- `ca03048b90` syn: util sparse-dense map update doc — class SparseDenseMap, namespace syn
- `d2bf393167` syn: L-IR improved header doc in HierarchicalNames
- `8d701dff95` grt: a partial incremental bracket skips the congestion recovery — GlobalRouter::endIncremental, GlobalRouter::removeNet, GlobalRouter::startIncrementalPartial, GlobalRouter::updateDirtyNets, GlobalRouter::updateDirtyRoutesFastRoute, class GlobalRouter
- `ed8c6b1abd` grt: reset the partial incremental state outside its bracket — GlobalRouter::clear, GlobalRouter::endIncremental, GlobalRouter::startIncremental, class GlobalRouter
- `0284afc285` grt: drop a redundant mergeSegments() in the partial restore — GlobalRouter::startIncrementalPartial
- `e4360dc151` grt: make isPartiallyGuided() const — GlobalRouter::endIncremental, class GlobalRouter
- `99422e52bc` grt: a partial bracket restores every guided net — GlobalRouter::startIncrementalPartial, proc locations
- `a5dd2c3243` dpl: Convert half-open fence boundary to inclusive bounds in diamondSearch — LegalSiteFinder::diamondSearch, TEST_F
- `08c74d1ef2` grt: a partial bracket routes guided nets whose guides miss a pin — GlobalRouter::startIncrementalPartial, proc kept_count
- `5474145cfc` gpl: gpu remove non determinism — BinGrid::updateBinsGCellDensityArea, NesterovBase::updateGCellDensityCenterLocation
- `8e8dd83c29` grt: move Rudy helpers to Rudy.cpp and simplify tile loop — Rudy::calculateRudy, Rudy::getResourceReductions, class Rudy
- `b392c9bf9e` syn: L-IR BitRange, TriTypes, ConstView::packConstWords, and LibCellTable port views — LibCellInfo::LibCellInfo, LibCellInfo::checkSupported, LibCellInfo::checksum, LibCellInfo::findOutput, LibCellInfo::isSequential, TEST, TEST_F, class LibCellInfo, class WellFormedChecker, constLastWordMask, hasOnlyTestCellState, logicValueChar …
- `9cf64fc555` rcx: zero-initialize pooled extDistRC entries before reading rules — extDistRC::interpolate_res, extDistRC::readRC, extDistRC::set
- `7eac351d8f` dpl: parallelize legality scans, grid sync, and sort keys in NegotiationLegalizer — NegotiationLegalizer::getIllegalNodes, NegotiationLegalizer::initDirtyLegality, NegotiationLegalizer::resyncAndRefreshLegality, NegotiationLegalizer::sortByNegotiationOrder, NegotiationLegalizer::syncAllCellsToDplGrid, OpenRoad::setThreadCount, Opendp::detailedPlacement, TEST_F, class Grid, class NegotiationLegalizer, class Opendp, class PlacementDRC::FixedSupplyVias …
- `a058c0c30e` dpl: use ImportMode enum for importDb and pass logger to DetailedMgr — Opendp::checkPlacement, Opendp::createNetwork, Opendp::importDb, Opendp::improvePlacement, Opendp::initPlacementDRC, TEST, checkMasterSymmetry, class DetailedMgr, class Network, class Opendp, orientFlipsY
- `c088554862` rsz: add Kokkos CPU/GPU PrimalDualPolicy next to GlobalSizingPolicy — Optimizer::makePolicyForPhase, Optimizer::run, load
- `64a3106109` dbSta, rsz: share NLDM table extraction helpers in nldm_table_utils — cellAreaMeters, class TemplateCacheBuilder, leakageOrArea, namespace sta
- `43f0041ded` rsz, dbSta: address PR review findings, clang-tidy warnings, and security scan — PrimalDualPolicy::iterate, PrimalDualSolver::evaluateDiscrete, TEST_F, accumCapErc, extractNetsAndDriverChecks, repairDiscreteCapViolations, runKktDiscretePolish, solveOnBackend, struct PrimalDualGraphData
- `23d07cb852` rsz: rename KokkosPrimalDualKernels.hh, add primal_dual Tcl test, and name init constants — ensureKokkosInitialized, initLogitsAndDuals, package
- `ffc5a70cd2` rsz: remove redundant null checks in PrimalDualGraphBuilder — buildEdgesAndTransposedCsrs, buildPrimalDualGraph, cellAreaMeters, class TemplateCacheBuilder, effectiveCandidateMaxCap, extractCellArcsForEdge, extractNetsAndDriverChecks, extractVertexPinAndLimitData, extractVerticesAndSeeds, findCandidateTimingArc
- `71f9075a81` rsz: split standalone primal-dual solver from policy wiring and address review — Optimizer::makePolicyForPhase, Optimizer::run, TEST_F, buildLevelBucketsFromSta, buildPrimalDualGraph, cellAreaMeters, class TestPrimalDualPolicy : public tst::IntegratedFixture, collectSizableInstances, extractVertexPinAndLimitData, extractVerticesAndSeeds, namespace rsz, package …
- `215773b8cf` rsz: restore //openroad/est dep in TestResizerMt
- `f68dcc3473` syn: expand unit test coverage for L-IR core pools, traversals, fanout index, and utils — TEST, TEST_F, addChain, adderSpec, asyncResetFlop, class FanoutIndexTest : public ::testing::Test, class FanoutInverseTest : public FanoutIndexTest, class OperatorPoolTest : public ::testing::Test, expectFanoutsInvertFanins, expectPairsLinked, namespace, requires …
- `3681599d3b` drt: skip wrong-way tracks on unidirectional layers in FlexGridGraph::initTracks — FlexGridGraph::initTracks, TEST_F
- `7485bb40a3` rcx: zero-initialize interpolated and _rc31 extDistRC pool entries — extDistRCTable::mapExtrapolate, extDistWidthRCTable::extDistWidthRCTable, lineSegment
- `5c4a2d9920` pex: assert the comparison score's preconditions — extracted, struct CompareScore
- `42567fdcba` pex: name the cross-track extent of a Tracks item — Index::besideOnTracks, Index::pastAcrossTracks, Index::pastAlongTracks, Tracks::Tracks, Tracks::scan, class Tracks
- `fa18c8eb3a` drt: release gcWorker and grid storage in FlexDRWorker::cleanup — FlexDRGraphics::drawLayer, FlexDRWorker::cleanup, FlexDRWorker::endAddMarkers, TEST_F, class FlexGridGraph
- `0c4ae3db30` grt: initialize per-layer capacities in TestMaze3D — TEST_F
- `a95596e588` pex: use odb::Orientation2D for a wire's axis — Evaluator::evaluate, Evaluator::gather, Evaluator::gatherNeighborEnd, Evaluator::gatherOwnLayer, Index::beside, Index::besideOnTracks, Index::past, Index::pastAcrossTracks, Index::pastAlongTracks, TEST, besideByScan, clamped …
- `957c2f45ec` pex: use descriptive names in the sources — Builder::close, Builder::walk, CornerPattern::build, CoverMap::crossingCover, CoverMap::resolve, CrossingPattern::build, CrossingTable::CrossingTable, CrossingTable::setReach, DiagonalPattern::build, DiagonalTable::set, EndPattern::build, EndTable::set …
- `ff976a4004` pex: clear the clang-tidy findings in the model sources — CoverMap::CoverMap, CoverMap::resolve, CoverMap::side, CrossingTable::CrossingTable, EndTable::setSides, EndTable::sides, LateralTable::set, Model::corners, Model::crossing, Model::crossingKept, Model::crossingOneSided, Model::crossingReach …
- `e39f20523e` pex: name the rounded coordinate in estimate() — estimate
- `1300219ac2` docs: ask for descriptive identifier names
- `132cacb0d9` mull: add --config=mull-shard to run test binaries per GoogleTest case — ref, sorted
- `d62aef0369` rsz: support latchEnToQ and call initBlock in buildPrimalDualGraph — buildPrimalDualGraph, isSupportedCellRole
- `731623a741` docs: scope the naming rule to new code and name bounds by end
- `07ebafb6a9` pex: use descriptive names in the tests — TEST, TEST_F, besideByScan, class EveryBox : public Surroundings, class ExtractorTest : public tst::DbFixture, class NetworkTest : public tst::DbFixture, class SpefTest : public tst::DbFixture, conductorAt, connected, constantModel, curveOf, freeEnds …
- `d58c3e891f` pex: clear the clang-tidy findings in the tests — TEST, additivity, asymmetric, attribution, besideByScan, besideCases, buildTables, class Lab, compareNet, conductorsByHeight, crossing, denseContext …
- `b3d23a6c72` mull: name a cc_test in the mull-shard example; match shard dirs exactly — defaultdict
- `f8e77f9aca` ram: update goldens for the drt lattice search route changes
- `c83ecaf662` dpl: Address review nits in LegalSiteFinder::diamondSearch — LegalSiteFinder::diamondSearch
- `cb2bd767c6` syn: acd_resynth: let ODB pick free remap names — Resynthesis::applySubstitution, Resynthesis::resynthesizePin, class Resynthesis : public sta::dbStaState
- `5171700105` rsz: rename is_input to is_load in collectNetDrivers — RepairDesign::collectNetDrivers, RepairDesign::markRepairDirtyDrivers, RepairDesign::repairDriver, class RepairDesign : sta::dbStaState
- `a02b6ee5b6` rsz: return false from repairDriverSlew when sizing limits leave no candidate — RepairDesign::repairDriverSlew
- `cd78ec7ecf` dpl: add trailing comma in SortKey initializer — NegotiationLegalizer::sortByNegotiationOrder
- `809b7c79aa` dpl: fix parallel grid-sync band filter and deterministic DPL-0502 warning — NegotiationLegalizer::getIllegalNodes, NegotiationLegalizer::initDirtyLegality, NegotiationLegalizer::refreshDirtyCellLegality, NegotiationLegalizer::syncAllCellsToDplGrid, PlacementDRC::clearFixedSupplyVias, TEST_F, class PlacementDRC, class PlacementDRC::FixedSupplyVias
- `888b639aeb` rsz: bound gain buffering of an unplaced netlist by the fanout limit — RepairDesign::performEarlySizingRound, TEST_F, class TestResizerUnplaced : public TestResizer
- `f055541870` rsz: an unplaced netlist is one whose logic cells are all unplaced — Resizer::repairDesign, TEST_F, class Resizer : public sta::dbStaState, public sta::dbNetwor, class TestResizerUnplaced : public TestResizer
- `f98053f93d` rsz: skip early sizing on an unplaced netlist with no fanout violation — RepairDesign::hasFanoutViolation, RepairDesign::performEarlySizingRound, RepairDesign::repairDesign, class RepairDesign : sta::dbStaState
- `8c16ec01f2` rsz: label repairDesign's buffer_gain argument in the unplaced tests — class TestResizerUnplaced : public TestResizer
- `7aa64e1241` rsz: leave gain buffers unplaced on an unplaced netlist — RepairDesign::performGainBuffering, TEST_F
- `72e05ee5b5` grt: write gcell usage and capacity to odb without wrapping at 256 — FastRouteCore::gcellUsage, FastRouteCore::updateDbCongestion
- `270ea8cfe8` drt: pack FlexGridGraph search state and edge mask into Node with dirty-list resets — FlexGridGraph::expand, FlexGridGraph::expandWavefront, FlexGridGraph::getCostsImpl, FlexGridGraph::getNextPathCostImpl, FlexGridGraph::getPrevGrid, FlexGridGraph::getTailIdx, FlexGridGraph::initGrids, FlexGridGraph::printExpansion, FlexGridGraph::resetStatus, FlexGridGraph::search, TEST_F, class FlexGridGraph
- `c2b59b9c47` gpl: RD, on a divergence, avoid reverting to invalid state with invalid inflations — NesterovPlace::runRoutability
- `78764cf52c` web: measure the zoom gesture label only when its text changes — describe, installZoomGesture
- `dc090d69b7` grt: isolate per-net state in 3D maze routing — FastRouteCore::getMazeRouteCost3D, FastRouteCore::mazeRouteMSMDOrder3D, FastRouteCore::setTreeNodesVariables, FastRouteCore::splitEdge, TEST_F, class FastRouteCore, class Maze3DTestPeer, class ResistanceModeTestPeer, struct Maze3DScratch, struct PendingGraphUpdate
- `0c2d8b20f6` grt: extract FastRouteCore::mazeRouteNet3D — FastRouteCore::mazeRouteMSMDOrder3D, class FastRouteCore, class MinHeap3D
- `5bc1f961af` grt,gpl: rudy, share the deposit model with pin demand — RouteBase::pinDemand, Rudy::getNetDemandInTiles, TEST_F, class Rudy
- `ca92a6b8fd` grt: document pre-loop resistance_aware_ assignment in mazeRouteMSMDOrder3D — FastRouteCore::mazeRouteMSMDOrder3D
- `3c0b74c883` gpl: routability, warn when user defined final overflow disables routability inflation thresholds — NesterovPlace::doNesterovPlace
- `85d1ec9ec4` grt: size coord arrays in TestMaze3D sentinel check — class Maze3DTestPeer
- `f3a01870df` grt: pre-filter overflowed edges in CUGR::saveCongestion — CUGR::saveCongestion, TEST_F, stableSortNets
- `d75f4c4ed5` cut: fix clang-tidy warnings in C++ unit tests — Abc_FrameReadLibGen, TEST_F, class AbcTest : public tst::Fixture, class AbcTestSky130 : public AbcTest
- `3f01d390f1` gpl: routability, treat an empty inflation schedule as no steps — NesterovPlace::NesterovPlace, TEST_P
- `11d95c464c` rsz: fix inverted sign of optimistic slack error in Rebuffer::planDriver — Rebuffer::planDriver
- `92ddb3a7e2` rsz: stop sharing getVTEquivCells cache entries across cells — OptimizationPolicy::prewarmTargetLibertyCaches, Resizer::getVTEquivCells, TEST_F, getCommonLength
- `16bdc22c23` gpl: keep snapshot columns in writeGCellVectorsToCSV header — NesterovBase::writeGCellVectorsToCSV
- `ed3c677715` rsz: simplify optimistic_slack_error per review — Rebuffer::planDriver
- `1e67ba5c48` dft: fix clang-tidy warnings in C++ unit tests — TEST, TEST_F, class TestDftExecutePlan : public tst::Fixture, expectLocalOptimum, randomCells
- `f65691b732` est: fix clang-tidy warnings in C++ unit tests — TEST_F
- `ecbc80bb3c` mpl: fix clang-tidy warnings in C++ unit tests — TEST_F
- `9833c9084e` ppl: fix clang-tidy warnings in C++ unit tests — TEST_F
- `c65010389c` rcx: fix clang-tidy warnings in C++ unit tests
- `026c2172ed` cts: match openSta_->cmdScene() in TechChar::createStaInstance — TechChar::createStaInstance, filegroup
- `7f8ffb7ff9` test: update after gpl routability change
- `d0eba5506a` rmp: fix clang-tidy warnings in C++ unit tests — TEST_F, class AbcTest : public tst::Fixture
- `3d4c4ce3aa` tst: fix clang-tidy warnings in C++ unit tests — TEST_F, wireShapes
- `e345cc74c1` upf: fix clang-tidy warnings in C++ unit tests
- `61086247f5` utl: fix clang-tidy warnings in C++ unit tests — TEST, class CustomFamily : public Family, class Family : public Collectable, class PrometheusRegistry : public Collectable
- `b17819af80` wmk: fix clang-tidy warnings in C++ unit tests — TEST
- `44fb85f935` cts: fix clang-tidy warnings in C++ unit tests — TEST, TEST_F, class ClockGateSinkTest : public tst::IntegratedFixture, class DelayBufListTest : public tst::IntegratedFixture, class PredictSinkClustersTest : public tst::IntegratedFixtur, namespace
- `dc1a78fb7c` dbSta: fix clang-tidy warnings in C++ unit tests — DbStrDebugHierarchy, TEST, TEST_F, censusOf, checkAssigns, checkCellCensus, checkDeclaredNets, checkInstances, checkModuleSet, checkNameIdentity, checkPathAgainstInput, checkStructure …
- `7276326567` dpl: fix clang-tidy warnings in C++ unit tests — TEST, TEST_F, class FixedSupplyViaTest : public tst::Nangate45Fixture, class OpendpTest : public tst::Fixture
- `463cfec223` drt: fix clang-tidy warnings in C++ unit tests — INSTANTIATE_TEST_SUITE_P, TEST_F, TEST_P, class BumpPinAccessTest : public tst::DbFixture,, class InterLayerCutSpacingTest : public Fixture, class MasterSwapPinAccessTest : public tst::DbFixture, class PolygonPinSwapTest : public MasterSwapPinAccessTest,, class ViaInPinTest : public Fixture, struct EnclosureCandidateFixture, struct TAFixture : public Fixture
- `cbbcc4ab4a` stt: fix clang-tidy warnings in C++ unit tests — TEST, TEST_F, bruteForceNeighbors, countEntries, struct Net
- `9e0506d0e2` syn: fix clang-tidy warnings in C++ unit tests — INSTANTIATE_TEST_SUITE_P, TEST, TEST_F, class AcdTest : public tst::Fixture, main, namespace, namespace syn, struct CmTestCase, struct NPN
- `6131719182` gpl: fix clang-tidy warnings in C++ unit tests — DesignBuilder::DesignBuilder, INSTANTIATE_TEST_SUITE_P, TEST, TEST_F, class ClusterFlopsTest : public MBFFToolsFixture, class OverflowTest : public ::testing::Test, class PlaceIos : public tst::Fixture, class RegionTest : public NesterovPlaceTest, class RoutabilityDrivenTest, class RouteBaseTest : public tst::IntegratedFixture, class TimingDrivenTest : public tst::IntegratedFixture, class TimingRepairIntegrationTest : public tst::IntegratedFi …
- `b3fe8f0252` grt: fix clang-tidy warnings in C++ unit tests — TEST_F, class Graph2DTest : public testing::Test, class Graph2DTestPeer, class Maze3DTest : public tst::Fixture, class Maze3DTestPeer, class OverflowTestPeer, class ResistanceModeTest : public tst::Fixture, class ResistanceModeTestPeer, class RoutingCongestionTest : public tst::IntegratedFixture
- `d380e3d4c0` odb: fix clang-tidy warnings in C++ unit tests — DbStrDebugHierarchy, Point::manhattanDistance, Rect::reset, TEST, TEST_F, class CheckerLogicalConnFixture : public CheckerFixture, class DbvFixture : public tst::DbFixture, class JournalFixture : public SimpleDbFixture, class Line final, class MoveRecorder : public dbBlockCallBackObj, class NetAbutmentTest : public tst::DbFixture, class Orientation2D …
- `1edfd1014d` pdn: fix clang-tidy warnings in C++ unit tests — DbArrayVia::getViaReport, DbSplitCutVia::getViaReport, OpenRoad::openRoad, TEST_F, class DbGenerateStackedVia : public DbVia, class DbSplitCutVia : public DbVia, class TestConnect : public PdnTest, class TestMostlyContains : public PdnTest, edgeTuples
- `8ee0f5ed2d` ant: fix clang-tidy warnings in C++ unit tests — TEST_F, class AntennaPinShapeTest : public AntennaSyntheticTest, class AntennaReportTest : public tst::DbFixture, class AntennaStubTest : public AntennaDesignTest, class AntennaSyntheticTest : public tst::DbFixture, namespace ant::test
- `55e55c0f45` fsv: fix clang-tidy warnings in C++ unit tests — TEST, checkAgainstScan, checkCubes, class ThreeD : public testing::TestWithParam<std::string>, conformalStack, crossSection, etchStopSection, exposedAt, gradientOverSurface, main, namespace, runCrossSections …
- `115a70f8d3` rsz: fix clang-tidy warnings in C++ unit tests — TEST, TEST_F, class BufRemTest : public tst::Nangate45Fixture, class BufRemTest2 : public tst::Nangate45Fixture, class BufRemTest3 : public tst::IntegratedFixture, class FakeCandidate : public MoveCandidate, class NestedJournalTest : public tst::IntegratedFixture, class RebufferDesign : public tst::IntegratedFixture, class RepairDesignTestPeer, class RepairHoldRollbackTest : public tst::IntegratedFixture, class RepairHoldSharedDriverTest : public tst::IntegratedFix, class SkewBudgetRestoreTest : public tst::IntegratedFixture …
- `b44e8f0602` web: fix clang-tidy warnings in C++ unit tests — TEST, TEST_F, class ChipletSchematicHandlerTest : public SchematicHandlerT, class EditableFakeDescriptor : public FakeDescriptor, class FindHandlerTest : public tst::Nangate45Fixture, class HighlightGroupTest : public SelectHandlerTest, class Interconnect3DTest : public tst::Nangate45Fixture, class LayerExtentsTest : public TileGeneratorTest, class OptionHeatMap : public HeatMapDataSource, class OptionHeatMap : public web::HeatMapDataSource, class PowerDensityTest : public tst::Nangate45Fixture, class SchematicHandlerTest : public tst::Nangate45Fixture …
- `e4eba4c084` pex: fix clang-tidy warnings in C++ unit tests — compareNet, denseContext, diagonal, farCovers, names, randomBlock, vias
- `cb2c6a3b59` drt: extend NodeStateBitpackAndDirtyReset to 4 hops to exercise prevDir reset — TEST_F
- `d1d96a898e` pdn: rename getPadObstructions to getDetailedInstanceObstructions — Grid::makeInitialObstructions, InstanceGrid::getGridBoundary, InstanceGrid::getPadObstructions, MacroEdgeConnectionStraps::connectUnreachedPins, class InstanceGrid : public Grid
- `4a744bc701` grt: refresh overflow after routing around blocked edges — FastRouteCore::routeAroundBlockedEdges, FastRouteCore::run, FrNet::reset, class FastRouteCore
- `2bbb284060` grt: skip disconnected tree edges in routeAroundBlockedEdges — FastRouteCore::blockedPath, FastRouteCore::routeAroundBlockedEdges, FrNet::reset, class FastRouteCore, struct Maze3DScratch
- `1d1a38afe4` drt: fix null dereferences and other Coverity defects — FlexDR::fixMaxSpacing, TritonRoute::repairPDNVias, filegroup, frTime::print, io::TopLayerBTermHandler::stackVias, io::Writer::fillConnFigs, io::Writer::updateDbAccessPoints, io::Writer::updateDbConn, printIterationProgress, regression_test
- `be09fea2d1` drt: move or reference values instead of copying them — FlexDRWorker::writeUpdates, FlexGCWorker::Impl::checkMetalSpacing_short_obs, FlexPA::computeInstRows, FlexPA::prepPattern, FlexPA::updateDirtyInsts, FlexRP::prep_via2viaForbiddenLen_lef58CutSpcTbl, UniqueInsts::computeUniqueClassKey, class RoutingCallBack : public dst::JobCallBack, class frAccessPoint : public frBlockObject, io::Parser::setDieArea, io::TopLayerBTermHandler::stackVias, io::Writer::fillConnFigs …
- `b8b9c2d80d` gpl: renaming group to batch to avoid confusion with lef/def groups — MBFF::PreparePointsetTasks, MBFF::Run, class MBFF
- `6b3b1b47df` grt: clang-tidy — Rudy::makeDeposit
- `1a4eec4e8c` grt: use implicit sparse graph, arena Dijkstra, and single-pass delta commits in CUGR maze routing — CUGR::clear, CUGR::mazeRoute, GridGraph::forEachTreeDemandImpl, GridGraph::removeTreeUsage, MazeRoute::getSteinerTree, MazeRoute::run, SparseGraph::init, TEST_F, class CUGR, class GRNet;, class GRTreeNode : public GRPoint, class GridGraph …
- `324a997997` grt: parallelize CUGR::updateCongestedNets with early-exit GridGraph::hasRelief — CUGR::updateCongestedNets, GridGraph::commitTree, TEST_F, class GridGraph
- `3d60513618` rsz: skip ideal clock nets in cellSwapImpact and unblock capture VT swaps — BatchSelector::fillByScore, MoveCandidate::cellSwapImpact, SetupCritVtSwapPolicy::swapVTCritCells, SetupParallelEvalPolicy::collectCaptureCellTargets, SetupParallelEvalPolicy::onChunksEvaluated, TEST, TEST_F
- `603a3fe4f5` fix ClangTidy findings — BatchSelector::fillByScore, TEST_F
- `920715d77d` rsz: address PR #12789 review feedback (multi-mode ideal clock, capture clk->Q check, empty capture guard) — MoveCandidate::cellSwapImpact, SetupCritVtSwapPolicy::captureSetupGain, SetupParallelEvalPolicy::onChunksEvaluated, TEST_F, class PathGroupFilter;
- `476139944e` cts: resolve cmdScene liberty cells and avoid caching char bounds — TechChar::characterizationPostProcess, TechChar::computeTopologyResults, TechChar::createPattern, TechChar::getDrvrResistance, TechChar::getMaxCapLimit, TechChar::getinternalDelay, TechChar::initCharBuffer, TechChar::initCharacterization, TechChar::initSinkBufferInputCap, class TechChar, proc extract_char_table
- `4bf913eff2` grt: update stale reliefScore comment in CUGR.cpp to hasRelief — CUGR::printStatistics
- `28258605ab` drt: remove the unreachable track assignment path in io::Writer — class Writer, io::Writer::fillConnFigs, io::Writer::getDesign, io::Writer::updateDb
- `1061219167` grt: lazily index pin access points in GridGraph::hasRelief for high-fanout nets — GridGraph::hasRelief
- `9085b8282e` grt: assert verify_demand output in CugrImplicitMazeRouteAndCommitDeltaPreserveDemand — TEST_F
- `9a7306ac27` syn: fix Coverity defects — DebugScopedTimer::DebugScopedTimer, Mapping::integrate, Mapping::prepareMatches, class DebugScopedTimer : public Timer, class Mapping, mapCombinationals, sop_union, struct CellMatch
- `a344c7b41a` syn: move values instead of copying and drop dead checks — BackendGraphBuilder::Unop, BackendGraphBuilder::add_input, BackendGraphBuilder::instantiate_blackbox, Const::udiv, Const::umod, Resynthesis::evaluateCut, Resynthesis::resynthesizePin, Search::recurse, Search::tryBoundChoice, TEST, TritModel::value, foldSequentials …
- `34796de7b0` drc: move the full-design check and report out of TritonRoute — TritonRoute::fixMaxSpacing, TritonRoute::getWorkerResultsSize
- `fa7d8ee4b8` drc: fix clang-tidy findings in DRCCheck.cpp — getDRCMarkers, reportDRC
- `f610643d9d` drt: drop redundant Node edge bits and rename guideDiffersFromDefault — FlexGridGraph::getNodeEdgeCost, class FlexGridGraph
- `dafd25f6da` dpl: name band lower bound and cell top DBU variables in syncAllCellsToDplGrid — NegotiationLegalizer::syncAllCellsToDplGrid
- `c27e21961a` syn: don't evaluate cell functions that read a non-input pin — INSTANTIATE_TEST_SUITE_P, Resynthesis::expandableDriver, buildIndex, class CmTest : public tst::Fixture,, class GateFusionTest : public tst::Fixture, regression_test, struct TargetIndex
- `757cf3b07b` Update openroad/sta to latest master
- `89a4ffc7b8` rsz: TestResizerUnplaced in an anonymous namespace — TEST_F, class TestResizerUnplaced : public TestResizer
- `f0f13a9a73` dpl: drop DiamondSearch, master's row-frontier search replaces it
- `6fa7141c25` rsz: repair load slew for the worst scene and clean up annotations on error — RepairDesign::init, RepairDesign::repairDesign, RepairDesign::repairNet, RepairDesign::repairNetJunc, RepairDesign::repairNetLoad, RepairDesign::repairNetWire, Resizer::bufferOutput, Resizer::driveResistance, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `53990851ed` gpl: clang-format Kokkos changes — MBFF::Run
- `d6ac9164ce` Don't tear down other clang-tidy runs if one fails. — class ClangTidyRunner
- `27ecdec558` grt: remove unused function — Rudy::processIntersectionSignalNet, class Rudy
- `93770530fb` rsz: use a designated initializer for WorstLoadSlew — RepairDesign::repairDesign
- `2e91ec4ed0` syn: drop the handling of cell functions that read a supply pin — INSTANTIATE_TEST_SUITE_P, Resynthesis::expandableDriver, buildIndex, class CmTest : public tst::Fixture,, regression_test, struct TargetIndex
- `f811ae9601` drc: remove process names from FlexGC comments — FlexGCWorker::Impl::checkLef58CutSpacing_spc_adjCut, FlexGCWorker::Impl::checkLef58CutSpacing_spc_hasTwoCuts_helper, FlexGCWorker::Impl::main
- `9e32700c9e` dpl: fix multi-row height and power compatibility on hybrid rows — Architecture::powerCompatible, Grid::gridHeight, TEST_F
- `a141ac438e` rsz: address PR #12789 review feedback (arc matching, output limits, repairVertex, multi-mode test) — SetupCritVtSwapPolicy::bestCaptureVtCell, SetupCritVtSwapPolicy::captureSetupGain, SetupCritVtSwapPolicy::swapVTCritCells, SetupParallelEvalPolicy::collectCaptureCellTargets, SetupParallelEvalPolicy::makeBatchCandidates, SetupParallelEvalPolicy::onChunksEvaluated, TEST_F, Target::vertex, class BatchSelector, class BottleneckAnalysis, class SetupParallelEvalPolicy : public ParallelEvalPolicy, struct BatchCandidate …
- `a2ac1de381` bazel: define _init() in profile builds so VTune can run
- `e4d954a8a0` gpl: remove dead code, stale after routability modification and never read variables — NesterovBase::appendParallelVectors, NesterovBase::checkDivergence, NesterovBase::initDensity1, NesterovBase::initFillerGCells, NesterovBase::redistributeFillerCells, NesterovBase::revertToSnapshot, NesterovBase::saveSnapshot, NesterovBase::swapAndPopParallelVectors, NesterovBase::updateDensityCenterPrevSLP, NesterovBase::updateGCellState, NesterovBase::updateInitialPrevSLPCoordi, NesterovBase::writeGCellVectorsToCSV …
- `f440d65d2d` dpl: address PR review findings and clang-tidy warnings — Architecture::powerCompatible, Grid::isMultiHeight, TEST_F, class HybridMultiRowTest : public tst::Nangate45Fixture
- `1bd3ce6603` dpl: row-major fixed-cell painting, region check skipped without regions — Grid::setFixedGridCells, Grid::visitCellPixels, LegalSiteFinder::checkRegionOverlap
- `96cc6ed8fd` test: drop placement padding before post-DRT antenna repair
- `53206d2e3d` pdn: skip Shape::cut when gap meets max(S1, S2) spacing — Shape::cut, TEST_F
- `00d9c99e0f` pdn: let vio_rect enforce max(S1, S2) spacing on same-net kPadObs — Shape::cut, TEST_F
- `ec7ace1dfe` gpl: update gcd-gpu-off golden for GPL-0339 raised in initial place
- `902a33bd46` grt: flatten CUGR GridGraph edges and cache logistic costs — GridGraph::GridGraph, GridGraph::collectTreeEdges, GridGraph::commit, GridGraph::computeCongestionInformation, GridGraph::congestionCost, GridGraph::getWireCost, GridGraph::getWireDelayCost, GridGraph::reliefScore, GridGraph::removeTreeUsageWithDelta, GridGraph::snapshotDemand, GridGraph::write, TEST_F …
- `5ad409cb9b` drt: remove redundant GC worker reset in reloadedMain — FlexDRWorker::reloadedMain
- `83a400bcb0` grt: refcount GRouteDbCbk ownership to prevent 3D edge underflow — GlobalRouter::connectRouting, GlobalRouter::discardCongestionOnlyState, GlobalRouter::endIncremental, GlobalRouter::getNetsToRoute, GlobalRouter::haveDetailedRoutes, GlobalRouter::loadRoutingFromDBGuides, GlobalRouter::mergeNetsRouting, GlobalRouter::removeNet, GlobalRouter::startIncremental, IncrementalGRoute::updateRoutes, TEST_P, class GlobalRouter …
- `5d6d116ea2` grt: index routed nets by coarse tile for CUGR overflow relief — CUGR::clear, CUGR::findNetsOnCongestedEdges, CUGR::mazeRoute, CUGR::mergeNet, CUGR::patternRoute, CUGR::patternRouteCritical, CUGR::patternRouteWithDetours, CUGR::restoreNetRoute, CUGR::sumAddedOverflow, GridGraph::sumOverflow, TEST_F, class CUGR …
- `5be0b342d5` rsz: read input port drive from the repair scene's SDC — Resizer::driveResistance
- `fc763d846d` grt: add 3D maze net envelope, guard rollback, and spatial DAG — FastRouteCore::applyUsageUpdate, FastRouteCore::getMazeRouteCost3D, FastRouteCore::mazeRouteNet3D, Maze3DScratch::resetRegion, TEST_F, class FastRouteCore, class Maze3DTestPeer, class MinHeap3D, struct Maze3DScratch, struct PendingGraphUpdate
- `b4701f8b7d` grt: define CUGR::ReliefIndex before use and verify relief checks execute — CUGR::findNetsOnCongestedEdges, CUGR::sumAddedOverflow, TEST_F, rerootAt
- `21f447e973` drt: drop a redundant isValid check in getCostsImpl — FlexGridGraph::getCostsImpl
- `9fd8ceec04` est: replace wire RC layers in set_wire_rc — EstimateParasitics::addSignalLayer, TEST_F, add_signal_layer_cmd, class EstimateParasitics : public sta::dbStaState, public Pa, proc set_wire_rc, proc wire_rc_tech, regression_test
- `8aeb6d442a` grt: log CPU time in GRT-0303 global routing runtime message — GlobalRouter::globalRoute, TEST_F
- `f6fa5209d8` drt: check the NDR die border on steps that cross pass-through nodes — FlexGridGraph::isExpandable
- `a0c9516789` drt: store every grid line under DEBUG_DRT_UNDERFLOW — FlexGridGraph::initNodes, class FlexGridGraph
- `f381d5bc66` grt: fix region adjustment edge formula, direction, and clamping — GlobalRouter::computeRegionAdjustments, TEST_F
- `37e683b995` Fix typo. — class ClangTidyRunner
- `cdd949203c` pdn: don't cut shapes exactly one spacing from pad obstructions — Shape::cut, TEST_F
- `60fc87c1ab` pdn: clarify kPadObs spacing check covers gaps up to both spacings — Shape::cut, TEST_F
- `2ba339cc24` ppl: enforce max(WIDTH, MINWIDTH) when sizing and checking IO pins — IOPlacer::computePinSize, IOPlacer::computeShapeSpacing, IOPlacer::getIntervalFromPin, IOPlacer::initCore, IOPlacer::placePin, TEST_F, namespace ppl
- `d9ac99118d` ppl: enforce LEF58_AREA rules when sizing and validating IO pins — IOPlacer::computePinSize, IOPlacer::placePin, IOPlacer::updatePinArea, TEST_F, effectiveLayerMinWidth
- `638355ab3a` ppl: handle pin length extension and 64-bit area in LEF58_AREA checks — IOPlacer::computePinSize, Netlist::reset, TEST_F, class IOPin, computeRequiredPinLength, minLengthForAreaRule
- `d55f15b060` bazel: pin scip 9.2.3.bcr.1 for downstream consumers — bazel_dep
- `1560246d4d` python: import odb.i and Logger-py.i by their include paths — get_db_block
- `a994369b2d` grt: skip redundant criticality refreshes during incremental CUGR — CUGR::init, CUGR::mazeRoute, CUGR::patternRouteCritical, CUGR::patternRouteWithDetours, CUGR::relieveIncrementalOverflow, CUGR::updateAllNetSlacks, CUGR::updateCriticality, TEST_F, class CUGR
- `b634d15e0f` rsz: level-bucket and parallelize orderedLoadPinVertices sorting — Resizer::reportPlacementDensity, TEST_F
- `a0d6e812e2` grt: address review feedback on CUGR congested net scan — CUGR::updateCongestedNets, GridGraph::hasRelief
- `7c4028e8a4` pdn: repair the vias of channel repair straps — RepairChannelStraps::repairGridChannels
- `1fef4b0cdf` gpl: clang tidy
- `8580adde36` Fix some missing includes.
- `d382abaf19` gpl: pull SLP sum-grads from GPU before snapshot revert — NesterovBase::revertToSnapshot
- `2dbf96fdc0` pdn: keep obstructions in step with shapes replaced by via repair — Grid::repairVias, skipRowCell
- `8460b80aca` build(deps): bump the actions group with 2 updates (#12821)
- `ceb37ddd78` est: defer ideal clock updates in guard and bound term count walk — EstimateParasitics::ensureWireParasitic, EstimateParasitics::eraseParasitics, EstimateParasitics::estimateGlobalRouteParasitics, EstimateParasitics::estimateWireParasitics, EstimateParasitics::isPad, EstimateParasitics::isSkipPin, EstimateParasitics::updateParasitics, EstimateParasitics::updatePlacementParasitics, IncrementalParasiticsGuard::IncrementalParasiticsGuard, IncrementalParasiticsGuard::update, TEST_F, class EstimateParasitics : public sta::dbStaState, public Pa
- `7c936285ed` grt: lazily cache CUGR edge logistics across RRR cost multiplier changes — GridGraph::commit, GridGraph::congestionCost, GridGraph::getWireCost, GridGraph::refreshAllEdgeLogistics, GridGraph::restoreDemand, TEST_F, class GridGraph, struct GraphEdge
- `bad886de51` grt: release incremental callback and depth when endIncremental throws — GlobalRouter::haveDetailedRoutes, GlobalRouter::startIncremental, TEST_P
- `a6f7e27b7f` grt: document and assert serial-only RRR logistic cache calls — GridGraph::rrrEdgeLogistic, class GridGraph
- `af5d2683d2` build(deps-dev): bump the npm group across 1 directory with 3 updates (#12759) — py_test, renderMergedTile
- `6d9e550bd2` grt: cache CUGR default wire-cost view lazily per cost multiplier — CUGR::mazeRoute, GridGraph::commit, GridGraph::extractWireCostView, GridGraph::restoreDemand, TEST, class GridGraph, namespace grt
- `bcc746dabf` pdn: drop a redundant lambda parameter list — replaceShapes
- `6b0ffa236d` build(deps): bump the python group across 1 directory with 14 updates (#12822)
- `e7191a8bcb` rsz: cache path-group worst paths and parallelize critical-path scan — PathGroupFilter::findWorstSlackPath, PathGroupFilter::groupEndpointSlacks, RepairTargetCollector::collectCaptureCellTargets, RepairTargetCollector::collectCritPathDriverPinTargets, RepairTargetCollector::collectViolatingEndpoints, RepairTargetCollector::endpointPathSlack, RepairTargetCollector::findWorstSlackPath, SetupParallelEvalPolicy::iterate, SetupParallelEvalPolicy::printTrackerBatchSummary, TEST_F, class PathGroupFilter, class RepairTargetCollector …
- `16ae510119` rsz: gate path-group worst-path cache behind opt-in collector flag — RepairTargetCollector::cachedWorstSlackPath, RepairTargetCollector::clearGroupWorstPaths, RepairTargetCollector::refreshGroupSlacks, SetupParallelEvalPolicy::printTrackerBatchSummary, SetupParallelEvalPolicy::start, TEST_F, class RepairTargetCollector
- `0982e238ed` web: fix clang-tidy findings in the image tests — TEST_F
- `1243d0373a` web: fix clang-tidy findings in the server tests — TEST, class ListenerFixture : public ::testing::Test
- `ad60af658f` rsz: fix clang-tidy warnings in TestRepairTargetCollector — TEST_F
- `97df67fb29` Separate Man pages guide from Utilities README (#12873) — tee
- `73f67791ab` bazel: put the repository root on SWIG's include path — _python_wrap_cc_impl, _tcl_wrap_cc_impl, get_db_block, python_wrap_cc, tcl_wrap_cc
- `74761e3b25` rsz: speed up PathGroupFilter queries with parallel scans — PathGroupFilter::findWorstSlackPath, PathGroupFilter::groupSlack, RepairTargetCollector::collectCaptureCellTargets, RepairTargetCollector::collectCritPathDriverPinTargets, RepairTargetCollector::collectViolatingEndpoints, RepairTargetCollector::endpointPathSlack, RepairTargetCollector::refreshGroupSlacks, RepairTargetCollector::totalNegativeSlack, RepairTargetCollector::worstSlack, SetupParallelEvalPolicy::findBatchCulprits, SetupParallelEvalPolicy::measureQor, TEST_F …
- `c115fe5928` grt: add admissible 3D A* heuristic to mazeRouteMSMDOrder3D — FastRouteCore::buildMaze3DDag, FastRouteCore::computeMaze3DViaCosts, FastRouteCore::mazeRouteNet3D, FastRouteCore::updateRouteType23D, Maze3DScratch::resetRegion, TEST_F, class FastRouteCore, class Maze3DTest : public tst::Fixture, class MinHeap3D, struct Maze3DDag, struct Maze3DScratch
- `bf9a9b1d09` grt, ram, rsz, test: update goldens for 3D A* tie-breaking — From
- `0e6c707b56` rsz: counting-sort orderedLoadPinVertices by level — Resizer::orderedLoadPinVertices, Resizer::reportPlacementDensity, TEST_F
- `d9a314b276` ppl: fix RECTWIDTH precedence, grid-aligned width, and min-width check — IOPlacer::computePinSize, IOPlacer::placePin, IOPlacer::updatePinArea, TEST_F, areaRuleAppliesToRect, computeRequiredPinLength, effectiveLayerMinWidth, effectiveRequiredArea
- `d1d600df6b` rsz: update -path_group README and test comment for VisitPathEnds scan — TEST_F
- `6e11f2885f` drt: don't require an access point on every port of a pin — FlexPA::addToInstsSet, FlexPA::extractAccessPatternFromNodes, FlexPA::genPatterns, FlexPA::genPatternsCommit, FlexPA::genPatternsGC, FlexPA::genPatternsHelper, FlexPA::genPatternsInit, FlexPA::genPatternsPerform, FlexPA::genPatternsPrintDebug, FlexPA::genPatternsReset, FlexPA::getEdgeCost, FlexPA::prepPatternInst …
- `5fc74b1fe5` drt: don't route from one port of a pin to another — FlexDRWorker::initNet_term_helper, FlexDRWorker::routeNet, FlexDRWorker::routeNet_postAstarUpdate, FlexDRWorker::routeNet_setSrc, GuidePathFinder::GuidePathFinder, GuidePathFinder::constructAdjList, GuidePathFinder::getInitSearchQueue, class FlexDRWorker, class GuidePathFinder, class drAccessPattern : public drBlockObject, drAccessPattern::serialize, getPinName
- `5575898d69` drt: fix review findings on weak port routing — FlexDRWorker::routeNet_postAstarUpdate, GuidePathFinder::commitPathToGuides, GuidePathFinder::connectDisconnectedComponents, GuidePathFinder::constructAdjList, GuidePathFinder::traverseGraph, class GuidePathFinder
- `fc736611cb` Retire unused GitHub Actions workflows and guard private scans (#12887)
- `0863838447` Use latest openmp, that already declares itself to be kept. — single_version_override
- `f63ea67cd0` Include header for rsz::OptimizationPolicy
- `a8052b4851` Fix some more missing includes
- `51c464ba7c` Address review comment.
- `3fad6e5bec` Honor --top 0 in the Bazel cache summary — exports_files, summarize_log
- `26e9348716` drt: let guides pass through one port of a multi-port pin — GuidePathFinder::GuidePathFinder, GuidePathFinder::constructAdjList, class GuidePathFinder, getPinName
- `93c3881d8b` Use standard type for object ID — RamGen::splitPeriphery, verilogPorts
- `eadcce785e` odb: read mod iterms into the mod inst of their own block — TEST_F
- `b0947aa003` odb: refuse to swap a mod inst with a module it overlaps — dbModInst::removeUnusedPortsAndPins, dbModInst::swapMaster
- `a9da60b14e` fix drt io_unittest dependencies.
- `1f6fe95f4d` odb: test the overlapping-module refusal in C++ — TEST_F
- `7e8224392b` drt: place a pin at both ends of a same-port guide edge — GuidePathFinder::constructAdjList, GuidePathFinder::getPinToGCellList, class GuidePathFinder
- `1deed51d54` odb: make the overlapping-module refusals errors — TEST_F, dbModInst::swapMaster, hierarchy
- `ac856da167` drt: add trailing commas to designated initializers — GuidePathFinder::addStrongPortEdges, GuidePathFinder::constructAdjList

### gpl (27)
- `7c6a743c28` build: enable Kokkos by default in Bazel
- `3c5d1ec293` gpl: share Kokkos initialization between host and GPU backends — add_library, gpuEnabled, namespace gpl, target_include_directories
- `06e8ff3596` gpl: replace native OpenMP loops with Kokkos parallel_for — BinGrid::initBins, BinGrid::updateBinsGCellDensityArea, BinGrid::updateBinsNonPlaceArea, MBFF::KMeansDecomp, MBFF::Run, MBFF::RunClustering, NesterovBase::checkConvergence, NesterovBase::fillFillerDensityGradients, NesterovBase::getPhiCoef, NesterovBase::getTargetDensity, NesterovBase::initDensity1, NesterovBase::nesterovUpdateCoordinates …
- `a284b89137` gpl: fix Clang CUDA compilation and Boost container layouts — NesterovBaseCommon::dbToNb, makeNetlist
- `53cf6b287f` build: upgrade Kokkos to 5.2.2 — struct GpuFftBackend::Impl, struct KokkosDeviceState, struct KokkosRegionDensityField
- `be48b2b233` gpl: remove unnecessary scopes around Kokkos loops — BinGrid::initBins, BinGrid::updateBinsGCellDensityArea, BinGrid::updateBinsNonPlaceArea, MBFF::KMeansDecomp, MBFF::RunClustering, NesterovBase::checkConvergence, NesterovBase::fillFillerDensityGradients, NesterovBase::getTargetDensity, NesterovBase::initDensity1, NesterovBase::nesterovUpdateCoordinates, NesterovBase::pullCoordsFromDevice, NesterovBase::setTargetDensity …
- `6cbd65f9c9` gpl: Reuse Kokkos execution space — BinGrid::initBins, BinGrid::scatterDensityAreaInPlace, BinGrid::updateBinsGCellDensityArea, BinGrid::updateBinsNonPlaceArea, GpuHpwlBackend::mirrorNetBoxesToHost, MBFF::KMeansDecomp, MBFF::MBFF, MBFF::RunClustering, NesterovBase::NesterovBase, NesterovBase::checkConvergence, NesterovBase::estimateTargetDensity, NesterovBase::fillFillerDensityGradients …
- `6a033370b3` gpl: Set number of threads for Kokkos Threads backend — ensureKokkosInitialized
- `19bc646cc7` gpl: Fix different results with threads>1 in gpl::updateBinDensity — BinGrid::updateBinsGCellDensityArea
- `6728dad497` gpl: Fix cuda build of gpl_impl
- `a03eb67b26` gpl: Update IoPinBase::computeNext() to use Kokkos instead of OpenMP — IoPinBase::refreshGPins
- `fc13259b82` gpl: clang-format kokkosRuntime.cpp — ensureKokkosInitialized
- `8e7437bfb8` gpl: clang-format kokkosRuntime.h — hostExecutionSpace
- `ba538960cb` gpl: clang-format gpuHpwlBackend.h
- `723d2d6fa3` gpl: clang-format kokkos changes — BinGrid::updateBinsGCellDensityArea, IoPinBase::computeNext, MBFF::MBFF, NesterovBase::estimateTargetDensity, NesterovBase::nesterovUpdateCoordinates, NesterovBase::updateGradients, NesterovBase::updateInitialPrevSLPCoordi, NesterovBaseCommon::NesterovBaseCommon, class NesterovBaseCommon
- `a3e72175ad` gpl: clamp Kokkos num_threads at max thread counts for OpenMP and Threads — ensureKokkosInitialized
- `9619f3e292` gpl: Remove warning disablement for GPU build in ensureKokkosInitialized — ensureKokkosInitialized
- `62167925f9` gpl: use flat-buffer density scatter only with a device context — BinGrid::scatterDensityAreaInPlace, BinGrid::updateBinsGCellDensityArea, NesterovBase::estimateTargetDensity, NesterovBase::updateGCellCenterLocation, NesterovBase::updateGCellDensityCenterLocation, class BinGrid
- `ae92f7d1be` gpl: reuse per-bin overflow buffers across density updates — BinGrid::updateBinsGCellDensityArea, class BinGrid
- `79c8a2cb7a` gpl: Add tests for threads and serial Kokkos configs — load, test_suite
- `ff89b1a8f6` gpl: Build Kokkos from BCR
- `9e57878f7c` gpl: compile host-only Kokkos TUs with --cuda-host-only
- `d6f104e17c` gpl: report a missing CUDA device through utl::Logger — MBFF::MBFF, NesterovBaseCommon::NesterovBaseCommon, ensureKokkosInitialized, filegroup
- `4f28bbb23b` docs: document Kokkos host backends and update GPU build section — namespace
- `a6b2d18964` gpl: rework gpl routability mode — GNet::print, GNet::setTimingWeight, GraphicsImpl::addTimingDrivenIter, NesterovBase::checkConvergence, NesterovBase::cutFillerCells, NesterovBase::destroyFillerGCell, NesterovBase::rebuildNbDeviceCtx, NesterovBase::saveSnapshot, NesterovBase::updateNextIter, NesterovBaseCommon::createCbkGCell, NesterovBaseCommon::destroyCbkGCell, NesterovBaseCommon::updateDbGCells …
- `c04f791fda` gpl: add global_placement -custom_net_weights — GNet::setCustomWeight, PlaceOptions::validate, Replace::initIoPinPlace, Replace::initNesterovPlace, RouteBase::applyNetWeights, class GNet, class Replace, getOptions, proc global_placement, struct PlaceOptions
- `577de02352` gpl: keep custom weight code — GNet::print, GNet::setTimingWeight, class GNet

### ram (16)
- `7fe58e5b73` ram: and2 only hierarchical decoder implementation using predecoding — RamGen::RamGen, RamGen::generate, RamGen::generateTapColumn, class RamGen
- `745c88ba28` ram: added cell selection for and3 and and4 cells — RamGen::findMasters, RamGen::generate, RamGen::makeDecoderColumn, class RamGen
- `fa19e5609f` ram: added and3 and and4 to decoder building — RamGen::makeAnd
- `7f656978d0` ram: make max AND inputs an optional parameter — RamGen::RamGen, RamGen::findMasters, RamGen::generate, class RamGen, generate_ram_netlist_cmd, proc generate_ram, proc generate_ram_netlist
- `1af16ad536` ram: updated README
- `74e1f013c1` ram: adjusted precode and gate names to resolve net name conflict — RamGen::buildDecoder
- `3ec29700e7` ram: last AND layer is strictly AND2 — RamGen::buildDecoder, class RamGen, proc generate_ram_netlist
- `fd7ee9b782` ram: added if condition to prevent zero division — RamGen::makeDecoderColumn
- `3f5d8b6adb` Revert "ram: added if condition to prevent zero division" — RamGen::makeDecoderColumn
- `ba23fee9ed` ram: hard-coded widest AND in predecode stages — RamGen::findMasters, RamGen::generate, class RamGen, generate_ram_netlist_cmd, proc generate_ram, proc generate_ram_netlist
- `12d7eed6c6` ram: updating golden test cases
- `5d2b13a663` ram: updated def files to match bazel CI
- `e8fb0bbb0b` ram: updated README after merge
- `08d8381f58` ram: updated mux defok files due to upstream routing changes
- `61145c8454` ram: updated latch ok files for upstream changes
- `cb41617917` ram: updated compulsory tests in BUILD file — filegroup

### drt (6)
- `e666c8225c` drt: preserve variable wire end extensions — io::Writer::updateDbConn
- `d2adf69a48` drt: assert exported wires exist before decoding — TEST_F
- `acfc1f0c03` drt: stop a stubborn-tiles worker whose markers run away — FlexDR::stubbornTilesFlow, FlexDRWorker::identifyCongestionLevel, FlexDRWorker::route_queue_main, FlexDRWorker::serialize, class FlexDRWorker, regression_test
- `865578a9ac` drt: count routed nets outside the marker-growth condition — FlexDRWorker::route_queue_main
- `b8c3de61be` drt: give wire writer tests a dedicated IO suite
- `a73a168253` drt: gate the marker-growth check on the per-net check counts — FlexDRWorker::identifyCongestionLevel, FlexDRWorker::route_queue_main, FlexDRWorker::serialize, class FlexDRWorker, regression_test

### par (3)
- `ce45898642` par: account for cut delay in timing-aware refinement — GoldenEvaluator::CalculatePathCost, GoldenEvaluator::GetBlockBalance, GoldenEvaluator::GetPathTimingScore, Refiner::CalculatePathCost, Refiner::CalculateVertexGain, Refiner::FindNeighbors, class GoldenEvaluator, filegroup, gcd, gcd_partition0, gcd_partition1, r_t
- `57faa8760f` par: avoid pow for unit timing exponent — GoldenEvaluator::GetPathTimingScore
- `fe057291b0` par: enable per-cut timing costs only for explicit delay — GoldenEvaluator::GetPathTimingScore, GoldenEvaluator::GoldenEvaluator, PartitionMgr::evaluatePartDesignSolution, PartitionMgr::tritonPartDesign, Refiner::CalculateVertexGain, TEST_F, TritonPart::EvaluateHypergraphSolution, TritonPart::EvaluatePartDesignSolution, TritonPart::MultiLevelPartition, TritonPart::SetTimingParams, class CutDelayTest : public ::testing::Test, class GoldenEvaluator …

### grt (1)
- `a6b2d18964` gpl: rework gpl routability mode — class Rudy

### gui (1)
- `2d1ba272a8` web: DRC markers in saved images — DRCRenderer::drawObjects, gui_pause

### odb (1)
- `324e2892f3` odb: hold the lexer's comment character in an int — TEST_F, defrData::defyylex, yylex

### web (1)
- `2d1ba272a8` web: DRC markers in saved images — DbMarkerDescriptor::visitAllObjects, Gui::clearTimingPath, ScriptView::frame, TEST_F, TileGenerator::rasterizeWebPainterOp, buildImageOverlays, class DbMarkerDescriptor : public BaseDbDescriptor<odb::dbMa, class ScriptView : public GuiBackend, patternCovers

## OpenSTA

- `d7da65f0a` sta: Lazy-allocate BfsIterator parallel visitors
- `e4ef8ab6e` search: incrementally invalidate leaf register clock-pin latency changes
- `f98b4718b` sta: Replace DmpError throw/catch control flow with error-status returns
- `6478c239c` sta: Allow scoping DispatchQueue worker count via Sta API
- `4c6aebbfd` parasitics: use hierarchy-aware check when grounding SPEF coupling caps
- `8d47b8bb6` sta: Clamp zero thread_count_ and skip no-op setDispatchThreadCount
- `4b0241e86` search: guard clock-latency incremental path across modes/overlays and fix unit test
- `d8046543d` search: handle output_delay ref_pin fallback and propagated-clock fanin requireds
- `7134d7b41` sta: Use lazy index and tombstones in Search::deleteVertexBefore
- `eba503fc5` sta: Use unordered_map for port delay pin maps and fast-path Sdc::deletePinBefore
- `991e57fd6` power: parallelize ActivitySim source updates and signal counting
- `efd1a35e6` dcalc: Address DmpCeff error-status review feedback
- `f7dbd176e` dcalc: Add end-to-end DMP fallback test and tidy newtonRaphson loop
- `486726348` search: lazily materialize PathEnum diversions with cached head arc delays
- `21191c3b3` search: cap pruneDiversionQueue reserve by div_queue_ size
- `cd7fd28ea` power: add portable SimBarrier::cpuRelax helper for MSVC/GCC/Clang/ARM64
- `c8087091c` search: add fork/ordering comments and buffered clock-tree Tcl regression
- `eba22a246` sta: Use adaptive per-level BFS fan-out with atomic chunk work-stealing
- `613c81808` search: add 1T vs 4T/8T determinism test for lazy BFS visitors
- `d8bfe96fb` power: verify ActivitySim 1T vs 4T/8T determinism in regression test
- `18fec3510` parasitics: cache connected nets per *D_NET and update ChangeLog
- `e02cfd523` network: deleting an instance drops its user property values
- `c2b1964d5` network: an instance's user property values are dropped once
- `e2fed177a` dcalc: Add fallback branch coverage for DmpPi, DmpZeroC2, and loadDelaySlew
- `0bfc35103` parasitics: check highestNetAbove in connectedToNet lookup
- `a0493d284` search: write_timing_model writes clock arcs in clock edge order
- `148ced0b9` sdc: write_sdc writes pointer-keyed constraints sorted by name
- `6322acbeb` agents: add review-pr skill for OpenSTA pull requests
- `72d64817c` ci: add OpenROAD Review AI code review workflow
- `eccbe7df6` sta: gate/swap index reset, delay lazy index until K erases, expand test
- `70c8eb66f` sta: drop .empty() guards and UAF check in Sdc, strengthen delete-pin test
- `0bbb94db1` search: guard tag growth and propagated->ideal stale requireds on clock latency
- `c705ce489` network: pins and nets drop their user property values when deleted
- `0739b3f2e` property: PropertyKey::object() is private to Properties
- `4f232300c` search: test that deletes drop nested and net user property values
- `4b84219c2` sta: encapsulate invalid vertex queue into InvalidVertexQueue
- `6f52376b9` perf(parasitics): cache SPEF name map instance and net lookups
- `6cf0a1497` perf(parasitics): parse SPEF nets on worker threads
- `702bbff7d` perf(parasitics): build SPEF parasitic networks on worker threads
- `aea1187d5` perf(parasitics): stream SPEF nets in batches
- `9f489cd4e` test(parasitics): compare threaded and single threaded read_spef
- `5b4faf81c` fix(parasitics): skip comments and strings when finding SPEF prefix
- `9e9605ba0` sta: replace full-queue lazy index with deferred erase watermarks
- `6f5944846` ci: pin OpenROAD Review to the v1 tag
- `b534057c0` Make SpefNamespace.hh a public header (#598)
- `412005c98` sta: add watermark boundary tests and std::erase_if fast path in InvalidVertexQueue
- `05e61da33` ci: switch OpenROAD Review to reusable workflow @v1
- `ad58fe67a` power: replace SimBarrier with std::barrier and cap ActivitySim workers
- `e0b06def6` power: parallelize ActivitySim eval tape via hazard-free batches
- `507f9b9dd` power: tighten partitionEvalTape comment
- `05ba4cd6d` fix(parasitics): find the end of the SPEF prefix with the lexer
- `12b670511` fix(parasitics): wait for SPEF tasks and rethrow worker exceptions
- `08c16e57e` refactor(parasitics): follow coding guidelines in SPEF prefix code
- `7ee4b3af3` sta: document port-delay pin map typedef change in ApiChanges.md
- `ea00fd3cd` search: test PathEnum reserve cap with huge group_path_count
- `6d243644f` search: address clock latency review findings (propagated fallback, overlay ref pins, tag_next cap)
- `71eb78fd0` search: address PathEnum lazy-diversion review feedback
- `c66f0c063` power: raise parallel eval threshold and add WAR test coverage

## Pull requests updated this week (100 of 318, most recent first)

- #12878 [open] drt: flatten marker history tracking and stride planar marker cost updates
- #12832 [open] drt: prune impossible up-edges and hoist planar spacing math in FlexDR maze cost updates
- #12844 [open] drt: use 4-ary indexed FlexWavefront heap with hoisted A* estimate and tail check
- #12728 [open] Keep escaped quotes in Tcl message reports
- #12774 [merged] drt: faster maze search and end-of-line checks
- #12893 [merged] Honor --top 0 in the Bazel cache summary
- #12905 [open] bazel: skip cyclic symlinks in @cuda_local include/nvvm trees
- #12898 [open] build(deps): bump the python group across 2 directories with 13 updates
- #12690 [open] dbSta: add FuzzTest property test for incremental timing
- #12732 [open] web: compile the viewer with tsc and type-check its JavaScript
- #12793 [open] utl, gpl, dbSta, rsz: unify Kokkos init, -threads setup, and ENABLE_GPU helper
- #12747 [open] Fail resource encoding when an input cannot be read
- #12548 [open] odb/drt: honor CUTCLASS in LEF58 minimum-cut rules
- #12904 [open] Fix some missing includes
- #12490 [open] gpl, dpl: place around the OVERLAP outline of rectilinear blocks
- #12903 [open] Make ODB id a type.
- #12866 [open] cts: walk clkInputNet for root node in LatencyBalancer::buildGraph
- #12865 [open] cts: guard null root port in LatencyBalancer::balanceLatencies
- #12708 [open] dft: Add scan_validate/scan_report entry points, validate types, and StaticPropagator
- #12794 [open] rsz: wire PrimalDualPolicy into Optimizer with strict TNS non-regression guard
- #12352 [closed] odb: replace_hier_module copies child module instances
- #12881 [open] est: invalidate STA delays in ensureWireParasitic
- #12853 [open] rsz: only mark forward-pass dirty drivers skipped by findDelays
- #12809 [open] clang-tidy crashes on a particular construct; avoid rule
- #12797 [merged] cts: match openSta_->cmdScene() in TechChar::createStaInstance
- #12599 [merged] est: fetch parasitics pointer after estimateWireParasitics in prima test
- #12890 [merged] Use standard type for object ID
- #12749 [open] grt: bundle 2D maze scratch buffers into local-region Maze2DScratch
- #12889 [merged] Use latest openmp, that already declares itself to be kept.
- #12876 [merged] Fix some more missing includes
- #12633 [open] est: error instead of segfault when estimate_parasitic_net runs before estimate_parasitics
- #11621 [open] pad: persist RDL bump routing assignments
- #12573 [open] grt,est: preserve detailed wires across post-route VT swaps
- #12412 [open] cts: add -delay_balanced, a clock tree built bottom up on modeled delay
- #11446 [open] Route secondary power 8770
- #12565 [open] Cts model buffering
- #12813 [open] syn: L-IR ObjAttributes expansion, NetNamePriority, and ModuleEditObs…
- #11900 [open] cts: add opt-in bottom-up buffer selection and electrical audit
- #12848 [open]  rmp: Fix null ABC lib in DelayOptimizationStrategy::Optimize() 
- #12053 [open] dpl: Add post-PA placement legalization command
- #11954 [open] grt: share callbacks across overlapping incremental routing scopes
- #12546 [open] odb: preserve 3-vertex polygons instead of dropping them
- #12551 [open] odb: expand via instances in dbITerm::getGeometries
- #12640 [open] drt: keep the first detailed_route's per-iteration metrics
- #11769 [open] odb: make chip bumps plain dbInsts with per-region bump lists
- #11898 [open] ram: buffer read outputs and share column-mux select drivers
- #12504 [open] web: keep browser requests off the db while a console command runs
- #12212 [open] drt: check routed enclosure changes around fixed cuts
- #12193 [open] drt: handle incremental PA errors and router-state resets
- #12569 [open] fin: add LP-based fill optimization and density checks
- #12096 [open] drt: recover sparse pin access with fitting vias
- #12127 [open] ord: Reduce memory leak
- #12777 [open] bazel: enable layering_check on the par unit tests
- #11522 [open] dbSta: check Liberty transition tables and input capacitance in check_ip
- #12343 [open] cts: report_cts should not reuse a previous output file
- #12400 [open] rsz: report at most the requested number of long wires
- #12748 [open] mpl: add check_macro_placement and share pre-clustering feasibility checks
- #10720 [open] upf: add supply-net commands, upf_version, and supply options (#5617)
- #11987 [open] drt: use the nearest tracks when a GCell span has none
- #11868 [open] drt: Add closed-loop adaptive search-and-repair policy
- #12806 [open] syn: expand unit tests for ConstPool, HierarchicalNames, and SourceLoc
- #12323 [open] drt: keep a pin's truncated end when merge_commit merges overlapping segments
- #11875 [open] rsz: size fanout repeaters to target slew and enforce max fanout in rebuffer
- #11311 [open] fix: add null pointer checks to prevent crashing with VIA layer geometries
- #12211 [open] drt: preserve cut classes on DEF-imported and generated vias
- #11919 [open] mpl: report a placement blockage in the annealer's location table
- #12221 [open] drt: reuse fixed geometry during pin-access pattern checks
- #12505 [open] web: keep newlines in the Tcl console input
- #12192 [open] odb: clear pin access references and notify clients on block clear
- #12437 [open] rsz: repair_tie_fanout option reporting
- #11717 [open] dpl: placement performance (continues #10849)
- #12395 [open] gpl: keep cluster_flops from mixing reset polarities
- #11994 [open] drt: route from iteration 0 when db markers exist but nets are unrouted
- #11608 [open] drt: pack the maze search state into one byte per node
- #12785 [open] drt: prune dominated DP transitions in FlexPA pattern generation
- #12882 [merged] drt: treat the PORTs of a LEF PIN as weakly connected
- #12891 [merged] Include header for rsz::OptimizationPolicy
- #12899 [merged] odb: refuse to swap a mod inst with a module it overlaps
- #12900 [open] pdn: ensure edge connecting macros checks for vias
- #12787 [open] rsz: add -pnr_aware to repair_timing after global routing
- #12854 [merged] grt: skip redundant criticality refreshes during incremental CUGR
- #12869 [merged] grt: cache CUGR default wire-cost view lazily per cost multiplier
- #12829 [open] pdn: Support multi-height site followpin rails
- #12895 [merged] odb: read mod iterms into the mod inst of their own block
- #12897 [open] odb: name copied nets relative to the copied module's root
- #12874 [closed] build(deps): bump the python group across 2 directories with 12 updates
- #12872 [open] build(deps-dev): bump jsdom from 31.0.1 to 31.2.0 in /openroad/web/test in the npm group across 1 directory
- #12896 [merged] fix drt io_unittest dependencies.
- #12674 [open] rsz: add HoldPolicy PARALLEL_EVAL phase with MinMax::min() estimation
- #12138 [merged] drt: stop a stubborn-tiles worker whose markers run away
- #12650 [merged] odb: keep row stacks of exactly min_row_height in narrow-region cut
- #12390 [merged] Flatten structure of dst: no src/ and include/ subdirectory anymore.
- #12106 [merged] drt: preserve variable wire end extensions
- #12892 [open] Add Bazel ok-files and ODB generated-file checks
- #12888 [open] web: hold a heat map's lock while a tile or a request uses it
- #12710 [open] web: draw renderers and heat maps in save_image -web by its options
- #12541 [merged] web: fix server threading and shutdown races
- #12550 [merged] web: harden image rendering, tile dumps and save_image
- #12720 [open] dpl: avoid moving cells onto abutting macros in nearestBlockEdge
- #12887 [merged] Retire unused GitHub Actions workflows and guard private scans

## Issues updated this week (53)

- #12906 [open] drt: check_drc ignores WITHIN when counting cuts for MINIMUMCUT
- #4034 [closed] Use gestures not only for zoom in, but also for fit and zoom out
- #12902 [open] GRT assigns different costs to wires and vias with equal resistance
- #12901 [open] ORFS drops -resistance_aware during power recovery, changing FastRoute guides before -end_incremental
- #12649 [open] pdn: macro edge connection grows a pin through another net's stacked-via landing (short), even when the pin is already connected
- #11513 [closed] WARNING DPL-0010 on fixed macros
- #11819 [open] mpl: MPL-0005 after the orientation step mirrors a macro whose pins cannot then be on the track grid
- #11992 [closed] drt: one stubborn-tiles worker variant (DRC cost c/2, marker cost 2c) runs 30–49 min, then its result is discarded
- #12894 [open] LEF reader doesn't handle LEF 5.8 SITE syntax correctly
- #12524 [open] Web GUI: confirmed bugs from a code audit (tracking)
- #11167 [open] [Security] Fix of vulnerabilities similar to issue #11065
- #12886 [open] par: Pairwise FM can move vertices from outside the selected block pair
- #12885 [open] RFC: OpenSTA as a Bazel module with carried patches instead of a submodule
- #7042 [closed] bazel: make use of filegroups and don't rely on symbolic links
- #11851 [open] grt: global_route -start_incremental open around a resizer command on global-routing parasitics delivers each netlist callback twice; buffer removal then underflows edge usage (GRT-0228/0229 usage=65535)
- #12631 [open] CTS: segfault in latency balancing when the clock tree reaches a combinational loop
- #12740 [open] cts: -useful_skew inserts a clock's delay buffers on another clock's tree when the clock is defined on a second output pin
- #12743 [open] cts: latency balancing crashes (SIGSEGV) when the clock root net has no driver and no port
- #12661 [closed] Clarify initialize_floorplan handling of multiple core margin values
- #12850 [open] par: repeated vertices in coarsened timing paths cause incorrect move gains
- #11653 [closed] grt: 26Q4 global route detours clock nets 3-4x when CTS NDRs are present (regression from 26Q2-911); GRT-0229 abort
- #12630 [closed] grt: leftover overflow makes each incremental reroute run all congestion iterations over the whole grid; hold repair 50x slower per buffer
- #12680 [open] mpl: rtl_macro_placer returns success with macros outside the core and overlapping each other
- #11654 [open] ppl: place_pin -force_to_die_boundary rescans PDN on every call (~165 ms/pin, regression from 26Q2-911)
- #8013 [open] Retire resize to target slew
- #5617 [open] Missing UPF commands and options
- #12593 [open] rcx: the SPEF reader does not unescape names, so it cannot read back a SPEF that rcx wrote (RCX-0052)
- #10951 [closed] [DPL-0701] NegotiationLegalizer did not fully converge on ispd15 mgc_superblue12
- #12753 [open] CI: apply pr-autofix to fork PRs automatically
- #12184 [closed] drt maze: modInterLayerCutSpacingCost writes past the grid for a cut just above the top routing layer
- #11488 [open] Convert ORFS save_images.tcl from the Qt GUI to the web viewer
- #12742 [open] cts: -useful_skew rounds small skew targets to whole delay buffers without checking timing, and setup gets worse on asap7
- #12739 [open] cts: -useful_skew applies the skew twice to registers under a generated clock
- #12741 [open] cts: -useful_skew aborts with ODB-0370 on a dont_touch register and rewires a -skip_nets net
- #12378 [open] RFC: `openroad -backing_file <filestem>`: paging space the job brings with it, no root needed
- #9392 [open] ram: feature tracker
- #10152 [closed] ram: Verify that the decoder is fully hierarchical
- #12179 [open] Using abc-0.70-yosyshq beneficial with better slack ?
- #12730 [open] syn: a write to a variable part select is dropped unless the index is 0
- #12405 [open] syn: map_combinationals maps a node that is constant over its cut to TIEHI regardless of its value
- #12269 [closed] LEF/DEF lexers hang on a file ending in a comment without a newline where char is unsigned (aarch64, RISC-V)
- #12226 [open] drt: LEF58_SPACING ENDOFLINE ... OPPOSITEWIDTH is parsed but never read by the check; is that intended?
- #11606 [closed] //:_openroadpy.so would need //src/cts:cts_impl, but it is not visible
- #12160 [closed] cleanup-opportunity: BUILD files never refer to mockturtle in third-partty/
- #11585 [closed] Mine Gemini errors and extract better instructions
- #11664 [open] bazel: bazel build data is huge and takes several hours to remove
- #11999 [open] sta: write_timing_model stops scaling at 8 threads; search tag locks contended
- #12095 [closed] odb: Bazel build fails on linux/aarch64 — char fc compared to EOF in def/lef lexers
- #12114 [open] cluster_flops: opposite clear polarities can share a class and be automatically selected
- #11480 [closed] `--cc_model` is ignored in v2 engine
- #12731 [open] syn: buses on Liberty macros are connected bit-reversed
- #11460 [open] stt: no test case exercises `makeSteinerTree`'s alpha branch or its FLUTE fallback
- #12727 [open] rsz: hold repair introduces a setup violation on a second load when global setup WNS stays unchanged

