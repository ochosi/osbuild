# Production Scale Timeline

**Period**: 2023-01-01 to 2023-12-31

**Description**: RHEL integration and performance optimization


**Total Commits**: 431


## 2023-01 (16 commits)

- **2023-01-02**: stages/rhsm.facts: create facts file in /etc _by @Achilleas Koutsou_

- **2023-01-02**: test: update rhsm.facts diff _by @Achilleas Koutsou_

- **2023-01-04**: Post release version bump _by @schutzbot_

- **2023-01-12**: osbuild.spec: migrate the license field to SPDX _by @Ondřej Budai_

- **2023-01-12**: sources/ostree: fix quotation marks in mTLS remote options _by @Sanne Raymaekers_

- **2023-01-16**: stages/mkdir: explicitly set mode using `os.chmod` _by @Tomáš Hozza_

- **2023-01-16**: stages/mkdir: add `exist_ok` option to not fail if directory exists _by @Tomáš Hozza_

- **2023-01-17**: schutzbot/deploy.sh: don't install `osbuild-composer-tests` _by @Tomáš Hozza_

- **2023-01-18**: Post release version bump _by @schutzbot_

- **2023-01-18**: schutzbot: remove Christian's ssh key _by @Tomáš Hozza_

- **2023-01-18**: schutzbot: add thozza's ssh key _by @Tomáš Hozza_

- **2023-01-20**: Revert "stages/mkdir: explicitly set mode using `os.chmod`" _by @Tomáš Hozza_

- **2023-01-20**: stages/mkdir: enhance stage documentation _by @Tomáš Hozza_

- **2023-01-20**: Post release version bump _by @schutzbot_

- **2023-01-25**: mounts: accept more mount options _by @Thomas Lavocat_

- **2023-01-30**: mounts: add a default value for readonly _by @Thomas Lavocat_


## 2023-02 (20 commits)

- **2023-02-06**: stages/squashfs: add support for zstd compression _by @Ondřej Budai_

- **2023-02-06**: test/data: introduce UKI also for CentOS Stream _by @Ondřej Budai_

- **2023-02-06**: Add org.osbuild.chown stage _by @Tomáš Hozza_

- **2023-02-06**: stages/oscap.remediation: Properly utilize offline capabilities _by @Evgeny Kolesnikov_

- **2023-02-07**: Post release version bump _by @schutzbot_

- **2023-02-07**: stages: add shell.init stage _by @Achilleas Koutsou_

- **2023-02-07**: test: add unit test for org.osbuild.shell.init _by @Achilleas Koutsou_

- **2023-02-09**: mounts: add possiblity to use norecovery with ro _by @Thomas Lavocat_

- **2023-02-14**: stages/shell.init: add pattern for env var names _by @Achilleas Koutsou_

- **2023-02-15**: Post release version bump _by @schutzbot_

- **2023-02-15**: stages/shell.init: add top-level files property _by @Achilleas Koutsou_

- **2023-02-15**: stages/shell.init: restrict filename pattern _by @Achilleas Koutsou_

- **2023-02-15**: stages/copy: add option to remove destination before copying _by @Tomáš Hozza_

- **2023-02-15**: ci: update manifest tests _by @Thomas Lavocat_

- **2023-02-16**: pkg: osbuild should depend on skopeo _by @Thomas Lavocat_

- **2023-02-16**: ci: update terraform reference _by @Thomas Lavocat_

- **2023-02-17**: org.osbuild.rpm: Add some context to rpmkeys failure _by @Brian C. Lane_

- **2023-02-20**: Post release version bump _by @schutzbot_

- **2023-02-27**: stages/ignition: support multi kargs in network kcmdline _by @Antonio Murdaca_

- **2023-02-27**: Post release version bump _by @schutzbot_


## 2023-03 (31 commits)

- **2023-03-01**: inputs/containers: change archive format to dir _by @Achilleas Koutsou_

- **2023-03-01**: inputs/containers: change archive format to dir _by @Achilleas Koutsou_

- **2023-03-02**: sources/skopeo: fix comment typo _by @Achilleas Koutsou_

- **2023-03-02**: sources/skopeo: fix comment typo _by @Achilleas Koutsou_

- **2023-03-03**: loop: use LOOP_CONFIGURE instead of LOOP_SET_FD _by @Thomas Lavocat_

- **2023-03-09**: sources/skopeo: change local container format ⭐ _by @Achilleas Koutsou_

- **2023-03-09**: sources/skopeo: change local container format ⭐ _by @Achilleas Koutsou_

- **2023-03-14**: osbuild-mpp: extract is_manifest_list() function _by @Achilleas Koutsou_

- **2023-03-14**: osbuild-mpp: extract is_manifest_list() function _by @Achilleas Koutsou_

- **2023-03-15**: stages/lorax-script: add missing default basearch to the schema _by @Ondřej Budai_

- **2023-03-15**: stages/lorax-script: add missing type of path to the schema _by @Ondřej Budai_

- **2023-03-15**: stages: add ovf stage _by @Sanne Raymaekers_

- **2023-03-16**: sources: add org.osbuild.skopeo-index source _by @Achilleas Koutsou_

- **2023-03-16**: sources: add org.osbuild.skopeo-index source _by @Achilleas Koutsou_

- **2023-03-16**: stages/skopeo: add manifest-lists input _by @Achilleas Koutsou_

- **2023-03-16**: stages/skopeo: add manifest-lists input _by @Achilleas Koutsou_

- **2023-03-16**: stages/skopeo: merge manifest into image directory _by @Achilleas Koutsou_

