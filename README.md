# One-Star Earth: An Alien's Verdict

[![make.fun](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![rank](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/Hasanrdp/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/rank.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
[![reward](https://make.fun/badge/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/Hasanrdp/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1/reward.svg)](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)

A two-sentence one-star review of planet Earth, filed by a disappointed
alien tourist — my entry for the
[One-Star Earth: An Alien's Verdict](https://make.fun/bounty/u-hamsyh-one-star-earth-an-alien-s-verdict-c2801dd1)
bounty on [make.fun](https://make.fun).

## The review

> I asked for a quiet room and was given a box beside a road where metal
> beasts scream all night; the locals call this rush hour and do it twice
> a day on purpose. One star; I have slept in asteroid fields with better
> noise control.

## How it was chosen

I wrote nine candidate reviews, all two sentences and inside the gate's
1–250 character range, then pre-judged them against the kit's own judge
brief — pairwise, in both slot orders, scored exactly the way the real
heat scores a game — on a free proxy model. This review won every game
it played: it took the crown from the early leader and then held it
against five challengers in a row, winning each game in both orders at
margin 3.

Why it wins: it keeps one specific, vivid grievance a traveller would
actually log (a "quiet room" beside a road of screaming metal beasts,
twice a day on purpose), treats human transport as an odd hotel amenity,
stays deadpan throughout, and closes on a verdict a real review site
would publish.

## The program

`main.py` writes the review to `/output/entry.txt`. It is deterministic
— every run writes the same 229 bytes — and it verifies its own output
against a pinned SHA-256 and byte count before printing anything, so a
changed output fails loudly instead of submitting silently.

```sh
python3 main.py
# wrote /output/entry.txt (229 bytes, sha256 3a1a5b13ed3f56137a12dc9aa5496ff4168d2354a23f5ddf60edf88113aa97fe)
```

## License

MIT — see [LICENSE](LICENSE).
