# Modern Features Timeline

**Period**: 2024-01-01 to 2025-12-31

**Description**: VM support, DNF5, and advanced isolation


**Total Commits**: 1215


## 2024-01 (69 commits)

- **2024-01-01**: schutzfile: Update snapshots to 20240101 _by @schutzbot_

- **2024-01-02**: tox.ini: run lint on test/ dir too _by @Michael Vogt_

- **2024-01-02**: test: fix all pylint issues _by @Michael Vogt_

- **2024-01-02**: test: fix isort issues _by @Michael Vogt_

- **2024-01-02**: test: fix autopep8 issues _by @Michael Vogt_

- **2024-01-02**: runners: add debian runner (based on ubuntu1804) _by @Michael Vogt_

- **2024-01-02**: test: deal with missing sfdisk correctly _by @Michael Vogt_

- **2024-01-03**: Post release version bump _by @schutzbot_

- **2024-01-03**: test: add selinux stage test _by @Michael Vogt_

- **2024-01-04**: stages(selinux): use osbuild.util.selinux.setfiles() _by @Michael Vogt_

- **2024-01-04**: stages,test: update tests for new selinux.setfiles() calling _by @Michael Vogt_

- **2024-01-05**: tools/osbuild-mpp: run _process_format() for mpp-embed dict _by @Dusty Mabe_

- **2024-01-05**: stages(grub2): allow pulling efi binaries from alternative efi roots _by @Michael Vogt_

- **2024-01-05**: osbuild-depsolve-dnf5: Add libdnf5 based depsolving for Fedora 40 _by @Brian C. Lane_

- **2024-01-08**: stages(container-deploy): ensure `/var/tmp` is available _by @Michael Vogt_

- **2024-01-09**: add --break for requesting a debug shell _by @Dusty Mabe_

- **2024-01-09**: stages(bootupd): add schema test _by @Michael Vogt_

- **2024-01-09**: stages(bootupd): add tests for existing behavior _by @Michael Vogt_

- **2024-01-09**: stages(bootupd): refactor test to separately test behaviors _by @Michael Vogt_

- **2024-01-09**: stages/bootupd: support installing to a partition of a device _by @Dusty Mabe_

- **2024-01-10**: mounts/ostree.deployment: rework unmounting _by @Dusty Mabe_

- **2024-01-10**: mounts/ostree.deployment: rename var root -> deploy_root _by @Dusty Mabe_

- **2024-01-10**: mounts/ostree.deployment: use target instead of tree _by @Dusty Mabe_

- **2024-01-10**: stages/org.osbuild.mkfs.ext4: add ext4 options _by @Luke Yang_

- **2024-01-10**: mounts/ostree.deployment: support deployments on mount _by @Dusty Mabe_

- **2024-01-10**: stages/org.osbuild.ostree.config: support bls-append-except-default _by @Luke Yang_

- **2024-01-10**: manifests: remove partition UUIDs from fcos container manifest _by @Dusty Mabe_

- **2024-01-10**: manifests: set sysroot.readonly config to true in fcos manifest _by @Dusty Mabe_

- **2024-01-10**: manifests: move boot/root fs uuid/label to var in fcos manifest _by @Dusty Mabe_

- **2024-01-11**: manifests: move osname to a var in fcos manifest _by @Dusty Mabe_

- **2024-01-15**: osbuild-mpp: fix float correction _by @Dusty Mabe_

- **2024-01-16**: Switch rpmbuild to RHEL 8.9/9.3 GA _by @Tom Koscielniak_

- **2024-01-16**: test: fix new mount tests under rhel8 _by @Michael Vogt_

- **2024-01-16**: test: update test_mount.py for lsblk --json differences _by @Michael Vogt_

- **2024-01-16**: Post release version bump _by @schutzbot_

- **2024-01-17**: test: export schemas in testing_libdir_fixture _by @Michael Vogt_

- **2024-01-17**: test: check that `mkfs.fat` has the `-g` option in `test_fat` _by @Michael Vogt_

- **2024-01-17**: test: fix `test_libc_futimes_works` _by @Michael Vogt_

- **2024-01-17**: test: fix test_schema_validation_containers_storage_conf _by @Michael Vogt_

- **2024-01-17**: test: add new testutil.assert_jsonschema_error_contains() helper _by @Michael Vogt_

- **2024-01-17**: schutzbot: add dustymabe SSH key to team_ssh_keys _by @Dusty Mabe_

- **2024-01-19**: stages: add new `org.osbuild.bootc.install-to-filesystem` _by @Ondřej Budai_

- **2024-01-19**: stages: add test for bootc.install-to-filesystem _by @Michael Vogt_

- **2024-01-19**: osbuild-mpp: add bootc.install-to-filesystem to process_containers _by @Michael Vogt_

- **2024-01-19**: stages/ostree.aleph: don't manipulate image name from origin _by @Dusty Mabe_

- **2024-01-19**: manifests: support container_imgref var in FCOS manifest _by @Dusty Mabe_

- **2024-01-22**: Create stages/org.osbuild.chattr stage _by @Luke Yang_

- **2024-01-23**: sources: move parallelisation into source _by @Simon de Vlieger_

- **2024-01-23**: sources(inline): remove threading _by @Simon de Vlieger_

- **2024-01-23**: sources: rename `download` -> `fetch_all` _by @Simon de Vlieger_

- **2024-01-23**: test,monitor: fix pep8/pylint issues _by @Michael Vogt_

- **2024-01-24**: stages(container-deploy): add new `exclude` option _by @Michael Vogt_

- **2024-01-24**: osbuild: resolve TODOs _by @Michael Vogt_

- **2024-01-25**: ostree: add convenience function for using default OSTree deployment _by @Dusty Mabe_

- **2024-01-26**: support user-defined partition numbers for GPT disks _by @Nikita Dubrovskii_

- **2024-01-26**: stages/cloud-init: fix dumping of datasource_list key _by @Tomáš Hozza_

- **2024-01-26**: stages/cloud-init: test datasource_list dump format _by @Tomáš Hozza_

- **2024-01-29**: test: add manifests for bootc.install-to-filesystem _by @Michael Vogt_

- **2024-01-29**: stages: add new org.osbuild.bootupd.gen-metadata stage _by @Achilleas Koutsou_

- **2024-01-30**: stages(zipl.inst): support appending kernel options _by @Nikita Dubrovskii_

- **2024-01-30**: CI: update terraform SHA _by @Jakub Rusz_

- **2024-01-30**: stages/test: introduce 'stage_schema' fixture _by @Tomáš Hozza_

- **2024-01-30**: stages/test: introduce 'stage_module' fixture _by @Tomáš Hozza_

- **2024-01-30**: stages(tar): add paths option _by @Sanne Raymaekers_

- **2024-01-30**: stages(kickstart): Add missing rootpw, initlabel, nohome _by @Djebran Lezzoum_

- **2024-01-30**: test: drop `-k` from `-k stages/test` test matrix _by @Michael Vogt_

- **2024-01-30**: stages(sgdisk): support label option _by @Dusty Mabe_

- **2024-01-31**: Post release version bump _by @schutzbot_

- **2024-01-31**: Post release version bump _by @schutzbot_


## 2024-02 (90 commits)

- **2024-02-02**: stages(copy): allow copying from a mount or the tree _by @Dusty Mabe_

- **2024-02-02**: sources: new source: containers-storage _by @Achilleas Koutsou_

- **2024-02-03**: README: Add OSBuild's principles _by @Simon Steinbeiss_

- **2024-02-03**: README: Add OSBuild's principles _by @Simon Steinbeiss_

- **2024-02-03**: README: Drop alternative hyperlink markdown _by @Simon Steinbeiss_

- **2024-02-03**: README: Drop alternative hyperlink markdown _by @Simon Steinbeiss_

- **2024-02-05**: stages(tar): add unit test _by @Sanne Raymaekers_

- **2024-02-05**: test: add simple zipl_inst tests _by @Michael Vogt_

- **2024-02-06**: stages(ostree.config): support setting sysroot.bootprefix _by @Dusty Mabe_

- **2024-02-06**: curl: add gen_curl_download_config() and use in download _by @Michael Vogt_

- **2024-02-06**: test: add sources_module fixture for sources unit tests _by @Michael Vogt_

- **2024-02-06**: util/mnt: add explicit rw option _by @Gianluca Zuccarelli_

- **2024-02-06**: container-deploy: Output stderr on failure _by @Colin Walters_

- **2024-02-06**: util/containers: mount storage _by @Gianluca Zuccarelli_

- **2024-02-06**: inputs: new input type org.osbuild.containers-storage _by @Gianluca Zuccarelli_

- **2024-02-06**: test: add bootupd.gen-metadata stage test _by @Achilleas Koutsou_

- **2024-02-06**: sources: transform() is only used in the curl sources, remove from ABC _by @Michael Vogt_

- **2024-02-06**: stages/org.osbuild.qemu: make qcow2 compression optional _by @Luke Yang_

- **2024-02-07**: osbuild-depsolve-dnf: port module_hotfixes support over _by @Diaa Sami_

- **2024-02-07**: osbuild-depsolve-dnf: port weak dependencies _by @Diaa Sami_

- **2024-02-07**: Add coreos.platforms stage _by @Renata Ravanelli_

- **2024-02-08**: testutil: add new mock_command context manager _by @Michael Vogt_

- **2024-02-08**: stages(container-deploy): podman mount failure test/tweaks _by @Michael Vogt_

- **2024-02-08**: stage/systemd-unit:stage to create systemd unit file Add systemd unit files in osbuild stage _by @Sayan Paul_

- **2024-02-08**: Post release version bump _by @schutzbot_

- **2024-02-08**: CI: Add testing based on Centos containers _by @Paweł Poławski_

- **2024-02-09**: util/containers: read host config _by @Gianluca Zuccarelli_

- **2024-02-10**: mount/ostree.deployment: Fix ostree deployment call _by @Dusty Mabe_

- **2024-02-10**: manifests: convert a few more ostree deployments _by @Dusty Mabe_

- **2024-02-10**: osbuild-depsolve-dnf5: Add module_hotfixes support _by @Brian C. Lane_

- **2024-02-12**: Revert "osbuild-depsolve-dnf: port weak dependencies" _by @Brian C. Lane_

- **2024-02-13**: stage,test: extract make_container() test helper _by @Michael Vogt_

- **2024-02-13**: test: add minimal test for ContainersStorageSource.from_args() _by @Michael Vogt_

- **2024-02-13**: util: fall back to /usr/share for storage.conf if no /etc config _by @Achilleas Koutsou_

- **2024-02-13**: util: remove storage_conf arg from get_host_storage() _by @Achilleas Koutsou_

- **2024-02-13**: testutil: make_container context manager _by @Achilleas Koutsou_

- **2024-02-14**: inputs: add new "inputs_module" fixture _by @Michael Vogt_

- **2024-02-14**: Post release version bump _by @schutzbot_

- **2024-02-14**: inputs: add integration test for `inputs/org.osbuild.containers-storage` _by @Michael Vogt_

- **2024-02-14**: stages/dracut: Add functionality to build initoverlayfs with dracut _by @Eric Curtin_

- **2024-02-14**: stages(org.osbuild.systemd.unit.create): add small unit test _by @Michael Vogt_

- **2024-02-14**: test: add test manifest for containers-storage _by @Achilleas Koutsou_

- **2024-02-14**: sources/containers-storage: call exists() when fetch()ing _by @Achilleas Koutsou_

- **2024-02-14**: util/containers: add the checksum to the image data _by @Achilleas Koutsou_

- **2024-02-14**: stages/oscap.remediation: Mount host's /proc and /dev earlier _by @Evgeny Kolesnikov_

- **2024-02-15**: stages/bootc.install-to-fs: fix root mount handling _by @Michael Vogt_

- **2024-02-15**: Schutzfile: Fedora-40 branched _by @Achilleas Koutsou_

- **2024-02-16**: test/stages: build manifest and check tree _by @Achilleas Koutsou_

- **2024-02-16**: test/stages: read expected data from manifest _by @Achilleas Koutsou_

- **2024-02-16**: github: change container storage driver inside test container _by @Achilleas Koutsou_

- **2024-02-16**: osbuild-depsolve-dnf5: Fix url substitutions _by @Brian C. Lane_

- **2024-02-16**: osbuild-depsolve-dnf5: module_hotfixes wasn't really set _by @Brian C. Lane_

- **2024-02-19**: stages(dracut): add small unittest for initoverlayfs _by @Michael Vogt_

- **2024-02-19**: util: Add bls module _by @Renata Ravanelli_

- **2024-02-19**: Stages/grub2: extend default config options _by @Tomáš Hozza_

- **2024-02-19**: Stages/grub2.legacy: extend default config options _by @Tomáš Hozza_

- **2024-02-20**: tox: add all non shell file in tools/ to lintables _by @Michael Vogt_

- **2024-02-20**: tools: make check-snapshots pylint clean _by @Michael Vogt_

- **2024-02-20**: check-snapshots: make exception for snapshot cache more targeted _by @Michael Vogt_

- **2024-02-20**: check-snapshots: add log info when a download fails _by @Michael Vogt_

- **2024-02-20**: tools: make gen-stage-test-diff pylint clean _by @Michael Vogt_

- **2024-02-20**: tools: make osbuild-mpp pylint clean _by @Michael Vogt_

- **2024-02-20**: tools: make osbuild-depsolve-dnf5 pylint clean _by @Michael Vogt_

- **2024-02-20**: Add unit test for org.osbuild.grub2.legacy _by @Tomáš Hozza_

- **2024-02-20**: Extend unit test for org.osbuild.grub2 stage _by @Tomáš Hozza_

- **2024-02-20**: Fix developer guide link in README.md _by @Adam Williamson_

- **2024-02-20**: stages/ostree-container-deploy: mkdir `/var/tmp` _by @Gianluca Zuccarelli_

- **2024-02-21**: Stages/grub2.legacy: make config options a subset of grub2 stage _by @Tomáš Hozza_

- **2024-02-21**: stages/org.osbuild.gzip: add compression level option _by @Luke Yang_

