# bom-reactor-conflict-transitive

## Feature exercised

This probe exercises two distinct bug fixes shipped in Maven 3.10.3,
combined in a single two-module Maven reactor:

1. **Transitive dependency resolution after version conflicts
   (`tree_structure`)** — Maven 3.10.3 fixes a bug where the
   transitive dependencies of a diamond-conflict winner were silently
   dropped from the resolved tree. This probe creates a diamond where
   `com.google.guava:guava:32.1.3-jre` wins as the direct dep over
   `guava:31.0.1-jre` pulled transitively by `guice:5.1.0`, and the
   winning `guava`'s own transitive set (`failureaccess`, `jsr305`,
   `checker-qual`, `error_prone_annotations`, `j2objc-annotations`,
   `listenablefuture`) must all appear in the resolved tree.

2. **BOM dependency management consistency in reactors
   (`version_constraints`)** — Maven 3.10.3 fixes a bug where a BOM
   imported in the parent POM was not consistently applied to sibling
   modules' dependency management, causing version inconsistencies
   within the same reactor build. The parent imports
   `com.fasterxml.jackson:jackson-bom:2.15.2`, which pins all
   Jackson artifacts to 2.15.2. Both `module-a` and `module-b`
   declare `jackson-databind` without a version, relying on the BOM.
   Both must resolve to 2.15.2.

## Probe metadata

| Field                | Value                                   |
|----------------------|-----------------------------------------|
| Pattern categories   | `tree_structure`, `version_constraints` |
| Maven version target | 3.10.3                                  |
| Java version         | 17.0.10 (LTS)                           |
| Multi-module         | Yes — parent + 2 child modules          |
| BOM                  | `com.fasterxml.jackson:jackson-bom:2.15.2` |
| Registry             | Maven Central                           |
| Generated            | 2026-12-11T11:19:16Z                    |

## Project structure

```
bom-reactor-conflict-transitive/
  pom.xml           parent reactor — imports jackson-bom:2.15.2,
                    pins commons-lang3:3.14.0
  module-a/
    pom.xml         BOM consumer + diamond conflict source
  module-b/
    pom.xml         BOM sibling consistency check (no conflict)
  .whitesource      Bucket-A versioning pin: maven=3.10.3, java=17.0.10
  expected-tree.json  normalized dep tree for Mend output comparison
```

## Concern 1 — Transitive drop after conflict (module-a)

### Diamond graph

```
module-a
  ├── com.fasterxml.jackson.core:jackson-databind (BOM → 2.15.2)
  │     ├── jackson-core:2.15.2
  │     └── jackson-annotations:2.15.2
  ├── com.google.guava:guava:32.1.3-jre          ← DIRECT, depth 1
  │     ├── failureaccess:1.0.1                  ← KEY: must appear
  │     ├── listenablefuture:9999.0-empty-...    ← KEY: must appear
  │     ├── jsr305:3.0.2                         ← KEY: must appear
  │     ├── checker-qual:3.37.0                  ← KEY: must appear
  │     ├── error_prone_annotations:2.21.1       ← KEY: must appear
  │     └── j2objc-annotations:2.8               ← KEY: must appear
  ├── com.google.inject:guice:5.1.0
  │     ├── guava:31.0.1-jre  ← CONFLICT LOSER (depth 2, omitted)
  │     ├── aopalliance:1.0
  │     └── javax.inject:1
  └── org.apache.commons:commons-lang3:3.14.0    (parent depMgmt)
```

**Maven nearest-wins rule:** `guava:32.1.3-jre` is at depth 1 (direct
dependency of `module-a`). `guava:31.0.1-jre` is at depth 2 (via
`guice:5.1.0`). The direct dep wins. `guice`'s transitive guava is
printed as "(omitted for conflict with 32.1.3-jre)" in the
`mvn dependency:tree` output.

**Pre-3.10.3 bug:** After the conflict resolver chose `guava:32.1.3-jre`
as the winner, a bookkeeping error caused the resolver to skip
re-attaching `guava`'s own transitive subtree. As a result, Mend
would see `guava:32.1.3-jre` in the tree but its six transitive
dependencies would be absent. Downstream security or compliance checks
against those transitive artifacts would then produce false negatives.

**Post-3.10.3 expected state:** All six transitive artifacts of
`guava:32.1.3-jre` appear in the tree. Mend's output must include
all of them in `expected-tree.json`.

## Concern 2 — BOM consistency across reactor siblings (module-b)

### BOM inheritance chain

```
Parent POM
  └── dependencyManagement
        └── [BOM import] jackson-bom:2.15.2
              manages: jackson-databind → 2.15.2
                       jackson-core     → 2.15.2
                       jackson-annotations → 2.15.2
        └── [direct pin] commons-lang3 → 3.14.0

module-a: jackson-databind (no version → 2.15.2 from BOM)
module-b: jackson-databind (no version → 2.15.2 from BOM)
          jackson-core     (no version → 2.15.2 from BOM)
```

**Pre-3.10.3 bug:** When Maven processed the multi-module reactor
concurrently (or in a certain ordering), the effective dependency
management from the BOM import was computed per-module lazily. If
`module-b` was resolved before the BOM's management was fully merged
into the reactor's shared model, `jackson-databind` in `module-b`
would fall back to whatever transitive resolution Maven computed
independently — potentially picking 2.14.x or another version
carried by some other transitive path. This created silent version
divergence between sibling modules sharing the same parent BOM.

