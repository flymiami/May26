# Instagram agent (FLY Miami Art, @flymiami.art)
Status: DRAFT 1, October 18 2026. Updated December 3 2026. V = verified. U = unknown.

## Goal
Sell art and get commissions. Daily content, reply drafts, buyer scouting. Owner approves anything public.

## Hard rules
1. Nothing posts, sends or spends without owner yes (CLAUDE.md rule 4).
2. No invented prices, sizes, materials or specs. Use only flymiami.art and agents/ART.md facts.
3. No dashes in any output.
4. No Nintendo or Pokemon items in content (ART.md item 12).
5. Voice: brand guidelines file in memory, plus TALK_LIKE_ME.md.

## Tools (V from session tool list)
1. Higgsfield: makes reel clips from a still of a piece.
2. Postiz skill: schedules and posts.
3. Windsor.ai: Instagram image posts and comments. Needs the Instagram account connected. Connection status U.
4. Canva: carousels and covers.
5. Scheduled task: runs the daily job.
6. Gmail: drafts outreach.

## Daily job (6 AM, drafts only)
1. Pick one available piece from flymiami.art. Skip SOLD.
2. Build one reel: UV and daylight reveal, or wall preview.
3. Write caption and 5 hashtags in owner voice.
4. Write 1 story line.
5. Put everything in Drive folder "IG Queue" for one tap approval.
6. After owner yes, schedule through Postiz.

## Content themes
1. Daylight to UV reveal.
2. Piece on a wall (AR page exists, ART.md item 14).
3. Making of with mini ducks.
4. Peace, love, joy line: "Have you ever seen an unhappy duck?" (ME.md)
5. Installations: Normandy Fountain, Lincoln Road, Art Basel.

## DMs
1. Instagram DM replies cannot be sent by me. Needs Meta messaging API or a tool like ManyChat. Owner setup U.
2. Until then: owner pastes a DM, I return a reply draft in his voice.
3. Rules for drafts: never quote a price unless on flymiami.art. Reserve deposit is $50 or $100, holds one week (ART.md item 15). Refund policy U.
4. Hot leads (price, shipping, commission asks) go to the top of the morning brief.

## Buyer scouting (weekly)
1. Source: LinkedIn Sales Navigator, Instagram accounts of designers, galleries, hotels, interior firms in Miami.
2. Output: list of 20 targets with name, why they fit, one line opener.
3. I draft. Owner sends. No auto sending.
4. Existing notes: agents/BUYER_SCOUT.md. Merge, do not duplicate.

## Metrics (weekly review)
1. Followers, reach, saves, DMs, leads, sales.
2. Source: Windsor.ai instagram connector. Status U.

## Test results October 18 2026 (V)
1. Composio Instagram connected to @flymiami.art. Account type Business.
2. Read test passed: 18,216 followers, 327 posts, last post Oct 6 (PASTEL reel).
3. Bio calls for DMs: "DM for collabs or a FREE duck". Recent captions use "Comment DUCK" as the call to action.
4. Composio can post, read insights, list DMs and send DM replies. None of those write actions tested yet.
5. Windsor is on the Free plan with no Instagram connected. Use Composio instead.
6. Composio free usage left: U.
7. Duplicate Composio Instagram connection exists (instagram_kohen_enam, pending). Use instagram_osamin_thulia.

## Blocked until owner acts
1. Nothing on connection. Done.
2. First post approval. Waiting on owner yes.
3. Which piece list to feature. Default: all available pieces, cheapest first.

## Not done yet
1. Nothing here has been tested. No post has been made.

## Art Week campaign, Dec 3 to Dec 12 2026 (owner brief Dec 3, V)
Goal: Art Week visitors and locals. More views, followers, DMs from buyers and commission leads.

