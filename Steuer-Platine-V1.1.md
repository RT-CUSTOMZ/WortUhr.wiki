# Allgemeine Hinweise
Die Steuerplatine besteht aus drei Teilen, die **in einem späteren Schritt** voneinander getrennt werden und dann als lange Platine über die seitlichen Pads aneinander gelötet wird. 
# Aufbau 
> Zu beachten bei selbst hergestellten Platinen:
Zuerst müssen die Vias der Platine gelötet werden, um die Leiterbahnen auf beiden Seiten miteinander zu verbinden. Im nachfolgenden Viaplan kann die Position jedes Vias eingesehen werden. Außerdem wird von den Projektleitern auf Wunsch eine Viaschablone ausgeteilt.

[Viaplan](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Hardware/Alt/Steuerplatinen%20Produktionsdaten%20V1.1/Wortuhr-Steuerplatine-NutzenNEU-ohne%20BO-%20Viaplan.pdf)

## Bestückung  Bauteilseite:
Der Bestückungsplan der Bauteilseite befindet sich hier: 

[Bestückungsplan Top](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Hardware/Alt/Steuerplatinen%20Produktionsdaten%20V1.1/Wortuhr-Steuerplatine-NutzenNEU-ohne%20BO-%20Best%C3%BCck%20Top.pdf)

Die Bauteile sollten in der folgenden Reihenfolge aufgelötet werden:

| Bauteilname  | Wert                     | Name im Schaltplan / Bestückungsplan | Anzahl | Bemerkung                                                                                                                                                                                                            |
|--------------|--------------------------|--------------------------------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IC AMS1117   |                          | IC 3                                 | 1      | Erst einen der kleinen Pins auf Leiterplatte vorverzinnen, dann Bauteil auflegen und anlöten. Dann erst die anderen Pins anlöten.                                                                                    |
| Widerstand   | 8K2                      | R2, R4, R3, R5, R9                   | 5      |                                                                                                                                                                                                                      |
|              | 120R                     | R1                                   | 1      |                                                                                                                                                                                                                      |
|              | 240K                     | R6                                   | 1      |                                                                                                                                                                                                                      |
| Kondensator  | 100nF (RM5)              | C1, C2                               | 2      |                                                                                                                                                                                                                      |
|              | 100nF (RM2.54)           | C5, C7, C8, C9, C12, C13, C14, C16   | 8      |                                                                                                                                                                                                                      |
|              | 1nF                      | C3                                   | 1      |                                                                                                                                                                                                                      |
| IC           | DS18B20                  | IC4                                  | 1      |                                                                                                                                                                                                                      |
|              | 7805-gesteppt            | IC2                                  | 1      |                                                                                                                                                                                                                      |
| Kondensator  | 10µF                     | C15, C17                             | 2      |                                                                                                                                                                                                                      |
|              | 47µF                     | C4, C6                               | 2      |                                                                                                                                                                                                                      |
|              | 330µF                    | C10                                  | 1      |                                                                                                                                                                                                                      |
| Stiftleisten | für RTC 4 Stifte         |                                      | 1      |                                                                                                                                                                                                                      |
|              | für STM 20 Stifte        |                                      | 1      | an der Seite wo die beiden 100nF Kondensatoren sind                                                                                                                                                                  |
|              | für STM 3 Stifte         |                                      | 1      | an der Seite an der die Streifen später angebracht werden. An der Stelle wo nur eine einzelne Leiterbahn von der Stiftleiste an der Unterseite der Platine abgeht. Diese Leiterbahn muss an den mittleren Pin gehen. |
|              | für STM 5 Stifte         |                                      | 1      | an der Seite an der die Streifen später angebracht werden. An der Stelle wo 5 Leiterbahnen von den Pins abgeht.                                                                                                      |
|              | für ESP: 8 Stifte (RM 2) |                                      | 2      |                                                                                                                                                                                                                      |
|              | Steckerleiste 3 Stifte   | X101                                 | 1      |                                                                                                                                                                                                                      |
|              | Steckerleiste 4 Stifte   | X102                                 | 1      |                                                                                                                                                                                                                      |
| Optokoppler  | TLP582                   | OK1                                  | 1      | Der Pin 1 ist auf dem Bauteil mit einem Punkt gekennzeichnet. Auf der Platine Punkt im Kupfer gekennzeichnet.                                                                                                        |
| 10-Pol Wanne |                          | X101                                 | 1      | Kurzschlüsse vermeiden!!!                                                                                                                                                                                            |
| LDR          | A905014                  | R8                                   | 1      | Pins so lang wie möglich lassen und mit Schrumpfschlauch voneinander isolieren.                                                                                                                                      |
| Taster       | PHAP3305                 | S1, S2                               | 2      | In die Platine drücken bis es einklickt, dann alle Pins anlöten wegen mechanischer Belastung                                                                                                                         |

## Platinen zusammenlöten

Die drei Platinen müssen zunächst mit einem dicken Seitenschneider (nicht dem aus dem Werkzeugblock) auseinander geschnitten werden. Danach können die Platinen nach bedarf nochmal an den Stegen mit einer Feile bearbeitet werden. Das Feilen der Seiten der Platinen an den Lötpads kann das Löten vereinfachen, sollte jedoch nur mit Vorsicht gemacht werden.
Anschließend sollten die drei Platinen in der Reihenfolge 1-2-3 über die seitlichen Langen Lötpads mit viel Lötzinn aneinandergelötet werden. Hierbei sollte auf eine saubere Positionierung der Lötpads geachtet werden. Für die Stabilität der Platine müssen die Lötpads auf beiden Seiten der Platine zusammengelötet werden.

> Bild Lötpads

## Bestückung Lötseite

Der Bestückungsplan der Lötseite befindet sich hier: 

[Bestückungsplan Bottom](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Hardware/Alt/Steuerplatinen%20Produktionsdaten%20V1.1/Wortuhr-Steuerplatine-NutzenNEU-ohne%20BO-%20Best%C3%BCck%20Bottom.pdf)

| Bauteilname             | Name im Schaltplan / Bestückungsplan | Anzahl | Bemerkung                                                                                                                                                                                                            |
|-------------------------|--------------------------------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Buchsenleiste gewinkelt | X110-115, X222-227, X302-306         | 19     | Die Buchsenleisten lassen sich mit einem Trick leichter voneinander trennen: Man zieht vor dem zerschneiden mit dem Seitenschneider jeden 4. Pin aus der Buchsenleiste heraus und schneidet genau da in das Plastik. Die Buchsenleisten müssen so herum angelötet werden, dass die Buchse plan am Platinenrand anliegt.|