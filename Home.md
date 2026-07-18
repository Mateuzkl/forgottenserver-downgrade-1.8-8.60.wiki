<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0221,40:2d0b6e,70:5b1fa8,100:8b5cf6&height=240&section=header&text=%E2%9A%94%EF%B8%8F%20Documentation%20Wiki&fontSize=52&fontColor=ffffff&fontAlignY=40&desc=TFS%201.8%20Downgrade%20%7C%20Protocol%208.60&descAlignY=62&descSize=17&animation=fadeIn" />
</p>

## 🚀 Welcome to the Official Wiki

Technical documentation and tutorials for **TFS 1.8 Downgrade (protocol 8.60)**.

---

### 🗺️ Navigation Hub

<div align="center">

| 📚 Tutorials | 🧠 Development | 🔗 External |
|:---|:---|:---|
| [🗺️ Import Canary/Crystal Maps with NexaMap Editor](Importing-Canary-Crystal-Maps-to-RME-8.60) | [📝 Official To-Do List](Official-To‐Do-List) | [📦 Source Code](https://github.com/Mateuzkl/forgottenserver-downgrade-1.8-8.60) |
| [🇧🇷 Importar Mapas Canary/Crystal com NexaMap Editor](🗺️-Importando-Mapas-Canary-Crystal-para-RME-8.60) | [🐛 Technical Audit](Official-To‐Do-List#-smart-pointer-audit) | [⬇️ NexaMap Editor](https://github.com/Mateuzkl/NexaMap-Editor) |
| [📜 RevScript System Guide](RevScript-System-Complete-Guide) | [📊 Codebase State](Official-To‐Do-List#-codebase-state) | |
| [🇧🇷 Guia Sistema RevScript](📜-Sistema-RevScript-Guia-Completo) | | |
| [🇬🇧 NPC RevScript System](Complete-Tutorial-‐-RevScript-System-for-NPCs) | | |
| [🇧🇷 Tutorial NPCs](📚-Tutorial-Completo-‐-NPCs-RevScript-System) | | |
| [Final Smart Pointer + Crystal NPC Audit](Final-Smart-Pointer-and-Crystal-NPC-Audit) | [Auditoria Final Smart Pointer + NPC Crystal](Auditoria-Final-Smart-Pointer-e-NPC-Crystal) | |

</div>

---

### 🧬 Project Overview

A modern TFS 1.8 engine adapted to protocol **8.60**, with ClientID-native content and additional server systems.

> [!TIP]
> Use the sidebar to navigate between guides.

### ✨ Highlights

- **ClientID-native content:** item IDs stay consistent across the client, maps, Lua, and database records.
- **NexaMap Editor workflow:** downgrade maps and export TFS or Canary/Crystal spawn formats directly from the editor.
- **Crystal NPC compatibility:** RevScript NPC folders and subfolders under `data/npc/` load automatically, except `lib/`.
- **Modern runtime:** C++23 and Lua 5.5.
- **Diagnostics:** ASAN, Valgrind, profiling, and automated build workflows.
