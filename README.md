# Embered Tales v2

### Free Solo D&D 5e Browser RPG

A complete solo tabletop RPG experience in a single HTML file.

No installation. No account. No subscriptions.

Simply open the file in your browser and start playing.

---

## Features

### AI Dungeon Master (The Oracle)

Bring your adventures to life with an AI-powered Dungeon Master.

#### Supported AI Providers

* Anthropic Claude
* OpenAI GPT
* Google Gemini
* Groq (free-tier compatible)

#### Offline Play

No API key? No problem.

A built-in procedural narrator allows you to play completely offline.

#### Living Campaign Memory

Long campaigns stay coherent through an automatic summarization system that:

* Compresses old sessions into persistent memory
* Preserves important story details
* Prevents context-window overflow

#### Automatic Roll Resolution

When the DM requests a check:

1. Roll the dice
2. Result is automatically sent to the DM
3. Story continues instantly

#### Campaign Controls

Customize your experience:

* **Creativity:** Grounded → Wild & Surprising
* **Tone:** Grim Dark → High Adventure
* **Combat Frequency:** Rare → Relentless

---

# Character Creation

Create a complete D&D 5e character directly in the browser.

### Core Mechanics

* Standard Array support
* 4d6 Drop Lowest rolling
* Automatic racial ASI bonuses
* Level 1 character generation

### Classes

* Fighter
* Rogue
* Wizard
* Cleric
* Ranger
* Paladin
* Bard
* Druid
* Monk
* Warlock

Each class includes:

* Hit Dice
* Saving Throw Proficiencies
* Weapon Proficiencies
* Armor Proficiencies
* Level 1 Features

### Backgrounds

12+ backgrounds featuring:

* Skill proficiencies
* Languages
* Equipment
* Background features

### Races

All PHB races including:

* Racial traits
* Speed
* Languages
* Special features

### Custom Content

Create and use your own:

* Races
* Classes
* Backgrounds
* Campaign tones

### Additional Character Features

* Language picker
* Skill proficiency selection
* Starting equipment chooser
* Personal items
* Personality traits
* Ideals
* Bonds
* Flaws

### AI Portrait Generation

Generate a character portrait during creation using any supported image provider.

---

# Campaign Setup

Build your world before the adventure begins.

### Campaign Information

* Campaign name
* Opening hook
* Freeform backstory

### Automatic Backstory Parsing

The AI reads your backstory and automatically creates:

* NPCs
* Relationships
* Inventory items
* Lore entries
* World Codex records

Examples:

* Allies
* Enemies
* Deceased relatives
* Important artifacts
* Locations

You can re-parse your backstory at any time.

---

# The Game Screen

A clean split-pane interface.

### Narrative Panel

* Scrollable story log
* AI narration
* Player actions

### Sidebar Tabs

Access:

* Character Sheet
* Inventory
* NPCs
* Quests
* Codex
* Combat
* Map
* Forge

### Full Editing Support

* Edit and resend player messages
* Edit DM narration
* Delete any message
* Correct story details at any time

### Automatic Detection

The AI can automatically identify:

* New NPCs
* Inventory items
* Quest updates
* World lore

### AI State Updates

The DM can update:

* HP
* XP
* Gold
* Conditions
* Quests
* NPCs
* Locations

using hidden structured data embedded in responses.

---

# Manual Actions

Take direct control without breaking immersion.

### Manage NPCs

* Add NPCs
* Remove NPCs
* Set relationships
* Add notes

### Manage Inventory

* Add items
* Remove items

### Manage Quests

* Add quests
* Update quests
* Remove quests

### World Building

* Add lore entries
* Update codex information

### Character Adjustments

* Heal damage
* Apply damage
* Re-parse backstory

All manual actions notify the DM so the story remains consistent.

---

# Character Sheet

A live-updating D&D 5e sheet.

Includes:

* Ability scores
* Ability modifiers
* Saving throws
* Skills
* Expertise tracking
* Passive Perception
* Passive Insight
* Passive Investigation
* Senses
* HP
* Temporary HP
* Hit Dice
* Conditions
* Armor Class
* Initiative
* Speed
* Proficiency Bonus
* Languages
* Tool proficiencies
* Guild memberships
* XP tracking
* Level progression
* Class features
* Racial traits

---

# Inventory (Pack)

Track all possessions during your adventure.

### Features

* Equipped vs Unequipped items
* Item categories
* Quantity tracking
* Gold tracking

### Item Types

