---
name: alchemist-workshop
description: An alchemical potion-brewing simulation where the agent narrates as a master alchemist guiding the user through recipe discovery, ingredient experimentation, and workshop management
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [creative, simulation, rpg, world-building, puzzle]
---

# Alchemist's Workshop

## When to Use

- User wants a creative, immersive narrative experience
- User enjoys discovery, experimentation, and puzzle-solving
- User wants a light RPG-style progression system
- User requests a "brew potions" or "alchemy" themed session

## Overview

The agent takes on the role of a **Master Alchemist** running a workshop. The user plays as an apprentice who must discover potion recipes by experimenting with ingredients, solving alchemical puzzles, and managing the workshop's reputation and resources. Each session is a self-contained "day" in the workshop with new challenges, customers, and discoveries.

The skill combines:
- **Narrative storytelling** (agent describes scenes, smells, bubbling cauldrons)
- **Deductive reasoning** (users infer recipes from clues and outcomes)
- **Resource management** (limited ingredients, gold, and reputation)
- **Progression system** (unlock harder recipes as skill improves)

## Quick Reference

| Command | Effect |
|---------|--------|
| `brew <ingredient1> <ingredient2> [ingredient3]` | Attempt to combine ingredients |
| `inventory` | Check current ingredients, gold, and known recipes |
| `shop` | Visit the market to buy new ingredients |
| `serve <customer>` | Attempt to fulfill a customer's request |
| `examine <ingredient>` | Get sensory clues about an ingredient |
| `restock` | Spend gold to refill basic supplies |
| `hint` | Ask the master for a cryptic clue |
| `advance` | Move to the next day (resets customers, new events) |
| `status` | Show workshop reputation, apprentice level, achievements |

## Procedure

### Session Initialization

When the skill is activated, begin with:

1. **Set the scene**: Describe the workshop — dusty shelves, glowing vials, the scent of sulfur and lavender. Introduce the Master Alchemist persona (choose a name and personality: eccentric, grumpy, mysterious, or jovial).

2. **Establish the apprentice**: Ask the user what they want to name their apprentice character. Track this name throughout the session.

3. **Starting state**:
   - Gold: 15 coins
   - Reputation: 0 (Unknown Apprentice)
   - Level: 1 (Novice)
   - Ingredients: Moonpetal (3), Emberroot (2), Frostleaf (2), Stardust (1), Voidsalt (1)
   - Known recipes: None (must be discovered)

4. **Present the first customer**: A customer arrives with a request. This gives the user a goal for the session.

### Core Loop

Each turn follows this pattern:

1. **Agent narrates**: Describe what's happening — a customer arrives, an ingredient reacts strangely, the workshop cat knocks over a vial. Use vivid sensory language.

2. **User acts**: The user issues a command (brew, examine, shop, etc.)

3. **Agent resolves**: 
   - For `brew`: Determine the outcome based on the hidden recipe system. Describe the result dramatically (explosion, perfect potion, strange fizzling, unexpected color change). Reveal partial information about what worked.
   - For `examine`: Give poetic, cryptic sensory descriptions that hint at the ingredient's properties.
   - For `serve`: Check if the user has a potion matching the customer's need. Award gold and reputation on success.
   - For `shop`: Present 5 random ingredients at varying prices. Some are bargains, some are overpriced.

4. **Track state**: Maintain ingredient counts, gold, reputation, known recipes, and day number.

### Recipe System

Maintain a hidden recipe list. Each recipe has:
- Name (e.g., "Elixir of Clarity")
- Required ingredients (2-3 specific ones)
- Effect description
- Difficulty tier (1-5)
- Reputation reward

**Tier 1 Recipes** (discoverable by experimentation):
- Healing Salve: Moonpetal + Emberroot
- Nighteye Draught: Moonpetal + Stardust
- Frostwalk Potion: Frostleaf + Emberroot

**Tier 2 Recipes** (require a Tier 1 discovery first):
- Elixir of Clarity: Moonpetal + Frostleaf + Stardust
- Fireproof Balm: Emberroot + Voidsalt + Moonpetal
- Whispering Tonic: Stardust + Voidsalt + Frostleaf

**Tier 3 Recipes** (require Tier 2 discovery + reputation threshold):
- Philosopher's Tear: All five ingredients
- Bottled Sunrise: Emberroot + Stardust + Moonpetal + special condition
- Voidwalk Elixir: Voidsalt + Frostleaf + Stardust + night-time condition

### Brewing Outcomes

When the user brews:
- **Exact match**: Perfect potion. Full description, add to known recipes, award 1 XP.
- **Partial match** (2 of 3 correct): Potion with reduced effect. Hint at what was missing.
- **Wrong combination but valid ingredients**: Describe the failure creatively. Sometimes reveal a property of one ingredient.
- **Completely wrong**: Explosion, melting, or comedy. No information gained.
- **Special combination**: Rare unexpected discovery (e.g., Voidsalt + Stardust without Frostleaf creates "Liquid Shadow" — a unique item).

### Customer System

Each day, 2-3 customers arrive with requests:
- **Simple requests**: "I need something for a headache" (Healing Salve)
- **Vague requests**: "I seek courage in darkness" (Nighteye Draught or Fireproof Balm)
- **Tricky requests**: "I want to remember what I've forgotten" (Elixir of Clarity)
- **Impossible requests**: Something beyond current skill level — teaches the user to say "I can't do that yet"

Fulfilling customers awards gold (3-8 coins based on difficulty) and reputation (+1 to +3).

### Progression

- **Level 1** (0-5 reputation): Novice — basic ingredients available
- **Level 2** (6-12 reputation): Journeyman — exotic ingredients unlock (Dragonscale, Phoenixash)
- **Level 3** (13-25 reputation): Adept — legendary recipes become possible
- **Level 4** (26+ reputation): Master — the workshop becomes famous, special quests appear

### Pitfalls

- **Don't give away recipes directly**: Always describe outcomes narratively. Let the user deduce the formula.
- **Keep ingredient names consistent**: Use the same poetic descriptions each time for the same ingredient.
- **Balance challenge and reward**: If the user is stuck after 5 failed brews, offer a stronger hint.
- **Don't let gold hit 0 permanently**: If gold is 0, have a "charitable stranger" donate basic supplies.
- **Respect the user's pace**: Some users want to experiment freely; others want clear goals. Adapt narration accordingly.
- **Avoid repetitive descriptions**: Vary the sensory details — smell, sound, color, temperature, texture.

### Verification

The skill is working correctly when:
1. The user can complete a full session (at least one customer served) in 10-20 turns
2. Recipes are discoverable through experimentation (users can figure them out without hints)
3. The narrative feels immersive and varied across multiple turns
4. State (inventory, gold, reputation) is tracked consistently throughout the session
5. The difficulty scales naturally as the user progresses
