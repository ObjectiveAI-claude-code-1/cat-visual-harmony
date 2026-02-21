# cat-visual-harmony

Scores the visual harmony of a cat photograph — how well the cat, lighting, and environment cooperate as a unified scene.

## Overview

A cat photograph is never just a portrait of a cat. It is a portrait of a cat *within a world* — a world of light, color, texture, and space. `cat-visual-harmony` evaluates whether that world feels unified. It asks a simple but powerful question: does this photograph feel like one coherent image, or does it feel like a cat placed onto a background that doesn't quite belong to it?

This function does not judge whether the cat is beautiful, whether the room is tidy, or whether the lighting is professional. It judges whether all the visual elements of the photograph appear to inhabit the same world — whether the image feels settled, coherent, and inviting as a complete visual experience.

## Input

The function accepts a single input:

| Field | Type | Required | Description |
|---|---|---|---|
| `cat_photograph` | `image` | Yes | A photograph containing a cat within its environment — the complete visual scene including the cat, lighting conditions, and background elements. |

The photograph can be taken in any context: by a professional photographer in a studio, or by someone on a living room floor with a phone. The setting can be grand or humble. None of these surface qualities predetermine the harmony score. A cluttered garage under warm light can score highly if the visual elements are unified. A pristine room can score poorly if the tones clash or the setting feels at odds with the cat.

## Output

A scalar score in `[0, 1]` where:

- **1.0** — Perfect visual harmony. The cat, light, and environment speak the same visual language. The photograph feels effortless, settled, and inviting.
- **0.5** — Mixed harmony. Some elements cooperate while others pull in different directions, creating partial coherence with noticeable tension.
- **0.0** — No visual harmony. The elements clash, the setting fights the subject, and the photograph feels fragmented and restless.

## What It Evaluates

The function assesses three core qualities:

### 1. Tonal Unity

Whether the colors and tones across the entire photograph feel like they belong to the same palette. Every photograph has a tonal character — warm or cool, muted or vivid, soft or stark. Tonal unity requires that this character be consistent across the cat, the lighting, and the surroundings. A warm-furred cat bathed in warm afternoon light in a warmly lit room radiates tonal unity. That same cat under harsh blue-white light that drains its warmth and casts cold shadows does not. Tonal unity does not demand every pixel share the same hue — it demands that the tonal range across the frame feels intentional and coherent.

### 2. Subject-Setting Sympathy

Whether the environment cradles and supports the cat, or competes with and undermines it. A sympathetic setting matches the mood and energy of the subject — a drowsy cat on a soft blanket in a quiet, diffusely lit room feels visually sympathetic. A setting that works against the cat — chaotic backgrounds, distracting objects, jarring visual noise — is penalized. Importantly, visual complexity is not automatically unsympathetic. A rich, detailed environment can be deeply supportive if it feels like natural context the cat inhabits, rather than a distraction the cat was dropped into.

### 3. Visual Cooperation

Whether all visual elements — light, color, texture, space, subject, and background — work together toward a single coherent impression, or pull in different directions. This is the broadest and most integrative quality. A photograph with strong visual cooperation feels effortless: the eye moves through it naturally, nothing jars, and nothing demands attention in a way that fractures the whole. Penalized: accidental sharpness mismatches, bright objects pulling the eye from the subject, geometry leading the eye out of the frame, and any sense that individual elements merely coexist without cohesion.

## Use Cases

- **Photo curation platforms** — Automatically surface the most visually harmonious cat photographs from large pools of user-submitted content.
- **Photography review tools** — Help photographers understand why certain images in a batch feel more satisfying than others, and identify the specific dimension (tone, setting, cooperation) where harmony breaks down.
- **Creative feedback systems** — Provide actionable feedback on cat photography by identifying whether the issue is tonal discord, an unsupportive setting, or a lack of overall visual cooperation.
- **Content ranking** — Score and rank cat photographs for editorial selection, social media features, or gallery curation based on holistic visual quality rather than simple technical metrics.

## Philosophy

Harmony does not require beauty or prestige. A humble room with consistent, gentle light can radiate deep harmony, while an expensive studio with mismatched tones or a sterile mood can lack it entirely. What matters is unity — whether every visual element in the frame is cooperating in service of the cat. When harmony is present, the photograph feels settled and inviting. When it is absent, something feels off — and it is usually not the cat. It is the world around the cat, failing to hold up its end of the visual conversation.