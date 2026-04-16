# Maturation Timeline

**Period**: 2021-01-01 to 2022-12-31

**Description**: Stabilization and expanded capabilities


**Total Commits**: 1217


## 2021-01 (70 commits)

- **2021-01-05**: meta: add module path to module info _by @Christian Kellner_

- **2021-01-05**: stage: add module information about itself ⭐ _by @Christian Kellner_

- **2021-01-05**: stage: use path meta info to run the stage _by @Christian Kellner_

- **2021-01-05**: stage: pass store instead of cache & var _by @Christian Kellner_

- **2021-01-06**: pipeline: make them "exportable" _by @Christian Kellner_

- **2021-01-13**: stages: Add org.osbuild.rhsm stage to configure RHSM _by @Tomas Hozza_

- **2021-01-13**: test: Add test data for org.osbuild.rhsm stage _by @Tomas Hozza_

- **2021-01-13**: test: Add python3-iniparse package to f32-build.mpp.json _by @Tomas Hozza_

- **2021-01-14**: Makefile: mark '$(TEST_MANIFESTS_GEN)' target as .PHONY _by @Tomas Hozza_

- **2021-01-14**: GHCI: Don't use `--always-make` to regenerate test data _by @Tomas Hozza_

- **2021-01-14**: pipeline: don't use a non-existing base for trees _by @Christian Kellner_

- **2021-01-15**: Makefile: clean and update help message _by @Achilleas Koutsou_

- **2021-01-15**: pipeline: refactor args for add_stage _by @Christian Kellner_

- **2021-01-15**: formats/v1: set stage sources after loading _by @Christian Kellner_

- **2021-01-15**: formats/v1: determine build_id outside param _by @Christian Kellner_

- **2021-01-15**: meta: support for inputs _by @Christian Kellner_

- **2021-01-15**: inputs: add new org.osbuild.tree input _by @Christian Kellner_

- **2021-01-15**: stage: add support for inputs _by @Christian Kellner_

- **2021-01-15**: stage: provide loop-server to stages _by @Christian Kellner_

- **2021-01-15**: pipeline: return objects from `add` methods _by @Christian Kellner_

- **2021-01-15**: pipeline assemblers are stages now _by @Christian Kellner_

- **2021-01-15**: Docs: Document `--inspect` option in the man page _by @Tomas Hozza_

- **2021-01-16**: objectstore: add api server and client _by @Christian Kellner_

- **2021-01-16**: stage: use exist stack in the run method _by @Christian Kellner_

- **2021-01-16**: inputs: introduce new input concept _by @Christian Kellner_

- **2021-01-16**: stage: temp dirs within store's tmp dir _by @Christian Kellner_

- **2021-01-18**: pipeline: remove Assembler class _by @Christian Kellner_

- **2021-01-18**: setup.py: include osbuild.formats package _by @Christian Kellner_

- **2021-01-18**: spec: install input modules _by @Christian Kellner_

- **2021-01-19**: test: extract format specific tests _by @Christian Kellner_

- **2021-01-19**: test/fmt_v1: add new loader check _by @Christian Kellner_

- **2021-01-19**: test/fmt_v1: rework description test _by @Christian Kellner_

- **2021-01-19**: formats/v1: properly format failed results _by @Christian Kellner_

- **2021-01-19**: test/fmt_v1: checks for result formatting _by @Christian Kellner_

- **2021-01-19**: test/fmt_v1: extrat basic pipeline description _by @Christian Kellner_

- **2021-01-19**: stages: add org.osbuild.sysconfig stage _by @Jacob Kozol_

- **2021-01-19**: manifest: add and use add_pipeline method _by @Christian Kellner_

- **2021-01-19**: devcontainer: support for vs code devcontainer _by @Christian Kellner_

- **2021-01-20**: test: Fix temporary network revert in tests _by @Achilleas Koutsou_

- **2021-01-20**: pipeline: identify pipelines by name _by @Christian Kellner_

- **2021-01-21**: manifest: add get method to lookup pipelines _by @Christian Kellner_

- **2021-01-21**: test/osbuild: basic checks for manifest _by @Christian Kellner_

- **2021-01-21**: osbuild: assemblers are pipelines now _by @Christian Kellner_

- **2021-01-21**: inputs: properly mark name as a property _by @Christian Kellner_

- **2021-01-21**: inputs: add an id property _by @Christian Kellner_

- **2021-01-21**: stage: include inputs in id calculation _by @Christian Kellner_

- **2021-01-21**: manifest: add __contains__ method _by @Christian Kellner_

- **2021-01-22**: test/fmt_v1: checks for nested build pipelines _by @Christian Kellner_

- **2021-01-22**: pipeline: replace `tree_id` with `id` _by @Christian Kellner_

- **2021-01-22**: sources: drop dnf stage _by @Christian Kellner_

- **2021-01-22**: sources/files: ability to only download files _by @Christian Kellner_

- **2021-01-22**: sources/ostree: ability to only pull commits _by @Christian Kellner_

- **2021-01-22**: sources: introduce the Source class _by @Christian Kellner_

- **2021-01-22**: manifest: use newly introduced Source class _by @Christian Kellner_

- **2021-01-25**: tree-diff: properly detect missing selinux labels _by @Christian Kellner_

- **2021-01-25**: assemblers/tar: include selinux, acls and xattrs _by @Christian Kellner_

- **2021-01-25**: test/assembler: verify the tar'ed content _by @Christian Kellner_

- **2021-01-26**: assemblers/tar: small description cleanup _by @Christian Kellner_

- **2021-01-26**: assembers/tar: add acls, selinux, xattrs options _by @Christian Kellner_

- **2021-01-26**: test/fmt_v1: add sources to test manifest _by @Christian Kellner_

- **2021-01-26**: test/fmt_v1: use noop stages in test manifest _by @Christian Kellner_

- **2021-01-26**: test/fmt_v1: schema validate the basic manifest _by @Christian Kellner_

- **2021-01-26**: input: add references and origin _by @Christian Kellner_

- **2021-01-26**: objectstore: add source method to api _by @Christian Kellner_

- **2021-01-26**: formats/v1: extract stage parsing into function _by @Christian Kellner_

- **2021-01-27**: NEWS.md: update for osbuild version 24 _by @Christian Kellner_

- **2021-01-27**: 24 _by @Christian Kellner_

- **2021-01-29**: inputs: remove type info for info param _by @Christian Kellner_

- **2021-01-29**: stage: introduce add_input method _by @Christian Kellner_

- **2021-01-29**: formats/v1: use new Stage.add_input _by @Christian Kellner_


## 2021-02 (88 commits)

- **2021-02-01**: inputs: add files input _by @Christian Kellner_

- **2021-02-01**: osbuild: convert rpm stage to use inputs _by @Christian Kellner_

- **2021-02-01**: inputs: add org.osbuild.ostree input _by @Christian Kellner_

- **2021-02-01**: osbuild: convert ostree stage to inputs _by @Christian Kellner_

- **2021-02-03**: stages/copy: remove the stage _by @Christian Kellner_

- **2021-02-05**: meta: introduce format information ⭐ _by @Christian Kellner_

- **2021-02-05**: formats/v1: specify format version _by @Christian Kellner_

- **2021-02-05**: main_cli: detect format _by @Christian Kellner_

- **2021-02-08**: test/fmt_v1: add format info checks _by @Christian Kellner_

- **2021-02-09**: mpp/import: prepare for multi format support _by @Christian Kellner_

- **2021-02-09**: formats/v1: extract source loading code _by @Christian Kellner_

- **2021-02-09**: sources: introduce source items _by @Christian Kellner_

- **2021-02-09**: mpp/import: support for format version 2 _by @Christian Kellner_

- **2021-02-09**: mpp/depsolve: prepare for multi format support _by @Christian Kellner_

- **2021-02-09**: mpp/depsolve: support for format version 2 _by @Christian Kellner_

- **2021-02-10**: meta: require name to match module in schema _by @Christian Kellner_

- **2021-02-10**: meta: fix type for ModuleInfo's info ctor param _by @Christian Kellner_

- **2021-02-10**: meta: ModuleInfo.{schema -> get_schema()} _by @Christian Kellner_

- **2021-02-10**: meta: prepare module info for multiple schemata _by @Christian Kellner_

- **2021-02-10**: main: print all pipeline names and ids _by @Christian Kellner_

- **2021-02-10**: meta: support format version 2 for module infos _by @Christian Kellner_

- **2021-02-10**: meta: Index now support different schema versions _by @Christian Kellner_

- **2021-02-10**: test/osbuild: check version 1 and 2 schemata _by @Christian Kellner_

- **2021-02-10**: schema: add version 2 manifest schema _by @Christian Kellner_

- **2021-02-10**: formats/v2: support for schema version 2 ⭐ _by @Christian Kellner_

- **2021-02-10**: stages/rpm: add format version 2 support _by @Christian Kellner_

- **2021-02-10**: sources/files: add format version 2 support _by @Christian Kellner_

- **2021-02-10**: inputs: add "type" property to schema _by @Christian Kellner_

- **2021-02-10**: main_cli: add --export command line argument _by @Christian Kellner_

- **2021-02-10**: stages/oci-archive: port from assembler _by @Christian Kellner_

- **2021-02-10**: assembler/oci-archive: fix layer media type _by @Christian Kellner_

- **2021-02-10**: test/data: add container example (format v2) _by @Christian Kellner_

- **2021-02-11**: monitor/log: print pipeline information _by @Christian Kellner_

- **2021-02-11**: inputs/ostree: support pipeline inputs _by @Christian Kellner_

- **2021-02-11**: inputs/tree: remove trailing whitespace _by @Christian Kellner_

- **2021-02-11**: buildroot: make var a positional argument _by @Christian Kellner_

- **2021-02-11**: buildroot: rename path argument to rundir _by @Christian Kellner_

- **2021-02-11**: stages/ostree.init: new stage to init a repo _by @Christian Kellner_

- **2021-02-11**: stages/ostree.pull: new stage to pull commits _by @Christian Kellner_

- **2021-02-11**: stages/ostree.preptree: prepare the tree _by @Christian Kellner_

- **2021-02-11**: stages/ostree.commit: port from assembler _by @Christian Kellner_

- **2021-02-11**: test/fmt_v2: add simple v2 format test _by @Christian Kellner_

- **2021-02-12**: sources/ostree: support format version 2 _by @Christian Kellner_

- **2021-02-12**: stages/noop: accept inputs _by @Christian Kellner_

- **2021-02-12**: inputs: add noop input for testing _by @Christian Kellner_

- **2021-02-12**: test/noop: add format version 2 noop test _by @Christian Kellner_

- **2021-02-12**: test: add support for export command line argument _by @Christian Kellner_

- **2021-02-12**: formats/v2: map id -> name if with_id is false _by @Christian Kellner_

- **2021-02-12**: test/fmt_v2: add validation testing _by @Christian Kellner_

- **2021-02-12**: test/fmt_v2: check for describe _by @Christian Kellner_

- **2021-02-12**: test/fmt_v2: add an sample input to the manifest _by @Christian Kellner_

- **2021-02-12**: test: start a new ostree integration test suite _by @Christian Kellner_

- **2021-02-12**: ci: include test_ostree in github action _by @Christian Kellner_

- **2021-02-12**: ci: trigger schutzbot from github action _by @Ondřej Budai_

- **2021-02-12**: NEWS: update for osbuild version 25 _by @Christian Kellner_

- **2021-02-12**: sources: source itself controls cache sub-dir _by @Christian Kellner_

- **2021-02-12**: sources: rename org.osbuild.{files -> curl} _by @Christian Kellner_

- **2021-02-12**: stages/rpm: support excluding docs _by @Christian Kellner_

- **2021-02-12**: test/data: don't install docs in containers _by @Christian Kellner_

- **2021-02-12**: 25 _by @Christian Kellner_

- **2021-02-13**: pipeline: ability to checkpoint by pipeline name _by @Christian Kellner_

- **2021-02-14**: stages: add org.osbuild.kickstart _by @Christian Kellner_

- **2021-02-16**: mpp/depsolve: support multiple repos _by @Christian Kellner_