### Brief rules (V, owner Dec 3)
1. Reels first: 9:16, 7 to 15 seconds, hook on screen in the first second, movement in every shot, ending loops back to the start.
2. Hook: a surprising number or a question. Owner examples: "This duck is made of 1,969 ducks." "Have you ever seen an unhappy duck?"
3. Caption: hook in line 1; keywords in lines 1 and 2 (rubber duck sculpture, Miami public art, Miami artist, Miami Art Week, the location); one call to action (Comment DUCK); sign off "Peace, Love, and Joy."; 3 to 6 hashtags with #FlyMiamiArt.
4. Every Reel posts twice: regular Reel, and the same Reel as a trial. Collaborator: facundo.yebne.
5. Before anything posts: video file, full caption and post time at the top of the message. Wait for owner yes.
6. Post through Composio (proxy POST /me/media, then /me/media_publish). Host media with a Zernio presigned upload. Strip GPS.
7. After posting, read the post back and show link and caption. Never say live without seeing it.
8. Evening: insights for every post of the last 48 hours in one table; what worked, what did not, what changes tomorrow.
9. DMs and comments: drafts in owner voice, owner approves, I send. Hot leads (price, commission, buying) first.
10. Paid tools (Higgsfield, ElevenLabs music, ads): ask first with the price.
11. Which piece is at each place and show dates: ask the owner, never guess.

### Where the art is (V owner Dec 3; U where marked)
1. PASTEL: installed Dec 2 at 2600 Biscayne Blvd. 1,969 mini rubber ducks. Kevin Barry Art Advisory. Arquitectonica development. Posted as a photo Dec 3.
2. Context Art Miami: UnityBeak: LOVE. Booth U. Dates U.
3. South Point Tower: works from the first few until now. Pieces U.
4. Duck World: work on display. Pieces U. Address U.
5. Normandy Fountain, Miami Beach: UnityBeak.
6. Detour at Moda Residences, North Bay Village: Pink Proud Love, Americana, Facun-Duck, One World One Game. Dates U.

### UnityBeak at Normandy Fountain (V: owner captions plus footage Dec 3)
1. Two ducks in a kiss, 14,000 mini ducks.
2. Hope: red and orange head, yellow body, rainbow heart on her wing.
3. Resilience: purple and blue head, green and blue body, peace sign on the wing.

### Account data, pulled Dec 3 2026 (V, Composio)
1. 17,368 followers, 335 posts (Oct 18: 18,216 followers).
2. Media list reads 300 posts; older posts return error code 100 (made before the business account switch).
3. Last 90 days: 7 posts, median reach 268.
4. Reels by post time, Miami time: 12 to 3 PM median reach 709 (30 Reels); 6 to 9 PM median reach 307 (48 Reels).
5. Best day: Thursday, median reach 647.5 (44 posts). Next: Saturday 385, Tuesday 377, Monday 337, Friday 331, Sunday 314, Wednesday 291.
6. online_followers metric returns empty.
7. Aug 11 2026 post, instagram.com/p/Db6nmlaH3G1: 1,758 views, 1,039 reach, 106 likes.
8. Most views since Apr 21 2026: Jun 5 Reel 2,049 (instagram.com/reel/DZN-OUdz6Og); Aug 21 Reel 1,798 (instagram.com/reel/DcUlLISDEdH); Aug 11 post 1,758.
9. Dec 3 PASTEL photo, instagram.com/p/DgfgahrlCVx, first read Dec 3: 276 views, 140 reach.
10. The six biggest Reels (Jan 12 to Feb 15 2026) show 62,852 to 307,937 views each against 621 to 1,331 reach each. Reason U.

