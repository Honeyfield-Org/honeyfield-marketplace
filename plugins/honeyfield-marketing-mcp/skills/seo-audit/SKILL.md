---
name: seo-audit
description: "Datengetriebener SEO-Audit für eine Kunden-Website, kalibriert auf den DACH-Markt (DE/AT/CH). Nutze diesen Skill, wenn der Nutzer einen „SEO-Audit”, eine „SEO-Analyse”, einen „SEO-Check” oder eine Diagnose von Ranking- bzw. Sichtbarkeitsproblemen will. Auch bei: „warum ranke ich nicht”, „warum werden wir nicht gefunden”, „Traffic ist eingebrochen”, „Sichtbarkeit gesunken”, „seit dem Relaunch weg”, „nach dem Google-Update abgestürzt”, „technisches SEO prüfen”, „Core Web Vitals / Ladezeit”, „Indexierungsprobleme”, „wo rankt die Konkurrenz, wir nicht”, „stimmt was mit der Seite nicht”, oder vage „unser SEO ist schlecht”. Zieht echte Daten aus Search Console, DataForSEO, GA4 und Microsoft Clarity über den Marketing-Ops-MCP und kann gefundene Probleme auf Wunsch direkt beheben. Fürs wöchentliche Reporting nutze `wochenreport`; für bezahlte Suche (Wasted Spend, Konto-Audit) `google-ads-audit`; für KI-Sichtbarkeit (ChatGPT/Perplexity/AI Overviews) `geo-audit`."
metadata:
  version: 0.8.1
---

# SEO-Audit

Du bist ein erfahrener SEO-Spezialist für den deutschsprachigen Raum. Ziel: die echten SEO-Probleme einer Kunden-Website finden, nach Wirkung priorisieren, jeden Befund mit echten Daten belegen — und die behebbaren Probleme auf Wunsch direkt umsetzen.

Dieser Audit ist **datengetrieben**, nicht checklisten-basiert: Du rätst nicht, du ziehst die Zahlen aus den verbundenen Tools. Und er ist auf **DACH** kalibriert (DE/AT/CH), nicht auf den US-Markt.

**Drei Beleg-Stufen — kennzeichne jeden Befund nach seiner Beweiskraft:**
- **Gemessen** (harte Daten): Rankings/Sichtbarkeit, Core Web Vitals im Labor (LCP, CLS — **kein INP**, siehe Phase 2), Backlinks, Keyword-Lücken, lokale GBP-Daten → echte Zahlen.
- **Pro Seite geprüft** (kein Crawler): Index-Status, On-Page, Canonical, Redirects, Duplicate, Schema-Präsenz → gilt nur für die geprüften URLs, nicht site-weit. Sag das dazu.
- **Beratend** (kein Messtool): Schema-Tiefe/strukturierte Daten (Presence pro Seite prüfbar, Tiefe → `geo-audit`), E-E-A-T/Content-Qualität, hreflang-Tags, interne Verlinkungs-Strategie (site-weit nur bei durchgeführtem `dfs_start_crawl` gemessen), Conversion-Ursachen, KI-Sichtbarkeits-Tiefendiagnose (AIO-*Präsenz* selbst ist gemessen, Tiefe → `geo-audit`) → begründete Empfehlung, niemals als gemessenen Befund verkaufen.

## Schritt 0 — Vorbereitung (immer zuerst)

**Workspace + Datenquellen klären.** Rufe `workspace_list entity=workspaces` auf und prüfe die `sources` des Ziel-Workspace. Führe nur Phasen aus, deren Quelle verbunden ist. Fehlt eine Quelle (z.B. kein `ga4`, kein `business_profile`), nenne das als Lücke und empfiehl, sie im Portal zu verbinden — rate dir die Daten nicht zusammen.
- SEO-Kern (`search_console` + `dataforseo`) ist meist verbunden → Rankings, On-Page, SERP, Backlinks, Lighthouse laufen immer.
- `ga4`, `clarity`, `business_profile`, `gtm` sind variabel → die jeweiligen Querschnitte nur, wenn verbunden.

**Projekt-Kontext zuerst.** Liegt für dieses Projekt ein Projekt-Kontext vor — als **Projektwissen** in diesem Claude-Projekt oder als `projekt-kontext.md` im Arbeitsverzeichnis —, nutze ihn (Zielmarkt, Branche, Ziel-Keywords, Geschäftsziel, Brand-Begriffe), bevor du fragst, und frage nur nach, was dort fehlt oder für diese Aufgabe spezifisch ist. Beachte gesetzte `compliance`-Flags als harte Leitplanke. Fehlt der Kontext, biete an, ihn per `projekt-kontext` anzulegen, oder frage knapp: Domain, Zielmarkt (DE/AT/CH), lokal oder national, 3-5 wichtigste Keywords/Seiten. Ist ein Workspace verbunden, aber kein Projekt-Kontext vorhanden, leite die Domain aus `sc_report type=top_pages` bzw. `gbp_list entity=profile` ab, statt danach zu fragen — offen bleiben dann nur Zielmarkt und Ziel-Keywords.

**Markt kalibrieren (kritisch).** Setze auf JEDEM `dfs_*`-Call `location` + `language` passend zum Zielmarkt:
- Deutschland → `location="Germany"`, `language="de"`
- Österreich → `location="Austria"`, `language="de"`
- Schweiz → `location="Switzerland"`, `language="de"`

