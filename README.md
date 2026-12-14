# Honeyfield Marketplace

Öffentlicher Claude-Code-Plugin-Marketplace der Honeyfield GmbH. Bündelt die
Honeyfield-MCP-Server als einzeln installierbare Plugins über die
Honeyfield-Gateways (`mcp.honeyfield.at`, `mcp.ads.honeyfield.at`,
`mcp.honeyfield.at/rent2b`). (Interne Plugins liegen separat im privaten
`honeyfield-internal-marketplace`.)

## Installation

### Claude Code

```
/plugin marketplace add Honeyfield-Org/honeyfield-marketplace
/plugin install honeyfield-marketing-mcp@honeyfield-marketplace
/plugin install honeyfield-legal-mcp@honeyfield-marketplace
/plugin install rent2b-mcp@honeyfield-marketplace
```

Nach der Installation Claude Code neu starten; `/mcp` zeigt den Verbindungsstatus.

### Codex

```bash
codex plugin marketplace add Honeyfield-Org/honeyfield-marketplace
codex plugin add honeyfield-marketing-mcp@honeyfield-marketplace
codex plugin add honeyfield-legal-mcp@honeyfield-marketplace
codex plugin add rent2b-mcp@honeyfield-marketplace
```

Danach einen neuen Codex-Thread starten, damit die installierten Skills und
MCP-Tools in den Sitzungskontext aufgenommen werden.

## Plugins

| Plugin | MCP-Server | Endpoint |
|---|---|---|
| `honeyfield-marketing-mcp` | Marketing-Ops — Google Ads, GA4, Search Console, Google Business Profile, GTM, Clarity, DataForSEO (SEO-, Backlink-, OnPage-Crawl- & LLM-Sichtbarkeits-Daten), Bing Webmaster Tools, Microsoft Ads, LinkedIn/Meta/OpenAI Ads, lemlist, Strapi- & WordPress-CMS **+ Skills (Projekt-Kontext + Audits + Ad-Creative + Content-Strategie + Wochenreport)** | `https://mcp.ads.honeyfield.at/mcp` |
| `honeyfield-legal-mcp` | Legal — österreichisches Recht (RIS: Bundes-/Landesrecht, Judikatur, BGBl/LGBl, Gemeinderecht) und EU-Recht (EUR-Lex: Rechtsakte, Konsolidierungen, Zitate, EuGH) **+ Skills (Rechtsrecherche + Judikatur)** | `https://mcp.honeyfield.at/ris/mcp` + `https://mcp.honeyfield.at/eurlex/mcp` |
| `rent2b-mcp` | rent2b-Vermietungsverwaltung — Buchungen & Anfragen, Verfügbarkeit/Kalender, Preise & Staffelpreise (Langzeitrabatte), Artikel & Räume, Gäste, Statistiken; Login mit dem rent2b-Konto **+ interaktiver Launcher-Skill (`rent2b`)** | `https://mcp.honeyfield.at/rent2b/mcp` |

Jedes Plugin bündelt einen Themenbereich — so installiert man nur, was man
braucht. `honeyfield-marketing-mcp` bündelt die Marketing-Tools **und** die dazu
passenden Skills (Projekt-Kontext-Fundament + Audits + Ad-Creative +
Content-Strategie + Wochenreport); `honeyfield-legal-mcp` bündelt beide
Rechts-Server (RIS + EUR-Lex) **und** die Legal-Skills; `rent2b-mcp` bündelt
die rent2b-API (156 Tools) **und** den interaktiven Launcher-Skill — ein
Install, alles dabei.

Der vollständige Tool-Katalog (147 Tools über 15 Quellen, je Tool mit Quelle und
Read/Write-Kennzeichnung, dazu die MCP-Prompts des Servers; seit 12/2026 die
zusammengelegte Liste mit Wähler-Parametern, Details je Variante über `tool_hilfe`) steht in
[`plugins/honeyfield-marketing-mcp/references/tool-map.md`](plugins/honeyfield-marketing-mcp/references/tool-map.md)
— das ist die kanonische, modell-lesbare Referenz, die auch die Skills nutzen.
Der CI-Check `.github/scripts/check_tool_map.py` gleicht sie mit einem Schnappschuss
der Server-Registry ab (`.github/tool-registry/`).
Der rent2b-Tool-Katalog (156 Tools, Präfix `rent2b_`, je Tool mit Read/Write-Kennzeichnung)
steht analog in
[`plugins/rent2b-mcp/references/tool-map.md`](plugins/rent2b-mcp/references/tool-map.md).

