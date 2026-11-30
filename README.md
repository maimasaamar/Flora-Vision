# FloraVision

FloraVision is a cloud-connected plant monitoring and health-analysis prototype built as an academic team project. It combines IoT sensor data, computer vision, generative AI, a retrieval-augmented research assistant, and a dashboard designed for growers who need clear, actionable plant-care guidance.

The prototype runs in Google Colab and uses `ipywidgets` with custom HTML and CSS to provide an application-like interface directly inside the notebook.

> **Project status:** Functional academic prototype. External AI, database, sensor, and news services are required for the complete experience.

## Problem and goal

Small greenhouse operators often rely on visual inspection and basic measuring tools. That makes it difficult to identify early disease symptoms, understand environmental stress, or maintain a reliable history for each growing area.

FloraVision turns raw observations into practical information by:

- monitoring temperature, humidity, and soil-moisture samples;
- detecting environmental conditions that require attention;
- analyzing uploaded plant images with specialized vision models;
- generating understandable treatment guidance with Gemini;
- retrieving grounded information from selected scientific papers;
- preserving alert and search data in Firebase;
- presenting the result through an accessible dashboard.

## Main features

### Plant image diagnosis

Users can upload a plant image and receive:

- plant identity predictions;
- possible disease classification;
- a general plant-health assessment;
- human-readable care recommendations generated from the structured model output.

### IoT monitoring dashboard

The dashboard fetches recent sensor samples and displays:

- temperature;
- air humidity;
- soil moisture;
- historical charts;
- visual system diagnostics;
- health and warning indicators.

### Alerts and event history

Sensor samples are evaluated against predefined thresholds. Critical heat, low soil moisture, and similar conditions create prioritized alerts that can be stored and loaded from Firebase.

### Research assistant with RAG

The research screen searches a small curated collection of scientific articles about plant-disease detection. It uses an inverted index to retrieve relevant documents, extracts useful article context, and asks Gemini to answer using that retrieved context.

### Virtual agronomist chatbot

A separate chatbot provides general plant-care assistance through Gemini. This is intentionally different from the research screen: the RAG assistant is grounded in selected articles, while the general chatbot uses the model's broader knowledge.

### Gamification

The prototype includes points, ranks, achievements, and daily goals to encourage regular monitoring and interaction with the diagnostic and research tools.

### Agriculture news

An RSS-based feed presents recent agriculture-related news for Israel inside the dashboard.

## System architecture

FloraVision follows a logical three-tier architecture.

```mermaid
flowchart LR
    U[Grower] --> P[Presentation tier]
    P -->|Upload image| L[Application and AI tier]
    P -->|View sensors and alerts| L
    P -->|Ask a research question| L

    L --> I[Plant identity model]
    L --> D[Plant disease model]
    L --> H[Plant health model]
    L --> G[Google Gemini]
    L --> R[RAG retrieval and article extraction]

    L --> F[(Firebase Realtime Database)]
    L --> S[Sensor API]
    R --> K[Scientific article collection]
```

### Presentation tier

- `ipywidgets` navigation and controls
- custom HTML and CSS
- dashboard, upload, research, chatbot, achievements, and alerts screens

### Application and AI tier

- image preprocessing and inference
- alert detection and prioritization
- inverted-index construction and keyword retrieval
- article extraction and paragraph selection
- Gemini advice, chatbot, and grounded RAG generation
- gamification and screen-state logic

### Data tier

- Firebase Realtime Database for persistent indexes, sensor samples, and alert history
- external sensor API for environmental samples
- curated scientific articles used as the research knowledge base
- Google News RSS for the agriculture feed

## AI models and services

| Purpose | Model or service |
| --- | --- |
| Plant identity | `umutbozdag/plant-identity` |
| Disease classification | `Diginsa/Plant-Disease-Detection-Project` |
| Plant health classification | `swueste/plant-health-image-classifier` |
| Advice and chat generation | Google Gemini |
| Persistent cloud data | Firebase Realtime Database |
| Sensor telemetry | External REST API |

The image classifiers are loaded with Hugging Face Transformers pipelines and run with PyTorch. Initial startup may take approximately 3-4 minutes while the models and dependencies load.

## Technology stack

- Python and Google Colab
- PyTorch
- Hugging Face Transformers
- Google Gemini API
- Firebase Realtime Database
- `ipywidgets`, HTML, and CSS
- Requests and Beautiful Soup
- Matplotlib
- Pillow
- RSS and XML parsing

