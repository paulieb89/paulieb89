# Paul Boucherat

I build MCP servers, plugins, and skills for UK public-data and professional workflows. Property, legal, due diligence, gov content, FOI, project scheduling.

Most of it is free to use.

## MCP servers

Connect these to Claude, Cursor, Codex, or any MCP client. Hosted on Fly.io where listed; no API key needed.

### Legal and parliamentary

| Server | What it covers | Endpoint |
|--------|----------------|----------|
| [uk-legal-mcp](https://github.com/paulieb89/uk-legal-mcp) | Case law (TNA Find Case Law), legislation, Hansard, Members, HMRC, OSCOLA citations — 14 tools | `uk-legal-mcp.fly.dev/mcp` |
| [bailii-mcp](https://github.com/paulieb89/bailii-mcp) | BAILII judgment search and full-text retrieval with section extraction (runs locally — BAILII blocks cloud IPs) | local |

### Property and planning

| Server | What it covers | Endpoint |
|--------|----------------|----------|
| [property-shared](https://github.com/paulieb89/property-shared) | Land Registry comps, EPC, Rightmove, rental yields, stamp duty, Companies House — 13 tools | `property-shared.fly.dev/mcp` |
| [uk-property-mcp](https://github.com/paulieb89/uk-property-mcp) | UK property data — comps, EPC, yields | hosted |
| [property-descriptions-mcp](https://github.com/paulieb89/property-descriptions-mcp) | Listing-description generation | hosted |

### Business and due diligence

| Server | What it covers | Endpoint |
|--------|----------------|----------|
| [uk-due-diligence-mcp](https://github.com/paulieb89/uk-due-diligence-mcp) | Companies House, Charity Commission, HMLR title register, The Gazette, VAT validation | hosted |
| [uk-business-mcp](https://github.com/paulieb89/uk-business-mcp) | UK business research | hosted |

### Gov content and FOI

| Server | What it covers | Endpoint |
|--------|----------------|----------|
| [govuk-mcp](https://github.com/paulieb89/govuk-mcp) | GOV.UK search, content drill-down, organisations, postcode → local authority — 5 tools | `govuk-mcp.fly.dev/mcp` |
| [whatdotheyknow-mcp](https://github.com/paulieb89/whatdotheyknow-mcp) | WhatDoTheyKnow public JSON, Atom feeds, CSV exports, request lifecycle | hosted |

### Adjacent

| Server | What it covers | Endpoint |
|--------|----------------|----------|
| [pyp6xer-mcp](https://github.com/paulieb89/pyp6xer-mcp) | Primavera P6 XER schedule analysis — critical path, earned value, float, quality checks | `pyp6xer-mcp.fly.dev/mcp` |
| [pinescript-mcp](https://github.com/paulieb89/pinescript-mcp) | Pine Script v6 documentation lookup and function validation | `pinescript-mcp.fly.dev/mcp` |
| [celestine](https://github.com/paulieb89/celestine) | Astrological calculations validated against NASA, JPL Horizons, Swiss Ephemeris | library |

## Plugins

Open-source Claude Code plugins and legal-agent work live under the [uk-agents](https://github.com/uk-agents) org:

- [uk-agents/uk-legal-plugins](https://github.com/uk-agents/uk-legal-plugins) — slimmed-down UK legal plugin distribution covering 11 practice areas
- [uk-agents/claude-for-legal-uk](https://github.com/uk-agents/claude-for-legal-uk) — UK-focused fork of [`anthropics/claude-for-legal`](https://github.com/anthropics/claude-for-legal)

Plus domain-specific plugins at this account:

- [bouch-plugins](https://github.com/paulieb89/bouch-plugins) — property investors, solicitors, business owners
- [estate-agent-england](https://github.com/paulieb89/estate-agent-england) — listings, market comparison, seller onboarding

## Skills

- [bouch-mcp-skills](https://github.com/paulieb89/bouch-mcp-skills) — skills wired to the MCP servers above
- [bouch-skills](https://github.com/paulieb89/bouch-skills) — standalone skills (humaniser, meeting actions, workflow auditor, AI policy, client prep)

## About

Based in Nottingham. Operations background, self-taught builder. BA Business Management (NTU), then hardware product management, property investment, and AI tooling since late 2022.

I run [BOUCH](https://bouch.dev) — practical AI training, workflow review, and build support for UK businesses. The work here is the technical proof behind it.

**Available for contract and collaboration on UK public-data, public-sector, and professional workflow tooling.**

[bouch.dev](https://bouch.dev) · [LinkedIn](https://www.linkedin.com/in/paulbouch/) · paul@bouch.dev
