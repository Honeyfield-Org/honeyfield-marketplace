# Honeyfield Marketing MCP

Marketing-Ops für Agenturen und Marketing-Teams im Chat: Google Ads, Microsoft Ads,
Meta Ads, LinkedIn Ads, OpenAI Ads, GA4, Search Console, Bing Webmaster Tools,
Google Business Profile, Google Tag Manager, Clarity, DataForSEO, WordPress, Strapi
und lemlist über einen MCP-Server. Dazu kommen Skills für Audits, Ad-Creatives,
Content-Strategie, Marketing-Pläne und einen kanalübergreifenden Wochenreport, alle
auf den DACH-Raum kalibriert.

- Anbieter: Honeyfield GmbH, Salzburg, Österreich
- MCP-Server: `https://mcp.ads.honeyfield.at/mcp` (Anmeldung per OAuth mit dem Konto aus dem Portal)
- Portal: https://app.ads.honeyfield.at
- Website: https://marketing-mcp.honeyfield.at
- Datenschutz: https://marketing-mcp.honeyfield.at/datenschutz
- Kontakt und Datenschutzanfragen: hello@honeyfield.at
- Quellcode des Plugins: https://github.com/Honeyfield-Org/honeyfield-marketplace

## So funktioniert es

Kundinnen und Kunden verbinden im Portal ihre eigenen Konten (Google, Meta, LinkedIn,
Microsoft, lemlist usw.) und ordnen sie Kunden-Workspaces zu. Der MCP-Server greift
nur auf diese verbundenen Konten zu, mit den Rechten, die der Nutzer beim Verbinden
erteilt hat. Ohne verbundene Quelle bleiben die Tools dieser Quelle leer.

Die vollständige Werkzeugliste mit Lese/Schreib-Kennzeichnung je Tool steht in
[`references/tool-map.md`](references/tool-map.md).

## Was die Tools ändern können

Die meisten Tools lesen nur (Berichte, Listen, Analysen). Ein Teil schreibt in die
verbundenen Konten. Diese Änderungen wirken sofort und teils öffentlich. Im Einzelnen:

**Senden (Nachrichten an Dritte)**
- `lemlist_update_campaign` mit `action=start` startet eine lemlist-Kampagne. lemlist
  verschickt dann echte E-Mails und LinkedIn-Nachrichten an die Leads der Kampagne.
- `lemlist_add_leads` fügt Empfänger zu einer Kampagne hinzu. Laufende Kampagnen lehnt
  das Tool ab, außer mit `allow_running_campaign=True`; dann beginnt lemlist sofort mit
  dem Versand an diese Personen.
- `lemlist_update_sequence` ändert oder ergänzt E-Mail- und LinkedIn-Schritte. In
  laufenden Kampagnen gilt das für alle folgenden Sendungen.
- `gbp_reply_review` veröffentlicht eine Antwort auf eine Google-Bewertung.

**Veröffentlichen (öffentlich sichtbar)**
- `gtm_publish_version` schaltet eine Tag-Manager-Version auf der Website live.
- `wp_create`, `wp_update_post` (mit Status `publish`) und `wp_configure_tracking`
  veröffentlichen WordPress-Inhalte bzw. binden Tracking-Code ein.
- `strapi_update_entry` mit `action=publish` veröffentlicht Strapi-Inhalte.
- `gbp_create_post`, `gbp_upload_media`, `gbp_update_profile` ändern das öffentliche
  Google-Unternehmensprofil (Beiträge, Fotos, Öffnungszeiten, Profildaten).
- `meta_create_lead_form` und `linkedin_publish_lead_form` veröffentlichen
  Lead-Formulare. Anzeigen-Tools (`ads_*`, `msads_*`, `meta_*`, `linkedin_*`,
  `openai_ads_*`) legen Kampagnen und Anzeigen an, standardmäßig pausiert bzw. als
  Entwurf.
- `sc_submit_sitemap`, `bing_submit` und `site_indexnow_submit` reichen Sitemaps und
  URLs bei Suchmaschinen ein.

**Löschen**
- `ads_remove`, `msads_remove`, `meta_delete`, `linkedin_delete_draft`, `ga4_delete`,
  `gtm_remove_tag`, `sc_delete_sitemap`, `bing_remove_sitemap`, `gbp_delete`,
  `strapi_delete`, `wp_delete` und `lemlist_delete_sequence_step` löschen oder
  entfernen Objekte in den verbundenen Konten, meist endgültig.
- `ads_update_customer_match_members` mit `action=remove` entfernt Personen aus
  Customer-Match-Listen.

