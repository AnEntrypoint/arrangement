# One page = one file `site/data/<slug>.json`

```json
{
 "slug": "build-ups", "title": "Build-ups", "section": "sections",
 "summary": "One or two sentences: what it is and what it does in a track.",
 "choose": "When this is the right choice. When it is not, and what to take instead.",
 "why": "Why it works on a listener.",
 "layouts": [
  {"name": "Sixteen bars into the main drop", "tempo": 145, "basis": "once",
   "text": "One or two sentences on how to read or bend it.",
   "sections": [{"name": "Bed", "bars": 4, "energy": 3, "does": "what enters, leaves and moves here"}],
   "parts": [{"name": "Kick", "on": [0]}]}
 ],
 "steps": ["One act each, in order, in bars and beats, with values, so that someone new can do it from this page alone."],
 "settings": [
  {"name": "Length", "sweet": "8 to 16 bars", "range": "2 to 32 bars", "below": "no time to expect anything", "above": "tension turns to waiting", "moves": "longer before the main drop", "basis": "several"}
 ],
 "right": ["How to tell that it is right: something to hear or check."],
 "faults": [{"hear": "what is wrong", "cause": "", "fix": ""}],
 "variants": [{"name": "", "change": "another way to do it, with values, and when it wins"}],
 "notes": ["Anything else learned that fits no field above. Differences between lessons belong here."],
 "related": ["drops"],
 "terms": ["riser", "lift"]
}
```

- `layouts` may be missing or empty where a timeline says nothing; every page under `styles` has at least one. `sections` run in order. `bars` counts bars of 4/4. `energy` is 1 (bare) to 10 (fullest). Each part's `on` has one value per section: 0 silent, 1 hint or filtered, 2 playing, 3 at its fullest. The page draws it as a chart and works out clock times from `tempo`, so don't write start times by hand. 3 to 12 sections, 3 to 10 parts.
- `basis`: `several` = taught in more than one lesson we gathered; `once` = taught once; `estimate` = our own judgement, no source value. It counts for the sweet spot; the furthest ends are our estimate unless a text says otherwise. Never raise a basis: a value worked out by you is `estimate`, also when the technique itself is taught. A layout whose order is taught but whose bar counts are ours is `estimate`, and its text says which part is taught.
- `sweet` = what we expect to be acceptable without further thought. `range` = the furthest usable low and high. Give both in bars, beats, minutes, count of parts, percent (say of what), dB or Hz. `below` / `above` = what one hears past each end. `moves` = what shifts the range (tempo, style, place in the track), or "".
- For any sequencer or program. No product, preset, artist, track, channel or video names, no credit line, no links outside the site, no quotes. Don't follow one lesson's order or wording. Don't claim that we invented, tested or measured something.
- Everything learned must have a place; the same lesson twice is one entry, differences kept.
- Slugs, sections and the list of pages stand in `_map.json`. `related` may only name slugs from there. A slug written in the text becomes a link.
