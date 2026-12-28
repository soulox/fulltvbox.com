# Content Backlog — Guide Topics

A prioritized queue of **guide** topics the site should cover but doesn't yet. The
[weekly content agent](weekly-content-agent.md) reads this file and, when nothing fresh
and hot is trending, drafts the highest-priority uncovered item here instead of skipping
the week. The agent also grooms this file each run (see the brief). Humans can add,
reorder, or prune at any time.

## Rules

- **Guides only.** Device *reviews* require hands-on testing and stay human-authored, so
  review ideas do not belong here.
- **One item per line**, in this format:

  ```
  - [P1] <topic / angle> — category: <guide-category-id> — intent: <search query / why> — <optional note>
  ```

- **Category** must be one of the seven guide categories used in frontmatter:
  `buying-guides`, `comparisons`, `cord-cutting`, `troubleshooting`, `ai-llm`,
  `basics-setup`, `whats-new`.
- **Priority tiers:** `P1` = high intent / high opportunity · `P2` = solid evergreen ·
  `P3` = nice-to-have. The agent picks the highest-priority item; ties break top-first.
- **Keep it uncovered.** Before adding or drafting an item, confirm it isn't already in
  `src/content/guides/` (or `reviews/` / `tutorials/`) at the same angle, **or in an open
  PR**. An item that an open PR removes from this file is already claimed, even though it
  still appears here on `master` (see Step 2 of the brief).

## Backlog

- [P1] No sound on your streaming device: HDMI & Atmos audio fixes — category: troubleshooting — intent: "streaming device no sound fix" — evergreen troubleshooting

- [P2] Roku vs Google TV: which platform is right for you — category: comparisons — intent: "roku vs google tv" — link Roku + Chromecast/Google TV reviews
- [P2] Fire TV Stick 4K vs 4K Max: is the upgrade worth it — category: comparisons — intent: "fire tv 4k vs 4k max" — both reviewed
- [P2] Best streaming device for Kodi 2026 — category: buying-guides — intent: "best device for kodi" — link Shield/Onn/Xiaomi reviews
- [P2] Streaming device vs smart TV: do you still need a box — category: basics-setup — intent: "streaming stick vs smart tv" — evergreen explainer
- [P2] How to watch live sports without cable in 2026 — category: cord-cutting — intent: "watch sports without cable" — ties into services data
- [P2] Streaming device keeps restarting or shows a black screen: fixes — category: troubleshooting — intent: "streaming device black screen fix" — evergreen
- [P2] Best streaming device with Ethernet for rock-solid 4K — category: buying-guides — intent: "streaming device with ethernet" — link Cube/Ultra/Google TV Streamer/Onn reviews

- [P3] How to set up a VPN on a Fire TV or Google TV device — category: basics-setup — intent: "vpn on fire tv" — how-to; no product fabrication
- [P3] What is ATSC 3.0 (NextGen TV) and do you need it — category: basics-setup — intent: "what is atsc 3.0" — explainer
- [P3] Best mini PC for local AI in 2026 — category: ai-llm — intent: "best mini pc for local llm" — distinct from the Raspberry Pi LLM tutorial
- [P3] Cheapest way to stream everything in 2026 — category: cord-cutting — intent: "cheapest way to stream" — ties into cost-calculator / services

- [P2] Is the Disney+/Hulu/ESPN bundle still worth it after the September 2026 price hikes — category: cord-cutting — intent: "disney plus hulu espn bundle worth it" — ESPN (Sep 17) and Disney+/Hulu (Sep 23) both just raised prices; re-run the bundle-vs-separate math from streaming-bundles-worth-it-2026.md now that all three are pricier
- [P3] Streaming price-hike alerts: how to actually cancel and rebundle without losing your watchlist/profile data — category: basics-setup — intent: "cancel streaming service keep watchlist" — surfaced while researching 2026 streamflation coverage; practical follow-through piece for readers reacting to a hike

