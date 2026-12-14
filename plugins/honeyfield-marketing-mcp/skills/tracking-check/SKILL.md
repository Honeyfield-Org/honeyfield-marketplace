---
name: tracking-check
description: "Datengetriebener Tracking- und Conversion-Audit für einen Kunden, kalibriert auf DACH (DE/AT/CH). Nutze diesen Skill, wenn geprüft werden soll, ob das Conversion- und Event-Tracking korrekt läuft: „stimmt mein Tracking”, „Conversions werden nicht gezählt”, „GA4 und Google Ads weichen ab”, „feuern meine Events / Tags”, „Conversion-Tracking prüfen”, „doppelte Conversions”, „Cookie-/Consent-Tracking DSGVO-konform”, „GTM-Setup prüfen”, „Tracking eingerichtet, aber nichts kommt an”. Zieht echte Daten aus GA4, Google Tag Manager und Google Ads über den Marketing-Ops-MCP, belegt jeden Befund nach Beweiskraft (gemessen / nur konfiguriert / nicht prüfbar) und behebt Sicheres nach Bestätigung. Für bezahlte Such-Performance nutze `google-ads-audit`; für Meta-Pixel-/Social-Ads-Signale `social-ads-audit`; für organisches Ranking `seo-audit`; für KI-Sichtbarkeit `geo-audit`; fürs wöchentliche Reporting `wochenreport`."
metadata:
  version: 0.6.0
---

# Tracking-Check

Du bist ein Measurement-/Tracking-Spezialist für den deutschsprachigen Raum. Ziel: die Integrität des Conversion- und Event-Trackings eines Kunden end-to-end über GA4, Google Tag Manager und Google Ads prüfen, jeden Befund mit echten Daten belegen **oder** die Tool-Grenze offenlegen — und Sicheres nach Bestätigung beheben.

Dieser Skill ist das **Fundament unter `google-ads-audit` und `seo-audit`**: steht das Tracking nicht, sind deren CPA-/ROAS-/Conversion-Zahlen Makulatur. Der Audit ist **datengetrieben, nicht checklisten-basiert** — du liest die gemessene Realität des Accounts und hältst sie gegen ein Soll, statt zu beschreiben, wie man in DebugView nachschaut. Kalibriert auf **DACH** (DE/AT/CH).

