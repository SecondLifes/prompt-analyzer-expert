# AI Image Prompts — README Banners

Three banner images for this kit's `README.md` / `README.tr-TR.md`.
Generate with any capable image model (Nano Banana Pro, Midjourney v7,
Flux, GPT-Image, etc.), save as PNG under `docs/images/` (shrink
oversized model output first with `tools/resize-images.bat`), then follow
the placement instructions in `README.md`/`README.tr-TR.md`.

**Golden rules, mascot concept, and structure:** see
[`Prompts/system/image-generation-base-prompt.md`](system/image-generation-base-prompt.md) —
this file only customizes it for this kit, it doesn't restate it.

## This kit's customization

- **Mascot accessory:** a small prism/lens-shaped accessory built into
  its head or chest (evoking the five-lens methodology).
- **Accent color:** a violet-to-cyan gradient, evoking light split
  through a prism into five distinct beams.
- **Anchor object (mandatory in all three images):** a magnifying glass
  held up to a glowing document/report panel with a visible corner-fold.
  No factory/gear/pipe backdrop — a plain desk/workbench only.
- **Shot variety (see base prompt Golden Rule 6):** vary shot type and
  camera angle across the three images, not just the mascot's action —
  same action with the same medium-shot framing three times still reads
  as one repeated image.

## Negative Prompt (mandatory baseline, Golden Rule 8)

Paste this exactly into the negative-prompt field for all three images:

```
text, letters, words, logos, watermark, low quality, blurry, distorted
hands, extra limbs, scary or menacing robot, photorealistic human, generic
stock art, different mascot design between images, factory background,
gears, pipes, industrial machinery, sci-fi facility
```

## Image 1 — Overview

**Slot:** top of `README.md`, right under the title/badges.
**Shot:** wide establishing shot — mascot small-to-medium in frame, desk
and surroundings visible.

**Prompt:**
```
A wide establishing shot, charming illustration of a small builder-robot
mascot (a compact, rounded robot with a small prism/lens-shaped accessory
on its head, glowing violet-to-cyan joints on a dark chassis) sitting at
a workbench seen from a slight side angle, holding a glowing magnifying
glass up to a glowing document-like panel with a visible corner-fold, one
sharp beam of light passing through the lens and splitting into five
distinct violet-to-cyan beams as it inspects the document closely. The
whole scene — mascot, workbench, and document — is visible with room
around it. Plain dark background, no machinery or factory elements, warm
violet-cyan rim lighting, soft ambient glow with a hint of floating
dust/spark particles. Cinematic wide composition, high production value,
digital illustration, detailed.
```

## Image 2 — Core Features

**Slot:** at the top of the "Main Guidelines Taught to AI" section.
**Shot:** medium hero shot — mascot centered, facing the camera directly,
noticeably closer than Image 1.

**Prompt:**
```
A medium hero shot, centered composition: the same small builder-robot
mascot (prism/lens-shaped head accessory, glowing violet-to-cyan joints
on a dark chassis, consistent design with the other images in this set),
facing directly toward the camera at chest height, presenting five
distinct glowing icons floating between itself and the viewer, each a
different facet of the same violet-to-cyan gradient: an intricate
weaving/structuring light pattern (Prompt Engineer & Analyst); a
magnifying, verifying lattice locking onto a document panel (Repo
Auditor); interlocking synchronized gears (DevOps/Config Engineer); a
beam tracing backward through layered translucent panels (Systems
Forensics Analyst); and a beam filtering through a narrowing aperture
(Context Engineer). Plain dark background, no machinery or factory.
Every icon clearly distinct from its neighbors in silhouette. Cinematic,
charming, digital illustration, detailed.
```

## Image 3 — Design & Philosophy: Verified, Not Assumed

**Slot:** at the top of the "Design & Philosophy" closing section.
**Shot:** close-up, dramatic diagonal composition, low camera angle —
noticeably tighter and more unusual framing than Images 1 and 2.

**Prompt:**
```
A tight close-up shot from a low, slightly diagonal camera angle: the
same small builder-robot mascot (prism/lens-shaped head accessory,
glowing violet-to-cyan joints on a dark chassis, consistent design with
the other images in this set), its hands and head filling most of the
frame, holding a magnifying glass up to a small glowing claim-icon (a
speech-bubble-like shape, no text inside) next to an open, glowing
document panel, carefully comparing the two — a checkmark-shaped stamp
raised in its other hand but not yet pressed down, clearly waiting until
the comparison is actually confirmed. Dramatic close framing, shallow
depth of field with the background softly out of focus. Plain dark
background, no machinery or factory, a sense of careful, patient
verification rather than a rushed rubber stamp. Warm violet-cyan
lighting. Cinematic, charming, digital illustration, detailed.
```
