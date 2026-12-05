# Upstream OpenROAD — weekly digest 2026-12-05

- Pinned: `f11b4276ba23` · master: `a023fb9c290a` · 851 commits ahead (851 listed, 552 non-merge)
- OpenSTA submodule: `4e6ff5447` → `c332bedee` (96 commits)
- Window for pull requests and issues: updated since 2026-11-28
- Coverage warning: 63c4cfb238: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 025ef1297e: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 8feb2a3b31: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: f270037059: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: bb751a8e7a: 35 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: bcc575f2bd: 3 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: c5e96a5ec8: 3 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 375be118bf: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: fa557c5c22: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 7260f44dad: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 2eba2da6a4: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: commit details stopped at 402 of 552 (HTTP 502)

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
| rsz | `92a03a3f05` | rsz: repair_timing keeps the estimated parasitics source | repair_timing_routed_db.ok |
| odb | `1c0ea0a779` | odb: LEF parser stores LEF58_ENCLOSURETABLE instead of discarding it | write_lef_and_def.lefok |
| ram | `2fb642d40e` | ram: update golden files after merging upstream master | make_7x7_2r1w_nangate45.ok, make_7x7_nangate45.ok, make_8x8_2r1w_sky130.ok, make_8x8_sky130.ok |
| dpl | `24e15c3aa9` | dpl: before the search, say when no search can legalize the placement | fragmented_row03.ok, report_failures.ok |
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
| dpl | `612af8b606` | dpl: count already-placed movable cells in the window-supply check | fragmented_row03.ok, report_failures.ok |
| rsz | `e17ea76401` | rsz: Guard clock inverter cloning and normalize clone names | repair_clk_inverters10_floating.ok, repair_clk_inverters8_hier.ok, repair_clk_inverters9_flat_link.ok |
| rsz | `b72407df4e` | rsz: Warn when clock inverter repair skips a protected load | repair_clk_inverters6_hier.ok |
| dpl | `c0e87a7cab` | dpl: negotiation, fixes for diamond recoveries, | cell_on_block2.ok, fragmented_row03.ok, report_failures.ok |
| rsz | `48b32218d8` | rsz: Warn about changed hierarchical clock polarity | repair_clk_inverters11_hier_sdc.ok, repair_clk_inverters2_hier.ok, repair_clk_inverters3_hier.ok, repair_clk_inverters4_hier.ok, repair_clk_inverters5_hier.ok |
| rsz | `af4cfbab2d` | statetable H/L rows, capture-register VT swap, clock load-slew limits | repair_design6.ok, repair_setup_path2.ok, repair_wire1.ok, repair_wire10.ok |
| odb | `efb7cd31cd` | odb: preserve EXCEPTPGNET in DEF blockages | create_obstruction.defok |
| rsz | `6e29f83622` | rsz: test repair_timing on a routed DEF in one session | repair_timing_routed_db.ok |
| rsz | `d11465df27` | rsz: unlock drivers in buffer_varying_lengths_size_driver | buffer_varying_lengths_size_driver.ok |
| rsz | `d2b5ac2f03` | rsz: check every driver input before upsizing in rebuffer | rebuffer_size_driver.ok, rebuffer_size_driver_guards.ok |
| rsz | `d5b0fa648d` | rsz: aim driver sizing at the best reachable slack on failing paths | buffer_varying_lengths_size_driver.ok, rebuffer_size_driver.ok, rebuffer_size_driver_guards.ok |
| rsz | `9543841cc7` | rsz: offer trees without their first buffer to driver sizing | buffer_varying_lengths_size_driver.ok |
| rsz | `e2886ad85e` | rsz: apply the sizing leakage limit to the whole net in rebuffer | buffer_varying_lengths_size_driver.ok |
| rsz | `8458442382` | rsz: add asap7 buffer_varying_lengths tests | buffer_varying_lengths_asap7.ok, buffer_varying_lengths_asap7_size_driver.ok |
| odb | `74323c4e07` | odb: add warning to inform the user that LEF58_VOLTAGESPACING is not currently used | create_sboxes.ok, def_parser.ok, dont_touch.ok, dump_nets.ok, dump_via_rules.ok, dump_vias.ok +14 |
| rsz | `47b9f71712` | rsz: classify register outputs by arcs; capture VT sweep for PARALLEL_EVAL | repair_setup_dont_touch_sizeup.ok, repair_setup_invalid_phase.ok, repair_setup_parallel_eval.ok, repair_setup_parallel_eval_all_moves.ok, repair_setup_parallel_eval_default_sequence.ok, repair_setup_parallel_eval_effort.ok +9 |
| gpl | `eaac7e3bb6` | rsz: no area-recovery relaxation near the worst slack in rebuffer | simple01-td-repair.defok, simple01-td-repair.ok, simple01-td-scan-net.ok, simple01-vcts-clamp.ok |
| rsz | `eaac7e3bb6` | rsz: no area-recovery relaxation near the worst slack in rebuffer | buffer_varying_lengths.ok, buffer_varying_lengths_asap7.ok, buffer_varying_lengths_asap7_size_driver.ok |
| rsz | `812759d9b2` | rsz: offer evenly spaced chains on long wires in rebuffer | buffer_varying_lengths.ok, buffer_varying_lengths_asap7.ok, buffer_varying_lengths_asap7_size_driver.ok, buffer_varying_lengths_size_driver.ok, clone_flat.ok, clone_flat_out.vok +9 |
| rsz | `df66bdeca1` | rsz: plan rebuffer trees for each driver cell on failing paths | buffer_varying_lengths_asap7_size_driver.ok, buffer_varying_lengths_size_driver.ok |
| dbSta | `41eeaa86f7` | dbSta: keep top port order stable across read_db for late bterms | top_port_order_read_db.ok |
| (top) | `717f9322ee` | dft: update verilog golden for stable top port order | scan_architect_register_bank_no_clock_mix_sky130.vok |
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
| (top) | `23ca200f1b` | dpl: window supply and demand as areas, for rows of mixed height | fragmented_row03.ok, report_failures.ok |
| (top) | `1bc0c4bf1f` | grt: keep covered ports on their pin's position after guide reload | pad_pin_edge_odb_roundtrip.ok |
| (top) | `c184b0b12d` | odb: remove ODB-1222 voltage spacing warning | create_sboxes.ok, def_parser.ok, dont_touch.ok, dump_nets.ok, dump_via_rules.ok, dump_vias.ok +14 |
| (top) | `bb0ffac698` | dft, gpl: keep SDC constraints when scan_replace and cluster_flops replace flops | scan_replace_sdc_sky130.ok, mbff_sdc.ok |
| (top) | `573eee411d` | grt: test pads on every edge and CUGR guide restore | pad_pin_edge.ok, pad_pin_edge_cugr.ok, pad_pin_edge_odb_roundtrip.ok, pad_pin_edge_restore_cugr.guideok, pad_pin_edge_restore_cugr.ok |
| (top) | `4982f3432c` | rework InitialPlace solver to avoid singular matrix | convergence01.defok, convergence01.ok, region01.ok, simple01-rd.defok, simple01-rd.ok, simple01-td-net-percentage.defok +22 |
| (top) | `5d2a257fd5` | rsz: Refresh goldens after the second master merge | repair_setup_path1.ok, repair_setup_path11.ok, repair_setup_path16.ok, repair_setup_path19.ok |
| (top) | `82b4d65412` | rsz: CRIT_VT_SWAP under an SDC path group swaps only the group's paths | repair_timing_path_group7.ok |
| (top) | `3337edf0ea` | gpl: spread movable cells that start at the same location | region01.defok, region01.ok |
| (top) | `81919c20e6` | gpl: spread only stacked cells with identical pins | region01.defok, region01.ok |
| (top) | `8feb2a3b31` | gpl: weight the diagonal Jacobi wirelength preconditioner by net weights | convergence01.defok, convergence01.ok, simple01-td-net-percentage.defok, simple01-td-net-percentage.ok, simple01-td-repair.defok, simple01-td-repair.ok +11 |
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
| (top) | `951f0efc4e` | rsz: update repair_timing_routed_db golden after master merge | repair_timing_routed_db.ok |
| (top) | `ed8dd24148` | regolden regressions | aes_asap7_vdd.ok, gcd_all_vss-em.rptok, gcd_em_test_vdd-em.rptok |
| (top) | `a6c390dec1` | rsz: address PR review (preamble, dead code, comments, goldens) | repair_setup_capture_vt_parallel_eval.ok, repair_setup_crit_vt_capture.ok, repair_setup_dont_touch_sizeup.ok, repair_setup_parallel_eval.ok, repair_setup_parallel_eval_all_moves.ok, repair_setup_parallel_eval_default_sequence.ok +12 |
| (top) | `d55ef21b59` | grt: renumber CUGR's two new messages to avoid duplicate IDs | resistance_aware_cugr.ok |
| (top) | `1f8ce77b27` | grt: let a new net inherit CUGR criticality from the net it was split from | incremental_repair_cugr.ok |
| (top) | `af6955c41e` | rsz: legalize moved cells on a detail-routed design | repair_timing_routed_db.ok |
| (top) | `fa557c5c22` | grt, est: fix CUGR delay-cost loads on detours and per-scene RC fallback | pin_access_fallback_cugr.guideok, pin_access_fallback_cugr.ok |
| (top) | `33d5918f87` | dpl: make the grid in legalCellPos when it has no pixels | insert_buffer_grt.ok |
| (top) | `14c129dbeb` | grt: gate CUGR timing on SDC clocks and use port drive and load | est_rc_cugr1.ok, global_route_above_max_layer_cugr.guideok, global_route_above_max_layer_cugr.ok, incremental_deleted_net.ok, incremental_repair_cugr.ok, remove_buffers1_cugr.ok +24 |
| (top) | `d2ab708bb0` | rsz: compute repairNetWire split length in double without subtraction | repair_clk_nets1.ok |
| (top) | `df182be9a8` | rsz: -path_group docs and RSZ-0227 name SDC group_path groups | repair_timing_path_group1.ok |
| (top) | `7260f44dad` | cgt: honor -dump_dir, deduplicate gate condition candidates, fix build timer | aes_nangate45.ok, aes_nangate45_gated.vok, countdown_asap7.ok, countdown_asap7_gated.vok, ibex_sky130hd.ok, ibex_sky130hd_gated.vok |
| (top) | `a5cefc40c0` | dpl: check blocked layers at a cell's real position | check_offrow_block_blocked_layers.ok |
| (top) | `2eba2da6a4` | gpl: regenerate timing-driven goldens after master merge | convergence01.defok, convergence01.ok, simple01-td-net-percentage.defok, simple01-td-net-percentage.ok, simple01-td-repair.defok, simple01-td-repair.ok +11 |
| (top) | `cdd6ba4b96` | cut: split long functions and hide file-local helpers | blif_reader_const.def.ok |
| (top) | `60a51a44db` | cut: report blif read errors instead of crashing or dropping drivers | blif_reader_no_tie.ok |

