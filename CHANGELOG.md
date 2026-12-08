# Changelog

## Version 1.2.17

- Automatic fuel pull now uses wood from the player's equipped Rust backpack when the belt and main inventory cannot cover the furnace's fuel needs.
- Counted partial fuel transfers before requesting more wood from another source.

## Version 1.2.16

This release includes the changes tested since 1.2.5.

- Added the `1x` preset for vanilla behavior. Automatic conveyor boosts default to enabled for non-vanilla SmartSmelt presets and can be disabled with `EnableConveyorBoosts`.
- Added preset-aware extra passes for eligible output conveyors carrying sulfur, metal fragments, high quality metal, or charcoal.
- At `5x` and higher, eligible output conveyors can move more per pass when furnace output slots are crowded. Rust still applies item stack sizes, filter limits, and destination capacity.
- Added wood boosting for dedicated and mixed wood-and-ore inputs. Raw ore keeps its normal transfer limit and cadence. At `10x` and higher, wood refill limits scale with estimated furnace demand, and dedicated wood conveyors can request extra passes more frequently.
- Added server-console commands to discover eligible conveyors, inspect boost counters, and temporarily opt out individual conveyors.
- Hardened furnace and refinery input rebalancing, fuel debits, and output placement with quantity checks and rollback. Coalesced follow-up work and reused buffers in the smelting loop.
- Upgraded existing configurations to schema version 4 while preserving administrator settings.

## Version 1.2.5

- Updated the `CanMoveItem` hook to resolve the player from `PlayerInventory.baseEntity` for compatibility with Rust's inventory API.

## Version 1.2.4

- Fixed a critical ore-duplication vulnerability when adding ore to uneven furnace input stacks.
- Capped every custom destination increase to the exact quantity deducted from the source stack.
- Applied the same quantity invariant and rollback protection to refinery crude-oil distribution.
- Added a re-entrancy guard so the same source item cannot be processed by overlapping custom moves.
- Updated `CanMoveItem` to Rust's current `ItemMoveModifier` hook signature.
- Hardened destination validation so custom splitting runs only for the exact looted oven and its input slots.
- Removed the obsolete alternate `CanMoveItem` overload to reduce ambiguous move handling.
- Added conservation-safe post-transfer rebalancing for hover-loot/H-key, bulk-transfer, and other movement paths that bypass `CanMoveItem`.
- Restored automatic fuel pulling after H-key transfers by resolving the player currently looting the furnace.
- Fixed mixed-ore H-key transfers so fuel is recalculated even when the furnace already contains another ore type.
- Newly added ore now spreads across its own occupied slots and any remaining empty input slots without rearranging other ore types.
- Made post-transfer rebalancing transactional, with exact rollback if an item creation or move fails.
- Kept differently skinned stacks isolated throughout both pre-move and post-move distribution.
- Prevented fallback fuel pulling from selecting the wrong inventory when multiple players are looting the same furnace.
- Coalesced same-player fuel recalculations while rejecting ambiguous same-tick requests from different players.
- Avoided redundant rebalance allocations and network updates when input stacks are already even.
- Added overflow guards and stricter item/skin validation around custom furnace and refinery moves.

## Version 1.2.3
### Added
- Mixing-table recipes can now use the same speed preset as furnaces.
- Added `EnableMixingTableScaling`, enabled by default and independently configurable.

### Changed
- Existing configurations migrate to schema version 3 while preserving all administrator settings.
- Sub-second mixing recipes are rescheduled precisely instead of waiting for Rust's one-second mixing tick.

## Version 1.2.2
### Fixed
- Wood-only furnace operation now follows the selected preset instead of falling back to vanilla speed.
- Idle fuel acceleration now subtracts Rust's native 1x burn, preventing preset over-consumption (for example, 10x behaving like 11x).
- Invalid configuration recovery now writes the regenerated configuration to disk.
- Version 1 fuel-cost settings are migrated to the new fields without changing their effective behavior.

### Changed
- Runtime item-definition caches are rebuilt after server initialization for safer startup ordering.
- Existing configuration values remain intact during this update; no schema change is required.

