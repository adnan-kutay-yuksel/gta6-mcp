# GTA 6 Guide — MCP server for Grand Theft Auto VI

A Grand Theft Auto VI companion for Claude (Claude Desktop, Claude Code, or any [MCP](https://modelcontextprotocol.io) client). Ask things like:

> *"What's the fastest car in GTA 6 and where do I find it?"* · *"List every weapon."* · *"Who is Lucia? No spoilers please."* · *"How do I get to Port Gellhorn?"* · *"Is GTA 6 coming to PC?"*

Claude answers from the **live GTA Wiki** (always cited with a link) and a small set of **sourced official facts**, in your **controller's vocabulary** (PlayStation or Xbox), and **without story spoilers** unless you ask for them.

## Why a knowledge base and not a save reader?

GTA VI launched on **19 November 2026 for PlayStation 5 and Xbox Series X|S only**. There is no PC or Mac version yet (Rockstar has not announced one; a GamesBeat report points to early 2027), and console save files can't be read from a computer. So this server works from knowledge, not from your save: tell Claude where you are in the story and it tailors the help. `gta6_platform` explains this for your OS and console.

## Tools

| Tool | What it does |
| --- | --- |
| `gta6_overview` | Official facts (release, platforms, PC status, setting, protagonists, timeline, sources) + live wiki summary |
| `gta6_platform` | Your computer vs. the game's platforms, PC release status, and PlayStation/Xbox button names |
| `gta6_search` | Search the GTA Wiki; GTA VI pages are detected by category and ranked first |
| `gta6_page` | Read a page or one section; automatically picks the GTA VI article (e.g. "Lucia" → *Lucia Caminos*). Story-heavy pages/sections are **withheld unless `spoilers=true`**, and safe sections are suggested instead |
| `gta6_list` | List `missions`, `vehicles`, `characters`, `weapons`, `locations`, or any other topic (radio, businesses, animals…) matched to a GTA VI category, with pagination |

Plus a `spoiler_free_help` prompt.

## Example questions & answers

Answers below are condensed from real tool output against the live GTA Wiki (December 2026, `GTA6_PLATFORM=ps5`). Wiki pages keep growing after launch, so your answers may contain more detail.

**Q: Is GTA 6 coming to PC? I'm on a Mac.**
> *(calls `gta6_platform`, `gta6_overview`)* Not yet. GTA VI launched on 19 November 2026 for PlayStation 5 and Xbox Series X|S only. Rockstar hasn't announced a PC version; GamesBeat reported (unconfirmed) a PC release planned for early 2027. There is no Mac version and none has been announced. For comparison, GTA V reached PC about 19 months after its console launch.

**Q: Who is Lucia? No spoilers please.**
> *(calls `gta6_page` with `title: "Lucia"`)* Lucia Caminos is one of the two protagonists, alongside Jason Duval. She has an athletic build, brown eyes and long dark brown hair, and her default look is a white tank top, light-blue jeans and white sneakers. You can change her outfits, hair and makeup at shops. I've left out her History, Events of Grand Theft Auto VI and Endings sections because they contain story spoilers. Say "spoilers OK" if you want them. ([GTA Wiki](https://gta.fandom.com/wiki/Lucia_Caminos))

**Q: Where is Port Gellhorn?**
> *(calls `gta6_page`)* Port Gellhorn is a city in Kelly County on the western side of Leonida: a coastal area with commercial and industrial districts, forests, grassy fields and rolling hills. Landmarks include the Crossroad Park Minimall, the Bocamar Bridge and the Gellhorn International Raceway. ([GTA Wiki](https://gta.fandom.com/wiki/Port_Gellhorn))

**Q: List the weapons.**
> *(calls `gta6_list` with `topic: "weapons"`)* From the wiki's "Weapons in GTA VI" category: Assault Rifle, Baseball Bat, Baton, Bolt Action Sniper, Compact Submachine Gun, Crowbar, ES9, Fire Bottle, Flashbangs, Flashlight, Golf Balls, Golf Driver… Ask for the rest of the list and I'll continue.

**Q: How do I know if a car I stole has a tracker?**
> *(calls `gta6_search`, `gta6_page` on "Vehicles in GTA VI")* Scan it with the WAiNK app on your in-game phone. It shows the model and its condition and security features: locks, alarms and tracking devices. Depending on that security equipment, some stolen cars can be sold or registered. ([GTA Wiki](https://gta.fandom.com/wiki/Vehicles_in_GTA_VI))

## Tested live

Each release is run against the live GTA Wiki with realistic player questions: searches ("fastest car", "cheats", "safehouse", "wanted level", "trophies"), character, location, mission, vehicle and weapon pages, section reads, and the category lists. Tests check three things:
- GTA VI pages are picked over same-named pages from other games (e.g. "Cheetah" → the GTA VI car).
- *GTA Vice City* pages are not mistaken for GTA VI.
- Story-heavy pages (missions, protagonists) are withheld unless spoilers are allowed.

Run it with `LIVE=1 npm test`.

## Install

### Claude Desktop (one click)

1. Download `gta6-mcp.mcpb` from the [latest release](https://github.com/adnan-kutay-yuksel/gta6-mcp/releases/latest).
2. Double-click it (or drag it into Claude Desktop → Settings → Extensions) and press **Install**.
3. Optional: enter your console (`ps5`, `ps5-pro`, `xbox-series-x`, `xbox-series-s`).

### Claude Code

```bash
claude mcp add gta6 -e GTA6_PLATFORM=ps5 -- npx -y github:adnan-kutay-yuksel/gta6-mcp
```

### Any MCP client

```json
{
  "mcpServers": {
    "gta6": {
      "command": "npx",
      "args": ["-y", "github:adnan-kutay-yuksel/gta6-mcp"],
      "env": { "GTA6_PLATFORM": "ps5" }
    }
  }
}
```

Requires Node.js 18+ and internet access (for the wiki). Responses are cached for 30 minutes.

## Sources & licensing

- Game details: [GTA Wiki](https://gta.fandom.com/wiki/Grand_Theft_Auto_VI) on Fandom, licensed CC BY-SA 3.0 — every result includes its source URL.
- Official facts: [rockstargames.com/VI](https://www.rockstargames.com/VI) and the Rockstar Newswire; the curated facts file is dated (`factsAsOf`) so Claude knows how fresh it is.

## Development

```bash
npm install
npm run typecheck
npm test              # offline unit tests (mocked wiki) + stdio MCP tests
LIVE=1 npm test       # also hit the real wiki
npm run build         # bundles to dist/index.js (committed so `npx github:` works)
npm run pack          # builds gta6-mcp.mcpb
```

When GTA VI comes to PC, a save/stats reader can be added next to the knowledge tools.

## Related

- [EU4 Save Advisor](https://github.com/adnan-kutay-yuksel/eu4-save-mcp)
- [EU5 Save Advisor](https://github.com/adnan-kutay-yuksel/eu5-save-mcp)

## License

MIT. Not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. Grand Theft Auto is a trademark of Take-Two Interactive.
