# Standard EditPilot prompts: natural cadence

Use for every client video. Copy the **base prompt**, fill in **PARTS TO KEEP**, and add a **style add-on** if needed. Send add-ons as a second prompt, after checking the cut.

---

## 1. Base prompt (every video)

```
Edit this video in a natural, light-touch style. The client wants the speaker's natural speaking rhythm kept.

PARTS TO KEEP (in this order, delete everything else):
1) from [time] "[first words]" to [time] "[last words]"
2) from [time] "[first words]" to [time] "[last words]"

RULES FOR THE PARTS YOU KEEP:
- Always keep the interviewer's questions. They are needed so the video makes sense.
- Do NOT remove filler words. Keep um, uh, so, you know, breaths, short pauses and laughs exactly as spoken.
- Long pauses: if a pause is longer than 2 seconds, shorten it to about half a second. Do not remove it completely. Leave every pause under 2 seconds as it is.
- Only remove something inside a part if it is a clear mistake: a false start where the speaker stops and restarts the same sentence, or someone off camera talking over them about something unrelated.
- Never cut in the middle of a word or sentence.
- Aim for as few cuts as possible inside each part.

FRAMING: Scale the video so it completely fills the 9:16 frame with no black bars, with the speaker's face centred.

Do not add music, transitions, effects or captions.
```

✅ **Check:** the timeline shows one long piece per part, not lots of small ones. It sounds like a normal conversation.

---

## 2. Style add-ons (send after the cut is approved)

### Natural
No add-on. Add captions by hand: Captions → Auto captions → **Identify filler words OFF** → Generate.

### Enhanced
```
Add a soft, calm background music track (acoustic or light corporate, no vocals) under the whole video at about -30 dB, so the speaker is always clear. Fade it in over 1 second and out over 2 seconds. Do not change anything else.
```
Then captions by hand (filler words OFF) and on-screen text for the key points.

### Branded / Promo
The Enhanced add-on, plus by hand: name strap (0:01–0:05), logo in the corner (about 10%, 70% opacity, top left), hook text image (0:00–0:03), and the end card at the end with the music extended under it.

### Feature
The Branded add-on. Multiple source clips: add each clip after the previous one and send a separate base prompt for it, starting "Only edit the last clip on the timeline. Leave the clips before it exactly as they are."

---

## 3. Captions prompt (optional, uses credits; doing it by hand is free)

```
Delete all the current captions and create new captions for the whole video so they match what the speaker says now.
Style: bold white text in capital letters with a black outline. Place them about two-thirds of the way down the frame, below the chin, and keep them out of the top and bottom edges.
Write the client's name as "[Name]".
Leave out filler words like um and uh in the caption text, but keep the timing in sync with the voice.
Maximum two short lines on screen at a time. Do not put captions over the end card. Do not change anything else.
```

---

## Why these rules
| Rule | Reason |
|---|---|
| Keep fillers | Cutting every "um" causes jump cuts and sounds robotic (client feedback) |
| Shorten long pauses, don't remove them | Removing a pause completely makes the picture jump; half a second keeps the rhythm |
| Keep the interviewer's questions | The video makes sense on its own |
| Only cut clear mistakes | Natural cadence is the priority; viewers forgive ums but notice jumps |
| As few cuts as possible | Fewer jumps, more authentic |
