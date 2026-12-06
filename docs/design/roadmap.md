# fastmcp-server-template roadmap

This is agent-authored synthesis, not a record of decisions. Each item is
tagged `stated` (the account holder's words, with the date), `derived`
(synthesis, revisable at any pass) or `evidenced` (with a locator). Read
the [`roadmapping` skill](../../.agents/skills/roadmapping/SKILL.md) before
charting, refining or revisiting work.

This file is this repository's own index. It never renders: copier renders
`roadmap.md.jinja` beside it into a generated project's seed instead. It
covers the template's epics and packages, and it holds the **family
dependency map**: every edge between this repository, `fastmcp-pvl-core`
and the downstream servers, kept here once. pvl-core's own direction and
packages are argued in
[its index](https://github.com/pvliesdonk/fastmcp-pvl-core/blob/main/docs/design/roadmap.md).

GitHub holds membership, dependencies and progress. This index holds the
argument for the direction and the order, and nothing that GitHub already
tracks.

## Direction

### Domain servers beyond MCP

`stated` (3 November 2026, on pvliesdonk/markdown-vault-mcp#1473): Several
distributions from one repository ship in full lockstep: one version, `==`
cross-pins, one tag, one changelog, one documentation site.

`stated` (4 November 2026): "All servers are mcp servers with a domain
component." "Some, like paperless-mcp are a pure API wrapper. Others
(markdown-vault-mcp/scholar/image generator) have a domain that actually
does something which also makes sense *without* being an mcp server. What
comes to mind is exposing the same domain code as library and/or as a
(non-mcp) rest API and/or a client/server." "We will not need it all in one
bang, which especially holds for this last part." Member names are a
default, not fixed, because of PyPI availability.

`derived`: The template offers fixed roles (library, client, later an
HTTP API) as opt-in workspace members; a wrapper keeps one distribution.
Four epics carry it:

- [#856](https://github.com/pvliesdonk/fastmcp-server-template/issues/856)
  workspace roles, refined into #864 to #869. Its "Done when" is met only
  by a downstream's first two-distribution release, because template-ci
  cannot prove a PyPI publish.
- [#857](https://github.com/pvliesdonk/fastmcp-server-template/issues/857)
  distribution guards: each distribution's independence is a gate.
- [#858](https://github.com/pvliesdonk/fastmcp-server-template/issues/858)
  HTTP API role, after pvl-core's HTTP composition.
- [#859](https://github.com/pvliesdonk/fastmcp-server-template/issues/859)
  reference generation for members.

### Project content in sentinels: [#871](https://github.com/pvliesdonk/fastmcp-server-template/issues/871)

`derived`: Downstreams still write project content into template-owned
lines wherever no seam exists, and every such line conflicts on update.
Members after refinement (#875): #618 and #882 (the two halves of the
`pyproject.toml` seams) and #727 (the lifespan building the project's
`Service`).

Refinement found that most of the drift this epic first cited was
downstream projection, not project content. `stated` (5 November 2026, on
#645's cited edits): "It was literally projecting a different coding style
upstream, which we explicitly forbid." `derived`: such lines are drift to
remove, not content to give a seam. Decided on that basis:

- `stated` (5 November 2026): "Seems it needs closing" (#645, so the
  constructor gets no seam); "Scholar must migrate" (its extra
  `exclude_docs` entries, pvliesdonk/scholar-mcp#567, so #529 closed);
  "Let's split" (#618 into #618 and #882).
- `derived`: #882's seam accepts third-party import overrides only;
  relaxations of a project's own code or of `tests.*` stay drift.
- `derived`: #646 and #623 left the epic. #646 is a template-owned default
  in a template-owned call, and #623 is guidance on an existing seam.

"Done when", as frozen on the epic: "A downstream keeps its project content
for the regions the child issues name inside sentinel blocks, so the
template-conformance check reports no drift there and `copier update`
applies there without conflicts."

`evidenced` (#645's closing comment): the `FastMCP(...)` call is
template-owned. The downstream edits it cited were pre-builder
`instructions=`, a `providers=` that `add_provider()` covers, and one
server icon; no family server passes `cache_ttl` or `list_page_size`, and
neither can be set per tool. So pvl-core#350's values reach the call by the
`build_auth` precedent, and pvl-core#348 is either a template default
(`on_duplicate`) or a check in pvl-core's helpers, still to be decided
there.

`evidenced` (`server_lifespan` in `src/{{python_module}}/_server_deps.py.jinja`):
#727 made the config part of the `Service` contract. The lifespan calls
`Service(config_for(mcp))`; a project whose `Service` takes no argument adds
the parameter by the `UPGRADING.md` note, and mypy reports the call until it
does.

### Per-channel config surface: [#872](https://github.com/pvliesdonk/fastmcp-server-template/issues/872)

`derived`: The config-surface generator decides alone which channel shows
a variable and with what value. Members today: #851, #781, #767, #263.

"Done when", as frozen on the epic: "A project decides, per variable,
which install channels show it (registry manifest, packaged manifests, env
examples, wizard) and with which value, without editing a generated
file."

Unknown: #263 may already be satisfied by the config-contract skill's
wizard hints. Resolved by checking it during refinement; it is cheap.

### One documented Python story: [#873](https://github.com/pvliesdonk/fastmcp-server-template/issues/873)

`derived`: Each channel runs a different Python, the floor moves for the
whole family at once, and the image carries a second interpreter. Members
today: #547, #831, #834.

"Done when", as frozen on the epic: "Each install channel's Python is
documented, and a project can move its own floor without the family moving
with it."

Unknowns:

- The image base. A comment on #831 prefers returning to `python:*-slim`
  once Debian ships a new enough SQLite. Nothing planned resolves that;
  recording it is enough until Debian moves.
- Closing #547 makes pvliesdonk/markdown-vault-mcp#1217's `until:` pin
  fail that project's pin check. Sequence the closure with that pin's
  removal.

### Stacked pull requests that are gated and tested: [#874](https://github.com/pvliesdonk/fastmcp-server-template/issues/874)

`derived`: The `stacking-prs` skill steers work into stacks that the
self-review hook and CI do not fully cover. Members today: #844, #845,
#619.

"Done when", as frozen on the epic: "A stack pushed in one go is
self-review-gated on every branch, and every pull request in it gets CI
while under review."

### Maintenance without an epic

`derived`: These share a theme but no outcome that needs ordering, so
each ships when a package picks it up:

- detach hygiene: #265, #359, #503;
- workflow robustness: #426, #447, #362;
- the Vale gate: #570, #532;
- drift guards: #839, #658;
- seam guidance: #623;
- shipped-script debt: #666, #723;
- plugin channels: #482, #470, #483;
- observability: #606;
- instruction weight: #768.

## Packages

| Package | Kind | Argument |
|---|---|---|
| [`030 project-seams`](https://github.com/pvliesdonk/fastmcp-server-template/milestone/9) | minor | First, `derived`: its `pyproject.toml.jinja` seams land before `050` adds workspace members to that file, so downstreams move their content into the seams before the larger change arrives. It waits on nothing outside this repository. |
| [`040 operator-config`](https://github.com/pvliesdonk/fastmcp-server-template/milestone/10) | minor | Before `050`: per-channel exclusion of a variable (#851) is what keeps a client member's variables out of the server's manifests (#868). |
| [`050 workspace-roles`](https://github.com/pvliesdonk/fastmcp-server-template/milestone/11) | minor | Its first real release proves lockstep through knope and the stamp script, which pvl-core's client package (pvl-core#548) then reuses. |
| [`060 distribution-guards`](https://github.com/pvliesdonk/fastmcp-server-template/milestone/12) | minor | After `050`, before a second downstream adopts a role: guards need members to exist. |
| `070 http-api-role` (not created) | minor | After pvl-core's `030 http-composition`; #858 and #859. |

`derived`: #839 (a template-owned build pin that downstream Renovate
moves) blocks a downstream push today and is in `030`, as the current
package. An issue with no milestone is backlog.

## Family dependency map

The cross-repository edges are native GitHub dependencies, encoded on 4
November 2026; the graph is authoritative and this table is the reading
aid across repositories. Each row names the issue that carries the edge;
where that is a refinement issue, its epic follows in brackets. A
`derived` tag marks the reason as synthesis; the edge itself is in the
graph like every other row. `evidenced` from issue bodies read on 4
November 2026 unless tagged otherwise.

**Encoded as native dependencies:**

| Blocked issue | Blocked by | Why |
|---|---|---|
| pvl-core#557 (refine client auth, epic #551) | pvl-core#354, #553, #556 | the service case needs machine callers; the client needs the package and the bridge `derived` |
| pvl-core#553 (refine client package, epic #548) | template #869 (offers the roles, closing `050`) | lockstep is proven in the template's `050` release first `derived` |
| template #862 (refine HTTP API role, epic #858) | pvl-core#554 (refine HTTP composition, epic #549) | the role needs pvl-core's composition |
| template #868 (client member) | template #851 | a client member's variables must stay out of the server's manifests `derived` |
| pvliesdonk/markdown-vault-mcp#1942 | template #839 | the template-owned build pin |
| pvliesdonk/markdown-vault-mcp#1602 | pvl-core#362 | the search tool catalog |
| pvliesdonk/scholar-mcp#825 (serve the scholar-workflow skill) | pvl-core#698, template #914 | scholar takes `register_skills` and the package `skills/` folder through `copier update`, not as its own wiring (evidenced: the GitHub dependency API, read 6 December 2026) |

Inside each repository, the feature order of the workspace roles (#864 to
#869) and the order of refinement issues (template #861 and #863;
pvl-core#554 after research #555, and #556 after #554) are encoded the
same way.

**Served skills, not yet encoded** (read 6 December 2026; the graph holds
only the scholar#825 row above):

| Blocked issue | Blocked by | Why |
|---|---|---|
| pvl-core#698 (served-skills helpers; merged as #703, released in 10.3.0) | pvl-core#701 (Python 3.11; merged as #702) | FastMCP 4.2 needs Python 3.11, and `register_skills` needs FastMCP 4.2.2 |
| template #914 (serve a project's skills) | pvl-core#698 | the template's `make_server` calls `register_skills`, so its floor is pvl-core 10.3.0 |
| pvliesdonk/scholar-mcp#824 (revise the scholar-workflow skill) | pvliesdonk/scholar-mcp#825 | the revision lands in the served copy; no scholar stable release falls between the two, so no release serves the unrevised skill (#825: "The skill's content is the revision tracked in #824") |

**Not encodable here** (outside this session's repositories, or not a
blocking relation):

| From | Relation | To |
|---|---|---|
| pvl-core#548 (client package) | later replaces the transport of | template #868 (client member) `derived` |
| pvl-core#547 (light import) | removes the import cost behind | pvliesdonk/markdown-vault-mcp#2016 |
| template #856 (workspace roles) | is what package `020` there needs | pvliesdonk/markdown-vault-mcp#1473 (closed research) |
| template #547 (Python floor answer) | is the `until:` target of | pvliesdonk/markdown-vault-mcp#1217 |
| pvl-core#349 (elicitation across eras) | blocks | image-generation-mcp#387, #388 |
| pvl-core#352 (nested claims) | changes the docs of | the template's authorization guide `derived` |
| downstream updates past #713 (scholar, image-generation, openapi, logodev) | unblock | template #723 (retire a migration) |
| PrefectHQ/fastmcp#5263, #5236, #5237 | block | pvl-core#362, #351, #353 |
| anthropics/claude-code-action#1499; Codex plugin env; Claude Code client floor | block | template #447, #483, #470 |

`derived`: How a pvl-core change reaches the fleet:

- A minor within the template's floor and cap arrives by downstream
  Renovate, with no template release.
- A change the template's own code uses needs a floor bump here.
- A new pvl-core variable reaches the generated configuration docs at the
  next `copier update` after the floor moves.
- A major needs this template's cap raised and released. pvl-core#356 is
  the next foreseen one.

## Known unknowns

- `stated` (4 November 2026): The one-repository and synthesis document
  of 29 August 2026 (`docs/superpowers/specs/`) "never led to a satisfying
  conclusion/solution", so its Decision section is unratified. Resolved by
  the account holder. It changes nothing in `030` to `060`. It would change
  where pvl-core#548 is refined, which that epic already notes.
- What a client member's deb/rpm package looks like. `stated` (4
  November 2026): "Either way, rpm/deb probably comes back for cli/client
  use", so the channel stays. `evidenced` (the account holder's
  release-asset counts for markdown-vault-mcp 5.1.0 to 6.1.0, read 4
  November 2026): deb and rpm assets show 0 to 4 downloads per release,
  in line with every other release asset, so the counts separate no users
  from crawlers. Resolved by the client role's refinement (#868). #793
  (the package install test) matters for that reuse; #842 is about the
  server unit only.
- Whether `uv build --all-packages` runs on the uv that `release.yml`
  pins. Resolved by #867.
- Whether scholar-mcp or image-generation-mcp want the roles. Nothing
  planned depends on it, so recording it is enough.

## Revisions

### 4 November 2026: index created

Charted from a triage of every open issue here and in pvl-core. Changes
against the posts of 3 and 4 November on #855 and pvl-core#543:

- **Corrected provenance.** "The HTTP API comes last" is `derived` from
  "this last part"; the wrapper example logo-dev and "a wrapper's only
  value is model-facing shaping" are `derived`, not `stated`.
- **Repository merge.** It is undecided (`stated`), not a ratified
  direction.
- **Proposals awaiting the account holder.** Four epics above are
  proposed, not filed, and so are the package additions #839 and #851.

### 4 November 2026: epics filed, triage applied

`stated` (4 November 2026): "file the epics and create 005, apply the
rest".

- **Epics filed.** The four proposed epics are #871 to #874, with
  refinement issues #875 to #878. Their existing issues are linked as
  sub-issues, and every child kept its milestone.
- **Packages.** #839 joined `030` and #851 joined `040`.
- **Map.** pvl-core#196 closed: a probe shows subpath-aware OAuth
  discovery on fastmcp 4.0.0 and 4.1.6, so its two rows left the map. The
  misplaced `derived` tag on the #856 row moved to the end of the row.
- **Triage applied.** Priorities and areas were set, #150 closed, #263
  narrowed to the undocumented `when`, `secret` and `control` hints, and
  #831 and #768 re-scoped.
- **Deb/rpm kept.** `stated`: "Either way, rpm/deb probably comes back
  for cli/client use." The channel stays, and its client form is a known
  unknown below.

### 4 November 2026: dependencies encoded

`stated` (4 November 2026): "you should be able to use the gh tool to make
dependencies". Twenty-four edges are now native GitHub dependencies,
across the three repositories. The map above keeps a reading table and
the edges GitHub cannot hold here. Two rows left it:
pvliesdonk/markdown-vault-mcp#1708 and #1580 closed as completed in
September and October, so template #781 and #663 no longer block them.

### 5 November 2026: #871 refined

`stated` (5 November 2026): "Scholar must migrate", "Let's split", "Go
ahead".

- **Constructor.** #645 closed: no seam, the call is template-owned. Its
  two map rows to pvl-core#348 and #350 left, and both issues carry the
  consequence.
- **Masking.** pvl-core#355 closed as superseded by `tool_boundary`; a
  probe on fastmcp 4.1.4 and pvl-core 10.1.0 is on #646, which is narrowed
  to resources and prompts and no longer waits on pvl-core. Its map row
  left.
- **Children.** #529 closed and redirected to pvliesdonk/scholar-mcp#567;
  #618 split into #618 and #882; #646 and #623 left the epic. The `030`
  argument is rewritten because the pvl-core dependency it rested on is
  gone.

### 5 November 2026: #727's unknown resolved

- **Service signature.** The unknown on calling a project's `Service` is
  closed by #727: an `UPGRADING.md` note, not a signature-tolerant call.

### 6 December 2026: served-skills chain

- **Map.** The chain pvl-core#701, pvl-core#698, template #914,
  pvliesdonk/scholar-mcp#825, then #824 joined the map. pvl-core#701 and
  #698 closed on 6 December 2026, and pvl-core 10.3.0 carries
  `register_skills`. Only scholar#825's two edges are native dependencies;
  the other three rows wait to be encoded.