## Build configuration (compiler flags, toolchain)

- `f76bef9c40` Prefetch sv-elab changes via git — MODULE.bazel
- `4da253329f` bazel: share module Tcl documentation checks — bazel/man_tcl_checker.bzl
- `9d39544a3e` syn: Test building with sv-elab head — MODULE.bazel
- `13424951f7` Get new sv-elab via BCR — MODULE.bazel
- `f621bf987e` Re-lint bazelware — MODULE.bazel

## Commits by module (functions from the diff hunk headers)

### (top) (249)
- `55f7e16163` test: update script for easier test updating
- `8f1c47aa85` test: harden bazel_save.sh per review — restore_mode
- `f0d6a64cab` test: didcated behavior for symlink
- `86dfa64051` web: a script view for gui:: commands with no Qt window — regression_test
- `77a3aa995e` test: accept one antenna error on ibex_sky130hs
- `af4cfbab2d` statetable H/L rows, capture-register VT swap, clock load-slew limits
- `f76bef9c40` Prefetch sv-elab changes via git — bazel_dep
- `b14893bbff` Update MODULE.bazel.lock
- `33c418f4e9` web: move four script view messages off master's WEB-128..131 — ScriptView::check, ScriptView::frame, ScriptView::setDisplayControlColor, TEST_F
- `eb0e8d4780` Update OpenSTA to master
- `717f9322ee` dft: update verilog golden for stable top port order — top
- `513c07bb69` web: reserve the group list in the stacked slack histogram — TimingReport::getSlackHistogram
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
- `d52f3ac316` dpl: extra.lef path in IncrementalWindowSupplyTest after the openroad/ rename — class IncrementalWindowSupplyTest : public WindowSupplyTest
- `783a3a262d` cts: connect every sink when two share a location — HTreeBuilder::computeBranchingPoints, HTreeBuilder::createClockSubNets, HTreeBuilder::initSinkRegion, HTreeBuilder::initTopLevelSinks, HTreeBuilder::legalizeOneBuffer, HTreeBuilder::plotHTree, HTreeBuilder::preSinkClustering, class HTreeBuilder : public TreeBuilder
- `0438fc3e11` cts: a location with no sink is an error, not an empty vector's front — HTreeBuilder::initSecondLevelSinks, HTreeBuilder::plotHTree
- `a4551a546f` rsz: Clarify SDC removal guard name — Resizer::canRemoveBuffer, Resizer::cloneClkInverter, Resizer::removeBufferKeepsOutputNet, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `ac8747d354` web: quote the path the Open/Save DB dialog passes to Tcl — computeScaleBar, describe, showPathDialog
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
- `d496ebf522` dbSta: place only late bterm ports before the bus ports — class dbNetwork : public ConcreteNetwork, dbNetwork::makeTopCell, dbStaCbk::inDbBTermCreate
- `a144cbb383` build(deps): bump the npm group across 2 directories with 2 updates
- `fea4e49812` mpl: update SA penalties tests — TEST_F
- `9ed1f18761` rsz: Reset VT library data on dont_use changes — Resizer::delayEstimatorNames, Resizer::findBuffers, Resizer::getBufferList, Resizer::resetDontUse, Resizer::setDontUse, class Resizer : public sta::dbStaState, public sta::dbNetwor, getCommonLength
- `c5b3db8067` rsz: Leave cells without implant layers out of VT categories — Resizer::cellVTType, Resizer::getBufferList, Resizer::getVTEquivCells, TEST_F
- `6bfacbfdfb` rsz: Add trailing commas to unclassified VTCategory initializers — Resizer::cellVTType
- `17144a7187` syn: L-IR modules, designs, builder and well-formed checker
- `b9224dfa2f` pdn: filter conditional cut rules and scope fixed vias — Connect::populateGenerateRules, Connect::populateTechVias, TEST_F, ViaGenerator::getCutMinimumEnclosureRules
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
- `4c770c71b2` fix(web): keep the netlistsvg overrides in the web lock
- `3e00562b94` fix(web): size detached tables from their own font size — textColumnWidths
- `bfa31cc823` fix(web): use only a px inline font size for detached tables — textColumnWidths
- `1df36bc6d5` gpl, ppl: rename set/reset/report_place_config to *_placer_config — IOPlacer::getSettings, Replace::checkPlaceIosSupported, TEST_F, class PlaceIos : public tst::Fixture, class SlotGrid : public tst::Fixture, proc estimate_target_density, proc global_placement, proc place_config_block, proc place_pins, proc report_place_config, proc reset_place_config, proc set_place_config …
- `11e3c209f7` dpl: a cell already placed outside its window is not window demand — Opendp::checkWindowSupply, Opendp::diamondDPL, filegroup
- `23ca200f1b` dpl: window supply and demand as areas, for rows of mixed height — Opendp::checkWindowSupply, Opendp::diamondDPL, Opendp::reportWindowShortfalls, filegroup
- `d77d1399f8` dpl: state what keeps the window-supply check a proof — Opendp::diamondDPL
- `07789f7ac7` dpl: max cap for reporting failed instances — Opendp::detailedPlacement
- `68f409b6ff` ord: free the Verilog network's instance tree after link_design — OpenRoad::linkDesign
- `2d7eb1d499` Flatten structure of dst: no src/ and include/ subdirectory anymore. — cc_binary, messages_txt, package, tcl_encode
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
- `8feb2a3b31` gpl: weight the diagonal Jacobi wirelength preconditioner by net weights — HPWL, NesterovBase::commitCoordsToDeviceState, NesterovBaseCommon::NesterovBaseCommon, NesterovBaseCommon::fixPointers, NesterovBaseCommon::getWireLengthGradientPinWA, NesterovBaseCommon::rebuildDeviceState, NesterovDeviceContext::NesterovDeviceContext, NesterovDeviceContext::refreshCellDensityParams, NesterovPlace::runTimingDriven, PowerBase::setPowerNetWeights, Replace::initNesterovPlace, RouteBase::applyNetWeights …
- `d63f311de6` gpl: ignore single-pin nets when spreading stacked cells — NesterovBase::spreadStackedGCells, NesterovBase::updateDensityFieldBin, TEST_F, class NesterovBase
- `f270037059` gpl: write placed cells back at the center gpl placed them — HPWL, Instance::copyDbLocation, Instance::dbSetPlacementStatus, NesterovBaseCommon::updateDbGCells, TEST_F, class Instance
- `2dfe9a69d2` grt: error on -end_incremental without -start_incremental — GlobalRouter::startIncremental
- `f048711246` dft: move disables on renamed ports in scan_replace — ConnectPinsToNets, ReplaceCell
- `466cd81f6d` rsz: report an unknown repair_timing -sequence move as an error — repair_setup
- `37eb561714` ci: drop the BAZEL_CACHE_PASSWORD fallback from Bazel workflows
- `5e85c657b2` ci: run C++ formatting through the Bazel lint targets
- `1a26950ad5` odb: run the code generator through Bazel — _merge_files, blocks, main, preprocess_klass
- `77f93b5f8c` gpl: separate host preconditioner refresh from device net-weight sync — NesterovBaseCommon::fixPointers, NesterovBaseCommon::rebuildDeviceState, NesterovPlace::runTimingDriven, RouteBase::applyNetWeights, TEST_F, class NesterovBaseCommon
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
- `b3218b46fd` dbSta: keep -through exceptions live when reconnecting hierarchical nets — TEST_F, _dbBTerm::connectModNet, _dbBTerm::disconnectModNet, class dbBlockCallBackObj, class dbSta : public Sta, public odb::dbDatabaseObserver, class dbStaCbk : public odb::dbBlockCallBackObj, dbBTerm::connect, dbBTerm::disconnect, dbBTerm::getModNet, dbITerm::connect, dbITerm::disconnect, dbITerm::disconnectDbModNet …
- `eb704523d1` test: avoid GNU-only sed -i in regression_test.sh
- `7445bc6396` rsz: add blocked area to PlacementDensityGrid — PlacementDensityGrid::addBox, PlacementDensityGrid::build, PlacementDensityGrid::getDensity, PlacementDensityGrid::recordFor, PlacementDensityGrid::updateInst, Region, Resizer::reportPlacementDensity, TEST_F, class PlacementDensityGrid : public odb::dbBlockCallBackObj, class PlacementDensityGridTest : public tst::DbFixture, class Resizer : public sta::dbStaState, public sta::dbNetwor, struct PlacementDensity
- `a4362de3ae` rsz: report an unknown -sequence move from parseMoveSequence() — Resizer::moveTypeFromString, Resizer::setDebugGraphics, class Resizer : public sta::dbStaState, public sta::dbNetwor, repair_setup
- `406cc9a0cb` rsz: let callers release the placement density grid — Region, Resizer::maxArea, Resizer::reportPlacementDensity, TEST_F, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `51d7719633` rsz: make placement density queries const and add a point query — PlacementDensityGrid::binsCovering, PlacementDensityGrid::build, Resizer::makePlacementDensityGrid, Resizer::reportPlacementDensity, TEST_F, class PlacementDensityGrid : public odb::dbBlockCallBackObj, class PlacementDensityGridTest : public tst::DbFixture, class Resizer : public sta::dbStaState, public sta::dbNetwor, class dbPlacementStatus;, lineAtOrBelow, struct PlacementDensity
- `6fb4b7d9e1` rsz: handle missing routing layers and edge cases in density grid — PlacementDensityGrid::PlacementDensityGrid, PlacementDensityGrid::cellHolding, Resizer::maxArea, Resizer::reportPlacementDensity, TEST_F, class PlacementDensityGrid : public odb::dbBlockCallBackObj, class Resizer : public sta::dbStaState, public sta::dbNetwor, struct PlacementDensity
- `d424bdf7f0` rsz: warn that repair_timing -libraries is deprecated — proc repair_timing
- `c5e96a5ec8` grt: price CUGR's delay cost per edge that lacks headroom — GridGraph::getWireDelayCost, class GridGraph
- `ac4314ccbd` grt: keep a CUGR net's criticality when incremental routing rebuilds it — CUGR::restoreNetRoute, CUGR::updateNet
- `78f77587f4` odb: use C++ casts in the new modnet callback calls — _dbBTerm::connectModNet, _dbBTerm::disconnectModNet, dbBTerm::disconnect, dbITerm::disconnectDbModNet
- `9b551492e9` dbSta: preserve flat driver cache when detaching only a dbModNet — TEST_F, class dbNetwork : public ConcreteNetwork, dbNetwork::connectPinAfter, dbNetwork::disconnectPinBefore, dbStaCbk::inDbBTermPostConnectModNet, dbStaCbk::inDbITermPostConnectModNet, dbStaCbk::inDbModBTermPreDisconnect, dbStaCbk::inDbModITermPreDisconnect
- `951f0efc4e` rsz: update repair_timing_routed_db golden after master merge
- `302c749f04` update latest sta master
- `ed8dd24148` regolden regressions
- `2dbc567e5c` odb: fix LEF58_ENCLOSURE PARALLEL rule parsing — TEST_F, lefTechLayerCutEnclosureRuleParser::parseSubRule
- `d6e3b041d6` test: update after gpl change to intial placement
- `a6c390dec1` rsz: address PR review (preamble, dead code, comments, goldens) — D, RepairDesign::repairDriverSlew, SetupParallelEvalPolicy::start, TEST_F, class Resizer : public sta::dbStaState, public sta::dbNetwor, class SetupCritVtSwapPolicy : public SetupLegacyBase, class SetupHoldCheckCollector : public sta::PathEndVisitor, class TestResizerMtStatetable : public TestResizerMtSequenti, isRegisterOutput, registerOutputRejectName
- `4f1d966ea1` rsz: evaluate each tree and driver cell once in rebuffer sizing — Rebuffer::annotateLoadSlacks, Rebuffer::bestSlackWithDriver, Rebuffer::cellArcTiming, Rebuffer::chooseTreeAndDriver, Rebuffer::driverChoices, Rebuffer::netLeakage, Rebuffer::sizeDriverWithTree, class Rebuffer : public sta::dbStaState
- `b75716d218` rsz: plan rebuffer trees only for the fastest driver cell — Rebuffer::addTreesPlannedForDrivers, Rebuffer::sizeDriverWithTree, class Rebuffer : public sta::dbStaState
- `d1c36a62fc` gpl: pack Bin to 64B cache line, inline density hot path, skip filler WL gradients — Bin::addNonPlaceArea, Bin::setNonPlaceAreaUnscaled, BinGrid::getBins, BinGrid::setBinCnt, BinGrid::updateBinsGCellDensityArea, BinGrid::updateBinsNonPlaceArea, GPin::print, NesterovBase::fillFillerDensityGradients, NesterovBase::getDensityPreconditioner, NesterovBase::updateGCellCenterLocation, NesterovBase::writeGCellVectorsToCSV, NesterovBase::~NesterovBase …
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
- `d0afbb8213` gpl: satisfy clang-tidy widening and range-for checks in BinGrid — BinGrid::scatterDensityAreaInPlace, BinGrid::updateBinsGCellDensityArea
- `e34c4f3270` grt: add -congestion_only to global_route for fast 2D congestion estimation — FastRouteCore::getCongestionGrid, FastRouteCore::init3DEdges, FastRouteCore::run, GlobalRouter::configFastRoute, GlobalRouter::findRouting, GlobalRouter::finishGlobalRouting, GlobalRouter::globalRoute, GlobalRouter::initFastRoute, GlobalRouter::reportCongestion, GlobalRouter::saveCongestion, class FastRouteCore, class GlobalRouter …
- `77f61ae101` odb: stop the code generator when clang-format fails — _merge_files
- `726ce11e70` est: invalidate parasitics on ECO routing guide restore — OdbCallBack::inDbInstSwapMasterAfter, TEST_F, class OdbCallBack : public odb::dbBlockCallBackObj
- `bfee5259ae` grt: fail loudly on unwritable congestion report file and assert block_ — GlobalRouter::applyAdjustments, GlobalRouter::globalRoute, GlobalRouter::saveCongestion
- `68380edac1` grt: track Graph2D used-grid bit on Edge, tile grid setup, skip unused 3D NDR caps — FastRouteCore::addAdjustment, FastRouteCore::getMazeRouteNetOrder, FastRouteCore::init3DEdges, FastRouteCore::initEdgesCapacityPerLayer, FastRouteCore::newrouteZ, FastRouteCore::routeMonotonic, GlobalRouter::adjustTransitionLayers, GlobalRouter::computeUserLayerAdjustments, GlobalRouter::getCongestionNets, GlobalRouter::initFastRoute, GlobalRouter::setCapacities, Graph2D::addCap3D …
- `f43b8193ee` Don't use bash if we don't need it. — _hier_case_test_impl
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
- `b932dea71a` dpl: shrink Pixel from 48B to 16B and flatten Grid::pixels_ — Grid::erasePixel, Grid::examineRows, Grid::gridPixel, Grid::gridRoundY, Grid::gridWithin, Grid::markHopeless, Grid::paintCellPadding, Grid::visitDbRows, NegotiationLegalizer::buildGrid, NegotiationLegalizer::isCellLegal, NegotiationLegalizer::negotiationCost, NegotiationLegalizer::pushNegotiationPixels …
- `4c2113b4ad` dpl: assert the fixed-cell pixel index fits neg_pixels_ — NegotiationLegalizer::buildGrid
- `4f939bdcb3` dpl: keep the contiguous row height in one optional — Grid::clear, Grid::examineRows, Grid::gridRoundY, Grid::gridWithin, class Grid
- `dccd05a851` build(deps): bump actions/setup-java
- `6daa86e52a` ppl: add check to createSectionsPerConstraint also — IOPlacer::createSectionsPerConstraint
- `af6955c41e` rsz: legalize moved cells on a detail-routed design — Resizer::insertBufferPostProcess, Resizer::makeInstance, Resizer::recoverPower, Resizer::repairDesign, Resizer::repairHold, Resizer::replaceCell, Resizer::resizePreamble, Resizer::swapArithModules, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `2ec5ba8c97` grt: load the database guides before reporting their provenance — GlobalRouter::haveCongestedRoutes, class GlobalRouter
- `46355193cf` rsz: Skip the buffer VT filter with a single identified VT — RepairHold::filterHoldBuffers, Resizer::findBuffers
- `b27686c598` est: check the parasitics source in setParasiticsSrc too — EstimateParasitics::estimateParasitics, EstimateParasitics::setParasiticsSrc, class EstimateParasitics : public sta::dbStaState, public Pa
- `4fa9740c9b` rsz: Rebuild VT library data in the VT count accessors — Resizer::bufferDriveResistance, Resizer::canVtSwap, TEST_F, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `40c7e615ab` pdn: updated comment with odb bugfix merged — namespace pdn
- `a324a50797` gpl: pass cts arg in known_answer_test after merge — TEST_F
- `77054a5944` add test-pr skill
- `aaea3dea46` grt: skip redundant 3D maze routing for zero-overflow incremental GRT — FastRouteCore::mazeRouteMSMDOrder3D, FastRouteCore::setIncrementalGrt, TEST_F, class Maze3DTest : public tst::DbFixture, class Maze3DTestPeer
- `0b0b9d77c3` dpl: keep valid sites reachable under small max_displacement caps — Grid::markHopeless, TEST_F, filegroup
- `fa557c5c22` grt, est: fix CUGR delay-cost loads on detours and per-scene RC fallback — EstimateParasitics::layerRC, PatternRoute::computeLoads, PatternRoute::run, class PatternRoute, class PatternRoutingNode : public PointT
- `e985b5e3c2` grt: use designated initializers for routing intervals — FastRouteCore::estimateOneEdge, FastRouteCore::routeEdgeLFirstTime
- `fe89925c20` rsz: return no placement density without routing tracks — Resizer::placementDensityGrid, TEST_F, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `377f5c980a` Use direct @openroad-pip//<pkg> labels instead of loading requirements.bzl. — py_binary, py_test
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
- `c48117b22e` web: drop the script view's selection when a group, box, or access point goes — TEST_F, class ScriptView : public GuiBackend, class dbNet;
- `aa9268bbff` mpl: re-organizing SACore facing code — SACoreSoftMacro::attemptMacroClusterAlignment, SACoreSoftMacro::isValid, calAverage, getMacros, useBestResult
- `0d0c194af2` mpl: rename SimulatedAnnealingCore.* files to SACore.*
- `f9be144c0e` clang-tidy — SACoreSoftMacro::calNotchPenalty, calGuidancePenalty
- `cab7a818a8` docs: explain regression tests and debugging workflows (#12463)
- `cacc82abe1` mpl: add type_traits to SACoreReporting
- `f8343317d8` ant: remove duplication found by the design-smells audit — AntennaChecker::Impl::calculateCAR, AntennaChecker::Impl::checkGates, AntennaChecker::Impl::checkRatioViolations, AntennaChecker::Impl::saveGates, WireBuilder::addWireTerms, WireBuilder::checkGuideBTermConnection, WireBuilder::makeNetWire, WireBuilder::makeWireFromGuides, WireBuilder::pinOverlapsGSegment, WireBuilder::~WireBuilder, class AntennaChecker::Impl, class WireBuilder …
- `df15652282` cgt: refactor ClockGating::Impl::run and network builders — ClockGating::Impl::insertClockGate, ClockGating::Impl::isCorrectClockGate, ClockGating::Impl::makeTestNetwork, ClockGating::Impl::run, ClockGating::Impl::satTest, ClockGating::Impl::searchClockGates, ClockGating::Impl::simulationTest, InstanceBuilder::connectPort, NetworkBuilder::init, WrapUnique, class AbcLibraryFactory;, class ClockGating::Impl …
- `7260f44dad` cgt: honor -dump_dir, deduplicate gate condition candidates, fix build timer — ClockGating::Impl::collectRegisters, ClockGating::Impl::makeTestNetwork, ClockGating::Impl::reuseAcceptedGate, ClockGating::Impl::run, ClockGating::setMaxCover, aes_cipher_top, class ClockGating::Impl, countdown, downstreamNets, getClockPin, upstreamNets
- `a5cefc40c0` dpl: check blocked layers at a cell's real position — PlacementDRC::checkBlockedLayers, PlacementDRC::checkEdgeSpacing, class PlacementDRC, filegroup
- `7c09050d0f` odb, web: drop the script view's selection when the scan chains are reset — TEST_F, class CallBack : public dbBlockCallBackObj, class ScriptView : public GuiBackend, class dbBPin;, class dbBTerm;, class dbBlockCallBackObj, dbDft::reset
- `910eaf0bb1` gpl: drop unreachable preconditioner guards and unused GPU refresh path — NesterovBase::commitCoordsToDeviceState, NesterovBaseCommon::refreshWireLengthPreconditioners, NesterovDeviceContext::NesterovDeviceContext, NesterovDeviceContext::refreshCellDensityParams, NesterovPlace::runTimingDriven, Replace::initNesterovPlace, RouteBase::applyNetWeights, TEST_F, class NesterovBase, class NesterovDeviceContext, struct KokkosNesterovState
- `2eba2da6a4` gpl: regenerate timing-driven goldens after master merge — HPWL
- `7d02c805a4` ant: build guide wires without copying the block's net list — WireBuilder::WireBuilder, WireBuilder::makeNetWiresFromGuides, class WireBuilder
- `9a3bd0480e` cgt: fix clang-tidy findings in ClockGating.cpp — Abc_NtkDupNetlist, AcceptedGates::add, ClockGating::Impl::exportToAbc, ClockGating::Impl::reportStats, downstreamNets, regDataFunctionToAbc, upstreamNets
- `cab745b87f` cgt: make AcceptedGates::findSubset independent of condition order — AcceptedGates::findSubset
- `cdd6ba4b96` cut: split long functions and hide file-local helpers — AbcLibraryFactory::CreateAbcInputPins, AbcLibraryFactory::CreateAbcOutputPins, AssertAbcNetworkHasNoZeroFanoutNodes, Blif::addReplaceableInstance, Blif::readBlif, Blif::writeBlif, CreateNets, DeleteExistingLogicCut, GetConstantVertexIfExists, GetLogicalParentInstance, LogicCut::InsertMappedAbcNetwork, LogicExtractorFactory::GetPrimaryInputs …
- `60a51a44db` cut: report blif read errors instead of crashing or dropping drivers — AbcLibraryFactory::CreateAbcInputPins, AbcLibraryFactory::CreateAbcOutputPins, AbcLibraryFactory::CreateAbcTiming, Blif::insertGate, Blif::insertTieCell, class AbcLibraryFactory, constDriverValue
- `a71a6e09b1` cut: fix clang-tidy warnings — AbcLibrary::InitializeConstGates, AbcLibrary::IsSupportedCell, AbcLibraryFactory::CreateAbcOutputPins, AbcNetlistBuilder::ConnectFanins, AbcNetlistBuilder::ConnectPinToDriver, AbcNetlistBuilder::CreateStandardCells, Blif::gateLine, Blif::getArrivalTime, DeleteExistingLogicCut, LogicExtractorFactory::AddMissingVertices, LogicExtractorFactory::FilterUndrivenOutputs, LogicExtractorFactory::GetPrimaryInputs …
- `3aa1a88cdf` cut: error on failed instance creation; stop at first external load — Blif::classifyNet, Blif::insertTieCell, StaNetlistInserter::CreateInstances
- `795dd6c387` odb: widen before subtracting in Point::manhattanDistance — Point::squaredDistance, TEST
- `81ab31f3fe` dbSta: check_ip warns on LEF pins with no Liberty timing arcs — IpChecker::checkLefMaster, IpChecker::checkLibertyPins, class IpChecker, library, proc expect_check_ip_pass

### rsz (40)
- `0f3effe3ac` rsz: report BufferMove-inserted buffers as touched — BufferCandidate::apply, Rebuffer::exportBufferTree, Rebuffer::hasTopLevelOutputPort, TEST_F, class Rebuffer : public sta::dbStaState, class TestMoveGenerator : public MoveGenerator, hi_fanout
- `6d892a6bf2` rsz: let buffer removal undo a driver's rebuffering once — BufferCandidate::apply, MoveCommitter::hasBlockingBufferRemovalMove, MoveCommitter::init, MoveCommitter::recordAcceptedResult, TEST_F, class MoveCommitter, class TestMoveGenerator : public MoveGenerator, hi_fanout, struct Estimate
- `08ce52dde5` rsz: add PlacementDensityMap, an incrementally kept placement density — Resizer::maxArea, TEST_F, add_library, class Resizer : public sta::dbStaState, public sta::dbNetwor, gtest_discover_tests, test_suite
- `e547a055fb` rsz: add report_placement_density — Resizer::placementDensity, class PlacementDensityMap : public odb::dbBlockCallBackObj, class Resizer : public sta::dbStaState, public sta::dbNetwor, design_area, or_integration_tests, proc report_design_area
- `92a03a3f05` rsz: repair_timing keeps the estimated parasitics source — proc repair_timing
- `4caba09961` est: validate the parasitics source before it changes any state — Resizer::findResizeSlacks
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
- `6e29f83622` rsz: test repair_timing on a routed DEF in one session
- `d11465df27` rsz: unlock drivers in buffer_varying_lengths_size_driver
- `778d92ad4f` rsz: check the driver cell's max capacitance in rebuffer sizing — Rebuffer::slackWithDriverCell, class Rebuffer : public sta::dbStaState
- `d2b5ac2f03` rsz: check every driver input before upsizing in rebuffer — Rebuffer::slackWithDriverCell, Rebuffer::upstreamSideLoadsOk, class Rebuffer : public sta::dbStaState
- `d5b0fa648d` rsz: aim driver sizing at the best reachable slack on failing paths — Rebuffer::sizeDriverWithTree, class Rebuffer : public sta::dbStaState
- `9543841cc7` rsz: offer trees without their first buffer to driver sizing — Rebuffer::sizeDriverWithTree, class Rebuffer : public sta::dbStaState
- `e2886ad85e` rsz: apply the sizing leakage limit to the whole net in rebuffer — Rebuffer::bestSlackWithDriver, Rebuffer::chooseTreeAndDriver, Rebuffer::sizeDriverWithTree, Rebuffer::withoutFirstBuffer, Resizer::getFastBufferSizes, Resizer::getSwappableCells, class Rebuffer : public sta::dbStaState, class Resizer : public sta::dbStaState, public sta::dbNetwor
- `8458442382` rsz: add asap7 buffer_varying_lengths tests — compare, describe, filegroup, main, proc arrival, proc chain_after, proc make_solution_path, proc ref::arrival, proc ref::make_path, proc ref::uniform_xs, proc summarize_solution
- `47b9f71712` rsz: classify register outputs by arcs; capture VT sweep for PARALLEL_EVAL — D, Optimizer::makePolicyForPhase, Optimizer::run, SequentialTimingEstimator::prepare, SetupCritVtSwapPolicy::captureSetupGain, SetupCritVtSwapPolicy::getInstanceSlack, SetupCritVtSwapPolicy::swapVTCritCells, TEST_F, appendImplicitCritVtSwapForLegacyPhases, class SetupHoldCheckCollector : public sta::PathEndVisitor, library, namespace …
- `180a28992a` rsz: fix clang-tidy warnings in PlacementDensityGrid — PlacementDensityGrid::binsCovering, TEST_F
- `eaac7e3bb6` rsz: no area-recovery relaxation near the worst slack in rebuffer — Rebuffer::fullyRebuffer, Rebuffer::sizeDriverWithTree, class Rebuffer : public sta::dbStaState
- `812759d9b2` rsz: offer evenly spaced chains on long wires in rebuffer — Rebuffer::bufferForTimingTopK, class Rebuffer : public sta::dbStaState, findWireLayer, hi_fanout
- `df66bdeca1` rsz: plan rebuffer trees for each driver cell on failing paths — Rebuffer::drvrPinTiming, Rebuffer::evaluateOption, Rebuffer::fullyRebuffer, Rebuffer::sizeDriverWithTree, Rebuffer::slackWithDriverCell, Rebuffer::upstreamSideLoadsOk, class Rebuffer : public sta::dbStaState
- `a8df0ca84a` rsz: check side loads against the same target in both sizing passes — Rebuffer::bestSlackWithDriver, Rebuffer::chooseTreeAndDriver, Rebuffer::sizeDriverWithTree, Rebuffer::slackWithDriverCell, Rebuffer::upstreamSideLoadsOk, Rebuffer::withinLeakageBudget, class Rebuffer : public sta::dbStaState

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

### web (24)
- `92dad569ad` gui: give every build the gui:: commands — Gui::initCommon, Gui::timingPathsThrough, class GuiBackend, proc save_image, proc web_load_chiplet_heatmap
- `86dfa64051` web: a script view for gui:: commands with no Qt window — Gui::clearRulers, Gui::hasUI, Gui::setResolution, Gui::unregisterHeatMap, Renderer::redraw, TEST, TileGenerator::renderOverlayPng, TileGenerator::saveImage, TileVisibility::flag, TileVisibility::isCategoryVisible, TileVisibility::isInstSelectable, TileVisibility::parseFromJson …
- `879a69b762` web: save_image renders the script view — TEST_F, TileGenerator::computePinLabelMargin, TileGenerator::drawDebugOverlay, TileGenerator::renderImageBuffer, WebServer::gifAddFrame, WebServer::saveImage, class TileGenerator, filegroup, or_integration_tests, package, proc save_animated_gif, proc save_image …
- `46159272b5` web: draw overlays once per saved image, with selection and highlight groups — Gui::addInstToHighlightSet, Gui::addNetToHighlightSet, Gui::addSelectedInst, Gui::addSelectedNet, Gui::animateSelection, Gui::select, Gui::selectHighlightConnectedBufferTrees, ScriptView::frame, TEST_F, TileGenerator::computePinLabelMargin, TileGenerator::drawTextLabels, TileGenerator::renderImageBuffer …
- `d8630d6ddb` web: script view fixes from review — DisplayControlTree::addDesignRows, ScriptView::setDisplayControlColor, TEST_F, class RendererControls
- `82f48bbddd` web: warn when an image's options name renderer controls — ScriptView::frame, TEST_F
- `a64f1ac67f` web, gui: count an endpoint once in the stacked slack histogram — TEST, TimingReport::getSlackHistogram, class TimingReport, collectFilteredSlacks, collectUnfilteredSlacks, ensurePathGroups
- `bebb867eb4` web: move two script view messages off master's WEB-126/127 — ScriptView::check, ScriptView::set, TEST_F
- `0b6ead9af2` web: bound connection time, connection count and max_paths — DetectSession::on_read, DetectSession::reject, HttpSession::HttpSession, HttpSession::do_close, HttpSession::on_read, HttpSession::on_write, HttpSession::run_with_request, Listener::Listener, Listener::on_accept, TEST_F, TimingHandler::handleTimingReport, TimingReport::getReport …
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

### odb (12)
- `625017dcfe` est: do not rebuild global routes from detailed_route guides — _dbGuide::_dbGuide, class _dbGuide : public _dbObject, class dbGuide : public dbObject, dbGuide::create, dbGuide::destroy, dbGuide::setIsConnectedToTerm, dbJournal::undo_deleteObject, namespace odb
- `1c0ea0a779` odb: LEF parser stores LEF58_ENCLOSURETABLE instead of discarding it — TEST_F, class lefTechLayerCutEnclosureTableRuleParser, lefTechLayerCutEnclosureTableRuleParser::checkCutClass, lefTechLayerCutEnclosureTableRuleParser::parse
- `ca80d01086` odb: use std::ranges::find in dbGroup net removal loops — dbGroup::addGroundNet, dbGroup::addPowerNet, dbGroup::removeNet
- `4f14f8121b` odb: scope iterators to their if/else blocks in dbGroup net methods — dbGroup::addGroundNet, dbGroup::addPowerNet, dbGroup::removeNet
- `efb7cd31cd` odb: preserve EXCEPTPGNET in DEF blockages — DefOut::Impl::writeBlockages, definBlockage::blockageRoutingRect
- `b229a21bc4` odb: plumbing of the enclosure table property — TEST_F, lefTechLayerCutEnclosureTableRuleParser::setCutClass, lefTechLayerCutEnclosureTableRuleParser::setWidth
- `44d0f6d464` odb: read all VOLTAGESPACING statements in LEF58_VOLTAGESPACING — TEST_F, filegroup, namespace odb, parseRule
- `74323c4e07` odb: add warning to inform the user that LEF58_VOLTAGESPACING is not currently used — TEST_F, class lefTechLayerVoltageSpacing, class lefinReader, lefinReader::init, lefinReader::layer, lefinReader::lefinReader, lefinReader::readLefInner, parseRule
- `03e0c814d5` odb: read all SPACINGTABLE statements in LEF58_SPACINGTABLE — TEST_F, addSpacing, class lefTechLayerSpacingTablePrlParser, filegroup, parse
- `ca010e2968` formatting — parse
- `80912c2b22` clang-tidy — lefTechLayerCutEnclosureTableRuleParser::parse, lefTechLayerCutEnclosureTableRuleParser::setWidth
- `226d55f963` odb: use C++ casts in the dbGuide detailed-route accessors — dbGuide::setIsConnectedToTerm

### gpl (10)
- `9dacff1e24` bazel: keep layering_check on for gpl fft_gpu_test
- `86dfa64051` web: a script view for gui:: commands with no Qt window — GraphicsImpl::gifEnd, GraphicsImpl::saveLabeledImageImpl
- `1e2d339519` gpl: decide incremental phase 2 and report reverts from the saved snapshot — NesterovPlace::isDiverged, NesterovPlace::runTimingDriven, NesterovPlace::updateNextIter, Replace::doIncrementalPlace, class NesterovPlace
- `fb67fcfb4b` gpl: start each Nesterov run without an earlier run's min hpwl — NesterovPlace::doNesterovPlace, NesterovPlace::reset
- `0e122eb041` gpl: start the incremental penalty guard from the restored overflow — NesterovPlace::doNesterovPlace
- `88d6c64e04` gpl: include the header providing PlaceResult in nesterovPlace.cpp
- `6680dd6445` gpl: weight predicted clock leaf nets in -power_driven — NesterovBaseCommon::getWireLengthGradientWA, NesterovBaseCommon::prepareDeviceWlGradients, NesterovBaseCommon::updateWireLengthForceWA_native, NesterovPlace::doNesterovPlace, NesterovPlace::runTimingDriven, NesterovPlaceVars::NesterovPlaceVars, PlaceOptions::validate, PowerBase::PowerBase, PowerBase::inDbITermDestroy, PowerBase::setPowerNetWeights, Replace::Replace, Replace::initNesterovPlace …
- `bb93259f12` gpl: pass the cts argument to Replace in the newer tests — class KnownAnswerTest : public tst::Fixture, class MetamorphicTest : public tst::Fixture, class NesterovPlaceTest : public tst::Fixture, class PlaceResultTest : public tst::Fixture
- `aeb81c8d98` gpl: test the clock leaf nets of a clustered clock — TEST_F, class NesterovBaseCommon
- `eaac7e3bb6` rsz: no area-recovery relaxation near the worst slack in rebuffer

### drt (7)
- `0a65a81f8c` drt: ingest LEF58_ENCLOSURETABLE rules into a per-layer constraint list — class frLayer, class frLef58KeepOutZoneConstraint : public frConstraint, io::Parser::setCutLayerProperties
- `1783752c43` drt: branch-free grid direction helpers — FlexGridGraph::getNextGrid, class FlexGridGraph
- `97e8a44f43` drt: branch-free from review — class FlexGridGraph
- `625017dcfe` est: do not rebuild global routes from detailed_route guides — GuideProcessor::saveGuidesUpdates
- `91e2e152fa` drt: keep layer maps valid during grid initialization — FlexGridGraph::initEdges
- `b401d5cdf6` odb/drt: plumbing from odb to frLayer — frConstraint::getViolName, io::Parser::setCutLayerProperties
- `994b32924c` drt: print block and master terms instead of recursing

### syn (7)
- `f5cfb1003d` syn: Add missing call to setup diagnostics — elaborateImpl
- `194687cd30` syn: Update for sv-elab dropping `ir::Const` — BackendGraphBuilder::Unop, BackendGraphBuilder::add_write_port, BackendGraphBuilder::connect, class BackendGraphBuilder : public BackendGraphBuilderBase, class NetProxy, struct Net, struct Value
- `4527ef9fe2` syn: Drop redundant constant folding layer — BackendGraphBuilder::Biop, BackendGraphBuilder::Unop, BackendGraphBuilder::fromBundle
- `d992836b60` syn: Drop test after error handling changes upstream — TEST_F
- `6a54c6e27d` syn: Add stub for SR DFF instantiation — BackendGraphBuilder::add_aldffe, class BackendGraphBuilder : public BackendGraphBuilderBase
- `f76daf3fd9` syn: Reserve result in advance — struct Value
- `05f5c81f30` syn: Add missing includes flagged by clang-tidy

### grt (5)
- `625017dcfe` est: do not rebuild global routes from detailed_route guides — GlobalRouter::initGridAndNets, GlobalRouter::initGui, GlobalRouter::loadGuidesFromDB, class GlobalRouter, regression_test
- `4caba09961` est: validate the parasitics source before it changes any state
- `1b2964d0ef` grt: unify initial routing storage in Steiner trees — FastRouteCore::addNet, FastRouteCore::clear, FastRouteCore::clearNets, FastRouteCore::coeffADJ, FastRouteCore::copyStTree, FastRouteCore::fluteCongest, FastRouteCore::gen_brk_RSMT, FastRouteCore::run, class FastRouteCore, namespace grt
- `0fdf219c4f` grt: clarify initial routing contracts and diagnostics — FastRouteCore::copyStTree, FastRouteCore::gen_brk_RSMT, FastRouteCore::netCongestion, FastRouteCore::run, class FastRouteCore
- `c6ab4d87c7` grt: connect pad pins at their core-facing edge — CUGR::restoreNetRoute, GRNet::GRNet, GlobalRouter::findOnGridPositions, GlobalRouter::findPinAccessPointPositions, GlobalRouter::findPins, GridGraph::findODBAccessPoints, GridGraph::selectAccessPoint, GridGraph::selectAccessPoints, Pin::Pin, Pin::determineEdge, class GRNet, class Pin …

### dpl (4)
- `24e15c3aa9` dpl: before the search, say when no search can legalize the placement — Opendp::detailedPlacement, Opendp::diamondDPL, TEST_F, class Opendp
- `01ac50bb2c` dpl: initialize Shortfall with designated initializers — Opendp::checkWindowSupply
- `612af8b606` dpl: count already-placed movable cells in the window-supply check — Opendp::checkWindowSupply, Opendp::diamondDPL, TEST_F, class Opendp, class WindowSupplyTest : public CheckPlacementTest
- `c0e87a7cab` dpl: negotiation, fixes for diamond recoveries, — NegotiationLegalizer::diamondRecovery, NegotiationLegalizer::runNegotiation, NegotiationLegalizer::sortByNegotiationOrder, Opendp::detailedPlacement, class NegotiationLegalizer

### gui (4)
- `92dad569ad` gui: give every build the gui:: commands — Gui::init, Gui::requestUserInput, class QtGuiBackend : public GuiBackend, else, enabled, fit, initGui, package, set, trigger_action
- `86dfa64051` web: a script view for gui:: commands with no Qt window — DisplayControls::checkControlByPath, check_display_controls, class DisplayControls : public QDockWidget,, class QtGuiBackend : public GuiBackend, clear_highlights, design_created, filegroup, namespace std, package, proc gif_header, proc png_size, save_display_controls …
- `46159272b5` web: draw overlays once per saved image, with selection and highlight groups — clear_rulers, clear_selections, has_ui, highlight_inst, proc expect, select, selection_add_inst, selection_add_insts, selection_add_net, selection_add_nets, set
- `a64f1ac67f` web, gui: count an endpoint once in the stacked slack histogram — HistogramView::clear, HistogramView::populateBins, HistogramView::setData, STAGuiInterface::updatePathGroups, class HistogramView : public QChartView

### cts (3)
- `02b4223795` cts: add predictSinkClusters on the CTS sink clustering path — HTreeBuilder::initSinkRegion, HTreeBuilder::legalize, HTreeBuilder::legalizeOneBuffer, HTreeBuilder::preSinkClustering, TechChar::initCharacterization, TechChar::trimSortBufferList, TritonCTS::addClockSinks, TritonCTS::checkCharacterization, TritonCTS::initClockTreeForMacrosAndRegs, TritonCTS::setBufferList, class HTreeBuilder : public TreeBuilder, class TechChar …
- `da2a7746f6` cts: drop the else after logger error in initSinkBufferInputCap — TechChar::initSinkBufferInputCap
- `44ada3a5ba` cts: set block_ before predicting sink clusters — TritonCTS::setupSinkClustering

### cut (3)
- `594d569f1d` cut: Test endpoint on combinational cell — TEST_F, class AbcTest : public tst::Fixture
- `5a42ad74ec` cut: Fix handling of endpoints on combinational cells — GetConstantVertexIfExists, LogicExtractorFactory::AddMissingVertices, LogicExtractorFactory::BuildLogicCut, LogicExtractorFactory::GetCutInstances, LogicExtractorFactory::GetCutVertices, LogicExtractorFactory::GetPrimaryOutputs, class LogicExtractorFactory
- `44e2cd3e4c` cut: Add instance null check in IsSupportedByAbc() — LogicExtractorFactory::IsSupportedByAbc

### dbSta (3)
- `fe8530b208` rsz, dbSta: fix repair_clock_inverters crash on hierarchical netlists — dbNetwork::makeNet
- `fbda896123` rsz: Preserve hierarchical clock connections when cloning inverters — dbNetwork::makeNet
- `41eeaa86f7` dbSta: keep top port order stable across read_db for late bterms — class dbNetwork : public ConcreteNetwork, dbNetwork::makeTopCell

### est (3)
- `625017dcfe` est: do not rebuild global routes from detailed_route guides — EstimateParasitics::designParasiticsSrc, EstimateParasitics::estimateParasitics
- `4caba09961` est: validate the parasitics source before it changes any state — EstimateParasitics::designParasiticsSrc, EstimateParasitics::estimateParasitics, EstimateParasitics::setVWireSignalRC, class EstimateParasitics : public sta::dbStaState, public Pa, estimate_parasitics_cmd
- `9a3d529f05` est: format with the clang-format version the CI pins — EstimateParasitics::setVWireSignalRC, class EstimateParasitics : public sta::dbStaState, public Pa

### OpenRoad.cc (2)
- `92994ab106` ram: integrate OpenSTA for timing and power reporting — OpenRoad::init
- `6680dd6445` gpl: weight predicted clock leaf nets in -power_driven — OpenRoad::init

### sta (1)
- `41eeaa86f7` dbSta: keep top port order stable across read_db for late bterms

### tst (1)
- `e9fd614481` web: launch the browser without a shell — namespace tst

## OpenSTA

- `86825809d` annotated slew, delays -> sdc
- `d3030ef64` mv set_assigned_slew/delay/check to Sdc.tcl
- `66b6210f7` set_assigned_slew/delay/check rm -scene arg
- `c46e890bf` write_sdc include set_annotated_slew/delay/cheeck
- `0cd492b73` support define_scene -mode before set_mode
- `8723f01c4` assigned -> annotated
- `175a70619` set_annotated_delay mv tcl to c++
- `24033cdcb` unset_annotated_slew/delay/check
- `30653db49` GraphDelayCalc assigned->annotated
- `84943bb79` write_sdc keeps rise/fall/min/max values that fit no shared shape
- `e195c0544` sim: Record const-function driver values in incr prop (#583)
- `7a8e88381` power: remove 1/slew activity limit
- `cc510896e` Support custom report fields in report_checks -format summary (#574)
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
- `858887dd0` Avoid re-evaluating ::unknown return value in sta_cmd_unknown (#584)
- `3c86125a7` power: clamp test enable duty to [0, 1]
- `618fc25f6` power: fix when condition output substitution order and constants
- `d84483791` Sdc::deleteFromExceptions records only the merge hashes
- `ebc4dd5c7` sim: evaluate clock gates again when a test pin driver changes
- `f11da74c6` power: recompute activities after unset_case_analysis
- `69f33125c` power: fix review findings in when conditions and clock gate test pins
- `98a4476a6` Sta::makeScenes for ORD migration
- `347bb3f3c` power: clarify clock gate enable comments
- `667a482c8` search: report_clock_skew -clocks sets clks instead of printing it
- `4a4f87806` report_clock_skew -clocks sets clks instead of printing it
- `ba442a48a` Sta::makeScenes
- `8347f4d16` get_property pin arrival_max
- `d6cb4ac56` Sta::makeScenes
- `0e69f717b` power: fix activity, clock gate test enable and leakage when conditions
- `604820bf6` power: keep the 1/slew activity limit for propagated activity
- `99403862e` power: keep the 1/slew limit and invalidate power through the observer
- `55d8e4cf6` power: use scene slew for the 1/slew limit and split the power tests
- `7e29a7a89` power: remove the fork markers from the power fixes
- `b5c7de26e` power: review follow-ups on the clock gate test pin and the slew limit
- `9514037fb` power: skip the 1/slew limit for infinite slews
- `7295fae39` power: follow-ups to the clock gate test pin and the slew limit
- `c6ff2f5f1` power: simulate combinational activities
- `6a8d90e68` power: rename the signal permutation and list the 16 word case
- `3bc9c3b73` power: add a full activity simulation mode
- `0625ed888` power: sample register data at the enabled clock edges
- `e9d9f7ebe` power: review fixes for the register sampling and the mode help
- `521e6a083` power: review fixes for the simulation and the register sampling
- `73394387a` power: sample synchronous data and fast data correctly, order latches
- `6a732e158` power: relate register sample domains by clock and shared enables
- `b8c2e036d` search: write_timing_model times inputs on a flat graph
- `b327089f9` search: pass flat arrivals and margins without conversions or copies
- `37dc509a8` search: write setup/hold arcs in clock and edge order
- `842c47945` sdc: write_sdc writes a standard collection an exception names exactly
- `27ad5ae38` sdc: write_sdc writes all_inputs -no_clocks only in native mode
- `f70ba2fd9` power: regolden liberty tests for data sampled from a faster clock
- `73e0d071e` power: seed the state of a scan flop from its annotated output
- `19efec8b3` power: leave test enables and constants out of register sample domains
- `f595ff191` power: simulate clock waveforms, tie Q_N to Q and keep rare sources
- `2983708fc` power: move the register sample domains to PowerSample.cc
- `6a4b2b7ad` power: document clock waveforms and modes for the activity simulation
- `59fcd214c` power: review fixes for the sample domains and the simulation
- `1e3a91926` set_output_delay/set_max_delay/set_clock_latency resolves #585
- `9a7b23d91` read_vcd tcl9 var ref resolves #586
- `62ee06143` main Tcl_FindExecutable for info nameofexecutable
- `4a0a65c92` tcl9 support
- `4688d11a2` tcl9 expand filename tilda ~
- `f80893dd4` tcl9 expand tilde in command file args
- `ed6c015d7` unknown abbreviation infinite loop
- `def9a714f` rm deprecated functions
- `77cc7e18a` Sta::replaceEquivCellBefore
- `d5af9d016` rangeIndex auto -> size_t
- `1cab85d0e` Search: replace invalid vertex sets with an atomic bit and a vector.
- `2f442a68e` write_sdc set_input/ouput_delay latency flags resolves #591
- `06e69c5f3` power: fall back for clocks sharing a pin, accept every 64 bit seed
- `2475e3f30` power: split the long activity simulation and register functions
- `2dd084750` search: Sim composes a function over its own ports, not the instance's pins
- `8942584ae` Graph: include <atomic> and <cstdint> directly (clang-tidy misc-include-cleaner)
- `7e23fccaa` test: follow upstream removal of deprecated APIs and options
- `dfe05bd30` tcl: keep namespace-qualified command abbreviations in sta_unknown
- `0b5de1a96` search: write_timing_model refinds arrivals before clocked output paths
- `952d9238f` search: write_timing_model's flat graph is not defeated by bidirect ports
- `3a6ef5ba5` search: write_timing_model's flat graph uses at most 8 workers
- `ca72a5c79` search: say the order write_timing_model's flat graph offers candidates in
- `f39b14ad7` search: write_timing_model checks the flat graph's cheap conditions first
- `675764162` search: write_timing_model's flat graph allows exceptions from instances
- `7eb891da1` Sta::setAnnotatedSlew writes the slew and invalidates only the pin's vertex

## Pull requests updated this week (100 of 163, most recent first)

- #12586 [open] gpl: replace Eigen CG with parallel zero-copy Jacobi-PCG in solver
- #12590 [open] dbSta: fix Coverity null dereferences
- #12587 [open] gpl: parallelize InitialPlace sparse matrix assembly
- #12589 [merged] rcx: fix Coverity defects
- #12568 [open] utl: parallelize gzip compression in OutStreamHandler
- #12469 [open] dpl: re-place ripped-up cells in id order
- #12582 [open] dpl: reorder countDRCViolations cheapest-first and early-exit in NegotiationLegalizer
- #12588 [open] dpl: replace std::set with inline dedup buffer in PlacementDRC::checkEdgeSpacing
- #12583 [open] rsz: parallelize critical-path load-pin scan in RepairTargetCollector
- #12581 [open] gpl: merge MBFF pointset OpenMP loops across chunks
- #12585 [open] dpl: flatten row site spans for fast orientation lookup and vertical window scan
- #12528 [merged] rsz: Parallelize same-level driver tree planning in fullyRebuffer
- #12527 [merged] dpl: Cache oriented edge rects and max edge spacing
- #12435 [merged] gpl: pack Bin to 64B cache line, inline density hot path, skip filler WL gradients
- #11950 [open] web: save_clocktree_image without Qt
- #11946 [open] web: DRC markers in saved images
- #12550 [open] web: harden image rendering, tile dumps and save_image
- #12491 [open] gpl: end on Nesterov's iterate, not on its look-ahead
- #12352 [open] odb: replace_hier_module copies child module instances
- #12561 [open] grt: post-process guides loaded from the db in parallel
- #12579 [open] rsz: Batch slew-annotation delays and skip clean drivers in RepairDesign
- #11556 [merged] test: update script for easier test updating
- #12032 [open] gpl: Improve GPL runtime by ~4.15x
- #12221 [open] drt: reuse fixed geometry during pin-access pattern checks
- #12193 [open] drt: handle incremental PA errors and router-state resets
- #11311 [open] fix: add null pointer checks to prevent crashing with VIA layer geometries
- #12558 [open] odb: dbModule::findDbInst looks up the block's instance hash
- #12362 [open] bazel: share README and messages checks
- #11994 [open] drt: route from iteration 0 when db markers exist but nets are unrouted
- #11868 [open] drt: Add closed-loop adaptive search-and-repair policy
- #12412 [open] cts: add -delay_balanced, a clock tree built bottom up on modeled delay
- #11949 [open] web: clock tree overlay on the layout
- #11948 [open] web: worst timing path in saved images
- #12283 [open] dpl: pdn aware phase 2
- #12541 [open] web: fix server threading and shutdown races
- #12569 [open] fin: add LP-based fill optimization and density checks
- #12547 [open] web: fix save_image for areas outside the design
- #12580 [open] web: fix crashes and memory errors in descriptors
- #12228 [open] grt: make rudy consider linear nets
- #12496 [merged] dpl: fix check blocked layers
- #12578 [open] build(deps-dev): bump jsdom from 31.0.0 to 31.0.1 in /openroad/web/test in the npm group across 1 directory
- #12540 [open] build(deps): bump the python group across 1 directory with 22 updates
- #12566 [merged] pdn: Align stacked end vias onto parallel offset straps
- #12281 [open] ram: add bit-line segmentation
- #12572 [open] est: Estimate parasitics on ideal clock nets for placement power est
- #11512 [open] Cts macro usefull hold skew
- #12574 [open] grt: deduplicate 3D maze neighbor relaxation
- #10864 [closed] cts: add -num_max_leaf_sinks knob and report_clock_tree QoR command
- #12549 [open] chore: replace CPython 2 API calls
- #11793 [open] ram: replaced current decoder with hierarchical decoder
- #12310 [open] drt: use patch absolute box in min-area patch owner search
- #12567 [open] Give Bazel coverage tests more timeout headroom
- #12556 [merged] rsz: repair_design progress rows read the tracked design area
- #12577 [open] web: fix races in Search and an eagerInit hang on few CPUs
- #12576 [open] grt: rectilinear pin edge
- #12448 [open] dpl: Size CELLROW edges by the cell's rows, not the grid
- #12565 [open] Cts model buffering
- #12543 [merged] rsz: do not raise non-violating scene slews when annotating per mode
- #12532 [merged] Update OpenROAd to OpenSTA commit that has power-sim-formula-fixes
- #12183 [merged] Web GUI: time out stalled connections, cap them, and bound max_paths
- #12575 [open] rsz: Unwind instance-touch tracking on MoveCommitter journal restore
- #12523 [open] Remove OpenROAD lint workflows covered by Jenkins
- #12169 [open] odb: fix multi-patterning wire mask spacing and recolouring in write_def
- #12573 [open] grt,est: preserve detailed wires across post-route VT swaps
- #12076 [open] par: account for cut delay in timing-aware refinement
- #11945 [merged] web: draw overlays once per saved image, with selection and highlight groups
- #12053 [open] dpl: Add post-PA placement legalization command
- #12368 [merged] rsz: move fully_rebuffer toward min-delay buffering
- #12460 [merged] rsz: Fix driver sizing regressions in fully_rebuffer
- #12391 [open] rsz, gpl: Fold duplicate ports before swapping arithmetic modules and update the GPL incremental mode
- #12554 [merged] rsz: Add capture and launch flip-flop swaps to PARALLEL_EVAL
- #12292 [merged] odb: preserve EXCEPTPGNET in DEF blockages
- #12334 [merged] dbSta: keep top port order stable across read_db for late bterms
- #12331 [merged] build(deps): bump the npm group across 2 directories with 2 updates
- #12515 [merged] ord: preserve the caller's stream exception mask in writeDb
- #12461 [merged] odb: fix write_def syntax and formatting for coloured routing RECT
- #12564 [open] est: Collapse series via resistors in placement parasitics
- #12570 [merged] rsz: update repair_timing_routed_db golden for #12526
- #11872 [merged] rsz: repair_timing keeps the estimated parasitics source
- #12355 [merged] web: fix Open/Save DB paths and show the server's host in file dialogs
- #12517 [merged] web: fix Global Connect rules for names and patterns with special characters
- #11712 [closed] Web GUI: replace Leaflet with deck.gl in the layout viewer
- #12560 [merged] odb: write_abstract_lef -bloat_factor 0 skips the bloat round trip
- #12557 [merged] odb: removeUnusedPortsAndPins walks the ports only for a candidate
- #12533 [merged] etc: scan .inc files for logger messages
- #12424 [merged] bazel: write the version into every local OpenROAD build
- #12545 [open] syn: L-IR editor
- #12526 [merged] rsz: Raise rebuffer area-recovery relaxation factor to 0.05
- #12529 [merged] dpl: Cache cell legality across clean tiles in NegotiationLegalizer
- #12552 [merged] est: Parallelize placement-mode EstimateParasitics::updateParasitics
- #12539 [merged] build(deps): bump the actions group across 1 directory with 2 updates
- #12488 [open] grt: -start_incremental routes the unguided nets of a partially guided design
- #12534 [open] drt, grt, odb: prefer pad and macro APs at the core-facing edge
- #12553 [open] rsz: move new cells off macros with placement parasitics
- #12421 [merged] dbSta: keep -through exceptions live when reconnecting hierarchical nets
- #12542 [open] grt: batch CUGR slack sweeps and estimate their parasitics on threads
- #12537 [merged] mpl: improved cluster classification using ClusterKind enum
- #12548 [open] odb/drt: honor CUTCLASS in LEF58 minimum-cut rules
- #12546 [open] odb: add a LEF regression for 45° macro obstructions
- #12551 [open] odb: expand via instances in dbITerm::getGeometries

## Issues updated this week (31)

- #12584 [open] rsz: hold repair rolls back a buffer for any loss of worst setup slack (0.1 ps vetoes a 527 ps hold fix)
- #11050 [open] `diff_spef` cannot produce its documented output, and `calibrate_base_corner` is dropped
- #11167 [open] [Security] Fix of vulnerabilities similar to issue #11065
- #12544 [open] grt: pins on the inner edges of a rectilinear (L-shaped) macro are entered through the macro (pin edge taken from the bounding box)
- #12571 [open] repair_timing -sequence vt_swap doesn't work with post-DRT design
- #12291 [closed] odb: EXCEPTPGNET is lost during DEF import and export
- #11893 [closed] dbSta: top port order in write_verilog -include_pwr_gnd and write_timing_model differs between the pdngen session and a read_db session
- #12271 [closed] odb: write_def writes a coloured routing RECT as `RECT MASK <raw byte> ( ... )`, which read_def rejects
- #11908 [open] Web GUI: remaining gaps for parity with the Qt GUI (tracking)
- #12524 [open] Web GUI: confirmed bugs from a code audit (tracking)
- #11861 [closed] Stacked slack histogram counts an endpoint once per path group (Qt and web parity nit)
- #11761 [closed] Web GUI: changing the layer in the Routing Congestion heat map has no effect
- #11852 [closed] rsz: repair_timing on a routed database read in a new session fails RSZ-0074 (design_is_routed switches to detailed_routing parasitics without usable global routes)
- #11340 [open] web: Rendering and navigation are glitchy
- #12135 [open] More robust CI: turn off Read the Docs pull request builds; //docs:sphinx_build_test covers them
- #12401 [closed] dbSta: a `group_path -through` exception loses its paths when a pin inside a module is reconnected (pin swap in a hierarchical design)
- #11927 [open] Fixed VIA instances in MACRO PIN geometry crash in getPinLayer
- #12563 [open] rsz: `repair_timing -setup` main phase exits on "no TNS progress" with violating endpoints never visited
- #11297 [open] pad: rdl_route gives a different result after write_db/read_db — is assign_io_bump's assignment meant to be session state?
- #8479 [open] All annealing objects should be dynamically allocated in MPL
- #12531 [open] RFC: macro timing models in stages that do no timing
- #12483 [open] Detailed routing fails with DRT-0073 for ANALOG_EN pins on sky130_fd_io__top_gpiov2 GPIO pads
- #10409 [open] bazel: Multiple targets using the same source or exporting the same header.
- #12525 [open] [From ABKGroup] check_drc reports false end-of-line markers for split wires outside worker regions
- #12181 [closed] drt LEF58 end-of-line MINLENGTH/MAXLENGTH TWOSIDES read from the PARALLELEDGE TWOEDGES flag
- #12514 [open] rsz: repair_timing -sequence "buffer split" crashes with SIGSEGV in Resizer::makeBufferedNetGroute on a routed database (nangate45/jpeg)
- #12378 [open] RFC: `openroad -backing_file <filestem>`: paging space the job brings with it, no root needed
- #12513 [open] dpl: grid memory follows the core bounding box, not the sites in rows (3.2 GiB for 0.69 M row sites)
- #11592 [open] Virtual pin access blockages should not affect macros that have available routing area
- #8294 [open] MPL should increase the hierarchical level based on amount of objects that will be handled by the annealer
- #12503 [open] web: viewer crashes when tiles are drawn while a console command changes the db

