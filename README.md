# Zeitplaner

Eine kleine Webapp für Termine: Aus der gewünschten Ankunftszeit rechnet sie aus, **wann man mit der Vorbereitung anfangen** und **wann man losgehen bzw. losfahren** muss – zu Fuß, mit dem Rad, Auto oder Bus – auch mit Zwischenstopps und weiteren Stationen unterwegs. Dazu erzeugt sie einen Text, den man in die Notizen des Kalendertermins kopiert. Ein Link in diesem Text öffnet später genau diesen Zeitplan wieder in der App.

Seit Version 8.0 plant sie außerdem **Abläufe** – z. B. eine Feier, eine Veranstaltung oder einen Tag mit vielen Programmpunkten: wann mit welcher Vorbereitung beginnen, wann kommen die Gäste, wann ist welcher Programmpunkt.

Die App läuft komplett im Browser auf Handy, Tablet und Computer – ohne Server, ohne Konto, ohne Installation.

## Funktionen

**Weg oder Ablauf**
- Oben in den Einstellungen: „Was planst du?“ – **🚗 Weg** (wie bisher) oder **📋 Ablauf**. Umschalten legt einen neuen Plan an (mit „Rückgängig“)
- Im Ablauf gibt es statt Stationen **Punkte**: Orga, Programmpunkt, Fester Zeitpunkt, Pause, Weg und Ende – jeweils mit Dauer (auch „ca.“), „Fest um“ und frei wählbarem Symbol (Haken, Einkaufen, Werkzeug, Kochen, Essen, Mikrofon, Musik, Feier, Foto, Geschenk, Auto …)
- **Abstand danach:** Zeit zwischen dem Ende eines Punkts und dem nächsten Punkt, auch „ca.“ (Link-Kürzel `q`). „bis …“ im Ablauf ist immer das Ende der Dauer; bleibt bis zum nächsten festen Zeitpunkt noch Zeit, steht „… frei“ dabei
- **Schließt an …:** jeder Punkt ohne feste Uhrzeit (auch Orga) beginnt direkt nach einem Punkt oder endet direkt vor einem Punkt (passend zu ihm – die freie Zeit liegt dann davor; mehrere solche Punkte hintereinander richten sich gemeinsam nach dem nächsten festen Zeitpunkt). Zur Auswahl stehen alle anderen Punkte; wird nicht der Punkt davor bzw. danach gewählt, wird der Punkt automatisch dorthin verschoben. Voreinstellung: Orga → endet vor dem Punkt danach, alles andere → beginnt nach dem Punkt davor. Auf der Startseite steht dann „passend zu …“. Im Link: 65536 im `x`-Wert = anders als voreingestellt
- **Weitere Optionen:** im Ablauf zeigt ein Punkt zunächst nur Art, Name, Fest um, Dauer und Abstand danach – Tag, bis und „Schließt an“ stehen unter „Weitere Optionen ▾“. Beim Weg ebenso: sichtbar sind Fest um, Zeit bis hierhin, zuvor ankommen und Aufenthalt; Tag, bis, Puffer für den Weg, „Ende fest“ und die Gründe fürs Früher-da-sein liegen unter „Weitere Optionen ▾“. Die „ca.“-Häkchen sind immer sichtbar. Der Bereich ist automatisch offen, sobald dort etwas eingestellt ist.
- **Ende fest** geht auch ohne Aufenthalt: ab der festen Uhrzeit geht es direkt weiter. Bei „Los“ mit fester Uhrzeit gilt das immer – die Stationen danach rechnen von dieser Uhrzeit vorwärts.
- **„ca.“ wird genau:** sobald eine Verspätung oder Verfrühung eingetragen ist (später/früher los bzw. fertig, angekommen bzw. begonnen, Los) oder „Bin da“/„Bin los“ gedrückt wurde, ist diese Zeit bekannt (nur in der Anzeige – die ca.-Häkchen in den Einstellungen bleiben) – die Uhrzeiten danach stehen ohne „ca.“, solange danach kein weiterer Weg bzw. keine Dauer mit „ca.“ kommt. Gilt für Weg und Ablauf.
- **Entfällt:** bei den Verspätungs-Knöpfen (über „Bin da“ bzw. Doppeltippen) gibt es „✕ entfällt“ – der Punkt bzw. die Station steht dann durchgestrichen mit „entfällt“ da; Aufenthalt bzw. Dauer, „zuvor ankommen“, eine feste Uhrzeit und dort eingetragene Verspätungen fallen weg (bei „findet statt“ sind die Verspätungen wieder da), der Weg dorthin bleibt – die anderen Zeiten rücken entsprechend (z. B. „Los“ später); bei der entfallenen Station lässt sich außerdem die neue Zeit bis zur folgenden Station einstellen (Standard: beide Wege zusammen, im Link `n` + 10000); „↺ findet statt“ nimmt es zurück. Entfallen alle festen Zeitpunkte, entfällt automatisch alles („Alles entfällt“, Uhrzeit oben durchgestrichen, kein Balken). Wird im Link (`x`-Bit 131072), in Notiz, Teilen, Live und Aushang berücksichtigt.
- **Drucken:** Oben rechts in der Kopfzeile steht ein QR-Code „In der App öffnen“ (öffnet genau diesen Plan). Passt der Ausdruck nicht auf eine Seite (A4), verkleinert die App in Stufen (leicht → mittel mit Name und Beschreibung in einer Zeile → „bis …“ neben der Uhrzeit → stark). Gewählt wird die schwächste Stufe, die auf die wenigsten Seiten kommt – im besten Fall eine. Die QR-Codes für Route und Info-Link stehen neben den Informationen.
- **„Fest um“ ohne Uhrzeit:** Gibt es noch keine feste Uhrzeit, kann man bei einem Punkt „Fest um“ ankreuzen und die Uhrzeit leer lassen (oder löschen). Dieser Punkt wird dann zum Bezugspunkt: Zeiten davor stehen als „… vorher“, Zeiten danach als „… danach“ (z. B. Rückweg 1:00 danach). Ohne so einen Punkt bezieht sich alles wie bisher auf die letzte Station.
- **Informationen** (Einstellungen, unter dem Titel): kleines Textfeld für Hinweise wie Treffpunkt oder Mitbringliste, bis 1000 Zeichen. Formatierung mit Knöpfen oder von Hand: **fett** (`**…**`), *kursiv* (`*…*`), ~~durchgestrichen~~ (`~~…~~`), `# Überschrift`, `- Aufzählung`, `1. Liste`; Links werden erkannt. Erscheint unter dem Ablauf, im Text zum Kopieren, in gespeicherten Plänen und im geteilten Link. Mit „Wichtig“ steht sie hervorgehoben oben zwischen „Ablauf“ und dem Zeitplan.
- **Symbole:** auch bei den vorgegebenen Kategorien (Los, Termin, Zwischenstopp, Rückweg …) lässt sich unter „Weitere Optionen“ ein eigenes Symbol wählen, das das Standardsymbol nur dort ersetzt. Lange Symbollisten zeigen zuerst die wichtigsten, der Rest kommt mit „mehr anzeigen“. Neu: Weihnachtsmarkt/Marktbude, Kino, Theater, Schwimmen, Arzt, Schule, Arbeit, Haustier, Bier, Pizza, Sonne, Schnee, Spiele, Museum, Eintrittskarte, Zahnarzt, Friseur (Symbole ab Nr. 64 stehen im Link als `n` + 40000). Außerdem neu u. a. Sektglas, Kirche, Kuchen, Kleiderbügel, Dusche, Bett, Ringe, Luftballon, Uhr, Kleidung, Baum; neues Auto. Bei eingeschalteten Symbolen erscheint im Text zum Kopieren das passende Emoji des gewählten Symbols.
- **Verspätungen bei „ca.“-Zeiten:** Hat eine Zeit selbst ein „ca.“-Häkchen, steht bei einer Verspätung nur die neue Uhrzeit (rot/grün) – ohne alte Zeit und „+ Min.“. Ist eine Zeit nur wegen Zeiten davor „ca.“, wird nur die Verspätung angezeigt, die nach der letzten „ca.“-Zeit dazukam (aufsummiert, auch an dieser Zeit selbst). Andere Zeiten zeigen Verspätungen wie gewohnt. Gilt auch für den Aushang. Die Ankunft von Bus/Schiff (Knopf „Angekommen“ bzw. „Ankunft“) wird getrennt vom Weg danach gespeichert.
- **⏳ Rückmeldung:** bei den Verspätungs-Knöpfen lässt sich je Station bzw. Punkt (und bei „Los“) eine Rückmeldung verlangen – getrennt für „Bin da“ und „Bin los“ (im Ablauf „Gestartet“ und „Fertig“), eingeschaltet mit ✓ dunkel. Ist die Zeit vorbei, ohne dass „Bin da“/„Bin los“ bzw. „Gestartet“/„Fertig“ gedrückt wurde, steht dort „noch nicht da“/„noch nicht los“ bzw. „noch nicht gestartet“/„noch nicht fertig“, und für alles danach wird automatisch eine Verspätung angenommen – bis 30 Min. in 5-, bis 1 Std. in 10-, bis 2 Std. in 15-, danach in 30-Min.-Schritten (alle 30 s neu geprüft, nicht gespeichert). Drückt man den Knopf, zählt die tatsächliche Zeit. Die Rückmelde-Schalter stehen immer in der Zeile mit dem zugehörigen Knopf und passen genau dazu: Gibt es dort nur „Bin da“, gibt es auch nur diese Rückmeldung (z. B. „Ankommen“-Zeile: „Bin da“, Station danach: „Bin los“; bei „Los“: „Bin los“). Bei Haltestelle/Abfahrt zusätzlich für „Abgefahren“ („noch nicht abgefahren“) und „Angekommen“ („noch nicht angekommen“). Wird über „Live teilen“ mit übertragen.
- **Ablauf:** Beim Punkt „Ende“ heißen Knopf und Rückmeldung „Fertig“ („noch nicht fertig“), die Verspätung „Ende“. Auch der erste feste Punkt hat die Einstellung „Start“; ein späterer Beginn erscheint im Übersichtsbalken als „… später begonnen“.
- **Roten Punkt ziehen:** sind die Verspätungen eingeblendet („Bin da“ bzw. „Läuft“), lässt sich der rote Punkt im Zeitstrahl an die Stelle ziehen, an der man gerade ist: auf einer Zeile = „komme gerade an“ bzw. „beginnt gerade“, zwischen zwei Zeilen = unterwegs bzw. „vor …“ (nur die Ankunft bzw. der Beginn des nächsten Punkts verschiebt sich; ist die Abfahrt laut Plan noch nicht vorbei, verschiebt sich stattdessen die Abfahrt bzw. das Ende davor). Es ändert sich nur die Station, an der der Punkt steht, und alles danach – frühere Stationen nie. Alles ab dieser Stelle wird neu berechnet (frühere Einträge dort fallen weg). Der Plan zeigt das Ergebnis schon beim Ziehen, das Schild die Verspätung, wie sie danach an der Station steht; beim Loslassen bleibt der Punkt dort (Rückgängig über die Meldung).
- **Kleine Kopfzeile:** beim Runterscrollen bleibt oben eine schmale rote Leiste stehen – links „Zeitplan“ mit Titel und Tag (z. B. „Morgen …“), rechts die Los- bzw. Start-Zeit (bei „alles entfällt“ durchgestrichen). Die Knöpfe oben verschwinden dabei.
- Zeiten unter 5 Min. lassen sich in 1-Min.-Schritten wählen (1–4 Min.).
- **Freie Zeit:** in der Zeile zwischen zwei Punkten steht die freie Zeit hervorgehoben; das + daneben fügt einen Punkt ein, der direkt nach dem Punkt davor beginnt und höchstens so lange dauert wie die freie Zeit.
- **Zu knapp:** reicht die Zeit vor einem festen Zeitpunkt nicht, gibt es in den Einstellungen (Zeile zwischen den Punkten) Lösungsvorschläge (z. B. „Essen 20 Min. kürzer“, „Abstand … kürzer“, „Start 20 Min. früher“, „Familie 20 Min. später“) – mit Rückgängig.
- **Überschneidung:** rutscht ein Punkt mit „endet vor …“ zeitlich in einen anderen Punkt, steht in den Einstellungen „überschneidet sich … mit …“ – mit Vorschlägen (beginnt nach dem Punkt davor, Abstand kürzer, anderer Punkt kürzer, fester Zeitpunkt später).
- **Aushang** (Knopf mit Bildschirm-Symbol neben dem Drucker, nur im Ablauf): nur die Programmpunkte ohne Orga, groß – oben „Jetzt“ und „Als Nächstes“, darunter alle Punkte (vorbei: blass, laufend: rot). Aktualisiert sich von selbst, mit „Display anlassen“ für ein Tablet an der Wand; „Drucken“ druckt nur die Liste.
- **Verschieben per Ziehen:** Punkte/Stationen lassen sich am Griff rechts in der Karte an eine andere Stelle ziehen. **Duplizieren** (⧉) legt eine Kopie direkt dahinter an (ohne feste Uhrzeit).
- **Kurzzeile:** in der zugeklappten Karte steht, woran ein Punkt hängt („→ nach …“ bzw. „→ vor …“).
- „Abstand gilt bis“ gibt es nicht mehr – alte Pläne werden beim Öffnen umgerechnet (der Mindestabstand wird zum „Abstand danach“ an passender Stelle).
- **Orga** ist alles, was man selbst davor und danach erledigt (Einkaufen, Aufbau, Abbau …). Das Klemmbrett oben blendet alle Orga-Punkte aus bzw. wieder ein (im Link gespeichert); erledigte Orga-Punkte verschwinden automatisch einzeln
- **Beispiele:** Leerer Ablauf, Feier / Fest, Veranstaltung. Eigene gespeicherte Pläne merken sich, ob sie Weg oder Ablauf sind
- Jeder Punkt zeigt Beginn und „bis …“; die Zusammenfassung lautet z. B. „7 Std. 50 Min. gesamt · 10 Punkte“
- Im Läuft-Modus (Ortsmarke) heißen die Knöpfe **„Gestartet“** und **„Fertig“** – dauert ein Punkt länger, rutscht alles danach mit
- Bis zu 20 Stationen bzw. Punkte

