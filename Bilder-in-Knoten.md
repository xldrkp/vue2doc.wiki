VUE Maps sehen gut aus, wenn Knoten auch Bilder enthalten. Um sie für den VUE Converter verarbeitbar zu machen, muss die Map als VPK (VUE Package) gespeichert werden.

[[https://github.com/xldrkp/vue2doc/blob/gh-pages/img/vpk-speichern.png|alt=Save map as a VUE package]]

Dieses VPK wird dann hochgeladen.

## Fehlerhafte Dateinamen

Mitunter kommt es zu Komplikationen, wenn Dateinamen Leerzeichen enthalten. Unter Windows wird daraus dann `Mein$20Bild.png`. Im XML steht `Mein%20Bild.png`. Serverseitige Korrekturen führen zu Fehlern, da LaTeX kein `$` im Pfadnamen akzeptiert.

**Wichtig!** Der Dateiname darf auch keine weiteren Punkte enthalten, da sonst alles nach dem ersten Punkt als Dateinamenerweiterung behandelt wird. Beispiel:

~~~
Bildschirmfoto_2016.03.09.png // Führt zu einem Fehler

Bildschirmfoto_2016-03-09.png // Ok
~~~

## Platzhalterbild

Für beide möglichen Fälle (Bild fehlt und/oder Dateiname ist problematisch) wird in den Text ein Platzhalterbild eingefügt, dass Hinweise zur Behebung des Problems enthält.

[[https://github.com/xldrkp/vue2doc/blob/master/app/static/img/no-image.png]]
