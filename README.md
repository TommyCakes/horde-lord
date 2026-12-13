# Horde Lord

A 3D top-down "anti-survivors" incremental game. You're the villain on a warded throne, summoning hordes of minions through portals to bring down one ever-stronger hero. He tries to seal every portal so he can break your wards; when he does, you fight a last stand.

**Play:** https://tommycakes.github.io/horde-lord/

## Features

- Six minion types (ghouls, imps, bone archers, wraiths, bloaters, brutes) unlocked through pacts
- Place your own portals; Legion upgrades pack more minions into each body on the way to millions
- Skills: Frenzied gate, Bloodrage, Soul feast, plus Summon during a last stand
- Heroes return stronger with skills (Dash, Holy nova, Divine shield) and a random trait each life
- Realms with champion bosses every 10th hero; conquering one recolours the arena (ichor, lava, frost, rot, gold) and unlocks new minions (hellhounds, gargoyles, liches)
- Heroes follow a fixed difficulty schedule, level up the longer they live, and judge the threat: an unafraid hero wades in to seal your portals
- Losing (or ending a run early) earns Dread for the next attempt
- The hero builds a survivors-style loadout as he levels (spinning blades, holy water, smite, sun javelins, sacred aura, plus passives)
- Champions get a full boss entrance: drum build-up, letterbox, landing shockwave and duel ring, crown, enrage at half health, slow-motion death
- Every hero gets a name (Lord Baldwin, Armin van Hooterberg, Gwent Lam Men Ratan the Sixth…)
- Nemesis heroes: a hero who beats you returns later, tougher, with a grudge against your favourite minion; tracked in the Hall of Heroes
- Hero speech bubbles and the Kingdom Crier news ticker (lines live in the WRITING block near the top of the script)
- Quality of life: hold to keep buying, Shift/Ctrl-click bulk buys, Dread-bought auto-casters, free camera (F, WASD), up to 100× dev speed with an autoplay bot
- Dread prestige spent on a 72-node branching Dark Lord passive tree (Swarm, Plague, Bone and crossroads)
- A second prestige layer: claim the kingdom at realm 15 for Crowns and permanent Crown upgrades (incl. an auto-buying steward)
- Gentle, long-running number curves with ×1/×10/Max buying, and offline progress while you're away
- Dev controls (Dev button or ` key): souls, Dread, game speed, hero level/XP, seal portals, spawn minions, god throne
- An arena island ringed by glowing dark blue ichor and jutting rock spires
- Screen shake, slow-motion kills, corpse piles, soul wisps and synthesised sound
- Low-poly minion and hero models built in code, with waddle, facing, shadows, bloom glow, a flagstone floor and arena props (pillars, braziers, banners, bones)
- Effects menu in the panel footer to switch off glow, shadows, shake, slow motion, flashes, corpses, props or waddle (saved per browser)
- Works on mobile: tap to place, pinch to zoom, slide-up upgrade sheet

## Controls

- Keys 1–3: skills · Space: summon (last stand) · Esc: cancel · ` : dev controls · scroll or pinch: zoom

Single `index.html`, three.js r128 from cdnjs. Progress saves in the browser's localStorage.