**Bis wann?**
- Bei fester Uhrzeit lässt sich auch der **Tag** wählen (7 Tage vorher … gleicher Tag … 7 Tage später) – für Pläne über mehrere Tage; im Ablauf steht dann z. B. „(Folgetag, Sa 28.11.)“. Im Link vorne an der Uhrzeit: `u11000` = nächster Tag 10:00, `u90800` = Vortag 08:00, sonst 6-stellig mit 50 + Tag, z. B. `u471000` = 3 Tage vorher 10:00
- Bei Stationen und Punkten mit fester Uhrzeit lässt sich zusätzlich ein Ende als Uhrzeit eintragen („bis“, auch „ca.“ und mit eigenem Tag – z. B. Hotel bis übermorgen 10:00) – Aufenthalt bzw. Dauer ergeben sich daraus und das Auswahlfeld verschwindet

**Verspätungen an allen folgenden Stationen**
- **Eintragen auf der Startseite:** Knopf „Unterwegs“ (Ortsmarke) oben antippen oder zweimal schnell auf den Bildschirm tippen (nicht auf Knöpfe) – dann stehen an jeder Station neben „Bin da“/„Bin los“ die Auswahlen für Verspätung bzw. früher dran (Los, an/Ankunft, wieder los, Abfahrt von Bus/Bahn; im Ablauf Start und fertig). In den Einstellungen gibt es diese Auswahl nicht mehr
- Jede nicht feste Station zeigt im Kästchen die gesamte Abweichung vom ursprünglichen Plan (+ rot / − grün); feste Termine nur, wenn man voraussichtlich zu spät kommt oder später bzw. früher wieder losgeht

**Plan aus Link öffnen**
- In den Einstellungen ganz unten: einen geteilten Link (oder den ganzen Notiztext) einfügen und „Öffnen“ – der Plan öffnet sich in der App (mit „Rückgängig“). Praktisch, wenn ein Link sonst im Browser statt in der installierten App aufgeht
- **📋 Plan aus Zwischenablage öffnen** (ganz oben in den Einstellungen): liest den kopierten Link direkt ein und schließt danach die Einstellungen (Rückgängig über die Meldung). Auf iPhone/iPad öffnen Links immer im Browser (Apple erlaubt kein Öffnen in Web-Apps) – dort Link lange drücken → „Kopieren“, App starten, Knopf antippen
- Android (mit Chrome installiert) und Computer (Chrome/Edge ab Version 139): Links zur App-Adresse öffnen sich direkt in der installierten App; dank `launch_handler` im Manifest im schon offenen Fenster

