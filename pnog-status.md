# PNOG-Beobachtungsstatus (für die tägliche Automations-Routine)

> Diese Datei ist die Referenz, gegen die die tägliche PNOG-Routine prüft, ob
> sich der GESETZGEBERISCHE Stand (nicht: Presseberichte) seit dem letzten
> Lauf tatsächlich geändert hat. Nur bei einer echten Statusänderung wird ein
> Draft-PR mit Vorschlägen für `index.html` erzeugt — sonst keine Aktion.

> **René-Direktive (2026-12-04, Nachtrag):** „Ändere nur die Zukunfts-
> Informationen — zunächst erst wenn die Gesetze verabschiedet wurden auf
> der Seite endgültig ändern." Konkret: Ein PR mit einer `index.html`-
> Textänderung wird ERST geöffnet, wenn das PNOG **vollständig verabschiedet**
> ist — Bundestag-Beschluss UND Bundesrat-Zustimmung (bzw. kein Einspruch/
> abgeschlossenes Vermittlungsverfahren), nicht bereits bei einer
> Ausschuss-Beschlussempfehlung oder einer einzelnen Bundestagslesung allein.
> Bis dahin bleiben die bestehenden „Reformeffekt PNOG (ab 2027)"-Hinweise
> auf der Seite bewusst als **Vorschau/Planungsstand** stehen (schon heute so
> formuliert, nicht als geltendes Recht) — sie werden nicht vorab an jede
> einzelne Verhandlungsrunde angepasst, sondern erst einmal final auf den
> tatsächlich beschlossenen Gesetzestext umgestellt.

> **Lauf 2026-12-05:** Keine Änderung nachweisbar. bundestag.de per WebFetch nicht erreichbar (Host nicht in Netzwerk-Allowlist der Session), WebSearch lieferte keine Beschlussempfehlung/Lesungstermine. Stand unverändert: Ausschussabschluss 09.12.2026 steht noch aus. Kein index.html-Eingriff.

> **Lauf 2026-12-06:** Keine Änderung nachweisbar. bundestag.de weiterhin nicht erreichbar (Host nicht in Netzwerk-Allowlist), WebSearch fand keine PNOG-Beschlussempfehlung/Lesung. Ausschussabschluss 09.12.2026 steht noch aus. Kein index.html-Eingriff.

> **Lauf 2026-12-11:** bundestag.de weiterhin per WebFetch nicht erreichbar (DNS/Allowlist). Nur WebSearch: Treffer auf bundestag.de-Textarchiv `.../textarchiv/2026/kw50-de-pflegeneuordnung-1243524` (Seite zur Sitzungswoche KW50 existiert, Inhalt NICHT gelesen) sowie Sekundärmeldung (pflege-helfer24.de), Ausschuss habe das geänderte PNOG verabschiedet und der Bundestag stimme am Freitag (11.12.2026) in 2./3. Lesung ab; Bundesrat voraussichtlich 18.12.2026. NICHT amtlich verifiziert — Verfahrensstand oben bleibt unverändert. Gesetz NICHT vollständig verabschiedet (Bundesrat steht aus) → kein index.html-Eingriff, kein PR. Nächster Lauf: Textarchiv-Seite + Plenarprotokoll + Bundesrat 18.12. prüfen.

> **Lauf 2026-12-12:** bundestag.de weiterhin nicht erreichbar (DNS/Allowlist). WebSearch: keine amtliche Bestätigung der 2./3. Lesung (11.12.) oder der Bundesratsbefassung (18.12.); nur Vorab-Presse. Verfahrensstand unverändert, Gesetz NICHT vollständig verabschiedet → kein index.html-Eingriff, kein PR. Nächster Lauf: Plenarprotokoll + Bundesrat 18.12. prüfen.

