Embered Tales v2 — Free Solo D&D 5e Browser App
A complete solo tabletop RPG experience in a single HTML file. No install, no account, no subscription. Open it in your browser and play.

The Oracle (AI Dungeon Master)
Multi-provider AI support — works with Anthropic (Claude), OpenAI (GPT-4o), Google Gemini, and Groq (free tier available)
Offline fallback — a built-in procedural narrator runs without any API key so you can always play
Living context — the DM remembers your campaign through an automatic summarization system that compresses old sessions into a running memory, preventing context overflow on long campaigns
Auto roll resolution — when the DM asks for a check, roll it and the result is instantly sent back so the DM responds without any extra steps
Tone & creativity controls — set creativity from Grounded to Wild & Surprising; tone from Grim Dark to High Adventure; combat frequency from Rare to Relentless
Character Creation
Full D&D 5e mechanics — ability scores via 4d6 drop lowest or standard array, racial ASI bonuses applied automatically
10 classes — Fighter, Rogue, Wizard, Cleric, Ranger, Paladin, Bard, Druid, Monk, Warlock — each with hit dice, saving throw proficiencies, armor/weapon proficiencies, and Level 1 features
12+ backgrounds — each with skill proficiencies, languages, equipment, and a background feature
Racial traits — all PHB races with speed, trait features, and language grants
Custom races, classes, backgrounds, and tones — define your own and they merge with the built-ins
Language picker — shows exactly how many language slots your race and background give you, with a pill-selector for standard D&D languages
Skill proficiency picker — class-limited choices shown with checkboxes; background skills auto-applied
Starting equipment picker — class option groups (e.g. chain mail vs leather + longbow), background keepsake items, and up to 3 personal custom items
Personality, ideals, bonds, flaws fields
AI-generated portrait — generate a character portrait at creation using your image provider of choice
Backstory & Campaign Setup
Campaign name and opening hook — full freeform backstory text
Automatic backstory parsing — when the adventure begins, the AI reads your hook and automatically populates your NPC list (with correct relationships — ally, hostile, deceased), World Codex lore entries, and starting inventory items from named characters and objects in your backstory
Re-parse backstory at any time via the Manual Actions menu
The Game Screen
Split-pane layout — scrolling narrative log on the left, tabbed sidebar on the right
Edit & resend — edit any of your own messages and resend; the DM replies to the revised version
Edit DM narration — correct or adjust any DM reply in-place
Delete any message — player, DM, or system entries
Auto NPC & item detection — when the DM narrates you meeting someone or receiving something, it's automatically added to your NPC list and inventory
AI state updates — the DM can update quests, NPCs, gold, HP, XP, conditions, and map locations automatically through a hidden JSON block in its reply
Manual Actions (🛠 Button)
Take direct control without breaking immersion — every action notifies the DM so the story stays consistent:

