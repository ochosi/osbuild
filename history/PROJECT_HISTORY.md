# The OSBuild Project: A History (2019-2026)

**A Chronicle of How a 156-Line Prototype Became Enterprise Linux's Image Builder**

---

## Executive Summary

On January 15, 2019, Lars Karlitski committed 156 lines of Python code that would become osbuild—a declarative image building system now powering RHEL, Fedora, and CentOS Stream.

**Understanding osbuild's role**: osbuild is the *low-level pipeline execution engine*. Users don't interact with osbuild directly—they write high-level "blueprints" and submit them to **osbuild-composer**, which translates blueprints into osbuild manifests. This separation of concerns—high-level user intent vs. low-level pipeline execution—has been fundamental since osbuild-composer launched in September 2019.

**The stack**:
- **Users write**: Blueprints (packages, users, settings)
- **Composer defines**: Image types (qcow2, AMI, ISO, etc.)
- **Composer generates**: osbuild manifests (pipeline descriptions)
- **osbuild executes**: Manifests to produce images

Over seven years, osbuild evolved from prototype to production through:
- **6 major periods** of development
- **4,105 commits** from 30+ contributors
- **150+ stages** covering nearly every Linux image customization
- **Multiple isolation technologies**: containers → micro-VMs
- **3 package manager generations**: DNF4 → DNF5
- **Countless architectural decisions**, each carefully debated and documented

This is the story of that evolution—the technical decisions, the design debates, the people who built it, and the principles that guided them.

---

## Table of Contents

