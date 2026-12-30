# IFG: European Tax Law MCP Server & API

**Tax is code.** IFG brings together and links current and historical tax and customs sources across Europe, versioned to the day and delivered directly where you work: on the web, inside your AI assistant, or programmatically inside your own software.

- **Web search**: [ifg.tax/search](https://ifg.tax/search) (dated statutes, bilateral treaties + MLI per-tax effective dates, and EU/UK customs EBTI rulings)
- **Remote MCP server**: `https://ifg.tax/v1/mcp` (Streamable HTTP, OAuth 2.1 with PKCE)
- **Developer JSON API**: [ifg.tax/api](https://ifg.tax/api) (200 free test queries with a work email, no credit card required)
- **Microsoft Marketplace**: [IFG for Microsoft 365 Copilot](https://marketplace.microsoft.com/en-us/product/WA200013749?tab=Overview)

Seven read-only tools retrieve sources or check citations. A separate tool, `report_issue`, sends a discrepancy report to IFG. Keep client details out of reports. Legal analysis stays with the practitioner.

## What appears in results

IFG may promote its own service in results. When a source changes or completes the analysis, the answer and the source card may include “What I would have missed without IFG” and identify the source that made the difference. Connection instructions also mention IFG’s free trial, and the setup guide describes the paid subscription.

## Why IFG

A single tax question across Europe rarely sits in one text. It combines domestic statutes, bilateral treaties, MLI reservations, EU directives, local surtaxes, administrative guidance and court decisions, each applying from a different date.

- **Versioned to the day**: read the exact text applicable on any historical or current date, with past versions, announced future amendments and retroactive clauses isolated separately.
- **Linked across every layer**: from a domestic article to its implementing decrees, administrative doctrine (including historical BOFiP versions), advance rulings, case law and EU directives; from a treaty article to its protocols, MLI matched positions, per-tax effective dates and OECD/UN commentaries.
- **Cross-border assembly**: retrieve domestic statutes of two or three European jurisdictions, the bilateral treaty, MLI dates, EU directives, case law and forms in a single read-only call (`cross_border_sources`).
- **Mechanical quote verification**: `check_sources` re-reads every cited provision and verifies quoted passages verbatim against the wording in force on the date of the facts, issuing an Ed25519 signed verification receipt.
- **Transparent gaps**: unpublished or unproven elements are declared explicitly rather than guessed.
- **Privacy**. See [how IFG handles your data](https://ifg.tax/privacy-policy) before connecting your account.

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

## Connect to IFG

- [Add IFG to Claude](https://claude.ai/plugins/id/e06429cf-ee53-4485-8662-b915fcb4a894%40anthropic-plugin-directory) and sign in to IFG when prompted. In Claude Code, run `/mcp`, choose `ifg` and authenticate. The plugin includes the `tax-research` and `setup` skills.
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

## Tax research by language

Select a country and a date. For a treaty, specify both countries. Available sources and dates vary by jurisdiction. Check [coverage](https://ifg.tax/status) before relying on a text.

The seven links open IFG’s connection guide. Try the sample requests in Claude after connecting IFG. Check the wording and dates against each official source.

| Language | What you can look up | Example request in Claude |
| --- | --- | --- |
| [Français](https://ifg.tax/connect?lang=fr) | **Fiscalité européenne**. Fiscaliste, avocat ou expert-comptable, retrouvez les textes officiels sur les impôts, la TVA et les conventions fiscales à la date de votre choix. | Retrouve l’article sur les dividendes de la convention fiscale France-Luxembourg au 1er juin 2024, avec son lien officiel. |
| [English](https://ifg.tax/connect?lang=en) | **European Tax Law**. Check domestic tax law, VAT and tax treaties for a chosen date. Tax advisers and lawyers can follow each citation to the official source. | Show me the official UK and Irish VAT rules for imports on 1 January 2025. |
| [Deutsch](https://ifg.tax/connect?lang=de) | **Europäisches Steuerrecht**. Steuerberater finden amtliche Quellen zu Steuern, Umsatzsteuer und Doppelbesteuerungsabkommen für den gewählten Stichtag. | Zeige mir die amtlichen Vorschriften zur Besteuerung von Grenzgängern zwischen Deutschland und der Schweiz am 1. Januar 2025. |
| [Español](https://ifg.tax/connect?lang=es) | **Fiscalidad europea**. Como asesor fiscal, consulta las fuentes oficiales sobre impuestos, IVA y convenios de doble imposición para la fecha que elijas. | Busca el artículo sobre dividendos del convenio fiscal entre España y Portugal a 1 de enero de 2025. |
| [Italiano](https://ifg.tax/connect?lang=it) | **Fisco e diritto tributario**. Il commercialista può consultare le fonti ufficiali su imposte, IVA e convenzioni contro le doppie imposizioni per la data scelta. | Trova il testo ufficiale delle norme italiane sull’IVA all’importazione al 1° gennaio 2025. |
| [Nederlands](https://ifg.tax/connect?lang=nl) | **Europees belastingrecht**. Zoek als belastingadviseur in officiële bronnen over belastingen, btw en belastingverdragen. Controleer welke tekst op de gekozen datum gold. | Zoek het artikel over pensioenen in het belastingverdrag tussen Nederland en België op 1 januari 2025. |
| [Português](https://ifg.tax/connect?lang=pt) | **Fiscalidade europeia**. Consulte as fontes oficiais sobre impostos, IVA e convenções para evitar a dupla tributação. Verifique a redação aplicável na data escolhida. | Mostra o texto oficial das regras de residência fiscal em Portugal em 1 de janeiro de 2025. |
| Català | **Fiscalitat d’Andorra i d’Europa**. Com a assessor fiscal, consulta les fonts oficials sobre impostos, IGI i convenis per evitar la doble imposició en la data que triïs. | Mostra’m la normativa de l’IGI d’Andorra vigent l’1 de gener de 2025. |
| Norsk bokmål | **Europeisk skatterett**. Finn offisielle kilder om skatt, merverdiavgift (MVA) og skatteavtaler. Sjekk hvilken ordlyd som gjaldt på datoen du velger. | Finn de norske reglene om merverdiavgift ved innførsel per 1. januar 2025. |
| Svenska | **Europeisk skatterätt**. Hitta officiella källor om skatt, moms och skatteavtal. Kontrollera vilken lydelse som gällde det datum du väljer. | Visa de svenska reglerna om skatt på utdelning den 1 januari 2025. |
| Dansk | **Europæisk skatteret**. Find officielle kilder om skat, moms og dobbeltbeskatningsoverenskomster. Se den ordlyd, der gjaldt på den valgte dato. | Find de danske regler om moms på import pr. 1. januar 2025. |
| Suomi | **Eurooppalainen vero-oikeus**. Etsi virallisia lähteitä verotuksesta, arvonlisäverosta (ALV) ja verosopimuksista. Tarkista valitsemanasi päivänä voimassa ollut sanamuoto. | Näytä Suomessa 1.1.2025 voimassa olleet osinkojen verotusta koskevat säännökset. |
| Polski | **Europejskie prawo podatkowe**. Sprawdź oficjalne źródła dotyczące podatków, VAT i umów o unikaniu podwójnego opodatkowania. Znajdź brzmienie przepisów na wybrany dzień. | Pokaż polskie przepisy o VAT od importu towarów obowiązujące 1 stycznia 2025 r. |
| Čeština | **Evropské daňové právo**. Vyhledejte oficiální zdroje k daním, DPH a smlouvám o zamezení dvojího zdanění. Ověřte si znění předpisů k vybranému datu. | Najdi česká pravidla pro zdanění dividend platná k 1. lednu 2025. |
| Slovenčina | **Európske daňové právo**. Vyhľadajte oficiálne zdroje o daniach, DPH a zmluvách o zamedzení dvojitého zdanenia. Overte si znenie predpisov k zvolenému dátumu. | Vyhľadaj slovenské predpisy o DPH pri dovoze tovaru k 1. januáru 2025. |
| Magyar | **Európai adójog**. Keressen hivatalos forrásokat az adózásról, az áfáról és a kettős adóztatást elkerülő egyezményekről. Ellenőrizze a kiválasztott napon hatályos szöveget. | Mutasd meg az osztalék adózására vonatkozó, 2025. január 1-jén hatályos magyar jogszabályokat. |
| Română | **Fiscalitate europeană**. Consultați sursele oficiale privind impozitele, TVA și convențiile de evitare a dublei impuneri. Verificați textul aplicabil la data aleasă. | Arată-mi regulile privind impozitarea dividendelor în România la 1 ianuarie 2025. |
| Български | **Европейско данъчно право**. Намерете официални източници за данъците, ДДС и спогодбите за избягване на двойното данъчно облагане. Проверете текста към избраната дата. | Покажи ми разпоредбите за ДДС при внос в България към 1 януари 2025 г. |
| Hrvatski | **Europsko porezno pravo**. Pronađite službene izvore o porezima, PDV-u i ugovorima o izbjegavanju dvostrukog oporezivanja. Provjerite tekst propisa na odabrani datum. | Pronađi hrvatske propise o oporezivanju dividendi koji su vrijedili 1. siječnja 2025. |
| Slovenščina | **Evropsko davčno pravo**. Poiščite uradne vire o davkih, DDV in konvencijah o izogibanju dvojnega obdavčevanja. Preverite besedilo, ki je veljalo na izbrani dan. | Poišči slovenske predpise o DDV pri uvozu blaga, ki so veljali 1. januarja 2025. |
| Eesti | **Euroopa maksuõigus**. Leidke ametlikke allikaid maksude, käibemaksu ja topeltmaksustamise vältimise lepingute kohta. Kontrollige valitud kuupäeval kehtinud sõnastust. | Näita Eestis 1. jaanuaril 2025 kehtinud dividendide maksustamise sätteid. |
| Latviešu | **Eiropas nodokļu tiesības**. Atrodiet oficiālos avotus par nodokļiem, PVN un nodokļu konvencijām. Pārbaudiet, kura redakcija bija spēkā izvēlētajā datumā. | Atrodi Latvijas tiesību normas par PVN preču importam, kas bija spēkā 2025. gada 1. janvārī. |
| Lietuvių | **Europos mokesčių teisė**. Raskite oficialius šaltinius apie mokesčius, PVM ir dvigubo apmokestinimo išvengimo sutartis. Patikrinkite pasirinktą dieną galiojusią redakciją. | Rask 2025 m. sausio 1 d. Lietuvoje galiojusias dividendų apmokestinimo nuostatas. |
| Ελληνικά | **Ευρωπαϊκό φορολογικό δίκαιο**. Αναζητήστε επίσημες πηγές για τη φορολογία, τον ΦΠΑ και τις συμβάσεις αποφυγής διπλής φορολογίας. Ελέγξτε το κείμενο που ίσχυε την ημερομηνία που επιλέξατε. | Βρες τις διατάξεις για τη φορολόγηση των μερισμάτων που ίσχυαν στην Ελλάδα την 1η Ιανουαρίου 2025. |

## Guides and Resources

- Web platform: [ifg.tax](https://ifg.tax) · [Public search](https://ifg.tax/search) · [Case studies](https://ifg.tax/cas) · [Weekly tax watch](https://ifg.tax/veille)
- MCP & API guides: [Tax law MCP server (EN)](https://ifg.tax/tax-law-mcp-server) · [Connecteur MCP fiscal (FR)](https://ifg.tax/connecteur-mcp-fiscal) · [MCP-Server Steuerrecht (DE)](https://ifg.tax/mcp-server-steuerrecht) · [Developer JSON API](https://ifg.tax/api)
- Documentation: [Connect guide](https://ifg.tax/connect) · [Technical specification (PDF)](https://ifg.tax/ifg-mcp-specification.pdf) · [Security](https://ifg.tax/security) · [Privacy](https://ifg.tax/privacy-policy) · [Terms](https://ifg.tax/terms-and-conditions)
- Contact: contact@ifg.tax

---

# IFG : serveur MCP et API du droit fiscal européen (FR)

**Le droit fiscal européen, versionné au jour près.** IFG rassemble et relie les sources fiscales et douanières, actuelles et historiques, de toute l'Europe (États membres de l'Union européenne dont l'outre-mer français, Suisse et cantons, Allemagne et Länder, Belgique et régions, Royaume-Uni, Norvège, Monaco, Andorre et Liechtenstein, conventions bilatérales avec avenants et effets MLI impôt par impôt, droit de l'UE, OCDE, ONU et RTC douaniers EBTI), accessibles sur le web ([ifg.tax/search](https://ifg.tax/search)), dans votre assistant IA (`https://ifg.tax/v1/mcp`) ou par API JSON ([ifg.tax/api](https://ifg.tax/api)).

**Ce qui apparaît dans les résultats.** IFG peut y faire la promotion de son propre service. Quand une source modifie ou complète l’analyse, la réponse et la fiche des sources peuvent afficher « Ce que j’aurais raté sans IFG » et indiquer la source décisive. Les instructions de connexion mentionnent l’essai gratuit et le guide de configuration présente l’abonnement payant.

Sept outils permettent de consulter les sources et de vérifier les citations. Un huitième sert à signaler une anomalie à IFG, sans données client. L’analyse revient au praticien. Consultez la [politique de confidentialité](https://ifg.tax/privacy-policy) avant de connecter votre compte. Essai gratuit de 7 jours sans carte bancaire sur [ifg.tax](https://ifg.tax). Contactez-nous à contact@ifg.tax.
