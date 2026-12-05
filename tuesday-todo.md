# A Tuesday: to-do list

_Made Nov 24, 2026. Check things off as you go._

## Before going live

- [ ] Add the theme song: `audio/ann_zine_w_saxophone.mp3` isn't in the folder or on the live site, so the music toggle does nothing right now
- [ ] Swap the favicon if the apple-core photo was a placeholder (`images/favicon/`)
- [ ] Turn the coordinate helper off: `setCoords(true)` → `setCoords(false)` near line 300 of `engine.js`
- [x] Point the Start button back at the first page: `renderPage('spread_02', false)` → `renderPage('spread_01', false)` near line 484 of `engine.js`
- [ ] Decide whether to re-enable the password page: set `PASSWORD_ENABLED` to `true` near line 113 of `index.html` (password is `tuesdaygame`)
- [ ] Link "here" in the menu's about text to the physical comic book (it points to the placeholder `404.html` for now; change the `href` in `index.html`)
- [ ] Fix the typos listed under each spread below (check each still fits its bubble after editing)
- [ ] Push to GitHub when ready to go live

## To test

- [ ] Click-to-skip: while text is typing, clicking anywhere on the spread finishes that bubble and starts the next one. Check it on a few spreads, including slanted bubbles (Spread 03) and after using Back mid-typing

## Decisions to make

- [ ] **Phones:** leave the zoomed-out desktop view, or add a viewport tag so phones see the "oops, too small" message
- [ ] **Image size:** convert spreads (~1 MB each) and the 3.6 MB menu receipt to WebP so pages load faster
- [ ] **Unused images:** delete or keep `Menu-scrap.png` (7.7 MB), `Menu-AboutBubble1/2`, `Menu-HowtoPlay` and the `*-optionbubbles.png` composites
- [ ] **Name:** the browser tab says "Choose Your Own Day" but the title screen says "a tuesday"
- [ ] **SFX toggle:** no sound effects exist yet, so add some or remove the button

## Page-by-page visual audit

For each page, look for things that need a nudge, anything that doesn't fit or gets cut off, and timing that feels off.

### Title screen
- [x] "a tuesday" title wiggle
- [x] start and resume bubbles: hover animation, label placement
- [x] password screen

### Menu
- [x] Removed the "control" header
- [x] Moved the menu content up about 10%
- [x] Set the about and special-thanks paragraphs to 130% line height
- [x] Close, music, sfx and restart icons and their hover animations
- [x] About text fits on the receipt
- [x] Special thanks, and the sax that appears on hover
- [x] Back, menu and dice buttons on the comic pages

### Spread 01  (`Spread_01-art.png`)
- [ ] Text bubble 1: "You wake up to your alarm, under…" fits, no clipping
- [ ] Text bubble 2: "It's a work day, but you work…" fits, no clipping
- [ ] "What do you do" art (`Spread_01-wdyd.png`)
- [ ] Choice "Get up and feed your cat" → Spread 02: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Sleep in a lil bit" → Spread 03: hotspot lines up with the bubble, hover looks right

### Spread 02  (`Spread_02-art.png`)
- [ ] Text bubble 1: "You pull together whatever energy you have…" fits, no clipping
- [ ] Text bubble 2: "You drag yourself to the kitchen and…" fits, no clipping
- [ ] "What do you do" art (`Spread_02-wdyd.png`)
- [ ] Overlay `Spread_02-bow1.png` (jitter-a)
- [ ] Overlay `Spread_02-bow2.png` (jitter-b)
- [ ] Overlay `Spread_02-caffeine.png` (jitter-c)
- [ ] Choice "Go to the cafe downstairs" → Spread 04: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Make coffee at home" → Spread 05: hotspot lines up with the bubble, hover looks right