## Skills (honeyfield-marketing-mcp)

| Skill | Zweck |
|---|---|
| `projekt-kontext` | Foundation-Skill — legt das Projekt-Kontext-Fundament eines Kunden (Markt, Marke, Ziele, rechtlicher Rahmen) an und pflegt es; alle anderen Skills lesen es zuerst, statt erneut zu fragen. Am Anfang eines Kunden-Projekts ausführen. |
| `seo-audit` | Datengetriebener, DACH-kalibrierter SEO-Audit (DE/AT/CH) — zieht echte Daten aus Search Console, DataForSEO, GA4, Clarity und Google Business Profile (inkl. seitenweitem Crawl, Keyword-Difficulty, Konkurrenz-Gap und Broken-Backlink-Liste), priorisiert Befunde nach Wirkung und kann behebbare Punkte direkt umsetzen. |
| `geo-audit` | GEO-/AEO-Audit — prüft, ob KI-Assistenten (ChatGPT, Claude, Gemini, Perplexity, Google AI Overviews) die Website lesen, fetchen und zitieren können (Crawlbarkeit, Rendering, Schema), und misst Cross-Engine-Sichtbarkeit (Mentions/Citations in LLM-Antworten, Share-of-Voice) automatisiert über die DataForSEO-AI-Optimization-API; DACH-kalibriert. |
| `google-ads-audit` | Google-Ads-Audit — Wasted Spend, verschwendete Suchbegriffe, Quality Score, Impression Share, Konto-Struktur; zieht echte Ads-Daten (+ GA4-Cross-Check) und kann nach Bestätigung direkt aufräumen. |
| `social-ads-audit` | Social-Ads-Audit (Meta/LinkedIn) — Pixel-/Signal-Gesundheit, Budget-Verteilung, Objective-/Struktur-Check, Creative-Fatigue, Audiences; zieht echte Konto-Daten (+ GA4-Cross-Check) und setzt Behebbares nach Dry-Run (`validate_only`) + Bestätigung um: pausieren, Budgets anpassen, neue Anzeigen als PAUSED/DRAFT. |
| `tracking-check` | Measurement-Audit — prüft die Integrität des Conversion-/Event-Trackings (GA4, GTM, Google Ads) end-to-end, stuft jeden Befund nach Beweiskraft (gemessen / nur konfiguriert / nicht prüfbar) und behebt Sicheres nach Bestätigung. DACH-Consent-Layer (Consent Mode v2, TDDDG). |
| `ad-creative` | Google-Ads-Copy-Generator — erstellt/iteriert Responsive Search Ads + Sitelinks daten-fundiert aus der Konto-Performance, hält die harten Zeichen-Limits gegen deutsche Komposita, prüft DACH-Werberecht (UWG/Preisangaben) und schreibt nach Bestätigung als pausierte Assets ins Konto. |
| `content-strategie` | Content-Strategie — findet und priorisiert Themen aus echten Suchdaten (GSC + DataForSEO) und liefert Content-Briefs (Query-Set, Gliederung, W-Fragen, interne Verlinkung, Belegpflicht-Hinweise). Read-only: schreibt keine Artikel und published nichts — die Umsetzung liegt beim Kunden. |
| `wochenreport` | Cross-Kanal-Report-Hub — zieht die Kern-KPIs aus allen verbundenen Kanälen (Google Ads, Meta/LinkedIn Ads, SEO, Local/GBP, GA4, AI-Sichtbarkeit) als Zeitraum-Vergleich (Woche-über-Woche / Monat-über-Monat); read-only, verweist bei Auffälligkeiten auf den passenden Audit. |

Trigger z.B.: „mach einen SEO-Audit für example.at", „GEO-Audit für …", „Google-Ads-Audit für …". Jeder Skill liest zuerst den `projekt-kontext`, falls vorhanden. Weitere Trigger: „warum performen meine Facebook-Ads nicht?" (`social-ads-audit`), „stimmt mein Conversion-Tracking?" (`tracking-check`), „schreib neue Anzeigen für Kampagne X" (`ad-creative`), „was sollen wir als Nächstes schreiben?" / „Content-Ideen für …" (`content-strategie`), „Wochenreport für Kunde Y" (`wochenreport`).

## Skills (honeyfield-legal-mcp)

