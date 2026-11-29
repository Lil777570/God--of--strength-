# GOD OF STRENGTH — THE LEGEND OF ISMAIL
## A Lil Star Entertainment™

An original PSP/PPSSPP 3D action-adventure project inspired by classic mythic action games. The uploaded images are the visual direction references:
- The muscular warrior on the GOD OF STRENGTH poster is the visual reference for Ismail, the playable hero.
- The gold star and black-background artwork is the A Lil Star Entertainment™ publisher/developer identity and should be used as a studio watermark / intro mark.
- The five temple thumbnails and separate temple-environment image are environment mood references.
- The demon/Babbaka and creature-combat images are enemy and boss mood references.

## Five temples / campaign order
1. Sharada — haunted stone temple, ghost soldiers, pressure plates, collapsing bridges, guardian.
2. Gidan Mariya — ruined royal sanctuary, armored brutes, hidden switches, fire corridors.
3. Gidan Shanu — underground crypt, ghosts, darkness, moving platforms and heavy monster.
4. Dorayi — cursed fortress, elite demons, spike traps, multi-stage guardian.
5. Ramin Jigawa — final volcanic temple, waves of enemies and Babbaka final boss.

The campaign target is about 10 hours of play, achieved through exploration, combat encounters, puzzles, secrets, checkpoints and boss phases. This is a design target; the current prototype is not yet a 10-hour finished campaign.

## Hero and combat
Hero: Ismail, a powerful armored warrior with a red battle cloak, gold lion ornaments and lightning-powered weapons. All character art/model assets must be original or properly licensed; the poster is a visual reference, not a rigged 3D model.

Planned weapon set: Blades of Strength (fast chained attacks), Thunder Hammer (slow heavy attacks), Battle Axe (wide area attacks), Fire Sword (burn damage), and Ultimate Power Blade (charged special).

## PSP / PPSSPP controls
- Analog stick: 360-degree movement.
- D-pad: movement fallback.
- Cross (X): jump.
- Triangle: quick attack / combo.
- Square: heavy attack.
- Circle: grab / finisher; also interact with treasure when no enemy is close.
- L trigger: guard / block.
- R trigger: special attack.
- Start: exit prototype (temporary; later replace with pause menu).

## Current prototype status
The C/PSPSDK project currently renders a 3D temple room, a block-built placeholder Ismail, a guardian, a treasure chest, five temple names and a basic progression loop. Recent update adds a pursuing guardian, close-range grab damage, and L-trigger blocking. Geometry is placeholder art: the supplied poster and reference photos have not yet been converted into animated 3D meshes, skeletons, textures or PSP-ready scene assets.

## Development milestones
1. Stable PSP build and PPSSPP boot.
2. Replace placeholder hero with a rigged Ismail model and animation set.
3. Add ghost, brute and demon enemy types with separate AI.
4. Build five distinct temple maps, traps, keys, puzzles and checkpoints.
5. Add full weapon combos, hit reactions, dodge, guard and finishers.
6. Add Babbaka multi-phase final boss and campaign save/progression.
7. Add music, voice, sound effects, intro logo, pause menu and end credits.
8. Expand and balance the campaign toward the 10-hour target.

## Technical
- Language: C
- SDK: PSPDEV / PSPSDK
- Renderer: PSP GU/GUM
- Build output: EBOOT.PBP
- Emulator target: PPSSPP
- GitHub Actions workflow: .github/workflows/build.yml
