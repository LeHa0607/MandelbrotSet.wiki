# Calculation Example

In this example, the calculation is performed for a Canvas with a size of **600 × 600 pixels**.

The following values are used:

| Property | Value |
|---|---:|
| Width | 600 px |
| Height | 600 px |
| Escape radius | 2 |
| Maximum iterations | 100 |
| x<sub>min</sub> | -2 |
| x<sub>max</sub> | 1 |
| y<sub>min</sub> | -1.5 |
| y<sub>max</sub> | 1.5 |

First, pixel `(0, 0)` is examined.

---

# Pixel (0, 0)

## 1. Calculate Coordinates

For the first pixel:

**p<sub>x</sub> = 0**

**p<sub>y</sub> = 0**

### x-Coordinate

**c<sub>x</sub> = -2 + 0 / 600 * 3**

**c<sub>x</sub> = -2**

### y-Coordinate

**c<sub>y</sub> = 1.5 - 0 / 600 * 3**

**c<sub>y</sub> = 1.5**

Therefore, pixel **(0, 0)** corresponds to the Mandelbrot point **(-2, 1.5)**

---

## 2. Iterations

### Initial Values

**x<sub>0</sub> = 0**

**y<sub>0</sub> = 0**

The coordinates of the examined point remain constant:

**c<sub>x</sub> = -2**

**c<sub>y</sub> = 1.5**

### 1st Iteration

Calculate x:

**x<sub>1</sub> = 0<sup>2</sup> - 0<sup>2</sup> - 2**

**x<sub>1</sub> = -2**

Calculate y:

**y<sub>1</sub> = 2 * 0 * 0 + 1.5**

**y<sub>1</sub> = 1.5**

The result of the first iteration is: **(-2, 1.5)**

---

## 3. Calculate the Distance

**a<sub>1</sub> = √((-2)<sup>2</sup> + (1.5)<sup>2</sup>)**

**a<sub>1</sub> = √(4 + 2.25)**

**a<sub>1</sub> = √6.25**

**a<sub>1</sub> = 2.5**

Since **2.5 > 2** the escape radius has already been exceeded after the first iteration.

The calculation for this pixel can therefore be stopped.

The Mandelbrot point **(-2, 1.5)** does not belong to the Mandelbrot set.

The pixel is colored depending on the number of iterations required.

---

# Pixel (1, 0)

The calculation now starts again for the next pixel.

## 1. Calculate Coordinates

For this pixel:

**p<sub>x</sub> = 1**

**p<sub>y</sub> = 0**

### x-Coordinate

**c<sub>x</sub> = -2 + 1 / 600 * 3**

**c<sub>x</sub> = -1.995**

### y-Coordinate

**c<sub>y</sub> = 1.5 - 0 / 600 * 3**

**c<sub>y</sub> = 1.5**

Therefore, pixel **(1, 0)** corresponds to the Mandelbrot point **(-1.995, 1.5)**

---

## 2. Iterations

The iteration values are reset for the new pixel:

**x<sub>0</sub> = 0**

**y<sub>0</sub> = 0**

The new constant values are:

**c<sub>x</sub> = -1.995**

**c<sub>y</sub> = 1.5**

### 1st Iteration

Calculate x:

**x<sub>1</sub> = 0<sup>2</sup> - 0<sup>2</sup> - 1.995**

**x<sub>1</sub> = -1.995**

Calculate y:

**y<sub>1</sub> = 2 * 0 * 0 + 1.5**

**y<sub>1</sub> = 1.5**

The result of the first iteration is: **(-1.995, 1.5)**

---

## 3. Calculate the Distance

**a<sub>1</sub> = √((-1.995)<sup>2</sup> + (1.5)<sup>2</sup>)**

**a<sub>1</sub> = √(3.980025 + 2.25)**

**a<sub>1</sub> = √6.230025**

**a<sub>1</sub> ≈ 2.496**

Since **2.496 > 2** the escape radius has been exceeded after the first iteration.

The Mandelbrot point **(-1.995, 1.5)** does not belong to the Mandelbrot set.

The pixel is colored depending on the number of iterations required.

---

## Process for the Remaining Pixels

The same process is repeated for every pixel:

1. Select the pixel position
2. Convert the pixel position into **c<sub>x</sub>** and **c<sub>y</sub>**
3. Set **x<sub>0</sub> = 0** and **y<sub>0</sub> = 0**
4. Perform the Mandelbrot iteration
5. Calculate the distance from the origin
6. Stop if the escape radius is exceeded
7. Stop if the maximum number of iterations is reached
8. Color the pixel according to the result
9. Continue with the next pixel

---