# Operation 404

# OSINT Field Guide

**326 tools and resources · 29 categories · CLI, web, GUI, APIs and public datasets**

Prepared for Dave • Research edition: 5 December 2026

A working reference for asking better questions, finding evidence, understanding what a tool actually does, and explaining what the results can support.

## What is in this guide

The catalogue contains 322 regular entries and 4 historical or reliability references. It includes dedicated OSINT applications, official public records, ordinary websites with useful public information, and supporting analysis utilities. Each is included for a distinct investigative job; being listed does not mean it is a standalone intelligence platform.

This is broad coverage rather than a claim to contain every existing tool. The ecosystem changes too quickly for a permanent exhaustive list. It deliberately combines familiar names with less obvious sources, while avoiding duplicate names for the same product just to increase the count.

**Research boundary:** official websites, documentation, repositories and first-party search excerpts were reviewed. No tools were installed or run against targets, and no paid entitlement or live lookup was tested. Entries disclose limited retrieval, old projects and restricted access where observed. Advertised capability is not independently measured accuracy.

Every catalogue title links to its official site, repository or documentation. Supporting links appear where a different primary page explains the capability or caveat. The Markdown and CSV preserve clickable or plain URLs for easy reuse.

## Your useful unit of progress

Choose one question, gather a small amount of evidence, and explain the result in your own words. You do not need to memorize this directory. The skill is choosing a source, understanding its visibility and limits, and deciding what to check next.

A good finding says: “This source recorded this observation at this time; this is what I infer; this is what would confirm or disprove it.” That is a stronger result than a long unexamined list of hits.

# How to choose a tool

| Question | Start here | What the result still needs |
| --- | --- | --- |
| What names and services are associated with this authorized domain? | ICANN Lookup; crt.sh / Cert Spotter; DNSDumpster; SecurityTrails; Shodan or Censys | Ownership, scope, recency and current-state checks. |
| What did this website expose in the past? | Wayback Machine; Common Crawl; Arquivo.pt; gau or waymore | Capture dates, gaps and corroboration against the current site. |
| Does this public handle have other credible public links? | Native platform search; Sherlock or Maigret; Gravatar; Keyoxide | Independent corroboration; a reused handle is not identity proof. |
| Where did this image or video come from? | ExifTool; Lens; TinEye; InVID; maps and historical imagery | Original files, timestamp context and independent location clues. |
| Is this organization who it claims to be? | Official registry; GLEIF; SEC or Companies House; public filings | Jurisdiction, unique identifiers, document dates and clone-identity checks. |
| What technologies might a company use? | Published jobs; procurement notices; public code; BuiltWith / Wappalyzer | A clue or planned requirement is not evidence of current deployment. |
| Is this indicator associated with harmful activity? | Existing threat-index records; GreyNoise; abuse.ch; AbuseIPDB | Observation dates, reassigned IPs, shared hosting and source reliability. |
| How do I preserve and explain the evidence? | SingleFile / ArchiveWeb.page; hashes; Zotero; a case notebook | Provenance, original files, reproducible queries and explicit uncertainty. |

## Read the interaction field before running a tool

| Mode | What happens | Examples |
| --- | --- | --- |
| Local processing | Works on data you already possess; optional plugins or sync can change this. | ExifTool, jq, QGIS, hashing. |
| Third-party index query | Asks a provider about its existing observations. The provider sees the query. | CT search, passive DNS, public-record indexes. |
| Direct retrieval | Contacts a website or service and may load scripts, images or redirects. | Browser visits, curl, crawling, profile checks. |
| Active validation | Probes behavior or tests whether a resource/account/credential works. | Account enumeration, DNS brute force, HTTP probing, secret verification. |
| Submission or upload | Gives a provider new material; retention, sharing and possible rescanning matter. | URL scanning, file analysis, image uploads, hosted archives. |

“Passive” depends on the operation, not the brand name. Searching a stored scan and submitting a new scan can have different effects. Likewise, a framework may combine index lookups with direct probes. Use account or credential validation only when that action is included in the engagement or lab scope.

