 # Parkinson's Disease Diagnosis
Parkinson's disease is a neurological disorder affecting more than 6 million people worldwide.
Diagnosis is commonly performed through clinical assessments and progression scales.
Diagnostic accuracy may vary depending on the medical practitioner's expertise.
Manual assessments can be time-consuming and may lead to variations between examiners.
This project proposes a Computer-Aided Diagnostic System to identify Parkinson's disease using MRI brain images.
The system aims to reduce cross-examiner variability and improve the accuracy and efficiency of differentiating Parkinson's disease (PD) patients from healthy control subjects.
 # Image Enhancement
MRI images in the dataset contain variations in brightness, colour, and noise.
Image enhancement techniques are applied to remove unwanted elements and improve image quality.
Image filtering and histogram equalization are used to enhance contrast and make important features more identifiable.
The image enhancement pipeline consists of the following steps:
RGB to YUV Conversion: Converts RGB images into YUV colour space for better image processing.
Gaussian Blur: Applied to the luminance (Y) channel to reduce noise and pixelation.
CLAHE: Contrast Limited Adaptive Histogram Equalization is applied to the Y channel to improve local image contrast while controlling noise.
Channel Merging: The enhanced Y channel is merged with the U and V channels.
YUV to RGB Conversion: The processed image is converted back to RGB colour space for further processing.

note: to use the image enhancement technique please go to either parkisinsons_first_stage.ipynb or parkinsons_final_stage.ipynb and in the calling of the dataset functio change th eparameter enhance to true
 
 ## First stage :
 # Region of Interest (ROI) Extraction
MRI brain images contain multiple slices with different views and thicknesses of the brain.
Different regions of the brain are analysed to identify the most relevant area for Parkinson's disease detection.
The Substantia Nigra (SN) region is considered the primary region of interest in this study.
The SN region is localized to distinguish between Parkinson's disease (PD) patients and healthy control subjects.
Accurate localization helps improve the detection and classification process.
A custom Convolutional Neural Network (CNN) is used to automatically differentiate images containing the SN region from those that do not.

# First Stage: Substantia Nigra Detection

Identifies and localizes the Substantia Nigra (SN) region in MRI brain images.
Separates MRI images containing the SN region from images without it.
Uses a custom CNN model for automatic SN region detection.
Helps extract the relevant brain region for further analysis.
Final Stage: Classification
Classifies the extracted Substantia Nigra region into two categories:
Parkinson's Disease (PD): Identifies images belonging to Parkinson's disease patients.
Control: Identifies images belonging to healthy individuals.
Uses a modified AlexNet architecture for image classification.
Applies activation at the last convolutional layer to improve feature extraction.
