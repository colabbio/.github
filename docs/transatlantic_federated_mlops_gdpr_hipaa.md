# ColabBio: Operaciones MLOps Multicéntricas Transatlánticas (EE.UU. y Unión Europea)

## 1. El Desafío Regulatorio Transatlántico: GDPR vs. HIPAA

La realización de ensayos clínicos y el entrenamiento de modelos de IA oncológica entre hospitales de **Estados Unidos y la Unión Europea** suele verse bloqueada por la incompatibilidad de sus marcos legales de privacidad:

* **GDPR (Reglamento General de Protección de Datos en la UE)**: Prohíbe estrictamente la transferencia de datos biomédicos de pacientes europeos fuera del Espacio Económico Europeo (EEE) sin salvaguardas extremas (Schrems II).
* **HIPAA (EE.UU.)**: Exige que la Información Médica Protegida (PHI) permanezca dentro de infraestructuras auditadas con acuerdos BAA.
* **El Problema Tradicional**: Es ilegal e inviable transferir terabytes de imágenes gigapíxel (WSI) y datos genómicos entre Europa y EE.UU. para centralizarlos en un único almacén.

```mermaid
flowchart TD
    subgraph EU_Region["Región Unión Europea (GDPR Compliant)"]
        HOSP_EU["Hospitales UE (Vall d'Hebron, Karolinska, La Paz)"]
        DATA_EU[("Data Lake UE (europe-west1)<br/>WSIs + FHIR Locales")]
        COMP_EU["Cómputo Local UE (SlideLab + ABMIL)"]
        HOSP_EU --> DATA_EU
        DATA_EU <--> COMP_EU
    end

    subgraph US_Region["Región Estados Unidos (HIPAA Compliant)"]
        HOSP_US["Hospitales EE.UU. (Mayo Clinic, MSKCC, MD Anderson)"]
        DATA_US[("Data Lake EE.UU. (us-central1)<br/>WSIs + FHIR Locales")]
        COMP_US["Cómputo Local EE.UU. (SlideLab + ABMIL)"]
        HOSP_US --> DATA_US
        DATA_US <--> COMP_US
    end

    subgraph Global_Coordination["Coordinación MLOps Global (Sin transferencia de PHI)"]
        MLFLOW_GLOBAL["MLflow Global Model Registry"]
        WEIGHTS[("Pesos de Modelos Anonimizados (.pt / .onnx)")]
        METRICS["Benchmarking Transatlántico & Validación Cruzada"]
    end

    COMP_EU -->|"Sube únicamente Pesos & Métricas"| WEIGHTS
    COMP_US -->|"Sube únicamente Pesos & Métricas"| WEIGHTS
    WEIGHTS --> MLFLOW_GLOBAL
    MLFLOW_GLOBAL --> METRICS
```

---

## 2. Cómo ColabBio Resuelve el MLOps Multicentro Global

ColabBio implementa una arquitectura de **MLOps Federado y Distribuido** que respeta la soberanía territorial de los datos mediante tres pilares:

### 2.1. Soberanía Local de Datos (*Zero-Egress de PHI*)
* **En Europa**: El archivo `vfs.yaml` apunta a los repositorios locales del hospital o a un bucket GCS/S3 en la UE (`europe-west1` / `europe-southwest1`). Las imágenes gigapíxel **nunca salen de Europa**.
* **En EE.UU.**: El archivo `vfs.yaml` apunta a los servidores locales o al bucket US (`us-central1`). Los datos protegidos por HIPAA **nunca salen de EE.UU.**
* El preprocesamiento con **SlideLab** y la extracción de embeddings se ejecutan localmente en cada nodo.

### 2.2. Sincronización Segura de Pesos y Gradientes (*Data Lake Híbrido*)
* Solo viajan a través del Atlántico artefactos matemáticos **100% desprovistos de información personal**:
  * Checkpoints de pesos PyTorch / ONNX (`models/`).
  * Curvas de pérdida y métricas agregadas en MLflow (`mlflow-artifacts/`).
  * Anotaciones agregadas y esquemas de validación.
* Los scripts [`backup-databases.sh`](https://github.com/colabbio/cb-slidelab-abmil/blob/main/scripts/backup-databases.sh) y [`sync-data-lake.sh`](https://github.com/colabbio/cb-slidelab-abmil/blob/main/scripts/sync-data-lake.sh) gestionan la réplica selectiva de metadatos de forma segura.

### 2.3. Despliegue Idéntico con los mismos 2 YAMLs
* La belleza de la arquitectura es que un mismo pipeline definido en [`study.yaml`](https://github.com/colabbio/cb-slidelab-abmil/blob/main/study.yaml) se distribuye a todos los centros de la red global sin cambiar una sola línea de código de deep learning.
* Cada centro adapta únicamente su archivo [`vfs.yaml`](https://github.com/colabbio/cb-slidelab-abmil/blob/main/vfs.yaml) para conectar sus fuentes de datos locales (PACS de patología o FHIR).

---

## 3. Casos de Uso Clave para Consorcios US-EU

### 3.1. Validación Externa Cruzada para Aprobación Regulatoria Dual (FDA + CE-IVDR)
* Un modelo de detección de biomarcadores tumorales entrenado en cohortes de EE.UU. (p. ej. *TCGA + Mayo Clinic*) puede ser evaluado inmediatamente sobre cohortes de validación independientes en hospitales europeos (*Vall d'Hebron, La Paz, Charité*).
* Esto proporciona a la startup o consorcio la **evidencia clínica externa y generalizada** que exigen simultáneamente la **FDA en EE.UU.** y la **Agencia Europea de Medicamentos (EMA / Marcado CE-IVDR)**.

### 3.2. Aprendizaje Federado (*Federated Learning*)
* Soporte nativo para entrenamientos colaborativos con agregación federada (*Federated Averaging / NVFlare / Flower*):
  1. El nodo central distribuye los pesos base.
  2. Los centros en EE.UU. y la UE entrenan épocas locales sobre sus biopsias privadas.
  3. Cada centro sube únicamente sus gradientes al Data Lake de coordinación.
  4. El modelo global se actualiza sin que ningún hospital comparta sus datos con terceros.

### 3.3. Inferencia Interactiva en el Visor de Patología Transatlántico
* Un patólogo en Madrid o Barcelona y un patólogo en Boston o Houston pueden evaluar el mismo caso o comparar diagnósticos asistidos por IA a través del visor [`cb_path_viewer`](https://github.com/colabbio) conectado a los servidores de inferencia Triton locales de cada centro.

---

## 4. Conclusión

ColabBio es la solución ideal para operaciones MLOps multicéntricas transatlánticas: **permite colaborar a escala global en la investigación del cáncer mientras garantiza el 100% de cumplimiento con GDPR en Europa y HIPAA en Estados Unidos**.
