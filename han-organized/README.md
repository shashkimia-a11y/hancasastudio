# HÀN Casa Studio — Panel Catalog Image Library

All 56 images from the factory catalog, organized for use on hancasastudio.com.

## Folder structure

```
covers/                — catalog cover and overview pages
brand/                 — spec sheet and material details
wood/
  00-cover.jpg         — series cover (use as Wood category hero)
  swatches/            — material texture grid
  rooms/               — W01–W11 lifestyle photos
cloth/                 — CL01–CL05
stone/                 — ST01–ST07
metal/                 — M01–M08
solid/                 — SL01–SL11 + M09
```

## How to use in Lovable

1. Upload this whole folder into your Lovable project under `public/products/`
2. Reference paths like `/products/wood/rooms/W01-bedroom.jpg` in `products.ts`
3. Each filename starts with the panel code (W01, ST05, etc.) so the mapping is obvious

## Recommended use per section

**Hero / demo room (Try In Your Room canvas):**
- `solid/rooms/SL09-cream-living.jpg` — clean, warm, minimal
- `stone/rooms/ST07-dining-stone.jpg` — elegant, well-lit
- `wood/rooms/W08-warm-living.jpg` — atmospheric

**Heritage section backdrops:**
- `wood/rooms/W01-bedroom.jpg` — has Chinese ink painting, perfect for heritage story
- `solid/rooms/SL11-black-carbon.jpg` — moody, premium feel

**Process section:**
- `brand/03-spec-page.jpg` — shows the material composition

**Panel category tiles (5 series cards):**
- Wood: `wood/rooms/W05-living-fireplace.jpg`
- Cloth: `cloth/rooms/CL01-cream-living.jpg`
- Stone: `stone/rooms/ST05-black-marble.jpg`
- Metal: `metal/rooms/M07-champagne-living.jpg`
- Solid: `solid/rooms/SL09-cream-living.jpg`

**Panel detail / swatch displays:**
- Use the `swatches/` files which show all colorways in a grid
- Pair with the individual room shot for each code
