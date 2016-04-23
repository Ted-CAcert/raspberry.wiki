# Infrarot-Lichtschranke

Die Sender-Schaltung entstammt im Wesentlichem dem Buch "Spionage, Anti-Terror, IC-Gags Band1" von Fritz Robert, Frech-Verlag Stuttgart, 2. Auflage 1981, ISBN 3-7724-0339-5

Es werden alle 100 ms für 0,5 ms Impulse mit einer Frequenz von 50 kHz ausgesendet. Die genauen Zeiten und Frequenzen variieren mit der Versorgungsspannung.

Die 200:1-Taktung dient vor allem der reduzierung des Stromverbrauchs und dem Schutz der IR-Diode vor Überlastung. Die Frequenz von 50 kHz hilft auf Empfänger-Seite dabei Störungen wie Tageslicht oder dem 50 Hz Netzbrummen herauszufiltern.

Die Sender-Diode LD 271 emmitiert IR-Licht mit einer Wellenlänge von 950 nm. 

Als Gegenstück auf Empfängerseite stand der Fototransistor BPW16N oder die Fotodiode BPW43 zur Auswahl.

Obwohl der BPW16N laut Datenblatt eine höhere Empfindlichkeit und ausreichende Geschwindigkeit zu haben scheint, war bei Messungen das 50 kHz-Signal des Senders im Vergleich zur BPW43 deutlich schwächer zu erkennen. Anscheinend ist hier die Geschwindigkeit der Fotodiode relevanter als die Verstärkung des Fototransistors.

