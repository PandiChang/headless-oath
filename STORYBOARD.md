# STÖRTEBEKER — The Headless Oath · Written Storyboard (Work in Progress)

**Format:** Series trailer, ~75 seconds, 16:9, English dialogue
**Track:** TV Series with RTL — FLUX: In Production
**Logline:** Hamburg sentenced him to death. Death was only the beginning.

> Status at Checkpoint 2: this is the written storyboard — shot list, dialogue
> and full FLUX prompt drafts are complete (below). No frames have been
> generated yet. Our BFL account balance is $0, no credit or redemption email
> ever arrived, and Checkpoint 1 is shown as "not received" on the Encode
> dashboard, so the $50 starting credits were never issued. Generation starts
> the day credits land; the visual references are listed as pending in
> LOOKBOOK.md for the same reason.

## Structure (reverse-chronology hook)

Timings are cumulative from the shot list below.

1. **Cold open (0–18s, S1–S3)** — the execution scaffold at dawn; the axe
   falls, black frame, he rises and walks. The legend's most famous moment
   first.
2. **Flashback (18–51s, S4–S9)** — how he became a legend: the raids, the
   equal shares, the people's support, the Hanseatic warrant.
3. **Escalation (51–65s, S10–S11)** — the fleet hunts him; night battle in
   the harbour; capture.
4. **Payoff (65–75s, S12)** — back at the scaffold: he walks past his
   eleventh brother and falls. Title card: STÖRTEBEKER — Coming soon to RTL.

## Shot list (11 camera shots + 1 standalone title card)

| # | Visual | Length | Dialogue / notes |
|---|--------|--------|------------------|
| S1 | Wide shot, execution scaffold in a Hamburg harbour square at dawn c. 1400; hooded executioner, axe raised; eleven kneeling pirate prisoners in a row, the red-coated captain at the front; silent crowd; cold blue-grey light, fog | 6s | Establishing the stakes |
| S2 | Close: the axe swings down — hard cut to black (sound only) — then a headless silhouette in a deep-red coat slowly rises against blinding dawn backlight | 5s | No gore; silhouette only |
| S3 | Slow tracking shot: the headless captain walks steadily past his eleven kneeling brothers; they look up in awe and grief | 7s | VO: "They took his head. They could not make him break his word." |
| S4 | Title card: 1400 · THE NORTH SEA | 3s | Standalone card, made in edit, not generated |
| S5 | Aerial: a medieval cog, black hull and deep-red sails, cutting through rough North Sea waves; the captain at the bow, wind tearing his coat; the red sail fills the upper half of the frame | 7s | Golden storm light |
| S6 | Boarding action: from the black-hulled ship alongside, pirates swing on ropes onto a Hanseatic merchant cog; the captain leads, short arming sword raised; splintering wood, spray, no blood | 7s | The two ships must read as different vessels |
| S7 | On deck at sunset: he pours a chest of gold into equal piles before his seated crew; "equal shares" carved on the mast | 6s | Störtebeker: "What we take together, we share alike." |
| S8 | Harbour crowd: workers and women wave farewell to his departing ship, some holding out food for the crew; a small child on his father's shoulders; market stalls and brick warehouses | 5s | Warm morning light |
| S9 | Council chamber, profile medium shot: the Mayor in black velvet and gold chain slams the table; an aide unrolls a painted parchment warrant bearing the red-bearded portrait on the wall | 5s | Mayor: "Bring me Störtebeker — dead or alive." |
| S10 | Night battle: three Hanseatic fire ships close in on the harbour; the black-hulled ship with deep-red sails bursts through the line of flame from right to left | 8s | Sparks on black water |
| S11 | Capture: in morning fog he is led in ropes across a stone bridge, head high, staring into camera; in the crowd, Jon the cabin boy weeps | 6s | Störtebeker: "A Likedeeler keeps his promise." |
| S12 | Return to the scaffold: he sinks to his knees after passing the last brother; crowd frozen; far behind, a red sail rises in the harbour; dawn breaks gold → end title card (inside this shot, made in edit) | 10s | VO: "STÖRTEBEKER. Coming soon." |

## FLUX prompt drafts (v1, ready to run)

Character description strings are pasted verbatim into the relevant prompts;
the full strings are defined in LOOKBOOK.md. "HERO" below = the Klaus string.

- **S1:** "Cinematic wide shot, execution scaffold in a Hamburg harbour square at dawn around 1400, a hooded executioner with a raised axe, eleven kneeling pirate prisoners in a row, a tall captain in a deep-red coat kneeling at the front of the row, silent crowd, cold blue-grey morning light, drifting fog, historical drama, photorealistic"
- **S2:** "Close shot, an executioner's axe swings down, hard cut to black, then a headless silhouette of a tall man in a deep-red coat slowly rising against blinding dawn backlight, fog, no gore, mythic tone, photorealistic"
- **S3:** "Slow tracking shot, a headless man in a deep-red captain's coat walking steadily past a row of eleven kneeling men who look up in awe and grief, dawn fog, Hamburg harbour square 1400, solemn, photorealistic, no gore"
- **S5:** "Aerial cinematic shot, a medieval cog ship with black hull and deep-red sails cutting through rough North Sea waves, HERO standing at the bow, wind tearing his coat, golden storm light, photorealistic"
- **S6:** "Dynamic action shot, pirates swinging on ropes from a black-hulled ship boarding a Hanseatic merchant cog, HERO leading with a short arming sword raised, splintering wood, spray and chaos, no blood, golden-hour light, photorealistic"
- **S7:** "Warm medium shot on a ship deck at sunset, HERO pouring gold coins from a chest into equal piles before his seated crew, men cheering, 'equal shares' carved on the mast behind him, photorealistic"
- **S8:** "Harbour crowd shot, common folk of Hamburg around 1400 cheering and waving farewell to a departing pirate ship with black hull and red sails, a small child on his father's shoulders, market stalls and brick warehouses, warm morning light, photorealistic"
- **S9:** "Interior, Hanseatic council chamber, profile medium shot, a stern 50-year-old mayor in black velvet robe and heavy gold chain slamming the table, an aide unrolling a painted parchment warrant with a red-bearded pirate's portrait on the wall, candlelight, tension, photorealistic"
- **S10:** "Night battle wide shot, three Hanseatic fire ships closing in on Hamburg harbour, a black-hulled ship with deep-red sails bursting through a wall of flame, sparks on black water, photorealistic"
- **S11:** "Slow push-in, HERO in ropes being led across a stone bridge in morning fog, head high, staring into camera, defiant; in the crowd a blond 16-year-old cabin boy in a grey tunic weeps, photorealistic"
- **S12:** "Final wide shot, the headless captain in the deep-red coat sinks to his knees after passing the last of his eleven men, crowd frozen in silence, far behind them a red sail rises in the harbour, dawn breaks gold, photorealistic, no gore"
- **S4** is a text card made in the edit, not generated.

## Production method

- One locked character reference image per named character (to be generated
  first with FLUX image models), reused as the reference for that character's
  shots (image-to-video), with that character's description string pasted
  verbatim into each of their prompts — see LOOKBOOK.md. Crowd and brothers
  use a shared group description instead of individual references.
- Every image and video will be generated with FLUX only. Other tools are
  used solely for audio, editing, compositing and subtitles, per the rules.
- Execution scenes are staged without gore (silhouette, a black frame,
  reaction shots), keeping the trailer suitable for a broad RTL audience.
