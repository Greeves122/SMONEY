# Claude Code Workflow-Regeln

Diese Regeln gelten immer, wenn der Nutzer die Phrasen "bitte ändere dieses Feature" oder "füge dieses Feature ein" verwendet.

## Feature-Entwicklungs-Prozess
1. **Vorbereitung:** Bevor Änderungen vorgenommen werden, MUSS zwingend `git pull origin master` (oder dein Haupt-Branch-Name) ausgeführt werden.
2. **Analyse:** Überprüfe den aktuellen Code gründlich, um den Kontext der Anfrage zu verstehen.
3. **Umsetzung:** Implementiere das gewünschte Feature oder die Änderung.
4. **Abschluss:** Sobald die Änderung erfolgreich umgesetzt und (falls möglich) kurz getestet wurde, führe automatisch einen Git-Commit mit einer aussagekräftigen Nachricht durch und pushe die Änderungen sofort mit `git push`.

## Automatisierung
- Führe die Git-Befehle (`pull`, `add`, `commit`, `push`) selbstständig im Terminal aus, ohne auf eine separate Bestätigung für jeden Einzelschritt zu warten, sofern der Nutzer den oben genannten Trigger verwendet hat.