- **2023-03-16**: stages/skopeo: merge manifest into image directory _by @Achilleas Koutsou_

- **2023-03-20**: schutzfile: update manifest-db ref 2023-03-20 _by @SchutzBot_

- **2023-03-20**: test: this test requires to be able to bindmount _by @Simon de Vlieger_

- **2023-03-20**: tox: add tox _by @Simon de Vlieger_

- **2023-03-20**: lint: provide bandit configuration _by @Simon de Vlieger_

- **2023-03-21**: rpmbuild: build on fedora-38 _by @Jakub Rusz_

- **2023-03-21**: stage/systemd.preset: be able to write a preset file _by @Simon de Vlieger_

- **2023-03-24**: ci: remove codecov _by @Simon de Vlieger_

- **2023-03-27**: test: add manifest-list test for skopeo stage _by @Achilleas Koutsou_

- **2023-03-27**: test: add manifest-list test for skopeo stage _by @Achilleas Koutsou_

- **2023-03-27**: tools/osbuild-mpp: resolve manifest lists _by @Achilleas Koutsou_

- **2023-03-27**: tools/osbuild-mpp: resolve manifest lists _by @Achilleas Koutsou_

- **2023-03-28**: CI: update fedora-38 images _by @Jakub Rusz_

- **2023-03-29**: Post release version bump _by @schutzbot_


## 2023-04 (29 commits)

- **2023-04-04**: stages/org.osbuild.ovf: support older python3 versions _by @Sanne Raymaekers_

- **2023-04-04**: .gitlab-ci: use RHEL 87/91 GA in rpmbuild and ostree test stages _by @Sanne Raymaekers_

- **2023-04-04**: stages: add new zstd stage _by @Antonio Murdaca_

- **2023-04-04**: stages/org.osbuild.wsl.conf: add stage to configure WSL settings _by @Sanne Raymaekers_

- **2023-04-04**: test/data/stages: add wsl.conf test _by @Sanne Raymaekers_

- **2023-04-04**: .gitlab-ci: remove RHEL 8.6/9.0 ga runners _by @Sanne Raymaekers_

- **2023-04-05**: .gitlab-ci: drop fedora-35 _by @Sanne Raymaekers_

- **2023-04-06**: Test: run all tests from test/run in CI _by @Tomáš Hozza_

- **2023-04-06**: Test: handle non-existence of `/run/osbuild` in test/run/test_mount.py _by @Tomáš Hozza_

- **2023-04-06**: Test: make run/test_mount.py not depend on installed osbuild _by @Tomáš Hozza_

- **2023-04-11**: Test: use osbuild-ci container with dosfstools _by @Tomáš Hozza_

- **2023-04-11**: Fix errors reported by new version of mypy _by @Tomáš Hozza_

- **2023-04-11**: CI: use latest `osbuild-ci` container when regenerating test data _by @Tomáš Hozza_

- **2023-04-11**: CI: delete duplicate source code check from GitHub action _by @Tomáš Hozza_

- **2023-04-12**: Post release version bump _by @schutzbot_

- **2023-04-17**: Test: port assembler tests from unittest to pytest _by @Tomáš Hozza_

- **2023-04-17**: Test: add ability to skip tests for unsupported file-systems _by @Tomáš Hozza_

- **2023-04-20**: Test/assemblers/assertImageFile: don't set default argument values _by @Tomáš Hozza_

- **2023-04-21**: Good bye Lars and David 😢 _by @Tomáš Hozza_

- **2023-04-24**: CI: set up team SSH keys in `before_script`, not `deploy.sh` _by @Tomáš Hozza_

- **2023-04-24**: mockbuild.sh: use dnf to install local package, not rpm _by @Tomáš Hozza_

- **2023-04-25**: Don't use `capture_output=True` with `subprocess.run()` _by @Tomáš Hozza_

- **2023-04-25**: README: update required Python version to 3.6 _by @Tomáš Hozza_

- **2023-04-25**: Don't use `directory` argument with SimpleHTTPRequestHandler constructor _by @Tomáš Hozza_

- **2023-04-25**: tools/osbuild-mpp: mpp-define-image sfdisk attrs _by @Eric Chanudet_

- **2023-04-26**: Post release version bump _by @schutzbot_

- **2023-04-26**: Test: some tests depending on rpm-ostree were not checking its presence _by @Tomáš Hozza_

- **2023-04-26**: tools/tree-diff: don't pass file descriptor to `os.scandir()` _by @Tomáš Hozza_

- **2023-04-27**: stages/sfdisk: support changing GPT partition attribute bits _by @Eric Chanudet_


## 2023-05 (31 commits)

- **2023-05-02**: stages/yum.repo: add `sslverify` field _by @Gianluca Zuccarelli_

- **2023-05-02**: osbuild/loop: fix typo _by @Thomas Lavocat_

- **2023-05-02**: Add support for using librepo to download packages _by @Brian C. Lane_

- **2023-05-03**: Update terraform SHA _by @Jakub Rusz_

- **2023-05-03**: Start building osbuild on RHEL 8.9 and 9.3 nightly _by @Alexander Todorov_

- **2023-05-04**: Also test on RHEL 8.9 and 9.3 nightly _by @Alexander Todorov_

- **2023-05-05**: test: Add metalink test for org.osbuild.librepo _by @Brian C. Lane_

- **2023-05-05**: test: Add mirrorlist test for org.osbuild.librepo _by @Brian C. Lane_

- **2023-05-05**: test: Add baseurl test for org.osbuild.librepo _by @Brian C. Lane_

- **2023-05-06**: readme: mention matrix, redo headings _by @Simon de Vlieger_

