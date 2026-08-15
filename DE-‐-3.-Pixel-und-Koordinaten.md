# Pixel und Koordinaten

Um die Mandelbrotmenge auf einem HTML Canvas darstellen zu können, muss jedem Pixel des Canvas ein Punkt der Mandelbrot-Ebene zugeordnet werden.

Für die erste Darstellung wird folgender Ausschnitt der Mandelbrot-Ebene verwendet:

**x-Bereich:**

-2 ≤ x ≤ 1

**y-Bereich:**

-1,5 ≤ y ≤ 1,5

---

## Größe der Bereiche

Der x-Bereich hat eine Breite von:

**1 - (-2) = 3**

Der y-Bereich hat eine Höhe von:

**1,5 - (-1,5) = 3**

Beide Bereiche umfassen somit jeweils **3 Einheiten**.

---

## Umrechnung der x-Koordinate

Die x-Position eines Pixels wird mit folgender Formel in eine Koordinate der Mandelbrot-Ebene umgerechnet:

**c<sub>x</sub> = x<sub>min</sub> + (p<sub>x</sub> / B) · (x<sub>max</sub> - x<sub>min</sub>)**

Dabei ist:

- **p<sub>x</sub>** – x-Position des Pixels
- **B** – Breite des Canvas
- **x<sub>min</sub>** – kleinste dargestellte x-Koordinate
- **x<sub>max</sub>** – größte dargestellte x-Koordinate

Für den Bereich von -2 bis 1 ergibt sich:

**c<sub>x</sub> = -2 + (p<sub>x</sub> / B) · 3**

---

## Umrechnung der y-Koordinate

Die y-Position eines Pixels wird mit folgender Formel umgerechnet:

**c<sub>y</sub> = y<sub>max</sub> - (p<sub>y</sub> / H) · (y<sub>max</sub> - y<sub>min</sub>)**

Dabei ist:

- **p<sub>y</sub>** – y-Position des Pixels
- **H** – Höhe des Canvas
- **y<sub>min</sub>** – kleinste dargestellte y-Koordinate
- **y<sub>max</sub>** – größte dargestellte y-Koordinate

Für den Bereich von -1,5 bis 1,5 ergibt sich:

**c<sub>y</sub> = 1,5 - (p<sub>y</sub> / H) · 3**

---

## Warum wird bei y subtrahiert?

Das Koordinatensystem eines Canvas unterscheidet sich von einem mathematischen Koordinatensystem.

In einem mathematischen Koordinatensystem werden die y-Werte nach oben größer.

Bei einem Canvas befindet sich der Ursprung hingegen oben links und die Pixelposition `y` wird nach unten größer.

Daher muss die Richtung bei der Umrechnung der y-Koordinate umgekehrt werden.

---

## Vom Pixel zum Mandelbrot-Punkt

Für jeden Pixel werden somit zwei Werte berechnet:

**Pixel (p<sub>x</sub>, p<sub>y</sub>)**

↓

**Mandelbrot-Punkt (c<sub>x</sub>, c<sub>y</sub>)**

Die Werte **c<sub>x</sub>** und **c<sub>y</sub>** werden anschließend für die Mandelbrot-Iterationen verwendet und bleiben während aller Iterationen dieses Pixels unverändert.

Nachdem die Berechnung für diesen Pixel abgeschlossen wurde, wird der nächste Pixel in einen neuen Mandelbrot-Punkt umgerechnet und die Berechnung beginnt erneut.

---