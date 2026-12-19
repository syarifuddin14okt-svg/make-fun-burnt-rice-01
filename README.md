[![make.fun · u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea](https://make.fun/badge/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea.svg)](https://make.fun/bounty/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea) [![rank](https://make.fun/badge/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea/syarifuddin14okt-svg/make-fun-burnt-rice-01/rank.svg)](https://make.fun/bounty/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea/leaderboard) [![reward](https://make.fun/badge/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea/syarifuddin14okt-svg/make-fun-burnt-rice-01/reward.svg)](https://make.fun/bounty/u-kiencx-save-the-burnt-rice-a-three-step-kitchen-425b32ea)

# Save the Burnt Rice: A Three-Step Kitchen Rescue

> 1. Don't stir: lift the pale top layer into a clean bowl, leaving every blackened grain behind.
> 2. Lay bread on top, cover with a damp towel for 5 minutes to absorb smoke and keep grains separate.
> 3. Fluff with a fork, add a squeeze of lemon, and serve.

**Length:** 253 characters (gate: 1-280 characters total, exactly three numbered steps).

## Why it wins

Each step solves one failure in order: never stirring keeps charred grains out, bread under a damp towel absorbs the smoke without steaming the rice soggy, and a fork-fluff with lemon restores separate grains and a fresh finish. Nothing needs special equipment.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-burnt-rice node main.ts
cat /tmp/test-burnt-rice/entry.txt
```

`main.ts` (Node 22+, standard library only) validates the entry against the gate, writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), then reads it back and verifies it matches exactly.
