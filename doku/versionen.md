# Versionshinweise

Was sich mit jeder Version geändert hat. Steht unter **Status** ein Hinweis, lesen Sie ihn vor dem Update; wie das Update selbst abläuft, steht unter [Aktualisieren](aktualisieren.html).

## NETbrain 0.7.7

**Stand:** 29. Dezember 2026

**Status:** Keine Eingriffe nötig. NETbrain und der Container der Schnittstelle werden zusammen aktualisiert. Empfohlen:
die Ordnerrechte bestehender Verbindungen einmal prüfen (siehe „Für Administratoren“).

### Wissen lesen

- **Bilder groß ansehen.** Ein Klick auf eine Abbildung öffnet sie groß, ein weiterer zeigt sie in ihrer echten Größe.
  Escape schließt die Ansicht. Das geht auf Wissensseiten, in der Vorschau beim Einwerfen und im Eingang.

### Wissen pflegen

- **Bildnummern bleiben stehen.** Wer Beschreibungen für mehrere Bilder nachträgt, sieht jedes Bild unter seiner festen
  Nummer. Bisher rückten die übrigen nach jeder Beschreibung auf.
- **Einarbeiten meldet, was nicht geht.** Ein Beitrag, der für das automatische Einarbeiten zu lang ist, wird nicht mehr
  still gekürzt, sondern mit einem Hinweis abgelehnt. Auch eine abgebrochene Verbindung steht jetzt am Beitrag.
- **Kein veralteter Entwurf mehr.** Nach dem Speichern einer Wissensseite löscht der Browser den Entwurf dazu. Bisher
  konnte der Editor ihn später wieder anbieten.

### Kundenportal

- **Bilder in voller Größe.** Ein Klick auf ein Bild öffnet das Original, sobald das Portal neu abgeglichen ist.
- **Klarer Hinweis bei der Freigabe.** Der Dialog sagt jetzt, dass der ganze Text einer Seite öffentlich wird. Internes
  gehört auf eine eigene, nicht freigegebene Seite.

### Schnittstelle

- **Ordnerauswahl bleibt erhalten.** Nach einem falschen Passwort kam die Zustimmungsseite ohne die gewählten Ordner
  zurück; wer dann zustimmte, gab den ganzen Bereich frei. Die Auswahl bleibt jetzt stehen. Ist ein gewählter Ordner
  inzwischen weggefallen, fragt NETbrain nach, statt die Verbindung herzustellen.
- **Bilder aus dem Chat.** Ein KI-Programm erreicht die Bilddaten meist nicht. Die Beschreibung des Werkzeugs sagt ihm
  jetzt, dass es den Beitrag ohne Bild einreicht, die Stelle im Text benennt und darauf hinweist.

### Für Administratoren

- **Bestehende Verbindungen prüfen.** Das Update ändert keine Rechte. Unter Administration → Schnittstelle steht, welche
  Ordner eine Verbindung liest. Liest eine den ganzen Bereich, obwohl sie beschränkt sein sollte: widerrufen und im
  Programm neu verbinden.
- **Leere Ordner** sind auf der Seite der Schnittstelle gekennzeichnet. Entfernen lassen sie sich unter
  Administration → Ordner.
- **Ordner als JSON einlesen.** Die Seite sagt jetzt, was der Import tut: Er ändert nur die Liste der Ordner und ihre
  Beschreibungen. Seiten bleiben, wo sie sind, und Ordner werden nicht umbenannt.

## NETbrain 0.7.6

**Stand:** 15. Dezember 2026

**Status:** Keine Eingriffe nötig. NETbrain und der Container der Schnittstelle werden zusammen aktualisiert.
Bestehende Verbindungen und Token behalten ihre Rechte; ein auf Ordner beschränktes Token liest keine offenen Fragen mehr.

### Schnittstelle

- **Einreichen wird bewusst vergeben.** Auf der Zustimmungsseite ist das Recht, Beiträge in den Eingang einzureichen,
  nicht mehr vorangekreuzt. Wer es einem Programm geben will, kreuzt es an.
- **Offene Fragen nur ohne Ordnerbeschränkung.** Offene Fragen gehören zu keinem Ordner. Ein Token oder eine Verbindung,
  die auf einzelne Ordner beschränkt ist, liest sie deshalb nicht mehr.
- **Erneuerung einer Verbindung.** Ein Erneuerungstoken, das NETbrain nie ausgestellt hat, beendet die Verbindung nicht
  mehr. Wird ein bereits abgelöstes Token erneut vorgelegt, widerruft NETbrain die Verbindung wie bisher.
- **Grenzen für Bilder.** Die Regeln der Schnittstelle und die Beschreibung des Werkzeugs zum Einreichen nennen jetzt,
  wie viele Bilder ein Beitrag mitbringen darf und wie groß jedes sein darf.

## NETbrain 0.7.5

**Stand:** 15. Dezember 2026

**Status:** Ein Handgriff am Reverse-Proxy vor NETbrain: den Pfad `/api/dienst/` von außen sperren (Dokumentation,
Reverse-Proxy, Punkt 9). NETbrain und der Container der Schnittstelle werden zusammen aktualisiert.

### Sicherheit der Schnittstelle

- **Zustimmung beim Verbinden eines Programms.** Die Seite warnt jetzt bei jedem Ziel: Zustimmen soll nur, wer die
  Verbindung gerade selbst gestartet hat. Wer den Link von jemand anderem bekommen hat, lehnt ab.
- **Interne Dienstroute.** NETbrain prüft die Signaturköpfe, bevor es den Inhalt einer Anfrage liest, liest höchstens
  vier große Anfragen zugleich und bricht nach 30 Sekunden ab. Die Sperre am Reverse-Proxy bleibt trotzdem nötig.
- **Registrierung von Programmen.** Die Ablage lässt sich durch viele Registrierungen nicht mehr füllen. Ein Programm,
  das sich bei jeder Verbindung mit einem anderen lokalen Port meldet, steht nur noch einmal in der Liste.

### Schnittstelle

- **Verständliche Ablehnungen.** Eine unveränderte Überarbeitung und eine erschöpfte Tagesquote für Bilder kommen
  jetzt mit ihrer Meldung beim Programm an, nicht mehr als Störung der Kopplung oder als „in 60 Sekunden erneut“.

## NETbrain 0.7.4

**Stand:** 10. Dezember 2026

**Status:** Keine Eingriffe nötig. NETbrain und der Container der Schnittstelle werden zusammen aktualisiert. Wer Bilder
über die Schnittstelle einreichen will, lässt am Reverse-Proxy Körper bis 6 MiB zu.

### Schnittstelle

- **Bilder beim Einreichen.** Ein Beitrag bringt mit `bilder` bis zu vier Bilder mit (PNG, JPEG, WebP, je höchstens
  1 MB, als Base64-Text). Im Text steht jedes an seiner Stelle als `![Beschreibung](bild:1)`. Die Wissenspflege sieht
  die Bilder vor der Freigabe. Bei der Art `korrektur` gibt es keine Bilder.
- **Art `ueberarbeitung`.** Ein angeschlossenes Programm reicht den ganzen neuen Text einer bestehenden Seite ein. Er
  wartet als Änderungsvorschlag mit Gegenüberstellung in der Wissensprüfung; veröffentlicht wird erst nach der
  Freigabe. Ein unveränderter Text wird abgewiesen.
- **OAuth-Verbindung auf Ordner beschränken.** Auf der Zustimmungsseite lässt sich unter „Auf einzelne Ordner beschränken“
  wählen, welche Ordner des Bereichs das Programm sieht. Ohne Auswahl gilt wie bisher der ganze Bereich.

### Wissen pflegen

- **Bilder verschieben und entfernen.** Der Editor listet unter „Bilder im Text“ jedes Bild mit Vorschau. Die Pfeile
  schieben es um einen Absatz nach oben oder unten, „Entfernen“ nimmt es aus dem Text. Gültig wird beides mit dem
  Speichern.

## NETbrain 0.7.3

**Stand:** 10. Dezember 2026

**Status:** Keine Eingriffe nötig.

### Wissen pflegen

- **Originaldokument nachträglich anhängen.** Beim Bearbeiten einer Seite lässt sich ein PDF, Bild oder eine Textdatei
  (bis 10 MB) anhängen oder das vorhandene Dokument ersetzen. Gilt für Änderungen im Bestand die Freigabe durch eine
  zweite Person, reist die Datei im Vorschlag mit und lässt sich dort vor der Freigabe ansehen.
- **Prüfung jetzt fällig.** Der neue Knopf auf jeder Seite merkt sie mit einem kurzen Hinweis zur fachlichen Prüfung
  vor. Die Seite steht sofort unter „Qualität“; der Hinweis erscheint auf der Seite und an Chat-Antworten, die sie
  als Quelle nennen.
- **„Als geprüft markieren“ erledigt den Termin.** Ein erreichter oder überschrittener Prüftermin wird dabei entfernt;
  bisher blieb die Seite überfällig, bis jemand den Termin von Hand änderte. Ein künftiger Termin bleibt stehen.

### Oberfläche

- **Aufgeräumte Seitenleiste.** Die Hauptwege stehen als Zeilen, seltene Wege (Landkarte, Alle Seiten, Nachweise,
  Qualität, Ähnliche, Papierkorb) als kleine Knöpfe darunter. Der Seitenbaum beginnt deutlich weiter oben.
- **Wissensprüfung ohne Querscrollen.** Tags stehen unter dem Titel, Herkunft und Beleg beim Einreicher, das Datum
  unter der Frist. Auf dem Handy steht jeder Beitrag als Karte.
- Eingabefelder haben überall Innenabstand und einheitliche Höhe, auch auf „Ordner“ und „KI“.
- Die Kopfzeile überdeckt bei schmalen Fenstern (unter etwa 1180 px) den KI-Chat nicht mehr.

## NETbrain 0.7.2

**Stand:** 8. Dezember 2026

**Status:** Keine Eingriffe nötig. Die Ordnerstruktur pflegen jetzt Administratoren. Wer die Anmeldung über OAuth nutzen
will, gibt am Reverse-Proxy alle Pfade der Schnittstelle an den Container.

### Wissen erfassen

- **Die KI schlägt den Zielordner vor.** Ist eine Ordnerstruktur gepflegt, wählt die Aufbereitung beim Erfassen und im
  Sammelimport den passenden Ordner anhand der Beschreibungen. Die Vorschau nennt ihn, der Eingang zeigt ihn
  vorbelegt; die Wissenspflege entscheidet weiterhin. Passt kein Ordner, bleibt das Feld leer.

### Schnittstelle

