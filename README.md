<p align="center"><img src="logo.svg" alt="FHIRTrustBench — Bukhari Lab" width="630"></p>

<h2 align="center">An Open Benchmark for Evaluating FHIR-Integrated Clinical AI</h2>
<p align="center"><strong>Neeam Shahriar Hayder · Behraj Khan · Syed Ahmad Chan Bukhari</strong><br>Bukhari Lab · St. John's University</p>

<p align="center"><a href="https://doi.org/10.64898/2026.07.08.26357574"><img src="https://img.shields.io/badge/medRxiv-Preprint-176C70?style=for-the-badge" alt="Read the preprint"></a> <a href="https://huggingface.co/datasets/BukhariLab/FHIRTrustBench"><img src="https://img.shields.io/badge/Hugging_Face-Benchmark_Card-FFCA28?style=for-the-badge" alt="Hugging Face"></a> <a href="https://bukharilab.org/"><img src="https://img.shields.io/badge/Bukhari_Lab-Website-9F192F?style=for-the-badge" alt="Bukhari Lab"></a></p>

## Why FHIRTrustBench?

Clinical AI must be evaluated not just for predictive performance, but also for how it integrates with healthcare information infrastructure. FHIRTrustBench provides a structured, evidence-grounded benchmark for assessing FHIR-integrated clinical AI systems. The revised public manuscript describes evaluation across **16 systems, 46 subcriteria and five dimensions**, with independent scoring agreement reported as **Cohen's κ = 0.80**.

### Evaluation workflow

```mermaid
flowchart LR
  A[Clinical AI system] --> B[Public evidence and documentation]
  B --> C[FHIRTrustBench criteria]
  C --> D[Independent ratings]
  D --> E[Evidence-grounded benchmark report]
```

## Read and reproduce

- [Latest public manuscript, version 2](https://www.medrxiv.org/content/10.64898/2026.07.08.26357574v2)
- [Data availability and external artifact links](https://www.medrxiv.org/content/10.64898/2026.07.08.26357574v2.external-links.html)
- [Hugging Face benchmark documentation](https://huggingface.co/datasets/BukhariLab/FHIRTrustBench)

This lab-owned repository is the project landing hub. The paper's data-availability statement points to the original reproducibility artifact and scored evidence; consult those sources for the research release. No copy of the original review artifact, benchmark files, patient data, or code is hosted here. Follow the original artifact's permissions and data terms.

## Citation

Hayder, N. S., Khan, B., & Bukhari, S. A. C. (2026). *FHIRTrustBench: An Open Benchmark for Evaluating FHIR-Integrated Clinical AI*. medRxiv. https://doi.org/10.64898/2026.07.08.26357574

## Intended use

Research and evaluation of clinical AI interoperability and evidence. This benchmark is not a clinical certification or patient-care tool.