- **2023-05-08**: stages/org.osbuild.ovf: support older python3 versions _by @Sanne Raymaekers_

- **2023-05-10**: Post release version bump _by @schutzbot_

- **2023-05-10**: runners: add fedora-38 specific logic _by @Michael Ho_

- **2023-05-15**: stages/isolinux: default list _by @Simon de Vlieger_

- **2023-05-15**: org.osbuild.mkfs.ext4: Add verity option to _by @Alexander Larsson_

- **2023-05-17**: stage: add a livesys stage _by @Simon de Vlieger_

- **2023-05-18**: org.osbuild.mkfs.btrfs: add support for -m argument _by @Ondřej Budai_

- **2023-05-18**: mounts/org.osbuild.btrfs: add support for mounting subvolumes _by @Ondřej Budai_

- **2023-05-18**: stages: add org.osbuild.btrfs.subvol _by @Ondřej Budai_

- **2023-05-20**: schutzfile: update manifest-db ref 2023-05-20 _by @SchutzBot_

- **2023-05-23**: ci/parallelization: manifest tests run in parallel _by @Thomas Lavocat_

- **2023-05-24**: Post release version bump _by @schutzbot_

- **2023-05-24**: test/sgdisk: delete `sectorsize` from expected data if not in output _by @Tomáš Hozza_

- **2023-05-24**: test/parted: delete `sectorsize` from expected data if not in output _by @Tomáš Hozza_

- **2023-05-25**: stages/sgdisk: option to not quote partition names passed to sgdisk _by @Tomáš Hozza_

- **2023-05-25**: test: add unit test for `sfdisk` stage _by @Tomáš Hozza_

- **2023-05-25**: Spec: use %forgeautosetup macro in %prep phase _by @Tomáš Hozza_

- **2023-05-29**: test/stages: add helper function for testing partitioning stages _by @Tomáš Hozza_

- **2023-05-29**: mockbuild.sh: retry dnf install up to 5 times _by @Tomáš Hozza_

- **2023-05-31**: readme: remove IRC mention _by @Simon de Vlieger_

- **2023-05-31**: stage: anaconda, allow access to more config _by @Simon de Vlieger_


## 2023-06 (14 commits)

- **2023-06-05**: schutzfile: update manifest-db ref 2023-06-05 _by @SchutzBot_

- **2023-06-07**: Post release version bump _by @schutzbot_

- **2023-06-12**: test: Validate the source test manifests _by @Brian C. Lane_

- **2023-06-12**: test: Skip check_moduleinfo for unsupported versions _by @Brian C. Lane_

- **2023-06-16**: mounts/org.osbuild.btrfs: add support for compression _by @Ondřej Budai_

