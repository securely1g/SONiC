# SONiC Bazel migration checklist

Use this checklist for the configurations and deliverables included in the current task. Mark items as verified, pending, or not applicable, with evidence. A partial task can complete while other migration items remain pending.

Select the applicable [migration workflow](migration-workflow.md) sections before using this checklist. Record source compilation, Python wheel production, Docker assembly, and Debian package import/production separately. Container implementations use the [common Docker template](docker-image-template.md).

## 1. Scope and baseline

- Identify the repository, source revision, migration unit, downstream consumers, and applicable HLD phase.
- State which producer changes, which consumer interface it preserves, and which inputs remain supplied by Make or published binaries. Record the selected workflow's completion checks.
- Plan separate PRs for independent features. Identify each feature's concrete consumers, link their PRs when available, and explain the target/build path and need; follow the [feature-splitting workflow](shared-dependency-workflow.md#split-features-and-identify-their-consumers).
- For Project tracking, apply [Docker Area classification](docker-area-classification.md): select every verified consuming Docker as a separate Area tag, including shared dependency PRs. Independently include `base image` for verified host OS, kernel, rootfs, installer or image-assembly impact; preserve applicable Docker tags alongside it. Verify the native multi-select field, complete Docker/image-area catalog and exact saved selection set; reconcile these during authorized babysitting.
- Inventory existing Make/Autotools/CMake or other build commands and any existing Bazel port.
- Record only the outputs required by the current consumer: libraries, executables, generated files, bindings, TARs, Debian packages, wheels, or images. For TAR-to-OCI, apply the [output policy](../SKILL.md#consume-runtime-and-debug-tars-directly-for-oci) and identify any genuine separate DEB consumer before proposing package work. Preserve the legacy Make package path and its CI.
- Identify any proposed new DEB package definitions or packaging targets and record explicit approval before adding them. Record existing approved package scope; ordinary builds, rebuilds, tests and CI of those targets need no renewed DEB approval.
- Record supported OS releases, execution/target architectures, feature flags, optional dependencies, and required services.
- Capture reference artifacts and test results tied to a known source revision and environment.
- For a PR refresh, record the current base and head and validate their combination; check whether the desired fix already exists before preserving a workaround.
- Preserve upstream authorship and useful commit history when adopting existing work.
- For a [component going upstream](../SKILL.md#upstream-a-bazel-component-from-its-fork), record the preserved candidate and fork-only work, matching fork/upstream default SHAs after sync, and the rebased `upload` SHA. Link the passing fork CI for that SHA before opening the upstream draft from `securely1g:upload`.
- Track upstream reviews, CI and follow-up fixes on the same PR and branch. For each fix, verify that both its commit message and PR description identify the triggering upstream commit and PR, the review comment, or the concrete local cause and available evidence. Record updated check results against the new SHA.

**Completion evidence:** a declared configuration matrix, reproducible baseline commands, and an output/test inventory.

## 2. Toolchains and dependency inputs

- Align the Bazel version with the current SONiC consumer requirements.
- Check Bazel Central Registry and upstream Bazel support before developing a dependency module; record the modules/versions inspected and reuse a compatible central module.
- If BCR provides the dependency, require explicit approval for a custom alternative, including when its version, ABI or packaging differs. Record existing approval when it already covers that work.
- Before upgrading or replacing a patched dependency, complete [patch-by-patch verification](../SKILL.md#verify-existing-patches-before-switching-upstream): record upstream coverage for every patch and run its original regressions alongside consumer tests for the supported configurations.
- Pin module versions, source commits and checksums, toolchain, sysroot, and package inputs in the appropriate shared definitions.
- Use one endpoint per registry repository; separate SONiC and BCR registries are allowed. Local builds and CI use the same canonical maintained branch URL, such as `main`, in committed `.bazelrc` files and effective configuration. Follow the [registry URL policy](../SKILL.md#use-main-registry-urls-for-local-builds-and-ci) for any verified Bazel exception. Preserve module versions and source pins, and record the observed registry revision and native coverage. Follow the [registry workflow](shared-dependency-workflow.md#select-one-endpoint-per-registry-repository) for explicit temporary Draft validation of missing entries; never stack endpoints from the same registry as fallbacks.
- Before retaining or setting Ready, establish the [PR's readiness scope](pr-merge-readiness.md#scope-readiness-to-the-proposed-change); record unchanged, unrelated dependencies inherited from maintained `master`/`main` without using them as Draft blockers. For relevant dependencies, verify the [registry endpoint gate](shared-dependency-workflow.md#require-landed-registry-endpoints-before-review): canonical maintained branch for local builds and CI, no temporary override, all required entries and coherent sources, updated effective configuration/CI/docs, and current selection evidence. Any verified Bazel exception must select a landed registry commit. Missing prerequisites keep or return Draft. Include quiet Ready PRs in each babysitter audit.
- Verify each required execution/target pair, including any cross-compilation arrangement used by legacy CI.
- Map native libraries, headers, language packages, and generators to declared Bazel dependencies.
- Map every reusable SONiC Rust library to its owning repository and public target under the [Rust ownership rule](../SKILL.md#keep-reusable-rust-libraries-with-their-owners). Preserve ordinary third-party `crate_universe` resolution. Align the SONiC library's Cargo, module and registry source pins; share defining crate targets for public types/traits across repository boundaries, including third-party types.
- Verify the component's own outputs compile from source. Inventory external target/test dependencies as source-built or pinned package imports, including native wheels and ELF/static libraries; check versions, integrity, architecture, ABI, and transitive requirements under the [component-source policy](source-builds-and-lockfiles.md). Pinned external binaries are allowed and are not automatically migration gaps.
- Keep `MODULE.bazel.lock` ignored and CI-generated. Preserve actual input pins and canonical package locks, including `requirements_lock.txt`, `uv.lock`, `Cargo.lock`, and applicable APT locks, even when generated. Follow the [package-lock policy](source-builds-and-lockfiles.md#keep-canonical-package-locks-in-git): ordinary builds consume reviewed transitive versions and integrity; a generated export needs a checked-in canonical lock, pinned export tooling, and validation that the locked selection is preserved. Retain generated Bazel resolution state as validation evidence.
- For applicable `rules_rust/crate_universe` consumers, keep `Cargo.lock` tracked and generate ignored `Cargo.Bazel.lock` during preparation with the pinned shared helper. `rules_rs/from_cargo` consumes tracked `Cargo.lock` directly. Validate unchanged Cargo pins and prepare owning libraries before external consumers; retain applicable generated metadata and receipts.
- Classify execution tools and their runtime libraries/data separately from target headers and libraries. Verify [BCR-first tool selection](../SKILL.md#use-native-bazel-actions-and-declared-tools): compatible maintained BCR rulesets/toolchains, then existing project/shared tools, then pinned source builds. Record the BCR modules/versions checked and why each earlier option is unsuitable; keep the target system ABI foundation in `sysroot`. Ordinary target/test libraries remain explicit target dependencies and may come from pinned packages. See [build tools and sysroot guidance](build-tools-and-sysroot.md).
- Inspect custom rule tool and bundle edges for `cfg = "exec"`, keep target dependencies in the target configuration, and align tool selection with the action's execution platform. Verify tool runtime inputs are declared rather than taken from the worker's installation.
- Isolate compatibility paths that still depend on an older Bazel version or the SONiC slave environment.
- Compare compiler, linker, and feature options with the baseline; document intentional differences.
- For shared dependency changes, verify the source-to-registry-to-consumer chain and actual module resolution; prefer focused architecture checks for early feedback before expensive integration builds.
- For an affected open registry stack, retain one unreleased candidate per module. Inventory other open module PRs and affected consumer selections; preserve published entries, recheck publication before cleanup, and remove superseded draft directories, metadata, and CI jobs together using the [draft-version workflow](shared-dependency-workflow.md#keep-one-unreleased-candidate-per-module).

**Completion evidence:** toolchain resolution and dependency analysis for each selected configuration, with remaining host dependencies identified.

## 3. Build graph and feature coverage

- Define targets for source libraries, linked binaries, generators, bindings, packages, and tests at useful cache boundaries.
- Compile ordinary external packages with native rules under [external source packages](external-source-packages.md). Retain configure/Make only for an explicitly approved specialized exception; then verify declared execution tools, target dependencies, staged runtime/debug TAR outputs and foreign-action cache granularity separately from native per-source caching.
- Keep reusable SONiC Rust library and binding rules with the library owner. Verify that consumers depend on the owner's target and remove duplicate consumer compilation/binding definitions; normal transitive builds and cache reuse remain valid.
- Compare source and header inventories with the legacy build, including nested directories and conditional sources.
- Trace the component's required outputs to their generation, compilation, and link actions. Trace imported external libraries to pinned package inputs; fetching source alongside an import does not prove that dependency was compiled.
- Declare generated inputs and their dependencies. Make externally supplied generated files explicit interfaces when migration requires them.
- Preserve public include paths, target interfaces, link behavior, and feature selections needed by consumers.
- Use explicit required target lists for validation; inspect incompatible and manual targets deliberately.
- Distinguish new DEB package definitions from instances produced by existing approved targets, including test fixtures and wrappers. Obtain approval before adding a new producer; preserve ordinary validation of existing approved targets.

**Completion evidence:** clean builds of every required target and a reviewed mapping from legacy inputs/outputs to Bazel targets.

## 4. Runtime and package contracts

- Verify library SONAMEs, exported interfaces, filenames, runtime search behavior, and dynamic dependencies.
- Verify installed paths, architecture directories, relative symlinks, ownership, permissions, and configuration files.
- Check that each required package format has the metadata and contents its consumers expect.
- Exercise a real consumer using the Bazel runtime environment and the extracted package.
- Install the actual package in a clean environment with only its declared runtime dependencies; exercise loading/imports and CLI behavior without Bazel runfiles or test-only search paths masking missing files or dependencies.
- Keep runtime package inputs visible in the downstream Bazel dependency graph.

**Completion evidence:** runtime-loading and package-layout checks plus consumer validation. For requested Debian outputs, include the [Make equivalence](make-bazel-equivalence.md) result against Make's package and state any remaining metadata work.

## 5. Tests and CI

- Run existing unit and integration coverage for the selected configuration.
- For Rust ownership changes, run owner tests and a real downstream consumer on the declared architectures/features. Exercise native linkage and cross-repository public type/trait compatibility when applicable; retain resolved target and source-pin evidence.
- Add focused regression tests for failures introduced or exposed by the migration, such as missing sources, runtime names, or package entries.
- Record tests that need Redis, databases, hardware, or other services, and define where they run.
- Use a CI matrix matching the supported OS and execution/target combinations.
- For component implementation PRs, follow [source PR CI completion](source-pr-ci.md): verify PR-triggered source-repository jobs on the current revision for every declared configuration. Record source build/generation coverage separately from prebuilt-import validation; registry CI alone does not complete source PR CI.
- For claimed cross-compilation support, verify configured tool architectures, run the generator on the execution platform, and compile its output for the target. Native AMD64 and ARM64 builds alone do not establish cross-compilation correctness.
- Pin CI tools and userspace inputs according to repository conventions; check Bazel formatting.
- Build explicit output and test targets and make artifact collection fail on missing required files.
- Run the required builds, tests and CI for existing approved package targets within the task scope. Do not request approval again just because validation produces fresh DEB files. If validation needs a new package definition or packaging target, obtain approval before introducing it.
- Inspect downloaded artifacts as consumers receive them.
- Before publishing or updating a build-infra or registry PR, verify one logical commit per independent fix or feature relative to its actual base. A single-feature PR normally has one own commit; fold corrections into that feature's commit. Preserve separate commits in a user-authorized consolidation, even when they update one unpublished module version. Follow the [logical-commit rule](../SKILL.md#keep-one-logical-commit-per-fix-or-feature). After a split, verify independent CI selection and reconcile source/consumer descriptions and Project dependency links for each feature.
- Verify a fresh checkout without `MODULE.bazel.lock` builds for each declared configuration, preserves canonical package locks and their dependency selections, produces the ignored Bazel lock as retained CI evidence, and leaves tracked files unchanged. Synchronize workflows, collectors, and documented commands.
- For applicable `rules_rust/crate_universe` consumers, start without `Cargo.Bazel.lock` and generate it before dependency evaluation under the [Rust preparation policy](../SKILL.md#generate-rust-bazel-metadata-during-build-preparation). `rules_rs/from_cargo` consumes tracked `Cargo.lock` directly without adding `Cargo.Bazel.lock`. Validate the declared execution/target architectures and required downstream consumers. When image integration is in scope, verify preparation in the actual image checkout after pristine-source verification and validate the image/installer boundaries required by that task.

### Repository auto-merge

- Enable the repository's `allow_auto_merge` setting for each repository in the authorized onboarding scope.
- Require the supported build/test checks on the target branch using check names and app identities observed in current PR runs. Keep CodeQL and its language analyses informational under [the CodeQL policy](../SKILL.md#keep-codeql-informational); preserve other required checks and unrelated branch protections.
- Verify CodeQL still runs and reports actual results in all PR checks, while no required check, workflow, aggregate, or code-scanning rule makes it a merge gate. Record failures and findings separately from required-check enforcement.
- Use the migration PR to verify that the intended checks appear in `gh pr checks --required`. While one is pending, confirm the normal merge state is blocked and an unscheduled PR reports `viewerCanEnableAutoMerge: true`.
- Record existing bypass permissions. If all checks finished before observation, record the configuration as verified and the waiting behavior as pending until an ordinary CI run provides evidence.
- Treat enabling auto-merge on a particular PR as a separate merge action requiring the user's authorization; repository setup alone does not schedule a merge.

**Completion evidence:** current source PR build/test jobs pass for the declared configurations, expected artifacts are downloadable, skipped or unsupported coverage is visible, and the repository setting and PR-level auto-merge eligibility are verified. Record the PR head, tested revision, run/check URLs, required check identities, and informational CodeQL results separately. Distinguish configuration evidence from an observed pending-check gate.

## 6. Security and generated-code analysis

- Inventory the source files and generated wrappers covered by the previous analyzer pipeline.
- Initialize compiler tracing before the Bazel build and prevent cached compiler actions from bypassing extraction.
- Keep dependency download caches only where they do not hide compilation from the analyzer.
- Compare extracted and reported source coverage, including generated files outside the source tree.
- Preserve undeclared-header and dependency checks while accommodating analyzer execution constraints.

**Completion evidence:** analyzer jobs pass and coverage differences are explained. Compilation of a file and reporting findings for that file are separate checks.

## 7. Debug artifacts

Apply this section to native ELF artifacts that require source-level debugging.

- Verify the selected `sonic-build-infra` rules before using `sonic_deploy_tar`, `force_debug_build`, or `debug_symbols_layer`.
- Derive the deployed runtime copy and detached debug information from one linked ELF.
- Retain the selected optimization policy while generating the required debug information.
- Verify build-ID agreement, debug-link checksum, useful DWARF sections, and GDB source-file and line lookup.
- Retain or publish runtime and symbol archives together with architecture, configuration, build IDs, and checksums.
- Record source-bundling or split-DWARF requirements separately; the existing detached-ELF collector does not supply those automatically.

**Completion evidence:** a matching runtime/symbol pair and a successful debugger lookup for each required configuration.

## 8. Downstream image integration

- Keep new or changed dependency source builds and runtime/debug TAR or Python wheel outputs in separate producer PRs, grouped by component. Keep the container PR focused on consuming those targets and image integration, with actual prerequisite links recorded. Do not add unused DEB producers, package-only CI gates, or Project dependencies to the selected TAR path.
- For a Docker/OCI build request, inventory every project runtime component and transitive dependency, including base-image contents, and bind each to compatible Bazel source/package targets. Reuse existing owner targets and identify missing feature support before adding import adapters. Pinned Debian APT packages remain allowed; Make-produced project artifacts remain migration gaps under the [OCI runtime policy](../SKILL.md#build-oci-images-with-bazel-built-project-runtime-dependencies).
- For DEB-to-OCI assembly, record the selected `rules_distroless`, `tar.bzl` BSD tar toolchain and `rules_oci` roles/versions under the [upstream-component policy](../SKILL.md#reuse-upstream-components-for-deb-to-oci-assembly). Verify the consumer BUILD file declares upstream extraction and assembly directly, generic archive/OCI processing stays upstream, and no shared importer or custom assembly wrapper is introduced without explicit scoped approval. Preserve package metadata and order, and validate runtime/debug identity and reproducibility.
- Update the consumer's module dependencies and runtime package targets.
- Verify that the container loads the intended library or binary, especially when a base image already contains another copy.
- Build Python distributions as owner wheels and install the tested wheels through shared wheel_layer into image TARs. Check installed payloads, metadata, imports and entry points, target tags/ABI, and the complete locked Requires-Dist closure. Do not require a duplicate direct-source TAR target; existing bindings delivered with native runtime TARs may retain that interface.
- Build the debug variant from the same runtime image and add matching symbols and tools.
- For imported Make-built or prebuilt content, provide symbols from the matching producer build or record the coverage gap.
- Validate the user-facing Make/Bazel entry point required by the current migration phase.
- Before merge or migration completion, run the [Make equivalence check](make-bazel-equivalence.md) on the current PR head's runtime and debug archives, building Make's side from the same sources with the Bazel path disabled. Fix each difference or name it in a rule that states its cause; a component TAR PR records the image comparison as pending.
- Follow the Docker template's locked APT selection, base-collision, installed-state, runtime/debug ancestry, archive and producer-transition checks; distinguish structural checks from actual image and service validation.

**Completion evidence:** project runtime source coverage, consuming-image behavior, package selection, and debugger lookup are verified in the actual image, and its archives pass the Make equivalence check. Record explicit narrower user scope and any remaining Make producers; image assembly or installer CI alone does not complete a default OCI migration.

## 9. Documentation, performance, and rollout

- Document prerequisites, exact build/test commands, artifact paths or download steps, supported configurations, and known gaps.
- Record clean, no-op, and representative source-edit timings when required by the task or rollout criteria, including cache settings and machine details.
- Compare required runtime behavior, package layout, dependency versions, and relevant image characteristics with the baseline.
- Apply the project's migration phases and agreed exit criteria before changing defaults or retiring legacy paths.

**Completion evidence:** another developer can reproduce the declared configuration from a clean checkout, and the applicable rollout criteria have evidence.

## Suggested completion record

| Field | Record |
| --- | --- |
| Source | Repository and revision |
| Integration | Base and head revisions, tested merge or ancestry evidence, and resolved shared dependencies |
| Configuration | OS, toolchain, execution/target architecture, feature flags |
| Required outputs | Explicit target labels and package formats |
| Migration boundary | Source compilation, wheel/package production, image assembly or binary import; remaining producers |
| Validation | Tests, runtime/package checks, and service requirements |
| Make equivalence | Tested PR head, checker revision, required and diagnostic pairs, scoped gate result, accepted-rule counts, and report location; every required pair present with no unaccepted differences |
| Analysis | Analyzer jobs and source-coverage result |
| Auto-merge | Repository setting, target branch, required checks, bypass permissions, and PR eligibility evidence |
| Artifacts | Locations, checksums, and matching debug information |
| Consumers | Module and image integrations verified |
| Performance | Environment, cache settings, and measured scenarios when applicable |
| Remaining work | Pending configurations, gaps, and downstream dependencies |

## Technical stage records

- [ ] Complete the [14-group Make analysis](analyze-make-component.md); separate confirmed, unresolved and inapplicable facts.
- [ ] Map original archive/packaging inputs and preparation phases to declared fetch rules; keep downloaded originals out of overlays.
- [ ] Map each source/generator/configuration/install fact to a native target and real consumer using [implementation steps](implement-component.md).
- [ ] Apply each relevant language, code-generation, installation and image route from the main entrypoint.
- [ ] Build source-owned Python wheels and install those exact artifacts through shared wheel_layer for OCI/rootfs. Keep wheel metadata separate from final environment resolution; maintain checked-in runtime locks driven by Requires-Dist and verify the installed closure.
- [ ] Use a shared APT source and lock for payloads, target libraries and execution tools; preserve existing package pins.
- [ ] Keep the old public rule contract at each PR boundary; test same-PR producer/consumer changes together.
- [ ] Run [contract-based acceptance](review-port.md), preserve exact inputs/artifacts and record PASS/FAIL/NOT_RUN/BLOCKED by configuration.
- [ ] Before merge or migration completion, pass the [Make equivalence check](make-bazel-equivalence.md) on the current PR head for every affected runtime/debug image archive and approved DEB explicitly in scope, with every accepted difference named in `rules.py`. Record the required set before execution and report unrelated pairs as diagnostics. Missing, pending, failed or stale equivalence results alone do not block Ready for review or return a PR to Draft.
- [ ] Keep local worktree/base-branch setup out of the technical component instructions; use the original workspace and PR policies where applicable.
