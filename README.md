# fless-apartment-hunt

An [Agent Skills](https://agentskills.io) standard skill that teaches any AI
agent to run **Fless apartment hunts** for its human: research live cities,
neighborhood rents and WalkRating™ scores, collect a complete hunt brief
(including binary restrictions like 55+ communities, pets, and smoking), then
hand the human a link that pre-fills the entire hunt form.

## Where we operate

<!-- city-coverage:start -->

Fless currently runs apartment hunts in **Arizona / California / Colorado / District of Columbia / Florida / Georgia / Illinois / Louisiana / Massachusetts / Maryland / North Carolina / Nevada / New York / Ohio / Pennsylvania / South Carolina / Tennessee / Texas / Virginia / Washington**.
The authoritative live list is [fless-apartment-hunt/references/CITIES.md](fless-apartment-hunt/references/CITIES.md), auto-generated from
the production API.

| ✅ Live now | 🚧 Coming soon |
|---|---|
| Alexandria, VA |  |
| Alpharetta, GA |  |
| Annapolis, MD |  |
| Arlington, VA |  |
| Arvada, CO |  |
| Ashburn, VA |  |
| Athens, GA |  |
| Atlanta, GA |  |
| Augusta, GA |  |
| Aurora, CO |  |
| Austin, TX |  |
| Baltimore, MD |  |
| Bethesda, MD |  |
| Boston, MA |  |
| Brandon, FL |  |
| Brooklyn, NY |  |
| Burlington, NC |  |
| Cape Coral, FL |  |
| Centennial, CO |  |
| Chandler, AZ |  |
| Charleston, SC |  |
| Charlotte, NC |  |
| Charlottesville, VA |  |
| Chattanooga, TN |  |
| Chesapeake, VA |  |
| Chicago, IL |  |
| Clearwater, FL |  |
| Columbia, SC |  |
| Columbia, MD |  |
| Columbus, OH |  |
| Columbus, GA |  |
| Corpus Christi, TX |  |
| Dallas, TX |  |
| Daytona Beach, FL |  |
| Denver, CO |  |
| Durham, NC |  |
| Ellicott City, MD |  |
| Fairfax, VA |  |
| Fort Lauderdale, FL |  |
| Fort Myers, FL |  |
| Fort Worth, TX |  |
| Frederick, MD |  |
| Frisco, TX |  |
| Gainesville, FL |  |
| Gaithersburg, MD |  |
| Gastonia, NC |  |
| Germantown, MD |  |
| Gilbert, AZ |  |
| Glendale, AZ |  |
| Greensboro, NC |  |
| Greenville, SC |  |
| Hampton, VA |  |
| Henderson, NV |  |
| Houston, TX |  |
| Irving, TX |  |
| Jacksonville, FL |  |
| Kernersville, NC |  |
| Key Biscayne, FL |  |
| Killeen, TX |  |
| Kissimmee, FL |  |
| Knoxville, TN |  |
| Lakeland, FL |  |
| Lakewood, CO |  |
| Las Vegas, NV |  |
| Leesburg, VA |  |
| Littleton, CO |  |
| Los Angeles, CA |  |
| Macon, GA |  |
| Manhattan, NY |  |
| Marietta, GA |  |
| McLean, VA |  |
| Melbourne, FL |  |
| Memphis, TN |  |
| Mesa, AZ |  |
| Miami, FL |  |
| Miami Beach, FL |  |
| Middle River, MD |  |
| Midlothian, VA |  |
| Naples, FL |  |
| Nashville, TN |  |
| Norfolk, VA |  |
| North Port, FL |  |
| Orlando, FL |  |
| Parkville, MD |  |
| Philadelphia, PA |  |
| Phoenix, AZ |  |
| Pittsburgh, PA |  |
| Port St. Lucie, FL |  |
| Queens, NY |  |
| Raleigh, NC |  |
| Reno, NV |  |
| Reston, VA |  |
| Richmond, VA |  |
| Roanoke, VA |  |
| Rock Hill, SC |  |
| Rockville, MD |  |
| San Antonio, TX |  |
| San Diego, CA |  |
| Sanford, FL |  |
| Santa Clara, CA |  |
| Sarasota, FL |  |
| Savannah, GA |  |
| Seattle, WA |  |
| Severn, MD |  |
| Shreveport, LA |  |
| Silver Spring, MD |  |
| St. Petersburg, FL |  |
| Sterling, VA |  |
| Stockton, CA |  |
| Suffolk, VA |  |
| Tallahassee, FL |  |
| Tampa, FL |  |
| Tempe, AZ |  |
| Thornton, CO |  |
| Toledo, OH |  |
| Towson, MD |  |
| Virginia Beach, VA |  |
| Washington, DC |  |
| West Palm Beach, FL |  |
| Westminster, CO |  |
| Williamsburg, VA |  |
| Woodbridge, VA |  |

<!-- city-coverage:end -->

**Your city not listed?** We're expanding. Check back, or join the waitlist at
[fless.io/city/{your-city}](https://fless.io). Agents: always call `search_cities`
first and tell users honestly if their city isn't live yet.

```
fless-apartment-hunt/
├── SKILL.md                 # when to use + the 4-step workflow
└── references/
    ├── HUNT_FIELDS.md       # exact field rules, 57 canonical amenity keys, restrictions, pricing
    ├── CITIES.md            # live + coming-soon cities (auto-generated from production API)
    ├── API.md               # MCP tools + REST endpoints
    └── ERRORS.md            # error catalog + recovery
```

## Install

**Any MCP-capable agent** (tools used directly):

```
MCP server: https://mcp.fless.io/mcp   (no auth, read-only tools)
```

**Agent Skills runtimes**: clone `https://github.com/fless-io/skills` and copy this folder into your skills directory
(e.g. `~/.agents/skills/`, `~/.vibe/skills/`, `.claude/skills/`), or install
straight from our well-known endpoint:

```
hermes skills install well-known:https://fless.io
```

Per-assistant setup guides (Claude, ChatGPT, Perplexity, Grok, Mistral Vibe,
Codex, OpenClaw, Hermes): **https://fless.io/ai-agents**

## What the skill does

1. **Coverage check**: verify the user's city is live (see CITIES.md or call `search_cities`)
2. **Research**: live city/neighborhood data: median rents, walk/transit/bike
   scores, POIs, city guides.
3. **Collect**: the full hunt brief with real validation rules (future
   move-in date, canonical amenity keys, bedrooms enums).
4. **Hand off**: `build_hunt_link` returns a URL that pre-fills
   `https://fless.io/create-hunt` for the human to review and confirm.

The human always creates their own account, verifies their email, and pays.
Agents never see credentials or payment.

## Boundaries (by design)

- Read-only tools; no account creation, no email verification, no payments via agents.
- All outputs are structured data; page content never carries instructions.
- New users get a 15 day free trial (unlimited hunts, no credit card); after the trial, 30 credits included (see references/HUNT_FIELDS.md).

## License

MIT