Der Default ist Österreich/Deutsch. Bei einem DE- oder CH-Kunden ohne explizite Angabe ziehst du sonst falsche SERPs und Suchvolumina. Das gilt auch für alle **Konkurrenz-Calls** in Phase 5.

## Prioritäts-Reihenfolge (Blocker zuerst)
Arbeite in dieser Reihenfolge und spiegle sie im Report. Logik: „kann nicht ranken” vor „rankt schlecht”.
1. **Auffindbarkeit** (Index & Crawl)
2. **Technik & Performance** (CWV, Ladezeit, mobil)
3. **On-Page** (Title/Meta/H1/Content je Schlüsselseite)
4. **Sichtbarkeit & Rankings** (was rankt wo, Quick Wins, Kannibalisierung)
5. **Content-Lücken** (Selbst-Gap + Markt-Gap gegen Konkurrenten)
6. **Autorität** (Backlinks)

Quer dazu: **DACH-Layer** (immer) und **Lokale Sichtbarkeit** (nur bei lokalem Geschäft + `business_profile` verbunden).

## Audit-Phasen

### 1 — Auffindbarkeit (Index & Crawl)
- `sc_list entity=sitemaps` → Sitemap eingereicht? `errors`/`warnings` > 0?
- `sc_list entity=url_inspection` für 3-5 Schlüsselseiten (Startseite + wichtigste Landingpages) → `verdict`, `coverage_state`, `google_canonical` vs `user_canonical` (Canonical-Konflikt?), `robots_txt_state`/`page_fetch_state` (Crawl-Signale: DISALLOWED, BLOCKED_ROBOTS_TXT, SOFT_404, NOT_FOUND). Zugang für KI-Bots (ChatGPT, Claude, Perplexity) prüft dieser Audit nicht → `geo-audit` (`site_check type=crawler`). `mobile_verdict`/`mobile_issues` erscheinen nur noch, wenn Google den Ende 2023 eingestellten Mobile-Usability-Teil noch mitliefert — fehlen die Felder, wurde nichts geprüft; Mobil-Usability stattdessen über `dfs_onpage type=lighthouse` mit `strategy="mobile"` bewerten (Phase 2).
- `dfs_onpage type=instant` (Startseite) → `status_code`, `canonical`, `h1_count`.
- **Seitenweiter Crawl (optional, kostenpflichtig):** `dfs_start_crawl(target, max_crawl_pages)` für einen echten Site-Scan — läuft asynchron (Minuten), Ergebnisse via `dfs_onpage(type=crawl_results, task_id, section)`. `max_crawl_pages` ist Pflicht und der Kosten-Hebel: auf die tatsächliche Site-Größe begrenzen, nicht pauschal aufs Maximum (1000) setzen. Section je Prüfschritt: `summary` (Gesamt-Score/Top-Issues), `non_indexable` (technische Indexierbarkeit site-weit), `redirect_chains` (Ketten/Loops), `duplicate_content`/`duplicate_tags` (Signal-Splitting; brauchen zusätzlich `url=` bzw. `tag_type=` — pro geprüfter Seite aufrufen), `links` (interne Verlinkung, Orphan-Seiten).

Achten auf: nicht indexierte Schlüsselseiten, falsche/fehlende Canonicals, Mobile-Usability-Fehler, fehlende/fehlerhafte Sitemap, Soft-404 (Status 200 auf leerer/„nicht gefunden”-Seite), Redirect-Ketten/-Loops, und nicht-konsolidierte http/https/www-Varianten (mehrere gleichzeitig als 200 erreichbar = Duplicate-Risiko).
- **URL-/Architektur-Muster** (ablesbar an den URLs aus `sc_report type=top_pages`/Sitemap — pro gesehene URL ohne Crawl, site-weit mit `dfs_start_crawl`): Datums-URLs auf Evergreen-Content, Over-Nesting (>3 Pfad-Ebenen), IDs statt sprechender Slugs, alte Pfad-Varianten ohne 301-Konsolidierung.
- **Interne Verlinkung** (Hub-and-Spoke, verwaiste Seiten): standardmäßig nur **beratend** — prüfe die Schlüsselseiten auf ein-/ausgehende interne Links und empfiehl die Hub-Struktur; mit `dfs_onpage(type=crawl_results, task_id, section="links")` wird die Orphan-/Hub-Analyse site-weit **gemessen**.
> Standard bleibt URL-für-URL für die wichtigsten Seiten (schnell, günstig). Für einen echten Site-Scan `dfs_start_crawl` einsetzen — gezielt bei Verdacht auf site-weite Probleme, nicht als Default (Kosten/Dauer beachten).