**Übersichtsbalken** unter dem Ablauf
- Echte Zeitabschnitte: jede Uhrzeit im Ablauf trennt auch einen Abschnitt im Balken; Dauer und Symbol stehen im Abschnitt, soweit der Platz reicht
- Farben: **Blau** Vorbereitung/Orga · **Rot** Weg (hellrot: Fahrt mit Bus/Bahn/Flug) · **Gelb** vor Ort bzw. Programm · **Grau** Puffer/freie Zeit · **Weiß** Pause
- **Verspätungen** schraffiert in der Farbe der Phase, in der sie entstanden sind
- **Früher dran** (auch wenn man insgesamt noch verspätet ist): grüner Rahmen ab der Ankunft, so lange wie man früher ist
- Ausgeblendete Vorbereitung/Orga verschwindet auch ganz aus dem Balken
- Zeitachse mit Beginn, festen Uhrzeiten (gelbe Striche) und Ende; ein Strich „Jetzt“ zeigt, wo man gerade steht, erledigte Abschnitte werden blasser
- Zeiten von Vorbereitung und Orga stehen im Ablauf kleiner und in Grau

**Anzeige**
- Kopfzeile mit „Vorbereiten um“ und „Los um“, jeweils mit Countdown („noch 1 Std. 5 Min.“)
- Oben rechts eine gemeinsame Taste mit **Einstellungen**, **Ortsmarke** (Unterwegs-Modus, siehe unten) und **Kleiderbügel** – der Bügel blendet alle Vorbereitungen aus bzw. ein (wird im Link gespeichert). Sind alle Vorbereitungen vorbei, blendet der Ablauf sie automatisch aus („Vorbereitung erledigt ✓“); ein Tipp auf den Bügel zeigt sie kurz wieder
- Nach Stationen mit Aufenthalt oder Puffer fügt die App automatisch „Weiter“ bzw. „Weiter spätestens“ mit Uhrzeit ein – im Ablauf in derselben Zeile wie die Station („bis 17:20“), im Notiztext als eigene Zeile
- Ablauf aller Schritte mit **senkrechtem Fortschrittsbalken**, der sich mit der Zeit füllt; ein Punkt zeigt, wo man gerade steht
- Bei jedem Schritt steht, wie lange es noch dauert („in 25 Min.“) bzw. wie lange er her ist; der nächste Schritt ist hervorgehoben
- **Aufteilungsbalken** ganz unten im Ablauf: farbig in zeitlicher Reihenfolge Vorbereitung, Weg, Zeit vor Ort (z. B. durch „zuvor ankommen“ oder Puffer) und Aufenthalt, darunter die Summen und die Gesamtzeit
- Warnung, wenn man zu spät ankommen würde oder ein Zwischenstopp zu knapp ist

**Teilen und Kalender**
- **In den Kalender:** erstellt eine Kalenderdatei (.ics) mit Titel, Datum und dem Notiztext. Der Termin beginnt mit „Los“ und endet mit der letzten Station; Erinnerungen gibt es zur Vorbereitung, bei „Los“ und bei jedem „Weiter“. Auf dem Handy die Datei öffnen und „Hinzufügen“ wählen
- **Direkt eintragen:** auf dem iPhone/iPad öffnet „In Kalender“ die Termin-Vorschau mit „Zum Kalender hinzufügen“ (samt Erinnerungen); auf Android öffnet sich „Neuer Termin“ der Kalender-App, schon ausgefüllt (nur noch „Speichern“; Erinnerung = Standard des Kalenders, ohne Kalender-App ersatzweise Google Kalender im Browser). Am Computer – oder **lange drücken** – wird die .ics-Datei geladen.
- **Teilen:** öffnet das Teilen-Menü des Handys (WhatsApp, Mail, Notizen …) mit einer Kurzinfo zum Termin und dem Link (siehe „Link teilen mit Kurzinfo“)
- **QR-Code:** zeigt den Link zum Zeitplan als großen QR-Code – zum Scannen mit einem anderen Handy. Umschalter „Zeitplan / Live“: der Live-QR-Code startet bei Bedarf „Live teilen“ und enthält den Live-Link (ist Live schon an, ist „Live“ vorgewählt) (wo kein Teilen-Menü da ist, wird er kopiert). Bei einer lokal geöffneten Datei gibt es keinen Link
- **Text kopieren** für die Notizen eines vorhandenen Termins
- **Drucken** (Drucker-Symbol beim Ablauf, neben Glocke und „Display anlassen“): druckt Kopf mit Zeiten, den Ablauf mit senkrechtem Balken und Symbolen sowie den Aufteilungsbalken – ohne Notiztext und Countdown

