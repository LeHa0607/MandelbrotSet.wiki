# Einführung

Die **Mandelbrotmenge** ist eine mathematische Menge, die nach dem Mathematiker **Benoît Mandelbrot** benannt wurde.

Sie beschreibt die Menge der komplexen Zahlen `c`, für die die durch

**z<sub>n+1</sub> = z<sub>n</sub><sup>2</sup> + c**

mit dem Anfangswert

**z<sub>0</sub> = 0**

definierte Folge nicht gegen unendlich wächst.

Wird die Mandelbrotmenge grafisch dargestellt, entsteht ein **Fraktal**, das aufgrund seiner charakteristischen Form im Deutschen auch als **Apfelmännchen** bezeichnet wird.

---

## Grundidee der Darstellung

Um aus der mathematischen Mandelbrotmenge ein Bild zu erzeugen, wird jedem Pixel eines Bildes ein Punkt der komplexen Ebene zugeordnet.

Für jeden dieser Punkte wird anschließend die Mandelbrot-Iteration durchgeführt.

Bleibt die dabei entstehende Zahlenfolge beschränkt, wird der entsprechende Pixel üblicherweise schwarz dargestellt.

Überschreitet der Betrag während der Berechnung einen festgelegten Grenzwert, kann die Anzahl der bis dahin benötigten Iterationen verwendet werden, um dem Pixel eine Farbe zuzuweisen.

Dadurch entsteht die typische Darstellung der Mandelbrotmenge.

<img width="500" height="281" alt="image" src="https://github.com/user-attachments/assets/d9a589bb-7f23-4570-9b76-8be83f2f8923" />

---

## Quellen

- [Wikipedia – Mandelbrot-Menge](https://de.wikipedia.org/wiki/Mandelbrot-Menge)
- [Mathematische Basteleien – Apfelmännchen](https://www.mathematische-basteleien.de/apfelmaennchen.htm)
- [Mathematik Alpha – Vergrößerung an der Mandelbrotmenge](https://mathematikalpha.de/vergroesserung-an-der-mandelbrotmenge)

---
