# Production Scale Period (2023)

**Key Theme**: Performance, tooling, and enterprise-grade features

**Major Milestones**:
- Ruff linting replaces pylint/autopep8/isort for faster development
- Package layout reorganization for better modularity
- DNF-json import (preparation for DNF5)
- OSTree container deployment support
- Extensive kickstart automation support
- Security hardening (FIPS, crypto-policies)
- Performance improvements (FsCache LRU, gzip compression)
- Mypy strict type checking

**Key Contributors**: @achilleas-k (Achilleas Koutsou), @ondrejbudai (Ondřej Budai), @mvo5 (Michael Vogt), @thozza (Tomáš Hozza), @gicmo (Christian Kellner)

**Total Commits**: 488

---

## Scaling for Performance

### Tooling Modernization: The Ruff Migration

[PR #1264: "lint: ruff replaces pylint, autopep8, and isort"](https://github.com/osbuild/osbuild/pull/1264) (March 2023)

**The Challenge**: As the codebase grew, linting became a bottleneck. Pylint was thorough but slow, and using three separate tools (pylint, autopep8, isort) added friction.

**The Solution**: Ruff—a Rust-based linter/formatter that's 10-100x faster than Python equivalents.

**Impact**:
- Faster CI (lint checks dropped from minutes to seconds)
- Single tool replacing three
- Better developer experience
- Compatibility with existing rules

Follow-up in July with [PR #1352: "lint: the blackening"](https://github.com/osbuild/osbuild/pull/1352) completed the code quality modernization.

### Package Layout Reorganization

[PR #1357: "osbuild: package layout reorganisation"](https://github.com/osbuild/osbuild/pull/1357) (August 2023)

As osbuild matured, the monolithic package structure became unwieldy. This PR restructured the codebase for better modularity and maintainability.

**Benefits**:
- Clearer separation of concerns
- Easier to navigate for new contributors
- Foundation for future modularization

### Performance Optimizations

**Cache Management**:
- [PR #1453](https://github.com/osbuild/osbuild/pull/1453): "osbuild/util/fscache: calculate actual size of files" (November 2023)
- [PR #1498](https://github.com/osbuild/osbuild/pull/1498): "fscache: implement last_used() helper" (December 2023)
- [PR #1503](https://github.com/osbuild/osbuild/pull/1503): "fscache: do LRU cache removal when the cache is full on store()" (December 2023)

**Result**: Intelligent cache eviction based on actual usage, preventing unbounded cache growth.

**Communication**:
- [PR #1303](https://github.com/osbuild/osbuild/pull/1303): "jsoncomm: gzip messages" (May 2023) - Compressed inter-process communication for faster builds

**Loop Devices**:
- [PR #1253](https://github.com/osbuild/osbuild/pull/1253): "loop: use LOOP_CONFIGURE when available" (March 2023) - Modernized loop device handling

---

## OSTree & Immutable Infrastructure

### OSTree Container Deployment

[PR #1402: "stages/ostree.deploy.container: allow deploying from container"](https://github.com/osbuild/osbuild/pull/1402) (October 2023)

**The Shift**: OSTree native containers were becoming the future of immutable infrastructure. This PR enabled deploying OSTree commits directly from container registries.

**Significance**: Bridged the gap between traditional RPM-based OSTree and container-native workflows.

### Anaconda ISOs with OSTree Containers

[PR #1418: "Add support for building anaconda ISOs with ostree native containers"](https://github.com/osbuild/osbuild/pull/1418) (October 2023)

**What it enabled**: Create installation media that deploys OSTree-based systems from container images.

**Use cases**: 
- CoreOS-style installations
- Immutable infrastructure deployment
- Edge device provisioning

### OSTree Signatures & Composefs

[PR #1343: "stages: Add stages to support ostree signatures and composefs"](https://github.com/osbuild/osbuild/pull/1343) (July 2023)

**Composefs**: New filesystem composition technology for OSTree, providing better performance and security.

[PR #1445: "Add stages to sign ostree commits"](https://github.com/osbuild/osbuild/pull/1445) (November 2023)

**Security**: Cryptographic signing for OSTree commits, enabling verified boot chains.

---

## Enterprise & Security Features

### FIPS Mode Support

[PR #1423: "stages: add `org.osbuild.fips-mode-setup` stage"](https://github.com/osbuild/osbuild/pull/1423) (November 2023)

**FIPS 140-2**: Required for government and regulated industries. This stage configures FIPS mode during image building.

### Crypto Policies

[PR #1443: "stages: add `org.osbuild.update-crypto-policies` stage"](https://github.com/osbuild/osbuild/pull/1443) (November 2023)

**System-wide crypto policy** configuration, essential for compliance and security hardening.

### Security Compliance (OSCAP)

Multiple improvements to OpenSCAP integration:
- [PR #1395](https://github.com/osbuild/osbuild/pull/1395): "stages/oscap.remediation: Properly utilize offline capabilities" (October 2023)
- [PR #1407](https://github.com/osbuild/osbuild/pull/1407): "stages:oscap.autotailor: add key/value overrides" (October 2023)
- [PR #1459](https://github.com/osbuild/osbuild/pull/1459): "stage(oscap.remediation): link /proc/self/fd to /dev/fd" (November 2023)

**Impact**: Better security compliance automation, critical for regulated environments.

---

## Kickstart Automation Renaissance

Throughout late 2023, kickstart support was significantly enhanced:

**Core Support**:
- [PR #1426](https://github.com/osbuild/osbuild/pull/1426): "kickstart: add support for zerombr, clearpart" (November 2023)
- [PR #1435](https://github.com/osbuild/osbuild/pull/1435): "stages(kickstart): implement reboot option" (November 2023)
- [PR #1451](https://github.com/osbuild/osbuild/pull/1451): "stages(kickstart): add network support to kickstart" (November 2023)
- [PR #1454](https://github.com/osbuild/osbuild/pull/1454): "stage(kickstart): implement sudo support for users setting" (November 2023)

**Testing**:
- [PR #1425](https://github.com/osbuild/osbuild/pull/1425): "stages: add new unit test for kickstart stage"
- [PR #1434](https://github.com/osbuild/osbuild/pull/1434): "stages(kickstart): run ksvalidator as part of the tests"

**Why it mattered**: Kickstart is ubiquitous in RHEL/Fedora automation. Robust kickstart support meant osbuild could replace or augment traditional image building workflows.

---

## DNF Evolution: Preparing for DNF5

[PR #1396: "depsolve: import `dnf-json`"](https://github.com/osbuild/osbuild/pull/1396) (October 2023)

**Context**: DNF5 (the next generation package manager) was on the horizon. This PR imported `dnf-json`, a standalone depsolving tool that could work with both DNF4 and DNF5.

**Strategic**: Rather than tightly coupling to DNF4 Python APIs, osbuild moved toward a JSON-based interface that would survive the DNF5 transition.

Related:
- [PR #1333](https://github.com/osbuild/osbuild/pull/1333): "dnf4.mark: mark packages in DNF state database" (June 2023)

---

## Container Embedding Improvements

[PR #1252: "Preserve manifest list digest when embedding containers"](https://github.com/osbuild/osbuild/pull/1252) (March 2023)

**The Problem**: When embedding multi-arch containers, the manifest list digest needed to be preserved for proper verification.

**The Fix**: Ensured embedded containers maintained their cryptographic integrity.

---

## Filesystem Innovations

### Btrfs Subvolumes

[PR #1312: "Add support for btrfs subvolumes, metadata profiles and compression"](https://github.com/osbuild/osbuild/pull/1312) (May 2023)

**What it enabled**: 
- Btrfs subvolumes for advanced layouts
- Compression options (zstd, lzo, zlib)
- Metadata profiles

**Use cases**: NAS appliances, storage-heavy workloads

### EROFS Support

[PR #1379](https://github.com/osbuild/osbuild/pull/1379) / [PR #1437](https://github.com/osbuild/osbuild/pull/1437): "add org.osbuild.erofs stage" (September/November 2023)

**EROFS**: Enhanced Read-Only File System, used in Android and increasingly in Linux containers.

**Why add it**: Read-only, space-efficient filesystems for containers and embedded systems.

### FAT Geometry Options

[PR #1391: "Support FAT FS Geometry Options"](https://github.com/osbuild/osbuild/pull/1391) (September 2023)

**UEFI requirements**: Some systems require specific FAT filesystem geometry for boot partitions.

---

## Type Safety & Code Quality

[PR #1476: "osbuild: add mypy-strict check"](https://github.com/osbuild/osbuild/pull/1476) (November 2023)

**Philosophy**: Catch bugs at development time, not runtime.

**Impact**: Mypy strict mode enforced comprehensive type annotations, reducing a whole class of bugs.

Combined with Ruff, the codebase achieved a level of quality tooling comparable to statically-typed languages.

---

## Stage Modularity

[PR #1460: "osbuild: first step towards stage separation - allow `meta.json` for stages"](https://github.com/osbuild/osbuild/pull/1460) (November 2023)

**Vision**: Move toward stages as independent modules with metadata-driven discovery.

**Benefits**:
- Easier third-party stage development
- Better separation of core vs. contrib stages
- Foundation for future plugin architecture

---

## Production Scale Period: Enterprise-Ready

By the end of 2023, osbuild had become truly enterprise-grade:

**Performance**:
- ✅ Modern tooling (Ruff, mypy strict)
- ✅ Intelligent cache management (LRU eviction)
- ✅ Optimized communication (gzip compression)

**Security & Compliance**:
- ✅ FIPS mode support
- ✅ Crypto-policies configuration
- ✅ OSCAP integration enhancements
- ✅ OSTree signature verification

**Modern Infrastructure**:
- ✅ OSTree container deployment
- ✅ Composefs support
- ✅ Bootupd integration
- ✅ Container embedding with integrity

**Automation**:
- ✅ Comprehensive kickstart support
- ✅ Anaconda ISO generation
- ✅ DNF-json foundation for DNF5

**Code Quality**:
- ✅ Type safety (mypy strict)
- ✅ Fast linting (Ruff)
- ✅ Modular package structure
- ✅ Extensive test coverage

**The Numbers**:
- **Commits**: 488
- **Major features**: 20+ significant enhancements
- **New stages**: 15+ new stages added
- **Security**: FIPS, OSCAP, crypto-policies, signatures

## Looking Forward

2023 solidified osbuild's position as the image builder for modern Linux. But the ecosystem continued evolving:
- DNF5 was approaching maturity
- VM-based isolation promised even stronger guarantees
- The stage library, while comprehensive, needed ongoing maintenance
- Cloud-native workflows were becoming dominant

These trends would drive **Modern Features** (2024-2025), where osbuild would embrace DNF5, experiment with VM isolation, and continue pushing the boundaries of what an image builder could do.

---

*Next Period: [Modern Features (2024-2025)](modern-features.md) - DNF5 transition, VM isolation, and cutting-edge capabilities*
