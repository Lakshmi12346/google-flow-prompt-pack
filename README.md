# Google Flow Prompt Pack (`labs.google/flow`)

A curated, copy-paste prompt pack for **Google Flow** combining **8 distinct Photo Styles** (**Nano Banana / Imagen** stills & Ingredients) and **8 distinct Video Styles** (**Veo 3.1** Text-to-Video, Ingredients to Video, Frames to Video, Camera Control & Native Audio).

> Want a visual card UI with **1-click Copy buttons**? Open [`index.html`](./index.html) locally in any browser (or enable **GitHub Pages** on `main` / root).

---

## Quick Prompt Formulas

- **Photo Formula (Nano Banana / Imagen):**
  `[Framing & Lens] + [Subject & Pose/Details] + [Setting & Props] + [Lighting & Color Palette] + [Film/Render Texture] + [Aspect Ratio]`
- **Video Formula (Veo 3.1):**
  `[Camera Move & Lens] + [Subject Action Over Time] + [Ingredient / Frame Anchor] + [Lighting & Atmosphere] + [Native Audio / Spoken Dialogue in Quotes]`

**Workflow Tip:** Generate your hero character, prop, or start/end bookends using the **Photo Prompts** first, then lock up to **3 assets** inside **Ingredients to Video** or bookends inside **Frames to Video** so identity never drifts after 2 seconds.

---

## Part 1 — Different Style Photo Prompts (8 Styles)

### 1. 35mm Editorial Street Film (`9:16` • Kodak Portra 400)
```text
Candid medium portrait of a young creative standing on a sunlit cobblestone street after rain, shot on a 35mm film camera with Kodak Portra 400 grain, 50mm f/1.8 lens with shallow depth of field, warm golden hour rim light catching hair and jacket fabric, soft natural skin textures, subtle halation on streetlights, editorial street photography, vertical 9:16 framing.
```

### 2. Ultra-Clean Commercial Product Studio (`9:16` / `1:1`)
```text
Minimalist studio product photography of a frosted matte obsidian wireless earbuds case resting on a sculpted travertine stone pedestal, soft overhead diffused softbox key light with crisp cyan edge rim light, gentle contact shadow, subtle water droplets on stone surface, 85mm macro lens f/4, clean sage-cream backdrop, zero text, ultra-sharp commercial campaign still.
```

### 3. Cyber-Noir Neon Rain (`9:16` / `16:9` • Anamorphic)
```text
Wide anamorphic cinematic still of a lone courier in a dark waterproof trench coat standing beside a glowing holographic kiosk in a rain-soaked Tokyo alley at midnight, neon magenta and cyan signage reflecting across wet asphalt puddles, atmospheric volumetric mist, horizontal anamorphic lens flare, 35mm lens, moody cyber-noir color grade.
```

### 4. Tactile 3D Claymation Miniature (`9:16` • Tilt-Shift)
```text
Handcrafted stop-motion claymation miniature diorama of a tiny cozy filmmaker desk with a miniature glowing monitor, coffee cup, and desk lamp, visible subtle fingerprint textures in pastel matte polymer clay, warm tungsten practical lighting, tilt-shift 50mm macro depth of field, charming tactile aesthetic, vertical 9:16 composition.
```

### 5. Brutalist High-Fashion Architectural Editorial (`9:16` • `85mm`)
```text
High-fashion editorial full-body photograph of a model wearing an oversized charcoal tailored coat inside a massive raw brutalist concrete atrium, dramatic diagonal shaft of harsh midday sunlight slicing across concrete walls, 85mm telephoto compression, deep sculptural shadows, monochrome slate palette with subtle warm skin highlights, editorial architectural look.
```

### 6. Hand-Painted Anime Pastoral Still (`16:9` / `9:16` • Gouache + Ink)
```text
Hand-painted 2D anime background art and character still of a traveler sitting on a quiet mossy train platform overlooking a sunlit turquoise sea, towering luminous cumulus clouds in a cerulean summer sky, lush gouache painted wildflowers swaying beside wooden rails, delicate ink outlines, nostalgic warm afternoon light, cel and watercolor texture.
```

### 7. High-Speed Macro Food & Beverage (`9:16` • `100mm` Macro)
```text
Extreme 100mm macro commercial photograph of an amber iced espresso tonic mid-splash inside a fluted crystal glass, suspended citrus zest droplets sparkling in warm golden backlight, fine condensation pearls running down the glass, rich dark walnut surface, razor-sharp frozen droplets with creamy bokeh background, vertical 9:16 frame.
```

### 8. Retro 90s Direct-Flash Snapshot (`9:16` • Disposable Film)
```text
Authentic 1998 snapshot photograph of two friends laughing beside a vintage silver hatchback in a neon-lit diner parking lot at night, harsh direct on-camera flash creating crisp foreground illumination and hard shadows behind subjects, slight warm tungsten background cast, subtle 35mm disposable camera grain and natural candid framing.
```

---

## Part 2 — Different Style Video Prompts (8 Styles)

