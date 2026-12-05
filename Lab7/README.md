# Lab 7 - Spatial Filtering

## Files
| File | Description |
|---|---|
| `Lab_7_A_Laplacian_Filter.ipynb` | Image sharpening with a manual Laplacian kernel and `cv2.Laplacian` |
| `Lab_7_B_Maths_Statistics_Filters.ipynb` | Noise models, mean filters and order-statistics filters |
| `moon.jpg`, `noise.jpg`, `saltPepper.jpg` | Input images |

## Run
```bash
pip install opencv-python numpy matplotlib jupyter
jupyter notebook
```
Keep the images in the same folder as the notebooks.

## Lab 7(A)
The kernel has a negative center, so the sharpened image is `original - Laplacian`, clipped to [0, 255].
The second method applies a Gaussian blur first to reduce noise.

## Lab 7(B)
| Filter | Suited for |
|---|---|
| Arithmetic mean | Gaussian and uniform noise, blurs edges |
| Geometric mean | Gaussian noise, tends to keep more detail than arithmetic mean |
| Harmonic mean | Salt noise and Gaussian noise, fails on pepper noise |
| Contraharmonic (Q > 0) | Pepper noise |
| Contraharmonic (Q < 0) | Salt noise |
| Median | Salt and pepper noise |
| Max | Pepper noise |
| Min | Salt noise |
| Midpoint | Gaussian and uniform noise |