> **Lauf 2026-12-13:** bundestag.de weiterhin nicht erreichbar (DNS/Allowlist). WebSearch: weiterhin nur Vorab-Presse (2./3. Lesung geplant 11.12., Bundesrat 18.12.); keine amtliche Bestätigung des Bundestagsbeschlusses oder der Bundesratsbefassung auffindbar. Verfahrensstand unverändert, Gesetz NICHT vollständig verabschiedet → kein index.html-Eingriff, kein PR. Nächster Lauf: Plenarprotokoll + Bundesrat 18.12. prüfen.

> **Lauf 2026-12-18:** Amtlich bestätigt (bundesgesundheitsministerium.de, Pressemitteilung „Bundestag beschließt Pflegeneuordnungsgesetz"): Bundestag hat das PNOG am 11.12.2026 beschlossen (2./3. Lesung); Gesetzesbeschluss = BR-Drucksache 727/26. Bundesrat-Plenarsitzung (1071.) am 18.12.2026 steht laut bundesrat.de-Vorschau an; Ausschussempfehlungen: Vermittlungsausschuss NICHT anrufen / Gesetz passieren lassen. ERGEBNIS der BR-Sitzung noch nicht amtlich auffindbar (bundestag.de weiterhin nicht erreichbar). Gesetz damit NOCH NICHT vollständig verabschiedet → kein index.html-Eingriff, kein PR. Nächster Lauf: Bundesrat-Beschluss 18.12. (bundesrat.de Plenarprotokoll/Beschluss zu 727/26) + BGBl-Verkündung prüfen; bei Zustimmung/Passieren-Lassen PR mit Textvorschlag DE+EN erarbeiten.

> **Lauf 2026-12-19:** WebSearch: BR-Drs. 727/26 (Gesetzesbeschluss BT 11.12.2026, 116. Sitzung) und 727/1/26 (Ausschussempfehlungen) auffindbar; ERGEBNIS der BR-Sitzung vom 18.12. weiterhin NICHT amtlich auffindbar (bundesrat.de nicht in Netzwerk-Allowlist, bundestag.de nicht erreichbar). Gesetz NOCH NICHT vollständig verabschiedet → kein index.html-Eingriff, kein PR. Nächster Lauf: BR-Beschluss zu 727/26 + BGBl-Verkündung prüfen.

> **Lauf 2026-12-20:** WebSearch: weiterhin kein amtlicher Nachweis des BR-Ergebnisses vom 18.12. (nur BR-Drs. 727/1/26, 727/2/26 auffindbar; bundesrat.de nicht in Netzwerk-Allowlist). Gesetz NOCH NICHT nachweislich vollständig verabschiedet → kein index.html-Eingriff, kein PR. Nächster Lauf: BR-Beschluss/BGBl-Verkündung prüfen.

> **Lauf 2026-12-25:** WebSearch: Presse/Verbände (Paritätischer, AOK, Ärzteblatt, Ärzte Zeitung, Berliner Zeitung, Haufe) melden übereinstimmend, der Bundesrat habe das PNOG am 18.12.2026 im 2. Durchgang gebilligt, Vermittlungsausschuss NICHT angerufen; Inkrafttreten überwiegend 01.01.2027, einzelne Beitragsänderungen 2028. Beschlussdrucksache BR 727/26 (B) existiert (dserver.bundestag.de/brd/2026/0727-26B.pdf), Inhalt per WebFetch NICHT lesbar (dserver.bundestag.de nicht in Netzwerk-Allowlist). Keine BGBl-Verkündung auffindbar. Amtlich daher noch NICHT bestätigt → kein index.html-Eingriff, kein PR. Nächster Lauf: BR-Beschluss 727/26 (B) + BGBl-Verkündung amtlich prüfen; sobald bestätigt, PR mit Textvorschlag DE+EN.

> **Lauf 2026-12-26:** WebSearch-Treffer zitiert aus der amtlichen BR-Beschlussdrucksache 727/26 (B): Bundesrat hat in der 1071. Sitzung am 18.12.2026 beschlossen, zum BT-Gesetz vom 11.12.2026 KEINEN Antrag nach Art. 77 Abs. 2 GG (Vermittlungsausschuss) zu stellen, plus Entschließung (Prüfung Schnittstelle SGB XI/XII, Länder-Mehrbelastung). Das Gesetz ist damit parlamentarisch durch (Bundestag + Bundesrat). Volltext von dserver.bundestag.de per WebFetch weiterhin NICHT lesbar (Host nicht in Allowlist), gesetze-im-internet.de lieferte 503; BGBl-Verkündung nicht auffindbar (Haufe/Paritätischer: noch nicht verkündet). Endgültiger Gesetzestext (insb. Entlastungsbetrag PG 1, Verhinderungspflege) daher nicht amtlich einsehbar → KEIN index.html-Textvorschlag/PR in diesem Lauf. Nächster Lauf: BGBl-Verkündung (recht.bund.de / bgbl.de) + Gesetzestext prüfen, dann PR DE+EN.

## Letzter verifizierter Stand: 2026-12-04

**Gesetzentwurf:** Entwurf eines Gesetzes zur Neuordnung der Pflegeversicherung
(Pflegeneuordnungsgesetz, PNOG) — BT-Drucksache 21/8869.

**Verfahrensstand (primärquellen-verifiziert gegen die offizielle Tagesordnung
des Gesundheitsausschusses, 69. Sitzung):**
- Kabinettsbeschluss: 30.09.2026 (BR-Drucksache 587/26(neu))
- 1. Lesung Bundestag: 05.11.2026
- Bundesrat-Stellungnahme + Gegenäußerung Bundesregierung: BT-Drucksache 21/9361
- Öffentliche Anhörung Gesundheitsausschuss: 25.11.2026
- **Fortsetzung UND ABSCHLUSS der Ausschussberatung: 09.12.2026, 11:00 Uhr**
  (69. Sitzung, Paul-Löbe-Haus Saal E 300 + Zoom)
- Quelle: `https://www.bundestag.de/resource/blob/1243134/to_069.pdf` (amtliche
  Tagesordnung, abgerufen 2026-12-04)
- 2./3. Lesung Bundestag: nicht amtlich bestätigt, von Presse/Verbänden für
  11.12.2026 berichtet — NICHT als gesichert übernehmen, bis eine amtliche
  Tagesordnung/Plenarprotokoll das bestätigt.
- Bundesratsbefassung (2. Durchgang): nicht amtlich bestätigt, von Presse für
  18.12.2026 berichtet — gleiche Einschränkung.
- Geplantes Inkrafttreten: 01.01.2027 (Hauptteil), einzelne Teile 01.01.2028/2029.

**Konkurrierende Anträge im selben Ausschuss-Tagesordnungspunkt (zeigen die
umstrittenen Punkte, aber sind selbst nicht Teil des Regierungsentwurfs):**
- Die Linke, BT-Drucksache 21/8927: „Verhinderungspflege erhalten und
  stärken — Vertraute Pflege sichern, Angehörige entlasten"
- Die Linke, BT-Drucksache 21/8928: „Alltagshilfen sichern statt Leistungen
  kürzen — Umwandlungsanspruch und Entlastungsbetrag erhalten"
- (Diese bestätigen: Entlastungsbetrag/Verhinderungspflege/Pflegegrad-1-Kürzungen
  sind die zentralen Streitpunkte — genau die Themen, die auch auf
  pflege-faktencheck.de beschrieben werden.)

**Presseberichte (NICHT primärquellen-bestätigt, nur als Beobachtungshinweis,
nie als Fakt in `index.html` übernehmen ohne amtliche Bestätigung):**
mehrere Fach-/Verbandsmedien berichteten am 2.-4.12.2026 von einer
„Koalitionseinigung" vor der Ausschusssitzung: das ursprünglich geplante
„Sozialraumbudget" solle in der geplanten Form entfallen, die
Verhinderungspflege als eigenständige Leistung „zurückkehren" (d.h. der im
Regierungsentwurf vorgesehene Wegfall als eigene Leistungsart würde
zurückgenommen), das Überbrückungsbudget auf einheitlich 2.285 € (statt
1.855 €) angehoben. Diese Angaben stammen aus Sekundärquellen (rhw, dco-care
u.a.), nicht aus einer amtlichen Beschlussempfehlung — zum Stand 2026-12-04
liegt die Beschlussempfehlung des Ausschusses noch nicht vor (wird laut
Tagesordnung erst am 09.12.2026 abschließend beraten).