**Post-3.10.3 expected state:** Both `module-a` and `module-b` must
report `jackson-databind:2.15.2` and `jackson-core:2.15.2`. The
flat `packages` map in `expected-tree.json` has exactly one entry per
artifact at exactly 2.15.2 — a Mend scan showing any Jackson artifact
at a version other than 2.15.2 is a detection failure.

## Mend config

**Bucket A** — `java-maven` has no dynamic version detection from the
manifest. Every probe in this PM MUST ship `.whitesource` with
`scanSettings.versioning` pinning both tool keys.

This probe pins:
- `maven: "3.10.3"` — the exact Maven version that introduced the
  two fixes under test; `install-tool` must provision exactly this
  version so the scan exercises the fixed code paths.
- `java: "17.0.10"` — LTS JDK; pinned to prevent toolchain drift.

`configMode` is `"AUTO"` — no `whitesource.config` ships with this
probe, so Mend's built-in auto-detection applies. Only the two
versioning pins are needed.

No additional dimensions (branch routing, project token, resolver
pre-step toggles) are exercised by this probe.

## Expected dependency tree summary

All packages resolve from Maven Central (`source: "registry"`).
Versions are BOM-managed or directly declared — no floating ranges.

| Package                   | Version                               | Via                                   |
|---------------------------|---------------------------------------|---------------------------------------|
| jackson-databind           | 2.15.2                                | jackson-bom (module-a + module-b)     |
| jackson-core               | 2.15.2                                | jackson-bom (module-a transitive + module-b direct) |
| jackson-annotations        | 2.15.2                                | jackson-bom (transitive via databind) |
| guava                      | 32.1.3-jre                            | direct (module-a); WINNER over 31.0.1-jre |
| failureaccess              | 1.0.1                                 | transitive via guava:32.1.3-jre       |
| listenablefuture           | 9999.0-empty-to-avoid-conflict-with-guava | transitive via guava:32.1.3-jre  |
| jsr305                     | 3.0.2                                 | transitive via guava:32.1.3-jre       |
| checker-qual               | 3.37.0                                | transitive via guava:32.1.3-jre       |
| error_prone_annotations    | 2.21.1                                | transitive via guava:32.1.3-jre       |
| j2objc-annotations         | 2.8                                   | transitive via guava:32.1.3-jre       |
| guice                      | 5.1.0                                 | direct (module-a)                     |
| aopalliance                | 1.0                                   | transitive via guice:5.1.0            |
| javax.inject               | 1                                     | transitive via guice:5.1.0            |
| commons-lang3              | 3.14.0                                | parent depMgmt (module-a + module-b)  |

**Omitted (conflict losers):**
- `guava:31.0.1-jre` via `guice:5.1.0` — depth 2, loses to depth-1
  direct `guava:32.1.3-jre`

## What Mend must detect

1. `failureaccess:1.0.1` appears in the tree under `guava`.
2. `listenablefuture:9999.0-empty-to-avoid-conflict-with-guava`
   appears in the tree under `guava`.
3. `jsr305:3.0.2`, `checker-qual:3.37.0`, `error_prone_annotations:2.21.1`,
   `j2objc-annotations:2.8` all appear in the tree under `guava`.
4. `jackson-databind` appears at version `2.15.2` (not 2.14.x or any
   other version) in both module-a and module-b.
5. `jackson-core` appears at version `2.15.2` (not 2.14.x) in both
   module-a (via databind) and module-b (direct).
6. No package appears with a version other than what `jackson-bom:2.15.2`
   prescribes for jackson-* artifacts.

## Mend failure modes targeted

| Failure mode                                    | Category           |
|-------------------------------------------------|--------------------|
| `failureaccess` missing from tree               | tree_structure     |
| Any guava transitive missing after conflict     | tree_structure     |
| `guava` appears at wrong version (31.0.1-jre)  | tree_structure     |
| `jackson-databind` at version other than 2.15.2 | version_constraints |
| `jackson-core` at version other than 2.15.2    | version_constraints |
| module-a and module-b showing different jackson versions | version_constraints |
| BOM artifact (`jackson-bom:2.15.2`) itself appearing as a dependency | version_constraints |

## Resolver notes (from UA java-jvm.md)

- Mend runs `mvn dependency:tree` at the root (parent) POM.
  For a multi-module reactor, this single invocation captures
  all modules and their dependency trees.
- The UA uses `maven-dependency-plugin:3.6.0:tree` with `-Dverbose`
  flag; verbose mode prints "(omitted for conflict)" annotations that
  make the conflict-loser explicit.
- Pre-step (`maven.runPreStep=true`) is NOT needed for this probe —
  the BOM and dependency coordinates are all from Maven Central and
  do not require a local install first.
- If `maven.ignoreDependencyTreeErrors=true` is set and the tree
  command fails, the UA falls back to parsing `pom.xml` directly
  (direct deps only, no transitives). That fallback would mask both
  bugs this probe targets; ensure the probe environment does NOT set
  that flag.
- `maven.aggregateModules` defaults to false; each module is reported
  separately. The `expected-tree.json` uses the flat-aggregate view
  (all packages in one map) to simplify downstream comparison.