- [P2] Best phone-carrier streaming perks in 2026: Verizon vs T-Mobile vs AT&T — category: cord-cutting — intent: "verizon streaming perks" / "t-mobile netflix included" — real savings but plan-dependent; explain the fine print so readers don't overpay on the phone plan to get a "free" app

- [P3] Plex's new Fire TV interface: what changed and how to switch back — category: troubleshooting — intent: "plex new interface fire tv how to go back" — surfaced 2026-09-14: Plex's redesigned Fire TV/TV navigation buried menus and drew backlash; Plex is rolling a left-nav preview back in — site has a Plex Pi server tutorial but nothing on the client-side redesign

- [P2] Peacock's tier structure explained: Select vs Premium vs Premium Plus — category: cord-cutting — intent: "peacock select vs premium" — Peacock added a cheaper "Select" tier in 2025 alongside Premium/Premium Plus and has raised prices repeatedly; no existing guide breaks down which tier fits which viewer; verify current prices/tier names at write-time, they shift often
- [P2] Roku TV HDMI bug causing black bars / wrong aspect ratio after the new home-screen update — category: troubleshooting — intent: "roku tv hdmi wrong aspect ratio fix" / "roku tv black bars after update" — widespread reports across TCL/Hisense/Insignia Roku TVs starting late July 2026; verify Roku's fix/patch status at write-time before publishing
- [P3] Xbox's ad-supported cloud gaming tier: what it is and how it compares to Luna in Prime Video and GeForce Now — category: whats-new — intent: "xbox cloud gaming free ads" — Microsoft reported testing this alongside Amazon's Luna-in-Prime-Video move (July 2026); still in testing as of this writing, revisit once it's confirmed or launched broadly
- [P2] Netflix ad-supported tier vs ad-free: is it still worth it in 2026 — category: cord-cutting — intent: "netflix ad tier worth it" — Netflix's March 2026 hike widened the gap (Standard $19.99, Premium $26.99) while the ad tier rose only $1 to $8.99; ties into cost-calculator
- [P3] Is Peacock still worth it after its 2026 price hikes — category: buying-guides — intent: "is peacock worth it 2026" — Peacock's August 2026 hike (Premium $10.99, Premium Plus $19.99) was its fourth increase in four years; no existing guide evaluates it post-hike
- [P3] Is HBO Max still worth paying for in 2026 — category: cord-cutting — intent: "is hbo max worth it 2026" — HBO Max Standard has risen ~23% since 2021 to $18.49/mo across three hikes; not covered by any existing guide
- [P2] New Fire TV Stick and Roku devices reportedly coming for holiday 2026 — category: whats-new — intent: "new fire tv stick 2026" / "new roku device 2026" — both Roku and Amazon filed new remote controls with the FCC in August 2026, hinting at holiday-season hardware; wait for an official announcement before writing, no speculating on specs or price
- [P3] Amazon's Fire OS 16 (Android 16) update: what's changing on Fire TV — category: whats-new — intent: "fire os 16 update fire tv" — Amazon has begun notifying app developers of a new Fire OS 16 platform ahead of a new TV generation; write once the update reaches real devices with confirmed details
- [P2] Is Apple TV+ still worth it after the 2026 price hike — category: cord-cutting — intent: "is apple tv+ worth it 2026" / "apple tv+ price increase" — Apple raised Apple TV+ from $12.99 to $14.99/mo (and Apple One accordingly) on Aug 28, 2026; the streaming-device-price-hikes-2026 guide covers the hike briefly but a dedicated value breakdown is a distinct angle
- [P2] Roku Ultra vs Fire TV Cube 2026: which flagship streaming box is still worth the higher price — category: comparisons — intent: "roku ultra vs fire tv cube 2026" — both jumped 40%+ in the 2026 memory-chip-driven price hikes; distinct from the general android-tv-vs-fire-tv-vs-roku platform guide, both devices already reviewed on-site
- [P3] Onn 4K Pro sold out and scalped: how to actually buy one at retail price — category: buying-guides — intent: "onn 4k pro sold out" / "onn 4k pro scalpers" — Walmart's ~$60 Onn 4K Pro has been selling out with resellers flipping it near double retail; distinct from the price-hikes guide's brief mention
- [P2] Are annual streaming plans worth it in 2026 — category: cord-cutting — intent: "streaming annual plan vs monthly" — surfaced while tracking the 2026 price hikes; annual plans often escape increases (Apple TV+ held $99.99 through its 2025 hike) but lock in 12 months — needs honest break-even math
- [P3] Streaming stick won't fit behind your TV: HDMI extenders and clearance fixes — category: troubleshooting — intent: "streaming stick won't fit hdmi" — Roku is currently giving Streaming Stick owners a free HDMI extender via my.roku.com/hdmi; verify the program is still live at write-time
- [P2] HDR10+ Advanced arrives on Prime Video — category: whats-new — intent: "HDR10+ Advanced" / "what is HDR10+ Advanced" — launched August 2026 on Prime Video for select Samsung 2026 TVs with per-region dynamic tone mapping; the existing HDR explainer (4k-hdr-explained.md) only covers HDR10/HDR10+/Dolby Vision, not the new Advanced spec
- [P3] AI-generated TV channels are showing up on streaming platforms — category: whats-new — intent: "AI generated TV channel" — Roku added an all-AI-content channel (Fairground AI) to The Roku Channel in August 2026; a novel-but-real trend worth explaining, not yet covered anywhere on-site
- [P1] NFL Sunday Ticket 2026: price, how to get it, and cheaper alternatives — category: cord-cutting — intent: "nfl sunday ticket price 2026" — seasonal, ties into the live-sports device guide; verify the current Sunday Ticket / Primetime Channels price at write-time (was ~$378 for returning subscribers in 2025)
- [P2] Fox Sports app is shutting down on Roku, Fire TV, Google TV & Apple TV: what to do instead — category: whats-new — intent: "fox sports app shutting down" — Fox is consolidating its standalone app into FOX One; not covered by any existing guide
- [P3] Best streaming device for MLB.TV and NBA League Pass — category: buying-guides — intent: "best device for mlb tv nba league pass" — distinct sports angle from the NFL-focused live-sports device guide
- [P2] Plex vs Jellyfin on unRAID/Synology NAS vs Raspberry Pi: picking your self-hosting hardware — category: buying-guides — intent: "best hardware for jellyfin plex server" — natural follow-up to the Plex-vs-Jellyfin software guide; covers device/NAS choice rather than the Plex-vs-Jellyfin software decision itself
- [P3] TCL's own Google TV push on its smart TVs: do you still need a separate streaming box — category: whats-new — intent: "tcl google tv vs roku tv" — surfaced while researching platform news; no existing guide compares a built-in smart-TV OS against an add-on streaming stick from this angle
- [P2] DISH and Sling TV emerge from bankruptcy after cutting $4.35B in debt: what it means for Sling subscribers — category: whats-new — intent: "sling tv bankruptcy 2026" / "is sling tv shutting down" — surfaced 2026-10-05 via Cord Cutters News; reassures worried Sling subscribers and ties into live-TV cord-cutting coverage; verify current status at write-time
- [P3] Fubo adds ESPN 4K and ESPN2 4K channels: what it means for cord-cutters watching sports — category: cord-cutting — intent: "fubo espn 4k channel" — surfaced 2026-10-05; ties into the live-sports device guide and Fubo's sports-first positioning
- [P3] Roku's new Instant Resume requirement for Streaming Store apps (Oct 2026): what changed for viewers — category: whats-new — intent: "roku instant resume requirement" — started Oct 1, 2026 for high-traffic apps; a small but real platform change worth a short explainer

