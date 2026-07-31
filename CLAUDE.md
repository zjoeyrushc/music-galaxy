# Music Galaxy — an interactive 3D star-map of music genres

Single-page Three.js app that renders ~184 music genres as stars in a navigable 3D
"galaxy." Genres are nodes, "evolved-from" relationships are edges. Bilingual (EN/中文),
click a star for a lineage + Spotify/YouTube listen panel. Aesthetic > exhaustiveness:
this is a curated, shareable piece, not an encyclopedia. Visual concept inspired by
musicmap.info; all data & prose are original (see Attribution).

## Run it
- `data/../.claude/launch.json` defines server `music-galaxy` → `python3 -m http.server 8137 --directory music-galaxy`.
- Or from this dir: `python3 -m http.server 8137` then open `http://localhost:8137`.
- Best viewed full-screen desktop (≥1400px); narrow viewports crowd the labels.

## Files (this is the whole project)
- `index.html` — the entire app (HTML + CSS + ES-module JS, Three.js via CDN importmap). No build step.
- `data/genres.json` — **THE SOURCE OF TRUTH.** All structure, content, colors AND precomputed
  3D positions live here. The app just reads and renders it. To change anything about the
  map, edit this file. (There is no live build pipeline retained — see "Editing".)
- `data/genres-v1-musicmap.json` — archived first version (data derived from musicmap.info). Not used.

---

# 1. Data model (`data/genres.json`)

```jsonc
{
  "meta": { "name":"Music Galaxy", "nodes":184, "edges":477, "echoes":47, "source":"…attribution…" },
  "families":  [ { "id":"hou", "name":"House", "tier":"electronic", "color":"#45e7ed" }, … ],
  "famColors": { "hou":"#45e7ed", … },        // id→color, same data as families[].color (render convenience)
  "nodes":     [ Node, … ],
  "edges":     [ { "from":"gst_hinrg", "to":"hou01" }, … ],   // directed: from = ancestor, to = descendant
  "echoes":    [ { "id":"brb02", "fam":"hip", "pos":{x,y,z} }, … ]   // dual-membership ghosts (see §3)
  // each families[] entry also carries "blurb":{en,zh} — ONE sentence of that family's
  // classification logic. UI: legend/3D-label hover tooltip (#famtip) + a 5s toast (#famblurb)
  // on enterFamily (the toast is the touch-device path, since phones cannot hover).
  // Dance families' blurbs speak lineage; the non-dancefloor cluster states its organizing
  // principle in a fixed frame — ZH "围绕「X」展开——…" / EN "Built around X: …":
  // Ambient=SPACE/空间, Downtempo=SLOW GROOVE/慢律动, Electronica=LIVE PLAYING/真人演奏,
  // Experimental=TECHNIQUE/手法, Synth-Pop=the SONG/歌曲, Internet=ONLINE AESTHETICS/网络美学,
  // Industrial=AGGRESSION/攻击性 (ZH slot for Electronica is 「LIVE」, kept in English on purpose).
  // Rule: the slot word carries what is UNIQUE to that family (Industrial's slot is AGGRESSION,
  // not MACHINE — every family is machines); the body sentence carries the rest.
  // ZH COPY RULE (author's voice, 2026-07): genre names and scene jargon stay in ENGLISH inside
  // Chinese prose — House / Disco / Funk / Gospel / Reggae / Soul / Hip-Hop / rave / breakbeat /
  // drum break / sub-bass / groove / growl / drop / breakdown / Sound System / four-on-the-floor.
  // Only general musical vocabulary is Chinese (合成器/采样/鼓机/失真/人声/贝斯/底鼓/舞池/律动).
  // Always put a space between CJK and Latin ("把 Disco 做成", not "把Disco做成").
}
```

