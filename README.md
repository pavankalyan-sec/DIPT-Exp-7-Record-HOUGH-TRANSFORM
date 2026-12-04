## Exp-7-Record-HOUGH-TRANSFORM

## Developed By
## Name: Pavan Kalyan P
## Register No: 212225240104


## Aim

To write a Python program to detect and link edges by identifying straight lines in an image using the Probabilistic Hough Transform.

---

## Software Required

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (`cv2`)
- NumPy
- Matplotlib

---

## Algorithm

### Step 1:
Import all the necessary modules required for the program, including OpenCV, NumPy, and Matplotlib.

### Step 2:
Load an image using `cv2.imread()` from the OpenCV module.

### Step 3:
Convert the input image into a grayscale image using `cv2.cvtColor()`.

### Step 4:
Apply the Canny edge detection operator using `cv2.Canny()` to detect edges in the grayscale image.

### Step 5:
Use the `cv2.HoughLinesP()` function to detect straight-line coordinates from the edge-detected image.

### Step 6:
Use a `for` loop to extract the coordinates `(x1, y1, x2, y2)` of each detected line.

### Step 8:
Display the input image, grayscale image, Canny edge detection output, and final Hough Transform result using Matplotlib.

---

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Load the image using imread() from cv2 module
image = cv2.imread('Rithesh.jpeg')  # Replace 'image.jpg' with your image path

# Step 3: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')

plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

# Step 4: Using Canny operator from cv2, detect the edges of the image
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150

# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')

# Step 5: Using the HoughLinesP(), detect line coordinates for every point in the image
# The parameters of HoughLinesP are: image, resolution, threshold, minLineLength, maxLineGap
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)

# Step 6: Using a for loop, draw the lines on the original image using the detected coordinates
# The lines variable contains the endpoints of the detected lines
for line in lines:
    x1, y1, x2, y2 = line.ravel()  # Unpacking the line coordinates
    cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)  # Draw green lines with thickness of 2

# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')
```

---

## Output

### 1. Input Image 

<img width="282" height="402" alt="image" src="https://github.com/user-attachments/assets/c0cbb436-88ca-4ead-9be0-d63a0f90044f" />


### 2. Grayscale Image

<img width="286" height="408" alt="image" src="https://github.com/user-attachments/assets/3d8e6ad6-b57a-4a7f-972a-e07e714690bb" />


### 3. Canny Edge Detector Output

<img width="290" height="410" alt="image" src="https://github.com/user-attachments/assets/8e9212fb-cbd7-4429-980b-6ce520a6c8f1" />

### 4. Hough Transform Result

<img width="285" height="405" alt="image" src="https://github.com/user-attachments/assets/a4f62994-b1e7-4632-95dd-da04d5af5b4d" />

---

## Result

Thus, edge linking and straight-line detection were successfully performed using the Probabilistic Hough Transform in OpenCV. The detected lines were drawn on the original image and the results were displayed using Matplotlib.
