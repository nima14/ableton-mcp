# Live Loop Setup Notes

These notes record the current Ableton Live Lite setup and explain how to use it. They are for this user's local workflow, not required configuration for every ableton-mcp installation.

## Current Live Set

Last checked on 2026-12-19:

- Ableton Live 12.4.17 Lite; Live 12.1 or newer is supported by this MCP project.
- The Set is saved locally as `Live Loop Setup.als` in the workspace root. It is separate from this Git repository.
- Tempo is 120 BPM and time signature is 4/4.
- The Live scale display showed C Minor at the last check. The original Piano, Bass, and Drums clips were created earlier in C major and have been preserved; confirm the scale is intentional before composing more notes.
- Playback is stopped.
- The existing first scene, `Piano + Bass + Drums`, contains the original 16-beat (four-bar) Piano, Bass, and Drums clips.
- `Lead Layer` and `Texture Layer` are additional MIDI tracks. Both have Live's Drift instrument and an empty 16-beat (four-bar) MIDI clip in the second scene.
- `Lead Layer` is armed for recording. `Texture Layer` is not armed.
- Global Quantization is 1 Bar. Metronome Count-In is 1 Bar, and the metronome is set to play only while recording.

Live Lite allows up to eight audio/MIDI tracks. This Set uses five, leaving three available.

## Beginner: Record a Layer

The **Session View** is the grid: tracks are columns, and scenes/clips are rows. It is the easiest view for starting loops. Press **Tab** to switch between Session View and Arrangement View.

1. In Session View, launch the `Piano + Bass + Drums` scene to hear the existing backing loop.
2. `Lead Layer` is already armed. Launch its `Lead - 4 bars` clip from the second scene. This starts its empty four-bar loop without stopping clips on other tracks.
3. Press **Session Record** in Live's top bar. After the one-bar count-in, play the Launchkey. Your notes are recorded into the playing MIDI clip.
4. Press **Session Record** again to stop adding notes. The clip keeps looping; recording longer than four bars adds notes over later passes rather than extending the loop.
5. To record Texture, arm `Texture Layer`, launch `Texture - 4 bars`, and press Session Record again. By default, arming one track disarms the other, so check which track is armed before recording.
6. Press **Ctrl+S** to save changes to the Set.

The blank clips do not contain notes yet. Drift is a synth instrument, so the tracks can make sound when played, but the user supplies the music.

## Seeing the Layers

- In Session View, each instrument has its own column. The highlighted/playing clip shows which loop is active on each track.
- Arrangement View is a left-to-right timeline. It is useful for seeing song structure after Session performances are recorded into the Arrangement; Session clips do not automatically appear there just because they are playing.
- Open a MIDI clip to see its notes in the piano roll. Live shows the note pattern for one clip at a time.

## Launchkey MK4 Notes

- Keep the Launchkey MK4 selected as its own Live control surface and use its DAW input/output ports. Keep AbletonMCP in a separate control-surface slot with its input/output set to None.
- The arrow buttons can navigate/select tracks, but automatic arm-on-selection has not been configured or verified in this setup. Use the track's Arm button to change the recording track.
- Once a MIDI track is armed, Live locks a supported control surface to that track's instrument.

## Connection and Installation Notes

- On this Windows machine, the AbletonMCP Remote Script is installed under the User Library path configured in Live. That configured path has a nested `User Library\User Library` folder; use Live's actual User Library location rather than assuming a standard Documents path.
- After changing files in `remote_script/`, run `uv run ableton-mcp install-script` again, then restart Live and select **AbletonMCP** in a control-surface slot. Keep it separate from the Launchkey MK4.
- The VS Code MCP registration is in the workspace-level `.vscode/mcp.json` and points to this checkout's virtual environment. It is outside this repository.
- The repository was forked to `nima14/ableton-mcp`, with the upstream repository configured as `ok2ju/ableton-mcp`. No source code changes were made for this setup.
- The initial Windows test run reported 301 passed, 7 failed, and 2 skipped. The failures appeared to assume POSIX/macOS behavior; this result has not been rechecked since.
