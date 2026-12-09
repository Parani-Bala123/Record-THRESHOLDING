# Experiment 8: Image Thresholding

### Name: Parani Bala M
### Reg.no: 212224230192

## Aim
To load an input image, convert it into grayscale, and display the original image using Python and OpenCV as part of image thresholding implementation.

## Objectives
- To import OpenCV, NumPy, and Matplotlib libraries.
- To read an input image using OpenCV.
- To convert a color image into a grayscale image.
- To convert the BGR image format into RGB for proper display.
- To display the original image using Matplotlib.

## Algorithm
1. Start the program.
2. Import OpenCV, NumPy, and Matplotlib libraries.
3. Read the input image using `cv2.imread()`.
4. Convert the input image into grayscale using `cv2.cvtColor()`.
5. Create a subplot using Matplotlib.
6. Convert the original image from BGR to RGB format.
7. Display the original image with the title "Original Image".
8. Hide the axis values.
9. Stop the program.

## Program

### 1. Import Required Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('Qn8_thresholding.tif')  # Replace with your image file path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # Convert to grayscale

plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert from BGR to RGB for display
plt.title("Original Image")
plt.axis('off')

_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)
adaptive_thresholded = cv2.adaptiveThreshold(gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)
_, otsu_thresholded = cv2.threshold(gray_image, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)

# Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')

# Otsu's Method
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')

# Show the plot
plt.tight_layout()
plt.show()
```
## Output:
<img width="1220" height="277" alt="image" src="https://github.com/user-attachments/assets/8843911f-c814-49de-b606-eed429b4da4e" />
<img width="1237" height="545" alt="image" src="https://github.com/user-attachments/assets/b9088ab7-062d-467a-9425-f28c60c9738a" />


## Result
The input image was successfully loaded using OpenCV and converted into grayscale. The original image was displayed using Matplotlib after converting its color format from BGR to RGB.
