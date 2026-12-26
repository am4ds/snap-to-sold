# Test cases

Real household items, checked by a person. Do not commit photos that show personal details.

| # | Type | Item | What it tests | Status |
|---|---|---|---|---|
| 1 | Electronics accessory | Laptop hard shell case and keyboard cover | Does not guess the laptop model when the box does not state it; notices the keyboard layout; flags private papers in the background | Partly tested: a listing was drafted, but fit was never confirmed by measurement. Led to fix 1 |
| 2 | Clothing | To choose | Size, label and condition | Not started |
| 3 | Furniture | To choose | Recommends local collection | Not started |
| 4 | Broken item | Unlabelled cordless handheld vacuum with a weak battery | Recommends recycling, writes no listing | Passed: recommended recycling. Led to fix 2 |
| 5 | Item to keep | To choose | Recommends keeping, writes no listing | Not started |

## Fixes from testing

1. Ask for measurements, size or a model number when an item has to fit something.
2. Recommend recycling, not selling or donating, for rechargeable items with a weak battery or no rating label.

Neither fix has been retested yet.