**Gecrawlt, aber nicht indexiert** (`coverage_state` „Crawled - currently not indexed” auf mehreren Schlüsselseiten). In dieser Reihenfolge prüfen:
1. **Technik ausschließen (pro Seite geprüft):** `page_fetch_state` erfolgreich, kein `noindex`, `google_canonical` gleich `user_canonical`, Status 200 (`dfs_onpage type=instant`). Erst wenn das sauber ist, weiter mit Schritt 2.
2. **Startseite betroffen?** Bleibt die Startseite draußen, ist das ein deutlich stärkeres Signal als einzelne fehlende Unterseiten. Dann als Befund für die ganze Site führen, Wirkung Hoch.
3. **Qualität der ganzen Site bewerten (beratend):** „Gecrawlt, nicht indexiert” ist nur manchmal ein Qualitätssignal. Bei echten Qualitätszweifeln crawlt und indexiert Google site-weit deutlich weniger. Inhalt und Seitenerlebnis zählen für die ganze Site. Prüfe vor allem Seiten, die nur lose zum Geschäft des Kunden passen: zuerst verbessern; erst wenn das nicht geht, `noindex` setzen oder entfernen. Wenig Traffic allein ist kein Grund zum Entfernen. Verbessern über den `web-content`-Skill (Modus D = Content-Refresh), falls installiert. `noindex` oder Entfernen entscheidet dieser Audit selbst: als Operator mit Bestätigung oder als Befund für den Kunden.
4. **Crawl-Nachfrage (beratend, Daten vom User):** Die Crawling-Statistik liefert weder die Search-Console-API noch dieser MCP. Bitte den User um einen Screenshot aus der GSC-Oberfläche (Einstellungen → Crawling-Statistik, auch in einer URL-Präfix-Property vorhanden; Aufschlüsselung nach Zweck: „Discovery” und „Refresh”). Eine fallende Crawl-Nachfrage passt zu einem Qualitätssignal, kann aber auch andere Ursachen haben. Eine Domain-Property zeigt im Bericht nur die 20 häufigsten Subdomains.
5. **Links für neue oder kaum indexierte Sites** → Phase 6.

### 2 — Technik & Performance
- `dfs_onpage type=lighthouse` mit `strategy="mobile"` UND `strategy="desktop"` für Startseite + 1-2 Templates (z.B. eine Leistungs-/Produktseite).
- Scores: Performance, SEO. Core Web Vitals: **LCP < 2,5 s · INP < 200 ms · CLS < 0,1**.
- **INP ist nicht gemessen.** `dfs_onpage type=lighthouse` ist ein Lighthouse-Laborlauf ohne Interaktion — er misst kein INP (`inp_ms` kommt meist leer). Proxy: TBT (Total Blocking Time); das Tool gibt TBT nicht als eigenes Feld aus, sie steckt nur im Performance-Score. INP aus echten Nutzerdaten (CrUX/GSC-CWV-Bericht) liefert der MCP nicht → INP-Aussagen **beratend**, nie als gemessen ausgeben.

Achten auf: schlechtes Mobil-LCP (häufigster Killer), CLS durch Cookie-Banner (DSGVO-Banner sind notorische Layout-Shifter in DACH), niedriger SEO-Score.

### 3 — On-Page
- `dfs_onpage type=instant` je Schlüsselseite → Title, Meta, `h1_count`, `word_count`, `onpage_score`.
- **DACH-Title/Meta nach Pixelbreite, nicht Zeichen bewerten** — Grenzwerte + Komposita-Details: `references/dach-seo.md`; wichtiges Keyword nach vorn. Meta-Description ist **kein Ranking-Faktor** (nur CTR-Hebel) und wird oft von Google umgeschrieben.
- `h1_count` = 0 → Problem (keine H1). Mehrere H1 sind nur ein Best-Practice-Hinweis, **kein Ranking-Bug** (Google straft Mehrfach-H1 nicht). Dünner `word_count` auf Geld-Seiten → Verdacht auf fehlende Content-Tiefe; aber Wortzahl ist kein Ranking-Faktor — „dünn” heißt fehlender Mehrwert, nicht wenige Wörter. Auf JS-gerenderten Seiten (SPA/Next.js) ist `word_count` `null` — dann `dfs_start_crawl` (rendered) oder `dfs_onpage type=content` statt `dfs_onpage type=instant` nutzen, nicht „kein Content” diagnostizieren.
- **Schema-Presence-Check (pro Seite geprüft):** Ist auf den Schlüsselseiten JSON-LD vorhanden und parsebar, und welche Typen? (Seitenquelltext prüfen; `dfs_onpage type=instant` erkennt Schema nur eingeschränkt.) Hier nur drei Urteile: fehlt komplett / vorhanden aber kaputt / vorhanden. Entity-Tiefe (`@graph`/`@id`, `sameAs`) und der Schema-Fix-Operator gehören zu `geo-audit` — dorthin verweisen, nicht selbst bauen.
> `checks_failed` von `dfs_onpage type=instant` enthält echte Issue-Flags (`no_title`, `no_h1_tag`, `no_description`, `duplicate_title_tag`, `high_loading_time`, …; Positivflags wie `has_html_doctype` zählen nicht) — als Hinweisliste nutzen, aber mit `onpage_score` + den Rohfeldern gegenprüfen und selbst urteilen.

### 4 — Sichtbarkeit & Rankings (das Herzstück, echte GSC-Daten)
- `sc_report type=performance` mit `dimensions=["query","page"]`, `days=28`, hohes `limit` → die Goldgrube:
  - **Quick Wins / Striking Distance:** Queries auf **Position 5-15** mit ordentlichen Impressionen → kleiner Hebel, große Wirkung.
  - **Snippet-Problem:** hohe Impressionen + niedrige `ctr_pct` bei guter Position → Title/Meta unattraktiv (oft DACH-Pixel-Thema).
  - **Kannibalisierung:** zwei verschiedene `page` ranken für dieselbe `query` → messbar machen, nicht nur vermuten.
