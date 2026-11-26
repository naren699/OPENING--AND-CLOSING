# OPENING AND CLOSING

## Aim

To implement Opening and Closing operations using Python and OpenCV.

## Software Required

1.  Anaconda -- Python 3.7
2.  OpenCV
3.  NumPy
4.  Matplotlib
5.  Jupyter Notebook / VS Code

## Algorithm

**Step 1:** Import the necessary libraries such as OpenCV, NumPy, and
Matplotlib.

**Step 2:** Create a blank image using NumPy and insert text into the
image using `cv2.putText()`.

**Step 3:** Create a structuring element (kernel) of suitable size using
NumPy.

**Step 4:** Perform the Opening operation using `cv2.morphologyEx()`
with `cv2.MORPH_OPEN`.

**Step 5:** Perform the Closing operation using `cv2.morphologyEx()`
with `cv2.MORPH_CLOSE` and display the input, opening, and closing
images.

## Program

``` python
# Step 1: Import the necessary packages
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Create the text using cv2.putText
image = np.zeros((300, 600), dtype=np.uint8)

cv2.putText(image, 'OPENCV', (100, 180),
            cv2.FONT_HERSHEY_SIMPLEX, 3, 255, 5)

# Step 3: Create the structuring element
kernel = np.ones((5, 5), np.uint8)

# Step 4: Use Opening operation
opening = cv2.morphologyEx(
    image, cv2.MORPH_OPEN, kernel
)

# Step 5: Use Closing operation
closing = cv2.morphologyEx(
    image, cv2.MORPH_CLOSE, kernel
)

# Display the input image
plt.figure(figsize=(12, 4))

plt.subplot(1, 3, 1)
plt.imshow(image, cmap='gray')
plt.title('Input Image')
plt.axis('off')

# Display the result of Opening
plt.subplot(1, 3, 2)
plt.imshow(opening, cmap='gray')
plt.title('Opening')
plt.axis('off')

# Display the result of Closing
plt.subplot(1, 3, 3)
plt.imshow(closing, cmap='gray')
plt.title('Closing')
plt.axis('off')

plt.tight_layout()
plt.show()
```

## Output

### 1. Display the Input Image

The original image containing the text OPENCV is displayed.

### 2. Display the Result of Opening

Opening removes small foreground noise. It is performed using erosion
followed by dilation.

### 3. Display the Result of Closing

Closing fills small holes and gaps in foreground objects. It is
performed using dilation followed by erosion.

<img width="1508" height="293" alt="image" src="https://github.com/user-attachments/assets/a085026b-ea20-4a26-a4e6-c9eaa40673c1" />


## Result

Thus, the Opening and Closing operations are successfully implemented on
an image using Python and OpenCV.

