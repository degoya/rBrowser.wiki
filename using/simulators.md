# Simulators

See your page as someone with a colour vision deficiency or a vision impairment sees it, or as it
looks in sunlight or on a dimmed screen - **one simulation per view**, so two views can show the
same breakpoint side by side: once as it is, once with deuteranopia.

## The fifteen simulations

| Group | Simulations |
| --- | --- |
| Colour vision | Protanopia, protanomaly, deuteranopia, deuteranomaly, tritanopia, tritanomaly, achromatopsia, achromatomaly |
| Vision impairments | Blurred vision (myopia), cataract, glaucoma (tunnel vision), macular degeneration, low contrast sensitivity |
| Surroundings | Direct sunlight, dimmed screen |

**Off** removes the simulation from a view.

**Who draws it.** Chromium renders six of them itself: protanopia, deuteranopia, tritanopia,
achromatopsia, blurred vision and low contrast - as long as you leave the strength untouched and
**Prefer Chromium's own emulation** is on. Everything else, and those six at another strength, is
drawn by the plugin's page script: a filter on the page's root element (a `position: fixed`
header stays in place) and, for the ones that cover part of the view, a layer that clicks pass
through, so sync and input work as before. The picker shows for each view whether its simulation
is *drawn by Chromium* or *drawn by the page script*.

A view keeps its simulation when it reloads or navigates.

## Choose a simulation

| Keys | Command |
| --- | --- |
| `Ctrl+Shift+Space O I` | Open the picker for the active view |

- Click a simulation (or select it and press **Enter**) to apply it to the **active view**.
- **Shift+click** or **Shift+Enter** applies it to **every view**.
- Each group of simulations is a choice with a line that describes each; **Refresh** in the
  panel's header reads every view's simulation again.
- **Apply to every view** (a switch) acts at once: ticked, the active view's simulation and strength go to
  every view; unticked, the active view keeps it and the other views showing the same simulation
  lose it (a view with a different simulation of its own keeps that). The status line says what
  happened. While it is ticked, the next choice applies to every view as well.
- **Strength** (a slider with its value) sets how strong the simulation is, where it has a
  strength.
- The list below shows every view with its simulation, the active view marked.

## Settings

Under **DevTools & Debugging › Simulators** ([reference](settings#simulators)):

| Setting | Default | What it does |
| --- | --- | --- |
| Simulation of a view without its own (`simulators.default`) | Off | What every view shows until you choose another |
| Blur of blurred vision (`simulators.blurPx`) | 2 px | How blurred myopia is at full strength (0 to 20 px) |
| Prefer Chromium's own emulation (`simulators.preferNative`) | on | Off: the page script draws every simulation |
| Keep simulations after a restart (`simulators.persist`) | off | On: each view keeps its simulation across restarts (in `.rbrowser/out/simulators/`) |

## MCP

`simulator_set` sets the simulation of the target views (`type`, one of the fifteen ids such as
`deuteranopia` or `macular-degeneration`, or `"none"`; optional `severity` from 0 to 1). Without
`type` it answers every view's simulation and the catalogue. See [MCP tools](mcp-tools).

## Limits today

- **Chromium views only.** The plugin's page script reaches Chromium views only, so Firefox and
  WebKit views show no simulation yet.
- No badge in the view header shows the active simulation yet, and there is no drop-down in the
  view header; use the picker (`Ctrl+Shift+Space O I`), which lists every view's simulation.
- A simulation is an approximation of how a person sees, not a diagnosis.
