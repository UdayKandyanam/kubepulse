# ADR 0001: Detectors are plain functions with a shared name string

Date: 2026-12-12
Status: Accepted

## Context

KubePulse checks a snapshot with 12 small detectors: crashloop, image pull, OOMKilled, and the rest. Each detector needs an identity that four places share: the config file, where a user overrides a severity or turns a detector off; the report, where the finding names its detector; diff, where a finding matches across snapshots on detector, object, and summary; and `--print-config`, where the effective config lists every detector.

I needed one place that defines what a detector is, so a new detector cannot land in one of those four places and silently miss the others.

## Decision

A detector is a plain function over the snapshot, such as `detectContainerStates` or `detectCronJobs`, in the `diagnose` package. `DiagnoseWithConfig` calls each one in a fixed list and collects the findings. There is no detector interface, no registry map, and no plugin loading.

The detector name is a plain string on the `Finding` struct. `KnownDetectors()` in `config.go` is the one list of those names, in sorted order. `DefaultSeverity` in the same file holds the default severity for each name. The config loader rejects any name that is not in that list, with the known names in the error.

Adding a detector means five small steps, all in the open: a detect function, a call in `DiagnoseWithConfig`, the name in `KnownDetectors`, a default severity in `DefaultSeverity`, and tests plus a README line. Forgetting the name list is caught by the config loader test and by `Describe`, which prints every name in `KnownDetectors`.

## Consequences

Adding a detector stays cheap, and reading the call list in `DiagnoseWithConfig` shows the whole set in one place. A detector can still be tested on its own, because each function takes only a snapshot.

The name string is load bearing. Renaming a detector breaks config files that name it, changes JSON output, and makes diff treat old and new findings as different problems. I treat a rename as a breaking change, not a tidy up.

`KnownDetectors` and `DefaultSeverity` are two lists that must agree. They live in the same file, next to each other, and the print config test exercises both, so a mismatch shows up in tests before it reaches a user.

## Alternatives considered

A `Detector` interface with a registry map that each detector registers into. I passed on it: with 12 detectors the map adds code and indirection, and the explicit call list already is the registry. If the set grows past a size where a call list is easy to read, I will revisit this.

One detector per file with self registration in `init()`. I passed on it: init order is implicit, and a reader cannot see the whole set without opening every file.
