## Opening-and-Closing-Operations-Using-OpenCV

## Aim:

To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

* The program performs the following operations:

* Morphological Opening
* Morphological Closing
* Software Used
* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

## Algorithm:

## Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

## Step 2:

Create or load an input image containing foreground objects.

## Step 3:

Display the original image.

## Step 4:

Create a structuring element (kernel) of suitable size.

## Step 5: Opening Operation:

* Apply the Opening operation using the structuring element.
* Opening consists of Erosion followed by Dilation.
* Remove small foreground noises while preserving the shape of larger objects.
* Display the opened image.

## Step 6: Closing Operation:

* Apply the Closing operation using the structuring element.
* Closing consists of Dilation followed by Erosion.
* Fill small holes and gaps within foreground objects.
* Display the closed image.

## Step 7:

Compare the original, opened, and closed images.

## Program:

## Developed by: Syed Shamsheer Ali B

## Register Number: 212225220114

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

```
image = np.zeros((500, 500, 3), dtype=np.uint8)
```

```
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Syed Shamsheer Ali', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
```

```
kernel = np.ones((3, 3), np.uint8)
```

```
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB)) 
plt.title("Syed Shamsheer Ali")
plt.axis('off')
```

```
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
```

```
kernel = np.ones((0,5), np.uint8)
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))
plt.title("Opening Operation")
plt.axis('off')
plt.show()
```

```
kernel = np.ones((0,5), np.uint8)
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))
plt.title("Closing Operation")
plt.axis('off')
plt.show()
```

## Output:

## Original Image:

* The input image is displayed.
* The image serves as the source for morphological processing.

## Input Text With Image:

<img width="458" height="497" alt="image" src="https://github.com/user-attachments/assets/c23483d6-16d8-4add-8a0c-aa2014330716" />

## Opening Operation:

<img width="512" height="532" alt="image" src="https://github.com/user-attachments/assets/2cf1c747-8426-4191-b787-d6ba50e1fcac" />


* Original image is displayed.
* Opened image is displayed.
* Small foreground noise is removed.
* Thin protrusions and isolated pixels are eliminated.
* Object boundaries become smoother.

<img width="458" height="497" alt="image" src="https://github.com/user-attachments/assets/c699b53e-25f4-4b87-8e07-1abbefb76cbf" />

## Closing Operation:

<img width="461" height="512" alt="image" src="https://github.com/user-attachments/assets/65d227bd-b3d9-4c6e-9b33-6235ced1a7c7" />

* Original image is displayed.
* Closed image is displayed.
* Small holes and gaps inside objects are filled.
* Broken regions are connected.
* Object boundaries become more continuous.

## Applications:

## Opening:

* Noise removal in binary images.
* Separation of connected objects.
* Preprocessing for object detection.

##  Closing:

* Filling small holes in objects.
* Connecting nearby components.
* Enhancing segmented regions.

## Advantages:

## Opening:

* Removes unwanted foreground noise.
* Preserves major object structures.
* Improves segmentation quality.

## Closing:

* Restores object continuity.
* Eliminates small background gaps.
* Improves object representation.

## Result:

Thus, the morphological operations Opening and Closing are successfully implemented using OpenCV.
