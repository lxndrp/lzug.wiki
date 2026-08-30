# Verantwortung, Grenzen und Support

Der Betrieb einer eigenen lzug-Instanz überträgt keine Betriebs-, Datenschutz-
oder Supportverantwortung auf eine IHK oder die Maintainer.
Diese Seite ist eine technische Orientierung und keine Rechtsberatung.

## Betreiber- und Datenschutzverantwortung

Die verantwortliche Organisation muss insbesondere selbst klären und umsetzen:

- datenschutzrechtliche Rollen, Rechtsgrundlage, Informationspflichten und
  gegebenenfalls Auftragsverarbeitung;
- zulässigen Personen- und Ausschusskreis sowie Vergabe, regelmäßige Prüfung
  und Entzug fachlicher und technischer Rechte;
- TLS, Reverse Proxy, Host-Härtung, Engine-Zugriff, Sicherheitsupdates und
  Schutz des persistenten Volumes;
- Aufbewahrungs-, Lösch- und Auskunftsverfahren für Fachdaten, Dokumente,
  Benachrichtigungen, Exporte und technische Nachweise;
- Backupplan, Wiederherstellungstests, getrennte Aufbewahrung des privaten
  Empfängerschlüssels, Rotation und sichere Löschung externer Kopien;
- Verträge und Konfiguration für SMTP, Web Push und weitere externe Provider;
- datensparsame Diagnose und die Entfernung realer personenbezogener Daten und
  Secrets aus Supportmeldungen.

Ein vollständiges Backup enthält personenbezogene Fachdaten, Dokumente,
Konten, Passwort-Hashes, TOTP-Secrets und den anwendungseigenen
Authentifizierungsschlüssel in verschlüsselter Form.
Ein Vollexport enthält fachliche Daten und Dokumente, aber keine
Authentifizierungs-, Sitzungs- oder Betriebsgeheimnisse.
Beide Artefakte benötigen einen eigenen zulässigen Zweck, Zugriffsschutz,
Aufbewahrungszeitraum und Löschweg.

Die öffentliche Demo und das Repository verwenden ausschließlich synthetische
Daten.
Übertragen Sie niemals reale Ausschussdaten in Demo-, Test- oder
Supportsysteme.

## Bekannte Grenzen von `v0.6.0`

- `lzug` bleibt ein nicht produktreifer Quellcode-Prototyp ohne Verfügbarkeits-
  oder Support-SLA.
- Die Referenz ist eine einzelne Instanz mit SQLite und lokalem `/data`-Volume;
  Hochverfügbarkeit, Multi-Node-Betrieb, Kubernetes und eine zentrale
  Mandantenflotte sind nicht enthalten.
- Das Image terminiert kein TLS und verwaltet keinen Reverse Proxy, DNS oder
  Zertifikatslebenszyklus.
- Backupplanung, Rotation, Offsite-Übertragung und Schlüsselverwaltung sind
  nicht automatisiert.
- `v0.6.0` erzeugt keine X25519-Empfängerschlüssel über `lzug-admin`.
- Restore unterstützt nur den dokumentierten Vorwärtspfad auf gleiche oder
  neuere kompatible Schemastände; es gibt keine Datenbank-Downgrade-Migration.
- `rollback` ist nur eine nicht mutierende Kompatibilitätsfreigabe für ein
  älteres Release und verändert weder Schema noch Fachdaten.
- `v0.5.0` und ältere Releases enthalten den Lifecycle-Befehl nicht und sind
  daher kein CLI-Rollbackziel.
- Ein Vollexport kann nicht als Backup wiederhergestellt werden.
- Passkeys und OIDC sind nicht Bestandteil der Authentifizierungsbaseline;
  vorhanden sind lokale Kennwort-/TOTP-Authentifizierung und Recovery-Codes.
- Betreiberkonten verleihen keine fachliche Ausschussrolle.
- Es gibt keine validierte Kapazitäts- oder Performancezusage für reale
  Datenmengen.

## Technische Diagnose

Führen Sie vor einer Meldung aus:

```sh
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" status
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" config
./lzug-admin --engine "$ENGINE" --container "$CONTAINER" doctor
"$ENGINE" compose -f compose.yaml ps
```

Eine Fehlermeldung sollte Release-Version, CLI-Build-Metadaten, Engine und
Version, Betriebssystem/Architektur, betroffenen Schritt, Exit-Code und die
geheimnisfreie JSON-Fehlerklasse enthalten.
Fügen Sie nur die zur Reproduktion nötigen, bereinigten Logzeilen bei.
Senden Sie keine Datenbank, Dokumente, Artefakte, Schlüssel, Tokens,
Zugangsdaten, E-Mail-Adressen oder sonstigen personenbezogenen Inhalte.

## Supportwege

- Reproduzierbare Fehler und Verbesserungen:
  [GitHub-Issuevorlagen](https://github.com/lxndrp/lzug/issues/new/choose)
- Bereits bekannte Fehler und Grenzen:
  [offene Issues](https://github.com/lxndrp/lzug/issues)
- Veröffentlichte Versionen und Assets:
  [GitHub Releases](https://github.com/lxndrp/lzug/releases)
- Vertrauliche Sicherheitsmeldung, niemals als öffentliches Issue:
  [Private Vulnerability Reporting](https://github.com/lxndrp/lzug/security/advisories/new)
- Unterstützte Sicherheitsstände und Meldeinhalt:
  [SECURITY.md](https://github.com/lxndrp/lzug/blob/master/SECURITY.md)

Es gibt keine zugesicherte Reaktions- oder Behebungsfrist, individuelle
Einrichtungsleistung oder fachliche Beratung durch eine IHK.
