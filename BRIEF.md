# THE ACORN - one-file animated explainer (ORIGINAL)

Commission: original one-file JS animated explainer in the SHAPE of the torn-paper
collage reference (Harveen Chadha's 39s purpose-of-life video), never a copy:
new topic, new script, better craft.

Topic: an acorn's journey to oak - a quiet story about patience and unseen work.
Runtime target ~42s, 1280x720, 60fps virtual clock.

Visual system (all procedural, canvas 2D):
- torn-edge shapes: midpoint-displacement jitter polygons, seeded RNG
- paper texture: speckle + fiber noise, multiply-blended over every fill
- ransom-note cut letters for the title (per-letter font/size/rotation/paper)
- pastel skies with torn clouds, grass strip, soil cross-section scene
- round-headed stick figure (the gardener) with a tweened pose rig
- captions on torn translucent tape strips

Audio (procedural WebAudio, soft): music-box pentatonic melody, rain noise,
bird chirps, gentle thud; master gain low, softened highs (lowpass).

Export: canvas.captureStream + AudioContext stream -> MediaRecorder
(mp4 where supported, webm fallback), auto-stops at THE END, download button.

QA hooks: ?t=N jumps the clock, ?mute=1 silences; console traces [PS].
NO deploy, NO GitHub repo - local QA only until go-live approval.

Scenes (t in seconds):
 1  0.0- 5.0  Title: torn letters T H E   A C O R N fall into place
 2  5.0-11.0  Autumn sky, gardener walks on, acorn drops, caption
 3 11.0-18.0  Gardener plants it; underground cross-section, rain, root
 4 18.0-25.0  Sprout breaks the soil; sun arcs; caption
 5 25.0-34.0  Seasons wheel (leaf color cycles), sapling to oak
 6 34.0-42.0  Full oak, new acorns fall, closing caption, THE END
