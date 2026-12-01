---
layout: default
title: Geometric Image Transformations
---

# 03. Geometric Image Transformations

**Topic 3 — Multimedia Transformation and Processing**

**Page Owner:** Student 3

**Name:** 姜羽芯 YU-HSIN, CHIANG

**Student ID:** 1140352

[Back to Homepage](./)

---

## 1. Introduction

Geometric image transformations modify the spatial coordinates of pixels to change the position, orientation, size, or shape of an image. They are widely used in computer vision, image registration, document correction, and multimedia processing.

## 2. Learning Objectives

- Understand common geometric transformations.
- Distinguish affine and perspective transformations.
- Explain coordinate mapping and resampling.
- Understand the relationship between geometric transformations and interpolation.

---

## 3. Fundamental Geometric Transformations

### 3.1 Translation

Translation moves an image horizontally or vertically without changing its shape or orientation.

Coordinate mapping:

- x' = x + tx
- y' = y + ty

Here, tx and ty represent horizontal and vertical displacement.

### 3.2 Rotation

Rotation changes the orientation of an image around a selected center.

For rotation around the origin in Cartesian coordinates:

- x' = x cos(theta) - y sin(theta)
- y' = x sin(theta) + y cos(theta)

Rotation preserves distances and angles, although digital resampling may affect image quality.

### 3.3 Scaling

Scaling changes the size of an image.

- x' = sx × x
- y' = sy × y

Equal scaling factors preserve the aspect ratio, while unequal factors stretch or compress the image.

### 3.4 Affine Transformation

An affine transformation combines linear operations and translation using a 2 × 3 transformation matrix.

It can represent translation, rotation, scaling, and shearing.

Straight lines and parallel relationships are preserved, but angles and lengths may change.

### 3.5 Perspective Transformation

A perspective transformation uses a 3 × 3 homography matrix to represent projective changes between image planes.

It preserves straight lines but does not necessarily preserve parallel lines.

A common application is correcting a document photographed from an oblique angle.

Sources: [1], [2], [3], [5].

---

## 4. Coordinate Mapping and Resampling

### Forward Mapping

Forward mapping calculates the destination coordinates of each source pixel. Rounding and discrete pixel positions may produce gaps or overlapping pixels.

### Inverse Mapping

Inverse mapping determines the corresponding source coordinates for each destination pixel.

This approach avoids the sampling gaps commonly associated with forward mapping.

### Resampling

Mapped coordinates may fall between existing pixels. Interpolation estimates pixel values at these non-integer positions.

Common methods include nearest-neighbor, bilinear, and bicubic interpolation.

Sources: [1], [3], [4].

---

## 5. Coordinate Transformation Diagram

The following diagram illustrates how geometric transformations change the position, orientation, size, and shape of an original image. The dashed outlines represent the original image, while the green shapes represent the transformed results.

![Geometric Image Transformations](images/geometric-transformations/coordinate-transformation.png)

*Figure 1. Coordinate transformation examples illustrating translation, rotation, scaling, affine transformation, and perspective transformation.*

*Source: Original diagram created by Student 3 using Microsoft PowerPoint.*

---

## 6. Connections to Other Topics

### Image Resizing and Interpolation

Geometric transformations often produce non-integer source coordinates. Interpolation determines the corresponding output pixel values.

[Learn more about Image Resizing and Interpolation](image-interpolation.html)

### Efficient Multimedia Processing

Transformation calculations, interpolation complexity, and memory access affect image-processing performance.

[Learn more about Efficient Multimedia Processing](efficient-processing.html)

---

## 7. Annotated References

### [1] Computer Vision: Algorithms and Applications

- **Author:** Richard Szeliski
- **Type:** Academic textbook, 2nd edition, 2022
- **URL:** [Official book website](https://szeliski.org/Book/)
- **Concept supported:** Geometric transformations, coordinate systems, and image alignment.
- **Why read it:** Provides the mathematical foundations needed to understand geometric image transformations.

### [2] Geometric Transformations of Images

- **Organization:** OpenCV
- **Type:** Official technical tutorial, OpenCV 4.x
- **URL:** [OpenCV Tutorial](https://docs.opencv.org/4.x/da/d6e/tutorial_py_geometric_transformations.html)
- **Concept supported:** Translation, rotation, scaling, affine transformation, and perspective transformation.
- **Why read it:** Provides practical explanations and visual examples of common transformation operations.

### [3] Geometric Image Transformations

- **Organization:** OpenCV
- **Type:** Official API documentation, OpenCV 4.x
- **URL:** [OpenCV Technical Documentation](https://docs.opencv.org/4.x/da/d54/group__imgproc__transform.html)
- **Concept supported:** Inverse mapping, interpolation, remapping, and image warping.
- **Why read it:** Explains how geometric transformations are implemented in an established image-processing library.

### [4] skimage.transform

- **Organization:** scikit-image
- **Type:** Official software documentation
- **URL:** [scikit-image Documentation](https://scikit-image.org/docs/stable/api/skimage.transform.html)
- **Concept supported:** Transformation models, coordinate mapping, and image resampling.
- **Why read it:** Helps learners understand different transformation models and their practical implementations.

### [5] Basic Concepts of the Homography Explained with Code

- **Organization:** OpenCV
- **Type:** Official technical tutorial, OpenCV 4.x
- **URL:** [OpenCV Homography Tutorial](https://docs.opencv.org/4.x/d9/dab/tutorial_homography.html)
- **Concept supported:** Homography, perspective transformation, and image alignment.
- **Why read it:** Demonstrates how projective transformations relate to practical computer vision applications.

---

## 8. AI and Source Use

ChatGPT was used to assist with content organization, technical explanations, English drafting, and diagram planning.

Technical claims and references will be reviewed against the original sources before final submission.

---

[Back to Homepage](./)
