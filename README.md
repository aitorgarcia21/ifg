# IFG European Tax Law for Claude

**European tax and customs law, in force at the date of the facts.** Primary legal texts dated to the tax or customs event, with applicability status, historical and announced future versions, verified quotes, and clickable links to each source publisher. IFG is a documentary research infrastructure: it delivers and verifies the exact texts; the legal analysis stays yours.

IFG connects Claude, ChatGPT, and Microsoft 365 Copilot to European tax and customs law across European Union Member States (including French overseas territories), Switzerland (federal and cantonal law), Germany (federal and regional levels), Belgium (federal and regional levels), the United Kingdom, Norway, Monaco, Andorra (and its parishes), and Liechtenstein, plus bilateral tax treaties and protocols (with MLI per-tax effective dates), European Union tax and customs directives and regulations, OECD Model Commentaries, the UN Model, and European Binding Tariff Information (EBTI / RTC) customs rulings: tax codes and statutes, implementing decrees, administrative doctrine (including historical BOFiP versions), advance rulings, CJEU and national supreme court case law, forms, and parliamentary history.

- **Exact publisher text**: each provision carries its verification status and a clickable citation link at the version date.
- **Point-in-time reading**: the exact wording applicable on the date of the facts, with historical versions and announced future amendments.
- **Cross-border assembly**: domestic rules, EU directives, bilateral treaty, MLI reservations, and per-tax effective dates assembled in one read-only call (`cross_border_sources`).
- **Quote verification**: `check_sources` re-reads every cited text at the date of the facts, verifies quoted passages verbatim, and renders the IFG verification card directly inside Claude.
- **Enterprise privacy**: hosted in the European Union, authenticated via OAuth 2.1 with PKCE, zero retention of client queries.
- **Transparent gaps**: missing or unproven items are declared explicitly rather than inferred.

## What the plugin contains

- **MCP server** `ifg` at `https://ifg.tax/v1/mcp` (Streamable HTTP, OAuth 2.1 with PKCE). Eight tools: `search_authority`, `get_authority`, `browse_instrument`, `cross_border_sources`, `changes_since`, `check_sources`, `coverage` (all read-only), and `report_issue` (submits a suspected source discrepancy without client facts).
- **Skill `tax-research`** (`/ifg:tax-research`): research workflow covering European domestic statutes, cross-border treaty and MLI layers, customs EBTI rulings, dated reading, verbatim quote verification, and gap transparency.
- **Skill `setup`** (`/ifg:setup`): sign-in and connection check.

After installing, connect IFG once: **Customize -> Connectors -> IFG -> Connect** on claude.ai (https://claude.ai/customize/connectors), or `/mcp` in Claude Code. An IFG account is required (7-day free trial, no card required; when it ends, access simply stops unless you subscribe).

- Website: https://ifg.tax
- Connect guide: https://ifg.tax/connect
- Security: https://ifg.tax/security
- Technical specification: https://ifg.tax/ifg-mcp-specification.pdf
- Privacy policy: https://ifg.tax/privacy-policy
- Terms: https://ifg.tax/terms-and-conditions
- Support: contact@ifg.tax

IFG is a documentary infrastructure: the professional and their assistant remain responsible for legal analysis and conclusions.

---

# IFG pour Claude

**Le droit fiscal et douanier européen, en vigueur à la date des faits.** Les textes primaires à la date du fait générateur, avec statut d'applicabilité, versions passées et effets à venir, contrôle des citations mot pour mot et lien cliquable vers l'éditeur source : États membres de l'Union européenne (dont l'outre-mer français), Suisse et cantons, Allemagne et Länder, Belgique et régions, Royaume-Uni, Norvège, Monaco, Andorre et Liechtenstein, conventions fiscales bilatérales et avenants (effets MLI impôt par impôt), droit de l'Union européenne, commentaires du Modèle OCDE, Modèle ONU et renseignements tarifaires contraignants douaniers européens (RTC / EBTI).

IFG fournit et contrôle les textes via 8 outils MCP (dont `cross_border_sources` et `check_sources`), l'analyse reste la vôtre. Après l'installation, connectez IFG une fois : **Personnaliser -> Connecteurs -> IFG -> Connecter** sur claude.ai (https://claude.ai/customize/connectors), ou `/mcp` dans Claude Code. Essai gratuit de 7 jours sans carte bancaire. Site : https://ifg.tax · Contact : contact@ifg.tax
