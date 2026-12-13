# Face Mask Detection using Deep Learning

## Project Overview
This project develops a computer vision system to detect whether a person is wearing a face mask or not.  
The solution is designed for potential use in healthcare environments where monitoring mask compliance is important.

The model classifies facial images into two categories:
- With mask  
- Without mask  

---

## Data

- Training and validation: "Real-time Face Mask Detection using openCV" (Kaggle), 1,376 images (690 with mask, 686 without), split into 1,101 for training and 275 for validation.
- Test: an independent image dataset from a different source, balanced between both classes (260 images evaluated).

---

## Approach

- Image preprocessing (resizing to 150x150, normalization)
- Data augmentation on the training set (rotation, shift, shear, zoom, flip)
- Convolutional neural network (3 convolutional layers, dense layer of 256 neurons, dropout 0.4)
- Comparison against alternative architectures and hyperparameters

## Example Input
![Mask Detection Example](./mask_detection_example.png)
## Model Performance
![Model Accuracy](./model_accuracy.png)

---

## Results

- Validation accuracy: 99.6% (validation loss 0.016).
- Independent test set: 70.4% accuracy. The model classified 127 of 130 "without mask" images correctly, but only 56 of 130 "with mask" images.
- The gap between validation and test shows that the model does not yet generalize well to images from a new source. More varied training data is the next step before any real deployment.

---

## How to run

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luisdapardo/DataScience-Projects/blob/main/Computer-Vision/face_mask_detection_model.ipynb)

1. Open the notebook in Colab with the badge above.
2. Select a GPU runtime: Runtime > Change runtime type > T4 GPU.
3. Run all cells. Both datasets are downloaded automatically from Kaggle with `kagglehub`, and the balanced test set is built by code.

The hyperparameter experiments are switched off by default (`RUN_EXPERIMENTS = False`) because they take several hours. Set it to `True` to run them again.

To run it locally instead: `pip install -r requirements.txt`.

---

## Technologies Used

- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  

---

## Repository Structure

```text
Computer-Vision/
├── README.md
├── face_mask_detection_model.ipynb
├── requirements.txt
├── mask_detection_example.png
└── model_accuracy.png
```