**Einstellungen** (öffnen sich über das Symbol oben rechts als kompaktes Seitenpanel)
- Oben im Panel stehen immer die voraussichtlichen Zeiten (Vorbereiten, Los, letzte Station), jede Station zeigt ihre berechnete Uhrzeit – so sieht man beim Planen sofort, was sich ändert
- **Neu** legt einen frischen Zeitplan an – mit einer Vorbereitung (15 Min.) und einem Termin (mit „Rückgängig“)
- **Automatische Symbolwahl:** Erkennt die App im Titel oder in der Bezeichnung einer individuellen Station bzw. eines Ablauf-Punkts ein Schlagwort (rund 550 Begriffe zu 53 Symbolen, z. B. Zahnarzt → Zahn, Weihnachtsmarkt/Glühwein → Marktbude, Kino → Filmklappe, Geburtstag → Kuchen, Konzert → Musik, Elternabend → Schule), wird das passende Symbol automatisch gewählt („automatisch passend zum Text“). Ein selbst gewähltes Symbol wird nie überschrieben.
- **Symbol zum Titel** (optional, unter dem Titel in den Einstellungen; zuerst die wichtigsten, Rest über „mehr anzeigen“): steht vor dem Titel oben, im Aushang und Druck, als Emoji im Text zum Kopieren und Teilen; im Link als `i` + 1000.
- **Druckvorschau** in der Vorschau im Chat bzw. bei lokal geöffneter Datei: „Drucken“ zeigt dort statt des (nicht verfügbaren) Druckdialogs eine A4-Vorschau mit Seitenzahl, Verkleinerungsstufe und ungefähren Seitenumbrüchen.
- **Ort** (optional, über „Link zur Route“) – **Adresse** (z. B. „Hauptstr. 5, 58091 Hagen“) und/oder **Link** aus der Karten-App. Die Adresse kommt automatisch in den Kalendereintrag als Ort (iPhone, Android, Datei) und in den Notiztext („📍 Ort: …“); „Ort öffnen“: mit Adresse erscheint ein Fenster mit der Adresse (Kopieren) und dem Button „Link zum Ort öffnen“ (hinterlegter Link) bzw. „In Karten öffnen“ (Kartensuche nach der Adresse); nur mit Link öffnet sich der Link direkt. Im geteilten Link: `r` Bit 8. Erscheint als Knopf „Ort öffnen“ über dem Ablauf, im Text zum Kopieren (📍 Ort), beim Drucken als QR-Code und im geteilten Link (`r` Bit 4).
- **Leeren:** Neben „Link zum Ort“, „Link zur Route“, „Link für Infos“ (mit Beschreibung) und „Informationen“ steht ein Knopf „Leeren“, sobald dort etwas eingetragen ist (rückgängig machbar). Unter dem Ablauf stehen die Informationen mit der Überschrift „Informationen:“ in einem deutlicher umrandeten Kasten.
- **Gespeichert – Reihenfolge:** Einträge mit Datum (oder Wiederholung) stehen oben, der nächste zuerst; vergangene folgen unter dem Trenner „vorbei“ (neueste zuerst), dann unter „ohne Datum“ die übrigen – auch Pläne ohne feste Uhrzeit, wenn ein Datum gesetzt ist (Kachel: „heute“, „morgen“, „in 4 Tagen“, „Di., 01.12.“ bei vergangenen); in der Kachel steht, wann es losgeht („Vorbereiten in 3 Tagen 19 Std.“, „Los in 10 Min.“, „läuft gerade“; Vergangenes als „vorbei · TT.MM.“ am Ende dieser Gruppe). Darunter, durch eine gestrichelte Linie „ohne Datum“ getrennt, die Einträge ohne Datum – zuletzt aufgerufene zuerst. Das Datum wird jetzt mitgespeichert; beim Laden eines Eintrags ohne Datum gilt der nächste passende Tag.
- **Gespeichert** (früher „Vorlagen“; Stift neben jedem Eintrag = umbenennen – Enter oder ✓ übernimmt, Esc bricht ab; aufklappbar, mit Anzahl; offen/zu merkt sich der Browser): den aktuellen Plan unter einem Namen speichern (z. B. „Schule“) und später mit einem Tipp wieder laden – mit Stationen, Vorbereitung, Puffer, Route und Wiederholung, aber ohne Datum. Ist der Plan gerade live geteilt, wird die Live-Übertragung mit gespeichert und beim Laden wieder aufgenommen. Gleicher Name überschreibt, ✕ löscht. Das Disketten-Symbol überschreibt mit den aktuellen Einstellungen (mit „Rückgängig“). Das Teilen-Symbol teilt einen Link (mit einem Mitsende-Schlüssel `&s=…`, der aus der Live-Kennung berechnet wird und nur zu ihr passt; er verschwindet nach dem Öffnen aus der Adresszeile; bei nur verfolgten Übertragungen gibt es kein Teilen-Symbol), über den ein weiteres Gerät die Verspätungen live sieht **und selbst eintragen** darf; alle Geräte mit diesem Recht senden und empfangen. Gespeichertes liegt nur im Browser des jeweiligen Geräts.
- **Titel des Termins** (optional), z. B. „Zahnarzt“
- **Datum** (optional) über einen Kalender. Ohne Datum gilt der Plan für heute – oder für morgen, wenn er heute schon vorbei ist
- **Wiederholung** (optional): täglich, werktags (Mo–Fr), wöchentlich an ausgewählten Tagen, monatlich oder jährlich – ab dem gewählten Datum bzw. ab heute. Die App zeigt dann immer den nächsten Termin, im Kalender entsteht ein Serientermin
- **Stationen** (bis zu 12), alle vom gleichen Typ. Für jede Station stellt man ein:
  - **Bezeichnung** – jede Kategorie hat ihr eigenes Symbol im Fortschrittsbalken:

    | Kategorie | Wofür | Symbol |
    |---|---|---|
    | Vorbereitung | zu Hause fertig werden, z. B. anziehen, Tasche packen – nur „benötigte Zeit“, mit Vorschlägen für die Beschreibung. Die Beschreibung ersetzt „Vorbereiten“; Uhrzeit klein und grau | kleiner Punkt |
    | Los | Hier geht es los, z. B. „von zu Hause“, „vom Büro“ – optional mit fester Uhrzeit, ohne Aufenthalt | Pfeil |
    | Zwischenstopp | kurz etwas erledigen | kleiner Punkt |
    | Termin | Ziel mit Uhrzeit und Dauer | Zielflagge – steht davor eine Zeile „Ankommen“ (durch „zuvor ankommen“ oder nach Bus/Bahn), Kalender und die Flagge bei „Ankommen“ |
    | Beginn | Beginn einer Veranstaltung | immer Play-Zeichen (die Flagge steht bei „Ankommen“) |
    | Treffen | mit jemandem verabredet | zwei Personen |
    | Abholen | jemanden abholen | Person |
    | Bringen | jemanden irgendwo hinbringen | Person mit Pfeil |
    | Haltestelle | Bus oder Bahn – die feste Uhrzeit ist die Abfahrt; optional „Ankunft um“. Dann zeigt die Station in den Einstellungen Fahrzeit, Ankunft, Weg zum nächsten Punkt und den Puffer bis zur nächsten festen Uhrzeit (Puffer = was über das eingestellte „vorher da sein“ hinaus übrig bleibt). Schnellwahl „Verspätung: Abfahrt“ direkt an der Station (auch zugeklappt) | Bus |
    | Abfahrt | Allgemeine Abfahrt zu fester Uhrzeit, z. B. Reisebus, Fähre oder Fahrgemeinschaft – funktioniert wie die Haltestelle (optional „Ankunft um“ **oder** eine Fahrzeit, beides auch mit „ca.“, Verspätung der Abfahrt); Symbol wählbar: Bus, Zug, Auto, Schiff/Fähre, Fahrrad, zu Fuß, Flugzeug, Koffer, Treffen, Person, Pfeil, Ort, Zielflagge, Haus; voreingestellt 10 Min. vorher da, die Zeile davor heißt „Am Abfahrtsort“ | Bus |
    | Abflug | Flug – die feste Uhrzeit ist der Abflug, vorbelegt mit 2 Std. vorher da sein (Einchecken, Sicherheitskontrolle). Schnellwahl „Verspätung“ für den Abflug | Flugzeug |
    | Ankunft | Ankunft von Bus, Bahn oder Flug zu fester Uhrzeit. Direkt nach „Haltestelle“ oder „Abflug“ ergibt sich die Fahr- bzw. Flugzeit automatisch aus beiden Uhrzeiten. Eine spätere Ankunft stellst du mit der Verspätung zwischen Abflug/Haltestelle und Ankunft ein | Pfeil nach unten |
    | Pause | Rast auf langen Wegen (im Balken eigene Farbe) | Tasse |
    | Rückweg | Heimweg als letzte Station – eine Beschreibung (z. B. „Oma“) ersetzt „Zu Hause“ | Haus |
    | Individuell | alles andere, Name über die Beschreibung | Punkt |

  - **Beschreibung** (optional), z. B. „Bäcker“ – bei „Individuell“ ist das der Name der Station
  - **Details** (optional), z. B. Adresse, Raum oder Ansprechpartner – stehen im Ablauf, im Ausdruck und im Notiztext unter der Station
  - **Fest um:** eine feste Uhrzeit (mindestens eine Station braucht eine)
  - **Zeit bis hierhin:** Wegzeit (zu Fuß, mit Rad, Auto, Bus …) bzw. Abstand zur Station davor (bei der ersten: ab Los), beim Rückweg „Zeit für den Rückweg“ (wählt man „Rückweg“ als Kategorie, steht dort zunächst die Summe aller Wege davor, inkl. Fahrzeiten – frei änderbar)
  - **Puffer für den Weg** (außer bei Vorbereitungen): +5 bis +30 Min. oder +10 bis +50 % auf die Wegzeit zu dieser Station, z. B. für Stau, Parkplatzsuche oder Umsteigen. Prozent-Puffer werden auf volle 5 Min. aufgerundet
  - **zuvor ankommen:** so viele Minuten vor der Uhrzeit der Station dort sein, z. B. 15 Min. vor Beginn. Im Ablauf erscheint dann automatisch eine Zeile „Ankommen“
  - **Gründe fürs Früher-da-sein** (erscheinen, sobald „zuvor ankommen“ eingestellt ist, mehrere wählbar): z. B. Parkplatzsuche, Fußweg vom Parkplatz, Puffer, Treffpunkt, Anmeldung, Einlass, Einchecken, Sicherheitskontrolle, Ticket holen, Garderobe, Umziehen, Aufwärmen, Platz suchen oder Material aufbauen – dazu ein eigener Grund als Freitext. Sie stehen dann bei „Ankommen“ im Ablauf und im Notiztext
  - **Aufenthalt**
  - **ca.** bei „Zeit bis hierhin“ und „Aufenthalt“: die Dauer ist nur geschätzt. Alle Zeiten, die sich daraus ergeben, stehen dann mit „ca.“ da – bis zur nächsten Station mit fester Uhrzeit
