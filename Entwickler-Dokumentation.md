# Einleitung

Diese Dokumentation richtet sich an Entwickler, die den Quellcode der Encryptor/Decryptor-Anwendung verstehen, erweitern oder warten möchten.

## Projektbeschreibung:
Das Programm implementiert eine einfache Zeichen-zu-Zahl-Substitutionsverschlüsselung. Jeder Buchstabe wird in eine vierstellige Zahl umgewandelt und in einer Datei gespeichert. Eine Umkehrtabelle erlaubt die Entschlüsselung.




# Code-Struktur

## Wichtige Dateien

Datei                  | Beschreibung
-----------------------| -------------------------------------------------------------------
encryptor.c            | Verschlüsselt Rechnung.txt mit Substitutionsmethode.
decryptor.c            | Entschlüsselt die Datei mit einer gespeicherten Umkehrtabelle.
rev_key.txt            | Speichert die Umkehrabbildung der Verschlüsselung.
substitution_table.txt | Enthält die erstellte Substitutionstabelle.
PayUp.txt              | Testdatei für Zahlungsaufforderung.




# Funktionale Beschreibung

## Encryptor (encryptor.c)
1. **Datei Rechnung.txt prüfen & sichern.**
2. **Substitutions-Tabelle generieren:**
* Jedes Zeichen (0–255) erhält eine Zufallszahl (0001–9999).
* Umkehrabbildung wird als rev_key.txt gespeichert.
3. **Datei verschlüsseln:**
* Jedes Zeichen wird ersetzt und gespeichert.
4. **Erstellt eine "Zahlungsaufforderung" (Test).**

## Decryptor (decryptor.c)
1. rev_key.txt laden.
2. Verschlüsselte Datei lesen.
3. Umkehrabbildung anwenden.
4. Rechnung.txt wiederherstellen.
5. Temporäre Dateien löschen.



# Wichtige Funktionen & Methoden
Funktion                      | Datei       | Beschreibung
------------------------------|-------------|-------------------------------------------
generate_substitution_table() | encryptor.c | Erstellt eine zufällige Zuordnung.
substitute_encrypt()          | encryptor.c | Ersetzt Zeichen durch vierstellige Codes.
save_substitution_table()     | encryptor.c | Speichert die Tabelle in einer Datei.
substitute_decrypt()          | decryptor.c | Wandelt Codes zurück in Zeichen.
delTrace()                    | decryptor.c | Löscht Spuren nach Entschlüsselung.