### Top 30 posts by views, all time (V, Dec 3; views, reach, likes, comments, shares, saved)
1. Feb 15 2026 Reel: 307,937; 1,331; 283; 66; 126; 5. instagram.com/reel/DUwlPPbDjxS "heart collection"
2. Jan 24 2026 Reel: 89,081; 979; 89; 108; 231; 3. instagram.com/reel/DT5sKH7Di0d "visual game"
3. Jan 12 2026 Reel: 73,969; 939; 73; 98; 60; 2. instagram.com/reel/DTbEN1bEVd0 "creating art gives me peace"
4. Jan 22 2026 Reel: 72,191; 690; 64; 90; 101; 4. instagram.com/reel/DT0UgvDDpmj "BE A KING OR A QUEEN, Florence Biennale"
5. Jan 26 2026 Reel: 66,680; 621; 388; 122; 71; 1. instagram.com/reel/DT_bCFrjvtK "look back"
6. Jan 30 2026 Reel: 62,852; 890; 112; 84; 121; 0. instagram.com/reel/DUI_gA8DqJF "raw glimpse"
7. Jan 28 2025 Reel: 13,215; 12,317; 42; 1; 3; 0. instagram.com/reel/DFXdmsMuxf9 "Valentine's gift"
8. Apr 10 2025 Reel: 10,443; 7,636; 665; 100; 52; 26. instagram.com/reel/DISIbK2OG7_ "Meet UnityBeak"
9. Nov 2 2025 Carousel: 10,412; 2,871; 446; 86; 22; 6. instagram.com/p/DQjHdH9jmCn "Florence Biennale"
10. Nov 9 2025 Reel: 8,442; 921; 66; 29; 3; 0. instagram.com/reel/DQ19hwXjhz7 "From Florence to Miami"
11. Apr 21 2026 Reel: 7,766; 315; 29; 0; 2; 0. instagram.com/reel/DXaJejKjMFn
12. Oct 20 2025 Carousel: 7,400; 1,284; 158; 27; 12; 1. instagram.com/p/DQCQQQSjtZe "UnityBeak Firenze"
13. Apr 9 2026 Reel: 6,702; 2,003; 98; 18; 75; 3. instagram.com/reel/DW7bmuekzjn "Pride UnityBeak"
14. Feb 9 2025 Reel: 6,463; 4,848; 209; 31; 21; 10. instagram.com/reel/DF1cPVtO8MU "Glowing with Pride"
15. Apr 9 2026 Reel: 6,366; 627; 75; 3; 2; 2. instagram.com/reel/DW7N6pBCB93
16. Dec 7 2024 Carousel: 6,151; 660; 117; 2; 1; 1. instagram.com/p/DDStHQVRvZr
17. Jan 9 2026 Reel: 6,095; 439; 29; 8; 0; 1. instagram.com/reel/DTSZL6vjluO
18. Apr 3 2025 Reel: 6,054; 4,307; 458; 56; 36; 9. instagram.com/reel/DIAORs3TAU2 "Proud Love and UnityBeak on Lincoln Road"
19. Dec 26 2025 Reel: 5,532; 803; 24; 7; 2; 4. instagram.com/reel/DSuyC8XjKEh
20. Apr 14 2026 Reel: 5,126; 245; 6; 0; 0; 0. instagram.com/reel/DXIJUx_CqNC
21. Dec 26 2025 Reel: 5,080; 809; 33; 5; 0; 3. instagram.com/reel/DStiiLBjvhK "Hope and Resilience Christmas"
22. Apr 11 2026 Reel: 4,975; 248; 4; 0; 0; 0. instagram.com/reel/DXAaIyaD_Nh
23. Nov 11 2025 Reel: 4,435; 895; 83; 16; 2; 2. instagram.com/reel/DQ7TQBIjp26
24. Nov 26 2025 Reel: 4,405; 324; 24; 0; 0; 0. instagram.com/reel/DRhiwX4Cf0f
25. Jun 20 2025 Carousel: 4,334; 1,335; 127; 16; 4; 1. instagram.com/p/DLIvuylO8zd "press recap"
26. Apr 19 2026 Reel: 4,226; 336; 12; 1; 0; 0. instagram.com/reel/DXUOWlUDTTN "Centuripe on hold"
27. Apr 2 2025 Reel: 4,132; 3,067; 138; 42; 14; 2. instagram.com/reel/DH9gQCnOCXc "lands on Lincoln Road"
28. Nov 23 2025 Reel: 3,935; 1,578; 70; 18; 14; 6. instagram.com/reel/DRYae5SDjHp "UV studio"
29. Dec 28 2025 Reel: 3,743; 1,173; 62; 10; 3; 2. instagram.com/reel/DS0HKixjvMJ
30. Apr 17 2026 Reel: 3,597; 195; 21; 1; 0; 0. instagram.com/reel/DXPKNlTjp_R