**Geld ausgeben**
- Kein Tool führt Zahlungen aus. Werbekosten entstehen aber, wenn Tools Budgets oder
  Gebote ändern oder Kampagnen und Anzeigen aktivieren: `ads_update_campaign`,
  `ads_update_ad_group`, `ads_update_ad_status`, `msads_update_campaign`,
  `meta_update_campaign`, `meta_update_adset`, `meta_update_ad`,
  `linkedin_update_campaign`, `linkedin_update_campaign_group`, `openai_ads_update`
  sowie `ads_resolve_recommendation` und `msads_apply_recommendation`. Die Kosten
  rechnet die jeweilige Werbeplattform mit dem Kunden ab.
- `workspace_create` mit `confirm=true` legt neue Kunden-Workspaces an und kann den
  Honeyfield-Abopreis erhöhen. Ohne `confirm=true` zeigt das Tool nur die Abrechnung
  vorher und nachher.

**Zugriff ändern**
- Kein Tool vergibt oder entzieht Benutzerrechte in den verbundenen Konten.
- `workspace_update` mit `entity=source` ändert, welche verbundenen Konten einem
  Workspace zugeordnet sind (und damit, welche Daten dessen Mitglieder sehen).
- `ga4_create` mit `entity=google_ads_link` verknüpft ein Google-Ads-Konto mit einer
  GA4-Property (Datenaustausch zwischen den beiden Konten).

**Daten hochladen**
- `ads_upload_conversions`, `msads_upload_offline_conversions`,
  `openai_ads_upload_conversions` und `ads_update_customer_match_members` mit
  `action=add` übertragen Conversion- bzw. Kundendaten (gehasht) an die Werbeplattform.

**Bedingungen und Verträge**
- Kein Tool unterschreibt Dokumente oder nimmt Nutzungsbedingungen im Namen des
  Nutzers an. Verlangt eine Plattform eine Zustimmung (etwa Googles
  Customer-Match-Bedingungen oder Metas Bedingungen für Custom Audiences und
  Lead Ads), meldet das Tool einen Fehler mit Link, und der Kontoinhaber stimmt
  selbst in der Oberfläche der Plattform zu.

### Freigabe vor Änderungen

Die Skills dieses Plugins zeigen vor jeder Schreib-Aktion den Ist-Zustand und die
geplante Änderung (alt und neu) und führen sie erst nach ausdrücklicher Bestätigung
aus. Mehrere Änderungen erscheinen gesammelt auf einer Freigabe-Karte
(`aenderungen_vorschlagen`), ausgeführt werden nur die freigegebenen. Versand,
Veröffentlichen, Löschen und Budgetänderungen werden einzeln bestätigt. Viele
Schreib-Tools haben einen Probelauf (`validate_only` bzw. `dry_run`). Die Regeln
stehen in [`references/write-guardrails.md`](references/write-guardrails.md).

## Personen- und Kontaktdaten

Einige Tools geben Daten benannter Personen zurück:

| Tool | Welche Daten | Herkunft |
|---|---|---|
| `lemlist_search_people` | Name, Position, Firma, Ort, LinkedIn-Profil-URL (keine E-Mail-Adressen) | People Database von lemlist (lempire SAS, Frankreich), laut lempire vom Anbieter Coresignal aus öffentlich zugänglichen beruflichen Quellen zusammengestellt; abgefragt über das eigene lemlist-Konto des Nutzers |
| `lemlist_list` (`leads`, `replies`, `conversation`) | Name, E-Mail, LinkedIn-URL, Telefon, Firma und Nachrichtenverlauf der Leads | Leads, die der Nutzer selbst in seine lemlist-Kampagnen aufgenommen hat |
| `meta_list` (`entity=leads`), `linkedin_list` (Lead-Formulare) | Angaben, die Personen selbst in Lead-Formulare des Nutzers eingetragen haben | Lead-Formulare im eigenen Werbekonto des Nutzers |
| `gbp_list` (`entity=reviews`), `dfs_reviews` | Anzeigename und Text öffentlicher Bewertungen | Google-Unternehmensprofil bzw. öffentliche Bewertungsportale |

**Datenquellen.** Der Server hat keine eigene Personendatenbank. Er liest nur aus
den Konten, die der Nutzer selbst verbunden hat: die lemlist-Datenbank über das
lemlist-Konto des Nutzers, Leads und Formulareinträge aus dessen Werbe- und
Outbound-Konten. Die Personensuche und die Lead-Tools von lemlist sind pro Workspace
nur nutzbar, wenn der Workspace-Inhaber im Portal „Lead-Daten freigeben“ aktiviert
hat. Honeyfield speichert die zurückgegebenen Personendaten nicht; sie werden nur
an den Chat des Nutzers durchgereicht.