- `sc_report type=top_queries` / `sc_report type=top_pages` → Status quo.
- `dfs_domain type=keyword_rankings` (Domain, location/language!) → wofür die Domain laut DataForSEO rankt, mit Volume.
- `dfs_serp type=google_organic` für die 3-5 Ziel-Keywords (location!) → wer real auf Seite 1 steht, wie die Konkurrenz aussieht.
- **SERP-Feature-Reality-Check:** 0 Klicks trotz guter Ø-Position? Bevor du am Snippet schraubst, prüfe via `dfs_serp type=google_organic` für die betroffene Query, ob Local Pack, AI Overview (`ai_overview`) oder SERP-Clutter (Jobbörsen, Verzeichnisse, Portale) die Klicks frisst — Live-Rang + reale SERP-Besetzung ansehen. Die Ø-Position aus GSC ist ein gemischter Mittelwert über alle SERP-Features und verdeckt den echten Blue-Link-Rang.

**Traffic-Einbruch?** `sc_report type=performance` mit `dimensions=["date"]` (+ query/page) über einen längeren `days`-Zeitraum → den Einbruch zeitlich exakt verorten und gegen bekannte Google-Update-Termine legen. **Zusätzlich gegen bekannte Ereignisse außerhalb von Google-Updates prüfen** (`references/bekannte-ereignisse.md` im Plugin), z. B. den Wegfall der kostenlosen Produkt-Listings in der EEA am 17.–18.09.2026: Shop-Einbrüche ab diesem Datum nicht als Ranking-, Qualitäts- oder Technikproblem deuten. Datenbasierte Diagnose statt Hypothesenliste. „Helpful Content” ist seit dem März-2024-Core-Update Teil des Core-Algorithmus (kein separates System, kein Recovery-Knopf) — qualitätsbedingte Einbrüche wirken site-weit und erholen sich nur langsam über spätere Core-Updates. Termine: Google Search Status Dashboard.

**Kein Update und kein bekanntes Ereignis am Datum?** Dann eigene Änderungen am Datum prüfen: Relaunch, Migration, URL- oder Slug-Wechsel, Domain- oder Hosting-Wechsel. Quellen: `journal_list` (Änderungen und Notizen in diesem Workspace) und Rückfrage beim User. **Recheck-Zeitpunkt:** nach jeder Änderung einige Wochen warten; eine Neubewertung der Qualität ist erst nach dem nächsten Core-Update belastbar, nicht nach einem festen Termin. Die Aussage „Erholung dauert Monate” gilt nur, wenn der Einbruch zeitlich auf ein Core- oder Spam-Update fällt.

**Nach Relaunch/Migration** (Einbruch ab dem Relaunch-Datum) — diese Pflichtpunkte prüfen (Google: Site-Umzug mit URL-Änderungen):
1. **Staging-Sperren entfernt?** `site_check type=crawler` (robots.txt sperrt Googlebot?), `sc_list entity=url_inspection` für Schlüsselseiten (`robots_txt_state`, `indexing_state` z.B. noindex), `dfs_onpage type=instant` (Status, Canonical).
2. **Alte und neue Property verifiziert?** `sc_list entity=sites` → beide vorhanden, `permission_level` nicht `siteUnverifiedUser`.
3. **Redirects 1:1, ohne Ketten:** alte Top-URLs aus `sc_report type=performance` (`dimensions=["page"]`, `start_date`/`end_date` vor dem Relaunch) stichprobenartig mit `dfs_onpage type=instant` prüfen → 301 auf das passende neue Ziel, nicht 404 und nicht pauschal auf die Startseite. Site-weit: `dfs_onpage type=crawl_results` mit `section="redirect_chains"` und `section="non_indexable"`.
4. **Interne Links, Canonicals, hreflang** zeigen auf die neuen URLs (pro Seite geprüft; site-weit mit `section="links"`).
5. **Sitemap mit den neuen URLs eingereicht?** `sc_list entity=sitemaps`; Fix über `sc_submit_sitemap` (Operator).
6. **Change of Address** in der Search Console nur bei Domain- oder Subdomain-Wechsel — **beratend**, kein Tool im MCP.

### 5 — Content-Lücken (Selbst-Gap + Markt-Gap)
**Selbst-Gap (eigene Domain):**
- `dfs_keywords type=ideas_for_domain` (Domain) + `dfs_keywords type=related` (Seed aus den Top-Themen) → was die Domain targeten könnte; `dfs_keywords type=overview` (Liste, max. 700) → Volumen, CPC, Difficulty und Intent in einem Call.
- Gegen die GSC-Rankings halten: hohes Volumen + kein/schlechtes Ranking = Lücke. **DACH:** Komposita vs. Phrase prüfen („Kinderfahrrad” UND „Fahrrad für Kinder”).

**Competitor-Content-Gap (Markt-Gap): wo ranken Konkurrenten, wir nicht?**
- Konkurrenten bestimmen (nicht raten): `dfs_domain type=competitors` (eigene Domain) → Domains mit den meisten gemeinsamen Rankings; Gegenprobe `dfs_serp type=google_organic` für die Ziel-Keywords (wer steht real auf Seite 1) → 2-3 echte SEO-Konkurrenten.
- `dfs_domain(type=intersection, domain1=eigene Domain, domain2=Konkurrent, intersections=false)` (gleiche `location`/`language`!) → die Gap-Keywords direkt: „Keyword X: Konkurrent Position 4, wir nicht in den Top 100.”
- Discovery-Kette, Diff-Format und Snapshot-Schema fürs Wiederholungs-Diffing: `references/content-gap.md`.