- Stationen stehen zugeklappt und kompakt untereinander (Uhrzeit, Name, Kurzinfo); ein Tipp klappt eine Station zum Bearbeiten auf. Zwischen den Stationen stehen Abfahrts-, Ankunfts- und Wegzeiten, die sich beim Ändern sofort anpassen
- **Aufenthalt:** steht standardmäßig auf 0 – nur bei Zwischenstopp (10 Min.), Abholen (5 Min.) und Pause (20 Min.) gibt es einen Startwert. Beim Wechsel der Kategorie wird ein solcher Startwert nicht mitgenommen
- **Aufenthalt „Ende fest“:** Danach geht es wirklich weiter – die nächste Station rückt nach vorne. Kommt danach noch eine feste Uhrzeit, wird die gewonnene Zeit bei dieser Station zum Puffer („bis max …“, „weiter spätestens …“); mit „zuvor ankommen“ gibt es davor eine „Ankommen“-Zeile. Feste Uhrzeiten bleiben. Genauso nach der Ankunft von Haltestelle bzw. Abfahrt (mit Ankunftszeit oder Fahrzeit) und nach einer festen „Ankunft“ (z. B. nach dem Flug): Ohne „Ende fest“ an der nächsten Station geht es dort nicht automatisch direkt weiter.
- **Name statt „Los um“:** Ist die erste Station ohne Weg dorthin erreichbar (Zeit bis hierhin „–“), steht oben ihr Name (z. B. „Treffen Hbf“) statt „Los um“
- **„Los“ übernimmt:** Liegt zwischen dem automatischen „Los“ und der ersten Station keine Zeit (Zeit bis hierhin „–“), entfällt die automatische Zeile „Los“ und diese Station ist der Startpunkt (Countdown, Kalender-Beginn). Eine Station der Kategorie „Los“ bekommt den Pfeil, andere behalten ihr Symbol
- Mit **+** zwischen zwei Stationen lässt sich dort eine neue einfügen (ganz oben eine Vorbereitung)
- **Verspätungen – drei Schnellwahlen:** (1) **zwischen zwei Stationen** (⏱ im Zwischenraum, in den Einstellungen): „so viele Minuten später unterwegs“ – Stau, später losgekommen, Bus/Bahn kommt später an. Ab da rücken flexible Zeiten nach hinten, feste Uhrzeiten bleiben (dort wird der Puffer kleiner, reicht er nicht, warnt die App). (2) **später losgekommen** – im Zwischenraum nach dem automatischen „Los“ gibt es zwei Knöpfe: ⏱ **Los** (später losgekommen) und ⏱ **an** (unterwegs aufgehalten, später angekommen); überall sonst genügt ein Knopf: Die Los-Zeit oben und im Ablauf wird ersetzt, alles danach rückt nach hinten. (3) **an Haltestelle/Abflug** („Verspätung: Abfahrt/Abflug“, auch zugeklappt): Bus, Bahn oder Flug fährt später ab. „Los“ und alles davor bleiben wie geplant. Im Ablauf werden die betroffenen Uhrzeiten durchgestrichen und durch die neuen in **Rot** ersetzt, dazu „+10 Min.“ neben dem Namen
- **Drucken auf iPhone/iPad als Web-App:** Apple erlaubt in Home-Bildschirm-Web-Apps kein Drucken (der Druck-Dialog öffnet sich dort nicht). Die App zeigt stattdessen einen Hinweis: „Teilen“ schickt den Ablauf als Bild (A4) ins Teilen-Menü, dort „Drucken“ wählen; alternativ Link kopieren und in Safari öffnen
- **Ohne feste Uhrzeit:** Hat keine Station eine feste Uhrzeit, rechnet die App von der letzten Station rückwärts. Statt Uhrzeiten steht dann überall, wie viel vorher (z. B. „0:45“ mit „vorher“ darunter = 45 Min. vor der letzten Station; im Notiztext „0:45 vorher“). Die letzte Station steht ohne Zeit direkt an der Linie. Countdown und Kalenderdatei gibt es dann nicht
- **Symbol wählbar:** Bei „Individuell“ lässt sich das Symbol im Fortschrittsbalken aussuchen (Punkt, Zielflagge, Pfeil, Kalender, Bus, Tasse, Haus, Stern, Einkaufen, Sport, Buch, Herz, Ort …), bei „Ankunft“ zwischen Pfeil auf Strich und Zielflagge (Link-Kürzel `x`, ab 16: Nummer des Symbols)
- **„ca.“ bei fester Uhrzeit:** Neben „Fest um“ lässt sich „ca.“ anhaken (z. B. Ende eines Spiels). Die Uhrzeit und die Zeiten, die davon abhängen, erscheinen dann mit „ca.“ (Link-Kürzel `x`, Bit 8)
- **Erwartete Ankunft:** Passt eine feste Uhrzeit nicht mehr (Verspätung oder zu knapp geplant), steht unter der gelben Uhrzeit in Rot „erwartet 18:10“ und beim Namen ein rotes Kästchen „10 Min. zu spät“, ebenso im Hinweis oben. Ohne feste Uhrzeit verschiebt eine Verspätung die letzte Station; dort steht „Verspätung erwartet: voraussichtlich … später da“
- **Verspätungen im Notiztext:** eine eigene Zeile „Verspätung: …“ nennt, wo sie entsteht (z. B. „20 Min. später los“, „unterwegs zu Bäcker +10 Min.“, „Abfahrt Bus +5 Min.“) und was daraus folgt („Termin 9 Min. zu spät (erwartete Ankunft 18:09 Uhr)“); verschobene Zeilen nennen zusätzlich die geplante Zeit
- **Aufteilungsbalken:** Ist die Vorbereitung ausgeblendet (per Knopf oder automatisch, weil sie vorbei ist), fehlt sie auch im Balken und in der Gesamtzeit
- **„Los“ nach einem Aufenthalt:** Im Zwischenraum nach einer Station mit Aufenthalt gibt es wie nach dem automatischen „Los“ zwei Knöpfe: ⏱ **Los** (dort später/früher losgekommen – „weiter um …“ wird ersetzt) und ⏱ **an** (unterwegs aufgehalten). „Bin los“ im Unterwegs-Modus trägt genau diesen Wert ein und nimmt ein „ca.“ beim Aufenthalt heraus („Bin da“ entsprechend beim Weg dorthin) (Link-Kürzel `a` bei der Station, ab 1000 = früher)
- **Früher dran (Minuszeiten):** Die Verspätungs-Knöpfe zwischen den Stationen (und „Los“ nach den Vorbereitungen) bieten auch Minuszeiten (−1 bis −60 Min.). Flexible Zeiten rücken dann nach vorne und werden **grün** angezeigt (alte Zeit durchgestrichen, grünes Kästchen „−10 Min.“); vor festen Uhrzeiten wächst der Puffer. Im Notiztext steht „Früher dran: 10 Min. früher los …“. Auch „Bin da“ trägt Früher-da-sein so ein (Link: `v1010` = 10 Min. früher)
- **Unterwegs-Modus** (Ortsmarke oben): Im Ablauf erscheinen Knöpfe „Bin los“ bzw. „Bin da“, bei der Haltestelle „Abgefahren“ und „Angekommen“, bei Stationen mit Aufenthalt „Bin da“ und „Bin los“ (in einem gemeinsamen Rahmen; auf schmalen Handys untereinander). Antippen vergleicht die aktuelle Uhrzeit mit der geplanten und trägt die Abweichung automatisch als Verspätung ein („später los“ bzw. Verspätung auf dem Weg zu dieser Station) – mit „Rückgängig“. Früher da verringert eine eingetragene Verspätung. Nur mit fester Uhrzeit und am Tag des Termins
- **Erinnerungen** (Glocke beim Ablauf): Benachrichtigung zum Vorbereiten, 5 Min. vor „Los“ und zu „Los“. Funktioniert, solange die App geöffnet ist (am besten zusammen mit „Display anlassen“); auf iPhone/iPad nur als Web-App vom Home-Bildschirm (ab iOS 16.4). Zuverlässige Erinnerungen auch bei geschlossener App gibt es über „In den Kalender“
- **Neuladen ohne Verlust:** Wurde der Plan über einen Link geöffnet, führt die App den Link in der Adresszeile automatisch mit. Ein versehentliches Neuladen behält so alle Änderungen, auch eingetragene Verspätungen
- **Station gelöscht?** Unten erscheint kurz „Rückgängig“
- **„Display anlassen“** (neben „Ablauf“): Das Display geht nicht aus, solange der Zeitplan offen ist; nochmal tippen schaltet es wieder ab. Der Knopf erscheint nur, wenn der Browser das kann (z. B. Chrome, Edge, Safari ab iOS 16.4)
- **Link teilen mit Kurzinfo** (Knopf „Teilen“): kurzer Text über dem Link –
  ```
  📅 Name
  🗓️ Donnerstag, 26.11.2026
  🕒 Termin Arzt 18:00 (an 18:10) · Zu Hause 18:40

  ⚠️ Verspätung: 20 Min. später los.
  👉 Ganzer Plan zum Antippen:
  ```
  Zeile 3 nennt alle Stationen mit fester Uhrzeit (bei Verspätung mit neu berechneter Ankunft) und die letzte Station; die Verspätungszeile erscheint nur bei Bedarf (bei mehreren: „Mehrere Verspätungen (bis zu +15 Min.)“, früher dran: „✅ Früher dran …“)
- **Farben der Uhrzeiten:** feste Uhrzeiten in einem gelben, abgerundeten Kasten, verschobene (verspätete) Uhrzeiten rot, berechnete schwarz; ungefähre Uhrzeiten („ca.“) stehen in einem gestrichelten Kasten ohne Füllung, feste ca.-Uhrzeiten in einem hellgelben Kasten mit gestricheltem gelben Rahmen
- Stationen lassen sich mit ↑ und ↓ umsortieren und mit ✕ entfernen
- **Link zur Route** (optional), z. B. aus Google Maps oder Apple Karten über „Teilen“ kopiert. In der App erscheint dann der Button „Route öffnen“
- **Link für Infos** (optional) mit kurzer Beschreibung, wofür er ist (z. B. „Einladung“). In der App erscheint ein Button mit dieser Beschreibung, im Notiztext eine eigene Zeile
- **QR-Codes beim Drucken:** Route und Info-Link stehen auf dem Ausdruck (auch im Bild für iPhone/iPad) zusätzlich als QR-Code. Die QR-Codes erzeugt die App selbst, ohne Internetdienst
- Notiztext mit oder ohne Symbole, mit oder ohne Link

Die App rechnet von den Stationen mit fester Uhrzeit aus rückwärts bzw. vorwärts. Liegen zwei feste Uhrzeiten hintereinander, zeigt sie den Puffer – oder warnt, wenn es zu knapp wird. Die letzten Einstellungen merkt sich der Browser.

