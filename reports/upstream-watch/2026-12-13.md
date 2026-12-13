# Upstream OpenROAD — weekly digest 2026-12-13

- Pinned: `8ba9977455f9` · master: `e545fa7c8a4c` · 196 commits ahead (196 listed, 122 non-merge)
- OpenSTA submodule: `97072f9b0` → `8c59679e8` (20 commits)
- Window for pull requests and issues: updated since 2026-12-06
- Coverage warning: fd80d9da3d: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: e20355015d: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 855cd30c83: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 5bce0e0a27: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: ac26fe69aa: 1 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: aadd5fe0f0: 11 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: 0ccf18d264: 30 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: d5167d17c4: 4 file(s) with no diff returned (too large); their functions and build lines are not read
- Coverage warning: fa4b1b2236: 3 file(s) with no diff returned (too large); their functions and build lines are not read

## Behaviour changes (regression goldens updated)

| Module | Commit | Title | Goldens |
|---|---|---|---|
| par | `ce45898642` | par: account for cut delay in timing-aware refinement | partition_gcd.ok, partition_gcd.vok |
| par | `fe057291b0` | par: enable per-cut timing costs only for explicit delay | partition_gcd.ok, partition_gcd.vok |
| (top) | `d5d534af35` | dpl: re-place ripped-up cells in id order | diamond_ripup_order.ok |
| (top) | `68e23a05a6` | web, fsv: add interactive 2D field solver panel with ITF and surface charge visualization | field_solver_backside.ok |
| (top) | `48d2ab567c` | est: always collapse series via resistors including in written SPEF | escape_slash.spefok, escape_slash_hier.spefok, write_spef_hier_inst_name.spefok |
| (top) | `1be0dd4b38` | grt: fix BIG_INT sentinel and reverse-branch direction index in assignEdge | congestion1.guideok, congestion1.ok, congestion2.guideok, congestion2.ok, congestion5.ok, congestion6.ok +4 |
| (top) | `072b0911a2` | pex: cut a wire only where a piece's lookups change | pex_extract.ok, pex_python.ok |
| (top) | `ff3c14a047` | par: fix Coverity findings and a fence-mode crash | partition_gcd_fence.ok |
| (top) | `97b85091c6` | drt: derive each layer's worker margins from its rules | layer_safe_dist.ok, ndr_no_auto_taper.defok, ndr_vias3.defok |
| (top) | `b38be7efb6` | drt: close gaps in the derived worker margins | layer_safe_dist.ok, min_area_tile_edge.ok, ndr_vias3.defok |
| (top) | `b81f2ff429` | par: reset properties left by an earlier partitioning run | partition_gcd_rerun.ok |
| (top) | `e5b67262e0` | test: update ram and gcd flow references for the per-layer margins | make_8x8_2r1w_sky130.defok |
| (top) | `ac26fe69aa` | gpl: replace the cluster_flops goldens with semantic tests | clust01.defok, clust01.ok, clust02.defok, clust02.ok, clust03.ok, clust_sol01.defok +7 |
| (top) | `662ce4cdb1` | dpl: error when cells stay illegal or sit off their site's rows | fragmented_row03.ok, report_failures.ok |
| (top) | `09572cbea0` | drt: copy a marker's victims and aggressors with the marker | ispd18_sample_reroute.defok |
| (top) | `aadd5fe0f0` | gpl: check large designs against QoR limits instead of golden DEFs | large01.defok, large01.ok, large02.defok, large02.ok, macro01.defok, macro01.ok +16 |
| (top) | `ad2931fd2d` | test: update the ram reference for the marker ownership routes | make_8x8_2r1w_sky130.defok |
| (top) | `d5167d17c4` | ram: set DEF units to the tech DBU, set sky130 wells with tapvpwrvgnd_1 | make_7x7_2r1w_nangate45.defok, make_7x7_nangate45.defok, make_8x8_2r1w_sky130.defok, make_8x8_2r1w_sky130.ok, make_8x8_sky130.defok, make_8x8_sky130.ok |
| (top) | `fa4b1b2236` | ram: use tapvpwrvgnd_1 in the remaining sky130 test scripts | make_8x8_latch_sky130.defok, make_8x8_latch_sky130.lefok, make_8x8_mux2_sky130.defok, make_8x8_mux2_sky130.lefok, make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.defok +2 |
| (top) | `ba83812808` | ram: regenerate mux2 and mux4 sky130 logs against the updated goldens | make_8x8_mux2_sky130.ok, make_8x8_mux4_sky130.ok |

## Build configuration (compiler flags, toolchain)

- `7c6fa78864` bazel: share README and messages checks — bazel/readme_msgs_checker.bzl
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
- `0ccf18d264` Remove unused third-party/mockturtle — third-party/mockturtle/BUILD
- `9e037fb317` bazel: name the root Python wrapper swig-py like every other package — bazel/python_wrap_cc.bzl
- `b364313789` bazel: reuse doc_check_rule_test for README/messages checks — bazel/readme_msgs_checker.bzl

## Commits by module (functions from the diff hunk headers)