**Node**:
```jsonc
{
  "id":"hou01",                 // stable unique key; edges/echoes reference it
  "name":"Chicago House",       // display name — ALWAYS shown in English in every language
  "family":"House",             // display family name
  "familyId":"hou",             // → families[].id ; drives color, legend group, layout wedge
  "tier":"electronic",          // "electronic" | "root" | "galaxy"  (see §2)
  "alsoIn":["tec","hip"],       // guest families → each produces an echo star (see §3). [] = none
  "year":1983,                  // origin year (int|null). Drives Y height + within-family ordering
  "pos":{"x":96.44,"y":2.13,"z":1.56},   // PRECOMPUTED 3D position. index.html reads this verbatim
  "desc":{"en":"…50-75 words…","zh":"…90-150 汉字…"},   // bilingual; see language rules §5
  "songs":["Artist – Title", …],         // 3-4 signature tracks, English, en-dash separator.
                                //  POLICY: one track per artist; only genre-defining giants may keep 2
                                //  (Eno, Miles Davis, The Orb, Robert Miles, James Blake, Nujabes,
                                //   Tangerine Dream, Parliament/Funkadelic). Pick by fame+pioneering status.
  "sq":"latin freestyle",       // OPTIONAL disambiguated search query for genres whose bare name
                                //  mis-searches (Freestyle, Berlin School, Wave, Noise…, ~30 nodes).
                                //  Drives BOTH the Spotify & YouTube listen links.
  "songIds":["0vryyKyx…",null,…],// OPTIONAL, aligned 1:1 with songs[]. Verified Spotify track ids,
                                //  baked offline (TuneMyMusic perfect-match import → Exportify CSV →
                                //  matched by normalized artist+title). null = no perfect match.
                                //  UI: id → green ♪ row, click swaps an inline 80px track embed
                                //  (first id auto-embeds on panel open); null → YouTube search link.
                                //  493/696 songs covered (180/184 nodes ≥1). NO Spotify API involved.
                                //  Rows are sorted playable-first; whole row is the click target;
                                //  IDs also filled via offline web-search of open.spotify.com/track URLs.
  "spotify":null, "youtube":null,        // playlist ids (currently null → panel shows search links)
  "verified":true               // true = a dedicated English Wikipedia article existed when built;
                                //  false = no standalone article (redirect) → objective "niche" signal
}
```

Key invariant: **`pos` is precomputed and stored.** index.html does NOT compute layout; it
copies `pos` into a THREE.Vector3. If you add/move nodes you must supply/adjust `pos`
(formulas in §4). `familyId` must exist in `families`.

---

# 2. Classification philosophy (the most important thing)

The map has **three tiers**, each rendered differently:

