# Upstream OpenROAD — weekly digest 2026-11-29

- Pinned: `f11b4276ba23` · master: `66a862c61e21` · 529 commits ahead (529 listed, 349 non-merge)
- OpenSTA submodule: `4e6ff5447` → `39f9dec68` (28 commits)
- Window for pull requests and issues: updated since 2026-11-22
- Coverage warning: 63c4cfb238: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 025ef1297e: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: f270037059: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: bb751a8e7a: 35 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: bcc575f2bd: 3 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: c5e96a5ec8: 3 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 375be118bf: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: fa557c5c22: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 7260f44dad: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 4f4d6bde86: 1 file(s) with no diff returned (too large); their functions and build lines are not read

## Behaviour changes (regression goldens updated)

| Module | Commit | Title | Goldens |
|---|---|---|---|
| ram | `83440a4f80` | ram: update golden .ok files to include timing and power report | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.ok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.ok +1 |
| ram | `63c4cfb238` | ram: update golden files and BUILD for all regression tests | make_7x7_2r1w_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.defok, make_8x8_latch_sky130.lefok, make_8x8_latch_sky130.ok, make_8x8_mux2_sky130.lefok +3 |
| ram | `025ef1297e` | ram: use sta units for timing and power log output, update latch tcl to specify cell | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.defok, make_8x8_latch_sky130.lefok, make_8x8_latch_sky130.ok +3 |
| ram | `7f6271e12e` | ram: move reportTimingPower() to public method and add a tcl wrapper to call it at the end of generate_ram after filler insertion and routing | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.ok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.ok +1 |
| ram | `c121752782` | ram: restrict timing report to functional real data endpoints like storage/latch D pins and primary Q outputs | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.ok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.ok +1 |
| ram | `07a3ee1dbb` | ram: change reportTimingAndPower to include all non clock pins for analysis, run parasitic estimation before analysis | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.ok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.ok +1 |
| ram | `06eb442f5b` | ram: restrict reportTimingAndPower to non-clock inputs to all outputs | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.ok, make_8x8_sky130.ok |
| rsz | `0f3effe3ac` | rsz: report BufferMove-inserted buffers as touched | clone_flat.ok, clone_flat_out.vok, repair_fanout7.ok, repair_fanout7_multi.ok, repair_fanout7_skip_pin_swap.ok, repair_fanout8.ok +3 |
| ram | `ade7484337` | ram: remove stray local test files and restore upstream test files | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_latch_sky130.lefok, make_8x8_latch_sky130.ok, make_8x8_mux2_sky130.lefok +4 |
| ram | `2bfbf560e8` | ram: use critical path delay obtained from timing analysis as clock period for power report | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_sky130.ok |
| rsz | `6d892a6bf2` | rsz: let buffer removal undo a driver's rebuffering once | clone_flat.ok, clone_flat_out.vok, repair_fanout7.ok, repair_fanout7_multi.ok, repair_fanout7_skip_pin_swap.ok, repair_fanout8.ok +3 |
| ram | `d71364383b` | ram: update golden files after merging upstream master | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_sky130.ok |
| rsz | `e547a055fb` | rsz: add report_placement_density | report_placement_density.ok, rsz_readme_msgs_check.ok |
| ram | `d812a15260` | ram: include clock gate enables as timing endpoints, report power at max frequency and energy efficiency | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_sky130.ok |
| odb | `1c0ea0a779` | odb: LEF parser stores LEF58_ENCLOSURETABLE instead of discarding it | write_lef_and_def.lefok |
| ram | `2fb642d40e` | ram: update golden files after merging upstream master | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_sky130.ok |
| rsz | `244672b33e` | rsz: Clear the VT equivalent cache when dont_use changes | repair_setup_vt_swap_unset_dont_use.ok |
| rsz | `c963c02682` | rsz: Let VT swap move dont_use VT cells to the usable VT | repair_setup_parallel_eval_vt_swap_dont_use.ok |
| rsz | `41708be613` | rsz: Cover LEGACY VT swap and stale VT data after dont_use changes | repair_setup_vt_swap_dont_use.ok, repair_setup_vt_swap_unset_dont_use.ok, repair_setup_vt_swap_unset_dont_use_no_pruning.ok |
| rsz | `29ca42b8f3` | test: Update repair_setup_vt_swap_unset_dont_use golden log after master merge | repair_setup_vt_swap_unset_dont_use.ok |
| grt | `c6ab4d87c7` | grt: connect pad pins at their core-facing edge | pad_pin_edge.ok, pad_pin_edge_cugr.ok |
| rsz | `fe8530b208` | rsz, dbSta: fix repair_clock_inverters crash on hierarchical netlists | repair_clk_inverters2_hier.ok |
| rsz | `c3996ab60f` | rsz: bin placement density by global routing gcells | report_placement_density.ok |
| rsz | `fbda896123` | rsz: Preserve hierarchical clock connections when cloning inverters | repair_clk_inverters1.ok, repair_clk_inverters2_hier.ok, repair_clk_inverters3_hier.ok, repair_clk_inverters4_hier.ok |
| rsz | `81dcde67ee` | test: Cover clock inverter repair across sibling modules | repair_clk_inverters5_hier.ok |
| rsz | `87c924ca0a` | rsz: Guard clock cloning and reuse insertion for output ports | repair_clk_inverters4_hier.ok, repair_clk_inverters6_hier.ok, repair_clk_inverters7.ok |
| rsz | `e17ea76401` | rsz: Guard clock inverter cloning and normalize clone names | repair_clk_inverters10_floating.ok, repair_clk_inverters8_hier.ok, repair_clk_inverters9_flat_link.ok |
| rsz | `b72407df4e` | rsz: Warn when clock inverter repair skips a protected load | repair_clk_inverters6_hier.ok |
| dpl | `c0e87a7cab` | dpl: negotiation, fixes for diamond recoveries, | cell_on_block2.ok, fragmented_row03.ok, report_failures.ok |
| rsz | `48b32218d8` | rsz: Warn about changed hierarchical clock polarity | repair_clk_inverters11_hier_sdc.ok, repair_clk_inverters2_hier.ok, repair_clk_inverters3_hier.ok, repair_clk_inverters4_hier.ok, repair_clk_inverters5_hier.ok |
| rsz | `af4cfbab2d` | statetable H/L rows, capture-register VT swap, clock load-slew limits | repair_design6.ok, repair_setup_path2.ok, repair_wire1.ok, repair_wire10.ok |
| odb | `74323c4e07` | odb: add warning to inform the user that LEF58_VOLTAGESPACING is not currently used | create_sboxes.ok, def_parser.ok, dont_touch.ok, dump_nets.ok, dump_via_rules.ok, dump_vias.ok +14 |
| rsz | `47b9f71712` | rsz: classify register outputs by arcs; capture VT sweep for PARALLEL_EVAL | repair_setup_dont_touch_sizeup.ok, repair_setup_invalid_phase.ok, repair_setup_parallel_eval.ok, repair_setup_parallel_eval_all_moves.ok, repair_setup_parallel_eval_default_sequence.ok, repair_setup_parallel_eval_effort.ok +9 |
| (top) | `1199aa6981` | rsz: Refresh goldens after the master merge | clone_flat.ok, clone_flat_out.vok, repair_fanout7.ok, repair_fanout7_multi.ok, repair_fanout7_skip_pin_swap.ok, repair_fanout8.ok +8 |
| (top) | `51fa4e7de7` | rsz: Preserve constrained clock inverter boundaries | repair_clk_inverters11_hier_sdc.ok, repair_clk_inverters12_hier_pin_sdc.ok, repair_clk_inverters2_hier.ok, repair_clk_inverters3_hier.ok, repair_clk_inverters4_hier.ok, repair_clk_inverters5_hier.ok |
| (top) | `68ce61af27` | rsz: Reuse buffer removal SDC guard for clock inverters | remove_buffers_sdc_instance.ok, repair_clk_inverters11_hier_sdc.ok, repair_clk_inverters12_inv_pin_sdc.ok |
| (top) | `c5b3db8067` | rsz: Leave cells without implant layers out of VT categories | report_buffers_gf180.ok, report_buffers_ihp.ok, report_buffers_nangate45.ok, report_buffers_sky130hd.ok, report_buffers_sky130hs.ok |
| (top) | `e1a83b42b7` | rsz: Block removal of every BufferMove-inserted buffer | clone_flat.ok, clone_flat_out.vok, repair_fanout7.ok, repair_fanout7_multi.ok, repair_fanout7_skip_pin_swap.ok, repair_fanout8.ok +10 |
| (top) | `e250833b3a` | ifp: align symmetric multi-height site rows by power rail phase | multi_height_power_offset.defok, multi_height_power_offset.ok, multi_height_power_offset_polygon.ok |
| (top) | `eb753f55e7` | dbSta: link_hier_module adds a module to a loaded hierarchical design | link_hier_module1.ok |
| (top) | `3e21775866` | rsz: repair_timing -path_group takes a group the SDC defines | repair_timing_path_group7.ok |
| (top) | `9c31645d54` | dbSta: link_hier_module's messages take ids nothing else uses | link_hier_module1.ok |
| (top) | `1df36bc6d5` | gpl, ppl: rename set/reset/report_place_config to *_placer_config | placer_config.ok |
| (top) | `1bc0c4bf1f` | grt: keep covered ports on their pin's position after guide reload | pad_pin_edge_odb_roundtrip.ok |
| (top) | `c184b0b12d` | odb: remove ODB-1222 voltage spacing warning | create_sboxes.ok, def_parser.ok, dont_touch.ok, dump_nets.ok, dump_via_rules.ok, dump_vias.ok +14 |
| (top) | `bb0ffac698` | dft, gpl: keep SDC constraints when scan_replace and cluster_flops replace flops | scan_replace_sdc_sky130.ok, mbff_sdc.ok |
| (top) | `573eee411d` | grt: test pads on every edge and CUGR guide restore | pad_pin_edge.ok, pad_pin_edge_cugr.ok, pad_pin_edge_odb_roundtrip.ok, pad_pin_edge_restore_cugr.guideok, pad_pin_edge_restore_cugr.ok |
| (top) | `4982f3432c` | rework InitialPlace solver to avoid singular matrix | convergence01.defok, convergence01.ok, region01.ok, simple01-rd.defok, simple01-rd.ok, simple01-td-net-percentage.defok +22 |
| (top) | `5d2a257fd5` | rsz: Refresh goldens after the second master merge | repair_setup_path1.ok, repair_setup_path11.ok, repair_setup_path16.ok, repair_setup_path19.ok |
| (top) | `82b4d65412` | rsz: CRIT_VT_SWAP under an SDC path group swaps only the group's paths | repair_timing_path_group7.ok |
| (top) | `3337edf0ea` | gpl: spread movable cells that start at the same location | region01.defok, region01.ok |
| (top) | `81919c20e6` | gpl: spread only stacked cells with identical pins | region01.defok, region01.ok |
| (top) | `f270037059` | gpl: write placed cells back at the center gpl placed them | cluster_place01.defok, cluster_place01.ok, convergence01.defok, convergence01.ok, diverge01.ok, error01.ok +29 |
| (top) | `2dfe9a69d2` | grt: error on -end_incremental without -start_incremental | incremental_end_without_start.ok |
| (top) | `f048711246` | dft: move disables on renamed ports in scan_replace | scan_replace_renamed_port_sky130.ok |
| (top) | `466cd81f6d` | rsz: report an unknown repair_timing -sequence move as an error | repair_timing_option_errors.ok |
| (top) | `bb751a8e7a` | grt: replace CUGR res-aware routing with a criticality-weighted delay cost | check_antennas_cugr.ok, clock_route_cugr.guideok, clock_route_cugr.ok, clock_route_cugr2.guideok, clock_route_cugr2.ok, critical_nets_percentage_cugr.guideok +81 |
| (top) | `fff3d439e3` | grt: make CUGR timing driven whenever timing is available | cugr_adjustment1.ok, cugr_adjustment2.ok, cugr_adjustment3.ok, cugr_via_demand_disabled.ok, gcd_cugr.ok, global_route_rerun_cugr.ok +18 |
| (top) | `bcc575f2bd` | grt: keep a track of headroom for CUGR's delay benefit | clock_route_cugr2.guideok, clock_route_cugr2.ok, critical_nets_percentage_cugr.guideok, critical_nets_percentage_cugr.ok, cugr_rrr_accept_stop.ok, incremental_repair_cugr.ok +22 |
| (top) | `7445bc6396` | rsz: add blocked area to PlacementDensityGrid | report_placement_density.ok |
| (top) | `a4362de3ae` | rsz: report an unknown -sequence move from parseMoveSequence() | repair_timing_sequence_error.ok |
| (top) | `406cc9a0cb` | rsz: let callers release the placement density grid | report_placement_density.ok |
| (top) | `d424bdf7f0` | rsz: warn that repair_timing -libraries is deprecated | repair_timing_deprecated_libraries.ok |
| (top) | `c5e96a5ec8` | grt: price CUGR's delay cost per edge that lacks headroom | critical_nets_percentage_cugr.guideok, critical_nets_percentage_cugr.ok, cugr_rrr_accept_stop.ok, incremental_repair_cugr.ok, pin_access2_cugr.guideok, pin_access2_cugr.ok +10 |
| (top) | `ac4314ccbd` | grt: keep a CUGR net's criticality when incremental routing rebuilds it | incremental_repair_cugr.ok |
| (top) | `ed8dd24148` | regolden regressions | aes_asap7_vdd.ok, gcd_all_vss-em.rptok, gcd_em_test_vdd-em.rptok |
| (top) | `a6c390dec1` | rsz: address PR review (preamble, dead code, comments, goldens) | repair_setup_capture_vt_parallel_eval.ok, repair_setup_crit_vt_capture.ok, repair_setup_dont_touch_sizeup.ok, repair_setup_parallel_eval.ok, repair_setup_parallel_eval_all_moves.ok, repair_setup_parallel_eval_default_sequence.ok +12 |
| (top) | `d55ef21b59` | grt: renumber CUGR's two new messages to avoid duplicate IDs | resistance_aware_cugr.ok |
| (top) | `1f8ce77b27` | grt: let a new net inherit CUGR criticality from the net it was split from | incremental_repair_cugr.ok |
| (top) | `fa557c5c22` | grt, est: fix CUGR delay-cost loads on detours and per-scene RC fallback | pin_access_fallback_cugr.guideok, pin_access_fallback_cugr.ok |
| (top) | `33d5918f87` | dpl: make the grid in legalCellPos when it has no pixels | insert_buffer_grt.ok |
| (top) | `14c129dbeb` | grt: gate CUGR timing on SDC clocks and use port drive and load | est_rc_cugr1.ok, global_route_above_max_layer_cugr.guideok, global_route_above_max_layer_cugr.ok, incremental_deleted_net.ok, incremental_repair_cugr.ok, remove_buffers1_cugr.ok +24 |
| (top) | `d2ab708bb0` | rsz: compute repairNetWire split length in double without subtraction | repair_clk_nets1.ok |
| (top) | `df182be9a8` | rsz: -path_group docs and RSZ-0227 name SDC group_path groups | repair_timing_path_group1.ok |
| (top) | `7260f44dad` | cgt: honor -dump_dir, deduplicate gate condition candidates, fix build timer | aes_nangate45.ok, aes_nangate45_gated.vok, countdown_asap7.ok, countdown_asap7_gated.vok, ibex_sky130hd.ok, ibex_sky130hd_gated.vok |
| (top) | `cdd6ba4b96` | cut: split long functions and hide file-local helpers | blif_reader_const.def.ok |
| (top) | `60a51a44db` | cut: report blif read errors instead of crashing or dropping drivers | blif_reader_no_tie.ok |

