# Pixels and Coordinates

To display the Mandelbrot set on an HTML Canvas, each pixel of the Canvas has to be mapped to a point in the complex plane.

For the initial visualization, the following section of the complex plane is used:

**x-range:**

-2 ≤ x ≤ 1

**y-range:**

-1.5 ≤ y ≤ 1.5

---

## Size of the Ranges

The width of the x-range is:

**1 - (-2) = 3**

The height of the y-range is:

**1.5 - (-1.5) = 3**

Both ranges therefore cover **3 units**.

---

## Calculating the x-Coordinate

The x-position of a pixel is converted into a coordinate in the complex plane using:

**c<sub>x</sub> = x<sub>min</sub> + p<sub>x</sub> / W * (x<sub>max</sub> - x<sub>min</sub>)**

Where:

- **p<sub>x</sub>** – x-position of the pixel
- **W** – width of the Canvas
- **x<sub>min</sub>** – minimum displayed x-coordinate
- **x<sub>max</sub>** – maximum displayed x-coordinate

For the range from -2 to 1:

**c<sub>x</sub> = -2 + p<sub>x</sub> / W * 3**

---

## Calculating the y-Coordinate

The y-position of a pixel is converted using:

**c<sub>y</sub> = y<sub>max</sub> - p<sub>y</sub> / H * (y<sub>max</sub> - y<sub>min</sub>)**

Where:

- **p<sub>y</sub>** – y-position of the pixel
- **H** – height of the Canvas
- **y<sub>min</sub>** – minimum displayed y-coordinate
- **y<sub>max</sub>** – maximum displayed y-coordinate

For the range from -1.5 to 1.5:

**c<sub>y</sub> = 1.5 - p<sub>y</sub> / H * 3**

---

## Why Is the y-Value Subtracted?

The coordinate system of an HTML Canvas is different from a mathematical coordinate system.

In a mathematical coordinate system, y-values increase upwards.

On an HTML Canvas, however, the origin is located in the top-left corner and the pixel position `y` increases downwards.

Therefore, the direction of the y-axis has to be reversed when converting the pixel position.

---

## From Pixel to Mandelbrot Point

For each pixel, two values are calculated:

**Pixel (p<sub>x</sub>, p<sub>y</sub>)**

↓

**Mandelbrot point (c<sub>x</sub>, c<sub>y</sub>)**

The values **c<sub>x</sub>** and **c<sub>y</sub>** are then used for the Mandelbrot iterations and remain constant during all iterations for that pixel.

Once the calculation for the pixel is finished, the next pixel is mapped to a new point and the calculation starts again.

---