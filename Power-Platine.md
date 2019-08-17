# Allgemeine Hinweise
Die Powerplatine besteht aus drei Teilen, die **in einem späteren Schritt** voneinander getrennt werden und dann als lange Platine über die seitlichen Pads aneinander gelötet wird. 
# Aufbau 
> Zu beachten bei selbst hergestellten Platinen:
Zuerst müssen die Vias der Platine gelötet werden, um die Leiterbahnen auf beiden Seiten miteinander zu verbinden. Im nachfolgenden Viaplan kann die Position jedes Vias eingesehen werden. Außerdem wird von den Projektleitern auf Wunsch eine Viaschablone ausgeteilt.

[Viaplan](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Hardware/Alt/Netzteilplatinen%20V1.1/Wortuhr-Netzteilplatine%20-Nutzen-Viaplan.pdf)

## Bestückung  Bauteilseite:
Der Bestückungsplan der Bauteilseite befindet sich hier: 

[Bestückungsplan Top](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Hardware/Alt/Netzteilplatinen%20V1.1/Wortuhr-Netzteilplatine%20-Nutzen-Best%C3%BCck%20Top.pdf)

Die Bauteile sollten in der folgenden Reihenfolge aufgelötet werden:

| Bauteilname        | Wert  | Name im Schaltplan / Bestückungsplan   | Anzahl         | Bemerkung                                                                                                                                                                                 |
|--------------------|-------|----------------------------------------|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Transistor (FET)   |       | T11, T21, R31                          | 3              | Pin 1 beachten!!!, erst die einzelne Leiterbahn unten Links verzinnen und dann den untersten Pin anlöten. Dies vereinfacht das Ausrichten des FETs. Danach den Rest anlöten.              |
| Diode              |       | D11, D21, D31                          | 3              | Polung beachten!!!                                                                                                                                                                        |
| Widerstand         | 330R  | R13, R14, R23, R24, R33, R34           | 6              |                                                                                                                                                                                           |
|                    | 1K2   | R11, R21, R31                          | 3              |                                                                                                                                                                                           |
|                    | 3K9   | R12, R22, R32                          | 3              |                                                                                                                                                                                           |
|                    | 19K1  | R15, R16, R25, R26, R35, R36           | 6              |                                                                                                                                                                                           |
| Sockel Optokoppler |       | bei OK11, OK12, OK21, OK22, OK31, OK32 | 12x 3er Sockel | Damit die Sockel gerade ausgerichtet werden, erst noch einen 4er Sockel quer zwischen die beiden Sockel eines Optokopplers stecken.                                                       |
| IC (LM2576)        |       | IC11, IC21, IC31                       | 3              | Erst die vorgesehene große Kupferfläche auf der Leiterplatte **dick** vorverzinnen, dann Bauteil auflegen und oberen Teil stark erhitzen und anlöten. Dann erst die anderen Pins anlöten. |
| Kondensator        | 470µF | C11, C12, C21, C22, C31, C32           | 6              | Polung beachten!!!                                                                                                                                                                        |
| Spule              | 100µH | L11, L21, L31                          | 3              | Erst einen Pin auf Leiterplatte vorverzinnen, dann Bauteil auflegen und anlöten. Dann erst die andere Seite anlöten.                                                                      |
| 10-Pol Wanne       |       | X101                                   | 1              | Kurzschlüsse vermeiden!!!                                                                                                                                                                 |

## Platinen zusammenlöten

Die drei Platinen müssen zunächst mit einem dicken Seitenschneider (nicht dem aus dem Werkzeugblock) auseinander geschnitten werden. Danach können die Platinen nach bedarf nochmal an den Stegen mit einer Feile bearbeitet werden. Das Feilen der Seiten der Platinen an den Lötpads kann das Löten vereinfachen, sollte jedoch nur mit Vorsicht gemacht werden.
Anschließend sollten die drei Platinen in der Reihenfolge 1-2-3 über die seitlichen Langen Lötpads mit viel Lötzinn aneinandergelötet werden. Hierbei sollte auf eine saubere Positionierung der Lötpads geachtet werden. Für die Stabilität der Platine müssen die Lötpads auf beiden Seiten der Platine zusammengelötet werden.

> Bild Lötpads

## Bestückung Lötseite

Der Bestückungsplan der Lötseite befindet sich hier: 

[Bestückungsplan Bottom](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Hardware/Alt/Netzteilplatinen%20V1.1/Wortuhr-Netzteilplatine%20-Nutzen-Best%C3%BCck%20Bottom.pdf)

| Bauteilname             | Name im Schaltplan / Bestückungsplan | Anzahl | Bemerkung                                                                                                                                                                                                            |
|-------------------------|--------------------------------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Buchsenleiste gewinkelt | X110-115, X222-227, X302-306         | 19     | Die Buchsenleisten lassen sich mit einem Trick leichter voneinander trennen: Man zieht vor dem zerschneiden mit dem Seitenschneider jeden 4. Pin aus der Buchsenleiste heraus und schneidet genau da in das Plastik. Die Buchsenleisten müssen so herum angelötet werden, dass die Buchse plan am Platinenrand anliegt.|
| Buchse                  | X102                                 | 1      | Viel Lötzinn nutzen!                                                                                                                                                                                                 |

