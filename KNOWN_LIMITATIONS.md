# Known limitations — v0.17.0-alpha.1

## Platform

- **Windows 10/11, 64-bit only.** No macOS.
- **FL Studio 2026 (version 26) or newer.** Setup stops on older versions.
- Close FL Studio before you run Setup: FL rewrites its MIDI settings when it exits.

## Install

- The installer is **not code-signed** yet. SmartScreen warns: *More info → Run anyway*.
  Check the SHA-256 on the release page if you want to be sure the file is ours.
- loopMIDI (a free virtual MIDI port by Tobias Erichsen) is needed. Setup offers to install it;
  this asks for administrator rights once.
- Setup goes on only when the model you picked answers. No internet or a wrong key → Setup waits.

## Window and language

- The window speaks **English or Russian** (Settings → Window language; by default, as in Windows).
  Requests and answers work in both.
- The first voice request downloads the speech model (~240 MB).

## Sample library

- The sample folder must be on an **NTFS** drive. USB sticks (FAT/exFAT) and network drives do not work:
  AnySesh sorts the library with hard links, and these drives have none.
- After the first sort, restart FL once so its browser shows the sorted tree.

## What it cannot do yet

- Move or edit the clips you put on the Playlist yourself. From 0.12 AnySesh puts its own clips there:
  "make a reference" lays out the whole song, and the song's parts go on as one clip at bar 1.
- Make an automation clip in the Playlist for any knob. From 0.12 "make a reference" makes its own sidechain
  clips; other knob moves ("open the filter over 8 bars", from 0.6) stay in the pattern. For a Playlist clip
  right-click the knob → "Create automation clip".
- Start a new project or open another one: use File → New / File → Open in FL.
- Render or export audio.
- Load third-party plugins into channels or mixer slots.
- Some edits inside FL have no FL undo when made from a script (step sequencer).
  Use "undo" in the AnySesh chat for those.

From 0.5: when you ask for one of these, or FL can't do a step, the chat shows why and the steps to do it by hand.

## Sounds (0.7)

- **Stems** are split on your CPU: a 3-minute song takes about 1.5–4.5 minutes, FL stays playable.
  The first split downloads the model (13 MB). "More precise" needs 16 GB of RAM and takes about 4 times longer.
  The graphics card is not used yet.
- **Copies fitted to your song and stems** are saved in your sorted folder under `_Fitted` and `_Stems`.
  AnySesh never deletes them: your projects may use them. Delete them yourself when you no longer need them.
- **Plugin screens:** your AI must be able to see pictures (many local Ollama models cannot). Some plugins draw
  their window on the graphics card, and the picture comes out empty. In both cases the answer comes from the knob names.
- **Presets by words** load the presets of FL's own synths. For another synth, load it in a channel first:
  AnySesh then picks among its own preset list.

## Make a reference (0.12)

- **Laying out the song takes some minutes.** From 0.17 AnySesh does not use your mouse and keyboard for it:
  you can work in other programs, and FL may stay minimized. While your windows cover the Playlist, the layout
  is slower in a long song. Do not click in FL meanwhile, and keep your mouse pointer off FL's window: AnySesh
  waits up to a minute for it to leave. FL's own windows over the Playlist still stop the layout; AnySesh tells
  you, and "finish the reference" goes on from where it stopped.
- **The display stays on** while a reference is being made: with the display off, FL works about twenty times
  slower.
- **Mixer inserts:** an FL 2026 project has a set number of them (16 in FL's default template). When they are all
  taken, the parts go straight into the "All Drums" and "All Synth" buses, and "give it its own insert" answers
  that no insert is free. Free one, or add inserts in FL's mixer, and ask again.

## Synth knobs and presets (0.10)

- **One part of a sound** ("oscillator B an octave down", "LFO 1 faster") works when the plugin shows its knobs
  to FL. Some plugins show only a few knobs or only macros (Phase Plant): then AnySesh lists the knobs it sees and
  tells you what to turn.
- **Movement on a knob** ("make the cutoff move at 1/4") is written as automation in the pattern, as with
  "open the filter over 8 bars". Serum 2 and Vital get an LFO inside the sound instead.
- **Preset files:** when FL lists a plugin's presets only as "Prog 1, Prog 2…", AnySesh looks for the plugin's
  own preset files. It loads FL presets (.fst) and Serum 2 presets (.SerumPreset) itself. FL takes no other preset
  file from AnySesh (.fxp, .vstpreset, .ffp, .phaseplant: FL only renames the channel), so for those it names the
  preset and its folder: open it in the plugin's browser. Presets in a folder AnySesh does not know are not found.
- **Sounds by words on FLEX and Sytrus** ("a reese in Sytrus") are not set from knobs. Their knobs show only a
  percent of the preset, not seconds or hertz, so AnySesh cannot aim a knob at a value. Pick a preset instead.
- **3x Osc wave shape:** FL does not show the name of the shape, so AnySesh cannot set it. "Reese 2" on 3x Osc
  plays on the default shape. Turn the shape knob by hand.
- **A loop in another tempo:** AnySesh sets the sampler's Time, but FL does not let it set the stretch Mode.
  After "loop on the grid", set Channel settings > Time stretching > Mode to Stretch yourself, or the pitch moves.
  Or ask for a copy in the song's tempo.

## Models

- **Ollama** needs 16 GB RAM and a GPU with 8 GB; on weaker PCs use a cloud model.
  The first answer can take up to 2 minutes while the model loads.
- **ChatGPT and Gemini** do not work from some countries (Belarus, Russia and others not on
  the providers' lists). Z.ai, Groq, GigaChat and Ollama are the free options.
- **GigaChat** answers one request at a time on a personal account. Its free tokens last 12 months.
- **Codex and Copilot CLI** take text only. "Explain this plugin" answers from the knob names, not from a
  picture of the window. Each request counts toward your ChatGPT or Copilot plan.
- Free tiers have rate limits: when you hit one, wait a minute.

## Reporting

- AnySesh sends nothing by itself. To report a bug, save the log in the window
  (*Settings → Diagnostics → Save log*; 0.4 and older: *Collect report*) and attach the file to an issue
  or a #bugs post. The Windows user name in paths is replaced with `%USERPROFILE%`; sample names you rated
  stay in the file; your requests only if you turn on "Include my requests in the log".