### Spread 03  (`Spread_03-art.png`)
- [ ] Text bubble 1 (slanted): "You don't sleep very restfully, but you…" fits, no clipping
- [ ] Text bubble 2: "You shuffle to the bathroom and brush…" fits, no clipping
- [ ] "What do you do" art (`Spread_03-wdyd.png`)
- [ ] Overlay `Spread_03-bow1.png` (jitter-a)
- [ ] Overlay `Spread_03-bow2.png` (jitter-b)
- [ ] Choice "Feed your cat" → Spread 06: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Coffee first!!!" → Spread 07: hotspot lines up with the bubble, hover looks right

### Spread 04  (`Spread_04-art.png`)
- [ ] Text bubble 1: "You walk downstairs and go to the…" fits, no clipping
- [ ] "What do you do" art (`Spread_04-wdyd.png`)
- [ ] Choice "Get started on work" → Spread 08: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Go for a lil walk first" → Spread 09: hotspot lines up with the bubble, hover looks right

### Spread 05  (`Spread_05-art.png`)
- [ ] Text bubble 1: "You decide to be frugal and make…" fits, no clipping
- [ ] Overlay `Spread_05-textbubble.png` (bubble-art)
- [ ] Overlay `Spread_05-vibes.png` (vibes-pulse)
- [ ] Choice "Get to work, brother!" → Spread 10: hotspot lines up with the bubble, hover looks right

### Spread 06  (`Spread_06-art.png`)
- [ ] Text bubble 1: "You shuffle over to your cat's food…" fits, no clipping
- [ ] Text bubble 2: "You really need that caffeine now." fits, no clipping
- [ ] "What do you do" art (`Spread_06-wdyd.png`)
- [ ] Overlay `Spread_06-caffeine.png` (jitter-c)
- [ ] Choice "Treat yourself and go to the cafe downstairs" → Spread 04: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Save a few bucks and make coffee at home" → Spread 05: hotspot lines up with the bubble, hover looks right

### Spread 07  (`Spread_07-art.png`)
- [ ] Text bubble 1: "The need for caffeine takes precedent over…" fits, no clipping
- [ ] Overlay `Spread_07-eek.png` (jitter-eek)
- [ ] Choice "Get to work, my guy!" → Spread 11: hotspot lines up with the bubble, hover looks right
- [ ] Typo: "takes precedent over" → "takes precedence over"

### Spread 08  (`Spread_08-art.png`)
- [ ] Text bubble 1: "You settle into your desk and get…" fits, no clipping
- [ ] Text bubble 2: "After a while you start to feel…" fits, no clipping
- [ ] "What do you do" art (`Spread_08-wdyd.png`)
- [ ] Choice "Bop over to the art store" → Spread 12: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Go for a walk" → Spread 14: hotspot lines up with the bubble, hover looks right
- [ ] Typo: "work coming down the line" appears twice in the first bubble

### Spread 09  (`Spread_09-art.png`)
- [ ] Text bubble 1: "You walk 5 blocks up to the…" fits, no clipping
- [ ] Text bubble 2: "They're speaking a language you don't understand,…" fits, no clipping
- [ ] Choice "Go back home and get to work" → Spread 11: hotspot lines up with the bubble, hover looks right

### Spread 10  (`Spread_10-art.png`)
- [ ] Text bubble 1: "You settle into your desk and get…" fits, no clipping
- [ ] Text bubble 2: "After a while you start to feel…" fits, no clipping
- [ ] "What do you do" art (`Spread_10-wdyd.png`)
- [ ] Choice "Stop at the art store" → Spread 12: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Go get a lil coffee pick-me-up" → Spread 13: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Go for a quick walk" → Spread 14: hotspot lines up with the bubble, hover looks right

### Spread 11  (`Spread_11-art.png`)
- [ ] Text bubble 1: "You settle into your desk and get…" fits, no clipping
- [ ] Text bubble 2: "During your lunch break, you feel like…" fits, no clipping
- [ ] "What do you do" art (`Spread_11-wdyd.png`)
- [ ] Choice "Bop over to the art store" → Spread 12: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Go for a lil walk" → Spread 14: hotspot lines up with the bubble, hover looks right
- [ ] Typo: "…eventful morning and feeling motivated" → "and are feeling motivated"

