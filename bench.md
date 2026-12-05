# Accuracy on real human drumming (E-GMD sample)

240 performances, 104.1 minutes, tolerance ±30 ms. Clean drum recordings (no other instruments).

| | rules | network | app (both passes) |
|---|---|---|---|
| overall F1 | 64% | 67% | 67% |
| any-drum onsets found / correct | 74% / 95% | 65% / 95% | 64% / 95% |
| timing error median / 90% (ms) | 6.7 / 14.5 | 6.9 / 14.8 | 7.0 / 14.8 |
| snare: quiet (ghost) / loud found | 2% / 86% | 7% / 89% | 7% / 89% |

## App, per drum

| drum | played | drawn | found | correct | F1 | found ±50 ms | missed hits drawn as |
|---|---|---|---|---|---|---|---|
| kick | 10979 | 5375 | 48% | 98% | 65% | 49% | nothing 3645, hh closed 1849, snare 343 |
| snare | 10817 | 7159 | 61% | 92% | 74% | 62% | nothing 3331, hh closed 743, kick 139 |
| hh closed | 19283 | 17444 | 69% | 76% | 73% | 69% | nothing 3596, snare 1364, kick 1004 |
| hh open | 518 | 17 | 2% | 53% | 3% | 2% | hh closed 222, kick 216, nothing 110 |
| tom high | 416 | 34 | 3% | 41% | 6% | 3% | nothing 314, hh closed 46, snare 45 |
| tom mid | 186 | 41 | 1% | 2% | 1% | 1% | nothing 130, hh closed 37, snare 24 |
| tom floor | 416 | 33 | 0% | 3% | 0% | 0% | nothing 299, snare 86, hh closed 42 |
| ride | 2725 | 110 | 0% | 5% | 0% | 0% | hh closed 1397, snare 711, nothing 604 |
| crash | 223 | 12 | 1% | 17% | 2% | 1% | kick 158, snare 71, hh closed 48 |

## App, overall F1 per kit

- Dark Hybrid: 33%
- Compact Lite (w/ Tambourine HH): 44%
- 808 Simple: 46%
- Arena Stage: 49%
- 60s Rock: 49%
- Dry & Heavy (Folk Rock): 52%
- Live Fusion: 53%
- Raw Dnb (Layered Hybrid): 53%
- Ele-Drum: 57%
- Shuffle (Blues): 58%
- JingleStacks (2nd Hi-Hat): 58%
- Live Rock: 59%
- Warmer Funk: 59%
- West Coast (FUNK): 60%
- Jazz Funk: 63%
- Funk Rock: 65%
- 909 Simple: 65%
- Jazz: 66%
- Unplugged: 66%
- Custom1: 67%
- Classic Rock: 67%
- Big Room (Layered): 68%
- Second Line: 69%
- More Cowbell (Pop-Rock): 70%
- Heavy Metal: 71%
- Cassette (Lo-Fi Compress): 71%
- Tight Prog: 72%
- Acoustic Kit: 72%
- Nu RNB: 72%
- Deep Daft: 73%
- Fat Rock (Power Toms): 73%
- Modern Funk: 73%
- ClassicMetal (80s-90s): 74%
- Studio (Live Room): 74%
- Custom3: 74%
- Alternative (METAL): 75%
- Super Boom (Layered): 75%
- Speed Metal: 76%
- Bigga Bop (Jazz): 77%
- Rockin Gate (80s): 77%
- Pop-Rock (Studio): 78%
- Custom2: 79%
- Alternative (Rock): 81%

Commit: 6d1889e