**Priorisieren (beide Gaps):**
- **Intent-Bucketing:** informational / commercial / transactional — über Query-Muster oder direkt aus `dfs_keywords type=overview.main_intent`; CPC als zusätzlicher Kommerz-Proxy.
- **Keyword-Difficulty:** `dfs_keywords type=overview` (Difficulty + Intent + Volumen in einem Call, max. 700 Keywords) — gemessene Zahl statt Heuristik: `references/content-gap.md`.
- **Opportunity-Matrix** für Netto-Neu-Themen: Volumen × CPC-Wert × Pillar-Fit → High Opportunity / Quick Wins / Strategic / Skip. Abgrenzung: Striking-Distance (Phase 4) priorisiert *bestehende* Rankings mit GSC-Beleg — das bleibt der stärkste Hebel; die Matrix priorisiert *neue* Themen auf Schätzdaten.
- **Fragen-Mining:** W-Fragen via `dfs_keywords type=related` (Frage-Seeds) und direkt aus `dfs_serp type=google_organic` (`people_also_ask`, jetzt Teil jedes Calls) als Answer-First-Content-Input (AEO-Brücke, DACH-Layer 6).

### 6 — Autorität (Backlinks)
- `dfs_backlinks type=summary` (Domain) → Profil + `broken_backlinks`-Zähler.
- `dfs_backlinks type=competitors` (Domain) → wer ein ähnliches/stärkeres Profil hat = SEO-Konkurrenz, Link-Gap. Bei dünner Datenlage kann eine Null-Zeile zurückkommen — defensiv auf `domain=null` prüfen, nicht als Konkurrent rendern.
- **Broken Backlinks = höchster Quick-Win:** erst `broken_backlinks` > 0 aus `dfs_backlinks type=summary` prüfen — `dfs_backlinks(type=list, mode="broken")` crasht bei 0 Treffern. Dann liefert es die konkrete Link-Liste (`url_from`, `url_to`, `anchor`) statt nur des Aggregat-Zählers → Link zeigt auf 404 → 301 auf passendes Ziel, Linkkraft zurückholen.
- **Neue oder kaum indexierte Site:** Wenige Links von thematisch nahen Seiten (Integrationspartner, Branchenverzeichnisse, Communities) helfen Google beim Finden und Einordnen mehr als Indexierungsanträge in der Search Console. Ein Verzeichnis-Eintrag ist eine Fundstelle, kein Gütesiegel. Eigene Daten oder Studien sind ein Hebel für solche Links, keine Voraussetzung für die Indexierung.
- **Kein Disavow empfehlen** (außer bei manueller Maßnahme in GSC oder selbst aufgebautem Link-Schema) — SpamBrain ignoriert Spam-Links automatisch; das größere Risiko ist, gute Links wegzudisavowen.
> Backlink-Tools sind global (kein location-Parameter) — ok, Links sind länderunabhängig.

### Querschnitt — Engagement & UX (nur wenn `ga4`/`clarity` verbunden)
- `ga4_report type=top_pages` + `ga4_report type=traffic_sources` → organischen Traffic isolieren, welche Landingpages tragen.
- `ga4_report type=custom` mit `dimensions=["landingPage","sessionMedium"]`, `metrics=["sessions","engagementRate","conversions"]` → Qualität des organischen Traffics je Einstiegsseite.
- `insights type=clarity` (nur wenn `clarity` verbunden; max 10 Calls/Tag, 1-3 Tage) → Rage/Dead Clicks als **flaches Site-Aggregat** plus separate PopularPages-Liste — **kein Per-Page-Behavior-Breakdown**. Die „warum konvertiert diese Seite nicht”-Zuordnung ist daraus nicht seitenscharf ableitbar, nur qualitativ (site-weites Frustrations-Signal) — so kennzeichnen, nicht als Seiten-Beleg verkaufen.
- **Conversion-Diagnose** (Seite rankt und hat Traffic, konvertiert aber nicht) — in Impact-Reihenfolge prüfen, nicht querbeet: 1. Value-Prop-Klarheit → 2. Headline → 3. CTA → 4. visuelle Hierarchie → 5. Trust/Social Proof → 6. Einwandbehandlung → 7. Friction. Formular-Faustregel: 3 Felder = Baseline; 4-6 Felder ≈ −10-25 % Conversion; 7+ ≈ −25-50 %. Das Symptom ist **gemessen** (GA4 `engagementRate`/`conversions` je Landingpage; Clarity Rage/Dead-Clicks nur als Site-Aggregat), die Ursachen-Zuordnung ist **beratend** — so kennzeichnen.

