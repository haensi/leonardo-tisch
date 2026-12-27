# Hubschreibtisch nach Leonardo
 
Interaktiver 3D-Entwurf eines Schreibtischs, der sich rein mechanisch per Handkurbel von 70 auf 122 cm heben lässt. Gezeichnet im Stil von Leonardos Maschinenblättern, ausgelegt für ein Zimmer mit 12 m².
 
## Öffnen
 
`Hubschreibtisch nach Leonardo.html` im Browser öffnen. Es ist keine Installation und kein Internet nötig, 3D-Bibliothek und Schriften stecken in der Datei. Der Browser muss WebGL unterstützen. Fehlt es, erscheint statt der 3D-Ansichten ein Hinweis, Maße und Stückliste bleiben lesbar.
 
## Die vier Blätter
 
| Blatt | Inhalt | Einstellbar |
| --- | --- | --- |
| I Tisch | Gesamtmodell mit mitlaufender Mechanik | Plattenhöhe, Körpergröße (Sitz- und Stehhöhe) |
| II Einzelteile | Explosionsansicht, Stückliste mit 24 Positionen | Auseinanderziehen, Baugruppe, einzelnes Teil |
| III Hubwerk | Getriebe ohne Holz | Kurbelumdrehungen, Last auf der Platte (Handkraft), Holz ein/aus |
| IV Einbau | Tisch im Zimmer, Montage in sieben Schritten | Raumbreite bei 12 m², Montageschritt, Blickabstand, Stehhöhe |
 
## Bedienung
 
| Aktion | Touch | Maus | Tastatur (Ansicht fokussiert) |
| --- | --- | --- | --- |
| Drehen | Ziehen | Ziehen | Pfeiltasten |
| Zoomen | Zwei Finger | Strg/Cmd + Mausrad | `+` und `-` |
 
Die Tasten `+`, `−` und `↺` unter jeder Ansicht zoomen und setzen den Blick zurück.
 
## Technische Daten
 
| | |
| --- | --- |
| Verstellbereich | 70 bis 122 cm (52 cm Hub) |
| Platte | 160 × 72 cm, Eiche, 40 mm |
| Stellfläche | 160 × 91 cm, 151 cm hoch |
| Gesamtgewicht | rund 180 kg, davon 62 kg Gegengewichte |
| Übersetzung | Schnecke 1 : 20, Modul 5 |
| Hub je Kurbelumdrehung | 12,6 mm, 41 Umdrehungen für den vollen Hub |
| Handkraft | rund 14 N bei 20 kg Auflast |
 
### So funktioniert der Antrieb
 
1. Die Kurbel dreht die Schnecke, die Schnecke dreht das Schneckenrad.
2. Das Schneckenrad sitzt auf der Hubwelle. Sie treibt beide Laternenritzel, deshalb steigen links und rechts gleich schnell.
3. Die Ritzel klettern an den Zahnstangen der Ständer hoch und nehmen Schlitten und Platte mit.
4. Zwei Gegengewichte an Seilrollen tragen 62 der rund 70 kg bewegter Masse.
 
Rechnerisch ist die Schnecke selbsthemmend: 4,8° Steigung gegen etwa 5,7° Reibungswinkel. Der Abstand ist klein, deshalb sichern Sperrrad und Klinke zusätzlich.
 
## Annahmen
 
- Raum als Rechteck, voreingestellt 3 × 4 m, Tisch mittig an der Stirnwand, Fenster links, Tür rechts vorn. Das sind keine aufgemessenen Maße.
- Reibwert 0,10 für geschmierten Stahl auf Bronze, Gesamtwirkungsgrad rund 36 %.
- Sitzhöhe 0,405 × und Stehhöhe 0,61 × Körpergröße, als Faustregel.
 
## Vor dem Bau
 
Das ist ein Konzept, keine Werkplanung. Maße, Massen und Kräfte sind überschlägig gerechnet und ersetzen keine Statik.
 
- Querschnitte, Verbindungen und Wandbefestigung von Schreiner oder Statiker prüfen lassen.
- Die Ständer oben mit den Wandwinkeln befestigen, sie nehmen das Kippmoment auf. In einer Trockenbauwand in die Ständer der Wand schrauben, nicht nur in die Platte.
- Quetschstellen an Schlitten, Zahnstangen und Gegengewichten abdecken, besonders wenn Kinder im Haus sind.
 
## Technik und Lizenzen
 
Eine HTML-Datei mit eingebettetem CSS und JavaScript, ohne Build-Schritt. Die Maße stehen als Konstanten und Geometrie in Millimetern im Skript am Ende der Datei.
 
- [three.js](https://threejs.org) r128, MIT-Lizenz
- Schriften Alegreya, Cinzel und Italianno, SIL Open Font License 1.1
 
