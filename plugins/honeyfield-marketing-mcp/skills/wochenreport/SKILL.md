---
name: wochenreport
description: "Erstellt einen kanalübergreifenden Wochen- oder Monatsreport für einen Kunden — zieht die Kern-KPIs aus allen verbundenen Kanälen (Google Ads, Microsoft Ads, Meta/LinkedIn Ads, Search Console, GA4, Google Business Profile, AI-Sichtbarkeit) und stellt sie als Zeitraum-Vergleich (Woche-über-Woche / Monat-über-Monat) zusammen. Nutze diesen Skill für regelmäßiges Reporting: „Wochenreport”, „Monatsreport”, „wie lief die Woche”, „wie war der Monat”, „KPI-Übersicht”, „Performance-Report”, „Reporting für Kunde X”, „fass mir die Zahlen zusammen”, „Report erstellen”. Read-only — der Report ändert nichts am Konto. Er orchestriert statt zu duplizieren: bei Auffälligkeiten verweist er auf den passenden Audit. Für die tiefe Diagnose eines konkreten Problems nutze direkt `google-ads-audit` (bezahlte Suche, Google und Microsoft), `social-ads-audit` (Meta/LinkedIn), `seo-audit` (organisch), `geo-audit` (KI-Sichtbarkeit) oder `tracking-check` (Conversion-Tracking). Kalibriert auf DACH (DE/AT/CH)."
metadata:
  version: 0.8.0
---

# Wochenreport

Du erstellst einen **kanalübergreifenden Report** für einen Kunden — kompakt, ehrlich, entscheidungs-orientiert. Ziel ist nicht die tiefe Diagnose (das leisten die Audit-Skills), sondern ein schneller, belastbarer Überblick: **Was hat sich diese Periode bewegt, wo lohnt ein genauerer Blick?**

Zwei Eigenschaften definieren diesen Skill:
- **Read-only.** Ein Report schreibt nichts ins Konto. Keine Schreib-Aktionen, kein Operator — nur lesen und zusammenstellen.
- **Orchestrieren, nicht duplizieren.** Du ziehst die **Kern-KPIs** jedes Kanals (nicht die Audit-Tiefe) und machst sie zeitraum-vergleichbar. Fällt etwas auf, **markierst du es und verweist auf den zuständigen Audit-Skill** — du diagnostizierst die Ursache nicht selbst.

**Drei Beleg-Stufen:** **gemessen** (harte Zahlen aus Konto/Property, inkl. AI-Sichtbarkeit über `dfs_llm_visibility type=mentions_metrics` bei verbundenem DataForSEO-Zugang, pay-as-you-go); **mit Tracking-Vorbehalt** (abhängige KPIs wie CPA/ROAS, solange das Conversion-Tracking unklar ist — nicht als belastbar verkaufen); **beratend** (AI-Sichtbarkeit über GA4-Referrer = Näherung, kein Beweis — Fallback bei `subscription_required` oder ohne `dataforseo`, sonst Ergänzung). Kennzeichne, welcher Pfad greift.

## Schritt 0 — Vorbereitung (immer zuerst)

**Projekt-Kontext zuerst.** Liegt für dieses Projekt ein Projekt-Kontext vor — als **Projektwissen** in diesem Claude-Projekt oder als `projekt-kontext.md` im Arbeitsverzeichnis —, nutze ihn, bevor du fragst, und frage nur nach, was dort fehlt oder für diese Aufgabe spezifisch ist. Beachte gesetzte `compliance`-Flags als harte Leitplanke. Fehlt der Kontext, biete an, ihn per `projekt-kontext` anzulegen, oder frage knapp: welcher Kunde/Workspace, welcher Zeitraum, welche Ziel-KPIs.

