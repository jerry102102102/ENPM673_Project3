# ENPM673 Project 3: Panorama Stitching

This repository contains a notebook-centered implementation of panorama stitching for four outdoor images.

The main deliverable is:

- `project3_panorama.ipynb`

The notebook implements two pipelines:

- OpenCV pipeline using OpenCV's built-in stitcher.
- Custom pipeline implementing feature extraction, feature matching, RANSAC homography estimation, global transform chaining, warping, feathering blending, and auto-cropping.

## Setup with uv

Install the environment:

```bash
uv sync
```

Start Jupyter:

```bash
uv run jupyter lab
```

or:

```bash
uv run jupyter notebook
```

Then open `project3_panorama.ipynb` and run all cells.

## Expected Input

The notebook expects the four input images to be available in:

```text
input/img1.jpg
input/img2.jpg
input/img3.jpg
input/img4.jpg
```

The image order is preserved and only consecutive pairs are matched:

- `img1` to `img2`
- `img2` to `img3`
- `img3` to `img4`

## Notebook Structure

The notebook is organized as:

1. Title and overview
2. Imports
3. Environment and path setup
4. Configuration
5. Load and preview images
6. Optional resize and crop preprocessing
7. OpenCV stitching pipeline
8. Custom stitching pipeline
9. Final comparison
10. Save outputs

## Why SIFT

The custom pipeline uses SIFT by default because the scene contains building edges, tree textures, railings, and lighting changes. SIFT is usually more stable than ORB for this type of outdoor panorama because it handles scale changes and illumination variation better.

ORB is kept as a fallback option in the notebook.

## Outputs

Running the notebook writes:

```text
data/output/opencv_panorama.jpg
data/output/custom_panorama.jpg
data/output/matches/
data/output/warped/
data/output/debug/
```

The notebook also displays the input images, cropped images, keypoints, matches, warped images, and final panoramas.

## Known Limitations

- Nearby objects can cause parallax, especially the building on the right side of the last image.
- Reflections from glass can create unstable feature matches.
- The sky may not provide enough visual features.
- The roof edge, railing, and repeated vegetation can create incorrect matches.
- The custom pipeline assumes the input images are ordered from left to right or right to left with sufficient overlap between consecutive frames.
