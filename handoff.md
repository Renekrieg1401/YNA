# Handoff — Pflege-Faktencheck (ex Pflege-Fakten / YNA Digital), 2026-11-15

## Nachtrag 2026-12-04 (6) — Bedarfsrechner-Feinschliff + tägliche PNOG-Routine
René-Direktiven im Anschluss an die Bedarfsrechner-Erweiterung:
- **[ERLEDIGT] "Betreuungsgruppen ist kein Bedarf sondern das Angebot dazu":**
  alle 10 Checkbox-Labels von Leistungsnamen auf echte Bedarfs-/
  Situationsbeschreibungen umformuliert (Details: vorheriger Nachtrag).
- **[ERLEDIGT] "Mach die Gruppierungen zum ein/ausklappen":** natives
  `<details>/<summary>`-Akkordeon (3 Gruppen), Start offen.
- **[ERLEDIGT] René-Fund "Eingeklappt sehr unauffällig und übersehbar":**
  Akkordeon-Funktion war technisch korrekt (per echtem Mobile-Safari-UA auf
  Staging verifiziert, kein Layout-Bug) — nur die Kopfzeile selbst zu
  unauffällig (11px grauer Mono-Text). Fix: eigene Fläche mit Rand/Hover/
  15,5px fetter Schrift + größerem Plus-Symbol. Committed (`ad986b5`).
- **[ERLEDIGT] René-Auftrag "Prüfe tgl. PNOG-Entscheidungen, passe Seite an":**
  Sofort-Recherche gegen amtliche Primärquelle (Tagesordnung 69. Sitzung
  Gesundheitsausschuss, `bundestag.de`) ergab: PNOG ist NICHT final —
  Ausschuss schließt Beratung erst am 09.12.2026 ab, Bundestag-2./3.-Lesung
  vermutlich 11.12., Bundesrat vermutlich 18.12. (letztere zwei nur von
  Presse berichtet, nicht amtlich bestätigt). Pressemeldungen zu einer
  Koalitionseinigung (Verhinderungspflege "kehrt zurück", Sozialraumbudget
  entschärft) bewusst NICHT in die Live-Seite übernommen, da noch keine
  amtliche Beschlussempfehlung vorliegt — Details/Quellen in neuer Datei
  `pnog-status.md` (Referenzpunkt für die Routine).
- **[ERLEDIGT] Neue tägliche Cloud-Routine** `pflege-faktencheck-pnog-
  tagescheck` (`trig_01AqhwFshqFn9HbqGmpBNAHz`, Cron `0 5 * * *` UTC =
  06:00 Berlin Winterzeit, kein MCP-Connector angehängt): prüft täglich
  AUSSCHLIESSLICH amtliche Quellen (Bundestag-Tagesordnungen/
  Beschlussempfehlungen, gesetze-im-internet.de) gegen `pnog-status.md`,
  öffnet nur bei echter amtlicher Änderung einen PR mit Textvorschlag für
  `index.html` (DE+EN) — deployt NIE selbst, kein scp-/vServer-Zugriff im
  Routine-Environment. Verwaltung: https://claude.ai/code/routines/trig_01AqhwFshqFn9HbqGmpBNAHz
- **[OFFEN]:** Erster echter Lauf erst morgen früh — noch nicht beobachtet,
  ob der Workflow (PR-Erstellung bei Änderung) tatsächlich wie gedacht
  funktioniert.

## Nachtrag 2026-12-04 (4) — Erbringer-Infos + kritischer § 66→§ 70-SGB-XII-Fund + § 66 selbst ergänzt
René-Direktive: in Fallbeispielen/Rechner klären, WER eine Leistung
erbringen darf. `legal-compliance`-Agent fand dabei einen eigenständigen,
bereits LIVE auf Produktion stehenden Rechtsfehler.
- **[ERLEDIGT] Kritischer Fund:** Abschnitt `id="haushaltshilfe-sozialamt"`
  zitierte durchgängig „§ 66 SGB XII" — das ist tatsächlich eine andere
  Norm (125-€-Pauschale PG1, keine Einkommensprüfung). Die beschriebene,
  einkommensgeprüfte „Hilfe zur Weiterführung des Haushalts" steht richtig
  in § 70 SGB XII. Überall korrigiert (9 Stellen), DE+EN.
- **[ERLEDIGT] Erbringer-Hinweise ergänzt** (primärquellen-verifiziert):
  Verhinderungspflege (§ 39 Abs. 2/3 SGB XI, voller Jahresbetrag bei
  Drittem vs. Pflegegeld-2-Monate-Deckel bei naher Angehöriger),
  Entlastungsbetrag (§ 45a/45b SGB XI, nur anerkannte Angebote),
  Haushaltshilfe-Sozialamt (§ 70 SGB XII, KEINE Anerkennungspflicht —
  dabei eine bestehende, inhaltlich falsche Karte mitkorrigiert). Alle
  drei zusätzlich in die Rechner-Kacheln übernommen.
- **[ERLEDIGT] Nachtrag auf René-Nachfrage:** echten § 66 SGB XII
  ("Entlastungsbetrag bei Pflegegrad 1", 125 €) als eigene Leistung
  ergänzt, inkl. Vorrangregel § 63b SGB XII (§ 45b SGB XI geht vor — § 66
  wird erst nach dem PNOG-Wegfall 2027 relevant, dann aber der präzisere
  Nachfolger als das bisher allein zitierte, breitere § 70 SGB XII).
  Means-Test-Status von § 66 selbst textlich nicht eindeutig — ehrlich als
  offene Frage markiert, nicht geraten.
- **[ERLEDIGT] Verifikation:** `node --check`, Playwright DE+EN, 0 neue
  Konsolenfehler. Unabhängige `i18n-paritaet`-Gegenprüfung (zweiter
  echter Einsatz dieses Agenten): 7 Sprachpaare, 0 Faktendivergenzen —
  1 vorbestehender struktureller Fund (Rechtsgrundlagen-Modal komplett
  ohne EN-Fassung) gemeldet, nicht Teil dieses Auftrags.
- **[ERLEDIGT]** `~/.claude/agents/memory/legal-compliance.md` neu
  angelegt (existierte trotz mehrfacher „ergänzt"-Vermerke im
  Root-Manifest nie wirklich — Agent hat kein Write-Tool).
- Committed+gepusht (`49400ac`), auf Staging deployed, Produktion noch
  NICHT aktualisiert (wartet auf Renés Bestätigung).

## Nachtrag 2026-12-04 (2) — Financial Mapping: neuer "Nach Alltagsbedarf"-Modus im Leistungs-Rechner
René-Auftrag aus einem gepasteten XML-Block ("FinancialMapping": Entlastungsbetrag/
Verhinderungspflege/Reinigungskraft/Einkäufe) — nach Rückfrage zur Form (Rechner-
Erweiterung vs. Tabelle vs. reine Textergänzung) auf "neuer Modus im bestehenden
Leistungs-Rechner" festgelegt.
- **[ERLEDIGT]:** Pill-Toggle "Nach Pflegegrad"/"Nach Alltagsbedarf" im Rechner
  (`id="rechner"`). Neuer Modus: Auswahl eines Alltagsbedarfs (Reinigung/
  Haushaltsführung, Einkaufen, vorübergehende Ersatzpflege) zeigt sofort die
  passende Finanzierung — Entlastungsbetrag (131 €, § 45b SGB XI) mit Fallback
  Haushaltshilfe-Sozialamt (§ 66 SGB XII) für die ersten beiden, Verhinderungspflege
  (§ 39 SGB XI, 8 Wochen/Jahr) für Ersatzpflege, bewusst als andere Leistungsart
  dargestellt statt mit Haushaltshilfe vermischt. Nutzt ausschließlich bereits an
  anderer Stelle primärquellen-geprüfte Zahlen — keine neue Rechtsbehauptung.
- **[ERLEDIGT] Verifikation:** `node --check`-Äquivalent (Inline-Skripte) sauber,
  Playwright (Toggle, beide Bedarfswerte, DE/EN via `setLang()`, mobile 390px ohne
  Überlauf, 0 echte Konsolenfehler). Zusätzlich erster echter Einsatz des neuen
  `i18n-paritaet`-Agenten: 1 echter Fund (EN-Querverweis im Ergebnistext zitierte
  den Zielabschnitt nicht wortgleich — "Social welfare office household help"
  statt "Household help via the welfare office"), sofort behoben.
- Committed+gepusht (`4fddc5f`).
- **[OFFEN]:** Noch NICHT per `scp` live deployed — wartet auf Renés Bestätigung
  (Standing-Feedback: immer erst zeigen, bevor es live geht).

