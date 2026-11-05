# Brand Imagery — AI photos, logos on products, light/dark pairs

Load when the output uses AI-generated photos, a brand logo on vehicles / products / signage, or photos that must swap between light and dark mode. Learned from a 29-page logistics site with 90+ generated photos.

## 1. Never let the image model draw the logo
Image models cannot reproduce a logo consistently — bar counts, rounded ends, letter shapes and fonts change on every image.
- Prompt for a **blank, flat, seamless panel** where the logo goes: "the side is one smooth flat blank panel with absolutely no text, no logo, no graphics".
- Simple brand graphics the model CAN draw reliably: a single accent light line, a color band, a stop dot.
- Add the real logo afterwards as a vector layer (section 3).

## 2. Placement rules (every photo, both themes)
- On the main flat panel, front third of the body.
- Vertically centered between the panel's top edge and the nearest horizontal body line (brand line, belt line).
- Clear of seams, doors, cab/trailer gaps, cargo doors, curved noses and edges — leave at least one mark-height of clear space.
- Flat, not squeezed: follow the slope of the nearest body line as a parallelogram; do not apply strong vanishing-point perspective (close-up shots exaggerate it and the logo looks wrong).
- Width ~30–35% of the visible panel.
- Trains / vehicles with a visible nose: add the mark alone, centered on the front face.
- Dark and light versions use the same placement logic.
- **Figma is the source of truth.** If the user adjusts a logo in Figma, read its corner positions (read-only) and use them; never overwrite their file.

## 3. Logo stays live vector (crisp on retina)
A logo baked into a 1536px photo blurs when the photo is scaled to a 2x / 1920 screen; photos hide blur, text does not.
- HTML: keep photos clean; draw the lockup (SVG mark + live text) absolutely positioned over the photo and map its box to the 4 corner points with a `matrix3d` homography. Recompute on resize, theme swap and container size change (ResizeObserver), and account for `background-size:cover` + `background-position` cropping.
- Figma: keep the logo as an editable vector layer inside the photo frame (frame = photo + Logo + Front mark).
- Homography (unit-square → quad, then scale by the lockup's base width/height):
```js
function homog(bw,bh,[[x0,y0],[x1,y1],[x2,y2],[x3,y3]]){
  const dx1=x1-x2,dx2=x3-x2,dx3=x0-x1+x2-x3,dy1=y1-y2,dy2=y3-y2,dy3=y0-y1+y2-y3;
  let a,b,c,d,e,f,g=0,h=0;
  if(!dx3&&!dy3){a=x1-x0;b=x3-x0;c=x0;d=y1-y0;e=y3-y0;f=y0}
  else{const k=dx1*dy2-dx2*dy1;g=(dx3*dy2-dx2*dy3)/k;h=(dx1*dy3-dx3*dy1)/k;
       a=x1-x0+g*x1;b=x3-x0+h*x3;c=x0;d=y1-y0+g*y1;e=y3-y0+h*y3;f=y0}
  return `matrix3d(${a/bw},${d/bw},0,${g/bw},${b/bh},${e/bh},0,${h/bh},0,0,1,0,${c},${f},0,1)`;
} // corners: top-left, top-right, bottom-right, bottom-left; transform-origin:0 0
```

## 4. Light / dark photo pairs
- Generate the night image first, approve it, then reuse the SAME prompt base for day — only lighting and sky change.
- Lock: vehicle model, body color, facing direction, brand line position, camera angle, subject position in frame. Check the pair side by side; regenerate any that drift (e.g. train facing the other way, white van vs graphite van).
- Same placement rules for the logo in both.

## 5. Ratio, resolution, compression
- Match the image ratio to its slot: wide (16:9) for full-bleed and section scenes, square for panels/cards. Never stretch a square photo into a full-bleed section.
- Compose for the layout: ask for "open space on the left/right for text" so copy never sits on the subject.
- Keep lossless originals. Export WebP at ~90% quality; 72% causes visible banding in dark skies.
- Budget the page: a single-file artifact has a size cap (e.g. 16 MB) — sum the encoded images before choosing quality.
- Generated photos are ~1536px wide: full-bleed at 1920 is a ~1.25x stretch. Say so; upscale only if the host allows bigger files.

## 6. Asset map
Before building, list section → photo for every page. No photo twice on one page; every generated photo used somewhere; name assets by page + theme (PAGES/Night/Air hub).
