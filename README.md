# Dicio Home Edition 4.2.1

Inoffizieller Fork von [Dicio Android 4.2](https://github.com/DicioTeam/dicio-android/tree/v4.2), lizenziert unter GPL-3.0.

Die Android-App verwendet die Application-ID `org.stypox.dicio.home`. Die Original-App kann installiert bleiben.

## Fehler beim Aktivierungswort

Der gemeldete Pfad `/data/user/0/org.stypox.dicio/files/openWakeWord/userwake.tflite` gehört zur **Original-App**. Dort liegt eine ungültige TFLite-Datei. In der Original-App unter **Einstellungen → Benutzerdefiniertes Weckwort löschen** entfernen und anschließend das Standardmodell laden. Dicio Home Edition speichert ihre Modelle getrennt unter `org.stypox.dicio.home`.

## Build

Der vollständige Quellcode basiert auf Dicio `v4.2`. JDK 21, zusätzlich JDK 17 für `dicio-numbers`, Android SDK 36 und Build Tools 35/36 sind erforderlich. Der Buildbefehl lautet `./gradlew -Porg.gradle.java.installations.paths=/pfad/zum/jdk17 :app:assembleDebug :app:testDebugUnitTest`.

Die fertige APK-Version 4.2.1 wurde lokal mit 33 erfolgreichen Unit-Tests geprüft. Ein Test auf einem Redmi Note 9 Pro steht aus. Die Google-Home-Integration ist in der APK deaktiviert, weil das offizielle SDK eine Anmeldung und weitere Konfiguration verlangt.

Quellcode und APK werden hier ergänzt, sobald der Upload abgeschlossen ist.
