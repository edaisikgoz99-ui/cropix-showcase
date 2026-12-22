# Cropix — Plant Disease Screening

A mobile decision-support application for field crops. Cropix combines image classification with field-based records so users can screen symptoms on a phone and revisit previous results, even when internet access is limited.

## What I built

- Trained and evaluated a MobileNetV2 image classifier with Python, TensorFlow and Keras.
- Converted the trained model to TensorFlow Lite and integrated inference into a Flutter/Dart application.
- Developed offline screening and field-based monitoring workflows.
- Designed the application to present model output as preliminary information rather than a definitive diagnosis or treatment instruction.

## Model evaluation

| Metric | Result |
| --- | ---: |
| Training images | 28,513 |
| Validation images | 7,119 |
| Validation accuracy | 90.53% |
| Separate external test | 600 images |
| External test accuracy | 88% |

Results describe the evaluated model and datasets, not performance on every farm or in every lighting condition.

## Technical architecture

```mermaid
flowchart LR
    A[Leaf photo] --> B[Image preprocessing]
    B --> C[MobileNetV2 with TFLite]
    C --> D[Class probabilities]
    D --> E[Flutter screening result]
    E --> F[Field-based history]
```

**Stack:** Flutter · Dart · Python · TensorFlow · Keras · TensorFlow Lite · Firebase

## Research and presentations

- **AI-Based Multimodal Plant Disease Detection and Decision Support System** — proceedings publication and presentation at the International Scientific Research and Sustainability Congress (AKAP International Academic Platform), May 2026.
- **Cropix — AI-Powered Plant Disease Detection** — COY21 panel presentation (YOUNGO/UNFCCC), Antalya, November 2026.

## Repository scope

This repository is a technical showcase. The [CropDiseaseAI repository](https://github.com/edaisikgoz99-ui/CropDiseaseAI) contains an earlier wheat-disease model and training/inference scripts. It should not be mistaken for the complete Cropix mobile application. The complete application is not included here.
