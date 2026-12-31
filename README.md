# Julian Atehortua

**Product leader who builds** · VP of Product at Halliday<br>
[amjulian.com](https://amjulian.com) · [LinkedIn](https://www.linkedin.com/in/julianatehortua/)

## Experience

- **Halliday**, VP of Product. First product hire, helping take the company from buy-now-pay-later to a developer payments platform, through its Series A and beyond.
- **Netflix**, Content Strategy & Analysis, Manager. Built investment cases behind content decisions in 11 markets.
- **Morgan Stanley**, Investment Banking Analyst. Worked on $17B+ of M&A, PIPEs and IPOs.

Stanford GSB (MBA, joint MA in Education) · Harvard (BA in Economics)

## On the side

I build with AI, and I run evals to learn whether what I built works. I decide what to measure, where the bar sits and what ships. Claude writes most of the code.

### Transmute

A side project that builds Magic: The Gathering decks with Claude, then tests them in simulated four-player games.

| Question | Result so far |
|---|---|
| **Does it beat the obvious deck?** | Yes. It won `29%` of games, against `8%` for decks of the most-played cards (20 commanders). |
| **Does it match store-bought decks?** | `205 of 598` commanders do so far, at 90% confidence. Another 321 are undecided, and 72 fell short. Of the 93 that passed and kept playing, about 93% held up in later games. |
| **Can Claude spot a strong deck on sight?** | Mostly. Before any games, it put a strong one above a weak one `88%` of the time. But it runs optimistic: on average it gave decks a 69% chance of matching store-bought, and by my best estimate about half of the 571 it rated do. |
| **Can I trust the AI judge?** | It matched my blind labels on `38 of 44` cards (95% range 73 to 94%). |
| **Did my own quality score predict wins?** | No. The parts I could test had a `0.08` correlation with strength across 50 store-bought decks, so I now go by the games. |

<sub>12,141 games as of the morning of December 31, 2026, all between computer players. An even share of wins is 25%. The 88% covers the 264 settled decks that Claude rated before their first game. "About half" is an estimate for all 571, undecided ones included.</sub>

Transmute also led me to open source. I'm contributing rules fixes to [phase](https://github.com/phase-rs/phase), a Magic engine written in Rust, so it can become the second engine for my lab ([my pull requests](https://github.com/phase-rs/phase/pulls?q=is%3Apr+author%3Aam-julian)).

[Open Transmute](https://transmute.amjulian.com) · [Code and full evals](https://github.com/am-julian/transmute)

### Vibecasts

Turns a two-host script into a podcast episode in your own private feed. [Code](https://github.com/am-julian/vibecasts)
