# ColabBio

> *"The data doesn't move; the model goes to the data."*

[![ColabBio.org — Advancing Precision Medicine through Open Source](https://raw.githubusercontent.com/colabbio/.github/main/docs/colabbio_org_preview.png)](https://colabbio.org)

**ColabBio** (`https://colabbio.org`) is an **Open Science** infrastructure for **federated training**, **multi-center federated studies**, and **multi-center application distribution** across computational pathology, bioinformatics, and clinical informatics.

Built around **data privacy by design** (zero PHI egress under **GDPR** and **HIPAA**), ColabBio lets research consortia and hospitals distribute containerized AI applications and **Nextflow** pipelines across heterogeneous clinical and HPC nodes—binding **OMOP CDM**, **HL7 FHIR R4**, **Orthanc DICOMweb**, and **OMERO** locally while keeping all raw patient data inside sovereign perimeters and exchanging only de-identified model weights, metrics, and SHA-256 audit manifests.

```mermaid
flowchart LR
    Sources["OMOP · FHIR R4 · Orthanc · OMERO · GCS/S3"] -->|"HTTP Range + 4 MB LRU + Prefetch"| VFS["MedVFS (cb-vfs)"]
    VFS -->|"Read-Only POSIX Mount (/data/vfs)"| SL["SlideLab (Zero-Disk WSI Streaming)"]
    SL -->|"features.h5"| MIL["WSI_MIL (ABMIL + PAC Interpretability)"]
    MIL -->|"MapAnnotations, ROIs & Metrics"| Out["OMERO / Model Registry"]
```

---

## Open-Source Repositories (Apache 2.0)

| Repository | Description | Preprints & Docs |
|---|---|---|
| **[`cb-vfs`](https://github.com/colabbio/cb-vfs)** | **MedVFS** — Go-based medical virtual filesystem (`setup` batch + `serve` FUSE daemon, 3-level prefetch, Cohort ACL kill-switch, K8s/Helm). | [MedVFS Preprint](https://github.com/colabbio/cb-vfs/blob/main/docs/medvfs_article.md) |
| **[`SlideLab`](https://github.com/colabbio/SlideLab)** | Modular H&E WSI preprocessing, QC, Macenko stain normalization, zero-disk MedVFS streaming, and OMERO write-back. | [SlideLab Preprint](https://github.com/colabbio/SlideLab/blob/v2.0/docs/slidelab_article.md) · [Thesis Slides (PDF)](https://github.com/colabbio/SlideLab/blob/v2.0/docs/thesis_presentation.pdf) |
| **[`WSI_MIL`](https://github.com/colabbio/WSI_MIL)** | PyTorch Multiple Instance Learning (`ABMIL`, `TransMIL`, `ProtoMIL`, `CoxMIL`) and **Polarized Attentional Certainty (PAC)**. | [PAC Preprint](https://github.com/colabbio/SlideLab/blob/v2.0/docs/pac_article.md) |
| **[`cb-slidelab-abmil`](https://github.com/colabbio/cb-slidelab-abmil)** | Reference **Nextflow DSL2** pipeline connecting MedVFS, SlideLab, and ABMIL across local multi-GPU, SLURM HPC, and Kubernetes. | [Researcher Guide](https://github.com/colabbio/cb-slidelab-abmil/blob/main/docs/RESEARCHER_GUIDE.md) |

---

## Open-Core Model & Publication Roadmap

ColabBio follows an **Open-Core** model. We are actively working on separating our open-source scientific and data-plane components from our **ColabBio Institutional** platform modules:

| Component | Current Status | Notes |
|---|---|---|
| **MedVFS (`cb-vfs`), `SlideLab`, `WSI_MIL`, `cb-slidelab-abmil`** | **Public (Apache 2.0)** | Core data-plane, WSI preprocessing, MIL/PAC models, and reference pipeline. |
| **Generic Nextflow Modules, Public Docs & Researcher CLI / `A2UI` Schemas** | **Work in Progress (Private)** | Undergoing decoupling, sanitization, and security review prior to Apache 2.0 release. |
| **ColabBio Institutional Platform** | **Institutional (Private)** | Multi-tenant hospital control-plane, IAM/RBAC governance, clinical workstation UX, and site-specific deployment wrappers. |

---

## Vision, Federated Architecture & Whitepapers

- **[Modular "Lego" Architecture Manifesto](https://github.com/colabbio/.github/blob/main/docs/modular_platform_architecture.md)** — Composable AI infrastructure for digital pathology, spatial biology, and Real-World Evidence.
- **[Transatlantic Federated MLOps (GDPR & HIPAA)](https://github.com/colabbio/.github/blob/main/docs/transatlantic_federated_mlops_gdpr_hipaa.md)** — Zero-egress multi-center training across US and European hospital networks.
- **[Universal Platform: Neuroscience & Brain Organoids Extension](https://github.com/colabbio/.github/blob/main/docs/universal_neuroscience_extension.md)** — Extending federated zero-egress pipelines to neuro-AI and 2D+t organoid imaging.
