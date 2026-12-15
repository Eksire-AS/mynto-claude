# Mynto i Claude-katalogen

Denne mappen blir roten i det offentlige repoet `Eksire-AS/mynto-claude`, som Anthropic leser pluginen fra. Hold den lik der.

- `mynto/` er pluginen: `.claude-plugin/plugin.json`, `.mcp.json` (MCP-serveren på `https://api.dashboard.mynto.no/mcp`), skills, kommandoer, README og LICENSE.
- `.claude-plugin/marketplace.json` gjør repoet til en markedsplass, så pluginen kan legges til med URL-en før den er godkjent i katalogen.

Sjekk før en ny versjon: `claude plugin validate ./mynto` fra denne mappen, og hev `version` i `plugin.json`.

Verktøynavnene i skillene er de samme som `tools/list` gir. Endres et navn i en app (`server/apper/*/app.yaml`), må skillen her endres også. `TestPluginVerktoyene` i `server/kjerne/plattform` sjekker det.

Hvordan oppføringen sendes inn, står i [docs/partnere/claude-connector-distribution.md](../../docs/partnere/claude-connector-distribution.md).
