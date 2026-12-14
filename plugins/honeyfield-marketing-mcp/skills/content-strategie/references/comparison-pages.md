# Vergleichs- & Alternative-Seiten

Ein eigener Content-Typ für Consideration-/Decision-Intent: Seiten, die das Produkt gegen Wettbewerber positionieren, für Kaufberatern rankbar und ehrlich. Nach Corey Haines' `competitors`, eingedeutscht. On-demand laden, wenn eine Comparison-/Alternative-Idee gebrieft wird — liefert Format-Wahl und Gliederungs-Vorschlag für den Content-Brief.

## Ehrlichkeits-Grundsatz (zuerst)

Die Zielgruppe **vergleicht gerade** und prüft Claims nach. Deshalb:
- **Stärken des Wettbewerbers anerkennen** — nicht kleinreden.
- **Ehrlich über eigene Grenzen** — wer alles kann, wirkt unglaubwürdig.
- **Wettbewerber-Features nicht falsch darstellen** — wird sofort entlarvt.
- **Helfen zu entscheiden** statt zu verkaufen: klar sagen, für wen man am besten ist — und für wen der Wettbewerber. Ehrliche Empfehlungen bauen Vertrauen (und ranken besser).

DACH: Vergleichende Werbung ist zulässig, aber nur bei **belegbaren Faktenvergleichen** (UWG). Keine unbelegte Herabsetzung. `references/copy-qa.md` im Plugin (Sweep 4).

## Die 4 Formate

### 1. [Wettbewerber]-Alternative (Singular)
- **Intent:** will aktiv von einem bestimmten Wettbewerber wechseln.
- **URL:** `/alternativen/[wettbewerber]` bzw. `/[wettbewerber]-alternative`. **Keywords:** „[Wettbewerber] Alternative”, „Alternative zu [Wettbewerber]”, „von [Wettbewerber] wechseln”.
- **Aufbau:** Warum Leute Alternativen suchen (Schmerz validieren) → Kurz-Positionierung (du als Alternative) → Detailvergleich (Features, Service, Preis) → Wer wechseln sollte (und wer nicht) → Migrations-Pfad → Social Proof von Wechslern → CTA.

### 2. [Wettbewerber]-Alternativen (Plural)
- **Intent:** recherchiert Optionen, früher in der Journey.
- **URL:** `/alternativen/[wettbewerber]-alternativen`. **Keywords:** „[Wettbewerber] Alternativen”, „beste [Wettbewerber] Alternativen”, „Tools wie [Wettbewerber]”.
- **Aufbau:** Warum Alternativen gesucht werden → Worauf achten (Kriterien-Framework) → Liste der Alternativen (du zuerst, aber echte Optionen) → Vergleichstabelle → Detail je Alternative → Empfehlung nach Use Case → CTA.
- **Wichtig:** **4–7 echte Alternativen** aufnehmen — mit `dfs_domain type=competitors` ermitteln, nicht aus dem Gedächtnis raten. Genuin hilfreich zu sein baut Vertrauen und rankt besser.

### 3. Du vs. [Wettbewerber]
- **Intent:** vergleicht dich direkt mit einem bestimmten Wettbewerber.
- **URL:** `/vergleich/[du]-vs-[wettbewerber]`. **Keywords:** „[Du] vs [Wettbewerber]”, „[Wettbewerber] vs [Du]”.
- **Aufbau:** TL;DR (Kernunterschiede in 2–3 Sätzen) → Auf-einen-Blick-Tabelle → Detailvergleich nach Kategorie (Features, Preis, Support, Bedienbarkeit, Integrationen) → Für wen du am besten bist → Für wen der Wettbewerber am besten ist (ehrlich) → Stimmen von Wechslern → Migration → CTA.

### 4. [Wettbewerber A] vs. [Wettbewerber B]
- **Intent:** vergleicht zwei Wettbewerber (nicht dich direkt).
- **URL:** `/vergleich/[a]-vs-[b]`.
- **Aufbau:** Überblick beider → Vergleich nach Kategorie → Für wen jeder am besten ist → Die dritte Option (du) → Tabelle mit allen drei → CTA.
- **Warum es zieht:** fängt Wettbewerber-Suchtraffic, positioniert dich als sachkundig.

## Essential Sections

- **TL;DR:** jede Seite startet mit einer Kurz-Zusammenfassung für Scanner — Kernunterschiede in 2–3 Sätzen.
- **Absatz-Vergleiche statt nur Tabelle:** zu jeder Dimension einen Absatz, der den Unterschied erklärt und **wann er zählt**. Tabelle allein reicht nicht.
- **Feature-Vergleich:** je Kategorie beschreiben, wie jeder es handhabt — Stärken und Grenzen, dann eine Bottom-Line-Empfehlung.
- **Preis-Vergleich:** Stufe für Stufe, was enthalten ist, versteckte Kosten, Gesamtkosten für ein Beispiel-Team.
- **„Für wen”-Sektion (ehrlich):** explizit den Idealkunden je Option benennen. Ehrliche Empfehlungen bauen Vertrauen.
- **Migration:** was übernommen wird, was neu konfiguriert werden muss, welcher Support geboten wird, Stimmen von Wechslern.

## Recherche & Pflege

Je Wettbewerber sammeln: Positionierung/Zielgruppe, Preise (alle Stufen), Feature-Bewertung, Stärken/Schwächen, „am besten für / nicht ideal für”, häufige Beschwerden über `dfs_reviews` (platform `trustpilot`/`google` — echte Bewertungen statt Vermutung; Business-Data-Tool ist task-basiert: liefert es `{status: "pending", task_id}`, mit der `task_id` erneut abrufen statt das Ergebnis zu erfinden), Migrations-Notizen. Eine **zentrale Quelle je Wettbewerber** pflegen, damit Updates auf alle Seiten durchschlagen. Preise quartalsweise verifizieren, jährlich voll aktualisieren.
