## Ratio für Windows

Lexware Office (app.lexware.de) in einem eigenen Fenster: mit eigenem Symbol in der Taskleiste und
einem eigenen Profil, getrennt von Ihrem Browser. Windows 10 (ab 1809) oder 11, 64 Bit, keine
Administratorrechte.

**Ratio ist kein Programm von Lexware** und steht in keiner Verbindung zu Lexware oder Haufe. Es
zeigt die Seite app.lexware.de unverändert mit Microsoft Edge WebView2, das unter Windows 10 und
11 dabei ist. Sie brauchen ein eigenes Lexware-Konto.

### Installieren

In **PowerShell** (Startmenü → „PowerShell“) eingeben:

```powershell
irm https://github.com/timelesstalesclassics/ratio-windows/releases/latest/download/installieren.ps1 | iex
```

Das Skript lädt die neueste Version, prüft die Prüfsummen und legt sie nach
`%LOCALAPPDATA%\Programs\Ratio` – mit Startmenü-Eintrag und Eintrag unter
*Einstellungen → Apps*. Ist Claude Desktop installiert, fragt es, ob Ratio dort als
Verbindung eingetragen werden soll. Das Skript kann jederzeit erneut laufen.

### Updates

Im Menü **Ratio → Nach Updates suchen …**. Ratio sucht im Hintergrund und zeigt, was sich
geändert hat; geladen und eingespielt wird erst nach Ihrer Zustimmung.

- **Signiert.** Jede Version bringt ein signiertes Verzeichnis ihrer Dateien mit. Ratio prüft die
  Signatur mit einem Schlüssel, der fest im Programm steht, und die geladenen Dateien gegen dieses
  Verzeichnis. Passt etwas nicht, wird das Update abgelehnt und die bisherige Version bleibt.
- **Versionsordner.** Jede Version liegt in einem eigenen Ordner
  (`Programs\Ratio\versionen\<Version>`); die aktuelle und die vorige bleiben erhalten.
  `Programs\Ratio\ratio.exe` ist eine kleine Startdatei, die die aktuelle Version startet. Auf sie
  zeigen Startmenü und Claude Desktop, deshalb ändert ein Update daran nichts.
- **Zurück.** Nach einem Update gibt es im Menü **Zurück auf Version …**. Das schaltet auf die
  vorige Version; Anmeldung, Einstellungen und Downloads bleiben. Über denselben Eintrag kommen Sie
  wieder vor. Von selbst bietet Ratio die verlassene Version nicht wieder an, wohl aber, wenn Sie
  selbst nach Updates suchen.
- **Nicht, während die Fräse läuft.** Steht an diesem Rechner eine Fräse, die gerade ein Programm
  abarbeitet (`C:\ProgramData\Saalburg\fraese.txt` beginnt mit `2`), wird nichts eingespielt,
  umgeschaltet oder neu gestartet; Ratio sagt das und Sie versuchen es später. Auch das
  Installationsskript hält sich daran.

**Von Ratio 1.0 kommend:** „Nach Updates suchen“ holt die 1.1 noch auf dem alten Weg. Beim ersten
Start danach zieht Ratio von selbst in die Versionsordner um (dafür braucht es einmal das Netz);
Verknüpfung, Anmeldung, Einstellungen, Downloads und der Eintrag in Claude Desktop bleiben. Bis
dahin läuft es wie bisher.

Die `ratio.exe` aus dem Release lässt sich auch direkt herunterladen und starten; Windows
SmartScreen warnt dann, weil das Programm keine Codesignatur für Windows hat und selten geladen wird.

### Bedienen

Ratio öffnet app.lexware.de. Sie melden sich selbst mit Ihrem Lexware-Konto an; die Anmeldung
bleibt nach dem Schließen erhalten. Im Menü **Ratio**: Startseite, Zurück (auch Alt+Pfeil
links), Neu laden (F5), Ordner mit Downloads öffnen. Links, die ein neues Fenster öffnen würden,
öffnen sich im selben Fenster. Ratio läuft nur einmal je Benutzer; ein zweiter Start holt das
Fenster nach vorn.

**Downloads** (Rechnungen als PDF, Exporte) legt Ratio immer in den Ordner **`Ratio` in Ihren
Dokumenten** (`Dokumente\Ratio`), ohne nachzufragen; gibt es eine Datei schon, bekommt die neue
eine Nummer. **Menü → Ordner mit Downloads öffnen** zeigt ihn im Explorer.

**Belege hochladen:** Über die Schaltflächen der Seite öffnet sich der gewohnte Dateidialog von
Windows; Sie wählen die Datei von jedem Ort.

Kamera, Mikrofon, Standort und Benachrichtigungen lehnt Ratio für die Seite ab.

### Ablage und Sicherheit