## Repository contents

```text
Flora-Vision/
|-- Copy_of_Final_Version_Without_API_KEY.ipynb
|   Safe notebook version intended for execution and review
|-- Final_Version.ipynb
|   Team development snapshot
|-- GitHub_final_prototype_(without_API_KEY).ipynb
|   Earlier GitHub-ready prototype
|-- HW1_phoenix.docx
|   Problem definition, requirements, persona, and early design
|-- HW2_Phoenix.docx
|   Architecture, implementation, evaluation, and team report
`-- README.md
```

## Running the prototype

The recommended entry point is the notebook without API credentials:

[Open the safe notebook in Google Colab](https://colab.research.google.com/github/maimasaamar/Flora-Vision/blob/main/Copy_of_Final_Version_Without_API_KEY.ipynb)

1. Open the notebook in Google Colab.
2. Select a runtime with sufficient memory; a GPU runtime can improve model loading and inference.
3. Run the package-installation cells.
4. Set your own Gemini API key in the configuration cell:

   ```python
   API_KEY = "your-gemini-api-key"
   ```

5. Configure a Firebase Realtime Database URL if you want persistent indexes, samples, and alert history:

   ```python
   FIREBASE_DB_URL = "https://your-project-default-rtdb.firebaseio.com"
   ```

6. Review the sensor API base URL and replace it if the original academic service is unavailable.
7. Run the remaining cells in order and use the navigation bar rendered at the bottom of the notebook.

## Typical workflow

1. Open the dashboard to review environmental readings and system status.
2. Upload a clear plant image.
3. Let the local vision models classify identity, disease, and health.
4. Review the explanation and Gemini-generated care advice.
5. Open the alerts screen to inspect current and historical warnings.
6. Use the research assistant for questions that should be grounded in the included scientific sources.

## Evaluation

The team evaluated usability with the System Usability Scale. The academic report records an average SUS score of **93.13 from 23 responses**, indicating very high perceived usability for the tested prototype.

User feedback led to several interface changes, including larger text, improved contrast, reduced visual density, clearer health colors, a dedicated alert history, and a Gemini-backed RAG question-and-answer experience.

## My contribution

This repository represents a team project. **Maimas Aamar's primary contributions were:**

- designing and implementing the inverted index used by the research system;
- developing the RAG retrieval logic and research-assistant screen;
- connecting retrieved scientific context to Gemini-generated answers;
- contributing to the interface and interaction design of the research workflow;
- defining and documenting the project's success metrics.

## Team credits

- **Ali Shawahna** - system engineering, dashboard, main application shell, coordination, and feature documentation
- **Amira Othman Abbas** - image-upload screen, interaction-principle analysis, and SUS evaluation
- **Maimas Aamar** - index, RAG logic and interface, and success metrics
- **Bashar Ibrahim** - alerts screen and architecture diagram

## Security and privacy

- Use only the notebooks marked as not containing API keys when publishing or sharing the project.
- Never commit Gemini credentials, Firebase secrets, or other service tokens.
- The current prototype uses direct cloud-service access from a notebook; production deployments should move secrets and privileged database operations to a protected backend.
- Firebase rules should restrict unauthenticated reads and writes before using real user or farm data.
- Uploaded plant images and sensor data should be handled according to an explicit retention and privacy policy in a production version.

## Current limitations

- The application is notebook-based rather than deployed as a standalone web service.
- External endpoints may become unavailable or change over time.
- Full image text is not conflict-relevant, but model predictions still require confidence calibration and domain validation.
- The scientific knowledge base is intentionally small and is not a replacement for professional agricultural advice.
- The alert thresholds are prototype rules and require crop- and environment-specific calibration.
- Firebase configuration and access rules must be hardened for production use.
- Automated tests and reproducible model-evaluation results are not yet included in the repository.

## Future improvements

- Extract the application into separate frontend, backend, AI, and data modules.
- Add user authentication and per-farm authorization.
- Move all secrets and Gemini calls to a protected backend.
- Add automated tests for indexing, retrieval, alerts, and API failures.
- Expand and version the scientific knowledge base.
- Add model confidence calibration and evaluation datasets.
- Deploy a reliable sensor-ingestion service with monitoring and retry handling.
- Add multilingual support for growers.

## Project context

FloraVision was developed as an academic cloud-computing team project. It demonstrates how a single prototype can combine cloud storage, IoT telemetry, computer vision, generative AI, information retrieval, and human-centered interface design.