| tier | what | palette | placement |
|---|---|---|---|
| `electronic` | the electronic-music genres themselves (18 families) | vivid cool spectrum | the main folded ring |
| `root` | non-electronic ancestral traditions that birthed it (5 families) | warm, muted/earthy | in the ring, sit LOW (they're old) |
| `galaxy` | wholly separate musical universes (2) | soft, desaturated | two distant nebula clusters far outside the ring |

**Families (25 total):**
- **electronic (18):** House · Disco & Hi-NRG · Techno · Trance · Hardcore · Hard Dance ·
  Drum & Bass · Breakbeat · Electro & Club · UK Garage & Bass · US Bass · Ambient ·
  Downtempo & Beats · Electronica · Experimental · Synth-Pop & Wave · Internet Microgenres · Industrial
- **root (5):** Jazz · Funk & Soul · Hip-Hop · Rock · Reggae & Sound System
  *(the Black-American + rock + Jamaican foundation)*
- **galaxy (2):** Classical · World  *(both galaxies carry a few real edges into the ring —
  Minimal Music → microhouse/ambient…, World Music → Goa Trance/Psybient/Folktronica/Baile Funk/Kwaito/Gqom/Amapiano)*

**How families were decided (the reasoning a future editor must preserve):**

1. **Grounded in Wikipedia, consolidated for legibility.** Genre facts (year, origins) are
   cross-checked against English Wikipedia infoboxes. But Wikipedia's ~23 top-level electronic
   headings were *merged* into readable families. Rule: **no single-member families** (every
   family ≥3, so nothing floats alone).
2. **Classify by descendant lineage, NOT by nationality — the deliberate anti-musicmap stance.**
   musicmap boxes genres by origin/nation (e.g., a "Jamaica" box). We refuse that for electronic
   genres (Reggaetón → House near Moombahton; Disco → Disco & Hi-NRG). The Jamaican tradition itself
   (Ska/Rocksteady/Reggae/Dub/Dancehall/Ragga) is a ROOT family — `Reggae & Sound System` — because,
   like Jazz or Hip-Hop, it is a non-electronic ancestral tradition that seeded many families
   (Jungle, UKG, Dubstep, Trip Hop, Hip Hop, Reggaetón, Bleep Techno…). It physically sits directly
   below the UK Garage & Bass cluster, feeding upward; Dub & Dancehall additionally echo into that family.
3. **Lineage axis, never a tempo axis.** Families group by evolutionary/scene lineage, not BPM.
   A "midtempo" family was explicitly rejected because it would cut across every bloodline and
   turn the fold into a tangle. (midtempo bass → US Bass; the beat scene → Downtempo & Beats.)
4. **Roots = the foundation, boldly filled with famous non-electronic ancestors** even without a
   direct electronic tie, judged by a "layperson-recognizable + spawned a distinct sound" bar
   (Bebop, Motown, Gangsta Rap yes; Delta Blues no — kept Blues as one taproot). Hip-Hop is
   organized by its primary axis: **region → signature sound** (East=Boom Bap, West=G-Funk/Gangsta
   Rap, South=Trap/Crunk).
5. **Galaxies = only the two truly-external traditions**, Classical & World, shown as large distant
   nebulae with brief rough intros. Everything else (incl. the Black-American roots) is part of the
   main galaxy because it belongs to the same modern popular/dance continuum.
6. **Naming decisions worth keeping:**
   - `Internet Microgenres` (was "Chiptune & Retrowave") — objectively grounded: Wikipedia calls
     chillwave/vaporwave/etc. "internet music-based microgenres." Holds genres with no shared
     *sound*, only a shared internet-aesthetic origin (Synthwave, Darksynth, Vaporwave,
     Future Funk, Hyperpop, Chillwave, Drift Phonk). (Acceptable alt label: "Aesthetics".)
     NB: **Chiptune is NOT a member** — it predates the internet (1980); its home is Experimental
     and it only *echoes* into Internet Microgenres as the retro-digital aesthetic ancestor.
   - `Electronica` = strictly the "-tronica" live-instrument × electronic fusion (Nu Jazz,
     Funktronica, Broken Beat, Folktronica, Livetronica). NOT a catch-all. (Berlin School was
     moved OUT to Ambient — it's pure-synth proto-ambient/space, not live fusion.)
   - `Synth-Pop & Wave` = the *era-authentic* 1978-2000s synth tradition (Synth-pop, New Wave,
     Darkwave, Electroclash). Kept distinct from Internet Microgenres by ERA/intent (real synth
     songs vs retro/internet-aesthetic revival). "Electronic Rock" was dropped as a family name.
   - "Hauntology" was rejected — it's a critical/academic concept, not a genre.
   - `Electro & Club` (was "Electro & Bass", renamed to stop colliding with UK/US Bass): the family's
     real DNA is the Roland 808 + Black-American regional scenes — the electro-funk/bass strand
     (Electro, Miami Bass, Phonk) braided with the club strand (Ghettotech, Footwork, Jersey/Baltimore
     Club), "one city, one sound". Ghettotech was moved in from House accordingly.
   - `UK Garage` + `UK Bass` were MERGED into `UK Garage & Bass` — our edges proved they are one
     lineage (2-Step→Dubstep, UKG→Future Garage/UK Funky/Wave): Simon Reynolds' "hardcore continuum."
     `US Bass` stays separate on purpose: it is the American EDM-festival mutation (brostep/trap EDM/
     future bass), a different culture; its standalone-ness IS the statement.
   - `Jazz` was split out of "Soul · Funk · Jazz" into its own root once its famous subgenres were added.

**Edge semantics (2026-07 audit):** an edge means *direct, constitutive, documented lineage* —
the kind that would appear in a Wikipedia "stylistic origins" infobox. Two things are NOT edges:
diffuse influence ("everything owes funk something") and transitive duplicates (if A→B→C carries
the story, don't also draw A→C: Jungle carries Reggae/Dub into DnB; Techstep carries Industrial
into Neurofunk). The 2026-07 prune removed 87 such edges (558→473), concentrated on the big
hubs (Hip Hop 40→34, Funk 25→19, Ambient 21→15, Jazz, Industrial, Trance, Electro, Dub, Disco,
Breaks) and the over-parented sinks (Wave 9→4, Future Garage 9→4, DnB 9→3, Psytrance 7→3,
Hardstyle 6→2 = Hard Trance + Hardcore Techno, exactly right). Keep this bar when adding edges.

**Panel niceties:** descriptions auto-highlight mentions of OTHER genres as tinted, clickable
cross-references (`linkifyDesc` in index.html; common-noun names like Wave/Breaks/Soul only link
when Capitalized, to avoid "a wave of" false hits). Song rows link to Spotify search of
"Artist Title"; the genre-level listen links use `node.sq || node.name`.

---

# 3. Dual membership (echoes) — for boundary-blurring genres

A genre lives in exactly ONE family (its `familyId`) — that determines position, color, edges.
But many genres genuinely straddle two families (Tech House = House×Techno, Miami Bass =
Electro×Hip-Hop). For those, `node.alsoIn` lists guest family ids. Each (node, guestFam) pair
becomes an **echo**: a faint, soft, spike-less "ghost" star placed inside the guest family's
cluster (`echoes[]`, with its own `pos`).

**Strict validity rule (LOAD-BEARING — user's definition):** only list a guest family if the genre
*genuinely counts as BOTH* — not merely "descended from" or "influenced by" it. There is a
primary (home) and a secondary (guest). Descendant-only relationships (Disco→Funk, French House→Funk,
EBM/Industrial/Synth-pop→Rock, Atmospheric DnB→Jazz) do NOT qualify and were removed. An echo's `pos.y`
must equal the node's true year-height (horizontal = which family, vertical = time).

Echoes:
- are dim by default; **light up + get an italic label when their guest family is focused/hovered**;
- are clickable when lit → select the *same* node (opens its normal panel, flies to its real home);
- do NOT create edges and do NOT affect lineage — purely a "this also appears here, in a different
  posture" device.

Roots also receive echoes of their electronic descendants (e.g., focusing Hip-Hop lights up Lo-fi
Hip-Hop, Glitch Hop, Trip Hop… as guests), so a root visibly spawns its electronic diaspora.

---

# 4. Layout logic (how `pos` is derived — reproduce this if adding nodes)

Positions were precomputed by a generator (not retained) using these formulas; replicate them so
new stars sit correctly. Constants: ring radius `R≈96`, arc `ARC1 = 2π·0.90` (≈324°, leaving a gap —
first and last families do NOT wrap-touch).

- **Ring families** (electronic + root, in `families` order): each family gets a contiguous arc
  wedge sized by its member count. Within a family, members are sorted by `year`. For the k-th
  node overall (cumulative index) of `total` ring nodes:
  `t = (cum+k+0.5)/total · ARC1` ; `r = 96 + (hash-0.5)·16` ; `pos = (r·cos t, yearY, r·sin t)`
- **Y = time:** `yearY = (clamp(year,1960,2016) − 1982) · 2.0` (+ small jitter). Old genres sink low.
- **Galaxies:** placed as two far clusters — `cls` at (angle 2.15, R 300, y +48), `wld` at
  (angle 5.05, R 300, y −30) — members scattered ±~30–55 around the center.
- **Echoes:** placed near the guest family's centroid (± ~34 x/z, ±20 y jitter).
- **Family order in `families[]` = adjacency in the ring.** Reordering families changes what sits
  next to what. (Current deliberate choice: `… Drum & Bass → Breakbeat → Electro & Club → UK Garage & Bass …`
  so Electro & Bass neighbors Breakbeat; Disco & Hi-NRG kept beside House.)

`hash` = deterministic FNV-ish hash of the id → [0,1). `index.html` also has a `hash()` for
per-star size jitter/breathing.

---

# 5. Interaction logic

**LITE mode** (`#b-lite`, localStorage `mg-lite`, default OFF = full quality): an escape hatch for
weak GPUs. `applyLite()` drops the two full-screen procedural shaders (galaxy backdrop + black hole),
the 9 ambience nebulae (`decorSprites`), retina pixelRatio (2→1, i.e. 4× fewer fragments), the star
breathing animation, the CSS `backdrop-filter` blurs and the vignette; label de-overlap throttles to
every 3rd frame. **Content is untouched** — every star, edge, echo, label and interaction still works;
only the spectacle is off. When lite skips `renderer.render(bgScene,…)` the `#app` CSS radial-gradient
shows through (the renderer is `alpha:true`). The two galaxy nebulae are deliberately NOT dropped —
they mark real content (Classical/World), not ambience.

**Three navigation levels, with a strict Esc hierarchy:**
1. **Overview** — free orbit (auto-rotates), full galaxy, family constellation labels shown.
2. **Family focus** — click a legend item OR a constellation label OR the panel's family chip →
   flies to that family's centroid, dims everything else to ~5%, lights the family's member stars
   with name labels + intra-family lineage lines, and lights that family's echo guests (italic labels).
3. **Star detail** — click a star → side panel (bilingual desc, lineage list of ←from/→into neighbors
   that are themselves clickable, signature songs, Spotify/YouTube search links), flies to the star,
   shows a bold name label + colored lineage lines (gold ←from, cyan →into).

`Esc` (or clicking empty space) steps UP exactly one level: star → family → overview. Entering a
star from within a family remembers the family, so exiting returns to it ("keep browsing where you were").

**Other interactions:**
- **Star picking is screen-space nearest, not raycast:** within ~30px of the cursor, pick the closest
  visible star (frontmost on ties). Forgiving where sprites overlap. Dimmed (<0.2 opacity) stars are unpickable.
- **Panel family chip** (top of detail panel, e.g. "● HOUSE ↗") is clickable = same as its legend item → enterFamily.
- **Legend** (bottom-left): 3 sections — electronic families, `ROOTS · BLOODLINE` (· root tag),
  `OTHER GALAXIES` (· galaxy tag). Hover = spotlight that family (+ its echoes); click = enter it.
- **Label de-clutter:** every frame, family labels are greedily de-overlapped — bigger/nearer
  (or focused/hovered) families win; colliding labels fade out. So in overview some small-family
  labels hide until you rotate or hover the legend. Working as intended.
- **Toggles (top-right):** `SHOW LINKS` (all edges as faint veins) · `TIMELINE` (decade rings + year
  labels) · language `中文/EN`.
- **Language:** default English. `中文` toggles UI + descriptions to Chinese (persisted in
  localStorage `mo-lang`). **Genre names, artist names and song titles ALWAYS stay in English**,
  in both languages. Chinese descriptions must be natural Chinese prose with NO embedded English
  except those proper nouns. This rule is load-bearing — honor it when editing any `desc.zh`.

---

# 6. Rendering stack (`index.html`)
- Three.js 0.160 (CDN importmap). Genre stars = additive sprites with a canvas diffraction-star
  texture (cross spikes). Echoes use a soft (spike-less) texture to read as ghosts.
- Background: an adapted React-Bits **Galaxy** shader (procedural drifting starfield + baked deep-space
  gradient) as a separate render pass; a tilted "milky-way" band; soft nebula sprites; a central
  **black hole** shader (adapted React-Bits BlackHole, cool-tinted, billboarded) in the ring's core.
- Colors are 100% data-driven from `families[].color` / `famColors`. Constellation labels, star name
  labels, decade-ring labels, tooltips are HTML divs projected each frame.

---

# 7. Editing / extending (since genres.json is canonical)

**Add a genre:** append a Node to `nodes[]` with all fields, a `pos` computed per §4 (or place it
near siblings by copying a neighbor's pos and nudging), and add its `edges` (`{from:ancestorId,to:newId}`).
Bump `meta.nodes`/`meta.edges`. Give it `desc.en`+`desc.zh` (see §5 rules) and 3-4 `songs`.
- To make it a dual-listed guest, set `alsoIn` AND add matching `echoes[]` entries (pos near guest centroid).
- If unsure of `verified`, set `false`.

**Move a family / reorder ring:** family adjacency = order in `families[]`. Reordering means every
ring node's `pos` should be recomputed (§4) or the map will look inconsistent. Prefer regenerating
positions wholesale rather than hand-editing.

**No agent/build files are retained.** The original dataset was assembled by research subagents +
a Python generator in an ephemeral scratchpad (now gone). If you need to rebuild at scale, the
generator's logic is fully captured in §2/§3/§4; otherwise edit `genres.json` directly.

---

# 8. Attribution & licensing (matters — this is meant to be shared publicly)
- All prose (EN + 中文) and song picks are **original**. Genre facts (years, origins) were
  cross-checked against English **Wikipedia** (CC BY-SA).
- Do **not** reuse musicmap.info's text, playlists, or exact node granularity — its content is
  "all rights reserved." musicmap is credited only as **visual/conceptual inspiration** (footer:
  "ORIGINAL TEXT · FACTS FROM WIKIPEDIA · INSPIRED BY musicmap.info © Kwinten Crauwels").

---

# 9. Conventions & gotchas
- `pos` is stored, not computed — the #1 thing that surprises editors.
- Everything visual is data-driven; adding a family = add to `families[]` (+ a color) and give its
  nodes that `familyId`; the legend/colors/echo logic all follow automatically.
- `verified:false` ≈ "no dedicated Wikipedia article" — an OBJECTIVE niche signal, but it is NOT a
  popularity measure (famous genres can lack a standalone article, and many documented genres are
  still niche). Don't conflate the two.
- The map is intentionally opinionated and curated. When in doubt, favor legibility and the
  philosophy in §2 over completeness.