### Beispiel für den Notiztext

```
Termin: Elternabend 7b
Datum: Donnerstag, 03.12.2026

Vorbereiten: 14:15 Uhr (15 Min.)
Los: 14:30 Uhr (Weg 15 Min.)
Zwischenstopp Bäcker: 14:45 Uhr (Aufenthalt 10 Min.)
Weiter: 14:55 Uhr (Weg 25 Min.)
Termin: 15:20 Uhr
Beginn: 15:30 Uhr

Route: https://maps.app.goo.gl/AbC123xyz

Zeitplan öffnen: https://<benutzername>.github.io/termin-planer/#ztb14y15b3n15y10b6n25b2u1530n10d20261203r1.Elternabend%207b.https%3A%2F%2Fmaps%2Eapp%2Egoo%2Egl%2FAbC123xyz..B%C3%A4cker
```

Tippt man im Kalender auf den Link, öffnet sich die App mit dem kompletten Zeitplan – inklusive Titel, Datum, Stationen und Route. Links aus älteren Versionen der App funktionieren weiterhin.

## Auf GitHub Pages veröffentlichen

1. Auf GitHub ein neues **öffentliches** Repository anlegen, z. B. `termin-planer`.
2. ZIP-Datei entpacken und alle Dateien hochladen (*Add file → Upload files*, alle Dateien auf einmal auswählen, dann *Commit changes*). Es gibt keine Unterordner – alles liegt direkt im Hauptverzeichnis.
3. Im Repository *Settings → Pages* öffnen.
4. Unter *Build and deployment* bei *Source* „Deploy from a branch“ wählen, Branch `main` und Ordner `/ (root)` einstellen und speichern.
5. Nach ein bis zwei Minuten ist die App erreichbar unter
   `https://<benutzername>.github.io/termin-planer/`

Der Link im Notiztext passt sich automatisch an diese Adresse an – es muss nichts eingetragen werden.

### Update einspielen

Neue Version einfach wieder über *Add file → Upload files* hochladen und die alten Dateien überschreiben. Wer die App auf dem Home-Bildschirm hat, bekommt die neue Version beim nächsten Öffnen mit Internetverbindung.

### Eigene Adresse fest eintragen (optional)

Soll der Link immer auf eine bestimmte Adresse zeigen (z. B. eine eigene Domain), trägt man sie oben im Skript von `index.html` ein:

```js
const LINK_URL = 'https://meine-domain.de/termin-planer/';
```

## Als App auf dem Home-Bildschirm

- **iPhone / iPad (Safari):** Teilen-Symbol → *Zum Home-Bildschirm*
- **Android (Chrome):** Menü ⋮ → *Zum Startbildschirm hinzufügen* bzw. *App installieren*

Die App öffnet sich dann ohne Browserleiste und funktioniert nach dem ersten Aufruf auch ohne Internetverbindung.

## Aufbau des Links

Hinter dem `#` stehen alle Einstellungen. Zuerst ein Block aus Buchstaben und Zahlen, der mit `zt` beginnt, danach – durch Punkte getrennt – der Titel, ggf. der Route-Link und die Beschreibungen der Stationen.

| Kürzel | Bedeutung | Beispiel |
|---|---|---|
| `m` | `m0` = Vorbereitungen ausgeblendet, `m2` = Ablauf (statt Weg), `m3` = Ablauf mit ausgeblendeter Orga | `m0` |
| `p` / `c` | nur in älteren Links: Vorbereitungszeit – wird beim Öffnen zur Station „Vorbereitung“ | `p15` |
| `b` | neue Station: 2 Beginn, 3 Zwischenstopp, 4 Individuell, 5 Rückweg, 6 Termin, 7 Abholen, 8 Haltestelle, 9 Pause, 10 Bringen, 11 Treffen, 12 Abflug, 13 Ankunft, 14 Vorbereitung, 15 Los; Ablauf: 16 Programmpunkt, 17 Fester Zeitpunkt, 18 Weg, 19 Ende, 20 Orga; 21 Abfahrt (0 und 1 aus älteren Links werden zu Termin) | `b6` |
| `u` | feste Uhrzeit der Station (hhmm) | `u1400` |
| `n` | Minuten nach der vorherigen Station (Wegzeit) | `n30` |
| `y` | Aufenthalt in Minuten | `y10` |
| `e` | zuvor ankommen (Minuten vor der Uhrzeit der Station) | `e15` |
| `o` | Gründe fürs Früher-da-sein als Summe: 1 Parkplatzsuche · 2 Fußweg vom Parkplatz · 3 Puffer · 4 Treffpunkt · 5 Anmeldung · 6 Einlass · 7 Einchecken · 8 Sicherheitskontrolle · 9 Ticket holen · 10 Garderobe · 11 Umziehen · 12 Aufwärmen · 13 Platz suchen · 14 Material aufbauen – jeder Grund n zählt 2^(n−1), z. B. Parkplatzsuche + Fußweg = 1 + 2 = 3 | `o3` |
| `z` | Haltestelle/Abfahrt: Ankunft nach der Fahrt (hhmm) | `z0805` |
| `a` | Haltestelle/Abfahrt/Abflug: Verspätung der Abfahrt in Minuten | `a10` |
| `v` | Verspätung auf dem Weg zu dieser Station in Minuten (nach Haltestelle/Abflug: spätere Ankunft); vor der ersten Station: so viele Minuten später losgekommen. Ab 1000: so viel früher (`v1005` = 5 Min. früher) | `v10` |
| `x` | Bits (addiert): 1 = Zeit bis hierhin ca., 2 = Aufenthalt ca., 4 = Aufenthalt „Ende fest“, 8 = feste Uhrzeit ca.; dazu 16 × Nummer des gewählten Symbols; 1024 = gleichzeitig mit dem Punkt davor; 2048 = Abstand danach ca.; 4096 = Ende als Uhrzeit („bis“, Aufenthalt bzw. Dauer ergibt sich aus fester Uhrzeit und `y`) | `x4` |
| `l` | Details vorhanden – sie stehen hinter den Beschreibungen (und ggf. den eigenen Gründen) | `l1` |
| `t` | eigene Gründe vorhanden – sie stehen dann hinter den Beschreibungen der Stationen | `t1` |
| `d` | Datum (jjjjmmtt) | `d20261203` |
| `w` | Wiederholung: 1 täglich, 2 werktags, 3 wöchentlich, 4 monatlich, 5 jährlich | `w3` |
| `k` | Wochentage bei wöchentlich (Mo = 1, Di = 2, Mi = 4 … So = 64, addiert) | `k6` |
| `i` | Symbole im Notiztext an | `i1` |
| `r` | Links vorhanden (Bits): 1 = Route, 2 = Info-Link; sie stehen hinter dem Titel, der Info-Link gefolgt von seiner Beschreibung | `r3` |
| `f` / `s` | Puffer für den Weg zur Station in Minuten / in Prozent | `f10`, `s20` |
| `g` / `h` | nur in älteren Links: Puffer für alle Wege – wird beim Öffnen auf die Stationen verteilt | `g10` |

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App (HTML, CSS und JavaScript in einer Datei) |
| `manifest.webmanifest` | Name, Farben und Symbole für „Zum Home-Bildschirm“ |
| `sw.js` | Service Worker für die Offline-Nutzung |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | App-Symbole |
| `red-hat-*.woff2` | Schriften (lokal, ohne Google Fonts) |
| `OFL-LICENSE.txt` | Lizenz der Schriften (SIL Open Font License) |
| `README.md` | Diese Beschreibung |

`index.html` funktioniert auch allein, z. B. lokal geöffnet. Dann enthält der Notiztext keinen Link, die Offline-Funktion entfällt und ohne die `.woff2`-Dateien daneben wird eine Systemschrift verwendet.

## Datenschutz

Die App sendet keine Daten an einen Server und lädt nichts von fremden Diensten – auch die Schriften (Red Hat Display und Red Hat Text, SIL Open Font License) liegen mit im Repository. Die letzten Einstellungen werden nur im Browser des jeweiligen Geräts gespeichert (`localStorage`). Was im Link steht (Titel, Zeiten, Route, Beschreibungen der Stationen), landet in der Termin-Notiz und – beim Öffnen – im Browserverlauf.

## Versionen

Unter „Was ist neu?“ (Versionsnummer unten antippen) gibt es den Knopf **„Nach Update suchen“**: Er holt die neueste Version vom Server und lädt die App neu, wenn es eine gibt – der Plan bleibt erhalten.

