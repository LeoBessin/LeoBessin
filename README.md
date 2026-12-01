<img src="banner.png" alt="Leo Bessin. I build the tools developers work inside, and send the pieces upstream." width="100%">

I write developer tools and send the pieces upstream. Plugins and connectors
for the agent runner I work in, mods for Claude Code, and the Linux desktop I
spend all day in.

Everything here is MIT. Versions are tagged and carry a changelog. Typecheck,
tests and the build run in CI before anything lands, including the work agents
wrote.

### Upstream

Patches sent to projects I do not own, rather than kept in a fork.

**[stablyai/orca](https://github.com/stablyai/orca)** · CodeInput, an editable code field for plugin panels. A Discord connector and a Zoho Cliq connector, machine half and contract each. A fix for scrolling a Table's header sideways with its cells.

**[EAnathos/Fangleaf](https://github.com/EAnathos/Fangleaf)** · release automation, promotion guards and the deploy path.

### How I work

**Tools you can hold**  
Software for the people who build software, running on their own machine, inspectable all the way down.

<sub>`orca-mongo-studio`, `quiet-velvet`, `claude-roadmap-mod`, the Niri/Hyprland dotfiles.</sub>

**Agents for scale, gates for trust**  
I ship at a volume agents make possible, then make the machine prove it: typecheck, tests, integration runs, CI.

<sub>"Set up the AI codebase and workflow" shipped alongside "typecheck, tests, the build and the integration tests run in CI".</sub>

**Finish the boring twenty percent**  
Releases, changelogs, deploy docs, rollback paths. The part most people skip, and the part maintainers notice.

<sub>"each version tag gets a GitHub Release with its changes listed"; automatic production rollback and promotion guards on Fangleaf.</sub>
