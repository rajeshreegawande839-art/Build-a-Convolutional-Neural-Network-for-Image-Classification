•Project Overview
This project implements a Convolutional Neural Network (CNN) from scratch to classify images from the CIFAR-10 dataset. The model is built using TensorFlow and Keras, applying data augmentation and regularization to ensure robust performance. This project demonstrates the ability to design deep learning architectures, manage overfitting, and evaluate models using standard classification metrics.

•Dataset
The CIFAR-10 dataset consists of 60,000 32x32 color images in 10 different classes (airplanes, automobiles, birds, cats, deer, dogs, frogs, horses, ships, and trucks). It is built directly into the TensorFlow library, allowing for seamless downloading and preprocessing.

•Model Architecture
The CNN is designed with the following structure:
Three Convolutional Layers: Each layer uses a 3x3 kernel and ReLU activation to extract hierarchical features from the raw pixels.
Pooling Layers: Max pooling is applied after each convolutional layer to reduce spatial dimensions and computational load.
Fully Connected Layers: The output is flattened and passed through a dense layer with ReLU activation.
Regularization: A Dropout layer with a rate of 0.5 is included to prevent the model from memorizing the training data.
Output Layer: A final dense layer with 10 neurons and Softmax activation to output class probabilities.

•Training Details
Data Augmentation: The ImageDataGenerator is used to apply random rotations, width/height shifts, and horizontal flips. This creates a more diverse training set and improves generalization.
Early Stopping: To prevent overfitting, an EarlyStopping callback monitors validation loss. If the loss does not improve for 3 consecutive epochs, training stops and restores the best weights.
Optimizer: Adam optimizer is used with sparse categorical crossentropy loss.

•Evaluation
After training, the model generates predictions on the test set and outputs the following metrics:
Classification Report: Provides precision, recall, and F1-score for each of the 10 classes.
Confusion Matrix: A visual heatmap showing exactly where the model is making correct and incorrect predictions.

•How to Run This Project

Install the required libraries by running: pip install tensorflow matplotlib seaborn scikit-learn

Open the Jupyter Notebook named CNN_Image_Classifier.ipynb.

Run the cells sequentially. The notebook will automatically download the dataset, train the model and display the evaluation metrics and graphs.