## Aktuell betroffene Stellen in `index.html` (zu prüfen bei jeder Änderung)

Grep-Anker für die Routine: `grep -n "PNOG" index.html`
- Abschnitt `id="entlastungsbetrag"`: Reformeffekt-Hinweis zum Wegfall des
  131-€-Entlastungsbetrags bei Pflegegrad 1 ab 2027 (reine Haushaltshilfen).
- Abschnitt `id="haushaltshilfe-sozialamt"`: zwei PNOG-bezogene Callouts
  („Reformeffekt PNOG" + „Nächstliegende Anlaufstelle nach 2027: § 66 SGB XII").
- Rechner-Modus "Nach Alltagsbedarf" (`calcBedarf()`): zitiert denselben
  PNOG-2027-Effekt in den Ergebniskacheln für Reinigung/Einkauf/Begleitung.

## Protokoll für die Routine

1. Amtliche Quelle prüfen: `https://www.bundestag.de/tagesordnung` bzw. die
   Tagesordnungen des Gesundheitsausschusses (`bundestag.de/ausschuesse/a14_...`
   oder Suche nach "Ausschuss für Gesundheit Tagesordnung") auf neue Sitzungen
   nach BT-Drucksache 21/8869 prüfen. Bei Zweifel: DIP-Vorgang
   `https://dip.bundestag.de/vorgang/.../340168` (JS-Seite — ggf. über
   Google-Cache/Suche nach dem Titel neue Linkziele finden, da WebFetch kein
   JS rendert).
