# Wissenspflege

Die Wissenspflege hält das Firmenwissen verlässlich: Sie gibt Einreichungen frei, bearbeitet Seiten und behält im Blick, was veraltet. Wer die Rolle hat, sieht in der Seitenleiste den Bereich **Wissenspflege**.

## Wissensprüfung

Hier landen alle Einreichungen und Korrekturmeldungen. Je Beitrag sehen Sie den aufbereiteten Entwurf und daneben das **Ausgangsmaterial der Einreichung** zum Abgleich. Vor dem Veröffentlichen legen Sie fest:

- **Titel** und **Zielordner** — neue Ordner werden angelegt; die Vorschlagsliste zeigt die Beschreibungen aus der [Ordnerstruktur](#ordnerstruktur), und ein Vorschlag der KI oder des Einreichers ist vorbelegt,
- **Tags**,
- **Verantwortliche Person** und **Nächste fachliche Prüfung** (beides optional, aber empfohlen),
- den **Inhalt**.

Dann **Veröffentlichen** oder **Ablehnen**. Eine Begründung beim Ablehnen sieht der Einreicher unter „Meine Beiträge“.

### Gibt es das schon?

Findet NETbrain ähnliche Seiten, bietet es drei Wege an:

- **Anhängen** — der Beitrag kommt als Abschnitt ans Ende der bestehenden Seite.
- **Einarbeiten lassen …** — die KI schlägt einen neuen Stand der bestehenden Seite vor. Geschrieben wird erst, nachdem Sie den Vorher-Nachher-Vergleich bestätigt haben.
- **Verlinken** — beide Seiten bleiben, unter „Siehe auch“ steht ein Verweis.

### Korrekturanfragen

Meldet jemand eine Seite als veraltet oder fehlerhaft, erscheint die Meldung als **Korrekturanfrage**: **Korrektur einarbeiten** öffnet die Seite zum Bearbeiten, **Meldung schließen** erledigt sie ohne Änderung.

Eine **Ergänzung** kommt von einem Programm über die [Schnittstelle](schnittstelle.html), etwa von einem Support-Agenten: zusätzlicher Inhalt zu einer bestehenden Seite, die deshalb nicht als fehlerhaft gilt. Herkunft und Beleg (zum Beispiel die Ticketnummer) stehen am Beitrag. Sie arbeiten die Ergänzung ein, hängen sie an oder lehnen sie mit Begründung ab.

## Seiten bearbeiten

Auf jeder Wissensseite stehen neben dem Titel:

- **Bearbeiten** — Titel, Ordner, Kurzfassung, Tags, Verantwortliche, Prüftermin und Inhalt; Bilder lassen sich einsetzen. Unter **Bilder im Text** schieben Sie ein Bild um einen Absatz nach oben oder unten oder nehmen es aus dem Text. Ein **Originaldokument** (PDF, Bild oder Textdatei bis 10 MB) hängen Sie hier nachträglich an oder ersetzen es. Querverweise schreiben Sie als `[[Seitentitel]]`. Offene Korrekturmeldungen können Sie beim Speichern als erledigt abhaken.
- **Verlauf** — frühere Stände im Vorher-Nachher-Vergleich, mit **Auf diesen Stand zurücksetzen**. NETbrain hebt in der Vorgabe 20 Stände je Seite auf.
- **Als geprüft markieren** — bestätigt die Seite fachlich und setzt „Geprüft“ auf heute, ohne den Inhalt zu ändern.
- **Prüfung jetzt fällig** — merkt die Seite mit einem kurzen Hinweis zur Prüfung vor. Sie steht sofort unter **Qualität**, der Hinweis erscheint auf der Seite und an Chat-Antworten, die sie als Quelle nennen. **Als geprüft markieren** oder ein neuer Prüftermin erledigt ihn.
- **Verschieben** — in einen anderen Ordner; Verweise anderer Seiten werden nachgezogen.
- **Löschen** — in den Papierkorb oder sofort **endgültig**. Verweise anderer Seiten lösen Sie dabei zu Text auf, entfernen sie samt Text, lassen sie stehen oder biegen sie auf eine andere Seite um.

## Den Bestand im Blick behalten

- **Qualität** — Befunde wie überfällige Prüfungen, Seiten ohne Verantwortliche und Seiten, die über 180 Tage nicht geprüft wurden.
- **Ähnliche Seiten** — mögliche Dubletten als Paare, zum Zusammenführen oder Verknüpfen.
- **Papierkorb** — **Wiederherstellen** legt eine Seite an ihren alten Platz zurück. **Endgültig löschen** entfernt sie unwiderruflich samt Vorversionen, Anhang und Quellkopie; zeigen noch Seiten auf sie, entfernen Sie diese Verweise dabei samt Text oder machen sie zu Text. **Papierkorb leeren** tut das für alle Einträge. Das Protokoll behält den Vorgang, Sicherungen enthalten die Seite bis zu ihrem Ablauf.

Jede Änderung am Firmenwissen wird mit Person und Zeitpunkt protokolliert.

## Ordnerstruktur

Unter **Administration → Ordner** legen Administratoren fest, welche Ordner es gibt und wofür jeder gedacht ist. Die Beschreibung hilft beim Veröffentlichen bei der Wahl des Zielordners; Programme an der [Schnittstelle](schnittstelle.html) lesen sie, um zu einem Beitrag den passenden Ordner vorzuschlagen. Ist eine Struktur gepflegt, wählt auch die KI-Aufbereitung beim Erfassen und im Sammelimport daraus einen Ordner; passt keiner, bleibt das Feld leer.

- **Beschreibung** je Ordner: ein Satz dazu, was hineingehört.
- **Neuer Ordner**: Pfad und Beschreibung eintragen. Im Firmenwissen erscheint er mit der ersten Seite, die darin veröffentlicht wird.
- **Entfernen** geht nur bei Ordnern ohne Seiten. Seiten verschiebt diese Liste nie.
- **Als JSON austauschen**: Struktur oder ein Beispiel herunterladen, anpassen und wieder einlesen. Der Import ergänzt die Liste der Ordner und Beschreibungen oder ersetzt sie. Seiten bleiben, wo sie sind, und Ordner werden nicht umbenannt: Ein Ordner mit Seiten bleibt sichtbar, auch wenn er in der Datei fehlt; beim Ersetzen verliert er seine Beschreibung.

```json
{
  "ordner": [
    { "pfad": "Produkte", "beschreibung": "Was verkauft und eingeführt wird." },
    { "pfad": "Produkte/Warenwirtschaft", "beschreibung": "Anleitungen und Lösungen zur Warenwirtschaft." }
  ]
}
```

Statt `pfad` geht auch die geschachtelte Form mit `name` und `unterordner`. Höchstens 300 Ordner, je Beschreibung 300 Zeichen.

## Kundenportal

Ist ein [Kundenportal](kundenportal.html) eingerichtet, veröffentlicht die Wissenspflege einzelne Seiten dort und zieht sie wieder zurück.
