# Schnittstelle (API und MCP)

Mit der Schnittstelle fragen Programme Ihr Firmenwissen ab: KI-Assistenten über das Model Context Protocol (MCP), eigene Anwendungen und Automationen über eine REST-API. Auf Wunsch reichen sie auch Beiträge ein; ins Firmenwissen kommt davon nur, was die Wissenspflege freigibt. Die Schnittstelle ist Teil Ihrer Lizenz, sofern diese den Baustein enthält; die Testlizenz enthält ihn.

## So funktioniert es

Die Schnittstelle ist ein **eigener, kleiner Container** vor NETbrain. Er speichert nichts: kein Wissen, keine Zugriffstoken, kein Volume. Jede Anfrage reicht er signiert an NETbrain weiter; dort wird das Token geprüft, gesucht und protokolliert.

- **Lesen: nur der freigegebene Bereich des Firmenwissens.** Ein Administrator wählt die Ordner, die die Schnittstelle herausgibt; ohne Auswahl liefert sie keine Seite. Private Vaults sind nicht erreichbar. Vom Eingang sieht ein Programm nur den Stand der eigenen Einreichungen.
- **Schreiben: nur als Einwurf in den Eingang.** Ein Programm veröffentlicht, ändert und löscht nichts. Was es einreicht, liegt wie der Beitrag eines Menschen im Eingang, der Wissensprüfung, und wartet dort auf die Freigabe durch die Kuratur (Wissenspflege).
- **Zugriffstoken je Person.** Jedes Konto legt eigene Token an, mit Ablaufdatum und einzeln widerrufbar. Ein Token liest den freigegebenen Bereich oder nur einzelne Ordner daraus; einreichen darf es nur mit einem eigenen Recht.
- **Auf Wunsch Anmeldung über OAuth.** Programme wie Claude verbinden sich dann ohne Token: Die Person meldet sich im Browser bei NETbrain an und stimmt zu. Siehe [Anmeldung über OAuth](#anmeldung-ueber-oauth).
- **Standardmäßig aus.** Die Schnittstelle antwortet erst, wenn der Kopplungsschlüssel eingetragen, der Baustein lizenziert und der Schalter in der Verwaltung eingeschaltet ist. Beim Einschalten bestätigt ein Administrator die Hinweise zur Schnittstelle.

> [!WICHTIG] Wohin das Wissen geht
> Ein Programm, das ein Token benutzt, ist in der Regel ein Cloud-Dienst. Was es abruft, verlässt Ihren Server — unabhängig davon, was unter „Wissen und Cloud“ für den KI-Chat eingestellt ist. Seiteninhalte können ein angeschlossenes KI-Programm außerdem beeinflussen.

## Einrichten

Der Installer richtet die Schnittstelle neben NETbrain ein, im selben Compose-Projekt:

```
# neu installieren oder aktualisieren, samt Schnittstelle
curl -fsSL https://getnetbrain.netfactory.de/install.sh | sudo bash -s -- --mcp

# in einer bestehenden Installation nachrüsten
sudo /opt/netbrain/install.sh mcp
```

Kennt Ihr `install.sh` den Befehl `mcp` noch nicht, aktualisieren Sie die Installation zuerst über den Installationslink.

Der Installer legt `mcp-compose.yml` und den Kopplungsschlüssel in `mcp.env` an und startet den Container auf `127.0.0.1:8081`. Einen anderen Port wählen Sie beim ersten Lauf mit `NETBRAIN_MCP_PORT=8082`, eine andere Bindeadresse mit `NETBRAIN_MCP_BIND`; danach gilt die Zeile in `mcp-compose.yml`. Jeder weitere Lauf von `install.sh` und jedes Update aus dem Browser aktualisiert auch die Schnittstelle.

## Mit NETbrain koppeln

Den Kopplungsschlüssel trägt der Installer selbst in NETbrain ein. Es bleibt:

1. In NETbrain **Administration → Schnittstelle** öffnen.
2. Unter **Bereich** die Ordner ankreuzen, die die Schnittstelle herausgeben darf, und **Bereich speichern**.
3. **Schnittstelle einschalten** ankreuzen, die Hinweise lesen und bestätigen, **Speichern**.

Steht in NETbrain schon ein anderer Schlüssel, lässt der Installer ihn stehen und meldet das; dann gleichen Sie ihn unter **Schlüssel eintragen** mit `MCP_KEY` aus `mcp.env` ab. Dasselbe gilt für ein NETbrain vor Version 0.7.1.

`sudo /opt/netbrain/install.sh status` zeigt danach für die Schnittstelle `"netbrain":"erreichbar"`. Die übrigen Werte: `abgelehnt` — der Schlüssel fehlt in NETbrain oder stimmt nicht überein; `abgeschaltet` — Schalter aus, Hinweise nicht bestätigt oder Baustein nicht lizenziert; `nicht-erreichbar` — NETbrain antwortet nicht; bei eingeschränkten Hostnamen (`NETBRAIN_ALLOWED_HOSTS`) steht das auch da, solange der Schlüssel in NETbrain fehlt.

## Bereich

Die Schnittstelle gibt nur Seiten aus den Ordnern heraus, die unter **Administration → Schnittstelle → Bereich** angekreuzt sind. Die Vorgabe ist leer: Eine frisch eingeschaltete Schnittstelle liefert nichts.

- Ein Ordner schließt seine Unterordner ein. Seiten ohne Ordner haben einen eigenen Eintrag.
- Der Bereich gilt für Suche, Seiten, Ordner- und Schlagwortlisten, für Verweise zwischen Seiten und für das Ziel einer Ergänzung oder Korrektur. Eine Seite außerhalb verhält sich wie eine, die es nicht gibt.
- Eine Änderung wirkt sofort, auch für bestehende Token.
- Geprüft wird in NETbrain, nicht im angeschlossenen Programm.

Wählen Sie nur Ordner, deren Inhalt Ihr Haus verlassen darf. Personalunterlagen, Verträge und Zugangsdaten gehören nicht in den Bereich.

### Außer Seiten

Zwei weitere Datenarten sind einzeln freizugeben; die Vorgabe ist aus.

| Schalter | Was die Schnittstelle dann herausgibt | An wen |
|---|---|---|
| **Hausregeln der Aufbereitung** | Ihren Zusatz zur Aufbereitung aus **Administration → KI**: Wortwahl, Schreibweisen, Gliederung, Ton. | Token mit dem Recht zum Einreichen |
| **Offene Fragen** | Fragen aus dem Chat, die das Firmenwissen nicht beantworten konnte, im Wortlaut der Nutzer, mit Häufigkeit und Datum. | Token eines Kontos mit der Rolle Wissenspflege |

Offene Fragen sind nicht an Ordner gebunden: Sie können Themen nennen, deren Seiten nicht im Bereich liegen. Ein Token oder eine Verbindung, die auf einzelne Ordner beschränkt ist, liest sie deshalb nicht.

## Hinweise beim Einschalten

Beim Einschalten zeigt NETbrain Hinweise zu Bereich, Weitergabe an Dritte, Verantwortung, Protokoll und Haftung. Eingeschaltet wird nur mit dem Haken unter den Hinweisen. NETbrain hält fest, welches Konto wann welche Fassung bestätigt hat; der Eintrag steht im Änderungsprotokoll.

- Nach dem Ausschalten ist die Bestätigung beim nächsten Einschalten erneut nötig.
- Ändert ein Update die Hinweise, bleibt die Schnittstelle abgeschaltet, bis ein Administrator die neue Fassung bestätigt hat.

## Zugriffstoken

Sobald die Schnittstelle bereit ist, legt jedes Konto unter **Mein Konto → Zugriffstoken** eigene Token an: Name, Laufzeit (7, 30, 90 oder 365 Tage) und das Passwort zur Bestätigung. Das Token erscheint **einmal**; NETbrain speichert es nicht im Klartext.

Jedes Token liest. Mit **Nur diese Ordner** beschränken Sie ein Token auf einzelne Ordner des Bereichs; ohne Auswahl gilt der ganze Bereich. Über den Bereich hinaus reicht kein Token. Das Recht zum Einreichen bekommt es nur, wenn beim Ausstellen **Darf Beiträge in den Eingang einreichen** angekreuzt ist; die Vorgabe ist aus. Nachträglich lassen sich Recht und Ordner nicht ändern – dafür stellen Sie ein neues Token aus. Die Spalten **Rechte** und **Ordner** zeigen, was ein Token darf.

- Ein Wechsel des Passworts oder des zweiten Faktors entwertet alle Token des Kontos.
- Sperren oder Löschen eines Kontos wirkt sofort auch auf seine Token.
- Administratoren sehen unter **Administration → Schnittstelle** alle Token und können einzelne oder alle widerrufen.

## Adressen und Anmeldung

| Zweck | Adresse |
|---|---|
| MCP-Server | `https://<ihre-adresse>/mcp` |
| REST-API | `https://<ihre-adresse>/api/v1/…` |
| Beschreibung der REST-API (OpenAPI) | `https://<ihre-adresse>/api/v1/openapi.json` |
| Zustand, ohne Anmeldung | `https://<ihre-adresse>/health` |

Das Token steht im Kopf `Authorization: Bearer <token>` oder `X-API-Key: <token>`, nie in der Adresse. Ein Beispiel für Claude Code und eines für die REST-API:

```
claude mcp add --transport http netbrain https://<ihre-adresse>/mcp \
  --header "Authorization: Bearer <token>"

curl -sS -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"frage":"Wie läuft die Urlaubsfreigabe?"}' https://<ihre-adresse>/api/v1/suche
```

Der MCP-Server bietet sechs Werkzeuge zum Lesen: suchen, Seite lesen, Seiten, Ordner und Schlagwörter auflisten, Schreibregeln lesen. Die REST-API bietet dasselbe unter `suche`, `seiten`, `ordner`, `tags`, `regeln` und `ich`; `ich` nennt auch die Ordner, die für das Token gelten. Die Seitenliste filtert mit `pruefung` nach Pflegebedarf: `ueberfaellig` (Prüfung überfällig), `gemeldet` (eine Korrektur wartet) oder `offen` (beides). Die Ordnerliste nennt je Ordner die Beschreibung aus der [Ordnerstruktur](wissenspflege.html#ordnerstruktur), auch für Ordner, in denen noch keine Seite liegt. Mit dem Recht zum Einreichen kommen zwei Werkzeuge und die Adresse `einreichungen` hinzu, siehe [Beiträge einreichen](#beitraege-einreichen). Sind die offenen Fragen freigegeben, sieht ein Konto der Wissenspflege zusätzlich das Werkzeug `offene_fragen_auflisten` und die Adresse `fragen`. Je Konto gelten 120 Anfragen pro Minute.

Trägt ein Dienst ein Token für eine ganze Organisation ein, statt je Person, arbeiten dort alle Nutzer mit diesem einen Token. Für solche Dienste ist die Anmeldung über OAuth gedacht.

## Anmeldung über OAuth

Mit OAuth trägt eine Person in ihrem Programm nur die MCP-Adresse ein. Das Programm öffnet NETbrain im Browser, die Person meldet sich mit ihrem Konto samt zweitem Faktor an, sieht Programm und Rechte und stimmt mit ihrem Passwort zu. Die Vorgabe ist aus.

### Einschalten

1. Die öffentliche Adresse der Schnittstelle muss unter **Administration → Schnittstelle** eingetragen sein, siehe [Reverse-Proxy](#reverse-proxy).
2. Unter **Anmeldung über OAuth** die **Adresse von NETbrain im Browser** prüfen: die Adresse, unter der Ihre Beschäftigten NETbrain öffnen.
3. **Anmeldung über OAuth erlauben** ankreuzen und **OAuth speichern**.

Die Zugriffstoken gelten daneben unverändert.

### Erlaubte Rückadressen

Nach der Zustimmung schickt NETbrain den Browser an die Rückadresse des Programms. Verbinden können sich nur Programme, deren Rückadresse in der Liste steht. Vorgegeben sind die Adressen von Claude (`claude.ai`, `claude.com`) und von Programmen auf dem eigenen Gerät wie Claude Code (`http://localhost/callback`, `http://127.0.0.1/callback`, Port beliebig). Weitere Programme tragen Sie mit ihrer vollständigen Rückadresse ein, eine je Zeile; was Sie nicht brauchen, streichen Sie.

### Verbinden

| Programm | Schritte |
|---|---|
| Claude (claude.ai, Desktop) | Einstellungen → Connectors → eigenen Connector hinzufügen, Adresse `https://<ihre-adresse>/mcp`, danach **Verbinden**. |
| Claude Code | `claude mcp add --transport http netbrain https://<ihre-adresse>/mcp`, danach `/mcp` und anmelden. |

In einer Claude-Organisation trägt ein Verwalter den Connector einmal ein; jede Person verbindet sich danach mit dem eigenen NETbrain-Konto.

Wer in NETbrain schon angemeldet ist, bestätigt nur mit dem Passwort. Auf der Zustimmungsseite steht, welches Programm anfragt und wohin die Antwort geht. Der Name stammt vom Programm selbst; maßgeblich ist die Adresse daneben. Das Recht zum Einreichen ist dort nicht vorbelegt; wer es vergeben will, kreuzt es an.

### Verbindungen

- Eine Verbindung steht wie ein Token unter **Mein Konto → Zugriffstoken** und unter **Administration → Schnittstelle**, als „Verbindung über OAuth“, und wird dort widerrufen.
- Beim Zustimmen lässt sie sich unter **Auf einzelne Ordner beschränken** auf Ordner des Bereichs begrenzen; ohne Auswahl liest sie den ganzen Bereich. Die Auswahl steht bei der Verbindung und gilt, bis sie widerrufen wird.
- Sie endet 30 Tage nach der letzten Nutzung. Das Programm erneuert seinen Zugang selbst, stündlich.
- Je Konto bestehen höchstens 10 Verbindungen; eine weitere ersetzt die am längsten ungenutzte.
- Passwort- oder Faktorwechsel und Sperren des Kontos wirken wie bei Token.
- Nach dem Ausschalten von OAuth erneuert sich keine Verbindung mehr; laufende Zugänge enden nach spätestens einer Stunde. Sofort wirkt **Alle Zugriffstoken widerrufen**; das trennt auch die Verbindungen.

### Erreichbarkeit

Claude ruft die Schnittstelle von den Servern des Anbieters aus auf, nicht vom Gerät der Person. Ist der Zugang per Firewall beschränkt, geben Sie den Adressbereich des Anbieters frei; für Claude nennt Anthropic `160.79.104.0/21`. NETbrain selbst muss nur für den Browser Ihrer Beschäftigten erreichbar sein.

## Beiträge einreichen

Ein Programm mit dem Recht zum Einreichen legt fertige Beiträge in den Eingang. NETbrain bereitet den Text nicht per KI auf; er bleibt, wie er eingereicht wurde. Im Firmenwissen steht er erst nach der Freigabe.

| Art | Wann | Was die Wissenspflege sieht |
|---|---|---|
| `neu` | Es gibt noch keine passende Seite. | Einen Vorschlag für eine neue Seite. |
| `ergaenzung` | Der Beitrag gehört an eine bestehende Seite; die Seite ist nicht falsch. | Eine **Ergänzung** zur Seite, zum Anhängen oder Einarbeiten. |
| `korrektur` | Die bestehende Seite ist veraltet oder fehlerhaft. | Eine **Korrekturanfrage**; die Seite gilt bis zur Erledigung als gemeldet. |
| `ueberarbeitung` | Die Seite soll als Ganzes neu gefasst werden; `text` ist ihr vollständiger neuer Text. | Eine **Änderung** im Vorher-Nachher-Vergleich. Freigeben ersetzt den Text; wurde die Seite inzwischen geändert, lässt sich der Vorschlag nur noch ablehnen. |

- **Erst suchen, dann einreichen.** Gibt es zu einer neuen Seite schon ähnliche, schreibt NETbrain nichts und nennt sie in der Antwort. Das Programm reicht dann zur passenden Seite ein oder wiederholt den Aufruf mit `trotzdemNeu`.
- **Nichts doppelt.** Derselbe Beleg mit demselben Titel vom selben Konto und ein textgleicher Beitrag werden abgewiesen, solange der erste im Eingang wartet (409 `schon-eingereicht`). Aus einem Anlass können mehrere Beiträge mit verschiedenen Titeln entstehen.
- **Herkunft am Beitrag.** In der Wissensprüfung stehen Kanal, Name des Tokens und der Beleg, etwa die Ticketnummer. Einreicher ist das Konto, dem das Token gehört; für die Freigabe gelten dieselben Regeln wie für dessen eigene Beiträge.
- **Zielordner als Vorschlag.** Eine neue Seite kann mit `ordner` einen Ordner aus der Ordnerliste nennen. Die Wissenspflege sieht ihn vorbelegt und kann ihn ändern. Einen Ordner, den es im Bereich des Tokens nicht gibt, weist NETbrain ab (404 `ordner-unbekannt`).
- **Schreibregeln vorab.** `schreibregeln_lesen` (REST: `GET /api/v1/regeln`) nennt die Kategorien, die Form eines Beitrags und die Längengrenzen, mit Freigabe auch Ihre Hausregeln. So entsteht der Beitrag gleich in der Form, die NETbrain sonst bei der Aufbereitung herstellt.
- **Kategorie als Vorschlag.** Eine neue Seite kann mit `kategorie` eine Kategorie aus den Schreibregeln nennen, etwa `prozess` oder `system`; der Typ folgt daraus. Ohne Angabe gilt die Vorgabe. Die Wissenspflege kann beides ändern.
- **Grenzen.** Je Konto 30 Einreichungen pro Stunde, je Beitrag 40 000 Zeichen.

### Mit dem MCP-Server

Hat das Token das Recht, listet der MCP-Server zwei weitere Werkzeuge:

- `beitrag_einreichen` — reicht einen Beitrag ein. Pflicht ist `text`; dazu `titel` für eine neue Seite oder `seite` für eine bestehende, auf Wunsch `art`, `kurzfassung`, `tags`, `beleg`, `ordner`, `kategorie`, `bilder` und `trotzdem_neu`. Ein Bild aus dem Chat kann ein KI-Programm in der Regel nicht mitschicken, weil es die Bilddaten nicht erreicht: Dann den Beitrag ohne Bild einreichen und das Bild nach der Freigabe in der Seite einsetzen.
- `einreichungen_auflisten` — zeigt die eigenen Einreichungen mit Stand: wartet, veröffentlicht, übernommen oder abgelehnt, bei einer Ablehnung mit Grund.

### Mit der REST-API

`POST /api/v1/einreichungen` reicht ein, `GET /api/v1/einreichungen?limit=20` listet die eigenen Einreichungen.

| Feld | Bedeutung |
|---|---|
| `text` | Pflicht. Der fertige Beitrag als Markdown. |
| `titel` | Pflicht bei einer neuen Seite, höchstens 200 Zeichen. |
| `seite` | Kennung der bestehenden Seite (`slug` aus Suche oder Seitenliste). |
| `art` | `neu`, `ergaenzung`, `korrektur` oder `ueberarbeitung`. Ohne Angabe gilt `neu`, mit `seite` gilt `ergaenzung`. |
| `kurzfassung` | Optional, eine Zeile. |
| `tags` | Optional, höchstens 12; nur bei einer neuen Seite. |
| `beleg` | Optional, Verweis auf den Anlass, höchstens 100 Zeichen. |
| `ordner` | Optional, nur bei einer neuen Seite: vorgeschlagener Ordner, ein `pfad` aus `GET /api/v1/ordner`. |
| `kategorie` | Optional, nur bei einer neuen Seite: eine `kategorie` aus `GET /api/v1/regeln`. |
| `bilder` | Optional, höchstens 4 Bilder (PNG, JPEG, WebP, je höchstens 1 MB) als Base64-Text. Im Text steht jedes an seiner Stelle als `![Beschreibung](bild:1)`, `![Beschreibung](bild:2)` … in der Reihenfolge der Liste. Nicht bei `korrektur`. Der Körper darf dann bis 6 MiB groß sein. |
| `trotzdemNeu` | `true` reicht eine neue Seite ein, obwohl es ähnliche gibt. |

```
curl -sS -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"seite":"drucker-einrichten","text":"## Treiber unter Windows 11\n\nDen Treiber vor dem Anschließen installieren.","beleg":"Ticket 4711"}' \
  https://<ihre-adresse>/api/v1/einreichungen
```

Die Antwort nennt unter `ergebnis` entweder `eingereicht` samt `id` oder `aehnliche-seiten` samt der Liste `aehnlich`; im zweiten Fall wurde nichts geschrieben.

### Beispiel: Support-Agent

Ein KI-Assistent im Support liest das Firmenwissen und hält nach gelösten Tickets fest, was fehlt.

1. Unter **Mein Konto → Zugriffstoken** ein Token „Support-Agent“ ausstellen und **Darf Beiträge in den Eingang einreichen** ankreuzen.
2. Den MCP-Server im Assistenten eintragen, wie unter [Adressen und Anmeldung](#adressen-und-anmeldung).
3. Dem Assistenten den Ablauf vorgeben, zum Beispiel:

```
Nach jedem gelösten Ticket: Suche mit wissen_suchen, ob es zum Thema eine Seite gibt.
Passt eine Seite, reiche mit beitrag_einreichen und "seite" eine Ergänzung ein;
ist die Seite falsch oder veraltet, mit art "korrektur". Gibt es keine, reiche mit
"titel" eine neue Seite ein. Schreibe allgemeingültig, ohne Namen, Kontaktdaten und
Kundendaten. Trage die Ticketnummer in "beleg" ein.
```

Die Wissenspflege sieht in der Wissensprüfung, dass der Beitrag von einem Programm kommt und zu welchem Ticket er gehört, und entscheidet wie bei jedem anderen Beitrag.

> [!WICHTIG] Warum jede Einreichung eine Freigabe braucht
> Texte aus Tickets stammen von Kunden und können Fehler oder eingeschleuste Anweisungen enthalten. Was im Firmenwissen steht, fließt in spätere Antworten ein – auch in die des Assistenten selbst. Deshalb schreibt kein Programm direkt ins Firmenwissen.

## Sicherheit und Verantwortung

Was NETbrain erzwingt:

| Schutz | Wirkung |
|---|---|
| Eigener Container ohne Ablage | Der Container vor NETbrain hält weder Wissen noch Token; jede Anfrage geht signiert und gegen Wiederholung gesichert an NETbrain. |
| Standardmäßig aus | Ohne Kopplungsschlüssel, Lizenz, Schalter und bestätigte Hinweise antwortet die Schnittstelle nicht. |
| Bereich | Nur Seiten der gewählten Ordner, nie private Vaults, Konten, Einstellungen oder Dateianhänge. |
| Anmeldung über OAuth | Standardmäßig aus. Zustimmung nur mit Anmeldung, zweitem Faktor und Passwort; Rückadressen nur aus der Liste der Verwaltung; Zugang eine Stunde gültig; die Erneuerung wechselt bei jedem Gebrauch, eine abgelöste gilt noch eine Minute und widerruft danach die Verbindung. |
| Persönliche Token | Gespeichert nur als Prüfwert, mit Ablaufdatum, einzeln widerrufbar; entwertet bei Passwort- oder Faktorwechsel und beim Sperren des Kontos. Das Konto muss fertig eingerichtet sein, samt zweitem Faktor, wo er Pflicht ist. |
| Kein direktes Schreiben | Beiträge landen im Eingang und brauchen die Freigabe der Wissenspflege. |
| Grenzen | 120 Anfragen je Konto und Minute, 30 Einreichungen je Stunde. |
| Protokoll | Jeder Abruf mit Konto, Token und Seiten; siehe [Was protokolliert wird](#was-protokolliert-wird). |

Was NETbrain nicht kann:

- **Erkennen, wohin ein Programm die Inhalte weitergibt.** Was abgerufen ist, liegt beim angeschlossenen Programm und dessen Anbieter.
- **Den Inhalt Ihrer Ordner bewerten.** Ob ein Ordner personenbezogene oder vertrauliche Angaben enthält, prüft NETbrain nicht.
- **Ausschließen, dass Seiteninhalte ein KI-Programm beeinflussen** oder dass dessen Antworten falsch oder veraltet sind.

Was bei Ihnen liegt:

| Aufgabe | Empfehlung |
|---|---|
| Anbieter auswählen | Nur Programme anschließen, mit deren Anbieter ein Vertrag samt Vereinbarung zur Auftragsverarbeitung besteht. |
| Bereich festlegen | So klein wie möglich; vor jeder Erweiterung den Ordner durchsehen. |
| Erreichbarkeit absichern | TLS am Reverse-Proxy; den Zugang per Firewall oder VPN auf die Adressen beschränken, die ihn brauchen. |
| Token führen | Je Programm ein eigenes Token, kurze Laufzeit, nur die nötigen Ordner; nicht mehr benötigte Token widerrufen. |
| Protokoll prüfen | Zugriffsprotokoll und Tokenliste regelmäßig durchsehen. |
| Beschäftigte unterweisen | Wer Token ausstellen darf, entscheidet über die Weitergabe von Firmenwissen an ein Programm. |

Gewährleistung und Haftung richten sich nach der Vereinbarung, unter der Sie NETbrain nutzen.

## Reverse-Proxy

Der Container spricht HTTP und ist nur auf dem Server selbst erreichbar. Für Programme von außen stellen Sie Ihren Reverse-Proxy mit TLS und eigenem Hostnamen davor, etwa `api.ihre-firma.de` → `127.0.0.1:8081`, und tragen die öffentliche Adresse unter **Administration → Schnittstelle** ein. NETbrain zeigt sie dann in der Anleitung neben den Zugriffstoken.

- **Ohne TLS nicht veröffentlichen.** Die Token stehen in jedem Aufruf.
- **Körper bis 6 MiB zulassen**, wenn Beiträge mit Bildern eingereicht werden (`POST /api/v1/einreichungen` und `/mcp`). Manche Proxys begrenzen ohne eigene Einstellung auf 1 MiB.
- **Fehlerantworten unverändert durchreichen.** Status und Körper von 400, 401, 403 und 404 – beim Einreichen auch 409 – dürfen nicht durch eigene Fehlerseiten des Proxys ersetzt werden; die Programme werten sie aus.
- Den Kopf `Authorization` unverändert weitergeben, in Antworten auch `WWW-Authenticate`.
- **Alle Pfade des Hostnamens an den Container geben**, nicht nur `/mcp` und `/api/v1`: Die Anmeldung über OAuth braucht `/.well-known/…`, `/authorize`, `/token` und `/register`.

Ruft ein Programm die Schnittstelle **aus dem Browser** auf, lehnt sie die Anfrage ab, solange dessen Herkunft nicht erlaubt ist. Erlaubte Herkünfte stehen als Kommaliste in `mcp.env`, zum Beispiel `MCP_ORIGINS=https://app.ihre-firma.de`; danach `sudo /opt/netbrain/install.sh mcp`. Programme ohne Browser brauchen die Zeile nicht.

## Schlüssel wechseln

Unter **Administration → Schnittstelle → Schlüssel erzeugen** entsteht ein neuer Kopplungsschlüssel; er erscheint einmal. Tragen Sie ihn in `mcp.env` als `MCP_KEY=…` ein und starten Sie die Schnittstelle mit `sudo /opt/netbrain/install.sh mcp` neu. Bis dahin lehnt NETbrain jeden Aufruf ab. Auf Wunsch widerruft NETbrain dabei alle Zugriffstoken.

## Was protokolliert wird

- **Jeder Abruf und jede Einreichung** steht im Zugriffsprotokoll unter **Administration → Schnittstelle**: Zeit, Konto, Token, Aktion und die betroffenen Seiten. Der Text einer Suchanfrage und der eines eingereichten Beitrags werden dort nicht gespeichert.
- **Je Token** zählt NETbrain Anfragen und verschiedene Seiten pro Tag. Ruft ein Token an einem Tag 200 verschiedene Seiten ab, steht das im Verlauf unter **Administration → Konten**.
- Anlegen und Widerrufen von Token und OAuth-Verbindungen stehen ebenfalls im Verlauf. Schalter samt Bestätigung der Hinweise, Änderungen am Bereich und Schlüsselwechsel stehen im Änderungsprotokoll der Wissenspflege.
- Der Container selbst schreibt je Anfrage eine Zeile ohne Token, Frage oder Inhalt. Ansehen im Installationsverzeichnis: `sudo docker compose -f netbrain-compose.yml -f mcp-compose.yml logs mcp`.

> [!HINWEIS] Nach einer Wiederherstellung
> Zugriffstoken, OAuth-Verbindungen, Kopplungsschlüssel, Bereich und Schalter sind nicht Teil der Sicherung. Nach dem Zurückspielen tragen Sie den Schlüssel neu ein, wählen den Bereich, schalten die Schnittstelle mit Bestätigung der Hinweise und bei Bedarf OAuth ein; die Konten legen neue Token an und verbinden ihre Programme neu.
