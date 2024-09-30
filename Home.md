# Tiny-ML based detection of chewing patterns in a smart eyeglass using non-contact proximity sensors

## Contents
### 1. Introduction
### 2. Insights on dataset
### 3. Machine learning pipeline
### 4. Resource constraining algorithms
### 5. Inference integrated ML pipeline
### 6. Metrics at Inferencing
###       1. Resource monitoring
###       2. Performance monitoring
### 7. Scope of retraining and federated learning


2. Insights on dataset

>How a pipeline for dataset preprocessing looks like:
<img width="600" alt="pipeline4annotation" src="https://github.com/WiresharkIO/smart_eyeglasses_data_preparation/assets/14985440/9178e348-9b43-4ced-9325-0e413342095c">

>How data looks like when annotated with the 4 phases of chewing with each phase value normalized to 1:
<img width="600" alt="image" src="https://github.com/WiresharkIO/smart_eyeglasses_data_preparation/assets/14985440/a23e9e1f-a9c0-49c6-bb14-0f74e664be00">

# Proximity Activity Recognition

## What is this section about?

Consider a Black-Box where you are getting values from a proximity sensor, as a time-series data...

![pipeline](https://github.com/user-attachments/assets/d01518fb-2677-4baa-8f14-3a666e83e03d)

## Data Collection and Annotation

One possible approach for data annotation...

![pipeline_annotated_TS_TCD](https://github.com/user-attachments/assets/0d8829f1-3bb6-4864-ac3d-3fb70903cbce)

## Feature Engineering

Transforming raw data into features...

![feature_engineering](https://github.com/user-attachments/assets/471ed7df-816f-4eca-a1d7-9850012cb563)


