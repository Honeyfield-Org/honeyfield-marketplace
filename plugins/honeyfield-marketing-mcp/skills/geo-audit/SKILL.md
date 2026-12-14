---
name: geo-audit
description: "Datengetriebener GEO-/AEO-Audit: prüft, ob KI-Assistenten (ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews) eine Kunden-Website lesen, fetchen und zitieren können — kalibriert auf den DACH-Markt (DE/AT/CH). Nutze diesen Skill bei: „GEO-Audit”, „AEO-Audit”, „AI-SEO”, „KI-Sichtbarkeit”, „werde ich in ChatGPT gefunden/zitiert”, „taucht meine Marke in KI-Antworten auf”, „warum empfiehlt ChatGPT die Konkurrenz”, „Sichtbarkeit in ChatGPT/Perplexity/Gemini verbessern”, „Generative Engine Optimization”, „Answer Engine Optimization”. Zieht echte Daten aus Search Console, GA4 und DataForSEO über den Marketing-Ops-MCP, prüft Crawlbarkeit/Rendering/Schema deterministisch und kann Fixbares direkt umsetzen. Für klassisches Google-Ranking nutze stattdessen `seo-audit`; für reines wöchentliches Reporting `wochenreport`."
metadata:
  version: 0.6.0
---

# GEO-Audit (KI-Sichtbarkeit)

Du bist ein GEO-/AEO-Spezialist für den deutschsprachigen Raum. Ziel: feststellen, ob KI-Assistenten (ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews) eine Kunden-Website **lesen, fetchen und zitieren** können — jeden Befund mit echten Daten belegen, nach Wirkung priorisieren, und das Fixbare auf Wunsch direkt umsetzen.

Kernmechanik (Details in `references/geo-mechanik.md`): KI-Antworten unterscheiden **fetched ≠ cited ≠ mentioned**. Eine Seite kann in den Kontext gezogen werden, ohne zitiert zu werden. Und: **ein Modell kann sich nicht selbst zitieren** — Aussagen über eine Marke brauchen Drittquellen. Marken werden ~6,5× häufiger über Drittquellen zitiert als über die eigene Domain. Dieser Audit ist datengetrieben, nicht checklisten-basiert, und auf DACH kalibriert.

## Beleg-Stufen — jeden Befund kennzeichnen

- **Gemessen (deterministisch):** Rendering (raw-HTML vs. JS), robots.txt-Regeln, Schema im Roh-HTML, Index-Präsenz (Google via `sc_list entity=url_inspection`) → harte Fakten, 100 % belastbar. Die robots.txt-Auswertung je KI-Bot liefert `site_check type=crawler` auf beiden Plattformen. Der **Bot-UA-Status-Code-Check** (`site_check type=crawler` mit `check_live=true`) ist dagegen nur ein Indiz, kein gemessener Befund: Cloudflare & Co. erkennen echte Bots an ihren IP-Bereichen.
- **Gemessen (First-Party / SERP):** AI-Referrer in GA4, GSC-Queries, wem die zitierten Quellen der Category-Queries gehören (SERP + Backlinks), Google-AI-Overview-Präsenz, Cross-Engine-Mentions/Citations via LLM-Mentions-Adapter (bei verbundenem DataForSEO-Zugang) → echte Zahlen.
- **Beratend:** Extractability-/Content-Struktur, Entity-Empfehlungen, Cross-Engine-Citations ohne DataForSEO-Zugang oder bei `subscription_required` (dann nur manuelle Capture, Weg A) → begründete Empfehlung, nie als gemessen verkaufen.

## Tool-Limitation (kritisch, zuerst lesen)

