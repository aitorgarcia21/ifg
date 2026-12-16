# IFG: European Tax Law MCP Server & API
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-aitorgarcia21-ifg-7d637b41/badge.svg)](https://www.tensorblock.co/mcp/servers/github-aitorgarcia21-ifg-7d637b41)


**Tax is code.** IFG brings together and links current and historical tax and customs sources across Europe, versioned to the day and delivered directly where you work: on the web, inside your AI assistant, or programmatically inside your own software.

- **Web search**: [ifg.tax/search](https://ifg.tax/search) (dated statutes, bilateral treaties + MLI per-tax effective dates, and EU/UK customs EBTI rulings)
- **Remote MCP server**: `https://ifg.tax/v1/mcp` (Streamable HTTP, OAuth 2.1 with PKCE)
- **Developer JSON API**: [ifg.tax/api](https://ifg.tax/api) (200 free test queries with a work email, no credit card required)
- **Microsoft Marketplace**: [IFG for Microsoft 365 Copilot](https://marketplace.microsoft.com/en-us/product/WA200013749?tab=Overview)

IFG is a read-only documentary infrastructure: it retrieves exact primary wording at the date of the facts, connects every instrument that amends, completes or interprets it, and mechanically verifies citations. Legal analysis stays with the practitioner.

## Why IFG

A single tax question across Europe rarely sits in one text. It combines domestic statutes, bilateral treaties, MLI reservations, EU directives, local surtaxes, administrative guidance and court decisions, each applying from a different date.

- **Versioned to the day**: read the exact text applicable on any historical or current date, with past versions, announced future amendments and retroactive clauses isolated separately.
- **Linked across every layer**: from a domestic article to its implementing decrees, administrative doctrine (including historical BOFiP versions), advance rulings, case law and EU directives; from a treaty article to its protocols, MLI matched positions, per-tax effective dates and OECD/UN commentaries.
- **Cross-border assembly**: retrieve domestic statutes of two or three European jurisdictions, the bilateral treaty, MLI dates, EU directives, case law and forms in a single read-only call (`cross_border_sources`).
- **Mechanical quote verification**: `check_sources` re-reads every cited provision and verifies quoted passages verbatim against the wording in force on the date of the facts, issuing an Ed25519 signed verification receipt.
- **Transparent gaps**: unpublished or unproven elements are declared explicitly rather than guessed.
- **European privacy**: hosted exclusively in the European Union, read-only OAuth 2.1 with PKCE, zero retention of client queries or case files.

## Coverage across Europe

IFG covers tax and customs sources across Europe: all European Union Member States (including French overseas territories), Switzerland (federal law and all 26 cantons), Germany (federal law and all 16 Länder), Belgium (federal law and regions), the United Kingdom, Norway, Monaco, Andorra (and its parishes) and Liechtenstein, together with bilateral tax treaties and protocols (with MLI per-tax effective dates), EU tax and customs directives and regulations (Pillar Two / GloBE, Parent-Subsidiary, ATAD, DAC, VAT, UCC), CJEU and national supreme court case law, OECD Model Commentaries, UN Model and EU/UK Binding Tariff Information (EBTI / ATaR) rulings.

Live publisher-by-publisher coverage, freshness dates and explicitly counted gaps are exposed dynamically through the `coverage` MCP tool and at [ifg.tax/status](https://ifg.tax/status).

## MCP Tools (`https://ifg.tax/v1/mcp`)

| Tool | Mode | Purpose |
| --- | --- | --- |
| `search_authority` | Read-only | Search tax codes, statutes, guidance, rulings, case law, treaties and EBTI customs rulings |
| `get_authority` | Read-only | Retrieve exact wording at a target date, applicability status, versions, linked sources and publisher URL |
| `browse_instrument` | Read-only | Navigate the table of contents of any code, statute or bilateral treaty |
| `cross_border_sources` | Read-only | Assemble domestic rules, treaty, MLI per-tax effective dates, EU directives and case law in one call |
| `changes_since` | Read-only | Track enacted, amended, repealed and upcoming tax rules since any date |
| `check_sources` | Read-only | Verify every quoted passage and citation verbatim at the date of the facts (Ed25519 signed receipt) |
| `coverage` | Read-only | Inspect live coverage, freshness and declared gaps by publisher |
| `report_issue` | Feedback | Flag a suspected source discrepancy without sending client facts |

## Connect in 30 seconds

- **Claude & Claude Code**: open **Customize -> Connectors -> IFG -> Connect** on [claude.ai](https://claude.ai/customize/connectors), or run `/mcp` in Claude Code. This repository also ships the Claude plugin (`.claude-plugin`, `.mcp.json`, and the `tax-research` and `setup` skills).
- **ChatGPT**: install **IFG European Tax Law** from the ChatGPT Apps Directory.
- **Microsoft 365 Copilot**: install from [Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/WA200013749?tab=Overview).
- **Gemini, Mistral & custom MCP clients**: connect to the remote Streamable HTTP endpoint below.

```json
{
  "mcpServers": {
    "ifg": {
      "type": "http",
      "url": "https://ifg.tax/v1/mcp"
    }
  }
}
```

An IFG account includes a 7-day free trial without a credit card; when it ends, access simply stops unless you subscribe.

## Guides and Resources

- Web platform: [ifg.tax](https://ifg.tax) · [Public search](https://ifg.tax/search) · [Case studies](https://ifg.tax/cas) · [Weekly tax watch](https://ifg.tax/veille)
- MCP & API guides: [Tax law MCP server (EN)](https://ifg.tax/tax-law-mcp-server) · [Connecteur MCP fiscal (FR)](https://ifg.tax/connecteur-mcp-fiscal) · [MCP-Server Steuerrecht (DE)](https://ifg.tax/mcp-server-steuerrecht) · [Developer JSON API](https://ifg.tax/api)
- Documentation: [Connect guide](https://ifg.tax/connect) · [Technical specification (PDF)](https://ifg.tax/ifg-mcp-specification.pdf) · [Security](https://ifg.tax/security) · [Privacy](https://ifg.tax/privacy-policy) · [Terms](https://ifg.tax/terms-and-conditions)
- Contact: contact@ifg.tax

---

# IFG : serveur MCP et API du droit fiscal européen (FR)

**Le droit fiscal européen, versionné au jour près.** IFG rassemble et relie les sources fiscales et douanières, actuelles et historiques, de toute l'Europe (États membres de l'Union européenne dont l'outre-mer français, Suisse et cantons, Allemagne et Länder, Belgique et régions, Royaume-Uni, Norvège, Monaco, Andorre et Liechtenstein, conventions bilatérales avec avenants et effets MLI impôt par impôt, droit de l'UE, OCDE, ONU et RTC douaniers EBTI), accessibles sur le web ([ifg.tax/search](https://ifg.tax/search)), dans votre assistant IA (`https://ifg.tax/v1/mcp`) ou par API JSON ([ifg.tax/api](https://ifg.tax/api)).

IFG fournit les textes datés et vérifie mécaniquement les citations via huit outils MCP en lecture seule ; l'analyse juridique reste celle du praticien. Hébergement en Union européenne, zéro conservation des requêtes, essai gratuit de 7 jours sans carte bancaire. Site : [ifg.tax](https://ifg.tax) · Contact : contact@ifg.tax