**Rechtsgrundlage.** Verantwortlich für die Verarbeitung der Kontaktdaten ist der
Nutzer bzw. dessen Unternehmen; Honeyfield verarbeitet sie als Auftragsverarbeiter
nach Art. 28 DSGVO (Auftragsverarbeitungsvertrag: https://marketing-mcp.honeyfield.at/avv).
Für die Suche und Ansprache von Geschäftskontakten (B2B) stützt sich der Nutzer in
der Regel auf berechtigtes Interesse nach Art. 6 Abs. 1 lit. f DSGVO; für
Werbe-E-Mails gelten zusätzlich die nationalen Regeln (in Österreich § 174 TKG 2021,
in Deutschland § 7 UWG), die je nach Fall eine vorherige Einwilligung verlangen.
Lead-Formulare beruhen auf der Anfrage bzw. Einwilligung der eintragenden Person
(Art. 6 Abs. 1 lit. a bzw. b DSGVO). Für die lemlist-Datenbank selbst ist die lempire SAS
verantwortlich, sie stützt sich auf Art. 6 Abs. 1 lit. f DSGVO (Datenschutzhinweise: https://www.lemlist.com/legal/privacy-policy).

**Widerspruch und Löschung für gelistete Personen.** Wer nicht mehr gefunden oder
angeschrieben werden möchte, hat diese Wege:
- Abmeldelink bzw. Abmeldehinweis in jeder Outbound-E-Mail: die Abmeldung gilt für
  das ganze lemlist-Konto des Absenders, weitere Sendungen unterbleiben.
- Antwort an den Absender mit der Bitte um Löschung oder Widerspruch (Art. 17 und
  Art. 21 DSGVO); der Absender ist der Verantwortliche.
- Entfernung aus der lemlist-Datenbank: über die Abmeldeseite von lemlist
  (https://app.lemlist.com/api/unsubscriptions/v1/self-service, LinkedIn-URL eintragen)
  oder per E-Mail an privacy@lempire.co. Auf derselben Seite lässt sich die eigene
  E-Mail-Adresse oder Telefonnummer für Nachrichten aller lemlist-Kunden sperren.
- Anfrage an Honeyfield: hello@honeyfield.at. Wir leiten sie an den betroffenen
  Kunden weiter und bestätigen, dass Honeyfield selbst keine Kopie der Daten hält.

## Kaltakquise und Abmeldung

lemlist-Kampagnen können Personen anschreiben, die vorher keinen Kontakt hatten.
Dafür gilt in diesem Plugin:
- Jede E-Mail-Sequenz enthält einen Abmeldelink (im lemlist-Editor eingefügt) oder
  einen klaren Satz, wie man keine weiteren Nachrichten erhält, etwa eine kurze
  Antwort genügt. lemlist fügt so einen Hinweis nicht von selbst ein. Die Skills legen keine E-Mail-Schritte
  ohne diese Abmeldemöglichkeit an.
- Abgemeldete, gebouncte und als „nicht interessiert“ markierte Personen bekommen
  keine weiteren Schritte; lemlist stoppt die Sequenz für sie automatisch. Ihr Status
  ist über `lemlist_list` (`leads`, `replies`) sichtbar.
- `lemlist_add_leads` überspringt standardmäßig Personen, die schon in einer anderen
  Kampagne sind (`deduplicate=True`).
- Vor dem Start zeigt der Agent Empfängerzahl und Sequenz (`validate_only=True`), der
  Nutzer bestätigt den Versand einzeln.
- Der Nutzer ist als Absender dafür verantwortlich, dass für die Ansprache eine
  Rechtsgrundlage besteht und Abmeldungen beachtet werden.

## Skills

| Skill | Zweck |
|---|---|
| `honeyfield-marketing-wizzard` | Interaktiver Einstieg je Workspace |
| `projekt-kontext` | Markt, Marke, Ziele und Rechtsrahmen eines Kunden als Fundament |
| `google-ads-audit` | Google-Ads-Audit mit optionaler Umsetzung nach Bestätigung |
| `social-ads-audit` | Meta- und LinkedIn-Ads-Audit |
| `seo-audit` | SEO-Audit aus Search Console, DataForSEO, GA4 |
| `geo-audit` | Sichtbarkeit in KI-Assistenten |
| `tracking-check` | Conversion- und Event-Tracking prüfen |
| `ad-creative` | Anzeigentexte erstellen, schreibt nur pausiert |
| `content-strategie` | Themen und Content-Briefs, nur lesend |
| `marketing-plan` | Gesamtplan und Kampagnenkonzept, nur lesend |
| `wochenreport` | Kanalübergreifender Bericht, nur lesend |

## Installation

```
/plugin marketplace add Honeyfield-Org/honeyfield-marketplace
/plugin install honeyfield-marketing-mcp@honeyfield-marketplace
```
