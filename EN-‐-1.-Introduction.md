# Introduction

The **Mandelbrot set** is a mathematical set named after the mathematician **Benoît Mandelbrot**.

It describes the set of complex numbers `c` for which the sequence

**z<sub>n+1</sub> = z<sub>n</sub><sup>2</sup> + c**

with the initial value

**z<sub>0</sub> = 0**

remains bounded.

When the Mandelbrot set is represented geometrically, it forms a **fractal**.

---

## Basic Idea of the Visualization

To create an image of the Mandelbrot set, each pixel of an image is mapped to a point in the complex plane.

The Mandelbrot iteration is then performed for each of these points.

If the resulting sequence remains bounded, the corresponding pixel is usually colored black.

If the values start to "escape" and exceed the escape radius, the number of iterations required can be used to determine the color of the pixel.

This creates the characteristic visualization of the Mandelbrot set.
<img width="500" height="375" alt="image" src="https://github.com/user-attachments/assets/c5909cc0-524a-417b-a6e2-dd5968db1503" />

---

## Sources

- [Wikipedia – Mandelbrot Set](https://en.wikipedia.org/wiki/Mandelbrot_set)
- [Mathematische Basteleien – Apfelmännchen](https://www.mathematische-basteleien.de/apfelmaennchen.htm)
- [Mathematik Alpha – Vergrößerung an der Mandelbrotmenge](https://mathematikalpha.de/vergroesserung-an-der-mandelbrotmenge)

---