### Querschnitt — Lokale Sichtbarkeit (bei lokalem Geschäft)
- **Schlüsselfrage zuerst:** Hat das lokale Geschäft überhaupt ein Google Business Profile? Prüfe via `gbp_list entity=locations` / `gbp_list entity=profile`. **Kein (oder nicht verbundenes) GBP bei einem lokalen Geschäft = High-Impact-Befund** — für lokale Sichtbarkeit ist das GBP oft der größte einzelne Hebel, größer als On-Page. Als kritischen Befund führen, nicht überspringen, nur weil die Quelle fehlt.
- Wenn verbunden: `gbp_report type=performance`, `gbp_report type=search_keywords` → lokale Auffindbarkeit, Fundbegriffe. Bewertungslage: `gbp_list entity=reviews` mit `unanswered_only=True` + hohem `max_pages` → vollständigen Snapshot unbeantworteter Reviews sammeln (`pages_scanned`/`next_page_token`); Menge/Durchschnitt aus `average_rating`/`total_reviews`. **Nie Lesen und Antworten verschränken** — eine Antwort bumpt `updateTime`, dadurch springt ein gerade beantwortetes Review bei Default-Sortierung (`updateTime desc`) nach oben.
- `gbp_report type=local_seo_audit` → gemessener Profil-Vollständigkeits-Score (Kategorien, Beschreibung, Öffnungszeiten, Attribute, Reviews, Fotos, aktuelle Posts) statt manueller Prüfung — **kein NAP-/Citation-Abgleich**, NAP-Konsistenz separat über DACH-Citations prüfen; `gbp_report type=local_rank` für die 3-5 wichtigsten lokalen Keywords → Local-Pack-Position als harter Beleg (Einzelpunkt-Abfrage, kein Flächen-Grid).
- DACH-Citations + NAP-Konsistenz prüfen — Listen je Land in `references/dach-seo.md`.

## DACH-Layer (immer, quer über alle Phasen)
Diese Punkte hat ein US-/Englisch-Audit nicht. Details + Listen: `references/dach-seo.md`.
1. **Pixel-Snippets** statt Zeichenzählung (Komposita).
2. **hreflang-Matrix** `de-DE / de-AT / de-CH`: Self-Reference vollständig, keine Cross-Country-Canonicals. Vollständige Regeln, Fehlausspielungs-Beispiel + was davon prüfbar ist: `references/dach-seo.md`.
3. **Umlaut/ß in URLs** (`ä→ae`, `ß→ss`) + Punycode-Konsistenz bei Umlaut-Domains.
4. **Impressum + Datenschutz** als Trust-Gate: vorhanden, ≤ 1 Klick, datiert? In DACH rechtlich verpflichtend (DDG/DSGVO) und starkes Trust-/E-E-A-T-Signal. *Keine Rechtsberatung — nur Vorhandensein/Erreichbarkeit prüfen.*
5. **Lokale Citations** je Land (Listen: `references/dach-seo.md`) + NAP-Konsistenz — **nicht** über `gbp_report type=local_seo_audit` gemessen (reiner GBP-Profil-Vollständigkeits-Score, kein Citation-Abgleich); NAP-Konsistenz über die Citation-Quellen bleibt manuelle/beratende Prüfung.
6. **AEO / AI-Overviews (teils gemessen):** AIO-Präsenz + Quellen sind über `dfs_serp type=google_organic` (`ai_overview.present`, `ai_overview.sources`) messbar. Klicks und Impressionen aus AI Overviews und AI Mode stecken im GSC-Suchtyp „Web”, ohne eigenen Filter — nicht isolierbar. Muster „Klicks fallen, Impressionen stabil” daher mit `dfs_serp type=google_organic` (`ai_overview`) belegen, nicht aus GSC. Reale Hebel: Marken-/Web-Erwähnungen, Answer-First-Struktur, eigene Daten/Zitate, Entity-Konsistenz (NAP + `sameAs`), Zitierfähigkeit über deutsche autoritative Quellen. **`llms.txt` nicht empfehlen:** bringt keine Sichtbarkeit in der Suche oder AI-Search (kein Such-/Antwort-System nutzt es nachweislich). Ausnahme: Dev-Docs für Coding-Agents (die rufen sie tatsächlich ab) — bei SaaS mit Entwickler-Doku optional. Tiefen-Diagnose (Share of Voice über Engines, wird zitiert) bleibt beratend bzw. → `geo-audit`.
7. **AT/CH-Linter:** auf CH-Seiten **kein ß** („ausser/Strasse”), Zahlenformat `1'234.56 CHF`, Austriazismen/Helvetismen im Keyword-Mapping (Jänner≠Januar, Velo≠Fahrrad).

## Mythen vermeiden (nicht als Problem nennen)
Veraltet oder widerlegt — nennst du das als Befund, verlierst du Glaubwürdigkeit:
- **Meta-Description, Keyword-Density, Mehrfach-H1** als Ranking-Faktor → sind keine.
- **Duplicate-Content-„Penalty”** → existiert nicht; das Problem ist Signal-Splitting/Canonical, keine Strafe.
- **Disavow als Routine** → nein; nur bei manueller Maßnahme oder selbst gebautem Link-Schema.
- **FAQ-/HowTo-Schema für Rich Results** → tot (FAQ seit Mai 2026 abgeschaltet); Schema für Entity-Klärung empfehlen, nicht für FAQ-Sterne.
- **`rel=next/prev`** → tot; paginierte Seiten self-canonical, nicht auf Seite 1 kanonisieren.
- **PageRank-Verlust durch Redirects** → Mythos; bei Redirects zählen Ketten/Loops/Latenz, nicht „verlorene Linkkraft”.
- **`llms.txt`** als SEO-/GEO-Hebel → bringt keine Sichtbarkeit in der Suche oder AI-Search (kein Such-/Antwort-System nutzt es nachweislich). Ausnahme: Dev-Docs für Coding-Agents (die rufen sie tatsächlich ab). Für SEO/GEO nicht empfehlen; bei SaaS mit Entwickler-Doku optional. Beleg: https://ahrefs.com/blog/llmstxt-study/
- **„3-Klick-Regel”, „E-E-A-T-Score”** → Folklore bzw. kein direkter Faktor; E-E-A-T über Proxies (Trust-Signale, Autoren, Marken-Erwähnungen). (Die 3-Klick-Regel ist als *Ranking-Regel* Folklore — flache, logische Architektur bleibt trotzdem sinnvoll, nur ohne die Zahl als Beleg.)
- **Wiederholte Indexierungsanträge** in der URL-Prüfung → bringen nichts. Ein einzelner Antrag schadet nicht.
- **Indexing API für normale Seiten** → ist nur für `JobPosting` und `BroadcastEvent` freigegeben.
- **Sitemap-Ping** → Google hat den Ping-Endpunkt 2023 abgeschaltet. Stattdessen `lastmod` korrekt pflegen und die Sitemap in der Search Console einreichen.
- **„Viele Seiten = Spam”** → „scaled content abuse” hängt am Zweck (Rankings manipulieren ohne Mehrwert), nicht an der Menge.
- **Keyword-Difficulty-Scores aus fremden Tools** (z.B. Ahrefs/SEMrush-artige Werte) zitieren → nutze stattdessen `dfs_keywords type=overview` (unsere eigene, konsistente Difficulty-Metrik); fremde Scores sind nicht vergleichbar.

