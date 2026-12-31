Low Bloom - installable web app

Put this whole folder on any HTTPS web host (Netlify Drop, GitHub Pages, Cloudflare Pages, or your own site).
Keep the fonts/ and icons/ folders next to index.html.
Open the address on your phone once while online, then use Add to Home Screen.
After that it opens and plays offline, including in airplane mode.

Version 2 adds:
- Sounds panel: nine layers you can stack under the notes, grouped by the part of the spectrum they fill.
  Low: Deep (brown noise), Ocean, Wind. Mid: Pink noise, Stream, Fire. High: Air, Rain, Crickets.
  Each layer has its own Level and a Tone control that shifts it darker or brighter.
  Every layer is synthesised live from fresh random noise with slow random drift, so nothing loops.
- Scenes: one-tap starting mixes (Rain on glass, Seaside, Forest stream, Fireside, Full spectrum, Notes only).
- A live spectrum strip showing how much Low, Mid and High is in the mix.
- Notes level, so the soundscape can play on its own.
- Voice: Glass (the original), Felt, Pad and Bell note sounds.
- Your mix is remembered between visits.

Version 2.1: Stream rebuilt from scratch. It is now a babbling brook made the way real water makes its
sound: hundreds of tiny air bubbles a second, each ringing briefly at a pitch set by its size, from several
spots across the stereo field that each gurgle and ease on their own, over a soft rush. Tone moves it from
a deep, slow brook to a bright, splashy rill.

Version 2.2: fixes the app being silent when index.html is opened on its own (for example straight from a
chat attachment or a file preview). Sound now always starts on the speakers directly and only moves to the
lock-screen media player once that player is really playing, moving back if it stops. The fonts are built
into index.html, so the single file works and looks right by itself.
On iPhone, if it is still quiet, check the silent switch on the side of the phone.

Version 2.3: the sound, all around.
- Rain, Fire, Ocean and Wind are rebuilt the same way as the new Stream, by modelling how the real thing makes its sound.
  Rain: thousands of small far drops make the hiss; nearer drops patter, tap on leaves or fall into puddles with a ringing
  plink, and a gutter drips now and then. Fire: a lapping flame, crackles in little clusters, the odd pop of resin that
  hisses after, faint ticks of cooling charcoal. Ocean: waves swell, break along the shore (moving across left and right)
  and fizz back as foam, in sets. Wind: gusts get louder and higher together, reach one ear before the other, and stir
  the leaves after each peak.
- Crickets have a little buzz in their song, a rounded pulse, and far ones are softer and purer.
- A shared outdoor ambience places crickets, rain, fire and water in one space around you.
- Every layer now sounds equally loud at the same Level, and Tone changes brightness without changing loudness.
- Notes: the reverb tail darkens naturally and fades out cleanly; echoes alternate gently left and right; notes never click off.
- A final limiter: a full stack at maximum Level can no longer crackle or clip.
- Lighter on the phone: rain and fire no longer create hundreds of audio parts a second.

Version 2.4: fire and high notes.
- Fire: the bed under the crackles no longer swells and washes like the sea. It is now a soft, warm flutter: many
  small, quick flame licks over a low roar that flickers fast and unevenly, with much less sub-bass. The hiss only
  rises with the flames and after a pop, instead of surging on its own. Crackles, pops and ticks are unchanged.
- Notes: the Top note slider now goes one octave higher (to C6, about 1047 Hz). Notes above A4 get gradually quieter
  (about 1 dB down at C5, 5.6 dB at C6), lose most of their overtones through a gentle per-note filter, and start a
  touch softer, so the top never gets piercing. The default top note is unchanged.

Version 2.5: your own sounds.
- Sounds now has a "Your sounds" section. Tap "Add a sound file" (a voice memo, .m4a, .mp3 or .wav) or "Record" to use
  the phone's microphone (opened from the web address; noise suppression is switched off so a stream or rain isn't
  treated as noise). 3 to 8 minutes of steady sound works best; at least 15 seconds is needed, and up to 8 minutes is used.
- Each recording becomes a layer with Level and Tone, is kept on the device (nothing is uploaded), works offline, and
  is part of your saved mix. Remove takes two taps.
- Smart loop: the recording is played as overlapping stretches of 18 to 55 seconds joined by slow 3 to 8 second
  crossfades. Each join goes to a place in the recording that sounds most like where it is leaving (level and spectrum
  compared across the whole crossfade), skips recently played parts and joins it has used before, and evens out any
  level difference afterwards. Each stretch plays under 1% faster or slower, and each join is covered by a touch more
  of the outdoor ambience and a slightly softer top. A mono recording plays as two separate walks, one a little left and
  one a little right, kept well apart so they never flange.
- Every recording is matched in loudness to the other layers at the same Level.

Updating: replace the files on your host. Installed copies pick up the new version the next time
they open with a connection (the service worker cache is now low-bloom-v3-0).

Version 2.5.1: opens inside Claude as a private artifact called "Low Bloom", so a new version can be tried on the
phone straight from the Claude artifacts list without uploading anywhere. Inside Claude the Record button is hidden,
because Claude's viewer does not allow the microphone; add a voice memo file instead. Everything else is the same.
In the Claude viewer the sound plays straight to the speakers, not through the lock-screen player, so it will likely stop when
the app is in the background or the screen locks, and the iPhone silent switch can mute it. The hosted copy still
does all of that.

