# Reliability calculator

`reliability_calculator/` is a standalone C++20 CMake project. It is not started by `compose.yaml` and has no runtime integration with the backend/frontend.

## Build targets

From CMake:

- `fake_generators` static library (`source/fake_generators/*`)
- `reliability_calculator` executable (`source/main/main.cpp`, `source/main/reliability/ReliabilityCalculator.cpp`)

`cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release` and `cmake --build build` succeeded in this environment (local MinGW/Ninja).

## What the executable does (`source/main/main.cpp`)

1. Builds hardcoded `FakeDataHyperParams` (fixed seed `42`).
2. Generates fake dataset (`FakeDatasetBuilder`): type/object/instance trees and events/replacements.
3. Prints generation statistics to stdout.
4. Picks `analysisStart = min(event.time)`, `analysisEnd = max(event.time)`.
5. For each object root (`parentId == nullopt`), calculates reliability via `ReliabilityCalculator::calculateForRootObject(...)`.
6. Writes event CSV to `fake_dataset_events.csv`.
7. Prints per-root and per-component reliability details to stdout.

## Calculation model (`ReliabilityCalculator.cpp`)

Inputs:

- generated objects/instances/events/replacements
- `rootObjectId`
- `analysisStart`, `analysisEnd` (must satisfy `analysisEnd > analysisStart`)

Algorithm (as implemented):

- Builds lookups by object/instance/event ID and collects objects in selected root tree (`object.rootId == rootObjectId`).
- Determines failure event types from `data.eventTypeMeta` where `countsAsFailure == true`.
- Initializes birth time for relevant instances to `analysisStart`.
- Processes replacement events:
  - only considers replacements whose old instance belongs to the root tree and whose event time is within `[analysisStart, analysisEnd]`;
  - records old instance death time;
  - sets replacement instance birth time to event time when replacement belongs to the same root tree;
  - increments failure count for old instance's object only when event type is marked as failure.
- Computes operating days per object by summing active intervals of its instances (clamped to analysis window; birth defaults to analysis start, death to replacement time if present).
- For each object in tree:
  - `lambdaPerDay = failureCount / operatingDays` when `operatingDays > 0` and `failureCount > 0`, else `0`
  - `mttfDays = 1 / lambdaPerDay` when lambda > 0, else `+inf`
- Tree metrics:
  - `treeLambdaPerDay = sum(component lambdaPerDay)`
  - `treeMttfDays = 1 / treeLambdaPerDay` when > 0, else `+inf`

## Assumptions / limitations (from code)

- Reliability is based only on generated in-memory fake data in `main.cpp`; there is no DB/API input.
- Failure definition is driven by `eventTypeMeta.countsAsFailure` in generated data.
- Replacement events are the mechanism that closes an instance lifetime and can create a replacement birth.
- No persistence beyond the generated CSV and console output.
- No CLI/config file interface for parameters; changing parameters requires code changes/rebuild.
- Time units are computed in days (`duration / 86400`).

## Generated data parameters

`reliability_calculator/docs/HYPERPARAMS.md` documents generator hyperparameters (`TypeTreeHyperParams`, `ObjectTreeHyperParams`, `InstanceTreeHyperParams`, `EventGenerationHyperParams`, `FakeDataHyperParams`). The defaults used by `main.cpp` are the concrete source of truth for the current executable behavior.
