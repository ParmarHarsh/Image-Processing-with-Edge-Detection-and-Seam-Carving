# Image Processing with Edge Detection and Seam Carving

## Project Overview

This project implements fundamental computer vision algorithms for image processing, specifically Canny edge detection and seam carving. It demonstrates how to extract edges from images and perform content-aware resizing using dynamic programming. The implementations are built from scratch using PyTorch and Kornia, providing a hands-on exploration of image processing techniques.

## Features

- **Basic Canny Edge Detection**: Implements Gaussian smoothing, gradient computation with Sobel filters, non-maximum suppression, and binary thresholding
- **Canny with Hysteresis Thresholding**: Extends the basic implementation with double thresholding and connectivity analysis using BFS
- **Seam Carving**: Content-aware image resizing that removes low-energy seams to minimize distortion
- **Visualization**: Displays original images alongside processed results for comparison

## Tech Stack

- **Language**: Python
- **Libraries**: PyTorch, Kornia (computer vision), Matplotlib (plotting)
- **Environment**: Jupyter Notebooks

## Project Architecture

The project is structured as modular Jupyter notebooks:

- `canny_edge_detection.ipynb`: Contains the basic Canny edge detection function
- `canny_edge_detection_full.ipynb`: Extends the basic implementation with hysteresis thresholding
- `seam_carving.ipynb`: Implements the seam carving algorithm for image resizing
- `image_processing.ipynb`: Demonstrates the algorithms on sample images

The workflow follows a functional approach where each algorithm is encapsulated in reusable functions that take numpy arrays as input and return processed tensors.

## Setup & Installation

### Prerequisites
- Python 3.7+
- PyTorch
- Kornia
- Matplotlib

### Installation
1. Clone the repository
2. Install dependencies:
   ```bash
   pip install torch kornia matplotlib
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

## Usage

1. Open `image_processing.ipynb` in Jupyter
2. Run the cells to load sample images (bowl-of-fruit.jpg, desert-fox.jpg, York.jpg, Mountains.jpg)
3. Execute the edge detection cells to see Canny results
4. Run the seam carving cells to observe content-aware resizing

The notebook includes visualization code that displays original images alongside processed outputs.

## Results

The project includes sample output images demonstrating:
- Edge detection on a bowl of fruit and desert fox images
- Seam-carved resizing of mountain and cityscape images to various dimensions

Results show clean edge extraction and distortion-minimizing resizing that preserves important image content.

## Key Learnings

This project demonstrates:
- Gradient-based edge detection algorithms
- Dynamic programming for optimal seam finding
- Image processing pipeline implementation
- Computer vision concepts using deep learning frameworks
- Algorithm optimization through non-maximum suppression and hysteresis

## Future Improvements

- Implement additional edge detection algorithms (Sobel, Prewitt)
- Add performance optimizations using GPU acceleration
- Extend to video processing applications
- Include quantitative evaluation metrics for edge detection accuracy