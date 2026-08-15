# Berechnung der Mandelbrotmenge

Die Mandelbrotmenge wird mithilfe der folgenden Iterationsvorschrift definiert:

**z<sub>n+1</sub> = z<sub>n</sub><sup>2</sup> + c**

mit dem Anfangswert:

**z<sub>0</sub> = 0**

Da für die grafische Darstellung mit x- und y-Koordinaten gearbeitet wird, kann die Berechnung in einen Real- und einen Imaginärteil aufgeteilt werden.

Dabei ist:

- **c<sub>x</sub>** – x-Koordinate des zu untersuchenden Punktes
- **c<sub>y</sub>** – y-Koordinate des zu untersuchenden Punktes
- **x<sub>n</sub>** – aktueller x-Wert der Iteration
- **y<sub>n</sub>** – aktueller y-Wert der Iteration

Die Werte **c<sub>x</sub>** und **c<sub>y</sub>** bleiben während aller Iterationen für einen Pixel gleich.

---

## Startwerte

Jede Berechnung beginnt mit:

**x<sub>0</sub> = 0**

**y<sub>0</sub> = 0**

---

## Iterationsformeln

Die neuen Werte werden mit folgenden Formeln berechnet:

**x<sub>n+1</sub> = x<sub>n</sub><sup>2</sup> - y<sub>n</sub><sup>2</sup> + c<sub>x</sub>**

**y<sub>n+1</sub> = 2 · x<sub>n</sub> · y<sub>n</sub> + c<sub>y</sub>**

Das Ergebnis einer Iteration wird als Ausgangswert für die nächste Iteration verwendet.

Beispielsweise:

### 1. Iteration

**x<sub>1</sub> = x<sub>0</sub><sup>2</sup> - y<sub>0</sub><sup>2</sup> + c<sub>x</sub>**

**y<sub>1</sub> = 2 · x<sub>0</sub> · y<sub>0</sub> + c<sub>y</sub>**

### 2. Iteration

**x<sub>2</sub> = x<sub>1</sub><sup>2</sup> - y<sub>1</sub><sup>2</sup> + c<sub>x</sub>**

**y<sub>2</sub> = 2 · x<sub>1</sub> · y<sub>1</sub> + c<sub>y</sub>**

Dieser Vorgang wird wiederholt, bis entweder der Grenzwert überschritten oder die maximale Anzahl an Iterationen erreicht wurde.

---

## Abstand vom Ursprung

Nach jeder Iteration wird der Abstand des berechneten Punktes vom Ursprung bestimmt:

**a<sub>n</sub> = √(x<sub>n</sub><sup>2</sup> + y<sub>n</sub><sup>2</sup>)**

Für die Mandelbrotmenge wird ein Grenzwert von **2** verwendet.

Solange

**a<sub>n</sub> ≤ 2**

gilt, wird weiter iteriert.

Sobald

**a<sub>n</sub> > 2**

gilt, wächst die Folge unbeschränkt und der untersuchte Punkt gehört **nicht zur Mandelbrotmenge**.

Da nicht unendlich viele Iterationen durchgeführt werden können, wird zusätzlich eine maximale Anzahl an Iterationen festgelegt.

Wird diese maximale Anzahl erreicht, ohne dass der Grenzwert überschritten wurde, wird der Punkt für die grafische Darstellung als zur Mandelbrotmenge gehörend behandelt.

---
