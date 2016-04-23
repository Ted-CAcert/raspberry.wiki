# Infrarot-Lichtschranke

Die Sender-Schaltung entstammt im Wesentlichem dem Buch "Spionage, Anti-Terror, IC-Gags Band1" von Fritz Robert, Frech-Verlag Stuttgart, 2. Auflage 1981, ISBN 3-7724-0339-5

Es werden alle 100 ms für 0,5 ms Impulse mit einer Frequenz von 50 kHz ausgesendet. Die genauen Zeiten und Frequenzen variieren mit der Versorgungsspannung.

Die 200:1-Taktung dient vor allem der reduzierung des Stromverbrauchs und dem Schutz der IR-Diode vor Überlastung. Die Frequenz von 50 kHz hilft auf Empfänger-Seite dabei Störungen wie Tageslicht oder dem 50 Hz Netzbrummen herauszufiltern.

Die Sender-Diode LD 271 emmitiert IR-Licht mit einer Wellenlänge von 950 nm. 

Das Gegenstück auf Empfängerseite bildet der Fototransistor BPW16N, dessen größte Empfindlichkeit bei einer Wellenlänge von 825 nm liegt. Obwohl bei 950 nm die Empfinglichkeit nur noch ca. 60% beträgt (im Vergleich: Fotodiode BPW43 hat dort noch über 90% ihrer Empfindlichkeit) wird durch die Transistor-Funktion ein etwa zehnmal höherer Lichtstrom erreicht als bei der BPW43. Die geringere Ansprechgeschwindigkeit (5 us gegenüber 4 ns der BPW43) spielt bei den hier verwendeten Frequenzen noch keine Rolle.
