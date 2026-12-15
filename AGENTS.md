# AGENTS.md

Guidance for AI coding agents (and humans) working on the **Open-Source VXLAN/EVPN Configuration Labs** repository. The labs are published at <https://evpn.bgplabs.net/>; the upstream repository is <https://github.com/bgplab/evpn>.

## What this repository is

A collection of hands-on VXLAN and EVPN lab exercises. Each lab consists of:

1. A **[netlab](https://netlab.tools/) topology** (`<category>/<lab>/topology.yml`) that builds the lab: switches with VLANs, underlay (OSPF) and IBGP preconfigured, Linux hosts attached to them, and sometimes preconfigured external devices.
2. A **solution topology** (`solution.yml`) that builds the completed lab (the "Cheating" section of the lab description).
3. Optional **validation tests** (`validate.yml`) run with `netlab validate`.
4. Optional **custom configuration templates** (`<name>/<device>.j2`) for the lab devices.
5. A **lab description** in `docs/<category>/<lab>.md`, rendered into the website with MkDocs.

There is no application code to build; the "code" is YAML topologies, Jinja2 templates, a few netlab plugins (Python), and Markdown documentation.

## Repository layout

| Path | Contents |
|------|----------|
| `vxlan/`, `evpn/`, `services/`, `design/` | Lab directories, grouped by category: VXLAN with static ingress replication, EVPN control plane, complex EVPN services, and EVPN designs. One directory per lab (e.g., `evpn/1-bridging/`). |
| `docs/` | MkDocs source. `docs/<category>/<lab>.md` is the lab description; `docs/<category>/*.png` are topology diagrams, packet-flow diagrams and validation screenshots. There are no per-category overview pages; `docs/index.md` (the site home page) lists all labs grouped by category (`#vxlan`, `#evpn`, `#services`, `#design` anchors) and includes the planned labs as unlinked list items (they're also described in `docs/3-upcoming.md`). |
| `docs/3-upcoming.md` | Planned labs (the "Upcoming" nav section, listed as optional in `llms.txt`). |
| `docs/1-setup.md`, `docs/4-codespaces.md`, `docs/img/` | Installation and GitHub Codespaces instructions (and their screenshots). |
| `docs/99-about.md` | Project history. |
| `defaults.yml` | Project-wide netlab defaults pulled in by every topology (`defaults.sources.extra`): default device (`eos`), provider (`clab`), external-device group (`frr`), hosts (`linux`), plugin search path. |
| `plugin/` | Project netlab plugins: `check_evpn` (removes the `vxlan`/`evpn` modules from devices on which netlab can't configure EVPN and tells the user to configure them manually), `no_bgp_vrf` (removes BGP from VRF definitions, so the student has to configure it). |
| `_template/` | Starting point for a new lab: `topology.yml`, `solution.yml`, `validate.yml` (a two-switch EVPN MAC-VRF lab based on `evpn/1-bridging`, with commented-out optional elements), `README.md` (lab directory README), and `index.md` (docs page skeleton with the sample text and reference tables for the template topology, commented-out optional sections, and the "still under development" tip for unfinished labs). Placeholders: `TITLE` (lab title), `CATEGORY` (`evpn`), `LAB` (`1-bridging`), `SLUG` (`bridging`, used in image names), `TEMPLATE` (custom configuration template name). |
| `mkdocs.yml` | Site configuration and **explicit navigation**; also enables the `llms.txt` hook (see below). |
| `_mkdocs_theme/` | Git submodule (`bgplab/mkdocs-theme`) with the custom MkDocs theme, shared with the other bgplabs.net sites. |
| `_html/` | Generated site output (git-ignored). Never edit it. |
| `.devcontainer/` | GitHub Codespaces definition (netlab devcontainer image). |

Some labs carry extra files in their directory: custom configuration templates the student can deploy with **netlab config** instead of a solution topology (`evpn/8-proxy-arp/proxy_arp/`, `evpn/9-arp-routes/arp_routes/`), templates used by the lab topology (`evpn/5-vrf-lite/system_ip/`), or alternate topologies for devices on which netlab can't configure VXLAN/EVPN (`services/1-pvlan/minimal.yml`).

## Installing and using the labs

### Running a lab

Requirements: netlab (25.10 or later; every lab sets `version: '25.10'`), plus Docker/containerlab (default provider `clab`) or libvirt/VirtualBox. FRRouting or VyOS can't be used as the lab switch in GitHub Codespaces (no VXLAN kernel driver); the default switch is Arista EOS. See `docs/1-setup.md`.

```bash
cd evpn/1-bridging        # any lab directory
netlab up                 # build the lab (prints a lab-specific message)
netlab connect s1         # log into a switch
netlab validate           # run automated checks (if the lab has validation tests)
netlab down               # tear the lab down
netlab up solution.yml    # start the completed lab ("Cheating")
```

- Change the switch or external-device type in `defaults.yml` (`device:`, `groups.external.device:`) or with netlab user defaults (`netlab defaults`)/environment variables — not in individual labs.
- GitHub Codespaces: open the repo in a codespace (`.devcontainer/devcontainer.json`); only true container-based devices that don't need the Linux VXLAN kernel module (Arista cEOS, Nokia SR Linux) work there.

### Building the documentation site

```bash
git submodule update --init          # fetch _mkdocs_theme
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
mkdocs serve                         # live preview at http://127.0.0.1:8000
mkdocs build --strict                # writes the site to _html/
```

The `_mkdocs_theme/hooks/llmstxt.py` hook (enabled in `mkdocs.yml`) publishes the Markdown source of every page next to its HTML page, adds a `<link rel="alternate" type="text/markdown">` to every page, and generates `/llms.txt` from the navigation. Its settings are in `extra.llmstxt` in `mkdocs.yml`; the "Upcoming" nav section is listed as optional. A page's description in `llms.txt` (and in its `<meta name="description">` element) is the `description` field of its YAML front matter or (when there is none) its first top-level paragraph, so start every page with a paragraph that summarizes it. Add a `description` (at most 160 characters, so search engines don't truncate it) when the first paragraph doesn't work as a summary (for example, when it ends with a colon introducing a list). Quote the value: MkDocs silently renders invalid front matter (for example, an unquoted value containing `: `) as page text.

### Checks

`.pre-commit-config.yaml` runs `yamllint` (config in `.yamllint`: 120-char lines, non-indented sequences, `truthy` disabled). Install the development tools with `pip install -r requirements-dev.txt` and run the checks manually before proposing changes:

```bash
yamllint $(git ls-files '*.yml')
```

If you have netlab installed, also run `netlab create` (or `netlab up`) for both `topology.yml` and `solution.yml` in the lab directory you changed to make sure the topologies still transform without errors. Run `mkdocs build --strict` after changing documentation or `mkdocs.yml` and check for warnings (broken links, pages missing from the navigation).

## Creating a new lab

Labs are identified by `<category>/<id>-<slug>`, where `<id>` is a number (`vxlan/3-irb`, `evpn/7-symm-irb`, `design/2-ebgp`). Pick the next free number in the category.

1. **Lab directory** — copy the template:
   ```bash
   mkdir evpn/10-newlab
   cp _template/topology.yml _template/solution.yml _template/validate.yml _template/README.md evpn/10-newlab/
   ```
   The template files describe a simple two-switch lab; replace the placeholders, uncomment the optional elements you need, and remove the rest. When the lab is closer to another existing lab (for example, `evpn/7-symm-irb` for IP-VRFs, `design/1-rr` for a leaf-and-spine fabric), start from that lab instead.
2. **`topology.yml`**:
   - First line: a comment with the lab title (must match the docs title).
   - `defaults.sources.extra: [ ../../defaults.yml ]`.
   - `version: '25.10'` (or the newer netlab release the lab or its validation tests need). Quote the value: unquoted, YAML reads `25.10` as the float `25.1`.
   - `module:` — the modules netlab preconfigures (usually `vlan`, `ospf`, `bgp`). Leave out the modules the student has to configure (typically `vxlan`, `evpn`, sometimes `vrf` or `gateway`); add them in `solution.yml`.
   - `groups.switches` (the student's devices) and `groups.hosts` (`device: linux`, often with the `routing` module for static routes); `groups.external.members` for preconfigured devices the student doesn't configure.
   - `plugin:` — `check_evpn` when the topology configures EVPN and the student might use a device netlab can't configure, `no_bgp_vrf` when the student has to configure BGP in VRFs.
   - `_include: [ validate.yml ]` when you have validation tests (leave the commented-out `# _include` line otherwise).
   - Use **netlab features** (`vlans`, `vrfs`, `vxlan.*`, `evpn.*`, `gateway.*` attributes) instead of custom configuration templates whenever possible.
   - Custom device config goes into `<name>/<device>.j2` inside the lab directory and is referenced with `config: [ <name> ]` on the node or group (or deployed by the student with `netlab config <name>`).
   - `message:` — tells the user the lab is ready and how to connect to the devices.
   - Don't use the top-level topology `name:` attribute or symlinks.
3. **`solution.yml`** — the same topology with the modules and settings the student is supposed to configure. Keep the first-line comment, the nodes, and the links identical to `topology.yml` so the "Reference Information" tables apply to both. Labs whose solution can't be expressed with netlab modules ship configuration templates instead (see `evpn/8-proxy-arp`).
4. **`validate.yml`** — tests usually run on the Linux hosts (`ping('hb2')`) or the switches (`ospf_neighbor`, `bgp_neighbor`, …) using netlab validation plugins. Restrict device-specific tests to devices that support them (`devices: [ frr, eos ]`). Reference addresses through the topology, not as literal prefixes.
5. **`README.md`** — `# <Title>` plus a sentence linking to `../../docs/<category>/<lab>.md` and the topology image (see `evpn/1-bridging/README.md`).
6. **Docs page `docs/<category>/<lab>.md`** — copy `_template/index.md`, replace the placeholders, and remove the HTML comments and the optional sections you don't need. The page structure (references: `docs/evpn/1-bridging.md`, `docs/evpn/7-symm-irb.md`):
   - `# Title`, introduction, `![Lab topology](topology-<slug>.png)`
   - `### Device Requirements {#req}` (link to the netlab module platform-support tables)
   - `## Start the Lab` (change directory; `netlab up`; `netlab connect`)
   - `## Existing Device Configuration`
   - `## Configuration Tasks` (or `## Configuration Guidelines`)
   - `## Verification` (sample `show` printouts from Arista EOS; `netlab validate` printout when the lab has tests)
   - Optional troubleshooting or background sections (`## Behind the Scenes`, `## Recap`)
   - `## Cheating` (`netlab up solution.yml` or `netlab config <template>`)
   - `## Reference Information` (`### Lab Wiring {#wiring}`, `### Lab Addressing {#addr}`, `### OSPF Routing (Area 0) {#ospf}`, `### BGP Routing {#bgp}` tables, derived from `netlab report`/`netlab create` output)
7. **Images** — put `topology-<slug>.png` (and `validate-<slug>.png`, `packet-flow-<slug>.png`) next to the docs page.
8. **Register the lab** — a lab doesn't appear on the site until it is linked:
   - `mkdocs.yml` `nav:` (in the right section),
   - the lab list in `docs/index.md` (replace the unlinked "planned lab" item if there is one; new labs are marked with `<!--new-->` until they are announced on the ipSpace.net blog),
   - the top-level `README.md` lab list (links use the lab directory, e.g. `evpn/1-bridging`),
   - remove it from `docs/3-upcoming.md` if it was listed there.
   Unfinished labs go into the "Upcoming" nav section with the "still under development" tip from `_template/index.md`.

## Writing style

- American English, second person ("you'll configure…"), concise.
- _netlab_ in italics; commands in **bold** within prose (**netlab up**), file names and paths in `code`.
- Node names are lowercase in commands (`netlab connect s1`) and uppercase in prose (S1, H1).
- MkDocs extensions available: footnotes, abbreviations, admonitions (`!!! Tip`, `!!! Warning`), `def_list`, `attr_list` (`{#anchor}`), `sane_lists`, `smarty`, `nl2br`.
- Printouts in fenced code blocks, usually taken from Arista EOS.
- Keep titles consistent across the topology comment and `message`, the lab README, the docs page, `mkdocs.yml`, and the index pages, with these exceptions: the docs page heading may be shorter when the full title doesn't fit into one line, a long title gets a concise navigation title in `mkdocs.yml` (`- "EVPN Asymmetric IRB": evpn/4-asym-irb.md`; it's also used in the HTML `<title>` element and in `llms.txt`), and a lab list entry may drop words that repeat its category ("Private VLANs" in the Services section). Capitalize titles according to the Chicago Manual of Style (18th edition): capitalize the first and last words and all major words; lowercase articles (a, an, the), coordinating conjunctions (and, but, for, or, nor), *to* and *as*, and prepositions of four or fewer letters (in, on, with, over); capitalize longer prepositions (Between, Through). Capitalize both parts of hyphenated words, including words after a prefix (EVPN-Based, IPv6-Only, Intra-Subnet, Multi-Pod). Use the same capitalization when referring to another lab by its title ("the [Build an EVPN-Based MAC-VRF Instance](1-bridging.md) lab exercise").

## Things to avoid

- `solution.yml` files are part of the labs, but other solution files (`*.solution.*`, `solution/`, `solved/`) are git-ignored on purpose; don't commit them.
- Don't commit netlab-generated files (`clab.yml`, `Vagrantfile`, `hosts.yml`, `ansible.cfg`, `group_vars/`, `host_vars/`, `node_files/`, `netlab.snapshot.pickle`).
- Don't edit `_html/` or the `_mkdocs_theme` submodule (theme changes belong in the theme repository).
- Don't change `defaults.yml` device/provider settings as part of a content change.
