# Architektur

Der aktuelle Prototyp besteht aus einem Python-Backend, einer Angular-
Oberfläche und einer lokalen SQLite-Datenbank. Die Oberfläche verwendet die
REST-nahe API; das Backend validiert fachliche Regeln und persistiert den
Anwendungsstand.

Der verbindliche OpenAPI-Vertrag, das Datenbankschema, Migrationen, technische
Domänenmodelle und die Implementierung bleiben im
[Hauptrepository](https://github.com/lxndrp/lzug/tree/master/backend).

Es gibt derzeit keine produktive Authentifizierung und keine produktive
Betriebsarchitektur.
