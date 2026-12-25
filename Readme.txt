Caltech-101 CNN Classifier & Webcam ROI Capture 
================================================================


Download the Caltech101 Dataset in the same location as the .ipynb file
https://www.kaggle.com/datasets/imbikramsaha/caltech-101?resource=download

Caltech101.zip -> Unzip it in the same location 
ANN.ipynb -> run after installing the dependencies -> OpenCV , Keras, Tensorflow , Numpy, Matplotlib
Click on the First Cell -> Wait for it to create the model
Click on the Second Cell to Capture Image by pressing "c" -> Press q once to crop and q again to save 
Click on the Third Cell after the image has been cropped

A small computer vision and deep learning workspace combining:
- A Keras/TensorFlow Convolutional Neural Network (CNN) trained on grayscale Caltech-101 images (Notebook cells)
- An interactive OpenCV webcam capture and center-crop utility (Notebook cell 54)
- A real-time webcam frontal face detector using OpenCV Haar Cascades (Computer Vision Part.py + haarcascade_frontalface_default.xml)

Training & Evaluation Summary (Increased since last compute)
---------------------------------------

* Dataset split reported by generator: 7,101 training images and 1,726 validation images across 97 classes (validation_split=0.2, color_mode='grayscale', class_mode='sparse')
* Architecture: Conv2D(32) -> MaxPooling2D -> Conv2D(64) -> MaxPooling2D -> Conv2D(128) -> Flatten -> Dense(128) -> Dense(num_classes, softmax)
* Training progression (5 epochs, Adam):

Epoch | Train Loss | Train Accuracy | Val Loss | Val Accuracy
------+------------+----------------+----------+-------------
1     | 3.4922     | 0.2822         | 2.9309   | 0.3621
2     | 2.4989     | 0.4402         | 2.3824   | 0.4623
3     | 1.9564     | 0.5357         | 2.1142   | 0.5098
4     | 1.5743     | 0.6119         | 2.1133   | 0.5301
5     | 1.2673     | 0.6799         | 1.9573   | 0.5527

* SavedModel evaluation: loss: 1.9788, accuracy: 0.5521 (reported Test Accuracy: 0.55)

Setup
-----

pip install tensorflow keras opencv-python numpy matplotlib

Usage
-----

1. Real-Time Face Detection
Place haarcascade_frontalface_default.xml at the path referenced in Computer Vision Part.py (or update the path in the script), then run:

python "Computer Vision Part.py"

Press 'q' to quit.

2. Webcam Capture & Cropping (Notebook Cell 54)
* '1' / '2': Switch between Rectangle and Square overlay modes
* 'c': Save current frame to C:\Users\adity\captured_image.jpg
* 'p': Display a centered ROI preview (requires captured_image to have been captured first)
* 'q': Exit the live loop and run the follow-up crop block to write C:\Users\adity\OneDrive\Documents\croppedimage.jpg

3. Train & Predict (Notebook Cells 44 & 55)
Run Cell 44 to train and export the SavedModel, then run Cell 55 to classify croppedimage.jpg.