### Spread 12  (`Spread_12-art.png`)
- [ ] Text bubble 1: "There is an art store that just…" fits, no clipping
- [ ] Text bubble 2: "You've been working on a comic in…" fits, no clipping
- [ ] Overlay `Spread_12-sparkle1.png` (twinkle-a)
- [ ] Overlay `Spread_12-sparkle2.png` (twinkle-b)
- [ ] Overlay `Spread_12-sparkle3.png` (twinkle-c)
- [ ] Choice "Get back to work" → Spread 15: hotspot lines up with the bubble, hover looks right
- [ ] Note: Choice hotspot was re-nudged locally; confirm it still lines up
- [ ] Typo: "directs you to best-sellers section" → "to the best-sellers section"

### Spread 13  (`Spread_13-art.png`)
- [ ] Text bubble 1: "You head to the cafe across the…" fits, no clipping
- [ ] Choice "Get back to work" → Spread 16: hotspot lines up with the bubble, hover looks right

### Spread 14  (`Spread_14-art.png`)
- [ ] Text bubble 1: "You walk 5 blocks up to the…" fits, no clipping
- [ ] Text bubble 2: "You watch as a white chihuahua shrieks…" fits, no clipping
- [ ] Choice "Get back to work" → Spread 17: hotspot lines up with the bubble, hover looks right
- [ ] Typo: "a fair amount of dog walkers" → "a fair number of" (optional)

### Spread 15  (`Spread_15-art.png`)
- [ ] Text bubble 1: "You feel light when you get home…" fits, no clipping
- [ ] "What do you do" art (`Spread_15-wdyd.png`)
- [ ] Choice "Start working on your comic!!" → Spread 18: hotspot lines up with the bubble, hover looks right
- [ ] Choice "You're burned out from rushing thru work, you just need a min to zone out" → Spread 19: hotspot lines up with the bubble, hover looks right
- [ ] Note: Choice 1 hotspot was re-nudged locally; confirm it still lines up

### Spread 16  (`Spread_16-art.png`)
- [ ] Text bubble 1: "After the chaos of the coffee shop,…" fits, no clipping
- [ ] "What do you do" art (`Spread_16-wdyd.png`)
- [ ] Choice "Play some video games" → Spread 20: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Go to the comic book shop" → Spread 21: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Text a friend to hang out" → Spread 22: hotspot lines up with the bubble, hover looks right

### Spread 17  (`Spread_17-art.png`)
- [ ] Text bubble 1: "You get back to work. The afternoon…" fits, no clipping
- [ ] "What do you do" art (`Spread_17-wdyd.png`)
- [ ] Choice "Play some video games" → Spread 20: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Text a friend to hang out" → Spread 22: hotspot lines up with the bubble, hover looks right

### Spread 18  (`Spread_18-art.png`)
- [ ] Text bubble 1: "You gather your supplies and move to…" fits, no clipping
- [ ] Text bubble 2: "As you start to hit a wall,…" fits, no clipping
- [ ] Overlay `Spread_18-z1.png` (z-seq-1)
- [ ] Overlay `Spread_18-z2.png` (z-seq-2)
- [ ] Overlay `Spread_18-z3.png` (z-seq-3)
- [ ] Overlay `Spread_18-z4.png` (z-seq-4)
- [ ] Overlay `Spread_18-z5.png` (z-seq-5)
- [ ] Choice "Call it a day" → Spread 25: hotspot lines up with the bubble, hover looks right
- [ ] Typo: "This comic been" → "This comic has been"

### Spread 19  (`Spread_19-art.png`)
- [ ] Text bubble 1: "You heat up some leftovers, find your…" fits, no clipping
- [ ] Text bubble 2: "Your brain drifts off and you fully…" fits, no clipping
- [ ] Text bubble 3: "Your cat finds a space right next…" fits, no clipping
- [ ] Overlay `Spread_19-20-23-beep.png` (beep)
- [ ] Overlay `Spread_19-20-23-z1.png` (z-seq-1)
- [ ] Overlay `Spread_19-20-23-z2.png` (z-seq-2)
- [ ] Overlay `Spread_19-20-23-z3.png` (z-seq-3)
- [ ] Overlay `Spread_19-20-23-z4.png` (z-seq-4)
- [ ] Overlay `Spread_19-20-23-z5.png` (z-seq-5)
- [ ] Choice "Call it a day" → Spread 25: hotspot lines up with the bubble, hover looks right

