# Genesis Timeline

**Period**: 2019-01-01 to 2019-06-30

**Description**: Initial prototype and core architecture


**Total Commits**: 77


## 2019-01 (1 commits)

- **2019-01-15**: osbuild _by @Lars Karlitski_


## 2019-04 (6 commits)

- **2019-04-09**: Add --from and --save options _by @Lars Karlitski_

- **2019-04-09**: Add io.weldr.ansible _by @Lars Karlitski_

- **2019-04-09**: Add README.md _by @Lars Karlitski_

- **2019-04-09**: Add LICENSE _by @Lars Karlitski_

- **2019-04-09**: README.md: Add section about running osbuild _by @Lars Karlitski_

- **2019-04-09**: Add io.weldr.qcow2 _by @Lars Karlitski_


## 2019-05 (4 commits)

- **2019-05-05**: anaconda: Remove unused import _by @Lars Karlitski_

- **2019-05-05**: dnf: Simplify writing dnf.conf _by @Lars Karlitski_

- **2019-05-05**: README: Document that stages have privaete temp dirs _by @Lars Karlitski_

- **2019-05-05**: Bind-mount vfs directories for each stage _by @Lars Karlitski_


## 2019-06 (66 commits)

- **2019-06-05**: Add some more stages _by @Lars Karlitski_

- **2019-06-05**: mount /run in the target _by @Tom Gundersen_

- **2019-06-06**: osbuild: do not set up API VFS in the target tree _by @Tom Gundersen_

- **2019-06-06**: Update README.md _by @Lars Karlitski_

- **2019-06-06**: osbuild: make state handling generic _by @Tom Gundersen_

- **2019-06-06**: osbuild: use systemd-nspawn _by @Tom Gundersen_

- **2019-06-07**: osbuild: only use /usr from the host _by @Lars Karlitski_

- **2019-06-07**: anaconda: don't fail when systemd-tmpfiles returns !0 _by @Lars Karlitski_

- **2019-06-07**: osbuild: run stages as PID2 instead of PID1 _by @Tom Gundersen_

- **2019-06-07**: osbuild: print the nsenter command needed to get a shell in the container _by @Tom Gundersen_

- **2019-06-07**: osbuild: run further setup in build environment _by @Lars Karlitski_

- **2019-06-07**: osbuild: add --sit _by @Lars Karlitski_

- **2019-06-10**: osbuild: don't show log output on the terminal _by @Lars Karlitski_

- **2019-06-12**: osbuild: drop state _by @Lars Karlitski_

- **2019-06-12**: osbuild: replace --from and --save with --input and --output _by @Tom Gundersen_

- **2019-06-12**: osbuild: pass input directory to all stages _by @Lars Karlitski_

- **2019-06-12**: osbuild: work around systemd-nspawn "cleaning" the hostname _by @Lars Karlitski_

- **2019-06-12**: osbuild: output stage stdout/stderr again _by @Lars Karlitski_

- **2019-06-12**: osbuild: always pass an input_dir argument _by @Tom Gundersen_

- **2019-06-12**: stages/targz: add a targz stage _by @Tom Gundersen_

- **2019-06-12**: stages/untargz: add a stage to populate a tree from a tar.gz _by @Tom Gundersen_

- **2019-06-12**: osbuild: factor out BuildContainer _by @Lars Karlitski_

- **2019-06-12**: osbuild: factor running systemd-nspawn out of the main loop _by @Lars Karlitski_

- **2019-06-12**: osbuild: add BuildRoot.run_stage() _by @Lars Karlitski_

- **2019-06-13**: osbuild: add "assembler" _by @Lars Karlitski_

- **2019-06-13**: osbuild: be more quiet _by @Lars Karlitski_

- **2019-06-13**: osbuild: make --input and --output absolute paths _by @Lars Karlitski_

- **2019-06-13**: osbuild: pass arguments to main() explicitly _by @Lars Karlitski_

- **2019-06-13**: osbuid: introduce libdir _by @Lars Karlitski_

- **2019-06-13**: osbuild: mount build root and tree in /run/osbuild _by @Lars Karlitski_

- **2019-06-13**: osbuild: split BuildRoot into a reusable module _by @Lars Karlitski_

- **2019-06-13**: osbuild.py: add BuildRoot.run_assembler() _by @Lars Karlitski_

- **2019-06-13**: osbuild.py: use readonly bind mounts when possible _by @Lars Karlitski_

- **2019-06-14**: osbuild: remove --sit _by @Lars Karlitski_

- **2019-06-14**: osbuild.py: rename run-stage to osbuild-run _by @Lars Karlitski_

- **2019-06-14**: osbuild.py: clean up bind mounts for stages _by @Lars Karlitski_

- **2019-06-14**: osbuild.py: don't use /tmp in the build root _by @Lars Karlitski_

- **2019-06-14**: Add assemblers/ directory _by @Lars Karlitski_

- **2019-06-14**: osbuild.py: clarify argument name _by @Lars Karlitski_

- **2019-06-14**: osbuild.py: separate tree from build root _by @Lars Karlitski_

- **2019-06-14**: osbuild.py: add systemResourcesFromEtc key _by @Lars Karlitski_

- **2019-06-16**: stage api: pass options in a separate key _by @Lars Karlitski_

- **2019-06-16**: osbuild.py/tmpfs: mount with the right mode _by @Tom Gundersen_

- **2019-06-16**: osbuild.pi: grant access to loop device nodes _by @Tom Gundersen_

- **2019-06-16**: osbulid.py/nspawn: bindmount /dev rather than use a synthetic one _by @Tom Gundersen_

- **2019-06-17**: stages/io.weldr.grub2: add a stage to generate grub2 configuration _by @Tom Gundersen_

- **2019-06-17**: stages/assemblers: add tree/untree assembler and stage _by @Tom Gundersen_

- **2019-06-18**: stages: fix cp usage _by @Tom Gundersen_

- **2019-06-18**: stages/dnf: allow other operations on the provided packages than 'install' _by @Tom Gundersen_

- **2019-06-18**: stages/systemd: minor fixes _by @Tom Gundersen_

- **2019-06-19**: osbuild: allow empty output dir _by @Tom Gundersen_

- **2019-06-19**: stages/dnf: allow both operation and verbosity to be configurable _by @Tom Gundersen_

- **2019-06-19**: stages/locale: fix typo _by @Tom Gundersen_

- **2019-06-19**: samples: add a collection of samples _by @Tom Gundersen_

- **2019-06-19**: assemblers/qcow2: move from the old stage and make it work again _by @Tom Gundersen_

- **2019-06-19**: osbuild.py: give assemblers a full devtmpfs _by @Tom Gundersen_

- **2019-06-21**: move the resulting image into the output directory _by @Martin Sehnoutka_

- **2019-06-21**: make named parameters mandatory _by @Martin Sehnoutka_

- **2019-06-21**: stages/selinux: add an selinux stage _by @Tom Gundersen_

- **2019-06-24**: correction for the qcow2 assembler _by @Martin Sehnoutka_

- **2019-06-26**: samples/qcow2: reuse the base image so we don't have to recreate all the time _by @Tom Gundersen_

- **2019-06-26**: losetup: create and attach images to loopback devices in one operation _by @Tom Gundersen_

- **2019-06-26**: losetup: make sure image sizes are multiples of 512K sectors _by @Tom Gundersen_

- **2019-06-26**: stages/grub2: set default entry _by @Tom Gundersen_

- **2019-06-27**: stages/grub2: don't set up a partition table _by @Tom Gundersen_

- **2019-06-27**: assemblers/loop_dev: take the size and optionally the offset as arguments _by @Tom Gundersen_