Add / remove NPCs (with name, role, relationship)
Add / remove inventory items
Add / remove quests
Add lore entries to the World Codex
Apply healing or damage to HP
Re-parse backstory NPCs & lore
Character Sheet (Live)
All 6 ability scores with modifiers
Saving throws with proficiency marks
Full skill list with modifiers, proficiency dots, and expertise double-proficiency
Passive Perception, Passive Insight, Passive Investigation
Senses block — Darkvision and other racial senses
HP bar with current / max / temp HP, hit dice tracking
Conditions display (Poisoned, Frightened, etc.)
AC, Speed, Initiative, Proficiency Bonus
Class features and racial traits fully listed
Languages and tool proficiencies
Guild memberships
XP tracker — milestone or XP-based, with level indicator
Inventory (Pack)
Equipped / unequipped split — clearly separated sections
Colored type badges — weapon, armor, tool, magic, consumable, misc
Quantity tracking with + / − buttons
Per-item art generation — ✦ Art button on every item opens a prompt editor; generate custom art for any item
Assign art from gallery — pick any previously generated image and assign it to an item
Item thumbnails displayed inline once art exists
Gold tracking with quick adjustment
NPC Roster
Relationship tags — Ally, Neutral, Hostile, Deceased (with correct styling per tag)
NPC portrait — click ✦ Art to open a prompt editor pre-filled with the NPC's name, role, and notes; edit before generating
Assign existing gallery art to any NPC
Portrait thumbnails shown inline
Notes field per NPC for secrets, motivations, history
Deceased NPCs shown with subdued styling (perfect for backstory characters like dead relatives)
Quest Journal
Active / Completed / Failed status per quest
Add, update, and delete quests
AI updates quest status automatically from narration
World Codex (Lore)
Collects location descriptions, historical events, factions, legends
Auto-populated from AI narration and backstory parsing
Deletable entries
Feeds back into the DM's system prompt so the world stays consistent
Dice System
Die tray with d4, d6, d8, d10, d12, d20, d100
Advantage / Disadvantage rolls
Custom roll syntax — /roll 3d8+2, /roll advantage
Ability check shortcuts — click any ability for a quick roll with your modifier
Critical / Fumble detection with visual effects
Roll log — recent rolls fed into the DM's system prompt so results are honoured
Combat Tracker
Initiative order tracking with auto-sort
HP and AC per combatant, damage and healing buttons
Conditions per combatant
Death saves — three successes/failures, natural 20 revives at 1 HP, natural 1 counts double
Enemy attack roller built in
Add combatants mid-combat
Generate a monster from the Forge and add directly to combat
End combat sends a context message to the DM
World Map
Interactive SVG map — pan (drag), zoom (scroll wheel or buttons), reset view
Click to place locations — name and type any spot
Travel to locations — clicking a node travels there and triggers a DM narration
Fog of war — undiscovered locations shown as dashed mystery nodes, revealed on travel
Auto-generated region or dungeon maps — AI names and describes locations based on your specific campaign backstory, lore, NPCs, world type, and tone; the first location is inferred from your backstory starting point
Manage places — remove any location; connections update automatically
The Forge (Generator)
6 generator types — NPC, Building, Area/Settlement, Item, Monster, Quest
Additional context field — paste extra detail before generating (e.g. "lives in the Thornwood, connected to the missing merchant")
Edit generated results — every field is editable before saving to campaign
Save to campaign — one click adds generated content to NPCs, inventory, Codex, Bestiary, or quest journal
Art generation for any result — with a pre-filled prompt you can edit
Monster → Combat — send any generated monster directly into the combat tracker
Reroll any result with one click
Image Generation
4 image providers — OpenAI (DALL-E 3), Google Gemini / Imagen, Pollinations.ai (free, no key needed), Custom Stable Diffusion endpoint (A1111 compatible)
8 art styles — Dark Fantasy, High Fantasy, Oil Painting, Realistic, Anime, Pixel Art, 3D Miniature (Painted), 3D Miniature (Unpainted/Grey Resin)
Scene art — paint the current scene from the last DM narration
Character portrait — at creation or in-game from the sheet
NPC portraits — with custom editable prompt
Item art — with custom editable prompt
Forge art — for any generated NPC, building, area, item, or monster
Gallery — all generated art stored in IndexedDB, persists across sessions
Assign any gallery image to any NPC or item
Download images individually from the gallery
Save & Load
Multiple campaign slots in LocalStorage — create and juggle different campaigns
Auto-save on every action, save on unload
JSON export — full campaign state as a portable .json file
JSON import — restore any exported campaign
Chronicle export — exports the full play log as a formatted Markdown file for sharing or archiving
Character Export & Import
Export character sheet — generates a formatted .md file including: character stats, skills, saving throws, features, languages, equipment (class gear, background equipment, chosen options, personal items), personality, campaign name, and opening hook
Embedded JSON in the export for perfect lossless reimport
Import character — load a previously exported sheet back into character creation; all fields, gear choices, campaign name, and hook are restored
Technical
Zero dependencies — one self-contained HTML file, ~1,700 lines
No server, no account, no install — open in any modern browser
Works offline — offline narrator + full UI with no internet
LocalStorage + IndexedDB — campaigns and images persist in the browser
Mobile-friendly layout — responsive grid collapses for smaller screens
Parchment aesthetic — handcrafted CSS with Cinzel/EB Garamond fonts, candlelight colour palette, animated die faces
Free to use. Open the file, add an API key if you want a real AI DM, and play.
