### Teilnehmer:
* Morten Haase
* Eric Daiber
* Colin Dietschmann

### Beschreibung der Aufgabenstellung:
Plan ist eine Ransomware, welche eine gezielte Textdatei, in unserem Fall „Rechnung.txt“ mithilfe einer zufallsgenerierten Substitutionstabelle verschlüsselt und eine Zahlungsaufforderung auf der Opfermaschiene hinterlässt. Zwecks der Transparenz werden ebenfalls die Substitutionstabelle sowie ein Backup der „Rechnung.txt“ zur Einsicht ausgegeben. Mithilfe eines Decryptors, der ebenfalls von uns entworfen wurde, kann dann die verschlüsselte Datei mithilfe des abgespeicherten Schlüssels wieder entschlüsselt werden.

### Beschreibung der Funktionsweise aus Anwendersicht:
Das Opfer bekommt die Encryptordatei z.B. über Mail oder (Bad-)USB-Stick auf den Rechner geladen. Unwissend seiner tatsächlichen Eigenschaften (und getäuscht durch Social Engineering) führt das Opfer die Datei aus, welche eine Konsole mit unserem Banner öffnet und Bescheid gibt, dass die gesuchte Zieldatei „Rechnung.txt“ verschlüsselt wurde. Voll Panik bezahlt das Opfer die vergleichsweise günstige geforderte Summe, woraufhin ihm der Decryptor gegeben wird um die Datei wieder zu entschlüsseln.

### Liste des Funktionsumfangs:
* Substitutionsverschlüsselung, die zufällig generiert wird
* Verschlüsselt beliebige Textdatei (bei uns „Rechnung.txt“)
* Entschlüsseln mithilfe vom Decryptor, um Daten wieder klar anzuzeigen
* Aus Anwendersicht wie eine .exe behandelt, d.h. relativ einfach verteilbar und ausführbar
* Programm ist kompatibel auf Windows

### Angestrebte Lösung aus technischer Sicht:
1. **Erzeugung der Substitutionstabelle und Verschlüsselung**:
   - Erzeugt eine zufällige Substitutionstabelle, bei der 4-stellige Werte den jeweiligen Zeichen zugeordnet werden
   - Liest die „Rechnung.txt“ aus
   - Text wird mit den 4-stelligen Werten aus der erstellten Substitutionstabelle verschlüsselt und als neue „Rechnung.txt“ gespeichert
   - Speichert eine Umkehrtabelle als „rev_key.txt“, um dann später den verschlüsselten Text mit dem Decryptor entschlüsseln zu können
   - Decryptor nutzt die Umkehrtabelle „rev_key.txt“, um die verschlüsselte „Rechnung.txt“ zu entschlüsseln
   - Neue entschlüsselte „Rechnung.txt“ wird gespeichert


### Technische Umsetzung:
   - **Programmiert in der Sprache C in Visual Studio Code (Insider)**
     - Wir nutzen den Compiler `gcc.exe` über MinGW
     - Wir nutzen für den Encryptor die Bibliotheken:
       ```c
       #include <stdio.h>
       #include <wchar.h>
       #include <locale.h>
       #include <unistd.h>
       #include <stdlib.h>
       #include <string.h>
       #include <time.h>
       ```
     - Für den Decryptor:
       ```c
       #include <stdio.h>
       #include <stdlib.h>
       #include <string.h>
       #include <unistd.h>
       ```
     - Für die Verschlüsselung nutzen wir einen Algorithmus, der jedem eingelesenen Zeichen einen vierstelligen Zahlencode, der in der Substitutionstabelle steht, zuweist, so lange, bis alle Zeichen geändert sind.