- **Anmeldung über OAuth.** Programme wie Claude verbinden sich ohne Zugriffstoken: MCP-Adresse eintragen, im Browser
  bei NETbrain anmelden, mit dem Passwort zustimmen. Jede Person arbeitet mit dem eigenen Konto; die Verbindung steht
  neben den Zugriffstoken und wird dort widerrufen. Einschalten unter **Administration → Schnittstelle → Anmeldung über
  OAuth**; die Vorgabe ist aus. Der Reverse-Proxy muss dafür auch `/.well-known/…`, `/authorize`, `/token` und
  `/register` an den Container geben.
- **Schreibregeln lesen.** Das neue Werkzeug `schreibregeln_lesen` (REST: `GET /api/v1/regeln`) nennt Kategorien, Form
  und Längengrenzen eines Beitrags. Ein angeschlossenes Programm schreibt damit gleich so, wie NETbrain es erwartet.
- **Kategorie beim Einreichen.** Eine neue Seite kann mit `kategorie` eine Kategorie vorschlagen; der Typ folgt
  daraus. Die Wissenspflege entscheidet weiterhin.
- **Seiten mit Pflegebedarf finden.** Die Seitenliste filtert mit `pruefung` nach überfälliger Prüfung, wartender
  Korrektur oder beidem.
- **Hausregeln und offene Fragen, auf Wunsch.** Unter **Schnittstelle → Bereich → Außer Seiten** lassen sich die
  Hausregeln der Aufbereitung (für Token mit Recht zum Einreichen) und die offenen Fragen aus dem Chat (für Konten
  der Wissenspflege, Werkzeug `offene_fragen_auflisten`) freigeben. Beides ist ausgeschaltet, bis Sie es ankreuzen.
- **Mehrere Beiträge aus einem Anlass.** Derselbe Beleg, etwa eine Ticketnummer, sperrt einen zweiten Beitrag nur
  noch, wenn auch der Titel gleich ist. Textgleiche Beiträge werden weiterhin abgewiesen.

### Für Administratoren

- **Ordnerstruktur in der Verwaltung.** Die Seite „Ordner“ steht jetzt unter Administration und ist Administratoren
  vorbehalten; bisher lag sie in der Wissenspflege. Struktur und Beschreibungen bleiben erhalten.
- In der Ordnerwahl von Bereich und Zugriffstoken sind Unterordner wieder eingerückt.

## NETbrain 0.7.1

**Stand:** 8. Dezember 2026

**Status:** Keine Eingriffe nötig.

### Wissenspflege

- **Ordnerstruktur mit Beschreibung.** Unter „Ordner“ legt die Wissenspflege Ordner an und beschreibt in einem Satz,
  was hineingehört. Ordner ohne Seiten lassen sich dort wieder entfernen. Die Struktur liegt im Vault und ist damit
  Teil der Sicherung.
- **Struktur als JSON.** Die Ordnerstruktur lässt sich als JSON herunterladen und einlesen, ergänzend oder ersetzend.
  Eine Beispieldatei zum Anpassen steht auf derselben Seite.
- **Ordnervorschläge.** Ist eine Struktur angelegt, schlagen Eingang und Seitenbearbeitung deren Ordner samt
  Beschreibung vor statt der allgemeinen Empfehlungen.

### Schnittstelle

- **Zielordner beim Einreichen.** Ein neuer Beitrag kann seinen Zielordner vorschlagen (Feld `ordner`). Der Eingang
  belegt das Ordnerfeld damit vor; die Wissenspflege entscheidet weiterhin. Ein Ordner außerhalb des Bereichs oder
  ohne Eintrag in Struktur und Bestand wird mit `ordner-unbekannt` abgewiesen.
- **Ordnerliste mit Beschreibung.** Die Ordnerliste der Schnittstelle nennt auch leere Ordner der Struktur und ihre
  Beschreibung, damit ein Agent den passenden Ordner wählen kann.
- Nach einer Störung der Verbindung zu NETbrain prüft die Schnittstelle den Zustand nach fünf Sekunden erneut.

### Für Administratoren

- **Kopplung ohne Handgriff.** `install.sh mcp` trägt den Kopplungsschlüssel selbst in NETbrain ein. Weicht ein
  bereits eingetragener Schlüssel ab oder kommt er aus der Umgebung, bleibt er unangetastet, und der Installer nennt
  den nächsten Schritt.
- Ist NETbrain noch nicht eingerichtet, sagt der Installer das, statt auf einen fehlenden Schlüssel zu zeigen.
- Die Dokumentation beschreibt Ordnerstruktur, Kopplung und die Neuerungen aus 0.7.0 (Word, PowerPoint,
  Sammelimport, Zugriffstoken).

## NETbrain 0.7.0

**Stand:** 8. Dezember 2026

**Status:** Keine Eingriffe nötig. Die Schnittstelle ist ein optionaler Baustein und bleibt aus, bis sie eingerichtet wird.

### Schnittstelle (neu, optional)

- **REST-API und MCP-Server.** Eigene Programme und KI-Agenten können das Firmenwissen durchsuchen, Seiten lesen und
  Beiträge einreichen. Die Schnittstelle läuft als eigener Container neben NETbrain und hält selbst kein Wissen.
  Einrichten mit `install.sh mcp`; die Dokumentation steht unter „Schnittstelle“.
- **Zugriffstoken je Konto.** Unter „Mein Konto → Zugriffstoken“ stellt jede Person eigene Token aus, mit Laufzeit und wahlweise dem Recht
  „einreichen“. Ein Token sieht nie mehr als das Konto und verfällt bei Passwortwechsel, neuem zweiten Faktor und
  Sperre.
- **Bereich.** Die Verwaltung legt fest, welche Ordner die Schnittstelle herausgibt. Die Vorgabe ist leer: Ohne
  gewählten Ordner liefert sie keine Seite. Ein Token lässt sich zusätzlich auf einzelne Ordner beschränken.
- **Einreichen statt veröffentlichen.** Was über die Schnittstelle geschrieben wird, landet im Eingang und wird von der
  Wissenspflege freigegeben: als neue Seite, Ergänzung oder Korrektur einer bestehenden Seite.
- **Hinweise beim Einschalten.** Einschalten verlangt die Bestätigung von sechs Hinweisen zur Verantwortung des
  Betreibers. Ändern sich die Hinweise mit einem Update, bleibt die Schnittstelle aus, bis sie erneut bestätigt sind.

### Chat

- **Schreiben während der Antwort.** Das Eingabefeld bleibt frei, solange die KI antwortet. Eine abgeschickte
  Nachricht wartet über dem Feld und geht nach der Antwort von selbst hinaus. „Jetzt senden“ stoppt die laufende
  Antwort und schickt sie sofort; das Kreuz holt sie zurück ins Feld.

### Wissen erfassen

- **PowerPoint.** Erfassung und Sammelimport lesen `.pptx`-Dateien: Text je Folie samt Tabellen und Notizen. Bilder,
  Diagramme und SmartArt werden gezählt und im Hinweis genannt, nicht übernommen.
- **Keine doppelten Dateien im Sammelimport.** Eine Datei wird abgewiesen, wenn sie schon wartet, im Eingang liegt
  oder als Anhang an einer Seite hängt.
- **Bessere Verweise.** Die Aufbereitung kennt jetzt die Seitentitel, die zum Text passen, statt der zuletzt
  geänderten. Vorgeschlagene Verweise treffen dadurch häufiger die richtige Seite.

### Wissenspflege

- Beiträge im Eingang zeigen ihre Herkunft (Schnittstelle, Tokenname) und einen Beleg, etwa eine Ticketnummer.
- Eine Ergänzung setzt die betroffene Seite nicht auf „gemeldet“; das tut nur eine Korrektur.

### Für Administratoren

- Neu: **Verwaltung → Schnittstelle** mit Schalter, Bereich, Kopplung und Protokoll. Jeder Abruf wird mit Konto, Token
  und Seite protokolliert, nie mit dem Fragetext.
- Die Schnittstelle hat eine eigene Mindestähnlichkeit für die Bedeutungssuche (KI → „Mindestähnlichkeit der
  Schnittstelle“); leer gilt der Wert des Chats.
- Die Passwortabfrage am zweiten Faktor ist gedrosselt.
- Lizenz: Mit einer Volllizenz braucht die Schnittstelle den Baustein `mcp`; in der Testphase ist sie frei.

## NETbrain 0.6.5

**Stand:** 27. November 2026

**Status:** Keine Eingriffe nötig.

### Chat

- **Warnhinweis an Quellen.** Stützt sich eine Antwort auf eine Seite, deren Prüfung überfällig ist oder die als
  veraltet oder fehlerhaft gemeldet wurde, steht das direkt an der Quelle. Die KI weist in der Antwort darauf hin.

### Wissen erfassen

- **Sammelimport.** Unter „Firmenwissen erfassen“ → „Viele Dateien auf einmal“ lassen sich PDF-, Word-, Text-,
  Markdown- und CSV-Dateien gemeinsam hochladen. Jede Datei wird im Hintergrund aufbereitet und landet ohne Vorschau
  bei der Wissenspflege; die Seite zeigt den Stand je Datei und darf geschlossen werden. Bilder und eingescannte PDFs
  weiter einzeln erfassen.
- **Tageskontingent.** Unter „Konto“ und im Sammelimport steht, wie viele KI-Anfragen und Datei-Uploads heute
  verbraucht sind und wann das Kontingent wieder voll ist.

### Wissenspflege

- Einwürfe aus dem Sammelimport sind in der Wissensprüfung gekennzeichnet.
- Die Liste lässt sich nach Einreicher filtern. Mehrere Beiträge lassen sich mit einer gemeinsamen Begründung
  ablehnen; veröffentlicht wird weiter einzeln.

### Für Administratoren

- Der Sammelimport legt seine Warteschlange unter `/data` ab (`sammelimport.json`, Ordner `sammelimport/`). Jede Datei
  zählt gegen die bestehenden Tagesgrenzen je Konto für Uploads und KI-Anfragen.

## NETbrain 0.6.4

**Stand:** 26. November 2026

**Status:** Keine Eingriffe nötig.

### Chat

- **Lücke melden.** Findet der Chat im Firmenwissen nichts, lässt sich die Frage mit „Lücke an die Wissenspflege
  melden“ weitergeben. Vor dem Absenden kannst du sie kürzen. Die Meldung ist anonym: Die Wissenspflege sieht nur
  den Text und den Tag, keinen Namen.

### Wissenspflege

- Neu unter Wissenspflege: **Offene Fragen**. Gemeldete Lücken stehen dort, die häufigsten zuerst, mit der Zahl
  offener Fragen in der Seitenleiste. „Antwort erfassen“ öffnet die Erfassung mit der Frage als Titel; „Beantwortet“
  und „Verwerfen“ haken sie ab.

### Für Administratoren

- Die Nutzungsauswertung zählt gemeldete Lücken je Zeitraum.
- Die Sicherung nimmt die offenen Fragen mit (`offene-fragen.json`).

