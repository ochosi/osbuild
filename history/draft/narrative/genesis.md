# Genesis Period (January - June 2019)

**Key Theme**: From prototype to foundational architecture

**Major Milestones**:
- Initial commit establishing the core pipeline concept (January 15, 2019)
- Adoption of systemd-nspawn for build isolation (June 2019)
- First external contribution and PR workflow (June 21, 2019)
- Established stage-based architecture pattern

**Key Contributors**: @larskarlitski (Lars Karlitski), @teg (Tom Gundersen), @msehnout (Martin Sehnoutka)

---

## The Beginning: A 156-Line Vision

On January 15, 2019, Lars Karlitski (@larskarlitski) made the first commit to what would become osbuild. The initial prototype was remarkably compact—just 156 lines across three files:

- `osbuild` (70 lines): The main orchestrator
- `stages/io.weldr.anaconda` (39 lines): Anaconda installer configuration  
- `stages/io.weldr.dnf` (47 lines): DNF package installation

From this initial commit, several foundational design principles were already evident:

1. **Stage-based pipeline**: The build process was decomposed into discrete, reusable stages
2. **Declarative approach**: Stages operated on a target filesystem tree, transforming it step by step
3. **Weldr naming**: The `io.weldr.*` namespace indicated origins in or connections to the Weldr project (which includes Cockpit Composer)

After this initial commit, development paused. The seed had been planted, but it would take a few months to sprout.

## Spring Awakening: April 2019

Development resumed in earnest in April 2019, with Lars adding crucial infrastructure:

- **Input/output handling** (`--from` and `--save` options): Early persistence model
- **Documentation**: README.md explaining the basic concepts
- **Additional stages**: `io.weldr.ansible` and `io.weldr.qcow2` assembler
- **Licensing**: Apache 2.0 license established

The April work established a pattern that would become central to osbuild's philosophy: **composability**. Rather than building a monolithic image builder, osbuild provided building blocks (stages) that could be composed into pipelines.

## June 2019: The Architecture Takes Shape

June 2019 was transformative. What began as a prototype evolved into a real project with community involvement and architectural foundations that still underpin osbuild today.

### The Isolation Challenge: Adopting systemd-nspawn

One of the most significant early decisions came in early June when Tom Gundersen (@teg) joined the project and introduced systemd-nspawn for build isolation.

**The Problem**: Stages needed to run with controlled access to the host system—enough to perform their work, but isolated enough to ensure reproducible, safe builds.

**Early Iterations** (June 5-6, 2019):
- Initially, stages ran with full access, mounting `/run` and API VFS directories
- Lars and Tom experimented with different isolation boundaries
- Commit by commit, they refined what the build environment could see

**The Solution** (June 6, 2019):
In commit `13cb397e`, Tom introduced systemd-nspawn as the container runtime:

```
osbuild: use systemd-nspawn
```

This gave osbuild:
- **Process isolation**: Stages ran in a separate namespace
- **Filesystem isolation**: Only `/usr` from the host was visible (commit `5f59cc0c`)
- **Controlled environment**: Stages ran as PID 2 instead of PID 1, with proper init (commit `61f83b3f`)

Lars noted in commit `658d691` that "stages have private temp dirs"—a detail that ensured stages couldn't interfere with each other through shared temporary state.

**Design Philosophy Emerges**: These early commits established a principle that would guide osbuild's evolution: *stages should be hermetic*. Each stage sees only what it needs, nothing more.

### The Input/Output Model Evolution

The project's approach to handling build artifacts evolved rapidly:

1. **Early June**: Simple `--from` and `--save` options (commits `790a184`, `4f2eef8`)
2. **Mid-June**: Refactor to `--input` and `--output` (commit `d557784` by Tom)
3. **Pattern established**: Input directory passed to all stages, output directory for final result

This model was functional but limited—it assumed linear pipelines. The seed of a more sophisticated approach had been planted, and would bloom in July with the Content Store.

### First External Contribution: PR #1

On June 21, 2019, Martin Sehnoutka (@msehnout) opened PR #1, making him the first external contributor to osbuild. The PR was small—moving the resulting QCOW2 image into the output directory—but symbolically significant.

Tom's review comments show the collaborative culture being established:
> "Thanks for the patch! It is correct, just had a small nit."

After Martin addressed the feedback, Tom approved with "Awesome! Thanks!" This pattern of respectful, constructive code review would characterize the project's development.

**Community begins**: With Martin's contribution, osbuild was no longer a one-person project. The foundations for community development were laid.

### Stage Library Expansion

Throughout June, the stage library grew organically as needs emerged:

- **Filesystem operations**: Basic tree manipulation
- **Package management**: DNF integration for software installation  
- **Bootloader config**: GRUB setup
- **Installer**: Anaconda configuration for creating installation media
- **Assemblers**: QCOW2 format output

Each stage followed the emerging pattern:
1. Accept input directory with base filesystem
2. Make specific, focused modifications
3. Leave result for next stage or assembler

### Command-Line Interface Takes Shape

The `osbuild` command-line tool evolved from a simple script to a more robust interface:

- `--input` and `--output`: Mandatory directories for build pipeline
- `--sit`: Debug mode to pause and inspect the build environment (commit `61f83b3f`)
- Logging and output control: Balancing visibility with noise

Lars's commit `3a3c35b` removing unused imports and Tom's commit `61a59b7` simplifying DNF configuration showed attention to code quality from the earliest days—technical debt was addressed immediately, not deferred.

## Genesis Period: The Foundation is Laid

By the end of June 2019, osbuild had evolved from a 156-line prototype to a functional image building framework with:

**Technical Foundation**:
- ✅ Stage-based pipeline architecture
- ✅ systemd-nspawn isolation for safe, reproducible builds
- ✅ Input/output model for passing filesystem trees through pipelines
- ✅ Growing stage library covering essential operations
- ✅ QCOW2 assembler for output formats

**Social Foundation**:
- ✅ Multiple active contributors (Lars, Tom, Martin)
- ✅ PR workflow with code review
- ✅ Collaborative, respectful culture
- ✅ Documentation (README) explaining concepts

**Design Principles Established**:
1. **Composability**: Small, focused stages over monolithic tools
2. **Isolation**: Hermetic stage execution
3. **Declarative**: Stages describe what, not how (where possible)
4. **Reproducibility**: Controlled inputs and environments

## Looking Forward

The Genesis period laid the groundwork, but several limitations were already apparent:

1. **Linear pipelines only**: The input/output model couldn't express complex multi-pipeline builds
2. **No caching**: Every build started from scratch
3. **Reusability**: No way to reference intermediate results across builds
4. **Scaling**: As the stage library grew, patterns for organization weren't yet established

These challenges would drive the next phase of development. In July 2019, just days after the Genesis period closed, Tom Gundersen would introduce a concept that addressed several of these issues at once: the **Content Store**.

The foundation was solid. The architecture was sound. The community was forming. osbuild was ready to grow.

---

**Statistics**:
- **Total commits**: 77
- **Contributors**: 3 (Lars Karlitski, Tom Gundersen, Martin Sehnoutka)
- **First commit**: January 15, 2019
- **First PR**: June 21, 2019 (#1)
- **Code**: ~156 lines → several thousand lines
- **Stages**: 2 → ~10+
- **Assemblers**: 1 (qcow2)

---

*Next Period: [Foundation (July 2019 - December 2020)](foundation.md) - The Content Store, the birth of osbuild-composer, manifest format formalization, and production readiness*
