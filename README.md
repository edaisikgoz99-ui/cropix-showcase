# Cropix | AI-powered agriculture

**Offline plant disease screening · Field monitoring · Agricultural decision support**

Cropix is a mobile decision-support product for field crops, combining on-device image classification, symptom-text analysis and field history. I developed the Flutter application and integrated the machine learning pipeline. Model results are preliminary screening information, not a definitive diagnosis or treatment prescription.

## Product experience

| Welcome / onboarding | Simulated field scan |
| :---: | :---: |
| ![Cropix onboarding](welcome.png) | ![Recorded Cropix field scan](field-scan.png) |
| Actual mobile application | Recorded simulated scan; coordinate rows redacted |

## System architecture

![Architecture diagram](architecture.svg)

| Layer | Implementation |
| --- | --- |
| Mobile client | Flutter · Dart · route-based feature pages |
| Image inference | MobileNetV2 · TensorFlow Lite · 224×224 input |
| Text inference | TF-IDF / n-grams · class probability estimation |
| Fusion | Image + symptom-text model outputs · confidence logic |
| Field management | Map, history, heatmaps, risk and weather |
| Solution Center | Partner map, provider profiles, product comparison, engineer escalation |
| Assistant | Cicix · wake-word and speech interactions |
| Services | Firebase Authentication / Firestore, FastAPI field-scan simulation |

The source includes solution-center, partner-map, partner-profile, product-comparison and engineering-escalation pages. The field-scan demo is a simulation; it does not document real drone deployment.

## Model evaluation

| Metric | Reported result |
| --- | ---: |
| Training images | 28,513 |
| Validation images | 7,119 |
| Image-model validation accuracy | 90.53% |
| Independent external test | 600 images |
| External test accuracy | 88% |
| NLP macro F1 | 96.23% |

Reported evaluation results apply to the tested datasets, not all on-farm conditions.

## Research and presentations

- **AI-Based Multimodal Plant Disease Detection and Decision Support System** — proceedings publication and presentation at the International Scientific Research and Sustainability Congress (AKAP International Academic Platform), May 2026.
- **Cropix — AI-Powered Plant Disease Detection** — COY21 panel presentation (YOUNGO/UNFCCC), Antalya, November 2026.

## Repository scope

This public repository presents the engineering architecture and authentic app visuals. The application source is maintained separately in the private Cropix repository. Credentials, private field records, and training datasets are not published here.
