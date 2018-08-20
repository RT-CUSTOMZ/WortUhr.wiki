Um die LED Streifen zu löten müssen die folgenden Schritte ausgeführt werden:

# 1. LEDs Testen
## 1. Mikrocontroller Board
Zum Testen der LEDs wird ein Mikrocontroller Board an die Teilnehmer ausgegeben. 
## 2. Anschluss an die Versorgungsleitungen und Datenleitung
An die LED Streifen ist eine Buchsenleiste angeschlossen. Die 5V und GND (0V) Pins müssen an ein 5 Volt Labornetzteil angeschlossen werden. Der Din (Data In) Pin des LED Streifens wird an den Pin ... am Microcontroller Board angeschlossen.
## 3. Kontrolle der LEDs
Anschließend wird geschaut ob alle LEDs an dem Streifen leuchten. Die erste LED die nicht leuchtet wird aus dem Streifen herausgeschnitten. Anschließend wird der der nächste Pin (von den LEDs die noch nicht geleuchtet haben) wieder an den funktionierenden Teil angelötet.
## 4. Defekte Ausgangspins
Es kann passieren, dass der Ausgangspin D_out von der LED **vor** der herausgetrennten kaputt ist. Wenn mehr als eine LED nacheinander nicht leuchten, sollte dies zuerst getestet werden. Die LED wird dann wieder herausgetrennt und die zuvor herausgetrennte LED kann erstmal wieder in den Strang eingelötet werden, da ja vermutlich der Ausgang der vorherigen kaputt ist und nicht der Eingang dieser LED. Diese Schritte müssen wiederholt werden, bis alle verbleibenden LEDs am Strang leuchten.
## 5. Hilfe
Wenn ihr euch nicht sicher seid, könnt ihr immer eure Betreuer fragen :)

***

# 2. LEDs zählen
Es werden insgesamt 342 (19x18) (ca. 150 ml :) ) LEDs pro WortUhr benötigt.

***

# 3. Kupfer Pads verzinnen
Die Kupfer Pads müssen alle mit Lötzinn versehen werden. Hilfreich kann hierbei der Einsatz von Flussmittel sein.

>Bild verzinnen

***

# 4. Drähte zuschneiden 
* Die optimale Länge der Drähte beträgt 9mm. Der Draht ist 1mm dick.
* Zum zuschneiden werden Schneidehilfen ausgeteilt. Diese Schneidehilfen sind 1cm dick und haben 3-5 Bohrungen und an einer Seite eine Vertiefung. Diese Seite wird im folgenden genutzt. Der Draht wird durch eine der Bohrungen  gesteckt und dann so kurz wie es geht abgeschnitten. 
* Alternativ kann auch die Tafelschere im Ätzraum genutzt werden um die Drähte auf die entsprechende Länge zu schneiden. Dafür kann am hinteren Ende der Tafelschere ein Bolzen über eine Schraube eingestellt werden.
* Es werden etwa 1000 solcher Drähte pro WortUhr benötigt. Das sind insgesamt 10m Draht.

***

# 5. LEDs trennen
Alle LEDs müssen in diesem Schritt voneinander getrennt werden. Es muss darauf geachtet werden, dass die Pads mittig mit einem kleinen Seitenschneider (ein großer ist unpräzise beim Schnitt) durchtrennt werden. Es sollte sehr sorgsam gemacht werden, damit möglichst keine LEDs verschwendet werden. Wenn eines der Pads aus versehen abgeschnitten wurde, ist die LED unbrauchbar. Außerdem ist das Löten sehr viel einfacher wenn die Pads immer gleich groß sind.

***

# 6. Löten
## 1. Schablonen
Die Teilnehmer erhalten Schablonen von den Betreuern. Diese haben kleine, beinahe Quadratische Aussparungen, die zur Platzierung der LEDs dienen. Die Langen Aussparungen dienen hingegen zur Platzierung der Drahtstücke. Der Streifen der hieraus erzeugt wird ist ein halber LED Strang. Diese Schablonen sind für den wiederholten Gebrauch erstellt worden und sollten deshalb vorsichtig verwendet werden.

>Bild Schablone

## 2. Einlegen in die Schablone
Die LEDs werden in die Schablonen eingelegt. **Wichtig** ist hierbei die Einhaltung der Datenrichtung. Diese wird durch kleine Pfeile auf den LED Streifen gekennzeichnet. Beim Einlegen in die Schablone müssen alle Pfeile in die gleiche Richtung zeigen. 

![LEDs in der Schablone](https://github.com/piapiekarek/WortUhr/blob/master/Media/Schablone.JPG)
![LEDs in der Schablone komplett](https://github.com/piapiekarek/WortUhr/blob/master/Media/Schablone%20Ganz.JPG)

### Säubern der Schablone
Da das aus dem Lötzinn ausgetretene Flussmittel die Schablone und die Unterlage nach und nach verklebt, ist es hilfreich, diese ab un zu mit Patinenreiniger zu säubern. Hiermit sollte jedoch sparsam umgegangen werden. Bevor die Schablone wieder genutzt wird, sollten die Oberflächen mit einem Papiertuch getrocknet werden. Die LED Streifen sollten nicht mit dem Reiniger in Berührung kommen.

## 3. Drähte
Die Drähte werden mit einer Pinzette in die Draht-Aussparungen der Schablone gelegt. Durch den heißen Lötkolben werden die Drähte in das Lötzinn versenkt. Wenn dies nicht sofort funktioniert, kann die Zugabe von Lötzinn helfen. Außerdem kann das hin und herziehen des Lötkolbens über den Draht helfen.

***

# 7. Streifen von der Schablone trennen
**Vorsicht beim Herauslösen der Streifen!!!!** Durch die dicke der Drähte wird die Hitze des Lötkolbens sehr lange im Streifen gespeichert. Man muss darauf achten, dass die Oberfläche der Drähte glatt ist und kein überschüssiges Lötzinn das Heraustrennen der Streifen verhindert. Falls das der Fall ist, muss man den Lötkolben erneut über die Drähte ziehen.

>Bild heraustrennen

***

8. Strang vervollständigen
* Über die ausgeteilten Schablonen zwei der Streifen aneinandergelötet werden. **Vorsicht**, beim Einlegen in die Schablone muss wieder auf die Datenrichtung Richtung der Streifen geachtet werden.
* An den Anfang und das Ende des Stranges müssen zum Abschluss noch jeweils Stiftleisten angelötet werden.

>Bild fertiger Strang

***
 
9. Strang testen
Da ab und zu die Drähte nicht richtig mit den Pads verbunden sind und da die LEDs durch die wiederholt hohen Temperaturen des Lötkolbens einen Defekt haben können, müssen die Stränge zum Schluss noch einmal getestet werden.