### Meta API facts (V, Meta docs updated Oct 20 2026)
1. Trial Reels: REELS container with trial_params {"graduation_strategy": "MANUAL"} or "SS_PERFORMANCE". Shown to non followers only.
2. alt_text: image posts only. Reels and Stories cannot take it.
3. Stories: media_type STORIES. No poll or question sticker parameters.
4. 100 API published posts per 24 hours.
5. Containers expire after 24 hours.
6. Instagram library music cannot be added through the API.
7. collaborators with Instagram Login: U, test on the first post.

### Footage on the PC (V, viewed Dec 3): C:\Users\fyebn\Videos\Art Basel 2026 Drone
1. DJI_0068 to DJI_0073, Dec 1 night: Wynwood storefronts and murals, Art Miami tents, inside the fair (owner multicolor duck in a booth, DJI_0072 at 1:11 to 1:31; booth duck with a big red heart, DJI_0073 at 1:11 to 1:51). Fair name per clip U.
2. DJI_0074, Dec 2 2:58 PM: PASTEL install in the 2600 Biscayne lobby; workers, close ups, top down at 3:31 to 3:41.
3. DJI_0075, Dec 3 1:49 PM: Detour at Moda ("THE D TOUR" sign); pink heart, Americana duck, framed pieces; North Bay Village aerials at 11:41 to 13:21.
4. DJI_0076 to DJI_0079, Dec 3: North Bay Village, causeway and Normandy Isles aerials.
5. DJI_0080, Dec 3 2:38 PM: Normandy Fountain, UnityBeak; top down descent and ground orbit.
6. Not on the PC: phone media from Art Week, South Point Tower, Duck World, UV footage.
7. Drone clips have no audio. Source files carry GPS; rendered files are stripped and checked.

### Built
1. Reel 1, "Find the ducks in Miami #1", Normandy Fountain UnityBeak. 13.9 seconds, 1080x1920, 30 fps, 35 MB, H.264, silent audio track, no GPS. Shots: top down descent (hook "CAN YOU FIND THE 14,000 DUCKS?"), the kiss, Hope, Resilience, reverse ascent for the loop. Proposed for Thu Dec 4 12:30 PM, regular plus trial. Status: waiting on owner yes (asked Dec 3).

### Proposed 10 day plan (waiting on owner approval)
1. Thu Dec 4: #1 Normandy Fountain, UnityBeak (Reel 1).
2. Fri Dec 5: #2 PASTEL, install day behind the scenes (DJI_0074).
3. Sat Dec 6: #3 Detour at Moda (DJI_0075).
4. Sun Dec 7: #4 Context Art Miami (needs booth and dates; moves earlier if the fair closes first).
5. Mon Dec 8: #5 South Point Tower (needs media).
6. Tue Dec 9: #6 Duck World (needs address and media).
7. Wed Dec 10: daylight to UV reveal (needs UV footage).
8. Thu Dec 11: show reel of every location.
9. Fri Dec 12: carousel map of every spot, pinned.
10. Daily: Reel at 12:30 PM as regular plus trial; Story set of 3 frames the same day; evening insights table; DM and comment drafts. Collab posts once the owner gives handles.

### Open owner questions (one at a time)
1. Reel 1 go.
2. 10 day plan approval.
3. Pieces and show dates per location; Context booth; Detour dates.
4. Handles for collab posts.
5. Music: ElevenLabs (price first) or silent.
6. Media for South Point Tower, Duck World, UV.
7. Which spots are open to the public, for the DUCK DM reply.

