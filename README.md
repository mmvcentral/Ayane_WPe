# Ayane WP (Ayane_WPe)

## Character Introduction

**Ayane** is a M.U.G.E.N character port based on the Dead or Alive (DOA) series protagonist of the same name. She is a skilled ninja and one of the most recognizable fighters from the DOA franchise.

### Original Creator
- **Author:** Akkin
- **Version:** 1.4
- **Release Date:** January 9, 2011

### Character Storyline
Ayane is a kunoichi (female ninja) from the Mugen Tenshin clan. She is the illegitimate daughter of the clan's leader, Raidou, and was raised by her aunt Ayame. Ayane possesses a cursed purple birthmark and has trained in the ninja arts since childhood. Her fighting style combines traditional ninjutsu with acrobatic techniques, making her a formidable opponent. She is known for her speed, agility, and powerful strikes that can overwhelm opponents with relentless pressure.

### Character Features
- **Control Scheme:** KOF-style (4 buttons: ABCD, 6 buttons with XY)
- **Power System:** Power charge system (hold Z to charge); max power 3000
- **AI:** Built-in AI with 60+ behavior patterns
- **Special:** KasumiWP-specific intro when facing Kasumi
- **Compatibility:** 4218/4218-style character slots; may conflict with other characters using same slot

---

## File Index

| Document | Description |
|----------|-------------|
| [docs/TRANSLATION.md](docs/TRANSLATION.md) | Japanese-to-English translation table for all source file comments |
| [docs/log.md](docs/log.md) | Creator changelog and development history |

---

## System Architecture Analysis

### Fight Mode Overview

Ayane WP uses a **4-button + 2 special** layout compatible with KOF-style controls:
- **x** = Light Punch (A)
- **y** = Strong Punch (B)
- **a** = Light Kick (C)
- **b** = Strong Kick (D)
- **z** = Power charge (hold to charge)
- **c** = Turn (forward/back)

### State Type Architecture

| Type | Code | Description |
|------|------|-------------|
| S | Standing | Ground-based standing states |
| C | Crouching | Low crouch states |
| A | Air | Aerial states |
| L | Lying | Knockdown/lying states |

### Core State Flow (from AyaneWP_common.cns)

| State | Name | Purpose |
|-------|------|---------|
| 0 | Stand | Idle standing |
| 10-12 | Crouch transitions | Stand↔Crouch |
| 20-21 | Walk | Forward/backward walk |
| 40 | Jump Start | Initial jump |
| 45 | Air Jump | Double jump |
| 50-52 | Jump states | Air, landing |
| 60 | Jump Run Fwd | Jump forward dash |
| 65 | Jump Run Back | Jump back dash |
| 100 | Run Fwd | Forward run |
| 105-106 | Run Back | Backward run (air→land) |
| 107 | Facing Run | Run while facing |
| 110-115 | Run Up/Down | Z-axis movement |
| 120-155 | Guard states | Guard start, guard, guard hit |
| 170-175 | End states | Lose, draw |
| 190-192 | Intro | Pre-round intro |
| 5000-5210 | Hit states | Hit shake, slide, air, bounce, recover |

### Character-Specific States (from AyaneWP.cns)

#### Normal Attacks
| State | Animation | Attack |
|-------|-----------|--------|
| 200 | Stand Light Kick | 5A |
| 202 | Stand Light Kick (PP) | 5A→5A |
| 203 | Facing Light Punch | 6P |
| 204 | 6 Strong Punch | 6Y |
| 205 | Facing PP | 6PP |
| 206 | Facing Strong Punch | 6Y |
| 208 | Taunt | 4Y |
| 210 | Stand Strong Punch | 5Y |
| 215 | 4 Strong Punch | 4Y |
| 230 | Stand Light Kick | 5A |
| 240 | Stand Strong Kick | 5B |
| 245 | Facing Strong Kick | 6B |
| 400 | Crouch Light Punch | 2X |
| 410 | Crouch Strong Punch | 2Y |
| 430 | Crouch Light Kick | 2A |
| 440 | Crouch Strong Kick | 2B |
| 500 | Crouch Sweep | 2A+B |
| 520 | Sweep recovery | 2A+B follow-up |
| 525 | Sweep recovery | 2A+B follow-up |
| 570 | Standing Sweep | FF X |
| 590 | Run Strong Kick | FF B |
| 595 | Run Strong Kick | FF B |
| 600 | Jump Light Punch | j.X |
| 610 | Jump Strong Punch | j.Y |
| 630 | Jump Light Kick | j.A |
| 640 | Jump Strong Kick | j.B |

