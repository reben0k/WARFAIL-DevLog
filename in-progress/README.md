# Work in Progress

This is where I share what I'm currently working on. Some of these ideas will make it into the game, others will probably change along the way.

[← Back to the development log](../README.md)

## Desolator — Finding the right weapon

Generating a 3D model turned out to be only the beginning.

I was happy with the hull, but the weapon didn't quite match the way the unit was supposed to attack. Instead of generating the entire model again, I started working on the weapon separately.

![Desolator original model](../screenshots/desolator-original.png)

I kept the same hull and compared three different turret designs.

![Desolator turret comparison](../screenshots/desolator-comparison.png)

I'm also learning how much detail I can remove without making the model look noticeably worse on a phone.

[Early concept](../screenshots/desolator-concept.png) · [Weapon reference](../screenshots/desolator-weapon.png)

---

## Cerberus — Retractable weapons

I wanted the guns to come out of the sides of the body instead of sitting on top of it.

The difficult part was explaining exactly how the mechanism should move and where the weapons should fit when folded.

### Retracted

![Cerberus with retracted weapons](../screenshots/cerberus-stowed.png)

### Deployed

![Cerberus with deployed weapons](../screenshots/cerberus-deployed.png)

Using separate references for both positions made it easier to explain what I wanted and check whether the mechanism made sense.

[Original model](../screenshots/cerberus-original.png) · [Weapon mount](../screenshots/cerberus-mount.png)

---

## Weapons and visual effects

I want each weapon to have its own visual identity.

A missile, a laser and a physical collision should be easy to tell apart, even when several units are attacking at the same time.

These are some of my recent Blender tests.

![Weapon and impact tests](../videos/warfail-impact.gif)

I'm still working on how these effects will look and perform on mobile devices.

---

## What I'm learning

- How to give AI more precise instructions using visual references.
- How to work on individual parts without rebuilding an entire model.
- How to balance visual detail and mobile performance.
- How to document mistakes so I don't keep repeating them.

[Development history](../versions/) · [Screenshots](../screenshots/) · [Back to the development log](../README.md)
