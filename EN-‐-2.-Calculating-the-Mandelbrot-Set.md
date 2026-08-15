# Calculating the Mandelbrot Set

The Mandelbrot set is defined using the following iterative formula:

**z<sub>n+1</sub> = z<sub>n</sub><sup>2</sup> + c**

with the initial value:

**z<sub>0</sub> = 0**

For the graphical representation, the calculation can be separated into a real and an imaginary component.

Where:

- **c<sub>x</sub>** – x-coordinate of the point being examined
- **c<sub>y</sub>** – y-coordinate of the point being examined
- **x<sub>n</sub>** – current x-value of the iteration
- **y<sub>n</sub>** – current y-value of the iteration

The values **c<sub>x</sub>** and **c<sub>y</sub>** remain constant during all iterations for a single pixel.

---

## Initial Values

Each calculation starts with:

**x<sub>0</sub> = 0**

**y<sub>0</sub> = 0**

---

## Iteration Formulas

The new values are calculated using:

**x<sub>n+1</sub> = x<sub>n</sub><sup>2</sup> - y<sub>n</sub><sup>2</sup> + c<sub>x</sub>**

**y<sub>n+1</sub> = 2 * x<sub>n</sub> * y<sub>n</sub> + c<sub>y</sub>**

For example:

### 1st Iteration

**x<sub>1</sub> = x<sub>0</sub><sup>2</sup> - y<sub>0</sub><sup>2</sup> + c<sub>x</sub>**

**y<sub>1</sub> = 2 * x<sub>0</sub> * y<sub>0</sub> + c<sub>y</sub>**

### 2nd Iteration

**x<sub>2</sub> = x<sub>1</sub><sup>2</sup> - y<sub>1</sub><sup>2</sup> + c<sub>x</sub>**

**y<sub>2</sub> = 2 * x<sub>1</sub> * y<sub>1</sub> + c<sub>y</sub>**

The result of each iteration is used as the input for the next iteration.

---

## Distance from the Origin

After each iteration, the distance of the calculated point from the origin is determined:

**a<sub>n</sub> = √(x<sub>n</sub><sup>2</sup> + y<sub>n</sub><sup>2</sup>)**

An **escape radius of 2** is used.

As long as **a<sub>n</sub> ≤ 2** the calculation continues, unless the maximum number of iterations has been reached.

As soon as **a<sub>n</sub> > 2** the sequence is guaranteed to escape towards infinity. Therefore, the examined point does **not** belong to the Mandelbrot set.

A larger escape radius can also be used, but this may require additional iterations.

Since the program cannot perform an infinite number of iterations, a maximum number of iterations is defined.

If this maximum is reached without exceeding the escape radius, the point is treated as part of the Mandelbrot set for the visualization.

---