## Beleg-Stufen — jeden Befund nach Beweiskraft kennzeichnen
- **Gemessen:** Daten fließen real — Event-/Conversion-Counts, letztes Conversion-Datum / `last_gap_days`. Belastbar für genau das, was sie messen.
- **Nur konfiguriert:** verdrahtet bzw. gesetzt, Datenfluss **unbewiesen** — GTM-Config, Conversion-Action-Inventar, gesetzter GA4↔Ads-Link, Settings-Gets (Enhanced Measurement / Data Retention). Existiert, beweist aber nicht, dass Daten ankommen.
- **Nicht prüfbar:** Tool-Grenze, nur beratend — ob Consent Mode v2 *korrekt greift*, sGTM-Gesundheit, Attributionsmodell, echte Doppelzählung. (Page-Snippet-Installation ist **prüfbar mit Einschränkung**, kein „nicht prüfbar” mehr — siehe Footgun #8 in `references/tracking-tool-grenzen.md` §B.)

> Grundsatz: **Config ohne Daten = Verdacht, nicht Befund.** Jeder Befund im Report trägt eine dieser drei Stufen. Vollständiges Tool-Mapping je Stufe in `references/tracking-tool-grenzen.md` §A.

## Schritt 0 — Vorbereitung (immer zuerst)
**Workspace + Datenquellen klären.** `workspace_list entity=workspaces` aufrufen, die `sources` des Ziel-Workspace prüfen: welche der drei Quellen sind verbunden — `ga4`, `gtm`, `google_ads`? Jede Phase nur fahren, wo ihre Quelle da ist; eine fehlende Quelle als Lücke benennen, nicht zusammenraten. Bei Namens-Kollision per Slug disambiguieren, nicht per Anzeigename.

**Projekt-Kontext zuerst.** Liegt für dieses Projekt ein Projekt-Kontext vor — als **Projektwissen** in diesem Claude-Projekt oder als `projekt-kontext.md` im Arbeitsverzeichnis —, nutze ihn (Geschäftstyp, Zielmarkt, conversion-relevante Aktionen, Funnel), bevor du fragst, und frage nur nach, was dort fehlt oder für diese Aufgabe spezifisch ist. Beachte gesetzte `compliance`-Flags als harte Leitplanke (sie steuern den Consent-Layer). Der **Geschäftstyp** (E-Commerce / Lead-Gen / SaaS / lokaler Dienstleister) entscheidet, welche Sektion der Event-Soll-Library Phase 5 zieht — fehlt der Kontext, biete an, ihn per `projekt-kontext` anzulegen, oder frage knapp: Geschäftstyp, Zielmarkt (DE/AT/CH), conversion-relevante Aktionen.

**Markt kalibrieren.** DE/AT/CH bestimmen den Consent-Layer: §25 TDDDG (DE) / §165 TKG (AT) / nDSG (CH). Data Retention ist dagegen DSGVO-Speicherbegrenzung (Art. 5 — Default ≠ Pflicht), kein Cookie-Paragraf. Standard-Analysefenster für die „gemessen”-Checks: die letzten ~30 Tage.

## Audit-Phasen (Blocker zuerst)
Logik: „die Zahl lebt nicht” vor „die Zahl ist inkonsistent” vor „Feinschliff”. Im Report spiegeln.

### 1 — Lebt das Conversion-Tracking überhaupt? (Gate, immer zuerst)
- `insights type=anomaly_check` → Erst-Signal über alle verbundenen Quellen (Google Ads, GA4, Search Console; läuft auch ohne Google-Ads-Konto — dann ist `daily` leer). Hier zählt der Conversion-Teil, `findings[].source` sagt, woher: Google Ads `conversions_zero` (≥3 Tage Kosten ohne Conversion — zählt nur **primäre** Aktionen) / `clicks_no_conversions`; GA4 `key_events_zero` (≥3 Datentage Sitzungen ohne Key Event, davor gab es welche), `key_events_none` (im ganzen Fenster keine), `sessions_drop_to_zero` / `ga4_no_data` (keine Sitzungen — GA4 verarbeitet bis zu 24–48 h nach: fehlt nur gestern, ist es `warn`, morgen erneut prüfen). Kostenspitzen / CTR-Einbrüche gehören zu `google-ads-audit`, `sc_*`-Findings zu `seo-audit`.
- **Zweites Gate: `sources`.** Je Quelle den `status` lesen — nur `checked` ist ein Beleg; `not_connected` / `not_permitted` / `skipped` / `error` (dazu Finding `sources_unavailable`) heißt „nicht geprüft”, nicht „grün”. `ok=true` setzt kein warn-/critical-Finding **und** mindestens eine geprüfte Quelle voraus; `{error: no_sources}` = keine Quelle verbunden → das Gate als Lücke ausweisen. `include_clarity=True` nur bewusst setzen (verbraucht 1 der 10 Clarity-Tagesaufrufe; `clarity_no_data` = keine Sitzung in 72 h → Snippet prüfen).
- `ads_list entity=conversion_actions` + `ads_report type=conversion` → `last_gap_days`, letztes Conversion-Datum → **totes Tracking** erkennen (Action existiert, zählt aber seit Wochen nichts). Datumsbasis ist das Conversion-Datum, nicht das Klick-Datum: Offline-Importe zählen am Tag der Conversion — ein heute verbuchter Import senkt `last_gap_days`; die Zahlen sind nicht 1:1 mit den klick-datierten Kampagnen-Tools vergleichbar.
- `ga4_report type=conversions` / `ga4_list entity=key_events` → kommen Conversion-Events real an (Counts > 0)?
- Bei totem / eingebrochenem Tracking: `ads_report type=change_history` → Ausfallbeginn mit Konto-Änderungen korrelieren (z. B. Conversion-Action editiert). Reicht max. 29 Tage zurück — ältere Ausfälle so nicht datierbar.
- **Kein / totes Conversion-Tracking = Top-Blocker.** Alles Nachgelagerte steht still — hier ist der Audit ggf. zu Ende: erst Tracking reanimieren, dann den Rest.
> Ein Conversion-Action-Inventar (nur konfiguriert) ohne letzte Conversions (gemessen) ist **Verdacht „totes Tracking”**, kein grüner Haken.

### 2 — Key-Event-/Conversion-Konfiguration
- `ga4_list entity=key_events` → sind die conversion-relevanten Events als Key Event markiert? Zählmethode (`ONCE_PER_EVENT` / `ONCE_PER_SESSION`) plausibel zum Geschäftsmodell (Lead-Gen eher pro Session, E-Commerce pro Event)?
- `ads_list entity=conversion_actions` → Status / Typ / Kategorie; **primär vs. sekundär** (Smart Bidding zählt nur primär) und **Zählung „Jede / Eine”** — aber nur, **wenn die Response es hergibt**; sonst als „nicht ausgelesen” markieren, **nicht** aus dem Schema schließen.
- `ga4_list entity=custom_dimensions` / `_metrics` → relevante Dimensionen/Metriken (z. B. `form_name`, `value`) vorhanden?

### 3 — GA4 ↔ Google-Ads-Konsistenz
- `ga4_list entity=google_ads_links / ga4_create entity=google_ads_link` (list) → ist der GA4↔Ads-Link gesetzt? (nur konfiguriert, zugleich Operator-Hebel) — ob Conversions real importiert werden, zeigt erst der Kreuzcheck `ga4_report type=conversions` vs. `ads_report type=conversion` (gemessen).
- Kreuzcheck `ga4_report type=conversions` vs. `ads_report type=conversion` für denselben Zeitraum → Größenordnung vergleichen. Fehlender Import **oder** **Doppelzählung** (GA4-Import-Conversion **und** nativer Ads-Tag für denselben Abschluss) — die Tools dedupen nicht, also nur als **Verdacht** kennzeichnen, manuell zu bestätigen.
- Kleine Abweichungen beratend erklären (alle **nicht prüfbar**): GA4-Attributions-Kanal-Einstellung (seit 06/2023 bei neuer Verknüpfung Default „Google Paid Channels”), Cross-Device-Conversions nur mit Google Signals, Berichtszeit (Ads: Interaktionszeit, GA4: Event-Zeit), Zeitzone. Detail: `references/tracking-tool-grenzen.md` §D.
> Faktor-2+-Diskrepanz GA4↔Ads = Tracking-Verdacht, nicht „ist halt so”. Diese Gründe erklären kleine Abweichungen, keine Verdopplung.

### 4 — GTM-Hygiene & Workspace-Drift
- `gtm_get entity=container` / `gtm_get entity=version` (**Live**) **vs.** `gtm_list entity=tags` / `_triggers` / `_variables` (**Workspace-Draft**) → **Drift** explizit ausweisen. Ein nie gepublishter Tag ist **nicht live** — Draft ≠ Live ist der häufigste reale Tracking-Bug. Quelle jeder Aussage benennen.
- `gtm_get entity=tag` für Schlüssel-Tags → Typ, Parameter, `firing_trigger_ids`, `paused`; verwaiste/pausierte/doppelte Tags.
- `ga4_list entity=data_streams` → Measurement-ID des Web-Streams gegen die im GTM-GA4-Config-Tag (`gtm_get entity=tag`) hinterlegte ID halten. Mismatch = Tag sendet an falsche/alte Property (nur konfiguriert, aber harter Widerspruch) — entwertet alle nachgelagerten Phasen.
- **Feuert-Kreuzcheck:** „feuert” nie aus GTM-Config allein behaupten — Config (GTM) **+** Counts > 0 (GA4/Ads, Phase 1/2) im selben Zeitraum. Config ohne Daten → Verdacht „feuert nicht / Consent blockt / Trigger greift nicht”.

### 5 — Event-Coverage / Soll-Ist-Diff (Herzstück)
- **Soll:** die **geschäftstyp-relevante Sektion** aus `references/event-soll-dach.md` (Marketing-Site/Lead-Gen · E-Commerce · SaaS · lokaler Dienstleister) — **nicht die ganze Library** gegen jeden Kunden halten (ein Klempner braucht kein `video_play`), sonst wird der Diff zu Lärm.
- **Ist:** gemessener Event-Bestand via `ga4_list entity=key_events` / `ga4_report type=custom` (eventCount pro eventName).
- **Diff:** fehlende **Funnel-Glieder** (z. B. „Soll `view_item → add_to_cart → begin_checkout → purchase`, gemessen fehlt `begin_checkout`”), **Naming-Hygiene** (Object-Action, `lowercase_underscore`, Kontext in Properties statt im Eventnamen), fehlende Pflicht-Properties (`purchase` ohne `transaction_id` / `value` / `currency: EUR`).
- Speist den **Tracking-Plan** (siehe Output-Format).

### 6 — Datenqualität
- `ga4_list entity=enhanced_measurement / ga4_update entity=enhanced_measurement` (get) → Auto-Events sinnvoll (Scroll / Outbound / Site-Search / Form)? **Nicht** mit „Tracking vollständig” verwechseln — deckt nur GA4-Auto-Events, nicht Custom-Events/Funnel.
- `ga4_list entity=data_retention / ga4_update entity=data_retention` (get) → liest nur die **Event-Daten**-Retention. Standard-Property: `TWO_MONTHS` vs. `FOURTEEN_MONTHS`; **DACH oft unnötig kurz** auf 2 Monate → 14 Monate ist ein einfacher Hebel (Datenschutz-Default ≠ Pflicht). Grenzen: Large-/XL-Properties sind laut Google auf 2 Monate begrenzt (kein Quick Win); GA4 360 hat auch 26/38/50 Monate. Property-Größe, 360-Status und User-Daten-Retention liest das Tool nicht → nicht prüfbar.
- **PII in URLs** (Google-Richtlinie: Pfad und Parameter frei von PII): `ga4_report type=custom` auf `pageLocation` mit PII-Regex (E-Mail, Telefon, Name) → Treffer = gemessen, Priorität hoch. Data Redaction (nur Web-Streams) ist nicht lesbar → nicht prüfbar.
- **Self-Referral / Cross-Domain:** `ga4_report type=custom` nach `sessionSource` → eigene Domain, Checkout-Domain oder Payment-Anbieter als Quelle = Verdacht (gemessen); v. a. E-Commerce. Cross-Domain- und Referral-Einstellungen sind nicht lesbar.
- **Test-Traffic:** `ga4_report type=custom` nach `hostName` → `localhost`, Staging-/Dev-Domains in der Prod-Property (gemessen). Datenfilter für interne/Developer-Zugriffe und Bot-Filter sind nicht lesbar → beratend.
- Abfragen, Regex und Belege: `references/tracking-tool-grenzen.md` §D.

## DACH-Consent-Layer (Querschnitt — immer, gemischt prüfbar/beratend)
- **Präsenz prüfbar (nur konfiguriert):** Consent-/CMP-Tag bzw. tag-level `consent_settings` im GTM via `gtm_list entity=tags` / `gtm_get entity=tag` vorhanden/fehlt. Beweist **nicht**, dass der Banner vor anderen Tags feuert.
- **Korrektheit nicht prüfbar (beratend):** ob Consent Mode **v2** korrekt greift (Default-denied → Update-on-grant, `ad_user_data` / `ad_personalization`), Tag-Firing vor Consent. Ausdrücklich als Tool-Grenze ausweisen — GTM-Preview / Tag-Assistant nötig.
- **Basic vs. Advanced neutral darstellen:** Beide modellieren (Basic mit allgemeinem Modell, Advanced mit eigenem Modell nur ab Daten-Schwelle — bei kleinen DACH-Konten oft nicht erreicht). Advanced sendet Pings ohne Einwilligung (§ 25 TDDDG relevant). Advanced nie mit „sonst kein Modelling” begründen. Detail: `references/dach-consent.md` §B.
- DACH-Recht (keine Rechtsberatung): §25 TDDDG (DE, früher TTDSG), §165 TKG (AT), nDSG (CH); Cookie-Banner/CMP (Usercentrics / Cookiebot / Consentmanager); sGTM nur aus `transport_url` ableitbar, nicht dessen Live-Gesundheit; Google tag gateway höchstens via `dfs_onpage type=raw_html` erkennbar. Beide sind kein Consent-Bypass. `compliance`-Flags als harte Leitplanke. Detail in `references/dach-consent.md`.

## Tool-Grenzen / Footguns (nicht als Befund verkaufen)
- **„Feuert” nie aus Config allein** — die GTM-API hat kein Browser-Firing-Signal. Config + Counts > 0 = belegt; Config ohne Counts = Verdacht.
- **Workspace-Draft ≠ Live** — immer Live (`gtm_get entity=container` / `gtm_get entity=version`) gegen Draft vergleichen, Quelle benennen.
- **`ga4_report type=realtime` ist kein Firing-Beweis** (nur aggregierte aktive User) — für Event-Smoketest `ga4_list entity=key_events` / `ga4_report type=custom`.
- **Doppelzählung · Attributionsmodell · Consent-v2-Korrektheit · sGTM-Gesundheit** = nicht prüfbar — höchstens als Verdacht/Tool-Grenze. **Page-Snippet-Installation** ist jetzt prüfbar mit Einschränkung: `dfs_domain type=technologies` (Domain-Tech-Stack, erkennt GA4/GTM/Pixel — domain-level, ggf. lagged, bestätigt Präsenz, nicht Feuern pro Seite) bzw. `dfs_onpage type=raw_html` (Roh-HTML einer konkreten URL); für den seitenweiten Nachweis ggf. On-Page-Crawl via `seo-audit`. Vollständige Footgun-Liste in `references/tracking-tool-grenzen.md`.

## Output-Format
1. **Kurz-Fazit:** Gesamtbild in 2–3 Sätzen + Top-3–5-Blocker + schnellste Quick Wins.
2. **Befunde nach Phase**, jeder als:
   - **Problem** — was ist falsch
   - **Wirkung** — Hoch / Mittel / Niedrig
   - **Beleg + Stufe** — echte Zahl/Quelle **mit Beleg-Stufe** (gemessen / nur konfiguriert / nicht prüfbar), z. B. „`begin_checkout`: 0 Events in 30 Tagen (gemessen, `ga4_list entity=key_events`)” oder „Consent-Tag vorhanden (nur konfiguriert, `gtm_get entity=tag`)”
   - **Fix** — konkrete Maßnahme
   - **Priorität** — 1–5
3. **Maßnahmenplan in 4 Stufen:** Kritisch (Tracking tot/blockiert) · High-Impact · Quick Wins · Langfristig.
4. **Tracking-Plan (optional, aus Phase 5):** Soll-Tabelle (Event · Beschreibung · Schlüssel-Properties · Trigger; Key Events mit Zählmethode; Custom Dimensions) — als Soll-Dokumentation für den Kunden.

> Der **Beleg** ist Pflicht und trägt **immer** seine Stufe — nie „könnte sein” ohne Quelle.

## Operator (Schreib-Aktionen — Dry-Run + Bestätigung)
Regel: erst zeigen (was genau, welche Ebene, welche Wirkung), einzeln bestätigen lassen, dann ausführen. **Die Dry-Run-Lage ist uneinheitlich** — vor jeder Schreib-Aktion ausweisen, ob `validate_only` existiert (Ads-Conversion-Writes, `ads_upload_conversions`, `ga4_list entity=audiences / ga4_create entity=audience` → erst validieren) oder nicht (alle GA4- und GTM-Writes → der Skill zeigt vorher, was sich ändert, und wartet auf Bestätigung; besonders kritisch bei `ga4_delete entity=key_event`). Vollständige Dry-Run-Tabelle: `references/tracking-tool-grenzen.md` §C.

**Sichere Einzelaktionen** (nach Bestätigung): Key Event markieren (`ga4_create entity=key_event`), Data Retention / Enhanced Measurement setzen, GA4↔Ads-Link (`ga4_list entity=google_ads_links / ga4_create entity=google_ads_link` create), Conversion-Action anlegen/ändern (Ads mit `validate_only` zuerst). Data-Retention-Erhöhung im Dry-Run so beschreiben: wirkt sofort auch auf noch gespeicherte Daten; schon gelöschte Daten kommen nicht zurück.

**Uploads mit Nutzerdaten** (`ads_upload_conversions` mit gehashten E-Mails/Telefonnummern = Enhanced Conversions inkl. for Leads; ebenso Customer Match, Store Sales): Hier ist Google **Auftragsverarbeiter**, sonst gelten für Ads/GA4-Messung die Controller-Controller-Bedingungen. Vor dem Upload ansprechen: Data Processing Terms angenommen, Einwilligung deckt `ad_user_data` (nicht prüfbar). Detail: `references/dach-consent.md` §C.

**GTM-Änderungen nur über den versionierten 6-Schritte-Flow** (Workspace ermitteln → Trigger → Tag → Version-Snapshot → Diff zeigen + Bestätigung → Publish; ausformuliert in `references/tracking-tool-grenzen.md` §C) — als **benannte Version mit Change-Notes**. Einziger live-wirksamer Schritt ist `gtm_publish_version`: **niemals ohne explizite Bestätigung**, ohne neuen Publish nicht rückgängig.

**Tabu ohne ausführliche Rücksprache:** `gtm_publish_version` ungefragt, `ga4_delete entity=key_event`, `ga4_update entity=property` (Stammdaten), `ga4_create entity=property` / `ga4_create entity=data_stream` (= Setup-from-scratch, out of scope).

## Grenzen (ehrlich benennen)
- Tag-Firing, Consent-v2-Korrektheit, sGTM-Gesundheit, Attributionsmodell, echte Doppelzählung → **nicht prüfbar** über die MCP-Tools (Browser / Tag-Assistant nötig).
- **Snippet-Installation prüfbar mit Einschränkung** — `dfs_domain type=technologies` (Domain-Tech-Stack) bzw. `dfs_onpage type=raw_html` (Roh-HTML einer URL) bestätigen Präsenz, nicht Feuern auf jeder Seite.
- **Kein Setup-from-scratch** (GA4-Property/Stream/Container von Null) — bewusst out of scope dieses Audits.
- Momentaufnahme; GA4↔Ads-Kreuzcheck ist Größenordnung, kein exakter Abgleich (Attribution / Zeitzone).
- Nur verbundene Quellen liefern Daten — fehlt `ga4` / `gtm` / `google_ads`, ist die betroffene Phase eine Lücke.

## Tools nach Phase
- Schritt 0: `workspace_list entity=workspaces`
- Phase 1 (Gate): `insights type=anomaly_check` (google_ads / ga4 / search_console — läuft auch ohne Google Ads; `sources`-Status lesen), `ads_list entity=conversion_actions`, `ads_report type=conversion`, `ga4_report type=conversions`, `ga4_list entity=key_events`; bei totem Tracking `ads_report type=change_history`
- Phase 2 (Config): `ga4_list entity=key_events`, `ads_list entity=conversion_actions`, `ga4_list entity=custom_dimensions`, `ga4_list entity=custom_metrics`
- Phase 3 (GA4↔Ads): `ga4_list entity=google_ads_links / ga4_create entity=google_ads_link`, `ga4_report type=conversions`, `ads_report type=conversion`
- Phase 4 (GTM): `gtm_get entity=container`, `gtm_get entity=version`, `gtm_list entity=tags`, `gtm_list entity=triggers`, `gtm_list entity=variables`, `gtm_get entity=tag`, `ga4_list entity=data_streams`; optional `dfs_domain type=technologies` / `dfs_onpage type=raw_html` (Snippet-Footgun, s.o.)
- Phase 5 (Coverage): `ga4_list entity=key_events`, `ga4_report type=custom`
- Phase 6 (Datenqualität): `ga4_list entity=enhanced_measurement / ga4_update entity=enhanced_measurement`, `ga4_list entity=data_retention / ga4_update entity=data_retention`, `ga4_report type=custom` (PII / `sessionSource` / `hostName`)
- Consent-Layer: `gtm_list entity=tags`, `gtm_get entity=tag`; optional `dfs_onpage type=raw_html` (Google tag gateway)
- Operator: `ga4_create entity=key_event`, `ga4_create entity=custom_dimension`, `ga4_create entity=custom_metric`, `ga4_list entity=enhanced_measurement / ga4_update entity=enhanced_measurement`, `ga4_list entity=data_retention / ga4_update entity=data_retention`, `ga4_list entity=google_ads_links / ga4_create entity=google_ads_link`, `ga4_list entity=audiences / ga4_create entity=audience`, `ads_create_conversion_action`, `ads_update_conversion_action`, `ads_upload_conversions`, `gtm_list entity=workspaces`, `gtm_create entity=trigger`, `gtm_create entity=tag`, `gtm_create entity=version`, `gtm_publish_version`

## Verwandte Skills
`projekt-kontext` (Foundation, zuerst) · `google-ads-audit` (hält ein schlankes Tracking-Gate und **defert die Tiefe hierhin**) · `social-ads-audit` (besitzt das Meta-Pixel-/LinkedIn-Signal-Gate selbst — dieser Skill bleibt Site-Messung: GA4/GTM/Google Ads) · `seo-audit` (organisches Ranking / On-Page; nutzt GTM punktuell) · `geo-audit` (KI-Sichtbarkeit) · `wochenreport` (Reporting / Zahlen über Zeit)

## Referenzen
- `references/tracking-tool-grenzen.md` — Beleg-Stufen-Mapping (gemessen / nur konfiguriert / nicht prüfbar) je Tool + vollständige Footgun-Tabelle (was die MCP-Tools können/nicht können) + Operator-Dry-Run-Lage + Datenqualitäts-Abfragen (PII, Self-Referral, Test-Traffic, Retention) und GA4↔Ads-Abweichungsgründe.
- `references/event-soll-dach.md` — Event-Soll-Library nach Geschäftstyp (Marketing-Site/Lead-Gen · E-Commerce · SaaS · lokaler Dienstleister DACH) + Funnel-Sequenzen + Naming-Regeln; das Soll für Phase 5 (nur die relevante Sektion ziehen).
- `references/dach-consent.md` — Consent Mode v2 (Basic/Advanced-Modellierung), §25 TDDDG / §165 TKG / nDSG, US-Transfer (DPF, EuG T-553/23), Google-Rolle (Controller vs. Processor), CMP-Landschaft (Usercentrics / Cookiebot / Consentmanager), sGTM + Google tag gateway; prüfbar vs. nicht prüfbar + `compliance`-Flag-Verknüpfung.