### (top) (115)
- `7c6fa78864` bazel: share README and messages checks — exports_files, load, py_test
- `62c3e8c3ac` gpl: code refactoring for clarity — BinGrid::getBinSizeY, BinGrid::scatterDensityAreaInPlace, BinGrid::updateBinsGCellDensityArea, BinGrid::updateBinsNonPlaceArea, DeviceState::rebuildInstDensityViews, DeviceState::refreshDensityParams, GCell::isMacroInstance, GCell::print, GCell::setDensitySize, GCell::writeAttributesToCSV, GraphicsImpl::populateMap, Instance::Instance …
- `21b2df51e1` gpl: fix multiple issues during refactoring. — Bin::dy, BinGrid::getBinSizeY, BinGrid::initBins, BinGrid::scatterDensityAreaInPlace, BinGrid::updateBinsGCellDensityArea, BinGrid::updateBinsNonPlaceArea, DeviceState::rebuildInstDensityViews, DeviceState::refreshDensityParams, GCell::isFiller, GCell::print, GCell::setDensitySize, GCell::writeAttributesToCSV …
- `8d12d95549` gpl: rename large instances back to macros — BinGrid::scatterDensityAreaInPlace, BinGrid::updateBinsGCellDensityArea, GCell::isFiller, GraphicsImpl::populateMap, Instance::Instance, Instance::setExtId, NesterovBase::NesterovBase, NesterovBase::estimateTargetDensity, NesterovBase::getInflationArea, NesterovBase::initFillerGCells, NesterovBase::updateTimingDrivenDensity, NesterovDeviceContext::refreshCellDensityParams …
- `d5d534af35` dpl: re-place ripped-up cells in id order — Opendp::place, Opendp::ripUpAndReplace, filegroup
- `68e23a05a6` web, fsv: add interactive 2D field solver panel with ITF and surface charge visualization — DetectSession::DetectSession, DetectSession::on_read, FieldSolver::readItf, FieldSolver::setPermittivity, Listener::Listener, Listener::on_accept, OpenRoad::init, TEST, WebServer::serve, WebSocketSession::WebSocketSession, cc_binary, checkSolveArguments …
- `e744a06155` web: clang-format new fsv handler files — FieldSolverHandler::ensureSolver, FieldSolverHandler::handleLoadItf, class RequestDispatcher;, parseSolve2DOptions, parseSolve2DRequest
- `baf9c289ca` web: look inside the DRC marker in DrcMarkersAreDrawn — TEST_F
- `dbd0fbad38` est: Collapse series via resistors in placement parasitics — EstimateParasitics::estimateWireParasiticSteiner, EstimateParasitics::initBlock, EstimateParasitics::insertViaResistances, EstimateParasitics::parasiticNodeConnectPins, class EstimateParasitics : public sta::dbStaState, public Pa
- `724b505557` est: Clarify via-collapse comments — EstimateParasitics::estimateWireParasiticSteiner, class EstimateParasitics : public sta::dbStaState, public Pa
- `edaae1226b` est: Use contains() for connected pin lookup (clang-tidy) — EstimateParasitics::parasiticNodeConnectPins
- `eaf7ce0376` fsv, web: fix clang-tidy findings — FieldSolverHandler::handleClearItf, FieldSolverHandler::handleGetItf, FieldSolverHandler::handleLoadItf, FieldSolverHandler::handleSolve2D, FieldSolverHandler::~FieldSolverHandler, parseSolve2DRequest, struct Plane
- `8a5400e694` utl: parallelize gzip compression in OutStreamHandler — DefOut::writeBlock, OpenRoad::writeDb, OpenRoad::writeDef, OutStreamHandler::OutStreamHandler, OutStreamHandler::~OutStreamHandler, ScopedTemporaryFile::~ScopedTemporaryFile, TEST, class DefOut, class OutStreamHandler, class ScopedTemporaryFile, generate_unused_filename
- `330ed236b7` est: Walk cut layers with getUpperLayer() instead of caching layer types — EstimateParasitics::initBlock, EstimateParasitics::insertViaResistances, EstimateParasitics::parasiticNodeConnectPins, class EstimateParasitics : public sta::dbStaState, public Pa
- `d9b07dcf7d` utl: harden ParallelGzipBuf flush, drain and close error paths — OutStreamHandler::~OutStreamHandler, class ParallelGzipBuf : public std::streambuf
- `a61bfe84c0` dpl: reorder countDRCViolations cheapest-first and early-exit in NegotiationLegalizer — NegotiationLegalizer::findBestLocation, PlacementDRC::countDRCViolations, class PlacementDRC
- `8c728d57f3` rsz: parallelize critical-path load-pin scan in RepairTargetCollector — RepairTargetCollector::collectViolatingEndpoints, TEST_F, pathEndpointLess
- `e8b6f58c21` rsz: guard parallel crit-path load scan on empty violating_endpoints_ — RepairTargetCollector::collectViolatingEndpoints, TEST_F
- `8bcf4d7663` dpl: split ++count out of && in countDRCViolations — PlacementDRC::countDRCViolations
- `a129d97d46` utl: finish remaining data in ParallelGzipBuf destructor — class ParallelGzipBuf : public std::streambuf
- `ee2d4114ae` grt: bulk findRequireds and direct VertexPathIterator slack scan in updateSlacks — FastRouteCore::setIncrementalGrt, FastRouteCore::updateSlacks
- `7a1dfc23ba` dpl: tie countDRCViolations core check count to table at compile time — NegotiationLegalizer::findBestLocation, PlacementDRC::countDRCViolations, class PlacementDRC
- `3a0f652c81` web: avoid readability-trailing-comma false positive on empty ConnectionLimits — WebServer::serve
- `2286efd7a4` web: fail loudly on bad fsv solve inputs; drop stale results — TEST, describe, parseSolve2DOptions, parseSolve2DRequest
- `bd31013c8a` dpl: define kNumCoreDrcChecks from table size and add early-exit unit test — TEST_F, class PlacementDRC
- `0b0b965daf` bazel: bump zlib to 1.4 — bazel_dep
- `fd80d9da3d` meta: Add mutation testing configuration to OpenROAD — bazel_dep, register_toolchains, use_repo
- `9dcc64a3c8` rename file triggering false positive on the security scan — http_archive
- `736decb330` bazel: the Python extension exports its PyInit_* functions only — exports_files, provider, python_wrap_library
- `ee6ce6b163` web: lint the viewer's JavaScript with ESLint in CI — create3DViewerWidget, describe, js_library, lint_clang_tidy_aspect, makeContainer, py_test, showPathDialog, test_suite
- `4afe92c2a5` web: lint empty catch blocks and comment the six in grid-layout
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
- `e389832097` grt: use int64_t for min_result in assignEdge layer selection — FastRouteCore::assignEdge, INSTANTIATE_TEST_SUITE_P
- `1be0dd4b38` grt: fix BIG_INT sentinel and reverse-branch direction index in assignEdge — FastRouteCore::assignEdge, TEST_F
- `f5515cfc85` pex: find a wire layer's model tables once, by layer index — Evaluator::Evaluator, Evaluator::evaluate, Model::corners, Model::crossingKept, Model::crossingReach, Model::diagonal, Model::end, Model::lateral, NetEstimate::total, Wire::addBendEnd, Wire::addCorners, Wire::addDiagonals …
- `8714e354fd` pex: reuse lookups within a piece — LayerTables::LayerTables, Model::crossingReach, Model::lateral, Wire::pieceCaps, class LayerTables, class Model, class Wire, partialCover, struct LateralCap
- `d34fe82ecb` pex: scan a piece's cover layers once — Wire::coverOn, Wire::coveredOn, Wire::openTo, Wire::pieceCaps, class Wire
- `3f85e17172` pex: hold couplings in sorted vectors — Extractor::commit, Extractor::evaluateNet, Extractor::unreachedPins, TEST_F, class BlockIndex, class Extractor
- `072b0911a2` pex: cut a wire only where a piece's lookups change — Wire::addCorners, Wire::collect, Wire::extendNeighbors, class Wire
- `9e37f802e9` pex: reuse lateral lookups while a wire's gaps stay the same — Wire::addDiagonals, Wire::addPiece, class Wire
- `ff3c14a047` par: fix Coverity findings and a fence-mode crash — Coarsener::ClusterBasedGroupInfo, Coarsener::Contraction, Coarsener::LazyFirstChoice, GoldenEvaluator::CutEvaluator, GoldenEvaluator::GetAvgPlacementLoc, GoldenEvaluator::GetGroupCommunityAttr, GreedyRefine::Pass, KWayFMRefine::Pass, KWayFMRefine::PickMoveKWay, KWayPMRefine::Pass, MultilevelPartitioner::CutOverlayILPPart, MultilevelPartitioner::InitialPartition …
- `0d6ed8ae7f` pex: scan only the wire's layer where an end looks for its neighbors — Wire::addEnd, Wire::boxEnd, Wire::collect, Wire::endJoined, Wire::facingAt, class Wire
- `7becd9ddca` pex: sort a query's candidate ids by radix — BlockIndex::candidates, conductorBoxes
- `e3ac243d99` ci: move OpenROAD Bazel caching to Buildbarn
- `131cac0bf0` odb: fix incompatible function pointer casts in LEF/DEF unused callbacks — class defrCallbacks, class lefrCallbacks, lefrRead, test_suite
- `97b85091c6` drt: derive each layer's worker margins from its rules — FlexDRWorker::endAddMarkers, FlexDRWorker::endRemoveMarkers, FlexDRWorker::init, FlexDRWorker::initMarkers, FlexDRWorker::initMazeCost_fixedObj, FlexDRWorker::initMazeCost_planarTerm, FlexDRWorker::initNetObjs, FlexGCWorker::Impl::checkMetalShape_lef58Area, FlexGCWorker::Impl::checkMetalShape_minArea, FlexGCWorker::Impl::initDesign, FlexGCWorker::Impl::initNetsFromDesign, FlexGCWorker::Impl::initRouteObj …
- `b36c4a3e4a` utl: compare parallel gzip level 9 against level 0 in compression_levels test — TEST
- `2fd5706c17` fix compile issue by using hermetic llvm libc++ — config_setting, mull_cc_toolchains, rule
- `b38be7efb6` drt: close gaps in the derived worker margins — FlexDR::fixMaxSpacing, TritonRoute::ta, cutRuleReach, io::Parser::initSafeDists, maxCutTableSpacing, metalRuleReach
- `a737b04a8e` par: check evaluate_part_design_solution input and seed cluster placement — Coarsener::ClusterBasedGroupInfo, TritonPart::EvaluateHypergraphSolution, TritonPart::EvaluatePartDesignSolution, class TritonPart
- `b81f2ff429` par: reset properties left by an earlier partitioning run — PartitionMgr::getRents, PartitionMgr::readPartitioningFile, TritonPart::PartitionDesign, TritonPart::ReadNetlist, norm2, package
- `e5b67262e0` test: update ram and gcd flow references for the per-layer margins
- `3ab58f88cd` address openroad review comments — toolchain
- `ac26fe69aa` gpl: replace the cluster_flops goldens with semantic tests — TEST_F, class MBFFTestFixture : public tst::Fixture, class MBFFTestPeer, load
- `bfb2e37cf2` pex: key a piece's cover scans on its neighbor gaps — LayerTables::lateralTable, TEST, Wire::scanOn, class Wire
- `aeedb7a9d4` gpl: check module nets and wire parasitics after clustering — TEST_F, class ClusterFlopsTest : public MBFFToolsFixture
- `8d2db24369` pex: gather only the boxes that can count for a wire — BlockIndex::BlockIndex, Evaluator::Evaluator, Extractor::evaluateNet, TEST, TEST_F, class BlockIndex, class Evaluator, class LayerTables
- `cf2d1e8535` pex: keep each piece's nearest neighbors — Wire::addBendEnd, Wire::addEnd, Wire::addPiece, Wire::collect, Wire::coveredOn, Wire::extendNeighbors, Wire::extension, Wire::pieceAt, Wire::pruneCuts, class Wire, struct PieceSpan
- `e0d9c2a94c` grt: ensure 3-pin net is routed in LargeRegionDecodeExceedsInt16 — TEST_F
- `b9ac13aca8` gpl: fix gpu FFT bin aspect scaling — NesterovDeviceContext::initDensityDeviceState, PoissonSolver::PoissonSolver, PoissonSolver::initBackend, PoissonSolver::launchDivideByWSquare, PoissonSolver::solveFieldFromAuv, PoissonSolver::solvePoisson, PoissonSolver::solvePoissonField, class PoissonSolver, launchDensityGather, namespace gpl, struct GplField, struct GpuFftBackend::Impl …
- `853a60214e` bazel: allow libc++ 23 in CUDA placement-new shim
- `0c644d5d3e` syn: L-IR fanout index — TEST, TEST_F, namespace
- `2a592370f5` syn: L-IR fanout index improving doc — class FanoutIndex
- `3f86a0fe2c` syn: fanout index performance improvements and tests — FanoutIndex::FanoutIndex, class FanoutIndexTest : public ::testing::Test
- `662ce4cdb1` dpl: error when cells stay illegal or sit off their site's rows — DetailedMgr::paintInGrid, Opendp::detailedPlacement
- `135bb22325` gpl: skip MBFF trays whose site has no rows — MBFF::IsValidTray, MBFF::ReadLibs
- `7f3c75b4be` drt: count rect-width area rules and placed vias in the margins — FlexDR::fixMaxSpacing, TEST_F, cutRuleReach, minAreaLength, routedViaDefs
- `489a80bcd5` dbSta: add Kokkos levelized template-indexed NLDM timer — _check_backends, _config_library, _desul_config, _kokkos_backend_header, _kokkos_core_config, kokkos_config, load, package
- `2ff62cfc50` dbSta: address review feedback on LevelizedNldmTimer — LevelizedNldmTimer::build, LevelizedNldmTimer::evaluateTemplate, LevelizedNldmTimer::gpuCompiledIn, LevelizedNldmTimer::updateTiming, TEST_F, _config_library, assignVerticesAndLevels, buildEdgesAndTemplates, buildLevelizedNldmGraph, buildNetsAndPinCaps, class LevelizedNldmTimer, class TemplateCacheBuilder …
- `558b6c038c` dbSta: use corner-specific scenePort/sceneCell and clang-format nldm sources — accumulateIncomingCellArcs, assignVerticesAndLevels, buildNetsAndPinCaps, class TemplateCacheBuilder, extractVertexPinCaps, seedBoundaryTiming, struct KokkosTimerState, struct LevelizedNldmTimer::Impl
- `586bfa4945` dbSta: fix clang-tidy-bazel diagnostics in nldm timer — LevelizedNldmTimer::evaluateTemplate, assignVerticesAndLevels, ensureKokkosInitialized, extractCellArcsForEdge, extractWireEdge, isGpuEnvEnabled, mergeAxis, namespace sta, packEdgeCsrs, seedBoundaryTiming, struct LevelizedNldmTimer::Impl
- `3ad5e95a15` dbSta: rename src/nldm to src/levelized_timer and remove impl_ null checks — LevelizedNldmTimer::LevelizedNldmTimer, LevelizedNldmTimer::arrival, LevelizedNldmTimer::backendName, LevelizedNldmTimer::build, LevelizedNldmTimer::evaluateTemplate, LevelizedNldmTimer::gpuRuntimeEnabled, LevelizedNldmTimer::slew, LevelizedNldmTimer::updateTiming, TEST_F, class LevelizedNldmTimer, struct KokkosTimerState, struct LevelizedNldmTimer::Impl
- `41a2af3ba6` syn: L-IR fix fanout index wraparound — FanoutIndex::FanoutIndex, readFanins
- `80f499c367` ci: pin OpenROAD Review to the v1 tag
- `31f0a1f06f` update latest sta
- `3bcbec4044` dpl: pass logger to Grid and Network constructors — Opendp::Opendp, class PixelPt, class PlacementDRC;, class SmallDisplacementHopelessTest : public tst::Nangate45F
- `19632c7bfe` fsv: make box operations members of AlignedBox — TEST, addTargets, anyLeft, baseEps, boxOffset, build, checkCubes, checkNoOverlap, checkShorts, class Geometry2D, class SpatialIndex, equalExcept …
- `fb5c31e629` fsv: split readNetWindow into window helpers — addTargets, checkShorts, readNetWindow
- `01ce2680cf` fsv: split boxOffset and test the face clearance — TEST, boxOffset, equalExcept, exposedPieces, makeGaussianSurface
- `795db3531c` fsv: split stackDielectric into shells and overlap check — stackDielectric, uniformDielectric
- `e88f6a009d` fsv: pass the scene to Walker — cachedTables, class Walker, solveScene, struct Plane, struct Space
- `42de7e2c78` fsv: extract via layer and resistance reading from readVia — Reader::readEtchTable, Reader::readVia, blockName, class Reader
- `657f118dfb` fsv: share one process-wide table cache template — CubeGreens::CubeGreens, LayeredCubeGreens::shared, LayeredSquareGreens::shared, SquareGreens::SquareGreens
- `eb4dc793f2` fsv: fix clang-tidy findings on the refactored lines — Reader::readViaResistance, boxOffset, class Walker
- `3f1d7cdf1b` meta: Add mutation testing anlysis skill
- `6afcec78c4` mull: default MULL_INCLUDE_PATH to the test's own module
- `edb924d97f` drt: count only the markers a worker can fix — FlexDRWorker::getRipUpNetsFromMarker, FlexDRWorker::initMarkers, FlexDRWorker::isInDrcBox, FlexDRWorker::route_queue_update_from_marker, class FlexDRWorker, class frMarker : public frFig
- `27f19f620b` mull: make the worker count configurable with MULL_WORKERS
- `7a9d965736` dpl: construct CountDRCViolationsEarlyExit's Grid and Network with the logger — TEST_F
- `fd972e8858` latest sta
- `09572cbea0` drt: copy a marker's victims and aggressors with the marker — FlexDRWorker::isFixableMarker, class frMarker : public frFig
- `f2f5f38b17` latest sta master
- `9d33b60fb5` ci: switch OpenROAD Review to reusable workflow @v1
- `aadd5fe0f0` gpl: check large designs against QoR limits instead of golden DEFs — INSTANTIATE_TEST_SUITE_P, PlacerBaseCommon::init, PrintTo, TEST_F, TEST_P, filegroup, skipIo, struct QorCase, withoutInitialPlace
- `ad2931fd2d` test: update the ram reference for the marker ownership routes
- `12d5b56f5e` lint: run clang-tidy on C++ tests — lint_clang_tidy_aspect
- `d989c0dfea` web: drop an unused variable in the field solver widget
- `445263988a` gpl: average pin density over movable standard cells — PlacerBaseCommon::init, TEST_F, largeCases, namespace
- `0ccf18d264` Remove unused third-party/mockturtle
- `a27f12c652` bazel: cts py_wrap depends on cts_impl for CtsOptions.h — genrule, messages_txt
- `9e037fb317` bazel: name the root Python wrapper swig-py like every other package — cc_binary, genrule, python_wrap_cc, python_wrap_library, tcl_wrap_cc
- `d5167d17c4` ram: set DEF units to the tech DBU, set sky130 wells with tapvpwrvgnd_1 — RamGen::generate
- `fa4b1b2236` ram: use tapvpwrvgnd_1 in the remaining sky130 test scripts
- `ba83812808` ram: regenerate mux2 and mux4 sky130 logs against the updated goldens
- `b364313789` bazel: reuse doc_check_rule_test for README/messages checks — _doc_check_test_impl, readme_msgs_check_test, rule

