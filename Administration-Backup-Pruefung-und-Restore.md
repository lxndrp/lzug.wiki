# Backup, Restore und Vollexport

Diese Verfahren stehen ab `v0.6.0` zur Verfügung.
Ein vollständiges Backup ist ein geschütztes `.lzug`-Artefakt aus Datenbank,
Dokumenten und anwendungseigenem Authentifizierungsschlüssel.
Ein Vollexport ist dagegen ein geschütztes offenes Fachartefakt ohne
Authentifizierungs-, Sitzungs- oder Betriebsgeheimnisse und kein Restore-Eingang.

Direkte Kopien der laufenden SQLite-Datei oder des Volumes sind kein
unterstütztes Backup.
Nur `lzug-admin` orchestriert den konsistenten Snapshot über den versionierten
Backendvertrag.

## Schlüssel und Aufbewahrung vorbereiten

Für Backup und Restore benötigen Sie ein X25519-Empfängerschlüsselpaar in den
vom Release unterstützten Formen:

```text
x25519:<base64url der 32 öffentlichen Bytes>
x25519-private:<base64url der 32 privaten Bytes>
```

`v0.6.0` erzeugt oder verwaltet dieses Schlüsselpaar nicht.
Erzeugen Sie es mit einem geeigneten vertrauenswürdigen Schlüsselwerkzeug und
bewahren Sie den privaten Schlüssel getrennt von Host, Container, Volume und
Backups auf.
Konfigurieren Sie ausschließlich den öffentlichen Schlüssel als
`LZUG_BACKUP_RECIPIENT_PUBLIC_KEY` und erzeugen Sie den Container danach mit
`compose up -d` neu.

Der private Schlüssel darf nicht in argv, Umgebungsvariablen, Logs oder
Shell-Historien erscheinen.
Die folgenden Beispiele lesen ihn aus einer lokal geschützten Datei mit Modus
`0600`; ein Secret-Provider kann stattdessen direkt auf stdin schreiben.

## Backup erzeugen und nicht mutierend prüfen

Die Variablen `ENGINE` und `CONTAINER` werden wie unter
[Installation und Konfiguration](Administration-Installation-und-Konfiguration)
ermittelt.

```sh
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" backup-create
```

Die JSON-Antwort nennt in `result.artifact` den Artefaktnamen.
Prüfen Sie genau dieses Artefakt mit dem passenden privaten Schlüssel:

```sh
PRIVATE_KEY_FILE=/geschuetzter/pfad/lzug-backup-private-key
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" \
  artifact-verify --artifact '<artifact-name>' < "$PRIVATE_KEY_FILE"
```

Die Prüfung entschlüsselt Schutz und Manifest, validiert Prüfsummen,
Datenbankintegrität, Dokumentbeziehungen, Authentifizierungsschlüssel,
TOTP-Secrets und Versionskompatibilität, verändert aber keine Fachdaten und
schreibt keinen Operationsnachweis.
Ein Backup gilt erst nach Exit `0` und `ok: true` als verwendbar.

Kopieren Sie das erfolgreich geprüfte Artefakt anschließend aus dem Container
und prüfen Sie die externe Kopie erneut, bevor sie rotiert oder ausgelagert
wird:

```sh
"$ENGINE" cp \
  "$CONTAINER:/data/backups/<artifact-name>" \
  "./<artifact-name>"
sha256sum "./<artifact-name>"
```

Der SHA-256-Wert dient nur zur Identifikation der verschlüsselten externen
Kopie; die vollständige fachliche und kryptographische Prüfung bleibt
`artifact-verify`.
Zeitplanung, Rotation, externe Übertragung, Aufbewahrung und Löschung sind nicht
in lzug automatisiert.

## Geschützten Vollexport erzeugen

Ein instanzweites Vollexport-Artefakt darf nur für einen ausdrücklich
autorisierten Empfänger erzeugt werden.
Lassen Sie sich dessen öffentlichen X25519-Schlüssel und erwarteten
Schlüsselfingerabdruck über einen verifizierten Weg bereitstellen.
Der private Schlüssel bleibt beim Empfänger oder einer gesondert autorisierten
Schlüsselverwahrung; die Erzeugung benötigt ihn nicht.

```sh
EXPORT_RECIPIENT_PUBLIC_KEY='x25519:<base64url der 32 öffentlichen Bytes>'
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" \
  full-export --recipient-public-key "$EXPORT_RECIPIENT_PUBLIC_KEY"
```

Die JSON-Antwort muss `ok: true`, `artifact_type: "full_export"`, den
Artefaktnamen, den Datenstichtag und den erwarteten
`recipient_key_fingerprint` ausweisen.
Der technische Betreiber erhält dadurch weder den privaten Empfängerschlüssel
noch fachliche Leserechte.
`lzug-admin` zeigt keine exportierten Fachdaten oder Dokumentinhalte an.

Der Empfänger oder eine dafür gesondert autorisierte Schlüsselverwahrung prüft
das Artefakt mit dem privaten Schlüssel über den geschützten stdin-Kanal:

```sh
PRIVATE_KEY_FILE=/geschuetzter/pfad/lzug-export-private-key
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" \
  artifact-verify --artifact '<artifact-name>' < "$PRIVATE_KEY_FILE"
```

Kopieren Sie das erfolgreich geprüfte Artefakt anschließend wie ein Backup aus
dem Container, prüfen Sie die externe Kopie erneut und entfernen Sie nicht mehr
benötigte Quell- und Zwischenkopien nach dem freigegebenen Löschverfahren.
`v0.6.0` bietet dafür keine automatische Übertragung oder Artefaktlöschung.

