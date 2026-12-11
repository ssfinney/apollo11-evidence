# Apollo 11 Evidence — Week 4 post bank (days 22–28)

**DRAFT — awaiting Stephen's approval. Nothing here is scheduled or published.**

Seven days, Monday December 21 to Sunday December 27, 2026, for X (@apolloevidence), Instagram (@Apollo_evidence) and Bluesky (@apolloevidence.bsky.social), with Facebook Reel versions for the four video days. Daily info-only posts, no replies, per the project rules. Same slots as Weeks 2 and 3: X 9:30 AM, Instagram noon, Bluesky 7 PM Eastern.

**The arc.** Apollo 8 week. Apollo 8 launched 58 years ago on Dec 21, reached lunar orbit on Christmas Eve and came home on Dec 27, and two of its backup crew landed seven months later on Apollo 11. Those three dates bracket the week; in between run three approved spares and one new post, each something about Apollo 11 you can go and check yourself.

| Day | Topic | Instagram | Copy |
|---|---|---|---|
| Mon Dec 21 | Apollo 8 launches | Carousel (3 cards) | **New** |
| Tue Dec 22 | The mirror still answering lasers | **Reel** | Batch 1 post 3, one fix |
| Wed Dec 23 | Two finds in Australia | **Reel** | Batch 2 post 2 |
| Thu Dec 24 | Earthrise, Christmas Eve 1968 | **Reel** | **New** |
| Fri Dec 25 | Look up any Apollo 11 sample | **Reel** | **New** |
| Sat Dec 26 | 170 years of listening (UT Dallas) | Carousel (3 cards) | Batch 2 post 5 |
| Sun Dec 27 | Apollo 8 comes home; its backup crew | Carousel (2 cards) | **New** |

**New copy needs Stephen's OK.** Four days (Dec 21, 24, 25, 27) are new posts, not from an approved batch, so per AGENTS.md they need the owner's OK before they run. The other three are approved spares. Columbia (batch 2 post 7) stays a spare: it ran Dec 5.

**Sources.** Every fact was checked on Dec 11, 2026 (by Claude) against the page cited under its day. Some pages were read through the fetch tool's stored copies, dated between Oct 27 and Dec 10 (NSSDC's Apollo 8 page, the video library, the Lunar Sample Atlas, the UT Dallas article, the SVS pages); a quick look at the live pages before posting is worth it, the video library most of all. The Lunar Sample Atlas refuses automated fetches, so it is checked by hand, as `lychee.toml` notes. Two of the new posts use sources that are not on `index.html`, so the site's link check doesn't cover them: NASA's Apollo 8 pages (Dec 21, 24, 27) and NASA's Earthrise visualization (Dec 24). Apollo 8 isn't Apollo 11 evidence, so these stay in the social copy only and the site is unchanged. Stephen's standing wish applies: the sources are the best current NASA pages, not 1960s documents picked for their age.

## What's new this week (for Muse)

