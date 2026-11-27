[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Bosanski** | [Hrvatski](README.hr.md) | [Srpski](README.sr.md)

# Službeno pravno istraživanje za vašeg AI asistenta — Bosna i Hercegovina (`ba-legal-mcp`)

Ovaj besplatni Model Context Protocol (MCP) server u režimu čitanja povezuje vašu AI aplikaciju (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) direktno sa službenim glasnicima i bazama sudskih odluka u **Bosni i Hercegovini** (općinski i osnovni sudovi, svih 10 kantonalnih sudova u FBiH, 6 okružnih sudova u RS, Apelacioni sud Brčko distrikta BiH, vrhovni sudovi entiteta, Sud BiH i Ustavni sud BiH).

**Besplatno i Open Source (MIT) · Samo za čitanje sa službenih portala · Bez API ključeva · Ne dira lične fajlove · Deinstalacija u 1 klik**

---

## Jednostavna instalacija (Bez programiranja, bez ZIP-a)

> [!TIP]
> **Instalater u 1 datoteci (Bez raspakivanja ZIP-a):** Preuzmite samo jednu datoteku ispod i dvokliknite — automatski preuzima sve potrebne datoteke sa GitHuba u pozadini i otvara grafički prozor za instalaciju. Kompletan ZIP (`<> Code` → `Download ZIP`) ostaje dostupan kao opcija.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/ba-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/ba-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Koristite više država odjednom? Pokrenite **[Objedinjeni instalater za više država (jurisatlas/cli)](https://github.com/jurisatlas/cli)** ili **[jedinstveni server (jurisatlas-mcp)](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Preuzmite 1 datoteku:** Kliknite na Windows (`.bat`) ili macOS (`.command`) link iznad (ili opcionalno preuzmite kompletan ZIP).
2. **Dvoklik za pokretanje:** Pokretač automatski preuzima najnovije datoteke sa GitHuba u pozadini i otvara grafički čarobnjak.
3. **Povezivanje AI aplikacija:** Provjerite automatski prepoznate AI programe (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), kliknite **Install to Selected AI Clients** i ponovo pokrenite AI aplikaciju.

**Napomena za ChatGPT Desktop / Web i Claude Web:** Ove aplikacije koriste udaljeni HTTPS MCP URL (`--transport streamable-http`, vidjeti ispod).

### Povezivanje putem MCP linka ili JSON-a

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `ba-legal-mcp` via `https://github.com/jurisatlas/ba-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `ba-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Pojavljuje se Windows SmartScreen ili macOS Gatekeeper upozorenje? (Normalno i sigurno)</b></summary>

- **Windows (SmartScreen):** Kliknite **More info (Više informacija)** → **Run anyway (Ipak pokreni)**.
- **macOS (Gatekeeper / Sequoia):** Otvorite **System Settings → Privacy & Security**, pomjerite prema dnu i kliknite **Open Anyway**.
- *Zašto se ovo javlja?* Open-source skripte bez komercijalnog certifikata standardno pokreću sistemsko upozorenje. Sav kod je javno dostupan.

</details>

**Sigurnost i deinstalacija u 1 klik:** Radi isključivo u režimu čitanja sa javnih službenih registara i nikada ne pristupa vašim dokumentima. Za potpuno uklanjanje ponovo otvorite instalater i kliknite **Uninstall / Remove**.

---

## Isprobajte odmah: 3 primjera upita

1. > Provjeri referencu `AP-123/23, 65 0 P 123456 23 Pž or Službeni glasnik BiH br. 10/24` u službenim registrima za Bosna i Hercegovina, navedi da li je službeno potvrđena i sažmi pravni stav.
2. > Istraži relevantne zakone i sudsku praksu za Bosna i Hercegovina o konkretnom pravnom pitanju uz službene linkove.
3. > Prikaži trostepenu sudsku hijerarhiju u Bosna i Hercegovina (općinski/osnovni → kantonalni/okružni → vrhovni/ustavni) i pronađi novije drugostepene odluke.

---

## Sudske instance i službeni izvori

| Sudski stepen | Obuhvaćeni sudovi |
|:---|:---|
| **1. Stepen (Općinski i osnovni sudovi)** | Općinski sudovi u FBiH (28 Municipal Courts), Osnovni sudovi u RS (19 Basic Courts), Okružni privredni sudovi u RS & Osnovni sud Brčko distrikta BiH |
| **2. Stepen (10 Kantonalnih, 6 Okružnih i Apelacioni sud Brčko)** | 10 Kantonalnih sudova u FBiH (1. Unsko-sanski kanton — Kantonalni sud u Bihaću, 2. Posavski kanton — Kantonalni sud u Odžaku, 3. Tuzlanski kanton — Kantonalni sud u Tuzli, 4. Zeničko-dobojski kanton — Kantonalni sud u Zenici, 5. Bosansko-podrinjski kanton — Kantonalni sud u Goraždu, 6. Srednjobosanski kanton — Kantonalni sud u Novom Travniku, 7. Hercegovačko-neretvanski kanton — Kantonalni sud u Mostaru, 8. Zapadnohercegovački kanton — Kantonalni sud u Širokom Brijegu, 9. Kanton Sarajevo — Kantonalni sud u Sarajevu, 10. Kanton 10 — Kantonalni sud u Livnu), 6 Okružnih sudova u RS (Banja Luka, Bijeljina, Doboj, Istočno Sarajevo, Prijedor, Trebinje), Viši privredni sud u Banjoj Luci & Apelacioni sud Brčko distrikta BiH |
| **3. Stepen (Vrhovni sudovi, Sud BiH i Ustavni sud BiH)** | Ustavni sud BiH, Sud Bosne i Hercegovine (State Court Appellate & Trial Divisions), Vrhovni sud Federacije BiH & Vrhovni sud Republike Srpske |

- **Official Gazette of BiH (sluzbenilist.ba), Službene novine FBiH & Službeni glasnik RS:** [http://www.sluzbenilist.ba](http://www.sluzbenilist.ba) (`sluzbenilist.ba`, `paragraf.ba`, `advokat-prnjavorac.com`, `pravosudje.ba`)
- **VSTV BiH Centralna Baza Sudskih Odluka (sudskapraksa.pravosudje.ba / pravosudje.ba/csd) & Kantonalni/Okružni Sudski Portali:** [https://sudskapraksa.pravosudje.ba](https://sudskapraksa.pravosudje.ba) (`pravosudje.ba`, `ustavnisud.ba`, `sudbih.gov.ba`, `advokat-prnjavorac.com`, `paragraf.ba`)

---

<details>
<summary><b>Tehnička referenca za programere (6 MCP alata, 3 prompta, uvx, ručni JSON i Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Bosnia and Herzegovina. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Bosnia and Herzegovina, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Cantonal (FBiH), District (RS) & Appellate Courts, `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Bosnia and Herzegovina. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Bosnia and Herzegovina citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/ba-legal-mcp/archive/refs/heads/main.zip ba-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/ba-legal-mcp/archive/refs/heads/main.zip ba-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "ba-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/ba-legal-mcp/archive/refs/heads/main.zip",
        "ba-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "ba-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/ba-legal-mcp/archive/refs/heads/main.zip",
        "ba-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Nije pravni savjet:** JurisAtlas služi kao pomoć pri istraživanju. Propise i odluke uvijek provjerite u službenim glasilima. Samo `VERIFIED_OFFICIAL_RECORD` dolazi iz službenog API-ja; `UNCONFIRMED_WEB_MATCH` zahtijeva ručnu provjeru. ([MIT License](../LICENSE))