## NETbrain 0.6.3

**Stand:** 25. November 2026

**Status:** Keine Eingriffe nötig.

### Suche und Chat

- **Bedeutungssuche (optional).** Findet Firmenwissen auch ohne gemeinsames Wort, etwa „Abwesenheit“ zur Seite
  „Urlaubsantrag“. Einschalten unter Administration → KI → Bedeutungssuche mit einem Embedding-Modell auf dem eigenen
  KI-Server (z. B. Qwen3-Embedding-0.6B). Ohne Modell bleibt alles wie bisher. Private Notizen werden nicht einbezogen.
- Neues und Geändertes wird nach dem Speichern im Hintergrund nachgezogen; fällt der KI-Server aus, sucht NETbrain
  weiter über Wörter.

## NETbrain 0.6.2

**Stand:** 19. November 2026

**Status:** Keine Eingriffe nötig.

### Anmeldung und Chat

- Der Chat entsperrt sich bei der Anmeldung mit demselben Passwort; die zweite Passwortabfrage entfällt. Bei einem
  anderen Chat-Passwort, in einem neuen Tab oder nach Ablauf der Frist fragt der Chat wie bisher. Abmelden räumt
  die Schlüsselkopie des Tabs ab.
- Die Chat-Automatik sieht die Titel der gefundenen Seiten und zieht Firmenwissen auch ohne Firmenbezug in der Frage heran.

### Wissen

- **Vier-Augen-Prinzip einstellbar** unter Administration → Einstellungen: Aus, Nur Eingang (Vorgabe) oder Eingang und
  Bestand. In der Stufe „Eingang und Bestand“ wird jede Bearbeitung einer Seite ein Vorschlag, den ein zweiter Kurator
  freigibt. Ist die Seite inzwischen geändert, lässt sich der Vorschlag nur noch ablehnen.
- Die Startseite durchsucht das Firmenwissen. Datumsangaben stehen einheitlich im deutschen Format.

### Betrieb

- Die Sicherung nimmt Chat-Bewertungen und Nutzungszähler mit. Beim Zurückspielen bleiben vorhandene Einträge stehen.
- Das Cookie der Anbieterwahl trägt über HTTPS das Attribut `Secure`.
- Die Seite **Lizenz** bietet bei fehlender Aktivierung keine Verlängerung mehr an.
- Die Logo-Uploads in Einstellungen und Kundenportal tragen eine deutsche Beschriftung.
- Rückfragen vor Ablehnen, Verwerfen und Zurücksetzen erscheinen auch unter einer strengen Inhaltsrichtlinie.

## NETbrain 0.6.1

**Stand:** 12. November 2026

**Status:** Keine Eingriffe nötig.

### Nutzung

- Neuer Bereich **Administration → Nutzung**: aktive Nutzer je Tag und Woche, Aufrufe je Bereich, Suchen und
  Suchen ohne Treffer, Chat-Anfragen je Modell, Einreichungen und Veröffentlichungen mit Durchlaufzeit, Diktate.
- Gezählt wird je Tag ohne Personenbezug: keine Namen, keine Suchbegriffe, keine Inhalte. Die Zahlen bleiben
  13 Monate und verlassen die Installation nicht.

### Erfassen

- Beim Aufbereiten liest die KI eingesetzte Bilder mit, sofern ein Bildmodell eingestellt ist (höchstens fünf je
  Erfassung). Die eigene Bildbeschreibung geht dabei vor und fließt jetzt in den Entwurf ein.

### Lizenz

- **Lizenz verlängern:** Läuft die Lizenz ab oder ist sie abgelaufen, fragt die Seite **Lizenz** die Verlängerung
  direkt beim Herausgeber an. Nach einer Testlizenz heißt der Weg „Lizenz anfordern". Eine Testlizenz lässt sich
  nur noch anfordern, solange noch keine Lizenz hinterlegt war.
- Die Lizenz bestätigt sich auch dann regelmäßig beim Lizenzdienst, wenn sich tagelang niemand anmeldet.

## NETbrain 0.6.0

**Stand:** 12. November 2026

**Status:** Keine Eingriffe nötig.

### Chat

- **Antworten bewerten:** Unter jeder Antwort stehen Daumen hoch und runter. Bei Kritik lassen sich Grund,
  Kommentar und auf Wunsch Frage und Antwort mitsenden.
- **Antwortqualität:** Unter **Administration → KI → Antwortqualität** steht die Auswertung je Modell, ohne
  Namen der Bewertenden. Administratoren können einzelne Bewertungen entfernen.

### Eingang: Vier-Augen-Prinzip

- Kuratoren geben ihre eigenen Einreichungen nicht mehr selbst frei; das übernimmt ein anderer Kurator.
  Ablehnen bleibt möglich. Gibt es nur einen Kurator, bleibt die Freigabe wie bisher.

### Privater Vault

- Bilder aus eigenen Ordnern erscheinen, auch in Obsidians Schreibweise `![[bild.png]]`.
- Bilder lassen sich mit Strg+V in bestehende Notizen einfügen; sie landen in Obsidians Anhangsordner.

### Suche und Seitenleiste

- Die Suche findet gebeugte Formen und Grundwörter: „gesichert" trifft die Seite „Datensicherung".
- Der Seitenbaum öffnet den Ordner der offenen Seite und die Ordner mit Filtertreffern.
- Der private Baum erscheint ohne Neuladen.

### Behoben

- Die Schrift Inter wird mitgeliefert, statt auf eine installierte zu hoffen.
- Die Landkarte zeigt ihre Kategoriefarben wieder.
- Mehrere Bildbeschreibungen beim Erfassen lassen sich nacheinander eingeben.
- Während des vorläufigen Passworts führt ein abgeschicktes Formular auf die Kontoseite statt auf eine
  Fehlerseite.
- Suchauszüge im Kundenportal zeigen keine Lücken vor Satzzeichen und stellen &, < und > richtig dar.
- Der Installationslink fordert nur noch zur Einrichtung auf, solange sie offen ist.

## NETbrain 0.5.9

**Stand:** 3. November 2026

**Status:** Keine Eingriffe nötig.

### Eigene Akzentfarbe und Sicherungen

- **Akzentfarbe:** Unter **Administration → Einstellungen** lässt sich neben dem Logo eine eigene Farbe für
  Knöpfe, Verweise und Hervorhebungen wählen. Sie gilt im Firmenwissen und bei der Anmeldung; der private
  Bereich bleibt grün. Zu dunkle Farben werden für die Lesbarkeit aufgehellt.
- **Sicherungen herunterladen:** Die Einstellungen listen die vorhandenen Sicherungen zum Herunterladen.
  Die Dateien sind mit der Sicherungs-Passphrase verschlüsselt. Bei abgelaufener Lizenz steht die neueste
  unter **Lizenz → Daten mitnehmen**.

### Oberfläche aufgeräumt

- In der Seitenleiste lassen sich die Wissensseiten zuklappen und nach Titel oder „Neueste" sortieren.
- Die Verwaltung hat eine Seitenleiste wie das Firmenwissen.
- Unter einem Artikel stehen Verweise und ähnliche Seiten nebeneinander, das Umfeld ist zugeklappt.
  Die Freigabe fürs Kundenportal sitzt in der Werkzeugleiste.
- Die Index-Seite erscheint nicht mehr unter „Was neu ist", in der Suche und als Chat-Quelle.
- Die Modellauswahl im Chat zeigt kurze Namen.
- Beim Seitenwechsel springt die Ansicht nicht mehr, auch nicht mit einer selbst gewählten Breite der
  Seitenleiste.

### Erfassung und Fehlermeldungen

- Die Erfassung von Firmenwissen läuft nicht mehr in die Zeitgrenze eines vorgeschalteten Proxys.
- Antwortet ein vorgeschalteter Proxy oder ein Fremddienst (Lizenzdienst, KI-Anbieter, Portal) mit
  einer Fehlerseite, erscheint eine verständliche Meldung statt „Unexpected token '<'".

## NETbrain 0.5.8

**Stand:** 2. November 2026

**Status:** Keine Eingriffe nötig.

### Chat

- Quellenangaben in Antworten wie [Datensicherungskonzept] sind Links auf die herangezogene Seite.

### Administration neu gegliedert

- Sechs Reiter: Übersicht, Konten, KI, Einstellungen, Kundenportal, Lizenz. Auf dem Handy eine wischbare Zeile.
- **Übersicht** zeigt nur den Systemstand; jede Karte führt dorthin, wo man etwas tun kann.
- **Konten** als kompakte Liste, „Bearbeiten" klappt Rollen, Passwort, Zugang und Löschen auf.
- **KI** in drei Unterseiten: Modelle & Zugriff, Prompts & Skills, Protokoll. Freigaben und Protokoll in
  Klartext statt Kennungen; der Name des internen Anbieters steht jetzt in dessen Karte.
- **Einstellungen** enthalten die Überwachung von außen und den Export des Firmenwissens; Grenzen tragen Einheiten.
- **Kundenportal** zeigt zuerst, ob die Verbindung steht; die Einrichtung ist in Schritte gegliedert.
- **Lizenz** nennt die geltende Lizenz mit Laufzeit und Bausteinen.
- Datum, Zahlen und Zeitangaben durchgehend deutsch, etwa „vor 48 Minuten" und „79,6 %".

## NETbrain 0.5.7

**Stand:** 2. November 2026

**Status:** Keine Eingriffe nötig. Wer ein mitinstalliertes Kundenportal betreibt, führt einmal
`sudo ./install.sh` aus — danach zieht das Update über **Administration** das Portal mit.

### Anmeldung

- Hinter einem HTTPS-Proxy brach die Weiterleitung nach dem Anmelden ab, wenn ein vorläufiges
  Passwort zu ändern oder die Zwei-Faktor-Anmeldung einzurichten war. Weiterleitungen bleiben
  jetzt auf https.

### Suche und Chat

- Die Suche findet auch gebeugte Wortformen, etwa Mehrzahl und Fälle.
- Seiten, die alle Wörter der Frage enthalten, stehen weiter vorn; Titeltreffer allein zählen weniger.
- „Auto" nimmt Firmenwissen ohne Vorprüfung mit, wenn eine Seite alle Fragewörter enthält —
  die Antwort kommt schneller.

### Große Wissensbestände

- Seiten und Listen werden komprimiert übertragen und laden deutlich schneller.
- Ordner, Tags und „Neu & geändert" blättern seitenweise.

### Für Administratoren

- Das Update über **Administration** aktualisiert ein mitinstalliertes Kundenportal mit.
- Der Lizenzhinweis nennt das Ende des Offline-Betriebs als Datum in Ortszeit.

## NETbrain 0.5.6

**Stand:** 29. Oktober 2026

