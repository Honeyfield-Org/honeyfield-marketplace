# DACH-Werberecht & Copy-Disziplin

> **Keine Rechtsberatung — Prüf-/Hinweischarakter.** Diese Referenz gibt Orientierung für die Copy-Erstellung. Verbindliche juristische Prüfung durch Anwalt bei konkreten Rechtsrisiken. Aktualität bei zeitkritischen Angaben (MwSt.-Sätze, Fristen) lokal verifizieren.

Vertiefung zum DACH-Werberecht-Querschnitt in SKILL.md. Wird vor jedem Write konsultiert.

---

## 1. UWG — Irreführung & Superlativregel

### §5 Irreführung (DE/AT analog)

Werbeaussagen müssen wahrheitsgemäß und nicht irreführend sein. Verboten: falsche Angaben über Eigenschaften, Herkunft, Auszeichnungen, Marktstatus.

**UWG-Novelle 2022 (Modernisierungsrichtlinie):** neue §§ 5a, 5b ergänzt — u.a. Informationspflichten gegenüber Verbrauchern und Anforderungen an die Echtheit von Bewertungen. Für Copy-Erstellung relevant: kein „Geprüft”-Siegel oder Sternebewertung ohne echte Grundlage.

### Superlative & Spitzenstellungswerbung — Belegpflicht

**Beleg erforderlich** für alle Spitzenstellungsbehauptungen — ohne Beleg = Abmahnrisiko:

| Formulierung | Status | Anforderung |
|---|---|---|
| „Nr. 1 in Deutschland” | ⚠ Belegpflichtig | Marktanteilsstudie, Umsatzdaten, Zertifikat |
| „Marktführer” | ⚠ Belegpflichtig | Nachweisbar deutlicher Vorsprung von gewisser Stetigkeit und Dauer — keine Momentaufnahme |
| „Bestes Produkt” / „Beste Qualität” | ⚠ Relativ | Nur mit Test / Auszeichnung / Zertifikat |
| „Testsieger” | ⚠ Belegpflichtig | Konkreter Test, Datum, Ort, eindeutig Erstplatzierter |
| „Führend bei X” | ⚠ Belegpflichtig | Branche + Kriterium spezifizieren + Quelle |
| „Über 10.000 Kunden” | ✓ Wenn belegt | Aus CRM / Konto-Daten / projekt-kontext belegbar |
| „Top-bewertet” | ✓ Bedingt | Konkrete Plattform + Basis nennen (z.B. „4,8/5 auf Trustpilot”) |

