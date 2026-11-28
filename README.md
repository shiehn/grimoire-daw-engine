![Grimoire](docs/images/daw-engine.png)

# Grimoire

**The assembled DAW engine, with a headless JSON-RPC protocol any UI can drive.**

Grimoire is the component that wires the other components into one complete, headless audio engine, and is part of
**Signals & Sorcery**, an ecosystem of Rust audio components for building high-performance audio applications and
DAWs.

**Status: Planned: no code yet. This repository holds the design.**

**Documentation:** [signalsandsorcery.com/components/grimoire-daw-engine](https://signalsandsorcery.com/components/grimoire-daw-engine/) · [all twelve components](https://signalsandsorcery.com/components/) · [for agents](https://signalsandsorcery.com/#for-agents) · [llms.txt](https://signalsandsorcery.com/llms.txt)

## What it does

Each Signals & Sorcery component is useful alone. Grimoire is for people who want the whole thing: an engine they can
start, point at a project, and drive from any language.

- **Threads and lifecycles.** A control thread, a writer thread for the project store, the audio callback and the
  background workers, each with written rules about what it may do.
- **Projects.** Open, edit, save and close [Tapestry](https://github.com/shiehn/tapestry-session-model) projects;
  every edit goes through an intent, so undo and replay always work.
- **Playback.** One or more transports, each running a
  [Procession](https://github.com/shiehn/procession-timeline-engine) playback into a
  [Leyline](https://github.com/shiehn/leyline-audio-graph) graph on an
  [Aethergate](https://github.com/shiehn/aethergate-audio-platform) device.
- **Plugins.** Plugin chains through a `PluginHost` trait, with
  [Summoner](https://github.com/shiehn/summoner-plugin-host) as the default implementation, so a crashing plugin
  never takes the engine down.
- **Import, render, bounce and freeze.** Media import through
  [Scriptorium](https://github.com/shiehn/scriptorium-audio-media), offline render on the same graph as live
  playback, and freezing a track to audio as a mechanism an application can apply with its own policy.
- **Recording.** Takes captured through Aethergate and written crash-safe through Scriptorium.
- **The protocol.** Newline-delimited JSON-RPC 2.0 over TCP and local sockets, with events, limits, and a JSON Schema
  for every method. Method groups cover projects, intents, transport, tracks, clips, plugins, render and audio.
- **Method modules.** Applications register their own namespaces of methods beside the built-in ones, so product
  features live in the application, not in the engine.

## How it will be used

As a library:

```rust
// Illustrative sketch: planned, not final.
use grimoire::{Engine, EngineConfig};

let mut engine = Engine::start(EngineConfig::default())?;
let project = engine.open("MySong.project")?;
engine.transport(0).play()?;

// Serve the protocol so a UI in another process can drive it.
engine.serve("127.0.0.1:0")?;
```

Over the protocol, from anything that can open a socket:

```json
{"jsonrpc":"2.0","id":1,"method":"project.open","params":{"path":"MySong.project"}}
{"jsonrpc":"2.0","id":2,"method":"intent.apply","params":{"name":"track.insert","params":{"kind":"audio","name":"Vox"}}}
{"jsonrpc":"2.0","id":3,"method":"transport.play","params":{"transport":0}}
{"jsonrpc":"2.0","method":"event.transport","params":{"transport":0,"playing":true}}
```

A typed TypeScript client generated from the schemas is part of the plan, so web and Electron user interfaces get
autocompletion and checked calls.

## Design principles

- **Headless first.** Everything a user interface can do, the protocol can do. Scripts, tests, command-line tools and
  automated agents are first-class clients.
- **Crash isolation.** Plugins run out of process. The project store survives a crash at any moment.
- **Realtime safety.** The audio path never allocates, locks or waits. Edits are compiled off the audio thread and
  published without locks.
- **Swappable parts.** Every component is reached through its published interface. Replace the device layer, the plugin
  host, the compiler or the store with your own.
- **Generic by rule.** If a feature names one product's concept, it belongs in that product's method modules and app
  data, not in Grimoire.
- **No global state.** Two engines can run in one process.
- **Platforms.** macOS first, then Windows and Linux as the components below support them. Driving a native engine from
  a browser through the protocol works anywhere; running the engine itself in WebAssembly is a later exploration.

## How it fits

Grimoire is the "engine" row of Signals & Sorcery: it depends on the components below it and nothing depends on it
except applications, [Familiar](https://github.com/shiehn/familiar-plugin-sdk) extensions and user interfaces built
with [Glyphwork](https://github.com/shiehn/glyphwork-audio-ui).

What Grimoire deliberately doesn't do:

- **No user interface.** It is an engine. User interfaces talk to it.
- **No product logic.** Product features and business rules live in applications, as method modules and app data.
- **No lock-in.** An application that only needs a graph and a device should use Leyline and Aethergate directly.

## The Signals & Sorcery components

Signals & Sorcery is an ecosystem of twelve Rust audio components ([signalsandsorcery.com](https://signalsandsorcery.com)). Each one is useful on its own, and together they
make a complete engine for audio applications and DAWs. Components meet at small published interfaces (traits, plain
data types, a wire protocol and documented file formats), never at each other's internals, so any one of them can be
replaced by another crate or by your own code.

| Component | Repository | Role | Status |
|---|---|---|---|
| [Runecraft](https://signalsandsorcery.com/components/runecraft-audio-core/) | [runecraft-audio-core](https://github.com/shiehn/runecraft-audio-core) | Shared contracts, realtime safety, process isolation and realtime-safe logging: the floor every other component stands on | Available (0.4, macOS) |
| [Orrery](https://signalsandsorcery.com/components/orrery-musical-time/) | [orrery-musical-time](https://github.com/shiehn/orrery-musical-time) | Tempo and meter, transports, bar, beat and sample maths, timed MIDI | Available (0.4, macOS) |
| [Summoner](https://signalsandsorcery.com/components/summoner-plugin-host/) | [summoner-plugin-host](https://github.com/shiehn/summoner-plugin-host) | Out-of-process VST3 and Audio Unit plugin hosting with crash isolation | Available (0.4, macOS) |
| [Aethergate](https://signalsandsorcery.com/components/aethergate-audio-platform/) | [aethergate-audio-platform](https://github.com/shiehn/aethergate-audio-platform) | Audio devices (cpal, CoreAudio, a fake device for tests) and shared-memory meters | Planned |
| [Leyline](https://signalsandsorcery.com/components/leyline-audio-graph/) | [leyline-audio-graph](https://github.com/shiehn/leyline-audio-graph) | A realtime audio graph with delay compensation, and a compiler from an edit model to a graph | Planned |
| [Cantrips](https://signalsandsorcery.com/components/cantrips-audio-dsp/) | [cantrips-audio-dsp](https://github.com/shiehn/cantrips-audio-dsp) | Built-in mixer DSP: sampler, fader, pan, meters, compressor | Planned |
| [Scriptorium](https://signalsandsorcery.com/components/scriptorium-audio-media/) | [scriptorium-audio-media](https://github.com/shiehn/scriptorium-audio-media) | Decode and encode, a sample store, streaming voices, crash-safe recording | Planned |
| [Tapestry](https://signalsandsorcery.com/components/tapestry-session-model/) | [tapestry-session-model](https://github.com/shiehn/tapestry-session-model) | Tracks, clips, lanes and scenes; edits with undo; a crash-safe project store | Planned |
| [Procession](https://signalsandsorcery.com/components/procession-timeline-engine/) | [procession-timeline-engine](https://github.com/shiehn/procession-timeline-engine) | What plays in each block: regions, notes, automation, launches | Planned |
| [Grimoire](https://signalsandsorcery.com/components/grimoire-daw-engine/) | [grimoire-daw-engine](https://github.com/shiehn/grimoire-daw-engine) | The assembled engine and its headless JSON-RPC protocol | Planned |
| [Familiar](https://signalsandsorcery.com/components/familiar-plugin-sdk/) | [familiar-plugin-sdk](https://github.com/shiehn/familiar-plugin-sdk) | An SDK for plugins and panels that extend a Signals & Sorcery engine | Planned |
| [Glyphwork](https://signalsandsorcery.com/components/glyphwork-audio-ui/) | [glyphwork-audio-ui](https://github.com/shiehn/glyphwork-audio-ui) | Audio UI widgets: meters, knobs, faders, waveforms | Planned |

Dependencies point down, never up. A component may depend on components in the rows below it, never on one above
it, and most need far less than everything below them.

```text
Extend and display   Familiar, Glyphwork
The engine           Grimoire
Musical structure    Tapestry, Procession
Signal flow          Leyline
Sound and devices    Cantrips, Scriptorium, Aethergate, Summoner
The floor            Runecraft, Orrery
```

## Licence

MIT. See [LICENSE](LICENSE).
