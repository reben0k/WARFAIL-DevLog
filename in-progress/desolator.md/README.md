# Desolator — Rebuilding the weapon

[← Work in Progress](../README.md) · [Development Log](../../README.md)

## Where I started

The original model had a hull I liked, but I wasn't happy with the weapon.

I wanted the Desolator to have a single weapon capable of firing two heat beams.

![Original Desolator](../../screenshots/desolator-original.png)

## Trying AI-generated models

My first approach was to generate a replacement using Meshy.

![Weapon concept](../../screenshots/desolator-concept.png)

Getting the general shape was relatively easy. Getting the exact proportions, mechanical details and mounting points was much harder.

I started paying more attention to the references I provided and how I described individual parts.

![Weapon reference](../../screenshots/desolator-weapon.png)

## Comparing the results

Instead of rebuilding the entire vehicle, I kept the original hull and worked on the turret separately.

![Three weapon designs and triangle count comparison](../../screenshots/desolator-comparison.png)

| Model | Weapon triangles | Total triangles |
|---|---:|---:|
| Original | 3,484 | 8,999 |
| Meshy | 1,964 | 7,479 |
| Blender rebuild | 7,472 | 12,987 |

The hull stayed unchanged at 5,515 triangles.

## How much detail is enough?

Since WARFAIL is being developed for Android, I also wanted to understand how much geometry was actually worth keeping.

I compared three versions of the rebuilt model.

- **11,979 triangles** — basic shapes and weapon opening.
- **12,987 triangles** — additional panels and mounting details.
- **14,955 triangles** — smaller fasteners and rear vents.

The differences were noticeable up close, but much harder to see from the usual battle camera distance.

For now, I've settled on roughly 13,000 triangles per unit as a working budget.

I still need to measure the actual performance impact on mobile devices.

## What I learned

One of the biggest changes in my workflow was learning to separate a model into individual parts.

If the hull is good and the weapon is wrong, I can keep the hull and work on the weapon independently.

The same applies to AI. The more precisely I describe what should change, what should move and what should stay untouched, the easier it becomes to get the result I have in mind.

---

[← Work in Progress](../README.md) · [Screenshots](../../screenshots/) · [Development Log](../../README.md)