- **2021-02-16**: buildroot: bind mount mke2fs config [#22] _by @Christian Kellner_

- **2021-02-16**: utils/lorax: add lorax template related helpers _by @Christian Kellner_

- **2021-02-16**: stages: add org.osbuild.lorax-script _by @Christian Kellner_

- **2021-02-16**: treesum: handle special device files _by @Christian Kellner_

- **2021-02-16**: stages/oci-archive: support additional layers _by @Christian Kellner_

- **2021-02-16**: test/initrd: remove unneeded f-string _by @Christian Kellner_

- **2021-02-16**: stages/kickstart: add support for 'liveimg' _by @Christian Kellner_

- **2021-02-16**: stages: org.osbuild.tar ported from assembler _by @Christian Kellner_

- **2021-02-17**: stages: add org.osbuild.bootiso _by @Christian Kellner_

- **2021-02-17**: stages: add org.osbuild.discinfo _by @Christian Kellner_

- **2021-02-17**: stages: add org.osbuild.implantisomd5 _by @Christian Kellner_

- **2021-02-18**: test/data: add iso tools to v2 build root _by @Christian Kellner_

- **2021-02-18**: test/data: add ostree based boot iso manifest _by @Christian Kellner_

- **2021-02-18**: test/ostree: add installer test _by @Christian Kellner_

- **2021-02-19**: ci: convert to new immutable ci images _by @David Rheinsberg_

- **2021-02-19**: stages/grub2: support `saved_entry` grubenv var _by @Christian Kellner_

- **2021-02-19**: test/data: set saved_entry in boot manifest _by @Christian Kellner_

- **2021-02-19**: test/util_lorax: add basic checks _by @Christian Kellner_

- **2021-02-19**: NEWS: update for osbuild version 26 _by @Christian Kellner_

- **2021-02-19**: 26 _by @Christian Kellner_

- **2021-02-20**: schutzbot/mock: add more distros _by @Tom Gundersen_

- **2021-02-22**: NEWS: small typo fixes _by @Achilleas Koutsou_

- **2021-02-22**: tools: add lorax-template-pkg.py helper _by @Christian Kellner_

- **2021-02-23**: schutzbot: build osbuild for aarch64 RHEL8/CentOS 8 _by @Aleksandar Todorov_

- **2021-02-24**: tools: use dnf filtering in lorax-template helper _by @Christian Kellner_


## 2021-03 (37 commits)

- **2021-03-01**: stages/oci-archive: do not include selinux labels _by @Christian Kellner_

- **2021-03-02**: schutzbot/mock: fix centos stream 8 build _by @Ondřej Budai_

- **2021-03-02**: stages/ostree.preptree: fix machine-id detection _by @Christian Kellner_

- **2021-03-03**: stages/grub2: set GRUB_CMDLINE_LINUX default _by @Christian Kellner_

- **2021-03-05**: runners: add runner for RHEL9 _by @Jozef Mikovic_

- **2021-03-07**: schutzbot/deploy: bump to osbuild-composer 29 _by @Ondřej Budai_

- **2021-03-07**: schutzbot/deploy: remove the RHEL 8.3 Beta workaround _by @Ondřej Budai_

- **2021-03-09**: ci: update images to F33 _by @David Rheinsberg_

- **2021-03-09**: runners: add rhel 85 _by @Aleksandar Todorov_

- **2021-03-09**: assemblers: add org.osbuild.error _by @Christian Kellner_

- **2021-03-09**: fmt/v1: correctly infer result from assembler _by @Christian Kellner_

- **2021-03-09**: test/fmt_v1: check assembler failures propagate _by @Christian Kellner_

- **2021-03-09**: test/fmt_v1: check result is complete _by @Christian Kellner_

- **2021-03-10**: tests: Save osbuild.repo file under artifacts _by @Aleksandar Todorov_

- **2021-03-10**: stages: add org.osbuild.resolv-conf _by @Christian Kellner_

- **2021-03-10**: test/stages: checks for org.osbuild.resolv-conf _by @Christian Kellner_

- **2021-03-10**: test: dynamically generate stage test_stages _by @Christian Kellner_

- **2021-03-11**: ci: increase fetch-depth to 2 _by @Christian Kellner_

- **2021-03-11**: inputs: add org.osbuild.ostree.checkout _by @Christian Kellner_

- **2021-03-11**: inputs/ostree: use ostree prefix for temp dir _by @Christian Kellner_

- **2021-03-11**: stages/rpm: truncate the machine id _by @Christian Kellner_

- **2021-03-12**: source/ostree: fix download only case _by @Christian Kellner_

- **2021-03-12**: sources/ostree: capture ostree output _by @Christian Kellner_

- **2021-03-13**: stages/xorrisofs: ability to set system id _by @Christian Kellner_

- **2021-03-16**: stages/preptree: move home dirs to var/home _by @Christian Kellner_

- **2021-03-16**: NEWS: update for osbuild version 27 _by @Christian Kellner_

- **2021-03-16**: 27 _by @Christian Kellner_

- **2021-03-16**: tests/stages: write out produced metadata _by @Christian Kellner_

- **2021-03-16**: stages/rpm: sort packages metadata _by @Christian Kellner_

- **2021-03-17**: runners: add Fedora 35 runner _by @Christian Kellner_

- **2021-03-19**: ci: Excute image_tests directly from osbuild-composer-tests _by @Aleksandar Todorov_

- **2021-03-29**: ci: Start running image tests against 8.4 _by @Alexander Todorov_

- **2021-03-29**: stages/oci-archive: write history entries _by @Christian Kellner_

- **2021-03-29**: stages/oci-archive: write history entries _by @Christian Kellner_

- **2021-03-30**: stages/oci-archive: include limited set of xattrs _by @Christian Kellner_

- **2021-03-30**: stages/oci-archive: include limited set of xattrs _by @Christian Kellner_

- **2021-03-30**: Revert "stages/rpm: truncate the machine id" _by @Achilleas Koutsou_


## 2021-04 (35 commits)

- **2021-04-01**: NEWS: update for osbuild version 27.1 _by @Achilleas Koutsou_

- **2021-04-01**: 27.1 _by @Achilleas Koutsou_

- **2021-04-07**: devcontainer: install additional packages _by @Christian Kellner_

- **2021-04-07**: devcontainer: preserve history _by @Christian Kellner_

- **2021-04-07**: devcontainer: specify the workdir _by @Christian Kellner_

- **2021-04-07**: assemblers/qemu: support for qcow2 compat version _by @Christian Kellner_

- **2021-04-07**: assemblers/qemu: support for qcow2 compat version _by @Christian Kellner_

- **2021-04-07**: NEWS: update for osbuild version 27.2 _by @Christian Kellner_

- **2021-04-07**: 27.2 _by @Christian Kellner_

- **2021-04-08**: NEWS: update for osbuild version 28 _by @Christian Kellner_

- **2021-04-08**: 28 _by @Christian Kellner_

- **2021-04-15**: schutzbot: add RHEL 8.5 _by @Achilleas Koutsou_

- **2021-04-20**: stages: add sfdisk stage _by @Christian Kellner_

- **2021-04-20**: stages: add mkfs.xfs stage _by @Christian Kellner_

- **2021-04-20**: stages: add mkfs.fat stage _by @Christian Kellner_

- **2021-04-23**: device: add org.osbuild.lvm2.lv _by @Christian Kellner_

- **2021-04-26**: stages: add org.osbuild.lvm2.create _by @Christian Kellner_

- **2021-04-27**: test/sources: convert to pytest _by @Christian Kellner_

- **2021-04-27**: test/sources: check Source.download _by @Christian Kellner_

- **2021-04-27**: test/sources: use pytest.mark.parameterize _by @Christian Kellner_

- **2021-04-28**: pipeline: remove sources server _by @Christian Kellner_

- **2021-04-28**: sources: remove server and get method _by @Christian Kellner_

- **2021-04-28**: sources/curl: remove export functionality _by @Christian Kellner_

- **2021-04-28**: sources/curls: refactor downloading code _by @Christian Kellner_

- **2021-04-28**: test/sources: tmpdir as fixture _by @Christian Kellner_

- **2021-04-28**: sources/ostree: remove export functionality _by @Christian Kellner_

- **2021-04-28**: test/sources: add checks for org.osbuild.ostree _by @Christian Kellner_

- **2021-04-29**: setup.cfg; move pylint settings here _by @Christian Kellner_

- **2021-04-29**: setup.cfg: set max line length in pycodestyle _by @Christian Kellner_

- **2021-04-29**: sources: introduce org.osbuild.inline _by @Christian Kellner_

- **2021-04-29**: test/sources: add checks for org.osbuild.inline _by @Christian Kellner_

- **2021-04-29**: tools: add inline-source.py _by @Christian Kellner_

- **2021-04-30**: util: add new checksum related utilities _by @Christian Kellner_

- **2021-04-30**: test/mod: add checks for util.test_util _by @Christian Kellner_

- **2021-04-30**: sources/curl: use util.checksum.verify_file _by @Christian Kellner_


## 2021-05 (25 commits)

- **2021-05-03**: test/data/stages: tests for new stages _by @Achilleas Koutsou_

- **2021-05-04**: test/util_path: add basic utility function test _by @Achilleas Koutsou_

- **2021-05-07**: util/jsoncomm: ability to create socket from fd _by @Christian Kellner_

- **2021-05-07**: util/jsoncomm: add send_and_recv helper _by @Christian Kellner_

- **2021-05-12**: stages/oci-archive: support for annotations _by @Christian Kellner_

- **2021-05-12**: stages/oci-archive: define ostree annotations _by @Christian Kellner_

- **2021-05-12**: test/manifests: annotations for ostree container _by @Christian Kellner_

- **2021-05-18**: test/host: test for host services _by @Christian Kellner_

- **2021-05-18**: buildroot: don't specify encoding for popen _by @Christian Kellner_

- **2021-05-18**: buildroot: set PYTHONUNBUFFERED env variable _by @Christian Kellner_

- **2021-05-19**: sources/curl: Implement new way of getting RHSM secrets _by @Martin Sehnoutka_

- **2021-05-19**: sources/curl: Implement new way of getting RHSM secrets _by @Martin Sehnoutka_

- **2021-05-21**: meta: small whitespace fixes _by @Christian Kellner_

- **2021-05-21**: mounts: add org.osbuild.xfs _by @Christian Kellner_

- **2021-05-21**: mounts: add org.osbuild.fat _by @Christian Kellner_

- **2021-05-26**: inputs/files: extract metadata schema _by @Christian Kellner_

- **2021-05-26**: inputs/files: extract sources definition _by @Christian Kellner_

- **2021-05-27**: pipeline: remove left-over temp directory _by @Christian Kellner_

- **2021-05-28**: inputs: remove info.name proxy property _by @Christian Kellner_

- **2021-05-28**: schema/v2: restrict input names _by @Christian Kellner_

- **2021-05-29**: util/jsoncomm: add pair constructor method _by @Christian Kellner_

- **2021-05-30**: inputs/files: use os.link instead of ln binary _by @Christian Kellner_

- **2021-05-31**: test: update test manifests to use Fedora 34 _by @Tomas Hozza_

- **2021-05-31**: meta: support definitions in schema version 2 _by @Christian Kellner_

- **2021-05-31**: inputs/files: extract origin definition _by @Christian Kellner_


## 2021-06 (129 commits)

- **2021-06-01**: meta: promote list of modules to class level _by @Christian Kellner_

- **2021-06-01**: inputs: make inputs aware of their names _by @Christian Kellner_

- **2021-06-01**: objectstore: add Object.read_at method _by @Christian Kellner_

- **2021-06-01**: objectstore: runtime exceptions for mount errors _by @Christian Kellner_

- **2021-06-01**: test/objectstore: add store server test _by @Christian Kellner_

- **2021-06-01**: objectstore: sub-tree support for read_at _by @Christian Kellner_

- **2021-06-01**: inputs/files: extract source options schema _by @Christian Kellner_

- **2021-06-01**: inputs/files: support for pipeline origins _by @Christian Kellner_

- **2021-06-01**: inputs/files: rename refs to files _by @Christian Kellner_

- **2021-06-01**: inputs: pre-defined input paths _by @Christian Kellner_

- **2021-06-01**: ci: add Gitlab CI _by @Jakub Rusz_

- **2021-06-01**: stages: add zip.inst stage _by @Christian Kellner_

- **2021-06-01**: api: root relative paths for stage arguments _by @Christian Kellner_

- **2021-06-02**: stages/ostree: fix stage to work with inputs _by @Christian Kellner_

- **2021-06-02**: stages/mkfs.ext4: new stage to create an ext4 fs _by @Christian Kellner_

- **2021-06-02**: stages/mkfs.btrfs: new stage to create a btrfs _by @Christian Kellner_

- **2021-06-02**: mounts/ext4: mount support for ext4 file systems _by @Christian Kellner_

- **2021-06-02**: mounts/btrfs: mount support for btrfs _by @Christian Kellner_

- **2021-06-02**: test/data: add fedora ostree image manifest _by @Christian Kellner_

- **2021-06-02**: test/ostree: build the ostree raw image _by @Christian Kellner_

- **2021-06-02**: stages: add copy stage _by @Christian Kellner_

- **2021-06-02**: stages: add org.osbuild.grub2.inst _by @Christian Kellner_

- **2021-06-03**: stages/dracut: disable hostonly mode and default to reproducible images _by @Tomas Hozza_

- **2021-06-04**: ci: remove RHEL 8.4 tests _by @Ondřej Budai_

- **2021-06-04**: ci: remove Fedora 32 tests _by @Ondřej Budai_

- **2021-06-04**: readme: add IRC _by @Ondřej Budai_

- **2021-06-06**: stages: add org.osbuild.ostree.init-fs _by @Christian Kellner_

- **2021-06-06**: stages: add org.osbuild.ostree.init-os _by @Christian Kellner_

- **2021-06-06**: stages: add org.osbuild.ostree.deploy _by @Christian Kellner_

- **2021-06-06**: stages: add org.osbuild.ostree.fillvar _by @Christian Kellner_

- **2021-06-06**: stages: add org.osbuild.ostree.remotes _by @Christian Kellner_

- **2021-06-06**: stages: add org.osbuild.ostree.selinux _by @Christian Kellner_

- **2021-06-06**: stages/fstab: add support for OSTree _by @Christian Kellner_

- **2021-06-06**: meta: proper error reporting for schema parsing _by @Christian Kellner_

- **2021-06-07**: format/v2: small whitespace fixes _by @Christian Kellner_

- **2021-06-07**: format/v2: extract stage-level input description _by @Christian Kellner_

- **2021-06-07**: inputs: convert to host service _by @Christian Kellner_

- **2021-06-07**: format/v2: generalize stage module validation _by @Christian Kellner_

- **2021-06-07**: osbuild: introduce device host service _by @Christian Kellner_

- **2021-06-07**: stages: add truncate stage _by @Christian Kellner_

- **2021-06-07**: osbuild: introduce host services _by @Christian Kellner_

- **2021-06-07**: stages: add qemu stage _by @Christian Kellner_

- **2021-06-07**: devices: add support for loopback devices _by @Christian Kellner_

- **2021-06-07**: osbuild: introduce mount host service _by @Christian Kellner_

- **2021-06-07**: test: remove unittest dependency for OSBuild _by @Christian Kellner_

- **2021-06-07**: test/ostree: use pytest and split out tests _by @Christian Kellner_

- **2021-06-07**: aarch64: use single qemu-img thread _by @Christian Kellner_

- **2021-06-08**: runners/rhel82: fix spacing between functions _by @Christian Kellner_

- **2021-06-08**: runners/rhel82: extract code into main function _by @Christian Kellner_

- **2021-06-08**: spec: move all ostree modules to the sub-package _by @Christian Kellner_

- **2021-06-08**: stages: extend org.osbuild.rhsm stage to configure subscription-manager _by @Tomas Hozza_

- **2021-06-09**: stages/users: fix user names schema validation _by @Christian Kellner_

- **2021-06-09**: stages/groups: fix group name schema validation _by @Christian Kellner_

- **2021-06-09**: stages: extend org.osbuild.sysconfig to create network-scripts/ifcfg-* files _by @Tomas Hozza_

- **2021-06-09**: stages: extend org.osbuild.systemd to create .service unit drop-ins _by @Tomas Hozza_

- **2021-06-09**: utils/ostree: add rev_parse helper function _by @Christian Kellner_

- **2021-06-10**: mockbuild: use s3cmd put instead of sync to speed up the RPM upload _by @Ondřej Budai_

- **2021-06-10**: stages/logind: add new stage for configuring systemd-logind _by @Tomas Hozza_

- **2021-06-11**: test/osbuild: fix type in assembler _by @Christian Kellner_

- **2021-06-11**: stages/modprobe: add new stage for configuring modprobe _by @Tomas Hozza_

- **2021-06-11**: stages/qemu: honour coroutines env variable _by @Christian Kellner_

- **2021-06-13**: stages/sfdisk: remove unneeded helper functions _by @Christian Kellner_

- **2021-06-13**: stages/sfdisk: don't inform the kernel _by @Christian Kellner_

- **2021-06-13**: stages/sfdisk: use device instead of file _by @Christian Kellner_

- **2021-06-14**: NEWS: update for osbuild release 29 _by @Christian Kellner_

- **2021-06-14**: 29 _by @Christian Kellner_

- **2021-06-14**: util/path: add path checker helper function _by @Achilleas Koutsou_

- **2021-06-14**: stages: add org.osbuild.nginx.conf _by @Achilleas Koutsou_

- **2021-06-14**: stages: add org.osbuild.chmod _by @Achilleas Koutsou_

- **2021-06-15**: test/data: add version 2 ostree commit tarball _by @Christian Kellner_

- **2021-06-15**: test/ostree: add v2 tarball build _by @Christian Kellner_

- **2021-06-15**: assemblers/ostree: fix copying of `var` _by @Christian Kellner_

- **2021-06-15**: stages/ostree.preptree: Link to rpm-ostree code _by @Colin Walters_

- **2021-06-17**: GH workflow: allow assmelbers _by @Martin Sehnoutka_

- **2021-06-17**: spec: install devices and mounts _by @Christian Kellner_

- **2021-06-17**: stages: add org.osbuild.xz to compress files _by @Christian Kellner_

- **2021-06-17**: stages/copy: don't append path for input roots _by @Christian Kellner_

- **2021-06-17**: stages/copy: don't append path for input roots _by @Christian Kellner_

- **2021-06-18**: mpp: small whitespace fixes _by @Christian Kellner_

- **2021-06-18**: mpp: turn comment into doc string _by @Christian Kellner_

- **2021-06-18**: mpp: use simple urls if possible _by @Christian Kellner_

- **2021-06-18**: Makefile: use new mpp tool _by @Christian Kellner_

- **2021-06-18**: stages/copy: fix schema for `tree` urls _by @Christian Kellner_

- **2021-06-18**: stages/copy: fix schema for `tree` urls _by @Christian Kellner_

- **2021-06-18**: stages/copy: fix indent for schema _by @Christian Kellner_

- **2021-06-18**: stages/copy: fix indent for schema _by @Christian Kellner_

- **2021-06-19**: tools/mpp: sort source urls _by @Christian Kellner_

- **2021-06-20**: tools/mpp: support search dirs for manifests _by @Christian Kellner_

- **2021-06-20**: tools/mpp: sort the source urls _by @Christian Kellner_

- **2021-06-21**: build: reintroduce Packit _by @Martin Sehnoutka_

- **2021-06-21**: mpp: unify add package code path _by @Christian Kellner_

- **2021-06-22**: Trivial formatting change to test public contribution system _by @Paul Wayper_

- **2021-06-22**: packit: build on every commit to main _by @Martin Sehnoutka_

- **2021-06-22**: packit: build for more targets on PR _by @Martin Sehnoutka_

- **2021-06-22**: test/data: fix url sorting for ostree tarball _by @Christian Kellner_

- **2021-06-22**: test/data: label the build root in `f34-build` _by @Christian Kellner_

- **2021-06-22**: packit: enable builds on s390x _by @Martin Sehnoutka_

- **2021-06-22**: packit: use custom command to get the current version _by @Martin Sehnoutka_

- **2021-06-22**: stages/dracut.conf: add new stage for creating dracut config files _by @Tomas Hozza_

- **2021-06-22**: tools/mpp: sort urls for v2 manifests _by @Christian Kellner_

- **2021-06-23**: stages/cloud-init: add new stage for configuring cloud-init _by @Tomas Hozza_

- **2021-06-23**: objectstore: eagerly unmount bind-mounts _by @Christian Kellner_

- **2021-06-24**: buildroot: mount /sys as read-only _by @Christian Kellner_

- **2021-06-24**: stages/chrony: extend chrony stage to allow additional directives _by @Tomas Hozza_

- **2021-06-28**: stages/keymap: add option to configure X11 keyboard _by @Tomas Hozza_

- **2021-06-28**: stages/chmod: SCHEMA_2 _by @Achilleas Koutsou_

- **2021-06-28**: stages/nginx.conf: SCHEMA_2 _by @Achilleas Koutsou_

- **2021-06-28**: test/data: update nginx.conf manifests _by @Achilleas Koutsou_

- **2021-06-28**: test/data: update chmod manifests _by @Achilleas Koutsou_

- **2021-06-29**: ci: Remove Jenkins in favor of Gitlab CI _by @Jakub Rusz_

- **2021-06-29**: sources/inline: fix schema _by @Christian Kellner_

- **2021-06-29**: test: support v2 format for tree-id detection _by @Christian Kellner_

- **2021-06-29**: test/stages: include checks for the xz stage _by @Christian Kellner_

- **2021-06-29**: format/v1: remove now unused get_ids function _by @Christian Kellner_

- **2021-06-29**: stages/authselect: new stage to select system identity and auth sources _by @Tomas Hozza_

- **2021-06-30**: stages/tar: support choosing the format _by @Christian Kellner_

- **2021-06-30**: tools/mpp: use python3 style super invocation _by @Christian Kellner_

- **2021-06-30**: tools/mpp: don't compare None with `==` _by @Christian Kellner_

- **2021-06-30**: tools/mpp: raise exception from None _by @Christian Kellner_

- **2021-06-30**: tools/mpp: silence bare-except warning _by @Christian Kellner_

- **2021-06-30**: tools/mpp: refactor dep-solving _by @Christian Kellner_

- **2021-06-30**: tools/mpp: move main code into main function _by @Christian Kellner_

- **2021-06-30**: tools/mpp: remove elif after return _by @Christian Kellner_

- **2021-06-30**: mpp: combine depsolve and import into mpp.py _by @Alexander Larsson_

- **2021-06-30**: tools/mpp: remove separate mpp tools _by @Christian Kellner_

- **2021-06-30**: tools/mpp: rename mpp.py to osbuild-mpp _by @Christian Kellner_

- **2021-06-30**: setup: install osbuild-mpp _by @Christian Kellner_

- **2021-06-30**: spec: ship osbuild-mpp in new -tools _by @Christian Kellner_

- **2021-06-30**: tools/osbuild-mpp: include nevra in package list _by @Christian Kellner_


## 2021-07 (120 commits)

- **2021-07-01**: mpp: Add support for formating strings _by @Alexander Larsson_

- **2021-07-01**: mpp: Set a variable to the set of depsolved rpms _by @Alexander Larsson_

- **2021-07-01**: devcontainer: add pyyaml dependency _by @Christian Kellner_

- **2021-07-01**: Use the new formating features to simplify the test manifests _by @Alexander Larsson_

- **2021-07-01**: tools/osbuild-mpp: small whitespace fixes _by @Christian Kellner_

- **2021-07-01**: test/data: generate the `fff...` uuid _by @Christian Kellner_

- **2021-07-01**: mpp: Use the right format for the file secrets _by @Alexander Larsson_

- **2021-07-01**: tools/mpp: create PkgInfo class for package info _by @Christian Kellner_

- **2021-07-01**: Reformat other subprocess.run commands to highlight command _by @Paul Wayper_

- **2021-07-05**: ci: Start building on 8.5 aarch64 _by @Alexander Todorov_

- **2021-07-05**: tools/mpp: set module_platform_id again _by @Christian Kellner_

- **2021-07-05**: tools/mpp: set module_platform_id again _by @Christian Kellner_

- **2021-07-05**: tools/mpp: properly support substitutions _by @Christian Kellner_

- **2021-07-05**: tools/mpp: properly support substitutions _by @Christian Kellner_

- **2021-07-06**: test/data: use new ostree stages _by @Christian Kellner_

- **2021-07-07**: objectstore: sync before unmounting _by @Christian Kellner_

- **2021-07-07**: devices/loopback: since file on close _by @Christian Kellner_

- **2021-07-07**: pipeline: small whitespace change _by @Christian Kellner_

- **2021-07-07**: pipeline: use single tempdir for inputs, mounts _by @Christian Kellner_

- **2021-07-08**: api: remove unused 'monitor' parameter _by @Christian Kellner_

- **2021-07-08**: pipeline: deliver stage arguments via a file _by @Christian Kellner_

- **2021-07-08**: api: remove unused methods _by @Christian Kellner_

- **2021-07-08**: api: remove host side arguments facility _by @Christian Kellner_

- **2021-07-08**: host: catch BrokenPipeError while sending replies _by @Christian Kellner_

- **2021-07-08**: stages: add org.osbuild.mkdir _by @Christian Kellner_

- **2021-07-08**: tools/mpp: support for defining partitions _by @Christian Kellner_

- **2021-07-08**: test/data: use mpp-define-image in ostree-image _by @Christian Kellner_

- **2021-07-08**: test/data: remove users from ostree-image _by @Christian Kellner_

- **2021-07-08**: test/data: enable greenboot and zezere ignition _by @Christian Kellner_

- **2021-07-08**: utils/ostree: deployment path helper _by @Christian Kellner_

- **2021-07-08**: stages: add org.osbuild.ostree.config _by @Christian Kellner_

- **2021-07-09**: objectstore: use recursive bind mounts _by @Christian Kellner_

- **2021-07-09**: objectstore: only bind-mount /usr for host trees _by @Christian Kellner_

- **2021-07-09**: stages/qemu: remove mixed indention _by @Christian Kellner_

- **2021-07-09**: tools/mpp: support `skip_if_unavailable` _by @Christian Kellner_

- **2021-07-09**: tools/mpp: support multiple image definitions _by @Christian Kellner_

- **2021-07-12**: mockbuild: use REPO_BUCKET when defining the repo's base URL _by @Ondřej Budai_

- **2021-07-12**: ci: upload rpms built in RHEL 8 CDN buildroot into rhel-8-cdn directory _by @Ondřej Budai_

- **2021-07-12**: mockbuild: register the host as soon as possible _by @Ondřej Budai_

- **2021-07-12**: samples: replace with symlink to test data _by @Christian Kellner_

- **2021-07-12**: tools/mpp: extract vars initialization _by @Christian Kellner_

- **2021-07-12**: ci: enable tests on Fedora aarch64 _by @Ondřej Budai_

- **2021-07-12**: test/data: remove duplicated baseurl entries _by @Christian Kellner_

- **2021-07-12**: tools/mpp: single mpp node retrieval method _by @Christian Kellner_

- **2021-07-12**: tools/mpp: sort import _by @Christian Kellner_

- **2021-07-13**: README: improve Build section _by @Javier Martinez Canillas_

- **2021-07-13**: stages: add org.osbuild.grub2.iso stage _by @Antonio Murdaca_

- **2021-07-13**: docs: add --export option to the osbuild man page _by @Javier Martinez Canillas_

- **2021-07-14**: test/data: use UTF-8 locale on all manifests _by @Javier Martinez Canillas_

- **2021-07-14**: stages/kickstart: support for users and groups _by @Christian Kellner_

- **2021-07-14**: tools/lorax-templates-pkg: set executable bit _by @Christian Kellner_

- **2021-07-14**: test/data: auto-format ostree-bootiso _by @Christian Kellner_

- **2021-07-14**: test/data: use more variables in ostree-bootiso _by @Christian Kellner_

- **2021-07-14**: tools/mpp: substitute vars in mpp blocks _by @Christian Kellner_

- **2021-07-14**: test/data: create core user via kickstart _by @Christian Kellner_

- **2021-07-14**: test/data: move kickstart to the iso root _by @Christian Kellner_

- **2021-07-14**: test/data: move ostree repo to the iso root _by @Christian Kellner_

- **2021-07-14**: ci: update composer to make tests more robust _by @Ondřej Budai_

- **2021-07-14**: stages/grub2.iso: small refactoring _by @Christian Kellner_

- **2021-07-14**: test/data: update x11 pkgs for ostree-bootiso _by @Christian Kellner_

- **2021-07-14**: stages: add org.osbuild.squashfs _by @Christian Kellner_

- **2021-07-14**: stages: add org.osbuild.isolinux _by @Christian Kellner_

- **2021-07-15**: util/rhsm: Implement a fallback to the previous behaviour _by @Martin Sehnoutka_

- **2021-07-15**: util/rhsm: Implement a fallback to the previous behaviour _by @Martin Sehnoutka_

- **2021-07-15**: spec: make json schemas non-executable _by @Ondřej Budai_

- **2021-07-15**: spec: make format of file modes consistent _by @Ondřej Budai_

- **2021-07-15**: stages/authselect: rename `profile_id` option to `profile` [#696] _by @Tomas Hozza_

- **2021-07-15**: test/data: split up the bootiso stage _by @Christian Kellner_

- **2021-07-15**: assembler/ostree.commit: fix copying of links _by @Christian Kellner_

- **2021-07-16**: ci: build rpms for Fedora 34 _by @Ondřej Budai_

- **2021-07-16**: tools/mpp: expand basurl after dep-solving _by @Christian Kellner_

- **2021-07-16**: osbuild: Add validation for source references _by @Diaa Sami_

- **2021-07-19**: sources: set PYTHONPATH in SourcesServer _by @Martin Sehnoutka_

- **2021-07-20**: test: fix wrongly named class _by @Diaa Sami_

- **2021-07-20**: stages/noop: allow mounts and devices _by @Christian Kellner_

- **2021-07-20**: test/fmt_v2: include devices and mount _by @Christian Kellner_

- **2021-07-20**: mounts: add org.osbuild.noop _by @Christian Kellner_

- **2021-07-20**: schema/v2: make options for devices optional _by @Christian Kellner_

- **2021-07-20**: formats/v2: mounts are arrays ⭐ _by @Christian Kellner_

- **2021-07-20**: formats/v2: fix mount description for source _by @Christian Kellner_

- **2021-07-20**: test/fmt_v2: more tests for mounts _by @Christian Kellner_

- **2021-07-21**: stages/cloud-init: configuration_files → config _by @Christian Kellner_

- **2021-07-21**: stages/modprobe: configuration_files → config _by @Christian Kellner_

- **2021-07-21**: stages/dracut.conf: configuration_files → config _by @Christian Kellner_

- **2021-07-21**: stages/dracut: write only one config file _by @Christian Kellner_

- **2021-07-21**: stages/modprobe: write only one config file _by @Christian Kellner_

- **2021-07-21**: stages/cloud-init: write only one config file _by @Christian Kellner_

- **2021-07-21**: stages/logind: configuration_files → config _by @Christian Kellner_

- **2021-07-21**: stages/logind: write only one drop-in file _by @Christian Kellner_

- **2021-07-21**: stages: extract systemd.unit from systemd _by @Christian Kellner_

- **2021-07-21**: stages: add org.osbuild.nm.conn _by @Christian Kellner_

- **2021-07-21**: stages/fstab: support device nodes and partlabel _by @Christian Kellner_

- **2021-07-22**: stages/tar: option to not include the root node _by @Christian Kellner_

- **2021-07-22**: test/stages: new test for the tar stage _by @Christian Kellner_

- **2021-07-22**: devices/loopback: add some info message _by @Christian Kellner_

- **2021-07-22**: mockbuild: add rhel 9 _by @Ondřej Budai_

- **2021-07-22**: NEWS: update for release 30 _by @Christian Kellner_

- **2021-07-22**: 30 _by @Christian Kellner_

- **2021-07-22**: RELEASING: Add documentation on how to release _by @Simon Steinbeiss_

- **2021-07-23**: RELEASING: Add helper to download PR summaries _by @Simon Steinbeiss_

- **2021-07-23**: RELEASING: Allow to specify 'owner' of a repo _by @Simon Steinbeiss_

- **2021-07-23**: packit: configure tag template _by @Christian Kellner_

- **2021-07-23**: test/data: add version agnostic build manifest _by @Christian Kellner_

- **2021-07-23**: test/data: use generic build for fedora-boot _by @Christian Kellner_

- **2021-07-26**: devcontainer: include packit, boto3 & more tools _by @Christian Kellner_

- **2021-07-26**: stages/cloud-init: configuration file must contain at least one option _by @Tomas Hozza_

- **2021-07-26**: utils: add lvm2 utility module _by @Christian Kellner_

- **2021-07-26**: stages: add org.osbuild.lvm2.metadata _by @Christian Kellner_

- **2021-07-26**: test: add rename check for lvm2 module _by @Christian Kellner_

- **2021-07-27**: stages: add org.osbuild.nm.conf _by @Christian Kellner_

- **2021-07-28**: stages/nm.conn: set 0o600 permission for files _by @Christian Kellner_

- **2021-07-28**: stages/nm.conn: allow creating files anywhere _by @Christian Kellner_

- **2021-07-28**: test/data: check for nm.conn's `path` property _by @Christian Kellner_

- **2021-07-28**: ci: use new ci image that includes lvm2 _by @Christian Kellner_

- **2021-07-28**: formats/v2: better error reporting for validation _by @Christian Kellner_

- **2021-07-29**: test/data: label build root for f34-build-v2 _by @Christian Kellner_

- **2021-07-29**: test/data: use LVM in fedora-ostree-image _by @Christian Kellner_

- **2021-07-29**: test/data: include lvm2 package in v2 build root _by @Christian Kellner_

- **2021-07-30**: devices/loopback: _by @Christian Kellner_

- **2021-07-31**: devices/loopback: better log message _by @Christian Kellner_


## 2021-08 (62 commits)

- **2021-08-03**: devices/loopback: close loop device controller _by @Christian Kellner_

- **2021-08-03**: remoteloop: close loop device controller _by @Christian Kellner_

- **2021-08-03**: loop: helper to get a loop and bind it _by @Christian Kellner_

- **2021-08-03**: test/mod: add checks for loop module _by @Christian Kellner_

- **2021-08-03**: devices/loopback: use new loop_for_fd helper _by @Christian Kellner_

- **2021-08-03**: test/assembler: use new loop_for_fd helper _by @Christian Kellner_

- **2021-08-03**: pipeline: split out downloading from building _by @Christian Kellner_

- **2021-08-03**: Add release helpers _by @Simon Steinbeiss_

- **2021-08-03**: release-helper: Make spec file respect repo name _by @Simon Steinbeiss_

- **2021-08-04**: org.osbuild.curl: Don't load secrets if not needed _by @Alexander Larsson_

- **2021-08-05**: stages/grub2.inst: add location to required properties _by @Ondřej Budai_

- **2021-08-05**: runners: add a runner for RHEL 8.6 _by @Ondřej Budai_

- **2021-08-06**: stages/fstab: fix partabel option _by @Christian Kellner_

- **2021-08-06**: stages: add org.osbuild.untar _by @Christian Kellner_

- **2021-08-07**: loop: add get_status method _by @Christian Kellner_

- **2021-08-07**: devices: wire close up as rpc method _by @Christian Kellner_

- **2021-08-07**: test/run: add devices test for loopback devices _by @Christian Kellner_

- **2021-08-08**: gitignore: ignore macos metadata file _by @Christian Kellner_

- **2021-08-08**: loop: add autoclear propert to LoopInfo _by @Christian Kellner_

- **2021-08-08**: loop: add LoopInfo.is_bound_to helper _by @Christian Kellner_

- **2021-08-08**: loop: add clear_fd_wait method _by @Christian Kellner_

- **2021-08-08**: loop: don't leak dir_fd for LoopControl _by @Christian Kellner_

- **2021-08-08**: devices/loopback: set partscan to false _by @Christian Kellner_

- **2021-08-09**: devices/loopback: option to lock the device _by @Christian Kellner_

- **2021-08-09**: devices/loopback: explicitly clear the fd _by @Christian Kellner_

- **2021-08-09**: device: add support for parent devices _by @Christian Kellner_

- **2021-08-10**: test: convert to pytest test_noop.py _by @Thomas Lavocat_

- **2021-08-10**: stages/grub2.inst: fix prefix for dos layouts _by @Christian Kellner_

- **2021-08-11**: 27.3 _by @Martin Sehnoutka_

- **2021-08-11**: loop: ability to close the loop device controller _by @Christian Kellner_

- **2021-08-11**: loop: add Loop.is_bound_to helper _by @Christian Kellner_

- **2021-08-11**: loop: support for locking via flock _by @Christian Kellner_

- **2021-08-13**: util/linux: add helper for `BLK_IOC_FLSBUF` ioctl _by @Christian Kellner_

- **2021-08-13**: loop: helper to call `ioctl_blockdev_flushbuf` _by @Christian Kellner_

- **2021-08-13**: test/loop: check for data integrity _by @Christian Kellner_

- **2021-08-13**: devices/loopback: clear the buffer cache _by @Christian Kellner_

- **2021-08-14**: devices/loopback: it is flush_buf not flushbuf _by @Christian Kellner_

- **2021-08-17**: stages: add org.osbuild.ostree.passwd _by @Martin Sehnoutka_

- **2021-08-17**: test: use and require explicit exports _by @Christian Kellner_

- **2021-08-18**: 31 _by @Christian Kellner_

- **2021-08-18**: stages: add org.osbuild.gzip to compress files _by @Diaa Sami_

- **2021-08-18**: stages: add org.osbuild.gzip to compress files _by @Diaa Sami_

- **2021-08-18**: schutzbot: update images for RHEL 9 _by @Ondřej Budai_

- **2021-08-19**: Don't save name or timestamp for compressed file _by @Diaa Sami_

- **2021-08-19**: Don't save name or timestamp for compressed file _by @Diaa Sami_

- **2021-08-19**: packit: create downstream prs on release _by @Christian Kellner_

- **2021-08-20**: runners: add Fedora 36 runner _by @Christian Kellner_

- **2021-08-20**: stages/lvm2.metadata: fix typo in regex _by @Christian Kellner_

- **2021-08-22**: stages/grub2: add new `uefi.unified` option _by @Christian Kellner_

- **2021-08-23**: inputs/ostree.checkout: don't overwrite refs _by @Christian Kellner_

- **2021-08-23**: 32 _by @Tom Gundersen_

- **2021-08-25**: stages/grub2: greenboot support _by @Christian Kellner_

- **2021-08-25**: 33 _by @Simon Steinbeiss_

- **2021-08-25**: 33 _by @Simon Steinbeiss_

- **2021-08-27**: stages/ostree.deploy: add remote option _by @Christian Kellner_

- **2021-08-27**: stages/ostree.pull: add remote parameter _by @Christian Kellner_

- **2021-08-27**: test/data: use cloud-init in ostree image _by @Christian Kellner_

- **2021-08-29**: stages/bootiso.mono: support for aarch64 tempates _by @Christian Kellner_

- **2021-08-29**: stages/kickstart: add schema for remote option _by @Christian Kellner_

- **2021-08-29**: 34 _by @Tom Gundersen_

- **2021-08-29**: stages/kickstart: quote ssh-key _by @Christian Kellner_

- **2021-08-29**: 35 _by @Tom Gundersen_


## 2021-09 (40 commits)

- **2021-09-02**: packit: Drop the COPR jobs _by @Simon Steinbeiss_

- **2021-09-03**: stages/kickstart: set passwords with --iscrypted _by @Achilleas Koutsou_

- **2021-09-03**: util/rhsm: Check if repositories is None before iterating _by @Sanne Raymaekers_

- **2021-09-03**: util/rhsm: Check if repositories is None before iterating _by @Sanne Raymaekers_

- **2021-09-06**: Add new `org.osbuild.tuned` stage for setting active TuneD profile _by @Tomas Hozza_

- **2021-09-07**: Add a new `org.osbuild.dnf.config` stage for configuring DNF _by @Tomas Hozza_

- **2021-09-07**: Add a new stage for configuring SELinux state on the system _by @Tomas Hozza_

- **2021-09-07**: Add a new stage `org.osbuild.tmpfilesd` for configuring tmpfiles.d _by @Tomas Hozza_

- **2021-09-08**: CI: stop building and testing for Fedora _by @Martin Sehnoutka_

- **2021-09-08**: Add a new stage for configuring `pam_limits` module _by @Tomas Hozza_

- **2021-09-08**: 36 _by @Diaa Sami_

- **2021-09-08**: Add a new stage for setting kernel parameters via sysctl.d _by @Tomas Hozza_

- **2021-09-08**: packit: Propose PRs to all Fedoras _by @Simon Steinbeiss_

- **2021-09-08**: packit: Propose PRs to all Fedoras _by @Simon Steinbeiss_

- **2021-09-09**: ostree.config: add `bootloader` config option _by @Christian Kellner_

- **2021-09-13**: Add support for defining variables from other variables or basic expression ⭐ _by @Pierre-Yves Chibon_

- **2021-09-13**: stages: pam_limits.conf → pam.limits.conf _by @Christian Kellner_

- **2021-09-14**: Copy the local_vars dictionary to avoid eval modifying it _by @Pierre-Yves Chibon_

- **2021-09-14**: tests: enable testing on RHEl-8.5 and RHEL-9.0 _by @Jakub Rusz_

- **2021-09-15**: Fix the assert as `.sort()`  returns None _by @Pierre-Yves Chibon_

- **2021-09-16**: sources: port to host services _by @Christian Kellner_

- **2021-09-21**: schutzbot: Update terraform sha _by @Sanne Raymaekers_

- **2021-09-21**: ci: trigger gitlab ci via workflow run event _by @Christian Kellner_

- **2021-09-21**: ci: trigger gitlab ci via workflow run event _by @Christian Kellner_

- **2021-09-22**: stages/qemu: fix 'compat' option _by @Christian Kellner_

- **2021-09-22**: 37 _by @Martin Sehnoutka_

- **2021-09-23**: host: properly clean up passed fds _by @Christian Kellner_

- **2021-09-23**: test/host: add check for call with fds _by @Christian Kellner_

- **2021-09-23**: sources: pass items via temporary file _by @Christian Kellner_

- **2021-09-24**: host: raise a protocol error for empty messages _by @Christian Kellner_

- **2021-09-24**: test/host: checks for invalid fd handling _by @Christian Kellner_

- **2021-09-24**: host: check reply_fds before sending them _by @Christian Kellner_

- **2021-09-24**: 37.1 _by @Simon Steinbeiss_

- **2021-09-24**: 38 _by @Simon Steinbeiss_

- **2021-09-24**: 38 _by @Simon Steinbeiss_

- **2021-09-27**: .github: Use the workflow_run event data in trigger-gitlab _by @Sanne Raymaekers_

- **2021-09-27**: .github: Get PR number from sha _by @Sanne Raymaekers_

- **2021-09-29**: ci: split out checks from tests _by @Christian Kellner_

- **2021-09-29**: ci: trigger gitlab from checks not tests _by @Christian Kellner_

- **2021-09-30**: docs: document osbuild and selinux integration _by @Christian Kellner_


## 2021-10 (69 commits)

- **2021-10-04**: tests/ci: Switch to testing on 8.4 GA _by @Jakub Rusz_

- **2021-10-04**: mockbuild: add RHEL 8.6 _by @Achilleas Koutsou_

- **2021-10-04**: CI: rename rhel-8.5 runners to rhel-8.5-nightly _by @Achilleas Koutsou_

- **2021-10-04**: devices: add device path helper functions _by @Christian Kellner_

- **2021-10-05**: packit: enable builds on ppc64le _by @Tomas Hozza_

- **2021-10-05**: monitor: classes for new progress monitor _by @Achilleas Koutsou_

- **2021-10-05**: monitor: JSONProgressMonitor class _by @Achilleas Koutsou_

- **2021-10-05**: monitor: add origin to log for all monitor classes _by @Achilleas Koutsou_

- **2021-10-05**: test: add tests for new monitor and its components _by @Achilleas Koutsou_

- **2021-10-05**: main: add --json-mode argument _by @Achilleas Koutsou_

- **2021-10-05**: buildroot: add origin to log messages _by @Achilleas Koutsou_

- **2021-10-06**: README: Add a link to our developer guide _by @Simon Steinbeiss_

- **2021-10-06**: README: Add a link to our developer guide _by @Simon Steinbeiss_

- **2021-10-06**: 39 _by @Thomas Lavocat_

- **2021-10-06**: .github: Write PR data to a file first in trigger-gitlab _by @Sanne Raymaekers_

- **2021-10-08**: schema/v2: make mount source and target optional _by @Christian Kellner_

- **2021-10-08**: meta: allow mounts for all stages _by @Christian Kellner_

- **2021-10-08**: mounts: separate file system mount service _by @Christian Kellner_

- **2021-10-08**: mounts: allow empty returns from service _by @Christian Kellner_

- **2021-10-08**: mounts: include tree directory in arguments _by @Christian Kellner_

- **2021-10-08**: test/data: use ostree.deployment in fedora image _by @Christian Kellner_

- **2021-10-11**: devices/loopback: remove extra "'" from print _by @Christian Kellner_

- **2021-10-11**: stages/grub2.inst: ensure /var/tmp exists _by @Christian Kellner_

- **2021-10-12**: tests: enable testing on aarch64 RHEL _by @Jakub Rusz_

- **2021-10-12**: stages/parted: new stage to partition a device _by @Christian Kellner_

- **2021-10-12**: test/data: add RHEL 7 manifests _by @Christian Kellner_

- **2021-10-12**: test/stages: add check for `parted` stage _by @Christian Kellner_

- **2021-10-12**: runners: add rhel7 runner _by @Christian Kellner_

- **2021-10-15**: Switch to simple upstream releases _by @Simon Steinbeiss_

- **2021-10-15**: Switch to simple upstream releases _by @Simon Steinbeiss_

- **2021-10-15**: Bump version numbers ahead of release _by @Simon Steinbeiss_

- **2021-10-15**: Bump version numbers ahead of release _by @Simon Steinbeiss_

- **2021-10-18**: devices: introduce new device manager class _by @Christian Kellner_

- **2021-10-18**: mounts: introduce new mount manager class _by @Christian Kellner_

- **2021-10-18**: mounts: change schema meta information _by @Christian Kellner_

- **2021-10-18**: mounts: add new ostree.deployment service _by @Christian Kellner_

- **2021-10-19**: Fix GitHub Action tag pattern _by @Simon Steinbeiss_

- **2021-10-19**: Fix GitHub Action tag pattern _by @Simon Steinbeiss_

- **2021-10-20**: osbuild-mpp: Add mpp-eval _by @Alexander Larsson_

- **2021-10-20**: osbuild-mpp: Add mpp-join _by @Alexander Larsson_

- **2021-10-20**: osbuild-mpp: Allow using formating in depsolver node _by @Alexander Larsson_

- **2021-10-20**: osbuild-mpp: Better handling of -D overrides _by @Alexander Larsson_

- **2021-10-20**: osbuild-mpp: Better handling of variable defaults and propagation _by @Alexander Larsson_

- **2021-10-20**: osbuild-mpp: Set the "arch" variable to the current rpm arch _by @Alexander Larsson_

- **2021-10-21**: ci: don't register the runners _by @Ondřej Budai_

- **2021-10-21**: deploy: update to the latest composer commit _by @Ondřej Budai_

- **2021-10-21**: gitlab: don't save journal _by @Ondřej Budai_

- **2021-10-21**: mockbuild: rotate a variable name _by @Ondřej Budai_

- **2021-10-21**: trigger-gitlab: do not interpret the fetch_pulls outputs _by @Ondřej Budai_

- **2021-10-21**: mockbuild: reuse mock repos from the system ones _by @Ondřej Budai_

- **2021-10-22**: osbuild: enable download only mode _by @Christian Kellner_

- **2021-10-23**: formats/v1: remove implicit assembler export _by @Christian Kellner_

- **2021-10-23**: cli: check if exports are valid early _by @Christian Kellner_

- **2021-10-24**: formats/v1: propagate build pipeline status _by @Christian Kellner_

- **2021-10-25**: mpp: fix long options _by @Christian Kellner_

- **2021-10-25**: osbuild: on-demand building of pipelines _by @Christian Kellner_

- **2021-10-25**: manifest: implement pipeline depsolving _by @Christian Kellner_

- **2021-10-26**: ci: remove 8.5 nightly testing _by @Ondřej Budai_

- **2021-10-26**: stages: add new org.osbuild.fdo stage _by @Christian Kellner_

- **2021-10-27**: runners: add new centos9 runner _by @Christian Kellner_

- **2021-10-27**: tools/osbuild-mpp: add ability to embed data _by @Christian Kellner_

- **2021-10-29**: pipeline: don't bind-mount /boot from the host _by @Christian Kellner_

- **2021-10-29**: buildroot: make mounting /boot optional _by @Christian Kellner_

- **2021-10-29**: setup.cfg: increase max-statements to 75 _by @Christian Kellner_

- **2021-10-29**: stages/grub2.legacy: new stage for non-bls config _by @Christian Kellner_

- **2021-10-30**: objectstore: don't store objects by their treesum _by @Tom Gundersen_

- **2021-10-31**: stages/pwquality.conf: set pwquality configuration _by @Tom Gundersen_

- **2021-10-31**: stages/waagent.conf: set WALinuxAgent configuration _by @Tom Gundersen_

- **2021-10-31**: stages/sshd.config: set sshd configuration _by @Tom Gundersen_


## 2021-11 (71 commits)

- **2021-11-01**: Let schutzbot do the post-release version bump _by @Simon Steinbeiss_

- **2021-11-01**: Let schutzbot do the post-release version bump _by @Simon Steinbeiss_

- **2021-11-01**: Let schutzbot do the post-release version bump _by @Simon Steinbeiss_

- **2021-11-03**: stages/lvm2.create: fix 'size' and add 'extents' _by @Christian Kellner_

- **2021-11-03**: stages/cloud-init: add support for configuring Azure datasource _by @Achilleas Koutsou_

- **2021-11-03**: stages/grub2: add support for terminal, serial and timeout config _by @Ondřej Budai_

- **2021-11-03**: stages/cloud-init: add support for configuring reporting handlers _by @Achilleas Koutsou_

- **2021-11-03**: Support 'install' command in org.osbuild.modprobe stage _by @Tomas Hozza_

- **2021-11-03**: Post release version bump _by @msehnout_

- **2021-11-03**: test/cloud-init: add new options to stage test _by @Achilleas Koutsou_

- **2021-11-04**: stages/cloud-init: add support for configuring output logging _by @Achilleas Koutsou_

- **2021-11-04**: stages/selinux: ability to force an auto-relabel _by @Christian Kellner_

- **2021-11-04**: stages/authconfig: run authconfig _by @Tom Gundersen_

- **2021-11-04**: Add new `org.osbuild.yum.config` stage _by @Tomas Hozza_

- **2021-11-04**: stages/cloud-init: disable default_flow_style when writing configs _by @Achilleas Koutsou_

- **2021-11-04**: stages: add new org.osbuild.cron.script stage _by @Christian Kellner_

- **2021-11-04**: stages/yum.config: add an option to configure langpacks plugin _by @Ondřej Budai_

- **2021-11-05**: stages/rhsm: extract plugins defintion _by @Christian Kellner_

- **2021-11-05**: stages/rhsm: add support to configure yum plugins _by @Christian Kellner_

- **2021-11-07**: manifests/ostree-image: convert to LUKS _by @Christian Kellner_

- **2021-11-07**: stages: add new luks2 stage _by @Christian Kellner_

- **2021-11-07**: formats/v2: fix describe for mount without source _by @Christian Kellner_

- **2021-11-08**: stages: add new org.osbuild.crypttab stage _by @Christian Kellner_

- **2021-11-08**: Post release version bump _by @ochosi_

- **2021-11-09**: ci: update to latest osbuild ci image _by @Christian Kellner_

- **2021-11-10**: packit: Use upstream github release description _by @Simon Steinbeiss_

- **2021-11-10**: packit: Use upstream github release description _by @Simon Steinbeiss_

- **2021-11-12**: test: capture full log in compile _by @Christian Kellner_

- **2021-11-12**: test/lvm2: use LoopControl.loop_for_fd _by @Christian Kellner_

- **2021-11-12**: setup: disable new pylint warnings _by @Christian Kellner_

- **2021-11-15**: osbuild-mpp: Break out helper function _by @Alexander Larsson_

- **2021-11-15**: osbuild: Add org.osbuild.gunzip stage _by @Alexander Larsson_

- **2021-11-15**: packit: enable copr build for CS9 _by @Ondřej Budai_

- **2021-11-16**: osbuild-mpp: Support mpp-if _by @Alexander Larsson_

- **2021-11-16**: osbuild-mpp: extract finding files and opening _by @Christian Kellner_

- **2021-11-16**: test: use new `mpp-embed` in tests _by @Christian Kellner_

- **2021-11-17**: Post release version bump _by @kingsleyzissou_

- **2021-11-18**: osbuild-mpp: Report the path of the json file when parsing fails _by @Alexander Larsson_

- **2021-11-18**: buildroot: mask /proc/cmdline _by @Christian Kellner_

- **2021-11-18**: test/buildroot: convert to pytest _by @Christian Kellner_

- **2021-11-18**: buildroot: create var inside a generic temp dir _by @Christian Kellner_

- **2021-11-18**: osbuild-mpp: Support loading yaml as well as json files _by @Alexander Larsson_

- **2021-11-18**: packit: enable copr builds for CS9 on main _by @Ondřej Budai_

- **2021-11-18**: test/stages: basic gunzip stage test _by @Christian Kellner_

- **2021-11-19**: tests/ci: add sonarqube scan _by @Jakub Rusz_

- **2021-11-19**: buildroot: isolate environment from the host _by @Christian Kellner_

- **2021-11-19**: spec: require python3-pyyaml for osbuild-tools _by @Christian Kellner_

- **2021-11-22**: osbuild-mpp: Support mpp-pipelines to include all or a subset of the pipelines _by @Alexander Larsson_

- **2021-11-22**: osbuild-mpp: Fix default value for ManifestV2.pipelines _by @Alexander Larsson_

- **2021-11-22**: osbuild-mpp: Be more careful about keys existing _by @Alexander Larsson_

- **2021-11-22**: osbuild-mpp: Support nested includes _by @Alexander Larsson_

- **2021-11-22**: devices/lvm2.lv: initialize fullname member _by @Christian Kellner_

- **2021-11-23**: spec: split out lvm2 support into sub-package _by @Christian Kellner_

- **2021-11-23**: spec: split out luks2 support into sub-package _by @Christian Kellner_

- **2021-11-23**: ci: run ostree image tests via Schutbot _by @Christian Kellner_

- **2021-11-24**: ci: switch to rhel-9 runners _by @Jakub Rusz_

- **2021-11-24**: mockbuild: remove beta from rhel-9 template _by @Jakub Rusz_

- **2021-11-24**: ci: make jobs interruptible _by @Jakub Rusz_

- **2021-11-25**: osbuild-mpp: Allow included files to define partitions too _by @Alexander Larsson_

- **2021-11-25**: osbuild-mpp: Allow mpp-define-image nodes to use formating _by @Alexander Larsson_

- **2021-11-25**: osbuild: added a configuable timeout for package installation _by @AaronH88_

- **2021-11-25**: Add mkinitcpio stage _by @Jelle van der Waa_

- **2021-11-25**: gitignore: Ignore generated man pages _by @Jelle van der Waa_

- **2021-11-26**: stages/ostree.fillvar: fill the correct var _by @Christian Kellner_

- **2021-11-26**: stages/grub2.inst: Make grub-mkimage binary configurable _by @Jelle van der Waa_

- **2021-11-29**: test: test buildroot read_with_timeout function _by @AaronH88_

- **2021-11-29**: test/stages: export tree and compare that _by @Christian Kellner_

- **2021-11-30**: schutzbot: drop send_webhook.py script _by @Ondřej Budai_

- **2021-11-30**: test/stages: ensure we always have a `tree` _by @Christian Kellner_

- **2021-11-30**: osbuild-mpp: Add support for a pacman resolver _by @Achilleas Koutsou_

- **2021-11-30**: stages: add new org.os.build.pacman and org.osbuild.pacman.conf stage _by @Achilleas Koutsou_


## 2021-12 (47 commits)

- **2021-12-01**: Post release version bump _by @achilleas-k_

- **2021-12-01**: util/rmrf: handle broken symlinks _by @Christian Kellner_

- **2021-12-02**: osbuild-mpp: Apply autopep8 _by @Jelle van der Waa_

- **2021-12-02**: osbuild-mpp: ConstructorError was undefined _by @Jelle van der Waa_

- **2021-12-02**: mounts/ostree.deployment: initialize fields _by @Christian Kellner_

- **2021-12-02**: test/osbuild: add order check for on_demand _by @Christian Kellner_

- **2021-12-02**: loop: add new `on_close` callback to `Loop` _by @Christian Kellner_

- **2021-12-02**: loop: add setup callback to `loop_for_fd` _by @Christian Kellner_

- **2021-12-04**: ci: initial mergify configuration _by @Christian Kellner_

- **2021-12-06**: sshd.config stage: support PermitRootLogin option _by @Tomas Hozza_

- **2021-12-06**: buildroot: rename `stage_timeout` to `timeout` _by @Christian Kellner_

- **2021-12-06**: buildroot: small whitespace fix _by @Christian Kellner_

- **2021-12-06**: pipeline: rename stage_timeout in Stage.run _by @Christian Kellner_

- **2021-12-06**: pipeline: fix small whitespace issue _by @Christian Kellner_

- **2021-12-06**: test/buildroot: test timeout at the `run` level _by @Christian Kellner_

- **2021-12-06**: stages: remove org.osbuild.test.timeout _by @Christian Kellner_

- **2021-12-06**: main_cli: refine the `--stage-timeout` help text _by @Christian Kellner_

- **2021-12-06**: [skip ci] ci: don't require branch protection _by @Christian Kellner_

- **2021-12-06**: [skip ci] ci: accept LGTM neutral (mergify) _by @Christian Kellner_

- **2021-12-06**: make: require clean git for make make _by @Christian Kellner_

- **2021-12-06**: [skip ci] ci: remove label _after_ pr is merged _by @Christian Kellner_

- **2021-12-06**: [skip ci] ci: reviews only for queuing _by @Christian Kellner_

- **2021-12-07**: devices/loopback: inhibit udev rules by default _by @Christian Kellner_

- **2021-12-07**: devices: add new org.osbuild.luks2 _by @Christian Kellner_

- **2021-12-07**: Add new stage for creating YUM / DNF repo files _by @Tomas Hozza_

- **2021-12-08**: devices: add custom udev rule inhibitor mechanism _by @Christian Kellner_

- **2021-12-08**: buildroot: set container env variable _by @Christian Kellner_

- **2021-12-08**: [skip ci] ci: review PRs for dependabot _by @Christian Kellner_

- **2021-12-08**: [skip ci] ci: preserve reviews across rebase _by @Christian Kellner_

- **2021-12-08**: [skip ci] ci: switch to using automerge _by @Christian Kellner_

- **2021-12-08**: stages/org.osbuild.dnf.config: Edit /etc/dnf/dnf.conf _by @Sanne Raymaekers_

- **2021-12-08**: stages/users: Explicitly create a home directory _by @Jelle van der Waa_

- **2021-12-08**: [skip ci] ci: do not require label for rebase _by @Christian Kellner_

- **2021-12-08**: [skip ci] ci: remove automerge again _by @Christian Kellner_

- **2021-12-09**: ci: update osbuild-ci containers image with pacman _by @Jelle van der Waa_

- **2021-12-10**: release-action: Send notification to our Slack channel [#3] _by @Simon Steinbeiss_

- **2021-12-10**: release-action: Send notification to our Slack channel [#3] _by @Simon Steinbeiss_

- **2021-12-13**: Add new stage for configuring DNF Automatic _by @Tomas Hozza_

- **2021-12-16**: Post release version bump _by @ochosi_

- **2021-12-16**: stages: allow using sysconfig stage multiple times. _by @Tomas Hozza_

- **2021-12-17**: test/osbuild: check devices, mounts schema _by @Christian Kellner_

- **2021-12-17**: stages/grub2: extract uuid js schema definition _by @Christian Kellner_

- **2021-12-17**: stages/grub2: fix whitespace in docstring _by @Christian Kellner_

- **2021-12-17**: stages/grub2: ability to not write kernel cmdline _by @Christian Kellner_

- **2021-12-17**: test/data: don't write cmdline in grub2 _by @Christian Kellner_

- **2021-12-22**: Fix typo in tar stage schema option enum _by @Tomas Hozza_

- **2021-12-24**: stages: Respect grub_home for grub legacy boot _by @Jelle van der Waa_


## 2022-01 (20 commits)

- **2022-01-03**: stages/org.osbuild.pacman: Make /dev/stdin available _by @Jelle van der Waa_

- **2022-01-04**: stages/kickstart: remove dead code _by @Ondřej Budai_

- **2022-01-04**: stages/kickstart: ensure a newline at the end of the file _by @Ondřej Budai_

- **2022-01-04**: stages: Remove excess whitespace between words _by @Jelle van der Waa_

- **2022-01-05**: schutzbot: remove ssh keys of team member that left us _by @Ondřej Budai_

- **2022-01-07**: Post release version bump _by @thozza_

- **2022-01-07**: Add the option of compressing using lz4 _by @Thomas Lavocat_

- **2022-01-14**: inputs/org.osbuild.tree: fix typo _by @Jelle van der Waa_

- **2022-01-15**: stages: add vagrant stage for libvirt _by @Jelle van der Waa_

- **2022-01-19**: Post release version bump _by @ochosi_

- **2022-01-20**: pipeline: remove build_tree return value _by @Christian Kellner_

- **2022-01-20**: pipeline: do not return tree from build_stages _by @Christian Kellner_

- **2022-01-20**: pipeline: use deque to track stages to be built _by @Christian Kellner_

- **2022-01-25**: test/ci: fix sonarqube run on main _by @Jakub Rusz_

- **2022-01-25**: bootiso: add the option to compress using lz4 _by @Thomas Lavocat_

- **2022-01-26**: Add support for installing containers in images _by @Alexander Larsson_

- **2022-01-28**: util/linux: fix BLK_IOC_FLSBUF on ppc64le _by @Christian Kellner_

- **2022-01-28**: stages: add the ability to configure pacman repos _by @Jelle van der Waa_

- **2022-01-28**: stages: add pacman keyring stage _by @Jelle van der Waa_

- **2022-01-31**: obuild-mpp: Add process_stage() helper _by @Alexander Larsson_


## 2022-02 (40 commits)

- **2022-02-02**: sources test: Support custom mimetypes in http server _by @Alexander Larsson_

- **2022-02-02**: Update to the latest osbuild-ci container (with skopeo) _by @Alexander Larsson_

- **2022-02-02**: tests/ci: fix sonarqube analysis for main branch _by @Jakub Rusz_

- **2022-02-02**: Post release version bump _by @jkozol_

- **2022-02-03**: Add skopeo to f34-build-v2 manifest _by @Alexander Larsson_

- **2022-02-03**: test: Add skopeo tests _by @Alexander Larsson_

- **2022-02-04**: BuildRoot: Support adding custom env vars _by @Alexander Larsson_

- **2022-02-04**: v2: Add source-epoch key in pipeline declaration and pass to buildroot _by @Alexander Larsson_

- **2022-02-04**: Pipeline: Pass down the source-epoch to stages via the meta key _by @Alexander Larsson_

- **2022-02-04**: oci-archive stage: Use source-epoch as creation data _by @Alexander Larsson_

- **2022-02-04**: org.osbuild.oci-archive: Try to create more reproducible images _by @Alexander Larsson_

- **2022-02-08**: runners: add rhel-87 _by @Ondřej Budai_

- **2022-02-08**: ci: update to 8.5 ga runners _by @Jakub Rusz_

- **2022-02-08**: Pass source-epoch to stages only if set _by @Alexander Larsson_

- **2022-02-08**: ci: remove fedora-33 and add fedora-35 _by @Jakub Rusz_

- **2022-02-09**: osbuild-mpp: Support mpp-resolve-image for container images _by @Alexander Larsson_

- **2022-02-09**: test: fix executable test _by @Christian Kellner_

- **2022-02-09**: ci: add test_executable to test matrix _by @Christian Kellner_

- **2022-02-10**: inputs/org.osbuild.containers: Drop format and file options _by @Alexander Larsson_

- **2022-02-10**: Update the skope test stage _by @Alexander Larsson_

- **2022-02-13**: pipeline: simplify short circuit code _by @Christian Kellner_

- **2022-02-13**: pipeline: always invoke monitor.finish _by @Christian Kellner_

- **2022-02-14**: Fix type orci-archive/oci-archive _by @Roy Golan_

- **2022-02-14**: host: add support for emitting signals _by @Thomas Lavocat_

- **2022-02-15**: skopeo stage: remove overlay/backingFsBlockDev file after install _by @Alexander Larsson_

- **2022-02-15**: stages: add clevis-luks-bind stage _by @Antonio Murdaca_

- **2022-02-15**: stages: add luks remove-key stage _by @Antonio Murdaca_

- **2022-02-15**: util/path: new clamp mtime function _by @Christian Kellner_

- **2022-02-16**: Post release version bump _by @chloenayon_

- **2022-02-21**: stages/oci-archive: fix creation time format _by @Christian Kellner_

- **2022-02-22**: rpmbuild: run on centos-9 _by @Jakub Rusz_

- **2022-02-22**: stages: add org.osbuild.pacman.mirrorlist.conf _by @Jelle van der Waa_

- **2022-02-22**: test: update arch manifests for new stages _by @Jelle van der Waa_

- **2022-02-23**: test/data: include bootable fedora image with btrfs _by @Ondřej Budai_

- **2022-02-23**: Post release version bump _by @ochosi_

- **2022-02-25**: ci/deploy: use public EPEL-9 _by @Jakub Rusz_

- **2022-02-25**: Add RHEL-9.1 runner _by @Tomas Hozza_

- **2022-02-27**: util/udev: fix path for udev device inhibitor _by @Christian Kellner_

- **2022-02-27**: Post release version bump _by @ochosi_

- **2022-02-28**: Extend firewall stage to set the default zone _by @Tomas Hozza_


## 2022-03 (23 commits)

- **2022-03-01**: stages/grub2: option to configure GRUB_DEFAULT _by @Christian Kellner_

- **2022-03-01**: devices/lvm2.lv: separate stdout and stderr _by @Christian Kellner_

- **2022-03-01**: test/lvm2: separate stdout and stderr _by @Christian Kellner_

- **2022-03-02**: Post release version bump _by @lavocatt_

- **2022-03-02**: runners: add org.osbuild.fedora37 _by @Christian Kellner_

- **2022-03-03**: stages/sfdisk: support changing GPT partition attribute bits _by @Enric Balletbo i Serra_

- **2022-03-03**: stages/firewall: fix fail when setting only the default zone _by @Tomas Hozza_

- **2022-03-03**: stages/rpm: option to import gpg keys from tree _by @Christian Kellner_

- **2022-03-04**: Post release version bump _by @ochosi_

- **2022-03-08**: stages: fix ostree config stage _by @Antonio Murdaca_

- **2022-03-08**: ignition: fix ignition_network_kcmdline _by @Antonio Murdaca_

- **2022-03-09**: Packit: build SRPMs in Copr _by @Laura Barcziova_

- **2022-03-11**: sources/curl: don't limit total download time _by @Tom Gundersen_

- **2022-03-17**: stages/selinux: directly call setfilecon _by @Christian Kellner_

- **2022-03-18**: util/selinux: define XATTR_NAME_SELINUX _by @Christian Kellner_

- **2022-03-18**: test: convert util.selinux test to pytest _by @Christian Kellner_

- **2022-03-18**: util/selinux: add setfilecon method _by @Christian Kellner_

- **2022-03-22**: stages/rpm: don't verify signatures during install _by @Tomas Hozza_

- **2022-03-23**: test: add new test suite for 'meta' module _by @Christian Kellner_

- **2022-03-23**: meta: new host runner detection logic _by @Christian Kellner_

- **2022-03-23**: Enable scheduled upstream releases _by @Simon Steinbeiss_

- **2022-03-23**: Enable scheduled upstream releases _by @Simon Steinbeiss_

- **2022-03-24**: Post release version bump _by @schutzbot_


## 2022-04 (37 commits)

- **2022-04-04**: Add unit test for `org.osbuild.qemu` stage _by @Tomas Hozza_

- **2022-04-04**: Stages: support `vmdk` subformat in the `qemu` stage _by @Tomas Hozza_

- **2022-04-07**: Support VMDK subformat in qemu assembler _by @Tomas Hozza_

- **2022-04-08**: Schutzfile: add Schutzfile _by @Jakub Rusz_

- **2022-04-08**: Schutzfile: add Schutzfile _by @Jakub Rusz_

- **2022-04-08**: mockbuild: use rpmrepo in mock templates _by @Jakub Rusz_

- **2022-04-08**: mockbuild: use rpmrepo in mock templates _by @Jakub Rusz_

- **2022-04-08**: tools: add set-env-variables.sh _by @Jakub Rusz_

- **2022-04-08**: ci: run ci-details.sh _by @Jakub Rusz_

- **2022-04-12**: workflows/trigger-gitlab: run Gitlab CI in new image-builder project _by @Jakub Rusz_

- **2022-04-12**: sources: generalizing download method _by @Thomas Lavocat_

- **2022-04-12**: inputs/containers: remove unneeded input _by @Christian Kellner_

- **2022-04-12**: inputs/container: prefix unused arguments with _ _by @Christian Kellner_

- **2022-04-12**: inputs/ostree: fix typo _by @Christian Kellner_

- **2022-04-12**: inputs/tree: enforce constraints for plain refs _by @Christian Kellner_

- **2022-04-12**: inputs/ostree: extract per-ref options schema _by @Christian Kellner_

- **2022-04-12**: inputs: support array of objects references _by @Christian Kellner_

- **2022-04-13**: Post release version bump _by @schutzbot_

- **2022-04-14**: Support specifying multiple devices in all mkfs versions (like xfs) _by @Alexander Larsson_

- **2022-04-19**: buildroot: don't explicitly add CAP_MAC_ADMIN _by @Christian Kellner_

- **2022-04-20**: test/util: convert util_linux to pytest _by @Christian Kellner_

- **2022-04-21**: test/fmt_v2: add simple check for input references _by @Christian Kellner_

- **2022-04-21**: util/linux: add capability utilities _by @Christian Kellner_

- **2022-04-22**: buildroot: ability to drop capabilities _by @Christian Kellner_

- **2022-04-22**: pipeline: retain minimal required capabilities _by @Christian Kellner_

- **2022-04-22**: meta: ability to specify capabilities for stages _by @Christian Kellner_

- **2022-04-22**: devices/lvm2.lv: add support for lvm devices files _by @Christian Kellner_

- **2022-04-22**: devices/lvm2.lv: add support for lvm devices files _by @Christian Kellner_

- **2022-04-22**: pipeline: drop CAP_MAC_ADMIN by default _by @Christian Kellner_

- **2022-04-25**: test: remove old `pipelines` directory _by @Christian Kellner_

- **2022-04-26**: pipeline: drop CAP_{NET_ADMIN,SYS_PTRACE} caps _by @Christian Kellner_

- **2022-04-27**: Post release version bump _by @schutzbot_

- **2022-04-27**: util/ostree: new class to store subordinate ids _by @Christian Kellner_

- **2022-04-27**: stage/ostree.passwd: also merge /etc/sub{u,g}id _by @Christian Kellner_

- **2022-04-28**: post-release version bump _by @Ondřej Budai_

- **2022-04-28**: gitlab: limit the CI _by @Ondřej Budai_

- **2022-04-29**: org.osbuild.luks2.format: Support dm-integrity _by @Alexander Larsson_


## 2022-05 (35 commits)

- **2022-05-05**: pipeline: separate object creation from access _by @Christian Kellner_

- **2022-05-05**: stages: add new org.osbuild.udev.rules stage _by @Christian Kellner_

- **2022-05-06**: stages: add oscap-remediation stage _by @Gianluca Zuccarelli_

- **2022-05-06**: monitor: properly initialize timer_start _by @Christian Kellner_

- **2022-05-06**: test/monitor: properly initialize `output` _by @Christian Kellner_

- **2022-05-06**: loop: silence W0201 (attribute outside init) in set_status _by @Christian Kellner_

- **2022-05-06**: monitor: small whites pace fix _by @Christian Kellner_

- **2022-05-06**: setup.cfg: enable attribute-defined-outside-init _by @Christian Kellner_

- **2022-05-06**: sources: check if ostree object exists in cache _by @Thomas Lavocat_

- **2022-05-09**: tests/objectstore: remove "duplicate" test case _by @Christian Kellner_

- **2022-05-10**: sources: generalize cache generation _by @Thomas Lavocat_

- **2022-05-10**: sources: introduce per-source content_type _by @Thomas Lavocat_

- **2022-05-10**: sources: tidy the download method _by @Thomas Lavocat_

- **2022-05-10**: sources: provide an unverified tmpdir _by @Thomas Lavocat_

- **2022-05-10**: packit: Enable Koji build integration _by @Simon Steinbeiss_

- **2022-05-10**: packit: Enable Koji build integration _by @Simon Steinbeiss_

- **2022-05-10**: ostree: show commit metadata _by @Thomas Lavocat_

- **2022-05-11**: meta: show stage name when schema is missing _by @Simon de Vlieger_

- **2022-05-11**: Post release version bump _by @schutzbot_

- **2022-05-13**: sources: curl max_workers 2 * num_cpus _by @Simon de Vlieger_

- **2022-05-16**: stages/udev.rules: use correct separator _by @Christian Kellner_

- **2022-05-16**: stages/ostree.passwd: fix subid source path _by @Christian Kellner_

- **2022-05-19**: objectstore: remove unused method from Object _by @Christian Kellner_

- **2022-05-21**: test/data: add gdisk to fedora 34 v2 build root _by @Christian Kellner_

- **2022-05-21**: stages: add new sgdisk stage _by @Christian Kellner_

- **2022-05-23**: COMPOSER-1576: Start building RPMs on 8.6 & 9.0 GA _by @Alexander Todorov_

- **2022-05-23**: COMPOSER-1593: Retire Fedora 34 from CI _by @Alexander Todorov_

- **2022-05-25**: Post release version bump _by @schutzbot_

- **2022-05-28**: stages/grub2.legacy: make the "bios" option a bool _by @Christian Kellner_

- **2022-05-28**: stages/grub2.legacy: use `x86` instead of `x64` _by @Christian Kellner_

- **2022-05-28**: stages/grub2.legacy: make schema stricter _by @Christian Kellner_

- **2022-05-28**: stages/grub2.legacy: replace arch with platform _by @Christian Kellner_

- **2022-05-28**: test: add grub2.legacy test _by @Christian Kellner_

- **2022-05-30**: tests: handle `-` in the sfdisk version test _by @Simon de Vlieger_

- **2022-05-30**: test/data: add oscap.remediation tests _by @Gianluca Zuccarelli_


## 2022-06 (41 commits)

- **2022-06-07**: ci: Remove 8.6 & 9.0 nightly repo definitions from Schutzfile _by @Alexander Todorov_

- **2022-06-07**: ci: Disable -nightly test runners for 8.6 and 9.0 _by @Alexander Todorov_

- **2022-06-08**: Post release version bump _by @schutzbot_

- **2022-06-13**: pipeline: remove options from build result _by @Christian Kellner_

- **2022-06-13**: pipeline, fmt: use build result object internally _by @Christian Kellner_

- **2022-06-14**: ci: Adjust release schedule timer _by @Simon Steinbeiss_

- **2022-06-14**: ci: Adjust release schedule timer _by @Simon Steinbeiss_

- **2022-06-14**: Adjust release schedule timer _by @Simon Steinbeiss_

- **2022-06-14**: stages/qemu: expose vpc options _by @Christian Kellner_

- **2022-06-14**: sources: support calling curl with --insecure _by @Achilleas Koutsou_

- **2022-06-15**: mockbuild: update mockbuild script after RHEL-9 GA _by @Jakub Rusz_

- **2022-06-15**: rpmbuild: add RHEL 8.7 and 9.1 nightly _by @Jakub Rusz_

- **2022-06-15**: tests: Update testing to RHEL-8.6 GA _by @Jakub Rusz_

- **2022-06-15**: Schutzfile: update rpmrepo snapshots _by @Jakub Rusz_

- **2022-06-17**: stages/mkfs.fat: pass `-I` command line option _by @Christian Kellner_

- **2022-06-21**: test: manifests testing on each PR _by @Thomas Lavocat_

- **2022-06-21**: test: manifests testing on each PR _by @Thomas Lavocat_

- **2022-06-22**: Post release version bump _by @schutzbot_

- **2022-06-22**: main: add a --version argument _by @Simon de Vlieger_

- **2022-06-22**: rpmbuild: add fedora-36 _by @Jakub Rusz_

- **2022-06-23**: inputs: introduce new input manager class _by @Christian Kellner_

- **2022-06-24**: osbuild-mpp: small python cleanups _by @Christian Kellner_

- **2022-06-24**: stages: add new org.osbuild.rpmkeys.import stage _by @Christian Kellner_

- **2022-06-27**: ci: push tags to gitlab _by @Simon de Vlieger_

- **2022-06-27**: oscap: image build remediation _by @Gianluca Zuccarelli_

- **2022-06-27**: test/data: update oscap.remediation tests _by @Gianluca Zuccarelli_

- **2022-06-28**: stage: add an rhsm.facts stage _by @Simon de Vlieger_

- **2022-06-29**: COMPOSER-1622: Enable testing on Fedora 36 _by @Alexander Todorov_

- **2022-06-29**: tests: run tests on RHEL-9.1 and 8.7 nightly _by @Jakub Rusz_

- **2022-06-29**: stages/oci-archive: specify encoding for `open` _by @Christian Kellner_

- **2022-06-29**: stages/oci-archive: fix comment to use single `#` _by @Christian Kellner_

- **2022-06-29**: stages/oci-archive: make `config` optional in code _by @Christian Kellner_

- **2022-06-29**: stages/dnf.config: specify encondig for `open` _by @Christian Kellner_

- **2022-06-29**: stages/dnf.config: fix schema for `config.main` _by @Christian Kellner_

- **2022-06-29**: stages/dnf.config: add support for `tsflags` _by @Christian Kellner_

- **2022-06-29**: stages/dnf.config: extend documentation _by @Christian Kellner_

- **2022-06-29**: stages/rpm: new option to set `_install_langs` _by @Christian Kellner_

- **2022-06-29**: manifests/fedora-container: only install en locale _by @Christian Kellner_

- **2022-06-29**: stages/rpm.macros: new stage to set rpm macros _by @Christian Kellner_

- **2022-06-29**: manifests/fedora-container: persist _install_langs _by @Christian Kellner_

- **2022-06-29**: git: ignore common virtual env locations _by @Simon de Vlieger_


## 2022-07 (27 commits)

- **2022-07-01**: ci: remove the composer image test _by @Thomas Lavocat_

- **2022-07-01**: ci: remove the composer image test _by @Thomas Lavocat_

- **2022-07-06**: Post release version bump _by @schutzbot_

- **2022-07-06**: osbuild: fix optional-types _by @Simon de Vlieger_

- **2022-07-08**: osbuild: align --help output _by @David Rheinsberg_

- **2022-07-08**: docs: update osbuild(1) _by @David Rheinsberg_

- **2022-07-11**: test/data: include python3-toml in v2 build root _by @Christian Kellner_

- **2022-07-11**: stages: add org.osbuild.containers.storage.conf _by @Christian Kellner_

- **2022-07-13**: source/skopeo: use subprocess.check_output _by @Christian Kellner_

- **2022-07-14**: osbuild: share terminal formats between files _by @Simon de Vlieger_

- **2022-07-19**: stages/skopeo: use extra intermediate download dir _by @Christian Kellner_

- **2022-07-20**: Post release version bump _by @schutzbot_

- **2022-07-20**: stages/users: support a dot inside a username _by @Ondřej Budai_

- **2022-07-22**: mounts/noop: drop wrong host-command reference _by @David Rheinsberg_

- **2022-07-22**: mounts/fat: Xfs -> Fat _by @David Rheinsberg_

- **2022-07-22**: tests: Update OSBUILD_COMPOSER_COMMIT for testing on Fedora 36 _by @Alexander Todorov_

- **2022-07-22**: stages/container.storage.conf: restrict locations _by @Christian Kellner_

- **2022-07-22**: stages/containers.storage.conf: fix filename prop _by @Christian Kellner_

- **2022-07-22**: stages/containers.storage.conf: support pytoml _by @Christian Kellner_

- **2022-07-25**: docs/osbuild-manifest.5: fix typo _by @David Rheinsberg_

- **2022-07-25**: meta: fix lookup of invalid schemata _by @David Rheinsberg_

- **2022-07-25**: schemas/osbuild2: drop trailing spaces _by @David Rheinsberg_

- **2022-07-25**: schemas/osbuild2: mark `version` as required _by @David Rheinsberg_

- **2022-07-25**: meta: fix type annotation of schema input _by @David Rheinsberg_

- **2022-07-27**: Post release version bump _by @schutzbot_

- **2022-07-27**: stages: add instance_configs.cfg.distro _by @fkolwa_

- **2022-07-29**: test/objectstore: use helper to assert contents _by @Christian Kellner_


## 2022-08 (60 commits)

- **2022-08-03**: Post release version bump _by @schutzbot_

- **2022-08-03**: stages/gcp.guest-agent.conf: fix some whitespaces _by @Christian Kellner_

- **2022-08-03**: stages/gcp.guest-agent.conf: add short header _by @Christian Kellner_

- **2022-08-03**: stages/gcp.guest-agent.conf: specify encoding _by @Christian Kellner_

- **2022-08-03**: stages/gcp.guest-agent.conf: warning -> info _by @Christian Kellner_

- **2022-08-04**: Add greenboot configuration management via osbuild _by @Sayan Paul_

- **2022-08-04**: test/pylint: convert to pytest _by @Christian Kellner_

- **2022-08-04**: test/pylint: extract source files into fixture _by @Christian Kellner_

- **2022-08-04**: test: add have_autopep8 method _by @Christian Kellner_

- **2022-08-04**: test/pylint: add autopep8 test _by @Christian Kellner_

- **2022-08-04**: global: fix PEP-8 formatting _by @Christian Kellner_

- **2022-08-04**: osbuild-mpp: Store solver_factory in manifest _by @Alexander Larsson_

- **2022-08-04**: osbuild-mpp: Allow use of mpp-* operations for stages _by @Alexander Larsson_

- **2022-08-04**: ci: add autopep8 check to checks.yml _by @Christian Kellner_

- **2022-08-04**: test/pylint: check error code instead of exception _by @Christian Kellner_

- **2022-08-05**: osbuild-mpp: Use empty string for pipeline name if missing _by @Alexander Larsson_

- **2022-08-05**: osbuild-mpp: Add comment detailing the stage formating _by @Alexander Larsson_

- **2022-08-07**: stages: add new org.osbuild.ostree.encapsulate _by @Christian Kellner_

- **2022-08-07**: test/ostree-image: +fedora-ostree-native-container _by @Christian Kellner_

- **2022-08-08**: manifests: convert ostree commit to format v2 _by @Christian Kellner_

- **2022-08-08**: manifests: use variables in ostree-commit _by @Christian Kellner_

- **2022-08-08**: test/manifests: add generic fedora build manifest _by @Christian Kellner_

- **2022-08-09**: stages/rpm.macros: allow setting of `_dbpath` _by @Christian Kellner_

- **2022-08-09**: stages/rpm: support marking install as ostree _by @Christian Kellner_

- **2022-08-09**: util/mnt: extract `MountGuard` into new module _by @Christian Kellner_

- **2022-08-09**: util/mnt: rename var to avoid future clash _by @Christian Kellner_

- **2022-08-09**: objectstore, move {u,}mount methods to util.mnt _by @Christian Kellner_

- **2022-08-09**: stages/rpm: extract machine-id code into function _by @Christian Kellner_

- **2022-08-09**: stages/rpm: convert the mount code to python _by @Christian Kellner_

- **2022-08-09**: manifests: set rpm/ostree_booted for commit _by @Christian Kellner_

- **2022-08-09**: manifests: upgrade ostree commit, image to F36 _by @Christian Kellner_

- **2022-08-10**: manifests/ostree-commit: update package list _by @Christian Kellner_

- **2022-08-10**: test/manifests: add update repos in ostree-commit _by @Christian Kellner_

- **2022-08-10**: test/manifests: base ostree image on commit _by @Christian Kellner_

- **2022-08-11**: manifests: enable cloud-init services in commit _by @Christian Kellner_

- **2022-08-12**: stages/rpm.macros: new-line terminate values _by @Christian Kellner_

- **2022-08-12**: manifests: set db path in ostree commit _by @Christian Kellner_

- **2022-08-12**: stages/rpm: ability to set database path _by @Christian Kellner_

- **2022-08-15**: runners: add fedora38 _by @Ondřej Budai_

- **2022-08-17**: Post release version bump _by @schutzbot_

- **2022-08-17**: osbuild: setup isort autochecking _by @Simon de Vlieger_

- **2022-08-17**: osbuild: run isort on all files _by @Simon de Vlieger_

- **2022-08-17**: test: run mypy in test-src not in GH actions _by @Simon de Vlieger_

- **2022-08-18**: linting: fix `use-dict-literal` _by @Simon de Vlieger_

- **2022-08-18**: linting: `use-implicit-booleaness-not-comparison` _by @Simon de Vlieger_

- **2022-08-19**: objectstore: small comment fix _by @Christian Kellner_

- **2022-08-19**: objectstore: add clone method for object _by @Christian Kellner_

- **2022-08-19**: objectstore: option to clone object on commit _by @Christian Kellner_

- **2022-08-19**: pipeline: opt out of copy-on-write for objects _by @Christian Kellner_

- **2022-08-19**: test/objectstore: small check for clone on commit _by @Christian Kellner_

- **2022-08-22**: stages/ostree.remotes: support gpgkeypath _by @Achilleas Koutsou_

- **2022-08-22**: stages/ostree.remotes: support contenturl _by @Achilleas Koutsou_

- **2022-08-22**: test/objectstore: always setup a fresh store _by @Christian Kellner_

- **2022-08-22**: objectstore: remove copy on write from object _by @Christian Kellner_

- **2022-08-22**: objectstore: implicit clone based on object ids _by @Christian Kellner_

- **2022-08-22**: pipeline: include mounts in stage checksum _by @Christian Kellner_

- **2022-08-26**: Post release version bump _by @schutzbot_

- **2022-08-31**: Post release version bump _by @schutzbot_

- **2022-08-31**: sources/curl: quote URL paths before downloading _by @Achilleas Koutsou_

- **2022-08-31**: rpmbuild: add fedora-37 _by @Achilleas Koutsou_


## 2022-09 (39 commits)

- **2022-09-01**: packit: Enable Bodhi updates workflow _by @Simon Steinbeiss_

- **2022-09-01**: packit: Enable Bodhi updates workflow _by @Simon Steinbeiss_

- **2022-09-05**: org.osbuild.oci-archive: Support setting Entrypoint _by @Alexander Larsson_

- **2022-09-05**: osbuild-mpp: Add url option to mpp-embed _by @Ygal Blum_

- **2022-09-09**: test/src: improve file enumeration _by @David Rheinsberg_

- **2022-09-09**: osbuild: explicit encodings for `open()` _by @Simon de Vlieger_

- **2022-09-09**: test: explicit encodings for `open()` _by @Simon de Vlieger_

- **2022-09-09**: modules: explicit encodings for `open()` _by @Simon de Vlieger_

- **2022-09-09**: lint: appease autopep8 _by @Simon de Vlieger_

- **2022-09-09**: git: ignore isort commit _by @Simon de Vlieger_

- **2022-09-13**: build: extend pylint suppressions _by @David Rheinsberg_

- **2022-09-13**: stages/greenboot: ignore f-string recommendation _by @David Rheinsberg_

- **2022-09-13**: tree: fix pylint warnings _by @David Rheinsberg_

- **2022-09-13**: osbuild-mpp: fix PartitionTable.__getitem__() bail-out _by @David Rheinsberg_

- **2022-09-13**: osbuild-mpp: fix YAMLError.problem accessors _by @David Rheinsberg_

- **2022-09-13**: osbuild-mpp: implement virtual functions _by @David Rheinsberg_

- **2022-09-13**: osbuild-mpp: avoid symbol shadowing _by @David Rheinsberg_

- **2022-09-13**: osbuild-mpp: fix pylint warnings _by @David Rheinsberg_

- **2022-09-14**: stages/greenboot: avoid new pylint suppressions _by @David Rheinsberg_

- **2022-09-14**: tree: pep8 + linter fixes _by @David Rheinsberg_

- **2022-09-14**: test/isort: print diff _by @David Rheinsberg_

- **2022-09-14**: test/isort: apply diff to full tree _by @David Rheinsberg_

- **2022-09-14**: Post release version bump _by @schutzbot_

- **2022-09-14**: ci: update container and actions _by @David Rheinsberg_

- **2022-09-14**: packit: add epel-9 to copr_build _by @Ondřej Budai_

- **2022-09-15**: manifest-db: propage the osbuild SHA on manifest-db _by @Thomas Lavocat_

- **2022-09-21**: selinux: Update based on latest packaging guide _by @Vit Mojzis_

- **2022-09-23**: packit: Enable Bodhi updates for unstable Fedoras _by @Simon Steinbeiss_

- **2022-09-23**: packit: Enable Bodhi updates for unstable Fedoras _by @Simon Steinbeiss_

- **2022-09-23**: linux: add Libc accessor with renameat2(2) _by @David Rheinsberg_

- **2022-09-26**: meta: include path in RunnerInfo _by @Christian Kellner_

- **2022-09-26**: meta: cache host runner _by @Christian Kellner_

- **2022-09-26**: meta: ensure we have an absolute path for Index _by @Christian Kellner_

- **2022-09-26**: runners: remove aliased runner _by @Christian Kellner_

- **2022-09-26**: monitor/log: show build root and runner _by @Christian Kellner_

- **2022-09-28**: Post release version bump _by @schutzbot_

- **2022-09-28**: meta: cache list of runners _by @Christian Kellner_

- **2022-09-28**: buildroot: explicitly bind mount runner _by @Christian Kellner_

- **2022-09-28**: test/fmt/v1: use existing runner in manifests _by @Christian Kellner_


## 2022-10 (35 commits)

- **2022-10-01**: osbuild: auto-detect best available runner _by @Christian Kellner_

- **2022-10-01**: meta: ability to auto-detect runner _by @Christian Kellner_

- **2022-10-01**: test: checks for runner detection _by @Christian Kellner_

- **2022-10-01**: pipeline: reformat line for readability _by @Christian Kellner_

- **2022-10-07**: stages/vagrant: add virtualbox support _by @Jelle van der Waa_

- **2022-10-10**: Extend firewall stage to add sources _by @Antonio Murdaca_

- **2022-10-10**: sources/ostree: pull from remote using rhsm mTLS certs _by @Sanne Raymaekers_

- **2022-10-11**: sources/ostree: fix mTLS certs remote option _by @Sanne Raymaekers_

- **2022-10-11**: sources/ostree: set contenturl when pulling from remote _by @Sanne Raymaekers_

- **2022-10-12**: Post release version bump _by @schutzbot_

- **2022-10-12**: rpmbuild: build rpms on RHEL 8.8 and 9.2 nightly _by @Jakub Rusz_

- **2022-10-12**: util: add module to parse PE32+ files _by @Christian Kellner_

- **2022-10-13**: stages: add stage to build unified kernel images _by @Christian Kellner_

- **2022-10-13**: test/data: add binutils to fedora-build-v2 _by @Christian Kellner_

- **2022-10-13**: test/data: add UKI test manifest _by @Christian Kellner_

- **2022-10-13**: stages: add new cpio.out stage _by @Christian Kellner_

- **2022-10-13**: test/data: add rootfs to UKI _by @Christian Kellner_

- **2022-10-17**: ci: Remove unused `.travis.yml` config _by @Jan Macku_

- **2022-10-17**: ci: Update `.packit.yaml` - update/remove deprecated options _by @Jan Macku_

- **2022-10-17**: ci(packit): Use YAML Merge Key syntax to reduce duplicity _by @Jan Macku_

- **2022-10-17**: ci(lint): add shell linter - Differential ShellCheck _by @Jan Macku_

- **2022-10-17**: schutzbot/mockbuild: stop running mock as root _by @Sanne Raymaekers_

- **2022-10-17**: test: add README.md on how to make tests for stages _by @Irene Diez_

- **2022-10-18**: stages/rpm: make the fake machine-id newline-terminated _by @Ondřej Budai_

- **2022-10-19**: stages/ostree.preptree: fix broken link _by @David Rheinsberg_

- **2022-10-19**: osbuild-dev: a new tool to help with manifests _by @Simon de Vlieger_

- **2022-10-20**: schutzfile: update manifest-db ref 2022-10-20 _by @SchutzBot_

- **2022-10-20**: stages: add org.osbuild.systemd-journald stage _by @Irene Diez_

- **2022-10-21**: stages/logind-systemd: add `ReserveVT` option _by @Christian Kellner_

- **2022-10-24**: stages/keymap: add font option _by @Christian Kellner_

- **2022-10-25**: schutzfile: Update snapshots to 20221025 _by @schutzbot_

- **2022-10-25**: stages/firewall: change zones/sources handling _by @Irene Diez_

- **2022-10-26**: Post release version bump _by @schutzbot_

- **2022-10-28**: schutzfile: Update snapshots to 20221028 _by @schutzbot_

- **2022-10-31**: Test OSTree Images on 8.8 & 9.2 nightly runners _by @Alexander Todorov_


## 2022-11 (35 commits)

- **2022-11-01**: ci: upgrade to actions/checkout@v3 _by @Christian Kellner_

- **2022-11-02**: ci: update to containers/privdocker@552e30c _by @Christian Kellner_

- **2022-11-06**: osbuild-mpp: recognize manifest without mediaType and with manifests fields as a list _by @Ygal Blum_

- **2022-11-07**: objectstore: remove context manager from Object _by @Christian Kellner_

- **2022-11-09**: Post release version bump _by @schutzbot_

- **2022-11-09**: stages/containers.storage: allow setting options of empty sections _by @Christian Kellner_

- **2022-11-09**: stages/containers.storage: ability to specify a base file _by @Christian Kellner_

- **2022-11-10**: ci: add tags to AWS instances _by @Thomas Lavocat_

- **2022-11-11**: grub2.iso: add timeout option _by @Antonio Murdaca_

- **2022-11-15**: schutzfile: Update snapshots to 20221115 _by @schutzbot_

- **2022-11-16**: test/data: add 'rw' kernel flag to ostree image _by @Christian Kellner_

- **2022-11-16**: test/data: persist the journal for ostree images _by @Christian Kellner_

- **2022-11-18**: devices: convert tree to str during serialization _by @Christian Kellner_

- **2022-11-18**: mounts: convert paths to str during serialization _by @Christian Kellner_

- **2022-11-18**: objectstore: direct path i/o for Object _by @Christian Kellner_

- **2022-11-21**: mounts/ostree.deployment: create private tree mount _by @Christian Kellner_

- **2022-11-22**: devices/loopback: tolerate existing device node _by @Christian Kellner_

- **2022-11-22**: devices: new helper to ensure a device node exists _by @Christian Kellner_

- **2022-11-22**: devices/luks2: use new ensure_device_node helper _by @Christian Kellner_

- **2022-11-22**: devices/lvm2.lv: use new ensure_device_node helper _by @Christian Kellner_

- **2022-11-23**: Post release version bump _by @schutzbot_

- **2022-11-23**: objectstore: store object data within subfolder _by @Christian Kellner_

- **2022-11-24**: mounts: use the options object for mountopts _by @Thomas Lavocat_

- **2022-11-24**: cli: move result reporting into store context _by @Christian Kellner_

- **2022-11-24**: fmt/v2: extract metadata gathering into function _by @Christian Kellner_

- **2022-11-25**: ci: use the latest terraform to fix missing images _by @Thomas Lavocat_

- **2022-11-25**: objectstore: implement a new metadata class _by @Christian Kellner_

- **2022-11-25**: objectstore: integrate metadata object _by @Christian Kellner_

- **2022-11-25**: format: read metadata from object not result _by @Christian Kellner_

- **2022-11-25**: pipeline: remove metadata from BuildResult _by @Christian Kellner_

- **2022-11-25**: pipeline,api: write metadata directly _by @Christian Kellner_

- **2022-11-25**: ci: deactivate manifest test for rhel/centos9 _by @Thomas Lavocat_

- **2022-11-29**: stages/users: accept identical uid for existing users _by @Christian Kellner_

- **2022-11-29**: test/objectstore: properly enter store context _by @Christian Kellner_

- **2022-11-30**: test/osbuild: use proper object in stage run test _by @Christian Kellner_


## 2022-12 (32 commits)

- **2022-12-02**: stages/users: don't create homedir when `home` is empty _by @Christian Kellner_

- **2022-12-02**: stages/users: create missing home directories _by @Christian Kellner_

- **2022-12-02**: util/fscache: introduce versioning _by @David Rheinsberg_

- **2022-12-05**: schutzfile: update manifest-db ref 2022-12-05 _by @SchutzBot_

- **2022-12-06**: util: add helper to parse size strings _by @Christian Kellner_

- **2022-12-06**: osbuid: integrate FsCache into ObjectStore _by @Christian Kellner_

- **2022-12-07**: Post release version bump _by @schutzbot_

- **2022-12-07**: test/fscache: drop PathLike annotation _by @David Rheinsberg_

- **2022-12-08**: test/stages/users: ignore non-deterministic files _by @Christian Kellner_

- **2022-12-09**: schutzbot: set the cache size for the correct store _by @Christian Kellner_

- **2022-12-09**: util: fix typo in get_consumer_secrets _by @Sanne Raymaekers_

- **2022-12-12**: test: convert objectstore test to pytest _by @Christian Kellner_

- **2022-12-13**: ostree.config: add aboot (Android) bootloader config option _by @Eric Curtin_

- **2022-12-14**: objectstore: record creation time in `Object` _by @Christian Kellner_

- **2022-12-14**: objectstore: support `source_epoch` for `Object` _by @Christian Kellner_

- **2022-12-14**: pipeline: set source_epoch for tree _by @Christian Kellner_

- **2022-12-14**: objectstore: clamp mtime on commit _by @Christian Kellner_

- **2022-12-14**: monitor: show pipeline's source epoch _by @Christian Kellner_

- **2022-12-14**: test/data: set source epoch for certain pipelines _by @Christian Kellner_

- **2022-12-15**: util/fscache: simplify get(*, None) _by @David Rheinsberg_

- **2022-12-15**: util/fscache: provide store_tree() helper _by @David Rheinsberg_

- **2022-12-15**: runners: add AutoSD runner _by @Christian Kellner_

- **2022-12-19**: util/fscache: avoid RENAME_NOREPLACE in _atomic_file() _by @David Rheinsberg_

- **2022-12-19**: util/fscache: avoid RENAME_NOREPLACE on commit _by @David Rheinsberg_

- **2022-12-19**: util/fscache: drop unused _libc _by @David Rheinsberg_

- **2022-12-19**: test/fscache-coherency: add coherency tests _by @David Rheinsberg_

- **2022-12-19**: util/fscache: make _atomic_open() NFS compatible _by @David Rheinsberg_

- **2022-12-20**: util/fscache: add trace hooks _by @David Rheinsberg_

- **2022-12-20**: util/fscache: add cachedir-tag support _by @David Rheinsberg_

- **2022-12-21**: Post release version bump _by @schutzbot_

- **2022-12-22**: runners: add Fedora Asahi runner _by @Eric Curtin_

- **2022-12-27**: test/objectstore: use os.stat instead Path.stat _by @Christian Kellner_
