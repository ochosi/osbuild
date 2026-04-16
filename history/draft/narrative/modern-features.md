# Modern Features Period (2024-2025)

**Key Theme**: DNF5 transition, VM isolation, and cloud-native integration

**Major Milestones**:
- DNF5 support and unified depsolve tooling (2024-2025)
- VM-based pipeline isolation (October 2025)
- Bootc integration for bootable containers
- Solver API versioning for future evolution
- Schema externalization and stage modularity
- Manifest guide documentation
- Systemd-repart integration
- Unprivileged container support

**Key Contributors**: @achilleas-k (Achilleas Koutsou), @alexlarsson (Alexander Larsson), @mvo5 (Michael Vogt), @ondrejbudai (Ondřej Budai), @thozza (Tomáš Hozza), @bcl (Brian C. Lane)

**Total Commits**: 1,304

---

## Documenting Principles (2024)

[PR #1568: "README: Add OSBuild's principles"](https://github.com/osbuild/osbuild/pull/1568) (February 2024)

After five years of evolution, the team formalized osbuild's design principles in writing. These principles, hard-won through experience, guided all architectural decisions:

**Core Principles** (paraphrased):
1. **Declarative manifests**: Describe *what*, not *how*
2. **Hermetic stages**: Stages see only what they need
3. **Content addressability**: Reproducible builds through hashing
4. **Composability**: Small, focused stages over monoliths
5. **Testability**: If it's not tested, it's broken

---

## The DNF5 Transition

### Background: Why DNF5 Matters

DNF (Dandified YUM) had served the RPM ecosystem well, but DNF5 promised:
- Better performance (C++ core vs Python)
- Improved dependency resolution
- Modern API design
- Better plugin architecture

For osbuild, tight coupling to DNF4 APIs was a liability.

### Unified Depsolve Tooling (2024)

[PR #1721: "tools: merge osbuild-depsolve-dnf{,5} into a single file"](https://github.com/osbuild/osbuild/pull/1721) (April 2024)

Rather than maintaining separate tools for DNF4 and DNF5, the team unified them into a single tool that could handle both.

**Strategy**: Use a common JSON interface, detecting which DNF version was available at runtime.

[PR #1744: "Enable osbuild-depsolve-dnf5 testing and fix a bug"](https://github.com/osbuild/osbuild/pull/1744) (April 2024)

DNF5 testing revealed bugs. Fixing them early, before DNF5 became the default, prevented future pain.

### Solver API Versioning (2025)

By 2025, the limitations of the original solver API were clear. The team designed a versioned API to enable evolution without breaking existing manifests:

- [PR #2236](https://github.com/osbuild/osbuild/pull/2236): "tools/test/depsolve: refactor tests to prepare for testing multiple API versions" (November 2025)
- [PR #2246](https://github.com/osbuild/osbuild/pull/2246): "Refactor Solver API to Support Versioning" (November 2025)
- [PR #2258](https://github.com/osbuild/osbuild/pull/2258): "Solver: prepare for V2 API with per-transaction depsolve results" (November 2025)
- [PR #2287](https://github.com/osbuild/osbuild/pull/2287): "Add V2 Solver API with complete package metadata, per-transaction results, and RHSM secrets discovery" (December 2025)

**V2 API Improvements**:
- Per-transaction results (better error reporting)
- Complete package metadata (beyond just RPM names/versions)
- RHSM secrets discovery (better entitled content handling)
- Forward-compatible versioning

**Design philosophy**: Learn from V1's limitations, but don't break existing users.

---

## VM Isolation: The Next Generation (October 2025)

[PR #2228: "Support building pipelines in a VM"](../pull-requests/merged/2228-support-building-pipelines-in-a-vm.md) by Alexander Larsson (@alexlarsson) represented the most significant isolation innovation since the bubblewrap migration in 2020.

### The Motivation

Bubblewrap provided excellent process isolation, but limitations had emerged:

1. **Kernel dependencies**: Stages used the *host* kernel, not the *target* kernel
   - Can't build btrfs images on RHEL (no btrfs in RHEL kernel)
   - Can't use new filesystem features (composefs, fs-verity) unless host kernel supports them
   - RHEL 10 images on RHEL 8 hosts hit kernel incompatibilities

2. **Global kernel state**: Some operations affected global kernel state
   - LVM volume groups
   - Loopback device allocation
   - Device mapper state

3. **Security**: Tighter isolation would enable more use cases
   - Eventually, fully non-root builds

### The Design

**Micro-VM architecture using QEMU**:
- Direct-boot kernel and initrd from the build pipeline
- No disk images (uses virtiofs mounts)
- PID 1 inside VM is osbuild's vm.py script
- Shared object store via virtiofs

**Mounts via virtiofs**:
- Build pipeline directory (VM rootfs)
- osbuild source/lib directory
- Object store (for pipeline inputs/outputs)

**Performance** (from PR discussion, fedora-boot.json on x86):
- VM boot time: <2 seconds
- Image pipeline with VM+KVM: 13 seconds (vs 4 seconds without)
- Full build with VM: 1:59 minutes (vs 1:46 without VM)

**Overhead**: ~13 seconds for VM-accelerated builds. Acceptable for the isolation benefits.

### The Discussion

Brian C. Lane's question captured the community's thoughtfulness:
> "This looks like an interesting addition, but I seem to be missing the context of when and why this would be used instead of the existing buildroots."

Supakeen (@supakeen) articulated the vision:
> "In general I've been feeling like we should move to micro virtual machines in environments where they are available. They just give better isolation guarantees."

But also the constraint:
> "What does worry me is that we *won't* have virtualization available everywhere we run `osbuild` and thus we might end up on two diverging paths."

Alex's response revealed the pragmatism:
> "The lack of generally available nested virtualization makes always relying on virtualization a non starter in many cases."

**Solution**: Per-pipeline VM support. Use VMs where needed (e.g., for the final "image" pipeline doing loopback mounts), containers elsewhere.

### Emulated vs Accelerated

Performance data from the PR:
- **With KVM** (hardware acceleration): 13 seconds for image pipeline
- **Without KVM** (emulation): 90 seconds for image pipeline

**Implication**: VM isolation is practical even for aarch64 cloud environments without nested virtualization, if used selectively.

### SELinux Challenges

The PR discussion revealed ongoing challenges:
- Virtiofs passes xattrs through, including security.selinux
- In non-root scenarios, can't set security.selinux xattrs
- Remapping to user.* xattrs fails (symlinks don't support user xattrs)

**Status**: VM isolation works as root, and in privileged containers. Fully non-root builds remain a work in progress.

[PR #2292: "Improve robustness of --in-vm support"](https://github.com/osbuild/osbuild/pull/2292) (December 2025) continued refining the feature.

---

## Bootc: The Bootable Container Era

### What is Bootc?

Bootc (bootable containers) is Red Hat's vision for the next generation of OS delivery:
- Entire OS shipped as an OCI container
- Atomic updates via container pull
- Unified tooling between OS and applications

For osbuild, bootc support meant bridging traditional image building with container-native workflows.

### Integration Milestones

[PR #1547: "stages: add new `org.osbuild.bootc.install-to-filesystem`"](https://github.com/osbuild/osbuild/pull/1547) (January 2024)

**What it does**: Install a bootc container image to a filesystem, making it bootable.

**Use case**: Take a container from a registry, turn it into a bootable disk image.

[PR #1682: "stages: allow bootc.install-to-filesystem work without selinux"](https://github.com/osbuild/osbuild/pull/1682) (March 2024)

**Flexibility**: Some environments don't need SELinux. Make it optional.

[PR #2187: "Allow building bootc images in unprivileged containers"](https://github.com/osbuild/osbuild/pull/2187) (September 2025)

**Cloud-native**: Enable bootc builds in CI/CD pipelines running as unprivileged containers.

**Impact**: Bootc + osbuild = container-native OS delivery with traditional image formats where needed.

---

## Schema Externalization & Stage Modularity

### Externalizing Schemas (2024)

[PR #1663: "stages: convert schemas to external"](https://github.com/osbuild/osbuild/pull/1663) (March 2024)

**The shift**: Move schemas from embedded Python code to external JSON Schema files.

**Benefits**:
- Schemas usable by other tools (documentation generators, validators)
- Clearer separation between stage logic and validation
- Easier to review schema changes

[PR #1618: "osbuild: first step towards stage separation - allow meta.json for stages"](https://github.com/osbuild/osbuild/pull/1618) (February 2024)

**Vision**: Stages as independent, metadata-driven modules.

[PR #2191: "Add support for .meta.yaml"](https://github.com/osbuild/osbuild/pull/2191) (September 2025)

**Developer experience**: YAML is more human-friendly than JSON for metadata.

---

## Cloud-Native & Immutable Infrastructure

### Fedora CoreOS Evolution

Extensive work on CoreOS support:
- [PR #1589](https://github.com/osbuild/osbuild/pull/1589): "Add coreos.platforms stage" (February 2024)
- [PR #2002](https://github.com/osbuild/osbuild/pull/2002): "stages/coreos.live-artifacts: add erofs support" (February 2025)

### Systemd-Repart Integration

[PR #2189: "stages/systemd-repart: introduce systemd-repart"](https://github.com/osbuild/osbuild/pull/2189) (September 2025)

**systemd-repart**: Declarative partition management, increasingly used in modern systems.

**Why osbuild needs it**: As systemd-repart adoption grows, osbuild must support creating images that use it.

### Container-Storage Source

[PR #1550: "sources,util: add containers-storage source"](https://github.com/osbuild/osbuild/pull/1550) (January 2024)

**Use case**: Reference container images already in the local containers-storage, avoiding redundant downloads.

---

## Documentation & Developer Experience

### Manifest Guide (2025)

[PR #2175: "docs: introduce manifest guide"](https://github.com/osbuild/osbuild/pull/2175) (August 2025)

After seven years, a comprehensive guide to writing manifests:
- Concepts explained
- Common patterns
- Best practices
- Examples

**Why it took seven years**: The manifest format evolved significantly. Documenting too early would have locked in immature patterns.

### Development Tooling

[PR #2140: "New script: update test manifests"](https://github.com/osbuild/osbuild/pull/2140) (July 2025)

**Maintainability**: Scripts to keep test manifests up-to-date with evolving schemas.

[PR #2154: "readme/monitor: add development info / fix monitor and add duration"](https://github.com/osbuild/osbuild/pull/2154) (July 2025)

**Developer onboarding**: Better development documentation and monitoring improvements.

---

## Reliability & Testing

### Manifest Tests Infrastructure

[PR #1983: "Manifest tests: replace `manifest-db` with `images` CI cache"](https://github.com/osbuild/osbuild/pull/1983) (January 2025)

**The problem**: Manifest-db was becoming unwieldy.

**The solution**: Migrate to images CI cache for more reliable, faster manifest testing.

### Test in Fedora RPM Build

[PR #2116: "Run tests in Fedora RPM build"](https://github.com/osbuild/osbuild/pull/2116) (June 2025)

**Quality gate**: If it doesn't pass tests, it doesn't ship.

---

## New Capabilities Snapshot

**Security & Compliance**:
- `org.osbuild.hmac` - HMAC generation for integrity verification
- `org.osbuild.fips-mode-setup` - (from 2023, refined in 2024-25)

**Systemd Integration**:
- `org.osbuild.systemd.unit.create` - Create systemd units programmatically
- `org.osbuild.systemd-sysuser` - systemd-sysusers integration
- `org.osbuild.systemd-repart` - Partition management

**Filesystem**:
- `org.osbuild.ln` - Symlink creation
- `org.osbuild.chattr` - File attribute manipulation

**Bootloader**:
- `org.osbuild.kernel-cmdline.bls-append` - Kernel command-line management

**Packaging**:
- `org.osbuild.treeinfo` - Create .treeinfo files for installer media

**Cloud/Virtualization**:
- `org.osbuild.ovf` - OVF metadata (VirtualBox, VMware)

---

## Modern Features Period: Cloud-Native and Next-Gen Isolation

By the end of 2025, osbuild had embraced the future:

**Isolation Evolution**:
- ✅ Container-based (bubblewrap) - 2020
- ✅ VM-based (QEMU micro-VMs) - 2025
- ✅ Flexible: choose isolation per-pipeline

**Package Management**:
- ✅ DNF4 support (mature)
- ✅ DNF5 support (ready for the transition)
- ✅ Versioned Solver API (future-proof)

**Container-Native**:
- ✅ Bootc integration
- ✅ OCI/container embedding
- ✅ Unprivileged container builds
- ✅ Containers-storage source

**Developer Experience**:
- ✅ Manifest guide documentation
- ✅ External schemas
- ✅ Stage modularity (meta.json/meta.yaml)
- ✅ Improved testing infrastructure

**Modularity**:
- ✅ Versioned APIs
- ✅ External schemas
- ✅ Independent stage metadata
- ✅ Plugin-ready architecture

**The Numbers**:
- **Commits**: 1,304
- **Stage library**: 150+ stages
- **Contributors**: 30+ active
- **Production**: Powering RHEL Image Builder, Fedora IoT, and more

## The State of osbuild in Late 2025

**Seven years** from that first 156-line commit, osbuild had become:
- The image builder for RHEL, Fedora, and CentOS Stream
- A flexible, modular system supporting containers, VMs, clouds, and edge
- A community project with principled architecture and extensive documentation
- A foundation for the next generation of Linux OS delivery

**Design principles validated**:
1. Composability beats monoliths
2. Explicit beats implicit
3. Hermetic execution enables reproducibility
4. Isolation can evolve (containers → VMs)
5. APIs must be versioned from day one

---

*Next Period: [Current Era (2026)](current.md) - Continuing evolution*
