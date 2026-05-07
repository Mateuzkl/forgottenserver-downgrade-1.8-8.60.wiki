<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0221,40:2d0b6e,70:5b1fa8,100:8b5cf6&height=240&section=header&text=%E2%9A%94%EF%B8%8F%20Documentation%20Wiki&fontSize=52&fontColor=ffffff&fontAlignY=40&desc=TFS%201.8%20Downgrade%20%7C%20Protocol%208.60&descAlignY=62&descSize=17&animation=fadeIn" />
</p>

## 🚀 Welcome to the Official Wiki

This wiki is the central hub for all technical documentation, tutorials, and development tracking for the **TFS 1.8 Downgrade (8.60)** project.

---

### 🗺️ Navigation Hub

<div align="center">

| 📚 Tutorials | 🧠 Development | 🔗 External |
| :--- | :--- | :--- |
| [🗺️ Map Conversion (ServerID → ClientID)](Map-Conversion-Tutorial-‐-ServerID-to-ClientID) | [📝 Official To-Do List](Official-To‐Do-List) | [📦 Source Code](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60) |
| [🇧🇷 Conversão de Mapa (ServerID → ClientID)](📋-Tutorial-de-Conversão-de-Mapa-‐-ServerID-para-ClientID) | [🐛 Technical Audit](Official-To‐Do-List#-smart-pointer-audit) | [⬇️ RME ClientID](https://github.com/Mateuzkl/RME-CLIENTID) |
| [🗺️ Importing Any Map to RME 8.60](Importing-Canary-Crystal-Maps-to-RME-8.60) | [📊 Codebase State](Official-To‐Do-List#-codebase-state) | [📱 Client Updater](https://github.com/Mateuzkl/Client_Mout_Updater) |
| [🇧🇷 Importar Qualquer Mapa para RME 8.60](🗺️-Importando-Mapas-Canary-Crystal-para-RME-8.60) | | |
| [📜 RevScript System Guide](RevScript-System-Complete-Guide) | | |
| [🇧🇷 Guia Sistema RevScript](📜-Sistema-RevScript-Guia-Completo) | | |
| [🇬🇧 NPC RevScript System](Complete-Tutorial-‐-RevScript-System-for-NPCs) | | |
| [🇧🇷 Tutorial NPCs (PT-BR)](📚-Tutorial-Completo-‐-NPCs-RevScript-System) | | |
| [Final Smart Pointer + Crystal NPC Audit](Final-Smart-Pointer-and-Crystal-NPC-Audit) | [Auditoria Final Smart Pointer + NPC Crystal](Auditoria-Final-Smart-Pointer-e-NPC-Crystal) | |

</div>

---

### 🧬 Project Overview

This is a **custom modified version** of The Forgotten Server, downgraded to protocol **8.60** but running on the modern **TFS 1.8** engine. It includes numerous exclusive systems and improvements not found in any standard TFS fork.

> [!TIP]
> Use the **Sidebar** on the right (or bottom on mobile) to quickly navigate between pages.

---

<div align="center">
  <h3>✨ Top Tier Features</h3>
</div>

- **ClientID Only**: No more ServerID/ClientID mismatches.
- **Smart Pointer Audit**: Fully RAII compliant for maximum stability.
- **Crystal NPC Compatibility**: RevScript NPC folders, renamed folders, and subfolders under `data/npc/` load automatically, except `lib/`.
- **Definitive Valgrind Workflow**: `tools/run-valgrind.sh` runs the full memcheck profile and writes `valgrind-definitive.log`.
- **Modern Lua**: Powered by Lua 5.4.
- **Custom Forge System**: Advanced item progression.
- **AutoLoot & Reward Chests**: Built-in high-performance systems.

---
