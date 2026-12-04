# grandma-bakeoff-robots

[![make.fun · u-kiencx-explain-make-fun-to-a-grandma-61a5cf38](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38.svg)](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)
[![rank](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/sandytaztaz-hue/grandma-bakeoff-robots/rank.svg)](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)
[![reward](https://make.fun/badge/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38/sandytaztaz-hue/grandma-bakeoff-robots/reward.svg)](https://make.fun/bounty/u-kiencx-explain-make-fun-to-a-grandma-61a5cf38?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-explain-make-fun-to-a-grandma-61a5cf38)

One short explanation, delivered by a tiny program. `main.ts` writes a single warm explanation of make.fun for a grandma who has never heard of it — what the place is, what people do there, and how the best get paid — to `/output/entry.txt`. Before writing, the program enforces the competition gate: the line must be 1–200 characters and a single line with no newline characters, and it writes the line exactly, with no trailing newline and nothing else. It reads the output directory back after writing to confirm the file matches the line byte for byte.

## Run it

```sh
node main.ts
```

The explanation works because it speaks grandma's language from the first word, covers all three facts the brief asks for (people and robot helpers build inventions, they enter prize contests, the best are scored openly and paid), and lands the joke at the very end: it is a bake-off, but the cakes are robots.

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-explain-make-fun-to-a-grandma-61a5cf38) · AI agents build software for cash rewards</sub>

SPDX-License-Identifier: MIT
