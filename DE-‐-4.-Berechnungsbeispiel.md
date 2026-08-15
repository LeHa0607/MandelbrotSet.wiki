# Berechnungsbeispiel

In diesem Beispiel wird die Berechnung für ein Canvas mit einer Größe von **600 × 600 Pixel** durchgeführt.

Folgende Werte werden verwendet:

| Eigenschaft | Wert |
|---|---:|
| Breite | 600 px |
| Höhe | 600 px |
| Grenzwert | 2 |
| x<sub>min</sub> | -2 |
| x<sub>max</sub> | 1 |
| y<sub>min</sub> | -1,5 |
| y<sub>max</sub> | 1,5 |
| maximale Iterationen | 100 |

Zuerst wird der Pixel `(0, 0)` untersucht.

---

# Pixel (0, 0)

## 1. Koordinaten berechnen

Für den ersten Pixel gilt:

**p<sub>x</sub> = 0**

**p<sub>y</sub> = 0**

### x-Koordinate

**c<sub>x</sub> = -2 + (0 / 600) · 3**

**c<sub>x</sub> = -2**

### y-Koordinate

**c<sub>y</sub> = 1,5 - (0 / 600) · 3**

**c<sub>y</sub> = 1,5**

Damit entspricht der Pixel

**(0, 0)**

dem Mandelbrot-Punkt

**(-2, 1,5)**

---

## 2. Iterationen

### Startwerte

**x<sub>0</sub> = 0**

**y<sub>0</sub> = 0**

Die Werte des zu untersuchenden Punktes bleiben konstant:

**c<sub>x</sub> = -2**

**c<sub>y</sub> = 1,5**

### 1. Iteration

Berechnung von x:

**x<sub>1</sub> = x<sub>0</sub><sup>2</sup> - y<sub>0</sub><sup>2</sup> + c<sub>x</sub>**

**x<sub>1</sub> = 0<sup>2</sup> - 0<sup>2</sup> - 2**

**x<sub>1</sub> = -2**

Berechnung von y:

**y<sub>1</sub> = 2 · x<sub>0</sub> · y<sub>0</sub> + c<sub>y</sub>**

**y<sub>1</sub> = 2 · 0 · 0 + 1,5**

**y<sub>1</sub> = 1,5**

Das Ergebnis der ersten Iteration ist somit:

**(-2, 1,5)**

---

## 3. Abstand berechnen

Der Abstand vom Ursprung wird berechnet:

**a<sub>1</sub> = √((-2)<sup>2</sup> + (1,5)<sup>2</sup>)**

**a<sub>1</sub> = √(4 + 2,25)**

**a<sub>1</sub> = √6,25**

**a<sub>1</sub> = 2,5**

Da

**2,5 > 2**

ist der Grenzwert bereits nach der ersten Iteration überschritten.

Die Berechnung für diesen Pixel kann daher beendet werden.

Der Mandelbrot-Punkt **(-2, 1,5)** gehört nicht zur Mandelbrotmenge.

Der Pixel `(0, 0)` kann entsprechend der benötigten Iterationszahl eingefärbt werden.

---

# Pixel (1, 0)

Nachdem die Berechnung des ersten Pixels abgeschlossen wurde, wird mit dem nächsten Pixel begonnen.

Für den Pixel `(1, 0)` müssen zunächst neue Werte für **c<sub>x</sub>** und **c<sub>y</sub>** berechnet werden.

## 1. Koordinaten berechnen

Es gilt:

**p<sub>x</sub> = 1**

**p<sub>y</sub> = 0**

### x-Koordinate

**c<sub>x</sub> = -2 + (1 / 600) · 3**

**c<sub>x</sub> = -2 + 0,005**

**c<sub>x</sub> = -1,995**

### y-Koordinate

**c<sub>y</sub> = 1,5 - (0 / 600) · 3**

**c<sub>y</sub> = 1,5**

Damit entspricht der Pixel

**(1, 0)**

dem Mandelbrot-Punkt

**(-1,995, 1,5)**

---

## 2. Iterationen

Für den neuen Pixel werden die Iterationswerte wieder auf ihre Startwerte gesetzt:

**x<sub>0</sub> = 0**

**y<sub>0</sub> = 0**

Die neuen konstanten Werte sind:

**c<sub>x</sub> = -1,995**

**c<sub>y</sub> = 1,5**

### 1. Iteration

Berechnung von x:

**x<sub>1</sub> = 0<sup>2</sup> - 0<sup>2</sup> - 1,995**

**x<sub>1</sub> = -1,995**

Berechnung von y:

**y<sub>1</sub> = 2 · 0 · 0 + 1,5**

**y<sub>1</sub> = 1,5**

Das Ergebnis ist:

**(-1,995, 1,5)**

---

## 3. Abstand berechnen

**a<sub>1</sub> = √((-1,995)<sup>2</sup> + (1,5)<sup>2</sup>)**

**a<sub>1</sub> = √(3,980025 + 2,25)**

**a<sub>1</sub> = √6,230025**

**a<sub>1</sub> ≈ 2,496**

Da

**2,496 > 2**

ist der Grenzwert auch bei diesem Pixel nach der ersten Iteration überschritten.

Der Mandelbrot-Punkt **(-1,995, 1,5)** gehört somit nicht zur Mandelbrotmenge.

Der Pixel `(1, 0)` kann entsprechend eingefärbt werden.

---

## Ablauf für weitere Pixel

Nach Abschluss der Berechnung wird mit dem nächsten Pixel fortgefahren.

Für jeden Pixel läuft grundsätzlich derselbe Prozess ab:

1. Pixelposition bestimmen
2. Pixelposition in **c<sub>x</sub>** und **c<sub>y</sub>** umrechnen
3. **x<sub>0</sub> = 0** und **y<sub>0</sub> = 0** setzen
4. Mandelbrot-Iteration durchführen
5. Abstand vom Ursprung prüfen
6. Bei Überschreitung des Grenzwerts abbrechen
7. Pixel entsprechend der Iterationszahl einfärben
8. Mit dem nächsten Pixel fortfahren

---