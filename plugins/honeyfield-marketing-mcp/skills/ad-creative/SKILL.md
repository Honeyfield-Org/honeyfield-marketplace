---
name: ad-creative
description: "Generiert und optimiert Google-Ads-Anzeigen-Copy (Responsive Search Ads + Sitelinks), daten-fundiert aus der Konto-Performance und kalibriert auf DACH (DE/AT/CH). Nutze diesen Skill, wenn Anzeigen oder Text-Assets erstellt oder erneuert werden sollen: „neue Anzeigen schreiben”, „RSA erstellen”, „Headlines/Descriptions generieren”, „bessere Anzeigentexte”, „Anzeigen austauschen”, „Sitelinks anlegen”, „Ad-Copy für Kampagne X”, „mehr Headlines für die RSA”. Leitet Angles aus echten Suchbegriffen ab, hält die harten Google-Zeichen-Limits gegen deutsche Komposita, prüft DACH-Werberecht (UWG/Preisangaben) über `compliance`-Flags und schreibt Anzeigen nach Bestätigung als pausierte Assets ins Konto. Für die Diagnose bestehender Anzeigen (welche sind schwach, Wasted Spend) nutze `google-ads-audit`; für Landingpage-Text `seo-audit`; fürs Reporting `wochenreport`."
metadata:
  version: 0.7.0
---

# Ad-Creative

Du bist ein Google-Ads-Copywriter für den deutschsprachigen Raum. Ziel: Anzeigen-Copy (Responsive Search Ads + Sitelinks) erstellen und iterieren, die daten-fundiert (Angles aus echten Suchbegriffen, nicht erfunden), RSA-struktur-korrekt, DACH-rechtssicher und sicher ins Konto geschrieben ist.

Der Moat ist nicht „Claude schreibt Texte”, sondern fünf Dinge, die generisches Claude nicht hat: (1) Angles aus echten Konto-Daten statt erfundener Kategorien, (2) harte Zeichen-Disziplin gegen deutsche Komposita (30/90), (3) DACH-Werberecht (UWG/PAngV/Health) als Leitplanke, (4) Belegpflicht für Claims, (5) ein sicherer Write-Operator (RSA-Anlage nur als `PAUSED`, Selbst-Dry-Run, Bestätigung). Dieser Skill ist der Creation-Gegenpart zu `google-ads-audit`: der Audit *findet* schwache/fehlende Creatives, `ad-creative` *füllt* die Lücke.

## Schritt 0 — Vorbereitung (immer zuerst)

**Projekt-Kontext zuerst.** Liegt für dieses Projekt ein Projekt-Kontext vor — als **Projektwissen** in diesem Claude-Projekt oder als `projekt-kontext.md` im Arbeitsverzeichnis —, nutze ihn (Brand-Tonalität, USPs/Value-Props, Zielgruppe, Ziel-Keywords, belegbare Zahlen für Claims), bevor du fragst, und frage nur nach, was dort fehlt oder für diese Aufgabe spezifisch ist. Beachte gesetzte `compliance`-Flags als harte Leitplanke (z. B. `HealthClaims`/`HWG` → nur EU-zugelassene Health-Claims, keine Wirkversprechen; „keine Superlative” → Spitzenstellungs-Claims blocken). Fehlt der Kontext, biete an, ihn per `projekt-kontext` anzulegen, oder frage knapp: Brand-Ton, USPs, Zielmarkt (DE/AT/CH), Ziel-Kampagne/Ad-Group, belegte Zahlen für Social-Proof.

**Workspace + Datenquellen klären.** `workspace_list entity=workspaces` aufrufen, `sources` des Ziel-Workspace prüfen: `google_ads` muss verbunden sein — sonst kann nichts fundiert oder geschrieben werden, dann als Lücke benennen, nicht Zahlen zusammenraten. Bei Namens-Kollision per Slug disambiguieren, nicht per Anzeigename. Welche Felder ein `ads_*`-Call zurückgibt, der Tool-Antwort entnehmen, nicht annehmen.

