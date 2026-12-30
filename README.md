# MGD WooCommerce Slider Plugin

> Version 2.3.0 (frühes Plugin). Das Plugin ist ein frühes Gerüst. Es ist noch nicht für echte Shops gedacht.

Ein "Super-Slider" für WooCommerce von Michael Gahn DESIGN. Zwei Arten:

- **Klassisch:** Du legst Slides selbst an (nur Bild oder Bild mit Text und Button).
- **Prime:** Die Slides entstehen automatisch aus deinen Shop-Artikeln. Du stellst nur ein, wie viele Slides es sein sollen. Quelle: zufällig, meistverkauft, Kategorie oder manuell (du wählst Artikel, daraus wird zufällig gezeigt).

In der kostenlosen Version kannst du bis zu 5 Slider anlegen. Mit einer Pro-Lizenz sind es unbegrenzt viele.

## Neu ab Version 2.5.5

- Ist der Lizenzserver nicht erreichbar, bleibt Pro jetzt 7 Tage an. Danach läuft das Plugin mit den Free-Funktionen weiter.
- Klarere Hinweise im Lizenzmenü.

## Neu ab Version 2.5.4

- MGD Tools hat ein neues Design: Das Menü ist in Gruppen aufgeteilt, die Lizenz-Seite ist übersichtlicher.
- "Pro buchen" siehst du nur noch ohne Pro. Mit Pro gibt es "Konto verwalten".

## Neu ab Version 2.5.3

- Unter Dashboard > Aktualisierungen gibt es den Kasten **MGD Tools**. Dort suchst du mit einem Klick nach neuen MGD-Versionen und trägst deine Seite im Lizenzsystem ein.

## Neu ab Version 2.5.2

- Jede MGD-Seite hat oben denselben Kopf mit Umschalter **Automatisch · Hell · Dunkel** und dem Knopf **Jetzt prüfen**.
- Es gibt eine **Lizenzkarte**. Dort siehst du deinen kostenlosen Schlüssel (verdeckt, mit Klick auf **Anzeigen** sichtbar).

## Was schon geht und was nicht

- ✅ Lädt in WordPress, legt den Beitragstyp "Slider" an, Backend-Seite mit Einstellungen und Slides, Shortcode und Block (siehe Abschnitt Tests im Hauptplan).
- ✅ Limit von 5 Slidern wird serverseitig geprüft.
- ✅ Prime "meistverkauft" in der MGD-Demo (WooCommerce) mit echten Artikeln geprüft: 4 Slides mit Bild, Titel und Button.
- ☑️ Prime zufällig, Kategorie und manuell sind noch nicht mit echten Artikeln geprüft.
- ☑️ Noch offen: Drag & Drop zum Sortieren, Live-Vorschau, Colorpicker, Kategorie-Auswahlliste, Plugin-Empfehlungen.

## Für WordPress, WooCommerce und Divi

- **Ohne WooCommerce:** Bei Art „Prime“ wählst du unter „Inhalte für Prime“ **WordPress-Inhalte**. Die Slides entstehen dann aus Beiträgen oder Seiten mit Beitragsbild (neueste zuerst, zufällig, nach Kategorie oder per ID).
- **Mit WooCommerce:** Du kannst weiter **Shop-Artikel** wählen (meistverkauft, zufällig, Kategorie, manuell).
- **Divi:** Im Divi-Builder gibt es das Modul **MGD Slider**. Dort wählst du einen Slider aus. Der Shortcode `[mgd_slider id="..."]` geht in Divi auch im Text- oder Code-Modul.

## MGD Tools: an- und ausschalten, Lizenz

Unter **MGD Tools** siehst du alle MGD-Plugins auf einen Blick. Beim Slider gibt es dort:

- **Aktivieren / Deaktivieren:** Du kannst das Plugin direkt in MGD Tools an- oder ausschalten. Deine Slider bleiben dabei erhalten.
- **Lizenz:** Hier steht, ob du die kostenlose Version (Free) oder eine Pro-Lizenz nutzt und ob die Lizenz gültig ist. Eine Pro-Lizenz für den Slider gibt es noch nicht.

## Info, Updates und Weitere Plugins

Im Menü **MGD Slider** gibt es die Seite **MGD Slider** (Info und Updates). Dort stehen:

- die Version und ob es ein Update gibt (das Update kommt wie bei jedem WordPress-Plugin, es wird nichts ohne dein Zutun installiert),
- **Weitere Plugins**: andere MGD-Plugins zum Ansehen, kostenlose kannst du mit einem Klick installieren (sie werden nie von selbst aktiviert),
- der Schalter **Automatische Updates** (ab Werk aus). Automatische Updates sind ab Werk aus. Schaltest du sie ein, meldet sich das Plugin höchstens einmal am Tag bei theme.michael-gahn.de (Plugin, Version, Shopsystem, Domain, zufällige ID). Abgeschaltet läuft der Slider genauso weiter.

## Installation, Schritt für Schritt

1. Repo als ZIP herunterladen (grüner Knopf "Code", dann "Download ZIP") oder die ZIP aus dem Release nehmen.
2. In WordPress: Plugins, Installieren, Plugin hochladen, ZIP wählen, aktivieren.
3. Im Menü "MGD Slider" einen neuen Slider anlegen und speichern.
4. Den Shortcode (z. B. `[mgd_slider id="12"]`) in eine Seite einfügen, oder den Block "MGD Slider" wählen.

## Slider-Regeln für Barrierefreiheit

