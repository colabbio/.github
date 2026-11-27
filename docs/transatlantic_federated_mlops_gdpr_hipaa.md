# ColabBio: Transatlantic Multi-Center Federated MLOps (US & EU)

## 1. The Transatlantic Regulatory Challenge: GDPR vs. HIPAA

Running clinical studies and training oncology AI models across hospitals in the **United States and the European Union** is frequently blocked by incompatible data-privacy frameworks:

* **GDPR (General Data Protection Regulation, EU):** Strictly restricts the transfer of European patient biomedical data outside the European Economic Area (EEA) without stringent legal safeguards (Schrems II).
* **HIPAA (United States):** Requires Protected Health Information (PHI) to remain inside audited, BAA-covered infrastructure.
* **The Traditional Bottleneck:** Copying terabytes of gigapixel Whole Slide Images (WSIs) and genomic files across the Atlantic into a centralized data lake is both legally prohibitive and operationally impractical.

```mermaid
flowchart TD
    subgraph EU_Region["European Union Region (GDPR Compliant)"]
        HOSP_EU["EU Hospitals (e.g., Vall d'Hebron, Karolinska, La Paz)"]
        DATA_EU[("EU Data Store (europe-west1)<br/>Local WSIs + FHIR/OMOP")]
        COMP_EU["Local EU Compute (MedVFS + SlideLab + ABMIL)"]
        HOSP_EU --> DATA_EU
        DATA_EU <--> COMP_EU
    end

    subgraph US_Region["United States Region (HIPAA Compliant)"]
        HOSP_US["US Hospitals (e.g., Academic Medical Centers)"]
        DATA_US[("US Data Store (us-central1)<br/>Local WSIs + FHIR/OMOP")]
        COMP_US["Local US Compute (MedVFS + SlideLab + ABMIL)"]
        HOSP_US --> DATA_US
        DATA_US <--> COMP_US
    end

    subgraph Global_Coordination["Global MLOps Coordination (Zero PHI Egress)"]
        MLFLOW_GLOBAL["Global Model Registry"]
        WEIGHTS[("De-identified Model Weights (.pt / .onnx)")]
        METRICS["Transatlantic Benchmarking & Cross-Validation"]
    end

    COMP_EU -->|"Weights & Metrics Only"| WEIGHTS
    COMP_US -->|"Weights & Metrics Only"| WEIGHTS
    WEIGHTS --> MLFLOW_GLOBAL
    MLFLOW_GLOBAL --> METRICS
```

---

## 2. How ColabBio Solves Global Multi-Center MLOps

ColabBio implements a **Federated, Distributed MLOps Architecture** that preserves territorial data sovereignty through three pillars:

### 2.1. Local Data Sovereignty (*Zero PHI Egress*)
* **In Europe:** `vfs.yaml` binds to the hospital's local repositories or an EU regional bucket (`europe-west1` / `europe-southwest1`). Gigapixel images **never leave Europe**.
* **In the US:** `vfs.yaml` binds to local hospital servers or a US regional bucket (`us-central1`). HIPAA-protected data **never leaves the United States**.
* Preprocessing with **SlideLab** and embedding extraction run locally on each node over **MedVFS** (`cb-vfs`).

### 2.2. Secure Synchronization of Weights & Metrics (*Hybrid Data Plane*)
* Only **100% non-PHI mathematical artifacts** cross regional boundaries:
  * PyTorch / ONNX model checkpoints (`models/`).
  * Training loss curves and aggregate validation metrics.
  * Aggregate cohort schemas and SHA-256 lineage manifests.
* Operational utilities such as [`backup-databases.sh`](https://github.com/colabbio/cb-slidelab-abmil/blob/main/scripts/backup-databases.sh) and [`sync-data-lake.sh`](https://github.com/colabbio/cb-slidelab-abmil/blob/main/scripts/sync-data-lake.sh) handle selective metadata synchronization.

### 2.3. Identical Pipeline Across Regions
* The same declarative **Nextflow DSL2** pipeline (`cb-slidelab-abmil`) is distributed across every participating center without changing a single line of deep learning code.
* Each site only customizes its local [`vfs.yaml`](https://github.com/colabbio/cb-slidelab-abmil/blob/main/vfs.yaml) to bind its local PACS, OMERO, OMOP, or FHIR sources.

---

## 3. Key Use Cases for US–EU Consortia

### 3.1. External Cross-Validation for Dual Regulatory Approval (FDA + CE-IVDR)
* A biomarker model trained on US cohorts can be evaluated immediately against independent validation cohorts in European hospitals without moving patient data.
* This provides consortia and translational teams with the **external, multi-site clinical evidence** required by both the **US FDA** and **European regulatory authorities (EMA / CE-IVDR)**.

### 3.2. Federated Learning
* Supports collaborative training via federated aggregation (*Federated Averaging / NVFlare / Flower*):
  1. The coordinator distributes base model weights.
  2. US and EU sites run local training epochs on their sovereign cohorts.
  3. Each site uploads only de-identified weight updates/gradients.
  4. The global model improves without any hospital sharing raw patient data.

### 3.3. Interactive Multi-Site Inference Review
* Pathologists in Europe and the United States can review de-identified heatmaps, PAC interpretability scores, and model predictions across local inference nodes without transferring raw slides.

---

## 4. Conclusion

ColabBio enables transatlantic multi-center computational science and MLOps—**allowing global collaboration in oncology and precision medicine while maintaining strict GDPR compliance in Europe and HIPAA compliance in the United States**.
