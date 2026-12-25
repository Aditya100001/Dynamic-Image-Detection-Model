Caltech-101 CNN Classifier & Webcam ROI Capture / Face Detection
================================================================

A small computer vision and deep learning workspace combining:
- A Keras/TensorFlow Convolutional Neural Network (CNN) trained on grayscale Caltech-101 images (Notebook cells)
- An interactive OpenCV webcam capture and center-crop utility (Notebook cell 54)
- A real-time webcam frontal face detector using OpenCV Haar Cascades (Computer Vision Part.py + haarcascade_frontalface_default.xml)

Files
-----

* Jupyter Notebook (source: 10)
  - Cell 44: Trains a grayscale CNN on 101_ObjectCategories (64x64, 5 epochs), saves the model to C:\Users\adity\OneDrive\Documents\a, and evaluates validation/test accuracy.
  - Cell 55: Loads the saved model, runs inference on C:\Users\adity\OneDrive\Documents\croppedimage.jpg, and plots the prediction with matplotlib.
  - Cell 54: Opens the webcam (cv2.VideoCapture(0)), draws a toggleable ROI guide, saves captures/crops, and contains a second cv2 block that crops captured_image.jpg to croppedimage.jpg.
* Computer Vision Part.py: Captures live webcam frames, converts them to grayscale, runs CascadeClassifier.detectMultiScale, and draws blue bounding boxes around detected faces.
* haarcascade_frontalface_default.xml: Pre-trained OpenCV Haar Cascade XML (24x24, 25 stages, AdaBoost frontal face detector, Intel License Agreement).

Training & Evaluation Summary (Cell 44)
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

Known Issues & Portability Notes
--------------------------------

* Hardcoded Windows paths: base_dir, model save/load paths, captured_image.jpg, croppedimage.jpg, and the cascade XML path are Windows-specific (C:\...).
* Missing import in Cell 55: ImageDataGenerator is used in Cell 55 without being imported in that cell (it relies on prior notebook execution state).
* Color-mode mismatch in Cell 55 class lookup: train_data in Cell 55 uses color_mode='rgb' (8,827 images across 97 classes), whereas model inference uses color_mode='grayscale'.
* Cell 54 state & cleanup: Pressing 'p' before 'c' raises a NameError because captured_image is only defined on 'c'; cap.release() and cv2.destroyAllWindows() are also duplicated.