| Skill | Zweck |
|---|---|
| `rechtsrecherche` | Norm-Recherche in österreichischem und EU-Recht — geltende Fassung prüfen, sauber zitieren (AZR/CELEX/ECLI), Rechtsstand-Check („hat sich X geändert?") und EU↔AT-Umsetzungs-Mapping. Beleg-Disziplin: jede zitierte Norm wird aus RIS/EUR-Lex abgerufen und mit Fassung/Stand ausgewiesen — nie aus Modellwissen zitiert. Read-only; keine Rechtsberatung. |
| `judikatur` | Rechtsprechungs-Recherche — Entscheidungen von OGH/VfGH/VwGH/BVwG/LVwG/DSB (RIS) und EuGH (EUR-Lex); unterscheidet Rechtssatz und Entscheidungstext und ordnet Treffer als Entscheidungslinien ein (ständige Rechtsprechung vs. Einzelfall). Read-only; keine Erfolgsprognosen. |

Trigger z.B.: „was sagt § 1295 ABGB?", „wie ist die Whistleblower-Richtlinie in Österreich umgesetzt?" (`rechtsrecherche`); „gibt es OGH-Rechtsprechung zu § 1319a ABGB?", „was hat der EuGH zu Schrems entschieden?" (`judikatur`).

## Skills (rent2b-mcp)

| Skill | Zweck |
|---|---|
| `rent2b` | Interaktiver Launcher-Hub für die rent2b-Vermietungsverwaltung — führt per Auswahlmenü zu Buchungen & Anfragen (inkl. Checklisten und Schadensmeldungen), Verfügbarkeit & Kalender (Blockierung, Zeitfenster), Preisen & Staffelpreisen (Langzeitrabatte), Artikeln & Räumen, Gästen und Statistik/Quick-Checks; Schreib-/destruktive Aktionen ausschließlich nach expliziter Bestätigung mit Vorher/Nachher-Zusammenfassung. |

Trigger z.B.: „/rent2b", „rent2b hub", „meine Buchungen", „zeig mir offene Anfragen", „lege einen Staffelpreis an", „wie ist meine Auslastung".

## Updates

Claude Code:

```
/plugin marketplace update honeyfield-marketplace
```

Codex:

```bash
codex plugin marketplace upgrade honeyfield-marketplace
codex plugin add honeyfield-marketing-mcp@honeyfield-marketplace
codex plugin add honeyfield-legal-mcp@honeyfield-marketplace
codex plugin add rent2b-mcp@honeyfield-marketplace
```

## Beitragen

1. Branch + PR gegen `main`. Die CI (`.github/workflows/validate.yml`, Check `validate`)
   prüft JSON-Manifeste, **Version-Sync** (`plugin.json` ↔ `marketplace.json`),
   **Skill-Frontmatter** (echter YAML-Parse, fängt den Anführungszeichen-Footgun) und
   `claude plugin validate`. Der Check ist als Required Status Check gesetzt: **rot = kein Merge**.
2. Neue Plugins: Ordner unter `plugins/<name>/` mit
   `.claude-plugin/plugin.json` und `.codex-plugin/plugin.json` anlegen und in
   `.claude-plugin/marketplace.json` sowie `.agents/plugins/marketplace.json`
   registrieren.
3. **Bei jeder inhaltlichen Änderung die Version erhöhen** — sonst erkennt der
   Org-Marketplace-Sync das Update nicht. Drei Felder synchron halten:
   `plugin.json` → `version`, der Plugin-Eintrag in `marketplace.json`
   (`plugins[].version`, **muss = `plugin.json`**) und die Katalog-`metadata.version`.
4. Sichtbar wird ein Skill in Claude Web erst **nach dem Merge nach `main`** — der
   Sync zieht von `main`, nicht vom Feature-Branch.

## Troubleshooting

| Problem | Lösung |
|---|---|
| `marketplace add` schlägt fehl | GitHub-Auth prüfen (`gh auth status` / SSH-Key) |
| MCP-Tools fehlen nach Install | Claude Code neu starten; `/mcp` zeigt den Verbindungsstatus |
| Gateway nicht erreichbar | `curl -I https://mcp.honeyfield.at/eurlex/mcp`, `https://mcp.ads.honeyfield.at/mcp` bzw. `https://mcp.honeyfield.at/rent2b/mcp` prüfen |
| Plugin-Update / neuer Skill kommt nicht an | Erstens: Version in `plugin.json` **und** `marketplace.json` (Plugin-Eintrag + `metadata.version`) erhöht? Zweitens: Änderung nach `main` gemerged? Der Sync (auch Org-Auto-Sync in Claude Web) zieht von `main`, nicht vom Feature-Branch. Dann `/plugin marketplace update honeyfield-marketplace` und neu starten. |