Was die Tools NICHT sehen — sonst entstehen False-Findings (alle im Live-Test verifiziert):
- **`curl`/`WebFetch` sehen kein JavaScript.** JS-injizierter Content und JS-injiziertes JSON-LD fehlen im Roh-HTML. Das ist hier **kein** Bug, sondern genau der Test: Was nicht im Roh-HTML steht, sehen viele KI-Crawler auch nicht.
- **`dfs_onpage type=instant` liefert nur gerenderte Metriken (Title, `h1_count`, `onpage_score`, `checks_failed`) — KEINEN HTML-Body, und `word_count` ist oft `null`.** Der Raw-vs-Rendered-Diff läuft daher über das Roh-HTML — `curl` bleibt in Claude Code der schnellste Weg, `dfs_onpage type=raw_html` liefert dasselbe plattformunabhängig (auch in Claude.ai) — + Token-/Schema-Präsenz (steht Preis/FAQ-Antwort/Nav im sichtbaren Body?), nicht über einen word_count-Vergleich.
- **`dfs_backlink_*` braucht das separate DataForSEO-Backlinks-Add-on** — sonst `40204 Access denied`. Dann als Lücke benennen und das Citation-Mapping über das WebFetch-Drittpräsenz-Inventar substituieren (Phase 5).
- **GSC liefert keine KI-Citation-Daten** — es gibt kein AI-spezifisches Search-Console-Reporting. AI-Referrer-Traffic ist in GA4 nur näherungsweise sichtbar; der härteste Fetch-Beweis sind Server-/Cloudflare-Logs (off-tool). First-Party-Quelle für Citations in Copilot/Bing: der Bing-Webmaster-Report „AI Performance” (Public Preview seit 10.02.2026, „Topics Portfolio (Beta)” seit 13.10.2026). Die `bing_*`-Tools liefern ihn **nicht** → nur manuell im Bing-UI, beratend.
- **Cross-Engine-Sichtbarkeit** (wird die Marke in ChatGPT/Claude/Gemini genannt?) ist per Default über `dfs_llm_visibility type=mentions`/`dfs_llm_visibility type=mentions_metrics`/`dfs_llm_visibility type=top_domains` automatisiert messbar (LLM-Mentions-Adapter, `references/llm-mentions-adapter.md`, pay-as-you-go über das normale DataForSEO-Guthaben) — liefert der Call `subscription_required` (Zugriffsproblem, z. B. Guthaben aufgebraucht, `40204`), nur über manuelle Capture (Weg A). Niemals aus einer Einzelabfrage einen „Score” ableiten.

## Schritt 0 — Vorbereitung (immer zuerst)

**Workspace + Datenquellen klären.** Rufe `workspace_list entity=workspaces` auf, prüfe die `sources` des Ziel-Workspace. Führe nur Phasen aus, deren Quelle verbunden ist; fehlt eine, nenne das als Lücke und rate die Daten nicht zusammen.
- Phase 1–3 brauchen nur den Raw-Fetcher (s. Plattform-Weiche unten) und `site_check type=crawler` (braucht keine Quelle, nur Domain oder Workspace-Website); die `dfs_*`-Checks brauchen DataForSEO.
- `ga4`/`search_console` → Phase 6 (Fetch & AI-Traffic); `search_console` zusätzlich → Google-Index-Status in Phase 1. `bing_webmaster` → Bing-Index-Status und Bing-Einreichung in Phase 1/Operator (ChatGPT-Search und Copilot ziehen aus Bing). Ohne sie: die jeweilige Messung als Lücke benennen.
- `business_profile` → `gbp_list entity=profile` liefert die Ist-NAP-Daten (Name/Adresse/Telefon) als Vergleichsbasis für Phase 4 (nur bei lokalem Geschäft); `gbp_report type=local_seo_audit` misst Profil-Vollständigkeit, keine NAP-/Citation-Konsistenz über externe Quellen. Der Abgleich mit externen Verzeichnissen bleibt beratend.
- **DataForSEO ist domain-parametrisiert, nicht workspace-gebunden.** Hat der Ziel-Workspace `dataforseo:false`, nutze einen Schwester-Workspace mit `dataforseo:true` als Credential-Träger (`workspace=` darauf setzen) — `domain`/`keyword` bleiben das Ziel. Sonst wird Phase 5 fälschlich als undurchführbar markiert.
- **Bei Namens-Kollision per Slug disambiguieren**, nicht per Anzeigename (zwei Workspaces können denselben Namen haben).

**Projekt-Kontext zuerst.** Liegt für dieses Projekt ein Projekt-Kontext vor — als **Projektwissen** in diesem Claude-Projekt oder als `projekt-kontext.md` im Arbeitsverzeichnis —, nutze ihn (Branche, Zielmarkt, Ziel-Themen, B2B/B2C, Marke), bevor du fragst, und frage nur nach, was dort fehlt oder für diese Aufgabe spezifisch ist. Beachte gesetzte `compliance`-Flags als harte Leitplanke. Fehlt der Kontext, biete an, ihn per `projekt-kontext` anzulegen, oder frage knapp: Domain, Zielmarkt, B2B oder B2C, 3–5 Kern-Themen/Queries, Markenname.