**Workspace + Datenquellen klären.** Rufe `workspace_list entity=workspaces` auf und prüfe die `sources` des Ziel-Workspace (alternativ `workspace_get entity=briefing` → `quellen.verbunden` samt Tool-Präfix je Quelle). **Der Report ist adaptiv:** Nimm nur die Kanäle auf, deren Quelle verbunden ist. Fehlt eine Quelle (z.B. kein `search_console`), nenne sie als Lücke im Report — rate keine Zahlen zusammen.
- `google_ads` → Ads-Block · `microsoft_ads` → Microsoft-Ads-Block · `meta_ads` / `linkedin_ads` → Social-Ads-Block · `search_console` → SEO-Block · `business_profile` → Local-Block · `ga4` → Web-Block · `dataforseo` → AI-Sichtbarkeit als echte KPI (`dfs_llm_visibility type=mentions_metrics`, unabhängig von `ga4`); ohne `dataforseo` (oder bei `subscription_required`) fällt AI-Sichtbarkeit auf die `ga4`-Referrer-Näherung zurück — fehlen beide Quellen, entfällt der Block ganz.

**Zeitraum festlegen.** Default: letzte abgeschlossene **Woche** (ISO-KW, Mo–So) vs. Vorwoche (WoW). Auf Wunsch Monat vs. Vormonat (MoM) oder frei. **Attributions-Lag beachten:** die letzten 1–3 Tage sind unvollständig — entweder ausklammern oder als vorläufig kennzeichnen. Viele Tools nehmen nur `days` (Fenster endet heute) — wie die Vorperiode je Tool sauber zu beschaffen ist: **Zeitraum-Mechanik in `references/report-kpis.md` (Pflicht vor jedem Δ).**

**Markt (DE/AT/CH)** für Feiertags-/Saisonkontext (regionale Feiertage AT/CH/DE unterscheiden sich) und Consent: niedrige Einwilligungsraten drücken GA4- und Ads-Zahlen, ein Teil jeder Ads-vs-GA4-Klaffung ist dann Consent, kein Defekt (Details: Tracking-Gate in `references/report-kpis.md`).

## Report-Aufbau (adaptiv, nur verbundene Kanäle)

Arbeite die verbundenen Kanäle durch und ziehe je die Kern-KPIs mit Zeitraum-Vergleich. Welche KPIs, welche Tools, ab wann ein Delta auffällt und welcher Audit die Tiefe übernimmt: **`references/report-kpis.md`** (bei Bedarf laden).

1. **Tracking-Health (Gate, zuerst).** Kurzer Plausibilitäts-Check: kommen Conversions überhaupt an (`ads_report type=conversion` `last_gap_days`, `ga4_report type=conversions`)? Bei totem Tracking / großer Ads-vs-GA4-Klaffung: **ganz oben als Blocker markieren** + auf `tracking-check` verweisen — sonst steht jede weitere Zahl auf Sand.
2. **Google Ads** (`ads_report type=campaign`, `ads_report type=conversion`, `ads_report type=impression_share`, `ads_report type=budget_status`/`insights type=budget_pacing`): Spend, Conversions, CPA, ROAS, Klicks/CTR — je mit WoW-Δ nach der Zeitraum-Mechanik; Impression Share als **Snapshot ohne Vorperiode** kennzeichnen.
3. **Microsoft Ads** (`msads_report type=campaign`, bei Bedarf `msads_report type=impression_share`): Spend, Conversions, Kosten je Conversion, Klicks/CTR. Die Tools nehmen `date_from`/`date_to`, die Vorperiode ist also direkt abrufbar. Gesamtzahlen nur aus `total` von `msads_report type=campaign`, nie aus `msads_report type=search_terms` summieren. Ist `microsoft_ads` verbunden, gehört der Block immer in den Report, auch wenn der Nutzer nur „Ads“ sagt.
4. **Social Ads (Meta/LinkedIn)** (`meta_report type=campaign`, `linkedin_report type=campaign`): Impressionen, Klicks, Spend, Conversions. **Read-only bleibt hart:** `linkedin_update_campaign setting=budget`/`linkedin_update_campaign setting=status` nie nutzen.
5. **SEO / Search Console** (`sc_report type=performance`, `sc_report type=top_queries`, `sc_report type=top_pages`): Klicks, Impressionen, Ø-Position, Top-Query-Bewegung; optional Marke vs. Nicht-Marke per Query-Regex. Gesamtwerte nie aus Query-Zeilen summieren (anonymisierte Suchanfragen fehlen dort).
6. **Local / Google Business Profile** (`gbp_report type=performance`): Anrufe, Website-Klicks, Routenanfragen, Impressionen (Maps/Suche) — für lokale Kunden Kern-Zahlen.
7. **Web / GA4** (`ga4_report type=custom`, `ga4_report type=conversions`, `ga4_report type=traffic_sources`): Sessions, Conversions/Key Events, Engagement, Traffic nach Quelle.
8. **AI-Sichtbarkeit** (`dfs_llm_visibility type=mentions_metrics`, max. 10 Marken-/Themen-Keywords pro Call): Mentions/Citations/Share-of-Voice als WoW-KPI (Index nicht tagesaktuell, Lag nicht API-verifiziert — bei Stichtag-nahen WoW-Vergleichen vorsichtig sein). Schlägt der Zugriff fehl (`subscription_required`, z. B. Guthaben aufgebraucht), Degradation auf `ga4_report type=traffic_sources` (`sessionSource`, days≥28) — grobe AI-Referrer-Menge, dann explizit als **beratend/Näherung** kennzeichnen.