- [P3] NVIDIA Shield TV Pro refresh rumors: new Tegra chip, Dolby Vision, and a possible price change — category: whats-new — intent: "new nvidia shield tv pro 2026" — an Amazon listing leaked (then pulled) a next-gen Shield TV Pro around mid-October 2026 rumored to carry a new Tegra X1+ chip and Dolby Vision support, and the tube-shaped Shield TV has reportedly been discontinued; frame strictly as rumored/unconfirmed, no fabricated specs, until NVIDIA confirms
- [P3] Walmart quietly discontinued the entry-level Onn HD Streaming Stick — what to buy instead — category: buying-guides — intent: "onn hd streaming stick discontinued" — Walmart pulled its cheapest Onn HD stick from its site around mid-October 2026; ties into the under-$50 buying guide and the existing Onn 4K Pro review; confirm it's an actual discontinuation (not just a stock-out) at write-time

- [P3] Disney is shutting down 100+ cable channels: what it means for cord-cutters — category: whats-new — intent: "disney shutting down cable channels" — reported around Oct 21, 2026 as part of Disney's streaming-first pivot; explain what's actually happening to the channels/content and why it doesn't affect existing streaming subscriptions — verify scope and timeline at write-time

- [P3] Google TV's Gemini "Photo Remix" AI image/video creation feature: what it actually does — category: ai-llm — intent: "google tv gemini photo remix" / "ai image creation google tv" — surfaced via an October 2026 Google TV feature roundup; US-only and experimental so far, and the existing ai-on-tv-box-2026.md guide only dismisses "photo remixes" in one line as novelty — worth a dedicated, skeptical look once it's rolled out more broadly; verify availability/scope at write-time
- [P3] Comcast's cable-TV subscriber losses in 2026: what it means for cord-cutters — category: cord-cutting — intent: "comcast losing cable tv subscribers 2026" — Cord Cutters News reported around Oct 22, 2026 that Comcast has lost over half its TV customers; ties into the site's cord-cutting narrative, distinct from any device or price-hike guide; verify the actual figures/timeframe at write-time
- [P3] Report: the White House blocked Netflix's bid to buy Warner Bros. Discovery — what it means for HBO Max — category: whats-new — intent: "netflix warner bros discovery deal blocked" — surfaced around Oct 23, 2026; explain what staying independent means for HBO Max/WBD's streaming assets without speculating on a future deal — this is a developing regulatory story, so verify current status (deal could still change) before publishing; note: Skydance went on to complete an acquisition of Warner Bros. Discovery in October 2026 (see the Discovery+ price-hike guide), so this item likely needs reframing around that outcome rather than the blocked Netflix bid

