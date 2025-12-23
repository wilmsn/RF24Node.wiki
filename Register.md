# Register des Nodes
In jeden Node sind Register definiert, die folgende Aufgaben haben:
* Durch ihren Inhalt die Funktion des Nodes steuern
* Informationen liefern
* Aktionen veranlassen

Eine Übersicht der Register:
| Registernummer | Zugriff | Beschreibung des Registers |
| -------------- | ------- | -------------------------- |
| 80 | w | Einmalige Korrektur der Schlafzeit. Nachdem diese Korrektur angewendet wurde wird das Register gelöscht. Das Register ist nicht lesbar und wird nicht übertragen. Wertebereich: -1000 bis 1000 |
| 81 | w | Datentransferregister. Schreiben eines beliebigen Wertes startet den Registertransfer. Das Register ist nicht lesbar und wird nicht übertragen |
| 82 | w | Pingtestregister. Schreiben eines beliebigen Wertes startet den Pingtest. Das Register ist nicht lesbar und wird nicht übertragen |
| 83 | w | Resetregister. Schreiben eines beliebigen Wertes setzt alle Register in Node auf Defaultwerte zurück. Das Register ist nicht lesbar und wird nicht übertragen |
| 95 | r/w | Nur bei Displays: Kontrast. |
| 96 | r/w | Nur bei Displays: Helligkeit. |
| 110 | r/w | Spannungsfaktor. Die interne betriebsspannung des Nodes wird wie folgt berechnet: U = Umess * factor + offset |
| 111 | r/w | Spannungsoffset. Die interne betriebsspannung des Nodes wird wie folgt berechnet: U = Umess * factor + offset |
| 112 | r/w | Low Voltage Level. Fällt die Betriebsspannung auf oder unter diesen Level geht der Node in den Energiesparmodus |
| 113 | r/w | Schlafzeit im Energiesparmodus. Wertebereich: 10 ... 32400; Default: 900 |
| 114 | r/w | Schlafzeit im Normalmodus. Wertebereich: 10 ... 32400; Default: 300 |
| 115 | r/w | Schlafzeitjustierung. Das der Node nur über den ungenauen RC Generator läuft kann hier die Schlafzeit feinjustiert werden. Kleinerer Wert ist kürzere Schlafzeit. Wertebereich: 500 ... 2000; Default: 1000 |