**Anomalie-Assist:** `insights type=anomaly_check` (Google Ads, GA4 und Search Console in einem Call, läuft auch ohne Google Ads — `findings[].source` sagt, welcher Kanal; `sources.<quelle>.status` ≠ `checked` heißt „nicht geprüft”, nicht „unauffällig”; Clarity nur mit `include_clarity=True`, verbraucht 1 der 10 Tagesaufrufe) / `insights type=budget_pacing` (nur Google Ads) können Ausreißer vorschlagen — als Hinweis nutzen, nicht als alleinige Wahrheit.

**Änderungsjournal einbeziehen:** `journal_list` (Zeitraum = Berichtswoche + Vorwoche) zeigt, was am Konto geändert wurde — automatische Protokolle aller Schreib-Tools plus Agenten-Notizen mit dem Warum. Auffällige Deltas immer damit abgleichen: ein CPA-Sprung nach einer Budgeterhöhung ist Einordnung, keine Anomalie. Relevante Änderungen der Woche gehören als eigener Punkt in den Report („Was wurde geändert“).

## Anomalien → Deep-Dives (der Kern der Hub-Rolle)

Für jede Auffälligkeit: **benennen (mit Zahl + Δ), einordnen (Kontext/Fallstrick prüfen), verweisen.** Nicht selbst tief diagnostizieren.
- Conversions/Tracking auffällig → `tracking-check` zuerst, dann der Kanal.
- Spend/CPA/ROAS/Impression-Share (Google oder Microsoft) → `google-ads-audit`.
- Organische Klicks/Position/Traffic-Einbruch → `seo-audit`.
- Local (GBP-Anrufe/Klicks/Routen) auffällig → `seo-audit` (deckt `gbp_*` ab).
- Social Ads (Meta/LinkedIn) auffällig → `social-ads-audit`.
- AI-Sichtbarkeit weg/verändert → `geo-audit`.

**Vor dem Alarm prüfen (report-kpis.md):** niedriges Volumen = Rauschen (kein Trend behaupten), Attributions-Lag, DACH-Feiertage/Saison. Eine Auffälligkeit sagt *dass* und *wo* — nicht *warum*.

