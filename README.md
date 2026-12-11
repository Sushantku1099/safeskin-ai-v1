<h1 align="center">
  <img src="docs/showcase/cover.jpg" alt="SafeSkin AI V1 — Dermoscopic image classification" width="100%">
</h1>

<h3 align="center">Binary lesion classification with Grad-CAM and PDF reports</h3>

<p align="center">
  <a href="https://www.python.org/"><img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white"></a>
  <a href="https://fastapi.tiangolo.com/"><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-API-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white"></a>
  <a href="https://www.tensorflow.org/"><img alt="TensorFlow 2.17" src="https://img.shields.io/badge/TensorFlow-2.17-FF6F00?style=flat-square&amp;logo=tensorflow&amp;logoColor=white"></a>
  <a href="https://keras.io/"><img alt="Keras 3.10" src="https://img.shields.io/badge/Keras-3.10-D00000?style=flat-square&amp;logo=keras&amp;logoColor=white"></a>
  <a href="https://getbootstrap.com/"><img alt="Bootstrap 5" src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square&amp;logo=bootstrap&amp;logoColor=white"></a>
  <a href="https://git-lfs.com/"><img alt="Model checkpoints stored with Git LFS" src="https://img.shields.io/badge/Checkpoints-Git%20LFS-2563EB?style=flat-square"></a>
</p>

<p align="center">
  <a href="#app-preview">App preview</a> ·
  <a href="#model-pipeline">Model pipeline</a> ·
  <a href="#verification">Verification</a> ·
  <a href="#run-locally">Quick start</a> ·
  <a href="PROJECT_ANALYSIS.md">Technical notes</a>
</p>

SafeSkin AI V1 is a full-stack research prototype that classifies a dermoscopic upload as **Benign** or **Malignant**. The browser shows a Grad-CAM overlay beside the original image and keeps a report history with PDF export.

## App preview

[![Original V1 results screen with a binary prediction and Grad-CAM comparison](docs/showcase/workflow.jpg)](docs/showcase/workflow.jpg)

*Original V1 app running locally with synthetic form details and a CC0 dermoscopic image. The UI field labeled “Confidence” displays the ensemble's malignant-class score as a percentage.* [ISIC sample record](https://api.isic-archive.com/api/v2/images/ISIC_0000064/)

| Upload an image | Browse reports and download PDFs |
| :---: | :---: |
| [![Original V1 upload form](docs/showcase/upload.jpg)](docs/showcase/upload.jpg) | [![Original V1 report history with the PDF download action](docs/showcase/reports.jpg)](docs/showcase/reports.jpg) |

| Binary ensemble | Visual explanation | Report workflow |
| --- | --- | --- |
| Averages two sigmoid scores from DenseNet201 and InceptionV3. | Blends Grad-CAM maps from both networks for the image comparison slider. | Stores results in SQLite by default and generates PDF reports with ReportLab. |

## Model pipeline

```mermaid
flowchart LR
    A["JPEG or PNG"] --> B["RGB · 224 × 224 · rescale"]
    B --> C["DenseNet201"]
    B --> D["InceptionV3"]
    C --> E["Average sigmoid scores"]
    D --> E
    E --> F["Threshold > 0.173"]
    F --> G["Benign or Malignant"]
    C --> H["Weighted Grad-CAM blend"]
    D --> H
    G --> I["Browser result · PDF"]
    H --> I
```

The API converts uploads to RGB, resizes them to 224 × 224, and scales pixels to 0–1. It averages the two model scores and assigns the Malignant label when the result exceeds **0.173**. The Grad-CAM blend weights DenseNet201 at **60%** and InceptionV3 at **40%**. [Inference and Grad-CAM source](backend/main.py#L239) · [PDF generation](backend/main.py#L337)

## Verification

| Local smoke check | Observed result |
| --- | --- |
| Load the bundled checkpoints | DenseNet201 and InceptionV3 loaded under Python 3.12. |
| Analyze a public ISIC sample | The original frontend displayed the binary output and both image views. |
| Export a report | The result appeared in history and the API returned a PDF. |

These checks cover the application workflow on a single public sample. Evaluation of the released checkpoints would require the original data split and additional labeled samples. [Project analysis](PROJECT_ANALYSIS.md#verification)

## Run locally

Install Python 3.12 and Git LFS. Clone with an account that has access to this private repository, then start the API in one terminal.

```sh
git lfs install
git clone https://github.com/Sushantku1099/safeskin-ai-v1.git
cd safeskin-ai-v1
git lfs pull
cd backend
python3.12 -m venv venv
./venv/bin/python -m pip install -r requirements.txt
./venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

From the repository root in a second terminal, serve the frontend.

```sh
python3.12 -m http.server 3000 --bind 127.0.0.1 --directory frontend
```

The API creates `backend/safeskin-v1.db` and writes the report images to `backend/generated_reports/`. Use synthetic form details and de-identified images for demos. [Open the local frontend](http://127.0.0.1:3000/) · [Open the local API docs](http://127.0.0.1:8000/docs)

<details>
<summary>API routes and project files</summary>

| Endpoint | Result |
| --- | --- |
| `POST /predict` | Accepts a JPEG or PNG upload and returns the label, score, risk level, and report ID |
| `GET /history` | Lists stored reports |
| `GET /generate-report/{report_id}` | Returns a PDF with the result and image comparison |
| `DELETE /delete-report/{report_id}` | Deletes a report and its generated images |

[FastAPI entry point](backend/main.py) · [Database configuration](backend/database.py) · [Upload page](frontend/index.html) · [Report history page](frontend/reports.html)

</details>

## Project team

- **Sushant Sagar** · AI system architecture and backend development. [GitHub](https://github.com/Sushantku1099)
- **Kajal Kumari** · frontend and documentation.
- **Abhishek Choudhary** · model training and testing.
- **Annu Kumari** · research and dataset analysis.