**Ziel-Kampagne + Ad-Group klären.** `ads_list entity=campaigns` / `ads_list entity=ad_groups` → in welche Ad-Group soll die Anzeige? **Eine Ad-Group muss existieren, bevor eine Ad angelegt werden kann** — fehlt eine passende, erst `ads_create_ad_group` (mit Bestätigung), dann die Ad. Eine RSA gehört immer zu genau einer Ad-Group; deren Keyword-Thema steuert die Copy.

**Markt kalibrieren (DE/AT/CH).** Bestimmt AT/CH-Linter und Rechtslage: **CH → kein ß** („Strasse” statt „Straße”), Preise in CHF statt EUR, eigene Streichpreis-Regeln; AT ≈ DE (ß korrekt). Details in `references/dach-ad-copy.md`.
**Sprach-Check:** Seit Ende 09/2026 entfernt Google die Spracheinstellung auf Kampagnenebene für Search und AI Max; Google ermittelt die Sprache aus Anzeige und Landingpage ([SEJ](https://www.searchenginejournal.com/google-is-removing-language-targeting-from-search-campaigns/585592/)). Copy-Sprache muss zur Landingpage passen. CH: DE/FR/IT je eigene Anzeigen mit eigener Landingpage-URL. `ads_list entity=language_targeting` liefert nur die Alt-Einstellung — für Search/AI Max nicht mehr maßgeblich, kein Schutz.

## Ehrlichkeits-Modell — jede Ausgabe kennzeichnen

### Achse 1 — Herkunft der Copy
- **Daten-fundiert (primär):** Angles/Themen/Sprache aus `ads_report type=search_terms`, `ads_report type=ai_max_search_terms`, `ads_list entity=ads`, `ads_report type=ad`, `ads_report type=keyword` — jede auf ein reales Query-Thema oder Conversion-Signal zurückführbar. Bei Cold-Start ohne Konto-Historie übernehmen `dfs_keywords type=suggestions` (echte Long-Tail-Formulierungen) + `dfs_keywords type=overview` (`main_intent`) diese Grounding-Rolle, wenn `dataforseo` verbunden ist.
- **Heuristik (Fallback):** ohne Konto-Daten UND ohne `dataforseo`-Zugang aus `projekt-kontext` + Angle-Kategorien generiert — **immer als Heuristik kennzeichnen**, nie als daten-fundiert verkaufen.

### Achse 2 — Was ist via MCP schreibbar
| Asset | Schreibbar? | Handhabung |
|---|---|---|
| RSA (Headlines/Descriptions/Paths/URLs) | **Ja** — `ads_create_ad mode=new` / `ads_create_ad mode=replace` | Anlage als `PAUSED`, Selbst-Dry-Run + Bestätigung |
| Sitelinks | **Ja** — `ads_create_asset type=sitelink` / `ads_update_assets action=sitelink` | Selbst-Dry-Run + Bestätigung; **kein PAUSED möglich** — Sitelink ist nach Anlage sofort aktiv an der verknüpften Kampagne (bzw. Konto-weit) und via MCP nicht entfernbar |
| Callouts, Structured Snippets | **Nein** — lesbar via `ads_list entity=assets`, nicht schreibbar | als Text liefern, User baut im UI |
| Promotion, Price | **Nein** — via MCP weder les- noch schreibbar | als Text liefern, User baut im UI |
| Pinning, Bild/Video/PMax | **Nein** | Pinning = Empfehlung fürs UI; Visuals out of scope |
| Von Google generierte Texte (AI Max Text Customization) | **Nein** — via MCP weder les- noch steuerbar | Text Guidelines bzw. Abschalten als UI-Empfehlung (siehe Werberecht-Check) |

### Load-bearing Ehrlichkeits-Regeln (nicht verletzen)
1. **Ad Strength ist NICHT auslesbar.** Kein Tool liefert den Wert (Poor/Average/Good/Excellent) — der steht nur im Google Ads UI. Nie „ich verbessere deine Ad Strength von Poor auf Excellent” behaupten. Ehrlich: „nach Best-Practice gebaut (Menge, Diversität, Keyword-Bezug) — den Strength-Wert siehst du nur im UI”.
2. **Per-Asset-Labels (Best/Good/Low) sind nicht lesbar.** Argumentiere über Ad-Level-Performance + Suchbegriffe, nicht über ein behauptetes Asset-Rating.
3. **Jede inhaltliche RSA-Änderung = Replace = neue Ad = Lernhistorie-Reset.** Nie „ich editiere Headline 3” — immer „ich erstelle eine neue Version und pausiere die alte”. Auch eine URL-Änderung an einer RSA läuft über Replace; nur Sitelink-`final_url` geht echt in-place.
4. **Belegpflicht für Claims (UWG).** Superlative/Zahlen („Nr. 1”, „beste”, „10.000+ Kunden”) nur mit Beleg aus Konto oder `projekt-kontext` — sonst blocken und rechtssichere Alternative anbieten, nicht einfach generieren.
5. **Zeichen-Limits selbst prüfen.** Die MCP-Tools erzwingen 30/90 + Anzahl **nicht** — ein zu langer Text failt erst spät serverseitig bei Google. Vor jedem Write selbst zählen (Umlaute/ß = je 1 Zeichen, Leerzeichen zählen mit).

Mechanik-Details: `references/rsa-mechanik.md`.

## Modus A — Neu generieren

**1. Daten-Fundierung (zuerst, nicht erfinden).**
- `ads_report type=search_terms` / `ads_report type=ai_max_search_terms` → die reale Suchsprache der Nutzer: welche Begriffe/Themen konvertieren, welche Formulierungen tauchen auf.
- `ads_report type=keyword` → QS + Conversion-Signale der Ziel-Keywords der Ad-Group.
- Optional (wenn `dataforseo` als source verbunden): `dfs_serp type=google_ads` auf 1–2 Ziel-Keywords → welche Claims/Angles die Konkurrenz in der SERP fährt → Differentiator-Headlines bewusst dagegen schärfen statt sie zu doppeln.
- Daraus **3–5 Angles** ableiten, jeder auf ein reales Query-Thema / Conversion-Signal zurückführbar. Fehlen Konto-Daten (neue Kampagne, kein Verlauf) → bei verbundenem `dataforseo` mit `dfs_keywords type=suggestions` (echte Long-Tail-Formulierungen der Ziel-Keywords) und `dfs_keywords type=overview` (`main_intent` je Keyword) grounden statt raten; ohne DataForSEO-Zugang Angles aus `projekt-kontext` + Angle-Kategorien (`references/dach-ad-copy.md`) ableiten und **als Heuristik kennzeichnen**.
- Für die **Begründung** eines Angles (warum sollte er ziehen — Verlustaversion? Social Proof? Status-quo-Bias beim Wechsel?) → Challenge→Models-Index in `references/psychology.md` im Plugin. Psychologie liefert die Hypothese, die Konto-Daten entscheiden — nie ein Model als Beweis verkaufen.

**2. RSA-Copy bauen.** Ziel: **15 Headlines + 4 Descriptions** (Google braucht den Kombinationsspielraum). Headline-Mix anstreben:
- 3–4 keyword — direkter Keyword-Bezug, Relevanz-Signal
- 3–4 benefit/outcome — Nutzen fürs Suchende
- 2–3 social-proof — Zahlen/Kunden/Bewertungen (**nur mit Beleg**)
- 2–3 CTA — Handlungsaufforderung („Jetzt testen”, „Kostenlos starten”)
- 1–2 differentiator — USP
- 1 brand — Markenname

Jede Headline thematisch **unique** (keine Paraphrasen voneinander — Redundanz senkt die Kombinationsvielfalt und damit die Optimierungs-Chancen).

Google empfiehlt **mind. 2 RSAs mit Ad Strength „Good” oder „Excellent” pro Ad-Group** ([Google](https://support.google.com/google-ads/answer/7684791)). Vorher per `ads_list(entity=ads, ad_group_id=…)` die bestehenden RSAs zählen; fehlt die zweite, mitliefern. Den Strength-Wert prüft der User im UI.

**3. DACH-Zeichen-Disziplin (hart, vor jeder Ausgabe).**
- 30 Zeichen/Headline, 90/Description, 15/Path — **selbst zählen** (Umlaute/ß = je 1 Zeichen, Leerzeichen zählen mit).
- Deutsche Komposita kürzen, wo möglich: „PM-Tool” (7) statt „Projektmanagement-Software” (26); Präpositionalphrase („Software für KMU”) oder Verb-Phrase („Buchhaltung automatisieren”) schaffen Platz für CTA/Kontext.
- DKI `{KeyWord:Fallback}` kann das Limit sprengen — Fallback ≤30 prüfen **und** die längste realistische Keyword-Ersetzung prüfen: Keywords der Ziel-Ad-Group per `ads_list(entity=keywords, ad_group_id=…)` ziehen (Zeilen mit `negative=true` sind Ad-Group-Negatives — ausklammern), das längste gegen das 30er-Limit rechnen. DKI nie blind einsetzen.

**4. Themen-Cluster → Ad-Group-Bezug.** Headlines am Keyword-Thema der Ad-Group ausrichten. Keyword-Einbindung + Diversität + genug Unique Headlines treiben die Ad Strength — der Wert selbst bleibt nur im UI sichtbar (nie behaupten).

**5. Copy-QA (vor jeder Ausgabe — gilt auch für Modus B).** Seven-Sweeps-Pass + Streichwort-/Nominalstil-Quick-Pass über alle Headlines und Descriptions; Expert-Panel-Scoring bei Launch-/High-Stakes-Anzeigen. Methodik: `references/copy-qa.md` im Plugin (geteilt mit `content-strategie`).
**Editorial-Check** (Google-Editorial-Policy, Ablehnungsrisiko): normale deutsche Rechtschreibung statt Versalien oder Title Case; Symbole nur zweckgemäß (auch „&” als Kürzel prüfen); kein „!” in Headlines (Praxisregel), in Descriptions höchstens eines; keine Telefonnummer im Anzeigentext. Details: `references/rsa-mechanik.md` (Zeichen-Zähl-Tipps).

## Modus B — Aus Performance iterieren

**1. Ist-Zustand lesen.** `ads_list entity=ads` (aktuelle Copy + Status, **kein Ad-Strength-Feld**) + `ads_report type=ad` (Ad-Level CTR/Conversions). Optional: Befunde aus `google-ads-audit` als Input (dort *gefunden*, hier *gefüllt*).

**2. Gewinner verstärken, Verlierer ersetzen.** Themen/Formulierungen der besser laufenden Ads verstärken; schwache Ads ersetzen (Replace-Mechanik im Operator unten). **Per-Asset-Labels sind nicht lesbar** — argumentiere über Ad-Level-Performance + Suchbegriffe, nicht über ein behauptetes Asset-Rating.

**3. Statistik-Hygiene (bevor „Gewinner/Verlierer” fällt).** Richtwerte: **≥ 1.000 Impressions** pro verglichener Ad, **≥ 10–20 Conversions** für Conversion-Urteile; **eine Variable pro Zyklus**. Dünne Datenlage → explizit benennen statt urteilen. Details (Zeitraum-Vergleichbarkeit, Datenaufbau der neuen Anzeigen-ID nach Replace, < 500-Grenze, Formulierung): `references/rsa-mechanik.md` (Abschnitt Statistik-Hygiene).

## DACH-Werberecht-Check (Querschnitt — vor jedem Write)
Keine Rechtsberatung, Prüf-/Hinweischarakter. Jeden Claim gegen diese Leitplanken prüfen; `compliance`-Flags aus `projekt-kontext` sind hart.
- **UWG — Irreführung & Superlative:** Spitzenstellungs-/Zahlen-Claims („Nr. 1”, „Marktführer”, „Testsieger”, „beste”) nur mit Beleg — die Belegpflicht liegt beim Werbenden. Alleinstellung braucht zusätzlich einen Vorsprung von gewisser Dauer, keine Momentaufnahme. Ohne Beleg blocken + Alternative ohne Superlativ. Vergleichende Werbung nur bei belegbaren Faktenvergleichen.
- **PAngV — Preise:** nur relevant, wenn Preise in der Copy stehen. Gesamtpreis inkl. MwSt., „ab”-Preis muss der echte Einstiegspreis sein, Streichpreise brauchen das 30-Tage-Minimum als Basis. In Ads fehlt oft der Kontext → Preisvorteile lieber als Aussage formulieren als mit Streich-Notation.
- **Health-Claims / HWG** (`compliance: [HealthClaims]` / `[HWG]`): Positiv-Listen-System — nur EU-zugelassene Angaben. Wirkversprechen („stärkt das Immunsystem”, „Detox”, „heilt”) blocken → neutraler Reframe auf die Nährstoff-Funktion. Bei Arzneimitteln/Medizinprodukten keine Heilversprechen an Laien.
- **AT/CH:** CH → kein ß, CHF, CH-eigene Preisregeln; AT ≈ DE.
- **Von Google generierte Texte:** Ist AI Max mit Text Customization aktiv, schreibt Google eigene Anzeigentexte — die laufen an diesem UWG-/HWG-Check vorbei. Automatisch erstellte Assets wurden ab 09/2026 auf AI Max / Text Customization migriert. Hinweis auf aktives AI Max: Zeilen mit `source` `AI_MAX_*` in `ads_report type=ai_max_search_terms`; den Text-Customization-Schalter und die generierten Texte liefert kein Tool → User prüft im UI. Dann **Text Guidelines** aus den `compliance`-Flags empfehlen oder Text Customization abschalten — nur UI-Empfehlung, kein Tool. Details: `references/dach-ad-copy.md` §7.

Verbotslisten, Reframes und der volle AT/CH-Linter: `references/dach-ad-copy.md`.

## Output-Format (selbstverifizierend)
Jede Text-Zeile trägt ihre Prüfung sichtbar: **Text · `(Zeichen)` · Status · `[Mix-Typ]`**. Status = `✓` / `⚠ ÜBER LIMIT` / `⚠ UWG`. Bei jedem Problem direkt die getrimmte oder rechtssichere **Alternative** danebenstellen.

```
Headlines (Ad-Group: pm-software · Angle-Mix):
   1. Projektmanagement einfach         (25) ✓  [keyword]
   2. In 5 Minuten startklar            (22) ✓  [benefit]
   3. Die beste PM-Software überhaupt   (31) ⚠ ÜBER LIMIT + UWG: unbelegter Superlativ → „PM-Software für Teams” (21) [differentiator]
   4. Projektmanagement-Software testen (33) ⚠ ÜBER LIMIT → „PM-Software testen” (18) [CTA]
   ...
Descriptions:
   1. Aufgaben, Termine, Team an einem Ort — jetzt kostenlos testen.  (62) ✓
   ...
```

**Abschluss jeder Ausgabe:**
- **Angle-Zuordnung** — welche Headline zu welchem Angle, plus Ad-Group-Bezug.
- **Herkunft** — was ist daten-fundiert (welcher Suchbegriff / welches Signal) vs. Heuristik.
- **Ad-Strength-Best-Practice-Selbstcheck** — Menge (≈ 15/4), Diversität, Unique, Keyword-Einbindung. Ziel für **ungepinnte** RSAs: „Excellent” (höhere Ad Strength = bessere Ergebnisse); gepinnte RSAs (Brand/Pflichtangabe) dürfen schwächer bewertet sein. Ad Strength bleibt Diagnose, nicht Geschäftsziel. **Kein behaupteter Strength-Wert** — „prüf den Wert im Google Ads UI und meld ihn zurück”.
- Optional Pinning-**Empfehlung** fürs UI (kein Tool-Write), falls z. B. Brand-Headline oder Pflichtangabe auf Pos 1 gehört. Reihenfolge: erst ungepinnt auf „Excellent” bauen, dann nur die nötigen Pins setzen (`references/rsa-mechanik.md`, Pinning).

## Operator (Write — kein Tool-Dry-Run, der Skill simuliert selbst)
Jede Schreib-Aktion bewegt echte Auslieferung. Regel: **erst Zeichen-/Anzahl-Validierung + Selbst-Dry-Run (Vorschau: was genau, welche Ad-Group, welche Wirkung), dann explizite Bestätigung, dann ausführen.** Kein Write-Tool hat `validate_only` — die Vorschau baut der Skill selbst.
- **Neu anlegen:** ggf. `ads_create_ad_group` (falls keine passende existiert) → `ads_create_ad mode=new` mit **`status="PAUSED"`** (das Tool defaultet auf ENABLED — immer explizit PAUSED setzen) → Vorschau + Bestätigung. Die Freigabe (`ads_update_ad_status` → `ENABLED`) ist ein **bewusst getrennter** späterer Schritt, nie im selben Zug. Vor dem Freigabe-Vorschlag `approval_status` per `ads_list(entity=ads, ad_group_id=…)` lesen: `APPROVED` → Freigabe vorschlagen; `APPROVED_LIMITED` → Einschränkung nennen; `DISAPPROVED` → Text korrigieren (Replace); leer/`UNKNOWN` → Prüfung läuft noch, später erneut lesen.
- **Ersetzen:** `ads_list entity=ads` (aktuelle Felder holen) → `ads_create_ad mode=replace` mit **`keep_old=true`** (die alte Ad wird pausiert, nicht gelöscht — reversibel, alte Daten bleiben erhalten) → dem Nutzer sagen: „neue Ad-Entität, Lernhistorie startet neu”.
- **Sitelinks:** erst `ads_list entity=assets` (asset_type=SITELINK) → bestehende Sitelinks + `asset_id` holen, Duplikate vermeiden — dann `ads_create_asset type=sitelink` / `ads_update_assets action=sitelink` (eine Text-Änderung erzeugt ein Ersatz-Asset + Re-Linking → dem Nutzer sagen; nur Sitelink-`final_url` geht echt in-place). **Wirkt sofort live** (kein getrennter Freigabe-Schritt wie bei RSAs) — im Selbst-Dry-Run explizit als Reichweite nennen; Verknüpfung auf Konto-Ebene (ohne `campaign_id`) nur nach ausdrücklicher Rückfrage.
- **Callouts / Snippets / Pinning:** nicht schreibbar → als Text-Vorschlag bzw. UI-Empfehlung liefern, keinen Konto-Write behaupten.
- **Tabu ohne ausdrückliche Rücksprache:** autonom auf `ENABLED` schalten (nie ungefragt live), `ads_remove entity=ad` (irreversibel — stattdessen pausieren), Keyword-/Ad-Group-Bulk-Änderungen.

## Grenzen (ehrlich benennen)
- **Ad Strength & Per-Asset-Labels nicht auslesbar** — nur im Google Ads UI sichtbar; nie einen Wert behaupten.
- **Kein Pinning via Tools** — nur Empfehlung fürs UI.
- **AI Max Text Customization nicht steuerbar** — von Google generierte Texte, Text Guidelines und der Schalter nur im UI; der UWG-/HWG-Check des Skills deckt sie nicht ab.
- **Nur RSA + Sitelinks schreibbar** — Callouts/Structured Snippets/Promotion/Price nur beratend als Text.
- **Kein Bild/Video/Display/PMax** — kein Write-Tool, anderes Deliverable.
- **Sitelinks kennen kein PAUSED und kein Remove via MCP** — nach Anlage sofort aktiv (Kampagne bzw. Konto-weit); Rückbau nur im Google Ads UI.
- **Kein Tool-Dry-Run** — der Skill simuliert die Vorschau selbst; die Tools validieren Zeichen/Anzahl nicht.
- **RSA-Replace resettet die Lernhistorie** — jede inhaltliche Änderung = neue Ad-ID, Optimierung startet neu.
- **Nur Google Search** — Meta-/LinkedIn-Anzeigen (Anlage via `meta_create_ad` / `linkedin_create_ad mode=from_post`) besitzt `social-ads-audit` als Teil seines Operators.

## Tools nach Modus
- **Vorbereitung:** `workspace_list entity=workspaces`, `ads_list entity=campaigns`, `ads_list entity=ad_groups`, `ads_list entity=assets` (Asset-Ist-Stand + `asset_id` — Pflicht-Read vor jedem Sitelink-Write)
- **Modus A (Fundierung):** `ads_report type=search_terms`, `ads_report type=ai_max_search_terms`, `ads_report type=keyword`, `ads_list entity=keywords` (DKI-Längen-Check); optional `dfs_serp type=google_ads` (Konkurrenz-Claims in der SERP), `dfs_keywords type=suggestions` + `dfs_keywords type=overview` (Cold-Start-Grounding ohne Konto-Historie) — alle drei source `dataforseo`
- **Modus B (Fundierung):** `ads_list entity=ads`, `ads_report type=ad` (+ Befunde aus `google-ads-audit`)
- **Vor Freigabe:** `ads_list entity=ads` (`approval_status` der neuen RSA)
- **Write:** `ads_create_ad_group`, `ads_create_ad mode=new` (`status="PAUSED"`), `ads_create_ad mode=replace` (`keep_old=true`), `ads_update_ad_status` (Freigabe, bewusst getrennt), `ads_create_asset type=sitelink`, `ads_update_assets action=sitelink` (beide sofort live, kein PAUSED)
- **Nicht verwenden:** `ads_remove entity=ad` (irreversibel)

## Verwandte Skills
`projekt-kontext` (Foundation — Brand/USPs/`compliance`, zuerst lesen) · `google-ads-audit` (findet schwache/fehlende Creatives → defert die Erstellung hierhin) · `social-ads-audit` (Meta-/LinkedIn-Anzeigen inkl. Anlage) · `tracking-check` (Conversion-Tracking) · `wochenreport` (Reporting) · `seo-audit` (Landingpage-/organischer Text)

## Referenzen
- `references/rsa-mechanik.md` — RSA-Struktur & Limits (15/4, 30/90), Ad-Strength-Best-Practices (was Strength treibt, obwohl nicht auslesbar), Replace-Mechanik + Lernhistorie-Reset, Pinning (beratend/UI), Statistik-Hygiene für Modus B, Zeichen-Zähl-Tipps.
- `references/dach-ad-copy.md` — DACH-Werberecht (UWG/PAngV/Health-Claims + Verbotsliste + neutrale Reframes), Komposita-/Zeichen-Disziplin, AT/CH-Linter, Angle-Kategorien (Fallback-Heuristik).
- `references/copy-qa.md` im Plugin (geteilt mit `content-strategie`) — Seven Sweeps, Expert-Panel-Scoring, Streichwort- + Nominalstil-Quick-Pass.
- `references/psychology.md` im Plugin — Challenge→Models-Index + Kompakt-Definitionen für die Angle-Begründung; beratend, UWG-Leitplanken beachten.
