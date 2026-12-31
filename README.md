# Działkopedia MCP Server & Agent Skill

<p align="left">
  <img src="assets/icon-512.png" alt="Działkopedia" width="64" height="64" />
</p>

**Sprawdzaj ceny działek w Polsce z aktów notarialnych (RCN), inwestycje w promieniu 1 km, plan ogólny gminy (POG 2026) i koszty zakupu prosto w ChatGPT, Claude, Cursor, Codex i Gemini CLI.**

Read-only, zero-auth Remote MCP server (Streamable HTTP) and portable Agent Skill for Polish land plots (*działki*):
- **Endpoint:** `https://dzialkopedia.pl/mcp`
- **Auth:** None required (stateless public read-only data)
- **Server Card (SEP-2127):** `https://dzialkopedia.pl/mcp/server-card`
- **Agent Skills Discovery (v0.2.0):** `https://dzialkopedia.pl/.well-known/agent-skills/index.json`
- **Docs & Browser Extension:** [dzialkopedia.pl/wtyczka#asystenci-ai](https://dzialkopedia.pl/wtyczka#asystenci-ai)

[![Glama MCP Connector Score](https://glama.ai/mcp/connectors/pl.dzialkopedia/dzialkopedia/badges/score.svg)](https://glama.ai/mcp/connectors/pl.dzialkopedia/dzialkopedia)
[![Glama MCP Server](https://glama.ai/mcp/servers/Dzialkopedia/dzialkopedia-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Dzialkopedia/dzialkopedia-mcp)
[![Add to Cursor](https://img.shields.io/badge/Cursor-Add%20Działkopedia%20MCP-006C45?style=for-the-badge)](https://cursor.com/en-US/install-mcp?name=dzialkopedia&config=eyJ1cmwiOiJodHRwczovL2R6aWFsa29wZWRpYS5wbC9tY3AifQ==)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-dzialkopedia-dzialkopedia-mcp-341d4066/badge.svg)](https://www.tensorblock.co/mcp/servers/github-dzialkopedia-dzialkopedia-mcp-341d4066)


---

## 7 Narzędzi / Tools

| Tool | Co robi (PL) | Description (EN) |
|---|---|---|
| `check_listing` | Ocenia cenę ogłoszenia (Otodom, OLX i 8 innych portali) lub ręcznych danych wobec **Średniej ceny** z RCN w gminie + daje argumenty do negocjacji. | Checks a Polish plot listing URL or manual gmina + price + area against the gmina notarial deed average ("Średnia cena"). |
| `check_surroundings` | Zlicza inwestycje (GUNB, maszty UKE, turbiny, Seveso, E-PRTR, GDOŚ, lotniska) w promieniu 1 km oraz przeznaczenie w planach w promieniu 500 m. | Returns 1 km public registry & construction permit counts plus 500 m local zoning summary. |
| `gmina_prices` | Podaje **Średnią cenę** za m² z aktów notarialnych RCN w dowolnej gminie (budowlane, rolne, leśne, wszystkie). | Returns the gmina average price per m² from notarial deeds (RCN) by plot type. |
| `where_to_buy` | Wskazuje gminy w budżecie (z opcjonalnym dojazdem 30-90 min od dużego miasta lub filtrem województwa). | Finds Polish gminas fitting a plot budget, optionally within commute distance of 12 major cities. |
| `find_parcel` | Odnajduje pełny identyfikator TERYT działki (`parcel_id`) i kod gminy (`gmina_code`) na podstawie obrębu i numeru działki (ULDK). | Resolves village (obręb) + parcel number to full TERYT `parcel_id` and `gmina_code`. |
| `check_pog` | Sprawdza etap prac nad **planem ogólnym gminy (POG)** i udział obszaru uzupełnienia zabudowy (OUZ). | Checks the 2026 general spatial plan (plan ogólny gminy) status and OUZ coverage share. |
| `calculate_purchase_costs` | Liczy PCC, taksę notarialną wg Dz.U. 2026 poz. 1370, opłaty sądowe, hipotekę i prowizję pośrednika z linkiem do kalkulatora. | Computes itemized Polish plot purchase costs (PCC, notary fees, VAT, court fees, mortgage, broker). |

4 built-in Polish prompts (`/prompts`): `ocen-ogloszenie`, `gdzie-kupic-dzialke`, `sprawdz-dzialke-i-okolice`, `policz-koszty-zakupu`.

---

## Szybka instalacja / Quick Setup

### ChatGPT (Web / Apps)
1. Otwórz **Settings -> Apps & Connectors** (lub `chatgpt.com/plugins`).
2. Wybierz **Add custom MCP server** -> URL: `https://dzialkopedia.pl/mcp`, Authentication: **None**.
3. `check_listing` oraz `gmina_prices` renderują natywną kartę oceny bezpośrednio w czacie.

### Claude (claude.ai & Claude Desktop)
1. Otwórz **Customize -> Connectors -> Add custom connector**.
2. Wklej URL: `https://dzialkopedia.pl/mcp` (bez logowania).

### Claude Code
```bash
claude mcp add --transport http dzialkopedia https://dzialkopedia.pl/mcp
```
Lub zainstaluj pełny plugin ze skillem:
```bash
claude plugin marketplace add Dzialkopedia/dzialkopedia-mcp
claude plugin install dzialkopedia@dzialkopedia
```

### Cursor
Kliknij przycisk **Add Działkopedia MCP** powyżej albo dodaj do `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "dzialkopedia": {
      "url": "https://dzialkopedia.pl/mcp"
    }
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.dzialkopedia]
url = "https://dzialkopedia.pl/mcp"
```

### Gemini CLI
```bash
gemini extensions install https://github.com/Dzialkopedia/dzialkopedia-mcp
```

### Agent Skill (`skills.sh` / Codex / Antigravity / OpenClaw)
```bash
npx skills add Dzialkopedia/dzialkopedia-mcp
```

---

## Przykładowe pytania / Example Prompts

- *"Sprawdź, czy ta działka z Otodom jest dobrze wyceniona i co buduje się obok: `<link>`"*
- *"Gdzie kupię działkę budowlaną 1000 m² do 200 000 zł w dojeździe do 45 min od Poznania?"*
- *"Znajdź działkę 71/66 w Pierwoszynie, sprawdź okolicę i etap planu ogólnego w gminie Kosakowo."*
- *"Ile wyniosą dodatkowe koszty zakupu działki za 350 000 zł z kredytem 250 000 zł na rynku wtórnym?"*

---

## Try Online & Quality Score (Glama)

You can inspect all 7 tools, check live uptime and TDQS quality score, or test the server directly in your browser using [Glama MCP Inspector](https://glama.ai/mcp/inspector):
- **Glama MCP Server:** [glama.ai/mcp/servers/Dzialkopedia/dzialkopedia-mcp](https://glama.ai/mcp/servers/Dzialkopedia/dzialkopedia-mcp)
- **Glama MCP Connector:** [glama.ai/mcp/connectors/pl.dzialkopedia/dzialkopedia](https://glama.ai/mcp/connectors/pl.dzialkopedia/dzialkopedia)
- **Official MCP Registry:** `pl.dzialkopedia/dzialkopedia`

---

## Prywatność i zastrzeżenie / Privacy & Legal

- Serwer działa wyłącznie w trybie odczytu, bez logowania i bez zapisywania linków ani treści rozmów ([Polityka prywatności](https://dzialkopedia.pl/polityka-prywatnosci#asystenci-ai-mcp)).
- *Szacunek wartości rynkowej na podstawie danych transakcyjnych z Rejestru Cen Nieruchomości. Nie stanowi operatu szacunkowego w rozumieniu ustawy o gospodarce nieruchomościami. Dane mają charakter poglądowy.*
- Dla potrzeb B2B / API masowego: [LandFeed](https://landfeed.pl) (`https://api.landfeed.pl/mcp`).
