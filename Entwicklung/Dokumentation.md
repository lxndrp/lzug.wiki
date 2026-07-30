# Dokumentation

Das Wiki ist die öffentliche redaktionelle Handbuchoberfläche für Fachlichkeit,
Nutzung, lokale Administration und Entwicklung. Es verwendet stabile
Dateinamen, normale Markdown-Links und keine Gollum-Sondersyntax.

Das Hauptrepository bleibt kanonisch für ADRs, OpenAPI, Schema und technische
Modelle. `task docs` bleibt als technischer Referenz- und Validierungsbuild
erhalten; generierte Python-, TypeDoc-, OpenAPI- und Schema-Ausgaben werden
nicht ins Wiki kopiert.

Wiki-Änderungen werden in diesem separaten Repository reviewt. Erst der
Default-Branch ist öffentlich.
