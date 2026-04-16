# Current Timeline

**Period**: 2026-01-01 to 2030-12-31

**Description**: Current development


**Total Commits**: 137


## 2026-01 (45 commits)

- **2026-01-01**: CI: Update osbuild-ci container images _by @schutzbot_

- **2026-01-01**: schutzfile: Update snapshots to 20260101 _by @schutzbot_

- **2026-01-06**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2026-01-08**: Update specfile and makefile to build osbuild-initrd subpackage _by @Alexander Larsson_

- **2026-01-08**: stages/rpm: add support for setting the rpmkeys binary [#2301] _by @Sanne Raymaekers_

- **2026-01-08**: CI: Work around unit files needing a built initrd _by @Alexander Larsson_

- **2026-01-08**: stages: add force option to org.osbuild.groups _by @Achilleas Koutsou_

- **2026-01-08**: test: add a group stage with force to test manifest _by @Achilleas Koutsou_

- **2026-01-09**: test: Make test/testvm.py use the in-tree osbuild module _by @Alexander Larsson_

- **2026-01-09**: vm support: Remove the need for special setup of the build pipeline _by @Alexander Larsson_

- **2026-01-09**: qemu: Silence virtiofsd logging _by @Alexander Larsson_

- **2026-01-12**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2026-01-12**: schutzfile: Update snapshots to 20260112 _by @schutzbot_

- **2026-01-13**: container: Minor cleanup in how we mount containers _by @Alexander Larsson_

- **2026-01-13**: vm support: Mount host container storage in vm _by @Alexander Larsson_

- **2026-01-14**: Post release version bump _by @schutzbot_

- **2026-01-14**: stages: fix org.osbuild.ostree.grub2 permissions _by @Lukas Zapletal_

- **2026-01-14**: ci: add permissions check GHA _by @Lukas Zapletal_

- **2026-01-15**: CI: Update osbuild-ci container images _by @schutzbot_

- **2026-01-15**: Makefile: new target: rpm-nocheck _by @Achilleas Koutsou_

- **2026-01-15**: test: new test manifest with PQC keys on RHEL 9.7 _by @Achilleas Koutsou_

- **2026-01-15**: gitlab: build the new manifest in CI _by @Achilleas Koutsou_

- **2026-01-16**: packit: Add RHEL10 x86 and ARM COPR builds _by @Simon Steinbeiss_

- **2026-01-16**: packit: Add RHEL10 x86 and ARM COPR builds _by @Simon Steinbeiss_

- **2026-01-18**: schutzfile: Update snapshots to 20260118 _by @schutzbot_

- **2026-01-19**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2026-01-19**: test: add a wait to mitigate race condition _by @Lukas Zapletal_

- **2026-01-19**: test: increase sendmsg test size _by @Lukas Zapletal_

- **2026-01-19**: test: add one-block tolerance to fscache test _by @Lukas Zapletal_

- **2026-01-19**: qemu: Make sure we're not leaking any qemu processes _by @Alexander Larsson_

- **2026-01-20**: grub2.iso: troubleshooting menu configurable _by @Simon de Vlieger_

- **2026-01-20**: test_objectstore: add time.sleep(0.1) to solve flaky tests _by @Lukas Zapletal_

- **2026-01-20**: grub2.iso: test menu entry configurable _by @Simon de Vlieger_

- **2026-01-20**: osbuild/solver/api: move SolverAPIVersion import to module level _by @Tomáš Hozza_

- **2026-01-21**: grub2.iso: install entry configurable _by @Simon de Vlieger_

- **2026-01-21**: grub2.iso: custom entries _by @Simon de Vlieger_

- **2026-01-21**: Post release version bump _by @schutzbot_

- **2026-01-22**: schutzbot/mockbuild: disable gpg check on rhel 10 _by @Achilleas Koutsou_

- **2026-01-22**: bootc.install.config: add ostree.bls-append-except-default option [#1909] ⭐ _by @Joel Capitao_

- **2026-01-23**: monitor: Report if the runner is running in a vm _by @Alexander Larsson_

- **2026-01-23**: grub2.iso: require values for custom entries _by @Simon de Vlieger_

- **2026-01-26**: mockbuild: fix PQC builds on RHEL 10 _by @Ondřej Budai_

- **2026-01-26**: containers: Support container stores on virtiofs _by @Alexander Larsson_

- **2026-01-27**: Add workaround to make osbuild.utils.host importable if toml is missing _by @Alexander Larsson_

- **2026-01-27**: Post release version bump _by @schutzbot_


## 2026-02 (36 commits)

- **2026-02-01**: CI: Update osbuild-ci container images _by @schutzbot_

- **2026-02-01**: schutzfile: Update snapshots to 20260201 _by @schutzbot_

- **2026-02-02**: solver: Add repository fields for enabled, priority, skip_if_unavailable _by @Mark Kemel_

- **2026-02-02**: osbuild-mpp: Refactor to use osbuild.solver module _by @Mark Kemel_

- **2026-02-03**: test: Regenerate test data with deterministic package ordering _by @Mark Kemel_

- **2026-02-04**: solver: Make releasever optional in SolverConfig _by @Mark Kemel_

- **2026-02-06**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2026-02-06**: SPEC: initrd sub-package fixups and exclude i686 arch on el _by @Tomáš Hozza_

- **2026-02-06**: Post release version bump _by @schutzbot_

- **2026-02-08**: schutzfile: Update snapshots to 20260208 _by @schutzbot_

- **2026-02-09**: SPEC: disable tests that tend to fail during rpmbuild in Koji _by @Tomáš Hozza_

- **2026-02-09**: Revert "test_objectstore: add time.sleep(0.1) to solve flaky tests" _by @Lukas Zapletal_

- **2026-02-09**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2026-02-09**: stages/module-config: postfix with `.module` _by @Simon de Vlieger_

- **2026-02-09**: grub2.iso.legacy: Add powerpc-ieee1275 platform support _by @Brian C. Lane_

- **2026-02-10**: stages/bootc.install-to-fs: add bootupd-skip-boot-uuid option _by @jbtrystram_

- **2026-02-10**: xorrisofs: Add PPC64LE support to xorrisofs _by @Brian C. Lane_

- **2026-02-11**: Post release version bump _by @schutzbot_

- **2026-02-11**: Makefile: use SPEC source URL to download osbuild-initrd tarball _by @Tomáš Hozza_

- **2026-02-11**: SPEC: exclude %{pkgdir}/initrd from the main package _by @Tomáš Hozza_

- **2026-02-11**: Makefile: add 'rpm-mock*' targets to build RPMs with mock _by @Tomáš Hozza_

- **2026-02-17**: CI: run tests on 9.7+10.1 GA and 9.8+10.2 nightly (HMS-9794) _by @Tomáš Hozza_

- **2026-02-17**: qemu: Don't always pass -cpu host _by @Alexander Larsson_

- **2026-02-18**: qemu: Handle container storage.conf not listing graphroot _by @Alexander Larsson_

- **2026-02-18**: spec: drop typer-slim dependency and use only python3-typer _by @Achilleas Koutsou_

- **2026-02-18**: stages/erofs: quiet stdout _by @Simon de Vlieger_

- **2026-02-19**: qemu: Default to 3GB vm instead of 4GB _by @Alexander Larsson_

- **2026-02-22**: schutzfile: Update snapshots to 20260222 _by @schutzbot_

- **2026-02-24**: sources: support copying sources from one store to another _by @Sanne Raymaekers_

- **2026-02-24**: pipeline: export the sources defined in a manifest _by @Sanne Raymaekers_

- **2026-02-24**: tools/osbuild-store: interact with osbuild stores _by @Sanne Raymaekers_

- **2026-02-24**: osbuild.spec: add osbuild-store to libexec directory _by @Sanne Raymaekers_

- **2026-02-24**: schutzbot: update terraform configs _by @Achilleas Koutsou_

- **2026-02-26**: spec: require proper selinux policy version _by @Lukas Zapletal_

- **2026-02-26**: runners: always enable SHA1 support for rhel82 runner _by @Sanne Raymaekers_

- **2026-02-26**: schutzbot: update libsemanage before installing osbuild _by @Achilleas Koutsou_


## 2026-03 (48 commits)

- **2026-03-01**: CI: Update osbuild-ci container images _by @schutzbot_

- **2026-03-01**: schutzfile: Update snapshots to 20260301 _by @schutzbot_

- **2026-03-02**: runners: always enable SHA1 support for centos-9 runner _by @Sanne Raymaekers_

- **2026-03-02**: stage/xorrisofs: introduce test _by @Simon de Vlieger_

- **2026-03-02**: stage/xorrisofs: support excluding files _by @Simon de Vlieger_

- **2026-03-03**: sources: add source specific implementations where needed _by @Sanne Raymaekers_

- **2026-03-03**: runners: revert "SHA1 support" for rhel82 and centos-9 runners _by @Sanne Raymaekers_

- **2026-03-04**: grub2.iso.legacy: Add the ability to set the grub path _by @Brian C. Lane_

- **2026-03-04**: test: set explicit arch for depsolve test _by @Simon de Vlieger_

- **2026-03-04**: Post release version bump _by @schutzbot_

- **2026-03-05**: Revert "schutzbot: update libsemanage before installing osbuild" _by @Sanne Raymaekers_

- **2026-03-05**: test/solver: add test for repo_ids restricting dependency resolution _by @Tomáš Hozza_

- **2026-03-05**: solver/dnf: restrict dependency resolution to repos in repo_ids _by @Tomáš Hozza_

- **2026-03-05**: test/solver: fix libdnf/libdnf5 symbol collision in parametrized tests _by @Tomáš Hozza_

- **2026-03-05**: solver/dnf5: treat excluded packages as marking errors _by @Tomáš Hozza_

- **2026-03-05**: solver/dnf5: restrict dependency resolution to repos in repo_ids _by @Tomáš Hozza_

- **2026-03-05**: solver: add cost field to Repository model _by @Mark Kemel_

- **2026-03-06**: test/solver: add tests for per-transaction exclude_specs _by @Tomáš Hozza_

- **2026-03-06**: solver/dnf5: implement per-transaction exclude_specs _by @Tomáš Hozza_

- **2026-03-06**: test/solver: add indirect solver fixture to reduce boilerplate _by @Tomáš Hozza_

- **2026-03-08**: schutzfile: Update snapshots to 20260308 _by @schutzbot_

- **2026-03-08**: stages: add org.osbuild.bfb for NVIDIA BlueField DPUs _by @Sagi Zigmon_

- **2026-03-09**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2026-03-09**: test/mod/test_solver_depsolve.py: fix comment _by @Tomáš Hozza_

- **2026-03-09**: stages/aleph: make path parametrizable _by @jbtrystram_

- **2026-03-09**: docs: shift manifest guide headings one level down _by @Achilleas Koutsou_

- **2026-03-10**: stages/rpm: add nodeps option for `rpm install --nodeps` _by @Dusty Mabe_

- **2026-03-10**: stages: Add mks390image stage _by @Brian C. Lane_

- **2026-03-10**: stages: Add createaddrsize for s390x iso booting _by @Brian C. Lane_

- **2026-03-11**: Post release version bump _by @schutzbot_

- **2026-03-11**: cli: Print checkpoint cache status _by @Lars Karlitski_

- **2026-03-12**: SPEC: default to using DNF5 depsolver on Fedora 45+ (current Rawhide) _by @Tomáš Hozza_

- **2026-03-12**: xorrisofs: Add option to disable boot-info arguments _by @Brian C. Lane_

- **2026-03-13**: chore: clean up team ssh keys _by @Lukas Zapletal_

- **2026-03-15**: CI: Update osbuild-ci container images _by @schutzbot_

- **2026-03-15**: schutzfile: Update snapshots to 20260315 _by @schutzbot_

- **2026-03-16**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2026-03-18**: buildroot: Use bwrap's --drop-cap ALL _by @Lars Karlitski_

- **2026-03-22**: schutzfile: Update snapshots to 20260322 _by @schutzbot_

- **2026-03-24**: stage: flatpak.build-import-bundle.oci _by @Simon de Vlieger_

- **2026-03-25**: test/data: include flatpak in build root _by @Simon de Vlieger_

- **2026-03-25**: test/data: update to fedora 43 _by @Simon de Vlieger_

- **2026-03-25**: test/data: flatpak.build-import-bundle.oci stage _by @Simon de Vlieger_

- **2026-03-26**: stage/systemd.unit: workaround for equals _by @Simon de Vlieger_

- **2026-03-26**: Post release version bump _by @schutzbot_

- **2026-03-29**: schutzfile: Update snapshots to 20260329 _by @schutzbot_

- **2026-03-30**: Support uri escaped urls _by @Justin Sherrill_

- **2026-03-31**: Packit: disable s390x builds in COPR _by @Tomáš Hozza_


## 2026-04 (8 commits)

- **2026-04-01**: CI: Update osbuild-ci container images _by @schutzbot_

- **2026-04-01**: osbuild.spec: add osbuild-in-vm _by @Anna Vítová_

- **2026-04-10**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2026-04-10**: CI: run tests on 9.9 and 10.3 nightly _by @Justin Sherrill_

- **2026-04-10**: CI: update runners for 9.9 and 10.3 nightlies _by @Justin Sherrill_

- **2026-04-10**: CI: update Schutzfile for 9.9 and 10.3 nightlies _by @Justin Sherrill_

- **2026-04-12**: schutzfile: Update snapshots to 20260412 _by @schutzbot_

- **2026-04-13**: Schutzfile: Update images dependency ref to latest _by @schutzbot_