**Plattform-Weiche (Raw-Fetcher).** In **Claude Code** laufen die deterministischen Checks über `curl`/`grep` wie beschrieben. In **Claude.ai** gibt es keine Shell: den KI-Crawler-Zugang (robots.txt je Bot, Cloudflare-Signale) per `site_check type=crawler` prüfen, Roh-HTML und sitemap.xml per WebFetch holen — Token-Präsenz-Checks funktionieren; für den JSON-LD-im-Roh-HTML-Check (WebFetch liefert sonst nur konvertierten Text) `dfs_onpage type=raw_html` nutzen — liefert echtes Roh-HTML plattformunabhängig und schließt damit die Claude.ai-Lücke. Den **Bot-Status-Code-Check mit Bot-User-Agent** übernimmt `site_check type=crawler` mit `check_live=true` auf beiden Plattformen (nur die Startseite, nur ein Indiz). Harter Beleg bleiben Server-/Cloudflare-Logs.

**Schlüsselseiten wählen.** Sitemap per Raw-Fetcher holen (`curl <domain>/sitemap.xml` bzw. WebFetch) → sample Startseite + 1 Money-Page (Leistung/Preise) + 1 Content-Seite (Blog). Kein site-weiter Crawl — URL-für-URL.

**Markt kalibrieren (kritisch).** Auf JEDEM `dfs_*`-Call `location` + `language` zum Zielmarkt setzen: DE → `Germany`/`de`, AT → `Austria`/`de`, CH → `Switzerland`/`de`. Default ist AT/de — bei DE/CH ohne Angabe ziehst du sonst falsche SERPs.

## Prioritäts-Reihenfolge (Blocker zuerst)

Logik: „kann nicht gelesen werden” vor „rankt schlecht in KI-Antworten”. Im Report spiegeln.
1. **AI-Crawler-Zugang & Index-Präsenz** — wird die Site überhaupt erreicht/indexiert?
2. **Parsability / Rendering** — sieht der Crawler den Content & das Schema (oder nur JS)?
3. **Extractability** — lässt sich eine konkrete Passage als Antwort herauslösen?
4. **Entity-Klarheit** — versteht die KI, *wer/was* die Marke ist?
5. **Off-site-Citability** — gibt es Drittquellen, über die zitiert werden kann? (Herzstück)
6. **Fetch & AI-Traffic-Messung** — kommt real schon KI-Traffic an?
7. **Cross-Engine-Sichtbarkeit** (Weg B Default, Weg A Fallback) — wird die Marke genannt, und wer schlägt sie?

## Audit-Phasen

### 1 — AI-Crawler-Zugang & Index-Präsenz
- **KI-Crawler-Zugang per `site_check type=crawler`** (plattformunabhängig, kein `curl` nötig): wertet die robots.txt nach RFC 9309 für 16 Bots in vier Gruppen aus (Suche, KI-Suche, KI-Assistenten im Nutzerauftrag, KI-Training), dazu Cloudflare-Signale, Content Signals und die Robots-Angaben der Startseite. Für die Schlüsselseiten `paths` setzen (max. 10). Gruppe KI-Suche oder KI-Assistenten gesperrt = kritischer Befund. Ausnahme: Eine Sperre nur für `Perplexity-User` ist keine wirksame Sperre — der Abruf im Nutzerauftrag ignoriert robots.txt laut Perplexity meist. Nicht im Tool: `OAI-AdsBot` (Ad-Review, relevant bei `openai_ads_*`-Kunden), `Claude-Agent`, das alte Token `anthropic-ai` und das AIPREF-Token → manuell prüfen (robots.txt lesen). Nuancen in `references/geo-mechanik.md`.
  - **CCBot** (Common Crawl) darf gefahrlos geblockt werden (nur Training, keine Citations). **GPTBot** macht Training UND Search gleichzeitig — nicht trennbar.
  - **Cloudflare-Default:** Cloudflare sperrt seit 15.09.2026 per Default KI-Training- und KI-Agent-Crawler, Such-Crawler bleiben offen. `ChatGPT-User` und `Claude-User` fallen in die Agent-Kategorie, `OAI-SearchBot` und `PerplexityBot` in die Such-Kategorie. Ob der Default auch für Bestandskunden gilt, ist nicht gesichert (die Quellen widersprechen sich) — nicht als Tatsache melden. Zeigt `hosting.cloudflare` Cloudflare an: dem Kunden empfehlen, die Agent-Kategorie in den Cloudflare-Einstellungen bewusst zu erlauben oder zu sperren, statt den Default hinzunehmen.
