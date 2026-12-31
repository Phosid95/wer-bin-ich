# wer-bin-ich

# Wer steckt dahinter?

Ein eigenes, privates „Wer bin ich?“-Partyspiel für 2–12 Personen. Ohne Framework, Build-Schritt oder npm-Abhängigkeiten: HTML, CSS, JavaScript und Supabase als Backend. Die Gestaltung ist eigenständig und verwendet keine Assets aus anderen Shows.

## 1. Sofort ansehen (Demo)

Öffne `docs/index.html` in einem aktuellen Browser und klicke **Demo ohne Anmeldung ansehen**. Die Demo zeigt fiktive Spieler und funktioniert rein lokal, ohne Registrierung oder Backend. Als Spielleitung kannst du die laufende Runde steuern, in die Lobby zurückkehren, Begriffe vergeben und erneut starten. Für Webcam, Mikrofon und echte Mitspieler ist die Einrichtung unten erforderlich.

Alternativ lokal über HTTP starten:

```bash
cd docs
python -m http.server 8000
```

Danach <http://localhost:8000> öffnen. Lokaler Rechner/localhost und HTTPS sind sichere Kontexte für Kamera und Mikrofon.

## 2. Supabase einrichten

1. Gehe auf <https://supabase.com/> und erstelle ein Projekt. Warte, bis die Datenbank bereit ist.
2. Öffne den **SQL Editor**, erstelle eine neue Query und füge den kompletten Inhalt von `schema.sql` ein. Klicke **Run**. Dadurch werden die privaten Tabellen und die einzige Spiel-API angelegt. Bei einem Fehler nichts teilweise erneut ausführen, sondern zuerst den Fehler prüfen.
3. Öffne **Authentication** und die allgemeinen Anmeldeeinstellungen. Deaktiviere **Allow new users to sign up** und **Allow anonymous sign-ins**. Lass E-Mail/Passwort als Authentifizierungsmethode aktiviert. Damit kann sich niemand selbst registrieren.
4. Öffne **Authentication → Users → Add user → Create new user**. Erstelle für dich und jeden Freund ein separates Konto mit E-Mail-Adresse und einem starken, individuellen Passwort. Bestätige das Konto beim Anlegen (Auto Confirm User), damit die Passwortanmeldung direkt möglich ist. Übermittle Passwörter persönlich über einen sicheren Kanal. Nicht in GitHub speichern.
5. Kopiere in Supabase aus dem Connect-Dialog bzw. den API-Einstellungen die **Project URL** sowie den **Publishable key** (`sb_publishable_...`). Auch der ältere öffentliche `anon`-Key ist kompatibel. Trage beide in `docs/config.js` ein:

```js
window.WBI_CONFIG = {
  supabaseUrl: "https://DEIN-PROJEKT.supabase.co",
  publishableKey: "sb_publishable_DEIN_OEFFENTLICHER_KEY",
  iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
};
```

**Wichtig:** Niemals einen `sb_secret_...`- oder `service_role`-Key in der Website, im Repository oder im Browser benutzen. Nur den öffentlichen Publishable/anon-Key. Prüfe, dass die beiden Registrierungseinstellungen deaktiviert sind, bevor du die Seite veröffentlichst. Bereits bestehende Konten können sich natürlich weiterhin anmelden.