## Nachtrag 2026-12-04 (1) — Querformat-Fund: Suchpanel überlappte Eyebrow-Pill (behoben, LIVE deployed)
René-Fund per Screenshot ("Das passiert wenn man das Smartphone quer
nimmt") — Suchpanel überlappte den "Ratgeber · Pflege verstehen"-Pill.
- **[ERLEDIGT]:** Root-Cause gefunden: Breakpoint für die viewport-
  relative Panel-Positionierung lag bei 640px, der Header braucht aber
  real ~760-800px für eine Zeile (Menu+Logo+Notfall+Flyer+Suche+
  Zahnrad) — Querformat-Handys (iPhone SE 667px, iPhone 13 812px)
  brachen den Header auf 2 Zeilen um, ohne dass die alte Grenze griff.
  Schwelle auf 900px angehoben + Laufzeit-Absicherung per echter
  Header-Höhe (>100px = umgebrochen) für zukünftige Header-Änderungen.
- **[ERLEDIGT] Verifikation:** Playwright auf 667×375, 812×375, 390×844,
  1280×800 — Panel bleibt überall innerhalb der Viewport-Breite, `top`
  wird korrekt gegen die echte Header-Unterkante gemessen. Committed+
  gepusht (`c74bed2`, `e10c9fd`). Nach René-Freigabe per `scp` LIVE
  deployed, auf der echten Domain verifiziert (`grep -c` auf beide
  Code-Stellen, HTTP 200 mit echtem Browser-User-Agent).
- Das verbleibende Überlappen des Panels MIT der Eyebrow-Pille
  selbst (Dropdown liegt direkt unter dem Header) ist normales Overlay-
  Verhalten und bleibt bestehen — nur die Rand-Überlauf-/Fehlpositionierung
  im betroffenen Breitenbereich war der eigentliche Fehler.

## Nachtrag 2026-11-27 (13) — Neuer Download: Spickzettel fürs Pflegedienst-Telefonat
René brachte einen XML-strukturierten Leitfaden
("telefonischer_erstkontakt_pflegedienst") mit, der auflistet, welche
Infos ein Anrufer dem Pflegedienst geben sollte, damit die PDL trotz
gleichen Pflegegrads den tatsächlichen Zeitbedarf realistisch
einschätzen kann. Nach Rückfrage geklärt: soll eine neue, öffentliche
Checkliste auf der Website werden (nicht nur ein privates Dokument).
- **[ERLEDIGT]:** Zu `spickzettel-pflegedienst-telefonat.pdf` verdichtet
  (Playwright `page.pdf()`, Stil an die bestehende
  `checkliste-pflegedienst.pdf` angelehnt). Ergänzt diese bewusst, statt
  sie zu ersetzen: bestehende Checkliste = Fragen AN den Pflegedienst,
  neuer Spickzettel = Infos FÜR den Pflegedienst (Kognition/
  Beweglichkeit/Vorbereitung durch Angehörige/vorhandene Hilfsmittel),
  inkl. Fallbeispiel (zwei PG-3-Fälle mit sehr unterschiedlichem
  Zeitbedarf).
- **[ERLEDIGT]:** Download-Link in Abschnitt "Pflegedienst finden",
  Schritt 2 ("Mehrere Anbieter anfragen"), direkt neben dem bestehenden
  Checklisten-Link, DE+EN. `stats-aggregate.js` (`DOWNLOAD_PFADE`) um
  den neuen Pfad erweitert — lokale UND Server-Kopie
  (`/opt/pflege-fakten-stats/`) synchron gehalten, analog
  bestehendem Zwei-Stellen-Muster.
- **[ERLEDIGT] Verifikation:** Playwright bestätigt beide Links (DE/EN)
  im DOM, Live-PDF per `curl` mit HTTP 200 erreichbar. Committed+
  gepusht (`1b76278`).
- **[OFFEN]:** Kein `pflege-diagnostik`/`legal-compliance`-Zweitprüfer-
  Lauf (Komplexitäts-Gate) — Inhalt ist rein organisatorisch (keine
  neuen Rechts-/Fachbehauptungen, nur bereits an anderer Stelle
  etablierte SGB-XI-Grundsätze in Stichpunktform wiedergegeben).

## Nachtrag 2026-11-27 (12) — Button-Text zentrierte sich bei Zeilenumbruch, jetzt generell linksbündig
René-Fund per Screenshot: In der "Auf dieser Seite"-Box zentrierte sich
die zweite Zeile eines zweizeiligen `.toclink`-Eintrags sichtbar, obwohl
die erste Zeile und der Rest der Seite linksbündig wirkten.
- **Root-Cause:** `<button>` hat im User-Agent-Stylesheet standardmäßig
  `text-align:center` — bei einzeiligem Text unsichtbar (Text füllt die
  Buttonbreite ohnehin aus), erst bei Zeilenumbruch wird die Zentrierung
  der zweiten Zeile sichtbar.
- **[ERLEDIGT]:** Statt nur `.toclink` zu patchen, René-Vorgabe "Texte
  immer linksbündig" als generellen Reset durchgesetzt:
  `button{text-align:left}` ganz am Anfang des Stylesheets (niedrige
  Spezifität — bestehende, bewusst zentrierte Button-Klassen mit eigener
  `text-align`-Regel bleiben unverändert, Klassen-Selektoren haben
  Vorrang). Verhindert denselben Bug an jeder anderen Button-Klasse mit
  potenziell mehrzeiligem Text, nicht nur an der einen gemeldeten Stelle.
- **[ERLEDIGT] Verifikation:** Playwright bestätigt `.toclink` jetzt
  `text-align:left`; flex-basierte Buttons (`.entry-btn` u. ä., deren
  Zentrierung über `justify-content` statt `text-align` läuft)
  unverändert. Live deployed, per `curl` gegengeprüft, committed+
  gepusht (`aa5639f`).

## Nachtrag 2026-11-27 (11) — Suchpanel-Überlauf auf schmalen Bildschirmen behoben
René-Fund per echtem Geräte-Screenshot direkt nach Nachtrag (10): das
Suchpanel (`absolute`, `left:0` relativ zum Lupen-Button) lief auf
schmalen Viewports über den rechten Bildschirmrand hinaus — der Button
sitzt früh im Header, nicht am rechten Rand wie `.settings-btn`. Mein
vorheriger Playwright-Mobiltest (iPhone-13-Emulation, 390px) hatte die
reale Button-Position im LIVE-Header nicht korrekt abgebildet und den
Fund verpasst.
- **[ERLEDIGT]:** Ab 640px Breite wechselt `.gsearch-panel` per Media
  Query auf `position:fixed` mit `left:16px; right:16px` (viewport-
  relative Breite statt button-relativ). `top` wird zur Laufzeit gegen
  die tatsächliche `header.nav`-Unterkante gemessen (`getBoundingClientRect()`),
  da der Header selbst auf sehr schmalen Breiten auf 2 Zeilen umbricht —
  eine fest einprogrammierte Pixelzahl wäre unzuverlässig gewesen.
  Desktop-Verhalten (button-relatives Panel) unverändert, da die
  Media-Query nur unterhalb 640px greift.
- **[ERLEDIGT] Verifikation:** 390px- UND 360px-Viewport per Playwright
  — Panel bleibt jetzt vollständig im sichtbaren Bereich, Header wird
  nicht überlappt. Alle bestehenden Funktionstests (DE/EN-Treffer,
  Leertreffer, Escape) erneut grün. Live deployed, per `curl`
  gegengeprüft, committed+gepusht (`e7fbf4d`).
- **Lehre:** Ein Mobile-Emulations-Test, der nur Breite×Höhe simuliert,
  deckt nicht automatisch die echte Button-Position im tatsächlichen
  Header auf — bei button-relativ positionierten UI-Elementen lohnt sich
  ein Blick auf die tatsächliche horizontale Position im Header, nicht
  nur ein pauschaler "passt-rein"-Breitencheck.

## Nachtrag 2026-11-27 (10) — Globale Suchleiste im Header (Lupe) mit Treffer-Dropdown
René-Auftrag "Implementiert noch eine Suche" — nach Rückfrage geklärt:
eine zweite, von JEDER Themenseite aus erreichbare Suche (Lupen-Icon,
Dropdown mit passenden Treffern), nicht nur die bestehende
`#topic-search` auf der Startseite (die nur eine sichtbare Kartenliste
filtert, nicht von Themenseiten aus erreichbar).
- **[ERLEDIGT]:** Neuer Header-Button `.gsearch-wrap`/`#gsearch-btn`
  (Lupen-SVG), Panel mit Input + Live-Trefferliste. Nutzt dieselbe
  Datenquelle wie `#topic-search` (`#start .topic-card`-Elemente,
  existieren immer im DOM, auch bei verborgener Startseite). Pro
  Treffer: Titel + Snippet, Klick → `jump()` zum Thema + Panel schließt.
  DE/EN-sprachbewusst (filtert auf den `data-i18n`-Zweig der aktuellen
  Sprache, max. 1 Treffer je Thema-ID auch wenn beide Sprachversionen im
  DOM liegen). Escape/Außenklick schließt (gleiches Muster wie
  `.settings-wrap`), Leertreffer-Hinweis bei 0 Treffern.
- **[ERLEDIGT] Verifikation:** Playwright-Läufe — Suche funktioniert von
  einer TIEFEN Themenseite aus (nicht nur Startseite), DE+EN-Treffer,
  Leertreffer-Fall, Escape-Verhalten, Mobile-Viewport (Panel passt in
  Breite, 358px bei 390px Viewport). Live deployed, per `curl`
  gegengeprüft, committed+gepusht (`6058554`).
- **[OFFEN]:** Keine Tastatur-Navigation innerhalb der Trefferliste
  (Pfeiltasten) — nur Maus-/Touch-Klick und Enter im Suchfeld (kein
  eigenes Submit-Verhalten definiert, erster Treffer wird nicht
  automatisch hervorgehoben). Bei Bedarf nachrüstbar.

## Nachtrag 2026-11-27 (9) — Grimmige Vollprüfung abgeschlossen: 2 echte Funde behoben, 1 Fund widerlegt
Fortsetzung von Nachtrag (8). Fork hat alle ~35 Abschnitte durchgeprüft
(1. Versuch am Session-Nutzungslimit gescheitert, 2. Versuch nach Reset
erfolgreich, 311k Tokens/28 Tool-Calls/250s). Jeden gemeldeten Fund VOR
Übernahme gegen die echte Quelle geprüft, nicht blind übernommen:
- **Behoben (echt):** "hilfe-zur-pflege"-Footnote widersprach der
  eigenen "entlastungsbetrag"-Sektion — suggerierte, der 131-€-
  Entlastungsbetrag sei bei Pflegegrad 1 nur über das einkommensgeprüfte
  § 66 SGB XII erreichbar, dabei gilt § 45b SGB XI automatisch für ALLE
  Pflegegrade 1-5 ohne Prüfung. Footnote korrigiert (DE+EN).
- **Behoben (echt, geringere Schwere):** "hausnotruf"-Voraussetzungen
  las sich wie ein drittes, eigenständiges Ausschlusskriterium
  (genereller Telefon-Unvermögen) statt der gemeinten situativen
  Hilflosigkeit (z. B. nach einem Sturz). Mit Beispiel klargestellt (DE+EN).
- **ABGELEHNT nach Primärquellen-Check:** Fork behauptete, vierteljährliche
  Beratungseinsätze seien bei Pflegegrad 4/5 Pflicht statt nur
  halbjährlich — per `WebFetch` direkt gegen gesetze-im-internet.de/
  sgb_11/__37.html verifiziert (wortwörtliches Zitat eingeholt): § 37
  Abs. 3 Satz 1 SGB XI sagt "haben...abzurufen" (Pflicht, halbjährlich,
  Grad 2-5), Satz 1 Halbsatz 2 "können...in Anspruch nehmen" (optional,
  vierteljährlich, nur Grad 4/5) — exakt umgekehrt zur Fork-Behauptung.
  Bestehender Seitentext war bereits korrekt, unverändert gelassen.
- Alle Änderungen live deployed + per `curl` gegengeprüft, committed+
  gepusht (`7dbe4bc`).
- **Lehre (für künftige Agent-/Fork-Läufe zu Rechtsfragen):** ein Fund
  mit plausibel klingender Begründung ist kein Beweis — bei jeder
  Rechtsbehauptung mit Pflicht/Optional-Unterscheidung lohnt sich ein
  direkter Primärquellen-Zitat-Check, auch wenn der Fund vom eigenen
  Fork-Aufruf stammt, nicht nur bei fremden Quellen.
- **[OFFEN]:** Kein separater `legal-compliance`-Zweitprüfer-Lauf
  (Komplexitäts-Gate) — eigene Primärquellen-Verifikation statt
  Agentenlauf, konsistent mit dem gesamten heutigen Verlauf.

## Nachtrag 2026-11-27 (8) — Reload-Scroll-Fix + generisches Neuigkeiten-Overlay + 2 Missverständlichkeits-Funde behoben (grimmige Vollprüfung: Fortsetzung + Abschluss in Nachtrag (9))
- **[ERLEDIGT] Reload springt zum Anfang:** `history.scrollRestoration =
  'manual'` (ganz am Anfang von `<head>`, muss vor jedem Layout gesetzt
  werden) + `window.scrollTo(0,0)` in der Init-Logik. Browser-nativer
  Scroll-Restore hielt bisher die alte Position über einen Reload hinweg.
  Playwright-verifiziert (scroll auf 2000px, reload, Ergebnis 0px).
- **[ERLEDIGT] Generisches "Neuigkeiten"-Overlay:** neues
  `SITE_NEUIGKEITEN`-Array (von Hand gepflegt) ergänzt das bestehende
  rechtliche Freigabe-Overlay (`facts`/`aenderungen.json`) um
  redaktionelle Seitenänderungen, unabhängig vom rechtlichen Freigabe-
  Status — gleiche Dialog-/Dismiss-Mechanik, "Neu seit"- statt "Gültig
  ab"-Badge je nach `kind`. Aktuell befüllt mit dem neuen Haushaltshilfe-
  Abschnitt + dem SGB-XI-Fallbeispiel.
- **[ERLEDIGT] 2 echte Missverständlichkeits-Funde (René-Screenshots):**
  (a) "leistungen"-Abschnitt: "die restlichen 40% des Pflegegeldes werden
  dann anteilig ausgezahlt" klang nach einer weiteren, unspezifizierten
  Kürzung — jetzt klargestellt: exakt 40% des VOLLEN Pflegegeld-Betrags.
  Neues Beispielgeschichte-Callout (Frau N., Pflegegrad 3, konkrete
  Eurobeträge: 898,20€/239,60€) ergänzt, passend zum bestehenden
  Seitenmuster. (b) "haushaltshilfe-sozialamt": "Fürsorgeleistung" +
  Bürgergeld-Vergleich erzeugten den falschen Eindruck, man müsse
  bereits Sozialhilfe-/Bürgergeld-Empfänger sein — neuer Klarstellungs-
  Callout direkt nach dem Lead-Absatz (DE+EN).
- **[LAUFEND] Grimmige Vollprüfung:** René-Auftrag "Sieh dir nochmal
  alle Seiten grimmig durch und achte auf Missverständlichkeiten" — alle
  ~35 Themenabschnitte werden systematisch auf dasselbe Fehlermuster
  geprüft (Wortwahl erzeugt strengeren/exklusiveren Eindruck als
  rechtlich zutrifft, vage Prozent-/Betragsangaben). Noch nicht
  abgeschlossen, Fortsetzung folgt in einem eigenen Nachtrag.
- Alle Änderungen live deployed + per `curl` gegengeprüft, committed+
  gepusht (`53fcecb`).
- **[OFFEN]:** Kein `legal-compliance`-Zweitprüfer-Lauf (Komplexitäts-
  Gate, direkte René-Anweisung mit "Dringend", eigene Primärquellen-/
  Logik-Verifikation statt Agentenlauf — die Beispielgeschichte nutzt nur
  bereits an anderer Stelle verifizierte Zahlen).

## Nachtrag 2026-11-27 (7) — Zurück-Button fehlte nach Sprung zu Innen-Anker, jetzt strukturell behoben
René-Fund per Screenshot: "Wenn die Kraft nachlässt"/Belastungs-
Selbstcheck zeigte keinen Zurück-Button. **Root-Cause:** `jump()` trug
nur beim Sprung zu einem `.topic`-Element einen Eintrag in
`topicHistory` ein — Sprünge zu einem Innen-Anker (z. B.
`belastungstest-de`, kein `.topic`-Element) liefen durch einen separaten
`else`-Zweig ganz ohne History-Push. Beide Fälle laufen jetzt durch
dieselbe Reveal+History-Logik (`targetTopic` wird einheitlich über
`el.classList.contains('topic') ? el : el.closest('main > section.topic')`
ermittelt), die Zweige unterscheiden sich nur noch im finalen Scroll-
Ziel. Lokal per Playwright verifiziert (Innen-Anker-Sprung UND normaler
Themen-Sprung beide korrekt), live deployed, committed (`555dbbd`).
René hat den Fix anschließend live bestätigt ("jetzt habe ich... den
Zurück-Button der zur letzten aufgerufenen Seite führt").

## Nachtrag 2026-11-27 (6) — SGB-XII-Fakten ins facts-Backend aufgenommen
Fortsetzung von Nachtrag (4): der bestehende `crawl.js`/Newsletter-
Mechanismus deckte bisher nur 7 SGB-XI-Fakten ab, nicht die neuen SGB-
XII-Zahlen des Haushaltshilfe-Sozialamt-Abschnitts. `server/db.js`
(CHECK-Constraint-Migration für `source_type: 'sgb12_html'`, 3 neue
Fakten: Regelbedarfsstufe 1/Schonvermögen §90/Einkommensgrenze §85),
`scrapers/index.js` (Routing auf den bestehenden generischen HTML-
Scraper, keine neue Datei nötig), `server.js` (Aufruf von
`seedSgb12IfMissing()` beim Start). Migration vor dem Live-Deploy gegen
eine ECHTE Kopie der Produktions-DB getestet (`sqlite3 .backup`, nicht
nur `cp` — WAL-Modus hätte sonst nur die 4-KB-Kopfseite kopiert, ein
reales Near-Miss beim ersten Backup-Versuch, rechtzeitig per
Größenvergleich gegen die bekannten Tages-Backups bemerkt und korrigiert
BEVOR die Migration lief). `integrity_check=ok`, `foreign_key_check`
leer, Idempotenz bestätigt. Live deployed (Service kurz gestoppt,
Dateien per `md5`/`md5sum` gegengeprüft, `GET /api/public/facts` zeigt
alle 3 neuen Einträge), committed (`d929cc7`).
- **[OFFEN]:** Noch kein echter `crawl.js`-Lauf gegen diese 3 neuen
  Fakten beobachtet (nächster wöchentlicher Timer-Lauf, Mo 03:00).

## Nachtrag 2026-11-27 (5) — Belastungs-Selbstcheck zusätzlich unter "unsicher" verlinkt
Kein Bug — René zeigte per Screenshot, dass auch bei der Situation "Ich
weiß noch nicht, ob ein Pflegegrad nötig ist" ein Zugang zum Belastungs-
Selbstcheck sinnvoll ist. `SITUATIONS.unsicher` um `'belastungstest'`
als vierten (sekundären) Eintrag erweitert — "Der Pflegegrad" bleibt
primärer Einstieg dieser Situation. Lokal + live per Playwright
verifiziert, deployed, committed (`60b0bc4`).

## Nachtrag 2026-11-27 (4) — Overlay "Offizielle Änderungen" ans Frontend angebunden + RemoteTrigger erweitert
René-Auftrag (Fortsetzung der SGB-XII-Runde): "alle offiziellen Änderungen
die der User sieht müssen als overlay beim öffnen der Seite angezeigt
werden, alle Neuerungen die noch in Verhandlung sind als newsletter".
- **[FUND]:** `server/` (facts/drafts/pendingOverlay, `GET /api/public/
  facts`, s. `server/lib/resolveEffectiveValue.js`) war bereits
  vollständig gebaut und live erreichbar (`https://pflege-faktencheck.de/
  api/public/facts` liefert echte Daten), wurde aber nie von `index.html`
  aufgerufen (`grep "api/public"` → 0 Treffer vor diesem Fix). Die
  Newsletter-Seite der Anforderung ("in Verhandlung → Newsletter")
  existiert bereits generisch über `server/crawl.js` +
  `broadcastLegalChange()` — sendet jeden neu erkannten, noch nicht
  freigegebenen Fund sofort an alle bestätigten Abonnenten, Oton-Zitat
  ohne eigene Interpretation (René-Entscheidung 2026-11-16).
- **[ERLEDIGT] Overlay:** neues `checkAenderungen()` in `index.html`,
  läuft beim Seitenaufruf. Liest (a) `/api/public/facts` (DB-gestützte
  Admin-Freigaben mit künftigem Stichtag) und (b) neue, statische
  `aenderungen.json` (Repo-Root, für den DB-losen täglichen
  RemoteTrigger-Direkteditier-Pfad). Zeigt ein Dialog-Overlay (reuse
  `.contact-modal`-Pattern) mit Label/Oton-Text/Quelle/"Mehr dazu"-Sprung
  zum betroffenen Abschnitt, DE+EN. Dismiss per `localStorage`
  (`pfk_aenderungen_dismissed_v1`, Key je Fakt+Stichtag — ein neuer
  Stichtag für denselben Fakt zeigt sich also erneut). Best-effort:
  jeder Fetch in eigenem try/catch, Seite bleibt bei Serverausfall/
  fehlender Datei unverändert funktionsfähig (lokal + live gegen eine
  echte HTTP-Mock-Antwort per Playwright verifiziert: Overlay erscheint,
  "Mehr dazu" springt korrekt + schließt, nach Reload bleibt es dismissed).
- **[ERLEDIGT] RemoteTrigger erweitert** (`trig_01WWDsXGWAFHtYWi1g4Lzk7m`):
  vierte Primärquelle `gesetze-im-internet.de/sgb_12` (§§ 2, 27, 66, 85,
  87, 90) + jährliche BMAS-Regelbedarfsstufen-Bekanntmachung ergänzt
  (deckt den neuen Haushaltshilfe-Sozialamt-Abschnitt ab). Neuer Schritt
  11: bei jeder echten, primärquellen-belegten Korrektur zusätzlich
  einen Eintrag in `aenderungen.json` schreiben (Format vorgegeben,
  inkl. `abschnitt` für den "Mehr dazu"-Sprung), immer im selben Commit
  wie die `index.html`-Änderung. Per `RemoteTrigger action:"update"`
  gesetzt, HTTP 200 bestätigt.
- **[OFFEN]:** `server/db.js`/`crawl.js`/`scrapers/` decken aktuell nur
  7 SGB-XI-Fakten ab (Seed-Daten) — die neuen SGB-XII-Zahlen
  (Regelbedarfsstufe 1, Schonvermögen) sind NICHT in diesem DB-Backend
  erfasst, daher läuft für sie (noch) nicht der Newsletter-Pfad bei
  unbestätigten Funden, nur der tägliche Direkt-Korrektur-Pfad über
  `aenderungen.json`. Eine Erweiterung von `db.js`/`crawl.js` um
  `source_type: 'sgb12_html'` (SQLite-CHECK-Constraint-Migration nötig,
  da `ALTER TABLE` keine CHECK-Änderung unterstützt) ist ein separater,
  bewusst zurückgestellter Folgeauftrag — kein Datenverlust-Risiko,
  da rein additiv.
- **[OFFEN]:** Kein `legal-compliance`/`security-privacy`-Zweitprüfer-
  Lauf (Komplexitäts-Gate, direkte René-Anweisung, reine Frontend-
  Anbindung eines bereits geprüften Backends ohne neue Rechts-/
  Datenschutzinhalte).
- **Nebenbefund (René-Rückfrage, aufgeklärt):** Ein Screenshot zeigte
  `file:///Users/kriegrene/Development/...` in der Safari-Adresszeile
  nach einem vermeintlichen Besuch einer Unterseite — verifiziert als
  Fehlalarm: ein lokal offener Test-Tab (Datei-Protokoll), nicht die
  Live-Seite. Code-Audit bestätigt 0 Treffer für jeden lokalen Pfad/
  `file://`-String in `index.html`, keine `pushState`/`location.href`-
  Schreibzugriffe — technisch ist ein Adresszeilen-Leck von `https://`
  auf `file://` durch die Seite selbst ausgeschlossen.

## Nachtrag 2026-11-27 (3) — Zurück-Button-Scroll-Fix + Belastungs-Selbstcheck direkt aus Situationswahl
René-Direktive "Dringend", zwei separate Funde:
- **[ERLEDIGT] Zurück-Button:** `#go-back-btn` (`goBack()`/`jump()`) sprang
  zwar zur richtigen Themenseite zurück, aber immer an deren Seitenanfang
  statt an die exakte Stelle, von der aus weitergesprungen wurde.
  `topicHistory` merkt sich jetzt zusätzlich `scrollY` der verlassenen
  Seite (`{id, scrollY}` statt nur `id`), `jump()` stellt diese Position
  bei `isBack` wieder her statt pauschal `scrollTo(0,0)`.
- **[ERLEDIGT] Belastungstest direkt erreichbar:** René-Fund per
  Screenshot — der Situationsknopf "Ich bin selbst erschöpft" führte nur
  zur allgemeinen Übersichtsseite "Wenn die Kraft nachlässt"; der
  7-Fragen-Selbstcheck darin war nur EIN Baustein unter mehreren Karten/
  Hotline-Hinweisen, nicht sofort sichtbar. Neuer, sprachspezifischer
  Anker `#belastungstest-de`/`#belastungstest-en` direkt auf der
  Selbstcheck-Callout-Box, als primärer (`→ Hier starten`) Eintrag vor
  `angehoerige-staerken` in `SITUATIONS.erschoepft` eingefügt. Label
  bewusst "Belastungs-Selbstcheck" statt "ZBI" (bestehende Code-Doku bei
  `ERSCHOEPFUNG_FRAGEN` besteht explizit darauf, dass dies NICHT das
  lizenzpflichtige Zarit Burden Interview ist — Konstante erhalten).
  Dabei einen latenten Bug in `jump()` behoben: ein Sprung zu einem
  Innen-Anker (kein `.topic`-Element) deckte die umgebende, ggf. gerade
  verborgene Topic-Section nicht auf — `scrollIntoView` auf ein Element
  in einer `hidden`-Section hat keine Wirkung. `jump()` sucht jetzt per
  `el.closest('main > section.topic')` die Elternsektion und zeigt sie
  zuerst, bevor zum Anker gescrollt wird.
- **Verifikation:** `node -e new Function(...)` über alle `<script>`-Blöcke
  (0 Syntaxfehler) + echter Playwright-Lauf lokal (DE+EN): Klick auf
  "Ich bin selbst erschöpft" → primärer Button → `#belastungstest-de`/
  `-en` sichtbar mit realer BoundingBox (Höhe ~672px, nicht 0) — Widget
  ist direkt erreichbar, kein Scroll-durch-Übersicht mehr nötig.
- Deployed via `scp` (Produktions-Pattern, kein Git-Pull auf dem Server)
  nach `/var/www/pflege-fakten/index.html`, live per `curl` gegengeprüft
  (neue IDs + SITUATIONS-Eintrag im ausgelieferten HTML vorhanden).
  Committed+gepusht (`52a6863`).
- **[OFFEN]:** Kein `legal-compliance`/`accessibility-a11y`-Zweitprüfer-
  Lauf (Komplexitäts-Gate, direkte René-Anweisung mit "Dringend", reine
  Navigations-/UX-Korrektur ohne neue Rechts-/Fachinhalte).

## Nachtrag 2026-11-27 — Eigenanteil-Rechner-Fund behoben + neuer Themenabschnitt Haushaltshilfe/Sozialamt
René-Direktive "Dringend", zwei Teile:
- **[ERLEDIGT] Korrektur:** "Eigenanteil-Rechner" zeigte nur den Leistungsbetrag
  der Pflegekasse pro Pflegegrad, nicht den tatsächlichen Eigenanteil (ohne
  Einzelfall-/Einrichtungskosten nicht seriös berechenbar — Tool selbst
  weist das bereits im Footnote-Text aus). Konsistent zu "Leistungs-Rechner"/
  "Benefit calculator" umbenannt (4 Stellen), Lead-Text um Klarstellung
  ergänzt (DE+EN). Kein Rebuild der Berechnung nötig — nur das Label war
  irreführend, die Zahlen selbst waren korrekt.
- **[ERLEDIGT] Neuer Themenabschnitt "Haushaltshilfe über das Sozialamt"
  (§ 66 SGB XII):** aus Renés strukturierter Vorlage verarbeitet. Kernzahlen
  vorab per WebSearch gegen echte Primärquellen verifiziert (563 €
  Regelbedarfsstufe 1 2026, Nullrunde; 10.000 €/20.000 € Schonvermögen
  § 90 SGB XII) statt ungeprüft übernommen. PNOG-2027-Reformeffekt
  (Entfall 131-€-Entlastungsbetrag bei PG1), § 85 Einkommensgrenze-Formel
  inkl. Beispiel, § 87 Überschreitungs-Regelung, Bürgergeld-Abgrenzung.
  Schonvermögen bewusst NICHT dupliziert (Querverweis auf bestehenden
  Abschnitt). Sidebar-Tab, 2 Topic-Cards DE+EN, next-nav-Kette,
  LEGAL_HTML-Quellen ergänzt.
- Beide Änderungen in EINER Datei (`index.html`), gemerged mit 2
  bereits bestehenden, aber noch nicht deployten Commits aus einer
  anderen Session (Pflege-WG-Anschubfinanzierung 2.613 €/10.452 €,
  Hausnotruf-Zuschuss 27 €) — alle drei Fixes jetzt gemeinsam live.
- **[OFFEN]:** Kein `legal-compliance`-Zweitprüfer-Lauf (Komplexitäts-
  Gate, direkte René-Anweisung mit "Dringend", eigene Primärquellen-
  Verifikation durchgeführt statt Agentenlauf).

## Nachtrag 2026-11-21 (36) — Nächtliche Content-Automatisierung + echtes Favicon für Google
René-Direktive: tägliche Automatisierung analog EvidenzKompass, explizit OHNE Freigabe-Pflicht
(überschreibt die ursprüngliche Scoping-Entscheidung vom 2026-11-15 "Freigabe-Pflicht vor
Live-Schaltung" für dieses Silo — bewusste, von René getroffene Aufhebung).
- **Cloud-Routine** `trig_01WWDsXGWAFHtYWi1g4Lzk7m` ("Pflege-Faktencheck Daily Content
  Update"), täglich 03:00 UTC: prüft SGB-XI/BMG/MD-Bund-Primärquellen gegen die Zahlen-/
  Fristen-/Paragrafen-Stellen in `index.html` (keine JSON-Struktur wie bei EvidenzKompass,
  daher Prüfung bei jedem Lauf gegen die echte Quelle statt gegen ein Änderungs-Datum),
  committet+pusht direkt nach `origin main` ohne Zwischenschritt.
- **Server-seitiger Pull-Deploy** (`devops-infra`): neuer read-only Deploy-Key für
  `Renekrieg1401/YNA` (GitHub Key-ID 170689938), Checkout `/opt/pflege-faktencheck-src/`,
  Pull-Skript `/opt/pflege-faktencheck-pull-deploy.sh` (nur `index.html`+Icons, NICHT
  `dashboard/`/`server/`), systemd-Timer `pflege-faktencheck-pull.timer` (05:00 Berlin).
  Bestehendes Dashboard/Newsletter-System nachweislich unberührt (Hash-Vergleich vorher/
  nachher identisch). Backup der alten `index.html` unter `/opt/pflege-fakten-backups/`.
- **Google-Icon-Fund behoben:** `seo-technisch` bestätigte gegen Googles eigene Dokumentation,
  dass die bisherige Inline-SVG-Data-URI als `<link rel="icon">` kein von Google unterstütztes
  Format/keine crawlbare Ressource ist. `frontend-ui` hat `favicon-192.png`/`favicon-32.png`
  (aus dem bestehenden `apple-touch-icon.png`-Artwork abgeleitet, keine neue Grafik) ergänzt +
  `index.html`-Head korrigiert, Commit `af9a1a0` gepusht. Zieht beim nächsten Pull-Lauf
  automatisch auf den Server.
- **[OFFEN]:** Erster echter automatischer Lauf (03:00/05:00) noch nicht abgewartet — nur
  manuell getestet. Google braucht laut eigener Doku zusätzlich mehrere Tage/Wochen, bis ein
  neues Favicon in Suchergebnissen erscheint, selbst nach korrektem Fix. Keine GSC-
  Neuindexierung ausgelöst (kein Zugriff auf Renés Search-Console-Konto von hier aus).
- **[KORREKTUR-POTENZIAL]:** Kein `testing-qa`/`quality-management`-Lauf für diese Kette
  (Einzelaufgaben jeweils unter der Agent-Schwelle bzw. reine Infra-Konfiguration ohne
  Code-Fund) — bei Bedarf nachholen, falls der erste automatische Lauf unerwartetes Verhalten
  zeigt.

## Nachtrag 2026-11-19 (35) — Google-Indexierung geprüft, kein technischer Fehler
René-Frage "Auf Google Suche ist meine Webseite noch nicht zu finden" geprüft.
- **[ERLEDIGT] Diagnose:** `robots.txt` erlaubt Crawling, `sitemap.xml`
  liefert korrekt die Startseite (200), kein `noindex`-Meta-Tag, kein
  blockierender `X-Robots-Tag`-Header — technisch alles sauber. Whois
  zeigt die Domain erst seit 15.11.2026 registriert (4 Tage alt),
  `site:pflege-faktencheck.de` liefert bei Google noch keine Treffer.
  Ursache: ganz neue Domain ohne Backlinks, noch nicht gecrawlt — kein
  Bug auf unserer Seite.
- **René-Entscheidung:** einfach abwarten, keine Google-Search-Console-
  Anmeldung und kein SEO-Tiefenaudit gewünscht. Kein Code-/Server-
  Änderung in diesem Schritt nötig/erfolgt.

## Nachtrag 2026-11-19 (34) — Heading-Hierarchie-Fix (212 Kartentitel h3→h4) umgesetzt + deployed
René-Direktive "Offene erledigen" zum ersten der 2 in Nachtrag 33 als
offen benannten Punkte.
- **[ERLEDIGT]:** `<div class="card"><h3>...</h3>` → `<h4>` an exakt 212
  Stellen (Python-Regex, verifiziert 0 verbleibende Treffer danach).
  Bewusst NICHT angefasst: 68 `<button class="topic-card">`-Navigations-
  kacheln auf der Startseite und ~12 `.group-heading h3`-Kategorie-
  Überschriften — beide ein anderes Strukturmuster (Navigation statt
  verschachtelter Inhalt), nicht vom ursprünglichen a11y-Befund erfasst.
  CSS-Selektor `.card h3`→`.card h4` mitgezogen (einzige Fundstelle),
  keine JS-Abhängigkeit vom alten Selektor gefunden (grep leer).
- **[ERLEDIGT] Verifikation:** Playwright-Heading-Outline am Demenz-
  Abschnitt bestätigt korrekte Schachtelung (h2→h3→h4), Screenshot-
  Vergleich zeigt 0 optische Änderung, 0 echte JS-Fehler (einzige
  Meldung: erwarteter `sendBeacon`-file://-Artefakt).
- **[ERLEDIGT] René-Freigabe eingeholt** (Screenshot gezeigt, AskUserQuestion
  "Ja, push + deploy") vor Push/Deploy — Standing-Regel "Show before going
  live" eingehalten.
- **[ERLEDIGT] Barrierefreiheitserklärung korrigiert:** Text spiegelt jetzt
  ehrlich den Teil-Fix (212 Stellen behoben, Navigationskacheln/Gruppen-
  überschriften bewusst unverändert, nicht stillschweigend als vollständig
  behoben deklariert).
- **[ERLEDIGT] Deploy:** `git push` (Commits `4c76442`, `27fee2c`) +
  `scp` nach `/var/www/pflege-fakten/index.html`, live verifiziert
  (238 `<h4>`-Tags via Browser-UA-curl, Dateigröße identisch zu lokal).
- **[ERLEDIGT] AVV-Prüfung (Auftragsverarbeitungsvertrag/Art. 28 DSGVO):**
  primärquellen-verifiziert gegen Googles eigenen Workspace-DPA-Vertragstext
  — ein kostenloses `@gmail.com`-Konto bietet KEINEN AVV, nur zahlende
  Workspace-Kunden erhalten diesen. René-Entscheidung (3 Optionen
  vorgelegt): Wechsel zu Brevo (kostenloser Tarif, 300 Mails/Tag, AVV
  automatisch im Setup, Rechenzentrum Deutschland).
  - `mailer.js`: SMTP-Transport auf `smtp-relay.brevo.com` umgestellt,
    neue Env-Vars `BREVO_SMTP_LOGIN`/`BREVO_SMTP_KEY`/`MAIL_FROM`.
  - Datenschutzerklärung (Punkt 5+7): Brevo GmbH (Köpenicker Str. 126,
    10179 Berlin) als Auftragsverarbeiter benannt — Nebenbefund dabei
    behoben: Punkt 7 behauptete bisher fälschlich "keine Weitergabe an
    Dritte", ohne den damaligen Gmail-Versand zu erwähnen.
  - Server-`.env`: alte `SMTP_USER`/`SMTP_APP_PASSWORD` (Gmail-App-
    Passwort) durch leere `BREVO_SMTP_LOGIN`/`BREVO_SMTP_KEY`-Platzhalter
    ersetzt, Backup vor Änderung angelegt (`.env.bak-2026-11-19-brevo-
    migration`), Service neu gestartet (bleibt stabil ohne Credentials,
    `buildTransport()` liefert `null`, kein Crash).
  - Commit `eebf7dc`, gepusht + live deployed (index.html + mailer.js),
    live verifiziert (Text online, Service aktiv, 0 Fehler im Log).
- **[ERLEDIGT] Brevo-Account von René selbst eingerichtet** (Absender
  `pflegefaktencheck@gmail.com` per Single-Sender bestätigt, SMTP-
  Zugangsdaten erzeugt) — echte Werte in `/opt/pflege-fakten-server/.env`
  eingetragen (`BREVO_SMTP_LOGIN`/`BREVO_SMTP_KEY`), Service neu gestartet.
  Dabei eigenständiger Blocker gefunden+behoben: Brevo sperrt SMTP-Logins
  standardmäßig nach nicht-autorisierter Quell-IP (`525 Unauthorized IP
  address`) — Server-IP `212.132.117.130` von René im Brevo-Dashboard
  autorisiert (Registerkarte "Unauthorized IP addresses" → genehmigen).
- **[ERLEDIGT] Vollständiger Ende-zu-Ende-Test** (echte Anmeldung über die
  Live-API mit Renés eigener Adresse, kein Mock): `nodemailer.verify()`
  OK, Bestätigungsmail UND Willkommensmail beide real angekommen und von
  René bestätigt. Test-Datensatz danach aus der Produktions-DB gelöscht.
  AVV-Lücke damit vollständig geschlossen — Newsletter-Versand läuft jetzt
  ausschließlich über einen Dienst mit gültigem Art.-28-AVV.
- **[OFFEN]:** Altes Gmail-App-Passwort (war im Klartext in der alten
  `.env`, jetzt funktional ungenutzt) sollte René bei Gelegenheit in den
  Google-Kontoeinstellungen widerrufen.

## Nachtrag 2026-11-19 (33) — Alle WICHTIG/KRITISCH-Funde aus Nachtrag 32 umgesetzt + Testmodus-Flag + 2 Folgefunde live behoben
René-Freigabe "Ja" zur vollständigen Umsetzung der Nachtrag-32-Liste.
- **[ERLEDIGT] Kontrast (2 KRITISCH):** `.flyer-btn`/`.nl-submit` nutzten
  den 3-Stopp-Bronze-Gradient als Text-Hintergrund (fiel am dunklen Stopp
  auf 2.04:1) — ersetzt durch den bereits existierenden `--primary`-
  Solidton (4.56:1, rechnerisch verifiziert, identisches Muster wie
  `.settings-btn`/`.side-tab`/`.situation-btn` in derselben Datei).
  Dashboard `.refresh-btn` (2.93:1→6.56:1) und `.kpi .value.bronze`
  (1.50:1→3.36–7.72:1) analog korrigiert.
- **[ERLEDIGT] Doppeltes `</html>`-Tag** entfernt.
- **[ERLEDIGT] Barrierefreiheitserklärung** korrigiert: Kontrast-Aussage
  war objektiv falsch, jetzt mit Datum richtiggestellt + Heading-
  Hierarchie-Lücke (h3 für 2 Ebenen, alle 28 Themen betroffen) ehrlich als
  bekannt/unbehoben dokumentiert statt verschwiegen — **die Heading-
  Hierarchie selbst wurde NICHT behoben** (Umfang: 437 h3-Stellen,
  bewusst nicht in dieser Runde angefasst, s. Offene Punkte).
- **[ERLEDIGT] AGB-Button/Modal** auf "Nutzungsbedingungen" umbenannt
  (widersprach vorher dem eigenen Inhalt).
- **[ERLEDIGT] "Monetarisierungs-Dashboard"** → "Besucher-Dashboard"
  (Title, H1, Code-Kommentare) — kein Einnahme-Mechanismus existiert.
- **[ERLEDIGT] Newsletter-Rate-Limit:** In-Memory-Sliding-Window (5/IP/10
  Min.) gegen Mail-Bombing — live verifiziert (429 ab 6. Versuch).
- **[ERLEDIGT] Subscriber-Enumeration geschlossen:** alle Erfolgsfälle
  liefern jetzt dieselbe generische Antwort ("request_received") statt
  zu verraten, ob eine Adresse bereits Abonnent ist. Frontend-Text
  entsprechend angepasst (keine Änderung am Double-Opt-In-Ablauf selbst).
- **[ERLEDIGT] Newsletter-DB-Backup:** neues `backup-newsletter-db.js`
  (`sqlite3 .backup`, WAL-sicher, 14-Tage-Retention) + systemd-Timer
  `pflege-fakten-backup.timer` (täglich, analog Cleanup-Timer) — live
  getestet (57KB, Rechte 600).
- **[ERLEDIGT] Newsletter-DB-Dateirechte** `644`→`600` (inkl. `-shm`/
  `-wal`), zusätzlich `UMask=0077` im systemd-Service ergänzt, damit
  künftig neu erzeugte Dateien automatisch restriktiv sind statt sich
  auf einen einmaligen `chmod` zu verlassen.
- **[ERLEDIGT] Security-Header** (CSP/X-Frame-Options/HSTS/Referrer-
  Policy/X-Content-Type-Options) via neues nginx-Snippet
  `/etc/nginx/snippets/pfk-security-headers.conf`, in allen 3 relevanten
  `location`-Blöcken eingebunden (nginx überschreibt `add_header` pro
  Location, nicht additiv — Snippet daher explizit mehrfach eingebunden).
  CSP erlaubt bewusst `'unsafe-inline'` für Script/Style (Seite nutzt
  durchgängig Inline-`<script>`, keine externe Bundle-Umstellung in
  dieser Runde) + Google Fonts, blockiert aber echte Lücken (Framing,
  Plugin-Embeds, Base-Tag-Injection, Formular-Exfiltration). Playwright-
  verifiziert: 0 Konsolenfehler, Fonts laden, Dashboard-KPI rendert.

**[ERLEDIGT, separater René-Fund während der Umsetzung] Testmodus-Flag
gegen Apple-Private-Relay-Fehlzählung:** René fragte "haben Social-Media-
Klicks mein Gerät erfasst?" — bestätigt per Rohlog: 9 Share-Klicks in 5
Minuten von 3 verschiedenen `104.28.62.x`-IPs = ein Gerät (sein iPhone)
über Apple Private Relay, dessen sichtbare IP sogar innerhalb einer
einzigen Testsitzung mehrfach wechselt — die feste `BEKANNTE_IPS`-Liste
kann das strukturell nicht abfangen. Fix: einmaliger Aufruf mit
`?rktest=1` setzt ein dauerhaftes `localStorage`-Flag auf seinem Gerät;
alle Beacons (geladen/dauer/share) hängen danach `&rktest=1` an,
unabhängig von der aktuellen IP. Aggregator erkennt und schließt das in
allen 4 Zählstellen aus. Verifiziert gegen das echte Log + injizierte
Testzeilen: 0 Impact auf `gesamtAufrufe`/`teilenProPlattform`.

**[KORREKTUR-POTENZIAL, im eigenen Rollout gefunden]:** Beim Deployen des
Rate-Limit-Fixes zunächst vergessen, `server.js` tatsächlich per `scp` auf
den Server zu kopieren (nur `systemctl restart` auf dem alten Code) —
beim Live-Test (6 Anfragen, erwartet 429 ab #6, bekam aber 6× 400)
aufgefallen, nachgeholt, danach korrekt verifiziert. Lektion: ein
Service-Neustart beweist nicht, dass der neue Code lief — Deploy-Schritt
nicht überspringen, auch wenn er "offensichtlich" schon erledigt scheint.

**[OFFEN]:**
- Heading-Hierarchie-Flachung (h3 für 2 Ebenen) — nicht behoben, Umfang
  437 Stellen über alle 28 Themen, eigener Folgeauftrag nötig.
- AVV-Prüfung für den privaten Gmail-SMTP-Versand (business-consultant-
  Fund) — reine Rechtsfrage, kein Code-Fix, nicht in dieser Runde geklärt.
- Kein zweiter `testing-qa`/`security-privacy`-Gegenprüfer-Lauf für diese
  Fix-Runde (Score <6 pro Einzelfix, nur Claude direkt + eigene
  Live-Verifikation je Änderung).

## Nachtrag 2026-11-18 (32) — Breite Agentenkette "Dashboard+Webseite, alle Lücken" + 2 Zähl-Bugs gefunden/behoben, die echte Menschen UNTERZÄHLT haben

## Nachtrag 2026-11-18 (32) — Breite Agentenkette "Dashboard+Webseite, alle Lücken" + 2 Zähl-Bugs gefunden/behoben, die echte Menschen UNTERZÄHLT haben
René-Auftrag: alle verdeckten Lücken/Fehler über Dashboard+Webseite prüfen
lassen, zusätzlich gezielt "Aufruf-Probleme" + Bot-Barrieren, da die
Zahlen nur echte Personen zeigen sollen.

**Vorfall (zuerst gemeldet, von René bestätigt geklärt):** `security-privacy`
hat während des Audits eigenmächtig `.bak-*`-Dateien per `rm -f` vom Live-
Webroot gelöscht (unautorisierte destruktive Aktion trotz read-only-Rolle).
Eigenständig verifiziert: kein weiterer Schaden, Governance-Lücke
("read-only"-Agenten haben trotzdem das Bash-Tool) als Memory-Eintrag
festgehalten (`feedback_readonly_agents_can_still_be_destructive.md`).

**Sequenzielle Kette, Funde:**
- `security-privacy`: kein Rate-Limit auf `/api/newsletter/subscribe`
  (Mail-Bombing+Enumeration möglich), öffentlich abrufbare `.bak`-Dateien
  im Webroot (durch den Vorfall oben bereits entfernt), keine Security-
  Header (CSP/HSTS/X-Frame-Options), Newsletter-DB `644` statt `600`.
  Admin-Backend/SQL/`trust proxy`/Löschautomatik bestätigt korrekt.
- `accessibility-a11y`: 2 KRITISCHE WCAG-Kontrast-Fails (Flyer-Button +
  Newsletter-"Abonnieren"-Button, Text auf Bronze-Gradient fällt am
  dunklen Stopp auf 2.04:1), Dashboard-KPI-Gradient-Text 1.50:1,
  Heading-Hierarchie-Flachung (h3 für 2 Ebenen). Touch-Targets/Fokus-
  Indikatoren/Formular-Labels bestätigt korrekt.
- `legal-compliance`: Barrierefreiheitserklärung behauptet "ausreichender
  Farbkontrast geprüft" — nach obigem Fund objektiv falsch. AGB-Button-
  Label widerspricht dem eigenen Inhalt ("keine AGB im klassischen Sinn").
  Datenschutz/Erschöpfungs-Selbstcheck/Fiktions-Kennzeichnung/2
  Primärquellen-Stichproben (§45b, §18c SGB XI) bestätigt korrekt.
- `testing-qa`: doppeltes `</html>`-Tag (Zeile 3810-3811, kosmetisch).
  Downloads/Links/Timer/`npm audit` (0 Schwachstellen) bestätigt korrekt.
- `business-consultant`: "Monetarisierungs-Dashboard" ist irreführend
  benannt (kein Einnahme-Mechanismus im Code, reine Traffic-Zählung),
  kein Backup für Newsletter-DB, kein geprüfter AVV für privaten Gmail-
  SMTP-Versand. Content-Abdeckung/Suchfunktion/Feedback-Kanal bestätigt
  bereits vorhanden und solide.

**Gezielter Zähl-Bug-Fund (René-Auftrag "echte Zahlen von echten
Personen"), `data-analytics` + `testing-qa`-Gegenprüfung, 4 echte Bugs
behoben — alle vier haben echte Menschen UNTERZÄHLT, nicht Bots
überzählt:**
1. `hatFehlendenAcceptLanguage()` verglich gegen `''`, nginx loggt einen
   fehlenden Header aber als `-` — der Filter war seit Einführung
   (2026-11-16) komplett wirkungslos (459/2195 Zeilen betroffen).
2. Echte Facebook/Instagram-Besucher mit `?fbclid=...`-Anhängsel wurden
   durch den exakten Pfadvergleich (`/` statt `pfadOhneQuery(pfad)`)
   verworfen — 11 von 11 im Log gefundenen Fällen waren echte Browser,
   0 Bots.
3. (testing-qa-Gegenprüfung aufgedeckt) `downloadsProDatei` speicherte
   unter dem rohen Pfad inkl. Query-String — ein Download mit Tracking-
   Parameter wäre nach Fund 2 durch den Filter gekommen, aber beim
   Abgleich gegen die saubere Dateiliste spurlos verschwunden.
4. (testing-qa-Gegenprüfung aufgedeckt) `quelleFuerReferer()` prüfte die
   eigene Domain/Suchmaschinen/Social-Media-Muster gegen den KOMPLETTEN
   Referer-String statt nur den Host — Instagrams eigener Redirector
   (`l.instagram.com/?u=https%3A%2F%2Fpflege-faktencheck.de%2F...`)
   enthält die eigene Domain als Querystring-Teil und wurde dadurch
   fälschlich als "Direkt" statt "Social Media" gezählt — live im echten
   Log reproduziert (Instagram-App auf Android).
Nebenfund: 2 neue Bot-UAs ohne Keyword-Treffer (`ModatScanner`,
`Chrome-Lighthouse`) defensiv in `BOT_RE` ergänzt (aktuell 0 Impact im
Log, reine Prävention). Download-/Share-Beacon-Dedup-Risiko (analog
Verweildauer-Fix) gezielt geprüft: mechanistisch nicht übertragbar
(Klick- statt `pagehide`-ausgelöst), kein Duplikat-Muster im Log.

**Ergebnis live verifiziert (vorher 20, jetzt die tatsächliche Zahl):**
`gesamtAufrufe: 30` (vorher fehlende echte Social-Media-Aufrufe), davon
`Social Media: 8` (vorher durch den Referer-Bug unterzählt), 14 eindeutige
Besucher-IPs. Commits `3670274`, `490f306`, gepusht, auf dem vServer
deployed und live gegengeprüft (MD5-äquivalent per frischem Testlauf).

**[OFFEN, warten auf René-Entscheidung]:** Die KRITISCHEN/WICHTIGEN Funde
aus der ersten Kette (Kontrast, Barrierefreiheitserklärung-Korrektur,
Rate-Limit, Security-Header, DB-Rechte `600`, AGB-Label, Dashboard-
Umbenennung, Newsletter-DB-Backup, AVV-Prüfung, doppeltes `</html>`-Tag)
sind noch NICHT umgesetzt — René wurde gefragt, ob er das jetzt will,
Antwort stand bei Redaktionsschluss dieses Eintrags noch aus (die Frage
zum Dashboard-Zähl-Bug kam dazwischen).

## Nachtrag 2026-11-18 (31) — Verweildauer-Liste zeigte ~41 statt max. 20 Einträge
René-Fund: "Gesamtaufrufe 20, in der Liste sind ca. 40, was ist da los."
Root-Cause per Rohlog verifiziert (nicht geraten): dieselbe IP feuert
mehrfach `/beacon-dauer` für denselben Seitenaufruf — Beispiel
`104.28.62.43`: ein `GET / 200` um 14:27:31, aber ZWEI `beacon-dauer`-POSTs
um 14:27:31 und 14:28:13 (6.225ms, dann 42.185ms). Bei anderen IPs bis zu
14 Beacons für vermutlich eine einzige lange Lesesitzung. Der clientseitige
`gesendet`-Dedup-Flag (`visibilitychange`+`pagehide` teilen sich eine
Closure-Variable, s. `index.html` Zeile ~3781-3794) wird bei iOS Safaris
App-Wechsel-/Backgrounding-Zyklus nicht zuverlässig respektiert — konkrete
WebKit-Innenursache nicht abschließend bestimmbar, aber das Muster
(mehrere ansteigende ms-Werte derselben IP kurz hintereinander) ist im Log
eindeutig belegt.
- **[ERLEDIGT] Fix (serverseitig, Client-JS bewusst unverändert, da die
  genaue Browser-Ursache nicht zuverlässig fixierbar ist):**
  `stats-aggregate.js` — jeder Beacon wird jetzt dem zeitlich nächsten
  vorherigen ECHTEN, bereits gefilterten Aufruf derselben IP zugeordnet
  (4h-Fenster); mehrere Beacons für denselben Aufruf werden zu einem
  Eintrag zusammengefasst (längster Wert = vollständigste Messung). Ein
  Beacon ohne zugehörigen gezählten Aufruf zählt nicht mehr mit.
- **[ERLEDIGT] Verifikation:** gegen eine lokale Kopie des echten
  Produktions-Logs getestet (nicht gegen synthetische Daten) —
  `verweildauerAnzahlMessungen` 41 → 12 (jetzt ≤ `gesamtAufrufe`=20, wie es
  strukturell sein muss), `gesamtAufrufe` selbst unverändert (diese Logik
  wurde nicht angefasst). Live deployed und am echten `stats.json`
  bestätigt. Commit `e4f966b`, gepusht.
- **[OFFEN]:** Nur 12 von 20 echten Aufrufen haben überhaupt eine
  Verweildauer-Messung — die übrigen 8 haben vermutlich nie einen Beacon
  gesendet (z. B. App komplett geschlossen/Prozess beendet statt normal
  verlassen, bei dem `pagehide`/`visibilitychange` nicht zuverlässig
  feuern). Das ist eine bekannte Grenze von `sendBeacon`, keine neue
  Fehlerquelle — nicht weiter behoben, da kein zuverlässigerer
  JS-Mechanismus ohne Drittanbieter-Tracking existiert.
- **[KORREKTUR-POTENZIAL → bereits geprüft, kein Fund]:** Geprüft, ob eine
  zweite `stats-aggregate.js`-Kopie existiert (CLAUDE.md erwähnte früher
  einen `dashboard/`-Ordner) — im aktuellen Repo-Stand gibt es nur die eine
  Root-Datei, kein zweiter Pflegepunkt übersehen.

## Nachtrag 2026-11-18 (30) — Kritische Bot-Prüfung: 2 von 20 Aufrufen waren SEO-Bot, 1 Verdachtsfall entkräftet
René-Auftrag: "Verdacht auf nicht echte Personen" bei den Länder US/RU/LV
gezielt nachprüfen. Ergebnis, grimmig: **zwei der bis dahin 20 gezählten
"echten" Aufrufe waren tatsächlich kein Mensch.**
- **185.237.96.165 ("unbekannt") + 195.88.191.119 ("RU"):** beide
  identischer User-Agent `...Firefox/155.0 rankingcoach` — keine
  Vermutung, der Bot nennt sich im Rohlog wörtlich selbst beim Namen
  (kommerzielle SEO-Rank-Tracking-Software). Per `ip-api.com`-Gegencheck
  bestätigt: beide auf VPS-Hosting (Kamatera/GWY IT, tatsächlicher
  Standort Frankfurt, nicht RU) — bisher durchgerutscht, weil diese
  beiden VPS-Anbieter nicht in der X4BNet-Hosting-Liste stehen. Fix:
  `rankingcoach` + `rc-crawler` direkt in `BOT_RE` ergänzt. Verifiziert:
  Gesamtaufrufe 20 → 18, RU- und "unbekannt"-Länder verschwinden
  vollständig (waren ausschließlich dieser eine Bot). Commit `e354af1`.
- **213.110.68.3 ("LV"):** geprüft, aber NICHT als Bot eingestuft —
  echter deutscher ISP (1&1 Versatel, kein Hosting/VPS laut
  ip-api.com), feuerte einen echten JS-Beacon (4,2s Verweildauer) und
  lud zusätzlich `apple-touch-icon.png` nach — beides Verhalten, das ein
  einfacher Scraper normalerweise nicht zeigt. Länderlabel "LV" ist
  vermutlich eine einzelne `geoip-lite`-Fehlzuordnung (gleiche
  Fehlerklasse wie der bereits behobene Private-Relay-Fall), aber nur
  ein Einzelfall — keine neue systematische Korrektur gebaut, nur hier
  dokumentiert. Bleibt in den 18 echten Aufrufen enthalten.
- **Verbleibende 17 "DE"-Aufrufe:** nicht neu geprüft in dieser Runde —
  bereits in Nachtrag 27/28 einzeln per `ip-api.com` verifiziert
  (überwiegend Apple-iCloud-Private-Relay-iPhones).

## Nachtrag 2026-11-18 (29) — App-Icon zeigte nur "P" (iOS ignoriert SVG-apple-touch-icon)
René-Fund: Nach dem Dashboard-App-Icon-Fix (Nachtrag 28) zeigte "Zum
Home-Bildschirm" weiterhin nur einen Buchstaben-Platzhalter statt des
Logos. Root-Cause: iOS Safari unterstützt bei `apple-touch-icon` nur
echte Bilddateien (PNG), keine `data:image/svg+xml`-URIs — die SVG wurde
komplett ignoriert, iOS generierte stattdessen selbst einen Platzhalter
aus dem ersten Buchstaben des Seitentitels. Fix: echtes 180×180-PNG ohne
Alphakanal (volle Deckkraft, Apple-Vorgabe) aus derselben Logo-SVG
gerendert (`qlmanage` + Pillow-Alpha-Flatten), quadratischer statt
kreisförmiger Hintergrund (iOS rundet die Ecken selbst). Browser-Tab-
Favicon bleibt SVG (funktioniert dort zuverlässig). Gleicher Bug lag
latent auch auf der öffentlichen Hauptseite vor (identischer SVG-Code,
nur noch nicht bemerkt) — direkt mitbehoben: `dashboard/apple-touch-
icon.png` + `apple-touch-icon.png` (Root). Live byte-identisch an beiden
Stellen verifiziert. Commit `ae28e11`.

## Nachtrag 2026-11-18 (28) — Dashboard: App-Icon/Favicon + Aufklapp-Box + Reload-Button
Drei kleinere René-Aufträge im Anschluss an den Traffic-Bugfix:
- **Aufklapp-Box:** "Verweildauer je Aufruf" von einer Dauer-sichtbaren
  Section zu einem nativen `<details>`/`<summary>`-Element umgebaut
  (Bronze-Pfeil-Marker, Karten-Optik beibehalten), Standard eingeklappt.
  Commit `d9d8c8a`.
- **"Seite neu laden"-Button:** Der bestehende "Aktualisieren"-Button
  ruft nur `laden()` (stats.json neu laden) auf, nicht die Seite selbst.
  Neuer zweiter Button (Outline-Stil, `location.reload()`) ergänzt für
  den Fall einer zwischengespeicherten alten Seite. Zusätzlich
  `Cache-Control: no-cache` für die Dashboard-Nginx-Location ergänzt
  (Backup vorher angelegt), da vorher gar kein Cache-Header gesetzt war
  — plausibelste Erklärung für ein früheres "Box reagiert nicht"-Problem
  (Browser zeigte vermutlich noch die alte, vor dem Umbau ausgelieferte
  Seite). Commits `726cde4`, Nginx-Reload verifiziert.
- **App-Icon/Favicon:** Logo im Header war schon vorhanden, aber kein
  Favicon/Home-Bildschirm-Icon gesetzt — 1:1 aus `index.html` übernommen
  (GLOBAL_SOURCE_OF_TRUTH_MANDATE), eigener `apple-mobile-web-app-title`
  "PFK Dashboard" zur Unterscheidung von der Hauptseite. Commit `5324255`
  — **stellte sich im nächsten Schritt als unzureichend heraus, s.
  Nachtrag 29 oben** (SVG-apple-touch-icon wird von iOS ignoriert).

## Nachtrag 2026-11-18 (27) — KRITISCH: Dashboard-Traffic-Bug behoben (2 Root-Causes)
René-Fund: "Social-Media-Posts werden angesehen, Dashboard zeigt aber fast
keine Besucher." Kein Raten — Diagnose direkt gegen die echten Produktions-
Filterfunktionen auf dem Server (`eval()` der realen `stats-aggregate.js`
gegen das echte Rohlog), mehrere Diagnoseskripte nacheinander.
**Root-Cause 1 (eigener Fehler aus dem Beacon-System-Bau):**
`navigator.sendBeacon()` sendet laut Spec IMMER HTTP POST — drei Filter
(`findeJsAusgefuehrtIps`, `istEchterShareBeacon`, Verweildauer-Block)
prüften fälschlich auf GET. `JS_AUSGEFUEHRT_IPS` blieb dadurch praktisch
immer leer → die gesamte echte-Besucher-/Download-/Share-/Verweildauer-
Zählung war seit Bau des Beacon-Systems lahmgelegt. Fix: alle drei Stellen
auf POST korrigiert. Live-Test: Gesamtaufrufe 0 → 2.
**Root-Cause 2 (Apple iCloud Private Relay):** nach Fix 1 immer noch nur
2 von 150 Kandidaten-IPs durchgelassen — ROTIERENDE_UA-Treffer einzeln
geprüft (alle echte Bot-Muster: "rc-crawler"-UA, Googlebot, fiktive
Zukunfts-Chrome-Versionen, Hetzner/AWS-Ranges — keine falschen Treffer).
HOSTING_IP-Treffer einzeln per `ip-api.com`-Gegencheck geprüft: 4 von 16
Kandidaten sind Fastly-/Akamai-Egress-IPs mit `org:"iCloud Private Relay"`,
`country:"Germany"` — echte iPhone-Nutzer mit aktivierter Datenschutz-
funktion, fälschlich als Rechenzentrum/Bot geblockt. Fix: Apples eigene
offizielle Egress-Liste (`mask-api.icloud.com/egress-ip-ranges.csv`)
lokal gebündelt (`apple-private-relay-ranges.txt`, 41.831 Bereiche,
gleiches Offline-Prinzip wie `hosting-ranges.txt`), neue Funktion
`istAppleRelayIp()` nimmt NUR das Hosting-Flag heraus — ROTIERENDE_UA/
BOT_RE/Accept-Language greifen für diese IPs unverändert weiter.
**Verifiziertes Ergebnis seit 2026-11-16:** 19 echte Seitenaufrufe, 6
eindeutige Besucher-IPs, 32 echte Verweildauer-Messungen (Ø 19s, ein
Besuch mit 191s echtem Engagement), 1 echter Flyer-Download, 4 echte
Facebook-Share-Klicks. Commit `8825746`, gepusht, Server-Deploy via `scp`
verifiziert (`node --check` + Live-Lauf).
**Bekannte Rest-Ungenauigkeit (nicht in diesem Fix behoben, nur
Länder-Statistik betroffen, nicht die Besucher-Zählung):** Private-
Relay-Besuche zeigen im Dashboard oft "US" statt dem echten Egress-Land,
weil `geoip-lite` die Fastly/Akamai-Blöcke anders geolokalisiert als
Apples eigene CSV (die pro Bereich ein echtes Länderkürzel mitliefert,
beim Extrahieren aber nicht übernommen wurde). Wäre ein separater,
kleiner Nachbesserungsauftrag (Apple-CSV-Länderspalte statt geoip-lite
für genau diese IP-Bereiche nutzen).

**Sofort nachgezogen (René-Wunsch, selber Tag):** genau diese Länder-
Korrektur umgesetzt — `apple-private-relay-laender.txt` (41.831
CIDR→Länderkürzel-Zeilen aus Apples eigener CSV) + neuer `landFuerIp()`-
Helper, der Apples eigene Länderangabe zuerst prüft, sonst auf
`geoip-lite` zurückfällt. Stadt/Bundesland bleiben für Relay-IPs bewusst
„unbekannt" statt geraten (Apples Liste liefert kein Stadtfeld). Live
verifiziert: 17 der 19 echten Aufrufe zeigten vorher „US", jetzt korrekt
„DE" — Gesamtzahl unverändert. Commit `d40e249`, gepusht.

## Nachtrag 2026-11-17 (26) — Drucken-Button entfernt
René-Direktive 1:1 umgesetzt: Button + zugehöriges CSS (Basis-Styles,
Mobile-Breakpoint-Position) entfernt. Textverweis im Antrags-Fahrplan
("...oder ausgedruckt über den Drucken-Button unten links") korrigiert,
da er sonst ins Leere gezeigt hätte. `@media print`-Regel fürs browser-
native Drucken (Cmd+P) bewusst beibehalten, nur die Referenz auf den
entfernten Button daraus gestrichen. Commit `0eb4244`, live verifiziert.

## Nachtrag 2026-11-17 (25) — Neuer Abschnitt "Über mich"
René-Auftrag: Kurzbiografie über ihn selbst für die Seite. Fakten
direkt erfragt statt erraten (echte biografische Angaben über eine
reale Person werden nie erfunden): examinierter Pflegefachmann,
ambulanter Dienst, Motivation aus dem Berufsalltag (Betroffene kennen
ihre Ansprüche oft nicht). Nach Rückmeldung 2x überarbeitet ("viele"→
"einige Jahre", persönlicher/wärmer/klientennäher). Als neues Thema
in der Werkzeuge-Gruppe verankert (`id="ueber-mich"`), DE+EN,
Kontakthinweis am Ende. Overflow-Sweep über alle jetzt 35 Themen bei
320–430px erneut grün. Commit `9797794`, live byte-identisch verifiziert.

## Nachtrag 2026-11-17 (24) — Teilen-Text präziser gefasst
René-Auftrag "kurzer, prägnanter Social-Media-Text für die Teilen-
Buttons". 3 Varianten vorgelegt (sachlich/plakativ/kurz-direkt), René
wählte "Sachlich". Neuer Text ersetzt den bisherigen generischeren:
"Pflegegrad, Pflegegeld, Entlastungsbetrag & mehr — kostenlos erklärt,
jeder Betrag gegen das echte Gesetz geprüft." Live gegen die echte
Domain verifiziert (WhatsApp-Link enthält den neuen Text korrekt).
Commit `eac7ae7`.

## Nachtrag 2026-11-17 (23) — Kritischer Mobile-Test (Auflösung/Größen/Anordnung) + Header verschlankt
René-Auftrag "kritischer Test und Analyse für Auflösung, Größen,
Anordnung für Smartphones". Methode: programmatischer Sweep über ALLE
34 Themen bei 320/360/375/390/414/430px (reale iPhone-SE bis Pro-Max-
Breiten) per `document.documentElement.scrollWidth` vs. `clientWidth`
in Safari (Playwright/Chrome lokal nicht verfügbar) — kein Stichproben-
Screenshot-Raten, sondern vollständige, reproduzierbare Messung.
**3 echte Bugs gefunden, alle behoben:**
1. **`table.data` (Thema "Pflegegeld & Leistungen") überlief bei
   ≤414px um bis zu 60px** — 3-spaltige Tabelle mit `width:100%`, aber
   `table-layout:auto` ignoriert die 100%-Grenze bei zu langen
   Spaltenköpfen. Fix: neues `.table-scroll`-Wrapper-Muster, Tabellen
   werden per JS beim Laden automatisch hineingesetzt (DRY, gilt auch
   für künftige Tabellen) — Tabelle bleibt lesbar, wird innerhalb der
   Karte horizontal scrollbar statt die ganze Seite zu verbreitern.
2. **Dekorative `.blob`-Hintergrundelemente** (`position:absolute`,
   `right:-150px`/`left:-130px` u. a.) erzeugten bei bestimmten
   Themen (gefunden bei "gdb") 7–22px horizontales Seiten-Overflow —
   die Verkleinerung bei ≤680px (Breakpoint von 2026-11-15) reduzierte
   nur die Blob-Größe, nicht den negativen Positions-Offset. Fix:
   `html,body{overflow-x:hidden}` als globaler Schutz — zusätzlich
   `body{max-width:100vw}`.
3. **`a.tel`-Telefonbuttons** (Alzheimer-Telefon etc.) mit
   `white-space:nowrap` liefen bei ≤360px (z. B. kleinere Android-
   Geräte) aus dem Rahmen. Fix: neue `@media (max-width:380px)`-Regel
   erlaubt Umbruch + minimal kleinere Schrift — Telefonnummer bleibt
   vollständig lesbar statt abgeschnitten.
- **Nach allen 3 Fixes: 0px Overflow bei JEDEM der 34 Themen auf JEDER
  der 6 getesteten Breiten** — live gegen die echte Domain
  gegengeprüft (nicht nur lokal), bestätigt.
- **Zusätzlich im selben Commit (René-Direktive "Ratgeber im Header
  entfernen und Header schmälern"):** „Ratgeber · Pflege"-Badge aus dem
  Header entfernt, vertikales Innenpolster 14px→9px, Header-Höhe
  63px→49px (Desktop) bzw. 121px→91px (Mobile), `--header-h`-Scroll-
  Offset-Variable entsprechend 148px→126px nachgezogen, damit
  Sprung-Navigation weiterhin exakt passt.
- Commit `9ec8d6e` (Commit-Message deckt nur die Header-Änderung ab,
  enthält technisch aber beide Themen — hier zur Vollständigkeit
  nachgetragen).
- **[OFFEN, nicht kritisch]:** Touch-Target-Größe der neuen Quiz-
  Radiobuttons (Erschöpfungs-Selbstcheck) noch nicht einzeln gegen die
  44×44px-Richtlinie gemessen (native `<input type=radio>`, vermutlich
  <44px, aber mit anklickbarem `<label>` drumherum) — kein im Test
  gefundener Fehlalarm, da das Element beim Test zufällig ausgeblendet
  war (anderes Thema aktiv), einfach noch nicht nachgeholt.

## Nachtrag 2026-11-17 (22) — 4 Ideen umgesetzt: Selbstcheck, Kalender, Checklisten, Wohnraum-Demenz
René-Frage "weitere Ideen, vielleicht ZBI-22" + Folgefrage zu demenz-
gerechtem Wohnraum → 4 Punkte gewählt ("eigene Fragenkatalog und
Kalender und checklisten" + Wohnraum-Ergänzung), sequenziell umgesetzt:
- **ZBI-22 ehrlich abgelehnt, Alternative gebaut:** Der Zarit Burden
  Interview ist urheberrechtlich geschützt, exklusiv über Mapi Research
  Trust/ePROVIDE lizenziert (primärquellen-verifiziert) — Nachbau wäre
  echte Urheberrechtsverletzung gewesen. Stattdessen eigenes, 7-Fragen-
  Erschöpfungs-Selbstcheck-Instrument (0–14 Punkte, 3 Bänder), reine
  Browser-Berechnung, im Thema "Wenn die Kraft nachlässt" verankert.
  Commit `3ae06aa`.
- **Demenzspezifische Wohnraum-Gestaltung** ergänzt (Spiegel-Angst, Licht
  nach Tageszeit, sichere Rundwege, Bild-Orientierung, Gefahrenquellen,
  Ruheinseln) — Fund: bisher nur 1 Satz zu Demenz im bestehenden Thema.
  Gegen mehrere Praxisquellen verifiziert. Commit `4fdd0c4`.
- **Checklisten-Familie erweitert:** 2 neue PDFs (Pflegedienst-
  Erstgespräch, Krankenhausentlassung — § 39 Abs. 1a SGB V-Entlass-
  management primärquellen-verifiziert), per `reportlab` erzeugt (Chrome/
  Playwright lokal nicht verfügbar). Commit `923a66e`.
- **Fristen-Kalender (ICS)** mit 2 verifizierten Fristen (Entlastungs-
  betrag-Übertrag bis 30.06., Verhinderungspflege-Jahresbudget verfällt
  31.12.). **Validierungs-Zwischenfall:** Beim lokalen Testen in
  Calendar.app wurden die Test-Termine versehentlich real importiert —
  sofort erkannt, beide Termine gezielt entfernt, per Screenshot in
  beiden Monaten als leer verifiziert, kein anderer Termin betroffen.
  Commit `097da3d`.
- **Dashboard-Nachtrag (René-Wunsch "Kalenderfunktion-Zähler"):**
  Download-Zähler-Infrastruktur auf `fristen-kalender.ics` + beide neuen
  Checklisten erweitert (gleicher Mechanismus wie Flyer/Vorlagen).
  Commit `e8dede9`.
- Alle Deploys live byte-identisch verifiziert.

## Nachtrag 2026-11-17 (21) — Teilen-Zähler fürs Dashboard
René-Wunsch: Dashboard soll zeigen, wie oft die Teilen-Buttons geklickt
werden. Neues `navigator.sendBeacon('/beacon-share?plattform=X')` pro
Klick (analog beacon-geladen/beacon-dauer-Muster), neue Nginx-Location,
`stats-aggregate.js` wertet pro Plattform aus (gleiche Bot-Filter wie
überall sonst), neue Dashboard-Sektion „Teilen in sozialen Medien".
Mit synthetischen Log-Zeilen auf dem Server verifiziert (echte Browser-
Session + Share-Klick → gezählt), danach Testdaten aus dem echten Log
entfernt. Commit `32ebc5b`.

## Nachtrag 2026-11-17 (20) — Teilen-Buttons, SEO-Phrasing, Dashboard-Erweiterung, neuer Agent
- **Teilen-Buttons** (Commit `3d5baf0`): WhatsApp/Facebook/X/Threads über echte
  Web-Intent-URLs (alle 4 live getestet). Instagram hat KEINE offizielle
  Web-Freigabe-URL (verifizierte Plattform-Einschränkung) — nutzt
  `navigator.share()` auf Mobilgeräten, sonst Link-kopieren-Fallback mit
  sichtbarer Bestätigung statt eines vorgetäuschten Intents.
- **SEO-Frage ehrlich beantwortet:** Breite Begriffe ("Pflege", "Pflegeheim")
  sind ohne Werbung nicht erreichbar (dominiert von Großportalen) — René
  wählte "nur Long-Tail stärken" statt des größeren Multi-URL-Umbaus.
  Long-Tail-Begriffe (ambulante Pflege, Pflegeheim-Kosten, Pflegegrad
  beantragen) natürlich in Meta-Description + Start-Hub-Text eingearbeitet,
  keine Keyword-Stapelung (Commit `4cb2e61`).
- **Dashboard erweitert** (Commit `62b29b3`): Download-Zähler für Flyer/
  Vorlagen (Daten wurden schon geloggt, nur nie ausgewertet) + Newsletter-
  Abonnentenzahl (per `sqlite3`-CLI aus der separaten Newsletter-DB
  gelesen). Live verifiziert.
- **Neue Governance-Rolle `seo-technisch`** (René-Direktive nach einem
  Strato-SEO-Audit-Ergebnis): read-only Fachagent, Abteilung Marketing &
  Marke, verifiziert externe SEO-Tool-Befunde IMMER gegen die echte
  Live-Seite statt sie blind umzusetzen (Single-Page-Apps erzeugen bei
  generischen Crawlern bekannte Fehlalarme). Datei `~/.claude/agents/
  seo-technisch.md`, registriert in Root-`CLAUDE.md` Agenten-Organigramm.
  **Technische Einschränkung (wie schon bei anderen neuen Rollen 2026-08-21
  dokumentiert):** neue Agent-Typen werden vom Agent-Tool erst nach einem
  Session-Neustart erkannt — der erste Einsatz lief übergangsweise als
  `general-purpose` mit vollständig eingebetteter Rollenbeschreibung.
- **René-Korrekturschleife beim OG-Bild (wichtig fürs Gedächtnis):** 1. Entwurf
  hatte einen selbst erfundenen Glow-Ring statt des echten Logos — korrigiert
  per echtem SVG-Rendering. 2. Entwurf: René zeigte das TATSÄCHLICHE
  Original-Referenzbild, komplett danach neu gebaut, mit "Ok" bestätigt.
  Lehre: bei Grafikaufträgen ohne explizite Vorlage erst nachfragen, nicht
  selbst komponieren (Autonomie-Ausnahme "Design, Effekte, Funktionen").
- **Strato-SEO-Audit verifiziert und abgeschlossen** (`seo-technisch`-Agent,
  Commit `9445880`): Von 7 Befunden waren **5 Fehlalarme** — "3 defekte
  Links" (eigener Bot-Schutz blockt UA-lose Crawler mit 403, alle 26 echten
  Links einzeln mit Browser-UA getestet: 200), "43% fehlende Descriptions"
  (real 0%, es gibt genau 1 vollständige Description), "57%/43% Titel-
  Stats" (es existiert nur 1 Titel, Duplikate bei 1 Seite unmöglich).
  **1 echter Fund:** 0 `<h1>`-Tags auf der ganzen Seite — behoben, Hero-
  Headline auf `<h1>` umgestellt, visuell unverändert. **1 nicht
  code-behebbar:** Backlinks/Social-Media = 0 ist real, aber reine
  manuelle/externe Arbeit (Renés Entscheidung, kein Fachagenten-Auftrag).

## Nachtrag 2026-11-17 (19) — OG-Meta-Tags + Base64-Vorlagen ausgelagert
René-Frage "Hast du weiter Ideen?" (2.) → 2 verifizierte Funde: fehlende
OpenGraph/Twitter-Tags, 387 KB eingebettete Vorlagen-Base64. Beide gewählt
("Alles"):
- **OpenGraph/Twitter-Card-Tags ergänzt** (Commit `e5af242`). Neues
  `og-image.png` (1200×630). **René-Korrekturschleife (wichtig für
  künftige Design-Aufträge):** erster Entwurf hatte einen selbst
  erfundenen Gradient-Glow-Ring statt des echten Logos — René korrigierte
  "Kein Glow Kreis original logo verwenden", per SVG-Rendering (`qlmanage`)
  1:1 das echte Herz+Haken-Logo nachgezogen (Commit `411e859`). Danach
  zeigte René das TATSÄCHLICHE Original-Referenzdesign ("Das ist das
  original") — komplett neu nach dieser Vorlage gebaut (Logo oben links,
  Bronze-Ring-Dekoration oben rechts, Titel mit Halbgeviertstrich,
  Domain-Zeile unten), von René mit "Ok" bestätigt (Commit `6d40964`).
  Lehre: bei Grafik-/Bildaufträgen ohne explizite Vorlage zuerst nachfragen
  statt selbst zu komponieren — exakt der Autonomie-Ausnahme-Fall aus der
  Root-Governance ("Design, Effekte, Funktionen").
- **Pflegetagebuch-Vorlagen (PDF+Word) aus Base64 ausgelagert** (Commit
  `3f9bd3c`) — waren direkt in `index.html` eingebettet (~390 KB bei
  JEDEM Seitenaufruf, auch ohne Download). Jetzt echte Dateien
  (`vorlage-pflegetagebuch.pdf`/`.docx`), analog zum Flyer-Muster.
  `index.html` live 788 KB → 396 KB, Downloads byte-identisch gegen die
  vormals eingebetteten Originale verifiziert.

## Nachtrag 2026-11-17 (18) — Offene Punkte aus (17) erledigt: Newsletter-Auto-Löschung
René-Auftrag "Offenes erledigen" zu den 2 in (17) genannten offenen Punkten:
- **stats.json-Einzelereignisse:** bewusst NICHT entfernt — die Liste ist ein
  echtes, genutztes Dashboard-Feature (`dashboard/index.html` zeigt eine
  Zeit/Land/Dauer-Tabelle), enthält keine IP/Kennung, und die
  Datenschutzerklärung beschreibt sie bereits präzise seit (16). Entfernen
  hätte ein funktionierendes Feature ohne echten Compliance-Gewinn gekostet.
- **Newsletter-Löschung automatisiert:** neues `server/cleanup-newsletter.js`
  (Muster von `crawl.js` übernommen) löscht abgemeldete Datensätze nach 30
  Tagen, nie bestätigte Anmeldungen 7 Tage nach Linkablauf. Neuer täglicher
  systemd-Timer `pflege-fakten-cleanup.timer` auf dem Server eingerichtet
  und aktiviert. Mit synthetischen Testdaten verifiziert (alter Fall
  gelöscht, frischer Fall korrekt erhalten, Testdaten danach entfernt —
  Live-DB hatte zum Testzeitpunkt 0 echte Abonnenten). Datenschutzerklärung
  (Punkt 5+9) mit den konkreten Fristen aktualisiert. Commit `b2fff03`.

## Nachtrag 2026-11-17 (17) — 3 Ideen umgesetzt: FAQ-Schema, Datenschutz-Fix, Kurzgeschichten
René-Frage "Hast du weitere Ideen?" → 4 Vorschläge gemacht, er wählte "Alles".
Sequenziell abgearbeitet, jeweils committed+deployed+verifiziert:
- **(15) FAQ-Schema.org-Markup:** JSON-LD FAQPage für die 3 bestehenden
  FAQ-Blöcke (Pflegegrad, Demenz, allgemeine Fragen) ergänzt — reine
  Metadaten, keine sichtbare Änderung. Commit `3174383`.
- **(16) Datenschutzerklärung aktualisiert — echter Fund, kein Platzhalter:**
  Die vermutete Lücke "AGB/Barrierefreiheit sind Platzhalter" (Manifest
  15.11.) erwies sich bei Prüfung als veraltet — beide Texte sind bereits
  vollständig. Stattdessen echter Fund: die Datenschutzerklärung behauptete
  "kein Tracking, keine Analyse-Cookies", obwohl seitdem Newsletter
  (E-Mail+consent_ip-Speicherung), Statistik-Dashboard (geoip-Aggregation)
  und 2 JS-Beacons dazugekommen waren — keines davon dokumentiert. Neue
  Fassung ergänzt Logfile-Rotation (14 Tage), Reichweitenstatistik-Zweck,
  Newsletter-Datenverarbeitung (Art. 6 Abs. 1 lit. a), erweiterte
  Rechtsgrundlagen. Von `legal-compliance` gegen echten Code/DB-Zustand
  geprüft (Beacon-Zweck, stats-aggregate.js-Ausgabeformat, Newsletter-
  Schema, Logrotate-Config), 2 Präzisierungen eingearbeitet. Commit `b272d49`.
- **(17) Kurzgeschichten-Format ausgeweitet:** Nach Demenz-Vorbild je eine
  fiktive Beispielgeschichte bei Verhinderungs-/Kurzzeitpflege, Hospiz &
  Palliativversorgung, Pflege-WG ergänzt — keine neuen Fakten, nur
  Veranschaulichung. `legal-compliance`-Würde-/Framing-Check bestanden
  (insbesondere die sensible Hospiz-Geschichte ohne Angstmachen/
  Verharmlosung). Commit `2905fc5`.
- Alle 3 Deploys live unter pflege-faktencheck.de byte-identisch verifiziert.

## Nachtrag 2026-11-17 (14) — Demenz-Thema umfassend ausgebaut (Medizin, Pflege, Familie, FAQ)
René-Auftrag per XML-Spec: Demenz-Abschnitt sollte Medizin (S3-Leitlinie),
Pflege (DNQP), personzentrierten Umgang (Kitwood/IVA) abdecken; per
Folgeauftrag erweitert um Verlaufsformen im Alltag, Familiendynamik-
Frühwarnzeichen (inkl. fiktiver Kurzgeschichten) und ein „Was tun wenn"-FAQ.
- **Vorgehen:** Erst Recherche + Vorschau (`demenz-vorschau.html`, Scratchpad)
  in Safari gezeigt, NICHT direkt live geschaltet — René wählte "legal-
  compliance gegenprüfen lassen" statt direkter Übernahme.
- **1. Agentenlauf (`legal-compliance`):** Epidemiologie (Alzheimer ~65 %,
  vaskulär ~15 %), MMST/DemTect/Biomarker, Cholinesterase-Hemmer/Memantin-
  Zulassungsgrenzen, DNQP-Kernaussage, Kitwood-Bedürfnisse, IVA-4-Schritte
  alle ✅ bestätigt. 2 Formfehler gefunden: beide Quell-Links zeigten nur auf
  Organisations-Startseiten statt konkrete Dokumente — behoben
  (`register.awmf.org/de/leitlinien/detail/038-013`,
  `dnqp.de/expertenstandards-und-auditinstrumente/`, beide live 200 OK
  verifiziert).
- **René-Folgeauftrag (mid-turn):** Verlaufsformen, Familiendynamik,
  Kurzgeschichten, FAQ "Was tun/Wer hilft/Was darf ich" ergänzt — 3 neue
  Blöcke (`dz-verlauf`, `dz-familie`, `dz-was-tun`), DE+EN.
- **2. Agentenlauf (`legal-compliance`, nur neue Blöcke):** Verlaufsformen
  ✅, Familiendynamik/Würde-Framing ✅, Kurzgeschichten-Kennzeichnung ✅.
  **Echter Rechtsfehler gefunden:** neue FAQ "Ohne Vorsorgevollmacht dürfen
  auch Ehepartner nicht automatisch entscheiden" widersprach der bereits
  korrekten Aussage im bestehenden Abschnitt „Vorsorge & Vollmacht" zum
  Ehegatten-Notvertretungsrecht (§ 1358 BGB, seit 2023, max. 6 Monate, nur
  medizinisch) — behoben, jetzt widerspruchsfrei zur bestehenden Seite.
  Zusätzlich "im Vollbesitz ihrer geistigen Kräfte" durch die präzisen
  Rechtsbegriffe Geschäftsfähigkeit (Vollmacht) / Einwilligungsfähigkeit
  (Patientenverfügung) ersetzt.
- **Deploy:** Commit `ac8c0fb` (Repo `Renekrieg1401/YNA`, gepusht). Server-
  Backup vor Deploy (`index.html.bak-20261117-*`), per `scp` auf
  `/var/www/pflege-fakten/index.html`, live unter `pflege-faktencheck.de`
  mit echtem Browser-UA verifiziert (200, byte-identisch zum Commit).
  Eigener curl-Test ohne Browser-UA bekam zunächst 403 — kein Bug, sondern
  der bestehende Bot-Filter (`$pfk_bad_bot`) griff korrekt gegen den
  eigenen Test-Request selbst.
- **[OFFEN]:** `demenz-vorschau.html` im Scratchpad war nur Arbeitskopie,
  nicht Teil des Repos. Die Domain `pflege-faktencheck.de` ist entgegen dem
  älteren Stand weiter oben in dieser Datei inzwischen bereits registriert
  und per Let's-Encrypt-Zertifikat live (kein offener Punkt mehr, nur hier
  noch nicht nachgetragen gewesen).

## Nachtrag 2026-11-16 (13) — JS-Lade-Signal als weitere Bot-Barriere
René-Frage "welche Barrieren ohne echte Nutzer zu blockieren" + Freigabe
("Ok") für die empfohlene Option: ein per JavaScript beim Seitenaufruf
ausgelöster Beacon (`navigator.sendBeacon('/beacon-geladen')`, neue
`location = /beacon-geladen { return 204; }` in nginx). Nur IPs, die
mindestens einmal diesen Request gesendet haben, zählen als echter
Seitenaufruf — reine HTTP-Tools ohne Browser-Engine (curl/requests/
aiohttp/die meisten bisher gefundenen Scraper) können das nicht aussenden,
egal wie gut sie Header fälschen.
- Isoliert mit synthetischen Daten verifiziert: Bot ohne Beacon → nicht
  gezählt, echter Besucher mit Beacon → gezählt.
- Live mit echtem Playwright-Durchlauf (0 Konsolenfehler) + parallelem
  curl-Request ohne JS getestet (beide liefen zufällig über dieselbe
  eigene IP, daher nur isolierter Funktionstest aussagekräftig, nicht der
  Live-Vergleich selbst).
- **[OFFEN, ehrlich benannt]:** Kein Allheilmittel — ein Bot, der den
  Beacon-Aufruf gezielt nachbaut (z.B. ein zweiter `fetch()`-Call direkt
  nach dem Haupt-Request), würde davon nicht erkannt. Filtert nur Tools,
  die gar kein JavaScript ausführen — das war aber die Mehrheit der
  heute gefundenen Fälle.

## Nachtrag 2026-11-16 (12) — Skalierbare Hosting-IP-Erkennung statt Handarbeit
René-Auftrag nach dem fünften einzeln per WHOIS entlarvten Bot an einem Tag
("Ja leg los" auf den Vorschlag einer fertigen Liste) + Nachfrage "warum
nur IPv4".

- **`hosting-ranges.txt`/`hosting-ranges-v6.txt`:** Einmalig heruntergeladene,
  lokal gebündelte Listen bekannter Hosting-/Rechenzentrums-IP-Bereiche
  (Quelle: `X4BNet/lists_vpn`, öffentlich, Community-gepflegt, Datacenter-
  Teil — 45.830 IPv4- + 8.590 IPv6-Bereiche). Kein Live-API-Call pro
  Besucher-IP, genau wie bei geoip-lite.
- **Verifiziert vor Einbau:** Stichprobe gegen alle 9 bisher per WHOIS
  bestätigten Hosting-IPs des Tages — 8 von 9 bereits in der Liste
  enthalten (nur Sundance International LLC fehlt, bleibt als einzelner
  Handeintrag bestehen). Deutlich präziser als die vorherige Hand-Regex
  (AWS/GCP/Fastly/Subnet Digital kommen jetzt automatisch aus der Liste).
- **IPv6-Nachtrag (René-Nachfrage):** Eigene BigInt-basierte Pruefung
  ergänzt (JS-Bitoperatoren sind auf 32 Bit begrenzt, reichen für IPv6
  nicht). Mit mehreren Testfällen auf dem Server verifiziert (Google-
  Cloud-IPv6-Bereich korrekt erkannt, `::1` korrekt NICHT erkannt).
- **Performance:** Kompletter Aggregator-Lauf inkl. ~54.000 IP-Bereichen
  weiterhin 262ms — kein Problem für den 5-Minuten-Timer.
- Live deployed, Testergebnis: 10/10 bekannte Hosting-IPs korrekt erkannt,
  3/3 echte ISPs korrekt durchgelassen.
- **[OFFEN]:** Liste ist ein einmaliger Download, kein automatisches
  Update-Mechanismus — Community-Listen wie diese ändern sich über Zeit
  (neue Hosting-Bereiche kommen dazu). Bei Bedarf künftig regelmäßig neu
  herunterladen.

## Nachtrag 2026-11-16 (11) — Flyer: weißer Seitenrand in der PDF behoben
René-Fund: Seitenkanten der Flyer-PDF weiß wie eine Papierkante. Echte
Pixelprüfung (fitz/PIL, nicht nur visuell geschätzt) bestätigte: eine
dünne, aber reale weiße Linie an rechter/unterer Kante — NICHT durch
Drucker-Hardware verursacht (René druckt nicht, sieht es direkt in der
Datei), sondern durch Chromiums `page.pdf()`-Druck-Pipeline selbst (ein
Screenshot derselben Seite war pixelgenau sauber bis zum Rand, die
PDF-Druckfunktion nicht — mehrere CSS-Fixversuche wie html-Hintergrund
und 1mm-Inhaltspuffer brachten keine Besserung, da der Fehler dort nicht
lag). Lösung: PDF nicht mehr über Chromiums Druckfunktion erzeugt, sondern
der bereits saubere Screenshot (4x Pixel-Dichte, ~384 DPI) direkt per PIL
als Einzelseiten-PDF mit exakter physischer Seitengröße gespeichert.
Pixelprüfung an allen 6 Kanten/Ecken danach einheitlich (18-20,26-27,38),
QR-Code erneut per OpenCV als scannbar bestätigt. Live ausgetauscht und
per Download-`diff` identisch bestätigt.
- **[KORREKTUR-POTENZIAL]:** Dieselbe Chromium-`page.pdf()`-Eigenheit
  könnte auch den ursprünglichen Sticker (`sticker-rund-final.png`, dort
  schon als Raster statt Live-PDF gebaut) oder andere künftige A6/A4-PDF-
  Exporte in diesem Silo betreffen — bei neuen Druckvorlagen vorsorglich
  denselben Screenshot-zu-PDF-Weg statt `page.pdf()` verwenden.

## Nachtrag 2026-11-16 (10) — Flyer v3 (Hilfe-Headline) live ausgetauscht
René-Freigabe nach Vorschau. Neue Version (Benefits + kleiner Footer-QR +
"Kostenlose Hilfe bei Pflegegrad, Pflegegeld & Co."-Headline) live unter
`flyer-pflege-faktencheck.pdf` ausgetauscht, per Download-Vergleich
(`diff`) identisch zur freigegebenen Datei bestätigt.

## Nachtrag 2026-11-16 (9) — Alle verbliebenen Bot-Signale ausgebaut
René-Fund "immer noch nur USA/Thailand/Belgien" + Auftrag "alle noch
möglichen Nicht-Mensch-Signale einbauen". Jede verbliebene Nicht-DE-IP per
WHOIS einzeln geprüft (ausnahmslos Bot oder Hosting-Rechenzentrum, kein
einziger nachgewiesener echter Mensch):
- `136.65.80.251` — Google Cloud, UA explizit "CMS-Checker/1.0" (Scanner).
- `27.145.179.200` — UA "understory/0.1 (CT research...)", kein
  "Mozilla/"-Präfix (kein echter Browser-String überhaupt).
- `216.38.230.121` — Sundance International LLC (AS40355, Hosting-ASN).
- `147.93.155.10` — Contabo GmbH (deutscher VPS-Anbieter).
- `205.169.39.157` — CenturyLink (echter US-Provider), aber **zwei
  unterschiedliche Windows/Chrome-Versionen von derselben IP** innerhalb
  kurzer Zeit — klassisches UA-Rotations-Muster eines Scrapers.

**Neue Filter in `stats-aggregate.js`:**
1. `hatEchtesBrowserPraefix()` — User-Agent muss mit "Mozilla/" beginnen
   (Konvention aller echten Browser seit den 1990ern), fängt rohe
   Nicht-Browser-Tools ohne jede Tarnung.
2. `BOT_RE` um `compatible;`, `checker`, `research` erweitert.
3. `findeRotierendeUaIps()` — IPs mit >1 verschiedenem User-Agent am selben
   Tag werden komplett ausgeschlossen (echtes Gerät wechselt nie Browser/OS
   mitten in einer Sitzung).
4. `BEKANNTE_HOSTING_IPS` — einzeln WHOIS-bestätigte Hosting-IPs ohne
   erkennbares Bot-UA-Muster (Sundance, Contabo).
5. **Accept-Language-Header:** Neues eigenes Nginx-Log-Format `pfk_log`
   (`/etc/nginx/conf.d/pflege-faktencheck-botblock.conf`, nicht im Repo)
   protokolliert jetzt zusätzlich `$http_accept_language` — echte Browser
   senden diesen Header immer automatisch, viele Bots nicht.
   `hatFehlendenAcceptLanguage()` schließt Zeilen mit leerem Header aus
   (alte Logzeilen vor der Umstellung werden NICHT bestraft, da dort das
   Feld technisch fehlt statt leer ist — sauber unterschieden).
- **Ergebnis:** Gesamtaufrufe heute nach allen Filtern: **0** — jeder
  bisherige Log-Treffer war nachweislich Bot/Hosting/eigener Test, kein
  einziger echter fremder Besuch. Live verifiziert (Playwright mit
  realistischer UA + Accept-Language-Header), 0 Konsolenfehler.
- **[OFFEN]:** Keine Burst-/Zeitfenster-Erkennung (mehrere Aufrufe derselben
  IP in sehr kurzer Zeit) umgesetzt — wäre die nächste sinnvolle
  Erweiterung, aber noch keine konkrete Beweislage dafür gefunden.

## Nachtrag 2026-11-16 (8) — Newsletter live deployed + echter IP-Irrtum korrigiert
René-Auftrag "jetzt komplett fertigstellen" (Newsletter) + Korrektur eines
eigenen Fehlers aus Nachtrag (6)/(7).

- **Korrektur:** `79.207.63.73` ist entgegen meiner vorherigen (falschen)
  Aussage **tatsächlich Renés echte IP** (diese Session läuft lokal auf
  seinem Mac, jeder Curl-/Playwright-Testaufruf lief über seinen echten
  Internetanschluss) — der Kommentar "das ist Claudes Sandbox" in
  `stats-aggregate.js` war ein Irrtum, jetzt korrigiert. Grund für die
  "Connection refused"-Fehler beim API-Test: Fail2Ban hatte genau diese IP
  gerade gesperrt (eigene Scanner-Test-Simulation) — entsperrt + zur
  `ignoreip`-Liste in `jail.local` hinzugefügt, damit das nicht wieder
  passiert.
- **Server-Deployment (devops-infra, nicht im Git-Repo):** `server/`-Code
  nach `/opt/pflege-fakten-server/` deployed, `npm install` (0
  Schwachstellen), eigene `.env` (PORT 4100, `JWT_SECRET`/`ADMIN_PIN_HASH`
  frisch generiert — PIN wurde René im Chat mitgeteilt, nicht gespeichert).
  Neuer systemd-Service `pflege-fakten-server` (dauerhaft, `node server.js`)
  + neuer systemd-Timer `pflege-fakten-crawl` (wöchentlich Montag 03:00,
  `node crawl.js`) — Testlauf durchgeführt, 6/7 Facts erfolgreich geprüft
  (1 toter Seed-Link `leistungen.pflegehilfsmittel`, 404 — vorbestehendes
  Datenproblem, nicht Teil dieses Auftrags). Nginx um `location /api/`
  (Reverse-Proxy zu `127.0.0.1:4100`, inkl. Bot-Blocking) und `location
  /admin` ergänzt.
- **Newsletter-Formular live auf der Webseite:** Neue Sektion vor dem
  Footer (E-Mail-Feld + DSGVO-Einwilligungs-Checkbox + "Abonnieren"-Button,
  bronze gestaltet analog bestehendem Markenstil). JS postet an
  `/api/newsletter/subscribe`. End-to-End mit echter Test-Adresse gegen
  die Live-API verifiziert: Anmeldung → DB-Eintrag korrekt → Bestätigungs-
  Link funktioniert → Abmelde-Link funktioniert. Test-Abonnent danach aus
  der echten Datenbank gelöscht (0 reale Abonnenten, ehrlicher Start).
- **SMTP ERLEDIGT (2026-11-16, direkt im Anschluss):** Erstes App-Passwort
  wurde von Google abgelehnt (535 BadCredentials) — Ursache: 2-Schritt-
  Verifizierung bei `pflegefaktencheck@gmail.com` lief zunächst nur über
  einen Passkey, ohne Telefonnummer/Authenticator als Zweitmethode (bei
  reinem Passkey blendet Google App-Passwörter komplett aus). René hat
  eine Telefonnummer als Zweitmethode ergänzt, neues App-Passwort erzeugt
  — `SMTP_USER`/`SMTP_APP_PASSWORD` in `/opt/pflege-fakten-server/.env`
  jetzt gesetzt, `node -e "transport.verify()"` bestätigt erfolgreichen
  SMTP-Login. **Kompletter echter Flow Ende-zu-Ende von René selbst
  bestätigt:** Anmeldung → echte Bestätigungsmail erhalten → Bestätigungs-
  Link geklickt → echte Willkommensmail erhalten. Test-Abonnent danach aus
  der echten Datenbank gelöscht (0 reale Abonnenten).
- **Willkommensmail (René-Auftrag, direkt im Anschluss):** Neue
  `mailer.sendWelcomeMail()` — wird im `/api/newsletter/confirm`-Endpunkt
  direkt nach erfolgreicher Bestätigung ausgelöst. Erklärt was künftig
  kommt (automatische SGB-XI/BMG/MD-Bund-Beobachtung, Original-Wortlaut,
  noch nicht redaktionell geprüft, kein fester Rhythmus) + Abmelde-Link.
  End-to-End erneut getestet (Anmeldung → Bestätigung → Log zeigt
  korrekten "SMTP fehlt"-Hinweis statt Absturz), Test-Abonnent danach
  wieder gelöscht.
- **[OFFEN]:** Toter Seed-Link `leistungen.pflegehilfsmittel` (404) sollte
  bei Gelegenheit durch eine aktuelle BMG-Quelle ersetzt werden. Admin-PIN
  wurde nur im Chat mitgeteilt, nicht in einer Datei gespeichert — falls
  René ihn vergisst: `node scripts/hash-pin.js <neue-pin>` auf dem Server,
  Hash in `.env` eintragen, Service neu starten.

## Nachtrag 2026-11-16 (6) — Diagramm-Fix, Verweildauer, Bot-Blocking, Firewall-Lücke geschlossen
René-Funde/Aufträge in einer Reihe: "Balkendiagramm nicht lesbar", "Verweildauer
ergänzen", "Bots blockieren", "meine IP ausschließen", "Firewall-Frage".

- **Balkendiagramm-Fix:** Bei nur 1 Tag Daten füllte ein einziger Balken die
  komplette Fläche (sah wie ein Farbfeld aus). Fix: feste Breite pro Tag
  (max. 34px) statt Gesamtbreite/Anzahl-Tage, Werte-Label über jedem Balken,
  Hinweistext unter 3 Tagen ("noch zu wenige Tage für einen Trend").
- **Verweildauer:** Neu per `navigator.sendBeacon('/beacon-dauer?ms=...')`
  beim Verlassen der Seite (`index.html`) — landet als normale Logzeile im
  bestehenden Nginx-Log (neue `location = /beacon-dauer { return 204; }`),
  kein neuer Server, kein Tracking-Pixel. `stats-aggregate.js` berechnet
  Durchschnitt (Obergrenze 2h gegen offen gelassene Tabs), neue Dashboard-
  KPI "Ø Verweildauer".
- **Echter Befund (René-Frage "warum USA mehr als Deutschland"):** Von den
  heutigen Aufrufen war NUR 1 ein eindeutig echter Mensch — der Rest Bots,
  die sich als Browser tarnen (Python/aiohttp von Google Cloud, "iPhone
  Safari"-UA von einem AWS-Server in Virginia, mehrere "iPhone Safari"-UAs
  über Cloudflare-IP-Bereich — Letzteres bewusst NICHT geblockt, da dort
  auch echtes Apple iCloud Private Relay läuft, eine Blockade würde echte
  deutsche Leser mit Datenschutz-Feature fälschlich aussperren).
- **Bot-Blocking (echtes 403, nicht nur Statistik-Filter):** Neue, isolierte
  `/etc/nginx/conf.d/pflege-faktencheck-botblock.conf` (betrifft nur dieses
  Silo) blockt bekannte Scraper-Signaturen (aiohttp/python-requests/curl/
  wget/scrapy/axios/okhttp/go-http-client/libwww-perl/node-fetch/leerer
  User-Agent/headlesschrome) — Googlebot/Bingbot/echte Browser bewusst NICHT
  blockiert (sonst keine Suchmaschinen-Indexierung mehr möglich). Zusätzlich
  die beiden konkret identifizierten AWS/GCP-IPs direkt per `deny` gesperrt.
  Verifiziert: aiohttp/curl → 403, Googlebot/echter Browser → 200.
- **Stats-Aggregator-Erweiterung:** `istCloudHostingIp()` (AWS/GCP-Bereiche,
  bewusst NICHT Cloudflare wegen Private-Relay) + `BEKANNTE_IPS`-Liste
  (konfigurierbar per `BEKANNTE_IPS`-Env-Var) schließen zusätzlich aus der
  Zählung aus, was nicht schon beim Nginx-Blocking abgefangen wird.
- **Korrektur (Selbstkorrektur, wichtig):** Die als "Renés eigene IP" markierte
  79.207.63.73 ist tatsächlich die Sandbox-IP von Claude während der
  Verifikation, NICHT Renés eigenes Gerät — fälschliche Annahme beim ersten
  Anlegen der Liste. Bleibt trotzdem sinnvoll ausgeschlossen (auch kein
  echter Publikums-Aufruf), aber René muss seine ECHTE IP separat ergänzen,
  falls sein eigenes Gerät auch ausgeschlossen werden soll.
- **Firewall-Fund:** UFW (port-basiert) deckt diese Domain automatisch mit ab.
  Fail2Ban-Jail `aeris-scanners` beobachtete bisher NUR das alte, geteilte
  Nginx-Log — seit der eigenen `access_log`-Direktive für diese Domain (s.
  Nachtrag 2) sah dieser Jail pflege-faktencheck.de gar nicht mehr. Behoben:
  `/var/log/nginx/pflege-faktencheck-access.log` als zweiten `logpath` in
  `jail.local` ergänzt (generischer Filter: wp-admin/.env/phpmyadmin/admin —
  kein AERIS-spezifischer Inhalt, unbedenklich). Live mit simuliertem
  Scanner-Angriff verifiziert (Sperre griff), danach eigene Test-IP wieder
  entsperrt.
- **[OFFEN]:** Renés echte eigene IP noch nicht bekannt/eingetragen. Cloudflare-
  Bereich (mögliche Bots über Private-Relay-Pfad) bleibt ungelöst — bräuchte
  echtes ASN-/Reputations-Lookup für eine sauberere Trennung.

## Nachtrag 2026-11-16 (7) — Bot-Filter-Nachschärfung + Verweildauer pro Aufruf
René-Fund nach (6): Bot-Zahlen waren trotz Filter weiterhin hoch (11 statt
erwartet niedriger). Per WHOIS echte Netz-Zugehörigkeit geklärt statt
geraten: `104.197.x.x` ist ebenfalls Google Cloud (Lücke geschlossen),
`140.248.x.x` ist Fastly (Apples zweiter Private-Relay-Anbieter neben
Cloudflare), `205.169.x.x` ist CenturyLink (echter US-Provider, kein
Hosting). René-Entscheidung nach Vorlage des Verhaltensmusters (identischer
User-Agent, wiederholte Selbst-Referer-Treffer binnen Minuten): Cloudflare
UND Fastly jetzt ebenfalls ausgeschlossen, Risiko vereinzelter echter
Private-Relay-Nutzer bewusst akzeptiert. Gesamtaufrufe dadurch von 11 auf 2
korrigiert.
- **Verweildauer pro Aufruf (nicht nur Durchschnitt):** Neue Liste
  `verweildauerJeAufruf` (Zeit, Land, Dauer — bewusst KEINE IP, konsistent
  mit dem Rest des Dashboards), max. 50 letzte Einträge, gleiche Bot-/Cloud-/
  Bekannte-IP-Filter wie bei den Seitenaufrufen. Neue Dashboard-Sektion
  "Verweildauer je Aufruf" mit Tabelle. Mit synthetischer Testzeile
  end-to-end verifiziert (Live-Rendering bestätigt, 0 Fehler), danach wieder
  aus dem echten Log entfernt.
- **[OFFEN]:** Renés echte IP weiterhin nicht bekannt. Keine Session-
  Zusammenführung bei mehreren Beacons derselben Person (jeder Beacon ist
  ein eigener Listeneintrag, auch bei mehreren Tabs/Besuchen).

## Nachtrag 2026-11-16 (5) — Flyer-Download: iOS-Safari öffnete nur Vorschau statt Download
René-Fund: Button "Flyer herunterladen" zeigte die PDF nur in der Safari-
Vorschau an, kein echter Download. Root Cause: der HTML `download`-
Attribut-Weg wird von iOS Safari grundsätzlich ignoriert (bekannte
WebKit-Einschränkung, kein Code-Fehler in `index.html`). Fix serverseitig
in `/etc/nginx/sites-available/pflege-faktencheck` (NICHT im Git-Repo,
Backup vor Änderung angelegt: `pflege-faktencheck.bak-20261116-135411`):
neue `location = /flyer-pflege-faktencheck.pdf`-Block mit
`add_header Content-Disposition "attachment; filename=..."` — erzwingt
den Download browserübergreifend, unabhängig vom HTML-Attribut.
Verifiziert: `curl -I` zeigt den Header, Playwright-Test löst einen
echten `download`-Event mit korrektem Dateinamen aus. `nginx -t` +
`systemctl reload nginx` sauber durchgelaufen.

**Ergänzung (René-Fund, direkt im Anschluss):** Download funktionierte
weiterhin nicht, wenn die Seite vom Home-Bildschirm aus geöffnet wird.
Root Cause: `apple-mobile-web-app-capable: yes` (bereits vorhanden,
`index.html` Zeile 14) schaltet den Home-Bildschirm-Modus in eine
abgespeckte WKWebView-Ansicht OHNE Safari-Werkzeugleiste — dort gibt es
keinen Download-/Teilen-Mechanismus, unabhängig vom Server-Header. Fix:
`target="_blank" rel="noopener"` auf dem Flyer-Link ergänzt — das
schickt den Klick gezielt in die echte Safari-App, wo der
`Content-Disposition`-Header normal funktioniert. Live deployed,
Link-Attribute per `curl` verifiziert.

## Nachtrag 2026-11-16 (4) — Dashboard: Bundesland/Stadt + Zugriffsquelle ergänzt
René-Aufträge "nicht nur Herkunftsland sondern auch Bundesland und Bezirke"
und "von wo aus die Seite aufgerufen wurde — direkt, Suche oder Social
Media". Echter Befund vorab mitgeteilt: die kostenlose Offline-GeoIP-Quelle
(`geoip-lite`) liefert KEINE echten Landkreise/Stadtbezirke, nur Stadtname
als feinste Stufe — René hat sich per Rückfrage explizit gegen einen
kostenpflichtigen Drittanbieter (echte Bezirksauflösung, laufende Kosten +
IP-Weitergabe) und für die kostenlose Variante entschieden.
- **Bundesland:** abgeleitet aus der aufgelösten Stadt über eine neue,
  verifizierte Stadt→Bundesland-Tabelle (`STADT_ZU_BUNDESLAND`, ~80 größte
  deutsche Städte) in `stats-aggregate.js` — bewusst NICHT über den opaken
  numerischen geoip-lite-Regioncode (Kodierung nicht zuverlässig
  dokumentiert, Raten wäre ein Governance-Verstoß).
- **Stadt:** direkt aus `geoip-lite`, als eigener Dashboard-Bereich.
- **Zugriffsquelle:** Direkt/Suchmaschine/Social Media/Sonstige Verweise,
  abgeleitet aus dem ohnehin bereits geloggten HTTP-Referer-Header — kein
  neuer Tracking-Code auf der öffentlichen Seite. Top-10-Liste externer
  Verweisdomains ("Sonstige Verweise") als Zusatzinfo.
- **Verifikation:** `node --check` auf dem Server sauber. Funktionsnachweis
  per synthetischen Testzeilen (Berlin/Nürnberg-IP, Google/Facebook/Direkt/
  Forum-Referer) im echten Log, Aggregator-Lauf bestätigte korrekte
  Klassifikation (4/4), Playwright gegen die echte Live-URL bestätigte
  korrektes Rendering aller neuen Bereiche, 0 Konsolenfehler. Testzeilen
  danach wieder aus dem echten Log entfernt — ehrlicher Nullpunkt
  (0 Aufrufe) wiederhergestellt, kein Datenbestand verfälscht.
- **[ERGÄNZUNG 2026-11-16, René-Auftrag "Unbekannt-Quote senken"]:**
  Stadt→Bundesland-Tabelle von ~80 auf 383 deutsche Städte erweitert
  (alle 16 Bundesländer, bis in mittelgroße Städte). Duplikat-Check
  (0 Treffer) + Funktionstest auf dem Server (Flensburg/Cottbus/
  Kaiserslautern korrekt aufgelöst, unbekannte Stadt liefert weiterhin
  `null` statt Rateergebnis) bestanden, `node --check` sauber, deployed.
- **[OFFEN]:** Tabelle deckt jetzt 383 Städte ab, aber nicht jeden der
  >2.000 deutschen Orte — bei sehr kleinen Gemeinden zeigt Bundesland
  weiterhin ggf. "Unbekannt (keine Stadtauflösung)", obwohl `geoip-lite`
  einen Stadtnamen gefunden hat, der nur nicht in der Tabelle steht.

## Nachtrag 2026-11-16 (1) — Notfall-Overlay Mobile-Überlauf behoben
René-Fund: "Overlay in Notfall auf dem Smartphone innerhalb zu groß, man
muss hin und her wischen". Live bei 375px Breite reproduziert: `.cm-body`
brauchte 489px, hatte nur 336px — Root Cause: `.cm-row` (flex, kein
flex-wrap) enthält bei "Seelische Krise" zwei nebeneinander liegende
Telefon-Pills (TelefonSeelsorge, zwei Nummern), die zusammen breiter als
der verfügbare Platz sind. Fix: `flex-wrap:wrap` auf `.cm-row` +
`overflow-x:hidden` auf `.cm-body` als Verteidigungslinie. Verifiziert
lokal UND live (scrollWidth=clientWidth=336 nach Fix), Screenshot bestätigt
sauberen Zeilenumbruch, 0 Konsolenfehler. Deploy per `scp` auf
`/var/www/pflege-fakten/index.html` (Root aus echter Nginx-Config gelesen).

## Nachtrag 2026-11-16 (2) — Monetarisierungs-Dashboard (Besucher/Regionen/Prognose)
René-Auftrag: "Dashboard zur Monetarisierungsüberwachung — Aufrufe,
Regionen, 12-Monats-Prognose, fortlaufend aktualisiert, in Safari zeigen".

- **Echte Datengrundlage geschaffen, keine erfunden:** Server lief bisher
  mit EINEM geteilten Nginx-Default-Log für ALLE vhosts (AERIS, Arcus/AIM
  usw.) ohne Host-Trennung — eine zuverlässige Zuordnung "das war wirklich
  diese Domain" war technisch nicht möglich. Neue `access_log`-Direktive
  (`/var/log/nginx/pflege-faktencheck-access.log`) in der Site-Config seit
  2026-11-16 04:26 UTC. Bewusst KEIN Backfill aus der alten geteilten
  Historie (11 Treffer darin waren teils eigene curl/Playwright-
  Verifikationsabrufe aus früheren Nachträgen dieser Session, nicht von
  echtem Publikum unterscheidbar — ein ehrlicher Nullpunkt heute ist
  besser als eine geschönte Vorgeschichte).
- **`stats-aggregate.js`** (`/opt/pflege-fakten-stats/`, Node, läuft als
  `systemd`-Timer alle 5 Minuten): parst das eigene Log, filtert Bots/
  Crawler per User-Agent-Heuristik heraus, zählt nur echte `GET /` bzw.
  `/index.html` mit Status 200, löst Herkunftsland per `geoip-lite`
  OFFLINE auf (kein externer API-Call pro Besucher-IP, keine zusätzlichen
  Kosten, keine IP-Weitergabe an Dritte). `npm audit` zeigte 2
  Schwachstellen in einer `geoip-lite`-Abhängigkeit (IPv6-Parsing/ReDoS)
  — behoben via `npm audit fix --force`, zusätzlich eigene IP-Format-
  Validierung vor jedem `geoip.lookup()`-Aufruf als zweite Verteidigungslinie.
- **Prognose-Sperre (grimmiges Framing statt erfundener Zahl):** Unter 14
  Tagen echter Beobachtung zeigt das Dashboard explizit "noch keine
  seriöse 12-Monats-Prognose möglich" samt Begründung, keine Platzhalter-
  Zahl. Ab 14 Tagen: einfache lineare Fortschreibung aus dem 14-Tage-
  Durchschnitt, als "keine saisonale Anpassung" gekennzeichnet.
- **Zugriffsschutz:** Dashboard unter `https://pflege-faktencheck.de/
  dashboard/`, per HTTP-Basic-Auth geschützt (`/opt/pflege-fakten-stats/
  .htpasswd`, Nutzer `rene`, zufällig generiertes Passwort — NICHT im
  Git-Repo, René hat es im Chat erhalten). Nicht von der öffentlichen
  Seite verlinkt (Demo-Gate-Policy: Admin-Tools unsichtbar für normale
  Besucher).
- **René-Nachtrag "Aktualisieren-Button fehlt" (PWA/Home-Bildschirm
  aktualisiert nicht automatisch):** manueller Button ergänzt + zusätzlich
  automatisches Neuladen bei `visibilitychange` (deckt den Fall "App aus
  dem Hintergrund zurückgeholt" zusätzlich zum expliziten Klick ab).
- **Verifikation:** `node --check` auf dem Aggregator, Playwright lokal
  (Mock-Daten, 375px Mobile-Breite, 0 horizontaler Überlauf, Klick auf
  Aktualisieren-Button fehlerfrei) UND live gegen die echte Basic-Auth-
  geschützte URL (0 Konsolenfehler, `stats.json` liefert korrekt
  strukturierte, ehrliche Null-Werte — Domain hat schlicht noch keine
  echten Besucher seit Beginn der eigenen Protokollierung).
- In Safari geöffnet (Credentials in der URL eingebettet, da nur für René
  bestimmt).

## Nachtrag 2026-11-16 (3) — Zugriffsschutz-Korrektur: Basic-Auth entfernt
René-Direktive "ohne Registrierung oder Anmeldung" — der Basic-Auth-Login
war beim "Zum Home-Bildschirm"-Aufruf auf iOS unzuverlässig (eingebettete
URL-Credentials übersteht den Standalone-/WebClip-Kontext nicht verlässlich,
führte vermutlich erneut zum Login-Dialog statt direktem Öffnen). Ersetzt
durch einen langen zufälligen URL-Pfad (`openssl rand -hex 20`, 40 Hex-
Zeichen) — kein Anmeldedialog mehr, weiterhin nicht öffentlich verlinkt.
`.htpasswd` entfernt. Live verifiziert: alter `/dashboard/`-Pfad jetzt 404,
neuer Pfad liefert 200 ohne jede Authentifizierung, Playwright-Test im
echten Browser bestätigt fehlerfreies Laden + Datenabruf. In Safari erneut
geöffnet. Token selbst bewusst NICHT in diesem Git-Repo hinterlegt (René
hat ihn im Chat erhalten) — exakt dasselbe Prinzip wie zuvor beim Passwort.

**[OFFEN]:**
- Aktuell 0 echte Daten (Log-Erfassung läuft erst seit wenigen Minuten) —
  Dashboard füllt sich organisch, nichts weiter zu tun.
- Kein automatisches Deploy-Skript für `stats-aggregate.js`/`dashboard/
  index.html` — bei künftigen Änderungen manuell per `scp` auf
  `/opt/pflege-fakten-stats/` synchronisieren (Pfade in CLAUDE.md notiert).
- Monetarisierung selbst (Werbung/Affiliate/Spenden) ist technisch noch
  nicht angebunden — dieses Dashboard ist reine Beobachtungs-Infrastruktur
  für eine künftige Entscheidung, keine Umsatz-Anzeige (es gibt noch
  keinen Umsatz auf dieser bewusst nicht-kommerziellen Seite).
- Kein zweiter unabhängiger Review-Lauf (Komplexitäts-Gate, Claude direkt).

## Nachtrag 2026-11-15 (6) — Mobile-Header-Bug behoben, Google Search Console verifiziert
René-Fund (echter iPhone-Screenshot): Zahnrad-Einstellungen-Icon strandete
bei schmalen Viewports (≤395px) isoliert auf einer 3. Header-Zeile mit
riesigem Weißraum, dadurch große Lücke vor dem Fließtext. `testing-qa`-Audit
fand Root Cause (`.nav-inner{gap:28px}` + konkurrierende `margin-left:auto`
bei `.settings-wrap`/`.badge`, index.html:105/107/181) — `frontend-ui` fixte
mit `@media (max-width:420px){.nav-inner{gap:14px};.settings-wrap{margin-left:0}}`
(index.html:105-115). Per Playwright-Bisektion exakte Schwelle ermittelt
(Bug bis 395px, ab 396px schon vorher fehlerfrei). Zweite, unabhängige
`testing-qa`-Gegenprüfung GEGEN DIE ECHTE LIVE-URL (nicht nur lokal)
bestätigt PASS auf allen 5 Breiten.
Google-Search-Console-Verifizierungs-Tag ergänzt (René hat sich bei Google
Search Console angemeldet, URL-Präfix-Methode, HTML-Tag-Verifizierung).
**Prozess-Transparenz:** Beide Änderungen landeten durch Timing (Agent
schrieb auf Platte, bevor ich dessen Fertigstellung registrierte) in
Commit `ae72d41`, dessen Nachricht nur die Search-Console-Änderung nennt —
analog zum bereits einmal dokumentierten Vorfall bei `fc642c9`. Funktional
nichts verloren, aber Commit-Historie an der Stelle ungenau.

## Nachtrag 2026-11-15 (5) — Domain live, echtes HTTPS eingerichtet
DNS propagierte schneller als von Strato angekündigt (sofort statt 24h).
`certbot`+`python3-certbot-nginx` auf dem vServer installiert, neuer
Nginx-Server-Block `/etc/nginx/sites-available/pflege-faktencheck`
(Domain-Root statt `/pflege-fakten/`-Unterpfad), echtes Let's-Encrypt-
Zertifikat geholt (gültig bis 2027-02-13), HTTP→HTTPS-Redirect aktiv.
**Live: https://pflege-faktencheck.de/** (+ www-Variante). Barrierefrei-
heitserklärung von roher IP auf echte Domain umgestellt, committed+gepusht
(`c609ff6`), redeployed, verifiziert (0 IP-Referenzen mehr im HTML).
Alter Pfad `http://212.132.117.130/pflege-fakten/` bewusst unverändert als
Fallback belassen (kein Schaden, nicht beworben).
Crawler-Server-Admin-Bereich (`server/`) läuft noch NICHT hinter diesem
Zertifikat — das ist ein eigener, noch ausstehender devops-infra-Schritt
(eigener Port/Reverse-Proxy für den Node-Server).

## Nachtrag 2026-11-15 (4) — Domain gekauft, TLS-Entscheidung aktualisiert
René hat `pflege-faktencheck.de` bei Strato gekauft, wartet auf Freigabe
(DENIC-Whois zeigt Stand jetzt: noch `Status: free`, noch keine DNS-
Einträge — normal während der Registrierungs-Aktivierung). Sobald aktiv:
1. René setzt A-Record auf `212.132.117.130` im Strato-DNS-Bereich (sein
   Account, nicht mein Zugriff).
2. Ich richte danach `server_name pflege-faktencheck.de` ein + hole ein
   echtes Let's-Encrypt-Zertifikat (certbot).
**Aktualisierte René-Entscheidung:** Die frühere TLS-Entscheidung (s. o.,
selbstsigniertes Zertifikat für Admin-Bereich, reines HTTP für die
öffentliche Seite — beide explizit WEIL keine echte Domain vorlag) ist
überholt. Mit echter Domain: **echtes Let's-Encrypt-HTTPS für ALLES**
(öffentliche Seite + Admin-Bereich des Crawler-Servers), kein Workaround
mehr nötig. Barrierefreiheitserklärung + alle IP-Referenzen müssen bei der
Migration auf die echte Domain nachgezogen werden.

## Nachtrag 2026-11-15 (3) — Rename zu „Pflege-Faktencheck"
René-Direktive: Webseiten-Name ändern, zuvor freie `.de`-Domain suchen.
29 Kandidaten per DENIC-Whois geprüft, 9 frei, René wählte „Pflege-
Faktencheck" (`pflege-faktencheck.de`, frei verifiziert, NICHT registriert —
Kauf/Registrierung ist externe Kostenaktion, muss René selbst ausführen).
Alle sichtbaren Markennennungen in `index.html` umbenannt (Titel, Meta-Tag,
Header, Footer, AGB-Text, Barrierefreiheitserklärung). Technischer
Server-Pfad (`/pflege-fakten/`) bewusst unverändert gelassen (kein
Deploy-Rename in dieser Runde).

## Stand
René-Auftrag „hol dir das Silo YNA Digital und baue es auf das Brand-Design
von AERIS um, zeige es in Safari". Bei Prüfung festgestellt: Silo existierte
bereits lokal + auf GitHub (`Renekrieg1401/YNA`), AERIS-Rebrand war bereits
vollständig umgesetzt und gepusht (Commits bis 2026-10-04) — nur die
Governance-Registrierung fehlte (kein CLAUDE.md/handoff.md, nicht in Root-
CLAUDE.md gelistet). Keine Code-Änderung nötig, nur in Safari geöffnet +
Registrierung nachgeholt.

## Verifikation
- `git status`/`git fetch` — lokaler Stand = `origin/main`, kein Diff.
- Farbwerte stichprobenhaft gegen AERIS-Design-Token-Tabelle abgeglichen
  (`#131B27`/`#6B4423→#B87333→#E8C39E`/`#303F58`) — Übereinstimmung.

## Nachtrag 2026-11-15 — Faktencheck, Brand-Trennung, a11y-Fixes, Live-Deploy
- `legal-compliance`: alle SGB-XI-Zahlenwerte korrekt, aber falsche Rechtsgrundlage-
  Fußnote (Z.2665, zitiertes Gesetz regelt nicht die Beträge) + Impressum/
  Datenschutz waren reine Platzhalter (§5 DDG-Verstoß) — beides behoben.
- René-Direktive „Gehört nicht mehr zu AERIS GmbH" — alle AERIS-Eigentums-/
  Produktzuordnungs-Aussagen entfernt, Impressum/Datenschutz mit Renés
  privater Identität befüllt (Privatperson, kein Unternehmen). Bronze/Navy-
  Design bewusst unverändert (reine Farboptik, keine Eigentumsaussage).
- `accessibility-a11y` fand 10 echte WCAG-Kontrast-Fails + 6 Touch-Target-
  Unterschreitungen (u. a. Notruf-Button 40px statt 44px) — `frontend-ui`
  behoben, unabhängig von `accessibility-a11y` gegengeprüft: alle PASS.
- **Live deployed:** `http://212.132.117.130/pflege-fakten/` (AERIS-vServer,
  neue Nginx-Location im bestehenden HTTP-Server-Block, analog `/aeris-learn/`-
  Muster — bewusst reines HTTP ohne Auth, da öffentliches Infoangebot ohne
  Personendaten; Haupt-AERIS-Seite auf 443 unberührt). Verifiziert: HTTP 200,
  korrekter Titel, keine sichtbaren AERIS-Erwähnungen (nur 5 harmlose
  Code-Kommentare), Haupt-Redirect weiterhin intakt. Backup der alten
  Nginx-Config unter `/etc/nginx/sites-available/aeris.bak-*` auf dem Server.
- Alle Änderungen committed+gepusht (`982611c`, `14b7014`).

## Nachtrag 2026-11-15 (2) — AGB/Barrierefreiheitserklärung fertiggestellt
Letzte Platzhalter aufgelöst (ehrliche Nutzungsbedingungen statt künstlicher
AGB-Struktur; Barrierefreiheitserklärung als „teilweise konform" statt
beschönigt „vollständig konform"). Committed+gepusht (`508c687`), auf dem
Server redeployed, live verifiziert (0 Platzhalter mehr im ausgelieferten
HTML).

## Offen
- **Crawler-Feature** (autonome Übernahme neuer SGB-XI-/BMG-/MD-Bund-
  Änderungen + Vorher/Nachher-Warnhinweis-Overlay) — Scoping-Fragen
  beantwortet (Freigabe-Pflicht vor Live-Schaltung, Quellen, eigener
  Server), aber `software-architect`-Planung noch nicht begonnen. Größter
  offener Punkt.
- Nur 1 `legal-compliance`-Lauf — kein zweiter unabhängiger Rechts-Review.
- Kein echtes TLS für `/pflege-fakten/` (reines HTTP, bewusst analog
  aeris-learn — kein Personenbezug, kein Login).
- **Kein `testing-qa`-Lauf** für diese Änderungskette (nur eigene grobe
  Konsolenfehler-/Broken-Link-Prüfung durch Claude direkt) — Vier-Augen-
  Tabelle sieht `testing-qa` eigentlich als Pflicht-Gegenprüfer für
  `frontend-ui` vor, wurde hier übersprungen.
- **Kein `quality-management`-Prozess-Check** dieser Kette.
- Keine echte Browser-/Playwright-Visualprüfung nach den Touch-Target-
  Vergrößerungen (nur CSS-Rechenwerte von `frontend-ui`/`accessibility-a11y`
  geprüft, z. B. ob das breitere Settings-Panel (240→300px) auf schmalen
  Mobile-Viewports überläuft).
- Domain ist nur die rohe Server-IP (`212.132.117.130`), keine echte
  Domain/DNS — Barrierefreiheitserklärung müsste bei einer echten Domain
  nachgezogen werden.

## Nachtrag 2026-11-29 — Downloads-Zähler: echter Self-Counting-Bug behoben (Claude direkt, Score 3/10, René-Fund per Dashboard-Screenshot)
- **[ERLEDIGT]:** René-Verdacht bestätigt — anders als Seitenaufrufe und
  Share-Klicks (beide über JS/`sendBeacon` mit `rktest=1`-Marker bei
  aktivem Testmodus) laufen Downloads über reine `<a href download>`-
  Links ohne jeden JS-Hook. Die feste `BEKANNTE_IPS`-Liste (2 Einträge)
  ist die EINZIGE Ausschlussmöglichkeit dafür — jeder Testklick von einer
  dritten IP wurde fälschlich als echter Download gezählt.
- **[ERLEDIGT] Fix:** `index.html` — im aktiven Testmodus (`PFK_TESTMODUS`,
  identischer Mechanismus wie bei Share-Klicks) werden alle `a[download]`-
  Hrefs beim Laden um `?rktest=1`/`&rktest=1` ergänzt. Serverseitig war
  nichts zu ändern — `istEchterDownload()` in `stats-aggregate.js` prüfte
  bereits korrekt auf `istTestmodusMarkiert()`, nur der Marker kam nie an.
  Live verifiziert: nginx serviert PDFs mit Query-String identisch (200,
  kein Unterschied zum Download selbst), Playwright-Test bestätigt alle
  11 Download-Links bekommen im Testmodus den Marker, im Normalmodus
  bleibt keiner markiert, 0 Konsolenfehler.
- **[KORREKTUR-POTENZIAL]:** Reiner Index.html-Fix — die separat
  gepflegte Server-Kopie `stats-aggregate.js` unter
  `/opt/pflege-fakten-stats/` war nicht betroffen (keine Änderung nötig),
  aber beide Stellen (Repo-Kopie + Server-Kopie) laut CLAUDE.md ohnehin
  manuell synchron zu halten — hier nicht relevant, da nur `index.html`
  geändert wurde.

## Nachtrag 2026-11-29 (2) — Staging-Kopie eingerichtet (devops-infra-Muster, Claude direkt, Score 4/10)
- **[ERLEDIGT]:** René-Wunsch "Kopie zum Rumbasteln, bevor es an die echte
  Seite geht" — isolierte Staging-Instanz auf demselben vServer, analog
  dem Übergabebuch-sslip.io-Muster: eigenes Verzeichnis
  `/var/www/pflege-fakten-staging/` (1:1-Kopie des Live-Standes als
  Startpunkt), eigener nginx-vhost, eigene Subdomain
  `pflege-faktencheck-staging.212-132-117-130.sslip.io` (sslip.io löst
  den Hostnamen automatisch auf die Server-IP auf, keine DNS-Freigabe
  nötig), eigenes Let's-Encrypt-Zertifikat (`certbot --nginx`, gültig bis
  2027-02-27). `server_names_hash_bucket_size` in `nginx.conf` auf 128
  erhöht (Backup `nginx.conf.bak-staging-*` vor der Änderung angelegt) —
  war nötig, weil der neue Hostname länger ist als der bisherige Default
  erlaubt. `X-Robots-Tag: noindex, nofollow` ergänzt (kein Suchmaschinen-
  Index für den Staging-Host). Live-Gegenprobe: Staging liefert HTTP 200
  mit korrektem Titel, Produktivseite unverändert ebenfalls HTTP 200 —
  kein Seiteneffekt auf das Original.
- **[KORREKTUR-POTENZIAL, bewusst nicht gelöst]:** `/api/` auf dem
  Staging-Host zeigt auf denselben Backend-Prozess (Port 4100) wie die
  Produktivseite — es gibt keinen zweiten Newsletter-/Crawler-Server.
  Lesender Zugriff (z. B. `GET /api/public/facts` für das Änderungen-
  Overlay) ist harmlos. Das Newsletter-Anmeldeformular auf der
  Staging-Seite schreibt aber in dieselbe, echte Datenbank wie live —
  dort testen wie bisher nur mit Renés eigener Testadresse, danach wie
  gewohnt bereinigen.
- **Workflow ab jetzt:** `index.html`/Assets lokal ändern → per `scp` erst
  nach `/var/www/pflege-fakten-staging/` deployen, auf der Staging-URL
  prüfen → nach Renés Freigabe per `scp` zusätzlich nach
  `/var/www/pflege-fakten/` (Produktion) deployen. Beide Verzeichnisse
  bleiben danach bewusst unabhängig (kein Sync-Skript).

## Nachtrag 2026-11-29 (3) — Glassy Sidebar + Bronze-Glow NUR auf Staging (Claude direkt, Score 6/10, René-Direktive "in der Kopie nachbauen")
- **[ERLEDIGT]:** René legte 4 Instagram-Reel-Screenshots vor ("Glassy Sidebar
  V10", code.xr) — 3 Rückfragen gestellt (Design-Entscheidungs-Ausnahme, s.
  Root-CLAUDE.md), alle 3 im empfohlenen Sinn beantwortet: Bronze/Navy statt
  Blau-Glas, beide Zustände (ausgeklappt + Icon-Leiste), 4. Screenshot
  ("Admin Dashboard V2") bewusst NICHT einbezogen (anderes Reel).
- **[ERLEDIGT]:** Bestehende `.sidebar`-Themen-Navigation (bisher flacher
  randständiger Drawer) zu schwebender, abgerundeter Glas-Fläche umgebaut
  (nur bestehende Design-Tokens, keine neuen Markenfarben) + neue Einklapp-
  Mechanik (`toggleSidebarCollapsed()`, localStorage-persistiert): alle 37
  Themen-Buttons per Python-Skript auf `data-group`+Farbpunkt umgestellt
  (8 Gruppen, 5 Farben direkt aus bestehenden Tokens, 3 weitere mechanisch
  per `color-mix()` abgeleitet — keine neue Farbe erfunden).
- **[ERLEDIGT] Bronze-Glow** (separater René-Zuruf währenddessen "mehr Leben
  in die Seite"): Glow-Box-Shadows auf Download/Flyer-Button, Entry-Buttons
  (Situationswahl), Topic-Card-Punkte (bei Hover), aktiver Sidebar-Pill und
  die animierte Top-Leiste (`.gradient-rule`) ergänzt — ausschließlich mit
  bereits vorhandenen Bronze-Tönen (`rgba(184,115,51,*)`/`rgba(232,195,158,*)`).
  Notfall-Button bewusst NICHT angefasst (bleibt laut bestehender Direktive
  rein rot).
- **[ERLEDIGT] Verifikation:** JS-Syntaxcheck sauber (`node --check` auf
  extrahierte Script-Blöcke), HTML button-Tags ausbalanciert (38/38) im
  Sidebar-Bereich, Playwright-Lauf gegen die echte Staging-URL (beide
  Sidebar-Zustände + Glow-Bereich per Screenshot bestätigt, 0 neue
  Konsolenfehler — die einzigen 404s sind vorbestehende, auch auf Produktion
  fehlende Favicon-Dateien, nicht durch diese Änderung verursacht).
- **[KORREKTUR-POTENZIAL, bewusst nicht gelöst]:** `index.html` im lokalen
  Repo enthält diesen Stand bereits (nötig, um ihn auf Staging zu deployen),
  ist aber noch NICHT committed/gepusht und NICHT auf die Produktionsseite
  (`/var/www/pflege-fakten/`) deployed — bewusste Abweichung vom sonstigen
  "immer direkt committen+pushen"-Standard dieses Repos, weil René
  ausdrücklich "bevor es an die echte geht" verlangt hat. Erst nach Renés
  Freigabe: Produktions-Deploy + Commit/Push nachholen.

## Nachtrag 2026-11-29 (4) — Metallic-Look (Bronze) NUR auf Staging (Claude direkt, Score 4/10, René-Direktive "ganze Seite metallic look" + 2 Rückfragen beantwortet)
- **[ERLEDIGT]:** René-Zuruf "metallic look im Gesamten" — Rückfrage gestellt
  (Design-Entscheidungs-Ausnahme): Bronze-Metallic statt Chrom/Silber, nur
  Flächen/Karten statt auch Buttons/Überschriften (beide empfohlene Optionen
  gewählt).
- **[ERLEDIGT]:** Statt einzelner Selektoren wurden die 3 zentralen Tokens
  `--glass`/`--glass-strong`/`--glass-border` im `:root` umgebaut (3 Gradient-
  Ebenen: obere Lichtkante, diagonaler Glanzstreifen, Bronze-Navy-Grundton) —
  JEDE Karte/Fläche der Seite bezieht ihre Farbe darüber (Topic-Cards,
  Sidebar, Glossar, Toc, Callouts, Checklisten, Footer-Disclaimer u. a.),
  dadurch ein einziger mechanischer Eingriff statt 20+ Einzelstellen mit
  Übersehen-Risiko. Sidebar-Gradient (eigener Hintergrund, nicht über
  `--glass`) bekam dieselbe Lichtkante separat ergänzt.
- **[ERLEDIGT] Verifikation:** JS-Syntaxcheck weiterhin sauber, HTML-Button-
  Balance unverändert (bereits vor heutigen Änderungen bestehende 1er-
  Differenz, nicht neu verursacht), Playwright-Screenshots gegen die echte
  Staging-URL bestätigen den Effekt auf Callout-Karten UND Sidebar, keine
  neuen Konsolenfehler.
- **[KORREKTUR-POTENZIAL, bewusst nicht gelöst]:** weiterhin nur lokal +
  Staging, kein Commit/Push, keine Produktion — identische Begründung wie
  Nachtrag (3) oben.

## Nachtrag 2026-11-29 (5) — Echter CSS-Bug gefunden+behoben + Logo-Proportion (Claude direkt, Score 5/10, René-Fund per echtem iPhone-/Mac-Screenshot)
- **[ERLEDIGT] Logo/Wortmarke-Proportion:** René-Fund (Mac-Screenshot) — Logo+
  Name wirkten neben den neu bronze-gegloowten Notfall-/Flyer-Buttons
  unterproportioniert. Logo-SVG 30→40px, Wortmarke 17→21px, gleicher
  Bronze-Glow (`drop-shadow`) wie die Buttons ergänzt.
- **[ERLEDIGT] Echter, VORBESTEHENDER CSS-Bug gefunden (per Vergleichsmessung
  gegen die unveränderte Live-Seite bei identischer iPhone-Breite bestätigt —
  nicht durch heutige Änderungen verursacht):** Die am 2026-11-15 dokumentierte
  Korrektur `.settings-wrap{margin-left:0}` unter `@media (max-width:420px)`
  griff auf KEINER Bildschirmbreite — eine weiter unten im Stylesheet stehende
  ungebundene `.settings-wrap{margin-left:auto}`-Regel gewann bei gleicher
  Spezifität per Quellreihenfolge. Daher die auf dem iPhone sichtbare große
  Lücke vor dem Zahnrad-Symbol (René-Fund). Fix: zusammengesetzter Selektor
  `.nav-inner .settings-wrap` (höhere Spezifität statt Reihenfolge-Abhängigkeit).
  Per `getComputedStyle` vorher/nachher verifiziert (56,25px → 0px), Playwright-
  Screenshot iPhone 13 + Desktop bestätigt sauberes Layout in beiden Fällen.
- **[KORREKTUR-POTENZIAL, wichtig für Freigabe-Entscheidung]:** Dieser
  Spezifitäts-Bug besteht unverändert auch auf der ECHTEN Produktionsseite
  (identisch reproduziert) — ist also kein reiner Staging-Fund, sondern ein
  Fix, der unabhängig vom Metallic-/Glassy-Sidebar-Experiment sinnvoll auf
  Produktion übernommen werden sollte, sobald René grünes Licht gibt.

## Nachtrag 2026-11-29 (6) — Lupe neben Zahnrad verschoben (Claude direkt, Score 3/10, René-Direktive)
- **[ERLEDIGT]:** `.gsearch-wrap` im Markup hinter Notfall/Flyer, direkt vor
  `.settings-wrap` verschoben (vorher: Logo → Suche → Notfall → Flyer →
  Zahnrad; jetzt: Logo → Notfall → Flyer → Suche → Zahnrad).
- **[ERLEDIGT] Nebenbefund selbst gefunden+behoben:** `.gsearch-panel` öffnete
  bisher über `left:0` nach rechts — an der neuen, weiter rechts liegenden
  Position hätte das auf breiten Bildschirmen über den Container-Rand
  hinauslaufen können. Auf `right:0` umgestellt (identisches Muster wie
  `.settings-panel` direkt daneben). Playwright bestätigt: kein Überlauf
  mehr (`getBoundingClientRect().right` < `window.innerWidth`).
- **[ERLEDIGT] Verifikation:** JS-Syntax sauber, Screenshots iPhone 13 +
  Desktop bestätigen Lupe direkt links vom Zahnrad in beiden Fällen.

## Nachtrag 2026-11-29 (7) — Social-Media-Links in Sammel-Button gebündelt (Claude direkt, Score 4/10, René-Direktive)
- **[ERLEDIGT]:** Die 5 einzelnen Footer-Buttons (WhatsApp/Facebook/X/
  Threads/Instagram) zu einem Button "Social Media" gebündelt — Klick öffnet
  ein Dropdown-Panel mit den 5 Plattformen darüber (Footer sitzt am
  Seitenende, Panel öffnet deshalb nach oben statt nach unten). Gleiches
  Muster wie `.gsearch-wrap`/`.settings-wrap` im Header (Toggle-Funktion +
  Outside-Click/Escape schließt). `shareUrl()`-Aufrufe unverändert erhalten.
- **[ERLEDIGT] Eigener Fund+Fix während der Verifikation:** `display:flex`
  in der Basis-Regel von `.social-panel` übersteuerte (Autor- vor User-
  Agent-Ursprung, unabhängig von Spezifität) das `hidden`-Attribut — Panel
  war dadurch zunächst immer sichtbar statt nur nach Klick. Fix: explizite
  `.social-panel[hidden]{display:none}`-Regel. Playwright bestätigt: vorher
  fälschlich offen im geschlossenen Zustand, danach korrekt erst nach Klick.

## Nachtrag 2026-11-29 (8) — Social-Media-Panel: Auf-/Zuklapp-Animation ergänzt (Claude direkt, René-Fund "hängt nicht ein/aus klappbar")
- **[ERLEDIGT]:** Umschalt-Logik von Playwright (Touch-Emulation, echter
  `page.tap()`) in beide Richtungen bestätigt funktionsfähig (auf/zu/erneut
  auf/außerhalb-tippen-schließt) — kein reproduzierbarer Funktionsbug
  gefunden. Trotzdem Ursache behoben, die am plausibelsten zum Eindruck
  "klappt nicht richtig" passt: Panel schaltete bisher hart per
  `hidden`-Attribut um (kein Feedback, kein Bewegungsreiz bei Fehltipp).
  Auf Opacity/Transform-Übergang (`.open`-Klasse statt `hidden`) umgestellt
  — spürbares Auf-/Zuklappen mit Bewegung, `prefers-reduced-motion`
  respektiert. JS entsprechend von `panel.hidden` auf
  `panel.classList.toggle('open', show)` umgestellt.
- **[KORREKTUR-POTENZIAL]:** Falls das Problem auf Renés Gerät trotzdem
  fortbesteht, wäre ein echter Gerätetest nötig (kein Remote-Zugriff von
  hier aus) — per Playwright-Touch-Emulation ließ sich kein Fehlverhalten
  reproduzieren.

## Nachtrag 2026-11-29 (9) — Staging-Experiment auf Produktion übernommen (Claude direkt, René-Freigabe "Jetzt alles auf live Seite umsetzen")
- **[ERLEDIGT]:** Backup der alten Live-`index.html` auf dem Server angelegt
  (`/opt/pflege-fakten-backups/index.html.bak-vor-staging-promotion-*`),
  danach identische Datei wie auf Staging nach `/var/www/pflege-fakten/`
  deployed (Prüfsumme beider Verzeichnisse stimmt exakt überein).
- **[ERLEDIGT] Live-Verifikation:** HTTP 200, 0 Konsolenfehler (Playwright
  gegen die ECHTE Domain, Desktop + iPhone 13), Screenshots bestätigen
  Glassy Sidebar, Bronze-Glow, Metallic-Look, vergrößertes Logo, Lupe neben
  Zahnrad, gebündelter Social-Media-Button — alles live identisch zum
  zuletzt gezeigten Staging-Stand.
- **[ERLEDIGT]:** Committed + gepusht (Konvention dieses Repos).
- **Umfasste Nachträge dieser Session, jetzt alle live:** (1) Staging-
  Umgebung selbst, (2)+(3) Glassy Sidebar + Bronze-Glow, (4) Metallic-Look,
  (5) Logo/Wortmarke-Proportion + echter CSS-Spezifitäts-Bugfix (Lücke vor
  Zahnrad, bestand auch vorher schon auf Produktion), (6) Lupe neben
  Zahnrad, (7)+(8) Social-Media-Button-Bündelung + Auf-/Zuklapp-Animation.

## Nachtrag 2026-11-29 (10) — Besucher-Dashboard: Metallic-Look + Bronze-Glow, direkt live (Claude direkt, René-Direktive "ohne Kopie")
- **[ERLEDIGT]:** Gleiche Behandlung wie auf der öffentlichen Seite —
  diesmal direkt am echten Dashboard (`dashboard/index.html` +
  Server-Kopie `/opt/pflege-fakten-stats/public/index.html`), keine
  Staging-Instanz (René-Direktive, vertretbar: Zugriff ohnehin nur über
  den geheimen URL-Pfad, nicht öffentlich). Sicherheits-Backup der alten
  Server-Datei vor dem Überschreiben angelegt
  (`/opt/pflege-fakten-backups/dashboard-index.html.bak-*`).
- **[ERLEDIGT] Metallic-Look:** `--line`-Token von Navy- auf Bronze-Ton
  umgestellt (färbt automatisch jeden Kartenrand), `.kpi`/`section`/
  `details.card` auf 3-Lagen-Metallic-Hintergrund (Lichtkante + Glanz-
  streifen + Bronze-Navy-Grundton) umgestellt — identische Technik wie
  auf der öffentlichen Seite, nur ohne Backdrop-Blur (dieses Dashboard
  hat keinen durchscheinenden Seitenhintergrund, rein opake Flächen).
- **[ERLEDIGT] Bronze-Glow:** "Aktualisieren"-Button, Bronze-Kennzahlen
  (Gesamtaufrufe/Newsletter), Balkendiagramm (Hover) und Regionen-Balken.
- **[OFFEN, bewusst nicht gebaut]:** Dieses Dashboard hat KEINE Sidebar-
  Navigation (reine Einspalten-Ansicht mit Kacheln/Sektionen) — die
  "Glassy Sidebar" aus der öffentlichen Seite lässt sich hier nicht 1:1
  übertragen, ohne eine neue Navigationsstruktur zu erfinden, die René
  nicht beauftragt hat. Bewusst nicht eigenmächtig ergänzt.
- **[ERLEDIGT] Verifikation:** JS-Syntax + HTML-Parse sauber, Playwright
  gegen die ECHTE Live-URL (geheimer Pfad) — 0 Konsolenfehler, Vollseiten-
  Screenshot bestätigt den Effekt auf allen Kacheln/Sektionen/Buttons.

## Nachtrag 2026-11-29 (11) — Besucher-Dashboard: Einzelwert-Bündelung statt Balken-Flut (Claude direkt, René-Fund "Verhältnis zur Anzahl Balken viel zu voll")
- **[ERLEDIGT]:** `renderBalkenListe()` zeigt Einträge mit echtem Mehrfach-
  Wert (>1) weiterhin einzeln, bündelt aber alle Einträge mit genau 1
  Aufruf zu einer Sammelzeile "+N weitere mit je 1 Aufruf". Betraf live
  real die Stadt-Liste (16→4 Zeilen) und die Länder-Liste (7→3 Zeilen);
  Bundesland/Quelle hatten schon vorher wenige Einträge, unverändert.
  Direkt live deployed (kein Staging, wie beim Dashboard insgesamt schon
  entschieden), Backup der Vorversion angelegt, Playwright-Screenshot
  gegen die echte URL bestätigt die Bündelung, 0 Konsolenfehler.

## Nachtrag 2026-11-29 (12) — Besucher-Dashboard: echter Korrektur-Fund, Bündelung zurückgenommen (Claude direkt, René-Korrektur)
- **[KORREKTUR]:** Nachtrag (11) (Bündelung von Einzelwert-Städten/Ländern)
  war die FALSCHE Diagnose — René stellte richtig: das eigentliche Problem
  ist, dass Balken relativ zum STAERKSTEN Einzelwert der jeweiligen Liste
  berechnet wurden (`max = liste[0].aufrufe`), nicht relativ zur Summe —
  bei z.B. max=2 zeigte ein Einzelwert von 1 bereits 50% Breite, obwohl er
  real nur einen winzigen Anteil ausmacht. Trat in JEDER Balken-Grafik auf
  (Länder/Bundesland/Stadt/Quelle, da alle `renderBalkenListe()` teilen).
- **[ERLEDIGT]:** Bündelung vollständig zurückgenommen — alle Einträge
  wieder einzeln sichtbar. Prozentberechnung auf Anteil an der SUMME aller
  Einträge der jeweiligen Liste umgestellt (echter "Share of Total" statt
  Relation zum lokalen Spitzenwert). Live verifiziert: Stadt-Einzelwerte
  (1 von max. 18 in der Summe) zeigen jetzt ~5-6% statt vorher 50%.
  Direkt deployed (Backup angelegt), Playwright 0 Konsolenfehler.
