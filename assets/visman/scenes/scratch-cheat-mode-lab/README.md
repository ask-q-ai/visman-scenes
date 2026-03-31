# Scratch Core Minimal

Minimal single-deck scratch demo for VisMan audio.

This scene is intended to be the first GitHub-publishable reference for a
single-scene audio package. It uses a user-selected source on `deck_a`,
resource-backed scratch timelines, and live deck viewers to validate playback,
timeline feedback, and scratch control behavior.

## Files

- `scene.yaml`: the scene payload
- `scene-meta.json`: public scene metadata
- `presets/scratch/core-v1.json`: resource-backed scratch timeline presets

## Expected Behavior

- user selects a source for `deck_a`
- playback starts on the selected deck
- spectrum and timeline viewers update with playback
- scratch controls toggle and visibly affect playback
- next-pattern switching cycles through the configured timelines