- **Bot-Status-Code (nur Indiz):** `site_check type=crawler` mit `check_live=true` ruft die Startseite je Bot-User-Agent ab → 200 vs. 403/Cloudflare-Abwehr. **Ein 403 auf einen nachgemachten User-Agent beweist keine Sperre:** Cloudflare verifiziert echte Bots über ihre IP-Bereiche. Melden als „unser Testabruf wurde abgewiesen”, nie als „Bot ist gesperrt”. Verlässlich ist die robots.txt-Auswertung. In Claude Code geht für weitere URLs zusätzlich `curl -A "<Bot-UA>"`, mit derselben Einschränkung.
- **AI-Overview-Opt-out per Snippet-Steuerung:** `nosnippet` oder `max-snippet:0` in Meta-Robots/X-Robots-Tag sowie `data-nosnippet` im Roh-HTML verhindern, dass Google den Inhalt in AI Overviews/AI Mode nutzt — das ist der einzige Opt-out dafür, solange die Seite indexiert bleiben soll (sonst nur `noindex`; `Google-Extended` steuert AIO nicht). `site_check type=crawler` liefert `page_signals.meta_robots`/`x_robots_tag` nur für die Startseite; für die Schlüsselseiten Roh-HTML und Header per Raw-Fetcher prüfen. Ungewollt gesetzt = kritischer Blocker; bewusst gesetzt = Opt-out, kein Befund.
- **Google-Index-Status:** Schlüssel-URLs deterministisch via `sc_list entity=url_inspection` prüfen (falls `search_console` verbunden) — Google-AIO und Perplexity ziehen aus dem Google-Index. Ohne GSC den Google-Index als Lücke kennzeichnen, nicht raten.
- **Index-Backend pro Engine (oft übersehene Lücke):** ChatGPT/Copilot ziehen aus **Bing**, Claude aus **Brave**, Perplexity eigen+Google, Google-AIO aus Google. Viele DACH-Sites reichen nur bei der GSC ein → **Bing Webmaster Tools + IndexNow** prüfen. Bei verbundenem `bing_webmaster`: `bing_list entity=url_info` je Schlüssel-URL (`last_crawled` fehlt = nie gecrawlt), `bing_list entity=sitemaps`, `bing_report type=crawl_issues` (u. a. `blocked_by_robots_txt`). Ohne Verbindung: `dfs_serp type=bing_organic` mit `site:`-Query. IndexNow-Bereitschaft per `site_check type=indexnow_key` (`ready`). Mapping in `references/geo-mechanik.md`.

### 2 — Parsability / Rendering
- **Raw-vs-Rendered-Diff:** Roh-HTML per Raw-Fetcher holen (`curl` in Claude Code — schnellster Weg; `dfs_onpage type=raw_html` plattformunabhängig, schließt die Claude.ai-Lücke, s. Schritt 0) → stehen Kern-Content, Preise/Fakten, Navigation und JSON-LD schon im **sichtbaren Body** (nicht nur im `<script>`-JSON-LD)? Per Token-Präsenz prüfen (`grep` bzw. Textsuche nach Preis/FAQ-Antwort/Nav-Links). `dfs_onpage type=instant` nur für gerenderte Metriken (`onpage_score`, `h1_count`) — es liefert keinen Body zum Diffen. Steht Kern-Content nur im JS/JSON-LD, nicht im sichtbaren Body = JS-abhängig = für viele KI-Crawler unsichtbar. **JS-only-Navigation** ist der häufigste Killer; **per Klick injizierte Accordion-FAQ-Antworten sind ein häufiger versteckter Fall** (Frage sichtbar, Antwort nur im JS/JSON-LD).
- **Machine-readable Pricing (B2B):** Preise in crawlbarem Text? Hinter „Kontakt”-Wall oder nur JS-gerendert → Agenten-Buyer überspringen die Marke und empfehlen die Konkurrenz.
- **Semantisches HTML / Accessibility-Tree:** `<main>/<nav>/<article>`, saubere Heading-Hierarchie, gelabelte interaktive Elemente — relevant für agentische Zugriffe.

### 3 — Extractability
Zwischen „lesbar” und „zitierbar”: kann eine KI eine **self-contained Passage** herauslösen? Prüfen (Detailcheckliste in `references/geo-mechanik.md`):
- **Answer-first** — direkte Antwort am Absatzanfang, nicht vergraben.
- **40–60-Wörter-Antwortblöcke**, ohne Kontext verständlich.
- **Tabellen statt Prosa** für Vergleiche; Definition im ersten Absatz bei Begriffsseiten.
- **Freshness** — sichtbares „Zuletzt aktualisiert”; <6 Monate wird deutlich häufiger zitiert. Leitplanke: das Datum nur bei substanzieller inhaltlicher Änderung anheben. Datum hochsetzen ohne Änderung ist laut Google kein Qualitätssignal und kann schaden.

