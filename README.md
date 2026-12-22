# Cropix | AI-powered agriculture

**Offline plant disease screening · Multimodal inference · Field intelligence**

Cropix is a mobile decision-support application for field-crop producers, combining image and symptom-text classification with field records, risk analysis, and a solution marketplace. Built with Flutter, Dart, Python and TensorFlow Lite.

[Product overview](#product-overview) · [Screen gallery](#screen-gallery) · [System architecture](#system-architecture) · [Model evaluation](#model-evaluation) · [Research](#research-and-presentations)

## Product overview

![Product workflow](product-workflow.svg)

### Highlights

- **On-device inference:** image analysis with MobileNetV2/TFLite, 224×224 preprocessing; symptom-text classification and fusion.
- **Field intelligence:** field history, analysis reports, map-based disease visualizations, risk and weather screens.
- **Solution Center:** marketplace overview, partner discovery, product comparison, support and engineer escalation.
- **Cicix:** voice-enabled assistant with wake-word and speech integration.
- **Simulated agricultural scan:** field scan progress and screening record demonstration.

## Screen gallery

The seven detailed application previews below were rendered from the actual Flutter widgets locally using synthetic fixture data. Partner names, scores, fields, weather and risk values are examples, not real customer/partner data or proof of model accuracy. The heatmap is rendered on the actual field-detail screen with an example parcel and an offline agricultural artwork background, not identifiable satellite imagery.

### Application overview and Solution Center

| Welcome | Solution Center | Partner discovery |
| :---: | :---: | :---: |
| <img src="welcome.png" alt="Cropix welcome" width="250"> | <img src="solution-01-overview.png" alt="Solution Center overview" width="250"> | <img src="solution-02-partners.png" alt="Partner search and listing" width="250"> |
| Actual mobile onboarding | Marketplace overview and feature navigation | Search, filters and example partner cards |

### Disease screening and field intelligence

| Multimodal result | Field report | Disease guide |
| :---: | :---: | :---: |
| <img src="diagnosis-demo.png" alt="Synthetic diagnosis result" width="250"> | <img src="field-detail.png" alt="Field analysis report" width="250"> | <img src="disease-guide.png" alt="Disease guide" width="250"> |
| Image and text score cards; synthetic scores | Field analysis, trend and severity cards | Disease information and next-step guidance |

| Risk analysis | Heatmap rendering | Recorded simulated scan |
| :---: | :---: | :---: |
| <img src="crop-risk.png" alt="Synthetic risk example" width="250"> | <img src="field-map-heatmap.png" alt="Field detail with parcel heatmap" width="250"> | <img src="field-scan.png" alt="Recorded simulated field scan" width="250"> |
| Weather-related risk example | Actual field-detail map: parcel boundary and synthetic disease heat layer; offline agricultural background, no live map coordinates | Captured app recording; coordinate rows redacted |

## System architecture

![Architecture diagram](architecture.svg)

| Layer | Implementation |
| --- | --- |
| Mobile client | Flutter · Dart · route-based feature pages |
| Vision | MobileNetV2 · TensorFlow Lite · 224×224 input |
| Text inference | TF-IDF / n-grams · probability estimation |
| Fusion | Image and symptom-text model outputs · confidence logic |
| Field management | Map, history, heatmaps, risk and weather |
| Solution Center | Partner map, provider profiles, comparison, engineer escalation |
| Assistant | Cicix · wake-word and speech interactions |
| Services | Firebase Authentication / Firestore · FastAPI field-scan simulation |

Model results are preliminary screening information, not definitive agricultural diagnosis or treatment prescriptions. The recorded field-scan demo is simulated; it does not demonstrate deployed drone operations.

## Model evaluation

![Reported evaluation metrics](model-evaluation.svg)

| Dataset / metric | Reported result |
| --- | ---: |
| Training images | 28,513 |
| Validation images | 7,119 |
| Validation accuracy | 90.53% |
| External test | 600 images |
| External test accuracy | 88% |
| NLP macro F1 | 96.23% |

Results apply to the evaluated datasets, not every field or lighting condition. Values in UI screenshots are synthetic fixtures, separate from the metrics above.

## Verification

The interface was rendered with isolated local Flutter fixture tests. In the broad preview run, 18 tests passed and two assertions failed; the additional diagnosis and heatmap fixture tests passed (2/2), and both isolated field-map capture tests passed. This confirms the captured UI render paths, not an end-to-end production or field validation.

## Research and presentations

- **AI-Based Multimodal Plant Disease Detection and Decision Support System** — proceedings publication and presentation at the International Scientific Research and Sustainability Congress (AKAP International Academic Platform), May 2026.
- **Cropix — AI-Powered Plant Disease Detection** — COY21 panel presentation (YOUNGO/UNFCCC), Antalya, November 2026.

## Repository scope

Public engineering portfolio. The application source is retained in the private Cropix repository. Credentials, private field records, and training datasets are not published. No live service or production access is provided.