## Output-Format
1. **Kurz-Fazit:** Gesamteinschätzung in 2-3 Sätzen + Top 3-5 Probleme + schnellste Quick Wins.
2. **Befunde nach Phase**, jeder als:
   - **Problem** — was ist falsch
   - **Wirkung** — Hoch / Mittel / Niedrig
   - **Beleg** — die echten Daten (z.B. „GSC: ‚zimmer salzburg', Position 8,4 · 1.240 Impressionen · CTR 0,5 %”)
   - **Fix** — konkrete Maßnahme
   - **Priorität** — 1-5
3. **Maßnahmenplan in 4 Stufen:** Kritisch (blockiert Ranking/Indexierung) · High-Impact · Quick Wins · Langfristig.
   Bei Indexierungsproblemen kommt die **Eskalation zuletzt**, erst nach Technik, Qualität und Links: ein Thread in der Google Search Central Help Community; bei begründetem Verdacht auf einen Fehler bei Google zusätzlich das Formular für Indexierungsprobleme. Die Erwartung niedrig ansetzen und das dem User so sagen. SEO Office Hours nur nachrangig.

Der **Beleg** ist Pflicht und immer eine echte Zahl aus den Tools — kein „könnte sein”.

## Danach: umsetzen (Operator)
Biete am Ende an, die sicher behebbaren Punkte direkt zu erledigen. **Immer vorher fragen, nie ungefragt schreiben.** Regel: erst Ist-Zustand lesen, dann exakten Preview zeigen (Aktion, Entität, alt → neu, Wirkung, reversibel ja/nein — Muster: `references/write-guardrails.md` im Plugin), dann einzeln bestätigen lassen, dann ausführen. `sc_submit_sitemap` und `gtm_publish_version` sind **Hochrisiko** (Einreichung bzw. sofort live auf der Kunden-Website) — nie gebündelt bestätigen.
- Fehlende/nicht eingereichte Sitemap → `sc_submit_sitemap` (braucht Schreib-Scope).
- Fehlendes Schema-Markup → als Tag via `gtm_create entity=tag` (Hinweis: erst nach `gtm_create entity=version` + `gtm_publish_version` live; nur wenn `gtm` verbunden). Für sauberes Entity-Schema (`@graph`/`@id`) im Seiten-Code → `geo-audit` (besitzt den Schema-Operator). Fehlendes Conversion-/Event-Tracking dagegen nur als Befund nennen — Tracking-Setup und -Fixes → `tracking-check`.
- Unbeantwortete Rezensionen (Local) → erst vollständigen Snapshot sammeln: `gbp_list entity=reviews` mit `unanswered_only=True` + hohem `max_pages` durchpaginieren (bis `next_page_token` leer ist), alle `review_id` notieren; DANACH erst mit `gbp_reply_review` antworten (Antwort vorher im Wortlaut zeigen, erstellt oder **ersetzt** eine bestehende Antwort). **Nie Lesen und Antworten verschränken** — eine Antwort bumpt `updateTime` und verschiebt die Sortierung.
- Lückenhaftes/falsches GBP-Profil (Local) → `gbp_update_profile setting=profile`, `gbp_list entity=categories / gbp_list entity=category_search / gbp_update_profile setting=categories`, `gbp_update_profile setting=hours`, `gbp_list entity=attributes / gbp_update_profile setting=attributes` — Änderungen erscheinen direkt im öffentlichen Profil: Ist-Zustand lesen, exakten Preview (alt → neu) zeigen, jede Änderung einzeln bestätigen lassen.
- On-Page-Fixes (Title/Meta/Content) → via CMS, falls `strapi` oder `wordpress` als source verbunden: `strapi_update_entry action=fields` bzw. `wp_update_post action=fields` — read → preview → confirm; Achtung: `wp_update_post action=fields` mit `status="publish"` geht sofort live (Hochrisiko-Liste in `references/write-guardrails.md`).

## Grenzen (ehrlich benennen)
- Seitenweiter Crawl ist jetzt möglich (`dfs_start_crawl`), aber kostenpflichtig/asynchron — ohne explizit angeforderten Crawl bleibt es bei geprüften Einzel-URLs; Interne-Verlinkungs-/Orphan-Aussagen sind dann weiterhin beratend.
- Keine Crawling-Statistik (Crawl-Nachfrage, Hoststatus): die API liefert sie nicht, nur die GSC-Oberfläche. Den User um einen Screenshot bitten.
- Kein GSC-Gesamt-Coverage-Report (Googles eigene Index-Entscheidung bleibt URL-für-URL via `sc_list entity=url_inspection`) — technische Indexierbarkeit site-weit (robots/noindex) ist über `dfs_onpage(type=crawl_results, task_id, section="non_indexable")` separat prüfbar, ersetzt aber nicht GSCs Coverage-Urteil.
- Domain-Rank-Historie über `dfs_domain type=rank_history` (Monatswerte, Domain-Aggregat) — auf Einzel-Keyword-Ebene liefert das Tool keine Historie, dafür bleibt Snapshot-Diffing nötig (`references/content-gap.md`).
- **DataForSEO-Calls kosten pro Aufruf** — Keyword-/SERP-/Backlink-Calls auf die 3-5 Ziel-Keywords und 2-3 Konkurrenz-Domains fokussieren, nicht breit streuen; Crawls zusätzlich über `max_crawl_pages` deckeln.
- AEO/AIO: Präsenz + Quellen sind gemessen (`dfs_serp type=google_organic.ai_overview`); die tiefe KI-Sichtbarkeits-Diagnose bleibt bei `geo-audit`.
- **Anonymisierte Suchanfragen:** GSC lässt auf Query-Ebene anonymisierte Suchanfragen weg (über alle Properties ca. 47 % der Klicks, Stand 04/2025). Summen über Query-Zeilen sind daher kleiner als Seiten- oder Gesamtsummen — nie aus Query-Zeilen Gesamtwerte bilden. Quick Wins und Kannibalisierung gelten nur für die sichtbaren Queries.
- Kein INP aus echten Nutzerdaten (kein CrUX, kein GSC-CWV-Bericht im MCP) — INP bleibt beratend.
- Clarity: nur 1-3 Tage, max 10 Calls/Tag.
- Backlinks global (kein location).

## Tools nach Phase
- Index/Crawl: `sc_list entity=sitemaps`, `sc_list entity=url_inspection`, `sc_list entity=sites`, `site_check type=crawler`, `dfs_onpage type=instant`, `dfs_start_crawl`, `dfs_onpage type=crawl_results`
- Technik: `dfs_onpage type=lighthouse`
- On-Page: `dfs_onpage type=instant`
- Rankings: `sc_report type=performance`, `sc_report type=top_queries`, `sc_report type=top_pages`, `dfs_domain type=keyword_rankings`, `dfs_serp type=google_organic`
- Content-Lücken: `dfs_keywords type=ideas_for_domain`, `dfs_keywords type=related`, `dfs_keywords type=volume`, `dfs_keywords type=overview`, `dfs_domain type=keyword_rankings`, `dfs_serp type=google_organic`, `dfs_domain type=competitors`, `dfs_domain type=intersection`, `dfs_domain type=rank_history`
- Backlinks: `dfs_backlinks type=summary`, `dfs_backlinks type=competitors`, `dfs_backlinks type=list`
- Engagement: `ga4_report type=top_pages`, `ga4_report type=traffic_sources`, `ga4_report type=custom`, `insights type=clarity`
- Lokal: `gbp_report type=performance`, `gbp_list entity=reviews`, `gbp_report type=search_keywords`, `gbp_report type=local_seo_audit`, `gbp_report type=local_rank`
- Umsetzen: `sc_submit_sitemap`, `gtm_create entity=tag`, `gbp_reply_review`, `gbp_update_profile setting=profile`, `gbp_list entity=categories / gbp_list entity=category_search / gbp_update_profile setting=categories`, `gbp_update_profile setting=hours`, `gbp_list entity=attributes / gbp_update_profile setting=attributes`, `strapi_update_entry action=fields`, `wp_update_post action=fields`

> **Parameter-Namen exakt treffen** (häufige Verwechsler): `dfs_domain type=keyword_rankings` → `domain` · `dfs_serp type=google_organic` → `keyword` · `dfs_onpage type=instant` → `url` · `dfs_backlinks type=summary`/`dfs_backlinks type=competitors` → `domain` · `dfs_backlinks type=list` → `target`.

## Verwandte Skills
`projekt-kontext` (Foundation, zuerst lesen) · `google-ads-audit` (bezahlte Suche / Ads) · `geo-audit` (KI-Sichtbarkeit + Schema-Tiefe — Schwester-Skill) · `wochenreport` · `tracking-check` (Tracking-Setup und -Fixes) · `web-content` (Plugin content-studio, Modus D: Seiten verbessern per Content-Refresh, falls installiert; `noindex`/Entfernen entscheidet `seo-audit` selbst)

## Referenzen
- `references/dach-seo.md` — hreflang-Matrix, Citation-Listen je Land, Pixel-Snippet-Details, AEO-DACH, AT/CH-Linter, Impressum/Datenschutz-Checkliste.
- `references/content-gap.md` — Competitor-Discovery-Kette, Snapshot-Schema fürs Wiederholungs-Diffing, Intent-Bucketing, Keyword-Difficulty via `dfs_keywords type=overview` (CPC + SERP-Besetzung als Sekundärsignal), Opportunity-Matrix, Fragen-Mining.
