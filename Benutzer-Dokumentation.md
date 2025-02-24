# **Einleitung**
Unser Projekt dient dazu, eine bestimmte Datei zu verschlüsseln und zu entschlüsseln. Dabei wird jedes Zeichen durch Zahlen ersetzt und anschließend in einer Datei gespeichert, damit man die Zeichen später wieder entschlüsseln kann. Dies ermöglicht eine einfache und effektive Methode zur sicheren Speicherung und Wiederherstellung von Daten.

# **Installation**

```
git clone https://github.com/PotOfGreed69/ZeroDayZRansom.git
```

Dann entweder lokal komplieren, oder aber wenn kein Compiler vorhanden ist, auf 

```
https://github.com/PotOfGreed69/ZeroDayZRansomFor
```

die .exe runterladen.   


# **Anleitung zur Nutzung**

## **1. Voraussetzungen**

Sie benötigen die Dateien `encryptor.c, decryptor.c` und eine zu verschlüsselnde Datei (z. B. `Rechnung.txt`).
Außerdem benötigen sie einen C-Compiler damit sie die Dateien ausführen können.

## **2. Verschlüsselung**

Speichern Sie die zu verschlüsselnde Datei im gleichen Verzeichnis wie das Programm.

Führen Sie die Datei `encryotor.c` mit einem Compiler aus 

Die Datei `Rechnung.txt` wird nun verschlüsselt und gespeichert.

Die Datei `rev_key.txt` speichert den Entschlüsselungscode.

## **3. Entschlüsselung**

Stellen Sie sicher, dass `rev_key.txt` vorhanden ist.

Führen Sie die Datei `decryptor.c` mit einem Compiler aus:

Die Datei `Rechnung.txt` wird wiederhergestellt.
Und alle anderen erstellten Dateien werden gelöscht.

Wenn sie die Datei `rev_key.txt` gelöscht haben ist auch keine Entschlüsselung mehr möglich.