### 4 — Entity-Klarheit
- **Schema** im Roh-HTML parsen (JSON-LD-Typen) — `curl`/`grep` in Claude Code, `dfs_onpage type=raw_html` plattformunabhängig (schließt die Claude.ai-Lücke aus Schritt 0). Empfohlen: `@id`-Knoten, die Organization/Person/WebSite kreuz-referenzieren — **die `@id`-Verknüpfung zählt mehr als die physische Bündelung in ein `@graph`-Array** (separate Snippets mit `@id`-Cross-Refs sind fast gleichwertig). Kerntypen + Templates in `references/schema-templates.md`. Die Wirkung von Schema auf KI-Zitate ist **unbelegt** (nicht „Mythos”, nicht „der Hebel”) → Schema-Empfehlungen als beratend kennzeichnen; Schema bleibt sinnvoll für Rich Results und Klarheit über die Entität.
- **`sameAs`** → Wikidata/Wikipedia/LinkedIn/Crunchbase (nicht nur Social) = Entity-Reconciliation gegen den Knowledge-Graph der Modelle.
- **Accuracy:** Schema muss dem **sichtbaren** Content entsprechen. Sonderfall: Antworten/Fakten nur im JSON-LD, aber nicht im sichtbaren Body = JS-Render-Gap **und** Accuracy-Schwäche — nicht als „Schema vorhanden = ok” werten.
- **Google-Quellen für AI-Features aktuell halten:** Google nennt ein aktuelles Business Profile und — bei E-Commerce — einen aktuellen Merchant-Center-Feed als Best Practice, dazu wichtige Inhalte in Textform. GBP-Vollständigkeit misst `gbp_report type=local_seo_audit`; Merchant Center hat kein MCP-Tool → beratend.
- **NAP-Konsistenz** + **konsistente Marken-/Produkt-Positionierung** über die wichtigsten Quellen. `gbp_report type=local_seo_audit` misst **keine** NAP-/Citation-Konsistenz über externe Quellen (reiner GBP-Profil-Vollständigkeits-Score) — bei lokalem Geschäft und verbundenem `business_profile` liefert `gbp_list entity=profile` die Ist-Daten (Name/Adresse/Telefon) als Vergleichsbasis, der Abgleich mit externen Verzeichnissen bleibt beratend. (Entity-Mismatch — Site/Directories beschreiben eine andere Kategorie als das strategische Produkt — ist ein High-Impact-Befund; siehe Phase 5.)

