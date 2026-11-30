<img src="banner.png" alt="Leo Bessin. I build the tools developers work inside, and send the pieces upstream." width="100%">

Fullstack developer in Rennes, France. Building at LINUSCULE.

Nearly everything I work in is someone else's open source. Arch, a scrolling
window manager and no desktop environment. The runtime the models on my laptop
run on. The agent runner I write plugins for. So when something is missing I'd
rather send the patch to the project than keep it to myself, and everything
here is MIT for the same reason.

### Selected

<table><tr>
<td width="33%" valign="top"><a href="https://github.com/LeoBessin/orca-mongo-studio"><img src="thumb-orca-mongo-studio.png" alt="orca-mongo-studio" width="100%"></a></td>
<td width="33%" valign="top"><a href="https://github.com/LeoBessin/quiet-velvet"><img src="thumb-quiet-velvet.png" alt="quiet-velvet" width="100%"></a></td>
<td width="33%" valign="top"><a href="https://github.com/LeoBessin/dotfiles"><img src="thumb-dotfiles.png" alt="dotfiles" width="100%"></a></td>
</tr><tr>
<td width="33%" valign="top"><b><a href="https://github.com/LeoBessin/orca-mongo-studio">orca-mongo-studio</a></b><br><sub>TypeScript · MIT</sub><br><br>A MongoDB client that lives inside Orca, built entirely from Orca's own components so it looks native rather than embedded.</td>
<td width="33%" valign="top"><b><a href="https://github.com/LeoBessin/quiet-velvet">quiet-velvet</a></b><br><sub>JavaScript · MIT</sub><br><br>A custom Zebar taskbar for GlazeWM: workspaces, media controls, clipboard history and a notification centre.</td>
<td width="33%" valign="top"><b><a href="https://github.com/LeoBessin/dotfiles">dotfiles</a></b><br><sub>QML · MIT</sub><br><br>Arch Linux, Hyprland and Catppuccin. The configuration I actually use every day, not a showcase rice.</td>
</tr></table>

### How I work

**Send it upstream**  
When something is missing from a tool I use, I add it to the tool rather than working around it in a fork.

<sub>CodeInput, the Discord connector, the Zoho Cliq connector and the Table scroll fix, all opened against `stablyai/orca` rather than patched locally.</sub>

**Tools you can hold**  
Software for the people who build software, running on their own machine, inspectable all the way down.

<sub>`orca-mongo-studio`, `quiet-velvet`, `claude-roadmap-mod`, the Niri/Hyprland dotfiles.</sub>

**Agents for scale, gates for trust**  
I ship at a volume agents make possible, then make the machine prove it: typecheck, tests, integration runs, CI.

<sub>"Set up the AI codebase and workflow" shipped alongside "typecheck, tests, the build and the integration tests run in CI".</sub>

**Finish the boring twenty percent**  
Releases, changelogs, deploy docs, rollback paths. The part most people skip, and the part maintainers notice.

<sub>"each version tag gets a GitHub Release with its changes listed"; automatic production rollback and promotion guards on Fangleaf.</sub>

### Upstream

Pull requests on repositories I do not own.

On [stablyai/orca](https://github.com/stablyai/orca): an editable code field for plugin panels, a Discord connector, a Zoho Cliq connector, and a fix for scrolling a Table's header sideways with its cells.

On [EAnathos/Fangleaf](https://github.com/EAnathos/Fangleaf): mostly release automation, promotion guards and the deploy path.

### Stack

TypeScript and Node most days. Go when the work is a simulation or a
benchmark. Astro and plain CSS on the web, with the design tokens generated
rather than typed twice. Arch Linux, Niri, Docker, and as little as possible
that I cannot read the source of.

### Elsewhere

[leo-bessin.dev](https://leo-bessin.dev) · [LinkedIn](https://www.linkedin.com/in/l%C3%A9o-bessin/)
