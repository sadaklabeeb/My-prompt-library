# A20 SoC – 3D Cutaway Illustration

- Date created: 2026-12-30
- Project category: Engineering
- Maturity level: 9 (consolidated master prompt not yet tested end-to-end)
- Related reference: A20_SoC_Prompt_Library.pdf (earlier illustration studies)
- Approved visual reference: A20_SoC_3D_Cutaway_Polyimide_RDL_16x9.png (ChatGPT Library)
- Inputs: Optional actual package cross-section photographs and the approved visual reference. Use photographs to guide geometry and the visual reference for composition.

## Copy-ready master prompt

Create a high-resolution, photorealistic 3D engineering cutaway illustration of an A20 SoC-style wafer-level multi-chip module (WMCM). Use the attached package cross-section photographs, if supplied, to guide component geometry, relative thicknesses, materials and interconnect details. Use the approved illustration, if supplied, as the style and layout reference. The result should be suitable for a professional semiconductor technology presentation or technical poster.

### 1. Package architecture and perspective

Use a slightly elevated, nearly frontal camera angle that reveals the package top surface, polished front cutaway and depth of the BGA array. Show the complete unmounted package against a seamless pale cool-white studio background. Use a clean 16:9 landscape composition with generous margins. Keep all cutaway features close to a common front section plane. Use dark charcoal-gray molding compound with a fine matte texture, flat top and sharp square external corners. Do not add a PCB, heatsink, silicon interposer or separate thick package substrate.

### 2. SoC die and microbumps

Place one large rectangular silicon die on the left, occupying approximately 55–60% of the package width. Its exposed face must be nearly flush with the surrounding mold compound, with only a very shallow protrusion so it looks embedded rather than like a separate block projecting forward. Render silicon in smooth satin slate-gray. Under the die, show a dense row of extremely short, small Cu-pillar/solder-cap microbumps. The SoC joint standoff must be noticeably lower than the DRAM solder joint standoff. Fill the narrow interbump region with pale off-white epoxy underfill and modest concave fillets at the die edges. Avoid tall copper columns, oversized copper pads or visible voids.

### 3. DRAM package

On the right, show one separately molded DRAM package containing exactly six thin, dark silicon dies in a closely laminated stack. Align the left die edges and stagger the right endpoints irregularly. Separate adjacent dies with very thin die-attach film lines. Leave a substantial solid dark-gray encapsulant region to the right. Place the stack on its own thin organic substrate with muted green/tan dielectric and fine copper routing. Show only a tiny intercepted gold wire-bond heel near the right side of the substrate surface, as in the reference, not long exposed loops on each die. The DRAM substrate is distinct from the common fan-out RDL. Connect it to the RDL with a row of small, silver solder joints that are taller than the SoC microbumps.

### 4. Fan-out RDL and pad interfaces

Below the SoC and DRAM, render an ultra-thin common fan-out redistribution layer with a warm amber-brown polyimide/passivation appearance, not green. Use the prior nominal 60 µm RDL versus 120 µm DRAM substrate as a visual guide: the common RDL should be approximately half as thick as the DRAM substrate. Suggest seven fine copper redistribution layers with small interrupted traces, discrete lands and tiny tapered vias embedded within dielectric. Avoid thick copper stripes or a PCB-like appearance.

At all SoC microbump, DRAM solder joint and external BGA interfaces, minimize exposed copper pad metal. Pads should be very thin, small, subdued and nearly flush with the surrounding passivation. Use predominantly silver solder joints with only subtle copper glints at actual metallurgical contacts. Do not show thick bright copper collars or oversized pad discs. Every joint must visibly contact its corresponding land; do not introduce an air gap.

### 5. BGA array and IPD

Below the RDL, show a regularly pitched array of realistically sized reflective silver BGA solder balls with flattened wetting interfaces at the upper pad contacts. Reveal additional rows behind the front row to establish 3D depth. Under the SoC footprint, in a depopulated BGA region, place one small, thin IPD die attached active-face-up to the underside of the RDL by a few tiny silver bumps. The IPD must remain suspended, with its lower face above the BGA seating plane and a clearly visible open clearance beneath it. No supporting structure, dark halo or contact with the floor.

### 6. Rendering and annotations

Use restrained metallic reflections, realistic material textures, smooth satin silicon, fine matte mold compound, soft silver solder and understated copper detail. Use balanced studio lighting, crisp material interfaces and sharp focus. Avoid excessive shine, heavy outlines or artificial shadows.

Add a bold dark navy title "A20 SoC" and smaller subtitle "Illustrative WMCM package". Use concise labels and thin, accurately positioned leader lines: "SoC silicon", "6-die DRAM", "Fan-out RDL", "IPD", and "BGA solder balls". No dimension annotations, logos, watermark or additional text.

Output one high-resolution PNG in exact 16:9 landscape format, preferably 1920 × 1080 or higher without stretching the package.

### 7. Final visual verification

Before delivery, check that the SoC is nearly flush with the mold cut face; the microbumps are much shorter than the DRAM joints; exactly six DRAM silicon slices are present; the shared amber-brown RDL is much thinner than the separate DRAM substrate; copper pads are tiny and subtle; solder joints directly contact the correct lands; the IPD has visible clearance beneath it; the outer mold corners are square; and nothing is cropped.

Treat the output as an illustrative engineering reconstruction, not a verified dimensional model or actual device photograph. Do not infer production dimensions, unobserved routing or material composition from the generated image.
