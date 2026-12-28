# Sicherheit

## Schwachstelle melden

Bitte kein öffentliches Issue mit Einzelheiten. Gibt es im Repository unter **Security** den Knopf **Report a vulnerability**,
nutze ihn. Sonst reicht ein Issue ohne Details mit der Bitte um Kontakt.

Unterstützt wird der aktuelle Stand von `main`.

## Betrieb


- Die Webapp hat **keine Anmeldung**. Wer die Adresse erreicht, sieht und ändert alle Daten, auch Absender- und Bankdaten der Angebote.
  Nur im internen Netz betreiben oder hinter einen Reverse Proxy mit Anmeldung und HTTPS stellen.
- Die Daten liegen unverschlüsselt: Webapp `data/calculator.db`, Windows-App `%APPDATA%\de.powerscripting.printcalculator\data.json`.
- Der Windows-Installer ist nicht signiert. Nur aus den [Releases](https://github.com/Qu3ntyn83/3D-Print-Calculator/releases) dieses Repositorys laden.
