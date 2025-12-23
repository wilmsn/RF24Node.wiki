Zur Übermittlung der Messdaten wird ein spezielles Zahlenformat (Datenformat, Transportwert) verwendet. Dafür gibt es folgende Gründe:
* Einheitlichkeit: Jede Zahl, egal ob float oder Integer hat 32 bit
* Genauigkeit: Alle Werte stammen von Sensoren, die in der Regel eine Genauigkeit in der Größe von einigen Prozent haben. Es gibt keinen Grund warum das Zahlenformat eine höhere Genauigkeit haben muss.
* Universelle Übertragung: Im Zahlenformat ist auch der Sensorkanal enthalten.

Beschreibung des verwendeten Zahlenformates zur Übertragung (TransportWert)

Es handelt sich um ein 32 Bit unsigned Integer Format.

Der Sensorwert wird mit einer Genauigkeit von 17 Bit (131072 max, genutzt 100000 = 5 Stellen = 0,01 Promille) gespeichert.

Zahlenformat X * 10^Y

Format des Transportwertes

Bitreihenfolge: Bit 1 (MSB) ... Bit 32 (LSB)
 
1) FLOAT
```
Bit 1..2:    Verwendetes Zahlenformat (0b00)
Bit 3..9:    Sensornummer (1..127)
Bit 10:      Vorzeichen (0=positiv; 1=negativ)
Bit 11:      Vorzeichen Exponent (0=10^X; 1=10^-X)
Bit 12..15   Exponent (0..15)
Bit 16..32   Mantisse (0..100000)
```
 
2) INTEGER
```
Bit 1..2:    Verwendetes Zahlenformat (0b01)
Bit 3..9:    Sensornummer (1..127)
Bit 10:      Vorzeichen (0=positiv; 1=negativ)
Bit 11..17:  ungenutzt
Bit 18..32   15 bit unsigned Integer (0..32767)
```
 
3) UNSIGNED INTEGER
```
Bit 1..2:    Verwendetes Zahlenformat (0b10)
Bit 3..9:    Sensornummer (1..127)
Bit 11..16:  ungenutzt
Bit 17..32   16 bit unsigned Integer (0..65536)
```
 
4) CHARACTER (2 Characters)
```
Bit 1..2:    Verwendetes Zahlenformat (0b11)
Bit 3..9:    Sensornummer (1..127)
Bit 11..16:  ungenutzt
Bit 17..32   2*8 bit Char
```