2. Diese Datei IMMER aktualisieren, sobald sich der Verfahrensstand
   nachweislich ändert (neue Sitzung, Beschlussempfehlung, Lesung) — das
   ist reine Beobachtung, noch keine Content-Änderung.
3. Einen `index.html`-Textvorschlag + PR aber ERST erarbeiten, wenn das
   PNOG **vollständig verabschiedet** ist — Bundestag-Beschluss UND
   Bundesrat-Zustimmung (bzw. Ablauf der Einspruchsfrist/abgeschlossenes
   Vermittlungsverfahren), idealerweise bestätigt durch die Verkündung im
   Bundesgesetzblatt. Eine Ausschuss-Beschlussempfehlung oder eine
   einzelne Bundestagslesung allein reicht NICHT, auch wenn sie schon
   konkrete neue Zahlen/Regelungen zeigt — René-Direktive 2026-12-04:
   „zunächst erst wenn die Gesetze verabschiedet wurden auf der Seite
   endgültig ändern". Bis dahin bleiben die Reformeffekt-Hinweise auf der
   Seite unverändert als Vorschau/Planungsstand stehen.
4. Niemals Presseberichte/Verbandsseiten als alleinige Quelle für eine
   Content-Änderung auf `pflege-faktencheck.de` verwenden — nur als Hinweis,
   wo in den amtlichen Quellen nachzusehen ist.
5. Änderungsvorschlag (erst nach vollständiger Verabschiedung, s. Punkt 3)
   immer als Draft-PR ausgeben — NIE automatisch deployen. René gibt die
   Freigabe, danach `scp`-Deploy wie gewohnt manuell.
6. Diese Datei nach jedem Lauf mit „Letzter geprüfter Stand: <Datum>, keine
   Änderung" bzw. dem neuen Stand aktualisieren, damit der nächste Lauf nicht
   bei Null anfängt.