### 1. Viral FPV Drone Fly-Through (`Veo 3.1 Quality` • `9:16`)
```text
Fast continuous FPV drone fly-through swooping low over misty pine treetops at sunrise, diving smoothly through an open glass pavilion window onto a glowing minimalist creator studio desk where an espresso cup steams in morning sunbeams, crisp motion blur, photorealistic lighting. Audio: rushing wind swooshes cleanly into a muffled indoor room acoustic with a soft ceramic cup clink and calm birdsong outside.
```

### 2. Consistent Creator Talking-Head (`Ingredients to Video` • `9:16`)
> Attach `Ingredient 1 = Creator Photo`, `Ingredient 2 = Studio Photo`
```text
Medium close-up vertical 9:16 shot of the character from Ingredient 1 sitting in the modern studio from Ingredient 2, speaking directly to camera with confident natural hand gestures and eye contact, gentle handheld micro-movement slowly pushing in on a 50mm lens, warm key light and soft cyan background accent. Dialogue (natural energetic tone): "Stop regenerating broken clips—lock your three ingredients first, and every single cut stays consistent." Audio: crisp studio vocal clarity, subtle natural room ambience, no background music.
```

### 3. Seamless Day-to-Night Match-Cut Morph (`Frames to Video`)
> Attach `Start Frame = Sunlit Street Photo`, `End Frame = Cyber-Noir Night Photo`
```text
Smooth continuous 180-degree orbital camera arc starting on the bright golden-hour street scene from the first frame and seamlessly rotating as sunset deepens into cobalt twilight, streetlights and neon signs flickering alive one by one across wet pavement until locking cleanly onto the exact rain-soaked midnight composition of the end frame. Audio: gentle evening street breeze blending seamlessly into distant rain patter, neon electrical hum, and a smooth rising shimmer transition.
```

### 4. Luxury Tech / Perfume Commercial Arc (`Ingredients to Video`)
> Attach `Ingredient 1 = Product Studio Photo`, `Ingredient 2 = Dark Slate / Water Texture`
```text
Ultra-slow 100mm macro orbital glide around the matte obsidian product from Ingredient 1 resting on dark rippled slate from Ingredient 2, a single precision beam of warm amber light sweeping across the bevelled edges while microscopic mist drifts softly past in slow motion at 60fps aesthetic, rich shallow depth of field. Audio: subtle crystalline glass shimmer, soft low sub-bass swell, and a crisp magnetic latch click at the peak of the light sweep.
```

### 5. ASMR Lo-Fi Rain Desk Loop (`Text to Video` + `SceneBuilder Extend`)
```text
Locked tripod 50mm medium shot of a warm oak desk beside a tall rain-streaked apartment window at dusk, delicate white steam rising slowly from a ceramic matcha mug beside an open sketchbook and softly glowing amber brass lamp, raindrops tracing slow trails down the glass pane outside with soft blue city bokeh. Audio: realistic steady rain pattering against glass, subtle distant muffled thunder, and faint quiet pen-on-paper scratch. Zero music.
```

### 6. High-Energy Anime Sakuga Action (`Veo 3.1 Quality` • 2D Cel)
```text
Hand-drawn 2D anime sakuga action sequence tracking low beside a futuristic rooftop runner vaulting across rain-slick billboards at night, flowing scarf snapping violently in wind, glowing electric sparks erupting beneath boots on impact with dynamic Dutch-angle whip-pan follow-through and painted impact frames. Audio: heavy fabric snap in wind, sharp metallic footstep clangs, crackling electric arc bursts, and intense whoosh on jump.
```

### 7. Stop-Motion Tactile Clay Craft (`Ingredients to Video` • `12fps`)
> Attach `Ingredient 1 = Claymation Miniature Photo`
```text
Charming stop-motion claymation animation rendered at authentic 12fps stepped frame cadence based on the miniature diorama from Ingredient 1, tiny sculpted clay clouds drifting slowly past a cardboard window while a miniature clapperboard snaps shut and tiny glowing paper notes pop upright across the wooden desk surface, warm overhead lamp bounce. Audio: crisp wooden clapperboard snap, soft papery pop sounds, and gentle tactile clay squeak foley.
```

### 8. Architectural Light Time-Lapse (`Veo 3.1 Quality` • `24mm` Wide)
```text
Static tripod 24mm wide architectural time-lapse inside a vast minimalist glass-and-concrete conservatory as crisp afternoon sunbeams sweep rapidly across stone arches, shadows lengthening dramatically while fast-moving clouds race across the skylight glass and shift the room from warm ochre sunlight into cool cobalt blue hour as warm floor uplights glow to life. Audio: subtle rushing time-lapse wind ambience fading smoothly into quiet evening room tone and soft electrical light hum.
```

---

## 3-Clip Viral Reel Workflow (`SceneBuilder`)

1. **Clip 1 — Hook (`0s–2.5s`, `Veo 3.1 Fast`):** Start immediately mid-motion (`FPV` or `Frames to Video`).
2. **Clip 2 — Consistency (`2.5s–5.5s`, `Ingredients to Video` + `Extend`):** Lock up to 3 Photo Pack assets so characters and props stay identical.
3. **Clip 3 — Clean Payoff (`5.5s–8.0s`, `SceneBuilder Trim + Audio`):** Trim dead opening frames on joins, blend native SFX/dialogue, and export in `9:16`.

---

Curated by **@aistudiooff** • MIT License