- [P1] Update every-streaming-price-hike-2026-tracked.md and streaming-price-increases-2026.md: verify and add Netflix's reported second US price increase of 2026 — category: cord-cutting — intent: "netflix price increase 2026" — a November 2026 report claims Netflix is raising US prices again (ad tier toward $8.99, Standard toward $19.99), but no confirmed effective date was found this run; verify against Netflix's official pricing before adding to the trackers
- [P3] ESPN's cable-TV reach fell double digits in 2026 (down to ~54M households): what it means for cord-cutters — category: cord-cutting — intent: "espn losing cable subscribers 2026" — reported in SEC filings and covered by TheDesk.net in early November 2026 (down ~11.5% year over year); ties into the live-sports and cord-cutting narrative, distinct from the price-hike and NFL/NBA/NHL streaming guides; verify current figures at write-time

- [P2] Walmart raised Onn streaming device prices by $10: what changed and is it still worth buying — category: whats-new — intent: "onn streaming device price increase" / "walmart onn price increase 2026" — surfaced 2026-11-09 via Android Authority; distinct angle from the existing Onn 4K Pro scalping/sold-out item below
- [P2] How to tell if a cheap "generic" Android TV box is safe to buy before you buy it — category: buying-guides — intent: "is this android tv box safe" / "android tv box malware brands to avoid" — natural follow-up to the Nov 2026 Videostrong/BadBox malware guide; focus on pre-purchase red flags (marketplace-only listings, no Play Protect certification, "unlocked"/free-live-TV marketing) rather than post-purchase detection
- [P3] Disney+ is reportedly planning a free, ad-supported tier with live FAST channels — category: whats-new — intent: "disney plus free tier" — surfaced via a leaked internal deck reported mid-November 2026; still unconfirmed/rumored as of this writing, verify an official Disney announcement before writing

