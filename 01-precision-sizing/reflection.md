# Reflection — precision-sizing pass

## What changed since your first pass (00)
Not much, the parts and numbers stayed relatively close to the previous 00 lab's numbers.

## Your numbers

- Total onboard vehicle mass, W (g): 512.8 g
- Battery cell count (S): 4S (14.8V nominal, CNHL 1500mAh 130C LiPo)
- Hover thrust needed per motor, T = W / 4 (g): 512.8 g / 4 = 128.20 gf per motor
- Motor you're checking against (one of the README's 3 candidates, or your own from `00`): T-Motor Velox V2207 1750KV 4S Brushless Motor
- That motor's max thrust at a matching cell count (g), and where you found it (name + link): 1150 g (conservative 4S static max thrust benchmark with 5x4x3 tri-blade propellers; T-Motor Velox V2207 listing & 4S thrust specifications — https://www.amazon.com/Compatible-T-Motor%EF%BC%8C-1750KV-Brushless-Freestyle/dp/B0GCZB1F87)
- Margin = T / max thrust (%):128.20 gf / 1150 gf = 0.1115 (11.15%)
- Does this clear the 35% target? (yes / no, and if no, what would you
  change): Yes


## Anything still hard to pin down

*(What's still an assumption or a guess in your table, and why? It's fine
for this to be a real, unresolved list — that's the point of flagging it.)*

The frame is locked at the fixed 100 g baseline value per lab instructions, however accounting the servos and central pivot hinges, linkage horns, miniature bearings are 3D printed and/or assembled, the physical chassis could run 20–40 g heavier than the 100g assumption.
