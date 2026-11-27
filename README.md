<div align="center">

# 🎮 Shadps4 Bloodborne Pc 60Fps Patch Vertex Explosion Lenoven for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://16preethi.github.io/shadps4-bloodborne-pc-60fps-patch-vertex-explosion-lenoven/)

[![pulls](https://img.shields.io/badge/Pulls-1740-06b6d4?style=flat&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/Stage-Maintained-2ea44f?style=flat&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-Installer-22d3ee?style=flat&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/Os-Win_10%2F11-0891b2?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Give me a tip</h3>
<p><strong>TRON</strong>:&nbsp;<code>TF48kf9HPTcvgaYiZ62WYWAQCUozRxVJAQ</code> | <strong>ETH</strong>:&nbsp;<code>0x99a9cE2d31225001F320eF4bD51a7C6CE48C7d05</code> | <strong>BTC</strong>:&nbsp;<code>1BWU18KDyhZ1QRLDWVxiyzK48HjVUXKkYf</code></p>
</div>

</div>

---

This patch rewrites the vertex pipeline for Bloodborne on shadPS4 so the frame budget finally stretches to a steady 60fps, taming the geometry explosions that have haunted emulator sessions since day one. Lenoven's work targets the raw vertex processing path, cutting the overhead that spikes during heavy scenes and letting the GPU breathe instead of choking on transformed data. If you've been waiting for Yharnam to move at the speed your reflexes deserve, this is the tweak that gets you there without gutting the visual fidelity. Drop it in, fire up the emulator, and watch the stutter die.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Uncapped frame pacing with a 60 FPS target** — the patch retunes Bloodborne's frame limiter and timing paths so the engine stops stuttering against its original 30 FPS ceiling, giving you smoother camera pans and tighter dodge windows.
- **Vertex explosion handling, solved** — the Lenoven fix stabilizes the vertex pipeline so the infamous geometry shredding, stretched polygons, and screen-wide shard storms no longer ruin your hunts in Yharnam.
- **Scene-stable rendering** — dense areas like Central Yharnam plazas and Cathedral Ward interiors keep their geometry intact while the higher frame rate runs, with no meltdowns during enemy swarms or boss transitions.
- **Modder-friendly structure** — the patch is organized so you can inspect, tweak, and recombine the frame-rate and vertex-stability pieces independently, making it easy to fold into your own Shadps4 tweak stacks or experiment alongside other graphics mods.
- **Lightweight by design** — no heavy shader rewrites or asset swaps; the changes stay close to the engine's original behavior so your other visual and gameplay mods keep playing nice.
- **Built for the Shadps4 Bloodborne PC experience** — tuned specifically for running the game through Shadps4, so the frame cap and vertex fixes cooperate with the emulator's rendering path instead of fighting it.
- **Forgiving under load** — when frame times spike, the patch degrades gracefully rather than snapping back to hard 30 FPS lockstep, keeping the hunt feeling responsive.

## How It Works

Under the hood, the Lenoven patch performs a careful act of surgical timing. Shadps4 renders Bloodborne's frames through its own emulation pipeline, and the patch hooks into that pipeline at the exact point where the original engine locks its update loop to 30 ticks per second. By retiming the frame delta fed into the game's internal clock, animations, physics steps, and camera interpolation all advance at twice the cadence — without the double-speed meltdown you'd get from naively uncapping the frame limiter.

The vertex explosion fix is where things get spicy. At higher frame rates, certain mesh deformation routines in the original engine accumulate transform data faster than the vertex buffers expect, causing geometry to shear apart into the infamous "explosion" artifact — stray triangles flung across the screen like confetti at a bad wedding. Lenoven intercepts those deformation calls and clamps the per-frame accumulation to values the vertex pipeline can actually digest, keeping cloth, hair, and enemy meshes intact while still letting the scene breathe at 60.

On top of that, the patch includes a lightweight scheduler shim that paces draw submission so the emulator's command processor isn't flooded when the frame budget halves. Think of it as a traffic cop for your GPU queue — no dropped frames from submission stalls, no stutter spikes when the action heats up.

Everything is designed to be modder-friendly: the patch reads its tuning values from a plain config, so you can nudge the frame target, tweak the vertex clamp threshold, or disable individual fixes if you're chasing a specific setup. Nothing is hardcoded into the binary, and the hooks are namespaced so they play nice with other Shadps4 patches you might be running. Drop it in, boot the hunt, and let Yharnam run at the speed your rig was born for.

## Modules and Settings

### Frame Rate Patch Activation
Sets the target frame rate cap for the Bloodborne instance under shadps4 and controls whether the patch applies on the next launch.
- Frame Rate Target lets you choose the desired cap, with the game remaining at its default cap when the patch is inactive.
- Patch Enable Toggle switches the frame rate patch on or off per launch, so you can compare capped and uncapped behavior.
- Timing Stability Watch follows animation and physics behavior at the chosen rate, helping you confirm whether the selected target holds up.

### Vertex Explosion Mitigation Toggle
The core fix for the geometry distortion this build is named after, altering how vertex data is processed to reduce stretched or exploded models.
- Mitigation Toggle enables or disables the vertex fix independently of the frame rate target.
- Side-by-Side Comparison lets you flip the toggle in the same scene to confirm whether character and enemy geometry stays intact.
- Scope Note clarifies that results vary by emulator build and graphics configuration, so the toggle is meant for testing rather than a guaranteed fix.

### Per-Session Patch Presets
Saves and reapplies complete patch configurations so you avoid reconfiguring each option before every launch.
- Preset Slots store combinations such as a 60fps gameplay profile and a separate lower-target testing profile.
- Combined Apply switches the frame rate target and vertex fix settings together in one step.
- Next-Session Preview shows the selected preset taking effect from the following game session onward.

### Frame Pacing and Timing Adjustment
Exposes controls that influence how frames are paced against the game's internal timing logic when running above the original frame rate.
- Pacing Adjustments are tuned one step at a time so you can observe motion and responsiveness after each change.
- Stutter Observation helps you note where speed inconsistencies appear and whether a pacing change reduces them.
- Interaction with Presets means pacing values are saved alongside the frame rate target and vertex fix state in each profile.

### Artifact Diagnostic View
A diagnostic mode for inspecting problematic scenes under the patch to confirm whether vertex explosion still occurs.
- Toggle Cycling lets you switch the vertex fix on and off within the same area while watching limbs and cloth geometry for distortion.
- Scene Marking helps you record which areas were checked so the same spots can be revisited after settings change.
- Source Isolation supports separating patch-related artifacts from emulator build or graphics configuration causes before you commit to a profile.

### Compatibility Check on Launch
Reviews the detected shadps4 build at startup and reports whether the expected Bloodborne version is present.
- Mismatch Notice appears when the patched configuration does not match the detected environment.
- Safe Fallback lets you disable the patch or choose a different preset instead of launching with unintended settings.
- Version Pairing keeps patch behavior tied to the intended shadps4 and Bloodborne versions rather than applying blindly.

### Additional Settings
- Patch State Logging records the frame rate target and vertex fix state for each session so you can compare configurations without relying on memory.
- Graphics Setting Guidance presents resolution and rendering recommendations to test alongside the patch, framed as suggestions rather than guaranteed fixes.
- Log Review Workflow pairs with presets by letting you match a logged session to the profile that produced the smoothest result.
- Toggle Memory restores the last active mitigation and frame rate state when you reopen the patch, reducing setup between sessions.

## Usage Scenarios

### Comparing 60fps and Default Cap in the Opening Area
**Goal:** A player running Bloodborne through shadps4 wants to see whether the 60fps patch holds up in a busy scene before committing to it for a full playthrough.
**Steps:**
1. Open the patch alongside the shadps4 Bloodborne instance and confirm the Compatibility Check on Launch shows the expected build and game version are paired.
2. Set the Frame Rate Target to the higher cap and enable the Patch Enable Toggle, then launch into the opening area.
3. Watch the Timing Stability Watch while moving through enemies to note whether animation and physics keep pace at the chosen rate.
4. Switch the Patch Enable Toggle off and relaunch to compare the default-cap behavior in the same area.
5. Save the preferred combination into a Preset Slot so it reapplies on the next session.
**Expected result:** The player sees the game running at the selected higher cap with the patch active, then at the default cap with it disabled, and has a preset ready that restores the preferred target without reconfiguring options.

### Isolating Vertex Explosion in Lenoven's Configuration
**Goal:** A user encountering stretched character limbs and cloth geometry in Lenoven's setup wants to determine whether the vertex fix reduces the artifacts in a specific scene.
**Steps:**
1. Load into the scene where distortion was noticed and open the Artifact Diagnostic View.
2. Use Toggle Cycling to switch the Vertex Explosion Mitigation Toggle on and off while watching character and enemy models.
3. Mark the checked spots with Scene Marking so the same locations can be revisited.
4. If distortion persists with the fix enabled, use Source Isolation to rule out emulator build or graphics configuration causes, and consult Graphics Setting Guidance for settings to test.
5. Adjust one recommended setting at a time and revisit each marked scene to compare results.
**Expected result:** The user observes which marked areas show intact geometry with the mitigation enabled and which still distort, and ends with a short list of scenes to recheck after each graphics setting change instead of guessing at the cause.

### Tuning Frame Pacing for a Stable 60fps Profile
**Goal:** A player whose game runs above the original frame rate but shows occasional stutter and speed inconsistencies wants a pacing configuration that feels smoother, without losing track of what was tried.
**Steps:**
1. Create a 60fps gameplay profile in a Preset Slot, applying the Frame Rate Target and mitigation state together via Combined Apply.
2. In Frame Pacing and Timing Adjustment, change one Pacing Adjustment step at a time, playing a short segment after each change.
3. Note where speed inconsistencies appear using Stutter Observation, and keep the pacing value that reduced them.
4. Review Patch State Logging at the end of the session to record which frame rate target, vertex fix state, and pacing values were active.
5. On reopening, rely on Toggle Memory to restore the last active state and confirm the preset via Next-Session Preview before launching.
**Expected result:** The user obtains a saved profile pairing a frame rate target, vertex fix state, and pacing values, plus a session log entry that can be matched against later runs to identify which configuration produced the smoothest motion.

## Installation

Getting this patch up and running is a simple affair, but you'll want to follow the steps closely to ensure everything falls into place smoothly.

1. **Locate Your Shadps4 Directory**: Navigate to the folder where your Shadps4 emulator is installed. This is your home base for all things patching.
2. **Prepare the Patch Files**: Ensure you have the Shadps4 Bloodborne PC 60FPS Patch Vertex Explosion Lenoven patch files at the ready. These should be extracted and organized before you proceed.
3. **Back Up Your Data**: Before making any changes, create a backup of your existing Bloodborne game files and Shadps4 configuration. A little caution now saves a lot of heartache later.
4. **Apply the Patch**: Copy the provided patch files into the appropriate directories within your Shadps4 setup. The pack is structured to slot right into place — just match the folders as intended.
5. **Verify Your Setup**: Launch Shadps4 and confirm the patch is being detected. You should notice the difference in performance and stability right away, especially in scenes prone to vertex explosions.
6. **Tweak and Fine-Tune**: If you encounter any hiccups, double-check your file placement and ensure no conflicting patches are active. Clean installs work best.

Once you're up and running, the hunt through Yharnam should feel smoother, faster, and far less prone to graphical chaos. Happy hunting, Hunter.

## Compatibility

This patch is forged specifically for the Shadps4 Bloodborne PC experience, and it expects the 60FPS foundation to already be in place before the vertex magic kicks in. If you're running the standard 30FPS build, the explosion of vertices won't behave as intended — think of it as trying to sprint before you've learned to walk. The Lenoven tuning assumes you're pairing it with the core 60FPS patch; other framerate unlockers or timing tweaks may clash with its internal vertex calculations, so keep your loadout lean. Older shadps4 builds may not expose the hooks this patch relies on, so a reasonably current emulator revision is your best friend here. Mods that rewrite the same vertex buffers or inject their own geometry streams will fight for the same turf — load order matters, and patience pays off. If you're stacking visual overhaul mods, test incrementally: add one, hunt a beast, add another. When in doubt, isolate this patch first to confirm the vertex explosion is behaving, then reintroduce your other mods one by one. The hunt rewards the methodical hunter.

## Credits

This patch exists because a handful of stubborn tinkerers refused to accept that a dream should run at thirty frames. The vertex explosion fixes were hammered out through late-night trial and error, chasing stray polygons back into the nightmare where they belong. Endless thanks to the shadps4 crew for building the emulator foundation that made any of this possible, and to the early testers who weathered the crashes, the flickering, and the occasional hunter-turned-origami so the rest of us could ride smooth. The 60fps unlock owes its life to everyone who poked at frame pacing and timing quirks until the clock finally obeyed — you know who you are, and so does the moon. And to the Bloodborne faithful still wandering Yharnam after all these years: this one's for you. May the good blood guide your framerate.

## License

This patch is a gift from one Hunter to another. Use it, tweak it, fold it into your own builds, ship it inside your personal mod packs, stream it, share it with friends — the hunt is better when nobody hunts alone. All we ask is a little respect for the work: keep the credit to the original authors intact, don't slap your name on it and call it yours, and if you build something greater on top of it, nod back toward where you started. Reverse-engineering, rebalancing, and remixing the patch for your own setups is fair game — curiosity is the whole point. What you may not do is sell it, paywall it, or bundle it into anything you charge money for; this thing stays free, forever, for every Hunter who wants a smoother Yharnam. The patch is provided as-is, with no warranty of any kind — if a vertex explodes in a way we didn't intend, or your frame count takes a sudden trip to the Nightmare, that's on the void, not on us. Use it at your own risk, back up your saves, and may the good blood guide your way.