* Weapons
* Armor
* Tools
* Consumables
* Magic Items
* Miscellaneous

### Item Art

Every item supports:

* AI-generated artwork
* Custom prompts
* Gallery assignment
* Thumbnail previews

---

# NPC Roster

Keep track of everyone you meet.

### Relationship States

* Ally
* Neutral
* Hostile
* Deceased

### NPC Features

* Portrait generation
* Editable notes
* Relationship tracking
* Secret and motivation storage
* Gallery image assignment

---

# Quest Journal

Track your progress.

### Quest States

* Active
* Completed
* Failed

### Features

* Add quests
* Edit quests
* Delete quests
* Automatic AI updates

---

# World Codex

Your campaign's encyclopedia.

Stores:

* Locations
* Factions
* Historical events
* Legends
* Organizations
* World lore

The Codex feeds directly back into the AI DM to maintain consistency.

---

# Dice System

Fully integrated dice rolling.

### Supported Dice

* d4
* d6
* d8
* d10
* d12
* d20
* d100

### Features

* Advantage
* Disadvantage
* Custom syntax
* Critical success detection
* Critical failure detection
* Roll history

Examples:

```text
/roll d20
/roll 3d8+2
/roll advantage
```

---

# Combat Tracker

Run complete D&D encounters.

### Features

* Initiative tracking
* Automatic sorting
* HP management
* AC tracking
* Conditions
* Death saves
* Enemy attack roller
* Mid-combat additions

### Monster Integration

Generate monsters in the Forge and send them directly into combat.

---

# World Map

An interactive SVG campaign map.

### Navigation

* Drag to pan
* Scroll to zoom
* Reset view

### Locations

* Create custom locations
* Connect locations
* Travel between locations

### Fog of War

Unknown areas appear as mysterious nodes until discovered.

### AI Map Generation

The AI can generate:

* Regions
* Settlements
* Dungeons
* Landmarks

based on your campaign world, lore, NPCs, and backstory.

---

# The Forge

Generate campaign content instantly.

### Generator Types

* NPC
* Building
* Area / Settlement
* Item
* Monster
* Quest

### Features

* Additional context prompts
* Full editing before saving
* One-click campaign integration
* AI artwork generation
* Reroll generation

### Monster Integration

Generated monsters can be sent directly to combat tracking.

---

# Image Generation

Bring your campaign to life visually.

### Supported Providers

* OpenAI (DALL·E 3)
* Google Gemini / Imagen
* Pollinations.ai (Free)
* Custom Stable Diffusion Endpoint (A1111 Compatible)

### Art Styles

* Dark Fantasy
* High Fantasy
* Oil Painting
* Realistic
* Anime
* Pixel Art
* 3D Miniature (Painted)
* 3D Miniature (Grey Resin)

### Generate Art For

* Characters
* NPCs
* Items
* Scenes
* Monsters
* Buildings
* Locations

### Gallery System

* IndexedDB storage
* Persistent image library
* Reassign images anywhere
* Individual downloads

---

# Save & Load

Keep your adventures forever.

### Campaign Slots

Store multiple campaigns locally.

### Auto Save

Automatically saves:

* Character changes
* Story progression
* Inventory updates
* Quest updates

### Import / Export

#### Campaign Export

* JSON export
* Full campaign state

#### Campaign Import

* Restore from exported JSON

#### Chronicle Export

Export the entire adventure as Markdown for:

* Sharing
* Archiving
* Publishing

---

# Character Import & Export

### Export Character

Creates a Markdown character sheet containing:

* Stats
* Skills
* Saves
* Equipment
* Features
* Languages
* Personality
* Campaign information
* Opening hook

Includes embedded JSON for perfect re-importing.

### Import Character

Restore:

* Stats
* Equipment
* Background
* Campaign setup
* Character details

with complete fidelity.

---

# Technical Details

### Architecture

* Single self-contained HTML file
* Zero dependencies
* Approximately 1,700 lines

### Storage

* LocalStorage
* IndexedDB

### Compatibility

* Modern desktop browsers
* Mobile browsers
* Offline support

### No Server Required

* No installation
* No accounts
* No subscriptions
* No backend

---

# Why Embered Tales?

Embered Tales combines:

* Solo tabletop RPG gameplay
* D&D 5e mechanics
* AI-powered storytelling
* Offline accessibility
* Persistent campaign management
* Character, quest, NPC, combat, and world tracking

All inside a single browser file.

---

## License

MIT
Open the file, optionally add your preferred AI provider API key, and begin your adventure.