1. [The Genesis (January-June 2019)](#the-genesis)
2. [The Foundation (July 2019-December 2020)](#the-foundation)
3. [The Maturation (2021-2022)](#the-maturation)
4. [Production Scale (2023)](#production-scale)
5. [Modern Features (2024-2025)](#modern-features)
6. [Current Era (2026)](#current-era)
7. [The Architectural Journey](#the-architectural-journey)
8. [Community & Contributors](#community--contributors)
9. [Lessons Learned](#lessons-learned)

---

## The Genesis

*January - June 2019 | [Detailed narrative →](draft/narrative/genesis.md)*

### The Beginning: A 156-Line Vision

On January 15, 2019, osbuild began with a single commit:
```
commit ae1afef
Author: Lars Karlitski <lars@karlitski.net>
Date:   Tue Jan 15 15:54:52 2019 +0100

    osbuild
```

Three files. 156 lines. A vision of how image building could be different.

### The Core Idea

From day one, osbuild embodied principles that would guide its entire evolution:

1. **Stage-based pipelines**: Decompose image building into discrete, reusable stages
2. **Declarative approach**: Describe *what* you want, not *how* to build it
3. **Hermetic execution**: Stages see only what they need, nothing more

### Spring Development

After a quiet winter, development resumed in April 2019:
- Input/output handling
- First stages: DNF, Anaconda, QCOW2 assembler
- README documentation
- Apache 2.0 license

### June 2019: The Architecture Emerges

**The Isolation Challenge**: How to run stages safely and reproducibly?

Tom Gundersen (@teg) joined and introduced **systemd-nspawn** for containerization:
- Process isolation via namespaces
- Controlled filesystem access (only /usr from host)
- Stages run as PID 2 with proper init

**Design decision**: Hermetic execution—stages should be black boxes with controlled inputs/outputs.

**First external contribution**: Martin Sehnoutka (@msehnout) opened PR #1, becoming the first external contributor. The community was born.

### Genesis Established

By June 30, 2019:
- ✅ Stage-based architecture
- ✅ systemd-nspawn isolation
- ✅ Input/output model for filesystem trees
- ✅ Growing stage library (~10+ stages)
- ✅ Collaborative culture (respectful code review)

**The foundation was solid. But limitations loomed.**

---

## The Foundation

*July 2019 - December 2020 | [Detailed narrative →](draft/narrative/foundation.md)*

### The Content Store Revolution (July 2019)

PR #5 by Tom Gundersen transformed osbuild's architecture.

**The problem**: Linear pipelines (input → stages → output) couldn't express:
- Reusing intermediate results
- Caching expensive operations
- DAG-like dependencies

**The solution**: Content-addressable storage

Lars Karlitski's review: "This is awesome. Love it."

The content store enabled:
- Named pipelines
- Base pipeline references
- Content hashing for reproducibility
- Reusability across builds

**Single change, profound impact.**

### Formalization (2020)

David Herrmann (@dvdhrm) joined and drove formalization:

**PR #267: Manifest definition and documentation** (March 2020)
- JSON Schema for manifests
- Man page: osbuild-manifest(5)
- Formal specification

Lars: "Wow, amazing ❤️"

**Why this mattered**: By this time (March 2020), osbuild-composer had been generating manifests for production use for 6+ months. Formalizing the manifest format with JSON Schema meant:
- Composer had a stable contract to target
- Manifests became an API between composer and osbuild
- Both projects could evolve independently as long as the manifest format remained compatible

**PR #302: Drop legacy input format** (March 2020)

Breaking change. Deliberate choice:
> "With 2 releases in between, we are now far enough to drop the old format. All code has been converted, our API guarantee is not in place, yet, so lets just drop the legacy code and fully commit to the manifest."

**Design principle**: Break once, clearly, rather than carry legacy forever. This affected osbuild-composer, which had to be updated to generate the new manifest format—but having a single, stable format was worth the one-time migration.

### The Bubblewrap Migration (July 2020)

**PR #389** replaced systemd-nspawn with bubblewrap.

**Why?**
- Explicit control over build environment
- No D-Bus dependency
- Works in containers and sandboxes
- No root required (eventually)
- Faster startup

**Tradeoff**: "We now control the build-root, which also means we have to make sure it works on all our supported architectures, all quirks are included, and all required resources are accessible."

David's pragmatic take: "The good thing here is that we have lots of previous-art we can follow, and all the other ones just play whack-a-mole, so we can join that fun."

**Impact**: Portability. osbuild could now run anywhere.

### Foundation Period Achievements

By December 2020:
- ✅ Content-addressable object store
- ✅ Formal manifest format (JSON Schema)
- ✅ Bubblewrap isolation
- ✅ Checkpoint-based resumable builds
- ✅ ~50+ stages
- ✅ 6+ output formats (qcow2, raw, tar, OCI, OSTree, VHDX)
- ✅ CI/CD with automated testing
- ✅ Man pages and formal documentation

**Commits**: 1,025 (vs 77 in Genesis)

**osbuild was production-ready.**

---

## The Maturation

*2021-2022 | [Detailed narrative →](draft/narrative/maturation.md)*

### Manifest Format v2: Compositional Pipelines

Christian Kellner (@gicmo) introduced **inputs** in early 2021:
- Stages declare explicit dependencies
- Assemblers unified as special stages
- True DAG-based builds

**Impact**: Compose complex images from reusable sub-pipelines.

### The Manifest PreProcessor (mpp)

**Context**: In production, manifests are generated by osbuild-composer from higher-level image definitions and blueprints. Users never write manifests by hand.

**Challenge**: osbuild's test suite needed many manifests for different distros, versions, and configurations. Maintaining test manifests manually was becoming unsustainable.

**Solution**: mpp (Manifest PreProcessor) for test infrastructure
- Variable substitution
- Conditional logic
- Import/compose manifests
- YAML support (more maintainable for test definitions)

**Purpose**: Generate test variants (RHEL 8, RHEL 9, Fedora, different architectures) from base templates, keeping the test suite maintainable.

### Container Embedding (2022)

**PR #952** enabled embedding OCI containers in images.

**Use cases**:
- Edge devices with pre-cached containers
- Air-gapped environments
- Fast boot (no download time)

**Impact**: osbuild for edge computing and IoT.

### Enterprise Features

**LUKS v2 encryption** (PR #879) - Full-disk encryption
**RHSM integration** - Red Hat subscriptions
**Multi-arch validation** - RHEL 8.4/8.5/9.0, x86_64/aarch64/ppc64le/s390x

### Code Quality

- **Black** formatter - Consistent Python style
- **isort** - Import organization
- **Enhanced pylint** - Stricter linting
- **FsCache** - Concurrent cache operations

### Maturation Achievements

By end of 2022:
- ✅ Format v2 with compositional pipelines
- ✅ Scalable test infrastructure (mpp)
- ✅ Container embedding
- ✅ LUKS, RHSM, multi-arch
- ✅ 100+ stages
- ✅ Code quality automation

**Commits**: 1,217

**osbuild had scaled to production.**

---

## Production Scale

*2023 | [Detailed narrative →](draft/narrative/production-scale.md)*

### Ruff: The Linting Revolution

**PR #1264** replaced pylint/autopep8/isort with **Ruff** (Rust-based linter).

**Impact**: 10-100x faster linting. CI dropped from minutes to seconds.

### OSTree Native Containers

**PR #1402**: Deploy OSTree from container registries

**Significance**: Bridged traditional OSTree with container-native workflows.

**PR #1418**: Anaconda ISOs with OSTree containers

Enabled CoreOS-style installations from container images.

### Enterprise Security

- **FIPS mode** (PR #1423)
- **Crypto-policies** (PR #1443)
- **OSCAP enhancements** - Security compliance automation
- **OSTree signatures** - Cryptographic verification

### DNF5 Preparation

**PR #1396**: Import dnf-json

**Strategic**: JSON-based interface works with DNF4 and DNF5.

Avoided tight coupling to DNF4 Python APIs.

### Kickstart Renaissance

Late 2023: Comprehensive kickstart support
- zerombr, clearpart, reboot, network
- sudo user configuration
- ksvalidator integration

**Impact**: osbuild could replace traditional image building workflows.

### Performance

- **FsCache LRU** - Intelligent cache eviction
- **gzip compression** - Faster inter-process communication
- **LOOP_CONFIGURE** - Modern loop device handling

### Production Scale Achievements

By end of 2023:
- ✅ Modern tooling (Ruff, mypy strict)
- ✅ FIPS, crypto-policies, OSCAP
- ✅ OSTree containers
- ✅ Comprehensive kickstart
- ✅ DNF5-ready

**Commits**: 488

**osbuild was enterprise-grade.**

---

## Modern Features

*2024-2025 | [Detailed narrative →](draft/narrative/modern-features.md)*

### Documenting Principles (2024)

**PR #1568**: README now explicitly states osbuild's design principles.

After five years, the principles were formalized:
1. Declarative manifests
2. Hermetic stages  
3. Content addressability
4. Composability
5. Testability

### DNF5 Transition

**Unified tooling** (PR #1721): Single tool for DNF4 and DNF5

**Solver API versioning** (2025):
- PR #2246: Versioned API support
- PR #2287: V2 API with complete metadata

**V2 improvements**:
- Per-transaction results
- Complete package metadata
- RHSM secrets discovery
- Forward-compatible

### VM Isolation: The Next Generation (October 2025)

**PR #2228** by Alexander Larsson: The most significant isolation change since bubblewrap.

**Why VMs?**
1. Use target kernel, not host kernel
   - Build btrfs on RHEL (no btrfs in RHEL kernel)
   - Use fs-verity, composefs features
   - Cross-distro builds (RHEL 10 on RHEL 8)

2. Isolate global kernel state
   - LVM volume groups
   - Loopback devices
   - Device mapper

3. Stronger security guarantees

**Design**: Micro-VMs with QEMU
- Direct-boot kernel from build pipeline
- No disk images (virtiofs mounts)
- PID 1 is osbuild's vm.py script
- Boot time: <2 seconds

**Performance** (fedora-boot.json):
- Without VM: 1:46 min
- With VM+KVM: 1:59 min
- Overhead: ~13 seconds

**Overhead acceptable for the benefits.**

**Design debate**: Should all pipelines use VMs?

Alex's pragmatic answer: Per-pipeline choice. Use VMs where needed (final image pipeline), containers elsewhere.

### Bootc: The Container-Native OS

**Bootc** = bootable containers

Integration milestones:
- PR #1547: bootc.install-to-filesystem (January 2024)
- PR #2187: Unprivileged container builds (September 2025)

**Impact**: Container-native OS delivery with traditional image formats where needed.

### Schema Externalization

**PR #1663**: Schemas as external JSON files

**Benefits**:
- Usable by other tools
- Clearer separation
- Easier review

**PR #2191**: YAML metadata support

Developer-friendly formats.

### Cloud-Native Infrastructure

- **systemd-repart** integration (PR #2189)
- **Fedora CoreOS** extensive support
- **containers-storage** source
- **Manifest guide** documentation (PR #2175)

### Modern Features Achievements

By end of 2025:
- ✅ VM isolation (optional)
- ✅ DNF5 support
- ✅ Bootc integration
- ✅ Versioned Solver API
- ✅ External schemas
- ✅ Manifest guide
- ✅ 150+ stages

**Commits**: 1,304

**osbuild had embraced the future.**

---

## Current Era

*2026 | [Detailed narrative →](draft/narrative/current.md)*

Development continues:

- **Multi-architecture ISOs**: ppc64le, s390x
- **RHUI support**: Cloud-native builds
- **Rootless preparation**: Moving toward non-root builds
- **Flatpak integration**: Desktop application bundles
- **Security hardening**: --drop-cap ALL

### April 2026: Seven Years In

**4,105 commits**. **30+ contributors**. **150+ stages**.

From a 156-line prototype to:
- Image builder for RHEL, Fedora, CentOS Stream
- Multi-architecture support (x86_64, aarch64, ppc64le, s390x)
- Multiple isolation options (containers, VMs)
- Comprehensive output formats (disk images, containers, ISOs, OSTree)

**The work continues.**

---

## The Architectural Journey

### Timeline of Major Architectural Decisions

| Date | Decision | Impact |
|------|----------|--------|
| Jan 2019 | Stage-based pipeline model | Foundational architecture |
| Jun 2019 | systemd-nspawn isolation | Hermetic execution |
| Jul 2019 | Content Store (PR #5) | Caching and reusability |
| Aug 2019 | ObjectStore class (PR #31) | Formalized content addressing |
| Mar 2020 | Manifest format with JSON Schema (PR #267) | API stability |
| Mar 2020 | Drop legacy format (PR #302) | Clean break with past |
| Jul 2020 | Bubblewrap migration (PR #389) | Portability |
| 2021 | Format v2 with inputs | Compositional pipelines |
| 2021 | Manifest PreProcessor (mpp) | Scalable test infrastructure |
| 2023 | DNF-json integration | DNF5 preparation |
| 2024-25 | Solver API versioning | Future-proof API |
| Oct 2025 | VM isolation (PR #2228) | Next-gen isolation |

### Isolation Evolution

**2019**: systemd-nspawn
- Pros: Easy, systemd integration
- Cons: Requires systemd, needs D-Bus

**2020**: Bubblewrap
- Pros: Portable, no D-Bus, explicit control
- Cons: Uses host kernel

**2025**: QEMU Micro-VMs
- Pros: Target kernel, stronger isolation
- Cons: ~13 second overhead (acceptable)

**Pattern**: Each transition addressed limitations of the previous approach while maintaining compatibility.

### Format Evolution

**2019**: Ad-hoc pipeline format
- Simple but limited

**2020**: Format v1 with JSON Schema
- Formal specification
- Manifest format stability

**2021**: Format v2 with inputs
- Compositional pipelines
- Explicit dependencies

**2024**: Versioned Solver API
- Future-proof evolution
- Backward compatibility

**Pattern**: Formalize, stabilize, then evolve with versioning.

---

## Community & Contributors

### The Core Team (by commit count, top 10)

1. **Christian Kellner** (@gicmo) - 1,184 commits
   - Format v2, inputs, checkpoints

2. **Tomáš Hozza** (@thozza) - 333 commits
   - RHSM integration, testing, RHEL support

3. **Michael Vogt** (@mvo5) - 321 commits
   - DNF integration, depsolve

4. **Achilleas Koutsou** (@achilleas-k) - 306 commits
   - Testing, infrastructure, stage development

5. **Lars Karlitski** (@larskarlitski) - 270 commits
   - Co-founder, early architecture

6. **Tom Gundersen** (@teg) - 263 commits
   - Co-founder, Content Store, ObjectStore

7. **Ondřej Budai** (@ondrejbudai) - 211 commits
   - Infrastructure, CI/CD, tooling

8. **David Herrmann** (@dvdhrm) - 192 commits
   - Manifest format, schema, bubblewrap

9. **Brian C. Lane** (@bcl) - 144 commits
   - Image Builder integration, anaconda

10. **Martin Sehnoutka** (@msehnout) - 72 commits
    - First external contributor, CI setup

### Key External Contributors

- **Alexander Larsson** (@alexlarsson) - VM isolation
- **Major Hayden** (@major) - Documentation, testing
- **Kay Sievers** - Early design influence (treesum concept)

### Community Culture

**Respectful code review**: From PR #1 forward, constructive feedback was the norm.

**Design discussions**: Major changes (bubblewrap, VM isolation) had extensive PR discussions.

**RFC process**: Breaking changes labeled as RFC for community input.

**Attribution**: Contributors credited in commit messages and documentation.

**No gatekeeping**: First-time contributors welcomed and mentored.

---

## Lessons Learned

### Design Principles That Worked

1. **Explicit over implicit**
   - Formal schemas caught errors early
   - Explicit inputs better than implicit assumptions

2. **Composability beats monoliths**
   - Small stages → infinite combinations
   - Content store → pipeline reuse

3. **Hermetic execution enables reproducibility**
   - Controlled inputs → predictable outputs
   - Content addressing → bit-identical builds

4. **Isolation can evolve**
   - Containers → VMs seamlessly
   - Per-pipeline choice of isolation

5. **APIs must be versioned**
   - Solver API v1 → v2 without breaking users
   - Manifest format evolution

6. **Break once, cleanly**
   - PR #302: Drop legacy format
   - Better than carrying legacy forever

7. **Test that it works, not just that it builds**
   - PR #79: Verify images actually boot
   - End-to-end validation

### What We'd Do Differently

1. **Version the API from day one**
   - Solver API v1 wasn't versioned initially
   - Learned: Version everything

2. **External schemas earlier**
   - Embedded schemas were harder to maintain
   - Externalized in 2024 (PR #1663)

3. **Stage modularity sooner**
   - meta.json support came late
   - Would have enabled third-party stages earlier

4. **Documentation timing**
   - Manifest guide came in 2025
   - Earlier documentation might have helped adoption

### Architectural Insights

**Content addressing is powerful**: The Content Store (PR #5) enabled everything from caching to resumable builds to pipeline composition. One decision, cascading benefits.

**Isolation is a spectrum**: Not binary (isolated vs not). Containers → VMs shows isolation can be layered.

**Format stability matters**: Once PR #267 formalized manifests, users could rely on them. Stability breeds adoption.

**Break deliberately**: PR #302 showed that breaking cleanly is better than backward-compatibility debt.

**Performance is a feature**: Ruff migration (PR #1264) made development faster. Developer experience matters.

### On Community

**Respectful review from day one** set the tone. PR #1's "Thanks for the patch! It is correct, just had a small nit" established the culture.

**Design discussions matter**: PR #2228 (VM isolation) had extensive back-and-forth. Thoughtful debate → better decisions.

**Attribution builds community**: Crediting contributors by name in history reinforces that people matter.

---

## Conclusion: Seven Years of osbuild

From Lars Karlitski's 156-line commit on January 15, 2019, to today's 150+ stage, multi-architecture, VM-capable image builder, osbuild has remained true to its founding principles while evolving to meet new challenges.

### What osbuild Is

- **Declarative**: Manifests describe *what*, not *how*
- **Composable**: Stages and pipelines combine infinitely
- **Hermetic**: Reproducible builds through controlled environments
- **Portable**: Runs on laptops, servers, containers, clouds
- **Production-grade**: Powers RHEL Image Builder, Fedora IoT, and more

### What osbuild Represents

A testament to **thoughtful architecture**:
- Content Store enabling caching and composition
- Manifest format providing stability
- Isolation evolution from containers to VMs

A model of **community collaboration**:
- 30+ contributors over seven years
- Respectful code review culture
- Design discussions that shape decisions

An example of **principled software engineering**:
- Break deliberately (PR #302)
- Formalize early (PR #267)
- Test thoroughly (boot tests, CI/CD)
- Evolve carefully (versioned APIs)

### The Future

Challenges ahead:
- Rootless osbuild
- Broader VM adoption
- Third-party stage ecosystem
- Cloud-native integration

But the foundation is solid. The principles are sound. The community is engaged.

**osbuild's story continues.**

---

## Further Reading

**Detailed Period Narratives**:
- [Genesis (2019)](draft/narrative/genesis.md)
- [Foundation (2019-2020)](draft/narrative/foundation.md)
- [Maturation (2021-2022)](draft/narrative/maturation.md)
- [Production Scale (2023)](draft/narrative/production-scale.md)
- [Modern Features (2024-2025)](draft/narrative/modern-features.md)
- [Current Era (2026)](draft/narrative/current.md)

**Timeline Data**:
- [Genesis Timeline](draft/timeline/genesis.md)
- [Foundation Timeline](draft/timeline/foundation.md)
- [Maturation Timeline](draft/timeline/maturation.md)
- [Production Scale Timeline](draft/timeline/production-scale.md)
- [Modern Features Timeline](draft/timeline/modern-features.md)
- [Current Timeline](draft/timeline/current.md)

**Archive**:
- [All Issues](issues/)
- [All Pull Requests](pull-requests/)
- [Project Metadata](metadata.json)

---

**Document History**:
- Generated: April 2026
- Sources: Git history, GitHub issues/PRs, commit messages, PR discussions
- Methodology: Automated analysis + human curation

**Attribution**:
This history was compiled from public records with deep respect for the contributors who built osbuild. If you see an error or omission, please open an issue.

---

*"The foundation is solid. The architecture is sound. The community is engaged."*

*— The osbuild journey, 2019-2026*