#### Special Moves
| State | Command | Skill |
|-------|---------|-------|
| 800 | Grab | 6 or 4Y |
| 810 | Grab holding | Grab hold |
| 820 | Grab thrown | Grab thrown |
| 900 | Reversal Hold (ground) | 22X |
| 905 | Reversal Hold (air) | 22Y |
| 910 | Reversal Hold hold | 22 hold |
| 915 | Reversal Hold | 22 |
| 920 | Reversal Hold throw | 22 throw |
| 921 | Reversal Hold throw | 22 throw |
| 930 | Reversal Hold throw | 22 throw |
| 1000 | Triple KF Palm (light) | 236A/B |
| 1001 | Triple KF Palm recovery | 236 recovery |
| 1010 | 4 Strong Punch (air) | 214A/B |
| 1025-1028 | Triple KF Palm (miss) | 236 miss |
| 1050-1061 | Light Reversal (facing) | 214A/B facing |
| 1100-1111 | Strong Reversal (crouch) | 214A/B crouch |
| 1200 | Grab Throw | 41236Y |
| 1210 | Grab Throw hold | 41236Y hold |
| 1220 | Grab Throw thrown | 41236Y thrown |
| 1250 | Kung Fu Throw | 63214Y |
| 1251 | Kung Fu Throw | 63214Y |
| 1260 | Kung Fu Throw thrown | 63214Y thrown |
| 1300 | New Rising (light) | 623X |
| 1310 | New Rising (strong) | 623Y |
| 1350 | Throw startup | Throw |
| 1351 | Throw startup | Throw |
| 3000-3002 | Triple KF Palm (super) | 236236A/B |
| 3100 | Ayane Rage (super) | 236236X+Y |
| 3110-3126 | Ayane Rage follow | Super follow |
| 3150-3155 | Ayane Rage hit | Super hit |
| 3200-3220 | Grab Throw (super) | 632146Y |
| 3500-3511 | Crouch Throw | Various |
| 3674 | Special | Special |
| 2000-2001 | Power Charge | hold Z |

#### AI States
| State | Purpose |
|-------|---------|
| 9999 | AI controller helper |
| 9021 | Facing controller |

### Animation Counterpart Mapping

| Animation | Action | State |
|-----------|--------|-------|
| 0 | Stand | 0 |
| 2 | Facing Stand | 2 |
| 5-6 | Turn | 1, 5, 6 |
| 10-15 | Crouch transitions | 10-15 |
| 20-22 | Walk | 20-22 |
| 40-47 | Jump | 40-52 |
| 60 | Jump Run Fwd | 60 |
| 65 | Jump Run Back | 65 |
| 100 | Run Fwd | 100 |
| 105-107 | Run Back | 105-107 |
| 120-142 | Guard | 120-155 |
| 170-181 | End/Intro | 170-192 |
| 195 | Taunt | 195 |
| 200-245 | Stand attacks | 200-245 |
| 400-441 | Crouch attacks | 400-441 |
| 500-570 | Sweep | 500-570 |
| 600-640 | Jump attacks | 600-640 |
| 800-822 | Grab | 800-822 |
| 900-920 | Reversal Hold | 900-920 |
| 1000-1260 | Specials | 1000-1260 |
| 1300-1351 | New Rising/Throw | 1300-1351 |
| 2000 | Power Charge | 2000 |
| 25030-25160 | KO (death) | 5050-5150 |

### Variable Usage (Key Variables)

| Variable | Purpose |
|----------|---------|
| var(41) | Facing state (0=back, 1=facing, 2=attack) |
| var(42-48) | Combo chain flags |
| var(49) | Reversal hold state |
| var(50) | Air jump flag |
| var(51) | AI on/off |
| var(53) | AI random |
| var(24) | KO mode |
| var(25) | KO display flag |

### Configuration (config.cns)
- **var(25)** = 0: KO display off
- **var(25)** = 1: KO display on

### Power System (power.cns)
- State 2000: Power charge (hold Z)
- Max power: 3000
- Cancel conditions: Release Z, power max, random, guard distance, button press

---

## License

**Creative Circle License**

This character is an edition/derivative work from the original author Akkin. The original creator has stated that derivative works of this character are permitted. All rights to the Dead or Alive franchise and character belong to Koei Tecmo / Team Ninja. This M.U.G.E.N adaptation is for non-commercial use. Please respect the original creator's work and do not redistribute without appropriate attribution and permission.
