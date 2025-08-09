# Arduino HID-Tastaturemulation – Analyse (Variante mit temporärem Ordner)

> **Hinweis:**  
> Der folgende Sketch ist ein Beispiel für ein HID-Keyboard-Skript, das automatisierte Tastatureingaben auf einem verbundenen Rechner ausführt.  
> Die hier enthaltenen Befehle können in realen Szenarien missbraucht werden (z. B. Herunterladen und Ausführen externer Dateien).  
> **Nicht auf fremden Systemen oder ohne ausdrückliche Erlaubnis ausführen!**  
> Diese README dient ausschließlich der technischen Analyse zu Bildungszwecken.

## Zweck des Codes

Der Sketch nutzt die Arduino-Bibliothek `Keyboard.h`, um ein Board mit ATmega32U4 (z. B. Arduino Leonardo, Micro) als USB-Tastatur zu betreiben.  
Nach der Initialisierung gibt der Arduino eine fest programmierte Abfolge von Tastatureingaben und Befehlen in einer Windows-Eingabeaufforderung ein.

## Ablaufübersicht

1. **Start-Check über Hardware-Schalter**  
   - Pin 3 ist als Eingang mit internem Pull-Up konfiguriert.  
   - Wenn Pin 3 beim Start LOW ist (z. B. durch Verbindung mit GND), wird das Programm in einer Endlosschleife angehalten.

2. **Initialisierung**  
   - `Keyboard.begin()` aktiviert die HID-Funktionalität.  
   - 800 ms Wartezeit, um sicherzustellen, dass das Betriebssystem bereit ist.

3. **Öffnen des Windows-"Ausführen"-Dialogs**  
   - Es wird `Win + R` gesendet.  
   - Der Befehl `cmd` wird eingegeben und mit Enter gestartet.

4. **Anpassen der Eingabeaufforderung**  
   - Setzen von Titel, Fenstergröße und Prompt mittels `Keyboard.print()`.

5. **Erstellen und Wechseln in temporären Ordner**  
   - `mkdir tmp` und `cd tmp` werden ausgeführt, um Arbeitsverzeichnis vorzubereiten.

6. **Herunterladen einer Datei per `curl`**  
   - Eine URL wird zeichenweise eingegeben.  
   - Die heruntergeladene Datei wird unter `run.vbs` gespeichert.

7. **Ausführen der heruntergeladenen Datei**  
   - `run.vbs` wird gestartet.  
   - Danach `exit` zum Beenden der Eingabeaufforderung.

8. **Zusätzlicher Exit-Befehl**  
   - Ein weiterer `exit` wird ausgeführt, vermutlich zur Sicherheit, falls mehrere Fenster geöffnet sind.

## Technische Details

- **Bibliothek:** [`Keyboard.h`](https://www.arduino.cc/reference/en/language/functions/usb/keyboard/keyboardbegin/)  
- **Hardware:** HID-fähige Arduino-Boards (ATmega32U4-basiert)  
- **Pin 3:** Start-/Stop-Kontakt, LOW = Ausführung blockieren  
- **Funktion `typeKey(int key)`:** Drückt eine einzelne Taste mit kurzer Verzögerung  
- **`loop()`** ist leer, da der Ablauf einmalig im `setup()` stattfindet.

## Sicherheitshinweis

Das Skript führt automatisierte Systemeingriffe durch, darunter das Herunterladen und Ausführen einer externen Datei.  
Der Einsatz außerhalb einer isolierten Testumgebung oder ohne Genehmigung kann rechtliche und sicherheitsrelevante Konsequenzen haben.  
Nutze dieses Beispiel ausschließlich, um das Verhalten von HID-Keyboard-Skripten zu analysieren.

---

**Lizenz:** Analyse- und Lernzwecke, kein praktischer Einsatz.