- **2023-06-18**: Restore LOOP_CONFIGURE fallback for kernel < 5.8 [#1253] _by @Michael Hofmann_

- **2023-06-20**: Update manifest-db commit _by @Alexander Todorov_

- **2023-06-20**: Remove runners which are not used in manifest-db upstream _by @Alexander Todorov_

- **2023-06-21**: Post release version bump _by @schutzbot_

- **2023-06-26**: CI variable name has changed, _by @Alexander Todorov_

- **2023-06-26**: inputs: Move arguments for InputService.map to a temporary file _by @Ondřej Budai_

- **2023-06-27**: dnf4.mark: mark packages in DNF state database _by @Simon de Vlieger_

- **2023-06-27**: Post release version bump _by @schutzbot_

- **2023-06-30**: stages: add openscap autotailor stage _by @Gianluca Zuccarelli_


## 2023-07 (37 commits)

- **2023-07-04**: runners: Asahi Fedora Remix to Fedora Asahi Remix _by @Eric Curtin_

- **2023-07-10**: stages/rpm: set machine-id to 444 _by @Ondřej Budai_

- **2023-07-11**: Add org.osbuild.experimental.ostree.config stage with composefs option _by @Alexander Larsson_

- **2023-07-11**: org.osbuild.ostree.sign: Support `ostree sign` to sign commits _by @Alexander Larsson_

- **2023-07-11**: Add org.osbuild.ostree.genkey stage _by @Alexander Larsson_

- **2023-07-11**: Add org.osbuild.ostree.post-copy stage _by @Alexander Larsson_

- **2023-07-12**: .gitlab-ci.yml: Run rpmbuild for Fedora 39 _by @Brian C. Lane_

- **2023-07-13**: stages/sysconfig: add `livesys` support _by @Simon de Vlieger_

- **2023-07-13**: stages/sysconfig: add `desktop` support _by @Simon de Vlieger_

- **2023-07-13**: test: update test for sysconfig _by @Simon de Vlieger_

- **2023-07-13**: terraform: Add f39 runners _by @Brian C. Lane_

- **2023-07-13**: Schutzfile: Add Fedora 39 rawhide repos _by @Brian C. Lane_

- **2023-07-17**: Schutzfile: Fix f38 snapshot references _by @Brian C. Lane_

- **2023-07-18**: osbuild-dev: understand more input formats ⭐ _by @Simon de Vlieger_

- **2023-07-18**: osbuild-dev: include in fedora package _by @Simon de Vlieger_

- **2023-07-18**: osbuild-dev: properly exit and validate manifest _by @Simon de Vlieger_

- **2023-07-18**: osbuild-dev: add `--simple` to diff _by @Simon de Vlieger_

- **2023-07-19**: Post release version bump _by @schutzbot_

- **2023-07-20**: osbuild-dev: use `sys.exit` _by @Simon de Vlieger_

- **2023-07-27**: rename all .mpp.json files to .mpp.yaml _by @Ondřej Budai_

- **2023-07-27**: samples: remove empty el8-ostree-bootiso.json _by @Ondřej Budai_

- **2023-07-27**: manifests: remove vars from fedora-build-v2 _by @Ondřej Budai_

- **2023-07-27**: convert all mpp.yaml files to proper YAML _by @Ondřej Budai_

- **2023-07-27**: manifests: move vars to a separate file _by @Ondřej Budai_

- **2023-07-27**: manifests: factor repositories and gpg keys out _by @Ondřej Budai_

- **2023-07-27**: manifests/fedora-vars: update to fedora 38 _by @Ondřej Budai_

- **2023-07-27**: manifests/fedora-container: update to the new structure _by @Ondřej Budai_

- **2023-07-27**: manifests: fix module_platform_id _by @Ondřej Budai_

- **2023-07-27**: manifests/fedora-ostree-bootiso*: update to the new structure _by @Ondřej Budai_

- **2023-07-27**: manifests/fedora-ostree-container: update to the new structure _by @Ondřej Budai_

- **2023-07-27**: manifests/fedora-ostree-tarball: update to the new structure _by @Ondřej Budai_

- **2023-07-27**: test/data/stages: update to the new structure _by @Ondřej Budai_

- **2023-07-27**: manifests: remove no longer needed f34-build-v2 _by @Ondřej Budai_

- **2023-07-28**: test_stages: allow specifying a whole added directory _by @Ondřej Budai_

- **2023-07-28**: tools: introduce a tool for generating diffs for stage tests _by @Ondřej Budai_

- **2023-07-28**: tools/tree-diff: make its output stable _by @Ondřej Budai_

- **2023-07-28**: test/data/stages: Document the changes to the tests _by @Ondřej Budai_


## 2023-08 (35 commits)

- **2023-08-01**: schutzfile: Update snapshots to 20230801 _by @schutzbot_

- **2023-08-01**: ci: drop some Python versions _by @Simon de Vlieger_

- **2023-08-02**: Post release version bump _by @schutzbot_

- **2023-08-04**: osbuild: `--checkpoint` can now use globs _by @Simon de Vlieger_

- **2023-08-04**: ostree.encapsulate: It's rpm-ostree, not ostree _by @Colin Walters_

- **2023-08-04**: autopep8: Increase aggressive level _by @Brian C. Lane_

- **2023-08-04**: tox: Pin pycodestyle to 2.10.0 _by @Brian C. Lane_

- **2023-08-07**: stages/ostree.encapsulate: use new entrypoint on rpm-ostree >=2023.2 _by @Ondřej Budai_

- **2023-08-07**: manifests/fedora-ostree-native-container: bump max_layers to 4 _by @Ondřej Budai_

- **2023-08-07**: ci: simplify the Python linters _by @Ondřej Budai_

- **2023-08-07**: Makefile: Add a lint target _by @Ondřej Budai_

- **2023-08-07**: test: remove the src module _by @Ondřej Budai_

- **2023-08-07**: autopep8: Update with changes to make autopep8 -a -a -a happy _by @Brian C. Lane_

- **2023-08-08**: stages/systemd:support timer units unit pattern updated to incoporate timer units _by @Sayan Paul_

- **2023-08-08**: stages/systemd:support for  user service dropin systemd unit stage will now be able to add user unit dropin, this is done by adding an additional field:unit-type which is set to system by default. It also adds ability to update the unit config with ConditionPathExists. Relevant testing updated for the new workflow. _by @Sayan Paul_

- **2023-08-09**: terraform: Use new rawhide and new RHEL 9.3 images _by @Brian C. Lane_

- **2023-08-10**: tests: Add a check for valid snapshot urls _by @Brian C. Lane_

- **2023-08-10**: tools: Add helper script to check Schutzfile and gitlab-ci.yml runners _by @Brian C. Lane_

- **2023-08-14**: Update fedora-39 runners and repositories _by @Jakub Rusz_

- **2023-08-14**: Add jrusz ssh key to list of team keys _by @Jakub Rusz_

- **2023-08-15**: schutzfile: Update snapshots to 20230815 _by @schutzbot_

- **2023-08-15**: Remove unused repos as reported by ./tools/check-runners _by @Brian C. Lane_

- **2023-08-16**: Post release version bump _by @schutzbot_

- **2023-08-17**: .gitlab-ci: update RHEL ga runners _by @Sanne Raymaekers_

- **2023-08-17**: schutzbot: unregister test hosts _by @Sanne Raymaekers_

- **2023-08-22**: test/run/boot: migrate to a v2 manifest _by @Ondřej Budai_

- **2023-08-23**: Post release version bump _by @schutzbot_

- **2023-08-23**: samples/fedora-boot-btrfs: convert to use subvolumes _by @Ondřej Budai_

- **2023-08-23**: stages: add ostree.deploy.container stage _by @Luke Yang_

- **2023-08-23**: test/run/stage: cover the btrfs stages _by @Ondřej Budai_

- **2023-08-24**: schutzfile: Update snapshots to 20230824 _by @schutzbot_

- **2023-08-25**: stages/dracut: add dracut omit drivers option _by @Brian Masney_

- **2023-08-28**: tests/ostree-container: Drop hardcoded max layers _by @Colin Walters_

- **2023-08-30**: Post release version bump _by @schutzbot_

- **2023-08-30**: osbuild.ostree.selinux: xref ostree issue for this _by @Colin Walters_


## 2023-09 (28 commits)

- **2023-09-01**: test/data/manifests: add erofs-utils to Fedora buildroot _by @Ondřej Budai_

- **2023-09-01**: stages: add org.osbuild.erofs _by @Ondřej Budai_

- **2023-09-01**: test/run/rpm: convert to v2 manifest _by @Ondřej Budai_

- **2023-09-01**: test/stages/dracut: Update to v2 manifest and F38 _by @Ondřej Budai_

- **2023-09-01**: stages/org.osbuild.keymap: create xorg.conf.d if it doesn't exist _by @Ondřej Budai_

- **2023-09-01**: test/stages/authconfig: Use centos stream 9 as a base _by @Ondřej Budai_

- **2023-09-01**: test/data/stages: convert rest of tests to v2 manifests _by @Ondřej Budai_

- **2023-09-01**: test/run/stages: convert test_selinux to a v2 manifest _by @Ondřej Budai_

- **2023-09-01**: test/run/assemblers: convert to a v2 manifest _by @Ondřej Budai_

- **2023-09-01**: test/data/manifests: remove F34 manifests _by @Ondřej Budai_

- **2023-09-01**: stages/ostree.deploy: drop requirement on rootfs option _by @Dusty Mabe_

- **2023-09-04**: runners: add autosd runner _by @Eric Curtin_

- **2023-09-06**: Actions: add workflow for marking and closing stale issues and PRs _by @Tomáš Hozza_

- **2023-09-13**: Post release version bump _by @schutzbot_

- **2023-09-14**: stages/org.osbuild.users: support multiple SSH keys _by @Michael Ho_

- **2023-09-20**: fix link to developer guide _by @Otto Fowler_

- **2023-09-25**: Consolidate the options setup for mkfs.fat _by @Maxime Ripard_

- **2023-09-25**: Create additional option to setup FS geometry _by @Maxime Ripard_

- **2023-09-25**: osbuild/util: hoist container handling code into util/containers _by @Dusty Mabe_

- **2023-09-26**: osbuild/util: add containers_source helper _by @Dusty Mabe_

- **2023-09-26**: stages/ostree.deploy: switch to v2 schema _by @Dusty Mabe_

- **2023-09-27**: Post release version bump _by @schutzbot_

- **2023-09-28**: Update Fedora 39 x86_64 runner _by @Achilleas Koutsou_

- **2023-09-28**: osbuild/util: hoist ostree code into util/ostree _by @Dusty Mabe_

- **2023-09-29**: stages/ostree.passwd: delete dead code ostree function _by @Dusty Mabe_

- **2023-09-29**: stages/ostree: add deprecation notice/warning _by @Dusty Mabe_

- **2023-09-29**: osbuild/util: create pull_local function in util/ostree _by @Dusty Mabe_

- **2023-09-29**: stages/ostree.deploy: support an ostree input _by @Dusty Mabe_


## 2023-10 (30 commits)

- **2023-10-04**: depsolve: import `dnf-json` _by @Simon de Vlieger_

- **2023-10-04**: test/stages/users: extend to add ssh keys _by @Achilleas Koutsou_

- **2023-10-05**: manifests: add fedora-coreos-container example/test _by @Dusty Mabe_

- **2023-10-06**: stages:oscap.autotailor: add key/value overrides _by @Gianluca Zuccarelli_

- **2023-10-09**: sources/ostree: leverage util/ostree library code _by @Dusty Mabe_

- **2023-10-09**: inputs/ostree: leverage util/ostree library code _by @Dusty Mabe_

- **2023-10-09**: osbuild/util/ostree: create setup_remote function _by @Dusty Mabe_

- **2023-10-09**: tools/osbuild-mpp: add mpp-resolve-ostree-commits helper _by @Dusty Mabe_

- **2023-10-11**: Post release version bump _by @schutzbot_

- **2023-10-11**: tools/osbuild-mpp: Fix empty ostree commit object in deploy stage _by @Luke Yang_

- **2023-10-12**: schutzfile: Update snapshots to 20231012 _by @schutzbot_

- **2023-10-12**: tools/osbuild-mpp: include container tag in default name _by @Dusty Mabe_

- **2023-10-13**: stages/ostree.deploy: add description for commits input _by @Dusty Mabe_

- **2023-10-15**: schutzfile: Update snapshots to 20231015 _by @schutzbot_

- **2023-10-17**: tools/osbuild-mpp: Really fix empty ostree commit object in deploy stage _by @Alexander Larsson_

- **2023-10-18**: test/stages/users: make test data date agnostic _by @Michael Ho_

- **2023-10-19**: manifests/fedora-vars: bump snapshot date _by @Dusty Mabe_

- **2023-10-20**: stages/mkdir: fix its schema ⭐ _by @Ondřej Budai_

- **2023-10-20**: stages/skopeo: document the defaults in the schema _by @Ondřej Budai_

- **2023-10-20**: test: update stage diffs _by @Achilleas Koutsou_

- **2023-10-23**: stages/ostree.deploy: create ostree_commit_deploy function _by @Dusty Mabe_

- **2023-10-24**: objectstore: also mount /etc/containers for "host" buildroot _by @Dusty Mabe_

- **2023-10-25**: Post release version bump _by @schutzbot_

- **2023-10-25**: create org.osbuild.ostree.aleph stage _by @Luke Yang_

- **2023-10-26**: depsolve-dnf: helpful exception for repo _by @Simon de Vlieger_

- **2023-10-26**: depsolve-dnf: enable weak deps selection _by @Simon de Vlieger_

- **2023-10-27**: Add selinux-label-version to the org.osbuild.ostree.commit stage _by @Alexander Larsson_

- **2023-10-30**: Packit: handle only tags without a 'dot' _by @Tomáš Hozza_

- **2023-10-30**: Check: lint Packit configuration as part of CI _by @Tomáš Hozza_

- **2023-10-31**: rpmbuild: build on RHEL-9.4 and RHEL-8.10 _by @Jakub Rusz_


## 2023-11 (99 commits)

- **2023-11-01**: schutzfile: Update snapshots to 20231101 _by @schutzbot_

- **2023-11-01**: stage/copy: fix exception msg when parsing mounts and inputs _by @Tomáš Hozza_

- **2023-11-01**: stages/skopeo: add support for OCI destination _by @Ondřej Budai_

- **2023-11-02**: Switch nightly testing to RHEL-8.10 and RHEL-9.4 _by @Jakub Rusz_

- **2023-11-02**: kickstart: add lang,keyboard,timezone to the supported options _by @Michael Vogt_

- **2023-11-02**: stages: add new unit test for kickstart stage _by @Michael Vogt_

- **2023-11-02**: tests: add kickstart stage test _by @Michael Vogt_

- **2023-11-03**: kickstart: add support for "zerombr","clearpart" _by @Michael Vogt_

- **2023-11-06**: tools: add Fedora 38 runner for OSTree image tests _by @Paweł Poławski_

- **2023-11-06**: osbuild: add new testutil.imports module to help test stages _by @Michael Vogt_

- **2023-11-06**: github(workflows): add stages/test to the CI run too _by @Michael Vogt_

- **2023-11-06**: stages(kickstart): add test for schema validation _by @Michael Vogt_

- **2023-11-07**: stages: add kernel-cmdline.bls-append stage _by @Dusty Mabe_

- **2023-11-07**: tests: add metal output to fedora-coreos-container manifest _by @Dusty Mabe_

- **2023-11-07**: tests: run the `test_stages` category in parallel _by @Michael Vogt_

- **2023-11-07**: stages(kickstart): add unittest test for zerombr/clearpart [#1426] _by @Michael Vogt_

- **2023-11-07**: stages(kickstart): support autopart _by @Michael Vogt_

- **2023-11-08**: Post release version bump _by @schutzbot_

- **2023-11-08**: stages(kickstart): run ksvalidator as part of the tests _by @Michael Vogt_

- **2023-11-08**: stages: add `org.osbuild.update-crypto-policies` stage _by @Miguel Martín_

- **2023-11-09**: stages(kickstart): implement "reboot" option _by @Michael Vogt_

- **2023-11-09**: stages(kickstart): implement "display_mode" option(s) [#1442] _by @Michael Vogt_

- **2023-11-09**: stages(kickstart): ensure no extra options under clearpart _by @Michael Vogt_

- **2023-11-09**: stages(kickstart): ensure test inputs pass schema validation _by @Michael Vogt_

- **2023-11-09**: schutzbot/terraform: aws instance types rework _by @Sanne Raymaekers_

- **2023-11-09**: stages(kickstart): ensure clearpart dict always has an option set _by @Michael Vogt_

- **2023-11-09**: stages(erofs): add tests and fix small bug in options handling _by @Michael Vogt_

- **2023-11-10**: osbuild: testutil provides has_executable _by @Simon de Vlieger_

- **2023-11-10**: stage/test: kickstart test split _by @Simon de Vlieger_

- **2023-11-10**: stages: convert kickstart stage v2 manifest _by @Michael Vogt_

- **2023-11-10**: tests: update diff for authselect stage to use "null" content _by @Michael Vogt_

- **2023-11-10**: tools: add "tools" dir to LINTABLES and fix issues _by @Michael Vogt_

- **2023-11-13**: tests: update test_assemblers.py for f38 changes _by @Michael Vogt_

- **2023-11-13**: test: refresh test/data/manifests/fedora-boot.json _by @Michael Vogt_

- **2023-11-13**: tests: remove lvm2 from the fedora-boot test manifest _by @Michael Vogt_

- **2023-11-13**: docs: update the samples used in osbuild.1.rst _by @Michael Vogt_

- **2023-11-13**: Consolidate runners functions _by @Miguel Martín_

- **2023-11-13**: tests: do not compare /etc/shadow{,-} in tree-diff _by @Michael Vogt_

- **2023-11-13**: tests/data: bump snapshot date _by @Michael Vogt_

- **2023-11-14**: test: update dract test data to match updated initramfs-6.5.6-200.fc38.x86_64.img for latest snapshot _by @Michael Vogt_

- **2023-11-14**: tests: compare content again in authselect diff _by @Michael Vogt_

- **2023-11-14**: test: update dnf-automatic.config diff _by @Michael Vogt_

- **2023-11-14**: test: update "rpm" test data to match latest fc38 repo snapshot _by @Michael Vogt_

- **2023-11-14**: tools: fix cache-max-size defaults _by @Michael Vogt_

- **2023-11-14**: tests: run osbuild as a python module in gen-stage-test-diff _by @Michael Vogt_

- **2023-11-14**: test,tools: use sys.executable instead of hardcoding python3 _by @Michael Vogt_

- **2023-11-14**: stages: add org.osbuild.machine-id stage [#960] ⭐ _by @Michael Vogt_

- **2023-11-14**: RPM stage: link /proc/self/fd to /dev/fd _by @Miguel Martín_

- **2023-11-15**: tox: move to pylint 3.0.2 for py312 support _by @Michael Vogt_

- **2023-11-15**: ostuild: fix new pylint error with latest pylint version _by @Michael Vogt_

- **2023-11-15**: stages(kickstart): add `network` support to kickstart _by @Michael Vogt_

- **2023-11-15**: monitor: convert to json-seq _by @Michael Vogt_

- **2023-11-15**: monitor: use "omitempty" helper to remove None/"" values from json-seq output _by @Michael Vogt_

- **2023-11-15**: osbuild/util/fscache: calculate actual size of files _by @Dusty Mabe_

- **2023-11-16**: create org.osbuild.bootupd stage _by @Renata Ravanelli_

- **2023-11-17**: docs: tweak the man-page a bit to make the example more useful _by @Michael Vogt_

- **2023-11-17**: osbuild. add comment why AST is used and not importlib _by @Michael Vogt_

- **2023-11-20**: util: tweak _calculate_size() to _calculate_space() _by @Michael Vogt_

- **2023-11-20**: osbuild: make jsonseq montior creation more uniform _by @Michael Vogt_

- **2023-11-21**: stages(kickstart): add ipv4 related regex pattern checks _by @Michael Vogt_

- **2023-11-21**: runners: create fake machine id when needed _by @Miguel Martín_

- **2023-11-21**: runners: clean up temp files before exiting the runner _by @Miguel Martín_

- **2023-11-21**: stages(kickstart): add validation for device _by @Michael Vogt_

- **2023-11-21**: stages(kickstart): add validation for the hostname _by @Michael Vogt_

- **2023-11-21**: osbuild: allow json data to come from a `{stage}-meta.json` file _by @Michael Vogt_

- **2023-11-21**: tox,osbuild: deal with stages that have external json data _by @Michael Vogt_

- **2023-11-21**: stage(oscap.remediation): link /proc/self/fd to /dev/fd Remediation bash didn't work correctly without /dev/fd. Link /proc/self/fd to /dev/fd within the tree. _by @Marcos Libanori Sanches_

- **2023-11-21**: devices/loopback: make setting sector_size meaningful _by @Dusty Mabe_

- **2023-11-22**: manifests: fedora-coreos-container: human friendly partitioning _by @Dusty Mabe_

- **2023-11-22**: tools/osbuild-mpp: support defining multiple image layouts _by @Dusty Mabe_

- **2023-11-22**: tools/osbuild-mpp: handle corner case in mpp-format-int _by @Dusty Mabe_

- **2023-11-22**: tools/osbuild-mpp: add sector size support for image layouts _by @Dusty Mabe_

- **2023-11-22**: manifests: add example metal4k disk image for Fedora CoreOS _by @Dusty Mabe_

- **2023-11-22**: tests: remove custom tempdir_fixture _by @Michael Vogt_

- **2023-11-22**: monitor: refactor class LogLine to log_entry() _by @Michael Vogt_

- **2023-11-22**: monitor: tweak Context() to auto recalculate id, rename methods _by @Michael Vogt_

- **2023-11-22**: Post release version bump _by @schutzbot_

- **2023-11-22**: main: log success/failures via the monitor too _by @Michael Vogt_

- **2023-11-22**: montior: remove "unit" from Progress (YAGNI) _by @Michael Vogt_

- **2023-11-22**: monitor: tweak/simplify Progress _by @Michael Vogt_

- **2023-11-22**: monitor: introduce `Context.with_origin()` _by @Michael Vogt_

- **2023-11-22**: monitor: log start/stop of stages and pipelines too _by @Michael Vogt_

- **2023-11-22**: stages(ostree.post-copy): add stage unit test and comment _by @Michael Vogt_

- **2023-11-22**: Move org.osbuild.experimental.ostree.config to osbuild-ostree subpackage _by @Alexander Larsson_

- **2023-11-23**: tests: remove custom tmpdir() fixtures and use tmp_path _by @Michael Vogt_

- **2023-11-23**: osbuild: fix missing initialization of fd in osbuild.loop.Loop _by @Michael Vogt_

- **2023-11-23**: osbuild: ensure loop.Loop() has the required device node _by @Michael Vogt_

- **2023-11-24**: tools: add example json-seq render based on tqdm _by @Michael Vogt_

- **2023-11-24**: test: stage tests -> stage integration tests _by @Simon de Vlieger_

- **2023-11-24**: osbuild: add workaround to integrate sources into progress reporting _by @Michael Vogt_

- **2023-11-24**: test: fix broken oscap remediation tests _by @Gianluca Zuccarelli_

- **2023-11-27**: osbuild: improve monitor docstrings/signatures _by @Michael Vogt_

- **2023-11-27**: tools/osbuild-mpp: set part ID from name if missing _by @Dusty Mabe_

- **2023-11-27**: osbuild: add "mypy-strict" check _by @Michael Vogt_

- **2023-11-27**: osbuild/util/ostree: convert cli to return the completed process object _by @Dusty Mabe_

- **2023-11-28**: osbuild-mpp: Print better errors if eval fails _by @Alexander Larsson_

- **2023-11-30**: osbuild-mpp: conditional losetup _by @Simon de Vlieger_

- **2023-11-30**: Packit: make COPR builds for new releases in a dedicated project _by @Tomáš Hozza_

- **2023-11-30**: test: add erofs stage test _by @Michael Vogt_


## 2023-12 (61 commits)

- **2023-12-01**: schutzfile: Update snapshots to 20231201 _by @schutzbot_

- **2023-12-01**: stages(autotailor): add small unit test [#1407] _by @Michael Vogt_

- **2023-12-01**: meta: add .meta.json schema validation _by @Michael Vogt_

- **2023-12-04**: meta: rename `-meta.json` to `.meta.json` _by @Michael Vogt_

- **2023-12-05**: Makefile: Update helper notes _by @Paweł Poławski_

- **2023-12-05**: Readme: Update project build information _by @Paweł Poławski_

- **2023-12-05**: rpmbuild: add fedora-40 _by @Jakub Rusz_

- **2023-12-05**: org.osbuild.containers.storage.conf: Use existing storage options definition _by @Alexander Larsson_

- **2023-12-05**: org.osbuild.containers.storage.conf: Add transient_store option _by @Alexander Larsson_

- **2023-12-05**: org.osbuild.containers.storage.conf: Add pull_options _by @Alexander Larsson_

- **2023-12-06**: Post release version bump _by @schutzbot_

- **2023-12-07**: stages(kickstart): add `ostreecontainer` _by @Simon de Vlieger_

- **2023-12-07**: Add test for org.osbuild.containers.storage.conf stage _by @Alexander Larsson_

- **2023-12-07**: stages(kickstart): mutual exclusive ostree options _by @Simon de Vlieger_

- **2023-12-07**: sources/skopeo: check containers-storage _by @Gianluca Zuccarelli_

- **2023-12-08**: testutils: Add assert_dict_has _by @Alexander Larsson_

- **2023-12-08**: ci: update terraform hash _by @Simon de Vlieger_

- **2023-12-08**: test: add test that ensures mount output is part of the exception _by @Michael Vogt_

- **2023-12-08**: stages: org.osbuild.container-deploy _by @Ondřej Budai_

- **2023-12-11**: util: add test that validates cache update strategy _by @Michael Vogt_

- **2023-12-12**: test: Move make_fake_input_tree to testutil _by @Brian C. Lane_

- **2023-12-12**: test: Add a test for the org.osbuild.xz stage _by @Brian C. Lane_

- **2023-12-12**: test: Add a test for the org.osbuild.zstd stage _by @Brian C. Lane_

- **2023-12-12**: test(stages/skopeo): schema validation _by @Simon de Vlieger_

- **2023-12-12**: osbuild: include std{out,err} in FileSystemMountService.mount() errors _by @Michael Vogt_

- **2023-12-12**: fscache: add new `FsCache._last_used()` helper _by @Michael Vogt_

- **2023-12-12**: osutil: add Libc.futimens() wrapper for futimens() call _by @Michael Vogt_

- **2023-12-12**: osbuild: pytoml is deprecated, replace with toml _by @Michael Vogt_

- **2023-12-12**: osbuild-mpp: add partnum field to the partitions _by @Dusty Mabe_

- **2023-12-12**: fscache: add new `FsCache._last_used_objs()' helper _by @Michael Vogt_

- **2023-12-13**: devices/loopback: enable partition scanning as an option _by @Dusty Mabe_

- **2023-12-13**: mounts: support mounting partitions _by @Dusty Mabe_

- **2023-12-13**: osbuild/mounts: adjust the source path to use when mounting devices _by @Dusty Mabe_

- **2023-12-13**: fscache: add FsCache._remove_lru() to remove entries _by @Michael Vogt_

- **2023-12-13**: stages(mkfs.ext4): add basic unit test _by @Michael Vogt_

- **2023-12-13**: fscache: use remove_lru() to reclaim space when the cache is full _by @Michael Vogt_

- **2023-12-13**: sources/skopeo: add storage location _by @Gianluca Zuccarelli_

- **2023-12-14**: org.osbuild.systemd: Support masking generators _by @Alexander Larsson_

- **2023-12-14**: manifests/fedora-vars: update to fedora 39 _by @Dusty Mabe_

- **2023-12-15**: org.osbuild.systemd: Add unit test _by @Alexander Larsson_

- **2023-12-15**: test: add test for org.osbuild.container-deploy _by @Michael Vogt_

- **2023-12-15**: testutil: extrace new `make_fake_tree()` helper _by @Michael Vogt_

- **2023-12-15**: test: update stage diffs for F39 bump _by @Dusty Mabe_

- **2023-12-19**: stages: rework container-deploy stage to not use tmp storage _by @Michael Vogt_

- **2023-12-19**: objectstore: add new `skip_preserve_owner` to `Object.export()` _by @Michael Vogt_

- **2023-12-19**: osbuild: honor `OSBUILD_EXPORT_FORCE_NO_PRESERVE_OWNER` env _by @Michael Vogt_

- **2023-12-19**: test: add test for export option _by @Michael Vogt_

- **2023-12-20**: Post release version bump _by @schutzbot_

- **2023-12-21**: format/v2: add new "partition" field to "describe_mount" _by @Michael Vogt_

- **2023-12-21**: test: add test that checks that partition are added to mount stage _by @Michael Vogt_

- **2023-12-21**: test: rename TestFileSystemMountService->FakeFileSystemMountService _by @Michael Vogt_

- **2023-12-21**: test: add mount service test with partitions _by @Michael Vogt_

- **2023-12-21**: github: run tests on merge queue _by @Achilleas Koutsou_

- **2023-12-21**: osbuild: take `partition` into account in `calc_id` and add test _by @Michael Vogt_

- **2023-12-21**: test: extend test_mount.py to mount 2 partitions _by @Michael Vogt_

- **2023-12-21**: devcontainer: install parted for test_mount_with_partition _by @Michael Vogt_

- **2023-12-21**: osbuild: error when {Device,Mount} is modified after creation _by @Michael Vogt_

- **2023-12-21**: Schutzfile: update manifest-db to latest version with support for the new "partition" field _by @Michael Vogt_

- **2023-12-22**: github: run tests on push again _by @Achilleas Koutsou_

- **2023-12-22**: test: add more output when ensure_mtime() assert fails _by @Michael Vogt_

- **2023-12-22**: tests/fedora-coreos-container: switch to `testing` FCOS _by @Dusty Mabe_
