# quilt-echovision

**Sonar-vision, web-native.** A phone emits an audible chirp (2→8 kHz sweep),
listens to the room's echoes, and learns to reconstruct — from sound alone —
the coarse scene the camera sees. WebAudio + canvas only. No build, no deps,
no uploads: open `index.html`, grant mic + camera.

## The loop (what you witness)

1. **Emit → correlate.** Every 1.5 s a 0.4 s chirp plays; the returned audio is
   cross-correlated against the template. Peaks in the lag profile are
   distances (343 m/s ÷ 2). The live **echogram** (top strip) is the room's
   time-spline: x = sweep, y = distance, brightness = echo strength. Shape is
   a spline in reverberation-time — nothing else.
2. **Sync.** Point the camera somewhere, press *Sync*: one (echo profile →
   8×6 camera summary) pair enters the on-device nursery.
3. **Predict.** k=1 nearest-neighbor in echo space renders the model's scene
   from sound alone (bottom strip).
4. **The discriminator and the pot.** Every sweep, cosine similarity between
   predicted and actual scene is the discriminator's verdict:
   - **> 0.9** — sound sees what the camera sees. Healthy.
   - **0.6–0.9** — environment drifting; generator needs harder challenges.
     Collect syncs *here*.
   - **< 0.6** — **POT-BOUND.** The model exhausted its controlled clips.
     The GAN's escape route is the user: move, collect, expand the nursery.

Pot-binding is not an error state in this demo. It is the mechanism — the
GAN's drive for footage beyond the pot is the whole point, made visible.

## Honest limits (doctrine)

- Mono browser input ⇒ **distance only**. Multi-mic phones report device
  count; true inter-mic direction needs hardware/browser combos that expose
  channels — the seam is named, not faked.
- k=1 NN is a stand-in for the generator. The architecture (echo-embed →
  scene; discriminator = scene-similarity gate) is the deliverable; swap in
  WebGPU/WebNN layers at the marked seams when available.
- Ultrasound (>17 kHz) sweeps are a one-line change (`f=` in `makeSweep`) but
  excluded by default: most laptop speakers can't emit it, and demos that
  silently fail are lies.

## Fleet doctrine embodied

Time is the essential variable: one scalar channel per ear, and geometry
falls out of *when* the echoes arrive. The echogram is the loopcell waveform;
the sync store is the nursery (contrast: novel rooms are ducks, kept whole;
known rooms collapse to pointers); the pot meter is the honest refusal row,
rendered as UI. *Weigh the truth through time and tone* — the weighing is
k=1 for now, and it says when it's out of its depth.

Next evening: multi-mic TDoA direction, pink-noise option, and a WebGPU
generator that trains while you sweep. Then the generator starts moving —
simulating rooms it's never seen and asking the discriminator whether its
echograms would fool the camera. That's when it stops imaging the training
clips and starts imaging the world.