Ganz unten in der App steht die Versionsnummer; antippen zeigt die Änderungen der letzten Versionen. Format **Hauptversion.Unterversion** (z. B. 3.9): Bei einer größeren Änderung (neue Funktion, neues Konzept) steigt die erste Zahl und die zweite beginnt bei 0 (3.9 → 4.0), bei einer kleinen Änderung (Korrektur, Feinschliff) steigt die zweite Zahl (3.9 → 3.10). Bei jeder neuen Version `APP_VERSION` und die Liste `CHANGES` in `index.html` sowie `CACHE` in `sw.js` (gleiche Nummer) anpassen.

## Live (geteilter Plan → Live-Plan)
- **Teilen** verschickt den Plan wie gewohnt; im Link steckt unsichtbar eine Kanal-Kennung (`?k=<Kennung>&t=<Stand>`). Sie wird beim ersten Teilen angelegt und bleibt, auch wenn der Plan danach geändert wird („Neu“ legt einen neuen Plan ohne Kanal an).
- **Empfänger** sehen einen ganz normalen Plan. Die App lauscht (solange sie geöffnet ist und im Vordergrund läuft) auf dem Kanal bei ntfy.sh.
- **„Änderungen senden“:** Ändert der Absender den geteilten Plan, erscheint auf der Startseite „Geändert, noch nicht gesendet“ mit „Änderungen senden“. Ein Tipp schickt den neuen Stand an alle; deren Plan wird beim nächsten Öffnen aktualisiert („Der Plan wurde vom Absender aktualisiert“). Nur neuere Stände werden übernommen.
- **Häkchen über dem Notiztext:** „Symbole“ (Emojis), „Kurz“ (Kurzfassung wie beim Teilen, mit Link) und – nur für den Absender eines geteilten Plans – „Bearbeitungslink“. Der Abschnitt „Notiztext“ in den Einstellungen entfällt; der Link zum Zeitplan steht immer im Text.
- **Bearbeiten-Link im Notiztext:** Bei Plänen, die du geteilt hast, ersetzt (Häkchen „Bearbeitungslink“) der Link „✏️ Zeitplan bearbeiten (nur für dich): …“ den normalen Link zum Plan – es steht also nur ein Link im Text. Damit öffnest du den Plan auf einem anderen Gerät wieder als Absender (Änderungen senden, Live starten). Ohne Häkchen steht dort der normale Link „Zeitplan öffnen“.
- **Mehrere Absender:** Wer den Plan über den Bearbeitungslink auf einem zweiten Gerät (oder bei einer zweiten Person) öffnet, ist ebenfalls Absender. Änderungen gleichen sich zwischen den Absendern automatisch ab (ca. 1 Sekunde nach dem Ändern, Nachricht `{o:1}` – Empfänger ignorieren sie). Bei den Empfängern kommt erst etwas an, wenn ein Absender „Änderungen senden“ drückt; danach ist die Leiste auf allen Absender-Geräten verschwunden. Ändern zwei gleichzeitig, gilt die letzte Änderung. Ist die App zu, wird beim nächsten Öffnen nachgeholt (ntfy.sh hält Nachrichten ca. 12 Stunden). Löscht ein Absender den Plan, ist er auch beim anderen Absender gelöscht.
- **Gespeicherte geteilte Pläne** werden über die Kennung erkannt: „Speichern“ aktualisiert den vorhandenen Eintrag (auch wenn sich der Titel geändert hat – der Name bleibt), statt einen zweiten anzulegen. Kommen Änderungen an (vom anderen Absender oder beim Empfänger über „Änderungen senden“) oder sendest du selbst, werden passende gespeicherte Einträge automatisch mit aktualisiert – so bleiben sie auch nach den 12 Stunden von ntfy.sh aktuell.
- **Teilen-Symbol** (orange, drei verbundene Punkte) in einer Kachel unter „Gespeichert“: geteilter Plan, bei dem du Absender bist (bzw. Mitabsender über den Bearbeitungslink). Beim Empfänger steht stattdessen ein graues **Schloss** (empfangener Plan, nur ansehen). **Punkt** davor: grün = gerade live · gelb = Änderungen noch nicht gesendet · grau = nur die Ansicht geändert (Vorbereitung ein-/ausgeblendet) · rot = Live-Übertragung beendet (nur in den ersten 10 Minuten) · sonst kein Punkt. Nachrichten zum Abgleich unter Absendern, „Änderungen senden“ und „Löschen“ zählen nicht als live.
- Auf der Startseite steht beim Absender dezent „· geteilt“ (mit Symbol) hinter der Zusammenfassung im Ablauf. Unter „Gespeichert“ ist die Kachel des gerade geöffneten Plans mit dunklem Rahmen hervorgehoben (live: grün).
- **„Speichern“ im Ablauf** (unter der Zusammenfassung) erscheint beim eigenen Plan bzw. beim Absender, solange der Plan noch nicht unter „Gespeichert“ liegt – auch ohne Live. Ein Tipp legt ihn mit vorgeschlagenem Namen ab (Name schon vergeben: „Name 2“ bzw. „Name - Live“), danach verschwindet der Knopf und alle weiteren Änderungen (eigene, vom anderen Absender, live) werden automatisch in diesen Eintrag übernommen. Jeder gespeicherte Plan hat dazu eine Kennung (`sid`). „Neu“ oder „Plan kopieren“ ergeben einen neuen, ungespeicherten Plan. Empfänger sehen den Knopf nicht – sie speichern über „Gespeichert“ in den Einstellungen; Änderungen des Absenders kommen danach automatisch in den Eintrag.
- **Gleiche Übertragung:** Beendet der Absender eine Live-Übertragung und startet später wieder, ist es dieselbe Übertragung (gleiche Kennung) – alle Empfänger sehen sie wieder live.
- **„Duplizieren“** (in den Einstellungen oben neben „Neu“; nicht, während man selbst live sendet): macht aus dem aktuellen Plan eine eigene Kopie mit neuer Kennung – nicht geteilt, noch nicht gespeichert, unabhängig von bisherigen Empfängern (auch Empfänger können so eine eigene Kopie anlegen). Ist der Plan noch nicht unter „Gespeichert“, kommt vorher die Frage „Plan vorher speichern?“ (Speichern und duplizieren / Ohne Speichern / Abbrechen). Rückgängig über die Meldung. Ersetzt den früheren Knopf „Neue Kennung“. Der vorgeschlagene Name zum Speichern bekommt eine Zahl („Kino 2“, „Kino 3“ …), wenn der Name schon vergeben ist.
- **Verspätung/früher:** Die Auswahl entspricht der Dauer-Auswahl – 1 bis 5 Min. minutengenau, dann in 5-Min.-Schritten bis 6 Std., danach 15-/30-Min.-Schritte bis 24 Std. (jeweils auch „früher“).
- **Markierte Änderungen beim Empfänger:** Kommt ein neuer Stand an, sind die Änderungen im Ablauf markiert – geänderte Zeiten mit der alten Zeit klein, grau und durchgestrichen, neue Stationen mit „neu“, geänderte Informationen mit „geändert“, entfernte Stationen als blasse, durchgestrichene Zeile mit „entfernt“ an ihrer alten Stelle. Darüber steht (blauer Punkt) „Aktualisiert“ mit „Gesehen“, das die Markierungen entfernt. Mehrere Aktualisierungen hintereinander werden zusammen gegen den zuletzt gesehenen Stand markiert.
- **„Live starten“** (früher „Live teilen“): kein neuer Link mehr – alle, die den Plan haben, sehen ihn automatisch als Live-Plan (Verspätungen, neue Stationen, „Beenden“ → roter Punkt). Mitsender (Link über „Gespeichert“ → Teilen, mit Schlüssel `s=`) steigen automatisch mit ein.
- **Empfänger dürfen nur ansehen:** Die Einstellungen sind gesperrt (Hinweis „Geteilter Plan – nur ansehen“ mit **„Plan kopieren“**); der Knopf für Verspätungen („Bin da“) und das Doppeltippen entfallen, „Live starten“ fehlt, der Knopf für die Vorbereitung ist sichtbar, aber gesperrt (der Absender bestimmt die Ansicht). „Gespeichert“ und „Plan aus Zwischenablage öffnen“ bleiben nutzbar. Nach „Plan kopieren“ gehört der Plan einem selbst (neue Kennung) – Änderungen und Live-Übertragungen des Absenders kommen dort nicht mehr an.
- **Löschen** (Einstellungen oben, mit Rückfrage): erscheint, sobald der Plan gespeichert ist – geteilt oder nicht – und beim Absender eines geteilten Plans. Der Plan wird auch aus „Gespeichert“ entfernt, danach beginnt ein neuer, leerer Plan. Bei einem geteilten Plan geht zusätzlich eine Lösch-Nachricht an alle Empfänger: Dort wird der Plan grau, mit rotem Hinweis „Gelöscht – dieser Plan ist nicht mehr aktuell. Den Link bitte nicht mehr verwenden.“; ein beim Empfänger gespeicherter Eintrag erscheint rot und durchgestrichen mit „vom Absender gelöscht“. Das Gerät merkt sich die gelöschte Kennung (`tpChDel`). Hinweis: ntfy.sh hält Nachrichten nur etwa 12 Stunden – wer die App in dieser Zeit nicht öffnet, bekommt das Löschen nicht mehr mit.
- Gespeicherte geteilte Pläne zeigen den grünen Punkt, sobald auf ihrem Kanal live gesendet wird.
- Ältere Links mit `?live=` funktionieren weiter (sofort Live-Ansicht).
- **Vorschau (Chat / lokal geöffnete Datei):** unten steht ein Umschalter „Vorschau: 📱 Absender / 📱 Empfänger“ – zwei simulierte Geräte mit eigenem Plan und eigener Liste „Gespeichert“; statt ntfy.sh dient ein Nachrichtenspeicher im Arbeitsspeicher. So lässt sich alles durchspielen: Teilen (Link geht an den Empfänger), Änderungen senden, Live starten, Verspätungen, Beenden, Empfänger ändert den Plan (wird eigener Plan).
- Wird beim Absender nur die Vorbereitung (bzw. Orga) ein- oder ausgeblendet, steht statt „Geändert, noch nicht gesendet“ grau **„Nur Ansicht: Vorbereitung eingeblendet“** mit dem Button „Ansicht senden“ – am Plan selbst hat sich nichts geändert; wird die Ansicht zurückgestellt, verschwindet der Hinweis.