For example, [VirusTotal’s current documentation](https://docs.virustotal.com/docs/virustotal-intelligence-introduction) states that indicators submitted or queried through its web interface are scanned and added to its dataset. [holehe](https://github.com/megadose/holehe) uses account-related endpoints. Neither deserves an automatic “private and invisible” label.

## Interface and access labels

CLI = terminal; GUI = desktop application; Web = browser interface, sometimes self-hosted; API = programmatic interface; Library = code component; Dataset = downloadable records. Mobile and browser extensions are marked separately. “Free” does not imply unlimited use or unrestricted commercial rights. Prices, quotas, researcher eligibility and API plans should be rechecked before relying on them.

# A practical starter set for Operation 404

This is a suggested learning order, not an installation checklist. Start with browser resources and a few local utilities; add automation once you can explain the underlying evidence.

| Skill to practice | Small tool set | A concrete result |
| --- | --- | --- |
| Search deliberately | Google Advanced Search + a second independent index | Five relevant primary sources with recorded queries. |
| Understand a domain | ICANN Lookup + crt.sh / Cert Spotter + DNSDumpster | A candidate asset list with the reason each name belongs on it. |
| Understand network context | RIPEstat or bgp.tools + IPinfo | Separate network provider from customer ownership. |
| Read historical exposure | Shodan or Censys + Wayback Machine | A dated observation and a plan to validate it. |
| Read media evidence | ExifTool + TinEye / Lens | Separate file metadata, index history and visual observations. |
| Preserve sources | SingleFile + sha256sum + a notebook | A preserved source with time, URL, hash and limitations. |
| Analyze data | jq + a spreadsheet; OpenRefine when needed | A clean table whose rows still point to original sources. |
| Investigate organizations | Official registry + procurement/job pages | A short company profile with unique identifiers and dated claims. |

For your pentesting goal, prioritize domain and infrastructure research, website history, public code, technology evidence, and reporting. Image, corporate and financial research expand your ability to understand a scenario; they do not need to compete with your current lab priorities.

## An evidence ladder

1. **Observation:** a certificate index lists a hostname on a particular certificate.
2. **Hypothesis:** the hostname may relate to the organization in scope.
3. **Corroboration:** another independent source supports the relationship.
4. **Validation:** a permitted current-state check tests the hypothesis.
5. **Finding:** the evidence, impact, uncertainty and next action are documented.

Do not skip from observation to finding. Two sites repeating the same upstream dataset are one underlying source, not two independent confirmations.

# Unconventional sources: why they matter

## The PayPal example

Your instructor’s example is plausible, but it is conditional. [PayPal’s search-privacy documentation](https://securepayments.paypal.com/us/cshelp/article/search-privacy-settings-help1077) describes controls for discovery by identifiers such as email, phone, name or username. [PayPal.Me terms](https://www.paypal.com/us/legalhub/paypal/paypalme-tnc?locale.x=en_US) describe information visible on an enabled profile. This is not a universal email-to-legal-name lookup.

The useful investigation is to corroborate an already public payment handle with the profile information and links its owner exposes. Settings, region and account availability affect what is visible. A displayed name could belong to a business, an impersonator or a compromised account; no match could simply reflect privacy settings. The workflow needs no payment, money request or recovery message.

| Overlooked surface | Potentially useful evidence | Keep this distinction clear |
| --- | --- | --- |
| Public payment and creator pages | Handles, public descriptions, business imagery and voluntary links. | Visible profile information is not verified account ownership. |
| Advertising libraries | Ad creatives, advertisers, destination links and dates. | An ad record is not proof of who controls the landing page today. |
| Jobs and procurement | Technology requirements, vendors, migrations and locations. | Hiring intent and tender requirements are not deployed architecture. |
| FCC equipment filings | Product model, grantee and public technical exhibits. | Device certification does not identify its current user. |
| Package registries and signing logs | Publisher metadata, dependency links and build/signing events. | Publisher identity and signed provenance do not guarantee safe code. |
| Public site structure | Sitemaps, source, response headers and public linked assets. | A disclosed path is not permission to bypass access controls. |
| Corporate and charity filings | Legal identifiers, directors or officers, addresses and dated filings. | Incorporation or registration does not prove a venture is legitimate. |
| Historical maps and weather | Changed geography, terrain and environmental consistency. | A matching scene or condition rarely identifies a unique time/place. |

For website structure, Google documents the purposes of [robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro) and [sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview). They are useful public clues when present; robots.txt is not an authentication boundary, and a sitemap is not a complete inventory.

# Catalogue map

The category numbers below match the sections that follow. Each entry has a stable OS identifier for notes and CSV filtering. Tool names are links; supporting source links follow the entry. PDF search also works on names, descriptions and identifiers.

- 01. Search engines and discovery directories (12)
- 02. Frameworks, graphing and analyst workspaces (14)
- 03. Domains, DNS, certificates, and registration (24)
- 04. Internet exposure, IP addresses, ASNs, and routing (19)
- 05. Website technology, crawling, and public application metadata (12)
- 06. Web archives, historical URLs, and website correlation (11)
- 07. Public code, packages, and software supply-chain research (17)
- 08. Cloud assets and provider attribution (5)
- 09. Threat intelligence and indicator enrichment (9)
- 10. Vulnerability and threat-reference sources (6)
- 11. Usernames, email and public identity leads (18)
- 12. Phone number context (5)
- 13. Breach exposure and fraud context (5)
- 14. Public social content and platform research (18)
- 15. Images, video, metadata and provenance (14)
- 16. Public blockchain and cryptocurrency research (11)
- 17. Unconventional public payment and commerce sources (9)
- 18. Advertising transparency sources (3)
- 19. Maps, geolocation, and historical imagery (22)
- 20. Time, weather, and environmental corroboration (4)
- 21. Aviation, maritime, radio, and space records (16)
- 22. Companies, organizations, and regulatory records (14)
- 23. Sanctions and public risk lists (3)
- 24. Procurement, suppliers, and public spending (7)
- 25. Courts and legal publication (6)
- 26. News, archives, and public datasets (11)
- 27. Evidence capture, archives and change monitoring (9)
- 28. Local data, documents and browser inspection (18)
- 29. Historical references and reliability warnings (4)

# 01. Search engines and discovery directories

Start with the question and search coverage. Directories help you discover tools; they do not validate the tools for you.

### OS001 — [Google Advanced Search](https://www.google.com/advanced_search)

Web · Free · Third-party index query

**Use:** Find public pages and documents using exact phrases, domain, date, language and file-type constraints. **Limit:** Indexing is incomplete; a missing result is not proof that a page or document never existed. Search snippets can be stale.

Source review: Official page/docs reviewed.

### OS002 — [Bing](https://www.bing.com/)

Web · Free · Third-party index query

**Use:** Cross-check web and document discovery with a different search index and its supported query operators. **Limit:** Operators differ from Google. Similar-looking snippets are leads, and must be verified at the underlying source.

Source review: Official page/docs reviewed.
Supporting sources: [support.microsoft.com](https://support.microsoft.com/en-us/bing/advanced-search-keywords)

### OS003 — [DuckDuckGo](https://duckduckgo.com/)

Web · Free · Third-party search query

**Use:** Run general web searches and use documented syntax or bang shortcuts to reach specialist search sites. **Limit:** A different search interface is not necessarily an independent underlying index; bangs send the search to another provider.

Source review: Official page/docs reviewed.
Supporting sources: [duckduckgo.com](https://duckduckgo.com/duckduckgo-help-pages/results/syntax)

### OS004 — [Brave Search](https://search.brave.com/)

Web / API · Free web; API plans · Third-party index query

**Use:** Add an independently built web index to discovery, with region, date and content-type filters. **Limit:** Results and coverage differ by query; summaries are not substitutes for reading and preserving the cited page.

Source review: Official page/docs reviewed.
Supporting sources: [search.brave.com](https://search.brave.com/help)

### OS005 — [Mojeek](https://www.mojeek.com/)

Web / API · Free web; API plans · Third-party index query

**Use:** Search a separate crawler-built index when mainstream engines miss smaller or unusual websites. **Limit:** Coverage and ranking differ; do not mistake a new result for independently corroborated evidence.

Source review: Official page/docs reviewed.
Supporting sources: [www.mojeek.com](https://www.mojeek.com/about/)

### OS006 — [SearXNG](https://docs.searxng.org/)

Web / API · Open source; self-hosted or public instances · Queries upstream search providers

**Use:** Combine configurable search engines in a self-hosted metasearch interface. **Limit:** It does not create its own comprehensive index. Public instance operators and upstream services may observe queries.

Source review: Official page/docs reviewed.

### OS007 — [Kagi](https://kagi.com/)

Web · Paid; trial availability varies · Third-party search query

**Use:** Use search lenses, source controls and focused web discovery in a paid search workspace. **Limit:** Account and plan limits apply; personalized ranking can affect reproducibility, so record the query and filters.

Source review: Official page/docs reviewed.
Supporting sources: [help.kagi.com](https://help.kagi.com/kagi/)

### OS008 — [OSINT Framework](https://osintframework.com/)

Web · Free · Directory browsing

**Use:** Navigate a large topic tree to discover tools for an unfamiliar investigative question. **Limit:** A directory entry does not establish current availability, maintenance, accuracy or suitability.

Source review: Official page/docs reviewed.

### OS009 — [Bellingcat Online Investigation Toolkit](https://bellingcat.gitbook.io/toolkit)

Web · Free · Directory browsing

**Use:** Find described and categorized tools for verification, maps, media, archives and investigations. **Limit:** Read each tool note and its restrictions; inclusion is not a guarantee that every feature remains accessible.

Source review: Official page/docs reviewed.

### OS010 — [Awesome OSINT](https://github.com/jivoi/awesome-osint)

Web / Dataset · Free · Directory browsing

**Use:** Browse a community-maintained catalogue covering many OSINT disciplines. **Limit:** Use as a discovery queue, then check original publishers; large lists inevitably contain aging links.

Source review: Official page/docs reviewed.

### OS011 — [IntelTechniques Search Tools](https://inteltechniques.com/tools/)

Web · Free tools; other products separate · Query launchers; destination-dependent

**Use:** Generate searches across public sources from one set of categorized browser forms. **Limit:** These are largely search launchers, not a private master database. Some downstream searches may stop working.

Source review: Official page/docs reviewed.

### OS012 — [OSINT Combine Free Tools](https://www.osintcombine.com/free-osint-tools)

Web · Free tools; commercial platform separate · Tool-dependent web queries

**Use:** Discover small browser-based utilities for public-source research from an OSINT training provider. **Limit:** Check the individual utility and the destination it queries; the free tools are distinct from the paid platform.

Source review: Official page/docs reviewed.

# 02. Frameworks, graphing and analyst workspaces

Organize evidence and relationships. Automated collection and attractive graphs still require source checking.

### OS013 — [SpiderFoot](https://github.com/smicallef/spiderfoot)

CLI / Web · Open source; some integrations paid · Mixed: indexes, APIs and direct probes

**Use:** Automate linked discovery across domains, IPs, emails and other indicators; export results for review. **Limit:** Select modules deliberately. API costs, target contact and false correlations vary; automation does not validate attribution.

Source review: Official page/docs reviewed.

### OS014 — [Recon-ng](https://github.com/lanmaster53/recon-ng)

CLI · Open source; provider/API costs vary · Module-dependent queries and requests

**Use:** Organize modular reconnaissance, collected entities and reports in a repeatable console workflow. **Limit:** Marketplace modules have separate dependencies and reliability. Check what a module actually contacts before running it.

Source review: Official page/docs reviewed.

### OS015 — [Maltego Graph / Community Edition](https://www.maltego.com/)

GUI · Free CE with account/limits; commercial plans · Transform-dependent external queries

**Use:** Explore relationships visually and enrich entities using transforms from multiple data sources. **Limit:** A graph edge can represent an inference or provider claim. CE limits, credits and third-party subscriptions constrain results.

Source review: Official page/docs reviewed.
Supporting sources: [www.maltego.com](https://www.maltego.com/pricing/)

### OS016 — [Trace Labs OSINT VM](https://github.com/tracelabs/tlosint-live)

GUI / CLI · Open source · Depends on installed tools

**Use:** Use a preconfigured research environment that bundles OSINT-oriented applications. **Limit:** A VM is a convenience layer, not automatic anonymity, consent or current tool maintenance. Review bundled versions.

Source review: Official page/docs reviewed.

### OS017 — [Obsidian](https://obsidian.md/)

GUI · Free local core; optional paid services · Local; sync/plugins may contact services

**Use:** Maintain linked case notes, hypotheses, source records and reusable investigation templates. **Limit:** Third-party plugins can process vault contents. Keep observations separate from interpretations in your notes.

Source review: Official page/docs reviewed.

### OS018 — [Zotero](https://www.zotero.org/)

GUI / Browser extension · Free core; optional storage plans · Local capture; optional sync

**Use:** Capture source metadata, organize references and attach documents or notes for a sourced report. **Limit:** Bibliographic metadata is not a complete forensic capture; preserve the underlying page or file where necessary.

Source review: Official page/docs reviewed.
Supporting sources: [www.zotero.org](https://www.zotero.org/support/)

### OS019 — [OpenRefine](https://openrefine.org/)

GUI · Open source · Local; reconciliation may use external APIs

**Use:** Clean messy datasets, cluster spelling variations and reconcile entities against reference sources. **Limit:** Similar names are not necessarily the same entity. Record transformations and manually check important merges.

Source review: Official page/docs reviewed.

### OS020 — [Gephi / Gephi Lite](https://gephi.org/)

GUI / Web · Open source · Local or supplied graph data

**Use:** Visualize and analyze networks such as company relationships, domains or transaction graphs. **Limit:** Layout and centrality can make a relationship look significant without proving its meaning or causality.

Source review: Official page/docs reviewed.

### OS021 — [Kumu](https://kumu.io/)

Web · Free and paid plans · Cloud upload of relationship data

**Use:** Build annotated relationship maps for communicating an investigation to other people. **Limit:** Review project visibility and sharing settings before adding sensitive case material; plan terms vary.

Source review: Official page/docs reviewed.

### OS022 — [Timesketch](https://timesketch.org/)

Web / CLI / API · Open source; self-hosting required · Imported timeline analysis

**Use:** Compare timestamped events and collaborate on evidence timelines. **Limit:** Timezone, clock skew, parser assumptions and event provenance matter more than a visually tidy timeline.

Source review: Official page/docs reviewed.

### OS023 — [Neo4j](https://neo4j.com/)

GUI / CLI / API · Community and commercial editions · Local/self-hosted or cloud graph data

**Use:** Store and query large relationship datasets when spreadsheets become difficult to reason about. **Limit:** Requires data modeling and query skills. An imported relationship remains only as reliable as its source.

Source review: Official page/docs reviewed.
Supporting sources: [neo4j.com](https://neo4j.com/product/)

### OS024 — [MISP](https://www.misp-project.org/)

Web / API · Open source; hosting/provider costs vary · Imported/shared intelligence and integrations

**Use:** Structure indicators, sightings and contextual intelligence for investigation and defensive sharing. **Limit:** Installing MISP does not grant access to every feed. Respect sharing groups and distinguish sightings from attribution.

Source review: Official page/docs reviewed.

### OS025 — [OpenCTI](https://docs.opencti.io/latest/)

Web / API · Open source and commercial offerings · Connector-dependent ingestion/sharing

**Use:** Model threat actors, campaigns, infrastructure and reports with traceable relationships. **Limit:** Connectors and feeds have their own access terms; a platform graph can inherit stale or conflicting source claims.

Source review: Official page/docs reviewed.

### OS026 — [theHarvester](https://github.com/laramies/theHarvester)

CLI / Web / API · Open source; provider keys/limits vary · Source-dependent: index queries, DNS and optional direct checks

**Use:** Collect domain and organization leads across search, certificate, DNS, repository and intelligence sources with retained evidence. **Limit:** Source outcomes can be partial or failed. Optional DNS, HTTP and verification actions have different interaction levels; discovered assets do not expand scope automatically.

Source review: Official page/docs reviewed.

# 03. Domains, DNS, certificates, and registration

Discover candidate names, registration context and historical DNS relationships. Separate existence, resolution and ownership.

### OS027 — [crt.sh](https://crt.sh/)

Web · Free public search · Third-party certificate-transparency index

**Use:** Find certificate names, subdomains, issuers, and historical certificate relationships. **Limit:** A certificate name does not prove a host is live or still owned by the same organization; direct page fetch was blocked during research.

Source review: discovery only — official-page fetch blocked.
Supporting sources: [github.com](https://github.com/crtsh/certwatch_db)

### OS028 — [DNSDumpster](https://dnsdumpster.com/)

Web / API · Free lookup; paid membership/API options · Third-party DNS research service; underlying collection may include DNS queries

**Use:** Map domain hosts and DNS infrastructure, including name servers, mail records, and related hosts. **Limit:** Treat the map as candidate relationships; shared hosting and incomplete collection can mislead attribution.

Source review: official-page checked.

### OS029 — [SecurityTrails](https://securitytrails.com/)

Web / API · Account and API key; commercial plans and plan-dependent access · Third-party DNS and registration index

**Use:** Investigate DNS history, IP relationships, WHOIS-related data, and infrastructure changes. **Limit:** Historical coverage and API quotas depend on the product; old DNS associations are not current ownership proof.

Source review: official-page checked.

### OS030 — [Farsight DNSDB](https://docs.domaintools.com/dnsdb/)

Web / API / CLI · Commercial subscription/API key; access programs vary · Third-party passive-DNS database

**Use:** Pivot between historical DNS names, record data, IP addresses, and observation windows. **Limit:** First/last observation times describe the collection, not necessarily the complete lifetime of a DNS record.

Source review: official-page checked.

### OS031 — [DomainTools Iris](https://www.domaintools.com/platform)

Web / API · Paid platform; account required · Third-party domain intelligence and historical index

**Use:** Correlate registration, DNS, certificates, screenshots, and infrastructure through investigation pivots. **Limit:** Privacy services, shared infrastructure, and changed ownership can produce misleading links between entities.

Source review: official-page checked.

### OS032 — [WhoisXML API](https://www.whoisxmlapi.com/)

Web / API / Downloads · Commercial; trials/free allowances vary by API · Third-party registration, DNS, and certificate datasets

**Use:** Use current/historical WHOIS, reverse WHOIS, DNS, reverse-IP, and certificate datasets for enrichment. **Limit:** Each dataset has separate coverage and licensing; redacted registration fields cannot be assumed recoverable.

Source review: official-page checked.

### OS033 — [ViewDNS.info](https://viewdns.info/)

Web / API · Free web tools; paid API · Mixed: third-party indexes, DNS queries, and optional direct probes

**Use:** Look up reverse-IP relationships, registration history, DNS records, and network information. **Limit:** The site also offers active tools; a historical lookup and a live port scan have different interaction footprints.

Source review: official-page checked.

### OS034 — [ICANN Lookup](https://lookup.icann.org/)

Web · Free public lookup · Registration-data query through authoritative RDAP services

**Use:** Identify registrar, domain status, nameservers, dates, and publicly available registration details. **Limit:** Registration data can be redacted; modern RDAP replaces many legacy WHOIS workflows.

Source review: official-page checked.

### OS035 — [RDAP.org](https://about.rdap.org/)

Web / API · Free public bootstrap service · Third-party bootstrap followed by authoritative registry query

**Use:** Route domain, IP, and ASN registration queries to the appropriate RDAP server. **Limit:** The redirect service does not create or unredact registry data; downstream rate limits still apply.

Source review: official-page checked.

### OS036 — [SSLMate Cert Spotter / Certificate Search](https://sslmate.com/certspotter/)

Web / API · Free and paid options; API/account terms vary · Third-party certificate-transparency monitoring/index

**Use:** Monitor certificate issuance and discover names appearing in certificate records. **Limit:** Certificate discovery is incomplete asset discovery: non-TLS services and unlogged internal certificates will be absent.

Source review: official-page checked.

### OS037 — [Merklemap](https://www.merklemap.com/)

Web / API · Freemium; account/API plans · Third-party certificate-transparency index

**Use:** Search certificate-derived domains and subdomains and monitor newly observed names. **Limit:** Newly issued or logged certificates do not establish that the associated site is deployed or malicious.

Source review: official-page checked.

### OS038 — [Subfinder](https://docs.projectdiscovery.io/opensource/subfinder/overview)

CLI · Free open source; some data-source API keys/paid access · Third-party source enumeration; optional resolution adds DNS traffic

**Use:** Aggregate passive subdomain discoveries from certificate, DNS, and other external providers. **Limit:** A successful run only reflects enabled, working sources; missing API keys and provider changes reduce coverage.

Source review: official-page checked.

### OS039 — [OWASP Amass](https://github.com/owasp-amass/amass)

CLI · Free open source; external source subscriptions may apply · Mixed third-party discovery and active reconnaissance

**Use:** Build a broader infrastructure and asset map from public information and reconnaissance. **Limit:** Mode, configuration, and version matter: Amass must not be assumed passive simply because it is an OSINT tool.

Source review: official-page checked.

### OS040 — [Findomain](https://github.com/Findomain/Findomain)

CLI · Open-source core; source/API and service features may require accounts · Mixed indexes plus optional DNS, HTTP, screenshots, and port scanning

**Use:** Find subdomains and support recurring asset monitoring and validation. **Limit:** Several optional capabilities contact hosts directly; select the collection mode deliberately.

Source review: official-page checked.

### OS041 — [assetfinder](https://github.com/tomnomnom/assetfinder)

CLI · Free open source; optional provider keys · Third-party indexes/APIs

**Use:** Collect domains and subdomains potentially related to a supplied domain. **Limit:** Some listed upstream sources may change or disappear; verify useful sources instead of trusting a silent empty result.

Source review: official-page checked.

### OS042 — [dnsx](https://github.com/projectdiscovery/dnsx)

CLI · Free open source · Active DNS queries, with brute-force functionality available

**Use:** Resolve candidate names, query multiple record types, and filter wildcard DNS results. **Limit:** Resolution is network interaction; wildcard answers and resolver behavior can create false positives.

Source review: official-page checked.

### OS043 — [DNSRecon](https://github.com/darkoperator/dnsrecon)

CLI · Free open source · Active DNS enumeration; mode-dependent additional checks

**Use:** Inspect DNS records and perform authorized DNS enumeration. **Limit:** Brute force and zone-transfer attempts are active reconnaissance and should be scoped separately from index searches.

Source review: official-page checked.

### OS044 — [MassDNS](https://github.com/blechschmidt/massdns)

CLI · Free open source · High-volume active DNS resolution

**Use:** Resolve large candidate-domain lists efficiently. **Limit:** High concurrency can burden resolvers; results require wildcard filtering, validation, and appropriate rate limits.

Source review: official-page checked.

### OS045 — [shuffledns](https://github.com/projectdiscovery/shuffledns)

CLI · Free open source; requires MassDNS · Active DNS resolution and brute-force enumeration

**Use:** Resolve candidates and discover valid subdomains with wildcard handling. **Limit:** This is explicitly active enumeration, not a passive public-record search.

Source review: official-page checked.

### OS046 — [Knockpy](https://github.com/guelfoweb/knockpy)

CLI · Free open source · Mixed passive sources, DNS/HTTP validation, and brute-force modes

**Use:** Enumerate subdomains and inspect associated HTTP, TLS, and address information. **Limit:** Current features include active validation and zone-transfer checks; review behavior before running against a scoped domain.

Source review: official-page checked.

### OS047 — [dig (BIND utilities)](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility)

CLI · Free open source · DNS queries to a resolver or authoritative server

**Use:** Inspect DNS answers, TTLs, nameservers, and record types; validate index-derived claims. **Limit:** A DNS answer is a point-in-time observation; resolver cache, split DNS, and geography can change what you see.

Source review: official-page checked.

### OS048 — [dnstwist](https://github.com/elceef/dnstwist)

CLI / Web · Free open source · Local name generation; optional DNS/HTTP/browser checks are active

**Use:** Generate lookalike domain candidates and compare registered/live sites for brand impersonation. **Limit:** Name similarity is a lead, not proof of fraud; website comparison makes live requests.

Source review: official-page checked.

### OS049 — [dnstwister](https://dnstwister.com/)

Web · Free checks; paid monitoring · Service-mediated lookalike-domain discovery and monitoring

**Use:** Check typo and impersonation candidates around a brand domain. **Limit:** A registered lookalike can be innocent; corroborate use and timestamps before labeling it malicious.

Source review: official-page checked.

### OS050 — [RapidDNS](https://rapiddns.io/)

Web · Free/freemium; account limits vary · Third-party DNS index

**Use:** Search subdomains and domain/IP associations from collected DNS records. **Limit:** Shared IPs and stale records can create false ownership associations.

Source review: official-page checked.

# 04. Internet exposure, IP addresses, ASNs, and routing

Understand observed services, routing and network providers. Shared infrastructure and old observations complicate attribution.

### OS051 — [Shodan](https://www.shodan.io/)

Web / API / CLI · Freemium; accounts and paid capabilities · Third-party scan index; on-demand scans are separate active actions

**Use:** Search service banners, host metadata, certificates, and observed Internet-facing services. **Limit:** A banner is an observation from a scan, not proof a vulnerability is exploitable; check observation date.

Source review: official-page checked.

### OS052 — [Censys](https://censys.com/)

Web / API · Free/account-limited and commercial access vary by platform · Third-party Internet scan and certificate index

**Use:** Investigate hosts, services, certificates, websites, and infrastructure relationships. **Limit:** Current product entry point is the Censys Platform; older Search tutorials and query syntax may not match it.

Source review: official-page checked.

### OS053 — [Netlas](https://netlas.io/)

Web / API / CLI · Freemium; API account and commercial plans · Third-party scan/DNS/registration index; optional scans are active

**Use:** Search network responses, certificates, DNS and WHOIS data, and exposed services. **Limit:** Existing index research and launching a new scan are different actions; verify freshness and scope.

Source review: official-page checked.

### OS054 — [FOFA](https://en.fofa.info/)

Web / API · Account-based freemium/commercial access · Third-party Internet exposure index

**Use:** Search observed Internet assets using service, certificate, icon, and response characteristics. **Limit:** Dataset and export/API entitlements vary; matching a fingerprint does not establish ownership.

Source review: official-page checked.

### OS055 — [ZoomEye](https://www.zoomeye.ai/)

Web / API / CLI · Freemium; account/API access and commercial plans · Third-party Internet scan index; on-demand scans are active

**Use:** Find service and device fingerprints and pivot across exposed Internet infrastructure. **Limit:** Use the current official domain; old tutorials may point to former domains or interfaces.

Source review: official-page checked.

### OS056 — [Criminal IP](https://search.criminalip.io/)

Web / API · Freemium; account and paid options · Third-party asset/threat index; domain analysis may trigger collection

**Use:** Enrich IPs and domains with exposure and risk context. **Limit:** Reputation scores need corroboration and dates; distinguish existing records from newly requested analysis.

Source review: official-page checked.

### OS057 — [ONYPHE](https://www.onyphe.com/)

Web / API · Commercial; access and trial options vary · Third-party exposure, routing, DNS, and threat datasets

**Use:** Correlate Internet-facing infrastructure and historical exposure observations. **Limit:** The product spans multiple datasets; determine which observation supports each conclusion.

Source review: official-page checked.

### OS058 — [LeakIX](https://leakix.net/)

Web / API · Free/account-limited and paid options · Third-party service and exposure index

**Use:** Discover publicly indexed service metadata and reported exposure leads. **Limit:** A search hit is not permission to retrieve exposed private files; validate only within the assessment scope.

Source review: official-page checked.

### OS059 — [IPinfo](https://ipinfo.io/)

Web / API / CLI / Downloads · Freemium; API tokens and commercial datasets · Third-party IP enrichment datasets

**Use:** Map addresses to ASNs, networks, hosting/privacy classifications, and approximate geography. **Limit:** IP geolocation identifies network context, not a person's precise location or identity.

Source review: official-page checked.

### OS060 — [IP2Location](https://www.ip2location.com/)

Web / API / Downloads · Free limited lookup/LITE data; commercial products · Third-party IP geolocation and proxy datasets

**Use:** Add geography, provider, and network-type context to IP observations. **Limit:** Geolocation precision and proxy detection vary; do not equate an IP result with a home address.

Source review: official-page checked.

### OS061 — [RIPEstat](https://stat.ripe.net/)

Web / API · Public access; terms/rate limits apply · Third-party and registry-derived routing datasets

**Use:** Examine prefixes, ASNs, routing history, visibility, and network relationships. **Limit:** Routes and allocations change over time; align the data's observation window with the event being investigated.

Source review: official-page checked.

### OS062 — [RIPE Database](https://apps.db.ripe.net/db-web-ui/query)

Web / API / CLI · Free public queries; query restrictions apply · Authoritative registry queries

**Use:** Research IP allocations, ASNs, routing-policy objects, and network contacts in the RIPE region. **Limit:** Registry contacts and allocation holders need not be the operator of a specific hosted service.

Source review: official interface checked — JavaScript-limited content.

### OS063 — [ARIN Whois/RDAP](https://search.arin.net/rdap/)

Web / API · Free public registration lookup · Authoritative registry queries

**Use:** Look up North American network registrations, organization records, IP blocks, and ASNs. **Limit:** Registration denotes resource allocation, not necessarily the tenant or user currently generating traffic.

Source review: official-page checked.

### OS064 — [APNIC Whois](https://wq.apnic.net/static/search.html)

Web / CLI · Free public queries; terms apply · Authoritative registry queries

**Use:** Investigate Asia-Pacific IP allocations, ASNs, routing objects, and published network contacts. **Limit:** Use the relevant regional registry and corroborate reallocations or downstream delegations.

Source review: official-page checked.

### OS065 — [Hurricane Electric BGP Toolkit](https://bgp.he.net/)

Web · Free public web access · Third-party routing and registry aggregation

**Use:** Explore ASN peers, announced prefixes, address space, and routing relationships. **Limit:** An ASN or shared upstream connection does not prove two services have a common owner.

Source review: official-page checked.

### OS066 — [bgp.tools](https://bgp.tools/)

Web / API · Free public views; commercial monitoring/API features · Third-party BGP observations and enrichment

**Use:** Inspect route announcements, ASNs, prefix visibility, and routing changes. **Limit:** BGP observations depend on vantage points and collection time.

Source review: official-page checked.

### OS067 — [PeeringDB](https://www.peeringdb.com/)

Web / API · Free public database; account for some functions · Third-party user-maintained infrastructure directory

**Use:** Identify networks, Internet exchanges, facilities, and published interconnection information. **Limit:** Records are maintained by participants and may be incomplete or stale.

Source review: official-page checked.

### OS068 — [Team Cymru IP-to-ASN Mapping](https://www.team-cymru.com/ip-asn-mapping)

DNS / WHOIS · Free public community service; limits apply · Third-party routing-derived mappings

**Use:** Convert IP addresses into likely originating ASN and network context. **Limit:** Origin ASN is routing information, not reliable attribution to an individual or customer.

Source review: official-page checked.

### OS069 — [CAIDA AS Rank](https://asrank.caida.org/)

Web / API · Free public dataset/interface · Third-party inferred AS relationship dataset

**Use:** Understand network relationships and relative AS reach through customer-cone analysis. **Limit:** The ranking is a model of network reach; it is not a ranking of security, traffic volume, or company size.

Source review: official-page checked.

# 05. Website technology, crawling, and public application metadata

Inspect public web behavior and technology clues. Many of these tools contact the website directly.

### OS070 — [urlscan.io](https://urlscan.io/)

Web / API · Freemium; account and paid features · Third-party search for existing scans; submissions actively visit websites

**Use:** Search historical page requests, redirects, screenshots, certificates, and linked infrastructure. **Limit:** New scans can disclose submitted URLs and visit the target; select visibility carefully and exclude secrets.

Source review: official-page checked.

### OS071 — [Wappalyzer](https://www.wappalyzer.com/)

Web / API / Browser extension · Freemium; commercial data/API · Existing lookup data or direct website observation through the extension

**Use:** Identify likely frameworks, CMSs, analytics, ecommerce, and other web technologies. **Limit:** Fingerprints are probabilistic and may reflect old assets or third-party scripts rather than the backend.

Source review: official-page checked.

### OS072 — [BuiltWith](https://builtwith.com/)

Web / API / Browser extension · Free basic lookup; paid reporting/API · Third-party technology index; browser features observe visited pages

**Use:** Research current/historical web technologies and find sites sharing particular components. **Limit:** Shared technologies or tracking snippets alone are insufficient to attribute sites to one owner.

Source review: official-page checked.

### OS073 — [WhatWeb](https://github.com/urbanadventurer/WhatWeb)

CLI · Free open source · Direct HTTP requests; more aggressive modes add probes

**Use:** Fingerprint web servers, CMSs, libraries, and response characteristics. **Limit:** Even its low-aggression mode sends an HTTP request; more aggressive modes belong in authorized reconnaissance.

Source review: official-page checked.

### OS074 — [webanalyze](https://github.com/rverton/webanalyze)

CLI / Library · Free open source · Direct HTTP requests and optional crawling

**Use:** Apply technology signatures to one or many websites. **Limit:** Current definitions come from enthec after Wappalyzer removed public definition access; signature freshness affects results.

Source review: official-page checked.

### OS075 — [httpx (ProjectDiscovery)](https://docs.projectdiscovery.io/opensource/httpx/overview)

CLI · Free open source; optional commercial integrations · Direct HTTP/TLS probes

**Use:** Validate discovered web assets and collect status, titles, headers, and related metadata. **Limit:** This is ProjectDiscovery's reconnaissance tool, distinct from Python's HTTPX library; it contacts targets.

Source review: official-page checked.

### OS076 — [gowitness](https://github.com/sensepost/gowitness)

CLI / Web GUI · Free open source; Chrome dependency · Direct browser requests and local result review

**Use:** Capture screenshots and review response, request, header, and page metadata across web assets. **Limit:** Headless browsing runs remote page content and may contact third-party resources; use an appropriate isolated environment.

Source review: official-page checked.

### OS077 — [EyeWitness](https://github.com/RedSiege/EyeWitness)

CLI / HTML reports · Free open source · Direct browser/HTTP requests

**Use:** Create visual inventories of web interfaces and capture server-header context. **Limit:** A screenshot is a point-in-time capture; active browser visits can generate logs and load external content.

Source review: official-page checked.

### OS078 — [Katana](https://docs.projectdiscovery.io/opensource/katana/overview)

CLI · Free open source · Active standard/headless web crawling

**Use:** Discover application endpoints, JavaScript references, forms, and linked resources. **Limit:** Headless and form-related features can change interaction behavior; set scope and inspect options before use.

Source review: official-page checked.

### OS079 — [hakrawler](https://github.com/hakluke/hakrawler)

CLI · Free open source · Active HTTP crawling

**Use:** Collect links and assets to understand a public or authorized application surface. **Limit:** Redirects and external links can expand collection beyond the intended scope unless constrained.

Source review: official-page checked.

### OS080 — [LinkFinder](https://github.com/GerbenJavado/LinkFinder)

CLI / HTML reports · Free open source · Local analysis of supplied files or direct fetching of URLs

**Use:** Extract candidate endpoints from JavaScript for subsequent investigation. **Limit:** A string match may be dead code, an example, or a third-party URL; it is not a confirmed reachable endpoint.

Source review: official-page checked.

### OS081 — [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/)

GUI / CLI · Limited free version; paid licence · Active website crawling and local analysis

**Use:** Use an SEO crawler to map links, redirects, titles, metadata, and public information architecture. **Limit:** Large crawls can generate significant traffic; constrain scope and avoid authenticated/state-changing areas.

Source review: official-page checked.

# 06. Web archives, historical URLs, and website correlation

Recover historical context and previously indexed URLs. An archive is a partial observation of a moment in time.

### OS082 — [Internet Archive Wayback Machine](https://web.archive.org/)

Web / API · Free public access · Third-party historical archive; Save Page Now requests new capture

**Use:** Review previous pages, historical site structure, removed public documents, and changes over time. **Limit:** Archives have gaps and may omit scripts/assets; saving a new capture is different from reading an old one.

Source review: official-page checked.

### OS083 — [Common Crawl](https://index.commoncrawl.org/)

Web / API / Downloads · Free public data; compute/transfer costs can apply · Third-party crawl index and WARC datasets

**Use:** Find historical URLs and inspect archived web crawl records at scale. **Limit:** It is a sampled crawl, not a complete copy of the web; record timestamps and crawl identifiers.

Source review: official-page checked.

### OS084 — [Arquivo.pt](https://arquivo.pt/)

Web / API · Free public archive/search · Third-party historical archive

**Use:** Search archived page text and images across time, including content missed by other archives. **Limit:** Collection has a Portuguese focus and uneven worldwide coverage; corroborate important captures.

Source review: official-page checked.

### OS085 — [archive.today / archive.ph](https://archive.ph/)

Web · Public archive; access may be throttled/challenged · Third-party snapshots; new capture requests contact sites

**Use:** Find existing snapshots and alternate captures of public webpages. **Limit:** Research fetch was rate-limited; capture coverage and current access were not validated.

Source review: discovery only — official page returned rate limit.

### OS086 — [gau (GetAllUrls)](https://github.com/lc/gau)

CLI · Free open source; source API terms apply · Third-party URL indexes and archives

**Use:** Aggregate known historical URLs from multiple providers. **Limit:** Archived URLs can be stale, out of scope, or include sensitive query strings; review before visiting.

Source review: official-page checked.

### OS087 — [waybackurls](https://github.com/tomnomnom/waybackurls)

CLI · Free open source · Third-party Wayback URL index

**Use:** Collect known archived URLs associated with a domain. **Limit:** A returned URL is historical evidence, not proof the endpoint still exists.

Source review: official-page checked.

### OS088 — [waymore](https://github.com/xnl-h4ck3r/waymore)

CLI · Free open source; optional source API keys · Third-party archive/index queries and archived-response retrieval

**Use:** Collect historical URLs and response bodies across several archive and intelligence sources. **Limit:** Coverage depends on source availability and keys; distinguish archived responses from live target responses.

Source review: official-page checked.

### OS089 — [cdx_toolkit](https://github.com/commoncrawl/cdx_toolkit)

CLI / Library · Free open source; archive and compute limits apply · Third-party archive-index queries and local processing

**Use:** Work programmatically with Common Crawl and Wayback CDX records and archived captures. **Limit:** Large queries or downloads can be expensive in time/storage even when the source data is free.

Source review: official-page checked.

### OS090 — [PublicWWW](https://publicwww.com/)

Web · Freemium; paid deeper access · Third-party web-source-code index

**Use:** Find pages sharing HTML, JavaScript, CSS snippets, analytics IDs, or other public fingerprints. **Limit:** Common templates, copied code, and shared analytics services can produce false relationship claims.

Source review: official-page checked.

### OS091 — [NerdyData](https://www.nerdydata.com/)

Web / API · Free limited access; commercial datasets/API · Third-party website source and technology index

**Use:** Search sites by code signatures, scripts, tracking identifiers, and technology characteristics. **Limit:** Fingerprint matches need manual contextual confirmation; index coverage is incomplete.

Source review: official-page checked.

### OS092 — [Similarweb](https://www.similarweb.com/)

Web / API / Browser extension · Limited public views; paid analytics/API · Third-party modeled traffic and web intelligence

**Use:** Estimate a website's reach, referral channels, competitors, and audience context. **Limit:** Traffic figures are modeled estimates rather than access to the site's actual analytics.

Source review: official-page checked.

# 07. Public code, packages, and software supply-chain research

Study public repositories, packages and build provenance. Public availability does not authorize use of discovered credentials.

### OS093 — [GitHub Code Search](https://docs.github.com/en/search-github/github-code-search/using-github-code-search)

Web · Free with GitHub login for code search · Third-party public repository index

**Use:** Search public code, configuration references, domains, identifiers, and organization-owned repositories. **Limit:** Code search does not index all code and usually searches default branches; it is not complete commit-history coverage.

Source review: official-page checked.

### OS094 — [GitLab Search](https://docs.gitlab.com/user/search/)

Web / API · Free and paid tiers; scope/features depend on instance and plan · Repository host search within available public/authorized content

**Use:** Find public repositories, code, issues, and project metadata across accessible GitLab content. **Limit:** Global, advanced, and exact-code search availability varies; private visibility requires authorization.

Source review: official-page checked.

### OS095 — [Sourcegraph Code Search](https://sourcegraph.com/docs/code-search)

Web / CLI / API / Editor extension · Commercial/enterprise plans; deployment-dependent access · Search of indexed connected repositories

**Use:** Trace code, domains, configuration, and dependency references across large repository collections. **Limit:** Do not assume older tutorials describing unrestricted free global search still match the current product.

Source review: official-page checked.

### OS096 — [grep.app](https://grep.app/)

Web · Free public search; access controls may change · Third-party public-code index

**Use:** Search indexed public repositories for strings, patterns, files, and paths. **Limit:** It is a selected index, not all GitHub content or all revision history; no hit is not proof of absence.

Source review: official-page checked.

### OS097 — [searchcode](https://searchcode.com/)

Web / API / MCP · Free beta at review; commercial terms may change · Analysis/search of a specified public repository

**Use:** Inspect a public repository's structure and code through its current repository-intelligence service. **Limit:** The product has changed: it is not the historical global code-search engine many older OSINT lists describe.

Source review: official-page checked.

### OS098 — [deps.dev / Open Source Insights](https://deps.dev/)

Web / API / BigQuery · Free public service; BigQuery compute charges can apply · Third-party package/dependency and advisory index

**Use:** Investigate dependency graphs, versions, project links, and known package security advisories. **Limit:** An indexed dependency graph is not a complete inventory of what a particular deployment actually runs.

Source review: official-page checked.

### OS099 — [ecosyste.ms](https://ecosyste.ms/)

Web / API / Downloads · Public services/data; licences and commercial terms vary · Third-party package, repository, and ecosystem datasets

**Use:** Correlate packages, projects, maintainers, releases, dependencies, and advisories across ecosystems. **Limit:** Dataset licensing and refresh cadence vary; public availability does not mean unrestricted redistribution.

Source review: official-page checked.

### OS100 — [GH Archive](https://www.gharchive.org/)

Web / Downloads / BigQuery · Free public data; hosted query compute may cost · Third-party archive of public GitHub events

**Use:** Reconstruct public repository activity and event timelines from hourly archives. **Limit:** Events are not full repository content or a complete audit log; distinguish event time from archive time.

Source review: official-page checked.

### OS101 — [Software Heritage](https://www.softwareheritage.org/)

Web / API · Public archive; access challenges/rate limits may apply · Third-party source-code preservation archive

**Use:** Locate archived public source histories and durable source identifiers. **Limit:** Official pages were blocked by anti-bot protection during research; live access and current API behavior were not verified.

Source review: discovery only — official-page access blocked.

### OS102 — [OpenSSF Scorecard](https://scorecard.dev/)

CLI / Web / API · Free open source and public results; platform API credentials may help · Repository metadata/API queries and local analysis

**Use:** Assess observable open-source project security practices and prioritize review. **Limit:** A score is a heuristic about practices, not proof a dependency is safe or free of vulnerabilities.

Source review: official-page checked.

### OS103 — [Sigstore Rekor / Rekor Search](https://search.sigstore.dev/)

Web / API / CLI · Free public log and open-source tooling · Third-party public signing-transparency log

**Use:** Trace signed artifact metadata, signing identities, and public supply-chain evidence. **Limit:** A valid signature establishes a signing relationship; it does not prove the software is benign.

Source review: official-page checked.

### OS104 — [Docker Hub](https://hub.docker.com/)

Web / API / CLI · Free public metadata; account/rate limits and paid options · Public registry metadata; image downloads are separate retrieval

**Use:** Inspect image namespaces, tags, publisher information, and linked project documentation. **Limit:** Names can be imitated and tags can move; inspect provenance and digests instead of trusting a familiar image name.

Source review: official-page checked.

### OS105 — [PyPI](https://pypi.org/)

Web / API · Free public metadata and packages · Public package registry

**Use:** Inspect Python package releases, project URLs, maintainer-facing metadata, and distribution history. **Limit:** Package metadata is supplied by publishers; investigate without installing or executing unknown packages.

Source review: official-page checked.

### OS106 — [npm registry](https://www.npmjs.com/)

Web / API / CLI · Free public packages/metadata; account and paid private features · Public package registry

**Use:** Inspect package metadata, versions, scopes, dependencies, and source links. **Limit:** A plausible package or scope name is not proof of organizational ownership; avoid executing untrusted install scripts.

Source review: official-page checked.

### OS107 — [TruffleHog](https://github.com/trufflesecurity/trufflehog)

CLI · Free open source; commercial product available · Local/source-repository analysis; credential verification makes active API calls

**Use:** Identify possible exposed secrets in authorized repositories, files, and supported sources. **Limit:** Verification can use discovered credentials against real APIs; disable it unless that validation is explicitly authorized.

Source review: official-page checked.

### OS108 — [Gitleaks](https://github.com/gitleaks/gitleaks)

CLI · Free open source · Local files/Git-history analysis; source acquisition is separate

**Use:** Detect possible passwords, tokens, and keys in repositories and text. **Limit:** Current README says feature-complete with security-patch-only releases; matches still require review and safe handling.

Source review: official-page checked.

### OS109 — [Betterleaks](https://github.com/betterleaks/betterleaks)

CLI · Free open source · Local/source-code secret scanning; review selected command behavior

**Use:** Evaluate the successor project linked by Gitleaks' maintainer for secret-discovery workflows. **Limit:** A newer project has different configuration and maturity; do not assume Gitleaks commands or defaults are interchangeable.

Source review: official-page checked.

# 08. Cloud assets and provider attribution

Research cloud infrastructure clues. Provider ranges and bucket names are leads; tenant ownership needs more evidence.

### OS110 — [GrayhatWarfare Public Buckets](https://buckets.grayhatwarfare.com/)

Web / API · Freemium; account/paid search depth · Third-party public cloud-storage index

**Use:** Search indexed bucket names and file metadata across multiple cloud providers. **Limit:** Public indexing does not make sensitive contents appropriate to retrieve; limit collection to authorized evidence.

Source review: official-page checked.

### OS111 — [cloud_enum](https://github.com/initstring/cloud_enum)

CLI · Free open source · Active DNS/HTTP enumeration and name guessing

**Use:** Discover candidate AWS, Azure, and Google Cloud resources from organization keywords. **Limit:** It makes direct requests and guesses names; provider/region coverage is partial and it is not passive OSINT.

Source review: official-page checked.

### OS112 — [S3Scanner](https://github.com/sa7mon/S3Scanner)

CLI · Free open source · Active object-storage permission checks; optional object enumeration

**Use:** Validate storage exposure and permissions on authorized S3-compatible buckets. **Limit:** Permission testing and listing objects are active assessment steps; a discovered bucket name alone does not authorize them.

Source review: official-page checked.

### OS113 — [AWS IP address ranges](https://docs.aws.amazon.com/vpc/latest/userguide/aws-ip-ranges.html)

Web / JSON downloads · Free official data · Provider-published infrastructure metadata

**Use:** Map candidate IPs to published AWS service and region ranges. **Limit:** The list excludes some services and customer BYOIP ranges; an AWS match does not identify its customer.

Source review: official-page checked.

### OS114 — [Azure IP Ranges and Service Tags](https://www.microsoft.com/en-us/download/details.aspx?id=56519)

Web / JSON downloads · Free official data · Provider-published infrastructure metadata

**Use:** Map addresses to published Azure service/region ranges and service tags. **Limit:** Use the current file; a service-tag match identifies provider infrastructure, not a particular tenant.

Source review: official-page checked.

# 09. Threat intelligence and indicator enrichment

Enrich indicators with prior observations. Reputation is time-sensitive, and submission may disclose your investigation.

### OS115 — [VirusTotal](https://www.virustotal.com/)

Web / API · Free limited service; paid Intelligence/API · Third-party reports; submissions and web IoC queries can trigger scans

**Use:** Correlate file hashes, domains, URLs, IPs, detections, and infrastructure relationships. **Limit:** Current docs warn that IoCs submitted or queried in the web UI are scanned and added to its dataset; exclude confidential indicators and PII.

Source review: official-page checked.
Supporting sources: [docs.virustotal.com](https://docs.virustotal.com/docs/virustotal-intelligence-introduction)

### OS116 — [GreyNoise](https://www.greynoise.io/)

Web / API · Free/community and paid access · Third-party Internet-scanning observations

**Use:** Distinguish known background scanners from other IP activity and enrich triage. **Limit:** A classification reflects observed behavior and time; it does not establish every action from that IP is benign or malicious.

Source review: official-page checked.

### OS117 — [LevelBlue Open Threat Exchange (OTX)](https://otx.alienvault.com/)

Web / API · Free account/community access; API key · Third-party community threat intelligence; sandbox submissions are separate actions

**Use:** Search community pulses and enrich indicators with threat reports and related observations. **Limit:** Community associations require corroboration; avoid confusing existing-data lookups with file/URL sandbox submissions.

Source review: official indexed content checked — JavaScript-limited page.

### OS118 — [URLhaus](https://urlhaus.abuse.ch/)

Web / API / Feeds · Community fair-use access; API Auth-Key; commercial use may require paid access · Third-party malware-URL reports and datasets

**Use:** Research reported malware-distribution URLs and associated infrastructure. **Limit:** Use dataset metadata without visiting malicious URLs; API authentication and commercial-use terms have changed from older tutorials.

Source review: official-page checked.

### OS119 — [ThreatFox](https://threatfox.abuse.ch/)

Web / API / Feeds · Community fair-use access; API Auth-Key; commercial use may require paid access · Third-party malware IOC database

**Use:** Pivot between malware families, IPs, domains, hashes, tags, and reported indicators. **Limit:** Older indicators expire from API/export after six months but remain searchable in the UI with an expired flag.

Source review: official-page checked.

### OS120 — [MalwareBazaar](https://bazaar.abuse.ch/)

Web / API / Feeds · Community fair-use access; API Auth-Key; commercial use may require paid access · Third-party malware metadata and sample exchange

**Use:** Look up hashes, malware labels, file characteristics, and related sample metadata. **Limit:** Sample downloads are live malicious files; metadata lookup does not require downloading or executing them.

Source review: official-page checked.

### OS121 — [AbuseIPDB](https://www.abuseipdb.com/)

Web / API · Free/freemium; API key and paid higher limits · Third-party community abuse reports

**Use:** Check historical reports and context associated with an IP address. **Limit:** Reports can be mistaken, stale, or tied to previous tenants; report count is not attribution or proof of compromise.

Source review: official-page checked.

### OS122 — [Pulsedive](https://pulsedive.com/)

Web / API / Feeds · Free visitor/account access; paid noncommercial/commercial options · Existing third-party intel; optional active or passive analysis modes

**Use:** Explore indicators, threats, enrichment, and relationships across community and commercial data. **Limit:** Analyze can perform active scans; choose mode and sharing behavior before submitting sensitive indicators.

Source review: official-page checked.

### OS123 — [ThreatMiner](https://www.threatminer.org/)

Web / API · Public service; API rate limits · Third-party passive-DNS, certificate, report, and indicator context

**Use:** Correlate domains, IPs, certificates, sample hashes, and published threat reports. **Limit:** Official indexed API documentation was available, but direct page fetch failed; confirm service responsiveness before depending on it.

Source review: official indexed content checked — direct fetch blocked.

# 10. Vulnerability and threat-reference sources

Connect observations to weaknesses, advisories and adversary behavior. A reference match is not a validated vulnerability.

### OS124 — [CISA Known Exploited Vulnerabilities (KEV)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

Web / Dataset · Free · Public dataset query/download

**Use:** Prioritize known vulnerabilities with evidence of exploitation in the wild; use the official data mirror if needed. **Limit:** Absence from KEV is not evidence of safety, and inclusion does not establish that a particular host is affected.

Source review: Official page/docs reviewed.
Supporting sources: [github.com](https://github.com/cisagov/kev-data)

### OS125 — [NIST National Vulnerability Database (NVD)](https://nvd.nist.gov/)

Web / API / Dataset · Free; API limits · Public vulnerability index

**Use:** Look up CVE enrichment, severity information, weakness mappings and product applicability references. **Limit:** Enrichment can lag or be revised. Confirm affected versions and fixes with the vendor, including backports.

Source review: Official page/docs reviewed.
Supporting sources: [nvd.nist.gov](https://nvd.nist.gov/general/FAQ-Sections/CVE-FAQs)

### OS126 — [CVE Program](https://www.cve.org/)

Web / API / Dataset · Free · Public vulnerability records

**Use:** Resolve a CVE identifier to its published description and authoritative references. **Limit:** A CVE is an identifier/record, not an exploitability test; reserved, disputed or rejected records need careful reading.

Source review: Official site reached; JavaScript required for full records. No individual vulnerability record evaluated.

### OS127 — [OSV](https://osv.dev/)

Web / API · Free · Public vulnerability query

**Use:** Map open-source package versions or commits to ecosystem-specific vulnerability advisories. **Limit:** Accurate package identity and version are required; a package match does not demonstrate a reachable exploit path.

Source review: Official page/docs reviewed.

### OS128 — [MITRE ATT&CK](https://attack.mitre.org/)

Web / Dataset · Free · Public reference browsing

**Use:** Describe observed adversary behavior consistently and connect findings to relevant detection and mitigation ideas. **Limit:** Technique overlap is common; an ATT&CK match alone cannot attribute an incident to a named actor.

Source review: Official page/docs reviewed.

### OS129 — [Common Weakness Enumeration (CWE)](https://cwe.mitre.org/)

Web / Dataset / API · Free · Public reference browsing

**Use:** Explain the underlying software weakness in a finding, such as missing authorization or unsafe input handling. **Limit:** A weakness category differs from a specific CVE and does not independently describe the risk of your deployment.

Source review: Official page/docs reviewed.

# 11. Usernames, email and public identity leads

Find public profile candidates and email context. Distinguish public-source correlation from active account probes.

### OS130 — [Sherlock](https://github.com/sherlock-project/sherlock)

CLI · Free/open source · Direct public-profile requests

**Use:** Check a supplied username across supported websites and generate candidate profile links. **Limit:** A matching handle is a lead, not proof of the same person; changed pages and rate limits create false results.

Source review: official-page checked.

### OS131 — [Maigret](https://github.com/soxoj/maigret)

CLI · Free/open source · Direct public-profile requests

**Use:** Expand username leads across many sites and compile structured reports with public profile information. **Limit:** Reports can combine unrelated people who reuse a handle; manually corroborate strong matches and check source dates.

Source review: official-page checked.

### OS132 — [Blackbird](https://github.com/antoniaci/blackbird)

CLI · Free/source available; optional external AI service · Mixed public-profile requests and active account-existence probes

**Use:** Search supported services for username/email leads and export reports. **Limit:** The old p1ngul1n0 URL redirects here; upstream WhatsMyName data is archived. Optional AI profiling is speculation, not identity evidence.

Source review: official-page checked.

### OS133 — [Social Analyzer](https://github.com/qeeqbox/social-analyzer)

CLI / Web / API · Free/open source; self-hosted web interface · Direct platform requests

**Use:** Check public profile candidates and analyze matches through a CLI, API or local web interface. **Limit:** Detection logic varies by platform; names, avatars and handles need independent corroboration.

Source review: official-page checked.

### OS134 — [socialscan](https://github.com/iojw/socialscan)

CLI / Library · Free/open source · Active account-existence/availability probes

**Use:** Query supported services for username and email usage signals. **Limit:** Availability checks are active interactions, not just index searches; services may rate-limit or change endpoint behavior.

Source review: official-page checked.

### OS135 — [holehe](https://github.com/megadose/holehe)

CLI / Library · Free/open source · Active account-enumeration probes

**Use:** Assess whether an in-scope email appears associated with supported services. **Limit:** Uses account-related endpoints, including recovery flows; do not assume invisible, notification-free or reliable behavior on every service.

Source review: official-page checked.

### OS136 — [GHunt](https://github.com/mxrch/GHunt)

CLI / Library / Browser extension · Free/open source; own Google session required · Authenticated requests to Google services

**Use:** Investigate available Google account, identifier and shared-file metadata within authorized scope. **Limit:** Requires sensitive session cookies; available data depends on permissions and endpoint behavior. It does not grant access to private content.

Source review: official-page checked.

### OS137 — [MOSINT](https://github.com/alpkeskin/mosint)

CLI · Free/open source; some providers require API keys · Mixed provider lookups and service queries

**Use:** Aggregate email-related public-source, reputation and provider results in one workflow. **Limit:** Coverage depends on enabled integrations and keys; inspect each module before treating it as passive.

Source review: official-page checked.

### OS138 — [Epieos](https://epieos.com/)

Web · Limited/free access and paid plans; account restrictions vary · Third-party lookup; underlying collection varies

**Use:** Reverse email and phone research to find associated public-source clues. **Limit:** Provider results and identity links need corroboration; vendor privacy or no-notification claims are not a live-test guarantee.

Source review: official-page checked.

### OS139 — [OSINT Industries](https://www.osint.industries/)

Web / API · Commercial; account and plan-dependent access · Third-party enrichment; underlying collection varies

**Use:** Aggregate email, phone, username and related investigative leads through a unified service. **Limit:** Treat confidence and attribution as claims to verify; current coverage, permissions and data packages vary.

Source review: official-page checked.

### OS140 — [Hunter](https://hunter.io/)

Web / API / Browser extension · Freemium; account/API key · Indexed business-email lookup; verification can involve active checks

**Use:** Find business-email patterns and published email sources associated with an organization. **Limit:** A deliverable address is not proof of who controls it; email verification is a separate activity from public-source discovery.

Source review: official-page checked.

### OS141 — [Snov.io Email Finder](https://snov.io/email-finder)

Web / API / Browser extension · Freemium; account and credits · Business-contact lookup; optional active verification

**Use:** Discover business email addresses and organization-level contact patterns from supplied names and domains. **Limit:** Commercial enrichment may lack transparent provenance; verify employment/date and avoid treating a pattern-generated address as confirmed.

Source review: official-page checked.

### OS142 — [EmailRep](https://emailrep.io/)

Web / API · Limited free API; higher access tiers · Third-party reputation lookup

**Use:** Assess email reputation signals such as observed history and suspicious associations. **Limit:** Reputation is a risk signal, not proof of identity, malicious intent or current compromise.

Source review: official-page checked.

### OS143 — [Gravatar Profiles](https://docs.gravatar.com/sdk/profiles/)

Web / API · Public profiles; API authentication and quotas · Direct public-profile/API lookup

**Use:** Correlate voluntarily published avatars, biographies and linked accounts with an existing identifier. **Limit:** Profile claims are user supplied; current API documentation uses SHA256 identifiers. Do not assume old MD5-only recipes remain correct.

Source review: official-page checked.

### OS144 — [Namechk](https://namechk.com/)

Web · Free; CAPTCHA · Service-mediated username/domain availability checks

**Use:** Quickly compare availability of a brand or username across supported services and domain names. **Limit:** Unavailable does not prove an account exists or belongs to the person of interest; reserved names and detection errors occur.

Source review: official-page checked.

### OS145 — [Keybase](https://book.keybase.io/docs)

Web / CLI / GUI · Free; account for some functions · Public cryptographic-proof lookup

**Use:** Review published identity proofs, linked services and signature histories. **Limit:** A proof links control of accounts or keys at a point in time; it does not by itself establish a legal identity or present control.

Source review: official-page checked.

### OS146 — [Keyoxide](https://docs.keyoxide.org/)

Web · Free/open source · Public identity-proof lookup

**Use:** Validate voluntarily published cryptographic claims connecting online personas and services. **Limit:** It verifies online claims, not a government identity; multiple personas may be intentionally separate.

Source review: official-page checked.

### OS147 — [ORCID](https://orcid.org/)

Web / API · Free public records/API; API registration and terms · Public research-identity registry

**Use:** Disambiguate researchers through persistent identifiers, publications and disclosed affiliations. **Limit:** Visibility is controlled by record holders; distinguish self-added claims from institution-added assertions.

Source review: official-page checked.

# 12. Phone number context

Understand number format, numbering plans and provider context. None of these implies precise real-time location.

### OS148 — [PhoneInfoga](https://github.com/sundowndev/phoneinfoga)

CLI / Web · Free/open source; provider keys may be needed · Mixed third-party sources and generated search leads

**Use:** Collect numbering-plan metadata and public-source leads for an in-scope phone number. **Limit:** It does not provide live device location; reassignment, spoofing and portability complicate attribution.

Source review: official-page checked.

### OS149 — [Truecaller Reverse Lookup](https://www.truecaller.com/reverse-phone-number-lookup)

Web / Mobile · Freemium; sign-in and regional limits · Third-party caller-label lookup

**Use:** Check caller labels and spam-report context for an unfamiliar number. **Limit:** Crowdsourced names and labels may be stale or wrong; caller-ID spoofing means a displayed number may not identify the caller.

Source review: official-page checked.

### OS150 — [Twilio Lookup](https://www.twilio.com/docs/lookup)

API · Account/API credentials; paid data packages · Commercial telecom enrichment

**Use:** Validate phone formatting and obtain available carrier, line-type and other permitted risk attributes. **Limit:** Coverage and entitlement differ by country/data package; this is not unrestricted public owner or location data.

Source review: official-page checked.

### OS151 — [Numverify](https://numverify.com/)

Web / API · Freemium; API key · Third-party numbering metadata lookup

**Use:** Check international phone formatting, country, carrier and line-type indicators. **Limit:** Numbering geography is not current physical location; carrier and line-type data can lag portability changes.

Source review: official-page checked.

### OS152 — [Google libphonenumber](https://github.com/google/libphonenumber)

Library · Free/open source · Local analysis

**Use:** Parse, normalize and validate international phone-number structure before searching or correlating records. **Limit:** A structurally valid number is not proof that it is assigned, reachable or controlled by a particular person.

Source review: official-page checked.

# 13. Breach exposure and fraud context

Assess historical exposure and fraud signals. Data can be stale, erroneous or permission-restricted.

### OS153 — [Have I Been Pwned](https://haveibeenpwned.com/)

Web / API / CLI · Free personal checks; paid API; ownership checks for domain access · Indexed exposure lookup

**Use:** Check known breach exposure and use verified organizational monitoring. **Limit:** Coverage is incomplete and historical; an exposure does not prove a password still works or an account is currently compromised.

Source review: official-page checked.

### OS154 — [h8mail](https://github.com/khast3x/h8mail)

CLI · Free/open source; commercial data/API integrations optional · Provider lookups and local authorized-data analysis

**Use:** Correlate in-scope email exposure indicators across configured sources. **Limit:** Provider entitlement and provenance matter; use for exposure assessment, not testing or redistributing leaked credentials.

Source review: official-page checked.

### OS155 — [DeHashed](https://www.dehashed.com/)

Web / API · Paid/account; access restrictions · Commercial exposure-data search

**Use:** Investigate and monitor authorized organizational breach/exposure indicators. **Limit:** Results can be old, incomplete or misattributed; sensitive underlying data needs controlled access and careful reporting.

Source review: official-page checked.

### OS156 — [Intelligence X](https://intelx.io/)

Web / API · Limited access and paid plans; account/API entitlement · Third-party indexed-source search

**Use:** Search archived and indexed material by selectors such as domain, email, URL and address. **Limit:** Search hits require original-source context; sensitive collections and entitlement differ from ordinary public web search.

Source review: official-page checked.

### OS157 — [Hudson Rock Free Cybercrime Intelligence Tools](https://www.hudsonrock.com/threat-intelligence-cybercrime-tools)

Web · Free tools plus commercial services · Third-party exposure indicators

**Use:** Check available infostealer-related exposure indicators for an authorized organization or identity. **Limit:** An indicator is not a complete endpoint investigation; distinguish observation time, stolen-data age and current remediation status.

Source review: official-page checked.

# 14. Public social content and platform research

Use native search and documented access first. Platform changes, deleted posts and researcher eligibility constrain coverage.

### OS158 — [X Advanced Search](https://help.x.com/en/using-x/x-advanced-search)

Web · Account generally required; platform limits · Direct platform search

**Use:** Filter public posts by words, accounts and date range to reconstruct public statements and links. **Limit:** Search coverage is incomplete and access changes; deleted or restricted content is not guaranteed to appear.

Source review: official-page checked.

### OS159 — [Reddit Search](https://support.reddithelp.com/hc/en-us/articles/19696541895316-Available-search-features)

Web / Mobile · Free; sign-in for some content/features · Direct platform search

**Use:** Search posts, comments and communities using native search fields and filters. **Limit:** Ranking, deletion and indexing limit recall; a handle or quoted post alone does not establish identity.

Source review: official-page checked.

### OS160 — [Bluesky Search](https://bsky.social/about/blog/05-31-2024-search)

Web / API / Mobile · Free; some personalized functions require account · Direct public-platform search

**Use:** Find public posts by author, domain, phrase, language and UTC date range. **Limit:** Handles can change; validate stable identifiers and source context before joining accounts across time.

Source review: official-page checked.

### OS161 — [Mastodon Search API](https://docs.joinmastodon.org/methods/search/)

Web / API · Free; instance and authentication dependent · Direct instance search

**Use:** Search accessible accounts, hashtags and supported post indexes in the fediverse. **Limit:** One instance does not index the entire fediverse; authenticated and unauthenticated search coverage differ.

Source review: official-page checked.

### OS162 — [YouTube Search and Data API](https://developers.google.com/youtube/data/reference/rest/v3/search/list)

Web / API · Free web; API project/key and quotas · Direct public-platform search

**Use:** Locate videos/channels and retrieve searchable public metadata for timeline and media research. **Limit:** Publication/upload timestamps are not necessarily recording times; deleted/private videos and quota limits constrain results.

Source review: official-page checked.

### OS163 — [TikTok Research API](https://developers.tiktok.com/products/research-api/)

API · Eligible approved researchers; application required · Approved public-platform data access

**Use:** Study approved datasets of public TikTok accounts and content through research interfaces. **Limit:** This is not a general unrestricted consumer API; eligibility, geography, data freshness and use restrictions apply.

Source review: official search-result checked.

### OS164 — [Meta Content Library](https://developers.facebook.com/documentation/meta-content-library)

Web / API · Approved eligible researchers; controlled research environment · Approved public-content data access

**Use:** Research supported public Facebook and Instagram content and associated engagement information. **Limit:** Approval and secure-environment rules apply; datasets have inclusion thresholds and export restrictions.

Source review: official search-result checked.

### OS165 — [Social Searcher](https://www.social-searcher.com/)

Web · Free search; service-dependent limits · Third-party public-content search

**Use:** Find indexed public social posts and profile leads by keyword, hashtag or name. **Limit:** Its index is not a complete social archive; verify the original post and timestamp.

Source review: official-page checked.

### OS166 — [Social Blade](https://socialblade.com/)

Web · Freemium; account/paid historical features · Third-party platform-statistics lookup

**Use:** Review public channel/account metrics and historical growth patterns. **Limit:** Estimated earnings and derived metrics are estimates; unusual growth alone does not prove manipulation.

Source review: official-page checked.

### OS167 — [TGStat](https://tgstat.com/)

Web / API · Freemium; paid search/API packages · Third-party public Telegram index

**Use:** Research indexed Telegram channels, posts, mentions and channel statistics. **Limit:** Coverage differs by language, geography and plan; an indexed claim remains a claim, and missing results do not prove absence.

Source review: official search-result checked.

### OS168 — [Instaloader](https://github.com/instaloader/instaloader)

CLI / Library · Free/open source; account may be needed · Direct platform collection

**Use:** Save permitted Instagram media, captions and metadata for documented analysis. **Limit:** Platform restrictions and rate limits change; use only content available to the authorized account, without bypassing privacy settings.

Source review: official-page checked.

### OS169 — [yt-dlp](https://github.com/yt-dlp/yt-dlp)

CLI · Free/open source; some sites require authorized session · Direct media-platform collection

**Use:** Preserve accessible videos and available metadata for frame-level verification and timeline analysis. **Limit:** Site extractors can break; preserve original files and distinguish downloaded metadata from independently verified facts.

Source review: official-page checked.

### OS170 — [gallery-dl](https://github.com/mikf/gallery-dl)

CLI · Free/open source; some sites require account/cookies · Direct media-platform collection

**Use:** Collect permitted image galleries and associated metadata in repeatable local folders. **Limit:** Support varies by website; downloading does not grant reuse rights or permission to access restricted galleries.

Source review: official-page checked.

### OS171 — [Zeeschuimer](https://github.com/digitalmethodsinitiative/zeeschuimer)

Browser extension · Free/open source · Capture of content encountered during browsing

**Use:** Capture supported social-media data observed in an authorized browser session for later analysis. **Limit:** The captured sample reflects what was actually loaded, not all platform content; extension permissions and session exposure matter.

Source review: official-page checked.

### OS172 — [4CAT](https://github.com/digitalmethodsinitiative/4cat)

Web · Free/open source; self-hosting and source credentials may be required · Mixed collection and local/server analysis

**Use:** Capture and analyze social datasets through a research-oriented web interface and processing pipeline. **Limit:** Source availability and modules change; document collection boundaries before interpreting trends.

Source review: official-page checked.

### OS173 — [Telethon](https://docs.telethon.dev/en/stable/)

Library · Free/open source; Telegram account/API credentials · Authenticated platform requests

**Use:** Build controlled research workflows over public or otherwise authorized Telegram content. **Limit:** It is a client library, not an entitlement to private chats; account limits and platform rules apply.

Source review: official-page checked.

### OS174 — [Flickr Search and API](https://www.flickr.com/services/api/)

Web / API · Free public search; API terms/key requirements · Direct public-photo search

**Use:** Find public photographs, descriptions and available EXIF or location context. **Limit:** User-supplied locations and timestamps can be wrong; displayed metadata may have been edited or removed.

Source review: official-page checked.

### OS175 — [LinkedIn Native Search](https://www.linkedin.com/help/linkedin/answer/a523136)

Web / Mobile · Freemium; sign-in and commercial-search limits · Direct platform search

**Use:** Research published professional affiliations, organization pages, jobs and public posts. **Limit:** Profiles may be self-reported or stale; viewing profiles can be visible to account holders depending on settings.

Source review: official search-result checked.

# 15. Images, video, metadata and provenance

Inspect metadata, trace image reuse and evaluate provenance. No single detector proves an image is true or false.

### OS176 — [ExifTool](https://exiftool.org/)

CLI / Library · Free/open source · Local file analysis

**Use:** Read EXIF, IPTC, XMP and other file metadata to identify cameras, software, timestamps and disclosed coordinates. **Limit:** Metadata can be absent, forged or timezone-ambiguous; work on copies because the tool can also write metadata.

Source review: official-page checked.

### OS177 — [Exiv2](https://exiv2.org/)

CLI / Library · Free/open source · Local file analysis

**Use:** Inspect image metadata and integrate structured EXIF/IPTC/XMP reading into local workflows. **Limit:** Stored metadata is a claim about a file, not a guarantee of capture conditions; preserve originals.

Source review: official-page checked.

### OS178 — [MediaInfo](https://mediaarea.net/en/MediaInfo)

GUI / CLI / Library · Free/open source; some store distributions paid · Local file analysis

**Use:** Inspect media containers, codecs, streams, durations and technical tags. **Limit:** Container creation times or encoding software can describe transcoding rather than original capture.

Source review: official-page checked.

### OS179 — [ffprobe / FFmpeg](https://ffmpeg.org/ffprobe.html)

CLI · Free/open source · Local analysis; remote URL input makes network requests

**Use:** Inspect video/audio streams and extract frames or clips for comparison and verification. **Limit:** Extraction/transcoding can change evidence; retain original media and record processing choices.

Source review: official-page checked.

### OS180 — [Google Lens](https://search.google/ways-to-search/lens/)

Web / Mobile · Free; regional/account variation · Image sent to third-party search provider

**Use:** Search image similarity, text, landmarks and products to develop media-origin clues. **Limit:** A visually similar result is not proof of identity or original source; avoid uploading restricted evidence without approval.

Source review: official-page checked.

### OS181 — [Bing Visual Search](https://support.microsoft.com/en-us/bing/using-bing-visual-search)

Web · Free; feature availability varies · Image sent to third-party search provider

**Use:** Search for matching/related images and pages containing a supplied image. **Limit:** Provider documentation says submitted images may improve its image services; matches and AI descriptions require verification.

Source review: official search-result checked.

### OS182 — [Yandex Images](https://yandex.com/images/)

Web · Free; CAPTCHA/region limits · Image sent to third-party search provider

**Use:** Use a different image-search index to compare visual matches and possible reused imagery. **Limit:** Results can differ from other engines; similarity alone does not establish the original photographer, date or depicted person.

Source review: official-page checked.

### OS183 — [TinEye](https://tineye.com/)

Web / API / Browser extension · Free limited web search; commercial API/products · Third-party reverse-image lookup

**Use:** Find copies and altered versions of an image, compare matches and sort by discovery order. **Limit:** Oldest indexed match is not necessarily the original publication; no match means absent from this index, not absent from the web.

Source review: official-page checked.
Supporting sources: [help.tineye.com](https://help.tineye.com/article/265-tineye-tutorial)

### OS184 — [Forensically](https://29a.ch/photo-forensics/)

Web · Free · Browser-based image analysis

**Use:** Explore clone detection, noise, error-level analysis and other image-forensics views. **Limit:** Compression and ordinary editing can create suspicious-looking patterns; a visualization alone cannot prove manipulation.

Source review: official-page checked.

### OS185 — [InVID / WeVerify Verification Plugin](https://www.invid-project.eu/tools-and-services/invid-verification-plugin/)

Browser extension · Free; some integrations have external requirements · Mixed local processing and third-party lookups

**Use:** Extract video keyframes, inspect metadata and launch image-verification tools from a browser. **Limit:** Individual integrations and sites change; some actions send files or URLs to external services.

Source review: official-page checked.

### OS186 — [JPEGsnoop](https://github.com/ImpulseAdventure/JPEGsnoop)

GUI · Free/open source; Windows · Local file analysis

**Use:** Inspect JPEG structure, compression details and signatures for further image-analysis leads. **Limit:** Compression signatures and editing indicators are not conclusive authenticity tests; signature databases can lag current cameras/software.

Source review: official-page checked.

### OS187 — [C2PA Tool (c2patool)](https://github.com/contentauth/c2patool)

CLI · Free/open source · Local manifest analysis; validation may retrieve linked resources

**Use:** Read Content Credentials manifests and examine available signed provenance information. **Limit:** Valid provenance does not prove every depicted claim is true; absent credentials do not prove an image is fake or AI-generated.

Source review: official-page checked.

### OS188 — [digiKam](https://www.digikam.org/about/)

GUI · Free/open source; Windows/macOS/Linux · Local media organization; optional remote plugins

**Use:** Organize large media collections by tags, dates and metadata, and compare images during an investigation. **Limit:** It can edit files and tags; use working copies and review optional external-service plugins.

Source review: official-page checked.

### OS189 — [Search by Image](https://github.com/dessant/search-by-image)

Browser extension · Open source; browser-store pricing may vary · Queries selected third-party image engines

**Use:** Launch reverse-image checks across multiple engines from a common browser interface. **Limit:** It routes images or URLs to selected providers; each provider has separate retention policies and coverage.

Source review: official-page checked.

# 16. Public blockchain and cryptocurrency research

Read public ledger events and investigative labels separately. A wallet address is not automatically a person.

### OS190 — [Etherscan](https://etherscan.io/)

Web / API / CLI · Free web; API key and plan limits · Public-ledger/index lookup

**Use:** Inspect supported EVM transactions, transfers, contract source and address labels. **Limit:** Labels are an attribution layer over ledger facts; addresses are not automatically real-world people, and chain selection matters.

Source review: official-page checked.

### OS191 — [Blockstream Explorer / Esplora](https://blockstream.info/)

Web / API · Free/open source; self-hostable · Public-ledger lookup

**Use:** Explore Bitcoin and Liquid blocks, addresses, transaction inputs/outputs and scripts. **Limit:** Public transaction linkage does not establish legal ownership; confidential transaction details may be unavailable.

Source review: official-page checked.

### OS192 — [Blockchain.com Explorer](https://www.blockchain.com/explorer)

Web / API · Free public browsing; API limits · Public-ledger/index lookup

**Use:** Review supported blockchain addresses, transactions and block history. **Limit:** An address transaction history is not a verified identity profile; explorer labels and chain coverage need checking.

Source review: official-page checked.

### OS193 — [Blockchair](https://blockchair.com/)

Web / API / Browser extension · Free browsing; API/data access tiers · Public-ledger/index lookup

**Use:** Search supported blockchains and use structured data exports for reproducible analysis. **Limit:** Supported chains and API coverage differ; off-chain activity and ownership attribution are not fully observable.

Source review: official search-result checked.

### OS194 — [mempool.space](https://mempool.space/)

Web / API · Free/open source; self-hostable; enterprise options · Public-ledger and node-observation lookup

**Use:** Inspect Bitcoin transactions, confirmations, fees and current mempool context. **Limit:** Unconfirmed transactions can be replaced or disappear; the view reflects the observing node and time.

Source review: official-page checked.

### OS195 — [Solscan](https://solscan.io/)

Web / API · Free web; professional API tiers · Public Solana ledger/index lookup

**Use:** Examine Solana accounts, transactions, tokens and program interactions. **Limit:** Token names and unsolicited transfers can be deceptive; confirm exact addresses and transaction semantics.

Source review: official-page checked.

### OS196 — [TRONSCAN](https://tronscan.org/)

Web / API / CLI · Free web; API key and limits · Public TRON ledger/index lookup

**Use:** Inspect TRON addresses, token transfers, contracts and account metadata. **Limit:** A visible transfer or label needs contextual validation; off-chain exchange ownership cannot be inferred from a hop alone.

Source review: official-page checked.

### OS197 — [Breadcrumbs](https://www.breadcrumbs.app/)

Web / API · Freemium; paid data/features · Public-ledger analytics plus attribution data

**Use:** Visualize transaction paths and investigate cryptocurrency fund flows. **Limit:** Automated tracing uses assumptions; independently validate underlying transactions and address-attribution claims.

Source review: official search-result checked.

### OS198 — [Arkham](https://arkm.com/)

Web / API · Account; plan-dependent access · Public-ledger analytics plus attribution data

**Use:** Explore labeled entities, wallets, transaction relationships and flow visualizations. **Limit:** Entity labels and clustering are analytical claims, not conclusive proof of who controlled a transaction.

Source review: official-page checked.

### OS199 — [Chainabuse](https://chainabuse.com/)

Web / API · Free public reports; API/access terms · Third-party reported-abuse lookup

**Use:** Check whether relevant addresses, URLs or other indicators appear in submitted scam reports. **Limit:** A public allegation is not an adjudicated fact; corroborate evidence and beware malicious or mistaken reports.

Source review: official-page checked.

### OS200 — [Dune](https://dune.com/home)

Web / API · Freemium; account, query and export limits · Public-ledger data analysis

**Use:** Query structured blockchain datasets and inspect community-created analytical dashboards. **Limit:** Results depend on SQL logic, labels, data freshness and supported chains; reproduce important claims from underlying records.

Source review: official-page checked.

# 17. Unconventional public payment and commerce sources

Ordinary public profiles and commercial pages can corroborate identities, brands and technical claims.

### OS201 — [PayPal / PayPal.Me public profiles](https://www.paypal.com/paypalme/)

Web / Mobile · Free lookup where available; account may be needed · Public profile viewing; provider search

**Use:** Corroborate a publicly shared payment handle, profile name, image, business description or linked identity. **Limit:** Email/name/phone discoverability depends on search privacy settings and availability. A displayed profile is a clue, not proof of email ownership; no transaction is needed for this workflow.

Source review: Official page/docs reviewed.
Supporting sources: [securepayments.paypal.com](https://securepayments.paypal.com/us/cshelp/article/search-privacy-settings-help1077)

### OS202 — [Venmo public business and charity profiles](https://venmo.com/business/profiles)

Web / Mobile · Free public access; account restrictions vary · Public profile viewing; provider search

**Use:** Cross-check a business handle, description, imagery and voluntarily displayed contact information. **Limit:** Visibility follows account settings; private transactions and hidden friends are not public evidence. Display names are not identity verification.

Source review: Official page/docs reviewed.
Supporting sources: [venmo.com](https://venmo.com/legal/us-privacy-policy)

### OS203 — [Cash App public $cashtags](https://cash.app/)

Web / Mobile · Free public/profile access where available · Public identifier/profile viewing

**Use:** Compare a publicly advertised $cashtag with a campaign, storefront or linked social profile. **Limit:** A public identifier does not reveal private financial records or establish the legal identity behind an account.

Source review: Official page/docs reviewed.
Supporting sources: [cash.app](https://cash.app/learn/getting-started/how-to-send-and-receive-money)

### OS204 — [Ko-fi public creator pages](https://ko-fi.com/)

Web · Free public viewing · Direct public profile viewing

**Use:** Find creator biographies, handles and voluntarily linked social accounts or storefronts. **Limit:** Public links can be impersonated or stale; an apparent name match needs independent corroboration.

Source review: Official page/docs reviewed.
Supporting sources: [help.ko-fi.com](https://help.ko-fi.com/hc/en-us/articles/32432965286557-Setting-up-your-social-links)

### OS205 — [GoFundMe public fundraisers](https://www.gofundme.com/discover)

Web · Free public viewing · Public source browsing

**Use:** Review public campaign narratives, organizer information, updates and linked claims when assessing a fundraiser. **Limit:** A campaign assertion or image is not independently verified fact; preserve dates and corroborate beyond the fundraiser.

Source review: Official page/docs reviewed.

### OS206 — [Kickstarter public projects](https://www.kickstarter.com/discover)

Web · Free public viewing; some features need account · Public source browsing

**Use:** Research a public project, creator history, updates and links to other business identities. **Limit:** Claims and timelines are creator-provided. Access can require scripts; project pages were not functionally tested.

Source review: Official endpoint reached; JavaScript-heavy page yielded no readable body. Capability not independently exercised.

### OS207 — [eBay public profiles and feedback](https://www.ebay.com/help/ebay-profile-page/selling/ebay-profile-page?id=5184)

Web · Free public viewing; account limits vary · Public marketplace records

**Use:** Corroborate a seller handle, public profile description, account history and visible reputation signals. **Limit:** Feedback is a platform-specific signal and can be manipulated; an account may change hands or be compromised.

Source review: Official page/docs reviewed.

### OS208 — [Etsy public shops and profiles](https://www.etsy.com/)

Web · Free public viewing · Public marketplace records

**Use:** Compare a storefront’s About section, public biography, product imagery and external links with other business claims. **Limit:** Descriptions are self-published; copied images or names do not establish shared ownership.

Source review: Official page/docs reviewed.
Supporting sources: [help.etsy.com](https://help.etsy.com/hc/en-us/articles/115015628487-How-to-Edit-Your-Shop-s-About-Section)

### OS209 — [Greenhouse public job boards / Job Board API](https://docs.greenhouse.io/job-board.html)

Web / API · Free public job listings · Public recruitment data requests

**Use:** Read published jobs, departments and locations as clues to an organization’s technologies, suppliers and expansion. **Limit:** A job requirement is an inference about a stack, not proof of deployment. Public job listings differ from private applicant data.

Source review: Official page/docs reviewed.

# 18. Advertising transparency sources

Study public ad records and campaign relationships. Coverage and disclosure differ by platform and region.

### OS210 — [Google Ads Transparency Center](https://adstransparency.google.com/)

Web · Free · Third-party advertising index

**Use:** Research public advertiser records and ad creatives to connect campaigns, brands and destination websites. **Limit:** Coverage, geography and retention vary; an advertiser record does not establish who controlled every linked destination.

Source review: Official page/docs reviewed.

### OS211 — [TikTok Commercial Content Library](https://library.tiktok.com/)

Web · Free public library; API access separate · Third-party advertising index

**Use:** Search disclosed advertising and other commercial content in the library’s covered markets. **Limit:** This is not a complete worldwide history of all TikTok content; date, market and content-category coverage matter.

Source review: Official page/docs reviewed.
Supporting sources: [support.tiktok.com](https://support.tiktok.com/en/account-and-privacy/personalized-ads-and-data/commercial-content-library)

### OS212 — [Meta Ad Library](https://business.facebook.com/ads/library)

Web / API · Free web; API eligibility varies · Third-party advertising index

**Use:** Inspect active ads across Meta services and additional political or issue-ad information where available. **Limit:** Coverage and historical fields differ by ad type and region. A page name or linked site can be misleading or compromised.

Source review: Official page/docs reviewed.

# 19. Maps, geolocation, and historical imagery

Corroborate visual clues against maps and imagery. Always distinguish image capture dates from product publication dates.

### OS213 — [Google Earth / Earth Pro](https://www.google.com/earth/desktop/)

Web / GUI · Free core access · Third-party imagery and map service; desktop analysis/imports

**Use:** Compare terrain, building layouts, and historical imagery; Earth Pro imports GIS data and exports annotated views. **Limit:** Imagery is a dated mosaic, not a live feed. Check image acquisition dates and scale before making a timing claim.

Source review: Primary-source search excerpt reviewed.

### OS214 — [Google Street View](https://www.google.com/streetview/)

Web / Mobile · Free viewing; API licensing separate · Third-party street-level imagery

**Use:** Match facades, road signs, junctions, and other visible landmarks; compare older panoramas where available. **Limit:** Capture dates, coverage, blur, and user-contributed imagery vary. A matching location does not establish when a submitted photo was taken.

Source review: Primary page reviewed.

### OS215 — [OpenStreetMap](https://www.openstreetmap.org/)

Web / Dataset / API · Free; attribution and reuse terms apply · Community map database

**Use:** Inspect roads, paths, buildings, land use, and points of interest; export geographic features for comparison. **Limit:** Community coverage and tagging vary. Absence from the map is not proof that a feature does not exist.

Source review: Primary page reviewed.
Supporting sources: [www.openstreetmap.org](https://www.openstreetmap.org/about)

### OS216 — [Overpass Turbo](https://overpass-turbo.eu/)

Web / API · Free; public endpoint resource limits · Queries OpenStreetMap data through Overpass

**Use:** Find geographic features matching combinations of tags in an area, then visualize or export them. **Limit:** Results depend on OSM tagging and freshness; overly broad queries may time out. It does not search every map provider.

Source review: Primary page reviewed.

### OS217 — [Nominatim](https://nominatim.org/)

Web / API / CLI · Free open-source; public service usage limits · OSM geocoding service or self-hosted database

**Use:** Convert place descriptions to coordinates and coordinates to nearby mapped addresses or places. **Limit:** Reverse geocoding chooses an appropriate nearby mapped object; it is not a surveyed ownership boundary or proof of an exact address.

Source review: Primary page reviewed.

### OS218 — [Mapillary](https://www.mapillary.com/)

Web / API · Free viewing; developer token and terms for API · Crowdsourced street-level imagery service

**Use:** Corroborate road layouts, signs, storefronts, and scene context when other street imagery is sparse. **Limit:** Coverage and capture dates depend on contributors; check image metadata and avoid treating object recognition as verified ground truth.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [help.mapillary.com](https://help.mapillary.com/hc/en-us/articles/360010234680-Accessing-imagery-and-data-through-the-Mapillary-API)

### OS219 — [KartaView](https://kartaview.org/)

Web / API · Free public viewing; account for contributions · Crowdsourced road imagery and metadata

**Use:** Compare street scenes and inspect capture timestamps, direction, and photo sequences. **Limit:** Contributor GPS, heading, and timestamps can be inaccurate; licensing and API authentication differ by operation.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [kartaview.org](https://kartaview.org/doc); [kartaview.org](https://kartaview.org/doc/photos)

### OS220 — [GeoNames](https://www.geonames.org/)

Web / API / Dataset · Free downloads and limited API; premium services · Third-party gazetteer and geographic web services

**Use:** Resolve place-name variants, alternate spellings, postal references, time zones, and geographic hierarchy. **Limit:** Many places share names. Coordinates usually describe a geographic feature, not a particular person or street address.

Source review: Primary page reviewed.

### OS221 — [QGIS](https://qgis.org/)

GUI / CLI / Python · Free open-source · Local GIS analysis; optional remote layers/plugins

**Use:** Overlay imagery and vector data, measure spatial relationships, georeference images, and produce defensible maps. **Limit:** Choose the correct coordinate reference system and retain layer provenance; an attractive map can still encode wrong data.

Source review: Primary page reviewed.

### OS222 — [GDAL / OGR](https://gdal.org/en/stable/)

CLI / Library · Free open-source · Local raster/vector inspection and transformation

**Use:** Inspect geographic metadata, convert formats, reproject layers, and prepare evidence for GIS tools. **Limit:** Resampling and reprojection can alter pixels and geometry; preserve originals and record the transformations.

Source review: Primary page reviewed.

### OS223 — [GeoPandas](https://geopandas.org/en/stable/)

Python · Free open-source · Local programmatic geospatial analysis

**Use:** Join locations to polygons, compare distances, clean spatial datasets, and analyze collections of public records. **Limit:** Distance calculations in the wrong coordinate system can be misleading; input quality still determines the result.

Source review: Primary page reviewed.

### OS224 — [geojson.io](https://geojson.io/)

Web · Free open-source · Browser-based geometry editing; external basemap and optional sharing

**Use:** Quickly draw, inspect, convert, and annotate GeoJSON points, lines, and areas of interest. **Limit:** Sharing or saving through an external service may disclose the geometry. It edits geographic data; it does not verify it.

Source review: Primary documentation reviewed; application itself not tested.
Supporting sources: [github.com](https://github.com/mapbox/geojson.io)

### OS225 — [Esri World Imagery Wayback](https://livingatlas.arcgis.com/wayback/)

Web / API · Free viewer; service terms apply · Third-party archive of published basemap versions

**Use:** Compare earlier versions of the World Imagery basemap and inspect available imagery metadata. **Limit:** A Wayback release date is the map publication date, not necessarily the image acquisition date. Read the local imagery metadata.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [github.com](https://github.com/Esri/wayback-core); [www.esri.com](https://www.esri.com/arcgis-blog/products/arcgis-living-atlas/imagery/wayback-with-world-imagery-metadata)

### OS226 — [Copernicus Browser](https://browser.dataspace.copernicus.eu/)

Web / API · Free account; quotas and dataset terms · Satellite catalogue, visualization, and data access

**Use:** Search, compare, and download Sentinel and other imagery by area and time; inspect land and infrastructure changes. **Limit:** Cloud cover, revisit gaps, and sensor resolution constrain conclusions. Pixel size is not the same as reliable object identification.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [documentation.dataspace.copernicus.eu](https://documentation.dataspace.copernicus.eu/Applications/Browser.html)

### OS227 — [NASA Worldview](https://worldview.earthdata.nasa.gov/)

Web · Free · Earth-observation imagery viewer

**Use:** Explore time-indexed global satellite layers for smoke, clouds, storms, snow, and broad environmental context. **Limit:** Many layers are too coarse for individual structures; near-real-time imagery may have processing delays or quality limitations.

Source review: Primary-source search excerpt reviewed.

### OS228 — [NASA Earthdata Search](https://search.earthdata.nasa.gov/)

Web / Dataset · Free discovery; Earthdata account for many downloads · Scientific data catalogue and distribution services

**Use:** Find underlying Earth-observation datasets and granules for an area, date range, instrument, or phenomenon. **Limit:** Scientific formats and processing levels require interpretation. Search availability does not guarantee unrestricted access to every dataset.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov/documentation/for_users/welcome); [github.com](https://github.com/nasa/earthdata-search)

### OS229 — [USGS EarthExplorer](https://earthexplorer.usgs.gov/)

Web · Free discovery; account for many downloads · USGS satellite, aerial, and cartographic catalogue

**Use:** Find historic aerial photography, Landsat scenes, elevation data, and associated metadata. **Limit:** Coverage, acquisition dates, resolution, and download eligibility differ by collection.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [www.usgs.gov](https://www.usgs.gov/tools/earthexplorer)

### OS230 — [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/)

Web / API / Dataset · Free; key for some API services · Satellite thermal-anomaly maps and data

**Use:** Check public fire and hotspot observations against an incident timeline or wider environmental context. **Limit:** A hotspot is a sensor observation, not proof of a particular fire cause, explosion, or actor. Clouds and resolution affect detections.

Source review: Primary page reviewed.

### OS231 — [ASF Vertex / asf_search](https://search.asf.alaska.edu/)

Web / API / Python · Free discovery; Earthdata authentication for downloads · Synthetic-aperture radar catalogue and analysis services

**Use:** Locate SAR scenes and metadata, retrieve imagery, and compare change indicators where optical clouds are a problem. **Limit:** SAR is not an ordinary photograph; interpretation and processing choices matter, and change does not identify its cause.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [docs.asf.alaska.edu](https://docs.asf.alaska.edu/vertex/manual/); [asf.alaska.edu](https://asf.alaska.edu/services/)

### OS232 — [Planet Explorer](https://www.planet.com/explorer/)

Web / API · Commercial account; qualifying research access may exist · Commercial imagery archive and ordering platform

**Use:** Search commercial imagery by area and date, review metadata, and compare repeated observations. **Limit:** Availability, delivery delay, resolution, and redistribution rights depend on the imagery and account; imagery is not continuous video.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [docs.planet.com](https://docs.planet.com/platform/get-started/access-data/search-and-preview/)

### OS233 — [IndianaMap](https://www.indianamap.org/)

Web / Dataset · Free public layers · State geospatial catalogue and map viewer

**Use:** Find Indiana aerial imagery, roads, parcels, elevation, and administrative layers for local scene and organization research. **Limit:** Layers come from different agencies and dates. Parcel geometry and map labels do not substitute for recorded title documents.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [www.in.gov](https://www.in.gov/gis/geoinsights/posts/exploring-the-indianamap-viewer/)

### OS234 — [National Library of Scotland Map Images](https://maps.nls.uk/)

Web · Free viewing; reuse terms vary by collection · Historic map archive with georeferenced overlays

**Use:** Compare historic maps with modern imagery to identify renamed roads, former sites, and changes to landscapes. **Limit:** Historic surveys have positional error and publication lag; a georeferenced overlay is not a modern cadastral survey.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [geo.nls.uk](https://geo.nls.uk/maps/ten-things/)

# 20. Time, weather, and environmental corroboration

Test time and environment hypotheses with explicit assumptions and measurement uncertainty.

### OS235 — [SunCalc](https://www.suncalc.org/)

Web · Free · Astronomical calculation for a supplied location and date

**Use:** Compare sun direction, altitude, and possible shadow direction while assessing an image or scene. **Limit:** A shadow inference needs defensible assumptions about date, location, slope, camera geometry, and object shape.

Source review: Primary page reviewed.

### OS236 — [timeanddate.com](https://www.timeanddate.com/)

Web / API · Free web tools; some APIs and features paid · Time-zone, astronomical, and weather reference service

**Use:** Resolve time zones and daylight-saving offsets, compare sun/moon conditions, and find weather context. **Limit:** A device clock may be wrong, and a timezone conversion does not validate the original timestamp.

Source review: Primary page reviewed.

### OS237 — [Meteostat](https://meteostat.net/)

Web / API / CLI / Python / Dataset · Open data and free tooling; hosted API terms vary · Historical weather data aggregation and local analysis

**Use:** Retrieve weather station observations and time series to corroborate a claimed place and date. **Limit:** Interpolated point estimates are not direct observations at that exact point; station coverage and missing data vary.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [meteostat.net](https://meteostat.net/docs)

### OS238 — [NOAA Climate Data Online](https://www.ncei.noaa.gov/cdo-web/)

Web / API / Dataset · Free; token for some APIs · Official historical weather and station archive

**Use:** Find recorded temperature, precipitation, and station histories for temporal or environmental corroboration. **Limit:** Check station distance, reporting interval, units, quality flags, and coverage before comparing an observation with a photo.

Source review: Primary-source search excerpt reviewed.

# 21. Aviation, maritime, radio, and space records

Research assets, registrations and public telemetry. Registration, operator, broadcast position and passenger identity are different facts.

### OS239 — [Flightradar24](https://www.flightradar24.com/)

Web / API / Mobile · Freemium; history and API access depend on plan · Third-party aviation telemetry and flight information

**Use:** Corroborate public commercial flight activity, aircraft identifiers, airport operations, and historical aviation context. **Limit:** Receiver coverage, filtering, and estimated positions vary. An aircraft record does not establish which person was aboard.

Source review: Primary page reviewed.
Supporting sources: [www.flightradar24.com](https://www.flightradar24.com/about)

### OS240 — [FlightAware / AeroAPI](https://www.flightaware.com/)

Web / API / Mobile · Freemium; commercial API and advanced history · Third-party aviation status and historical data

**Use:** Research public flight status, airport operations, and aircraft/route history for event corroboration. **Limit:** Schedule, filed plan, estimated position, and observed position are different evidence types; none identifies passengers.

Source review: Primary page reviewed.

### OS241 — [ADS-B Exchange](https://www.adsbexchange.com/)

Web / API · Public viewing; historical data and API access may be paid · Crowdsourced aircraft-broadcast aggregation

**Use:** Examine aviation telemetry and aircraft identifiers for authorized research and public-event verification. **Limit:** ADS-B signals and identity fields can be erroneous or spoofed, and ground receiver coverage is uneven.

Source review: Primary page reviewed.

### OS242 — [OpenSky Network](https://opensky-network.org/)

Web / API / Dataset · Public access with account and research restrictions for some data · Research-oriented aircraft telemetry archive

**Use:** Analyze aviation activity and historical flight datasets with documented research access. **Limit:** Access tiers, rate limits, and dataset licenses differ; telemetry gaps do not prove an aircraft was absent.

Source review: Primary page reviewed.

### OS243 — [FAA Aircraft Registry Inquiry](https://registry.faa.gov/aircraftinquiry/)

Web · Free public records · Official aircraft registration database

**Use:** Resolve U.S. registration marks to registered aircraft details and available registration records. **Limit:** Registered owner, operator, lessee, and passenger are different roles. Some personally identifying information may be withheld.

Source review: Primary page reviewed.

### OS244 — [MarineTraffic](https://www.marinetraffic.com/)

Web / API / Mobile · Freemium; historical and API products generally paid · Third-party maritime telemetry and ship data

**Use:** Corroborate public commercial shipping, port calls, vessel particulars, and historical movements. **Limit:** AIS identity and position can be wrong or manipulated. A vessel association does not identify a crew member or beneficial owner.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [support.marinetraffic.com](https://support.marinetraffic.com/en/articles/9552659-api-services)

### OS245 — [VesselFinder](https://www.vesselfinder.com/)

Web / API / Mobile · Freemium; API credits or subscriptions · Third-party AIS, port-call, and ship data service

**Use:** Cross-check public vessel particulars and shipping activity using an additional AIS provider. **Limit:** Providers may share upstream receivers; matching results may not be independent corroboration. AIS gaps and false identifiers remain possible.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [api.vesselfinder.com](https://api.vesselfinder.com/docs/)

### OS246 — [Global Fishing Watch](https://globalfishingwatch.org/platform/map)

Web / API / Dataset · Free public tools; account/token and dataset terms · Public vessel, satellite, and modeled fishing datasets

**Use:** Study commercial fishing patterns, maritime activity, public vessel records, and environmental context. **Limit:** Fishing activity is inferred from data and models; a detection or risk flag does not by itself establish illegal fishing or wrongdoing.

Source review: Primary page reviewed.
Supporting sources: [globalfishingwatch.org](https://globalfishingwatch.org/our-technology/)

### OS247 — [Equasis](https://www.equasis.org/)

Web · Free registration · Shipping safety and ship/company record aggregation

**Use:** Research a merchant vessel by stable identifiers and compare safety, inspection, and recorded company information. **Limit:** Records may lag changes; registered ownership and management do not necessarily reveal ultimate beneficial ownership.

Source review: Primary page reviewed.
Supporting sources: [www.equasis.org](https://www.equasis.org/EquasisWeb/public/HomePage)

### OS248 — [ITU MARS](https://www.itu.int/en/ITU-R/terrestrial/mars/Pages/default.aspx)

Web · Free public queries; some datasets have separate access terms · Official maritime radio identity information

**Use:** Cross-check ship and coast-station call signs, MMSIs, IMO references, and related radio records. **Limit:** Records reflect administrations' submissions and may be stale; an assigned MMSI does not authenticate every broadcast using it.

Source review: Primary page reviewed.

### OS249 — [FCC Universal Licensing System](https://wireless2.fcc.gov/UlsApp/UlsSearch/searchLicense.jsp)

Web / Dataset · Free public search and datasets · Official wireless license and application records

**Use:** Look up call signs, licensees, radio services, and licensed operating areas; download structured records. **Limit:** A license indicates authorization, not proof of current transmissions, current equipment use, or a particular person's location.

Source review: Official FCC data catalogue excerpts reviewed; search UI inaccessible to research tool.
Supporting sources: [opendata.fcc.gov](https://opendata.fcc.gov/Wireless/FCC-Universal-Licensing-System-ULS-/x28i-i4z4)

### OS250 — [FCC Antenna Structure Registration](https://wireless2.fcc.gov/UlsApp/AsrSearch/asrRegistrationSearch.jsp)

Web / Dataset · Free public records · Official registered antenna-structure information

**Use:** Identify registered towers and compare structure locations and registration information with public imagery. **Limit:** ASR does not include every antenna or small cell. A structure owner is not necessarily the operator of every radio mounted on it.

Source review: Official regulatory excerpts reviewed; search UI inaccessible to research tool.
Supporting sources: [www.fcc.gov](https://www.fcc.gov/wireless/systems-utilities/antenna-structure-registration)

### OS251 — [FCC Equipment Authorization / FCC ID Search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm)

Web · Free public filings · Official device certification records

**Use:** Identify a radio product from its FCC ID and examine available certification exhibits, test reports, photographs, or manuals. **Limit:** Confidentiality may withhold exhibits; an FCC ID identifies a certified design or grantee, not the device's current owner or firmware.

Source review: Official regulatory excerpts reviewed; search UI inaccessible to research tool.
Supporting sources: [www.fcc.gov](https://www.fcc.gov/oet/ea/fccid)

### OS252 — [RadioReference](https://www.radioreference.com/)

Web / API · Freemium; premium data and integration services · Community radio-frequency and system database

**Use:** Understand published frequency allocations, trunked-system descriptions, and radio terminology in public material. **Limit:** Community records may be stale. A listed frequency does not prove that a transmission occurred or who transmitted it.

Source review: Primary page reviewed.

### OS253 — [CelesTrak](https://celestrak.org/)

Web / Dataset · Free public data; usage limits · Satellite catalogue and orbital element publication

**Use:** Identify satellites and model expected orbital positions for astronomical or imagery context. **Limit:** Orbital predictions depend on element age and propagation assumptions; they are not direct observations or proof that an image was collected.

Source review: Primary page reviewed.

### OS254 — [SatNOGS](https://satnogs.org/)

Web / API / Software · Free open-source and public data · Community satellite ground-station network and database

**Use:** Inspect public satellite metadata and recorded observations; understand public radio-space identifiers. **Limit:** A scheduled observation is not a successful observation. Receiver coverage, decoding quality, and attribution need checking.

Source review: Primary page reviewed.

# 22. Companies, organizations, and regulatory records

Resolve legal entities and read published records in jurisdictional context. Preserve identifiers and filing dates.

### OS255 — [Companies House](https://find-and-update.company-information.service.gov.uk/)

Web / API / Dataset · Free core public records and API; some ordered services differ · Official UK company register and filed documents

**Use:** Research company numbers, officers, filing histories, registered offices, and available ownership/control filings. **Limit:** Filed information can be inaccurate or stale; Companies House warns that it does not check all filed information. Registered office is not proof of trading location.

Source review: Primary page reviewed.
Supporting sources: [developer.company-information.service.gov.uk](https://developer.company-information.service.gov.uk/get-started/)

### OS256 — [SEC EDGAR](https://www.sec.gov/search-filings)

Web / API / Dataset · Free; fair-access requirements · Official U.S. securities filings

**Use:** Read public-company filings, exhibits, subsidiary lists, disclosed risks, and reported corporate relationships. **Limit:** Not all companies file with the SEC; filings describe particular periods and may later be amended.

Source review: Primary page reviewed.
Supporting sources: [www.sec.gov](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)

### OS257 — [OpenCorporates](https://opencorporates.com/)

Web / API · Public browsing with restrictions; commercial API/data plans · Cross-jurisdiction corporate register aggregation

**Use:** Discover entities, identifiers, jurisdictions, and source records across corporate registries. **Limit:** Use the originating registry for important conclusions; aggregation can lag updates and identical names may refer to different entities.

Source review: Primary page reviewed.

### OS258 — [GLEIF LEI Search](https://www.gleif.org/en/lei-search)

Web / API / Dataset · Free public access · Global Legal Entity Identifier reference data

**Use:** Resolve entities using LEIs and compare legal names, registration references, and reported parent relationships. **Limit:** Not every organization has an LEI; lapsed records and reporting exceptions limit what ownership relationships can be inferred.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [www.gleif.org](https://www.gleif.org/en/lei-data/access-and-use-lei-data)

### OS259 — [ICIJ Offshore Leaks Database](https://offshoreleaks.icij.org/)

Web / Dataset · Free · Published investigative offshore-entity datasets

**Use:** Explore published entity, intermediary, officer, and address relationships in named investigative datasets. **Limit:** Records are historical and source-specific. Appearing in the database is not evidence of unlawful activity.

Source review: Primary page reviewed.

### OS260 — [OCCRP Aleph](https://aleph.occrp.org/)

Web / API / Self-hosted · Public datasets; account/eligibility for some collections; open-source software · Investigative document and entity search platform

**Use:** Cross-reference names and companies across public datasets, search documents, and examine relationships and timelines. **Limit:** Collections have different access rules and provenance. A name match or graph connection needs independent corroboration.

Source review: Primary documentation reviewed; application itself not tested.
Supporting sources: [docs.aleph.occrp.org](https://docs.aleph.occrp.org/)

### OS261 — [Indiana INBiz Business Search](https://inbiz.in.gov/public-search)

Web · Free public search; some documents/services may cost · Official Indiana entity, trademark, and related registers

**Use:** Verify an Indiana business's legal identity, status, registered agent, and available filings. **Limit:** Active status concerns registration obligations; it is not a guarantee of solvency, legitimacy, or a physical operating address.

Source review: Primary-source search excerpt reviewed.

### OS262 — [The Gazette](https://www.thegazette.co.uk/)

Web / Dataset · Free search; some data services/products differ · Official UK public-notice publications

**Use:** Search company insolvency notices, legal notices, appointments, and historic notices across the London, Edinburgh, and Belfast Gazettes. **Limit:** Read the full notice and its date; a notice alone may not reveal the current status or final outcome.

Source review: Primary page reviewed.

### OS263 — [FCA Financial Services Register](https://register.fca.org.uk/)

Web / API · Free public lookup and API registration; paid data extracts · Official UK financial-services registration and permission records

**Use:** Check a firm's registered details, status, and relevant permissions when assessing public business claims. **Limit:** A real registration can be copied by a clone firm; match official contact details and the specific permission, not just the name.

Source review: Primary documentation reviewed; application itself not tested.
Supporting sources: [www.fca.org.uk](https://www.fca.org.uk/firms/financial-services-register)

### OS264 — [IRS Tax Exempt Organization Search](https://www.irs.gov/charities-non-profits/tax-exempt-organization-search)

Web / Dataset · Free · Official U.S. tax-exempt organization records

**Use:** Check exemption status, determination letters, revocation information, and available Form 990 filings. **Limit:** Tax exemption is not an endorsement; filing and revocation data can lag, and similarly named entities must be resolved by identifiers.

Source review: Primary page reviewed.

### OS265 — [ProPublica Nonprofit Explorer](https://projects.propublica.org/nonprofits/)

Web / API · Free · Searchable aggregation of IRS nonprofit filings

**Use:** Read and compare nonprofit financial filings, reported officers, grants, and organizational relationships. **Limit:** Information is filing-period dependent and can be amended; check the original filing and EIN before connecting entities.

Source review: Primary page reviewed.

### OS266 — [Charity Commission Register — England and Wales](https://register-of-charities.charitycommission.gov.uk/)

Web / API / Dataset · Free · Official charity registration and financial records

**Use:** Review charity numbers, stated purposes, trustees, filings, and financial information. **Limit:** Coverage has statutory exceptions; absence is not proof of illegitimacy. Scotland and Northern Ireland have separate registers.

Source review: Primary documentation reviewed; application itself not tested.
Supporting sources: [www.gov.uk](https://www.gov.uk/find-charity-information)

### OS267 — [OSCR Scottish Charity Register](https://www.oscr.org.uk/about-charities/search-the-register/)

Web / API / Dataset · Free; API arrangements available · Official Scottish charity registration records

**Use:** Verify Scottish charity identity, status, finances, activities, and available annual reporting. **Limit:** Registration is not a blanket assurance of trustworthy conduct; inspect dated filings and the charity number.

Source review: Primary page reviewed.

### OS268 — [ScotLIS — Registers of Scotland](https://scotlis.ros.gov.uk/)

Web · Free search; title documents and business services may cost · Official Scottish land and property register

**Use:** Find registered property references and obtain available title information for authorized property or corporate research. **Limit:** Map search and title documents have different evidential roles; some historic Sasine records require another service. Owner, occupier, and beneficial owner can differ.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [scotlis.ros.gov.uk](https://scotlis.ros.gov.uk/help-and-guidance)

# 23. Sanctions and public risk lists

Use the authoritative current list and its identifiers; investigate possible matches instead of equating names.

### OS269 — [OpenSanctions](https://www.opensanctions.org/)

Web / API / Dataset · Free noncommercial datasets; commercial/API plans and licenses · Aggregation of sanctions, PEP, and other public risk datasets

**Use:** Cross-check organization names and identifiers against sourced public lists and inspect the originating records. **Limit:** A fuzzy name match is only a lead. PEP status is not wrongdoing, and list categories have different meanings.

Source review: Primary page reviewed.

### OS270 — [OFAC Sanctions List Search](https://sanctionssearch.ofac.treas.gov/)

Web / Dataset · Free · Official U.S. sanctions list lookup

**Use:** Compare names, aliases, and identifiers with current published OFAC list entries. **Limit:** Fuzzy matches can be false positives. A search score is not a legal determination about a person, organization, or transaction.

Source review: Primary page reviewed.

### OS271 — [UK Sanctions List](https://www.gov.uk/government/publications/the-uk-sanctions-list)

Web / Dataset · Free · Official current UK sanctions publication and search

**Use:** Search current designated-person/entity entries and download the published list for identifier comparison. **Limit:** Use the UK Sanctions List: the former OFSI Consolidated List closed on 28 January 2026 and is no longer updated. Name matches still require resolution.

Source review: Primary page reviewed.
Supporting sources: [search-uk-sanctions-list.service.gov.uk](https://search-uk-sanctions-list.service.gov.uk/)

# 24. Procurement, suppliers, and public spending

Learn from published requirements, contract awards and spending. Announced intent and actual implementation differ.

### OS272 — [USAspending.gov](https://www.usaspending.gov/)

Web / API / Dataset · Free · Official U.S. federal award and spending data

**Use:** Research recipients, awards, agencies, subawards, and reported spending relationships. **Limit:** Award value, obligations, and actual outlays are different quantities. Reporting quality and update timing vary by source.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [api.usaspending.gov](https://api.usaspending.gov/)

### OS273 — [SAM.gov](https://sam.gov/)

Web / API / Dataset · Free public information; account/API key for some features · Official federal contracting and entity information

**Use:** Find contracting notices, registered entity details, assistance information, and public exclusion or integrity records. **Limit:** An advertised opportunity is not a contract award; a listed supplier is not necessarily the current operator of a system.

Source review: Primary page reviewed.

### OS274 — [Contracts Finder](https://www.gov.uk/contracts-finder)

Web / API / Dataset · Free search; account for saved services · UK public procurement notices and awards

**Use:** Research public purchasing, supplier relationships, project descriptions, and historical technology choices. **Limit:** Coverage depends on jurisdiction, notice type, and procurement rules; use alongside Find a Tender and devolved portals.

Source review: Primary-source search excerpt reviewed.

### OS275 — [Find a Tender](https://www.find-tender.service.gov.uk/Search)

Web · Free public search · Official UK procurement notice service

**Use:** Search public tender and award notices, organizations, requirements, and dates. **Limit:** Procurement publication rules have changed; do not assume all historic or lower-value spending appears here.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [www.gov.uk](https://www.gov.uk/find-tender)

### OS276 — [Public Contracts Scotland](https://www.publiccontractsscotland.gov.uk/)

Web · Free public search; registration for additional functions · Official Scottish public procurement portal

**Use:** Find Scottish contract notices and awards, buyer organizations, project requirements, and contract dates. **Limit:** A notice can describe intended rather than delivered technology; compare contract awards, amendments, and later notices.

Source review: Primary-source search excerpt reviewed.

### OS277 — [TED — Tenders Electronic Daily](https://ted.europa.eu/)

Web / API / Dataset · Free public data; account for some functions · Official EU procurement notice publication

**Use:** Search European procurement by buyer, supplier, subject classification, location, and publication date. **Limit:** Not every purchase is covered; notice publication date, contract award date, and service start date are different.

Source review: Primary page reviewed.

### OS278 — [ImportYeti](https://www.importyeti.com/)

Web · Free account/core searching; paid features · Searchable customs shipment-record aggregation

**Use:** Identify publicly reported commercial supplier and consignee relationships as leads for organizational research. **Limit:** Shipping records do not reveal the complete supply chain; aliases, intermediaries, confidential records, and unrepresented transport modes create gaps.

Source review: Primary page reviewed.

# 25. Courts and legal publication

Read procedural context carefully. A complaint, docket entry and judicial finding have different evidentiary meanings.

### OS279 — [PACER](https://pacer.uscourts.gov/)

Web · Account required; fees and waivers apply · Official U.S. federal court records and case index

**Use:** Retrieve dockets, filings, and available court decisions from federal cases. **Limit:** Charges can apply to searches and documents. A complaint states allegations, and PACER does not cover every state or local court.

Source review: Primary page reviewed.

### OS280 — [CourtListener / RECAP](https://www.courtlistener.com/)

Web / API / Browser extension · Free public archive; API and advanced services have tiers · Free Law Project case-law and collected PACER-document archive

**Use:** Search opinions and archived federal docket documents; RECAP can reveal an available free copy of a PACER document. **Limit:** The RECAP archive is incomplete and may trail the court docket. Distinguish allegations, procedural orders, and final decisions.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [wiki.free.law](https://wiki.free.law/c/courtlistener/help/api/rest/v4/recap)

### OS281 — [Indiana MyCase](https://public.courts.in.gov/mycase/)

Web · Free public search; restricted records excluded · Official Indiana public court-case lookup

**Use:** Check public case histories and documents in participating Indiana courts. **Limit:** Coverage depends on the court and record type; confidential records are not public. Name similarity is not identity confirmation or proof of guilt.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [www.in.gov](https://www.in.gov/courts/help/mycase/)

### OS282 — [Find Case Law — The National Archives](https://caselaw.nationalarchives.gov.uk/)

Web · Free public judgments; computational reuse rules differ · Official published court judgments and tribunal decisions

**Use:** Read judgments from England and Wales plus covered UK-wide Supreme Court and Privy Council decisions. **Limit:** The service explicitly does not contain every judgment; it is not a complete UK court-docket or criminal-record search.

Source review: Primary page reviewed.

### OS283 — [Scottish Courts and Tribunals Judgments](https://www.scotcourts.gov.uk/judgments/)

Web · Free published judgments · Official Scottish judicial publication

**Use:** Find published judgments, opinions, and fatal-accident determinations with court and date context. **Limit:** Publication is selective and some records are restricted or redacted; a judgment must be read in procedural context.

Source review: Primary page reviewed.

### OS284 — [BAILII](https://www.bailii.org/)

Web / RSS · Free; bulk scraping prohibited by provider · British and Irish legal-material aggregation

**Use:** Search case law, legislation, historic Scottish reports, and other primary legal texts across covered jurisdictions. **Limit:** Coverage differs by collection. The site prohibits bulk downloading and automated scraping; use its normal search and published access terms.

Source review: Primary-source search excerpt reviewed.

# 26. News, archives, and public datasets

Find historical reporting and structured public data. Aggregated records can contain errors or reflect reused reporting.

### OS285 — [GDELT](https://www.gdeltproject.org/)

Web / API / Dataset · Free public datasets; external compute may cost · Automated global news/event and entity datasets

**Use:** Find reporting patterns, article leads, event mentions, and geographic context across large multilingual news collections. **Limit:** Machine extraction, translation, and geocoding make mistakes; duplicate articles are not independent confirmation.

Source review: Primary page reviewed.

### OS286 — [Media Cloud](https://www.mediacloud.org/)

Web / API · Free research tools; account and usage limits may apply · News-source directory and media-analysis platform

**Use:** Compare topic coverage over time and find sources or narratives across selected media collections. **Limit:** Its indexed media universe is incomplete; story counts describe the collection, not necessarily public opinion or real-world event frequency.

Source review: Primary page reviewed.

### OS287 — [Google Fact Check Explorer / Claim Search API](https://factchecktools.google.com/search/explorer)

Web / API · Free web search; API key and quotas · Index of published fact-check claims and reviews

**Use:** Find prior investigations of a claim, image, or recurring narrative before starting from scratch. **Limit:** It indexes other publishers' reviews; inspect their evidence, date, claim wording, and scope instead of treating the rating as self-proving.

Source review: Primary documentation reviewed; application itself not tested.
Supporting sources: [developers.google.com](https://developers.google.com/fact-check/tools/api)

### OS288 — [Library of Congress Chronicling America](https://www.loc.gov/collections/chronicling-america/)

Web / Dataset · Free public collection · Digitized historic newspaper archive

**Use:** Search historical reporting, organization names, places, advertisements, and period-specific context. **Limit:** OCR errors and incomplete newspaper/date coverage can hide relevant material. The old standalone site has migrated to loc.gov.

Source review: Primary-source search excerpt reviewed.

### OS289 — [Digital Public Library of America](https://dp.la/)

Web / API / Dataset · Free metadata access; API key; item rights vary · Federated cultural-heritage catalogue

**Use:** Discover historic photographs, maps, documents, and records across participating archives and follow the source item. **Limit:** It often links to a source repository rather than hosting the object; metadata quality and reuse rights vary by institution.

Source review: Primary-source search excerpt reviewed.
Supporting sources: [pro.dp.la](https://pro.dp.la/developers)

### OS290 — [Europeana](https://www.europeana.eu/en)

Web · Free search; item reuse rights vary · European cultural-heritage catalogue

**Use:** Find historical images, maps, books, film, and sound across participating cultural institutions. **Limit:** Searchable metadata does not guarantee a full-resolution public copy or permission to republish the underlying item.

Source review: Primary page reviewed.

### OS291 — [Data.gov](https://data.gov/)

Web / API / Dataset · Free catalogue; dataset-specific conditions · U.S. government open-data discovery catalogue

**Use:** Locate agency datasets, geographic layers, code repositories, and public statistics useful for an investigation. **Limit:** A catalogue entry can outlive a working dataset endpoint; read the publisher, update date, schema, and license.

Source review: Primary page reviewed.

### OS292 — [data.gov.uk / National Data Library](https://www.data.gov.uk/)

Web / Dataset · Free catalogue; dataset-specific access terms · UK public-data discovery service

**Use:** Find datasets about companies, land, infrastructure, government, environment, and transport. **Limit:** The catalogue is evolving; coverage, update cadence, and access differ by publisher and devolved jurisdiction.

Source review: Primary page reviewed.

### OS293 — [World Bank Open Data / Data360](https://data.worldbank.org/)

Web / Dataset · Free open datasets; some microdata access differs · International development and economic datasets

**Use:** Add country, infrastructure, economic, and demographic context when evaluating broad claims. **Limit:** Indicators have reporting delays, revisions, and methodology differences; aggregate data cannot establish an individual or company's circumstances.

Source review: Primary page reviewed.

### OS294 — [UN Comtrade](https://comtrade.un.org/en/)

Web / API / Dataset · Free access tier; premium bulk and higher limits · Official reported international trade statistics

**Use:** Compare commodity flows, trade partners, reported quantities, and changes over time. **Limit:** National trade aggregates do not identify a specific shipment or supplier. Reporter/partner discrepancies and classification changes need explanation.

Source review: Primary page reviewed.

### OS295 — [FEC Data / OpenFEC](https://www.fec.gov/data/)

Web / API / Dataset · Free; API key/limits · Official U.S. federal campaign-finance records

**Use:** Research committees, disclosed receipts and spending, filings, and organizational political-finance relationships. **Limit:** Amended filings and similarly named entities can confuse matching. A disclosed contribution is not proof of improper influence or wrongdoing.

Source review: Primary page reviewed.

# 27. Evidence capture, archives and change monitoring

Preserve what you observed and record how. Capturing evidence does not make its claims true.

### OS296 — [SingleFile](https://github.com/gildas-lormeau/SingleFile)

Browser extension / CLI · Open source · Direct page capture; local output

**Use:** Save a rendered webpage and its included resources into a portable HTML file. **Limit:** Dynamic, authenticated and remote resources may not reproduce perfectly; record capture time and source URL.

Source review: Official page/docs reviewed.

### OS297 — [ArchiveWeb.page](https://archiveweb.page/)

Browser extension / GUI · Open source · Captures pages while browsing

**Use:** Record interactive browsing sessions into web-archive files that can be replayed later. **Limit:** The capture reflects what your browser actually loaded, including potentially sensitive session content.

Source review: Official page/docs reviewed.

### OS298 — [Browsertrix](https://webrecorder.net/browsertrix/)

Web / CLI · Open source self-hosted; hosted plans · Automated direct browser crawling

**Use:** Capture websites repeatedly with a real browser and manage replayable collections. **Limit:** Crawling contacts the site; authenticated profiles and capture scope need careful configuration.

Source review: Official page/docs reviewed.

### OS299 — [ReplayWeb.page](https://replayweb.page/)

Web / GUI · Open source · Local/archive replay; storage-dependent

**Use:** Review WARC/WACZ web archives and check whether a capture preserves the material you need. **Limit:** Replay cannot recover resources that were never captured; it is a reader, not an independent corroborating source.

Source review: Official page/docs reviewed.

### OS300 — [Hunchly](https://hunch.ly/)

GUI / Browser extension · Paid; trial availability varies · Browser capture; local/cloud options

**Use:** Record research pages, URLs, timestamps and integrity hashes while organizing an investigative trail. **Limit:** Capture software supports documentation but does not by itself prove a page is truthful or guarantee admissibility.

Source review: Official page/docs reviewed.

### OS301 — [Perma.cc](https://perma.cc/)

Web · Account; institution/plan-dependent · External capture and hosted archive

**Use:** Preserve cited webpages behind durable reference links. **Limit:** Check visibility, account limits and capture completeness before preserving nonpublic or sensitive material.

Source review: Official page/docs reviewed.

### OS302 — [Bellingcat Auto Archiver](https://github.com/bellingcat/auto-archiver)

CLI · Open source; storage/provider costs vary · Direct retrieval; configured storage uploads

**Use:** Archive batches of URLs or media from a spreadsheet or command line with logged output. **Limit:** Platform access and extractor support change. Choose storage destinations and credentials deliberately.

Source review: Official page/docs reviewed.

### OS303 — [changedetection.io](https://github.com/dgtlmoon/changedetection.io)

Web / API · Open source self-hosted; hosted plans · Repeated direct website requests

**Use:** Monitor selected pages for changes to text, listings, announcements or other public content. **Limit:** A change alert is not an explanation. Dynamic page elements, polling gaps and site rate limits affect results.

Source review: Official page/docs reviewed.

### OS304 — [ArchiveBox](https://archivebox.io/)

Web / CLI / GUI · Open source; hosting costs vary · Direct capture; local/self-hosted storage

**Use:** Preserve collections in multiple durable formats such as HTML, screenshots, text and web archives. **Limit:** Different capture methods preserve different evidence; review output completeness and storage access.

Source review: Official page/docs reviewed.

# 28. Local data, documents and browser inspection

Use local analysis to make collected information usable. Keep original files alongside derived results.

### OS305 — [CyberChef](https://gchq.github.io/CyberChef/)

Web / GUI · Open source · Browser-local operations; recipe-dependent

**Use:** Decode, transform, parse and compare data with reproducible recipes; useful for logs, encodings and indicators. **Limit:** Encoding is not encryption. Audit operations and avoid sharing recipe URLs that embed sensitive input.

Source review: Official page/docs reviewed.

### OS306 — [Tesseract OCR](https://tesseract-ocr.github.io/)

CLI / Library · Open source · Local processing

**Use:** Extract searchable text from screenshots and scanned documents. **Limit:** OCR can misread names, dates and identifiers; verify critical characters against the original image.

Source review: Official page/docs reviewed.

### OS307 — [OCRmyPDF](https://ocrmypdf.readthedocs.io/en/latest/)

CLI / Library · Open source · Local processing

**Use:** Add a searchable text layer to scanned PDFs for subsequent search and analysis. **Limit:** Keep the original separately: OCR and optimization produce a derived file and do not improve source authenticity.

Source review: Official page/docs reviewed.

### OS308 — [Apache Tika](https://tika.apache.org/)

CLI / API / Library · Open source · Local or self-hosted parsing

**Use:** Extract text and metadata across many document and file formats. **Limit:** Parser results depend on file structure. Process untrusted documents in an updated, isolated environment.

Source review: Official page/docs reviewed.

### OS309 — [Tabula](https://tabula.technology/)

GUI · Open source · Local PDF processing

**Use:** Extract tables from text-based PDFs into data suitable for spreadsheets. **Limit:** Scanned pages need OCR first; merged cells and unusual layouts need checking. The desktop release line is old.

Source review: Official page/docs reviewed.

### OS310 — [Poppler utilities](https://poppler.freedesktop.org/)

CLI · Open source · Local processing

**Use:** Use tools such as pdfinfo, pdftotext and pdftoppm to inspect PDFs, extract text and render pages. **Limit:** These are supporting utilities rather than intelligence sources; text reading order and font encodings can be misleading.

Source review: Official page/docs reviewed.

### OS311 — [jq](https://jqlang.org/)

CLI · Open source · Local JSON processing

**Use:** Filter and restructure JSON returned by OSINT APIs without losing the original response. **Limit:** A convenient filter can silently omit records; keep raw data and document the query used.

Source review: Official page/docs reviewed.

### OS312 — [Miller](https://miller.readthedocs.io/en/latest/)

CLI · Open source · Local tabular processing

**Use:** Join, filter and transform CSV, TSV and JSON records using named fields. **Limit:** Check delimiters, quoting and type handling before treating converted identifiers as exact matches.

Source review: Official page/docs reviewed.

### OS313 — [csvkit](https://csvkit.readthedocs.io/en/latest/)

CLI · Open source · Local tabular processing

**Use:** Inspect, convert, search and query CSV datasets with focused command-line utilities. **Limit:** Automatic type inference can alter strings such as leading-zero identifiers; preserve raw exports.

Source review: Official page/docs reviewed.

### OS314 — [DuckDB](https://duckdb.org/)

CLI / Library · Open source · Local analytical queries

**Use:** Run SQL analysis over large local CSV, JSON or Parquet datasets without a heavy database service. **Limit:** Joins and inferred types can create false matches. Record your query and validate a sample against source rows.

Source review: Official page/docs reviewed.

### OS315 — [curl](https://curl.se/)

CLI / Library · Open source · Direct requests to chosen destinations

**Use:** Retrieve public HTTP resources, inspect response headers and save reproducible raw responses. **Limit:** It contacts the server; redirects can contact further hosts. Command output can expose cookies or credentials.

Source review: Official page/docs reviewed.
Supporting sources: [curl.se](https://curl.se/docs/manpage.html)

### OS316 — [ripgrep](https://github.com/BurntSushi/ripgrep)

CLI · Open source · Local file search

**Use:** Search collected documents, logs and source-code exports quickly with literal strings or regular expressions. **Limit:** Defaults skip certain ignored, hidden or binary files; choose options deliberately before claiming a complete search.

Source review: Official page/docs reviewed.

### OS317 — [Browser Developer Tools](https://developer.chrome.com/docs/devtools)

GUI · Free; built into browser · Direct browsing and local inspection

**Use:** Inspect page source, requests, redirects, scripts and response headers to understand what a public site exposes. **Limit:** Page visits execute scripts and contact services. HAR exports can contain tokens, cookies and private response bodies.

Source review: Official page/docs reviewed.

### OS318 — [Google Admin Toolbox Messageheader](https://toolbox.googleapps.com/apps/messageheader/)

Web · Free · Third-party webpage; inspect data handling

**Use:** Read message routing and delivery delays from an email header supplied to the analyzer. **Limit:** Headers can contain personal/internal details and spoofed fields; assess trust boundaries rather than trusting every line.

Source review: Official page/docs reviewed.

### OS319 — [Microsoft Message Header Analyzer](https://mha.azurewebsites.net/)

Web · Free · Browser analysis; deployment-dependent

**Use:** Visualize received headers and mail transit information for messages you are authorized to examine. **Limit:** The sender display name and untrusted header lines are not reliable identity proof; preserve the original message.

Source review: Official page/docs reviewed.

### OS320 — [Wireshark / TShark](https://www.wireshark.org/)

GUI / CLI · Open source · Local analysis or authorized packet capture

**Use:** Analyze an authorized packet capture to understand DNS, protocols and observed network behavior. **Limit:** This is an adjacent network-analysis utility, not inherently OSINT. Capture access and encrypted traffic limit visibility.

Source review: Official page/docs reviewed.
Supporting sources: [www.wireshark.org](https://www.wireshark.org/docs/)

### OS321 — [sha256sum / GNU Coreutils](https://www.gnu.org/software/coreutils/)

CLI · Open source · Local file hashing

**Use:** Record and later verify a file checksum so evidence handling and accidental changes are detectable. **Limit:** A matching hash supports file integrity, not the truth, origin or acquisition time of its contents.

Source review: Official page/docs reviewed.
Supporting sources: [manpages.debian.org](https://manpages.debian.org/bookworm/coreutils/sha256sum.1.en.html)

### OS322 — [FOCA](https://github.com/ElevenPaths/FOCA)

GUI · Open source; Windows and supporting components · Local document analysis; optional web discovery/download

**Use:** Extract document metadata and relate information found in collected Office, PDF and other supported files. **Limit:** The documented Windows/.NET/SQL Server stack is dated. Check compatibility and search adapters; metadata may be stale or deliberately edited.

Source review: Official page/docs reviewed.

# 29. Historical references and reliability warnings

Recognize tools you will encounter in old tutorials. These entries are references, not a claim of currently reliable operation.

### OS323 — [Metagoofil (opsdisk fork)](https://github.com/opsdisk/metagoofil)

CLI · Open source; archived · Search-engine queries and optional document downloads

**Use:** Recognize older workflows for discovering public documents by domain and file type, then analyzing them with separate metadata tools. **Limit:** This fork was archived on 28 November 2026 after search-library and Google result changes. It deliberately delegates metadata analysis to tools such as ExifTool.

Source review: Official repository reviewed; archived and no longer maintained.

### OS324 — [WhatsMyName dataset](https://github.com/WebBreacher/WhatsMyName)

Dataset · Free/source available; archived · Local dataset; downstream tools issue profile requests

**Use:** A widely used username-detection dataset that remains relevant when reading older OSINT guides or inspecting downstream tools. **Limit:** Official repository closed and archived on November 9, 2026; detections are no longer maintained. Downstream sites may still operate independently.

Source review: official-page checked; archived November 9, 2026.

### OS325 — [Twint](https://github.com/twintproject/twint)

CLI / Library · Free/open source; historical reference · Direct platform scraping

**Use:** Historical Twitter research tool frequently named in old OSINT lists. **Limit:** Official repository was archived March 30, 2023. Do not treat historical API-free/no-limit claims as current functionality.

Source review: official-page checked; archived March 30, 2023.

### OS326 — [snscrape](https://github.com/JustAnotherArchivist/snscrape)

CLI / Library · Free/open source; validate module reliability · Direct platform scraping

**Use:** Multi-platform scraper useful to recognize when reproducing older research workflows. **Limit:** The maintainer’s still-open issue #996 documents Twitter scraping failures after access changes; this is not proof every other module is broken.

Source review: official-page checked; module reliability warning.
Supporting sources: [github.com](https://github.com/JustAnotherArchivist/snscrape/issues/996)

# Five practical investigation workflows

These are example paths through the catalogue, not a promise that each source will contain a useful result. Each workflow ends with an explainable artifact and a stop point.

## 1. An authorized company domain

1. Write the question: “Which public assets plausibly belong to this organization, and how confident am I?” Start with the supplied scope and known legal/business names.
2. Use registration data, certificate records and passive DNS to collect candidate names. Record where each came from and when the source observed it.
3. Use routing data and existing exposure indexes for hosting context. Treat a shared IP, CDN or certificate provider as infrastructure context rather than ownership proof.
4. Compare site history, public code, job postings and procurement records. Label technology claims as inferred until there is stronger evidence.
5. Where direct validation is in scope, confirm selected names/services with the smallest relevant check. Produce an asset table with observation time, ownership rationale, confidence and remaining uncertainty.

**Explain-back checkpoint:** Why does a certificate entry fail to prove that a service is reachable today? What additional evidence would change your confidence?

## 2. An organization asks about an exposed email address

1. Establish the business question: public contact discovery, historical breach exposure, impersonation, or an authorized account-exposure audit are different tasks.
2. Search published business pages and source-backed email directories; retain the page that actually published the address.
3. Use permitted breach-exposure sources for historical context. A past breach hit does not demonstrate a current valid password or compromise.
4. Compare public linked profiles where relevant. Use active account-checking tools only when that operation is authorized; record uncertain and rate-limited results separately.
5. Deliver an exposure summary, confidence level, affected workflows and practical remediation such as removing unnecessary public details or reviewing account security. Avoid copying unrelated sensitive breach records into the report.

**Explain-back checkpoint:** How do “this address was publicly listed,” “this address appeared in a breach,” and “this account is currently compromised” differ?

## 3. A suspicious public website or advertisement

1. Preserve the observed page or ad, its identifier, URL and time before making attribution claims.
2. Research registration, certificate history and prior archived content. Compare the claimed business identity with official records and the business’s independently known website.
3. Check public advertising libraries, linked storefronts and public payment profiles for corroborating or contradictory evidence. Treat copied logos and names as untrusted claims.
4. Review existing reputation observations with attention to date and coverage. Before a new scan or upload, decide whether its visibility and side effects fit the work.
5. Write a timeline and a small evidence matrix: observation, supporting source, alternative explanation, confidence and next action. Preserve uncertainty rather than labeling every weak association a scam.

**Explain-back checkpoint:** Which evidence shows a connection, and which evidence actually supports control or impersonation?

## 4. Verify an image or video claim

1. Preserve the original available file and calculate its hash. Record where and how it was obtained.
2. Read metadata locally; note absent fields, editing-software tags and clock/timezone uncertainty.
3. Use more than one reverse-image index and, for video, relevant keyframes. The earliest indexed copy is not necessarily the original publication.
4. Compare independent visible clues with maps, historical imagery and environmental records. Record the assumptions behind location or time estimates.
5. Present confirmed observations separately from unresolved claims. A missing metadata field or content credential is not proof of fabrication.

**Explain-back checkpoint:** What would support “this photograph was taken here” rather than merely “this place looks similar”?

## 5. A public-code and supply-chain review

1. Identify the authorized organization’s public repositories, package publishers and image registries using more than a display-name match.
2. Review release history, dependencies, signing records and security advisories for the relevant versions.
3. Scan an authorized local repository copy for accidental secrets if useful. Treat a detected string as a candidate; do not automatically invoke credential-verification features.
4. Trace evidence back to repository path, commit and timestamp. Distinguish a copied example, revoked credential and potentially live secret.
5. Produce a finding with evidence, exposure window, affected system hypothesis and remediation/retest plan. Keep sensitive values out of public reports.

**Explain-back checkpoint:** Why are a secret-shaped string, a provider-verified credential and a working attack path three different findings? [TruffleHog’s documentation](https://github.com/trufflesecurity/trufflehog) explains that verification can contact provider APIs; this is more than local pattern matching.

# Small CLI exercises with a clear purpose

These examples operate on local files or the reserved example.com domain. They are reference snippets, not commands that were executed while preparing this handbook. Install from the linked official projects, read their current help, and adapt filenames to your own evidence.

## Preserve file integrity

```bash
sha256sum evidence.pdf > evidence.pdf.sha256
sha256sum -c evidence.pdf.sha256
```

The first command records a SHA-256 digest; the second compares the current file with that record. Matching hashes support unchanged bytes, not the truth or original publication time of the document. [sha256sum manual](https://manpages.debian.org/bookworm/coreutils/sha256sum.1.en.html)

## Read metadata without editing it

```bash
exiftool -a -u -g1 evidence.jpg
```

`-a` includes duplicate tags, `-u` includes unknown tags where supported, and `-g1` groups the output by metadata location. With no assignment options this is a read operation; timestamps and GPS fields still need context. [ExifTool documentation and source](https://github.com/exiftool/exiftool)

## Search your collected text

```bash
rg -n -i 'example\.com' ./collected-text/
```

`-n` prints line numbers and `-i` ignores case. The escaped dot means a literal dot in the regular expression. Review ripgrep’s default file exclusions before interpreting no matches as a complete search. [ripgrep](https://github.com/BurntSushi/ripgrep)

## Extract a field from a JSON array

```bash
jq -r '.[] | .name' findings.json
```

This assumes the file contains an array of objects with a `name` field. `-r` emits strings without JSON quotation marks. Inspect the actual schema first and keep the original API response. [jq manual](https://jqlang.org/manual/)

## Observe an HTTP response header

```bash
curl --head --max-time 15 https://example.com/
```

`--head` sends a HEAD request; `--max-time 15` caps the operation at fifteen seconds. This contacts the server. A HEAD response can differ from GET, and a server header is a claim rather than a verified software inventory. [curl manual](https://curl.se/docs/manpage.html)

# Evidence and reporting template

Copy this structure into your notebook. Keep raw captures and derived analysis distinct; redact a report copy when needed while retaining the original securely.

| Field | What to record |
| --- | --- |
| Question and scope | The specific question, authorized assets and permitted interaction level. |
| Observation | Exactly what you saw; quote only the small portion needed. |
| Source and locator | Original URL, record ID, repository commit or other durable locator. |
| Time | UTC capture time plus source publication/observation time; include timezone and uncertainty. |
| Method | Search terms, filters, tool/version, module and relevant settings. |
| Preservation | Original filename, hash, capture format and any missing resources. |
| Interpretation | What the observation may mean, without presenting inference as fact. |
| Corroboration | Independent supporting sources and whether they share an upstream dataset. |
| Alternatives and confidence | Other plausible explanations and why you assign low, medium or high confidence. |
| Impact and next action | What matters to the client, the smallest next check, mitigation and retest criteria. |

Example: “A CT index records a certificate containing portal.example.com, observed on [source date]. This supports that the name appeared in that certificate. It does not yet establish present reachability, client ownership or a vulnerability. Next: confirm ownership from the authorized inventory and, if permitted, validate current resolution.”

## Common inference traps

- No result is a coverage statement, not proof of absence.
- A shared username, IP, avatar, analytics ID or address is a lead, not automatic identity or common control.
- A timestamp can mean publication, capture, ingestion, modification or export; name which one it is.
- A breach record, negative reputation score or public allegation is not proof of a current compromise or guilt.
- A software banner or vulnerable version claim needs vendor, configuration, patch and reachability context.
- A hash or valid provenance signature supports a particular integrity/authenticity property, not the truth of every claim in the content.

# Maintenance notes and using this without overload

Before a serious engagement, revisit the official source for the small set of tools you intend to use. Review release activity, archived status, current access requirements, privacy behavior and the particular module or endpoint. A reachable marketing page does not prove a working API.

| Change observed during research | Practical consequence |
| --- | --- |
| WhatsMyName dataset archived 9 November 2026 | Keep it as a historical/reference dataset; downstream tools or independently operated sites may continue, but detections need validation. |
| Twint repository archived; snscrape Twitter reliability issue remains documented | Do not assume old social-scraping tutorials work. Check the specific platform/module rather than declaring every feature dead. |
| Gitleaks maintainer describes feature-complete status and points to Betterleaks | Gitleaks is not automatically unusable; understand maintenance scope and evaluate the current project direction. |
| searchcode now offers repository-focused code intelligence | Do not treat the current product as the old global code index. |
| abuse.ch APIs document authentication and use terms | Old examples that assume anonymous unlimited API access may fail or not fit your usage. |
| Former OFSI Consolidated List closed 28 January 2026 | Use the current UK Sanctions List; the old list is a historical reference. |

Primary references: [WhatsMyName](https://github.com/WebBreacher/WhatsMyName), [Twint](https://github.com/twintproject/twint), [snscrape issue](https://github.com/JustAnotherArchivist/snscrape/issues/996), [Gitleaks](https://github.com/gitleaks/gitleaks), [searchcode](https://searchcode.com/), [URLhaus API](https://urlhaus.abuse.ch/api/), and [UK Sanctions List](https://www.gov.uk/government/publications/the-uk-sanctions-list).

## A manageable practice loop

1. **Choose:** one question relevant to the lab or authorized scenario.
2. **Predict:** name the evidence you expect and the result that would weaken your hypothesis.
3. **Collect:** use one or two tools and preserve the original result.
4. **Explain:** describe what the tool contacted, what it returned and what that output does not prove.
5. **Report:** write a short finding or a justified “not established,” then choose the next check.

**Ten-minute fallback:** pick one catalogue entry, read its purpose and limitation, then write three sentences: “I would use it when… It observes… I would still need to verify…” That is a complete practice session. You can build fluency one explainable result at a time.

The companion CSV is the best format for sorting by category, interface or access. The Markdown is the easiest to copy into your own notes. The DOCX is editable; the PDF is the fixed, searchable reference edition.