**Status:** Keine Eingriffe nötig.

### Kundenportal

- Das Portal ist ein Wiki für Kunden: Startseite mit Rubriken, Seitenleiste, „Auf dieser Seite",
  Rückverweise, alle Artikel von A bis Z und eine Suche. Freigegeben wird je Seite mit Rubrik.
- `install.sh --portal` richtet das Portal mit ein, `install.sh portal` rüstet es nach.
- Lizenzen können das Portal befristet freischalten.

### Wissen

- **Nachweise** lassen sich durchsuchen, nach Bereich, Art und fälliger Prüfung filtern und sortieren.
- **Endgültig löschen** entfernt Seite, Vorversionen und Anhang, auf Wunsch auch die Verweise darauf.
- Beim Löschen lassen sich Verweise auf eine andere Seite umbiegen; das Ziel wird per Titel gesucht.
- **Korrekturmeldungen** lassen sich in der Wissensprüfung von der KI einarbeiten.
- Die Suche bevorzugt Seiten, die alle Wörter der Frage enthalten.

### Chat

- Folgefragen in einem Gespräch mit Firmenwissen ziehen wieder Firmenwissen heran.
- Ohne passende Quelle nennt der Chat keine Firmenangaben; Quellenangaben, die zu keiner
  herangezogenen Seite passen, sind unterschlängelt.
- Die Einstellung zum Firmenwissen bleibt im Browser gespeichert.

### Korrekturen

- Löschen scheiterte bei Seiten, auf die andere Seiten verwiesen.
- Word-Dateien brachen mit „kein gültiges JSON" ab, wenn das Modell ungültige Zeichenfolgen schrieb.
- Zeiten in Protokollen erscheinen in Ortszeit statt UTC.
- Vorlagen für die Aufbereitung setzen ihre Überschriften zuverlässig durch.
- Ein Datum ohne Jahr wird nach Kommendem („ab") oder Vergangenem („seit") eingeordnet.
- Große Wissensbestände laden schneller: Die Seitenleiste ist rund halb so groß.
- Auf schmalen Bildschirmen überdeckt das Kontosymbol nicht mehr das Logo.

### Für Administratoren

- „KI-Limit erreicht" nennt die Grenze, die gegriffen hat (gleichzeitig, je Minute, je Tag).
- Das Protokoll unter **KI** zeigt Kontonamen statt Kennungen.

## NETbrain 0.5.5

**Stand:** 26. Oktober 2026

**Status:** Keine Eingriffe nötig.

### KI anpassen

- **Prompt-Zusätze:** Unter **Administration → KI** ergänzen Administratoren die Anweisungen an
  die KI: Hausregeln für die Aufbereitung (Wortwahl, Schreibweisen) und Vorgaben für den Chat.
  Sie ergänzen die eingebauten Regeln und heben keine auf.
- **Skills:** Administratoren legen dort benannte Aufträge an, etwa „Angebot prüfen“ für den
  Chat oder „Protokoll“ für die Aufbereitung. Im Chat stehen sie im Modusmenü, beim Erfassen
  als „Vorlage“.
- **Eigene Vorgaben:** Jeder Nutzer kann im Chat unter **Eigene Vorgaben** einen persönlichen
  Prompt hinterlegen. Er wird verschlüsselt gespeichert und gilt nach den Vorgaben der Firma.

### Wissen

- Beim Löschen einer Seite lassen sich Verweise darauf jetzt samt Linktext entfernen.

### Korrekturen

- Im Chat ist in einem neuen Browser das angezeigte Modell sofort nutzbar. Bisher blieb
  Senden gesperrt, wenn die Modellliste des Anbieters nicht abrufbar war.

## NETbrain 0.5.4

**Stand:** 20. Oktober 2026

**Status:** Keine Eingriffe nötig.

### Korrekturen

- Neue Benutzer mit vorläufigem Passwort kommen in ihr Konto, auch wenn die Zwei-Faktor-Anmeldung
  Pflicht ist. Bisher leitete die Anmeldung zwischen Kontoseite und Einrichtung im Kreis.

### Für Administratoren

- Die Installation läuft auch auf Ubuntu ab 25.10. Bisher brach sie dort zu Beginn mit
  „install: invalid user: '10001'“ ab, und es entstand kein Container.

## NETbrain 0.5.3

**Stand:** 15. Oktober 2026

**Status:** Keine Eingriffe nötig.

### Bilder aus PDFs

Ein PDF mit Text bringt beim Erfassen seine Abbildungen mit, etwa Screenshots aus einer
Anleitung. Sie stehen im Entwurf bei ihrem Abschnitt. Symbole, Linien und Kopfleisten des
Briefpapiers bleiben weg, wiederkehrende Bilder kommen nur einmal. Übernommen werden bis zu
zwölf Abbildungen.

### Eigenes Logo

Unter **Administration → Einstellungen** lässt sich ein eigenes Logo hochladen (PNG oder WebP).
Es erscheint in der Kopfzeile, bei der Anmeldung und bei der Registrierung, darunter steht
„mit NETbrain“.

### KI-Chat

- Findet die Suche im Firmenwissen nichts zur Frage, sagt die KI das zuerst und antwortet dann
  allgemein.
- Die KI antwortet auf Deutsch, außer die Frage ist erkennbar in einer anderen Sprache gestellt.

### Korrekturen

- Beim Aufbereiten bleiben Abbildungen an ihrer Stelle im Text. Bisher landeten sie je nach
  Modell am Ende unter „Nicht eingeordnete Abbildungen“.
- Die Einrichtung stellt ein bildfähiges KI-Modell auch zum Lesen von Bildern und Scans ein.
  Bisher scheiterte „Foto erfassen“ auf neuen Installationen, bis ein Administrator das von Hand
  nachholte. Ohne Bildmodell sagt die Foto-Seite jetzt vorab, was fehlt.

### Für Administratoren

- Bei der Spracheingabe zeigt die KI-Verwaltung, ob ein Modell im Haus bleibt oder in die Cloud
  geht. Mit Modellen auf dem eigenen KI-Server verlässt kein Inhalt das Haus.
- Die Sicherung enthält das eigene Logo. Zum Wiederherstellen eines solchen Bündels gehört
  `--branding <Verzeichnis>` dazu (siehe Doku „Sicherung“).
- `/api/health` prüft zusätzlich, ob das Verzeichnis für das Logo beschreibbar ist.

## NETbrain 0.5.2

**Stand:** 14. Oktober 2026

**Status:** Keine Eingriffe nötig.

### Wissenslandkarte

Die Landkarte zeigt als Netz die Verweise zwischen den Seiten, färbt nach Kategorie und ordnet
sich um die Index-Seite. Jede Wissensseite zeigt ihr Umfeld als kleinen Graphen.

### Korrekturen

- Die Erfassung funktioniert wieder auf Servern, deren Prozessor ältere Befehlssätze meldet
  (etwa manche virtuelle Maschinen). Seit 0.5.0 blieb sie dort hängen. Bilder werden auf solchen
  Servern unverkleinert übernommen.

### Für Administratoren

- Das Protokoll der KI-Verwaltung unterscheidet Zustimmungen zu Firmenwissen an Cloud-Anbieter
  von freigegebenen Gesprächsverläufen.
- Meldet der Server einen Prozessor ohne x86-64-v2 (z. B. CPU-Typ `kvm64`), kann NETbrain Bilder
  nicht verkleinern. Abhilfe in der Virtualisierung: CPU-Typ `x86-64-v2` oder `host`.

## NETbrain 0.5.1

**Stand:** 14. Oktober 2026

**Status:** Keine Eingriffe nötig.

### Schnell erfassen vom Handy

Zwei neue Seiten mit je einem großen Knopf: Foto aufnehmen oder diktieren, dann wie gewohnt
prüfen und einreichen. Auf Android liegen **Foto**, **Diktat** und **Chat** auf dem App-Symbol
(lange drücken) und lassen sich einzeln auf den Startbildschirm ziehen. Auf dem iPhone gehen
sie über das Kurzbefehle-Widget.

### Korrektur

- Die Automatik im Chat entscheidet auch mit Modellen über Azure (etwa bei Requesty) wieder,
  ob Firmenwissen gebraucht wird. In 0.5.0 lehnte der Anbieter die Anfrage ab, und der Chat
  antwortete ohne Firmenwissen.

### Für Administratoren

- Für die Spracheingabe bietet die KI-Verwaltung bei Requesty jetzt **Mistral Voxtral**
  (Verarbeitung in der EU) und die OpenAI-Transkription an, auch wenn Requesty sie nicht in seiner
  Modellliste nennt.

## NETbrain 0.5.0

**Stand:** 14. Oktober 2026

**Status:** Keine Eingriffe nötig. Jedes Konto bestätigt einmal den Nutzungshinweis.

### Websuche im Chat

Neue Installationen bringen eine eigene Websuche mit. Sie funktioniert mit jedem KI-Anbieter;
die Antwort nennt ihre Webquellen mit Link. Abschalten lässt sie sich in der KI-Verwaltung.

### Word-Dateien übernehmen

Eine .docx-Datei in der Erfassung wird zu einer Wissensseite, samt ihrer Bilder.

### Firmenwissen mit Cloud-Anbietern

Hat ein Administrator Firmenwissen für Cloud-Anbieter freigegeben, nutzt die Automatik im
Chat es jetzt auch ohne internes Modell. Bevor zum ersten Mal Firmenwissen an einen
Cloud-Anbieter geht, fragt der Chat einmal nach deiner Zustimmung.

### Weitere Änderungen

- „Was ist neu" zeigt diese Hinweise und öffnet sich nach einem Update einmal von selbst.
- Alpha- und Nutzungshinweis stehen auf einer Seite und brauchen einen Klick.
- Erfassung, Editor und private Erfassung fragen nach einer Beschreibung für jedes Bild.
- Schrift eine Stufe größer, Knöpfe und Eingabefelder einheitlich hoch.
- Ein gescheiterter Einwurf behält die gewählte Datei.
- Aufbereiten und Einarbeiten ergänzen bei einem Datum ohne Jahr das richtige Jahr.
- Vor und nach hervorgehobenen Wörtern fehlen keine Leerzeichen mehr.
- Die Landkarte färbt das Etikett der ausgewählten Seite in der Farbe ihrer Gruppe.

### Für Administratoren

- Die Modellwahl in der KI-Verwaltung geht der Umgebung vor. Die Verwaltung meldet
  Aufgabenmodelle, die gegen die Freigabe für Firmenwissen verstoßen.
- Die Websuche kommt bei Neuinstallationen über `install.sh`. Bestehende Installationen
  rüsten sie mit `sudo ./install.sh websuche` nach.
- Zustimmungen zu Firmenwissen an Cloud-Anbieter stehen im Protokoll der KI-Verwaltung.
- Der Installer bezieht das Image bei der Erstinstallation nur noch einmal.

