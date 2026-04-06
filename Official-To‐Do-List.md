Welcome.

This page tracks the remaining technical tasks for the forgottenserver-downgrade-1.8-8.60 project.
Tasks are organized by priority and type. Some entries have keywords that describe the scope of work expected.

Keywords
Refactor — making changes within a given system, often changing how internals work

Modernize — updating old C++ patterns to modern C++17 equivalents

Fix — correcting a confirmed bug or unsafe behavior

Cleanup — removing dead code, manual deletes, or unmanaged allocations

Milestone — a goal that contains many smaller tasks and represents a significant achievement

Requires — this task depends on another task being completed first (noted with >> TaskName)

To-Do Main Goals
Based on the Smart Pointer Audit performed on the full src/ directory (~217 files, ~773 raw pointers analyzed).
The codebase already has 388 smart pointers implemented. ~65 points still need modernization.

🔴 Phase 1 — Creature Dangling References (CRITICAL)
Keywords: Modernize, Fix, Refactor
Files: creature.h, creature.cpp, protocolgame.h, protocolgame.cpp
Impact: Eliminates crash-inducing dangling pointer references

 Convert Creature* attackedCreature → std::weak_ptr<Creature>

 Convert Creature* followCreature → std::weak_ptr<Creature>

 Convert Creature* master → std::weak_ptr<Creature> (cycle risk)

 Convert std::list<Creature*> summons → std::vector<std::shared_ptr<Creature>>

 Add std::enable_shared_from_this<Creature> to Creature base class

 Convert Player* player in protocolgame.h → std::weak_ptr<Player>

 Add .lock() checks in all methods that use the above pointers

🔴 Phase 2 — Lua Userdata Manual Deletes (CRITICAL LEAK)
Keywords: Fix, Cleanup, Modernize
Files: lua*.cpp (11 files)
Impact: Eliminates 11 confirmed manual delete calls — memory leak risks

## Smaller Changes

- Add augments, weapons and armor contain a spell enhancer; imbuing them grants a random enhancer and increases the damage or can grant life, mana, or cooldown of said spell.
https://tibia.fandom.com/wiki/Augments
- Implementation of NPC Revscripts, for easier scripting.
- Adding a Bounty system (Task or Hunted) allows players to accept tasks to earn rewards or place hunting contracts with other players. The higher your rank, the higher the bounty on your head. Players can wager items or money on hunting down specific players.