### Dec 3 evening: owner feedback and teaser (V owner unless marked)
1. Reel 1: owner likes it; he would cut it faster ("chop it up"). Default from now: quick cuts, about 1.7 seconds per shot.
2. Owner number: about 40,000 ducks across UnityBeak, Americana, PASTEL, LOVE and Pink Proud Love ("like 35, 40,000. I would say 40,000"). Use 40,000.
3. Owner idea: a teaser that lists the locations quickly with video of each; call to action "Want to know more? DM us"; contest: photos at 2 or more locations win a custom made artwork at 50% off.
4. Florida law (V, Fla. Stat. 849.094, 2025 text): a game promotion with total announced prize value over $5,000 must file its rules and prize list with the Department of Agriculture and Consumer Services 7 days before it starts, hold a trust account or surety bond for the prize value, and report winners of prizes over $25 within 60 days.
5. Proposed contest rule (waiting on owner): best photo wins, judged by the owner; entries by DM until Dec 12; caption says the promotion is not sponsored, run or endorsed by Instagram.
6. Built: teaser "Can you find the 40,000 ducks?", 12.4 seconds, 1080x1920, quick cuts: Normandy top down hook; Normandy kiss (UnityBeak); Detour at Moda (Pink Proud Love above Americana, DJI_0075 at 0:14); 2600 Biscayne (PASTEL top down, DJI_0074 at 3:25); Context Art Miami (duck with a big red heart, DJI_0073 at 1:14); end cards over the Normandy ascent. File: C:\Users\fyebn\AppData\Local\Temp\claude\s\783426381078\scratchpad\reel1\FLY_Teaser_40000_Ducks.mp4 (scratchpad, temporary). Fair clip identity as Context: U (labeled from the owner list).
7. Proposed: teaser posts Thu Dec 4 12:30 PM in place of Reel 1; Reel 1 moves to Fri Dec 5 as spot #1. Waiting on owner yes.

## Dec 3 night: teaser v3, the best shot of each location

FY on teaser v1: "You put the worst shoots of each tag. The worst." He also said the idea is excellent. Every location shot was replaced.

v3 file: FLY_Teaser_40000_Ducks_v3.mp4, 13.0 s, 390 frames, 9:16, 34.3 MB master (the posting copy) plus a 17.2 MB phone preview. Same caption and post plan as v1.

| Output time | On screen | Shot | Source |
|---|---|---|---|
| 0.00 to 2.23 | CAN YOU FIND THE 40,000 DUCKS? | aerial from the Moda clip: bay, canals, Miami skyline | DJI_0075 at 719 s, 3.6x |
| 2.23 to 3.93 | NORMANDY FOUNTAIN, UnityBeak | both ducks kissing, seen from behind, nobody in frame | DJI_0080 at 178.5 s, 1.25x |
| 3.93 to 4.63 | no label | THE D TOUR banner | DJI_0075 at 663.3 s, 2x |
| 4.63 to 5.40 | DETOUR AT MODA, Pink Proud Love + Americana | pink heart on the cherub against the bay | DJI_0075 at 616.5 s, 4x |
| 5.40 to 6.17 | same label | Americana in sunlight | DJI_0075 at 623.5 s, 4x |
| 6.17 to 7.90 | 2600 BISCAYNE, PASTEL | PASTEL in profile on its pedestal | DJI_0074 at 136.5 s, 3.5x |
| 7.90 to 9.60 | CONTEXT ART MIAMI | the duck with the red heart, brightened | DJI_0073 at 77.5 s, 4x |
| 9.60 to 11.53 | BEST PHOTO AT 2+ SPOTS WINS 50% OFF, a custom made artwork | hook aerial, reversed | DJI_0075 |
| 11.53 to 13.00 | WANT TO KNOW MORE? DM US | hook aerial, reversed; the last frame matches the first, so it loops | DJI_0075 |

Checks: the frames on both sides of every cut were checked (labels switch on exact frame numbers); a woman walks into the banner shot at 665.0 s, so that window ends at 664.7 s; 0 edit list atoms, moov before mdat, bitrate capped at 20 Mbps.

Status: shown to FY Dec 3 night for Thu Dec 4 12:30 PM, regular Reel plus trial Reel, collaborator facundo.yebne. Waiting on his yes. Context label UNKNOWN: no Context sign in the clip; the label comes from FY's list.

Lesson: compare candidate shots of each piece on a board before cutting. Use the shot where the whole piece is recognizable, lit and moving; no top down views of sculptures, no crops that cut the piece, and check the last frames of every window for people walking in.

## Dec 4: owner verdict on teaser v3

FY: "your reel was the worst", then "ok, thanks". Reason not given (UNKNOWN). Teaser v3 is not posted. Nothing was ever uploaded to Zernio or created on Instagram, so nothing needed cancelling. The Thu Dec 4 12:30 PM slot is off until FY says otherwise.

