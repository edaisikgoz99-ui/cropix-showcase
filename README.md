# Cropix | AI-powered agriculture

**Offline plant disease screening · Multimodal inference · Field intelligence**

Cropix is a mobile decision-support application for field-crop producers, combining image and symptom-text classification with field records, risk analysis, and a solution marketplace. Built with Flutter, Dart, Python and TensorFlow Lite.

[Product overview](#product-overview) · [Screen gallery](#screen-gallery) · [System architecture](#system-architecture) · [Engineering details](#engineering-details) · [Model evaluation](#model-evaluation) · [Research](#research-and-presentations)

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

## Engineering details

### Source organization

```text
lib/
  main.dart                         CropixApp, AuthGate
  routes/app_routes.dart            screen registration
  pages/
    analysis/                       input, multimodal result, report, interview
    field_map/                      field detail, heat raster, markers
    solution/                       marketplace, partner profiles and comparison
    cicix/                          assistant UI and speech lifecycle
  models/                           typed field, analysis and marketplace records
  services/
    diagnosis_service.dart          remote and embedded diagnosis
    nlp_service.dart                local text inference
    marketplace_service.dart        filtering and ranking
    field_boundary_service.dart     field geometry and Firestore operations
    disease_history_service.dart    user-scoped analysis history
    local_store/                    file / browser storage implementations
    interpreter_*.dart              platform-specific TFLite adapters
backend/                            FastAPI endpoints and field scan simulator
multimodal/                         Keras / sklearn training and exports
wheat_ml_pipeline/                  separate PyTorch training and export experiments
test/                               Dart inference, geometry, ranking and UI tests
```

### Architecture and design patterns

![Source-level application components](technical-architecture.svg)

| Pattern / decision | Source evidence | Engineering benefit |
| --- | --- | --- |
| Feature-organized layered architecture | `pages`, typed `models`, application `services`, infrastructure adapters | UI concerns and computation/data access are separated. |
| Adapter / platform selection | Conditional export in `interpreter_adapter.dart` selects native TFLite or web stub; `LocalStore` chooses file/browser implementations | Platform-specific capabilities are isolated instead of scattered across screens. |
| Repository-like persistence | `FieldBoundaryService`, `DiseaseHistoryService` expose typed user-scoped streams and writes | Field records and analysis history are accessed through dedicated services. |
| Constructor dependency injection | Firestore injection in field/history and marketplace services; store/HTTP client injection in `FieldImageCache` | Supports test doubles and controlled fixture runs. |
| Observer / reactive state | `FieldSelection extends ValueNotifier`, Firestore snapshots, `CicixNavigation` notifier | Field/route changes propagate to subscribed views. |
| Shared-instance services | `FieldSelection.instance`, `FieldImageCache.instance`, `CicixWakeWord.instance` | Central shared state and lifecycle control; not a blanket claim of GoF Singleton. |
| Pure computation helpers | `AnalysisSupport`, `FieldAssessment.evaluate`, `MarketplaceRanking.rank`, `HeatRaster.compute` | Scoring and geometry can be exercised separately from widgets and remote I/O. |

These are source-observed patterns and inferred engineering benefits, not a claim that the project is formally Clean Architecture or MVVM.

### Multimodal diagnosis and evidence fusion

![Multimodal prediction pipeline](inference-pipeline.svg)

The `AnalysisInputPage` coordinates diagnosis. With the online path enabled it can use the FastAPI diagnosis service and fall back when unavailable. The trained offline wheat pipeline preprocesses imagery to 224×224 RGB, normalizes input, invokes native TensorFlow Lite and converts outputs to label probabilities. `NlpService` separately normalizes text, computes word/character TF-IDF vectors, applies the exported logistic regression coefficients and softmax. Labels are canonicalized before combining full score distributions.

For valid, normalized image and text probabilities `p_i(c)` and `p_t(c)`, the default fusion is a weighted product:

```text
score(c) = (p_image(c) + 0.001)^1.0 × (p_text(c) + 0.001)^0.7
P(c) = score(c) / Σ score(k)
result = argmax P(c)
```

The probability floor prevents a zero in one source from suppressing the other completely. An absent modality uses the other valid normalized distribution. The adaptive wheat interview can refine candidate scores through evidence from follow-up answers. The result page displays image, text and final screening separately, with a trace of how they contribute.

**Scope:** offline trained image/text diagnosis is the wheat pipeline; non-wheat offline uses coarse embedded image assessment, not a trained universal crop classifier. Browser TFLite vision is stubbed. Online diagnosis/treatment assistance and field scan simulation are separate integrations, not evidence of live production accuracy.

### Field geometry and heatmap rendering

![Heatmap rendering pipeline](heatmap-pipeline.svg)

`FieldBoundaryService` tests point containment using polygon ray crossing. `DiseaseHistoryService` emits the user's analysis records. `FieldDetailPage` combines map background, `DiseaseHeatmapLayer`, field boundary, zoom-dependent disease markers and the scale/legend.

```text
weight_i = clamp(confidence_i, 0.35, 1.0)
H(x) = Σ weight_i × exp(−distance(x, point_i)^2 / (2σ²))
```

`HeatRaster.compute` samples visible grid cells, applies zoom- and field-dependent Gaussian bandwidth, normalizes by peak intensity, combines disease-specific colors and clips the painted output to the field polygon. A separate custom painter projects coordinates through the map camera and repaints on field, viewport or data changes. Wide zoom broadens the visual field of influence; close zoom increases detail. The rendering describes sample density/confidence, not a validated estimate of disease spread or affected acreage.

### Solution Center: context-aware discovery

![Partner filtering and ranking flow](marketplace-pipeline.svg)

`FieldAssessment.evaluate` scopes evidence by selected field, crop and recent records; the assessment distinguishes insufficient evidence, low concern and cases requiring expert review. `MarketplaceService.watchNearby` emits the local demo directory immediately, then merges live partner snapshots if available. `MarketplaceRanking.rank` filters by type, active status, radius, service reach, ratings, user filters and offer eligibility.

The recommended score combines contextual relevance (0.50), availability (0.20), distance (0.15), reviewed rating (0.10) and like-for-like price competitiveness (up to 0.05). Alternative sorts use distance, rating or price. Sponsored ambassador placement is explicitly handled separately; it is not a general recommendation-score boost. This is ranking of example service/offer records, not proof of real partnerships, commercial success or treatment suitability.

### Data, assistant and platform lifecycle

- `FieldSelection` keeps a user-scoped selected-field ID in a platform store and uses revisions/serialized writes to avoid stale restores.
- `FieldImageCache` deduplicates pending fetches and invalidates cached previews by geometry.
- `CicixAssistantService` assembles bounded recent field and analysis context for online assistance and parses supported navigation requests; `CicixNavigation` communicates route changes.
- `CicixWakeWord` has explicit start/pause/resume/stop state. `CicixPage` pauses the wake listener while handling typed or speech interactions, then resumes on disposal. This is not a claim of an offline LLM or an always-listening background service.
- `UsageGateService` checks subscription/credit eligibility. Live payment and physical agricultural drone deployment are not claimed.

### ML development and reproducibility

The TensorFlow/Keras wheat training root contains MobileNetV2 transfer learning, class-weighted training and fine-tuning; its sklearn NLP pipeline trains word/character features and exports vocabulary, IDF, weights and coefficients for mobile inference. A distinct newer PyTorch pipeline contains separate model training, evaluation and ONNX/TFLite export with parity checks. That experiment is not evidence that its architecture is deployed in today's app.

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

- **First-author full-text academic publication:** Işıkgöz, E., Gezici Geçer, B., & Turan, E. (2026). *AI-Based Multimodal Plant Disease Detection and Decision Support System*. International Congress on Scientific Research and Sustainability Full-Text Book, pp. 1053–1066, published June 12, 2026. ISBN 978-625-90500-0-3. [Read the paper (PDF)](https://api.akapkongre.com/uploads/ee37f361-44df-4854-a906-9b99ad569a45.pdf#page=1163) · [Official congress e-book](https://akapkongre.com/13/e-kitap) · [University announcement](https://www.osmaniye.edu.tr/tr/mdbf/bmb/haberler/16965-bolumumuzden-akap-kongresi-ne-yogun-katilim).
  - The study, presented May 15–16, 2026 in Osmaniye, describes the CropMedic research prototype of the Cropix project. Published test results: MobileNetV2 image model 87.83% accuracy (weighted F1 0.8798); Turkish symptom NLP model 96.22% accuracy (macro F1 0.9623). These are the reported results of the published prototype, not independently validated production results.
- **Cropix — AI-Powered Plant Disease Detection** — COY21 panel presentation (YOUNGO/UNFCCC), Antalya, November 2026.
- **Yarınlara Söz Program, Cohort 4** — Certificate of Achievement from SistersLab and Hepsiburada, December 2026; Cropix business model and go-to-market strategy developed during the program.

## Repository scope

Public engineering portfolio. The application source is retained in the private Cropix repository. Credentials, private field records, and training datasets are not published. No live service or production access is provided.
