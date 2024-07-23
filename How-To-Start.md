# SoundSpotter Projekt - How to Start

Willkommen im SoundSpotter-Projekt! 
Diese Anleitung hilft dir, das Projekt lokal auf deinem Rechner einzurichten und loszulegen.

[[_TOC_]]

## Schritte zur Einrichtung

### Schritt 1: Nötige Software installieren

- [Visual Studio Code (VS Code)](https://code.visualstudio.com/): Entwicklungsumgebung zum Coden
- [Expo Go](https://expo.dev/go): App auf deinem Handy, damit du sehen kannst, was in der Soundspotter-App verändert wird
- Simulator für iOS oder Android (optional, aber empfohlen)
- [Trello](https://trello.com/b/LkHvGS1W/street-music-app-scrum-board): Projektmanagementanwendung - Organisation der zu bearbeitenden Tickets

### Schritt 2: Bei Firebase anmelden

Melde dich bei [Firebase](https://firebase.google.com/) an, um Zugriff auf Authentifizierung, Speicher und Datenbank zu haben. Stelle sicher, dass du die notwendigen Berechtigungen für das Projekt hast.

### Schritt 3: Projekt von GitLab klonen und in VS Code öffnen

Klone das Repository auf deinem lokalen Rechner. Öffne dazu das Terminal und führe den folgenden Befehl aus:

```bash
git clone https://gitlab.bht-berlin.de/s86131/RBB_Street_Music_App.git
cd RBB_Street_Music_App
```

Öffnen das Projektverzeichnis in VS Code:

```bash
code .
```

### Schritt 4: Abhängigkeiten installieren

Stelle sicher, dass du Node.js und npm installiert hast. Installiere dann die benötigten Abhängigkeiten:

```bash
npm install
```

### Schritt 5: Projekt starten

Starte das Projekt mit dem folgenden Befehl:

```bash
npm start
```

Nachdem das Projekt gestartet wurde, kannst du entweder die Expo-App auf deinem Smartphone nutzen und den angezeigten QR-Code scannen, der dann in der Console erscheint. Falls du einen Simulator heruntergeladen hast, kannst du auch einfach die folgenden Befehle nutzen:

```bash
i - für iOS 
a - für Android  
```

Siehe Screenshot: 

![NPM Start](https://github.com/user-attachments/assets/33bc70d0-4e03-49c5-ad9d-ad9603e9420e)

### Schritt 6: Coden

Nun kannst du die Tickets, welche in Trello bereitstehen, bearbeiten. Weise dir bitte immer selbst ein Ticket zu. Danach kannst du mit dem Coden beginnen. Das Gute an Expo ist, dass jede Änderung direkt auf deinem Gerät/Simulator angezeigt wird.

### Schritt 7: Änderungen überprüfen

Überprüfe, ob Regeln in der Datenbank hinzugefügt oder geändert werden müssen. Dies kann notwendig sein, um sicherzustellen, dass die App korrekt funktioniert und den aktuellen Anforderungen entspricht.

### Schritt 8: Änderungen pushen

Wenn du Änderungen vorgenommen hast und diese in das Repository pushen möchten, verwenden die folgenden Git-Befehle:

```bash
git add .
git commit -m "Ihre Nachricht"
git push origin main
```

### Schritt 9: Tests für Änderungen schreiben und durchführen

Führe Tests mit Jest durch, um sicherzustellen, dass alles korrekt funktioniert:

```bash
npm test
```

### Schritt 10: In der App selbst testen

Teste die App gründlich, indem du verschiedene Use Cases ausprobierst. Verwende die Expo Go App oder einen Simulator, um die App auf deinem Gerät zu testen.

## Hinweise zur Entwicklung

- Verwenden bitte immer `expo` für die Entwicklung und das Testen.
- Achten darauf, dass du dich an die Projektkonventionen hältst.
- Bei Fragen oder Problemen wenden dich gerne an das Team oder schaue in die Projektdokumentation.

---

Diese Anleitung soll dir helfen, schnell und effizient in das Projekt einzusteigen. Bei Fragen oder Problemen zögere nicht, Unterstützung zu suchen. Viel Erfolg bei der Arbeit an SoundSpotter!