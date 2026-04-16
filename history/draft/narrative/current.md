# Current Era (2026)

**Key Theme**: Refinement, multi-architecture, and rootless future

**Major Developments** (Jan-Apr 2026):
- Bootc-image-builder with VM isolation support
- Multi-architecture ISO support (ppc64le, s390x)
- RHUI support for cloud-native builds
- Rootless osbuild preparation
- Flatpak integration
- Security hardening (bwrap --drop-cap ALL)

**Key Contributors**: @achilleas-k, @thozza, @mvo5, @ondrejbudai, @bcl

---

## Continuing Evolution

As of April 2026, osbuild development continues at a steady pace. The foundation is solid; the work now focuses on expanding platform support, refining features, and preparing for the rootless future.

### VM Isolation Matures

[PR #2328: "Support running bootc-image-builder with --in-vm"](https://github.com/osbuild/osbuild/pull/2328) (January 2026)

**Integration**: The VM isolation feature introduced in late 2025 is now being adopted by downstream tools like bootc-image-builder.

**Significance**: VM isolation is moving from experimental to production-ready.

### Multi-Architecture Expansion

**ppc64le Support**:
- [PR #2377](https://github.com/osbuild/osbuild/pull/2377): "Stage changes to support building ppc64le isos" (March 2026)

**s390x Support**:
- [PR #2390](https://github.com/osbuild/osbuild/pull/2390): "Add stages used for building s390x isos" (March 2026)

**Philosophy**: osbuild doesn't just support x86_64. If it's a platform people use, osbuild should build images for it.

### Cloud-Native Builds

[PR #2355: "Add native RHUI support for building images on cloud instances"](https://github.com/osbuild/osbuild/pull/2355) (February 2026)

**RHUI (Red Hat Update Infrastructure)**: Cloud instances use RHUI for entitled content, not traditional RHSM.

**What it enables**: Build RHEL images directly on cloud instances without complex RHSM workarounds.

**Use case**: CI/CD pipelines running on AWS/Azure/GCP can now build RHEL images natively.

### Preparing for Rootless

[PR #2396: "Preparatory cleanups for rootless osbuild"](https://github.com/osbuild/osbuild/pull/2396) (March 2026)

**The vision**: Eventually, osbuild should run entirely without root privileges.

**Why it's hard**:
- Loopback mounts traditionally require root
- SELinux labeling needs privileged xattrs
- Some stages assume root access

**Progress**: Incremental cleanups, removing assumptions about running as root.

[PR #2395: "buildroot: Use bwrap's --drop-cap ALL"](https://github.com/osbuild/osbuild/pull/2395) (March 2026)

**Security hardening**: Even when running as root, drop all capabilities inside the build environment unless explicitly needed.

**Defense in depth**: If a stage has a vulnerability, limit what an attacker can do.

### Flatpak Integration

[PR #2400: "stage: flatpak.build-import-bundle.oci"](https://github.com/osbuild/osbuild/pull/2400) (March 2026)

**Flatpak + OCI**: Build Flatpak bundles from OCI containers.

**Why it matters**: Flatpak is the dominant application delivery format for Linux desktops. Supporting Flatpak bundle creation broadens osbuild's applicability.

### Packaging & Deployment

[PR #2409: "osbuild.spec: add osbuild-in-vm"](https://github.com/osbuild/osbuild/pull/2409) (April 2026)

**Splitting the package**: VM support is now packaged separately as `osbuild-in-vm`.

**Rationale**: Not all deployments need VM support (requires QEMU, virtiofsd). Making it optional reduces dependencies for minimal installs.

### Continuous Improvement

**Solver refinements**:
- [PR #2379](https://github.com/osbuild/osbuild/pull/2379): "Solver: fix repo_ids to restrict all dependency resolution" (March 2026)

**ISO building**:
- [PR #2352](https://github.com/osbuild/osbuild/pull/2352): "stage/xorrisofs: accept efi-image input" (February 2026)
- [PR #2372](https://github.com/osbuild/osbuild/pull/2372): "stage/xorrisofs: support excluding files" (March 2026)

**Developer experience**:
- [PR #2388](https://github.com/osbuild/osbuild/pull/2388): "cli: Print checkpoint cache status" (March 2026)

---

## Current Era: The Work Continues

Seven years in, osbuild is mature but not stagnant. Development continues on multiple fronts:

**Platform Support**:
- ✅ x86_64 (always supported)
- ✅ aarch64 (mature)
- ✅ ppc64le (growing)
- ✅ s390x (expanding)

**Isolation Options**:
- ✅ Bubblewrap (default, fast)
- ✅ VM (stronger isolation, optional)
- 🚧 Rootless (in progress)

**Use Cases**:
- ✅ Traditional disk images (qcow2, raw, vmdk)
- ✅ Container images (OCI)
- ✅ Bootable containers (bootc)
- ✅ Installation media (ISOs)
- ✅ OSTree commits
- ✅ Flatpak bundles

**Integration**:
- ✅ RHEL Image Builder
- ✅ Fedora IoT
- ✅ bootc-image-builder
- ✅ Cloud CI/CD (RHUI support)

## Looking Ahead

The roadmap is clear:
1. **Rootless osbuild** - Enable running entirely without root
2. **VM isolation adoption** - Make VM-based builds the default where practical
3. **Cloud-native workflows** - Better integration with Kubernetes, Podman, cloud platforms
4. **Stage ecosystem** - Easier third-party stage development

But the principles remain constant:
- Declarative manifests
- Hermetic stages
- Composability
- Reproducibility

**Seven years** from a 156-line prototype to a production-grade image builder powering enterprise Linux distributions. The foundation is solid. The architecture is sound. The community is engaged.

osbuild's story continues.

---

*For the complete history: [PROJECT_HISTORY.md](../PROJECT_HISTORY.md)*
