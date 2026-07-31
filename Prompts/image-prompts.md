# AI Image Prompts — README Banners

Three banner images for this kit's `README.md` / `README.tr-TR.md`.
Generate with any capable image model (Nano Banana Pro, Midjourney v7,
Flux, GPT-Image, etc.) at a **wide 16:9 banner aspect ratio**, save as
PNG under `docs/images/` (`overview.png`, `core-features.png`,
`design-philosophy.png` — shrink oversized model output first; no bundled script for this in a
kit, use whatever image tool is at hand). The `README.md`/`README.tr-TR.md` image tags
are already live; the pictures appear as soon as the files land.

This file is **self-contained** — no shared base prompt exists anymore.
Every spec-kit owns a completely distinct visual world; this kit must
never reuse another kit's palette, central object, or metaphor.

## Art direction — "The Spectrum Chamber"

This kit's philosophy is *"Verified, not assumed"*: raw text enters, five
specialist lenses examine it simultaneously, and only what survives every
lens counts as a finding. The imagery: **a dark optical observatory
where light is taken apart and proven**, rendered as sleek minimal
sci-fi with volumetric light. No robots, no mascots, no keyboards — pure
optics.

- **World:** a vast dark observatory chamber — crystal prisms, brass
  lens-instruments, floating glass panels, beams of living light.
- **Palette:** deep indigo/near-black space, one white beam splitting
  into a violet-to-cyan spectrum (this kit's classic gradient).
- **Style:** sleek minimal sci-fi illustration, strong volumetric light
  rays, glass and crystal refraction, elegant negative space.
- **Consistency:** all three images share this same world and palette;
  each uses a different shot type and camera angle.

## Negative Prompt (paste into every generation)

```
text, letters, readable words, logos, watermark, low quality, blurry,
humans, faces, robots, mascots, cartoon style, computers, screens,
keyboards, cluttered composition, rainbow of more than five colors,
different art style between images
```

## Image 1 — Overview (`docs/images/overview.png`)

**Slot:** top of the README, under the title/badges.
**Shot:** wide establishing shot inside the chamber.

**Prompt:**
```
A wide cinematic shot inside a vast dark observatory chamber: through a
narrow slit high in the domed ceiling, a single beam of white light —
woven from faintly flowing ribbon-like strands, as if made of unread
manuscript — descends and strikes a great crystal prism floating at the
chamber's center. The prism splits the beam into exactly five clean
rays across the violet-to-cyan spectrum, and each ray lands on its own
floating pane of glass, lighting up delicate etched patterns inside
that pane. Deep indigo darkness everywhere else, elegant negative
space, strong volumetric light, sleek minimal sci-fi illustration,
wide 16:9 banner composition, highly detailed refractions.
```

## Image 2 — Core Features (`docs/images/core-features.png`)

**Slot:** top of the "Key Guidelines" / core-features section.
**Shot:** close orbit shot around the prism, slight diagonal.

**Prompt:**
```
A close diagonal shot orbiting the floating crystal prism: five spectrum
rays leave it, and each ray passes through its own floating brass
instrument suspended in the dark — a magnifying lens that sharpens its
ray into fine detail (close analysis), a two-pan balance whose pans are
small mirrors weighing two light fragments (impartial evaluation), a
drafting compass drawing a perfect luminous arc (precise design), a
fingerprint whorl etched in glass through which the ray reveals hidden
ridge patterns (forensic reconstruction), and a small loom weaving
several thin strands of light into one strong braided thread (context
woven together). Violet-to-cyan spectrum against deep indigo, each
instrument clearly distinct in silhouette, sleek minimal sci-fi
illustration, volumetric light, wide 16:9 banner composition, highly
detailed.
```

## Image 3 — Design & Philosophy (`docs/images/design-philosophy.png`)

**Slot:** top of the "Design & Philosophy" section.
**Shot:** dramatic macro close-up, shallow depth of field.

**Prompt:**
```
A dramatic macro close-up: an articulated brass lens-arm holds a single
sheet of glowing manuscript up into the dark, and a stack of five
crystal lenses aligned in front of it focuses the page's scattered,
blurry shimmer into one razor-sharp point of white light on the far
side — everything that failed the lenses falls away as dim, defocused
haze around the edges of the frame. The sharp focal point is the
brightest thing in the image: clarity earned, not assumed. Deep indigo
darkness, violet-to-cyan refractions along the lens edges, shallow
depth of field, sleek minimal sci-fi illustration, wide 16:9 banner
composition, highly detailed.
```