## NETbrain 0.4.17

**Stand:** 12. Oktober 2026

**Status:** Keine Eingriffe nötig.

### Wissen erfassen

Links das Textfeld, rechts die Ablage für Link und Datei (ziehen, klicken oder einfügen).
Titel und Aufbereitung stehen im Aufklapper. Ein Text, der nur aus einem Link besteht, wird
als Quelle übernommen.

### Diagramme

- Mermaid-Blöcke erscheinen auf Wissensseiten und in der Vorschau als Diagramme.
- Die Aufbereitung übernimmt mitgegebene Mermaid-Diagramme unverändert und zeichnet in Text
  beschriebene Abläufe selbst als Diagramm.

### Weitere Änderungen

- Eigener KI-Zugang im Chat: Scheitert der Abruf der Modellliste, nennt NETbrain den Grund;
  der Modellname lässt sich von Hand eintragen.
- Anmeldung, Bereichsumschaltung und Wissensseiten passen auf das Handy; lange Wörter in
  Überschriften brechen um.
- Eine Testlizenz gilt 30 statt sieben Tage.

## NETbrain 0.4.16

**Stand:** 6. Oktober 2026

**Status:** Keine Eingriffe nötig.

### KI-Zugang prüfen

Scheitert die Prüfung eines KI-Anbieters, nennt NETbrain jetzt die Ursache: keine Antwort
(meist eine Firewall), Name nicht auflösbar, Verbindung abgewiesen, ungültiges Zertifikat
oder abgelehnter API-Schlüssel.

### Installation und Updates

Installer und Update-Prüfung hinterlassen keine leeren Docker-Volumes mehr. Ältere Reste
entfernt `docker volume prune` (löscht nur namenlose Volumes, die kein Container nutzt).

## NETbrain 0.4.15

**Stand:** 6. Oktober 2026

**Status:** Keine Eingriffe nötig.

### Installation

- `install.sh` prüft nach dem Start, ob der Container nach außen kommt. Ist
  `/etc/resolv.conf` leer, obwohl systemd-resolved läuft, verlinkt es die Datei auf
  `stub-resolv.conf` (die alte bleibt als Sicherung liegen) und startet Docker neu. In
  allen anderen Fällen erscheint eine Warnung mit den Punkten, die zu prüfen sind.
- `install.sh token` meldet nach abgeschlossener Einrichtung „bereits eingerichtet" statt
  eines alten Tokens.

### Einrichtungsassistent

- Scheitert die Prüfung des KI-Zugangs, erscheint wieder das Formular mit der Fehlermeldung.
- Nach dem Probelauf der Sicherung führt „Weiter" zum nächsten Schritt.
- Der Hinweis zur Alpha-Version zeigt keinen hellen Rahmen mehr.

## NETbrain 0.4.14

**Stand:** 1. Oktober 2026

**Status:** Keine Eingriffe nötig.

### Betriebszustand in der Administration

Unter **Verwaltung → Übersicht** stehen jetzt Speicherplatz, Sicherung, Lizenz und
Kundenportal mit Ampel und Klartext — dieselben Prüfungen wie unter `/api/monitor/`.
Den Token für die Überwachung von außen erzeugt NETbrain dort per Knopf; die Compose-Datei
muss dafür niemand mehr anfassen. Fehlt das Sicherungsverzeichnis noch, misst die
Speicherprüfung den Datenträger, auf dem es entsteht.

## NETbrain 0.4.13

**Stand:** 1. Oktober 2026

**Status:** Keine Eingriffe nötig. Für die neue Überwachung `NETBRAIN_MONITOR_TOKEN` setzen.

### Überwachung für Uptime Kuma und Co.

Vier neue Endpunkte, je 200 oder 503, nur mit Token (`NETBRAIN_MONITOR_TOKEN`, als
`Authorization: Bearer …`):

- `/api/monitor/speicher` — Belegung von Daten- und Sicherungsablage in Prozent; 503 über 90 %
  (`NETBRAIN_MONITOR_SPEICHER_PROZENT`).
- `/api/monitor/sicherung` — letzter Lauf gescheitert oder älter als 26 Stunden.
- `/api/monitor/lizenz` — weniger als 14 Tage Restlaufzeit, gesperrt oder seit 48 Stunden
  nicht vom Lizenzdienst bestätigt.
- `/api/monitor/portal` — Abgleich mit dem Kundenportal gescheitert oder älter als 30 Minuten.

Ohne Token gibt es die Endpunkte nicht. Anleitung:
https://getnetbrain.netfactory.de/doku/ueberwachung.html

## NETbrain 0.4.12

**Stand:** 1. Oktober 2026

**Status:** Für Kubernetes und App-Plattformen wichtig: Probes auf `/api/live` und `/api/ready` umstellen. Docker-Installationen: keine Eingriffe nötig.

### Eigene Endpunkte für Container-Probes

- **`/api/live`** (Liveness) antwortet, solange der Prozess lebt.
- **`/api/ready`** (Readiness) prüft Ablage und Migration.

Beide antworten unabhängig vom Host-Header, von Einrichtung und Lizenz. Bisher diente
`/api/health` als Probe; es meldet 503, solange die Lizenz fehlt. Auf Kubernetes führte das
zu einer Neustart-Schleife, und eine Installation ohne Lizenz erreichte ihre eigene
Lizenzseite nicht. `/api/health` bleibt unverändert und dient der Überwachung. Auch die
Healthprobe eines Reverse-Proxys gehört auf `/api/ready`.

## NETbrain 0.4.11

**Stand:** 1. Oktober 2026

**Status:** Keine Eingriffe nötig. Für das neue Erscheinungsbild auch den Portal-Container auf 0.4.11 bringen.

### Kundenportal im eigenen Erscheinungsbild

Unter **Verwaltung → Kundenportal → Erscheinungsbild**: Name in der Kopfzeile, Einleitung,
eigenes Logo (PNG, JPEG, WebP bis 512 KB), Akzentfarbe, helles oder dunkles Design sowie
Verweise auf Impressum, Datenschutzerklärung und eine Kontaktadresse in der Fußzeile. Zu
schwach kontrastierende Akzentfarben gleicht das Portal für Links lesbar ab. Logo und
Einstellungen gehen mit in die Sicherung.

## NETbrain 0.4.10

**Stand:** 1. Oktober 2026

**Status:** Keine Eingriffe nötig; Daten und Lizenzen bleiben unverändert.

### Kundenportal: Schlüssel eintragen

Der Kopplungsschlüssel lässt sich jetzt auch eintragen statt erzeugen — unter
**Verwaltung → Kundenportal → Schlüssel eintragen** und im Einrichtungsassistenten. So kann
eine App-Plattform den Schlüssel vorgeben (`PORTAL_SYNC_KEY`) und mit der Portal-Adresse
anzeigen; am Portal selbst ist nichts einzurichten. NETbrain gleicht nach dem Eintragen sofort ab.

### Weitere Änderungen

- Nach dem Aktivieren einer Lizenz bestätigt die Lizenzseite und leitet zur Anwendung weiter.
- Wissensseiten: Aktionen stehen neben dem Titel, der Portal-Status als Zeile darunter.
- Kundenportal: Das Logo erscheint im richtigen Seitenverhältnis.

## NETbrain 0.4.9

**Stand:** 1. Oktober 2026

**Status:** Keine Eingriffe nötig; Daten und Lizenzen bleiben unverändert.

### Kundenportal im Backup

Die Sicherung enthält jetzt auch die Freigaben für das Kundenportal (`/data/portal.json`).
Beim Wiederherstellen kommt dafür `--portal <Zielpfad>` hinzu; ältere Sicherungen bleiben
lesbar.

## NETbrain 0.4.8

**Stand:** 30. September 2026

**Status:** Korrekturfassung zu 0.4.7. Keine Eingriffe nötig; Daten und Lizenzen bleiben unverändert.

### Anmeldung nach der Einrichtung repariert

Mit 0.4.7 konnte sich der erste Administrator nach der Einrichtung nicht anmelden: Die
Pflicht zur Zwei-Faktor-Anmeldung und die Lizenzprüfung leiteten sich gegenseitig weiter, der
Browser zeigte eine leere Seite. Behoben:

- Die Einrichtung richtet die Zwei-Faktor-Anmeldung des ersten Administrators gleich mit ein
  (QR-Code scannen, Code eingeben). Die Wiederherstellungscodes zeigt die Anmeldeseite danach
  einmal an — bitte notieren.
- Die Einrichtung der Zwei-Faktor-Anmeldung ist immer erreichbar, auch ohne gültige Lizenz.

Eine bereits eingerichtete 0.4.7-Installation muss nicht neu aufgesetzt werden: Nach dem
Update öffnet die Anmeldung die Einrichtung der Zwei-Faktor-Anmeldung.

### Gestaltete Fehlerseiten