- Es gibt einen Pausenknopf, sobald sich der Slider von selbst bewegt.
- Bedienung mit Tastatur: Pfeiltasten links und rechts, Pos1 und Ende.
- Wer "Bewegung reduzieren" im System eingestellt hat, bekommt keinen automatischen Wechsel.
- Keine externen Schriften und kein CDN: Alles liegt im Plugin (Datenschutz).

## Aufbau (Kurzfassung)

Der Kern (Slider-Skript, Stil, Auswahl-Logik) ist auf allen Plattformen gleich und wird aus einem gemeinsamen Quellordner erzeugt. Nur die Anbindung an WooCommerce ist je Plattform anders. Den ganzen Plan gibt es im privaten Hauptprojekt (docs/SLIDER-PLUGINS.md).

## Hilfe und Fehler melden

Bitte als Issue in diesem Repository melden. Das ist keine Rechtsberatung: Die Lizenzfrage wird noch geprüft (siehe LICENSE).

<!-- MGD-RELATED:START -->
## Skill-Empfehlungen

## Verwandte MGD Projekte

<details><summary>Alle MGD-Skills und Werkzeuge anzeigen</summary>

| Projekt | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_Autopilot_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Autopilot_SKILL) | `/autopilot` | Projektziele sicher unbeaufsichtigt abarbeiten |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_AI-Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | `/thread` | Ehrliche Übergabe, bevor das Kontextfenster voll ist |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_Living-Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation) | `/doku` | Lebendige Dokumentation: keine Entscheidung geht verloren |
| [MGD_BugReport_SKILL](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | `/bugreport` | Handbuch für Bug-Reports, Feedback und QA in Apps |
| [MGD_AI-PlayTest_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL) | `/playtest` | Test aus Nutzerperspektive für KI-gebaute Funktionen |
| [MGD_AI-Testaccount_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-Testaccount_SKILL) | `/testaccount` | Testkonten per Plus-Adresse mit klaren Sicherheitsregeln |
| [MGD_Software-Updater_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL) | `/software-updater` | Update-Systeme planen und umsetzen |
| [MGD_Divi5-Dev_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL) | `/divi` | WordPress und Divi 5: Animationen, Plugins, Child-Themes |
| [MGD_JTL-OPC_SKILL](https://github.com/MichaelGahnDESIGN/MGD_JTL-OPC_SKILL) | `/jtl-opc` | JTL-Shop-5-Seiten im OnPage Composer automatisch befüllen |
| [MGD-SEO](https://github.com/MichaelGahnDESIGN/MGD-SEO) | `/seo` | SEO-Skill mit lokalem Prüfkern |
| [MGD-Motion-Graphics-Video-Skill](https://github.com/MichaelGahnDESIGN/MGD-Motion-Graphics-Video-Skill) | `/mgd-video` | Reels, YouTube, Werbefilme und Animationen |
| [MGD-Foundry-VTT_Skill](https://github.com/MichaelGahnDESIGN/MGD-Foundry-VTT_Skill) | `/vttl-notizbuch` | Foundry VTT und D&D-Notizbücher |
| [MGD_AI-Basic-Projektordner_TOOL](https://github.com/MichaelGahnDESIGN/MGD_AI-Basic-Projektordner_TOOL) | `Vorlage` | Projektordner für ChatGPT Codex, Cowork und Claude Code |
| [MGD_Docker_Projektbuilder](https://github.com/MichaelGahnDESIGN/MGD_Docker_Projektbuilder) | `Generator` | Docker-Plattform-Gerüste aus sechs Fragen |
| [MGD_Claude-Codex_MCP](https://github.com/MichaelGahnDESIGN/MGD_Claude-Codex_MCP) | `MCP` | Lokales MCP für Aufgaben, Chat und Übergaben zwischen KI-Agenten |

</details>

Mit `/skill-update` (im Todo-Skill) holst du alle lokal installierten MGD-Skills auf den neuesten Stand.
<!-- MGD-RELATED:END -->

Alle MGD-Plugins für WordPress, Shopware, JTL und Shopify findest du im Katalog: [theme.michael-gahn.de/plugins](https://theme.michael-gahn.de/plugins).

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Die Nutzung dieses Projekts erfolgt auf eigene Verantwortung. Prüfe Funktionen, Anleitungen und Ergebnisse für deinen konkreten Einsatzzweck und sichere betroffene Daten vor Änderungen. Tests und Beispiele können nicht alle Systemumgebungen und Anwendungsfälle abdecken.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Der Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt.
<!-- MGD-USAGE-SUPPORT:END -->

<!-- MGD-LEGAL -->
---

## Lizenz

Dieses Plugin ist proprietär (alle Rechte vorbehalten). Die Bedingungen stehen in der Datei [LICENSE](LICENSE).

## Impressum

**Angaben gemäß § 5 DDG (Digitale-Dienste-Gesetz)**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de

Umsatzsteuer-Identifikationsnummer gemäß § 27 a Umsatzsteuergesetz:  
Ust-ID: DE288143343

Wir sind zur Teilnahme an einem Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle weder verpflichtet noch bereit.

**Redaktionell verantwortlich:**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de
<!-- /MGD-LEGAL -->


## Lizenz

GPL-2.0-or-later, siehe `LICENSE` (WordPress-Plugins sind abgeleitete Werke der GPL-Plattform). Marke, Update-Service und Pro-Inhalte: `MGD-HINWEISE.md`. Updates und Support nur mit Konto auf https://theme.michael-gahn.de und nur für unveränderte Installationen. _Keine Rechtsberatung._
