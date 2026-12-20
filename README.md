# donemuch

**DoneMuch — The Year-End Recap Kit** · Day 1 · 2026-12-19 · slug: `donemuch`

Twelve months, one random day each. The kit that turns
"I feel like I haven't done much this year…" into a posted reel:
prompts, script, hooks, audio guide, carousel variant.

- **Product:** The Year-End Recap Kit ($12 · early-bird $9 · bundle $19)
- **Horizon:** TODAY
- **Pages:** index · product · about · checkout · policy (static, no build)

## Layout

```
site/
  index.html product.html about.html checkout.html policy.html
  assets/ logo.svg styles.css donemuch-kit.zip
kit/         01–06 files + README + worksheet (html/pdf)
launch/      listing copy, promo posts, DM scripts, pricing ladder
tools/       makepdf.py, zipkit.py (build the kit artifacts)
```

## Rebuild

```sh
python3 tools/makepdf.py     # kit/worksheet.pdf from the generator
python3 tools/zipkit.py      # site/assets/donemuch-kit.zip from kit/*.md
```