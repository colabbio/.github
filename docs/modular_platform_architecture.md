# ColabBio: The Modular "Lego" Architecture Manifesto
## Composable AI Infrastructure for Digital Pathology, Spatial Biology & Real-World Evidence

**Document Version:** 3.0  
**Authors:** ColabBio Core Architecture Team (Lorenzo Olmo Marchal, José María Olmo Millán)  
**Organization:** `@colabbio` ([https://github.com/colabbio](https://github.com/colabbio))  
**Date:** August 2026

---

## 1. Executive Summary & Core Philosophy

Traditional biomedical AI platforms suffer from a critical flaw: **monolithic rigidity**. Academic researchers are forced to install complex server stacks just to test a machine learning model, while clinical hospital environments lack the enterprise governance, PACS integration, and security controls needed to deploy research code.

**ColabBio solves this dilemma through a Modular "Lego Block" Architecture.**

Every component in the ColabBio ecosystem is an **independent, self-contained micro-service or containerized engine**. Researchers and organizations can deploy:
* **A single isolated tool** (e.g., a 56 MB zero-download cloud streaming filesystem).
* **A lightweight CLI pipeline** (e.g., an automated WSI feature extraction and deep MIL trainer on a SLURM supercomputer).
* **A hybrid clinical workstation** (e.g., an interactive web pathology viewer with attention heatmaps).
* **The complete enterprise clinical appliance** (e.g., a multi-tenant MicroK8s cluster with OMERO PACS, FHIR R4, OMOP CDM, and transatlantic federated learning).

```mermaid
graph TD
    subgraph ModularBlocks["🧱 The 5 Independent ColabBio Lego Blocks"]
        B1["<b>Block 1: MedVFS (56 MB)</b><br/>FUSE Cloud Streaming Engine<br/>(Zero local disk footprint)"]
        B2["<b>Block 2: SlideLab (2.8 GB)</b><br/>In-Memory VRAM Tile Extractor<br/>(Macenko + ResNet50 / UNI)"]
        B3["<b>Block 3: abMIL Nextflow</b><br/>Deep Attention MIL Trainer<br/>(SLURM / Docker / Singularity)"]
        B4["<b>Block 4: cb_path_viewer (119 MB)</b><br/>Interactive A2UI Web Pathology<br/>(Zoom, Pan & Heatmap Overlays)"]
        B5["<b>Block 5: Clinical Core (cb-svc-ai)</b><br/>OMERO PACS + FHIR R4 + OMOP<br/>(HIPAA/GDPR Clinical Audit)"]
    end

    subgraph Tiers["🚀 The 4 Operational Composition Levels"]
        T1["<b>Level 1: Pure Scientific Pipeline</b><br/>(UCSF Wynton HPC / Stanford / Laptop)<br/>👉 Block 2 + Block 3"]
        T2["<b>Level 2: Zero-Download Cloud RWE</b><br/>(Bay Area Biotech Startups / GCP Spot)<br/>👉 Block 1 + Block 2"]
        T3["<b>Level 3: Diagnostic Companion UI</b><br/>(Clinical Trials / Pathologist Review)<br/>👉 Block 4 + Block 5"]
        T4["<b>Level 4: Full Hospital Appliance</b><br/>(Horizon Europe / EU Cancer Center)<br/>👉 All Blocks 1-5 + Tailscale Mesh"]
    end

    B2 & B3 --> T1
    B1 & B2 --> T2
    B4 & B5 --> T3
    B1 & B2 & B3 & B4 & B5 --> T4
```

---

## 2. The 5 Independent Lego Blocks (Component Catalog)

| Block # | Component Name | Container Tag (`ghcr.io`) | Size | Core Functionality | Can Run Standalone? |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **1** | **MedVFS** | `ghcr.io/colabbio/medvfs:latest` | **56.1 MB** | Mounts Cloud Storage (GCS/S3/MinIO) as a virtual POSIX drive via FUSE. Streams chunks on-demand straight to RAM. | ✅ **YES** (1 command) |
| **2** | **SlideLab Engine** | `ghcr.io/colabbio/slidelab:latest` | **2.84 GB** | Streams WSI tiles directly to GPU VRAM, applies Macenko stain normalization, and extracts 1024-dim neural embeddings. | ✅ **YES** (Python / CLI) |
| **3** | **abMIL Pipeline** | `ghcr.io/colabbio/abmil-trainer:latest`<br/>`colabbio/cb-slidelab-abmil` | **8.26 GB** | Nextflow DSL2 orchestration for Gated Attention MIL training, cross-validation, PAC certainty scoring, and ONNX export. | ✅ **YES** (Nextflow) |
| **4** | **Pathology Viewer** | `ghcr.io/colabbio/cb-path-viewer:latest` | **119 MB** | Flutter Web / NGINX interactive pathology viewer with sub-pixel zooming ($2\times \rightarrow 40\times$) and A2UI attention heatmap overlays. | ✅ **YES** (Web App) |
| **5** | **Clinical Core & MCP** | `ghcr.io/colabbio/cb-svc-ai:v5` | **1.13 GB** | Spring AI & LangChain4j backend, OMERO BlitzGateway bridge, MCP Tools, and HL7 FHIR R4 / OMOP CDM clinical transformers. | ✅ **YES** (REST / MCP) |

---

## 3. Deep Dive into the 4 Operational Tiers

```mermaid
timeline
    title ColabBio Deployment Flexibility Across Project Scales
    section Level 1 : Pure CLI / HPC : Zero Infrastructure : Nextflow One-Liner : UCSF Wynton / SLURM : PhD Research
    section Level 2 : Cloud Zero-Download : 56 MB MedVFS Daemon : GCP Spot L4 / A100 : Biotech RWE Services
    section Level 3 : Clinical Companion : Web Viewer + OMERO : Interactive Heatmaps : Pathologist Diagnostic Review
    section Level 4 : Full Enterprise : MicroK8s / VM Appliance : FHIR + OMOP + PACS + Mesh : EU Grants & Hospital Consortia
```

---

### 🔹 LEVEL 1: Pure Scientific Pipeline (HPC / Supercomputer Mode)
* **Target Audience:** Computational Biology PhDs (e.g. UCSF, Stanford), academic labs with SLURM/PBS clusters.
* **Composed of:** `Block 2 (SlideLab)` + `Block 3 (abMIL Nextflow)`.
* **Infrastructure Footprint:** **ZERO**. No Kubernetes, no databases, no web servers, no root permissions.
* **How It Runs:**
  ```bash
  nextflow run colabbio/cb-slidelab-abmil -r main -profile wynton --slides_path /wynton/group/wsi_data
  ```
* **Key Advantages:**
  1. Nextflow automatically pulls from `ghcr.io/colabbio/*` and compiles Singularity `.sif` binaries on the fly.
  2. Scales to 50,000 Whole Slide Images across hundreds of SLURM GPU worker nodes.
  3. Outputs clean, standardized research artifacts (`.h5` feature matrices, PyTorch `model.pt`, and publication-ready ROC-AUC curves).

---

### 🔹 LEVEL 2: Zero-Download Cloud RWE (On-Demand Cloud Spot Mode)
* **Target Audience:** Fast-turnaround Real-World Evidence (RWE) consulting, biomarker discovery for Bay Area biotech startups.
* **Composed of:** `Block 1 (MedVFS)` + `Block 2 (SlideLab)`.
* **Infrastructure Footprint:** Single Spot GPU Virtual Machine on Google Cloud / AWS (e.g., NVIDIA L4 @ \$0.70/hour).
* **The Business Scenario:** A biotech client provides access to 5 Terabytes of biopsy slides in their AWS S3 or GCP bucket.
* **How It Runs:**
  ```bash
  # 1. Mount client bucket in memory with 0 GB disk consumed
  docker run -d --privileged -v /mnt/vfs:/mnt/vfs:shared ghcr.io/colabbio/medvfs:latest \
      --backend gcs --bucket client-cancer-biopsies --mount /mnt/vfs

  # 2. Extract features directly to VRAM in parallel
  python3 SlidePreprocessing.py -i /mnt/vfs/slides -o /mnt/vfs/features --stream_features
  ```
* **Key Advantages:**
  1. **No Data Egress / No Huge Disks:** Eliminates the need to download 5 TB of `.svs` files.
  2. **Speed:** Completes extraction of thousands of patients in hours for less than \$5 in compute cost.

---

### 🔹 LEVEL 3: Interactive Diagnostic Companion (Pathologist Review Mode)
* **Target Audience:** Clinical trial validation, interactive biomarker grading with board-certified pathologists.
* **Composed of:** `Block 4 (cb_path_viewer)` + `Block 5 (OMERO PACS & MCP Tools)`.
* **Infrastructure Footprint:** Lightweight Docker Compose or standalone container.
* **How It Runs:**
  ```bash
  docker run -d -p 8080:80 ghcr.io/colabbio/cb-path-viewer:latest
  ```
* **Key Advantages:**
  1. **Live High-Resolution Navigation:** Allows smooth, non-snapping mouse wheel zoom ($2\times \rightarrow 40\times$) and panning over gigapixel slides.
  2. **Explainable AI:** Displays the model's Gated Attention Heatmap overlaid directly on the tissue, highlighting the exact malignant cellular regions that determined the patient's prognosis.

---

### 🔹 LEVEL 4: Full Enterprise Clinical Appliance (Hospital & Grant Mode)
* **Target Audience:** European Health Data Space (EHDS) projects, Horizon Europe / IHI Consortia, multi-center hospital networks.
* **Composed of:** **ALL Blocks 1 through 5** integrated into a hardened **MicroK8s / VM Appliance (QCOW2 / OVA)** with Tailscale WireGuard Mesh.
* **Infrastructure Footprint:** On-premise hospital server behind strict institutional firewalls or dedicated Kubernetes cluster.
* **Capabilities:**
  1. **Hospital PACS Integration:** Direct ingestion from hospital VNA / DICOM scanners into OMERO BlitzGateway.
  2. **EHR Interoperability:** Automatically ingests clinical histories and outputs predictions as standard **HL7 FHIR R4 DiagnosticReports** and **OMOP CDM v5.4 ConditionOccurrences**.
  3. **Transatlantic Federated Learning:** Local hospital data never leaves the building. Only model weight gradients and Out-of-Distribution (OOD) certainty metrics are aggregated across the Tailscale mesh.

---

## 4. Architectural Summary: Why This Gives Us an Unfair Advantage

```mermaid
quadrantChart
    title Platform Adaptability & Computational Overhead
    x-axis Low Infrastructure Overhead --> High Infrastructure Capabilities
    y-axis Single Researcher --> Multi-Center Hospital Network
    quadrant-1 Level 4: Full Hospital Appliance (EU Grants & PACS)
    quadrant-2 Level 3: Diagnostic Companion UI (Clinical Trials)
    quadrant-3 Level 1: Pure HPC One-Liner (UCSF Wynton PhD)
    quadrant-4 Level 2: Zero-Download Cloud RWE (Biotech Services)
    "Level 1 (Nextflow CLI)": [0.15, 0.2]
    "Level 2 (MedVFS + Cloud)": [0.35, 0.4]
    "Level 3 (Web Viewer + OMERO)": [0.65, 0.6]
    "Level 4 (Full MicroK8s Stack)": [0.9, 0.85]
```

1. **For Academic Excellence (Lorenzo's PhD at UCSF):**  
   He can operate at **Level 1**, moving fast, publishing papers in *Nature Methods* and *Bioinformatics*, and running jobs effortlessly on UCSF Wynton without asking cluster administrators for complex infrastructure.

2. **For Commercial Real-World Evidence (RWE Services in SF Bay Area):**  
   You can operate at **Level 2**, executing spot data-lake mining for biotech startups with near-zero compute costs and blazing turnaround times.

3. **For Institutional Grants & Clinical Trials (Horizon Europe & EHDS):**  
   You can deploy at **Level 4**, delivering a turn-key, HIPAA/GDPR-compliant hospital appliance that establishes your consortium as a world leader in digital pathology and spatial AI.