Fehler (etwa „Seite nicht gefunden") erscheinen im NETbrain-Design statt als leere Textseite.

### Neu: Kundenportal (eigene Lizenz)

Kuratoren können einzelne Wissensseiten für ein öffentliches Kundenportal freigeben — mit
Bestätigung, jederzeit widerrufbar. Das Portal läuft als eigener Container
(`ghcr.io/netfactory-gmbh/netbrain-portal`) unter eigener Adresse und zeigt die Seiten ohne
Anmeldung, mit Suche. Einrichtung im Assistenten (überspringbar) oder unter
**Verwaltung → Kundenportal**. Das Portal ist nur mit einer Lizenz verfügbar, die es enthält;
die Testlizenz enthält es. Fragen zur Lizenz: info@netfactory.de

## NETbrain 0.4.7

**Stand:** 30. September 2026

**Status:** Bitte vorab ankündigen: Jedes Konto richtet beim nächsten Anmelden die
Zwei-Faktor-Anmeldung ein. Daten und Lizenzen bleiben unverändert.

### Zwei-Faktor-Anmeldung ist Pflicht

Nach dem Passwort fragt NETbrain einen sechsstelligen Code aus einer Authenticator-App ab
(z. B. Microsoft Authenticator, Google Authenticator, 1Password). Beim ersten Anmelden nach dem
Update richtet jedes Konto sie ein: QR-Code scannen, Code eingeben, zehn
Wiederherstellungscodes notieren. Bis dahin sind die übrigen Seiten gesperrt.

- Unter **Mein Konto → Zwei-Faktor-Anmeldung**: neues Gerät einrichten, neue
  Wiederherstellungscodes erzeugen.
- Administratoren setzen die Zwei-Faktor-Anmeldung eines Kontos in der Benutzerverwaltung
  zurück, etwa bei verlorenem Handy.
- Hat sich der letzte Administrator ausgesperrt, hilft auf dem Server:
  `docker compose exec netbrain node scripts/user.mjs --2fa-reset <benutzername>`
- Wer sie freiwillig machen will: `NETBRAIN_2FA_OPTIONAL: "true"` in der Compose-Datei.

### NETbrain als App

NETbrain lässt sich im Browser als App installieren (Chrome, Edge, Android, iOS über „Zum
Home-Bildschirm"). Gespeichert werden dabei nur Programmdateien, kein Wissen und keine Inhalte.

## NETbrain 0.4.6

**Stand:** 30. September 2026

**Status:** Keine Eingriffe nötig; bestehende Installationen und Lizenzen laufen unverändert weiter.

### Einrichtung hinter einem HTTPS-Proxy

Hinter einem Reverse-Proxy oder Ingress, der TLS beendet, brach jedes Formular — zuerst die
Eingabe des Einrichtungs-Tokens — mit „Cross-site POST form submissions are forbidden" ab.
Behoben: NETbrain erkennt die HTTPS-Adresse des eigenen Hostnamens jetzt auch dann als eigene
Herkunft, wenn der Proxy per HTTP weiterreicht. Voraussetzung: Der Proxy lässt den
`Host`-Header unverändert. `NETBRAIN_ALLOWED_HOSTS` ist dafür nicht nötig.

### Weitere Änderungen

- Firmenwissen aus dem Gesprächsverlauf geht nur mit Zustimmung an einen Cloud-Anbieter.
- Große Wissensbestände werden langsamer statt unbenutzbar.
- Testlizenz mit dynamischem Ablaufdatum; neue Favicons und Logo.

## NETbrain 0.4.5

**Stand:** 21. September 2026

**Status:** Korrekturfassung zur Testlizenz. Bestehende Installationen und Lizenzen laufen
unverändert weiter; eine bereits eingespielte Testlizenz bleibt gültig.

### Die Testlizenz kommt jetzt wirklich an

In 0.4.4 trug die Mail mit der Testlizenz zwar die richtige Empfängeradresse im Kopf,
zugestellt wurde sie aber an das Postfach des Herausgebers. Wer eine Testlizenz angefordert
hat, bekam nichts. Das ist behoben — die Mail geht an die Adresse aus dem Antrag.

Wer in den letzten Tagen vergeblich gewartet hat: Eine zweite Anfrage mit derselben Adresse
wird abgewiesen, weil je Adresse eine Testlizenz vorgesehen ist. Melden Sie sich in dem Fall
bei uns, wir stellen sie von Hand aus.

### Lizenz als Dateianhang

Die Lizenz hängt der Mail jetzt als `license.json` an, statt als Textblock zum Markieren im
Nachrichtentext zu stehen. Damit fällt das Kopieren weg: Datei herunterladen, unter
**Lizenz & Aktivierung** hochladen, fertig. Ein abgeschnittener oder umgebrochener Textblock
kann so nicht mehr passieren.

### Für Administratoren: Einrichtungs-Token vorgeben

Wird NETbrain aus einer Anwendungsplattform heraus gestartet, kann die Plattform das
Einmal-Token für die Ersteinrichtung jetzt selbst setzen, statt es aus dem Containerprotokoll
zu fischen:

    NETBRAIN_SETUP_TOKEN=<mindestens 24 Zeichen>

Damit lässt sich der Einrichtungslink fertig aufgebaut an den Kunden ausgeben. Ohne die
Variable verhält sich NETbrain wie bisher und würfelt das Token beim Start selbst aus. Ein
zu kurzer Wert wird verworfen — mit einem Hinweis im Protokoll — und durch ein gewürfeltes
ersetzt. Einzelheiten stehen in `plattform-bereitstellung.md`.

## NETbrain 0.4.4

**Stand:** 18. September 2026

**Status:** Keine Eingriffe nötig; bestehende Installationen und Lizenzen laufen unverändert weiter.

### Testlizenz direkt aus NETbrain anfordern

Wer noch keine Lizenzdatei hat, fordert sie jetzt in der Anwendung an: unter **Lizenz &
Aktivierung** und im Einrichtungsassistenten steht „Testlizenz anfordern" — Firma, Name,
Mailadresse, fertig. Die Lizenz kommt per Mail und wird wie jede andere eingefügt.

Sie läuft **sieben Tage** und danach ohne Übergangsfrist aus; eine reguläre Lizenz hat die
sieben Tage Nachlauf weiterhin. Je Mailadresse gibt es eine Testlizenz. An Ihrem Bestand
ändert das nichts: Läuft die Testphase ab, bleiben Lizenzseite, Export und der private
Vault erreichbar, und mit der eingespielten Lizenz steht sofort wieder alles offen.

Übertragen werden nur Firma, Name und Mailadresse. Inhalte aus Ihrer Installation gehen
dabei nicht hinaus.

## NETbrain 0.4.3

**Stand:** 18. September 2026

**Status:** Sicherheitsaktualisierung. Keine Eingriffe nötig, keine sichtbaren Änderungen.

Diese Fassung hebt vier Fremdbibliotheken auf ihre fehlerbereinigten Stände. Zwei davon
betreffen die Verarbeitung hochgeladener Dateien und sind der Grund, warum die
Aktualisierung nicht bis zur nächsten Funktionsfassung warten sollte:

- **Bildoptimierung** (`astro`, `sharp`): Präparierte Bilddateien konnten die
  Dekodierbibliothek zum Absturz oder Schlimmerem bringen. NETbrain verarbeitet jedes
  hochgeladene Bild — damit war der Weg über ein angemeldetes Konto offen.
- **Frontmatter** (`js-yaml`): Eine besonders verschachtelte Notiz konnte den Server
  rechnen lassen, bis er nicht mehr antwortete.
- **SVG-Bereinigung** (`svgo`): Die Entfernung ausführbarer Anteile aus SVG-Dateien war
  unvollständig.

Alle vier setzen ein Konto auf Ihrer Installation voraus; von außen war nichts davon
erreichbar. An der Bedienung ändert sich nichts.

## NETbrain 0.4.2

**Stand:** 18. September 2026

**Status:** Keine Eingriffe nötig; bestehende Installationen und Lizenzen laufen unverändert weiter.

An der Anwendung ändert sich in dieser Fassung nichts: Ihr Wissensbestand, die Suche, der
private Vault und der KI-Chat verhalten sich wie bisher. Geändert hat sich, wie eine neue
Installation zu ihrer Lizenz kommt.

### Sieben Tage ohne Lizenz

Eine frisch aufgesetzte Installation ist ab dem ersten Start **sieben Tage vollständig
nutzbar**. Ein Hinweisband am oberen Rand nennt die verbleibende Zeit. Die Lizenzdatei
lässt sich jederzeit unter `/lizenz` nachtragen.

Läuft die Testphase ab, ohne dass eine Lizenz hinterlegt wurde, bleiben die Lizenzseite,
der Export des Firmenwissens und Ihr lokaler privater Vault erreichbar. **Es geht nichts
verloren** — mit der eingespielten Lizenz steht sofort wieder alles offen.

### Für Administratoren

- **Einrichtung:** Schritt 6 des Assistenten lässt sich mit „Ohne Lizenz weitermachen"
  überspringen, solange die Testphase läuft.
- **Installation und Updates brauchen keine Anmeldung mehr** an der Registry. Ein
  vorhandenes Zugangstoken stört nicht, wird aber nicht mehr benötigt — und kann eine
  Installation dadurch auch nicht mehr von Sicherheitsupdates abschneiden.
- **`install.sh` meldet Zustände jetzt im Klartext.** Eine laufende Schemamigration und
  eine fehlende Lizenzdatei liefen bisher stillschweigend in ein Zeitlimit von drei
  Minuten, obwohl der Server längst antwortete.
- Am Lizenzmodell selbst ändert sich nichts: eine Lizenz je Installation, beim Einspielen
  an sie gebunden, nach dem Ablauftag sieben Tage Übergangsfrist.
- Die Anleitungen `LIESMICH.md` und `BETRIEB.md` sind nachgezogen.

## NETbrain 0.4.0

**Stand:** 9. September 2026

**Status:** Enthält auch die nie veröffentlichte 0.3.0 — bricht den Installationsweg `--tls`

Der Schwerpunkt liegt auf der Wissenssuche, der Verwaltung der KI-Zugänge und darauf,
dass die Oberfläche auf großen Bildschirmen wieder angemessen wirkt. Bestehende Daten
und Konten bleiben beim Update erhalten; einzurichten ist nichts — außer bei einer
Installation, die mit `--tls` aufgesetzt wurde.

**Wer von 0.2.1 kommt, erhält zugleich die Änderungen der 0.3.0.** Diese Fassung wurde nie
veröffentlicht; ihre Notizen stehen unten und gelten unverändert. Der Punkt daraus, der
Arbeit macht: NETbrain bringt keinen Reverse-Proxy mehr mit — TLS, Zertifikat und
Erneuerung liegen beim Betreiber.

### Die Suche findet Wortvarianten und benannte Dinge

- **Andere Worte, dieselbe Sache.** Wer nach „Urlaub" fragt, findet auch Seiten, die von
  „Erholungsurlaub" sprechen — ebenso bei Passwort/Kennwort, Datensicherung/Backup/
  Sicherungskopie, Laptop/Notebook und Fernzugang/Remotezugang. Enge Begriffe bleiben
  eng: „Sonderurlaub" gilt weiterhin nicht als gewöhnlicher Urlaub.
- **Namen von Kunden, Projekten, Systemen und Produkten** werden als eigener
  Suchgegenstand behandelt. Eine Frage nach zwei Kunden verlangt einen Nachweis für
  jeden — statt einer Antwort, die nur einen von beiden belegt.
- **Lieber eine Wissenslücke als eine Ersatzseite.** Ist der gefragte Name im
  freigegebenen Bestand nicht belegt, sagt NETbrain das, anstatt thematisch verwandte
  Seiten anzubieten, die die Frage nicht beantworten.

Gemessen an einem Katalog aus 33 Fragen mit hinterlegten Belegstellen: alle 33
bestanden, jede erwartete Quelle gefunden und jeder Beleg im an die KI übergebenen
Ausschnitt enthalten. Der Prüfbestand liegt beim Hersteller und enthält keine
Kundendaten.

### Wissenslandkarte: „Ohne Tag" heißt jetzt wirklich „ohne Tag"

Die Karte hatte eine Sammelgruppe für zwei verschiedene Fälle — Seiten ohne jeden Tag
und Seiten, deren Tags zu selten für einen Platz in der Legende sind. Eine Seite mit
Tags konnte deshalb unter der Aufschrift „Weitere / ohne Tag" landen. Es sind nun zwei
getrennte Gruppen, **„Ohne Tag"** und **„Weitere Tags"**. Damit ist „Ohne Tag" eine
brauchbare Arbeitsliste für die Wissenspflege.

### Interne KI vollständig über die Oberfläche einrichtbar

- **Adresse und Schlüssel des internen KI-Servers** werden in *Administration →
  KI-Zugänge* gepflegt. Bisher musste die Adresse in der Umgebung des Containers
  stehen. Ist sie dort gesetzt, bleibt sie es und das Feld zeigt sie als extern
  vorgegeben an.
- **Ohne eingerichtete interne KI gibt es sie auch nicht zur Auswahl.** Der Schalter
  *Intern / Cloud* in den Erfassungsformularen und der interne Anbieter im Chat
  erscheinen nur, wenn Adresse und Modell tatsächlich hinterlegt sind. Vorher stand die
  Auswahl auch bei einer reinen Cloud-Installation da und führte in eine Fehlermeldung.
- **Ein neu eingetragenes internes Modell wirkt überall.** Es steht danach nicht nur im
  KI-Chat, sondern auch beim Einreichen von Firmenwissen und in der privaten Erfassung
  zur Verfügung.
- **Die Auftragsmodelle** (Schnell erfassen, Einarbeiten, Rückfragen, Bilder lesen)
  lassen sich je Anbieter getrennt einstellen; die Ansicht bleibt nach dem Speichern
  beim gewählten Anbieter.

### Nur Modelle, die die Datenschutzvorgaben erfüllen

Für Cloud-Anbieter, die es angeben, prüft NETbrain je Modell vier Punkte: keine
Speicherung der Eingaben, keine Verwendung zum Training, Hosting in der EU und ein
nicht überschrittenes Enddatum. Wer eine dieser Angaben nicht macht, wird nicht
angeboten — eine fehlende Angabe gilt als Nein, nicht als Ja. Aus dem Katalog des
Anbieters Requesty bleiben damit 167 von rund 700 Modellen; fünf abgelaufene Modelle
waren zuvor weiterhin auswählbar.

Anbieter, deren Katalog diese Felder überhaupt nicht führt — der interne Server,
Anthropic, eigene Endpunkte — werden davon nicht gefiltert. Bei einem Server im eigenen
Haus entscheidet ohnehin nicht ein Feld in einer Schnittstelle, sondern der Standort.

### Rückmeldungen gehen an den Hersteller

„Feedback geben" schickt Fehlerberichte und Ideen nun direkt an den Hersteller, statt
sie nur in der eigenen Installation abzulegen. **Ohne Mandantenbezug:** Übertragen
werden Art, Betreff und Text, nicht Ihr Name, nicht Ihre Kontokennung und nicht der
Name Ihrer Installation. Wer eine Antwort möchte, kann freiwillig eine Kontaktangabe
ins Formular schreiben — sie ist das einzige personenbezogene Feld und bleibt leer,
wenn Sie es so wollen.

### Hinweis zur Alpha-Version

Der Schriftzug „Alpha-Version" oben links öffnet jetzt einen ausführlichen Hinweis
darüber, was diese Fassung leisten soll, was sie nicht ist und wie es um Gewährleistung
und Haftung steht — statt wie vorher das Feedback-Formular. Der Hinweis zeigt sich
**einmal je Konto** beim ersten Arbeiten von selbst und ist danach jederzeit über
denselben Schriftzug erreichbar. Die Bestätigung hängt am Konto, nicht am Browser: Ein
Gerätewechsel oder gelöschte Browserdaten holen den Hinweis nicht zurück.

### Oberfläche und Bedienung

- **Auf großen Bildschirmen wächst die Schrift mit.** Ab 1600 px und noch einmal ab
  2200 px Fensterbreite rückt die gesamte Schriftskala eine Stufe hoch. Auf kleineren
  Bildschirmen ändert sich nichts.
- **Die Seite läuft nicht mehr über.** Kopfzeile und Hinweisstreifen wurden vom
  Arbeitsbereich mit einer festen Zahl verrechnet; jeder zusätzliche Streifen und ein
  langer Seitenbaum in der Spalte machten die Startseite dadurch höher als das Fenster.
  Die Höhen werden nun gemessen statt angenommen.
- **Eindeutige Symbole:** KI-Aktionen tragen durchgehend das Hirn-Symbol, die Suche eine
  Lupe.

### Fehlerbehebungen

- **„Einarbeiten lassen" funktionierte nie.** Der Knopf in der Inbox führte auf eine
  Seite „nicht gefunden". Behoben; die Funktion samt Fortschrittsanzeige und Abbruch ist
  damit erstmals benutzbar.
- **Ein Verbindungsfehler nennt seinen Grund und den Hostnamen.** „Der KI-Dienst ist
  nicht erreichbar" unterschied nicht zwischen einem abgeschalteten Anbieter, einem
  falschen Zertifikat und einem Namen, der sich nicht auflösen lässt. Die vier Fälle
  werden jetzt getrennt benannt — samt Hinweis, wo *nicht* zu suchen ist.
- **Eine laufende Chat-Antwort belegt ihren Platz im Kontingent bis zum Ende.** Zuvor
  wurde er freigegeben, sobald die Antwort zu strömen begann; mehrere gleichzeitige
  Antworten konnten die Grenze dadurch überschreiten.
- **Ein Scan ohne lesbaren Text** führt zu einer Rückfrage statt zu einem Abbruch: Der
  Einwurf bittet um eine kurze Beschreibung, und das Original bleibt als Nachweis
  erhalten.
- **Der interne KI-Anbieter durfte fehlen** — eine reine Cloud-Installation meldete sich
  an mehreren Stellen als nicht bereit, obwohl nichts fehlte.

### Für Administratoren

- **Lizenzen werden beim Hersteller aktiviert.** Eine Installation bindet ihre Lizenz an
  sich selbst und erneuert sie regelmäßig; fällt der Lizenzdienst aus, läuft der Betrieb
  eine Woche unverändert weiter, bevor überhaupt ein Hinweis erscheint.
- **Nach einem Deployment wird geprüft, ob die Modelle antworten.** Die Modellliste eines
  Anbieters beweist nichts; nur ein Aufruf tut das. Von Hand geht dasselbe über „Modelle
  jetzt prüfen" in *Administration → KI-Zugänge*.
- **Der Nameserver des Containers steht fest in der Compose-Datei.** Startete der Server
  neu, bevor das Netz stand, hatte der Container keinen Nameserver und erreichte keinen
  einzigen KI-Anbieter mehr — an einem realen Fall zwei Tage lang.

### Bekannte Einschränkung

Ein **eigener KI-Zugang** unter einer Adresse, die keine Modellliste (`/v1/models`)
anbietet, bleibt unbenutzbar: Die Auswahl bleibt leer und der Sendeknopf inaktiv. Ein
Modellname lässt sich dort noch nicht von Hand eintragen.

---

## NETbrain 0.3.0

**Stand:** 2. September 2026

**Status:** Bricht den Installationsweg `--tls`

### NETbrain bringt keinen Reverse-Proxy mehr mit

Bisher konnte `install.sh --tls <hostname>` einen Caddy davorstellen, der sich sein
Zertifikat selbst holte. Dieser Weg ist entfallen. NETbrain spricht im Container HTTP;
HTTPS, Zertifikat und deren Erneuerung liegen beim Betreiber.

**Was Sie einrichten müssen**, steht vollständig in `BETRIEB.md`, Abschnitt „Anforderungen
an Ihren Reverse-Proxy" — mit einem kopierfertigen nginx-Beispiel. Die Kurzfassung: TLS
beenden, Port 80 auf 443 weiterleiten, mindestens 12 MB Request-Body durchlassen,
`X-Forwarded-For` setzen, Port 4321 per Firewall auf die Adresse Ihres Proxys beschränken
und Ihren DNS-Namen in `NETBRAIN_ALLOWED_HOSTS` eintragen.

### Wenn Sie bisher mit `--tls` installiert haben

Ihre Installation läuft weiter — `install.sh` hat Ihre `netbrain-compose.yml` nie
überschrieben, und der Caddy-Container darin bleibt unangetastet. Zwei Dinge ändern sich
trotzdem:

- **Ihr Update-Befehl funktioniert nicht mehr.** `install.sh --tls <hostname>` bricht jetzt
  mit `Unbekannte Option »--tls«` ab. Aktualisieren Sie stattdessen ohne die Option; Ihre
  Compose-Datei mit dem Proxy-Dienst bleibt dabei erhalten.
- **Löschen Sie Ihre `netbrain-compose.yml` nicht**, um die Vorgabe zurückzubekommen. Die
  neu erzeugte Datei enthält keinen Proxy. Ihr Caddy-Container liefe dann als Waise weiter,
  hielte die Ports 80 und 443 besetzt, und Ihre Installation wäre nicht mehr erreichbar,
  ohne dass etwas defekt aussieht.

### NETbrain kann HSTS jetzt selbst

`Strict-Transport-Security` kam vorher aus dem mitgelieferten Caddy. Setzt Ihr Proxy den
Header nicht, können Sie ihn in NETbrain einschalten: `NETBRAIN_HSTS=true` in der `.env`
neben den Compose-Dateien, dann Container neu starten.

**Voreinstellung ist aus, und das mit Absicht.** Ein HSTS-Header auf einem falschen Namen
oder hinter einem Proxy, der nur HTTP spricht, sperrt die Domain für ein Jahr aus, und keine
Konfigurationsänderung holt das zurück. Schalten Sie ihn erst ein, wenn HTTPS unter dem
endgültigen Namen steht und funktioniert.

---

## NETbrain 0.2.1

**Stand:** 31. August 2026

**Status:** Korrekturrelease zu 0.2.0

Zwei Korrekturen am Installationsweg. An der Anwendung selbst ändert sich
nichts; wer 0.2.0 bereits im Browser benutzt, merkt keinen Unterschied.

### Korrekturen

- **`install.sh` bezog das Image aus der falschen Registry.** Voreingestellt
  war eine private Ablage aus der Entwicklungszeit, die einem Kunden nicht
  zugänglich ist — die Installation brach beim Herunterladen ab. Sie zeigt nun
  auf `ghcr.io/netfactory-gmbh/netbrain`.

- **Die Einrichtungsmeldung nannte eine Adresse, unter der nichts antwortet.**
  Eine Installation ohne `--tls` ist ausschließlich lokal erreichbar; das
  Protokoll nannte trotzdem den Rechnernamen des Servers („Erreichbar unter:
  https://<rechnername>"). Wer dieser Angabe folgte, landete im Nichts und
  musste annehmen, die Installation sei fehlerhaft. Eingetragen werden jetzt
  nur Namen, unter denen die Installation tatsächlich antwortet: bei `--tls`
  der angegebene Hostname, bei einer Veröffentlichung auf allen Netzwerkkarten
  der Rechnername, sonst nur `localhost`. Zusätzliche Namen — etwa der eines
  vorhandenen Reverse-Proxys — werden wie bisher im Einrichtungsassistenten in
  Schritt 3 nachgetragen.

### Hinweis für eine bereits vorhandene Installation

`install.sh aktualisieren` lässt eine vorhandene `netbrain-compose.yml`
unangetastet — sie gehört dem Betreiber, samt seiner Eintragungen. Die zweite
Korrektur greift deshalb nur bei einer Neuinstallation. Wer 0.2.0 schon per
`install.sh` aufgesetzt hat und die falsche Adresse im Protokoll sieht,
entfernt den Rechnernamen in der Zeile `NETBRAIN_ALLOWED_HOSTS` seiner
`netbrain-compose.yml` von Hand und startet neu. Alternativ die Datei löschen
und `install.sh installieren` erneut aufrufen; die Daten bleiben dabei
erhalten.

---

## NETbrain 0.2.0

**Geplanter Stand:** 28. August 2026  

**Status:** Release Candidate

NETbrain 0.2.0 macht aus der bisherigen Pilotinstallation eine deutlich besser
bedienbare und betreibbare Wissensplattform. Im Mittelpunkt stehen die
KI-Verwaltung, Spracheingabe sowie ein verlässlicherer Arbeitsfluss im Chat und
in der Kuratur.

### Neue Funktionen

### Einfacher installieren und betreiben

- Die Erstinstallation führt nun durch die grundlegende Einrichtung, ohne dass
  dafür ein Benutzer auf der Kommandozeile angelegt werden muss.
- Installation, Lizenz, Einrichtungstoken und Betriebsdaten sind für den
  Betrieb im Container vorbereitet.
- Datenmigrationen laufen beim Start automatisch. Tägliche Sicherungen und eine
  Auslieferungsprüfung reduzieren den manuellen Betriebsaufwand.
- Jeder KI-Aufruf schreibt eine Protokollzeile mit Zweck, Anbieter, Modell,
  Dauer und Ausgang – auch dann, wenn er fehlschlägt. Inhalte, Eingaben und
  Schlüssel stehen nicht darin. Damit sind langsame Modelle und abgebrochene
  Aufträge im Betrieb nachvollziehbar.
- Die Websuche kann über einen eigenen SearXNG-Dienst betrieben werden;
  Einstellungen aus Compose-Overlays bleiben beim Deployment erhalten.
- Administratoren werden dezent über neue NETbrain-Versionen informiert und
  können sie im Browser installieren. Vorher läuft automatisch eine
  verschlüsselte Sicherung; Gesundheitsprüfung und Rückkehr zum bisherigen
  Image sind Teil desselben Ablaufs.

### Zentrale KI-Verwaltung

- Die Seite **Administration → KI-Zugänge** bündelt KI-Aufträge, Anbieter,
  Modelle, Rollenfreigaben, Kontoausnahmen, Wissensregeln und den
  Änderungsverlauf an einem Ort.
- Für die Aufgaben *Schnell erfassen*, *Einarbeiten*, *Rückfragen zum
  Firmenwissen* und *Bilder lesen* lassen sich eigene Modelle festlegen.
- Eingestellte Auftragsmodelle können direkt in der Administration geprüft
  werden. Das erleichtert die Diagnose nach Modell- oder Anbieterwechseln.
- Große Modelllisten sind nach Anbieter gruppiert, einklappbar und durchsuchbar;
  bereits gesetzte Freigaben bleiben beim Filtern erhalten.
- **Mistral** ist als weiterer Cloud-Anbieter angebunden. Der Schlüssel wird wie
  bei den übrigen Anbietern im Einrichtungsassistenten oder verschlüsselt in der
  Administration hinterlegt; ohne gesetzte Häkchen ist kein Modell freigegeben.
- Die Freigabeliste zeigt den vollständigen Modellkatalog des Anbieters. Auch
  bei Anbietern mit sehr vielen Modellen lässt sich jedes davon freigeben.
- Für interne, denkende Modelle kann der Gedankengang bei strukturierten
  Aufgaben abgeschaltet werden. Aufbereitung und Bildanalyse werden dadurch
  schneller und laufen seltener in die Ausgabegrenze.

### Spracheingabe

- Nachrichten können im Chat diktiert werden.
- Auch die **private** und die **Firmen-Erfassung** haben einen Mikrofonknopf am
  Inhaltsfeld. Dort darf eine Aufnahme bis zu zehn Minuten laufen, weil eine
  Gesprächsnotiz länger ist als eine Chatnachricht.
- Diktiertes wird an der Schreibmarke eingesetzt, nicht anstelle des bisherigen
  Textes: Getipptes und Gesprochenes lassen sich mischen.
- Neben **Stopp** gibt es einen **Pause**-Knopf. Er schließt den laufenden
  Abschnitt ab, setzt den erkannten Text sofort ins Feld und lässt das Mikrofon
  offen; **Weiter** nimmt den nächsten Abschnitt auf. So lässt sich ein längeres
  Diktat abschnittsweise mitlesen und korrigieren, statt erst am Ende.
- Kommt vom Mikrofon kein Ton, wird die Aufnahme nicht verschickt. Der Chat und
  die Erfassung sagen das schon während der Aufnahme („noch kein Ton") und
  nennen danach den Grund. Zuvor lieferte die Spracherkennung bei stummem
  Eingang eine unverfängliche Floskel, die wie ein Ergebnis aussah.
- Das Modell für die Spracherkennung wird zentral ausgewählt. Ohne konfigurierte
  Spracheingabe bleibt die Funktion ausgeblendet.
- Der Chat zeigt verständlich an, wenn die Erkennung nicht verfügbar ist oder
  eine Aufnahme nicht verarbeitet werden konnte.

### Besserer Arbeitsfluss im Chat und in der Kuratur

- Laufende Chat-Antworten lassen sich stoppen. Bereits empfangener Text bleibt
  erhalten und wird als unvollständig gekennzeichnet.
- Das automatische Einarbeiten eines Inbox-Beitrags zeigt einen sichtbaren
  Arbeitsstatus und kann vor dem Übernehmen abgebrochen werden.
- Die Erfassung im privaten Vault meldet ihren Fortschritt laufend („Der Scan
  wird gelesen …", „Der Inhalt wird aufbereitet …"). Auch mehrseitige Scans
  laufen dadurch hinter einem vorgelagerten Proxy zu Ende, statt nach dessen
  Wartezeit als Zeitüberschreitung zu enden.
- Die Chat-Leiste ist auf schmalen Bildschirmen kompakter: Kontext und
  Arbeitsmodus werden über eindeutige Symbole bedient und bleiben für
  Screenreader beschriftet.

### Erscheinungsbild

- Logos, Favicon und Vorschaubild wurden auf die Marke **NETbrain** vereinheitlicht.

### Verbesserungen und Fehlerbehebungen

- Eine Antwort, die bei einer strukturierten KI-Aufgabe an der Ausgabegrenze
  abgeschnitten wird, erhält nun eine konkrete, hilfreiche Meldung statt eines
  allgemeinen Wiederholungs-Hinweises.
- Zeitüberschreitungen werden nicht mehr wiederholt. Dadurch entsteht keine
  doppelte Wartezeit bei einem langsamen Modell.
- Fehlgeschlagene Aufbereitung und Einarbeitung schreiben Anbieter und
  Modellname in das Serverprotokoll; im Browser erscheinen sichere, verständliche
  Hinweise statt interner Anbietermeldungen. Das gilt nun für jeden KI-Aufruf:
  Der Wortlaut der Anbieterantwort – der bei abgelaufenen Schlüsseln Teile des
  Schlüssels enthalten kann – bleibt im Serverprotokoll.
- Bricht ein vorgelagerter Proxy die Verbindung ab, erscheint eine
  verständliche Meldung mit Hinweisen zum weiteren Vorgehen statt der
  HTML-Fehlerseite des Proxys. Das gilt für die private Erfassung, die
  Wissenssuche und den Chat.
- Die Modellfreigabe wirkt jetzt auch für den internen Anbieter und Requesty.
  Bisher standen dort alle entdeckten Modelle zur Auswahl, unabhängig von den
  gesetzten Häkchen.
- Die Markenschreibweisen zeigen bei Vorgabe über die Umgebung den vollständigen
  Wert samt Variablennamen an, statt ein gesperrtes Feld mit abgeschnittenem
  Text und einem wirkungslosen Speichern-Knopf. Textfelder in den
  Freigabe-Formularen sind wieder als Eingabefelder erkennbar.
- Die Spracheingabe verwendet den korrekten Endpunkt und zeigt Fehler der
  Transkription nachvollziehbar an.
- Die Mikrofonberechtigung wird nur dann per Permissions-Policy freigegeben,
  wenn Spracheingabe eingerichtet ist.
- In der Chat-Modellauswahl erscheinen nur tatsächlich chatfähige Modelle.
- Die Einrichtungsprüfung erkennt Schlüssel aus Umgebungsvariablen zuverlässig.
- Ein Sicherungs-Probelauf funktioniert auch dann, wenn noch keine Daten für ein
  Sicherungsbündel vorhanden sind.
- Die Lizenzdatei blockiert ein Deployment nicht mehr unnötig; Fehler im
  Lizenzwerkzeug sind verständlicher formuliert.

### Hinweise zum Update

- Für die Spracheingabe muss in **Administration → KI-Zugänge** ein
  Spracherkennungsmodell ausgewählt sein. Aufnahmen werden nur für die jeweilige
  Transkription verarbeitet und nicht gespeichert.
- Während einer Pause bleibt das Mikrofon geöffnet, damit der Browser nicht bei
  jedem „Weiter" erneut nach Erlaubnis fragt und ein anderes Gerät wählt. Die
  Aufnahmeanzeige des Browsers bleibt deshalb an; die Statuszeile weist darauf
  hin. Die Zeitgrenze von zehn Minuten gilt je Abschnitt.
- Der Schalter **Intern/Cloud** in den Erfassungsformularen steuert die
  Aufbereitung des Beitrags, nicht die Spracherkennung: Diktate gehen immer an
  den zentral eingestellten Spracherkennungsdienst. Welcher das ist, steht im
  Hinweistext des Mikrofonknopfs.
- Der Schalter zum Abschalten des Gedankengangs gilt ausschließlich für den
  internen KI-Anbieter und nur für strukturierte Aufträge, nicht für normale
  Chat-Antworten.
- Das Stoppen einer laufenden KI-Anfrage beendet die Wartezeit im Browser. Eine
  beim Anbieter bereits gestartete Berechnung kann dennoch weiterlaufen.

---

### Versionshinweis

Version **0.2.0** ist das erste größere, abwärtskompatible Funktionsupdate nach
dem Pilotstand 0.1.0. Bestehende Daten und Konten bleiben beim Update erhalten.