Nach der Entschlüsselung enthält der Vollexport fachliche Tabellen mit stabilen
Exportkennungen und Beziehungen, vorhandene Dokumente, verwendete Wertelisten,
eine Formatbeschreibung und das
[versionierte JSON-Schema](https://github.com/lxndrp/lzug/blob/master/docs/developers/reference/full-export-v1.schema.json).
Ausgeschlossen sind insbesondere Konten und Authentifizierungsdaten, Passwort-
Hashes, TOTP-Secrets, Sitzungen, Einladungs- und Recovery-Geheimnisse,
Kalenderfeed-Token, Push-Endpunkte, Zustell-Claims und technische
Migrationsdaten.

Der Vollexport bildet den zum Datenstichtag vorhandenen fachlichen
Instanzbestand ab.
Er ist weder personenbezogen noch auf einen einzelnen Ausschuss beschränkbar,
rekonstruiert keine bereits gelöschten Datensätze und kann nicht als Backup
wiederhergestellt oder in eine andere lzug-Instanz importiert werden.
Die Verantwortung für Freigabe, Empfänger, Ablage, Übertragung, Aufbewahrung und
Löschung beschreibt
[Verantwortung, Datenlebenszyklus und Support](Administration-Verantwortung-Grenzen-und-Support).

## Restore vorbereiten

1. Wählen Sie ein veröffentlichtes Zielrelease, dessen Restorevertrag den
   Quellstand unterstützt.
2. Stellen Sie denselben privaten Empfängerschlüssel und alle externen
   Pflichtkonfigurationen bereit.
3. Starten Sie das Zielimage mit einem leeren oder ausdrücklich zu ersetzenden
   `/data`-Volume.
4. Sperren Sie den öffentlichen Zugriff am Reverse Proxy für die Dauer des
   Restore.
5. Kopieren Sie das Artefakt nach `/data/backups` und prüfen Sie es dort erneut.

```sh
"$ENGINE" cp \
  "./<artifact-name>" \
  "$CONTAINER:/data/backups/<artifact-name>"
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" \
  artifact-verify --artifact '<artifact-name>' < "$PRIVATE_KEY_FILE"
```

Ein Backup einer neueren Anwendung, ein unbekanntes oder zu altes Schema, ein
falscher Schlüssel, eine beschädigte Datei oder fehlende Pflichtkonfiguration
bricht vor der Aktivierung ab.
Restore installiert oder aktualisiert das Anwendungsimage nicht.

## Leere Instanz wiederherstellen

Auf einer fachlich leeren Zielinstanz ist keine Ersetzungsfreigabe nötig:

```sh
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" \
  backup-restore --artifact '<artifact-name>' < "$PRIVATE_KEY_FILE"
```

Der Erfolg muss die Phasen `precheck`, `prepared_restore`, gegebenenfalls
`migration`, `postcheck` und `activation` enthalten.
Ältere unterstützte Schemastände werden nur im vorbereiteten Restore-Verzeichnis
mit den regulären Vorwärtsmigrationen aktualisiert.

## Bestehende Instanz ausdrücklich ersetzen

Ein nicht leeres Ziel wird ohne `--replace` mit Exit `29` vor jeder Ersetzung
abgewiesen.
Prüfen Sie Instanz, Artefakt und Wartungsfenster nochmals, bevor Sie die
vollständige Ersetzung ausdrücklich freigeben:

```sh
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" \
  backup-restore --artifact '<artifact-name>' --replace < "$PRIVATE_KEY_FILE"
```

Vor der Aktivierung entsteht unter derselben Empfängerkonfiguration ein
geschütztes `pre-restore`-Sicherheitsartefakt des bisherigen Standes.
Ein Aktivierungsfehler versucht, diesen Sicherheitsstand kontrolliert
zurückzuschieben.
Bewahren Sie das Sicherheitsartefakt, den ursprünglichen Backup-Digest und die
vollständige geheimnisfreie JSON-Antwort bis zum Abschluss der Abnahme auf.

## Restore abnehmen

```sh
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" doctor
curl -fsS http://127.0.0.1:8000/api/ready
```

Prüfen Sie zusätzlich über HTTPS mindestens eine reale Anmeldung mit Kennwort
und TOTP, die erwarteten Ausschusszuordnungen sowie stichprobenartig vorhandene
Dokumente.
Geben Sie den Reverse Proxy erst bei `doctor`-Status `ok`, Readiness HTTP `200`
und erfolgreicher fachlicher Stichprobe wieder frei.

Restore erhält Konten, Rollen, Passwort-Hashes, TOTP-Zustand, Kalenderfeeds,
Push-Registrierungen, Benachrichtigungen und Zustellhistorie.
Aktive Sessions, offene Einladungs- und Recovery-Vorgänge, Recovery-Codes und
technische Zustell-Claims werden absichtlich verworfen.
Der Bericht nennt eine fehlende Pflichtkonfiguration als `not_ready` und eine
fehlende optionale E-Mail- oder Web-Push-Konfiguration als `restricted`.

Die automatisierten Referenztests für Snapshot, Beschädigung, falschen
Schlüssel, leeren Restore, bestätigte Ersetzung, Migration und wiederhergestellte
TOTP-Anmeldung liegen im
[lokalen Admin- und Artefaktvertrag](https://github.com/lxndrp/lzug/blob/master/docs/developers/data-and-contracts.md#lokaler-admin-und-artefaktvertrag).