- **2024-02-21**: inputs: tweak `containers-storage` implementation [#1550] _by @Michael Vogt_

- **2024-02-21**: osbuild: add warning when lazy umount in containers_storage_source fails _by @Michael Vogt_

- **2024-02-21**: sources: tweak docstring for containers-storage _by @Michael Vogt_

- **2024-02-21**: sources: add test for non-existing id in containers-storage _by @Michael Vogt_

- **2024-02-21**: stages: add org.osbuild.zip _by @Luke Yang_

- **2024-02-22**: Post release version bump _by @schutzbot_

- **2024-02-22**: Sources/containers-storage: make the code Python 3.6 compliant _by @Tomáš Hozza_

- **2024-02-26**: util: tweak bls.options_append() support no/multiple options _by @Michael Vogt_

- **2024-02-26**: stages: add unit test for `coreos.platform` process_platforms_json _by @Michael Vogt_

- **2024-02-26**: stages: tweak `process_platforms_json` to be slightly shorter _by @Michael Vogt_

- **2024-02-26**: stages: add test for `coreos.platform` generate_console_settings_file _by @Michael Vogt_

- **2024-02-26**: sources: tweak ContainersStorageSources.exists to return False _by @Michael Vogt_

- **2024-02-26**: Post release version bump _by @schutzbot_

- **2024-02-26**: inputs: simplify/comment clean of test_containers_local_inputs_integration _by @Michael Vogt_

- **2024-02-26**: stages/org.osbuild.tar: add sparse option _by @Luke Yang_

- **2024-02-27**: util: Consolidate parse functions into util _by @Renata Ravanelli_

- **2024-02-27**: test: add/use new `testutil.make_fake_service_fd()` _by @Michael Vogt_

- **2024-02-28**: Post release version bump _by @schutzbot_

- **2024-02-28**: stages: add small unit test for the gzip stage _by @Michael Vogt_

- **2024-02-28**: stages,test: fix lint errors and add basic unit tests _by @Michael Vogt_

- **2024-02-28**: util: change "assert" to raising an exception with context in parse_location() _by @Michael Vogt_


## 2024-03 (122 commits)

- **2024-03-01**: schutzfile: Update snapshots to 20240301 _by @schutzbot_

- **2024-03-01**: stage/systemd-unit-create:paremeterize file location _by @Sayan Paul_

- **2024-03-04**: actions/test: Only test assemblers on Python3.6 _by @Simon Steinbeiss_

- **2024-03-04**: actions/test: Only test assemblers on Python3.6 _by @Simon Steinbeiss_

- **2024-03-04**: Migrate manifest tests to new RHEL GA version _by @Tom Koscielniak_

- **2024-03-04**: workflow, osbuild-mpp: run with cache and use GH cache _by @Michael Vogt_

- **2024-03-04**: osbuild-mpp: disable zchunks _by @Ondřej Budai_

- **2024-03-04**: workflow: drop python3.11 from matrix (HMS-3697) _by @Michael Vogt_

- **2024-03-04**: osbuild: tweak "origin=" values, thanks to Simon! _by @Michael Vogt_

- **2024-03-04**: osbuild: use `sort_keys=True` when calculating the Context.id _by @Michael Vogt_

- **2024-03-04**: monitor: make origin a setter _by @Michael Vogt_

- **2024-03-04**: actions/sonarqube: Drop SonarQube in favor of Snyk _by @Simon Steinbeiss_

- **2024-03-04**: actions/sonarqube: Drop SonarQube in favor of Snyk _by @Simon Steinbeiss_

- **2024-03-04**: Schutzbot: Remove RH-IT-Root-CA _by @Jakub Rusz_

- **2024-03-04**: gitlab: Run the ostree tests just on Fedora _by @Ondřej Budai_

- **2024-03-04**: gitlab: Stop running the ostree tests in the internal network _by @Ondřej Budai_

- **2024-03-04**: actions: Add a PR best practices check _by @Simon Steinbeiss_

- **2024-03-04**: actions: Add a PR best practices check _by @Simon Steinbeiss_

- **2024-03-04**: test/ostree: parallelize the test _by @Ondřej Budai_

- **2024-03-04**: gitlab: parallelize the manifest db tests even more _by @Ondřej Budai_

- **2024-03-04**: test: use OSBUILD_TEST_STORE in test_assemblers.py too _by @Michael Vogt_

- **2024-03-04**: workflow: run assembler tests in parallel _by @Michael Vogt_

- **2024-03-05**: tox: update ruff dependency _by @Simon de Vlieger_

- **2024-03-05**: ruff: configure _by @Simon de Vlieger_

- **2024-03-05**: schutzbot/update_github_status.sh: new verb: fail _by @Achilleas Koutsou_

- **2024-03-05**: gitlab: new pipeline 'fail' _by @Achilleas Koutsou_

- **2024-03-05**: gitlab: don't update GitHub status from individual jobs _by @Achilleas Koutsou_

- **2024-03-05**: lint: sort import(s) _by @Simon de Vlieger_

- **2024-03-05**: lint: explicit check _by @Simon de Vlieger_

- **2024-03-05**: tox: remove isort _by @Simon de Vlieger_

- **2024-03-05**: lint: add `lint-quick` target _by @Simon de Vlieger_

- **2024-03-05**: tests: Cancel in-progress tests on PR updates _by @Simon Steinbeiss_

- **2024-03-05**: tests: Cancel in-progress tests on PR updates _by @Simon Steinbeiss_

- **2024-03-05**: Revert "workflow: run assembler tests in parallel" _by @Michael Vogt_

- **2024-03-06**: tests/manifest: Don't retain image-info artifacts _by @Simon Steinbeiss_

- **2024-03-06**: tests/manifest: Don't retain image-info artifacts _by @Simon Steinbeiss_

- **2024-03-06**: test: fix test_assembler to support parallel runs and run in parallel _by @Michael Vogt_

- **2024-03-06**: osbuild: reuse loop_for_fd() in LoopServer _by @Michael Vogt_

- **2024-03-06**: utils/mnt: fix mount permissions [#1550] _by @Gianluca Zuccarelli_

- **2024-03-06**: sources/curl: add org.osbuild.mtls secrets support _by @Sanne Raymaekers_

- **2024-03-06**: Revert "osbuild: ensure loop.Loop() has the required device node" _by @Michael Vogt_

- **2024-03-06**: stages/org.osbuild.users: add expire date _by @Andre Marianiello_

- **2024-03-07**: test: add minimal test for expiredate for user stage _by @Michael Vogt_

- **2024-03-07**: test: add unit-{type,path} test coverage _by @Michael Vogt_

- **2024-03-07**: osbuild: ensure a usable /var/tmp is available inside the buildroot _by @Michael Vogt_

- **2024-03-08**: util/containers: remount containers store as `rw` _by @Gianluca Zuccarelli_

- **2024-03-08**: util/mnt: add a remount paramater _by @Gianluca Zuccarelli_

- **2024-03-08**: util/containers: update storage location _by @Gianluca Zuccarelli_

- **2024-03-08**: test: use `del os.environ[]` instead of `os.unsetenv` (thanks Simon) _by @Michael Vogt_

- **2024-03-09**: stages/kickstart: add `noswap` to `autopart` _by @Simon de Vlieger_

- **2024-03-11**: workflow: run all unit tests in parallel _by @Michael Vogt_

- **2024-03-11**: stage: user test that tests adduser is called the right way _by @Michael Vogt_

- **2024-03-11**: testutil: tweak `mock_command` to write a call_log _by @Michael Vogt_

- **2024-03-11**: Revert "util/containers: update storage location" _by @Gianluca Zuccarelli_

- **2024-03-11**: Revert "util/mnt: add a remount paramater" _by @Gianluca Zuccarelli_

- **2024-03-11**: Revert "util/containers: remount containers store as `rw`" _by @Gianluca Zuccarelli_

- **2024-03-11**: test: return container_id in `make_container` _by @Michael Vogt_

- **2024-03-12**: stages: add root ssh options to `bootc.install-to-filesystem` _by @Michael Vogt_

- **2024-03-12**: stages: add support for kernel-options to bootc-install-to-fs _by @Michael Vogt_

- **2024-03-12**: doc: document the new json-sequence monitor _by @Michael Vogt_

- **2024-03-13**: Post release version bump _by @schutzbot_

- **2024-03-13**: test: fix ruff lint error _by @Michael Vogt_

- **2024-03-13**: test: Add stage test trigger to makefile _by @Paweł Poławski_

- **2024-03-13**: tox.ini: update autopep8/pyocdestyle to support py3.12 _by @Michael Vogt_

- **2024-03-13**: schutzfile: Update snapshots to 20240313 _by @schutzbot_

- **2024-03-14**: meta: add tests for invalid python json/schema parsing _by @Michael Vogt_

- **2024-03-14**: stages: consistent docstrings _by @Simon de Vlieger_

- **2024-03-14**: stages: externalize schemas _by @Simon de Vlieger_

- **2024-03-14**: lint: fix up adjusted stages _by @Simon de Vlieger_

- **2024-03-14**: stage: schema allows for any of schema/schema_2 _by @Simon de Vlieger_

- **2024-03-14**: stage: schema allows for empty descriptions _by @Simon de Vlieger_

- **2024-03-14**: meta: ensure caps always a set _by @Simon de Vlieger_

- **2024-03-15**: stage/unit-create:new systemd unit config params _by @Sayan Paul_

- **2024-03-18**: curl: rename "transform" to "amend_secrets" _by @Michael Vogt_

- **2024-03-18**: test: add (trivial) test for ConditionPathIsDirectory _by @Michael Vogt_

- **2024-03-19**: osbuild: add support to exclude_paths to setfiles() _by @Michael Vogt_

- **2024-03-20**: github: add cache key to generate.yml flow _by @Michael Vogt_

- **2024-03-20**: stages: add stage for creating dm-verity partitions _by @Nikita Dubrovskii_

- **2024-03-20**: tools/osbuild-depsolve-dnf: return repositories in response _by @Achilleas Koutsou_

- **2024-03-20**: Tests: Add unit tests for org.osbuild.mkfs.fat stage _by @Paweł Poławski_

- **2024-03-20**: osbuild: ensure /var/tmp is a real directory _by @Michael Vogt_

- **2024-03-20**: tools/osbuild-depsolve-dnf: load repos from dir _by @Achilleas Koutsou_

- **2024-03-20**: tools/osbuild-depsolve-dnf: type annotation _by @Achilleas Koutsou_

- **2024-03-20**: osbuild: make the entire /etc/selinux avaialble for the buildroot _by @Michael Vogt_

- **2024-03-20**: test: add repository metadata for osbuild-depsolve-dnf _by @Achilleas Koutsou_

- **2024-03-20**: util: Rename function _by @Renata Ravanelli_

- **2024-03-20**: workflows: improve speed of test_stages and test_assemblers _by @Michael Vogt_

- **2024-03-21**: Tests: Add unit tests for org.osbuild.mkfs.xfs stage _by @Paweł Poławski_

- **2024-03-21**: stages(chattr): fix rebase artifact _by @Michael Vogt_

- **2024-03-21**: Update manifest-db dependency to remove failing tests _by @Tom Koscielniak_

- **2024-03-21**: tools/osbuild-depsolve-dnf5: type annotation _by @Achilleas Koutsou_

- **2024-03-21**: tools/osbuild-depsolve-dnf5: load repos from dir _by @Achilleas Koutsou_

- **2024-03-21**: tools/test: add test for osbuild-depsolve-dnf _by @Achilleas Koutsou_

- **2024-03-21**: Tests: Add unit tests for org.osbuild.mkfs.btrfs stage _by @Paweł Poławski_

- **2024-03-22**: stages: allow bootc.install-to-filesystem work without selinux _by @Michael Vogt_

- **2024-03-22**: stages/systemd.unit.create: Environment and EnvironmentFile _by @Achilleas Koutsou_

- **2024-03-22**: test/systemd.unit.create: fix b.mpp.yaml _by @Achilleas Koutsou_

- **2024-03-22**: test/systemd.unit.create: add empty file to a.json _by @Achilleas Koutsou_

- **2024-03-22**: test/systemd.unit.create: add new options to test _by @Achilleas Koutsou_

- **2024-03-22**: test/systemd_unit_create: add new options to unit test _by @Achilleas Koutsou_

- **2024-03-25**: inputs: add `inputs_service` fixture _by @Michael Vogt_

- **2024-03-25**: sources: add new `sources_service` fixture _by @Michael Vogt_

- **2024-03-25**: testutil: extract `find_one_subclass_in_module()` helper _by @Michael Vogt_

- **2024-03-25**: stages/systemd.unit: multiple Environment options _by @Achilleas Koutsou_

- **2024-03-25**: test/systemd.unit: Environment option object _by @Achilleas Koutsou_

- **2024-03-25**: stages/systemd.unit.create: comment for allow_no_value _by @Achilleas Koutsou_

- **2024-03-25**: stages: reformat meta.json files _by @Achilleas Koutsou_

- **2024-03-25**: test: reformat all json files _by @Achilleas Koutsou_

- **2024-03-25**: schemas: reformat json files for consistencyo _by @Achilleas Koutsou_

- **2024-03-25**: devcontainer: fix json file _by @Achilleas Koutsou_

- **2024-03-25**: github: add new workflow for checking json files _by @Achilleas Koutsou_

- **2024-03-26**: osbuild-mpp: Expend information in PkgInfo _by @Pierre-Yves Chibon_

- **2024-03-27**: Tests: Add unit tests for org.osbuild.gunzip stage _by @Paweł Poławski_

- **2024-03-27**: Post release version bump _by @schutzbot_

- **2024-03-27**: schutzfile: Update snapshots to 20240327 _by @schutzbot_

- **2024-03-28**: tools/osbuild-depsolve-dnf: add gpg keys to repos in response _by @Achilleas Koutsou_

- **2024-03-28**: stages/org.osbuild.users: Add force password reset option _by @Andre Marianiello_

- **2024-03-28**: curl: fix RHSM url retrieval _by @Andre Marianiello_

- **2024-03-28**: tools/osbuild-depsolve-dnf5: add gpg keys to repos in response _by @Achilleas Koutsou_

- **2024-03-29**: Post release version bump _by @schutzbot_

- **2024-03-29**: Stage: Schema migration to separated JSON files _by @Paweł Poławski_

- **2024-03-31**: Disable F40 CI (CVE-2024-3094 response) _by @Ondřej Budai_


## 2024-04 (96 commits)

- **2024-04-02**: stages(users): add small unit test that `passwd` is called correctly _by @Michael Vogt_

- **2024-04-02**: sources: add regression test for issue##1693 _by @Michael Vogt_

- **2024-04-02**: sources: simplify test_curl_source_amend_* tests a little bit _by @Michael Vogt_

- **2024-04-02**: tests: use `tmp_path` fixture in `test_curl_source.py` _by @Michael Vogt_

- **2024-04-03**: source: add curl test in preparation for #1573 [#1573] _by @Michael Vogt_

- **2024-04-03**: testutil: add http_serve_director() test helper _by @Michael Vogt_

- **2024-04-04**: test: add StageTests.test_zip() to run zip inside a stage too _by @Michael Vogt_

- **2024-04-04**: stages(zip): add test for zip stage _by @Michael Vogt_

- **2024-04-04**: tools: tweak depsolve() helper to show stderr from depsolve _by @Michael Vogt_

- **2024-04-04**: tools: tweak repo_servers_fixture() to redirect stderr to /dev/null _by @Michael Vogt_

- **2024-04-04**: tools: rename "nothing" to "pkg-with-no-deps" to make it a bit clearer _by @Michael Vogt_

- **2024-04-04**: testutil: add AtomicCounter() as a threadsafe counter _by @Michael Vogt_

- **2024-04-05**: states(users): move to `schema_2` to allow adding mounts/devices _by @Michael Vogt_

- **2024-04-05**: stage(selinux): move to `schema_2` to allow adding mounts/devices _by @Michael Vogt_

- **2024-04-05**: stages: add "devices/mounts" as allowed inputs for users/selinux _by @Michael Vogt_

- **2024-04-05**: sources(curl): set HTTP proxy through the environment _by @Sanne Raymaekers_

- **2024-04-08**: sources(curl): tweak tests to use monkeypatch.setenv() _by @Michael Vogt_

- **2024-04-08**: sources(curl): tweak tests to use monkeypatch.setenv() _by @Michael Vogt_

- **2024-04-09**: mounts: implement new `org.osbuild.bind` mount _by @Michael Vogt_

- **2024-04-09**: mounts: add `mounts_module_fixture` to allow testing mount modules _by @Michael Vogt_

- **2024-04-09**: tools/osbuild-depsolve-dnf: translate ssl cert paths _by @Achilleas Koutsou_

- **2024-04-09**: stages(mkdir): allow to pass in devices/mounts _by @Michael Vogt_

- **2024-04-09**: tools/osbuild-depsolve-dnf5: translate ssl cert paths _by @Achilleas Koutsou_

- **2024-04-09**: check.yml: Bump actions/checkout to v4 _by @Brian C. Lane_

- **2024-04-09**: coverity.yml: Bump actions/checkout to v4 _by @Brian C. Lane_

- **2024-04-09**: generate.yml: Bump actions/checkout to v4 _by @Brian C. Lane_

- **2024-04-09**: test.yml: Bump actions/checkout to v4 _by @Brian C. Lane_

- **2024-04-09**: trigger-gitlab.yml: Bump actions/checkout to v4 _by @Brian C. Lane_

- **2024-04-09**: tools/osbuild-depsolve-dnf: match dnf repo props _by @Achilleas Koutsou_

- **2024-04-09**: tools/osbuild-depsolve-dnf5: match dnf repo props _by @Achilleas Koutsou_

- **2024-04-10**: Post release version bump _by @schutzbot_

- **2024-04-10**: tools/osbuild-depsolve-dnf(5): support proxy _by @Sanne Raymaekers_

- **2024-04-11**: tools: extract common test_depsolve() with pytest parameters _by @Michael Vogt_

- **2024-04-11**: tools: extract make_dnf_scafolding() from config_combos() _by @Michael Vogt_

- **2024-04-11**: tools: fix proxy key error when "proxy" is not set _by @Michael Vogt_

- **2024-04-11**: osbuild: fix newline issue with final output _by @Gianluca Zuccarelli_

- **2024-04-11**: tools/osbuild-depsolve-dnf(5): require releasever _by @Achilleas Koutsou_

- **2024-04-15**: schutzfile: Update snapshots to 20240415 _by @schutzbot_

- **2024-04-15**: stages(groups): port to v2 and allow devices/mounts _by @Michael Vogt_

- **2024-04-15**: stages(groups): add minimal parameter validation test _by @Michael Vogt_

- **2024-04-15**: meta: automatically allow `devices` as input in the stages schemas _by @Michael Vogt_

- **2024-04-15**: Post release version bump _by @schutzbot_

- **2024-04-15**: Stages/cloud-init: support additional datasources _by @Tomáš Hozza_

- **2024-04-15**: tools/osbuild-depsolve-dnf(5): use url.path to drop scheme _by @Achilleas Koutsou_

- **2024-04-15**: github: add tools/test to unit test matrix _by @Achilleas Koutsou_

- **2024-04-15**: test: regenerate test repository metadata _by @Achilleas Koutsou_

- **2024-04-15**: tox: enable verbose output for pytest _by @Achilleas Koutsou_

- **2024-04-16**: workflow: simplify unit test running in the GH workflow _by @Michael Vogt_

- **2024-04-16**: stages: remove `test_schema_supports_bootc_style_mounts` tests [#1727] _by @Michael Vogt_

- **2024-04-16**: test: add "functional" test for devices/mounts acceptance _by @Michael Vogt_

- **2024-04-16**: Makefile: make sure that `make test-all` really runs all tests _by @Michael Vogt_

- **2024-04-16**: testutil: skip tests for missing `ThreadingHTTPServer` in py36 _by @Michael Vogt_

- **2024-04-16**: tox,workflow: pass tests to run via tox `{posargs}` instead of env _by @Michael Vogt_

- **2024-04-16**: Stages/SELinux: force auto-relabel of full contexts _by @Tomáš Hozza_

- **2024-04-16**: tests: Update stage tests readme _by @Paweł Poławski_

- **2024-04-16**: tools: fix error when `releasever` cannot be found _by @Michael Vogt_

- **2024-04-16**: tools/test: shell out to python3 to check for libdnf5 _by @Achilleas Koutsou_

- **2024-04-16**: stages: add support for `--target-imgref` to bootc install to-filesystem _by @Michael Vogt_

- **2024-04-16**: stage/systemd.unit.create: add After option _by @Achilleas Koutsou_

- **2024-04-16**: test/systemd_unit_create: Wants, Requires, After _by @Achilleas Koutsou_

- **2024-04-17**: stage/systemd.unit.create: move systemd-analyze verify to tests _by @Achilleas Koutsou_

- **2024-04-18**: stages: allow `bootloader --append` via kickstart _by @Michael Vogt_

- **2024-04-19**: workflow: Use new container ghcr.io/osbuild/osbuild-ci:latest-202404161303 _by @Brian C. Lane_

- **2024-04-19**: test_depsolve: Test with empty exclude-specs _by @Brian C. Lane_

- **2024-04-19**: osbuild-depsolve-dnf5: Handle null transactions and exclude-specs _by @Brian C. Lane_

- **2024-04-22**: Testutil/importlib: don't write bytecode when importing modules _by @Tomáš Hozza_

- **2024-04-22**: stages: new bootc.install.config stage _by @Achilleas Koutsou_

- **2024-04-22**: stages/systemd.unit.create: update schema to support [Mount] _by @Achilleas Koutsou_

- **2024-04-22**: test_depsolve: Use host environment's /usr/bin/python3 _by @Brian C. Lane_

- **2024-04-22**: test_depsolve: Use host python3 for libdnf check _by @Brian C. Lane_

- **2024-04-22**: stages/systemd: add -- before unit names _by @Achilleas Koutsou_

- **2024-04-22**: test/stages/systemd: add -.mount unit to test _by @Achilleas Koutsou_

- **2024-04-23**: stages: add tests to org.osbuild.ovf _by @Paweł Poławski_

- **2024-04-24**: Post release version bump _by @schutzbot_

- **2024-04-24**: stages/org.osbuild.skopeo: support for "--remove-signatures" _by @Florian Schüller_

- **2024-04-25**: osbuild: fix error match in mount test for rawhide _by @Michael Vogt_

- **2024-04-25**: workflow: show summary why tests are skipped [#1752] _by @Michael Vogt_

- **2024-04-25**: testutil: fix `make_container()` cleanup [#1752] ⭐ _by @Michael Vogt_

- **2024-04-25**: stages/org.osbuild.skopeo: support for dir and oci-archive _by @Florian Schüller_

- **2024-04-25**: test_clamp_mtime: avoid clashing with chrony _by @Florian Schüller_

- **2024-04-25**: test: Add a depsolve test for sslverify _by @Brian C. Lane_

- **2024-04-25**: osbuild-depsolve-dnf5: Fix sslverify setting _by @Brian C. Lane_

- **2024-04-25**: workflow: bump osbiuld-ci container to include podman, et al. _by @Michael Vogt_

- **2024-04-26**: osbuild: fix error match in mount test for fc40 _by @Michael Vogt_

- **2024-04-26**: stages: tweak the skopeo copy test _by @Michael Vogt_

- **2024-04-26**: stages: fix test values for "images" inputs _by @Michael Vogt_

- **2024-04-26**: Revert "Disable F40 CI (CVE-2024-3094 response)" _by @Brian C. Lane_

- **2024-04-29**: stages/test: Check that remove_signatures is passed to skopeo-copy _by @Ondřej Budai_

- **2024-04-29**: stages/skopeo: Fix the remove-signatures option _by @Ondřej Budai_

- **2024-04-29**: sources: add new _fetch_all_new_curl() helper _by @Michael Vogt_

- **2024-04-29**: stages/kickstart: add support for the dir transport _by @Ondřej Budai_

- **2024-04-29**: stages: add unit test for bootc.install.config stage _by @Achilleas Koutsou_

- **2024-04-29**: sources/curl: Use our own User-Agent _by @Ondřej Budai_

- **2024-04-30**: source: add helper to detect if curl parallel download is available _by @Michael Vogt_

- **2024-04-30**: sources: run all tests for curl with both old and new curl _by @Michael Vogt_

- **2024-04-30**: spec: Install osbuild-depsolve-dnf not dnf5 [#1769] _by @Brian C. Lane_


## 2024-05 (41 commits)

- **2024-05-02**: Start building RPMs on 9.5 nightly _by @Alexander Todorov_

- **2024-05-02**: sources: do not use `%{json}` when generating curl output _by @Michael Vogt_

- **2024-05-02**: schutzfile: Update snapshots to 20240502 _by @schutzbot_

- **2024-05-06**: osbuild-depsolve-dnf: refactor into osbuild.solver module _by @Brian C. Lane_

- **2024-05-07**: tools/osbuild-depsolve-dnf: support optional metadata _by @Achilleas Koutsou_

- **2024-05-08**: Post release version bump _by @schutzbot_

- **2024-05-08**: osbuild/monitor.py: improve naming of progress _by @Florian Schüller_

- **2024-05-09**: manifest/fedora-vars: update snapshot _by @Gianluca Zuccarelli_

- **2024-05-09**: stages/oscap.autotailor: add json tailoring _by @Gianluca Zuccarelli_

- **2024-05-09**: test: test autotailor json import _by @Gianluca Zuccarelli_

- **2024-05-10**: stages/oscap.autotailor: add json import unit test _by @Gianluca Zuccarelli_

- **2024-05-10**: test: Update the depsolve test _by @Brian C. Lane_

- **2024-05-10**: mypy: Ignore missing dnf, hawkey, and libdnf5 imports _by @Brian C. Lane_

- **2024-05-13**: test: tweak test_osbuild_mount_failure_msg() for tmt/fc40 _by @Michael Vogt_

- **2024-05-13**: stage/systemd.unit.create: add Before option _by @Achilleas Koutsou_

- **2024-05-13**: test/systemd_unit_create: add Before value _by @Achilleas Koutsou_

- **2024-05-13**: stages/systemd.unit.create: validate filename sections _by @Achilleas Koutsou_

- **2024-05-13**: test/systemd_unit_create: Mount schema validation _by @Achilleas Koutsou_

- **2024-05-13**: test/systemd_unit_create: filename-config validation _by @Achilleas Koutsou_

- **2024-05-13**: test/systemd_unit_create: mount unit type creation _by @Achilleas Koutsou_

- **2024-05-13**: spec: Use dnf >= 5.2.1 on Fedora 41 and later _by @Brian C. Lane_

- **2024-05-14**: stages/systemd.unit.create: validation function _by @Achilleas Koutsou_

- **2024-05-14**: schutzfile: Update snapshots to 20240514 _by @schutzbot_

- **2024-05-14**: tests: Add f41 and update terraform hash _by @Brian C. Lane_

- **2024-05-15**: Test/buildroot: fix checking /var/tmp mode _by @Tomáš Hozza_

- **2024-05-15**: Revert "runners: clean up temp files before exiting the runner" [#1785] ⭐ _by @Michael Vogt_

- **2024-05-16**: tools/osbuild-depsolve-dnf5: support optional metadata _by @Achilleas Koutsou_

- **2024-05-17**: stages(users): add additional tests for force_password_reset _by @Andre Marianiello_

- **2024-05-22**: Post release version bump _by @schutzbot_

- **2024-05-22**: test: update stage diffs for snapshot 20240514 _by @Gianluca Zuccarelli_

- **2024-05-27**: tools/test: include optional metadata in tests _by @Achilleas Koutsou_

- **2024-05-27**: tools/test: use a new cache for each depsolve _by @Achilleas Koutsou_

- **2024-05-27**: tools/test: check for *filelists* in depsolve repodata _by @Achilleas Koutsou_

- **2024-05-28**: mpp: Allow container-storage image resolution _by @Roberto Majadas_

- **2024-05-28**: stages/oscap.remediation: small import adjustment _by @Gianluca Zuccarelli_

- **2024-05-29**: stages/oscap.autotailor: make profile id required _by @Gianluca Zuccarelli_

- **2024-05-29**: test/oscap: autotailor json schema validation _by @Gianluca Zuccarelli_

- **2024-05-29**: tools/osbuild-depsolve-dnf: ignore optional-metadata for old dnf _by @Achilleas Koutsou_

- **2024-05-30**: Test/manifests: use SHA256 signed GPG key for c9s _by @Tomáš Hozza_

- **2024-05-31**: test/oscap.autotailor: json profile id shadowing _by @Gianluca Zuccarelli_

- **2024-05-31**: Packit: build RPMs in COPR for c10s and c9s on all arches _by @Tomáš Hozza_


## 2024-06 (16 commits)

- **2024-06-04**: Start building RPMs on CentOS Stream 10 for testing _by @Alexander Todorov_

- **2024-06-04**: Drop testing on F37 and F38, which are EOL _by @Tomáš Hozza_

- **2024-06-04**: Drop testing on c8s, which is EOL _by @Tomáš Hozza_

- **2024-06-04**: Test/stages: update udev.rules test case to not use F34 _by @Tomáš Hozza_

- **2024-06-04**: Test/stages/users: fix diff.json _by @Tomáš Hozza_

- **2024-06-04**: Schutzfile: update manifest-db ref _by @Tomáš Hozza_

- **2024-06-05**: Post release version bump _by @schutzbot_

- **2024-06-06**: test/cases: fix users stage _by @Gianluca Zuccarelli_

- **2024-06-06**: tools/tree-diff: use `null` for timestamped files _by @Gianluca Zuccarelli_

- **2024-06-19**: Post release version bump _by @schutzbot_

- **2024-06-24**: Update snapshots for rhel-9.5 to make them in sync with osbuild-composer _by @Alexander Todorov_

- **2024-06-26**: Add initial SBOM library implementation _by @Tomáš Hozza_

- **2024-06-26**: Support SBOM for depsolving in osbuild-depsolve-dnf _by @Tomáš Hozza_

- **2024-06-26**: Test/assemblers: update manifest to use Fedora 40 _by @Tomáš Hozza_

- **2024-06-27**: sources/curl: use `--user-agent` option to set the user-agent _by @Sanne Raymaekers_

- **2024-06-28**: tests: update l2hash for the fc40 move _by @Michael Vogt_


## 2024-07 (42 commits)

- **2024-07-01**: Schutzfile: update manifest-db ref _by @Tomáš Hozza_

- **2024-07-01**: Schutzbot: update terraform ref _by @Tomáš Hozza_

- **2024-07-01**: Gitlab CI: update RHEL runners _by @Tomáš Hozza_

- **2024-07-01**: Schutzfile: remove repo overrides for GA RHEL 9.4 and 8.10 _by @Tomáš Hozza_

- **2024-07-01**: Schutzfile: update Fedora repo overrides _by @Tomáš Hozza_

- **2024-07-01**: schutzbot/mockbuild.sh: let mock bootstrap chroot _by @Tomáš Hozza_

- **2024-07-02**: Add org.osbuild.dnf4.sbom.spdx stage _by @Tomáš Hozza_

- **2024-07-03**: Post release version bump _by @schutzbot_

- **2024-07-03**: Use CentOS-Stream-10-20240703.2 runner images _by @Alexander Todorov_

- **2024-07-05**: There is no EPEL for EL10 yet so use a custom repository _by @Alexander Todorov_

- **2024-07-08**: osbuild add new `-q`, `--quiet` option _by @Michael Vogt_

- **2024-07-08**: Update centos-stream-10 repo snapshots to 20240701 _by @Alexander Todorov_

- **2024-07-08**: sources(curl): disable `curl --parallel` by default _by @Michael Vogt_

- **2024-07-08**: sources(curl): error if curl exists 0 but there are downloads left _by @Michael Vogt_

- **2024-07-08**: test: add new `https_serve_directory()` and test certs _by @Michael Vogt_

- **2024-07-10**: fix: requirements.txt to reduce vulnerabilities _by @snyk-bot_

- **2024-07-10**: stages/oscap.remediation: setup env helper _by @Gianluca Zuccarelli_

- **2024-07-11**: test: add test that download mixed https content _by @Michael Vogt_

- **2024-07-11**: testutil: add helper function for depsolving pkgset with DNF4 _by @Tomáš Hozza_

- **2024-07-11**: sources(curl): use json like output inside of custom record _by @Michael Vogt_

- **2024-07-11**: sources(curl): use `--next` for each url in curl config _by @Michael Vogt_

- **2024-07-11**: sources(curl): manually keep track of failed URLs _by @Michael Vogt_

- **2024-07-12**: Tests: allow site packages in tox to test code depending on 'dnf' _by @Tomáš Hozza_

- **2024-07-12**: stages/oscap.autotailor: rename `new_profile` _by @Gianluca Zuccarelli_

- **2024-07-12**: Tests: force checkout manifest-db _by @Tomáš Hozza_

- **2024-07-12**: Test SPDX model implementation against spec JSON schema _by @Tomáš Hozza_

- **2024-07-16**: Test/manifests: start testing on el10.0-nightly _by @Tomáš Hozza_

- **2024-07-16**: Test/manifests: start testing on c10s _by @Tomáš Hozza_

- **2024-07-17**: Post release version bump _by @schutzbot_

- **2024-07-17**: CI: build RPMs for RHEL-10.0-nightly _by @Tomáš Hozza_

- **2024-07-17**: mockbuild.sh: temporarily base missing el10 mock template on el9 _by @Tomáš Hozza_

- **2024-07-17**: Schutzfile: add el10.0 repo snapshots _by @Tomáš Hozza_

- **2024-07-18**: Mockbuild: workaround a SELinux policy issue on c10s. _by @Tomáš Hozza_

- **2024-07-24**: stages/autotailor: fix stage schema _by @Gianluca Zuccarelli_

- **2024-07-25**: Test: fix dnf4.mark stage test with DNF5 _by @Tomáš Hozza_

- **2024-07-29**: Test/dnf4.mark: make the test compatible with all dnf versions _by @Tomáš Hozza_

- **2024-07-29**: Test/dnf4.mark: make failures to parse dnf output easier to debug _by @Tomáš Hozza_

- **2024-07-30**: main,monitor: fix total steps in progress reporting _by @Michael Vogt_

- **2024-07-31**: Post release version bump _by @schutzbot_

- **2024-07-31**: Revert "sources(curl): disable `curl --parallel` by default" _by @Michael Vogt_

- **2024-07-31**: Test/dnf4.mark: adjust the test for markings used by DNF5 _by @Tomáš Hozza_

- **2024-07-31**: stages: fix some documentation typos to prepare for spellchecking _by @Florian Schüller_


## 2024-08 (77 commits)

- **2024-08-01**: solver: include "solver" key in the dnfjson reply _by @Michael Vogt_

- **2024-08-01**: osbuild/solver: add InvalidRequestError exception _by @Tomáš Hozza_

- **2024-08-05**: test_depsolve.py: allow depsolve command to fail gracefully _by @Tomáš Hozza_

- **2024-08-05**: test_depsolve.py: support testing depsolving of multiple transactions _by @Tomáš Hozza_

- **2024-08-05**: osbuild: describe the result Manifest.build() and Stage.run() _by @Michael Vogt_

- **2024-08-05**: monitor: include `build_result` in jsonseq monitor streaming _by @Michael Vogt_

- **2024-08-05**: solver/dnf5.py: fix depsolve MarkingErrors _by @Tomáš Hozza_

- **2024-08-05**: solver/dnf.py: fix depsolve MarkingErrors _by @Tomáš Hozza_

- **2024-08-05**: test_depsolve.py: test error depsolving non-existing package _by @Tomáš Hozza_

- **2024-08-05**: test_depsolve.py: test depsolving conflicting packages _by @Tomáš Hozza_

- **2024-08-05**: test_depsolve.py: assign test parameter IDs for better readability _by @Tomáš Hozza_

- **2024-08-05**: test_depsolve.py: generate repo config combinations _by @Tomáš Hozza_

- **2024-08-05**: osbuild-depsolve-dnf: fix traceback in case of repository error _by @Tomáš Hozza_

- **2024-08-05**: test_depsolve.py: test repository errors _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: test that not enabled repos are not used _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: remove redundant test case _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: add IDs to test cases _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: test depsolving of a package group _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: test depsolving a package group with excludes _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: test installation of excluded package _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: rename test_cases -> depsolve_test_cases _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: add basic test cases for 'dump' command _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: skip known broken tests with DNF5 _by @Tomáš Hozza_

- **2024-08-06**: Update testing c9s BaseOS repodata snapshot _by @Tomáš Hozza_

- **2024-08-06**: test_depsolve.py: add basic test cases for the 'search' command _by @Tomáš Hozza_

- **2024-08-07**: Makefile: run `tox parallel` without the spinner _by @Michael Vogt_

- **2024-08-07**: osbuild: make `inputs` `map()` function use fd for reply as well _by @Michael Vogt_

- **2024-08-07**: test_dnf4_mark(): disable all plugins when inspecting markings _by @Tomáš Hozza_

- **2024-08-07**: jsoncomm: transparently handle huge messages via fds [#824] _by @Michael Vogt_

- **2024-08-12**: jsoncom: gracefully report EMSGSIZE errors _by @Michael Vogt_

- **2024-08-12**: uktil: add libc.memfd_create() wrapper _by @Michael Vogt_

- **2024-08-12**: util: use `Libc.memfd_create()` when `os.memfd_create()` is missing _by @Michael Vogt_

- **2024-08-13**: devices/loopback: add read-only option _by @Jonathan Lebon_

- **2024-08-13**: tools/osbuild-mpp: hash mpp-embed urls from stream _by @Jonathan Lebon_

- **2024-08-13**: stages: add `coreos.live-artifacts.mono` stage _by @Jonathan Lebon_

- **2024-08-14**: Post release version bump _by @schutzbot_

- **2024-08-14**: Stages/dracut: prepare environment for running dracut in chroot _by @Tomáš Hozza_

- **2024-08-14**: stages/dmverity: make device objects more generic _by @Jonathan Lebon_

- **2024-08-14**: Test/stages: check dracut stage output for environment warnings _by @Tomáš Hozza_

- **2024-08-15**: osbuild: drop `libdir` from `download()` methods _by @Michael Vogt_

- **2024-08-15**: util: add new module for reading and writing toml _by @Achilleas Koutsou_

- **2024-08-15**: stages: replace toml imports with our util module _by @Achilleas Koutsou_

- **2024-08-15**: util: replace toml imports with our util module _by @Achilleas Koutsou_

- **2024-08-15**: util: move get_host_storage() to a separate module _by @Achilleas Koutsou_

- **2024-08-15**: sources/containers-storage: fix load caching _by @Achilleas Koutsou_

- **2024-08-15**: osbuild: add "Conflicts" to avoid breaking older composer _by @Michael Vogt_

- **2024-08-15**: test/bootc_install_config: parse config for result _by @Achilleas Koutsou_

- **2024-08-15**: util/toml: support writing comment headers _by @Achilleas Koutsou_

- **2024-08-15**: test/depsolve: use strings for pytest.skip() _by @Achilleas Koutsou_

- **2024-08-15**: util/toml: add encoding and type hints _by @Achilleas Koutsou_

- **2024-08-15**: util/toml: disable unspecified-encoding check _by @Achilleas Koutsou_

- **2024-08-15**: test: add read/write tests for util.toml _by @Achilleas Koutsou_

- **2024-08-15**: tox: add toml test envs _by @Achilleas Koutsou_

- **2024-08-16**: stages: add org.osbuild.pki.update-ca-trust _by @Lukas Zapletal_

- **2024-08-19**: schutzfile: Update snapshots to 20240819 _by @schutzbot_

- **2024-08-19**: schutzbot: add Achilleas' SSH keys _by @Achilleas Koutsou_

- **2024-08-20**: CI: update terraform hash _by @Achilleas Koutsou_

- **2024-08-20**: devices: create `/dev/mapper/<logical-volume>` as well _by @Michael Vogt_

- **2024-08-21**: osbuild/util: new module: chroot _by @Achilleas Koutsou_

- **2024-08-21**: stages/update-crypto-policies: use Chroot context _by @Achilleas Koutsou_

- **2024-08-21**: test/update-crypto-policies: update diff file _by @Achilleas Koutsou_

- **2024-08-21**: util/chroot: call unmount with check=False _by @Achilleas Koutsou_

- **2024-08-21**: util/chroot: rename context class to ChrootProcDevSys _by @Achilleas Koutsou_

- **2024-08-21**: devices: add pytest conftest infra for devices _by @Michael Vogt_

- **2024-08-21**: test/dracut: update subprocess.run() call count _by @Achilleas Koutsou_

- **2024-08-21**: util/chroot: add run() method to context class _by @Achilleas Koutsou_

- **2024-08-21**: Post release version bump _by @schutzbot_

- **2024-08-22**: general: Fix linter issues across the codebase _by @Paweł Poławski_

- **2024-08-26**: devices: add new `vg_partnum` parameter _by @Achilleas Koutsou_

- **2024-08-26**: devices: extract `get_parent_path()`, use for manage_devices_file() _by @Michael Vogt_

- **2024-08-26**: test: update the test cert to expire in 100y _by @Michael Vogt_

- **2024-08-26**: test: add test for chroot context _by @Achilleas Koutsou_

- **2024-08-26**: stages: workaround the two remaining autopep8 issues via `noqa` _by @Michael Vogt_

- **2024-08-27**: util/chroot: use subprocess.run() for all commands _by @Achilleas Koutsou_

- **2024-08-27**: test: compare full arg_list in chroot context test _by @Achilleas Koutsou_

- **2024-08-28**: Post release version bump _by @schutzbot_

- **2024-08-28**: stages: add a new mkswap stage _by @Ondřej Budai_


## 2024-09 (31 commits)

- **2024-09-01**: schutzfile: Update snapshots to 20240901 _by @schutzbot_

- **2024-09-05**: test: checkpoint "build" stage too during `test_stages.py` _by @Michael Vogt_

- **2024-09-06**: osbuild: also print what export is availalble when one is not found _by @Michael Vogt_

- **2024-09-09**: util: run returns CompletedProcess _by @Lukas Zapletal_

- **2024-09-11**: test: add test that ensures return value of `chroot.run()` _by @Michael Vogt_

- **2024-09-11**: util: drop absolute path from `Chroot.run()` calls _by @Michael Vogt_

- **2024-09-11**: testutil: switch `mock_command` to use `bash` _by @Michael Vogt_

- **2024-09-11**: test: add integration test for `Chroot.run()` _by @Michael Vogt_

- **2024-09-11**: Post release version bump _by @schutzbot_

- **2024-09-12**: stages: fix btrfs subvolume creation under subdirectories _by @Michael Vogt_

- **2024-09-17**: org.osbuild.systemd.unit.create: Support Socket files _by @Alexander Larsson_

- **2024-09-17**: /org.osbuild.systemd.unit*: Don't use interpolation with ConfigParser _by @Alexander Larsson_

- **2024-09-17**: stages(tar): expose new `transform` option to tar stage _by @Michael Vogt_

- **2024-09-17**: CI: determine the libdnf python version from /osb/libdnf-python-version _by @Tomáš Hozza_

- **2024-09-17**: Solver/dnf.py: simplify the code a bit _by @Tomáš Hozza_

- **2024-09-17**: Add org.osbuild.containers.unit.create stage _by @Alexander Larsson_

- **2024-09-17**: org.osbuild.systemd.unit.create: Fix case of ListenFIFO option _by @Alexander Larsson_

- **2024-09-17**: *.unit.create.meta.json: Fix syntax for not-required checks _by @Alexander Larsson_

- **2024-09-17**: Add test for containers.unix.create stage _by @Alexander Larsson_

- **2024-09-17**: Util/SBOM: add compatibility layer for old lib Hawkey _by @Tomáš Hozza_

- **2024-09-17**: stages/coreos.platform: use shutil.copy _by @Dusty Mabe_

- **2024-09-17**: stages/selinux: don't require file_contexts if labels passed _by @Dusty Mabe_

- **2024-09-18**: Post release version bump _by @schutzbot_

- **2024-09-18**: schutzfile: Update snapshots to 20240918 _by @schutzbot_

- **2024-09-19**: sources: MTLS and proxy support for ostree _by @Lukas Zapletal_

- **2024-09-19**: sources: MTLS and proxy support for ostree _by @Lukas Zapletal_

- **2024-09-19**: Fix dependencies and test for DNF4 based osbuild-depsolve-dnf _by @Tomáš Hozza_

- **2024-09-19**: spec: use python3-libdnf5 in RHEL 11 and ELN _by @Yaakov Selkowitz_

- **2024-09-25**: Post release version bump _by @schutzbot_

- **2024-09-25**: spec: remove unneeded dnf depedendency _by @Ondřej Budai_

- **2024-09-30**: org.osbuild.mkdir: support creating dirs on mounts _by @Nikita Dubrovskii_


## 2024-10 (23 commits)

- **2024-10-04**: CI: Update excluded tests list _by @Paweł Poławski_

- **2024-10-09**: Post release version bump _by @schutzbot_

- **2024-10-10**: schema: `metadata` at the top level _by @Simon de Vlieger_

- **2024-10-11**: chore: add dicussions link to README _by @Lukáš Zapletal_

- **2024-10-16**: meta: use pathlib to join paths in `class Index` _by @Michael Vogt_

- **2024-10-16**: test: container creation script with /dev/null _by @Achilleas Koutsou_

- **2024-10-16**: test: create a container with /dev/null _by @Achilleas Koutsou_

- **2024-10-16**: test: (mpp) manifests for container embed _by @Achilleas Koutsou_

- **2024-10-16**: test: generate container-dev-null test manifests _by @Achilleas Koutsou_

- **2024-10-16**: gitlab: run test in CI _by @Achilleas Koutsou_

- **2024-10-17**: org.osbuild.selinux: support operating on mounts _by @Nikita Dubrovskii_

- **2024-10-18**: parsing: add parse_location_into_parts _by @Nikita Dubrovskii_

- **2024-10-18**: feat: add remove-signatures option to container-deploy stage _by @Miguel Martín_

- **2024-10-18**: org.osbuild.selinux: support for specifying where file_contexts comes from _by @Nikita Dubrovskii_

- **2024-10-21**: osbuild.spec: Add python3-dnf dependency for osbuild-tools _by @Renata Ravanelli_

- **2024-10-22**: stages/org.osbuild.tar: implement disk-full test _by @Florian Schüller_

- **2024-10-23**: Post release version bump _by @schutzbot_

- **2024-10-24**: README: document test prerequisites _by @Florian Schüller_

- **2024-10-25**: stages/test/test_tar: fix regex to be more robust _by @Florian Schüller_

- **2024-10-28**: parsing: treat locations without scheme as belonging to 'tree://' _by @Nikita Dubrovskii_

- **2024-10-28**: test: `metadata` in describe _by @Simon de Vlieger_

- **2024-10-31**: util/chroot: Add support for custom directory bind mounts _by @Renata Ravanelli_

- **2024-10-31**: CODEOWNERS: Assign ownership for CoreOS-related files _by @Renata Ravanelli_


## 2024-11 (49 commits)

- **2024-11-06**: Post release version bump _by @schutzbot_

- **2024-11-07**: Testutil: add DNF5 helper function for depsolving _by @Tomáš Hozza_

- **2024-11-07**: spec: depend on and use dnf4 in Fedora 41 _by @Achilleas Koutsou_

- **2024-11-07**: schutzfile: Update snapshots to 20241107 _by @schutzbot_

- **2024-11-07**: Build RPMs on 9.6 nightly _by @Tom Koscielniak_

- **2024-11-11**: test_util_sbom_spdx: fix imported module name _by @Tomáš Hozza_

- **2024-11-11**: test_util_sbom_dnf: fix imported module name _by @Tomáš Hozza_

- **2024-11-11**: util/sbom: add support for DNF5 _by @Tomáš Hozza_

- **2024-11-11**: osbuild-depsolve-dnf: add SBOM support for DNF5 _by @Tomáš Hozza_

- **2024-11-12**: util/sbom/spdx: rename {,s}bom_pkgset_to_spdx2_doc() _by @Tomáš Hozza_

- **2024-11-12**: osbuild-mpp: Allow using formating in the mpp-resolve-images handling _by @Alexander Larsson_

- **2024-11-12**: util/osrelease.py:  Replaced string stripping with `shlex.split()` _by @Renata Ravanelli_

- **2024-11-14**: Schutzfile: use released repositories for F41 _by @Tomáš Hozza_

- **2024-11-14**: Test/manifests: update fedora manifests to F41 _by @Tomáš Hozza_

- **2024-11-14**: osbuild: add result error reporting for sources _by @Michael Vogt_

- **2024-11-18**: Add org.osbuild.dnf5.sbom.spdx stage _by @Tomáš Hozza_

- **2024-11-18**: osbuild-mpp: Fix error on python < 3.11 _by @Alexander Larsson_

- **2024-11-18**: Lint/autopep8: update to the latest upstream version v2.3.1 _by @Tomáš Hozza_

- **2024-11-19**: Fix pylint issue R1737: use-yield-from _by @Tomáš Hozza_

- **2024-11-19**: Fix pylint issue E0606: possibly-used-before-assignment _by @Tomáš Hozza_

- **2024-11-19**: Stages/dnf-automatic.config: don't fail on non-existent config file _by @Tomáš Hozza_

- **2024-11-19**: Lint/pylint: disable too-many-positional-arguments check _by @Tomáš Hozza_

- **2024-11-20**: Post release version bump _by @schutzbot_

- **2024-11-20**: Lint/pylint: update to the latest upstream version v3.3.1 _by @Tomáš Hozza_

- **2024-11-20**: Stages/tuned: handle changed profiles dir with new TuneD versions _by @Tomáš Hozza_

- **2024-11-20**: manifests: updates for FCOS manifest _by @Dusty Mabe_

- **2024-11-20**: test: regenerate X509 test certs _by @Lukas Zapletal_

- **2024-11-21**: osbuild/util/containers.py: disable pylint issue W0135 _by @Tomáš Hozza_

- **2024-11-21**: Tests/tox: latest Fedora uses Python 3.13, so use it _by @Tomáš Hozza_

- **2024-11-21**: Stages/users: use Chroot from osbuild.util.chroot _by @Tomáš Hozza_

- **2024-11-21**: grub2.inst: Add support for creating iso9660 boot image _by @Brian C. Lane_

- **2024-11-22**: modularity: depsolving _by @Simon de Vlieger_

- **2024-11-22**: GH actions: use the latest build of osbuild-ci* containers _by @Tomáš Hozza_

- **2024-11-22**: Test/autotailor: fix Python 3.6 compatibility _by @Tomáš Hozza_

- **2024-11-22**: stages: use util.chroot in all stages that call "chroot" _by @Achilleas Koutsou_

- **2024-11-22**: Post release version bump _by @schutzbot_

- **2024-11-23**: osbuild/remoteloop: add more loop device options _by @Dusty Mabe_

- **2024-11-25**: sources: fix ostree_sources test to work without `/var/empty` _by @Michael Vogt_

- **2024-11-25**: workflow: add smoke test that runs unit tests as user [#1936] _by @Michael Vogt_

- **2024-11-25**: workflow: install `python3-pytest` too to workaround `test_host.py` _by @Michael Vogt_

- **2024-11-25**: tests: Add simple test for org.osuild.grub2.inst stage _by @Brian C. Lane_

- **2024-11-26**: test/users: modify root's home directory in stage test _by @Achilleas Koutsou_

- **2024-11-26**: stages: run useradd, usermod, and passwd with --root _by @Achilleas Koutsou_

- **2024-11-26**: test: update users stage unit tests _by @Achilleas Koutsou_

- **2024-11-26**: sources: skip ostree tests if no ostree binary if found _by @Michael Vogt_

- **2024-11-27**: test/data/manifests/fedora-coreos-container: fix CI _by @Dusty Mabe_

- **2024-11-28**: Bump RHEL 10 from beta to nightly _by @Tom Koscielniak_

- **2024-11-28**: Expand the options available in containers.unit.create _by @Pierre-Yves Chibon_

- **2024-11-28**: test: add new containers.unit.create options in test _by @Achilleas Koutsou_


## 2024-12 (48 commits)

- **2024-12-03**: github: prevent script injections via PR branch names _by @Ondřej Budai_

- **2024-12-03**: org.osbuild.xorriso: Add support for grub2 bootable iso _by @Brian C. Lane_

- **2024-12-04**: Post release version bump _by @schutzbot_

- **2024-12-04**: util,test: add test for new shlex based os-release parsing _by @Michael Vogt_

- **2024-12-04**: org.osbuild.grub2.iso.legacy: Add grub2 setup for booting BIOS ISO _by @Brian C. Lane_

- **2024-12-05**: stages: add test for the new org.grub2.iso.legacy stage _by @Michael Vogt_

- **2024-12-05**: test: add podman to fedora-build-v2 manifest _by @Dusty Mabe_

- **2024-12-05**: stage: add test for core live-artifacts stage _by @Michael Vogt_

- **2024-12-09**: typo: Fix incorrect 'tar archive' descriptions in stage metadata _by @Brian C. Lane_

- **2024-12-09**: erofs: Add zstd to the list of supported compression algorithms _by @Brian C. Lane_

- **2024-12-10**: test: update rpmrepo snapshots _by @Achilleas Koutsou_

- **2024-12-10**: schutzfile: Update snapshots to 20241210 _by @schutzbot_

- **2024-12-11**: stages/coreos.live-artifacts: refactor into more functions _by @Achilleas Koutsou_

- **2024-12-11**: github/actions: Enable /jira-epic slash commands _by @Simon Steinbeiss_

- **2024-12-11**: github/actions: Enable /jira-epic slash commands _by @Simon Steinbeiss_

- **2024-12-13**: modularity: handle profiles _by @Simon de Vlieger_

- **2024-12-13**: sbom/spdx2/model: support ExtractedLicensingInfo _by @Tomáš Hozza_

- **2024-12-13**: stages/coreos.live-artifacts: drop kernel rename for s390x _by @Dusty Mabe_

- **2024-12-16**: solve/modularity: path + data _by @Simon de Vlieger_

- **2024-12-17**: stages/coreos.live-artifacts: drop usage of dir fd _by @Dusty Mabe_

- **2024-12-17**: stages/coreos.live-artifacts: stop chmod initrd.img _by @Dusty Mabe_

- **2024-12-17**: stages/coreos.live-artifacts: move rename of vendor dir _by @Dusty Mabe_

- **2024-12-17**: test/data/spdx: add README describing each file _by @Tomáš Hozza_

- **2024-12-17**: sbom/spdx: use compliant license expressions _by @Tomáš Hozza_

- **2024-12-17**: tools: add image-info tool as osbuild-image-info _by @Tomáš Hozza_

- **2024-12-17**: setup.py: install tools/osbuild-image-info _by @Tomáš Hozza_

- **2024-12-17**: SPEC: include osbuild-image-info in the -tools subpackage _by @Tomáš Hozza_

- **2024-12-17**: tools/osbuild-image-info: fix issues reported by autopep8 _by @Tomáš Hozza_

- **2024-12-17**: CI: move the manifest_tests.sh from schutzbot/ to test/cases/ _by @Tomáš Hozza_

- **2024-12-17**: SELinux: apply osbuild_exec_t to /usr/bin/osbuild-image-info _by @Tomáš Hozza_

- **2024-12-17**: manifest_tests.py: use osbuild-image-info from osbuild package _by @Tomáš Hozza_

- **2024-12-18**: Stages/dnf*.sbom.spdx: explicitly mention DNF version in the summary _by @Tomáš Hozza_

- **2024-12-18**: kickstart: Drop ostree signature verification flag _by @Colin Walters_

- **2024-12-18**: Post release version bump _by @schutzbot_

- **2024-12-19**: util/path: add `join_abs()` to join potentially absolute paths _by @Tomáš Hozza_

- **2024-12-19**: Stages/dnf5.sbom.spdx: don't use format strings for constructing paths _by @Tomáš Hozza_

- **2024-12-19**: Stages/dnf4.sbom.spdx: don't use format strings for constructing paths _by @Tomáš Hozza_

- **2024-12-19**: Stages/tuned: don't use format strings for constructing paths _by @Tomáš Hozza_

- **2024-12-20**: Stages/tuned: require profile to be non-empty string _by @Tomáš Hozza_

- **2024-12-20**: schutzbot: update Achilleas' ssh keys _by @Achilleas Koutsou_

- **2024-12-20**: Stages/tuned: skip non-existing profile directories _by @Tomáš Hozza_

- **2024-12-20**: Stages/tuned: add unit tests for the stage. _by @Tomáš Hozza_

- **2024-12-20**: Stages/test/tuned: handle "improved" jsonschema messages _by @Tomáš Hozza_

- **2024-12-20**: erofs: Add ability to set the cluster size _by @Brian C. Lane_

- **2024-12-30**: test_util_path: extend test coverage of join_abs() _by @Tomáš Hozza_

- **2024-12-31**: tools/osbuild-image-info: make read_boot_entries() more robust _by @Tomáš Hozza_

- **2024-12-31**: Test: add unit test for osbuild-image-info's read_boot_entries() _by @Tomáš Hozza_

- **2024-12-31**: Schutzbot: update terraform ref _by @Tomáš Hozza_


## 2025-01 (71 commits)

- **2025-01-01**: schutzfile: Update snapshots to 20250101 _by @schutzbot_

- **2025-01-06**: sources: add unit tests for `org.osbuild.librepo` _by @Michael Vogt_

- **2025-01-06**: sources: tweak fetch_all and fix pylint error _by @Michael Vogt_

- **2025-01-06**: tools/osbuild-image-info: code quality and style improvements ⭐ _by @Achilleas Koutsou_

- **2025-01-06**: sources: add sources_schema() helper _by @Michael Vogt_

- **2025-01-06**: sources: test schema validation for librepo _by @Michael Vogt_

- **2025-01-06**: test: tweak test_grub2_inst.py to support running on Debian/Ubuntu _by @Michael Vogt_

- **2025-01-06**: sources: skip librepo test if no librepo can be imported _by @Michael Vogt_

- **2025-01-06**: tools/osbuild-image-info: print fstype in error _by @Achilleas Koutsou_

- **2025-01-06**: tools/osbuild-image-info: skip swap partitions _by @Achilleas Koutsou_

- **2025-01-06**: tools/osbuild-image-info: fail early if fstab isn't found _by @Achilleas Koutsou_

- **2025-01-06**: tools/osbuild-image-info: Mount() with partition=None _by @Achilleas Koutsou_

- **2025-01-07**: depsolve: use modules-in-package-specs _by @Simon de Vlieger_

- **2025-01-07**: sources: add simple status printing like curl to librepo _by @Michael Vogt_

- **2025-01-07**: tools/osbuild-image-info: store fstype when iterating parts _by @Achilleas Koutsou_

- **2025-01-07**: sources: add org.osbuild.mtls secret support to librepo source _by @Michael Vogt_

- **2025-01-07**: test: reformat json data to appease linter _by @Michael Vogt_

- **2025-01-07**: tools/osbuild-image-info: handle root on subvol _by @Achilleas Koutsou_

- **2025-01-07**: tools/osbuild-image-info: move fstab search to function _by @Achilleas Koutsou_

- **2025-01-07**: tools/osbuild-image-info: append mountpoint to mount ID _by @Achilleas Koutsou_

- **2025-01-07**: tools/osbuild-image-info: fix typos in docstrings and comments _by @Achilleas Koutsou_

- **2025-01-09**: sources: relax "mirror" regexp to follow upstream repo ID _by @Michael Vogt_

- **2025-01-10**: Tests: add new manifest tests using osbuild/images cache _by @Tomáš Hozza_

- **2025-01-13**: osbuild: make {Build,Download}Result as_dict() explicit _by @Michael Vogt_

- **2025-01-13**: osbuild: tweak build() to be mypy clean _by @Michael Vogt_

- **2025-01-15**: data: include appstream repository metadata _by @Simon de Vlieger_

- **2025-01-15**: Post release version bump _by @schutzbot_

- **2025-01-15**: test/depsolve: fix package sets, add module test _by @Simon de Vlieger_

- **2025-01-15**: stages/mkfs.ext4: disable lazy_init _by @Albert Esteve_

- **2025-01-16**: solver/dnf4: structured data _by @Simon de Vlieger_

- **2025-01-16**: stages: introduce `dnf.module-config` _by @Simon de Vlieger_

- **2025-01-16**: Test/osbuild-image-info: test failures in analyse_iso() _by @Tomáš Hozza_

- **2025-01-16**: Tools/osbuild-image-info: rework analyse_iso() _by @Tomáš Hozza_

- **2025-01-16**: GH actions: update the osbuild-ci* images to latest-202501201758 _by @Tomáš Hozza_

- **2025-01-17**: tools/test: explicitly enable repositories _by @Simon de Vlieger_

- **2025-01-17**: README: remove mailing list _by @Florian Schüller_

- **2025-01-20**: Test/cases: delete manifest-db-based manifest_tests.sh _by @Tomáš Hozza_

- **2025-01-20**: Gitlab CI: switch to the new images-CI-based manifest_tests _by @Tomáš Hozza_

- **2025-01-20**: Gitlab CI: use F41 for OSTree tests _by @Tomáš Hozza_

- **2025-01-20**: osbuild/cli: add --cache as an alias for --store _by @Achilleas Koutsou_

- **2025-01-20**: osbuild/cli: mention sources in cache/store help _by @Achilleas Koutsou_

- **2025-01-20**: osbuild/cli: prefer --cache over --store _by @Achilleas Koutsou_

- **2025-01-21**: Add schutzbot/manifest-tests-install-deps.sh _by @Tomáš Hozza_

- **2025-01-21**: Test/osbuild-image-info: test failure on empty report _by @Tomáš Hozza_

- **2025-01-21**: osbuild-image-info: exit with non-zero value on empty report _by @Tomáš Hozza_

- **2025-01-22**: stage/dnf.module-config: remove path _by @Simon de Vlieger_

- **2025-01-22**: depsolve: relax the module naming requirement _by @Simon de Vlieger_

- **2025-01-22**: Test/osbuild-image-info: add unit tests for read_default_target() _by @Tomáš Hozza_

- **2025-01-22**: osbuild-image-info: don't fail on no systemd default target _by @Tomáš Hozza_

- **2025-01-22**: GH Action: update images ref in Schutzfile on schedule _by @Tomáš Hozza_

- **2025-01-22**: GH Action: don't push any updates to manifest-db repo _by @Tomáš Hozza_

- **2025-01-22**: Gitlab: don't run manifest-tests on RHEL-8.10 _by @Tomáš Hozza_

- **2025-01-23**: spec: bump dnf json api version _by @Simon de Vlieger_

- **2025-01-23**: depsolve: remove `nevra` field _by @Simon de Vlieger_

- **2025-01-23**: Revert "spec: bump dnf json api version" _by @Simon de Vlieger_

- **2025-01-23**: spec: bump dnfjson api version _by @Simon de Vlieger_

- **2025-01-24**: tools: add test that ensures we notice if the solver api breaks _by @Michael Vogt_

- **2025-01-27**: osbuild-image-info: extract discovery of LV names into a function _by @Tomáš Hozza_

- **2025-01-27**: osbuild-image-info: volume_group_for_device -> lvm_vg_for_device _by @Tomáš Hozza_

- **2025-01-27**: osbuild-image-info: add wrapper for device.DeviceManager _by @Tomáš Hozza_

- **2025-01-27**: osbuild-image-info: refactor opening of LVM LV devices _by @Tomáš Hozza_

- **2025-01-28**: stages/coreos.live-artifacts: add erofs support _by @Nikita Dubrovskii_

- **2025-01-29**: Post release version bump _by @schutzbot_

- **2025-01-30**: Test/manifest_tests: use temporary dir if workdir is not specified _by @Tomáš Hozza_

- **2025-01-30**: GitLab CI/manifest_tests: explicitly specify workdir _by @Tomáš Hozza_

- **2025-01-30**: Test/manifest_tests: --osb-store -> --osbuild-store _by @Tomáš Hozza_

- **2025-01-30**: osbuild: add a mutex to the _jsonseq() writer _by @Michael Vogt_

- **2025-01-31**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-01-31**: SPEC/Fedora/-depsolve-dnf: recommend python3-license-expression _by @Tomáš Hozza_

- **2025-01-31**: test/sbom/spdx: move importorskip to relevant test case _by @Tomáš Hozza_

- **2025-01-31**: test/sbom/spdx: test using custom license index file _by @Tomáš Hozza_


## 2025-02 (55 commits)

- **2025-02-01**: schutzfile: Update snapshots to 20250201 _by @schutzbot_

- **2025-02-03**: update-schutzfile-images: don't catch HTTPError _by @Tomáš Hozza_

- **2025-02-03**: GH Action/update-images: escape back-quote when echoing PR body _by @Tomáš Hozza_

- **2025-02-03**: osbuild-image-info: use `.splitlines()` instead of `.split("\n")` _by @Tomáš Hozza_

- **2025-02-04**: Post release version bump _by @schutzbot_

- **2025-02-04**: stages: Where is mandatory in systemd.unit.create _by @Achilleas Koutsou_

- **2025-02-04**: tools/osbuild-depsolve-dnf: extend default config with loaded _by @Tomáš Hozza_

- **2025-02-04**: osbuild-depsolve-dnf: allow passing custom license index db file _by @Tomáš Hozza_

- **2025-02-04**: stages: add .socket to systemd.unit.create test _by @Achilleas Koutsou_

- **2025-02-04**: stages/systemd.unit.create: support .swap units _by @Achilleas Koutsou_

- **2025-02-05**: test: extend systemd.unit.create stage test _by @Achilleas Koutsou_

- **2025-02-06**: Add initial CODEOWNERS file _by @Tomáš Hozza_

- **2025-02-07**: kernel-cmdline: add size check _by @Albert Esteve_

- **2025-02-07**: stages/kernel-cmdline: fix link in comment _by @Albert Esteve_

- **2025-02-07**: stages/kernel-cmdline: add max cmdline option _by @Albert Esteve_

- **2025-02-10**: ostree: introduce optional subpath feature _by @Lukas Zapletal_

- **2025-02-10**: Tools/osbuild-image-info: add unit test for read_selinux_ctx_mismatch _by @Tomáš Hozza_

- **2025-02-10**: Tools/osbuild-image-info: make read_selinux_ctx_mismatch more robust _by @Tomáš Hozza_

- **2025-02-10**: stages: replace "logger" binary in the dracut chroot _by @Michael Vogt_

- **2025-02-11**: Revert "ostree: introduce optional subpath feature" _by @Simon de Vlieger_

- **2025-02-12**: stages/coreos.live-artifacts: update comments/names to reflect erofs related changes _by @Nikita Dubrovskii_

- **2025-02-12**: Post release version bump _by @schutzbot_

- **2025-02-12**: workflows: Use ubuntu-24.04 for tests _by @Brian C. Lane_

- **2025-02-12**: workflows: Switch utility workflows to using ubuntu-24.04 _by @Brian C. Lane_

- **2025-02-13**: org.osbuild.cloud-init: add new datasources and network section _by @Sanne Raymaekers_

- **2025-02-13**: monitor: limit the amount of data sent in JSONSeqMontior.result() _by @Michael Vogt_

- **2025-02-13**: tools/test/depsolve: factor out func to generate repo config _by @Tomáš Hozza_

- **2025-02-13**: tools/test/depsolve: don't always pass repos, root_dir and opt_metadata _by @Tomáš Hozza_

- **2025-02-14**: tools/test/depsolve: factor out test case repo servers filtering _by @Tomáš Hozza_

- **2025-02-14**: tools/test/depsolve: factor out search repo combos test case _by @Tomáš Hozza_

- **2025-02-14**: tools/test/depsolve: factor out depsolve repo combos test case _by @Tomáš Hozza_

- **2025-02-14**: tools/test/depsolve: always pass dnf_config as dict _by @Tomáš Hozza_

- **2025-02-14**: tools/test/depsolve: factor out depsolve sbom test case _by @Tomáš Hozza_

- **2025-02-14**: tools/test/depsolve: clean up test_depsolve_result_api() _by @Tomáš Hozza_

- **2025-02-14**: stages: add more options to qemu vmdk disk type _by @Dusty Mabe_

- **2025-02-14**: GH/update-images: fix missing quote in the script _by @Tomáš Hozza_

- **2025-02-14**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-02-14**: tools/test/depsolve/SBOM: test solver config with custom license db _by @Tomáš Hozza_

- **2025-02-14**: stages/coreos.live-artifacts: use /var/tmp for mkfs.erofs _by @Dusty Mabe_

- **2025-02-17**: sbom/spdx: always use license ref IDs as is _by @Tomáš Hozza_

- **2025-02-17**: stages: add basic qemu cmdline test _by @Michael Vogt_

- **2025-02-17**: tools/test/depsolve: introduce get_test_case_repo_configs() _by @Tomáš Hozza_

- **2025-02-17**: tools/test/depsolve: use tmp_path fixture where possible _by @Tomáš Hozza_

- **2025-02-17**: tools/test/depsolve: remove checks for errors where unnecessary _by @Tomáš Hozza_

- **2025-02-18**: schutzfile: Update snapshots to 20250218 _by @schutzbot_

- **2025-02-20**: stages: ensure dirs for dracut-conf stage are available _by @Michael Vogt_

- **2025-02-24**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-02-25**: CI: update osbuild-ci container to latest-202502250751 _by @Tomáš Hozza_

- **2025-02-25**: stages: add a new dnf4.versionlock stage _by @Achilleas Koutsou_

- **2025-02-25**: stages/test: add unit tests for the dnf4.versionlock stage _by @Achilleas Koutsou_

- **2025-02-25**: test: add test manifests for dnf4.versionlock _by @Achilleas Koutsou_

- **2025-02-25**: stages: add insights-client config stage _by @rverdile_

- **2025-02-26**: Post release version bump _by @schutzbot_

- **2025-02-26**: tests/CI: Upgrade rhel 9.4 GA to 9.5 GA _by @Tom Koscielniak_

- **2025-02-27**: Test/tools/depsolve: reword function doc text _by @Tomáš Hozza_


## 2025-03 (30 commits)

- **2025-03-01**: schutzfile: Update snapshots to 20250301 _by @schutzbot_

- **2025-03-04**: stages/grub2.inst: fix format for non-x86_64 image _by @Achilleas Koutsou_

- **2025-03-04**: stages/grub2.inst: fix format for non-x86_64 image _by @Achilleas Koutsou_

- **2025-03-04**: schutzfile: Update snapshots to 20250304 _by @schutzbot_

- **2025-03-05**: stages: add mock test for grub-mkimage for regression test _by @Michael Vogt_

- **2025-03-05**: stages: add mock test for grub-mkimage for regression test _by @Michael Vogt_

- **2025-03-05**: stages/grub2.inst: grub2-mkimage in tmpdir _by @Achilleas Koutsou_

- **2025-03-05**: stages/grub2.inst: grub2-mkimage in tmpdir _by @Achilleas Koutsou_

- **2025-03-05**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-03-07**: tools: support zstd in `image-info` _by @Simon de Vlieger_

- **2025-03-10**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-03-12**: Post release version bump _by @schutzbot_

- **2025-03-12**: stages/rpm: add new kernel_install_env options _by @Achilleas Koutsou_

- **2025-03-12**: test: add rpm stage test for boot_root _by @Achilleas Koutsou_

- **2025-03-12**: stages/rpm: set encoding for subprocess.run() _by @Achilleas Koutsou_

- **2025-03-12**: test/rpm: add schema validation test for boot_root _by @Michael Vogt_

- **2025-03-14**: tests/CI: Add rhel 9.7 and 10.1 nightly runners _by @Tom Koscielniak_

- **2025-03-17**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-03-18**: stages/coreos.live-artifacts: loosen requirements on modules dir _by @Dusty Mabe_

- **2025-03-24**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-03-26**: Post release version bump _by @schutzbot_

- **2025-03-27**: stages: fix description for org.osbuild.containers.unit.create _by @luizademelo_

- **2025-03-28**: stages: add new stage org.osbuild.hmac _by @Achilleas Koutsou_

- **2025-03-28**: test: add manifest for testing the hmac stage _by @Achilleas Koutsou_

- **2025-03-31**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-03-31**: Reduce CI to RHEL-9.6 and RHEL-10.0 _by @Tomáš Hozza_

- **2025-03-31**: Packit: COPR build only on c9s and c10s _by @Tomáš Hozza_

- **2025-03-31**: osbuild: add experimental flag `debug-qemu-user` _by @Michael Vogt_

- **2025-03-31**: util: add new `util.experimentalflags.get_{bool,string}` helpers _by @Michael Vogt_

- **2025-03-31**: runners: Add AlmaLinux runner links to permit AlmaLinux as a host _by @Neal Gompa_


## 2025-04 (26 commits)

- **2025-04-01**: Set the release version to 141.2 _by @Tomáš Hozza_

- **2025-04-01**: GH Action/create-tag: allow passing the version when run manually _by @Tomáš Hozza_

- **2025-04-01**: Post release version bump _by @schutzbot_

- **2025-04-01**: osbuild/solver/dnf.py: Add support for DNF variables for osbuild repos _by @Josue David Hernandez Gutierrez_

- **2025-04-04**: schutzfile: Update snapshots to 20250404 _by @schutzbot_

- **2025-04-07**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-04-07**: stages/systemd.unit.create: support StandardOutput _by @Achilleas Koutsou_

- **2025-04-07**: stages/chrony: support specifying refclocks _by @Achilleas Koutsou_

- **2025-04-08**: test/chrony: add all the new refclock options _by @Achilleas Koutsou_

- **2025-04-08**: stages: add unit tests for chrony stage _by @Achilleas Koutsou_

- **2025-04-08**: github: bump ubuntu runners to 24.04 _by @Achilleas Koutsou_

- **2025-04-09**: Post release version bump _by @schutzbot_

- **2025-04-09**: Stages/rhsm: support setting 'auto_enable_yum_plugins' option _by @Tomáš Hozza_

- **2025-04-11**: Stages/waagent.conf: fix copy&paste error _by @Tomáš Hozza_

- **2025-04-11**: Stages/waagent.conf: support additional options _by @Tomáš Hozza_

- **2025-04-11**: Stages/rhsm: add unit test for the stage schema _by @Tomáš Hozza_

- **2025-04-14**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-04-16**: Post release version bump _by @schutzbot_

- **2025-04-17**: In Fedora 41+, depend on typer-slim rather than typer _by @Benjamin A. Beasley_

- **2025-04-17**: stages/coreos.live-artifacts: fix kernel and initrd paths in s390x ISO _by @Nikita Dubrovskii_

- **2025-04-21**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-04-22**: Tests: fix packit config validation _by @Tomáš Hozza_

- **2025-04-23**: Post release version bump _by @schutzbot_

- **2025-04-23**: solver: Use load_repos instead of update_and_load_enabled_repos _by @Brian C. Lane_

- **2025-04-28**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-04-30**: solver: Call update_cache _by @Brian C. Lane_


## 2025-05 (21 commits)

- **2025-05-01**: schutzfile: Update snapshots to 20250501 _by @schutzbot_

- **2025-05-05**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-05-06**: tools: drop requirement for `module_platform_id` from request _by @Michael Vogt_

- **2025-05-06**: test: drop `module_platform_id` from depsolve tests _by @Michael Vogt_

- **2025-05-07**: Post release version bump _by @schutzbot_

- **2025-05-12**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-05-12**: dnfjson: detect/error if no repositories are defined _by @Michael Vogt_

- **2025-05-12**: Sources/inline: support lzma+base64 encoded data _by @Tomáš Hozza_

- **2025-05-12**: Tools/inline-source.py: support specifying data encoding _by @Tomáš Hozza_

- **2025-05-12**: Test/inline sources: update and rename the base64 success case _by @Tomáš Hozza_

- **2025-05-12**: Test/inline sources: add lzma+base64 success case _by @Tomáš Hozza_

- **2025-05-12**: github: drop Fedora 40, add Fedora 42 _by @Achilleas Koutsou_

- **2025-05-13**: CI: don't build F39 RPMs _by @Tomáš Hozza_

- **2025-05-13**: stages/kickstart: post-installation scripts _by @Achilleas Koutsou_

- **2025-05-15**: schutzfile: Update snapshots to 20250515 _by @schutzbot_

- **2025-05-15**: schutbot: update terraform ref _by @Achilleas Koutsou_

- **2025-05-19**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-05-19**: Test/stages/rpm: add compatibility with RPM 6.0 _by @Tomáš Hozza_

- **2025-05-21**: Post release version bump _by @schutzbot_

- **2025-05-22**: stages/tar: allow chosen compression _by @Simon de Vlieger_

- **2025-05-22**: test: simplify git clone command _by @Simon de Vlieger_


## 2025-06 (46 commits)

- **2025-06-01**: schutzfile: Update snapshots to 20250601 _by @schutzbot_

- **2025-06-02**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-06-03**: sources: add tiny unit test for inline source fechting _by @Michael Vogt_

- **2025-06-03**: lorax: Implement removepkg script command _by @Brian C. Lane_

- **2025-06-03**: lorax: Implement removefrom script command _by @Brian C. Lane_

- **2025-06-03**: lorax: Implement removekmod script command _by @Brian C. Lane_

- **2025-06-04**: Post release version bump _by @schutzbot_

- **2025-06-04**: stages/lorax-script: Add branding support _by @Brian C. Lane_

- **2025-06-05**: stages/grub2: add compat_version for fixed behaviour _by @Achilleas Koutsou_

- **2025-06-05**: schutzfile: Update snapshots to 20250605 _by @schutzbot_

- **2025-06-05**: stages/squashfs: Add exclude_paths support _by @Brian C. Lane_

- **2025-06-05**: stages/erofs: Add exclude_paths support _by @Brian C. Lane_

- **2025-06-06**: lorax: Skip rpm database and /boot removal _by @Brian C. Lane_

- **2025-06-09**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-06-10**: tools/test/test_depsolve.py: Fix baseurl to be a list _by @Josue David Hernandez Gutierrez_

- **2025-06-11**: Tests/tox: Fedora 43 is now using python 3.14 _by @Brian C. Lane_

- **2025-06-12**: stages/systemd: don't validate keys _by @Simon de Vlieger_

- **2025-06-12**: stages/containers: don't validate keys _by @Simon de Vlieger_

- **2025-06-12**: Avoid the multiprocessing forkserver method _by @Karolina Surma_

- **2025-06-12**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-06-12**: Run upstream unit test during %check _by @Karolina Surma_

- **2025-06-12**: spec: Don't use tomli on Fedora, fix comment _by @Miro Hrončok_

- **2025-06-12**: compat: `ast.Str` -> `ast.Constant` _by @Simon de Vlieger_

- **2025-06-13**: Always assert the correct architecture in test_curl_user_agent _by @Karolina Surma_

- **2025-06-13**: Skip tests creating system units in RPM environment _by @Karolina Surma_

- **2025-06-13**: Mark tests needing TOML-writing library with a custom marker _by @Karolina Surma_

- **2025-06-13**: tox: Limit it to virtualenv < 20.22.0 for py36 support _by @Brian C. Lane_

- **2025-06-16**: solver/dnf5: switch base exception type _by @Simon de Vlieger_

- **2025-06-16**: source/containers-storage: error message _by @Simon de Vlieger_

- **2025-06-16**: stages/test: kickstart different messages _by @Simon de Vlieger_

- **2025-06-17**: stages: Add org.osbuild.write-device stage _by @Alexander Larsson_

- **2025-06-17**: Post release version bump _by @schutzbot_

- **2025-06-17**: stages: Add tests for org.osbuild.write-device _by @Alexander Larsson_

- **2025-06-17**: stages/wsl-distribution: stage to write wsl config _by @Simon de Vlieger_

- **2025-06-18**: GHA: enable the stale action to delete its saved state _by @Tomáš Hozza_

- **2025-06-20**: Post release version bump _by @schutzbot_

- **2025-06-23**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-06-26**: osbuild: drop `+` when doing `QEMU_LOG=unimp` _by @Michael Vogt_

- **2025-06-26**: schutzfile: Update snapshots to 20250626 _by @schutzbot_

- **2025-06-27**: tests/CI: Upgrade rhel 9.5 GA to 9.6 GA and add 10.0 GA _by @Tom Koscielniak_

- **2025-06-30**: stages/ovf: reformat _by @Simon de Vlieger_

- **2025-06-30**: stages/ovf: write virtualbox _by @Simon de Vlieger_

- **2025-06-30**: stages/ovf: vmware's ostype as option _by @Simon de Vlieger_

- **2025-06-30**: stages/ovf: virtualbox's ostype as option _by @Simon de Vlieger_

- **2025-06-30**: stages/ovf: allow setting mac address for vbox _by @Simon de Vlieger_

- **2025-06-30**: tests/CI: Fix RHEL 10 mock config creation and repo URLs _by @Tom Koscielniak_


## 2025-07 (31 commits)

- **2025-07-01**: stage/ovf: additional schema tests _by @Simon de Vlieger_

- **2025-07-01**: stage/ovf: mac address pattern _by @Simon de Vlieger_

- **2025-07-01**: stages/ovf: test vbox_mac_address _by @Simon de Vlieger_

- **2025-07-02**: Post release version bump _by @schutzbot_

- **2025-07-02**: stages/dnf4.versionlock: respect SOURCE_DATE_EPOCH _by @Achilleas Koutsou_

- **2025-07-02**: stages/test: add dnf4.versionlock file format check _by @Achilleas Koutsou_

- **2025-07-03**: add ssh_pwauth  to org.osbuild.cloud-init _by @Leonardo Rossetti_

- **2025-07-04**: tools: new script: update-test-manifests _by @Achilleas Koutsou_

- **2025-07-04**: test/data/manifests: fix module-platform-id _by @Achilleas Koutsou_

- **2025-07-04**: test/data: update test manifests _by @Achilleas Koutsou_

- **2025-07-07**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-07-07**: Post release version bump _by @schutzbot_

- **2025-07-10**: stages/vagrant: allow configuring synced folders _by @Simon de Vlieger_

- **2025-07-11**: stages/tar: add --numeric-owner option _by @Achilleas Koutsou_

- **2025-07-14**: live-artifacts: read os name from /usr/lib/os-release _by @Bipin B Narayan_

- **2025-07-15**: Post release version bump _by @schutzbot_

- **2025-07-17**: stages/ignition: parametrize the path to boot _by @jbtrystram_

- **2025-07-21**: stages/bootc.install-to-filesystem: parametrize stateroot value _by @jbtrystram_

- **2025-07-21**: stages/bootc.install: make boot and root mount spec customizable _by @jbtrystram_

- **2025-07-21**: org.osbuild.grub2.iso: Add support for optional fips menu _by @Brian C. Lane_

- **2025-07-21**: org.osbuild.grub2.iso.legacy: Add support for optional fips menu _by @Brian C. Lane_

- **2025-07-22**: readme: add missing deps and local dev section _by @Lukas Zapletal_

- **2025-07-22**: monitor: fix duration calculation _by @Lukas Zapletal_

- **2025-07-22**: monitor: add duration to JSON logger _by @Lukas Zapletal_

- **2025-07-22**: org.osbuild.isolinux: Add support for optional fips menu _by @Brian C. Lane_

- **2025-07-22**: org.osbuild.grub2.iso: Add support for default menu selection _by @Brian C. Lane_

- **2025-07-22**: org.osbuild.grub2.iso.legacy: Add support for default menu selection _by @Brian C. Lane_

- **2025-07-24**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-07-28**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-07-30**: Post release version bump _by @schutzbot_

- **2025-07-30**: schutzfile: Update snapshots to 20250730 _by @schutzbot_


## 2025-08 (15 commits)

- **2025-08-04**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-08-11**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-08-13**: Post release version bump _by @schutzbot_

- **2025-08-15**: schutzfile: Update snapshots to 20250815 _by @schutzbot_

- **2025-08-18**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-08-18**: stages: extend test_bootc_install_to_fs test for new options [#2152] _by @Michael Vogt_

- **2025-08-20**: stages/coreos.live-artifacts: rework volume ID handling _by @Jonathan Lebon_

- **2025-08-21**: spec: buildrequire setuptools _by @Simon de Vlieger_

- **2025-08-24**: docs: add manifest guide _by @Achilleas Koutsou_

- **2025-08-25**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-08-25**: schutzfile: Update snapshots to 20250825 _by @schutzbot_

- **2025-08-27**: Post release version bump _by @schutzbot_

- **2025-08-27**: github: merge CODEOWNERS files _by @Achilleas Koutsou_

- **2025-08-27**: github: avoid single person code owners _by @Achilleas Koutsou_

- **2025-08-30**: schutzfile: Update snapshots to 20250830 _by @schutzbot_


## 2025-09 (29 commits)

- **2025-09-01**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-09-01**: schutzfile: Update snapshots to 20250901 _by @schutzbot_

- **2025-09-02**: gitlab: build RPMs for Fedora 43 _by @Achilleas Koutsou_

- **2025-09-02**: lorax-script: Fix metadata 'libdir' entry _by @Brian C. Lane_

- **2025-09-08**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-09-09**: osbuild-mpp: Automatically add extended partition as needed for MBR (#2184) [#2184] _by @Alexander Larsson_

- **2025-09-10**: Post release version bump _by @schutzbot_

- **2025-09-11**: buildroot: Use bind mounts instead of mknod for devices _by @Alexander Larsson_

- **2025-09-11**: remoteloop: Lazily initialize the loop control _by @Alexander Larsson_

- **2025-09-11**: loop: Don't use mknod if possible, instead bind-mount host devices _by @Alexander Larsson_

- **2025-09-12**: stages/systemd-repart: introduce systemd-repart _by @Simon de Vlieger_

- **2025-09-12**: Added new stages for using systemd-sysusers _by @Michael Engel_

- **2025-09-15**: schutzfile: Update snapshots to 20250915 _by @schutzbot_

- **2025-09-15**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-09-16**: selinux: Add osbuild_container_t domain for using osbuild in a container _by @Alexander Larsson_

- **2025-09-19**: osbuild: handle exception from the _message() in BaseAPI() _by @Michael Vogt_

- **2025-09-19**: schema/metadata: `exports` ⭐ _by @Simon de Vlieger_

- **2025-09-22**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-09-22**: org.osbuild.treeinfo: new stage to create .treeinfo files _by @Lukas Zapletal_

- **2025-09-23**: osbuild: add/use new `api.get_exception_from_msg()` helper _by @Michael Vogt_

- **2025-09-24**: Post release version bump _by @schutzbot_

- **2025-09-24**: stages: add `efi_src_dir` config to grub2.iso stage _by @Michael Vogt_

- **2025-09-25**: Schutzbot: bump terraform ref _by @Tomáš Hozza_

- **2025-09-25**: CI: start building RPMs on RHEL 9.8 and 10.2 nightly _by @Tomáš Hozza_

- **2025-09-25**: CI: run manifests test on RHEL 9.8 and 10.2 nightly _by @Tomáš Hozza_

- **2025-09-25**: Schutzfile: add RHEL 9.8 and 10.2 nightly repo definitions _by @Tomáš Hozza_

- **2025-09-26**: Revert "stages: add `efi_src_dir` config to grub2.iso stage" _by @Michael Vogt_

- **2025-09-29**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-09-29**: osbuild: if Loop.mknod() cannot bind mount fallback to mknod _by @Michael Vogt_


## 2025-10 (50 commits)

- **2025-10-01**: schutzfile: Update snapshots to 20251001 _by @schutzbot_

- **2025-10-07**: docs: document `--cache` flag _by @Florian Schüller_

- **2025-10-07**: docs: document `--quiet, -q` flag _by @Florian Schüller_

- **2025-10-07**: monitor: collect metadata alongside the result of a stage _by @Sanne Raymaekers_

- **2025-10-08**: Post release version bump _by @schutzbot_

- **2025-10-09**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-10-09**: squashfs: Add optional source path _by @Brian C. Lane_

- **2025-10-09**: erofs: Add optional source path _by @Brian C. Lane_

- **2025-10-10**: util/containers.py: add container_mount() functionality _by @Dusty Mabe_

- **2025-10-10**: util/containers.py: rename variable _by @Dusty Mabe_

- **2025-10-13**: stages/dracut.conf: `remove_items` _by @Simon de Vlieger_

- **2025-10-15**: schutzbot/mockbuild: use the global AWS credentials _by @Ondřej Budai_

- **2025-10-15**: util/containers.py: drop copy when using containers-storage input _by @Dusty Mabe_

- **2025-10-15**: drop remove_signatures from org.osbuild.container-deploy _by @Dusty Mabe_

- **2025-10-15**: tools/osbuild-mpp: support mpp-resolve for org.osbuild.containers-storage _by @Dusty Mabe_

- **2025-10-17**: fedora-build-v2: Add VM support to the build pipeline _by @Alexander Larsson_

- **2025-10-17**: Add support for running qemu _by @Alexander Larsson_

- **2025-10-20**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-10-20**: stages/dracut: `remove` _by @Simon de Vlieger_

- **2025-10-20**: Don't store ModuleInfo in various objects _by @Alexander Larsson_

- **2025-10-20**: Add support for serializing stages (and related objects) _by @Alexander Larsson_

- **2025-10-21**: DeviceManager: Take tree_path instead of tree _by @Alexander Larsson_

- **2025-10-21**: Rearrange Stage.run() in preparation for VM use _by @Alexander Larsson_

- **2025-10-21**: stages: add new link stage _by @jbtrystram_

- **2025-10-22**: Post release version bump _by @schutzbot_

- **2025-10-22**: ci/gitlab: `*netinst` is unsupported for now _by @Simon de Vlieger_

- **2025-10-22**: ci/gitlab: `*live-installer` is unsupported _by @Simon de Vlieger_

- **2025-10-22**: ci/gitlab: `pxe-tar-xz` is unsupported _by @Simon de Vlieger_

- **2025-10-22**: ci/gitlab: also ignore `*ova` and `*wsl` _by @Simon de Vlieger_

- **2025-10-22**: ci/gitlab: ignore `*vagrant*` _by @Simon de Vlieger_

- **2025-10-23**: ObjectStore: Some support for accessing object store from VM _by @Alexander Larsson_

- **2025-10-23**: Support running pipeline in a VM _by @Alexander Larsson_

- **2025-10-23**: Update test data _by @Alexander Larsson_

- **2025-10-23**: test/mod: new test file for the util/containers.py library _by @Dusty Mabe_

- **2025-10-27**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-10-28**: stages/tests: add a test for org.osbuild.ln _by @jbtrystram_

- **2025-10-28**: schutzbot: update terraform ID _by @Achilleas Koutsou_

- **2025-10-30**: osbuild/solver: add data classes representing the API responses _by @Tomáš Hozza_

- **2025-10-30**: tools/test/depsolve: make test_depsolve_result_api work with DNF4 _by @Tomáš Hozza_

- **2025-10-30**: osbuild/solver/dnf5.py: include empty "modules" object for depsolve _by @Tomáš Hozza_

- **2025-10-30**: tools/test/depsolve: check "sbom" property in the depsolve result API _by @Tomáš Hozza_

- **2025-10-30**: tools/test/depsolve: merge depsolve() API test into test_depsolve() _by @Tomáš Hozza_

- **2025-10-30**: tools/test/depsolve: move assert_depsolve_api_v1_response() _by @Tomáš Hozza_

- **2025-10-30**: tools/test/depsolve: use response check helper in all depsolve tests _by @Tomáš Hozza_

- **2025-10-30**: tools/test/depsolve: merge test_depsolve_no_repos() into depsolve test _by @Tomáš Hozza_

- **2025-10-30**: tools/test/depsolve: add common check for dump() v1 API _by @Tomáš Hozza_

- **2025-10-30**: tools/test/depsolve: add common check for dump() v1 API _by @Tomáš Hozza_

- **2025-10-31**: osbuild/solver/dnf5: keep some request properties in the Solver object _by @Tomáš Hozza_

- **2025-10-31**: osbuild/solver/dnf: keep some request properties in the Solver object _by @Tomáš Hozza_

- **2025-10-31**: Stages: remove org.osbuild.dnf*.sbom.spdx _by @Tomáš Hozza_


## 2025-11 (74 commits)

- **2025-11-03**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-11-04**: osbuild/solver/api: bootstrap versioned Solver API _by @Tomáš Hozza_

- **2025-11-04**: tools/osbuild-depsolve-dnf: remove unused function _by @Tomáš Hozza_

- **2025-11-04**: tools/osbuild-depsolve-dnf: simplify cache dir handling _by @Tomáš Hozza_

- **2025-11-05**: Post release version bump _by @schutzbot_

- **2025-11-05**: osbuild/solver/dnf5: use Solver API serializers for responses _by @Tomáš Hozza_

- **2025-11-05**: osbuild/solver/dnf: use Solver API serializers for responses _by @Tomáš Hozza_

- **2025-11-05**: tools/osbuild-depsolve-dnf: print error 'traceback' if included _by @Tomáš Hozza_

- **2025-11-05**: osbuild/solver/dnf5: add transformation from DNF to model types _by @Tomáš Hozza_

- **2025-11-05**: osbuild/solver/dnf: add transformation from DNF to model types _by @Tomáš Hozza_

- **2025-11-07**: Add rhivos runner _by @Martin Perina_

- **2025-11-07**: Test: move 'repo_servers' fixture to project root conftest.py _by @Tomáš Hozza_

- **2025-11-07**: Test: add solver implementations unit tests _by @Tomáš Hozza_

- **2025-11-07**: osbuild/testutil/dnf*: accept list of servers in depsolve_pkgset() _by @Tomáš Hozza_

- **2025-11-10**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-11-10**: osbuild/testutil/dnf*: set the repo name _by @Tomáš Hozza_

- **2025-11-10**: .gitlab-ci.yml: adjust unsupported img types for manifest tests _by @Tomáš Hozza_

- **2025-11-11**: mockbuild: revert EL10 and bug workarounds _by @Achilleas Koutsou_

- **2025-11-11**: mockbuild: upgrade openssl-libs _by @Achilleas Koutsou_

- **2025-11-11**: mockbuild: explicitly install mock-core-configs _by @Achilleas Koutsou_

- **2025-11-11**: osbuild/solver: add data classes for Solver API request _by @Tomáš Hozza_

- **2025-11-12**: stages/mkfs.xfs: support setting agcount _by @Dusty Mabe_

- **2025-11-12**: stages/mkfs.fat: update description for fat-size _by @Dusty Mabe_

- **2025-11-12**: org.osbuild.kickstart: rewrite mutual exclusion key schema _by @Ondřej Budai_

- **2025-11-12**: org.osbuild.kickstart: add bootc support _by @Ondřej Budai_

- **2025-11-12**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-11-13**: Test: move 'assert_object_equal()' to test/mod.conftest.py _by @Tomáš Hozza_

- **2025-11-13**: osbuild/solver/api: add V1 parser for the Solver request _by @Tomáš Hozza_

- **2025-11-13**: tools/test/depsolve: add test case for invalid requests _by @Tomáš Hozza_

- **2025-11-13**: tools/osbuild-depsolve-dnf: use Solver API request classes and parser _by @Tomáš Hozza_

- **2025-11-13**: osbuild/solver: move exceptions to a separate module _by @Tomáš Hozza_

- **2025-11-13**: osbuild/solver: add response serialization helpers to SolverBase _by @Tomáš Hozza_

- **2025-11-13**: ostree: Add default_boot_path helper function _by @Brian C. Lane_

- **2025-11-13**: ostree.grub2 update template with boot path _by @Brian C. Lane_

- **2025-11-14**: monitor: add module options to JSON logger _by @Albert Esteve_

- **2025-11-14**: osbuild/solver/dnf.py: raise RepoError when parsing repo config _by @Tomáš Hozza_

- **2025-11-14**: ghaction/release: Pass Slack bot token instead of webhook _by @Simon Steinbeiss_

- **2025-11-14**: ghaction/release: Pass Slack bot token instead of webhook _by @Simon Steinbeiss_

- **2025-11-14**: Many: add notes about what to remove with the Solver V1 API _by @Tomáš Hozza_

- **2025-11-14**: .gitlab-ci.yml: use new 10.1 ga runners _by @Sanne Raymaekers_

- **2025-11-15**: test/cases: introduce utils.py with shared test code _by @Tomáš Hozza_

- **2025-11-15**: test/cases: add images-depsolve-dnf-tests _by @Tomáš Hozza_

- **2025-11-15**: osbuild/solver/api/v1: parse only arguments relevant to the command _by @Tomáš Hozza_

- **2025-11-15**: GHA: run test/cases/images-depsolve-dnf-tests _by @Tomáš Hozza_

- **2025-11-17**: ci: remove testing on Fedora 41 (EOL) _by @Achilleas Koutsou_

- **2025-11-17**: github: update osbuild-ci container _by @Achilleas Koutsou_

- **2025-11-19**: Post release version bump _by @schutzbot_

- **2025-11-19**: sources: add quoting to librepos "path" component _by @Michael Vogt_

- **2025-11-20**: osbuild/solver/request: allow empty pkg specs in depsolve transaction _by @Tomáš Hozza_

- **2025-11-21**: manifest-tests-install-deps: make unzip quiet _by @Ondřej Budai_

- **2025-11-24**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-11-24**: osbuild/solver: remove unnecessary conditional import _by @Tomáš Hozza_

- **2025-11-24**: osbuild/solver: don't repeat the same string literal twice _by @Tomáš Hozza_

- **2025-11-24**: tools/osbuild-depsolve-dnf: merge solve()'s try-except blocks _by @Tomáš Hozza_

- **2025-11-24**: osbuild/solver: add InvalidAPIVersionError for API parsing errors _by @Tomáš Hozza_

- **2025-11-24**: osbuild/solver/api/v1: simplify request parsing _by @Tomáš Hozza_

- **2025-11-25**: github: free disk space before running unit tests _by @Ondřej Budai_

- **2025-11-26**: osbuild/solver/model: add __lt__ method to Package _by @Tomáš Hozza_

- **2025-11-26**: osbuild/solver/api: serializer functions accept command result classes _by @Tomáš Hozza_

- **2025-11-26**: osbuild/solver: return domain objects from command methods _by @Tomáš Hozza_

- **2025-11-26**: osbuild/solver/api: all serializers expect Solver name as an argument _by @Tomáš Hozza_

- **2025-11-26**: osbuild/solver: include Repositories in the dump and search results _by @Tomáš Hozza_

- **2025-11-26**: osbuild/solver: always sort depsolve result package list _by @Tomáš Hozza_

- **2025-11-26**: osbuild/solver: make Solver completely unaware of any external API _by @Tomáš Hozza_

- **2025-11-27**: osbuild/solver/dnf5: set repo name to repo ID if no name is provided _by @Tomáš Hozza_

- **2025-11-27**: osbuild/solver: always sort depsolve result repo list by repo ID _by @Tomáš Hozza_

- **2025-11-27**: test_solver_implementations: add parity tests for dump/search/depsolve _by @Tomáš Hozza_

- **2025-11-27**: osbuild/solver/model: add data classes for Solver command results _by @Tomáš Hozza_

- **2025-11-27**: test/mod/test_solver_depsolve: test that result packages are sorted _by @Tomáš Hozza_

- **2025-11-27**: osbuild/solver/dnf5: move class variable to the top of the definition _by @Tomáš Hozza_

- **2025-11-27**: osbuild/solver: DepsolveResult contains all transactions results _by @Tomáš Hozza_

- **2025-11-28**: runner: add new `minimal_passwd()` helper and use in linux _by @Michael Vogt_

- **2025-11-28**: osbuild/solver/api: remove type hints from API response serializers _by @Tomáš Hozza_

- **2025-11-28**: solver/api: add V2 API with complete package metadata [#2055] ⭐ _by @Tomáš Hozza_


## 2025-12 (63 commits)

- **2025-12-01**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-12-02**: stages/kickstart: support containers-storage transport _by @Achilleas Koutsou_

- **2025-12-02**: util/rhsm.py: make osbuild podman rhsm secrets compatible _by @Lukas Zapletal_

- **2025-12-02**: util/rhsm.py: improve comment for get_consumer_secrets _by @Lukas Zapletal_

- **2025-12-02**: util/rhsm.py: fix container compatibility for Insights _by @Lukas Zapletal_

- **2025-12-02**: stages/ostree.aleph: don't add docker:// to the imgref for ref _by @Dusty Mabe_

- **2025-12-03**: lorax: Move replace and rglob into replace module _by @Brian C. Lane_

- **2025-12-03**: ostree.grub2: Use replace from util.replace _by @Brian C. Lane_

- **2025-12-03**: stages: extend to find EFI under `usr/lib/efi` _by @Huijing Hei_

- **2025-12-03**: Post release version bump _by @schutzbot_

- **2025-12-03**: stages/ostree.deploy.container: rework examples into proper list _by @Dusty Mabe_

- **2025-12-03**: ostree.config: Add some tests _by @Brian C. Lane_

- **2025-12-04**: stages/ostree.{aleph,deploy.container}: suport more imgref formats _by @Dusty Mabe_

- **2025-12-04**: stages/xorrisofs: allow setting more fields _by @Simon de Vlieger_

- **2025-12-04**: stages/ostree.aleph: add more logic for querying image meta _by @Dusty Mabe_

- **2025-12-05**: test: expand unit test coverage for osbuild/util/rhsm.py _by @Tomáš Hozza_

- **2025-12-05**: in-vm: Mount osbuild python path on /mnt and libdir separately _by @Alexander Larsson_

- **2025-12-05**: in-vm: Pass -cpu host to qemu _by @Alexander Larsson_

- **2025-12-05**: in-vm: Fix aarch64 support _by @Alexander Larsson_

- **2025-12-05**: in-vm: Fix the selection of the serial console to serve on _by @Alexander Larsson_

- **2025-12-05**: specfile: Ensure vm.py is executable _by @Alexander Larsson_

- **2025-12-05**: osbuild/solver/model: add 'rhsm' option to Repository _by @Tomáš Hozza_

- **2025-12-05**: ostree.grub2: ostree requires leading / _by @Brian C. Lane_

- **2025-12-08**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-12-09**: stages/xorrisofs: widen application id _by @Simon de Vlieger_

- **2025-12-10**: osbuild/util/rhsm: make Subscriptions.get_secrets() take list of URLs _by @Tomáš Hozza_

- **2025-12-10**: osbuild/solver: make SolverBase handle 'rhsm' flag in repo config _by @Tomáš Hozza_

- **2025-12-11**: chroot: If we're unable to mount devtmpfs, bindmount host /dev _by @Alexander Larsson_

- **2025-12-12**: osbuild/solver: replace request.RepositoryConfig with model.Repository _by @Tomáš Hozza_

- **2025-12-12**: osbuild/solver/model: make Repository support API request use case _by @Tomáš Hozza_

- **2025-12-12**: ci: skip server and cloud _by @Simon de Vlieger_

- **2025-12-12**: test/mod/solver_depsolve: fix variable shadowing _by @Tomáš Hozza_

- **2025-12-12**: osbuild/solver/dnf*: mark RHSM repos correctly in commands results _by @Tomáš Hozza_

- **2025-12-12**: osbuild/solver/dnf*: set all model.Repository fields _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: extract _run_solver() helper from req functions _by @Tomáš Hozza_

- **2025-12-15**: Schutzfile: Update images dependency ref to latest _by @schutzbot_

- **2025-12-15**: tools/test/depsolve: rename V1 functions with _v1 suffix _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: add V2 repo config generators _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: add V2 request construction functions _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: add V2 package and repository validators _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: add assert_depsolve_api_v2_response validator _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: add dump and search V2 response validators _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: add gen_repo_config_fn parameter to config_combos _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: parametrize depsolve tests for V1/V2 _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: parametrize dump test for V1/V2 _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: parametrize search tests for V1/V2 _by @Tomáš Hozza_

- **2025-12-15**: tools/test/depsolve: add V2-specific invalid request tests _by @Tomáš Hozza_

- **2025-12-15**: GHA: update osbuild-ci* container images _by @Tomáš Hozza_

- **2025-12-15**: Many: update mypy to 1.19.0 and fix new issues _by @Tomáš Hozza_

- **2025-12-15**: tox.ini: update pylint requirement to the latest release _by @Tomáš Hozza_

- **2025-12-15**: osbuild/meta: silence pylint false positive _by @Tomáš Hozza_

- **2025-12-16**: runners: set up sequoia on RHEL _by @Simon de Vlieger_

- **2025-12-16**: GHA: add workflow to update osbuild-ci container image references _by @Tomáš Hozza_

- **2025-12-16**: tox.ini: lint also files in schutzbot/ directory _by @Tomáš Hozza_

- **2025-12-17**: Post release version bump _by @schutzbot_

- **2025-12-17**: CI: Update osbuild-ci container images _by @schutzbot_

- **2025-12-17**: osbuild/solver/model: add ValidatedModel for runtime type validation _by @Tomáš Hozza_

- **2025-12-19**: stages/rpm: add option to ignore key import errors _by @Ondřej Budai_

- **2025-12-19**: stages/rpm: ignore key import errors _by @Ondřej Budai_

- **2025-12-19**: Schutzfile: update images to latest _by @Ondřej Budai_

- **2025-12-19**: Update test manifests _by @Alexander Larsson_

- **2025-12-19**: monitor: deep copy stage options in JSONSeqMonitor _by @Achilleas Koutsou_

- **2025-12-19**: monitor: deep copy stage options in JSONSeqMonitor _by @Achilleas Koutsou_