- Programm: `%LOCALAPPDATA%\Programs\Ratio` (Startdatei, `versionen\`, `aktuell.txt`, `vorige.txt`).
- Profil (Anmeldung, Cookies): `%LOCALAPPDATA%\Ratio\Profil` – nur für diesen Windows-Benutzer.
- Downloads: `Dokumente\Ratio`.
- Fenstergröße und Dauer der Freigabe: `%APPDATA%\Ratio\fenster.conf`, `einstellungen.conf`.
- Ratio speichert keine Zugangsdaten selbst. Das Programm verbindet sich von sich aus nur
  mit GitHub: wenn Sie nach Updates suchen, und einmal für den Umzug von Ratio 1.0 in die
  Versionsordner. Die Seite lädt Microsoft Edge WebView2;
  dafür gelten Microsofts Angaben zu Edge.

### Steuerung durch Claude (Claude Desktop)

Das Installationsskript trägt die Verbindung auf Wunsch ein und fragt für jede Konfiguration, die
es findet. Von Hand: in der `claude_desktop_config.json`, die Ihre App liest – je nach Ausgabe
`%LOCALAPPDATA%\Claude-Data\<Kennung>\` (neue Desktop-App), `%APPDATA%\Claude\` (klassische App)
oder `%LOCALAPPDATA%\Packages\Claude_…\LocalCache\Roaming\Claude\` (Store-Paket). Dort unter
`mcpServers` ergänzen, vorhandene Einträge stehen lassen:

```json
{
  "mcpServers": {
    "ratio": {
      "command": "C:\\Users\\<Name>\\AppData\\Local\\Programs\\Ratio\\ratio.exe",
      "args": ["mcp"]
    }
  }
}
```

Danach Claude Desktop ganz beenden (auch im Infobereich neben der Uhr) und neu starten.

Steuern darf Claude erst, wenn Sie es **im Fenster von Ratio bestätigen** – jedes Mal neu,
mit Claudes Begründung im Dialog. Claude kann dann die Seite lesen, klicken, tippen, rollen und
Adressen unter lexware.de öffnen.

**Wie lange die Freigabe gilt,** wählen Sie unter **Ratio → Freigabe für Claude endet**: nach
10 Minuten (Vorgabe), 30 Minuten, 1 Stunde oder 4 Stunden ohne Befehl, oder erst mit der Rückgabe
durch Claude. In jedem Fall endet sie spätestens 8 Stunden nach Ihrer Bestätigung. Über die
Steuerung lässt sich diese Einstellung nicht ändern, nur hier im Menü.

**Solange Claude steuert,** beginnt der Fenstertitel mit „Claude steuert“, und in der Menüleiste
steht **● Claude steuert – beenden**: Ein Klick darauf beendet die Steuerung sofort.

**Buchhaltung ist heikel.** Claude liest und bereitet vor. Rechnungen oder andere Dokumente
versenden oder abschließen, Zahlungen oder Buchungen festschreiben oder ausführen,
Bankverbindungen ändern, Belege oder Kontakte löschen, Steuer- und ELSTER-Übermittlungen und
Änderungen an Tarif oder Zugängen soll Claude nie eigenständig tun, sondern nur, nachdem Sie genau
diesen Schritt im Chat ausdrücklich bestätigt haben – so steht es in den Hinweisen, die Ratio
Claude mitgibt.

Was Ratio dabei selbst durchsetzt:

- **Rückfrage am Bildschirm:** Vor einem Klick (oder Enter) auf einen Knopf, der nach Versenden,
  Abschließen, Festschreiben, Buchen, Zahlen, Löschen, Stornieren, einer Bankverbindung, einer
  Übermittlung an das Finanzamt oder einer Änderung am Lexware-Konto aussieht, fragt Ratio Sie.
  Die Erkennung geht nach Beschriftung und Kennung des Knopfes. Sie ist eine zusätzliche
  Sicherung, kein Ersatz für Ihre Absprache mit Claude: Die Wortliste ist nicht an einem
  angemeldeten Konto geprüft und kann Knöpfe übersehen oder einmal zu oft fragen.
- **Passwörter, Bestätigungscodes, Karten- und Bankdaten (IBAN, Kontonummer)** tippt Ratio für
  Claude nicht ein, ebenso nichts in eingebettete Rahmen (dort liegen oft Bank- oder
  Zahlungsfelder). Das geben Sie selbst ein.
- **Dateien** wählt Claude nicht aus: Den Dateidialog zum Hochladen bedienen Sie selbst.
- **Fremde Adressen** öffnet Ratio für Claude nicht, nur Adressen unter lexware.de.
- Die Verbindung zum laufenden Programm ist nur lokal (Named Pipe Ihres Windows-Benutzers).

Zeigt Lexware eine Sicherheitsabfrage oder verlangt Ihre Bank eine Freigabe, beantworten Sie sie
selbst.

### Entfernen

*Einstellungen → Apps → Ratio → Deinstallieren* entfernt das Programm **samt Profil**
(Anmeldung bei Lexware) und Einstellungen. Ihre Downloads in `Dokumente\Ratio` bleiben. Den
Eintrag `ratio` in Claude Desktop löschen Sie bitte selbst.

### Lizenz

Lizenz: Freeware, siehe [LIZENZ.txt](LIZENZ.txt) – kostenlos nutzbar, privat und gewerblich. Die
Hinweise zu Bestandteilen anderer Urheber stehen in [DRITTANBIETER.txt](DRITTANBIETER.txt). Beide
Dateien hängen an jedem Release, liegen nach dem Installieren im Programmordner und sind im Menü
unter **Ratio → Lizenz** zu finden. Für Lexware Office selbst gelten die Bedingungen von Lexware.
