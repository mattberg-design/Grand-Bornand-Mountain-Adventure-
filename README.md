# Grand-Bornand-Mountain-Adventure-

## Manuelle Spielprüfung

Der GitHub-Actions-Workflow **Game checks** lässt sich jederzeit manuell starten:

1. Im Repository den Tab **Actions** öffnen.
2. **Game checks** auswählen und auf **Run workflow** klicken.

Der Workflow prüft Whitespace-Fehler, die JavaScript-Syntax, die Sprungknopf-Entfernung und die Zoom-/Verschiebesteuerung der Startkarte. Er wird nicht automatisch bei jedem Push gestartet.

## GitHub Pages manuell veröffentlichen

Der Workflow **Manual Pages deployment** baut und veröffentlicht die Website auf GitHub Pages:

1. Im Repository **Settings → Pages** öffnen und unter **Build and deployment → Source** einmalig **GitHub Actions** auswählen.
2. Den Tab **Actions** öffnen, **Manual Pages deployment** auswählen und **Run workflow** starten.

Die Veröffentlichung wird nur manuell gestartet; Änderungen an `main` lösen diesen Workflow nicht automatisch aus.