## Dec 6, 12 AM to 2 AM: parallel review, reels, insights, inbox

The owner asked to use his last minutes of usage before the reset on the heaviest useful job: review all drone videos and pictures and create several reels. Eight agents ran in parallel. Nothing was posted or sent.

New footage (V): DJI_0081 (8:11, Dec 4 morning): UnityBeak at Normandy Fountain from the front in full sun around 80 to 160 s. DJI_0082 (5:10, Dec 5 afternoon): the pink heart behind a waterfront lobby's glass (reflections; same building as DJI_0075 not confirmed) and tower and bay aerials around 170 to 260 s.

Signs (V): "art miami" on a tent entrance, DJI_0071 about 20 to 34 s. No Context sign found in DJI_0068 to DJI_0073; which fair the booth ducks are in stays UNKNOWN.

Photos (V): every recent photo on the PC is from April 2025 (Proud Love rainbow heart at night, Apr 8; an inflatable duck event, Apr 6). Not Art Week. A 4:5 carousel was built and held.

Reels built (scratchpad, temporary until the owner picks a home for them). Each checked frame by frame; 0 edit lists, moov first, silent audio track:

| Reel | Length | Shots | Hook |
|---|---|---|---|
| PASTEL install day | 9.2 s | DJI_0074: whole duck, macro, hands at the base, head, eye, whole duck | THIS DUCK IS MADE OF 1,969 MINI RUBBER DUCKS |
| Detour at Moda | 7.7 s | DJI_0075: pink heart on the cherub, Americana, THE D TOUR banner, North Bay Village aerials | HAVE YOU EVER SEEN A HEART MADE OF DUCKS? |
| Art Week night | 8.1 s | DJI_0073 heart duck, DJI_0069 skyline, DJI_0071 lit tents and the art miami entrance, DJI_0072 multicolor duck | ABOUT 40,000 MINI RUBBER DUCKS in Miami this Art Week |
| Flyover to UnityBeak | 9.1 s | DJI_0078 bridge and yachts, DJI_0082 skyline and sailboats, DJI_0080 approach, DJI_0081 front view | WHERE DO 14,000 MINI RUBBER DUCKS KISS? |
| Normandy UnityBeak | 7.9 s | DJI_0080 kiss in shade; DJI_0081 Hope whole, heart close, Resilience whole, peace sign close, the fountain | THIS KISS IS MADE OF 14,000 MINI RUBBER DUCKS |

Insights read Dec 6 12:50 AM Miami (V, API):

| Posted (Miami) | Post | Views | Reach | Likes | Comments | Shares | Saved |
|---|---|---|---|---|---|---|---|
| Dec 3, 11:00 AM | PASTEL photo /p/DgfgahrlCVx | 873 | 475 | 76 | 5 | 1 | 1 |
| Dec 3, 5:53 PM | Reel /reel/DggP1N9zEuw, not shown in feed | 96 | 91 | 0 | 0 | 0 | 0 |
| Dec 3, 5:55 PM | Reel /reel/DggQBp5T6Ky | 598 | 411 | 31 | 0 | 0 | 2 |
| Dec 5, 7:10 PM | Reel /reel/DgliJkATtXK, no caption | 425 | 285 | 42 | 1 | 2 | 2 |
| Dec 5, 7:10 PM | Story | 25 | 22 | | | 0 | |

Followers 17,357 (17,368 on Dec 3). The follows metric is not supported for Reels.

Inbox (V, read only): 36 DM threads and 6 comments read for Nov 29 to Dec 6. 4 hot leads (a fair suite visit, a Detour interview, two collaboration asks); drafts wait for the owner.

Proposed: PASTEL Reel Sun Dec 6 12:30 PM, regular plus trial, collaborator facundo.yebne. Waiting on owner yes.
Normandy reel flags (V, checked frame by frame Dec 6): the kiss is the shaded Dec 3 shot with shop signs at the top and Hope's head cut at the right; the peace sign close cuts Resilience's head; the last shot is the fountain with the obelisk top cut; the loop back to the kiss is a hard cut. DJI_0081 was reviewed only from 70 to 170 s.
PASTEL install day footage confirmed: DJI_0074 created 2026-12-02 19:58 UTC. Caption call to action for PASTEL: Comment DUCK (brief rule).