**Alleinstellungswerbung — Dauerhaftigkeit:** Jede Spitzenstellung (Nr. 1, Marktführer, führend) braucht neben Wahrheit und deutlichem Vorsprung auch eine gewisse Stetigkeit und Dauer des Vorsprungs ([IHK Frankfurt](https://www.frankfurt-main.ihk.de/recht/uebersicht-alle-rechtsthemen/wettbewerbsrecht/unlauterer-wettbewerb/irrefuehrende-werbung/alleinstellungswerbung-5196142)). Ein einzelner Monats- oder Quartalswert reicht nicht.

**Belegpflicht liegt beim Werbenden** — bei Abmahnung muss das Unternehmen die Richtigkeit beweisen, nicht der Abmahner das Gegenteil.

**Skill-Verhalten:** Superlative / Zahlenbehauptungen nur einbauen wenn `projekt-kontext` den Beleg liefert (USPs mit Quellenangabe). Sonst: blocken + Alternativvorschlag ohne Superlativ.

### §6 Vergleichende Werbung

Erlaubt wenn: sachlich vergleichbar, objektiv prüfbar, nicht irreführend, kein unnötiges Verunglimpfen. Konkurrenzvergleiche in Copy (z.B. „Besser als Excel”) in der Praxis riskant — nur bei klar belegbaren Faktenvergleichen nutzen.

---

## 2. PAngV — Preisangaben in der Copy

> Nur relevant wenn Preise oder Preisvorteil-Behauptungen in der Copy erscheinen.

**Fassung: Preisangabenverordnung, gültig ab 28.05.2022** (umsetzt EU-Modernisierungsrichtlinie).

### Grundregeln

- **Gesamtpreis:** immer inkl. MwSt. und aller Pflichtbestandteile angeben.
- **Grundpreis:** bei mengenpreisverpflichteten Produkten (z.B. € pro 100 g) erforderlich.
- **„ab”-Preis:** zulässig, aber der genannte Preis muss der echte, erreichbare Einstiegspreis sein.

### Streichpreise — §11 PAngV (seit 28.05.2022)

Die Referenz bei Preisreduzierungen ist der **niedrigste Preis der letzten 30 Tage** — nicht UVP, nicht ein beliebiger früherer Preis.

```
Falsch: "Statt 99 € nur 59 €" (wenn 99 € nie der aktuelle Preis der letzten 30 Tage war)
Richtig: "Jetzt 59 €" (ohne Streichpreis wenn Basis unklar)
Richtig: Streichpreis nur wenn 30-Tage-Minimum nachweisbar
```

### Copy-Risiken bei Preisanzeigen

| Formulierung | Risiko |
|---|---|
| „Gratis” / „kostenlos” | Nur wenn keine Gegenleistung (kein erzwungener Account, kein Abo) |
| „Günstiger als Konkurrenz” | Referenzpreis muss definiert und korrekt sein (§6 UWG) |
| Monatspreis ohne Jahresabo-Hinweis | Irreführend — Gesamtpreis/Bedingung sichtbar machen |
| „Spare 50 %” | Basis angeben; 50 % von was? Anforderungen §11 PAngV |

In Google Ads fehlt oft der Kontext für Streichpreise — Preisvorteile in der Copy lieber als Aussage formulieren als mit Streich-Notation.

---

## 3. Health-Claims & HWG (compliance-Flags: `HealthClaims` / `HWG`)

> Nur relevant wenn `compliance: [HealthClaims]` oder `compliance: [HWG]` im `projekt-kontext` gesetzt.

### Health-Claims-Verordnung (EG) Nr. 1924/2006

**System: Positiv-Liste (Erlaubnis-Vorbehalt).** Nur EU-zugelassene Angaben sind erlaubt — alle anderen sind verboten, unabhängig davon, ob sie wissenschaftlich plausibel erscheinen.

**Verbotsliste — unzulässige Wirkversprechen und neutrale Reframes:**

| Verboten | Neutraler Reframe (rechtssicher) |
|---|---|
| „Stärkt das Immunsystem” | „Vitamin C trägt zur normalen Funktion des Immunsystems bei”* |
| „Baut Stress ab” | „Enthält Magnesium — trägt zu normaler psychischer Funktion bei”* |
| „Macht schlank” / „Fettverbrenner” | „Als Teil einer kalorienreduzierten Ernährung” |
| „Gibt Energie” | „Vitamin B12 trägt zu normalem Energiestoffwechsel bei”* |
| „Entgiftet” / „Detox” | Kein zugelassener Claim → komplett streichen |
| „Anti-Aging” als Health-Claim | Nur als kosmetischer Claim (Kosmetikrecht) — nicht als Lebensmittelwirkung |
| „Verbessert die Konzentration” | „Jod trägt zu normaler Gehirnfunktion bei”* (wenn zugelassener NEM) |
| „Für gesunde Knochen” | „Calcium trägt zur Erhaltung normaler Knochen bei”* |

*Nur wenn der betreffende Nährstoff in ausreichender Menge enthalten ist und die EU-Zulassung für diesen Claim vorliegt. Zugelassene Claims per EFSA-Register prüfen.

**Neutral Reframe — Prinzip:** Von Wirkversprechen (verboten) → zu Nährstoff-Funktion nach EU-Liste (erlaubt). Immer den Nährstoff nennen, nie nur die Wirkung.

### HWG — Heilmittelwerbegesetz (DE)

Für Arzneimittel, Medizinprodukte, Behandlungen. Verboten in Werbung an Laien:
- Heilversprechen für schwere Erkrankungen (Krebs, Demenz, Diabetes, …)
- „Heilt”, „kuriert”, „beseitigt” + Krankheitsname
- Vorher-/Nachher-Bilder bei Therapieerfolgen
- Danksagungen von Patienten

**AT/CH — analoge Beschränkungen:** AT über Arzneimittelgesetz (AMG AT) + UWG AT, CH über Heilmittelgesetz (HMG) + Arzneimittel-Werbeverordnung (AWV) — vergleichbare Laienwerbe-Verbote; konkrete Zulässigkeit im Zweifel fachlich prüfen.

**Skill-Verhalten:** Bei `compliance: [HealthClaims]` oder `[HWG]` jeden Claim gegen Verbotsliste prüfen; unsichere Claims blocken + Reframe anbieten. Zulässigkeit bleibt beim Kunden zu prüfen.

---

## 4. AT/CH-Linter

### AT (Österreich)

Das österreichische UWG ist nach EU-Modernisierungsrichtlinie weitgehend mit DE harmonisiert:
- Irreführungsverbot: §2 UWG AT ≈ §5 UWG DE
- Vergleichende Werbung: §2a UWG AT ≈ §6 UWG DE
- Superlativ-Belegpflicht: gleiche Anforderung wie DE
- Sprache: ß ist in AT korrekt (keine CH-Ausnahme)

### CH (Schweiz)

**Orthographie — kein ß in CH-Copy:**

| DE/AT | CH |
|---|---|
| „Straße” | „Strasse” |
| „Maß” | „Mass” |
| „Grüße” | „Grüsse” |
| „Größe” | „Grösse” |
| „Spaß” | „Spass” |

**Preisangaben CH — PBV (Preisbekanntgabeverordnung):**
- Gesamtpreis inkl. MwSt. (Normalsatz aktuell prüfen — zuletzt 8,1 %; Stand prüfen)
- Grundpreis bei Mengenartikeln erforderlich
- CH-spezifisch: Keine 30-Tage-Bestpreis-Pflicht analog §11 PAngV DE — eigene Streichpreis-Regeln (lokal aktuell prüfen)
- Preise in CHF angeben, nicht EUR

**Sprache CH:** DE/FR/IT je eigene Anzeigen mit passender Landingpage — Google ermittelt die Sprache seit Ende 09/2026 aus Anzeige und Landingpage, nicht mehr aus der Kampagnen-Einstellung (Sprach-Check in SKILL.md, Schritt 0).

**UWG CH:** Vergleichende Werbung erlaubt wenn sachlich, nicht irreführend, nicht unnötig herabsetzend — entspricht weitgehend DE/EU.

---

## 5. Komposita-/Zeichen-Disziplin

### Das Problem — deutsche Wortlänge vs. 30-Zeichen-Headline

Deutsch bildet lange Komposita. Im 30-Zeichen-Limit ist oft kein Platz mehr für CTA oder Kontextinfo.

| Kompositum | Zeichen | Status |
|---|---|---|
| „Haftpflichtversicherungsvergleich” | 33 | Zu lang — Google lehnt ab |
| „Projektmanagement-Software” | 26 | Fast am Limit, kein Kontext |
| „Lohnbuchhaltungssoftware” | 24 | Verbraucht fast alles |
| „Steuerberatungsgesellschaft” | 27 | Kein CTA-Spielraum |
| „PM-Tool” | 7 | ✓ Viel Luft |
| „Software für Buchhaltung” | 24 | ✓ Präposition schafft Platz |

### Komposita-Kürzungs-Strategien (mit Beispielen)

**Strategie 1 — Kurzform / Abkürzung (wenn zielgruppenüblich):**
```
"Projektmanagement-Software" (26) → "PM-Tool" (7)
"Lohnbuchhaltungssoftware" (24)  → "Lohnabrechnung-Tool" (19)
"Customer-Relationship-Mgmt."   → "CRM-Software" (12)
```

**Strategie 2 — Präpositionalphrase statt Kompositum:**
```
"Buchhaltungssoftware für KMU" (28)  ✓
"Beratung für Startups" (21)         ✓
"Lösung für Lohnabrechnung" (25)     ✓
```

**Strategie 3 — Verb-Phrase (aktiver, mehr Platz):**
```
"Buchhaltung automatisieren" (26)  ✓
"Projekte einfach verwalten" (26)  ✓
"Lohn schnell abrechnen" (22)      ✓
```

**Strategie 4 — Anglizismus wenn Zielgruppe es kennt:**
```
"Accounting-Software" (19)  — nur B2B / internationale Zielgruppe
"HR-Tool" (7)               — in HR-Kontext standard
"SaaS-Lösung" (11)          — Tech-affine Zielgruppe
```

### DKI-Fallstrick

DKI kann das 30er-Limit sprengen — Prüf-Mechanik (Fallback ≤ 30, längste Keyword-Ersetzung via `ads_list entity=keywords`): `rsa-mechanik.md`, Validierungs-Routine. DKI nie blind einsetzen.

---

## 6. Angle-Kategorien (Fallback-Heuristik)

> **Nachrangig zur Datenfundierung.** Primär: Angles aus echten Konto-Daten (`ads_report type=search_terms`, `ads_report type=ad`, `ads_report type=keyword`). Fallback nur wenn keine Konto-Daten verfügbar — dann aus `projekt-kontext` ableiten und als **Heuristik** kennzeichnen.

| Angle | Kernfrage | Beispiel-Headline |
|---|---|---|
| **Pain** | Welches Problem löst das Produkt? | „Nie wieder Buchhaltungs-Chaos” |
| **Outcome** | Was erreicht der Nutzer konkret? | „Mehr Zeit für Ihr Kerngeschäft” |
| **Social Proof** | Wer nutzt es / wie viele?* | „5.000+ Unternehmen vertrauen uns” |
| **Curiosity** | Was weckt Neugier ohne Clickbait? | „Warum 80 % den Steuerberater wechseln” |
| **Comparison** | Konkurrenz / Alternativen | „Besser als Excel-Tabellen” |
| **Urgency** | Echte zeitliche Knappheit | „Nur bis 31.07. — jetzt testen” |
| **Identity** | Wer ist der Nutzer? | „Software für Selbstständige” |

*Social-Proof-Zahlen nur mit Beleg aus `projekt-kontext` (§5 UWG).

**Mix bei 15 Headlines (RSA):** kanonische Verteilung in SKILL.md, Modus A Schritt 2. Angles nicht erfinden — aus `projekt-kontext` (USPs, Zielgruppe, Tonalität) ableiten.

---

*Rechtlicher Aktualitätsstand: UWG-Novelle 2022 (Modernisierungsrichtlinie DE), PAngV-Fassung 28.05.2022, Health-Claims-VO (EG) 1924/2006, AT-UWG und CH-PBV als Grundlage geprüft (WebSearch-Verifikation Juli 2026). AT/CH-MwSt.-Sätze und CH-Streichpreis-Regeln kurzfristig lokal prüfen.*

## 7. Von Google generierte Texte (AI Max Text Customization)

Ist AI Max mit Text Customization aktiv, schreibt Google eigene Anzeigentexte. Diese Texte laufen am UWG-/HWG-Check des Skills vorbei. Automatisch erstellte Assets wurden ab 09/2026 auf AI Max / Text Customization migriert.

- **Text Guidelines** (Beta; bis 25 Term Exclusions, bis 40 Messaging Restrictions, alle Sprachen) aus den `compliance`-Flags ableiten: Superlative und Alleinstellungs-Begriffe als Term Exclusions, Wirkversprechen (HWG) als Messaging Restrictions.
- Alternative: Text Customization abschalten.
- Beides nur in der Google-Ads-Oberfläche; kein MCP-Tool liest oder setzt Schalter oder Guidelines.
- Belege: [Text Customization](https://support.google.com/google-ads/answer/11259373), [Text Guidelines](https://support.google.com/google-ads/answer/16489313).