## Version 1.2.1
### Added
- Optional reduced wood-cost controls with configurable scaling.

### Changed
- Improved native burn-rate and fuel-headroom calculations.
- Output insertion is rollback-safe when a complete output grant cannot be made.
- Consolidated preset and item definitions into reusable constants.
- Improved round-robin oven processing fairness under load.

##Version 1.1.9
### Changes
-   Added chunked startup oven scanning to reduce possible server-frame spike during initialization.
-   Added named constants for key timing, scan, and eviction values.
-   Improved unload cleanup for scan/timer state.

##Version 1.1.8
### Changes
-   Reduced temporary list allocations during fuel movement and inventory handling.
-   Converted the pooled int-array helper from static/shared state to instance-scoped plugin state.
-   Normalized item shortname comparisons for consistency and lower overhead.
-   Refactored duplicated ore/crude insertion flow into shared helper logic.
-   Improved maintainability around custom item distribution behavior.

##Version 1.1.7
### Changes
-   Removed duplicate/suspicious OnEntityFlagsChanged hook overload to reduce risk of double-processing automation toggles.
-   Refactored the large oven-processing logic into smaller helper methods for safer future maintenance.
-   Replaced silent exception swallowing with debug-aware logging where appropriate.
-   Added caching for key item definitions to reduce repeated lookup overhead.
-   Added cached oven metadata/prefab-name handling to reduce repeated string allocation.
-   Deferred fuel recalculation after custom item movement to reduce item-move hook re-entry risk.

##Version 1.1.6
### Changes
-   Replaced flat refinery buffer with dynamic per-crude scaling.
-   Added refinery-specific completion model (~0.02 wood per crude).
-   Ensured clean completion for all crude batch sizes.
-   Finalized refinery behavior for modded environments.

##Version 1.1.5
### Changes
-   Removed generic idle fuel consumption path from small refinery.
-   Ensured refinery relies only on crude-processing fuel ratios.

##Version 1.1.4
### Changes
-   Implemented refinery-specific insertion-time logic.
-   Prevented overfilling crude that cannot be fully processed by
    available fuel.
-   Improved alignment between crude batches and fuel availability.

## Version 1.1.3
### Changes
-   Added electric-furnace-specific preset scaling system.
-   Introduced:
    -   EnableElectricFurnaceNativeScaling
    -   ElectricFurnaceThroughputScale
    -   ElectricFurnaceCycleSpeedScale
-   Improved perceived speed of electric furnaces relative to presets.

## Version 1.1.2 
### Changes
-   Optimized TryAutoPullFuel() to reduce multiple inventory scans.
-   Added upper clamp to CharcoalPerWood.
-   Hardened GetKind() detection logic.
-   Removed unnecessary locking from array pool.
-   Minor config and readability improvements.

## v1.1.1
### Changes
-   Fixed critical GlobalTick brace bug causing excessive
    MarkActiveChanged() calls.
-   Removed redundant second pass in RemoveFuel().
-   Added debug logging to CanMoveItem() exception paths.
-   Cached whitelist fragment comparisons.
-   Replaced FindObjectsOfType<BaseOven() with more efficient server
    entity scanning.
-   Removed redundant TickOven() off-state branch.
-   Cached StartCooking access.
-   Cached charcoal definition lookup.
-   Improved config comment clarity for AutoPullFuelBufferPercent.

## v1.1.0
### Added
- AutoTune scheduling (AveragePopulation + AutoTuneBias)
- AutoTuneWriteToConfig option (default: true)
- EnableOreSplitting toggle

### Fixed
- Mixed-ore fuel top-up: NextTick fuel recalculation now triggers when mixed ores are present or ore splitting is disabled
- Network ID handling for NextTick fuel recalc dedupe uses `ulong` for compatibility with newer Rust builds

### Performance
- Removed iterator allocations from smeltable-input scanning (hot-path optimization)
- Cached ItemDefinition lookups (reduces repeated ItemManager calls)

## v1.0.6
- Production-ready scheduling + fuel pull logic baseline