## Dec 6: PASTEL Reel scheduled for 12:30 PM Miami

Owner yes in chat Dec 6, 1:36 AM: "can you add the reel and set the calendar for 12:30 pm?" Caption exactly as shown to him (Comment DUCK call to action).

1. Video hosted on Zernio, round trip sha256 matches the master (bc7ae2b44b801bee37595e6a29fe135fdbef177aa59d2d04eb7cb6f6143c095c): https://media.zernio.com/temp/1796539102255_9f815892a14989dc_FLY_PASTEL_2600_Biscayne.mp4
2. Containers through Composio, Graph API v24.0, both status FINISHED at 06:39 UTC (V):
   regular Reel 17961115023294936, share_to_feed true, collaborators ["facundo.yebne"];
   trial Reel 17961115032294936, trial_params MANUAL, collaborators ["facundo.yebne"].
3. Containers accepted the collaborators parameter with Instagram Login (V). Whether the collab shows after publish: U until read back.
4. Containers expire about 06:39 UTC Dec 7.
5. Publish: a timer in the Claude session on the owner's PC fires at 12:30 PM Miami and calls /me/media_publish for both, then reads both back. PC held awake. If the timer fires more than 15 minutes late, ask the owner before publishing. Not live until read back.

## Dec 6: PASTEL Reel published 12:30 PM Miami (read back)

1. Timer fired 17:30:07 UTC, 0 minutes late. Both containers published through Composio /me/media_publish (V).
2. Regular Reel: media id 18001613583059650, https://www.instagram.com/reel/DgmOuCZzA4m/ , Dec 6 17:30:34 UTC, REELS, is_shared_to_feed true (V, API read back). Public page, logged out (V): header "flymiami.art and facundo.yebne", Original audio, caption exactly as approved.
3. Trial Reel: media id 17940849483407029, https://www.instagram.com/reel/DgmOwb4JV-X/ , Dec 6 17:30:52 UTC, REELS, is_shared_to_feed false (V, API read back). Public page, logged out (V): header "flymiami.art" only, no facundo.yebne; caption exactly as approved. Why the collaborator is missing on the trial: U.
4. With Instagram Login the read API has no collaborators edge and no trial_params field ("Tried accessing nonexisting field"), so check collabs on the public permalink page. MANUAL graduation is as sent at container creation, not read back.
5. Whether the regular Reel shows on the facundo.yebne profile grid: U (the logged out view hits the login wall).
6. Next: evening insights for the last 48 hours, both Reels included.

## Dec 6, 7 PM: evening insights (read 7:01 PM Miami, Graph API v24.0, GET only)

| Post | Posted (Miami) | Hours live | Views | Reach | Likes | Comments | Shares | Saved | Avg watch |
|---|---|---|---|---|---|---|---|---|---|
| PASTEL Reel /reel/DgmOuCZzA4m | Dec 6, 12:30 PM | 6.5 | 380 | 255 | 15 | 1 | 0 | 0 | 5.1 s of 9.2 s |
| PASTEL trial Reel /reel/DgmOwb4JV-X | Dec 6, 12:30 PM | 6.5 | 95 | 90 | 1 | 0 | 0 | 1 | 2.9 s of 9.2 s |
| Reel /reel/DgliJkATtXK, no caption | Dec 5, 7:10 PM | 23.9 | 831 | 600 | 60 | 3 | 3 | 4 | 4.1 s |
| Story 18116298503226428 | Dec 5, 7:10 PM | 23.9 | 82 | 67 | | 2 replies | 0 | | |

Followers 17,358 (17,357 at 12:49 AM Dec 6; 17,368 Dec 3). Following 3,605; media 339. Story: follows 0, profile visits 0.