1. **Instagram is Reels-first.** Stephen asked for Week 4 to be Reels-first, so on four days the Reel is that day's noon Instagram post, in place of a static post. That keeps Week 4 inside Buffer's 10-per-channel cap. Issue #43's second-slot reels (2–3 a week alongside the statics) are separate and start in Week 3. The account is public with zero followers and zero views so far, and the engagement playbook found Reels give the most reach to non-followers. Four of seven Instagram slots are Reels. Each Reel below has a shot list built only from public domain NASA footage: three from NASA's Apollo 11 Video Library, which the site already cites, and one from NASA's Earthrise visualization. Where no cited footage fits (Dec 21, 26, 27), the slot is a carousel of original diagram cards, which are in `week-4-images/`.
2. **Who cuts the Reels.** As issue #43 splits the work: Claude writes the scripts, on-screen text, asset list and credits here; Muse renders the MP4s in its own workspace (they stay out of git) and checks the Buffer-to-Instagram path with the first file. Claude couldn't download the clips anyway (this session's network blocks history.nasa.gov and svs.gsfc.nasa.gov). Each Reel is one clip, trimmed, with on-screen text. See "How to cut the Reels" below.
3. **Links go in the first reply on X**, per the playbook (Buffer's data: link posts from small accounts get almost no reach on X). Each X post below is text only; the **X first reply** line under it holds the link. If Buffer can't post a first reply on X, put the link back in the post (it counts 23 characters plus a space). Five of the seven still fit; Dec 24 and Dec 25 would then need their hashtag dropped and a few words trimmed.
4. **Bluesky gets media.** On Reel days Bluesky gets the same video (Bluesky takes video up to 10 minutes and 300 MB). On carousel days it gets the first card. A Bluesky post can't carry a video or image and a link card at once, so the link goes in a first reply there too. Bluesky counts are for the text alone and all are under 300.
5. **Hashtags.** X and Bluesky posts now carry one or two hashtags each (they had none). Instagram keeps 3–5. The counts include the hashtags.
6. **Facebook.** Each Reel day has a Facebook Reel caption. How it gets posted is an open question for Muse, below.

## Open questions for Muse

**A. Facebook.** Stephen asked for Facebook Reels too. Buffer's free plan allows 3 channels and X, Instagram and Bluesky fill them. Claude found no project Facebook Page linked from the site and can't see Meta accounts, so: does one exist? Routes Claude sees, none tried and no settings changed:
- **Instagram's share-to-Facebook option.** Link the Instagram account to a Facebook Page in Meta's Accounts Center, then Reels can also go to Facebook. Free, no Buffer change. Unchecked: whether that sharing applies to Reels Buffer publishes through the API, or only to Reels posted in the app.
- **Meta Business Suite.** Schedule each Reel to Instagram and a Facebook Page together, free. Reel days would then be scheduled in Meta, not Buffer.
- **Buffer.** Add Facebook by upgrading the plan or dropping a channel.

Changing Buffer, adding channels, upgrading or creating a Page is Stephen's call; this PR changes none of it. Claude's starting view: Meta Business Suite for the four Reels (Instagram + Facebook in one step), Buffer for everything else, if a Page exists or Stephen makes one. Muse, which do you prefer, and what am I missing?

**B. Bluesky video through Buffer.** Buffer's own help page on Bluesky says Bluesky supports videos up to 300 MB and 10 minutes, and that posting video needs the Bluesky account's email verified with Bluesky. Bluesky raised its limit from 3 to 10 minutes in August 2026. The page doesn't spell out scheduling, so the first video post is the test. Is the account's email verified?

**C. Reel layout.** The footage is 4:3 TV or 16 mm, so a 9:16 Reel either crops hard into it or sits the clip in the middle with text above and below. Issue #41's full-bleed rule is for still images; Claude suggests clip in the middle, text panels top and bottom, rather than cropping the astronauts out. Agree?

**D. Instagram's originality rule.** (Who cuts the Reels is settled by issue #43: Muse renders.) Instagram doesn't recommend reposted content without material edits. NASA clips with our own cut, on-screen text and captions should count as edited, but this is untested.

## How to cut the Reels

- **Format:** 1080×1920 (9:16), 30 fps, H.264 MP4, under 30 seconds (issue #43's target), with the hook on screen in the first two seconds. Bluesky and Facebook take the same file.
- **Layout:** clip centered at full width (about 1080×810 for 4:3), dark top panel for the on-screen text, dark bottom panel for the source line, in the cards' style (dark background, cream serif headline, small "APOLLO 11 EVIDENCE" mark).
- **Audio:** the clip's own NASA audio only. No added music: it keeps rights simple and the original audio is the point.
- **Captions on screen:** each line stays up long enough to read at a glance; the timings below are a guide. Burn in subtitles where the clip has speech.
- **Credits:** the video library asks that digitizers be credited. Each clip's credit line is under its day; put it in the caption.
- **Cover:** the first on-screen line over a still from the clip.
- **Alt text** for Bluesky is under each day.

**How to read the counts.** X and Bluesky counts are for the post text alone, hashtags included. Links go in the first reply on both. Instagram and Facebook captions say "link in bio" or "link in comments".

## Monday, December 21, 2026 — Apollo 8 went first

*(**New.** Needs Stephen's OK.)*

**X** (249)

58 years ago today, Apollo 8 launched with Frank Borman, James Lovell and William Anders. Its job, in NASA's words: refine the systems and procedures for future lunar operations. In lunar orbit, the crew tracked landmarks and landing sites. #Apollo8

**X first reply:** Source: NASA, Apollo 8 mission details https://www.nasa.gov/history/apollo-8-mission-details/

**Bluesky** (282) — image: `week-4-images/dec-21-apollo8-1.jpg`

58 years ago today, Apollo 8 launched with Frank Borman, James Lovell and William Anders. Its job, in NASA's words: refine the systems and procedures relating to future lunar operations. In lunar orbit, the crew carried out landmark and landing site tracking. #Apollo8 #SpaceHistory

**Bluesky first reply:** the same source link.
**Bluesky alt text:** Card: "Apollo 8 went first. Launched December 21, 1968, 7:51 a.m. EST, Launch Pad 39A. Frank Borman, James Lovell, William Anders."

**Instagram — carousel** (`dec-21-apollo8-1.jpg`, `-2.jpg`, `-3.jpg`)

Before anyone landed, someone had to go and look. 🚀🌕

On December 21, 1968, at 7:51 a.m. EST, Apollo 8 lifted off from Launch Pad 39A with Frank Borman, James Lovell and William Anders aboard.

NASA's mission page says its objectives were to refine the systems and procedures relating to future lunar operations. During about 20 hours in lunar orbit, the crew carried out landmark and landing site tracking.

Seven months later, Apollo 11 landed. This week we'll mark Apollo 8's milestones, alongside Apollo 11 evidence you can check for yourself.

Source: NASA, "Apollo 8: Mission Details" (link in bio).

#Apollo8 #Apollo11 #SpaceHistory #OnThisDay

**Source:** https://www.nasa.gov/history/apollo-8-mission-details/
**Also:** https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo8info.html (lunar orbit date for card 2)
**Site section:** https://ssfinney.github.io/apollo11-evidence/
**Images:** three original cards, no logos or third-party images; details in `week-4-images/credits.md`.
**Sourcing note (checked Dec 11):** NASA's page gives the launch as "Dec. 21, 1968; 7:51 a.m. EST" from Launch Pad 39A; the crew as Borman (Commander), Lovell (Command Module Pilot) and Anders (Lunar Module Pilot); "10 revolutions"; "the 20-hour period in lunar orbit"; objectives "to refine the systems and procedures relating to future lunar operations"; and "landmark and landing site tracking". The X version says "for" instead of "relating to" to fit; keep it in NASA's sense. The page doesn't mention Apollo 11 or say the mission scouted Apollo 11's site, so don't say it did. It doesn't call Apollo 8 the first crewed Saturn V or the first crew to orbit the Moon; both are true history but not on this page, so they stay out. NSSDC gives "Lunar Orbit: 24 December 1968". "58 years ago" is 1968 to 2026.

## Tuesday, December 22, 2026 — The mirror still answering lasers

*(Batch 1, post 3. **Changed from batch 1:** the Instagram source line says "International Laser Ranging Service (ILRS)", not "NASA's International Laser Ranging Service", the fix flagged on PR #36 and made for Week 3's Sunday post; hashtags added on X and Bluesky.)*

**X** (211)

Apollo 11 left a mirror on the Moon. On August 1, 1969, Lick Observatory bounced a laser off it and measured the Earth-Moon distance to centimeter accuracy. Observatories are still ranging to it today. #Apollo11

**X first reply:** Source: IEEE milestone record https://ethw.org/Milestones:Apollo_11_Lunar_Laser_Ranging_Experiment_%28LURE%29%2C_1969

**Bluesky** (247) — video: this day's Reel

Apollo 11 left a mirror on the Moon. On August 1, 1969, eleven days after it was placed, Lick Observatory bounced a laser off it and measured the Earth-Moon distance to centimeter accuracy. Observatories still range to it today. #Apollo11 #Physics

**Bluesky first reply:** the same source link.
**Bluesky alt text:** NASA TV, July 20, 1969: Buzz Aldrin carries the experiments package out from behind the lunar module to set up the laser reflector. Text on screen explains the August 1, 1969 Lick Observatory measurement.

**Instagram — Reel** ("There's a mirror on the Moon")

*Clip:* NASA Apollo 11 Video Library, TV clip at 110:58:16 (`a11.v1105816.mov`, QuickTime, 50 s), described on the page as "Buzz emerges from behind the lunar module carrying the Early Apollo Scientific Experiments Package". Use the first 28–30 s.
*On-screen text, in order:*
1. (0–3 s) There's a mirror on the Moon.
2. (3–9 s) July 20, 1969: Buzz Aldrin carries out the experiments, including a laser reflector.
3. (9–14 s) 100 corner cubes in a 46 cm panel.
4. (14–21 s) Aug 1, 1969: Lick Observatory bounces a laser off it.
5. (21–26 s) Laser ranging still continues today.
6. (26–30 s) Sources: IEEE milestone record; ILRS. NASA TV, Apollo 11 Video Library.

*Caption:*

There's a mirror on the Moon, and it still works. 🔦🌕

Apollo 11's crew set out a laser reflector array: 100 fused silica corner cubes in a 46 cm aluminum panel. On August 1, 1969, Lick Observatory used it to make the first Earth-to-Moon distance measurement with centimeter accuracy.

Lunar laser ranging continues to this day, which makes it one of the only active science experiments still running from the Apollo era.

Video: NASA television, July 20, 1969, from NASA's Apollo 11 Video Library (public domain). Clip: Gerald Megason.
Sources: IEEE Engineering and Technology History Wiki milestone record; International Laser Ranging Service (ILRS) (links in bio).

#Apollo11 #Physics #Astronomy #SpaceHistory

**Facebook Reel caption:** There's a mirror on the Moon, and it still works. Apollo 11's crew set out a laser reflector array, and on August 1, 1969, Lick Observatory used it to measure the Earth-Moon distance to centimeter accuracy. Laser ranging continues today. Video: NASA TV, July 20, 1969 (public domain; clip: Gerald Megason). Sources in the comments. #Apollo11 #SpaceHistory

**Source:** https://ethw.org/Milestones:Apollo_11_Lunar_Laser_Ranging_Experiment_%28LURE%29%2C_1969
**Also:** https://ilrs.gsfc.nasa.gov/missions/satellite_missions/current_missions/ap11_reflector.html
**Footage:** https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/video11.html (110:58:16)
**Site section:** https://ssfinney.github.io/apollo11-evidence/#independent
**Sourcing note (rechecked Dec 11):** ETHW: "On 1 August 1969, Lick Observatory made the first Earth-to-Moon distance measurement with centimeter accuracy" and "Laser ranging experiments continue to this day, making them the only continuing active science projects from that era." ILRS: the Apollo 11 and 14 arrays have "100 fused silica corner cube reflectors, mounted in a 46 centimeter aluminum panel"; the ILRS page itself doesn't say ranging continues, so the "continues" line rests on ETHW. The video library's own summary of the clip says Aldrin sets the reflector out from the lunar module. The page says "The video clips are in the public domain. Credits to those who did the digitization would be appreciated"; QuickTime clips are credited to Gerald Megason. "Eleven days after it was placed" (Bluesky) is July 21 UTC to Aug 1, as batch 1 had it.

## Wednesday, December 23, 2026 — Two finds in Australia

*(Batch 2, post 2. **Changed from batch 2:** hashtags added on X and Bluesky.)*

**X** (221)

The search for the lost tapes turned up two finds in Australia: a copy of a tape recorded at NASA's Sydney video switching center, and a Super 8 film a Honeysuckle Creek technician shot of the slow-scan monitor. #Apollo11

**X first reply:** Source: NASA, The Apollo 11 Telemetry Data Recordings: A Final Report https://www.nasa.gov/wp-content/uploads/static/history/alsj/a11/A11TapeSearchReport.pdf

**Bluesky** (278) — video: this day's Reel

NASA's search for the lost tapes turned up two finds in Australia: a copy of a tape recorded at its Sydney video switching center, and a Super 8 film a Honeysuckle Creek technician shot of the slow-scan monitor, showing details lost by the time the TV reached Houston. #Apollo11

**Bluesky first reply:** the same source link.
**Bluesky alt text:** NASA TV of Neil Armstrong's first step, July 20, 1969. Text on screen lists the two finds NASA's search made in Australia. The clip is not from those finds.

**Instagram — Reel** ("The search didn't come back empty-handed")

*Clip:* NASA Apollo 11 Video Library, TV clip at 109:23:38 (`a11.v1092338.mov`, QuickTime, 55 s), "Television clip of Neil's first step." Use 28–30 s that include the step.
*On-screen text, in order:*
1. (0–3 s) July 20, 1969. The first step, on NASA TV.
2. (3–9 s) NASA's backup tapes of the raw slow-scan TV were later lost.
3. (9–13 s) The search made two finds in Australia.
4. (13–19 s) 1. A copy of a tape recorded at NASA's Sydney video switching center.
5. (19–25 s) 2. A technician's Super 8 film of Honeysuckle Creek's slow-scan monitor.
6. (25–30 s) Source: NASA, Apollo 11 Telemetry Data Recordings final report. Clip: NASA TV, Apollo 11 Video Library (not from the finds).

*Caption:*

The search didn't come back empty-handed. 🇦🇺🎞️

While looking for the lost backup tapes, NASA's search team made two significant finds in Australia.

The first was a copy of a tape recorded at NASA's Sydney video switching center, where television downlinked through Parkes and Honeysuckle Creek was received for transmission to the US.

The second was a Super 8 film that a technician at Honeysuckle Creek had made of the station's slow-scan monitor, showing details that had been lost by the time the television arrived in Houston.

Video: NASA television of the first step, July 20, 1969, from NASA's Apollo 11 Video Library (public domain; not from the Australian finds). Clip: Gerald Megason.
Source: NASA, "The Apollo 11 Telemetry Data Recordings: A Final Report" (link in bio).

#Apollo11 #HoneysuckleCreek #Parkes #SpaceHistory

**Facebook Reel caption:** NASA's search for the lost Apollo 11 tapes made two finds in Australia: a copy of a tape recorded at NASA's Sydney video switching center, and a Super 8 film a Honeysuckle Creek technician shot of the slow-scan monitor. Video: NASA TV of the first step, July 20, 1969 (public domain; clip: Gerald Megason; not from the finds). Source in the comments. #Apollo11 #SpaceHistory

**Source:** https://www.nasa.gov/wp-content/uploads/static/history/alsj/a11/A11TapeSearchReport.pdf
**Footage:** https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/video11.html (109:23:38)
**Site section:** https://ssfinney.github.io/apollo11-evidence/#film
**Sourcing note (rechecked Dec 11):** The report's "Never Say Die" section: "In Australia, searchers had already made two significant finds"; "a copy of a tape recorded at NASA's Sydney video switching center ... where downlinked television from Parkes and Honeysuckle Creek was received for transmission to the U.S."; "a Super 8 film a technician at Honeysuckle Creek had made of the slow-scan monitor ... showing details that had been lost by the time the television arrived in Houston". The report body doesn't name the technician (its credits list "Ed von Renouard, Archival Super 8 Film") and gives no date for the finds. The clip is ordinary NASA TV, not either find; the caption and alt text say so. The library also has a Goddard reel its notes say Honeysuckle Creek's editor believes was recorded at Sydney Video; it isn't used, because "believes" is as far as the page goes.

## Thursday, December 24, 2026 — Earthrise

*(**New.** Needs Stephen's OK.)*

**X** (272)

On Christmas Eve 1968, coming around the Moon's far side for the fourth time, Apollo 8's crew saw Earth rise. Bill Anders: "Oh my God, look at that picture over there!" NASA later rebuilt the moment from Lunar Reconnaissance Orbiter data and the crew's own audio. #Apollo8

**X first reply:** NASA's Earthrise reconstruction https://science.nasa.gov/resource/the-story-behind-apollo-8s-famous-earthrise-photo/

**Bluesky** (255) — video: this day's Reel

Christmas Eve 1968: coming around the Moon's far side for the fourth time, Apollo 8's crew saw Earth rise, and Bill Anders took the photo. NASA rebuilt the moment from Lunar Reconnaissance Orbiter data and the crew's own onboard audio. #Apollo8 #Earthrise

**Bluesky first reply:** the same link.
**Bluesky alt text:** NASA visualization: the view from Apollo 8 as Earth rises over the Moon's horizon, December 24, 1968, rebuilt from Lunar Reconnaissance Orbiter data, with the crew's recorded voices.

**Instagram — Reel** ("Earthrise, as the crew heard it")

*Clip:* NASA Scientific Visualization Studio, "Earthrise in 4K" (ID 4593, Dec 21, 2018), a reconstruction made from Lunar Reconnaissance Orbiter data with the Apollo 8 onboard audio and narration by Andrew Chaikin. It runs about three minutes, 16:9. The SVS page has no vertical version; download the 1080p MP4 (or the 115 MB Twitter 720p file). No timestamps here: Claude couldn't open the video. Cut under 30 s that run from the roll through Anders' "Oh my God, look at that picture over there!" to Lovell's "Take several of 'em!", with crew audio only (no narration). Crop 16:9 to the center for 9:16, or use the same middle-band layout.
*On-screen text, in order:*
1. (first 4 s) December 24, 1968. Fourth time around the Moon.
2. (over the roll) Apollo 8 is turning.
3. (as Earth appears) Bill Anders: "Oh my God, look at that picture over there!"
4. (over the photos) Jim Lovell: "Take several of 'em!"
5. (last 4 s) NASA reconstruction from Lunar Reconnaissance Orbiter data and the crew's onboard audio. NASA's Scientific Visualization Studio.

*Caption:*

Christmas Eve, 1968, as the crew heard it. 🌍🌑

Apollo 8 was coming around from the far side of the Moon for the fourth time. Earth had risen on the three earlier orbits unseen. This time Bill Anders looked out: "Oh my God, look at that picture over there!" Jim Lovell: "Take several, take several of 'em!"

Anders took the photograph we now call Earthrise.

This video is a reconstruction, not film from 1968. NASA's Scientific Visualization Studio rebuilt the view from Lunar Reconnaissance Orbiter photo mosaics and elevation data, timed to the crew's onboard audio.

On Christmas Eve, in a telecast, the crew also read verses from the first chapter of Genesis.

Video: NASA's Scientific Visualization Studio. Sources: NASA Science, "The Story Behind Apollo 8's Famous Earthrise Photo"; NASA, "Apollo 8: Mission Details" (link in bio).

#Apollo8 #Earthrise #SpaceHistory #ChristmasEve

**Facebook Reel caption:** Christmas Eve, 1968: Apollo 8's crew sees Earth rise over the Moon for the first time. "Oh my God, look at that picture over there!" This is NASA's reconstruction of the moment, built from Lunar Reconnaissance Orbiter data and timed to the crew's onboard audio. Video: NASA's Scientific Visualization Studio. Source in the comments. #Apollo8 #Earthrise

**Source:** https://science.nasa.gov/resource/the-story-behind-apollo-8s-famous-earthrise-photo/
**Also:** https://svs.gsfc.nasa.gov/4593/ (video and credit)
**Also:** https://www.nasa.gov/history/apollo-8-mission-details/ (Genesis telecast)
**Site section:** https://ssfinney.github.io/apollo11-evidence/#equipment (LRO, the orbiter whose data rebuilt this view, is also the source of the site's landing-site images)
**Sourcing note (checked Dec 11):** NASA Science: "one of the three photographs taken by Bill Anders became an iconic image of the 20th century"; Apollo 8 was "coming around from the far side of the Moon for the fourth time", Earthrise having occurred unseen on the three previous orbits; Borman "was still turning Apollo 8 when the Earth appeared"; the quotes are Anders' "Oh my God, look at that picture over there!" and Lovell's "Take several, take several of 'em!". The video credit on both pages is "NASA's Scientific Visualization Studio"; the SVS page calls it a visualization made from LRO photo mosaics and elevation data, with narration by Andrew Chaikin and onboard audio. Say "reconstruction" every time: it is not 1968 footage. NASA's mission page: "During a telecast on Christmas Eve, the crew read verses from the first chapter of Genesis." The pages don't give the photo's catalog number, so none is given. Lovell is "James A. Lovell Jr." on the mission page; "Jim" is used only beside his quote.

## Friday, December 25, 2026 — Look up any Apollo 11 sample

*(**New.** Needs Stephen's OK. Uses a site source no post has used yet: the Lunar Sample Atlas.)*

**X** (265)

Every Apollo 11 rock and soil sample has a catalog number in the 10000s. The Lunar and Planetary Institute's Lunar Sample Atlas lets you look them up: lab photographs, microscope thin-section views and descriptions like "medium-grained subophitic basalt". #Apollo11

**X first reply:** Lunar Sample Atlas https://www.lpi.usra.edu/lunar/samples/atlas/

**Bluesky** (265) — video: this day's Reel

Every Apollo 11 rock and soil sample has a catalog number in the 10000s, and you can look them up. The Lunar and Planetary Institute's Lunar Sample Atlas has lab photos, full-color microscope thin-section views and a description for many of them. #Apollo11 #Geology

**Bluesky first reply:** the same link.
**Bluesky alt text:** NASA 16 mm film from the lunar module window, July 20, 1969: Neil Armstrong begins collecting the contingency sample. Text on screen explains the Lunar Sample Atlas.

**Instagram — Reel** ("Every scoop got a number")

*Clip:* NASA Apollo 11 Video Library, 16 mm film at 109:33:25 (`a11f.1093325.mov`, QuickTime, 44 s), described on the page as Buzz adjusting the sequence camera while Neil begins the contingency sample collection. Use the first 28–30 s.
*On-screen text, in order:*
1. (0–3 s) July 20, 1969. Neil Armstrong starts scooping.
2. (3–10 s) Every Apollo 11 rock and soil sample got a catalog number in the 10000s.
3. (10–18 s) You can look them up in the Lunar Sample Atlas, from the Lunar and Planetary Institute.
4. (18–25 s) Lab photographs. Full-color microscope thin sections. Descriptions.
5. (25–30 s) 16 mm film: NASA, Apollo 11 Video Library. Clip: Gerald Megason.

*Caption:*

Every scoop got a number. 🪨🔎

Apollo 11's rock and soil samples are catalogued by number, from 10000 up. The Lunar and Planetary Institute's Lunar Sample Atlas lets anyone look them up: photographs taken in the Lunar Sample Laboratory, full-color views of thin sections under the microscope, and a description of each sample's type.

Sample 10003, the rock pictured here on December 14, is listed as "medium-grained subophitic basalt composed of clinopyroxene, two generations of plagioclase, ilmenite."

Video: NASA 16 mm film from the lunar module window, July 20, 1969, as Neil Armstrong begins the contingency sample. From NASA's Apollo 11 Video Library (public domain). Clip: Gerald Megason.
Source: Lunar and Planetary Institute, Lunar Sample Atlas (link in bio).

#Apollo11 #Geology #LunarScience #MoonRocks

**Facebook Reel caption:** Every Apollo 11 rock and soil sample has a catalog number, and you can look them up yourself in the Lunar and Planetary Institute's Lunar Sample Atlas: lab photos, microscope thin sections and descriptions. Video: NASA 16 mm film, July 20, 1969, as Neil Armstrong begins the contingency sample (public domain; clip: Gerald Megason). Source in the comments. #Apollo11 #Geology

**Source:** https://www.lpi.usra.edu/lunar/samples/atlas/
**Footage:** https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/video11.html (109:33:25)
**Site section:** https://ssfinney.github.io/apollo11-evidence/#data
**Sourcing note (checked Dec 11):** The Atlas page: "This library of images provides pictures of the Apollo samples taken in the Lunar Sample Laboratory"; it also has "full-color views of the samples in microscopic thin-sections, cutting views and diagrams" and "information about the type of sample (e.g., rock, soil)", lithology and a description. Its Apollo 11 table lists sample numbers from 10000 to 10119; many entries have no lithology or description, hence "for many of them" on Bluesky and "a description of each sample's type" on Instagram. Sample 10003's line is quoted from the table; Dec 14's image was NASA photo S69-45009 of sample 10003. The clip shows the contingency sample being collected; don't say which catalog numbers came from it, since neither page says. Neither page says the contingency sample was the first sample, so the Reel says "starts scooping", not "the first sample".

## Saturday, December 26, 2026 — 170 years of listening

*(Batch 2, post 5. **Changed from batch 2:** hashtags added on X and Bluesky. Held back for weeks as decided; it now runs 23 days after the Dec 3 post on the UT Dallas tapes.)*

**X** (243)

Mission Control's audio sat on 14-hour analog reels, 30 tracks each. The only player NASA had read one track at a time; by one estimate, Apollo 11 alone would have taken 170 years. A UT Dallas team built a 30-track read head instead. #Apollo11

**X first reply:** Source: UT Dallas, Dec 5, 2017 https://news.utdallas.edu/science-technology/researchers-launch-moon-mission-audio-site

**Bluesky** (278) — image: `week-4-images/dec-26-tracks-1.jpg`

Mission Control's Apollo audio sat on more than 200 analog reels, 14 hours and 30 tracks each. The only player, a 1960s SoundScriber, read one track at a time: at least 170 years just for Apollo 11, by one estimate. A UT Dallas team built a 30-track read head instead. #Apollo11

**Bluesky first reply:** the same source link.
**Bluesky alt text:** Card: "170 years to digitize just the Apollo 11 mission audio one track at a time, by lead researcher John Hansen's estimate."

**Instagram — carousel** (`dec-26-tracks-1.jpg`, `-2.jpg`, `-3.jpg`)

*Why not a Reel:* no cited footage shows the tapes or the read head; UT Dallas' own photos need its permission; and Apollo in Real Time's synchronised footage can't be reused. The three cards are original diagrams.

How do you listen to every Mission Control channel at once? 🎧

NASA recorded thousands of hours of audio from the Apollo lunar missions, on more than 200 analog tapes, each 14 hours long with 30 tracks of audio.

The only way to play them was a 1960s machine at NASA's Johnson Space Center called a SoundScriber, which could read one track at a time. By lead researcher John Hansen's estimate, digitizing just the Apollo 11 audio that way would have taken at least 170 years.

His team at the University of Texas at Dallas, funded by a National Science Foundation grant in 2012, designed their own 30-track read head to capture all 30 tracks at once, then built a public site to explore the audio.

Source: UT Dallas, "Researchers Launch Moon Mission Audio Site," Dec 5, 2017 (link in bio).

#Apollo11 #MissionControl #Engineering #SpaceHistory

**Source:** https://news.utdallas.edu/science-technology/researchers-launch-moon-mission-audio-site
**Site section:** https://ssfinney.github.io/apollo11-evidence/#telemetry
**Images:** three original cards; details in `week-4-images/credits.md`.
**Sourcing note (rechecked Dec 11):** Article: "the communications were captured on more than 200 14-hour analog tapes, each with 30 tracks of audio"; "The device could read only one track at a time"; "By Hansen's estimate, it would take at least 170 years to digitize just the Apollo 11 mission audio using the technology"; "We designed our own 30-track read head, and built a parallel solution to capture all 30 tracks at one time"; an NSF grant in 2012. Batch 2's other notes stand: the 200-plus tapes cover the Apollo lunar missions as a whole, and no total hour figure is given. Card 3 is a diagram, not to scale, and says so.

## Sunday, December 27, 2026 — Apollo 8 came home

*(**New.** Needs Stephen's OK.)*

**X** (224)

58 years ago today, Apollo 8 splashed down in the Pacific and was recovered by USS Yorktown. Its backup crew: Neil Armstrong, Buzz Aldrin and Fred Haise. Seven months later, two of them landed on the Moon. #Apollo8 #Apollo11

**X first reply:** Source: NASA, Apollo 8 mission details https://www.nasa.gov/history/apollo-8-mission-details/

**Bluesky** (270) — image: `week-4-images/dec-27-apollo8-2.jpg`

58 years ago today, Apollo 8 splashed down in the Pacific at 10:51 a.m. EST, and USS Yorktown recovered the crew. The mission's backup crew: Neil Armstrong, Buzz Aldrin and Fred Haise. Seven months later, two of them landed on the Moon with Apollo 11. #Apollo8 #Apollo11

**Bluesky first reply:** the same source link.
**Bluesky alt text:** Card: "The backup crew: Neil Armstrong, Edwin 'Buzz' Aldrin, Fred Haise. Seven months later, two of them landed on the Moon. Apollo 11, July 20, 1969."

**Instagram — carousel** (`dec-27-apollo8-1.jpg`, `-2.jpg`)

*Why not a Reel:* no Apollo 8 recovery footage is among the site's cited sources, and none was checked for this week. If Muse finds NASA recovery footage with a clear public domain line, this day can become a Reel.

The crew who went first came home. 🌊

On December 27, 1968, Frank Borman, James Lovell and William Anders splashed down in the Pacific Ocean at 10:51 a.m. EST. The recovery ship was USS Yorktown.

The mission's backup crew was Neil Armstrong, Edwin "Buzz" Aldrin and Fred Haise.

Seven months later, Armstrong and Aldrin landed on the Moon with Apollo 11.

Source: NASA, "Apollo 8: Mission Details" (link in bio).

#Apollo8 #Apollo11 #SpaceHistory #OnThisDay

**Source:** https://www.nasa.gov/history/apollo-8-mission-details/
**Also:** https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo8info.html
**Site section:** https://ssfinney.github.io/apollo11-evidence/
**Images:** two original cards; details in `week-4-images/credits.md`.
**Sourcing note (checked Dec 11):** NASA's page: "Apollo 8 splashed down in the Pacific Ocean at 10:51 a.m. EST Dec. 27"; its Landing section says 10:52 a.m. and names the recovery ship USS Yorktown. NSSDC gives 15:51:42 UT (10:51:42 AM EST), so 10:51 is used. Backup crew as the page lists it: "Neil Armstrong, Fred W. Haise Jr., and Edwin E. Aldrin Jr." The page names Yorktown as the recovery ship and says no more about the recovery, so the posts don't either. It doesn't describe what the backup crew did during the flight. The Apollo 11 landing date and crew are the site's own.

## Spares after Week 4

Batch 2 post 7 (Columbia; it ran Dec 5, and its "on display" recheck applies). Every other approved post has now run or is scheduled. Week 5 needs new copy.