## Build configuration (compiler flags, toolchain)

- `f76bef9c40` Prefetch sv-elab changes via git — MODULE.bazel
- `4da253329f` bazel: share module Tcl documentation checks — bazel/man_tcl_checker.bzl
- `9d39544a3e` syn: Test building with sv-elab head — MODULE.bazel
- `13424951f7` Get new sv-elab via BCR — MODULE.bazel
- `f621bf987e` Re-lint bazelware — MODULE.bazel

## Commits by module (functions from the diff hunk headers)

### (top) (222)
- `86dfa64051` web: a script view for gui:: commands with no Qt window — regression_test
- `77a3aa995e` test: accept one antenna error on ibex_sky130hs
- `af4cfbab2d` statetable H/L rows, capture-register VT swap, clock load-slew limits
- `f76bef9c40` Prefetch sv-elab changes via git — bazel_dep
- `b14893bbff` Update MODULE.bazel.lock
- `33c418f4e9` web: move four script view messages off master's WEB-128..131 — ScriptView::check, ScriptView::frame, ScriptView::setDisplayControlColor, TEST_F
- `dabe7821aa` rsz: Skip buffer moves that report no inserted buffers — MoveCommitter::recordAcceptedResult
- `1199aa6981` rsz: Refresh goldens after the master merge — hi_fanout
- `ae0069bb72` gpl: rename VirtualNet to VirtualClockLeafNet — NesterovBaseCommon::getWireLengthGradientWA, NesterovBaseCommon::updateVirtualNetForceWA, NesterovBaseCommon::updateWireLengthForceWA_native, NesterovPlace::doNesterovPlace, NesterovPlace::runPowerDriven, NesterovPlace::runTimingDriven, PowerBase::inDbITermDestroy, PowerBase::updateClockLeafNets, TEST_F, class NesterovBaseCommon, waAxisGradients
- `203a84a9fe` gpl: document that clock leaf nets follow timing-driven iterations
- `efcb663f2f` rsz: fix clang-tidy findings on changed lines — RepairDesign::repairDriverSlew, SetupCritVtSwapPolicy::captureSetupGain, collectFaninSideLoads, expandStateRow, number
- `51fa4e7de7` rsz: Preserve constrained clock inverter boundaries — Resizer::cloneClkInverter, Resizer::findClkInverters, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `a501e0f0d1` rsz: Refresh VT library data after buffer filter changes — Resizer::delayEstimatorNames, Resizer::findBuffers, Resizer::getBufferList, Resizer::resetDontUse, Resizer::setDontUse, class Resizer : public sta::dbStaState, public sta::dbNetwor, getCommonLength
- `68ce61af27` rsz: Reuse buffer removal SDC guard for clock inverters — Resizer::canRemoveBuffer, Resizer::cloneClkInverter, Resizer::findClkInverters, Resizer::removeBufferKeepsOutputNet, bufferRemovalKeepsOutputNet, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `ceae4c3b68` drt: extract access point translation — FlexPA::genAllAccessPoints, FlexPA::revertAccessPoints
- `ecbdd4b9de` drt: score via enclosure on the access point layer — FlexPA::viaMaxExt, class FlexPA
- `783a3a262d` cts: connect every sink when two share a location — HTreeBuilder::computeBranchingPoints, HTreeBuilder::createClockSubNets, HTreeBuilder::initSinkRegion, HTreeBuilder::initTopLevelSinks, HTreeBuilder::legalizeOneBuffer, HTreeBuilder::plotHTree, HTreeBuilder::preSinkClustering, class HTreeBuilder : public TreeBuilder
- `0438fc3e11` cts: a location with no sink is an error, not an empty vector's front — HTreeBuilder::initSecondLevelSinks, HTreeBuilder::plotHTree
- `a4551a546f` rsz: Clarify SDC removal guard name — Resizer::canRemoveBuffer, Resizer::cloneClkInverter, Resizer::removeBufferKeepsOutputNet, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `4da253329f` bazel: share module Tcl documentation checks — exports_files, filegroup, py_library, py_test, test_command_counts_match
- `31b0e3dfab` Delete openroad/ant/test/ant_man_tcl_check.py
- `a4f0e03850` Delete openroad/cts/test/cts_man_tcl_check.py
- `ea6ff98fcc` Delete openroad/dft/test/dft_man_tcl_check.py
- `fc6b07285e` Delete openroad/dpl/test/dpl_man_tcl_check.py
- `be908f72e8` Delete openroad/drt/test/drt_man_tcl_check.py
- `2f9ab2d2e6` Delete openroad/fin/test/fin_man_tcl_check.py
- `0f6e498fac` Delete openroad/fsv/test/fsv_man_tcl_check.py
- `ca3b76e76f` Delete openroad/gpl/test/gpl_man_tcl_check.py
- `7776518764` Delete openroad/grt/test/grt_man_tcl_check.py
- `e2337e269f` Delete openroad/gui/test/gui_man_tcl_check.py
- `f2c55dd2a9` Delete openroad/ifp/test/ifp_man_tcl_check.py
- `2e9c892833` Delete openroad/mpl/test/mpl_man_tcl_check.py
- `bf475c3ed3` Delete openroad/odb/test/odb_man_tcl_check.py
- `6f9975f243` Delete openroad/pad/test/pad_man_tcl_check.py
- `601acc7f8c` Delete openroad/par/test/par_man_tcl_check.py
- `3f2fd4065e` Delete openroad/pdn/test/pdn_man_tcl_check.py
- `2d045a5144` Delete openroad/ppl/test/ppl_man_tcl_check.py
- `0364ac60ec` Delete openroad/psm/test/psm_man_tcl_check.py
- `b2eb9e2ffd` Delete openroad/rcx/test/rcx_man_tcl_check.py
- `47ae6906bb` Delete openroad/rmp/test/rmp_man_tcl_check.py
- `0407e169b9` Delete openroad/rsz/test/rsz_man_tcl_check.py
- `9635d7fa2b` Delete openroad/stt/test/stt_man_tcl_check.py
- `151a4da160` Delete openroad/tap/test/tap_man_tcl_check.py
- `feca57aae1` Delete openroad/upf/test/upf_man_tcl_check.py
- `26c7d1c50c` Delete openroad/utl/test/utl_man_tcl_check.py
- `add7db750f` Delete openroad/wmk/test/wmk_man_tcl_check.py
- `fea4e49812` mpl: update SA penalties tests — TEST_F
- `9ed1f18761` rsz: Reset VT library data on dont_use changes — Resizer::delayEstimatorNames, Resizer::findBuffers, Resizer::getBufferList, Resizer::resetDontUse, Resizer::setDontUse, class Resizer : public sta::dbStaState, public sta::dbNetwor, getCommonLength
- `c5b3db8067` rsz: Leave cells without implant layers out of VT categories — Resizer::cellVTType, Resizer::getBufferList, Resizer::getVTEquivCells, TEST_F
- `6bfacbfdfb` rsz: Add trailing commas to unclassified VTCategory initializers — Resizer::cellVTType
- `e1a83b42b7` rsz: Block removal of every BufferMove-inserted buffer — BufferCandidate::apply, MoveCommitter::hasBlockingBufferRemovalMove, MoveCommitter::init, MoveCommitter::recordAcceptedResult, TEST_F, class MoveCommitter, class TestMoveGenerator : public MoveGenerator, hi_fanout, struct Estimate
- `680d690963` cts: predict the leaf nets of clock gate sinks — TEST_F, TritonCTS::addBuilder, TritonCTS::boundingBox, TritonCTS::isClockGateSink, TritonCTS::predictSinkClusters, TritonCTS::splitClockGateToClusters, TritonCTS::splitClockGatesToClusters, class TritonCTS
- `79706e9587` gpl: weigh only the power of a clock gate sink's leaf net — PowerBase::updateClockLeafNets
- `acbc11da39` test: preserve PYTHONPATH in documentation checks — setUp
- `e250833b3a` ifp: align symmetric multi-height site rows by power rail phase — InitFloorplan::addUsedSites, InitFloorplan::makePolygonRowsScanline, InitFloorplan::makeUniformRows, InitFloorplan::makeUniformRowsPolygon, class InitFloorplan, filegroup, validateCoreSpacing
- `7c3433b8b5` grt: release a route's unmerged segments after merging them — GlobalRouter::mergeSegments
- `eb753f55e7` dbSta: link_hier_module adds a module to a loaded hierarchical design — OpenRoad::linkDesign, Verilog2db::processUnusedCells, class OpenRoad, class Verilog2db, dbLinkDesign, filegroup, link_design_db_cmd, proc link_design
- `3e21775866` rsz: repair_timing -path_group takes a group the SDC defines — PathGroupFilter::PathGroupFilter, PathGroupFilter::endpointInGroup, PathGroupFilter::groupEndpointSlacks, PathGroupFilter::worstGroupEnd, class PathGroupFilter, findPathGroupType, groupEndpointKind, groupStartpointKind, resolvePathGroupName, staPathGroupName
- `9c31645d54` dbSta: link_hier_module's messages take ids nothing else uses — OpenRoad::linkModule, Verilog2db::linkModule
- `e12446c4eb` rsz: include sta/StringUtil.hh for sta::StringSeq
- `3e00562b94` fix(web): size detached tables from their own font size — textColumnWidths
- `bfa31cc823` fix(web): use only a px inline font size for detached tables — textColumnWidths
- `1df36bc6d5` gpl, ppl: rename set/reset/report_place_config to *_placer_config — IOPlacer::getSettings, Replace::checkPlaceIosSupported, TEST_F, class PlaceIos : public tst::Fixture, class SlotGrid : public tst::Fixture, proc estimate_target_density, proc global_placement, proc place_config_block, proc place_pins, proc report_place_config, proc reset_place_config, proc set_place_config …
- `07789f7ac7` dpl: max cap for reporting failed instances — Opendp::detailedPlacement
- `68f409b6ff` ord: free the Verilog network's instance tree after link_design — OpenRoad::linkDesign
- `1bc0c4bf1f` grt: keep covered ports on their pin's position after guide reload — GlobalRouter::ensurePinsPositions, GlobalRouter::findPins, GlobalRouter::updateUncoveredPinsPositions, Net::destroyBTermPin, class Net
- `4e8f268645` grt: count tied edges when picking a pin's connection layer — Pin::determineEdge
- `c184b0b12d` odb: remove ODB-1222 voltage spacing warning — TEST_F, class lefTechLayerVoltageSpacing, class lefinReader, lefinReader::init, lefinReader::layer, lefinReader::lefinReader, lefinReader::readLefInner, parseRule
- `628e79779f` rsz: Roll back failed move when RecoverPower hits failure threshold — RecoverPower::recoverPower, TEST_F
- `2692de8b3f` gpl: Fix for InitialPlace when using -place_ios — InitialPlace::createSparseMatrix, InitialPlace::doBicgstabPlace, TEST_F, cpuSparseSolve
- `bb0ffac698` dft, gpl: keep SDC constraints when scan_replace and cluster_flops replace flops — MBFF::ModifyPinConnections, ReplaceCell, ScanReplace::rollbackScanReplace, ScanReplace::scanReplace, class MBFF, class dbSta : public Sta, public odb::dbDatabaseObserver, dbSta::copyUserActivity, filegroup
- `750341fbc6` rsz: Clarify VT category count comments — class Resizer : public sta::dbStaState, public sta::dbNetwor
- `573eee411d` grt: test pads on every edge and CUGR guide restore
- `4982f3432c` rework InitialPlace solver to avoid singular matrix — HPWL, struct ResidualError
- `4e2e36a127` clang-tidy — cpuSparseSolve, solveAxis
- `5d2a257fd5` rsz: Refresh goldens after the second master merge
- `3aa1b2b2de` rsz: Return rebuffered buffers through an out-parameter — BufferCandidate::BufferCandidate, BufferCandidate::apply, Rebuffer::applyRebufferTreePlan, Rebuffer::exportBufferTree, Rebuffer::rebufferPin, TEST_F, class Rebuffer : public sta::dbStaState
- `82b4d65412` rsz: CRIT_VT_SWAP under an SDC path group swaps only the group's paths — SetupCritVtSwapPolicy::swapVTCritCells, SetupCritVtSwapPolicy::traverseFaninCone, class PathGroupFilter, class SetupCritVtSwapPolicy : public SetupLegacyBase, group, proc group_violations
- `c27ce6ef00` Use fully qualified include path to zlib.h
- `1fba2ab897` dpl: fix clang-tidy
- `4bccf406eb` gpl: change hilotype and matrix init — InitialPlace::createSparseMatrix, solveAxis
- `6b202bf5e7` rsz: return register-output reject as an enum, not a string — SequentialTimingEstimator::prepare, TEST_F, isRegisterCell, registerOutputRejectReason, statetableIsEdgeTriggered, struct Target;
- `97499b522a` fsv: fix the sign of sky130.itf's resistive etch — TEST, namespace pex
- `3337edf0ea` gpl: spread movable cells that start at the same location — NesterovBase::updateDensityFieldBin, NesterovPlace::init, TEST_F, class NesterovBase
- `3e54bc758c` bazel: migrate pex and normalize wmk man_tcl_check_test — filegroup
- `81919c20e6` gpl: spread only stacked cells with identical pins — NesterovBase::spreadStackedGCells, NesterovBase::updateDensityFieldBin, class NesterovBase
- `29b66277b0` gpl: keep the stack-spread clamp bounds ordered — NesterovBase::spreadStackedGCells
- `d63f311de6` gpl: ignore single-pin nets when spreading stacked cells — NesterovBase::spreadStackedGCells, NesterovBase::updateDensityFieldBin, TEST_F, class NesterovBase
- `f270037059` gpl: write placed cells back at the center gpl placed them — HPWL, Instance::copyDbLocation, Instance::dbSetPlacementStatus, NesterovBaseCommon::updateDbGCells, TEST_F, class Instance
- `2dfe9a69d2` grt: error on -end_incremental without -start_incremental — GlobalRouter::startIncremental
- `f048711246` dft: move disables on renamed ports in scan_replace — ConnectPinsToNets, ReplaceCell
- `466cd81f6d` rsz: report an unknown repair_timing -sequence move as an error — repair_setup
- `37eb561714` ci: drop the BAZEL_CACHE_PASSWORD fallback from Bazel workflows
- `5e85c657b2` ci: run C++ formatting through the Bazel lint targets
- `1a26950ad5` odb: run the code generator through Bazel — _merge_files, blocks, main, preprocess_klass
- `0161fed582` ci: say when the Bazel workflows get the cache login
- `e10c9cd28f` ci: limit the clang-tidy fork note to the public repo
- `6939f02b66` docs(ci): describe the Bazel C++ formatting check
- `c9db9ad8d3` odb: pin Jinja2 for the Bazel generator
- `bb751a8e7a` grt: replace CUGR res-aware routing with a criticality-weighted delay cost — CUGR::computeNdrCosts, CUGR::demoteNonCriticalNets, CUGR::getNetRoute, CUGR::getNetSlack, CUGR::init, CUGR::mazeRoute, CUGR::patternRoute, CUGR::patternRouteResAware, CUGR::route, CUGR::sortRerouteIndices, Design::setUnitCosts, EstimateParasitics::layerRC …
- `bebba74019` grt: rename CUGR stage 2 debug hooks for the critical-net re-route — CUGR::debugStageEnabled, CUGR::patternRouteCritical, namespace grt, proc global_route_debug, set_global_route_debug_cmd, toString
- `1405d63673` grt: clear CUGR criticalities when timing-driven routing is off — CUGR::route
- `fff3d439e3` grt: make CUGR timing driven whenever timing is available — CUGR::initLayerRC, CUGR::mazeRoute, CUGR::patternRoute, CUGR::patternRouteWithDetours, CUGR::refreshParasiticsForDebug, CUGR::reportDebugNetSlack, CUGR::route, CUGR::updateCriticalNets, GlobalRouter::configFastRoute, GlobalRouter::initCUGR, GlobalRouter::setMaxLayerForClock, class CUGR …
- `bcc575f2bd` grt: keep a track of headroom for CUGR's delay benefit — CUGR::initLayerRC, CUGR::patternRouteCritical, CUGR::route, CUGR::updateNetSlacks, GlobalRouter::setCUGRViaDemand, GridGraph::getWireDelayCost, class GridGraph
- `ad5c45143b` cut: Filter-out vertices on endpoint cells from cut_vertices — GetConstantVertexIfExists, LogicExtractorFactory::AddMissingVertices, LogicExtractorFactory::BuildLogicCut, LogicExtractorFactory::FilterUndrivenOutputs, LogicExtractorFactory::GetCutInstances, LogicExtractorFactory::GetCutVertices, LogicExtractorFactory::GetPrimaryOutputs, class LogicExtractorFactory
- `98ed3a7d13` cut: Update combinational endpoint test after change in related logic — TEST_F
- `51c97b0efa` cut: Make FilterVerticesOnEndpointCells' arg const ref — LogicExtractorFactory::FilterUndrivenOutputs, class LogicExtractorFactory
- `9d39544a3e` syn: Test building with sv-elab head — bazel_dep
- `eb704523d1` test: avoid GNU-only sed -i in regression_test.sh
- `7445bc6396` rsz: add blocked area to PlacementDensityGrid — PlacementDensityGrid::addBox, PlacementDensityGrid::build, PlacementDensityGrid::getDensity, PlacementDensityGrid::recordFor, PlacementDensityGrid::updateInst, Region, Resizer::reportPlacementDensity, TEST_F, class PlacementDensityGrid : public odb::dbBlockCallBackObj, class PlacementDensityGridTest : public tst::DbFixture, class Resizer : public sta::dbStaState, public sta::dbNetwor, struct PlacementDensity
- `a4362de3ae` rsz: report an unknown -sequence move from parseMoveSequence() — Resizer::moveTypeFromString, Resizer::setDebugGraphics, class Resizer : public sta::dbStaState, public sta::dbNetwor, repair_setup
- `406cc9a0cb` rsz: let callers release the placement density grid — Region, Resizer::maxArea, Resizer::reportPlacementDensity, TEST_F, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `51d7719633` rsz: make placement density queries const and add a point query — PlacementDensityGrid::binsCovering, PlacementDensityGrid::build, Resizer::makePlacementDensityGrid, Resizer::reportPlacementDensity, TEST_F, class PlacementDensityGrid : public odb::dbBlockCallBackObj, class PlacementDensityGridTest : public tst::DbFixture, class Resizer : public sta::dbStaState, public sta::dbNetwor, class dbPlacementStatus;, lineAtOrBelow, struct PlacementDensity
- `6fb4b7d9e1` rsz: handle missing routing layers and edge cases in density grid — PlacementDensityGrid::PlacementDensityGrid, PlacementDensityGrid::cellHolding, Resizer::maxArea, Resizer::reportPlacementDensity, TEST_F, class PlacementDensityGrid : public odb::dbBlockCallBackObj, class Resizer : public sta::dbStaState, public sta::dbNetwor, struct PlacementDensity
- `d424bdf7f0` rsz: warn that repair_timing -libraries is deprecated — proc repair_timing
- `c5e96a5ec8` grt: price CUGR's delay cost per edge that lacks headroom — GridGraph::getWireDelayCost, class GridGraph
- `ac4314ccbd` grt: keep a CUGR net's criticality when incremental routing rebuilds it — CUGR::restoreNetRoute, CUGR::updateNet
- `302c749f04` update latest sta master
- `ed8dd24148` regolden regressions
- `2dbc567e5c` odb: fix LEF58_ENCLOSURE PARALLEL rule parsing — TEST_F, lefTechLayerCutEnclosureRuleParser::parseSubRule
- `d6e3b041d6` test: update after gpl change to intial placement
- `a6c390dec1` rsz: address PR review (preamble, dead code, comments, goldens) — D, RepairDesign::repairDriverSlew, SetupParallelEvalPolicy::start, TEST_F, class Resizer : public sta::dbStaState, public sta::dbNetwor, class SetupCritVtSwapPolicy : public SetupLegacyBase, class SetupHoldCheckCollector : public sta::PathEndVisitor, class TestResizerMtStatetable : public TestResizerMtSequenti, isRegisterOutput, registerOutputRejectName
- `74b9b9a4a4` gpl: name dbLocationAt's parameters for the center they take — Instance::copyDbLocation, class Instance
- `f1b9a83ce6` odb: emit named casts from the code generator — _dbAccessPoint::setMPin, _dbAlignmentMarkerRule::collectMemInfo, _dbBusPort::~_dbBusPort, _dbCellEdgeSpacing::collectMemInfo, _dbChip::_dbChip, _dbChip::collectMemInfo, _dbChip::~_dbChip, _dbChipCapNode::collectMemInfo, _dbChipConn::collectMemInfo, _dbChipInst::collectMemInfo, _dbChipNet::collectMemInfo, _dbChipPath::collectMemInfo …
- `2e2b32ad58` odb: set IMPLANT minWidth from WIDTH — TEST_F, filegroup, lefinReader::layer
- `a20af69524` odb: parse LEF58_MINSTEP on IMPLANT layers — TEST_F, class lefTechLayerCutClassParser, class lefTechLayerMinStepParser, lefinReader::layer
- `cf67dedc91` odb: extend LEF58_CORNERSPACING for IMPLANT layers — TEST_F, class dbTechLayerCornerSpacingRule : public dbObject, dbTechLayerCornerSpacingRule::isCornerToCorner, lefTechLayerCornerSpacingParser::parse, lefinReader::layer, parse, processRules, struct dbTechLayerCornerSpacingRuleFlags
- `42d2213dba` odb: extend LEF58_MAXSPACING for IMPLANT layers — MaxSpacingParser::parse, TEST_F, WRAP_DB_CONTAINER, class MaxSpacingParser, class MinWidthParser, class _dbTechLayerMaxSpacingRule : public _dbObject, class dbTechLayerMaxSpacingRule : public dbObject, dbTechLayerMaxSpacingRule::getMaxSpacing, lefinReader::layer, namespace odb
- `548c169f8e` odb: add LEF58_MINENCLOSEDAREA parser for IMPLANT layers — TEST_F, class dbTechMinEncRule : public dbObject, dbTechMinEncRule::create, dbdistSetter, lefinReader::layer, lefout::writeLayer
- `31ad4eddb3` odb: add deferred layer-reference resolver to lefin — class lefTechLayerMinEnclosedAreaParser, class lefinReader, lefinReader::init, lefinReader::readLefInner
- `74b1c4123c` odb: add LEF58_WIDTH implant rule and parser — TEST_F, WRAP_DB_CONTAINER, _dbTechLayer::_dbTechLayer, _dbTechLayer::collectMemInfo, _dbTechLayer::getObjectTable, _dbTechLayer::~_dbTechLayer, class _dbTechLayer : public _dbObject, class _dbTechLayerKeepOutZoneRule;, class dbTechLayer : public dbObject, class dbTechLayerCutSpacingTableOrthRule;, class dbTechLayerForbiddenSpacingRule : public dbObject, class lefTechLayerMinEnclosedAreaParser …
- `ac32e7d2f2` odb: add LEF58_SPACING implant rule and parser — TEST_F, WRAP_DB_CONTAINER, _dbTechLayer::_dbTechLayer, _dbTechLayer::collectMemInfo, _dbTechLayer::getObjectTable, _dbTechLayer::~_dbTechLayer, class _dbTechLayer : public _dbObject, class _dbTechLayerWrongDirSpacingRule;, class dbTechLayer : public dbObject, class dbTechLayerCutSpacingTableOrthRule;, class dbTechLayerForbiddenSpacingRule : public dbObject, class lefTechLayerImplantWidthParser …
- `2e4c4a62d1` odb: add LEF58_COREEDGELENGTH rule and parser — TEST_F, WRAP_DB_CONTAINER, _dbTechLayer::_dbTechLayer, _dbTechLayer::collectMemInfo, _dbTechLayer::getObjectTable, _dbTechLayer::~_dbTechLayer, class _dbTechLayer : public _dbObject, class _dbTechLayerTwoWiresForbiddenSpcRule;, class dbScanPin;, class dbTechLayer : public dbObject, class dbTechLayerArraySpacingRule : public dbObject, class lefTechLayerImplantSpacingParser …
- `2c6b177805` test: raise gcd_sky130hd slew and ibex_sky130hd skew limits after merge
- `e34c4f3270` grt: add -congestion_only to global_route for fast 2D congestion estimation — FastRouteCore::getCongestionGrid, FastRouteCore::init3DEdges, FastRouteCore::run, GlobalRouter::configFastRoute, GlobalRouter::findRouting, GlobalRouter::finishGlobalRouting, GlobalRouter::globalRoute, GlobalRouter::initFastRoute, GlobalRouter::reportCongestion, GlobalRouter::saveCongestion, class FastRouteCore, class GlobalRouter …
- `77f61ae101` odb: stop the code generator when clang-format fails — _merge_files
- `726ce11e70` est: invalidate parasitics on ECO routing guide restore — OdbCallBack::inDbInstSwapMasterAfter, TEST_F, class OdbCallBack : public odb::dbBlockCallBackObj
- `bfee5259ae` grt: fail loudly on unwritable congestion report file and assert block_ — GlobalRouter::applyAdjustments, GlobalRouter::globalRoute, GlobalRouter::saveCongestion
- `68380edac1` grt: track Graph2D used-grid bit on Edge, tile grid setup, skip unused 3D NDR caps — FastRouteCore::addAdjustment, FastRouteCore::getMazeRouteNetOrder, FastRouteCore::init3DEdges, FastRouteCore::initEdgesCapacityPerLayer, FastRouteCore::newrouteZ, FastRouteCore::routeMonotonic, GlobalRouter::adjustTransitionLayers, GlobalRouter::computeUserLayerAdjustments, GlobalRouter::getCongestionNets, GlobalRouter::initFastRoute, GlobalRouter::setCapacities, Graph2D::addCap3D …
- `13424951f7` Get new sv-elab via BCR — bazel_dep
- `f621bf987e` Re-lint bazelware — bazel_dep
- `375be118bf` build(deps): bump the python group across 2 directories with 29 updates (#12430)
- `740a20cd6c` grt: -congestion_only keeps NDR capacities and resets before routes reuse it — GlobalRouter::clear, GlobalRouter::globalRoute, GlobalRouter::haveDetailedRoutes, GlobalRouter::initFastRoute, GlobalRouter::readGuides, class GlobalRouter, regression_test
- `f3ec193626` grt: -congestion_only applies to one global route — GlobalRouter::reportIncrementalCongestion, regression_test
- `b3ec2b2103` grt: RUDY rebuilds the router after a -congestion_only pass — GlobalRouter::getGridTileSize, Rudy::Rudy, TEST_F, class GlobalRouter
- `7622811a04` grt: a -congestion_only estimate that overflows is a warning — GlobalRouter::finishGlobalRouting
- `22bdad9cad` grt: -congestion_only refuses incremental routing and -guide_file — proc global_route
- `2cedda2f93` grt: -congestion_only conflicts are one message, GRT-0344 — proc global_route
- `fd4edd34a4` drt: print block pins and every unreached pin in connectivity check — FlexDRConnectivityChecker::check, TEST
- `0692140d38` removed strange assertion from test — TEST_F
- `9a4226d162` clang-tidy appeasing — class frConnFig;
- `d55ef21b59` grt: renumber CUGR's two new messages to avoid duplicate IDs — CUGR::initLayerRC, GlobalRouter::setCUGRViaDemand, proc global_route
- `1f8ce77b27` grt: let a new net inherit CUGR criticality from the net it was split from — CUGR::debugStageEnabled, CUGR::restoreNetRoute, CUGR::updateNet, GridGraph::getWireDelayCost, class CUGR, namespace grt
- `81bbb1e7d0` ppl: prevent crash when no slots exist on layer — IOPlacer::findSections, TEST_F
- `068b010e87` test: update after gpl change to initial placement
- `dccd05a851` build(deps): bump actions/setup-java
- `6daa86e52a` ppl: add check to createSectionsPerConstraint also — IOPlacer::createSectionsPerConstraint
- `46355193cf` rsz: Skip the buffer VT filter with a single identified VT — RepairHold::filterHoldBuffers, Resizer::findBuffers
- `4fa9740c9b` rsz: Rebuild VT library data in the VT count accessors — Resizer::bufferDriveResistance, Resizer::canVtSwap, TEST_F, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `a324a50797` gpl: pass cts arg in known_answer_test after merge — TEST_F
- `aaea3dea46` grt: skip redundant 3D maze routing for zero-overflow incremental GRT — FastRouteCore::mazeRouteMSMDOrder3D, FastRouteCore::setIncrementalGrt, TEST_F, class Maze3DTest : public tst::DbFixture, class Maze3DTestPeer
- `fa557c5c22` grt, est: fix CUGR delay-cost loads on detours and per-scene RC fallback — EstimateParasitics::layerRC, PatternRoute::computeLoads, PatternRoute::run, class PatternRoute, class PatternRoutingNode : public PointT
- `e985b5e3c2` grt: use designated initializers for routing intervals — FastRouteCore::estimateOneEdge, FastRouteCore::routeEdgeLFirstTime
- `fe89925c20` rsz: return no placement density without routing tracks — Resizer::placementDensityGrid, TEST_F, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `33d5918f87` dpl: make the grid in legalCellPos when it has no pixels — Opendp::legalCellPos, TEST_F
- `2ef9f80796` mpl: move common function to SACore — SACoreHardMacro::perturb, SACoreHardMacro::setWeights, SACoreSoftMacro::perturb, SACoreSoftMacro::resizeOneCluster, class SACoreHardMacro : public SimulatedAnnealingCore<HardMa, class SACoreSoftMacro : public SimulatedAnnealingCore<SoftMa, class SimulatedAnnealingCore, packFloorplan, reportLocations
- `edc2dfd3a6` mpl: refactor calPenalty method — SACoreHardMacro::run, SACoreSoftMacro::isValid, class SACoreHardMacro : public SimulatedAnnealingCore<HardMa, class SACoreSoftMacro : public SimulatedAnnealingCore<SoftMa, class SimulatedAnnealingCore, getMacros
- `1805b8bca3` mpl: refactor SA probabilities structs — HierRTLMP::calculateChildrenTilings, HierRTLMP::placeChildren, HierRTLMP::placeMacros, SACoreHardMacro::SACoreHardMacro, SACoreSoftMacro::SACoreSoftMacro, SimulatedAnnealingCore, class SACoreHardMacro : public SimulatedAnnealingCore<HardMa, class SACoreSoftMacro : public SimulatedAnnealingCore<SoftMa, class SimulatedAnnealingCore, namespace mpl, struct SASoftWeights
- `55c764c5b6` mpl: refactor perturb() and action related code — SACoreHardMacro::run, SACoreSoftMacro::SACoreSoftMacro, SACoreSoftMacro::calExtraPenalties, SimulatedAnnealingCore, class SACoreHardMacro : public SimulatedAnnealingCore<HardMa, class SACoreSoftMacro : public SimulatedAnnealingCore<SoftMa, class SimulatedAnnealingCore, class TestSACorePenalties : public MplTest, packFloorplan, restoreState
- `b5116e5669` mpl: refactor restoreState, remove ActionKind — SACoreSoftMacro::SACoreSoftMacro, SimulatedAnnealingCore, class SimulatedAnnealingCore, perturb, restoreState
- `a6476999c6` mpl: remove unneeded logger set in SACoreSoft — SACoreSoftMacro::SACoreSoftMacro
- `7e6e438aec` mpl: remove ununsed macro_id_ — SACoreSoftMacro::resizeOneCluster, class SimulatedAnnealingCore
- `a0bab78b27` mpl: remove unneeded virtuals — class SimulatedAnnealingCore
- `a4085f46a9` mpl: SAHyperparams struct — HierRTLMP::calculateChildrenTilings, HierRTLMP::placeChildren, HierRTLMP::placeMacros, SACoreHardMacro::SACoreHardMacro, SACoreSoftMacro::SACoreSoftMacro, SACoreSoftMacro::findFixedMacros, SimulatedAnnealingCore, class SACoreHardMacro : public SimulatedAnnealingCore<HardMa, class SACoreSoftMacro : public SimulatedAnnealingCore<SoftMa, class SimulatedAnnealingCore, class TestSACorePenalties : public MplTest, fastSA …
- `596541f073` mpl: rename setWeights to setCoreWeights — HierRTLMP::placeMacros, SACoreHardMacro::run, TEST_F, class SACoreHardMacro : public SimulatedAnnealingCore<HardMa, namespace mpl
- `23da5337ca` clang-tidy — SACoreSoftMacro::SACoreSoftMacro, class TestSACorePenalties : public MplTest
- `8c3f19b1f9` clang-tidy — SimulatedAnnealingCore, class TestSACorePenalties : public MplTest
- `5e760dc7ed` mpl: initialize generator_ using the initializer list — SimulatedAnnealingCore
- `cc20f9cc40` dpl: remove Grid::pixelsReleased() — TEST_F, class Grid
- `14c129dbeb` grt: gate CUGR timing on SDC clocks and use port drive and load — CUGR::setInitialNetSlacks, CUGR::updateCriticality, CUGR::upstreamCriticality, class CUGR, namespace grt
- `dc107bd0bc` grt: include SdcClass.hh for sta::DriveCellSlews in CUGR
- `87b420c60c` gpl: address review feedback on CG initial placement — InitialPlace::InitialPlace, InitialPlace::createSparseMatrix, Replace::doInitialPlace, TEST_F, class InitialPlace, solveAxis
- `d2ab708bb0` rsz: compute repairNetWire split length in double without subtraction — RepairDesign::repairNetWire
- `63e8cf9346` Add design-smells agent skill
- `b3e138a8ba` design-smells: add five more smells — __init__, class_facts, intimacy, is_accessor, main, member_ref, method_facts, run
- `00e15b183a` design-smells: fix a run-together paragraph in SKILL.md
- `ddfb81b3a3` design-smells: fix review findings — body_statements, class Worker:, class_metrics, collect_sources, data_class, feature_envy, in_scope, intimacy, is_accessor, items, load_flags, loc …
- `df182be9a8` rsz: -path_group docs and RSZ-0227 name SDC group_path groups — resolvePathGroupName
- `0ff9001741` test: update after fix in gpl to properly write GPL instances position into ODB
- `aa9268bbff` mpl: re-organizing SACore facing code — SACoreSoftMacro::attemptMacroClusterAlignment, SACoreSoftMacro::isValid, calAverage, getMacros, useBestResult
- `0d0c194af2` mpl: rename SimulatedAnnealingCore.* files to SACore.*
- `f9be144c0e` clang-tidy — SACoreSoftMacro::calNotchPenalty, calGuidancePenalty
- `cab7a818a8` docs: explain regression tests and debugging workflows (#12463)
- `cacc82abe1` mpl: add type_traits to SACoreReporting
- `f8343317d8` ant: remove duplication found by the design-smells audit — AntennaChecker::Impl::calculateCAR, AntennaChecker::Impl::checkGates, AntennaChecker::Impl::checkRatioViolations, AntennaChecker::Impl::saveGates, WireBuilder::addWireTerms, WireBuilder::checkGuideBTermConnection, WireBuilder::makeNetWire, WireBuilder::makeWireFromGuides, WireBuilder::pinOverlapsGSegment, WireBuilder::~WireBuilder, class AntennaChecker::Impl, class WireBuilder …
- `df15652282` cgt: refactor ClockGating::Impl::run and network builders — ClockGating::Impl::insertClockGate, ClockGating::Impl::isCorrectClockGate, ClockGating::Impl::makeTestNetwork, ClockGating::Impl::run, ClockGating::Impl::satTest, ClockGating::Impl::searchClockGates, ClockGating::Impl::simulationTest, InstanceBuilder::connectPort, NetworkBuilder::init, WrapUnique, class AbcLibraryFactory;, class ClockGating::Impl …
- `7260f44dad` cgt: honor -dump_dir, deduplicate gate condition candidates, fix build timer — ClockGating::Impl::collectRegisters, ClockGating::Impl::makeTestNetwork, ClockGating::Impl::reuseAcceptedGate, ClockGating::Impl::run, ClockGating::setMaxCover, aes_cipher_top, class ClockGating::Impl, countdown, downstreamNets, getClockPin, upstreamNets
- `7d02c805a4` ant: build guide wires without copying the block's net list — WireBuilder::WireBuilder, WireBuilder::makeNetWiresFromGuides, class WireBuilder
- `9a3bd0480e` cgt: fix clang-tidy findings in ClockGating.cpp — Abc_NtkDupNetlist, AcceptedGates::add, ClockGating::Impl::exportToAbc, ClockGating::Impl::reportStats, downstreamNets, regDataFunctionToAbc, upstreamNets
- `cab745b87f` cgt: make AcceptedGates::findSubset independent of condition order — AcceptedGates::findSubset
- `cdd6ba4b96` cut: split long functions and hide file-local helpers — AbcLibraryFactory::CreateAbcInputPins, AbcLibraryFactory::CreateAbcOutputPins, AssertAbcNetworkHasNoZeroFanoutNodes, Blif::addReplaceableInstance, Blif::readBlif, Blif::writeBlif, CreateNets, DeleteExistingLogicCut, GetConstantVertexIfExists, GetLogicalParentInstance, LogicCut::InsertMappedAbcNetwork, LogicExtractorFactory::GetPrimaryInputs …
- `60a51a44db` cut: report blif read errors instead of crashing or dropping drivers — AbcLibraryFactory::CreateAbcInputPins, AbcLibraryFactory::CreateAbcOutputPins, AbcLibraryFactory::CreateAbcTiming, Blif::insertGate, Blif::insertTieCell, class AbcLibraryFactory, constDriverValue
- `a71a6e09b1` cut: fix clang-tidy warnings — AbcLibrary::InitializeConstGates, AbcLibrary::IsSupportedCell, AbcLibraryFactory::CreateAbcOutputPins, AbcNetlistBuilder::ConnectFanins, AbcNetlistBuilder::ConnectPinToDriver, AbcNetlistBuilder::CreateStandardCells, Blif::gateLine, Blif::getArrivalTime, DeleteExistingLogicCut, LogicExtractorFactory::AddMissingVertices, LogicExtractorFactory::FilterUndrivenOutputs, LogicExtractorFactory::GetPrimaryInputs …
- `3aa1a88cdf` cut: error on failed instance creation; stop at first external load — Blif::classifyNet, Blif::insertTieCell, StaNetlistInserter::CreateInstances
- `795dd6c387` odb: widen before subtracting in Point::manhattanDistance — Point::squaredDistance, TEST
- `142ef6f0fb` dft: drop duplicate scan-enable connection on the first scan cell — ScanStitch::Stitch
- `f15cfe1933` dft: refactor scan_opt helpers flagged as design smells — Dist, OptimizeScanWirelength, TEST, ThreeOptScanChain, TwoOptScanChain, chainLength, class EdgeSums, class UnplacedScanCellMock : public ScanCell, collectChainOrigins, computeMST, computeSumPairwise, edgeName …
- `49ad491931` dft: fix clang-tidy findings in scan_opt refactor — keepShorterChains, poolCells
- `32db0d3535` design-smells skill: run clang-tidy after applying refactorings
- `f15e20311c` design-smells skill: skip clearing clang-tidy outputs before first build
- `dc35279273` design-smells skill: show how to narrow clang-tidy findings to the diff
- `f95e514d09` grt: skip only unconstrained non-clock nets in incremental 3D maze — FastRouteCore::mazeRouteMSMDOrder3D, FastRouteCore::setIncrementalGrt, TEST_F, class Maze3DTest : public tst::DbFixture, class Maze3DTestPeer, struct RoutedEdge
- `c5e666a8df` grt: keep only the getUsageNDRAware split, assert its NDR-net contract — FastRouteCore::getMazeRouteNetOrder, Graph2D::getEdgeNDRDeficit, Graph2D::getNDRDeficit, Graph2D::updateEstUsageH, Graph2D::updateEstUsageV, Graph2D::updateUsageH, Graph2D::updateUsageV, class FastRouteCore, class Graph2D
- `dffa1e137e` dpl: address design-smell findings — Detailed::improve, DetailedMgr::alignPos, DetailedMgr::checkEdgeSpacingInSegments, DetailedMgr::paintInGrid, DetailedOrient::orientMultiHeightCellForRow, DetailedOrient::orientSingleHeightCellForRow, FenceRegion::nearestRect, Grid::gridHeight, Grid::gridYToDbu, Master::getPinShapes, NegotiationLegalizer::addUsage, NegotiationLegalizer::buildSearchWindow …
- `47b4b30aa5` dpl: remove NegotiationLegalizer friend of Opendp — FenceRegion::nearestRect, Grid::paintPixel, NegotiationLegalizer::addUsage, NegotiationLegalizer::collectIllegalCells, NegotiationLegalizer::commitNegotiationPosToDpl, NegotiationLegalizer::diamondRecovery, NegotiationLegalizer::eraseCellFromDplGrid, NegotiationLegalizer::findBestLocation, NegotiationLegalizer::initFromDb, NegotiationLegalizer::isCellLegal, NegotiationLegalizer::isValidRow, NegotiationLegalizer::negotiationCost …
- `4f4d6bde86` odb: make read-only db.h methods const — GlobalRoutingDataSource::getReportableXYGrid, _dbBTerm::setMirroredConstraintRegion, _dbBlock::ComputeBBox, _dbBlock::collectMemInfo, _dbBlock::globalConnect, _dbBlockage::getBBox, _dbChip::getObjectTable, _dbChipRegion::getObjectTable, _dbDatabase::getObjectTable, _dbDft::getObjectTable, _dbFill::getTechLayer, _dbGCellGrid::getLayer …
- `572da32547` odb: match parameter names between db.h and definitions — class dbTechViaGenerateRule : public dbObject, class dbTechViaRule : public dbObject, class dbWire : public dbObject, createTechVia, dbTechViaLayerRule::hasSpacing, dbWire::getCoord, dbWire::getPrevVia, dbWire::getSegment
- `fb46ee06f0` odb: build track and GCell grids eagerly; drop marks in coupling queries — TEST_F, _dbGCellGrid::getLayer, _dbTrackGrid::_dbTrackGrid, class _dbGCellGrid : public _dbObject, class _dbTechLayer;, class _dbTrackGrid : public _dbObject, dbBlock::destroyParasitics, dbGCellGrid::addGridPatternX, dbGCellGrid::addGridPatternY, dbNet::getCouplingNets, dbTrackGrid::addGridPatternX, dbTrackGrid::addGridPatternY …
- `c912de5610` odb: remove remaining unsafe writes from const getters — TEST_F, _dbBlock::ComputeBBox, _dbBlock::_dbBlock, _dbBlock::add_rect, _dbBlock::remove_rect, _dbBlock::~_dbBlock, _dbBusPort::collectMemInfo, _dbGCellGrid::get, _dbModule::~_dbModule, class _dbBlock : public _dbObject, class _dbBusPort : public _dbObject, class _dbGCellGrid : public _dbObject …
- `f2f8d454ff` odb: record journal entries with one dbJournal::record call — _dbBTerm::connectModNet, _dbBTerm::connectNet, _dbBTerm::disconnectModNet, _dbBTerm::disconnectNet, class dbJournal, dbBTerm::create, dbBTerm::destroy, dbBlock::setCornerCount, dbBlock::writeDb, dbCCSeg::Link_cc_seg, dbCCSeg::addCapacitance, dbCCSeg::addCcCapacitance …
- `9b510cbd59` odb: fix journal undo and redo for nets and parasitics — TEST_F, class JournalFixture : public SimpleDbFixture, class dbJournal, dbCCSeg::Link_cc_seg, dbCCSeg::addCcCapacitance, dbCCSeg::adjustCapacitance, dbCCSeg::create, dbCCSeg::setAllCcCap, dbCCSeg::swapCapnode, dbCCSeg::unLink_cc_seg, dbCapNode::addCapnCapacitance, dbCapNode::adjustCapacitance …
- `cfca2b255f` odb: address review of the journal undo fixes — TEST_F, class dbJournal, class dbMaster;, dbCCSeg::addCcCapacitance, dbCCSeg::setAllCcCap, dbCCSeg::swapCapnode, dbCapNode::addCapnCapacitance, dbJournal::parasiticCornerCount, dbJournal::popObjectType, dbJournal::pushParam, dbJournal::redo_updateCCSegField, dbJournal::undo_updateBlockField …

### rsz (26)
- `0f3effe3ac` rsz: report BufferMove-inserted buffers as touched — BufferCandidate::apply, Rebuffer::exportBufferTree, Rebuffer::hasTopLevelOutputPort, TEST_F, class Rebuffer : public sta::dbStaState, class TestMoveGenerator : public MoveGenerator, hi_fanout
- `6d892a6bf2` rsz: let buffer removal undo a driver's rebuffering once — BufferCandidate::apply, MoveCommitter::hasBlockingBufferRemovalMove, MoveCommitter::init, MoveCommitter::recordAcceptedResult, TEST_F, class MoveCommitter, class TestMoveGenerator : public MoveGenerator, hi_fanout, struct Estimate
- `08ce52dde5` rsz: add PlacementDensityMap, an incrementally kept placement density — Resizer::maxArea, TEST_F, add_library, class Resizer : public sta::dbStaState, public sta::dbNetwor, gtest_discover_tests, test_suite
- `e547a055fb` rsz: add report_placement_density — Resizer::placementDensity, class PlacementDensityMap : public odb::dbBlockCallBackObj, class Resizer : public sta::dbStaState, public sta::dbNetwor, design_area, or_integration_tests, proc report_design_area
- `244672b33e` rsz: Clear the VT equivalent cache when dont_use changes — Resizer::resetDontUse, Resizer::setDontUse
- `c963c02682` rsz: Let VT swap move dont_use VT cells to the usable VT — Resizer::getVTEquivCells, Resizer::vtCategoryCount, SetupParallelEvalPolicy::moveEnabled, SetupParallelEvalPolicy::selectMoveSequence, VtSwapGenerator::selectPathBestCell, VtSwapMtGenerator::isApplicable, class Resizer : public sta::dbStaState, public sta::dbNetwor, class SetupParallelEvalPolicy : public OptimizationPolicy
- `447a57dda7` rsz: Gate VtSwapMt on the library VT count instead of an instance scan — Resizer::canVtSwap, Resizer::getBufferList, SetupParallelEvalPolicy::moveEnabled, SetupParallelEvalPolicy::selectMoveSequence, class Resizer : public sta::dbStaState, public sta::dbNetwor, class SetupParallelEvalPolicy : public OptimizationPolicy, struct LibraryAnalysisData
- `41708be613` rsz: Cover LEGACY VT swap and stale VT data after dont_use changes — Resizer::findBuffers, Resizer::getVTEquivCells, SetupLegacyBase::initializeSetupServices
- `1ce7f12ba1` rsz: honor clock slew limits in repair_design; recognize statetable registers — OptimizationPolicy::prepareSequentialEstimator, RepairDesign::checkSlew, RepairDesign::repairDriverSlew, Resizer::checkLoadSlews, SequentialTimingEstimator::prepare, applyFaninSideLoss, class RepairDesign : sta::dbStaState, collectFaninSideLoads, pvtValue, struct EstimatorContext, struct SideLoad
- `f481a439bd` rsz: skip clock slew-domain lookup when no clock slew limit exists — RepairDesign::checkSlew, RepairDesign::repairDriverSlew, Resizer::checkLoadSlews, Resizer::maxInputSlew, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `29ca42b8f3` test: Update repair_setup_vt_swap_unset_dont_use golden log after master merge
- `fe8530b208` rsz, dbSta: fix repair_clock_inverters crash on hierarchical netlists — Resizer::cloneClkInverter
- `36436014eb` rsz: rename PlacementDensityMap to PlacementDensityGrid — PlacementDensityMap::addBox, PlacementDensityMap::binsCovering, PlacementDensityMap::build, PlacementDensityMap::getBinRect, PlacementDensityMap::getDensity, PlacementDensityMap::inDbInstPlacementStatusBefore, PlacementDensityMap::pickBinSize, PlacementDensityMap::recordFor, PlacementDensityMap::updateInst, Resizer::maxArea, Resizer::reportPlacementDensity, TEST_F …
- `c3996ab60f` rsz: bin placement density by global routing gcells — PlacementDensityGrid::build, PlacementDensityGrid::getDensity, PlacementDensityGrid::inDbPostMoveInst, Resizer::placementDensity, Resizer::reportPlacementDensity, TEST_F, class PlacementDensityGrid : public odb::dbBlockCallBackObj, class PlacementDensityGridTest : public tst::DbFixture, class Resizer : public sta::dbStaState, public sta::dbNetwor, contributesToDensity, namespace rsz, struct PlacementDensity
- `fbda896123` rsz: Preserve hierarchical clock connections when cloning inverters — Resizer::cloneClkInverter
- `81dcde67ee` test: Cover clock inverter repair across sibling modules
- `87c924ca0a` rsz: Guard clock cloning and reuse insertion for output ports — Resizer::cloneClkInverter, mid, top
- `e17ea76401` rsz: Guard clock inverter cloning and normalize clone names — Resizer::cloneClkInverter
- `b72407df4e` rsz: Warn when clock inverter repair skips a protected load — Resizer::cloneClkInverter
- `56746de08b` rsz: Roll back failed clock inverter cloning — Resizer::cloneClkInverter, Resizer::repairClkInverters
- `e1d15b001a` rsz: Revert clock inverter rollback guards — Resizer::cloneClkInverter, Resizer::repairClkInverters
- `6ca11e34a9` rsz: Report clock inverter removal failure — Resizer::cloneClkInverter
- `48b32218d8` rsz: Warn about changed hierarchical clock polarity — Resizer::cloneClkInverter, Resizer::findClkInverters, bufferRemovalKeepsOutputNet, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `af4cfbab2d` statetable H/L rows, capture-register VT swap, clock load-slew limits — BufferedNet::BufferedNet, RepairDesign::bufferInputMaxSlew, RepairDesign::repairDesign, RepairDesign::repairDriverSlew, RepairDesign::repairNet, Resizer::maxInputSlew, SetupCritVtSwapPolicy::getInstanceSlack, SetupCritVtSwapPolicy::swapVTCritCells, SetupCritVtSwapPolicy::traverseFaninCone, TEST_F, class RepairDesign : sta::dbStaState, class Resizer : public sta::dbStaState, public sta::dbNetwor …
- `47b9f71712` rsz: classify register outputs by arcs; capture VT sweep for PARALLEL_EVAL — D, Optimizer::makePolicyForPhase, Optimizer::run, SequentialTimingEstimator::prepare, SetupCritVtSwapPolicy::captureSetupGain, SetupCritVtSwapPolicy::getInstanceSlack, SetupCritVtSwapPolicy::swapVTCritCells, TEST_F, appendImplicitCritVtSwapForLegacyPhases, class SetupHoldCheckCollector : public sta::PathEndVisitor, library, namespace …
- `180a28992a` rsz: fix clang-tidy warnings in PlacementDensityGrid — PlacementDensityGrid::binsCovering, TEST_F

### ram (24)
- `92994ab106` ram: integrate OpenSTA for timing and power reporting — RamGen::RamGen, class RamGen, class dbMaster;, proc generate_ram, set_behavioral_verilog_filename
- `697e11f2d5` ram: add dependencies for Bazel checks
- `0c86fe42f2` ram: fix buildifier formatting for BUILD file
- `2e81f7160d` ram: update so report timing and power called automatically at end of generate, unconstrained worst slack and leakage power is reported — RamGen::generate, class RamGen, proc generate_ram, set_behavioral_verilog_filename
- `6e58b6c088` ram: fix clang-format in ram.h — class RamGen
- `14269c4758` ram: add includes for sta::StringSeq and sta::PathEndSeq to fix clang tidy error
- `83440a4f80` ram: update golden .ok files to include timing and power report
- `63c4cfb238` ram: update golden files and BUILD for all regression tests — filegroup
- `025ef1297e` ram: use sta units for timing and power log output, update latch tcl to specify cell — RamGen::reportTimingAndPower
- `7f6271e12e` ram: move reportTimingPower() to public method and add a tcl wrapper to call it at the end of generate_ram after filler insertion and routing — RamGen::generate, class RamGen, proc generate_ram, ram_routing
- `28fbd8d4c3` ram: fix clang-format and tclfmt lint violations — RamGen::generate, class RamGen, proc generate_ram
- `c121752782` ram: restrict timing report to functional real data endpoints like storage/latch D pins and primary Q outputs — RamGen::reportTimingAndPower
- `af382e0daa` ram: add sta/SdcClass.hh include to fix clang tidy bazel
- `07a3ee1dbb` ram: change reportTimingAndPower to include all non clock pins for analysis, run parasitic estimation before analysis — RamGen::reportTimingAndPower, proc generate_ram
- `06eb442f5b` ram: restrict reportTimingAndPower to non-clock inputs to all outputs — RamGen::generate, RamGen::reportTimingAndPower, class RamGen
- `ade7484337` ram: remove stray local test files and restore upstream test files — filegroup
- `2bfbf560e8` ram: use critical path delay obtained from timing analysis as clock period for power report — RamGen::reportTimingAndPower, class RamGen, isClockPin, proc generate_ram, ram_routing
- `05f18386ac` ram: add trailing newline to ram.tcl — proc generate_ram
- `d71364383b` ram: update golden files after merging upstream master
- `d812a15260` ram: include clock gate enables as timing endpoints, report power at max frequency and energy efficiency — RamGen::reportPower, RamGen::reportTiming, class RamGen, proc generate_ram, ram_report_timing
- `1b80ac0582` ram: fix trailing whitespace in ram.tcl — proc generate_ram
- `2fb642d40e` ram: update golden files after merging upstream master
- `f8b7ba492e` ram: adapt timing report to per-port write enables — RamGen::reportTiming, RamGen::splitPeriphery, class RamGen
- `5c75f65864` ram: include all setup endpoints in max path delay — RamGen::reportTiming

### web (21)
- `92dad569ad` gui: give every build the gui:: commands — Gui::initCommon, Gui::timingPathsThrough, class GuiBackend, proc save_image, proc web_load_chiplet_heatmap
- `86dfa64051` web: a script view for gui:: commands with no Qt window — Gui::clearRulers, Gui::hasUI, Gui::setResolution, Gui::unregisterHeatMap, Renderer::redraw, TEST, TileGenerator::renderOverlayPng, TileGenerator::saveImage, TileVisibility::flag, TileVisibility::isCategoryVisible, TileVisibility::isInstSelectable, TileVisibility::parseFromJson …
- `879a69b762` web: save_image renders the script view — TEST_F, TileGenerator::computePinLabelMargin, TileGenerator::drawDebugOverlay, TileGenerator::renderImageBuffer, WebServer::gifAddFrame, WebServer::saveImage, class TileGenerator, filegroup, or_integration_tests, package, proc save_animated_gif, proc save_image …
- `d8630d6ddb` web: script view fixes from review — DisplayControlTree::addDesignRows, ScriptView::setDisplayControlColor, TEST_F, class RendererControls
- `82f48bbddd` web: warn when an image's options name renderer controls — ScriptView::frame, TEST_F
- `bebb867eb4` web: move two script view messages off master's WEB-126/127 — ScriptView::check, ScriptView::set, TEST_F
- `e9fd614481` web: launch the browser without a shell — Listener::Listener, Listener::do_accept, TEST, TEST_F, WebServer::serve, launchBrowser, launchesThroughBrowserEnv, localDisplaySocket, py_test, thisHostName
- `6a6471acc0` web: a slack histogram bar drills down with the histogram's filters — TimingReport::getReport, class TimingReport, describe, requestedReport
- `e847ced497` web: a report filtered on an unknown clock lists no paths — TEST_F, TimingReport::getReport, class TimingReportTest : public tst::Nangate45Fixture
- `7fc81d38c5` web: document timing_report's path_groups and clock_name
- `e9fae9d344` web: a slack on a histogram bar's edge belongs to one bar — TEST_F, TimingReport::getReport, TimingReport::getSlackHistogram, computeSlackBinEdges, struct SlackBinEdges
- `cd47869fea` web: timing_report.cpp passes clang-tidy — binIntoEdges, computeSlackBinEdges
- `56cf4070a2` web: test timing_report's path group filter with a group_path — TEST_F, class TimingReportTest : public tst::Nangate45Fixture, namespace
- `2dd321d41d` web: a clock filter with no path group lists the clock's default group — TEST_F, TimingReport::expandPath, TimingReport::getReport
- `bb6dfeb452` web: a histogram filtered on an unknown clock counts no endpoints — TEST_F, TimingReport::getReport, collectFilteredSlacks, filterGroupNames
- `6adfc97582` web: a clock filter caps that clock's paths at max_paths — TEST_F, TimingReport::getReport
- `cca8512ee5` web: read path_groups with jsonOr in both timing handlers — TimingHandler::handleSlackHistogram, requestedReport
- `b836102888` web: a slack bar drills down with the filters it was drawn with — describe
- `e56d82689e` web: a drill-down row highlights its own path — createWidgetApp, describe, installCanvasStubs
- `eeb5079b14` web: a trailing comma in SlackBinEdges' initializer — computeSlackBinEdges
- `f148633285` web: a slack bar drills down into the endpoints its histogram counted — TEST_F, TimingHandler::handleSlackHistogram, TimingReport::expandPath, TimingReport::getReport, TimingReport::getSlackHistogram, class TimingReport, class TimingReportBinEdgeTest : public TimingReportTest, class TimingReportTest : public tst::Nangate45Fixture, class dbInst;, computeSlackBinEdges, describe, ensurePathGroups …

### mpl (15)
- `173d1c2b1f` mpl: refactor PenaltyData and penalty members across SA — SACoreHardMacro::calNormCost, SACoreHardMacro::calPenalty, SACoreHardMacro::initialize, SACoreHardMacro::restoreState, SACoreHardMacro::saveState, SACoreSoftMacro::SACoreSoftMacro, SACoreSoftMacro::calBoundaryPenalty, SACoreSoftMacro::calFixedMacrosPenalty, SACoreSoftMacro::calNormCost, SACoreSoftMacro::calNotchPenalty, SACoreSoftMacro::calPenalty, SACoreSoftMacro::calSoftBlockagePenalty …
- `c2031eb9b5` mpl: update Graphics usage of PenaltyData — Graphics::report, Graphics::resetPenalties, class Graphics : public web::Renderer, public MplObserver, class MplObserver
- `e78c3acd57` mpl: PenaltyTerm for area — SACoreHardMacro::initialize, SACoreHardMacro::run, SACoreHardMacro::setWeights, SACoreSoftMacro::calPenalty, SACoreSoftMacro::getNormNotchPenalty, SACoreSoftMacro::initialize, SimulatedAnnealingCore, calGuidancePenalty, class SimulatedAnnealingCore, getArea, getMacros, reportCoreWeights
- `2687c5cc1a` mpl: remove unused getters for penalties — SACoreSoftMacro::isValid, class SACoreSoftMacro : public SimulatedAnnealingCore<SoftMa, class SimulatedAnnealingCore, getArea
- `08b0d31ff4` mpl: refactor Graphics's Penalty related code — Graphics::penaltyCalculated, Graphics::saStep, SACoreSoftMacro::calBoundaryPenalty, SACoreSoftMacro::calFixedMacrosPenalty, SACoreSoftMacro::calNotchPenalty, SACoreSoftMacro::calSoftBlockagePenalty, calAreaPenalty, calFencePenalty, calGuidancePenalty, calOutlinePenalty, calWirelength, class Graphics : public web::Renderer, public MplObserver …
- `ac1e1801cd` mpl: rename PenaltyTerm to Penalty and related variables — Graphics::penaltyCalculated, Graphics::saStep, SACoreHardMacro::initialize, SACoreHardMacro::restoreState, SACoreHardMacro::run, SACoreHardMacro::saveState, SACoreHardMacro::setWeights, SACoreSoftMacro::SACoreSoftMacro, SACoreSoftMacro::calBoundaryPenalty, SACoreSoftMacro::calFixedMacrosPenalty, SACoreSoftMacro::calNotchPenalty, SACoreSoftMacro::calSoftBlockagePenalty …
- `58876112a4` mpl: reactor SA initialize — SACoreHardMacro::restoreState, SACoreSoftMacro::restoreState, class SACoreHardMacro : public SimulatedAnnealingCore<HardMa, class SACoreSoftMacro : public SimulatedAnnealingCore<SoftMa, class SimulatedAnnealingCore, reportLocations
- `99a30145a8` mpl: remove uneeded weights storage in SA — SACoreHardMacro::restoreState, SACoreSoftMacro::SACoreSoftMacro, SACoreSoftMacro::calBoundaryPenalty, SACoreSoftMacro::calNotchPenalty, SACoreSoftMacro::calSoftBlockagePenalty, SimulatedAnnealingCore, calFencePenalty, calGuidancePenalty, calOutlinePenalty, class SACoreSoftMacro : public SimulatedAnnealingCore<SoftMa, class SimulatedAnnealingCore
- `b6bc17c96e` mpl: rename reportCoreWeights to reportWeights — SACoreHardMacro::setWeights, SACoreSoftMacro::resizeOneCluster, class SimulatedAnnealingCore, report
- `0e829f1057` mpl: refactor calNormCost — SACoreHardMacro::run, SACoreSoftMacro::isValid, calGuidancePenalty, class SACoreHardMacro : public SimulatedAnnealingCore<HardMa, class SACoreSoftMacro : public SimulatedAnnealingCore<SoftMa, class SimulatedAnnealingCore
- `6887b47f36` mpl: better variable names — Graphics::addChartPoint, SACoreSoftMacro::calBoundaryPenalty, SACoreSoftMacro::calFixedMacrosPenalty, SACoreSoftMacro::calNotchPenalty, SACoreSoftMacro::calSoftBlockagePenalty, SACoreSoftMacro::restoreState, calFencePenalty, calGuidancePenalty, calOutlinePenalty, calWirelength, getMacros
- `ed437d709b` mpl: rename overlap_penalty back to penalty in calGuidance — calGuidancePenalty
- `8203065275` mpl: tests for penalties
- `59426f7d7c` clang-format — class TestSACorePenalties : public MplTest
- `059ae097b5` clang-tidy — Graphics::report

### gpl (9)
- `9dacff1e24` bazel: keep layering_check on for gpl fft_gpu_test
- `86dfa64051` web: a script view for gui:: commands with no Qt window — GraphicsImpl::gifEnd, GraphicsImpl::saveLabeledImageImpl
- `1e2d339519` gpl: decide incremental phase 2 and report reverts from the saved snapshot — NesterovPlace::isDiverged, NesterovPlace::runTimingDriven, NesterovPlace::updateNextIter, Replace::doIncrementalPlace, class NesterovPlace
- `fb67fcfb4b` gpl: start each Nesterov run without an earlier run's min hpwl — NesterovPlace::doNesterovPlace, NesterovPlace::reset
- `0e122eb041` gpl: start the incremental penalty guard from the restored overflow — NesterovPlace::doNesterovPlace
- `88d6c64e04` gpl: include the header providing PlaceResult in nesterovPlace.cpp
- `6680dd6445` gpl: weight predicted clock leaf nets in -power_driven — NesterovBaseCommon::getWireLengthGradientWA, NesterovBaseCommon::prepareDeviceWlGradients, NesterovBaseCommon::updateWireLengthForceWA_native, NesterovPlace::doNesterovPlace, NesterovPlace::runTimingDriven, NesterovPlaceVars::NesterovPlaceVars, PlaceOptions::validate, PowerBase::PowerBase, PowerBase::inDbITermDestroy, PowerBase::setPowerNetWeights, Replace::Replace, Replace::initNesterovPlace …
- `bb93259f12` gpl: pass the cts argument to Replace in the newer tests — class KnownAnswerTest : public tst::Fixture, class MetamorphicTest : public tst::Fixture, class NesterovPlaceTest : public tst::Fixture, class PlaceResultTest : public tst::Fixture
- `aeb81c8d98` gpl: test the clock leaf nets of a clustered clock — TEST_F, class NesterovBaseCommon

### odb (9)
- `1c0ea0a779` odb: LEF parser stores LEF58_ENCLOSURETABLE instead of discarding it — TEST_F, class lefTechLayerCutEnclosureTableRuleParser, lefTechLayerCutEnclosureTableRuleParser::checkCutClass, lefTechLayerCutEnclosureTableRuleParser::parse
- `ca80d01086` odb: use std::ranges::find in dbGroup net removal loops — dbGroup::addGroundNet, dbGroup::addPowerNet, dbGroup::removeNet
- `4f14f8121b` odb: scope iterators to their if/else blocks in dbGroup net methods — dbGroup::addGroundNet, dbGroup::addPowerNet, dbGroup::removeNet
- `b229a21bc4` odb: plumbing of the enclosure table property — TEST_F, lefTechLayerCutEnclosureTableRuleParser::setCutClass, lefTechLayerCutEnclosureTableRuleParser::setWidth
- `44d0f6d464` odb: read all VOLTAGESPACING statements in LEF58_VOLTAGESPACING — TEST_F, filegroup, namespace odb, parseRule
- `74323c4e07` odb: add warning to inform the user that LEF58_VOLTAGESPACING is not currently used — TEST_F, class lefTechLayerVoltageSpacing, class lefinReader, lefinReader::init, lefinReader::layer, lefinReader::lefinReader, lefinReader::readLefInner, parseRule
- `03e0c814d5` odb: read all SPACINGTABLE statements in LEF58_SPACINGTABLE — TEST_F, addSpacing, class lefTechLayerSpacingTablePrlParser, filegroup, parse
- `ca010e2968` formatting — parse
- `80912c2b22` clang-tidy — lefTechLayerCutEnclosureTableRuleParser::parse, lefTechLayerCutEnclosureTableRuleParser::setWidth

### syn (7)
- `f5cfb1003d` syn: Add missing call to setup diagnostics — elaborateImpl
- `194687cd30` syn: Update for sv-elab dropping `ir::Const` — BackendGraphBuilder::Unop, BackendGraphBuilder::add_write_port, BackendGraphBuilder::connect, class BackendGraphBuilder : public BackendGraphBuilderBase, class NetProxy, struct Net, struct Value
- `4527ef9fe2` syn: Drop redundant constant folding layer — BackendGraphBuilder::Biop, BackendGraphBuilder::Unop, BackendGraphBuilder::fromBundle
- `d992836b60` syn: Drop test after error handling changes upstream — TEST_F
- `6a54c6e27d` syn: Add stub for SR DFF instantiation — BackendGraphBuilder::add_aldffe, class BackendGraphBuilder : public BackendGraphBuilderBase
- `f76daf3fd9` syn: Reserve result in advance — struct Value
- `05f5c81f30` syn: Add missing includes flagged by clang-tidy

### drt (6)
- `0a65a81f8c` drt: ingest LEF58_ENCLOSURETABLE rules into a per-layer constraint list — class frLayer, class frLef58KeepOutZoneConstraint : public frConstraint, io::Parser::setCutLayerProperties
- `1783752c43` drt: branch-free grid direction helpers — FlexGridGraph::getNextGrid, class FlexGridGraph
- `97e8a44f43` drt: branch-free from review — class FlexGridGraph
- `91e2e152fa` drt: keep layer maps valid during grid initialization — FlexGridGraph::initEdges
- `b401d5cdf6` odb/drt: plumbing from odb to frLayer — frConstraint::getViolName, io::Parser::setCutLayerProperties
- `994b32924c` drt: print block and master terms instead of recursing

### cts (3)
- `02b4223795` cts: add predictSinkClusters on the CTS sink clustering path — HTreeBuilder::initSinkRegion, HTreeBuilder::legalize, HTreeBuilder::legalizeOneBuffer, HTreeBuilder::preSinkClustering, TechChar::initCharacterization, TechChar::trimSortBufferList, TritonCTS::addClockSinks, TritonCTS::checkCharacterization, TritonCTS::initClockTreeForMacrosAndRegs, TritonCTS::setBufferList, class HTreeBuilder : public TreeBuilder, class TechChar …
- `da2a7746f6` cts: drop the else after logger error in initSinkBufferInputCap — TechChar::initSinkBufferInputCap
- `44ada3a5ba` cts: set block_ before predicting sink clusters — TritonCTS::setupSinkClustering

### cut (3)
- `594d569f1d` cut: Test endpoint on combinational cell — TEST_F, class AbcTest : public tst::Fixture
- `5a42ad74ec` cut: Fix handling of endpoints on combinational cells — GetConstantVertexIfExists, LogicExtractorFactory::AddMissingVertices, LogicExtractorFactory::BuildLogicCut, LogicExtractorFactory::GetCutInstances, LogicExtractorFactory::GetCutVertices, LogicExtractorFactory::GetPrimaryOutputs, class LogicExtractorFactory
- `44e2cd3e4c` cut: Add instance null check in IsSupportedByAbc() — LogicExtractorFactory::IsSupportedByAbc

### grt (3)
- `1b2964d0ef` grt: unify initial routing storage in Steiner trees — FastRouteCore::addNet, FastRouteCore::clear, FastRouteCore::clearNets, FastRouteCore::coeffADJ, FastRouteCore::copyStTree, FastRouteCore::fluteCongest, FastRouteCore::gen_brk_RSMT, FastRouteCore::run, class FastRouteCore, namespace grt
- `0fdf219c4f` grt: clarify initial routing contracts and diagnostics — FastRouteCore::copyStTree, FastRouteCore::gen_brk_RSMT, FastRouteCore::netCongestion, FastRouteCore::run, class FastRouteCore
- `c6ab4d87c7` grt: connect pad pins at their core-facing edge — CUGR::restoreNetRoute, GRNet::GRNet, GlobalRouter::findOnGridPositions, GlobalRouter::findPinAccessPointPositions, GlobalRouter::findPins, GridGraph::findODBAccessPoints, GridGraph::selectAccessPoint, GridGraph::selectAccessPoints, Pin::Pin, Pin::determineEdge, class GRNet, class Pin …

### OpenRoad.cc (2)
- `92994ab106` ram: integrate OpenSTA for timing and power reporting — OpenRoad::init
- `6680dd6445` gpl: weight predicted clock leaf nets in -power_driven — OpenRoad::init

### dbSta (2)
- `fe8530b208` rsz, dbSta: fix repair_clock_inverters crash on hierarchical netlists — dbNetwork::makeNet
- `fbda896123` rsz: Preserve hierarchical clock connections when cloning inverters — dbNetwork::makeNet

### gui (2)
- `92dad569ad` gui: give every build the gui:: commands — Gui::init, Gui::requestUserInput, class QtGuiBackend : public GuiBackend, else, enabled, fit, initGui, package, set, trigger_action
- `86dfa64051` web: a script view for gui:: commands with no Qt window — DisplayControls::checkControlByPath, check_display_controls, class DisplayControls : public QDockWidget,, class QtGuiBackend : public GuiBackend, clear_highlights, design_created, filegroup, namespace std, package, proc gif_header, proc png_size, save_display_controls …

### dpl (1)
- `c0e87a7cab` dpl: negotiation, fixes for diamond recoveries, — NegotiationLegalizer::diamondRecovery, NegotiationLegalizer::runNegotiation, NegotiationLegalizer::sortByNegotiationOrder, Opendp::detailedPlacement, class NegotiationLegalizer

### tst (1)
- `e9fd614481` web: launch the browser without a shell — namespace tst

## OpenSTA

- `7a8e88381` power: remove 1/slew activity limit
- `a01ddbf45` power: recalculate instance power after delay changes
- `4a7cdc030` power: limit propagated activity without clocks
- `58b6e7ae9` power: use clock gate test enable in gated clock activity
- `7385c5173` power: fix clock gate test pin review findings
- `9b2492cd9` power: fix leakage when conditions with output pins
- `99ef3accb` power: fix when condition review findings
- `98509c1ac` search: filteredEndpoints asks isEndpoint on every thread
- `05115c27c` search: delete a filter's own tags and tag groups, not scan for them
- `751e7da74` search: a thread caches the tag groups it finds
- `1b9c2faa8` write_timing_model: visit an input's path ends on every thread
- `9bf652d62` sdc: path delay -to tested by hash before the -to's ordered sets
- `ad655089e` sdc: an edited exception's -to objects are hashed again
- `763ae57cf` search: filter tags are deleted in the order they were listed
- `d6679a92f` search: a thread collects its filtered arrivals, Search adds them after the visit
- `38e662aa7` search: tag groups in shards, each with a lock of its own
- `d2228d970` search: a const tagGroupShard, so reportTagGroups needs no const_cast
- `3c86125a7` power: clamp test enable duty to [0, 1]
- `618fc25f6` power: fix when condition output substitution order and constants
- `ebc4dd5c7` sim: evaluate clock gates again when a test pin driver changes
- `f11da74c6` power: recompute activities after unset_case_analysis
- `69f33125c` power: fix review findings in when conditions and clock gate test pins
- `347bb3f3c` power: clarify clock gate enable comments
- `667a482c8` search: report_clock_skew -clocks sets clks instead of printing it
- `99403862e` power: keep the 1/slew limit and invalidate power through the observer
- `7e29a7a89` power: remove the fork markers from the power fixes
- `b5c7de26e` power: review follow-ups on the clock gate test pin and the slew limit
- `9514037fb` power: skip the 1/slew limit for infinite slews

## Pull requests updated this week (100 of 170, most recent first)

- #12505 [open] web: keep newlines in the Tcl console input
- #12504 [open] web: keep browser requests off the db while a console command runs
- #12502 [open] drt: honor TWOSIDES in end-of-line spacing checks
- #12501 [merged] odb: fix journal undo and redo for nets and parasitics
- #12500 [merged] odb: record journal entries with one dbJournal::record call
- #12499 [merged] odb: make read-only db.h methods const
- #12460 [open] rsz: Fix driver sizing regressions in fully_rebuffer
- #12304 [open] ret: add new retiming command
- #12376 [merged] rsz: repair_timing -path_group takes a group the SDC defines
- #12482 [closed] test: PR description image embedding test (do not merge)
- #12453 [open] dpl: shrink Pixel from 48B to 16B and flatten Grid::pixels_
- #12491 [open] gpl: end on Nesterov's iterate, not on its look-ahead
- #12498 [merged] dpl: remove NegotiationLegalizer friend of Opendp
- #12497 [merged] dpl: address design-smell findings
- #11712 [open] Web GUI: replace Leaflet with deck.gl in the layout viewer
- #12496 [open] dpl: fix check blocked layers
- #11793 [open] ram: replaced current decoder with hierarchical decoder
- #12465 [merged] grt: skip unconstrained non-clock nets in incremental resistance-aware 3D maze
- #12492 [open] gpl: inline the GCell accessors
- #12478 [open] build(deps): bump the python group across 1 directory with 17 updates
- #12495 [open] build(deps): bump the actions group across 1 directory with 3 updates
- #12471 [closed] build(deps): bump actions/create-github-app-token from 3.3.0 to 3.4.0 in the actions group across 1 directory
- #12331 [open] build(deps): bump the npm group across 2 directories with 2 updates
- #12494 [open] test: repair timing after global route in the flow tests
- #12486 [merged] dft: refactor scan_opt helpers found by the design-smells audit
- #12487 [merged] design-smells skill: run clang-tidy after applying refactorings
- #12493 [open] est: let makeWireParasitic estimate a clock net
- #12355 [open] web: fix Open/Save DB paths and show the server's host in file dialogs
- #12323 [open] drt: keep a pin's truncated end when merge_commit merges overlapping segments
- #12439 [merged] grt: track Graph2D used-grid bit on Edge, tile grid setup, skip unused 3D NDR caps
- #12180 [open] rsz: add repair_power (VT-swap power recovery and -vt_budget)
- #12490 [open] gpl, dpl: place around the OVERLAP outline of rectilinear blocks
- #12489 [open] cts: add set_cts_latency_offset to clock a sink later or earlier on purpose
- #12488 [open] grt: add global_route -unguided_only to route only nets without guides
- #12476 [open] grt: initialize incremental routing from ODB guides before ECO edits
- #12484 [merged] cut: split long functions and report blif read errors
- #12481 [merged] cgt: honor -dump_dir, deduplicate gate condition candidates, fix build timer
- #12485 [open] dbSta: check_ip warns on LEF pins with no Liberty timing arcs
- #12475 [open] drt: keep pin access across same-geometry master swaps
- #12427 [open] gpl: weight the diagonal Jacobi wirelength preconditioner by net weights
- #12480 [merged] cgt: refactor ClockGating::Impl::run and network builders
- #12479 [merged] ant: remove duplication found by the design-smells audit
- #11945 [open] web: draw overlays once per saved image, with selection and highlight groups
- #12477 [merged] mpl: split SA core files by responsibility and rename to SACore*
- #12472 [closed] build(deps): bump the python group across 1 directory with 15 updates
- #12470 [open] docs: explain regression tests and debugging workflows
- #12463 [merged] docs: explain regression tests and debugging workflows
- #12438 [open] grt: add admissible 3D A* heuristic and sparse distance reset
- #12415 [merged] gpl: write placed cells back at the center gpl placed them
- #12345 [merged] drt: extract access point translation
- #11946 [open] web: DRC markers in saved images
- #12474 [merged] Add design-smells agent skill
- #12076 [open] par: account for cut delay in timing-aware refinement
- #12292 [open] odb: preserve EXCEPTPGNET in DEF blockages
- #12447 [merged] mpl: clean up SimulatedAnnealingCore and speed up restoreState()
- #11872 [open] rsz: repair_timing keeps the estimated parasitics source
- #12433 [open] gpl: renaming for clarity
- #12468 [merged] dpl: make the grid in legalCellPos when it has no pixels
- #12464 [open] Use direct @openroad-pip//<pkg> labels instead of loading requirements.bzl
- #12394 [merged] dft, gpl: keep SDC constraints when scan_replace and cluster_flops re…
- #11440 [open] Use Kokkos instead of OpenMP
- #12452 [open] build(bazel): unify --force_pic and accept optional bazelrc secret in Dockerfile
- #12353 [open] cts: clustering's min-cost flow costs are int64_t
- #12442 [open] gpl: skip nets/pins in getUniformTargetDensity and use row-major fillSiteRect
- #12374 [closed] gui: service Tcl's event queue while Qt runs the main loop
- #12437 [open] rsz: repair_tie_fanout option reporting
- #12457 [merged] rsz: compute repairNetWire split length in double without subtraction
- #12260 [open] drt: Support two WITHIN values for LEF58 ADJACENTCUTS
- #12450 [merged] grt: replace CUGR res-aware routing with a criticality-weighted delay cost
- #12400 [open] rsz: report at most the requested number of long wires
- #12406 [open] drt: Fix 6 crashes/errors observed during detail_route
- #12404 [open] pex: accuracy of ends, pads and pins against the field solver
- #12397 [merged] gpl: replace BiCGSTAB with double-prec ConjugateGradient in InitialPlace
- #12440 [closed] rsz, grt, est: unblock RerouteMove for res-aware nets and fix guide-restore parasitic invalidation
- #11556 [open] test: update script for easier test updating
- #12351 [merged] cts: connect every sink when two share a location
- #12473 [open] web, fsv: add interactive 2D field solver panel
- #12456 [open] agents: add test-pr skill
- #11944 [merged] web: save_image renders the script view
- #12183 [open] Web GUI: time out stalled connections, cap them, and bound max_paths
- #12455 [closed] build(deps): bump the python group across 1 directory with 12 updates
- #12424 [open] bazel: write the version into every local OpenROAD build
- #12041 [open] Slack histogram: count each endpoint once across path groups
- #12024 [open] Web: rebuild heat maps when an option changes
- #12395 [open] gpl: keep cluster_flops from mixing reset polarities
- #12469 [open] dpl: re-place ripped-up cells in id order
- #11921 [open] test: make ./regression -R select Bazel tests
- #12467 [open] drt: anchor GC patch wires on the patch layer
- #12387 [merged] ord: free the Verilog network's instance tree after link_design
- #12448 [open] dpl: Size CELLROW edges by the cell's rows, not the grid
- #12365 [open] syn: L-IR modules, designs, builder and well-formed checker
- #12368 [open] rsz: move fully_rebuffer toward min-delay buffering
- #12384 [merged] fix(web): size detached tables from their own font size
- #12461 [open] odb: fix write_def syntax and formatting for coloured routing RECT
- #12466 [open] Update clang-format to 23.1.5 and platformdirs to 4.14.7
- #12329 [merged] rsz: placement density api for pnr-aware
- #12429 [merged] build(deps): bump actions/setup-java from 6.2.0 to 6.3.0 in the actions group across 1 directory
- #12172 [merged] grt: unify initial routing storage in Steiner trees
- #12459 [closed] grt: use persistent sparse d1_3D_ reset in FastRoute 3D maze routing
- #12390 [open] Flatten structure of dst: no src/ and include/ subdirectory anymore.

## Issues updated this week (31)

- #11340 [open] web: Rendering and navigation are glitchy
- #12503 [open] web: viewer crashes when tiles are drawn while a console command changes the db
- #12483 [open] Detailed routing fails with DRT-0073 for ANALOG_EN pins on sky130_fd_io__top_gpiov2 GPIO pads
- #12340 [closed] drt: checkConnectivity's "Objs not visited" list leaves out unreached pins
- #11016 [open] RCX logs should be enhanced
- #4872 [open] Create an IP Checker Utility
- #7042 [open] bazel: make use of filegroups and don't rely on symbolic links
- #10409 [open] bazel: Multiple targets using the same source or exporting the same header.
- #11022 [open] Journaling/Undo for inter-chip parasitics
- #3605 [closed] check_placement should generate a loadable error file
- #12378 [open] RFC: `openroad -backing_file <filestem>`: paging space the job brings with it, no root needed
- #12446 [open] `repair_antennas` undoes mirroring of unrelated cells
- #12462 [open] Bazel build fails on branch 26Q4 due to a SHA-256 mismatch when downloading sv-lang
- #12170 [closed] rsz: repairNetWire wire-split length computed in float cancels to 0 for weak drivers (loops on 26Q1, RSZ-0170 on master)
- #11265 [open] Fixed Ram Generation.
- #12414 [closed] CI: odb generated code fails Clang-Tidy-Bazel (C-style casts) but cannot be edited
- #11926 [closed] LEF58_SPACINGTABLE with a SAMEMASK table and the normal table in one property is dropped (and how SAMEMASK is handled)
- #12250 [closed] repair_clock_inverters segfaults when a clock inverter's output pin carries a dbModNet (hierarchical flow)
- #12338 [closed] drt: operator<<(frBlockObject) recurses forever on a block or master term, so checkConnectivity hangs instead of reporting DRT-0206
- #12449 [open] check_drc interpretation of EXCEPTEOL clause of CORNERSPACING is incorrect
- #12171 [closed] grt: pad pin with shapes on several layers gets its connection on the bond-pad layer; port on the pad pin is routed as a separate pin
- #12444 [closed] 论文问题提问
- #11476 [open] request to change policy: only pr-merge votes with a green checkmark
- #12135 [open] More robust CI: turn off Read the Docs pull request builds; //docs:sphinx_build_test covers them
- #12191 [open] drt: min-area patch owner search compares the origin-relative patch box with absolute shapes, so patches are dropped
- #11670 [closed] CTS: Change buffering strategy
- #4656 [closed] Add "useful skew" optimizations to CTS
- #12262 [closed] dpl: make diamond recovery more informative, and call it when phase 2 reachs max iterations.
- #11925 [closed] LEF58_VOLTAGESPACING with several statements in one property is dropped
- #11488 [open] Convert ORFS save_images.tcl from the Qt GUI to the web viewer
- #12416 [open] Clock tree vizualizer UI

