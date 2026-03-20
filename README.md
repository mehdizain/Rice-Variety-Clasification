Rice Variety Classification using ANN
1. Project Overview
This project implements a Multi-Layer Perceptron (MLP) Artificial Neural Network to classify five distinct varieties of rice. The model focuses on identifying grain types based on flattened pixel data and morphological features.

2. Dataset Structure
The dataset is processed from a compressed archive. For the code to execute, the structure should follow:

Root: Rice_Image_Dataset/

Classes: Arborio, Basmati, Ipsala, Jasmine, Karacadag

3. Model Architecture
The solution uses a Sequential ANN with the following configuration:

Input: Flattened layer (30,000 features from 100x100 RGB images).

Hidden Layers: * Dense (1024 neurons, ReLU) + Dropout (0.2)

Dense (512 neurons, ReLU)

Dense (256 neurons, ReLU)

Output: Dense (5 neurons, Softmax)

4. Usage Instructions
Mount Drive: Ensure your Google Drive is connected in Colab.

Pathing: Update the zip_path variable to point to your Rice_Image_Dataset.zip.

Hardware: Use GPU acceleration (T4 or better) for faster training.

Execution: Run the notebook cells to extract data, train the model, and generate evaluation metrics.

5. Files Generated
rice_ann_model.h5: The trained model weights.

train_history.pkl: A serialized pickle file containing training/validation logs for plotting.