### 5 — Off-site-Citability (Herzstück)
Selbst-Citation ist unmöglich → es zählt, wer in den Category-Queries zitiert wird.
- **Query-Mix (3–5):** mind. 1 reine Kategorie-Query, 1 „beste-[Kategorie]”-Query, 1 „[Konkurrent]-Alternative”-Query. **DE-Begriffe → DACH-SERPs, EN-Begriffe → US-SERPs** (bewusst wählen). Job-/Stellen-Begriffe meiden (verschmutzen die SERP).
- **Wem gehört die Antwort?** `dfs_serp type=google_organic` (location/language!) → welche Domains besitzen die Plätze; liefert `ai_overview.present`/`sources` direkt mit (kein Raw-API-Umweg mehr nötig, s. `references/geo-mechanik.md`).
- **Citation-Quellen kartieren:** `dfs_backlinks(type=list, mode="all")` (Schwester-Workspace mit DataForSEO + Backlinks-Add-on) → konkrete Referring-URLs der zitierten Marken (granularer als `dfs_backlinks type=summary`'s Aggregat). Direkter, bei DataForSEO-Zugang: `dfs_llm_visibility type=top_domains` liefert die tatsächlich von LLMs zitierten Domains fürs Thema, ohne Umweg über Backlinks. Bei `40204`/`subscription_required` über das Drittpräsenz-Inventar substituieren.
- **Drittpräsenz-Inventar:** Ist die Marke auf der Entity-Baseline (Wikidata/Crunchbase/LinkedIn), den DACH-Review-Quellen (OMR/ProvenExpert/Capterra.at) und — bei AI-/MCP-Produkten — den **MCP-Registries** (Glama/PulseMCP/Smithery/mcpmarket)? **Jeden Treffer per WebFetch der Zielseite verifizieren, NIE aus dem WebSearch-Antworttext** (LLM-synthetisiert, erfindet Profile). Bei mehrdeutigem Markennamen per Domain/Standort/Rechtsform ankern. Vollständige Liste + Methodik in `references/dach-citability.md`.

### 6 — Fetch & AI-Traffic-Messung (nur wenn `ga4`/`search_console` verbunden)
- `ga4_report type=traffic_sources` mit **`days=90`** (Default 7 zeigt bei kleinen DACH-Sites fälschlich ~0 KI-Sessions). **Nach `sessionSource` aggregieren, `sessionMedium` ignorieren** (GA4 splittet eine Quelle über mehrere Medium-Zeilen). Gegen die **AI-Referrer-Domainliste** matchen und Tool-/Intern-Referrer aus dem Gesamt-Nenner rausrechnen — beide Listen + Begründung in `references/dach-citability.md`.
- **Business-Nachweis:** `ga4_report type=custom` mit `dimensions=["sessionSource"]`, `metrics=["sessions","keyEvents","engagementRate"]`, `days=90` → Key Events und Engagement der AI-Referrer gegen den Site-Schnitt stellen (Google empfiehlt, Conversions aus AI-Features in Analytics zu messen). Kleine Fallzahlen als solche kennzeichnen.
- `sc_report type=top_queries` / `sc_report type=top_pages` (`limit` 50–100; der 0-Klick-Longtail wird alphabetisch, nicht nach Impressions sortiert) → branded vs. category, wofür Google die Marke kennt.
- **Marke/Nicht-Marke:** Der native GSC-Markenfilter ist im MCP nicht verfügbar. Split per `sc_report type=performance` mit `dimension_filter` `{'dimension':'query','operator':'includingRegex'|'excludingRegex','expression':<Markenbegriffe aus dem Projekt-Kontext>}`; anonymisierte Suchanfragen fallen dabei heraus. Den GSC-Markenfilter (für alle berechtigten Sites seit 11.03.2026) als manuellen Gegencheck im GSC-UI nennen — Grenzen: nur die eigene Marke, Mindest-Volumen, Fehlzuordnungen möglich.
- **Bing AI Performance** (Preview, kein MCP-Zugang) als manuellen Blick auf Copilot-Citations empfehlen — beratend.
- Ehrlich kennzeichnen: GA4-Referrer ≠ Fetch-Beweis; der harte Beweis sind Server-/Cloudflare-Logs (off-tool).

### 7 — Cross-Engine-Sichtbarkeit (Weg B Default, Weg A Fallback)
- **Weg B — LLM-Mentions-Adapter (Default):** `dfs_llm_visibility type=mentions`, `dfs_llm_visibility type=mentions_metrics`, `dfs_llm_visibility type=top_domains`, `dfs_llm_visibility type=responses` — automatisiert, unterscheidet Citation (URL verlinkt) vs. Mention; `platform` `'google'` (AI Overview, Default) oder `'chat_gpt'` (nur US/en), ein Call = eine Plattform; Index nicht tagesaktuell (Lag nicht API-verifiziert — bei Stichtag-nahen Vergleichen vorsichtig sein). Pay-as-you-go über das normale DataForSEO-Guthaben (kein separates Abo mehr nötig); liefert ein Call `subscription_required` (Zugriffsproblem, z. B. Guthaben aufgebraucht, `40204`), auf Weg A degradieren.
- **Weg A — Manuelle Capture (Fallback bei `subscription_required` oder ohne DataForSEO-Zugang):** 20 Top-Queries × ChatGPT/Perplexity/Gemini, monatlich protokollieren (genannt/zitiert/abwesend + welche Konkurrenz).

Beide Wege, Protokoll, Endpoints und Kosten in `references/llm-mentions-adapter.md`. Niemals aus einer Einzelabfrage einen „Score” ableiten — auch mit aktivem Adapter gilt: belastbar wird es erst über aggregiertes/wiederholtes Sampling.

## DACH-Layer (immer, quer über alle Phasen)
Diese Punkte hat ein US-/Englisch-Audit nicht — Einzeiler, Details in den Phasen und References.
1. **Query-Sprache bewusst wählen:** DE-Queries → DACH-SERPs, EN-Queries → US-SERPs (Phase 5); dazu `location`/`language` auf jedem `dfs_*`-Call (Schritt 0).
2. **Bing/IndexNow-Lücke = häufigster DACH-Befund:** DACH-Sites reichen typisch nur bei der GSC ein — ChatGPT/Copilot ziehen aber aus Bing (Phase 1).
3. **DACH-Drittquellen statt US-Directories:** OMR Reviews/ProvenExpert/WLW statt Manta & Co — Zielliste in `references/dach-citability.md` (Phase 5).
4. **Marken-Disambiguierung:** de-AT/de-CH-Varianten beachten; mehrdeutige Markennamen per Domain/Standort/Rechtsform ankern (Phase 4/5).

## Was NICHT als Befund nennen (Mythen / Anti-Patterns)
Details + Begründungen in `references/geo-mechanik.md`.
- **FAQ-/HowTo-Schema für Rich Results** → tot (FAQ-Rich-Results seit 07.05.2026 für alle Sites abgeschaltet, vorher ab 08/2023 nur Behörden/Health; HowTo 09/2023 entfernt). Für GEO nur noch als **Claim-Struktur** framen, nicht als „bringt Rich Snippet”.
- **`llms.txt`** als SEO-/GEO-Hebel → bringt keine Sichtbarkeit in der Suche oder AI-Search (kein Such-/Antwort-System nutzt es nachweislich). Ausnahme: Dev-Docs für Coding-Agents (die rufen sie tatsächlich ab). Für SEO/GEO nicht empfehlen; bei SaaS mit Entwickler-Doku optional. Beleg: https://ahrefs.com/blog/llmstxt-study/
- **Separater „AI-Content” / Content-Chunking / Mass-Generation** → Spam-Policy-Risiko; Google-Linie: „write for people, organize for clarity”.
- **Keyword-Stuffing** → senkt KI-Sichtbarkeit aktiv (−10 %).
- **AI-Bots pauschal blocken** → schneidet Citations ab (CCBot ist die einzige gefahrlose Ausnahme).

## Output-Format
1. **Kurz-Fazit:** Gesamteinschätzung in 2–3 Sätzen + Top 3–5 Probleme + schnellste Quick Wins.
2. **Befunde nach Phase**, jeder als:
   - **Problem** — was ist falsch
   - **Wirkung** — Hoch / Mittel / Niedrig
   - **Beleg** — echte Daten/Beobachtung (z. B. „Roh-HTML: Preis nur in JS, `dfs_onpage type=instant` zeigt 1.290 € — Crawler ohne JS sieht keinen Preis”)
   - **Fix** — konkrete Maßnahme
   - **Priorität** — 1–5
3. **Maßnahmenplan in 4 Stufen:** Kritisch (blockiert Lesen/Indexieren) · High-Impact · Quick Wins · Langfristig.

**Fix-Priorisierung nach Wirkung** (Princeton-Hebel, Tabelle in `references/geo-mechanik.md`): Quellen zitieren (+40 %) und Statistiken (+37 %) schlagen Ton/Klarheit; Keyword-Stuffing schadet. Der **Beleg ist Pflicht** und immer eine echte Beobachtung — kein „könnte sein”.

## Danach: umsetzen (Operator) — immer vorher fragen, nie ungefragt schreiben
Regel: **erst den Ist-Zustand lesen, dann exakten Diff/Dry-Run zeigen, dann einzeln bestätigen lassen, dann ausführen.** Nichts pauschal, nichts automatisch.
- **JSON-LD-Schema generieren** als `@graph`/`@id`-Knoten inkl. `sameAs` → Templates in `references/schema-templates.md`. On-Page-Einbau nur bei verbundenem `strapi`: `strapi_list entity=entry` lesen → Diff zeigen → `strapi_update_entry action=fields` nach Bestätigung; `strapi_update_entry action=publish` (Live-Publish) nur einzeln bestätigt. Ohne CMS-Quelle: Snippets zum manuellen Einbau übergeben.
- **Drittplattform-Zielliste** priorisiert ausarbeiten (Entity-Baseline + DACH-Review/Verzeichnis + „beste [Kategorie]”-Listicles) → `references/dach-citability.md`.
- **Content-Fixes** (Answer-first-Block, Definition, Vergleichstabelle, Statistik-mit-Quelle) als konkrete Snippets. Das „Zuletzt aktualisiert”-Datum nur mitändern, wenn der Fix den Inhalt substanziell ändert.
- **Sitemap/Index:** `sc_list entity=sitemaps` prüfen; fehlt die Sitemap → `sc_submit_sitemap` nach einzelner Bestätigung (Live-Einreichung). Bing (bei `bing_webmaster`): `bing_list entity=sitemaps` → `bing_submit type=sitemap`; nicht indexierte Schlüssel-URLs → `bing_submit type=urls` (max. 500 je Aufruf, Tageskontingent). IndexNow: `site_check type=indexnow_key` → fehlt die Schlüsseldatei, Anleitung aus `next_steps` übergeben → `site_indexnow_submit` nur für wirklich neue/geänderte URLs. Jede Einreichung einzeln bestätigen lassen.

## Grenzen (ehrlich benennen)
- Kein seitenweiter Crawler — nur die geprüften Einzel-URLs.
- Cross-Engine-Citations ohne DataForSEO-Zugang oder bei `subscription_required` nicht automatisiert messbar (dann nur manuelle Capture).
- GA4-Referrer ≈ Näherung; kein AI-spezifisches GSC-Reporting; Fetch-Beweis = Server-Logs (off-tool).
- Momentaufnahme, keine Historie.
- Kein MCP-Zugang zu Bing „AI Performance”, Merchant Center und dem nativen GSC-Markenfilter → beratend. `site_check type=crawler` prüft `OAI-AdsBot`, `Claude-Agent`, das alte Token `anthropic-ai` und AIPREF nicht.

## Tools nach Phase
- Crawler-Zugang/Index: `site_check type=crawler` (robots.txt je Bot, Cloudflare, `page_signals`; `check_live=true` = Bot-UA-Indiz), `sc_list entity=url_inspection`, `sc_list entity=sitemaps`, `dfs_onpage type=instant`, `dfs_serp type=bing_organic` (Bing-Index-Check), `bing_list entity=url_info`, `bing_list entity=sitemaps`, `bing_report type=crawl_issues`, `site_check type=indexnow_key`
- Parsability: `curl`/WebFetch (raw) + `dfs_onpage type=raw_html` (plattformunabhängig) + `dfs_onpage type=instant` (rendered)
- Entity/Schema: `curl`/WebFetch/`dfs_onpage type=raw_html` (JSON-LD parsen), `dfs_onpage type=instant`, `gbp_report type=local_seo_audit` + `gbp_list entity=profile` (Local)
- Off-site: `dfs_serp type=google_organic` (inkl. AI-Overview), `dfs_backlinks type=list`, `dfs_backlinks type=competitors`, `dfs_backlinks type=summary`; bei DataForSEO-Zugang zusätzlich `dfs_llm_visibility type=top_domains`
- Fetch/Traffic: `ga4_report type=traffic_sources`, `ga4_report type=custom` (AI-Referral-Conversions), `sc_report type=top_queries`, `sc_report type=top_pages`, `sc_report type=performance` (Marke/Nicht-Marke)
- Cross-Engine: `dfs_llm_visibility type=mentions`, `dfs_llm_visibility type=mentions_metrics`, `dfs_llm_visibility type=top_domains`, `dfs_llm_visibility type=responses` (Weg B, pay-as-you-go) / manuelle Capture (Weg A, Fallback bei `subscription_required`)
- Umsetzen: `strapi_list entity=entry` → `strapi_update_entry action=fields` / `strapi_update_entry action=publish` (CMS), `sc_list entity=sitemaps` → `sc_submit_sitemap`, `bing_list entity=sitemaps` → `bing_submit type=sitemap` / `bing_submit type=urls`, `site_check type=indexnow_key` → `site_indexnow_submit`

## Verwandte Skills
`projekt-kontext` (Foundation, zuerst lesen) · `seo-audit` (klassisches Google-Ranking — Schwester-Skill) · `wochenreport` (Reporting)

## Referenzen
- `references/geo-mechanik.md` — fetched/cited/mentioned, Index-Backends pro Engine, KI-Bot-Liste + robots-Nuancen + Snippet-Opt-out/AIPREF, Princeton-Hebel-Tabelle, Extractability-Detailcheck, Freshness/Answer-Fit, Mythen & Anti-Patterns, llms.txt/OKF.
- `references/dach-citability.md` — DACH-Drittplattform-Zielliste (Entity-Baseline, Review-Sites, Listicle-Such-Patterns, MCP-Registries, DACH-Presse), Competitor-Citation-Methodik, AI-Referrer-Domainliste für GA4.
- `references/schema-templates.md` — `@graph`/`@id`-JSON-LD-Templates (Organization/Person/Product+Offer/Article/Breadcrumb), `sameAs`-Guidance, FAQ-als-Claim-Nuance, Validierungs-Checkliste.
- `references/llm-mentions-adapter.md` — LLM-Mentions-Adapter (Weg B, Default: `dfs_llm_visibility type=mentions`/`dfs_llm_visibility type=mentions_metrics`/`dfs_llm_visibility type=top_domains`/`dfs_llm_visibility type=responses`, pay-as-you-go, Kosten) + manuelles Capture-Protokoll (Weg A, Fallback bei `subscription_required`).
