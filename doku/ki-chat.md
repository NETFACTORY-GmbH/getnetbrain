# KI-Chat

Im KI-Chat stellen Sie Fragen in eigenen Worten. NETbrain zieht passende Seiten aus dem Firmenwissen heran und zeigt an jeder Antwort, welche es waren. Der Verlauf ist verschlüsselt; lesen können ihn nur Sie.

## Verschlüsselte Historie

Beim ersten Öffnen klicken Sie auf **Chat einrichten** und geben Ihr Anmeldepasswort ein. Ihr Browser leitet daraus einen Schlüssel ab; der Server speichert nur verschlüsselte Daten und kann sie nicht lesen.

Danach zeigt NETbrain einmal **Ihren Wiederherstellungscode**. Bewahren Sie ihn auf: Mit ihm entsperren Sie den Verlauf, falls das Passwort nicht mehr passt. Bei späteren Besuchen entsperren Sie die Historie mit Passwort oder Wiederherstellungscode.

> [!WICHTIG] Passwort und Code weg heißt Verlauf weg
> Ohne Passwort und Wiederherstellungscode kann niemand den Verlauf entschlüsseln — auch kein Administrator. Der Notausgang „Passwort und Wiederherstellungscode verloren?“ löscht den Verlauf und beginnt neu.

## Fragen stellen

- **Anbieter und Modell** wählen Sie oben im Chat aus dem, was Ihr Administrator freigegeben hat.
- `Enter` sendet, `Umschalt` + `Enter` macht einen Zeilenumbruch.
- Während die KI antwortet, bleibt das Eingabefeld frei. Eine abgeschickte Nachricht wartet über dem Feld und geht nach der Antwort von selbst hinaus; **Jetzt senden** stoppt die laufende Antwort und schickt sie sofort, das Kreuz holt sie zurück ins Feld.
- Über **+** hängen Sie Dateien an (Bild, PDF oder Text, bis 10 MB, bis zu vier Bilder und vier Dateien je Nachricht), schalten die **Websuche** zu, diktieren oder wechseln zwischen den Modi **Antwort** und **Plan**.

## Firmenwissen und Vault einbeziehen

Im Kontextmenü stellen Sie ein, ob das Firmenwissen einbezogen wird: **Auto**, **An** oder **Aus**. Unter jeder Antwort steht, wie viele Seiten herangezogen wurden, mit **Ohne Firmenwissen wiederholen** bzw. **Mit Firmenwissen wiederholen**.

Mit **Ordner verbinden** beziehen Sie zusätzlich Ihren [privaten Vault](privater-vault.html) ein.

## Wechsel zu einem Cloud-Anbieter

Enthält das Gespräch schon Firmenwissen und Sie wechseln zu einem Cloud-Anbieter, fragt NETbrain vorher: **Verlauf an … senden?** Die Zustimmung gilt für dieses Gespräch und diesen Anbieter und wird protokolliert. Was Ihr Administrator grundsätzlich nicht erlaubt, lässt sich auch so nicht freigeben.

## Eigener Zugang

Haben Sie einen eigenen API-Schlüssel bei einem Anbieter, hinterlegen Sie ihn unter **Eigener Zugang**. Er hat dann Vorrang vor dem Firmenzugang, die Modellwahl ist frei, und die Kosten laufen über Ihr eigenes Konto. Administratoren können eigene Zugänge je Rolle sperren.

## Grenzen

Damit niemand versehentlich das Kontingent des ganzen Hauses verbraucht, gelten je Konto Grenzen — in der Vorgabe sechs KI-Aufrufe pro Minute, 30 pro Tag und zwei gleichzeitig, dazu 256 MB Chat-Anhänge. Ihr Administrator kann sie anpassen.