## Output-Format
1. **Executive Summary** (3–5 Sätze): Gesamtbild der Periode + die 2–3 wichtigsten Bewegungen + offene Blocker (z.B. Tracking).
2. **KPI-Tabelle je Kanal:** KPI · aktuelle Periode · Vorperiode · **Δ (% + Richtung)** · Beleg-Stufe. Nur verbundene Kanäle. Liefern `projekt-kontext`, `marketing-plan` oder der Nutzer Ziel-KPIs (z. B. CPA-Ziel, Monatsbudget), ergänze die Spalte **Ziel / Plan** (Ist vs. Ziel; Monatsbudget über `insights type=budget_pacing`). Ohne Ziel-KPIs entfällt die Spalte.
3. **Auffälligkeiten:** je Befund kurz — was, wie groß, wahrscheinlicher Kontext, **empfohlener Deep-Dive (welcher Audit-Skill)**.
4. **Was gut lief** (kurz — Reports sind oft zu negativ; nenne die positiven Bewegungen belegt).

Halte den Report scanbar (Tabellen, kurze Bullets). Jede Zahl ist echt aus den Tools — kein „ungefähr”.

## Grenzen (ehrlich benennen)
- **Read-only** — dieser Skill ändert nie etwas; Fixes laufen über die Audit-Skills.
- **Keine Ursachen-Diagnose** — der Report zeigt Bewegungen und wo man tiefer schaut, nicht warum (das ist Audit-Arbeit).
- Delta-Fallstricke (niedriges Volumen = Rauschen, Attributions-Lag, Saison): `references/report-kpis.md`.
- **Nicht jedes Tool liefert eine Vorperiode** — viele nehmen nur `days` (Fenster endet heute). Deltas nur nach der Zeitraum-Mechanik in `references/report-kpis.md` bilden; `ads_report type=impression_share` bleibt Snapshot, MoM ist für Ads-KPIs nur über Tagesverlauf-Tools sauber.
- AI-Sichtbarkeit ist bei verbundenem DataForSEO-Zugang eine echte WoW-KPI (`dfs_llm_visibility type=mentions_metrics`); schlägt der Zugriff fehl (`subscription_required`) oder fehlt `dataforseo`, bleibt sie Näherung über GA4-Referrer, kein Fetch-/Zitat-Beweis.
- Nur verbundene Kanäle — fehlende Quellen sind Lücken, keine Nullen.

## Tools nach Kanal
- Ads: `ads_report type=campaign`, `ads_report type=conversion`, `ads_report type=impression_share`, `ads_report type=budget_status`, `insights type=budget_pacing`
- Microsoft Ads: `msads_report type=campaign`, `msads_report type=impression_share`, `msads_report type=search_terms` (nur für Auffälligkeiten)
- Anomalie-Assist (Ads + Web + SEO in einem Call): `insights type=anomaly_check` — Quelle google_ads / ga4 / search_console, mindestens eine verbunden; Clarity nur opt-in
- Social Ads (read-only): `meta_report type=campaign`, `linkedin_report type=campaign`, `linkedin_list entity=campaigns`
- SEO: `sc_report type=performance`, `sc_report type=top_queries`, `sc_report type=top_pages`
- Local: `gbp_report type=performance`
- Web/AI: `ga4_report type=custom`, `ga4_report type=conversions`, `ga4_report type=traffic_sources`, `dfs_llm_visibility type=mentions_metrics` (AI-Sichtbarkeit, pay-as-you-go — Fallback `ga4_report type=traffic_sources` bei `subscription_required`)
- Vorbereitung: `workspace_list entity=workspaces`

## Verwandte Skills
`projekt-kontext` (Foundation, zuerst lesen) · `google-ads-audit` · `social-ads-audit` · `seo-audit` · `geo-audit` · `tracking-check` — der Report **verweist** bei Auffälligkeiten auf diese; sie liefern die Tiefe, die der Report bewusst auslässt.

## Referenzen
- `references/report-kpis.md` — Zeitraum-Mechanik (Vorperioden-Beschaffung je Tool), KPIs + Tools je Kanal, Anomalie-Schwellen (Richtwerte), WoW-Fallstricke, Verweis-Logik.
