# Bunter Offline-Kalender für Android

Eine native Android-Starterversion mit lokaler Terminspeicherung und Monats-Widget.

## Funktionen
- Monatsansicht mit Navigation zwischen Monaten
- Auswahl eines Tages und farbige Terminmarkierungen
- Termine hinzufügen und löschen
- Fünf Terminfarben
- Android-Startbildschirm-Widget mit Monatsübersicht
- Keine Internet-Berechtigung, keine Cloud und keine Konten
- Speicherung lokal in den App-Einstellungen

## Projekt öffnen und installieren
1. Android Studio installieren (aktuelle stabile Version).
2. Dieses Projekt entpacken und den Ordner `OfflineBunterKalender` in Android Studio öffnen.
3. Gradle-Synchronisierung abwarten.
4. Ein Android-Gerät per USB mit aktiviertem USB-Debugging verbinden oder einen Emulator starten.
5. In Android Studio auf **Run** klicken.

Für eine APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
Die APK liegt anschließend normalerweise unter `app/build/outputs/apk/debug/app-debug.apk`.

## Widget zum Startbildschirm hinzufügen
Nach der Installation auf dem Startbildschirm lange drücken → **Widgets** → **Bunter Offline-Kalender** → Widget auf den Startbildschirm ziehen.

## Hinweise
- Die Widget-Aktualisierung erfolgt beim Speichern oder Löschen von Terminen. Android aktualisiert Widgets zusätzlich beim Hinzufügen bzw. Aktualisieren.
- Diese erste Version speichert Termine ohne Synchronisierung. Erinnerungsbenachrichtigungen, wiederkehrende Termine und Datensicherung sind noch nicht enthalten.
- Das Projekt benötigt Android Studio/Android SDK zum Erzeugen einer installierbaren APK. Es wurde in dieser Umgebung nicht auf einem Gerät gebaut oder getestet.