### Ältere Beschreibung (Live teilen)
- Knopf **„Live teilen“** (beim Notiztext): erzeugt einen Link mit `?live=<Kennung>` hinter dem Plan. Wer ihn öffnet, sieht deine Verspätungen bzw. „früher dran“ sofort mit („● Live – Verspätungen aktuell · 21:25“).
- Übertragen werden **nur** die Verspätungszahlen (Los, an/Ankunft, wieder los) und welche Punkte „entfallen“ über den kostenlosen Dienst [ntfy.sh](https://ntfy.sh) im Kanal `zeitplaner-<Kennung>` – keine Namen, Orte oder Uhrzeiten; der Plan selbst steckt im Link. ntfy.sh hält Nachrichten nur einige Stunden – für Verspätungen genügt das.
- **Während der Live-Übertragung** sind die Einstellungen beim Sender gesperrt (Hinweis oben in den Einstellungen, Knopf „Live-Übertragung beenden“). Erlaubt bleiben: Verspätungen, „Fest um“ mit Uhrzeit und „ca.“ (nur wenn der Plan ohne feste Uhrzeit gestartet wurde und solange es noch keine gibt – danach lässt sich nur diese eine noch korrigieren; Tag, „bis“ usw. bleiben gesperrt), Stationen/Programmpunkte hinzufügen (im Ablauf mit kleinem blauen „neu“ markiert, neue bleiben bearbeitbar), Route, Info-Link und Informationen (mit „geändert“ markiert). Neue Stationen haben zusätzlich das Feld „Zeit bis zur nächsten Station“ direkt sichtbar (ohne Übertragung steht es bei jeder Station unter „Weitere Optionen“ und ist gleich mit „Zeit bis hierhin“ der nächsten Station): es ersetzt „Zeit bis hierhin“ der folgenden, gesperrten Station, ohne diese anzufassen; beim Beenden wird der Wert dort übernommen (im Link `n` + 20000). Im Ablauf heißt das Gegenstück „Abstand vor diesem Punkt“: es entspricht „Abstand danach“ beim Punkt davor (ohne Übertragung gleichlaufend unter „Weitere Optionen“, live bei neuen Punkten mit eigenem Wert, der beim Beenden übernommen wird; im Link `n` + 30000). Unter „Gespeichert“ lässt sich die laufende Übertragung abspeichern (mit den ursprünglichen Zeiten); gespeicherte Live-Übertragungen haben einen Punkt in derselben Farbe wie beim Zuschauer – grün leuchtend = läuft, grau = keine Meldung (mehr) auf ntfy.sh, rot = vom Sender beendet (dazu fragt die App ntfy.sh höchstens einmal pro Minute ab; die laufende ist umrandet); nach „Beenden“ wird der Punkt sofort rot. Tippt man eine beendete (rote) Übertragung an, öffnet sie sich als normaler Plan, und der Eintrag bleibt ab dann ein normaler Plan ohne Punkt – zu ihnen lässt sich auch während einer Übertragung wechseln; ist die laufende noch nicht gespeichert, kommt ein Hinweis mit „Erst speichern, dann wechseln“ bzw. „Ohne Speichern wechseln“. Auch zu normalen gespeicherten Plänen ohne Live-Übertragung lässt sich wechseln (mit demselben Hinweis, falls die laufende Übertragung noch nicht gespeichert ist). Zuschauer sehen den Stand am Punkt in der Live-Zeile: grün leuchtend = läuft; grau = keine Meldung (mehr) auf ntfy.sh – „Noch nicht live“ (Plan noch nicht durchgelaufen) bzw. „Live beendet“ (Plan vorbei); rot „Live beendet“ = der Sender hat „Beenden“ gedrückt (dabei geht eine Ende-Meldung an ntfy.sh). Beim Sender gibt es in der Live-Zeile unter „Ablauf“ außerdem einen Knopf „Speichern“ (neben „Beenden“; Zuschauer haben ihn nicht): gibt es den Namen schon (z. B. derselbe Plan ohne Live), heißt der Eintrag „Name - Live“ (ggf. durchnummeriert) – das gilt auch für den Namensvorschlag unter „Gespeichert“; er legt die Übertragung unter „Gespeichert“ ab bzw. aktualisiert sie („Speichern“ = schon gespeichert). Im Namensfeld neben „Speichern“ steht immer ein Vorschlag (gespeicherter Name der Übertragung, sonst Titel, sonst Termin bzw. Ziel). Zeiten, die sich durch neue Stationen, „entfällt“ oder geänderte Wege verschieben, zeigen die ursprüngliche Zeit klein, grau und durchgestrichen (auch im Aushang); kommt eine Verspätung dazu, steht stattdessen die neue geplante Zeit durchgestrichen da (bei „ca.“-Zeiten nach den üblichen Regeln). Alle Änderungen gehen über ntfy.sh auch an die Zuschauer (sehr lange Informationen können das Limit von ca. 4 KB pro Meldung überschreiten).
- Das Gerät, auf dem „Live teilen“ gedrückt wurde, sendet; die anderen folgen nur. Wer einem Live-Link folgt, kann **nur ansehen**: Einstellungen sind gesperrt (Hinweis oben in den Einstellungen), „Bin da“ und Verspätungen gehen nicht; einen Knopf „Nicht mehr folgen“ gibt es nicht – dafür einfach einen neuen Plan anlegen. Mit **„Plan kopieren“** wird daraus ein eigener Plan – die Live-Verfolgung endet, und alles lässt sich wieder normal einstellen. Ausnahme: Ein Link mit passendem Mitsende-Schlüssel (Teilen-Symbol bei „Gespeichert“) macht das öffnende Gerät zum Mitsender – dann senden und empfangen alle berechtigten Geräte, die letzte Änderung gilt. Der Live-Kanal hält Nachrichten nur etwa 12 Stunden. „Beenden“ bzw. „Nicht mehr folgen“ in der Live-Zeile oben im Ablauf.
- **Fehlermeldungen beim Senden/Löschen** nennen den Grund: zu viele Anfragen an ntfy.sh (HTTP 429), anderer Serverfehler, Gerät offline oder ntfy.sh nicht erreichbar (z. B. durch WLAN-Sperre oder Inhaltsblocker).
- **Ausweichweg beim Senden:** Scheitert die normale Anfrage an ntfy.sh (z. B. weil ein Browser-Blocker sie abfängt), sendet die App die Nachricht ein zweites Mal ohne CORS (`mode: 'no-cors'`, Antwort nicht lesbar). Erst wenn auch das scheitert, kommt die Meldung „nicht erreichbar“.
- **„Verspätungen zurücksetzen“** (Startseite, nur im Bearbeitungsmodus der Verspätungen, also nach Tipp auf die Ortsmarke bzw. Doppeltippen): löscht alle eingetragenen Verspätungen/„früher dran“ und alle Rückmeldungen („Bin da“, „Bin los“, „Gestartet“, „Fertig“, „Angekommen“, abgefahren) – mit „Rückgängig“.
