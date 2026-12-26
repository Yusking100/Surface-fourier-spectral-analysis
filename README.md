# Surface Fourier Spectral Analysis & 3D Contour Matching

Reproducible Python experiments and numerical benchmarks evaluating rotation- and lighting-invariant 3D surface recognition, symmetric boundary extensions for open contours, and partial optimal contour assignment.

## Key Experiments & Results

### 1. Real Height-Field Surface Classification (`Task1_real_height_fields.py`)
Evaluates 2D/3D Fourier spectral representations across rotated and reflected real terrain patches, improving geometric classification accuracy from **31.5%** to **90.7%**.

![Task 1 Real Height Fields](task1_real_height_fields.png)

### 2. Boundary Extension for Open Contours (`Task 2_open_contour.py`)
Applies an even symmetric path extension on $[0, 2L_j]$ to eliminate boundary jump discontinuities in truncated open contours, reducing Fourier reconstruction error by **84.1% to 98.9%**.

![Task 2 Open Contour Extension](task2_open_contour_extension.png)

### 3. Multi-Contour Partial Optimal Assignment (`Task 3_multicontour.py`)
Uses the Hungarian algorithm (`scipy.optimize.linear_sum_assignment`) to match multi-contour cross-sections in cluttered scenes with spurious noise loops, maintaining **99.0% to 100.0%** classification accuracy.

![Task 3 Multi-Contour Assignment](task3_multicontour_assignment.png)

## Requirements
* Python 3.9+
* `numpy`, `scipy`, `scikit-image`, `scikit-learn`, `matplotlib`