- [P1] Update fox-buying-roku-what-it-means-2026: Fox completed its $22B acquisition of Roku on Nov 6, 2026 — months ahead of the original H1 2027 target the guide cites — Roku shares stopped trading on Nasdaq, Roku now sits inside a new "Fox Digital Platforms" division alongside Tubi, and founder Anthony Wood joined the Fox board; the existing guide's core premise ("nothing changes today, deal not expected to close until H1 2027") is now out of date — category: whats-new — intent: "fox roku deal closed" / "fox owns roku now" — verify final terms and any device-level changes at write-time
- [P3] Xfinity's StreamSaver bundle (Peacock Premium + Netflix Standard with Ads + Apple TV+) is reportedly getting a price increase — category: cord-cutting — intent: "xfinity streamsaver price increase" — surfaced during November 2026 streaming-price research; distinct from streaming-bundles-worth-it-2026.md, which doesn't cover carrier/ISP-bundled streaming packages; verify the increase amount and effective date at write-time before publishing

- [P3] Plex adds public reviews and user profiles: what changed and how to turn it off — category: whats-new — intent: "plex public reviews feature" / "plex profiles update" — surfaced via a November 2026 Engadget report; ties into the site's Plex/Jellyfin self-hosting coverage, but no existing guide covers this specific feature; verify rollout scope at write-time
- [P3] Google TV Streamer 2nd-gen leak: built-in microphones and presence sensors — category: whats-new — intent: "google tv streamer 2nd gen" / "new google tv streamer leak" — reported via leaks in October–November 2026 roundups with no official Google confirmation or launch date; frame strictly as rumored/unconfirmed until Google announces it

- [P1] Update every-streaming-price-hike-2026-tracked and how-to-watch-nfl-2026-without-cable: both still cite YouTube TV's old $82.99 base price — YouTube TV raised its base plan to $89.99/month on December 3, 2026 (reported by TechCrunch, Deadline) — category: cord-cutting — intent: "youtube tv price increase" / "every streaming price hike 2026" — a dedicated worth-it guide for this hike was written this week (is-youtube-tv-worth-it-2026-price-hike.md); these two older guides still need their price tables/mentions refreshed
- [P2] Hulu + Live TV and DIRECTV Stream pricing explainer — category: cord-cutting — intent: "hulu live tv price" / "directv stream price" — surfaced while writing the Dec 2026 YouTube TV price-hike guide; the site has no services/ entry for either, so a live-TV-alternatives roundup can't yet cite their current prices — add service data files first, then consider a comparison guide
- [P3] YouTube TV NFL Sunday Ticket pricing for the 2026 season, post base-plan hike — category: cord-cutting — intent: "nfl sunday ticket youtube tv price 2026" — surfaced while researching the December 2026 YouTube TV base-plan increase; Sunday Ticket pricing wasn't confirmed either way as part of that hike, worth a dedicated check once the 2027 season pricing is announced

- [P3] Follow-up: confirm whether YouTube TV's Multiview "ending after January 2027" warning is a real cutoff or a mislabeled bug — category: whats-new — intent: "youtube tv multiview warning confirmed" / "youtube tv multiview still working" — surfaced while researching this week's guide (youtube-tv-multiview-ending-some-devices-2027.md); write only once Google issues an official statement or the warning actually turns into a functional loss on a confirmed device list
- [P2] YouTube TV 4K Plus subscribers report NBA TV locked behind an "Add 4K Plus" prompt despite already paying for the add-on — category: troubleshooting — intent: "youtube tv nba tv 4k locked" / "youtube tv 4k plus not working" — surfaced via a Dec 11, 2026 Android Authority report describing a lock icon on NBA TV listings that doesn't match the regional-blackout icon; verify whether it's a billing-sync bug and whether YouTube TV has fixed it at write-time
- [P3] Google TV's new dedicated remote "Live" button and a Home Panel rollout to Chromecast/Google TV devices, surfacing ~150 free channels — category: whats-new — intent: "google tv live button remote" / "google tv free live channels" — surfaced during December 2026 research; confirm which remotes/devices actually get the button and the current free-channel count at write-time
