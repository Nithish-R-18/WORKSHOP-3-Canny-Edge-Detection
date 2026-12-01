# WORKSHOP 3 – EDGE DETECTION USING CANNY EDGE DETECTOR

**Name:** NITHISH R  
**Register Number:** 212225230202

## Aim
To detect the edges in an image using the Canny Edge Detection technique with OpenCV.

## Requirements
- Python
- Jupyter Notebook / Anaconda
- OpenCV library
- Matplotlib library
- Input image (`my photo.jpeg`)

## Explanation
Edge detection is an image processing technique used to identify the boundaries of objects in an image.

In this workshop, the input image is converted into grayscale and smoothed using Gaussian Blur. Then, the Canny Edge Detector is applied to detect the edges. Finally, the original image and detected edges are displayed using Matplotlib.

## Procedure
1. Import the required libraries.
2. Read the input image in grayscale.
3. Apply Gaussian Blur to reduce noise.
4. Apply the Canny Edge Detector.
5. Display the original image and detected edges.

## Step 1: Import the Required Libraries

```python
import cv2
import matplotlib.pyplot as plt
```

## Step 2: Read the Input Image

```python
img = cv2.imread('my photo.jpeg', cv2.IMREAD_GRAYSCALE)
```

## Step 3: Apply Gaussian Blur

Gaussian Blur is used to reduce noise and unwanted details before edge detection.

```python
blurred = cv2.GaussianBlur(img, (5, 5), 0)
```

## Step 4: Apply Canny Edge Detection

The Canny function detects edges using lower and upper threshold values.

```python
edges = cv2.Canny(blurred, 50, 150)
```

## Step 5: Display the Original Image and Detected Edges

```python
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```
## Output

### Original Image


<img width="393" height="527" alt="Screenshot 2026-12-01 190014" src="https://github.com/user-attachments/assets/78105362-d10f-474e-831d-9e3984fd91cf" />


### Detected Edges


<img width="412" height="537" alt="Screenshot 2026-12-01 190021" src="https://github.com/user-attachments/assets/f7a33f7e-dc29-4e72-9334-c1f10d16a19c" />


## Result

Thus, edge detection was performed successfully using the Canny Edge Detection technique in OpenCV. The edges in the input image were detected and displayed.
