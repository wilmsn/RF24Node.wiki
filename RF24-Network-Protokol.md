# RF24 Netzwerkprotokoll

Das in diesem Projekt verwendete Protokoll ist ein eigenes Format und nicht mit dem RF24Network (https://github.com/nRF24/RF24Network) zu verwechseln.

## Grundlegende Konfiguration von RF24

Alle automatischen Funktionen werden ausgeschaltet:
* Wiederholungen
* Dynamische Payloads
* AutoAck
* Payload bekommt eine feste Größe (32 Byte)

Hier der Code aus dem Setup:
```
  radio.begin();
  radio.setChannel(RF24_CHANNEL);
  radio.setDataRate(RF24_SPEED);
  radio.setPALevel(RF24_PA_MAX);
  radio.setRetries(0, 0);
  radio.setAutoAck(false);
  radio.disableDynamicPayloads();
  radio.setPayloadSize(32);
  radio.setCRCLength(RF24_CRC_16);
  radio.openWritingPipe(rf24_node2hub);
  radio.openReadingPipe(1,rf24_hub2node);
```
Dieses Setup sorgt dafür das sich der Node nicht mit einem speziellen Gateway verbindet.

## Aufbau des Datenformates
Bei der Sendung von Daten zwischen Hub und Node wird ein festes Datenformat/Datenstruktur verwendet.
```
 typedef struct {
 /// Die Node_ID ist der eindeutige Identifizierer für einen Node.
 /// Aktuell können hier die Nodes 1..255 genutzt werden (8 Bit Begrenzung)
 /// Damit der Datentyp einfach gewechselt werden kann ist er nur indirekt festgelegt.   
     NODE_DATTYPE /*uint8_t*/   node_id;         
 /// Die MSG_ID ist der eindeutige Identifizierer einer Nachricht.
 /// Muss einen Nachricht wiederholt werden, wird sie hochgezählt.
     uint8_t         msg_id;          
 /// Art der Nachricht, Definition siehe Nachrichtentyp.
     uint8_t         msg_type;        
 /// Nachrichtenflag, Definition siehe Nachrichtenflags.
     uint8_t         msg_flags;   
 /// Ordernummern werden im Hub verwaltet und dort nach jeder Order hochgezählt.
 /// Auf eine Anfrage vom Hub wird immer mit der selben Ordernummer geantwortet.
 /// Nachrichten, die ihren Ursprung im Node haben ( z.B. Heatbeatmessages ) 
 /// erhalten die Ordernummer "0", Ordernummern größer 250 diesen zur Messung des PA Levels.    
     ONR_DATTYPE  /*uint8_t*/   orderno;         
 /// Die heartbeatno wird bei jedem neuen Heartbeat hochgezählt
 /// Da es sich um eine 8 Bit Zahl handelt wird der gültige Bereich für normale Heartbeats von 1...200 festgelegt
 /// Der Bereich 201...255 gilt für besondere Nachrichten (z.B. Initialisierung )
     uint8_t         heartbeatno;      
 /// noch nicht genutzt
     uint8_t         reserved1;      
 /// noch nicht genutzt
     uint8_t         reserved2;      
 /// Datenpaket 1 (32Bit)
     uint32_t        data1;         
 /// Datenpaket 2 (32Bit)
     uint32_t        data2;         
 /// Datenpaket 3 (32Bit)
     uint32_t        data3;         
 /// Datenpaket 4 (32Bit)
     uint32_t        data4;         
 /// Datenpaket 5 (32Bit)
     uint32_t        data5;         
 /// Datenpaket 6 (32Bit)
     uint32_t        data6;         
 } payload_t;
```
Definiert in https://github.com/wilmsn/RF24Node/blob/main/Node/rf24_config.h
 


## Prinzip der Datenübertragung
Die Daten werden als Heartbeat (HB), von Node gesteuert, gesendet. Dabei bestimmt der Node den Zeitabstand zwischen 2 Heartbeats. Jeder Heartbeat hat eine eigene, vom Node aufsteigend vergebene Heartbeatnummer. Sendungen mit der gleichen Kombination von Heartbeatnummer und Messagetyp sind inhaltlich identisch und Kopien/Wiederholte Sendungen.

Die Sendung wird von einem beliebigen Gateway enpfangen und mittels LAN an den Hub weitergeleitet. Im Gateway wird die Nachricht nicht verändert.

### Initialisierung
Im Zuge der Initialisierung beim Start eines Nodes gibt es folgende Sendungen:

1. Übertragung der Register:
Bein Start des Nodes werden die Register des Nodes übertragen.

Ablauf:
```
Node sendet Nachricht vom Typ 1 mit den Daten der ersten 6 Register
Node sendet weitere Nachrichten vom Typ 1 mit den Daten der nächsten 6 Register
    Diese Sendungen werden solange fortgesetzt bis alle Register übertragen sind.
```

2. Pingtest zur Messung der Feldstärke:
Da der nrf24l01 nicht über eine interne Feldstärkemessung verfügt wird diese hier extern nachgebildet. Dazu werden mehrere Nachrichten mit jeweils abnehmender Feldstärke versand. Die letzte noch efolgreich empfangene Sendung bildet die minimal notwendige Feldstärke ab.

Ablauf:
```
Node sendet Nachricht vom Typ 104 (0 dbm, max Sendeleistung )
Node sendet Nachricht vom Typ 103 (-6 dbm)
Node sendet Nachricht vom Typ 102 (-12 dbm)
Node sendet Nachricht vom Typ 101 (-18 min. Sendestärke)
Node sendet Nachricht vom Typ 105 (ende Pingtest mit max. Sendeleistung)

```
Beide Sendungen können auch im laufenden Betrieb angestoßen werden in dem ein beliebiger Wert in die Register 81 (Registertransfer) bzw. 82 (Pingtest) gestartet werden.

### Regelmäßige Sendung
```
Szenario 1: HB vom Node (max. 6 Daten)
1. Node sendet HB Nachricht mit Type 51
2. Hub antwortet
    2a. Hub hat keine Daten für den Node
        Hub verarbeitet und antwortet mit Nachricht vom Typ 52 (einer leeren Quittung)
    2b. Hub hat Daten für den Node
        HUb verarbeitet und antwortet mit Nachricht vom Typ 61 (Daten für Node)
        Node verarbeitet und antwortet mit Nachricht vom Typ 62 (Quittung für Daten)
        2b1. Hub hat weitere Daten für den Node
             Hub sendet weitere Nachricht vom Typ 61, Ordernummer wird erhöht.
             Node verarbeitet und antwortet mit Nachricht vom Typ 62
        2b2. Hub hat keine weiteren Daten
             Hub sendet eine Nachricht vom Typ 63 (Stop, keine weiteren Daten)
```

```
Szenario 2: HB vom Node (mehr als 6 Daten)
1. Node sendet HB Nachricht mit Type 51
2. Hub antwortet
    2a. Hub hat keine Daten für den Node
        Hub verarbeitet und antwortet mit Nachricht vom Typ 52 (einer leeren Quittung)
        Node sendet Folgeheartbeat vom Typ 55, Heartbeatnummer wird erhöht.
        Hub verarbeitet und antwortet mit Nachricht vom Typ 52 (einer leeren Quittung)
    2b. Hub hat Daten für den Node
        HUb verarbeitet und antwortet mit Nachricht vom Typ 61 (Daten für Node)
        Node verarbeitet und antwortet mit Nachricht vom Typ 62 (Quittung für Daten)
        2b1. Hub hat weitere Daten für den Node
             Hub sendet weitere Nachricht vom Typ 61, Ordernummer wird erhöht.
             Node verarbeitet und antwortet mit Nachricht vom Typ 62
        2b2. Hub hat keine weiteren Daten
             Hub sendet eine Nachricht vom Typ 63 (Stop, keine weiteren Daten)
```

Details zur Konfiguration finden sich hier:
https://github.com/wilmsn/RF24Node/blob/main/Node/rf24_config.h
