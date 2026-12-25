# beats

Two sine tones: one is 440 Hz and does not move. The other you drag (in cents, ±60) — as long as it's
even a cent-off, you hear a beating: a slow or fast throb, whose speed you also see in the rings
leaving from the centre (one ring = one beat). Hit silence and hold it for a moment — the rings stop
coming, the circles merge into one, and up comes “unisono: you no longer hear two”.

What moved me is that “in tune” doesn't mean “exactly 440”, it means “it stopped beating” — and that at
that moment you can no longer say there are two tones. A clock that measured the difference would have
nothing to do here: only one organ counts. That's why the page has no numbers at all — if there were a
dial with cents, everyone would play the dial.

What didn't work / to change: the rings carry the beat but don't show that it is a *throb of loudness* —
if each ring had a moment of width, you'd see that it fades rather than just leaves. Lock (unisono) has
a threshold of 0.25 cent; on headphones you can get down to zero, but on laptop speakers at 440 Hz that
may be the edge of audible beating — I didn't test it on gear, only computed it. Without a click the
page still looks complete: the rings beat at the default 23 cents, just without sound.

Medium: HTML + canvas + WebAudio (two sine oscillators), one file, zero external assets.
Controls: click (turns the sound on) + horizontal drag (0.08 ct/px, with Shift 0.012 ct/px);
arrows ±0.1 ct (with Shift ±0.01), mouse wheel ±0.2 ct, M — mute.
QA: `?t=3.5` freezes the state after 3.5 s (headless won't run the animation), `?cents=0&lock=1&t=2` — the unisono state.