Offizielle Dokumentation:
- [Auth-Einstellungen](https://supabase.com/docs/guides/auth/general-configuration)
- [Benutzerverwaltung](https://supabase.com/docs/guides/auth/users)
- [API-Keys](https://supabase.com/docs/guides/getting-started/api-keys)
- [Datensicherheit](https://supabase.com/docs/guides/database/secure-data)

## 3. GitHub Pages veröffentlichen

### Mit der Weboberfläche

1. Ein neues GitHub-Repository anlegen, z. B. `wer-bin-ich`.
2. Alle Dateien **aus dem entpackten Projektordner** in den Repository-Stamm hochladen. Achte insbesondere darauf, dass der Ordner `docs` vollständig vorliegt und die angepasste `config.js` enthalten ist.
3. In **Settings → Pages**, unter **Build and deployment**, Source auf **Deploy from a branch** stellen.
4. Branch `main` und Ordner `/docs` auswählen, **Save**.
5. Warte auf die Veröffentlichung. Die Adresse lautet typischerweise `https://DEIN-NAME.github.io/wer-bin-ich/`. Verwende HTTPS.

Die Website-Dateien sind bei einem öffentlichen Repository einsehbar. Das ist beabsichtigt: Die Spiellogik und Spieldaten sind durch die Supabase-Anmeldung und die serverseitigen Mitgliedschaftsprüfungen geschützt. Auch bei einer privaten GitHub-Repository-Einstellung ist die veröffentlichte Pages-Website je nach Tarif und Einstellungen nicht automatisch privat; wer die URL kennt, kann das **Loginformular** sehen, aber keinen Spielraum ohne erlaubtes Konto betreten. Die DEMO ist lokal und öffentlich sichtbar, enthält keine echten Spielerdaten.

[Offizielle GitHub-Pages-Anleitung](https://docs.github.com/de/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

### Alternativ mit Git

```bash
git init
git add .
git commit -m "Privates Partyspiel"
git branch -M main
git remote add origin https://github.com/DEIN-NAME/wer-bin-ich.git
git push -u origin main
```

Dann Pages wie oben konfigurieren. Die App hat kein separates Build-System.

## 4. Spielen

1. Jeder meldet sich mit seinem persönlichen Konto an.
2. Eine Person erstellt einen Raum und wird automatisch Spielleitung. Alle anderen geben den achtstelligen Raumcode und ihren Spielernamen ein.
3. **Begriffe vergeben:** Die Spielleitung startet die Begriffsphase. Jeder Spieler bekommt einen anderen Spieler der Reihe nach zugewiesen und erfindet für ihn einen Begriff. Dadurch bekommt jeder genau einen Begriff. Du kannst deinen abgegebenen Begriff noch ändern, bis das Spiel startet.
4. Sind alle fertig, startet die Spielleitung. Zufällig beginnt eine Person. Alle anderen Begriffe sind sichtbar, nur der eigene bleibt verborgen (auch in der serverseitigen API-Antwort).
5. Der aktive Spieler fragt mündlich oder per Texteingabe. Die Spielleitung bewertet **Ja** (gleiche Person fragt weiter), **Nein** (nächste nicht gelöste Person), **Richtig geraten** (Aufdecken und Rang vergeben) oder **Zug überspringen**.
6. Das Spiel endet, wenn alle geraten haben. Die Spielleitung kann die Runde zurücksetzen oder den Raum schließen (Spielstand wird gelöscht). Die Lobby erlaubt es, Spieler zu entfernen.
7. Bei einem versehentlichen Neuladen: erneut anmelden, falls nötig, und unter „Deine Räume“ den Raum öffnen. Eine laufende Runde erlaubt keinen neuen Beitritt; bereits eingetragene Spieler können wieder öffnen.

Eine Person sollte ihr Konto gleichzeitig nur in einem Browser-Tab für diesen Raum verwenden. Für durchgängige Moderation sollte die Spielleitung anwesend bleiben; ein automatischer Moderatorwechsel ist nicht implementiert.

### Webcam & Mikrofon

- Jede Person klickt **Kamera & Mikro aktivieren** und erteilt dem Browser die Berechtigungen (oder **Nur zuhören**, um ohne eigene Geräte mitzumachen). Alle Teilnehmer an der Videoverbindung können sich gegenseitig hören bzw. sehen. Die App speichert keine Video- oder Audiodaten.
- Die Verbindungen laufen direkt per WebRTC (Mesh). Supabase vermittelt ausschließlich Verbindungssignale. Der konfigurierte STUN-Server hilft bei der Verbindungsherstellung; ein öffentlicher IP-Adressenaustausch zwischen beteiligten Peers ist technisch möglich.
- **Einschränkung:** Manche NATs, Firewalls oder Mobilfunknetze verhindern direkte Verbindungen. Ohne TURN-Server gibt es dann kein Bild/Ton. Du kannst die reine Spielfunktion trotzdem benutzen und parallel einen Discord-/Jitsi-/Teams-Anruf nutzen. Für eine robuste Produktion empfiehlt sich ein TURN-Dienst mit kurzlebigen, serverseitig ausgestellten Zugangsdaten (nicht Bestandteil dieses Projekts). Keine dauerhaften privaten TURN-Passwörter in den öffentlichen Browsercode schreiben.
- Mit 6–12 Personen können mehrere gleichzeitig laufende Video-Streams hohe Upload-Bandbreite und CPU erfordern. Kamera ausschalten oder Audio-/Textspiel nutzen, wenn es stockt.
- Wenn ein Video hängenbleibt, „Video verlassen“ und erneut aktivieren. Wenn der Browser die Audiowiedergabe blockiert, die Videokachel anklicken und Wiedergabe starten.

## 5. Architektur und Datenschutz

```
docs/
  index.html       Struktur
  style.css        Responsives dunkles Design
  config.js        Öffentliche Backend-Konfiguration
  app.js           Anmeldung, Spieloberfläche, Demo, WebRTC
  .nojekyll        Statische Pages-Auslieferung
schema.sql         Tabellen und geschützte Spiel-API
README.md          Diese Anleitung
tests/demo.test.cjs Abhängigkeitfreier Demo-Logiktest (Node.js)
```

- Supabase Auth stellt Web-Tokens aus. Passwörter werden nicht in der App gespeichert. Der aktuelle Sitzungstoken liegt in sessionStorage (pro Tab) und wird bei Bedarf erneuert.
- Tabellen liegen im nicht öffentlichen Schema `wbi`: kein direkter Zugriff für die Browser-Rollen, Row Level Security ist aktiviert. Nur authentifizierte Benutzer dürfen `public.wbi_action` ausführen. Die Funktion prüft Benutzer, Mitgliedschaft, Spielphase und Host-Berechtigung. Verdeckte Begriffe anderer Räume bzw. der eigene ungelöste Begriff werden nicht ausgegeben.
- Die öffentliche API ist bewusst auf eine Funktion beschränkt; alle Spielstandänderungen eines Raums werden per Datenbank-Zeilensperre serialisiert.
- Der Spielstand wird etwa alle 1,5 Sekunden synchronisiert. Je nach Datenverkehr und Supabase-Tarif können Kosten/Quoten anfallen; für einen kleinen privaten Freundeskreis konzipiert.
- Die hinterlegten Begriffe, Anzeigenamen, Rollen und Spielstände werden in Supabase gespeichert, bis der Raum geschlossen wird. Einzelne Auth-Benutzer löschst du über die Supabase-Benutzerverwaltung. Beim Löschen eines Hosts werden seine Räume mitgelöscht. Das Backend kann den Spielstand einsehen; dies ist keine Ende-zu-Ende-Verschlüsselung für Spielbegriffe.
- Die Demo benötigt keinerlei Backend und ist ausdrücklich **kein** geschützter Multiplayer-Raum.

### Prüfen vor dem ersten echten Abend

1. Login mit einem erlaubten Konto muss funktionieren; Selbstregistrierung muss gesperrt sein.
2. Zwei getrennte Browserprofile mit zwei Konten benutzen. Raum erstellen, Code teilen, beide Begriffe eingeben, starten. Jeder sieht den eigenen Begriff **nicht**, aber den des anderen.
3. Von einem dritten, nicht beigetretenen Konto die Raum-API testen: ohne Mitgliedschaft muss `state` abgewiesen werden. Nicht-Host darf `judge`, `start`, `reset` und `close` nicht ausführen.
4. Teste beide Kameras und Mikrofone in euren tatsächlichen Netzwerken. Bei Problemen nutze vorerst einen externen Sprach-/Videoanruf.
5. Spielleiter schließt Test-Raum und überprüft, dass dieser nicht mehr aufrufbar ist.

**Entwicklungsstand:** Die lokale Demo- und Spielzustandslogik wurde automatisiert mit Node.js und simulierten DOM-Operationen geprüft (`node tests/demo.test.cjs`). JavaScript-Syntax ist geprüft. Ein vollständiger echter Browsertest war in der Erstellungsumgebung nicht möglich. Für die echte Anmeldung, SQL-Ausführung, Mehrspieler-Synchronisation und P2P-Videos muss das Projekt noch mit deiner Supabase-Instanz verbunden und Ende-zu-Ende getestet werden. Kein Supabase- oder GitHub-Konto wurde angelegt und keine Website veröffentlicht.
