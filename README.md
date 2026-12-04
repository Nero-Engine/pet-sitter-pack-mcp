# Pet Sitter Pack

[![Pet Sitter Pack MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/pet-sitter-pack/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/pet-sitter-pack)

Free tools, with live UK weather and burglary lookups, that a UK pet sitter's AI assistant uses: visit plans flagged for pets at home and outdoors, a home security plan while owners are away, prices and holiday totals, plain words rules on home boarding licences, keys, vets, escapes and terms, and checklists.

**Endpoint:** `https://pet-sitter-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://pet-sitter-pack.nerolabs.workers.dev/docs
**Privacy:** https://pet-sitter-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Pet Sitter Pack can do. Lists Pet Sitter Pack's tools, the services and default prices, the rules topics, the checklists, the live sources and what it deliberately does not do. |
| `visit_weather_check` | Live visit weather: heat, frost and storms for pets at home and outdoors. Live weather for the next 1 to 7 days at the owner's postcode (MET Norway forecast, whole UK) with each day flagged for pet sitting: heat at 20 and 25 degrees (pets shut in conservatories and hot rooms, rabbits and guinea pigs in hutches, dog walks), frost ... |
| `home_area_check` | Live home security check: burglaries near the home while owners are away. Before a booking where the owner's home is empty, looks up police recorded crime within about a mile of the postcode for the latest month (data.police.uk: England, Wales and Northern Ireland) and counts burglaries, with the streets with the most. |
| `quote_pet_sitting` | Pet sitting price calculator with holiday totals. Prices pet sitting from the sitter's own prices or labelled defaults: each service times quantity (drop in visits, cat visits, small pet visits, overnight sitting by the night, home boarding by the night, extra pets, medicines, dog walk add ons), bank holid... |
| `pet_sitting_rules` | UK rules for pet sitters: home boarding licences, keys, vets, escapes and terms. Before acting, returns a verdict (allowed, check_first, must_do) for the topic and nation, with what to do step by step, the law in plain words and official sources. |
| `sitter_checklist` | Pet sitter checklists: meet and greet, before the owner leaves, each visit, emergencies, end of booking. Step by step lists a pet sitter follows. |
| `trade_profile` | Check the pet sitting business's details. Checks the business's own details (Nero Trade Profile v1: trading name, Companies House number, membership or licence and number such as NarpsUK (National Association of Registered Pet Sitters and Dog Walkers) or Pet Industry Federation (PIF), postcode, con... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **quote-a-pet-sitting-booking**: Quote a UK pet sitting booking for a holiday: collect the pets, visits or nights and dates, price it with extra pets, medicines and bank holidays, check the weather and the home's burglary risk, and write the reply. Use when a pet sitter pastes an enquiry or asks to price a holiday, cat visits or overnight sitting.
- **handle-a-pet-sitting-emergency**: Guide a UK pet sitter through an emergency on a booking: a sick or injured pet, a pet that is missing or has died, or a break in or flood at the owner's home, with who to call, what to record and what to tell the owner and insurer. Use when a pet sitter says something has gone wrong on a visit.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http pet-sitter-pack https://pet-sitter-pack.nerolabs.workers.dev/mcp`
- **Cline:** add `"pet-sitter-pack": { "type": "streamableHttp", "url": "https://pet-sitter-pack.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/pet-sitter-pack-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "pet-sitter-pack": { "type": "http", "url": "https://pet-sitter-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "Check the weather at LS6 3HB for the next 5 days: what do the rabbits and cats need?"
- "Price 2 cat visits a day for 7 days for 2 cats."
- "Do I need a licence to look after dogs in my own home?"

## Good to know

- Built for UK pet sitters, cat sitters and home boarders. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Sitting prices are indicative defaults labelled in every answer; pass your own price list.
- Weather comes from the MET Norway forecast (CC BY 4.0) and crime from data.police.uk (Open Government Licence), asked live each time.
- Rules checks summarise animal activities licensing, UK GDPR, the Veterinary Surgeons Act 1966, the Animal Welfare Act 2006, consumer law, microchipping and the Pet Abduction Act 2024 in our own words, with the source named in every answer. Not legal advice.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://pet-sitter-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
