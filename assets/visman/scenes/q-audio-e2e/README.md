# Q Audio E2E

Skill-pack VisMan scene used to validate that `visman-scenes` can import the
generic `q-audio` components across package boundaries.

This scene keeps its own runtime state/resources and composes its UI from:

- `packages/q-audio/components/dj_deck.yaml`
- `packages/q-audio/components/mix_fx_panel.yaml`
- `packages/q-audio/components/scratch_panel.yaml`
- `packages/q-audio/components/drum_pad.yaml`
- `packages/q-audio/components/transport_actions.yaml`

That gives us an end-to-end check that:

- `q-audio` exports reusable generic audio components
- `visman-scenes` can host those components as a skill demo
- local component-ref resolution works across package roots in this repo