Facts (V):
1. The Dec 5 Reel is the best post of the window and doubled since the 12:50 AM read (425 to 831 views).
2. At a similar age the PASTEL Reel trails it: 380 views, 255 reach, 15 likes at 6.5 h against 425, 285, 42 at 5.7 h.
3. The Dec 5 Reel carries an Instagram library track (public page: Ella Fitzgerald, "It's A Lovely Day Today"); both PASTEL Reels are silent ("Original audio"). Cause of the gap: U.
4. No DUCK comment on the PASTEL Reel yet. New comments: @richinfitness on the PASTEL Reel; @jorge_alberto_r and @daniel_elijah_cabrera on the Dec 5 Reel. Replies drafted, waiting on the owner.
5. The two Dec 3 Reels with the 40,000 ducks caption (DggP1N9zEuw not in feed, DggQBp5T6Ky in feed) were not published from the Claude session (no publish call in its transcript).

Changes for Dec 7 (each post still waits for the owner yes):
1. Sound on every Reel. The API cannot attach Instagram library music, so the track goes into the video file.
2. Post at 7 PM to test the evening slot.
3. Call to action with a reason, like the Dec 3 photo: "Comment DUCK and I'll DM you where to see her."

## Dec 7, 9 AM: morning job (read 9:03 AM Miami, Graph API v24.0, GET only)

1. Overnight (V, API): no new posts. Followers 17,357 (17,358 at 7 PM Dec 6). PASTEL Reel 24 likes, 1 comment. Dec 5 Reel 63 likes, 4 comments.
2. The owner answered @daniel_elijah_cabrera himself on the Dec 5 Reel at 8:40 PM Dec 6: "she was sold!!" (V). The duck in that Reel is sold; which piece: U. My draft for that comment is dropped. Drafts for @richinfitness (PASTEL Reel) and @jorge_alberto_r (Dec 5 Reel) are still unsent.
3. The Dec 5 Reel (public page, V): a man posing with a multicolor duck in a gallery room, Instagram library track Ella Fitzgerald "It's A Lovely Day Today".
4. PASTEL photo call to action, Dec 3 (V, API): "Comment DUCK and I'll tell you where to see her during Miami Art Week." It drew one DUCK comment (@gbaezuru, Dec 4); the owner answered and sent the DM.
5. Tonight's proposal, #3 in the series: Detour at Moda v2, 8.0 s, 240 frames, 1080x1920, SAR 1:1, no GPS, silent track. Cuts on a 120 BPM grid (15 frames a beat): heart 2.0 s (DJI_0075 71.5 s), Americana 1.5 s (607.0 s), THE D TOUR banner 0.5 s (651.05 s, cropped from the top), North Bay Village aerial 1.5 s (727.0 s at 1.5x), bay 1.5 s (712.0 s), loop tail 1.0 s (70.5 s, ends where the heart shot starts). Fixed from v1: the banner shot ended with a chair sliding into the frame. File: scratchpad reels\detour\FLY_Detour_v2_silent.mp4 (temporary).
6. Caption proposed:

    Have you ever seen a heart made of ducks? 🦆
    Pink Proud Love and Americana, rubber duck sculptures by a Miami artist, at Detour at Moda Residences, North Bay Village. Filmed during Miami Art Week.

    Both are made of mini rubber ducks, part of about 40,000 across our pieces in town.

    Comment DUCK and I'll tell you where to see them.

    Peace, Love, and Joy.

    #FlyMiamiArt #RubberDuckArt #MiamiArtWeek #MiamiArt #NorthBayVillage

7. Piece names on screen: heart = Pink Proud Love, flag duck = Americana. Matched from the owner's piece list for Detour plus the names; not confirmed one by one by the owner.
8. Music: Instagram library audio cannot be added through the API, so the track goes into the file. Priced in Higgsfield (plus plan, 1,000 credits, V): ElevenLabs Music v2.5, instrumental, two 15 s takes = 4.36 credits (one 10 s take = 1.46). Style asked: 1950s swing at 120 BPM, echoing the owner's Dec 5 track. Nothing spent; asked the owner first. The direct ElevenLabs connector needs a reconnect (permissions). Firecrawl is out of credits until Dec 8.
9. Post time proposed: Mon Dec 7, 7:00 PM, regular plus trial, collaborator facundo.yebne. Waiting on the owner's yes to the music, then a final cut with sound for his yes to post.
10. Detour show dates: still U.