### par (3)
- `ce45898642` par: account for cut delay in timing-aware refinement — GoldenEvaluator::CalculatePathCost, GoldenEvaluator::GetBlockBalance, GoldenEvaluator::GetPathTimingScore, Refiner::CalculatePathCost, Refiner::CalculateVertexGain, Refiner::FindNeighbors, class GoldenEvaluator, filegroup, gcd, gcd_partition0, gcd_partition1, r_t
- `57faa8760f` par: avoid pow for unit timing exponent — GoldenEvaluator::GetPathTimingScore
- `fe057291b0` par: enable per-cut timing costs only for explicit delay — GoldenEvaluator::GetPathTimingScore, GoldenEvaluator::GoldenEvaluator, PartitionMgr::evaluatePartDesignSolution, PartitionMgr::tritonPartDesign, Refiner::CalculateVertexGain, TEST_F, TritonPart::EvaluateHypergraphSolution, TritonPart::EvaluatePartDesignSolution, TritonPart::MultiLevelPartition, TritonPart::SetTimingParams, class CutDelayTest : public ::testing::Test, class GoldenEvaluator …

### gui (1)
- `2d1ba272a8` web: DRC markers in saved images — DRCRenderer::drawObjects, gui_pause

### odb (1)
- `324e2892f3` odb: hold the lexer's comment character in an int — TEST_F, defrData::defyylex, yylex

