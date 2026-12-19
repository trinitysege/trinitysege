# Segun Oyeyiola

**AI Data Quality & Evaluation | Python Tooling | Human-in-the-Loop QA**

I build practical software for reliable AI and data workflows. My focus is turning review guidelines into structured checks, measurable quality signals and auditable processes—while keeping human judgement in the loop where it matters.

My strongest areas are **data annotation QA, AI response evaluation, search relevance and evaluation-workflow tooling**. Speech, content safety, automation, analytics and compact ML projects provide supporting evidence across the wider quality lifecycle.

## Flagship project: SignalBench

**[SignalBench — source code and documentation](https://github.com/trinitysege/SignalBench)**

SignalBench is my integrated AI data-quality workbench: a lightweight Python desktop application and REST API that brings several evaluation and operations workflows into one place.

[![SignalBench desktop application](https://raw.githubusercontent.com/trinitysege/SignalBench/main/docs/screenshots/signalbench-desktop.webp)](https://github.com/trinitysege/SignalBench)

*Actual screenshot of the running SignalBench desktop application.*

**What it brings together**

- **Annotation:** label suggestions and review support for text records.
- **AI response evaluation:** transparent checks against prompts, reference terms and prohibited content.
- **Search relevance:** Precision@k, Recall@k, MRR and nDCG@k.
- **Speech transcript QA:** speaker and timestamp validation for existing transcripts.
- **Content safety and chatbot QA:** moderation triage and repeatable conversation assertions.
- **Operations:** deterministic ticket routing, analytics and SQLite run history.
- **ML baseline:** a compact Naive Bayes text classifier, with optional local Ollama inference.

**Engineering evidence:** Python, Tkinter desktop UI, FastAPI, SQLite, automated tests, GitHub Actions and documented architecture.

The deterministic core is designed to be usable on an 8 GB RAM laptop without a local LLM. Ollama integration is optional. SignalBench is a portfolio project, not a claim of production deployment; its README explains which checks are heuristic and where human review remains necessary.

**Explore SignalBench:** [README and setup](https://github.com/trinitysege/SignalBench#readme) · [Architecture](https://github.com/trinitysege/SignalBench/blob/main/docs/ARCHITECTURE.md) · [Employer demo guide](https://github.com/trinitysege/SignalBench/blob/main/docs/DEMO_SCRIPT.md) · [Tests](https://github.com/trinitysege/SignalBench/tree/main/tests)

## 12 specialist projects: focused evidence

SignalBench is the integrated centrepiece. These 12 specialist projects show how I approach individual tasks in annotation, evaluation, content quality and operations.

### 1. Data annotation and data quality

| Project | What it demonstrates |
|---|---|
| [1. Python Data Annotation and Validation](https://github.com/trinitysege/python-data-annotation-validation-tool) · [Live demo](https://trinitysege-python-data-annotation-validation-tool-app-r89nau.streamlit.app/) | Label suggestions, annotation guidelines, schema checks and review reports. |
| [5. Intelligent Data Collection and Validation](https://github.com/trinitysege/intelligent-data-collection-validation-system) · [Live demo](https://trinitysege-intelligent-data-collection-validation-s-app-jpwd3l.streamlit.app/) | Record collection, completeness checks, duplicate detection and provenance. |
| [7. Image Annotation and Classification QA](https://github.com/trinitysege/image-annotation-classification-system) · [Live demo](https://trinitysege-image-annotation-classification-system-app-xlgvba.streamlit.app/) | Image-level labels, object annotations and coordinate-quality validation. |

### 2. AI evaluation, relevance and content quality

| Project | What it demonstrates |
|---|---|
| [2. AI Response Evaluation and Quality Assessment](https://github.com/trinitysege/ai-response-evaluation-quality-assessment-system) · [Live demo](https://trinitysege-ai-response-evaluation-quality-assessmen-app-kfkloh.streamlit.app/) | Human rubric scoring, weighted comparisons and reviewer disagreement checks. |
| [3. Search and Ads Relevance Evaluation](https://github.com/trinitysege/search-ads-relevance-evaluation-engine) · [Live demo](https://trinitysege-search-ads-relevance-evaluation-engine-app-jbns5f.streamlit.app/) | Query-result relevance, advertising suitability and review evidence. |
| [4. Speech Transcription and Annotation QA](https://github.com/trinitysege/speech-transcription-annotation-quality-studio) · [Live demo](https://trinitysege-speech-transcription-annotation-quality--app-pupau0.streamlit.app/) | Speaker labels, timestamps, transcript review and Word Error Rate. |
| [6. AI Content Safety and Moderation Review](https://github.com/trinitysege/ai-content-safety-moderation-review-system) · [Live demo](https://trinitysege-ai-content-safety-moderation-review-syst-app-gslcfm.streamlit.app/) | Safety triage, severity labels and human review decisions. |
| [8. AI Content Editing and Fact-Checking Workbench](https://github.com/trinitysege/ai-content-editing-and-fact-checking-workbench) · [Live demo](https://trinitysege-ai-content-editing-and-fact-checking-wor-app-0wc1dh.streamlit.app/) | Editorial checks, claim flags and documented editing decisions. |
| [11. Chatbot Conversation Testing and Evaluation](https://github.com/trinitysege/chatbot-conversation-testing-and-evaluation-lab) · [Live demo](https://trinitysege-chatbot-conversation-testing-and-evaluat-app-fwj9zd.streamlit.app/) | Repeatable conversation test cases and structured response assessment. |

### 3. Workflow automation, analytics and ML

| Project | What it demonstrates |
|---|---|
| [9. Workflow Automation and SLA Monitor](https://github.com/trinitysege/ai-workflow-automation-sla-monitor) · [Live demo](https://trinitysege-ai-workflow-automation-sla-monitor-app-ggaae9.streamlit.app/) | Work prioritisation, deterministic routing, SLA monitoring and audit records. |
| [10. Business Operations Analytics Dashboard](https://github.com/trinitysege/business-operations-analytics-dashboard) · [Live demo](https://trinitysege-business-operations-analytics-dashboard-app-mr5sjz.streamlit.app/) | KPI reporting, workload analysis and operational dashboards. |
| [12. Customer Churn ML Model Studio](https://github.com/trinitysege/customer-churn-ml-model-studio) · [Live demo](https://trinitysege-customer-churn-ml-model-studio-app-rhnh94.streamlit.app/) | Baseline model training, evaluation metrics, threshold exploration and prediction. |

[Open the full 12-project portfolio directory](https://github.com/trinitysege/python-data-annotation-validation-tool/blob/main/EMPLOYER_PORTFOLIO.md) for the complete catalogue, role mapping, skills and project limitations.

## Professional focus

I am most interested in work involving:

- **AI data quality and annotation QA** — guideline-based labelling, validation, sampling and issue reporting.
- **AI response and search evaluation** — rubric-based assessment, relevance judgements, ranking metrics and reviewer consistency.
- **Evaluation tooling and QA automation** — Python utilities, repeatable test cases, workflow controls and traceable results.

Analytics, workflow automation and machine-learning baselines complement this focus. They help me turn task-level quality signals into clearer operational reporting and practical tools.

## How I build and evaluate

- **Human-centred:** automated checks support reviewers; they do not replace expert judgement for consequential decisions.
- **Transparent:** distinguish rules, heuristics, human ratings and trained models instead of presenting them as interchangeable.
- **Testable:** use sample datasets, automated tests, clear inputs and outputs, documentation and version-controlled workflows.
- **Responsible:** label synthetic examples clearly and state when metrics are illustrative rather than evidence of real-world performance.

## Contact

**Email:** [segunoyeyiolas@gmail.com](mailto:segunoyeyiolas@gmail.com)  
**GitHub:** [github.com/trinitysege](https://github.com/trinitysege)

For opportunities in AI data quality, evaluation, annotation QA, Python tooling and workflow automation, please get in touch.