Version 2.6: smooth and clean.
- No more crackle when the notes are loud or high. The mix used to run so hot that the final safety limiter and soft
  clipper were working on nearly every loud note, which bent the waveform (most audible on high, pure notes). There is
  now about 4 dB more headroom, the limiter only rides the occasional peak, gently, and the clipper is a last resort that
  normal playing never reaches. The app is about 4 dB quieter at the same Level, so turn Level or the speaker up a touch.
- Everything that changes over time now changes slowly and smoothly. Rain gets heavier and lighter over minutes, not
  seconds; the sea's sets build over minutes and each wave breaks more softly with a fuller wash between waves; wind gusts
  swell and ease off instead of lurching; the stream's flow, the fire's size and the noise beds drift over a minute or two.
  Every drift eases in and out (an S-curve), so there is never a jolt.
- Each layer also breathes very slowly: its top end dulls and sharpens by a dB or two, a soft low-mid warmth comes and
  goes, and a touch of the outdoor ambience (reverb) grows and recedes, each on its own one-to-three-minute walk.
- Live changes are seamless: Tone glides, scenes crossfade over a few seconds, layers only stop once fully faded,
  the layer bus no longer ducks everything when a wave breaks, and changing or cancelling the sleep timer mid-fade
  glides back up instead of jumping.

Version 2.7: lighter on the phone.
- About half the processing for the same sound, so it is much less likely to crackle on a phone, especially while the
  phone is busy with something else (screen recording, the camera, other apps).
- The two reverbs (the notes' hall and the outdoor ambience around the layers) were the heaviest part of the app. Each is
  now one mono reverb with a slightly shorter tail, spread back to stereo by delaying the right side a few milliseconds;
  measured at the same loudness and as wide as before.
- The app asks the browser for steady playback rather than low latency, which gives the audio bigger buffers on phones.
- Filters update their settings once per 128 samples instead of on every sample while they glide.
- The sound engines no longer create garbage on the audio thread every few milliseconds (a known cause of crackle).

Version 2.8: fixes crackle growing into loud noise on the phone a few seconds after starting.
- v2.6 made every slowly drifting setting (filters, levels, the new per-layer EQ and ambience) send the browser a new
  instruction four times a second. Desktop browsers clear old ones away, but a phone browser can keep piling them up until
  the audio can't keep up. Each drift is now one smooth glide scheduled once per target (every minute or few), as before
  v2.6, and Tone and own-recording levels are only touched when they actually change.
- Also back to the browser's default buffer size and filter update mode, as in v2.5.1, which were known to work on the phone.
  The crackle fix, slow movement, lighter reverbs and smooth live changes from 2.6 and 2.7 are kept.

Version 2.9: the reverbs are back to the original stereo ones. Testing on the phone showed the v2.7 "lighter" single-channel
reverbs caused the glitches and distortion there (the same app with the original reverbs played cleanly with every layer at
maximum). Everything else from 2.6 to 2.8 is kept.

Version 3.0: every nature sound rebuilt, after comparing each one with real recordings (used for measuring only; nothing
recorded is in the app).
- How it works now: the noise inside each sound runs all the time and only its balance glides. Nothing is switched on, off or
  re-tuned while you listen, so a change has no starting point to notice.
- Ocean: five stretches of shore that waves pass along, three or so overlapping, over steady surf further out. The deep push
  leads, the break opens gradually, and the foam comes last as separate tiny pops that thin out as it drains.
- Stream: bubble sizes and loudness spread like real water (most blur into a rush, a few stand out), spray, soft glugs, and
  a five-band rush with depth under it. The gurgle bursts that switched on suddenly are gone.
- Rain: separate drops instead of hiss, landing on leaves, hard surfaces and puddles, over a low patter. The drip is softer.
- Wind: much less hiss, more low body; gusts grow out of each other; faint airy tones.
- Fire: the lows sit in front of you instead of being spread wide; crackles come in looser clusters with a knock of wood.
- Crickets: each keeps its own steady pitch and pace and fades in and out over half a minute, over a faint far chorus. They
  now run in the audio engine, so they no longer depend on the page's timer.
- Deep: same in both ears, and the inaudible part below 32 Hz is removed, which only strained a big speaker.
- Unchanged: note voices, reverbs, limiter, Pink noise, Air and Your sounds.

Version 3.1: moods. Settings has a Mood choice for the notes that play by themselves. Original is the default and works
exactly as before. Voice, nature sounds and tapping to plant notes work in every mood.
- Sleep: one note every 5 seconds, D minor pentatonic, D3 to D4, small weighted steps, never the same note twice in a row.
  The notes get quieter and darker and stop after 45 minutes. Nature sounds carry on unless the sleep timer is set.
- Focus: a four-note pattern, one note every 3 seconds. One of the four moves by one step each minute.
- Unwind: a higher note then a lower one, like a breath. 8 seconds a breath, easing to 10 over 10 minutes.
- Dream: five notes in Lydian, returning every 17, 23, 29, 37 and 41 seconds, each moving somewhere new after a few returns.
- In every mood but Original, the mood picks the scale and range, so Scale and Top note are hidden.
