# Period Narrative Template

This template guides the curation of each time period's narrative.

## Structure for Each Period

### Header
```markdown
# [Period Name] ([Dates])

**Key Theme**: [One sentence summary]

**Major Milestones**:
- Milestone 1
- Milestone 2

**Contributors**: @username1, @username2, @username3
```

### Introduction
1-2 paragraphs setting context:
- What was the state of the project at the start?
- What challenges or opportunities existed?
- What was the overall direction?

### Major Developments

For each significant change:

```markdown
#### [Feature/Change Name] ([Month Year])

[2-3 paragraphs explaining:]
- What was implemented
- Who drove it (@username) and PR reference (#123)
- Why it mattered (design rationale from PR discussion)
- Impact on the project

**Key Discussion Points**:
- Quote or paraphrase important design decisions from PR
- Link to relevant issues for context

**Technical Details**:
- Architectural changes
- Breaking changes
- Dependencies introduced
```

### Thematic Sections

Group related changes:

**Architecture Evolution**
- Pipeline format changes
- Schema developments
- Object store improvements

**Build Isolation**
- systemd-nspawn work
- bubblewrap migration
- Security improvements

**Stage Library**
- New stages added
- Stage improvements
- Common patterns

**Testing & Infrastructure**
- CI improvements
- Test coverage
- Quality initiatives

### Period Summary

1 paragraph:
- What was accomplished
- How the project changed
- What it enabled for future work

---

## Curation Guidelines

**Attribution**:
- Always credit by GitHub username: @username
- Link PRs: #123 or [PR #123](url)
- Link issues: #456

**Design Decisions**:
- Extract "why" from PR descriptions and discussions
- Include dissenting opinions if there were debates
- Note if approach changed after feedback

**Narrative Voice**:
- Past tense
- Technical but accessible
- Focus on evolution and reasoning
- Connect changes to broader arc

**Quotes**:
- Use sparingly for impact
- Attribute properly
- Use > blockquote format

**Links**:
- Reference PRs for details: "See #123 for implementation details"
- Link issues for context: "This addressed #456"
- Cross-reference periods: "Building on the manifest format work from Foundation period..."

---

## Example Section

#### Content Store Introduction (July 2019)

In early July 2019, Tom Gundersen (@teg) introduced a fundamental shift in how osbuild managed intermediate build artifacts with [PR #5](history/pull-requests/merged/0005-content-store.md), "Content Store". This replaced the simple input/output directory model with an explicit content-addressable storage system.

The motivation stemmed from a growing need for complex multi-pipeline builds. As Lars Karlitski noted in his review, the original design assumed linear input→output flows, but real-world image building required DAG-like dependencies between pipelines. The content store enabled:

1. **Reusability**: Pipeline outputs stored by content hash could be referenced by other pipelines
2. **Reproducibility**: Content addressing ensured bit-identical inputs produced identical outputs  
3. **Caching**: Expensive operations could be cached and reused across builds

This architectural decision proved prescient. The content store became the foundation for everything from checkpoint-based build resumption (2020) to the multi-stage manifest format (2021). As Christian Kellner (@gicmo) would later note when implementing pipeline checkpointing, "The content store made this trivial—we just reference the intermediate hash."

**Technical Implementation**:
- Content addressed by SHA-256 hash
- Organized as `/store/{hash}/` directories
- Metadata stored alongside content
- Automatic garbage collection for unused content

The change was not without complexity—it required rethinking how pipelines were named and referenced—but the review consensus was captured by Lars: "This is awesome. Love it."