### Spread 20  (`Spread_20-art.png`)
- [ ] Text bubble 1: "You ponder what game you're in the…" fits, no clipping
- [ ] Text bubble 2: "You jump in right where you left…" fits, no clipping
- [ ] Text bubble 3: "Your cat curls up next to you…" fits, no clipping
- [ ] Overlay `Spread_19-20-23-beep.png` (beep)
- [ ] Overlay `Spread_19-20-23-z1.png` (z-seq-1)
- [ ] Overlay `Spread_19-20-23-z2.png` (z-seq-2)
- [ ] Overlay `Spread_19-20-23-z3.png` (z-seq-3)
- [ ] Overlay `Spread_19-20-23-z4.png` (z-seq-4)
- [ ] Overlay `Spread_19-20-23-z5.png` (z-seq-5)
- [ ] Choice "Call it a day" → Spread 25: hotspot lines up with the bubble, hover looks right

### Spread 21  (`Spread_21-art.png`)
- [ ] Text bubble 1: "You make the 6 block walk over…" fits, no clipping
- [ ] "What do you do" art (`Spread_21-wdyd.png`)
- [ ] Choice "Work on your comic" → Spread 18: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Read the new issue" → Spread 23: hotspot lines up with the bubble, hover looks right
- [ ] Note: "Read the new issue" bubble art was added locally but never went live; check it sits right
- [ ] Typo: "mozy" → "mosey"
- [ ] Typo: "6 block walk" → "6-block walk"

### Spread 22  (`Spread_22-art.png`)
- [ ] Text bubble 1: "You text your friend who lives in…" fits, no clipping
- [ ] Text bubble 2: "You spend the walk chatting and venting…" fits, no clipping
- [ ] "What do you do" art (`Spread_22-wdyd.png`)
- [ ] Choice "Head home for the night" → Spread 19: hotspot lines up with the bubble, hover looks right
- [ ] Choice "Get slaughtered in some Mario Kart" → Spread 24: hotspot lines up with the bubble, hover looks right
- [ ] Typo: "some Kart does sounds fun" → "does sound fun"

### Spread 23  (`Spread_23-art.png`)
- [ ] Text bubble 1: "You flip through the previous issue as…" fits, no clipping
- [ ] Text bubble 2: "You take the new issue and your…" fits, no clipping
- [ ] Text bubble 3: "Your cat finds an open spot next…" fits, no clipping
- [ ] Overlay `Spread_19-20-23-beep.png` (beep)
- [ ] Overlay `Spread_19-20-23-z1.png` (z-seq-1)
- [ ] Overlay `Spread_19-20-23-z2.png` (z-seq-2)
- [ ] Overlay `Spread_19-20-23-z3.png` (z-seq-3)
- [ ] Overlay `Spread_19-20-23-z4.png` (z-seq-4)
- [ ] Overlay `Spread_19-20-23-z5.png` (z-seq-5)
- [ ] Choice "Call it a day" → Spread 25: hotspot lines up with the bubble, hover looks right

### Spread 24  (`Spread_24-art.png`)
- [ ] Text bubble 1: "You head up to your friend's apartment.…" fits, no clipping
- [ ] Text bubble 2: "You end on a high, placing in…" fits, no clipping
- [ ] Choice "Call it a day" → Spread 25: hotspot lines up with the bubble, hover looks right
- [ ] Typo: "placing in 4th place" → "placing 4th"

### Spread 25  (`Spread_25-art.png`)
- [ ] Text bubble 1: "You change into comfy clothes and brush…" fits, no clipping
- [ ] Choice "G'night" → splash: hotspot lines up with the bubble, hover looks right
- [ ] Note: "G'night" returns to the title screen; check the hand-off
