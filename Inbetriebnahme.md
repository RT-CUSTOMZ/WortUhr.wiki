# Powerplatine
## Sichtprüfung
Bevor die Platine getestet wird, muss die Polung der Kondensatoren überprüft werden, sowie nach offensichtliche Kurzschlüssen und schlecht/nicht angelöteten Pins gesucht werden. 
Wichtig ist die Kurzschlussprüfung zwischen VCC und GND mit einem Multimeter.

## Test
Zunächst wird die Platine an 12V angeschlossen (Die Optokoppler werden noch nicht aufgesteckt). Dann werden die Spannungspegel überprüft.
Wenn das in Ordnung ist dann können die Optokoppler auf die Sockel gesteckt werden und es kann erneut getestet werden.

# Steuerplatine
Auch hier wird wieder eine Sichtprüfung der Lötstellen, Polung der Kondensatoren und Kurzschlüsse gemacht.

# Zusammenstecken
Die beiden Platinen werden über ein 51cm langes 10-Poliges Flachbandkabel miteinander verbunden. Pin 1 der einen Seite geht auf Pin 1 der anderen Seite des Flachbandkabels.

![Flachbandkabel](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Media/Flachbandkabel.jpg)

Das STM Board wird auf die Platine gesteckt. Auf der Platine ist die Richtung des STM Boards durch die Aufschrift USB, was auf den Micro-USB Anschluss des STMs hinweist, gekennzeichnet. Das ESP Board und die RTC ist für den ersten Test nicht nötig.
Anschließend wird zwischen die beiden Platinen der erste LED Streifen zum Testen gesteckt.
Der erste Streifen geht von der Steuerplatine ganz links runter auf die Powerplatine (Pfeilrichtung beachten).
Nun können die Platinen mit einem Labornetzteil auf 12V getestet werden. Der Strom sollte erst langsam hochgestellt werden.
Wenn dies funktioniert können weitere LED Streifen, bei ausgeschalteter Platine hinzugefügt werden. Auch die RTC und der ESP können aufgesteckt werden. Die Richtung des ESPs ist durch eine Linie auf der Platine gekennzeichnet, welche die Position der Antenne auf dem ESP anzeigt.

Hier sind noch die Schaltpläne für die Inbetriebnahme:
* [Schaltplan Steuerplatine](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Hardware/Alt/Steuerplatinen%20Produktionsdaten%20V1.1/Wortuhr-Steuerplatine-NutzenNEU-ohne%20BO-%20Schematic.pdf)
* [Schaltplan Powerplatine](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Hardware/Alt/Netzteilplatinen%20V1.1/Wortuhr-Netzteilplatine%20-Nutzen-Schematic.pdf)

![Aufbau der Platinen](https://github.com/RT-CUSTOMZ/WortUhr/blob/master/Media/Aufbau.JPG)