### web (1)
- `2d1ba272a8` web: DRC markers in saved images — DbMarkerDescriptor::visitAllObjects, Gui::clearTimingPath, ScriptView::frame, TEST_F, TileGenerator::rasterizeWebPainterOp, buildImageOverlays, class DbMarkerDescriptor : public BaseDbDescriptor<odb::dbMa, class ScriptView : public GuiBackend, patternCovers

## OpenSTA

- `f98b4718b` sta: Replace DmpError throw/catch control flow with error-status returns
- `4c6aebbfd` parasitics: use hierarchy-aware check when grounding SPEF coupling caps
- `7134d7b41` sta: Use lazy index and tombstones in Search::deleteVertexBefore
- `efd1a35e6` dcalc: Address DmpCeff error-status review feedback
- `f7dbd176e` dcalc: Add end-to-end DMP fallback test and tidy newtonRaphson loop
- `18fec3510` parasitics: cache connected nets per *D_NET and update ChangeLog
- `e02cfd523` network: deleting an instance drops its user property values
- `c2b1964d5` network: an instance's user property values are dropped once
- `e2fed177a` dcalc: Add fallback branch coverage for DmpPi, DmpZeroC2, and loadDelaySlew
- `0bfc35103` parasitics: check highestNetAbove in connectedToNet lookup
- `6322acbeb` agents: add review-pr skill for OpenSTA pull requests
- `72d64817c` ci: add OpenROAD Review AI code review workflow
- `eccbe7df6` sta: gate/swap index reset, delay lazy index until K erases, expand test
- `c705ce489` network: pins and nets drop their user property values when deleted
- `0739b3f2e` property: PropertyKey::object() is private to Properties
- `4f232300c` search: test that deletes drop nested and net user property values
- `4b84219c2` sta: encapsulate invalid vertex queue into InvalidVertexQueue
- `9e9605ba0` sta: replace full-queue lazy index with deferred erase watermarks
- `b534057c0` Make SpefNamespace.hh a public header (#598)
- `412005c98` sta: add watermark boundary tests and std::erase_if fast path in InvalidVertexQueue

## Pull requests updated this week (100 of 214, most recent first)

- #11947 [open] web: heat maps and their legend in saved images
- #12735 [open] bazel: bump abc to 0.70-yosyshq and drop the local prompt patch
- #11793 [open] ram: replaced current decoder with hierarchical decoder
- #12734 [merged] bazel: cts py_wrap depends on cts_impl for CtsOptions.h
- #12362 [merged] bazel: share README and messages checks
- #12469 [merged] dpl: re-place ripped-up cells in id order
- #12712 [merged] ram: set DEF units to the tech DBU, use tapvpwrvgnd_1 in sky130 tests
- #11946 [merged] web: DRC markers in saved images
- #12733 [merged] Remove unused third-party/mockturtle
- #12105 [merged] odb: hold the lexer's comment character in an int
- #12716 [open] rcx: value-initialize objects fresh from AthPool
- #12729 [merged] mull: make the worker count configurable with MULL_WORKERS
- #10637 [open] odb: initialize all tables in _dbDatabase::clear() constructor
- #10963 [open] odb: verify bump pin geometry against region's declared contact layer
- #10982 [open] odb: support embedded chiplets via internal-side regions
- #12732 [open] web: compile the viewer with tsc and type-check its JavaScript
- #12728 [open] Keep escaped quotes in Tcl message reports
- #12694 [merged] ci: switch OpenROAD Review to reusable workflow @v1
- #12679 [open] GPL: change GPU tests to do a CPU-vs-GPU comparison
- #11717 [open] dpl: placement performance (continues #10849)
- #12689 [open] Avoid include_prefix virtual includes capnp-cpp for RBE compatibility
- #12720 [open] dpl: avoid moving cells onto abutting macros in nearestBlockEdge
- #12686 [open] syn: L-IR hierarchical names
- #12621 [open] grt: parallelize Rudy::calculateRudy with deterministic tile-stripe deposits
- #12684 [open] gpl: new routability, no more reverts
- #12652 [merged] Part of #11885, step 1: lint the web viewer's JavaScript in CI, before it moves to TypeScript.
- #12546 [open] odb: preserve 3-vertex polygons instead of dropping them
- #11440 [open] Use Kokkos instead of OpenMP
- #12682 [merged] syn: L-IR fanout index 
- #12583 [merged] rsz: parallelize critical-path load-pin scan in RepairTargetCollector
- #11693 [open] test: prototype cached golden regressions (gpl large tests)
- #12691 [open] rsz, dbSta: add standalone Kokkos CPU/GPU primal-dual solver and shared NLDM table utils
- #12701 [merged] meta: Add mutation testing analysis skill
- #12723 [merged] fsv: design-smell refactors (AlignedBox members, long-function splits, shared table cache)
- #12541 [open] web: fix server threading and shutdown races
- #12580 [open] web: fix crashes and memory errors in descriptors
- #12726 [merged] gpl: check large designs against QoR limits instead of golden DEFs
- #12725 [merged] lint: run clang-tidy on C++ tests
- #11950 [open] web: save_clocktree_image without Qt
- #12706 [merged] drt: count only the markers a worker can fix
- #12615 [merged] grt: bulk findRequireds and direct VertexPathIterator slack scan in updateSlacks
- #12677 [merged] pex: gather fewer boxes per wire
- #12724 [open] rsz: fanin side-loss fanout cap + Rebuffer/RepairDesign slew handling
- #12690 [open] dbSta: add FuzzTest property test for incremental timing
- #10392 [closed] web: non-blocking web_server, browser console mirroring, Tcl 9 fix
- #12562 [open] dpl: say why negotiation left cells to the diamond search
- #12454 [open] dpl: speed up Grid::markBlocked with via-master caching and stripe band filtering
- #12674 [open] rsz: add HoldPolicy PARALLEL_EVAL phase with MinMax::min() estimation
- #12722 [open] Annotate the openmp dependencies to keep.
- #12721 [open] build(deps): bump the python group across 1 directory with 12 updates
- #12658 [closed] build(deps): bump the python group across 1 directory with 11 updates
- #12692 [open] mpl: build HierRTLMP per run, state in MacroPlacer
- #12704 [merged] mull: default MULL_INCLUDE_PATH to the test's own module
- #12587 [open] gpl: parallelize InitialPlace sparse matrix assembly
- #12718 [open] rsz: space hold repair's -verbose rows by the endpoint count
- #12710 [open] web: draw renderers and heat maps in save_image -web by its options
- #12719 [open] web: address the initial Web GUI feedback (heat map edges, panel layout, load on show, and timing command)
- #12715 [open] dpl: diamond search in constant time per site, same sites
- #12673 [merged] dbSta: add Kokkos levelized template-indexed NLDM timer
- #12713 [merged] update latest sta
- #10585 [closed] Drt layer preference sorting
- #12703 [open] ppl: fix four place_pin -force_to_die_boundary placement problems
- #12717 [open] Fix a couple of missing headers.
- #12708 [open] dft: Add scan_validate/scan_report entry points, validate types, and StaticPropagator
- #12352 [open] odb: replace_hier_module copies child module instances
- #12354 [open] gpl: a routability pass is not skipped or reverted into convergence
- #12585 [open] dpl: flatten row site spans for fast orientation lookup and vertical window scan
- #12581 [open] gpl: merge MBFF pointset OpenMP loops across chunks
- #12373 [open] gpl: after a revert to the minimum, the area is the cells' as they are
- #12442 [open] gpl: skip nets/pins in getUniformTargetDensity and use row-major fillSiteRect
- #12490 [open] gpl, dpl: place around the OVERLAP outline of rectilinear blocks
- #12491 [open] gpl: end on Nesterov's iterate, not on its look-ahead
- #12599 [open] est: fetch parasitics pointer after estimateWireParasitics in prima test
- #12607 [open] dpl: skip unused Network connectivity outside improvePlacement
- #12711 [open] cts: cluster macros within 50 um and balance each on its own
- #12699 [open] grt: defer graph2d updates via per-worker buffer in 3D maze
- #12709 [merged] dpl: construct CountDRCViolationsEarlyExit's Grid and Network with the logger
- #12438 [open] grt: add admissible 3D A* heuristic to mazeRouteMSMDOrder3D
- #12707 [open] rsz: reorganize src into 4 layers with MoveScorer double-dispatch
- #12702 [open] rsz: repair_design buffers an unplaced netlist without locations
- #12617 [open] dpl: Replace diamondSearch BFS with lazy O(H) row-frontier search
- #12705 [open] grt: keep the cost of an incremental reroute's congestion iterations to what they can change
- #12698 [open] grt: add -incremental_layer_rule to keep rerouted nets on their layers
- #12569 [open] fin: add LP-based fill optimization and density checks
- #12390 [merged] Flatten structure of dst: no src/ and include/ subdirectory anymore.
- #12700 [merged] dpl: pass logger to Grid and Network constructors
- #11868 [open] drt: Add closed-loop adaptive search-and-repair policy
- #12353 [open] cts: clustering's min-cost flow costs are int64_t
- #12582 [merged] dpl: reorder countDRCViolations cheapest-first and early-exit in NegotiationLegalizer
- #12591 [open] dpl: skip redundant legality checks in NegotiationLegalizer
- #12592 [open] cts: isolate each TechChar topology in its own scratchpad dbBlock
- #12695 [closed] agents: require STA_OPENROAD_FORK guard on fork-only OpenSTA calls
- #12304 [open] ret: add new retiming command
- #12648 [merged] meta: Add mutation testing configuration to OpenROAD
- #12644 [merged] bazel: bump zlib to 1.4
- #12653 [merged] grt: allocate Maze3DScratch over local routing region
- #12670 [merged] drt: derive each layer's worker margins from its rules
- #12693 [merged] dpl/gpl: clear errors for cells on sites without rows
- #12473 [merged] web, fsv: add interactive 2D field solver panel
- #12076 [merged] par: account for cut delay in timing-aware refinement

## Issues updated this week (59)

- #10152 [open] ram: Verify that the decoder is fully hierarchical
- #12179 [open] Using abc-0.70-yosyshq beneficial with better slack ?
- #12730 [open] syn: a write to a variable part select is dropped unless the index is 0
- #12405 [open] syn: map_combinationals maps a node that is constant over its cut to TIEHI regardless of its value
- #12378 [open] RFC: `openroad -backing_file <filestem>`: paging space the job brings with it, no root needed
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
- #8013 [open] Retire resize to target slew
- #11460 [open] stt: no test case exercises `makeSteinerTree`'s alpha branch or its FLUTE fallback
- #12727 [open] rsz: hold repair introduces a setup violation on a second load when global setup WNS stays unchanged
- #11128 [open] gpl: top-level region limitation
- #12462 [closed] Bazel build fails on branch 26Q4 due to a SHA-256 mismatch when downloading sv-lang
- #12697 [open] grt: an incremental reroute moves nets to other layers when only their cells moved
- #12696 [open] grt: a fresh-session incremental global route undercounts the demand of detailed-routed nets; region adjustments invert on a region's edge tiles and can wrap capacity to 65535
- #12524 [open] Web GUI: confirmed bugs from a code audit (tracking)
- #11167 [open] [Security] Fix of vulnerabilities similar to issue #11065
- #11982 [closed] par: `triton_part_design -extra_delay` does not change the partition unless `-guardband_flag true` (`GoldenEvaluator::UpdateTiming` has no caller)
- #12544 [open] grt: pins on the inner edges of a rectilinear (L-shaped) macro are entered through the macro (pin edge taken from the bounding box)
- #12681 [open] mpl: rtl_macro_placer stops with MPL-0008 on XiangShan at die sizes where a legal macro placement exists
- #12680 [open] mpl: rtl_macro_placer returns success with macros outside the core and overlapping each other
- #12661 [open] Clarify initialize_floorplan handling of multiple core margin values
- #11861 [open] Stacked slack histogram counts an endpoint once per path group (Qt and web parity nit)
- #4034 [open] Use gestures not only for zoom in, but also for fit and zoom out
- #12655 [open] rcx: coupling capacitance is attached whole to each RC segment's load-side node, so extracted wire delay is too high
- #11265 [closed] Fixed Ram Generation.
- #4872 [open] Create an IP Checker Utility
- #11050 [closed] `diff_spef` cannot produce its documented output, and `calibrate_base_corner` is dropped
- #12649 [open] pdn: macro edge connection grows a pin through another net's stacked-via landing (short), even when the pin is already connected
- #12639 [open] dbNetwork: a liberty internal pin without a LEF MTERM drops every timing path through it, silently
- #12632 [open] rsz: PARALLEL_EVAL reports stale setup slack after global routing
- #11654 [open] ppl: place_pin -force_to_die_boundary rescans PDN on every call (~165 ms/pin, regression from 26Q2-911)
- #12631 [open] CTS: segfault in latency balancing when the clock tree reaches a combinational loop
- #12630 [open] grt: leftover overflow makes each incremental reroute run all congestion iterations over the whole grid; hold repair 50x slower per buffer
- #12483 [closed] Detailed routing fails with DRT-0073 for ANALOG_EN pins on sky130_fd_io__top_gpiov2 GPIO pads
- #11672 [open] While we are nearby and touching divergence handling code could you look at a few things:
- #11340 [closed] web: Rendering and navigation are glitchy
- #8479 [closed] All annealing objects should be dynamically allocated in MPL
- #11513 [open] WARNING DPL-0010 on fixed macros
- #11592 [open] Virtual pin access blockages should not affect macros that have available routing area
- #8294 [open] MPL should increase the hierarchical level based on amount of objects that will be handled by the annealer
- #11016 [closed] RCX logs should be enhanced
- #11022 [open] Journaling/Undo for inter-chip parasitics
- #12571 [open] repair_timing -sequence vt_swap doesn't work with post-DRT design
- #10622 [open] Commands `buffer_ports` and `repair_design` insert delay and clock buffers instead of just data buffers (sky130)
- #10951 [open] [DPL-0701] NegotiationLegalizer did not fully converge on ispd15 mgc_superblue12
- #11415 [open] syn: crash during elaboration due to unimplemented feature
- #12202 [closed] drt: LEF58 cut spacing ADJACENTCUTS with two WITHIN values keeps only the first, as the upper bound
- #12165 [closed] odb: write_def emits ')MASK n' without a space, which read_def then rejects
- #12166 [closed] odb: write_def drops the MASK of every other wire segment, so a round trip recolours routing
- #12593 [open] rcx: the SPEF reader does not unescape names, so it cannot read back a SPEF that rcx wrote (RCX-0052)

