# 🧬 ConoAH: A Protein Language Model-Based Framework for Complete Conotoxin Precursor Peptide Recognition

**ConoAH** is a deep learning framework for recognizing complete conotoxin precursor peptides (CCPs) using pretrained protein language models (PLMs).

Unlike methods that focus exclusively on mature conotoxin peptides, ConoAH uses complete precursor protein sequences as input to distinguish CCPs from non-conotoxin proteins from *Conus* (NCPs).

The framework evaluates multiple protein language models and fine-tuning strategies. **Ankh with full fine-tuning (Ankh-FFT)** was selected as the final model based on comparative evaluation.

---

## 📁 Project Structure

```text
ConoAH/
├── README.md
├── requirements.txt
│
├── configs/
│
├── training/
│   ├── full_finetuning/
│   └── lora/
│
├── evaluation/
│
├── interpretability/
│   ├── integrated_gradients/
│   ├── attention/
│   └── region_ablation/
│
├── analysis/
│   ├── sequence_composition/
│   ├── motif_analysis/
│   ├── embedding_visualization/
│   └── cross_species/
│
├── data/
│
└── models/
```

*Note: The directory structure above describes the intended organization of the project. Please refer to the actual repository contents for available scripts and files.*

---

## ⚡ Quick Start

Clone the repository:

```bash
git clone https://github.com/21jiangyuqing/ConoAH.git
cd ConoAH
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

The project includes training, evaluation, prediction, and interpretability workflows. The execution commands depend on the selected model and analysis task.

**For prediction with the final Ankh-FFT model**, the fine-tuned checkpoint and corresponding inference script are required. Their availability and download instructions will be provided when the model files are released.

---

## 🧠 Model Description

Four pretrained protein language models were evaluated:

| Model | Architecture |
|---|---|
| ESM2 | Transformer-based protein language model |
| Ankh | T5-based protein language model |
| ProtBert | BERT-based protein language model |
| ProteinBERT | Protein language model with local and global sequence representations |

Two fine-tuning strategies were investigated:

- **Full fine-tuning (Full-FT):** All pretrained model parameters are updated during supervised training.
- **Low-Rank Adaptation (LoRA):** Trainable low-rank matrices are introduced into selected model components to reduce the number of trainable parameters.

Ankh-FFT was selected as the final model following comparative evaluation. Other model configurations were retained for benchmarking and comparative analysis.

---

## 📥 Input Format

The primary recognition task uses complete conotoxin precursor protein sequences in FASTA format.

- **Positive samples (CCPs):** Complete conotoxin precursor peptide sequences.
- **Negative samples (NCPs):** Non-conotoxin protein sequences from *Conus*.

Example FASTA format:

```fasta
>Sequence_1
MKWVTFISLLFLFSSAYS...
>Sequence_2
MALWMRLLPLLALLALWG...
```

For the main recognition task, input sequences should represent complete precursor proteins rather than isolated mature peptide regions.

Sequence preprocessing and input-length settings should follow the configuration of the selected model.

---

## 🚀 Main Functionalities

### 1. Model Training

ConoAH supports two model adaptation strategies:

- Full-parameter fine-tuning of pretrained protein language models.
- LoRA-based parameter-efficient fine-tuning.

The evaluated models include ESM2, Ankh, ProtBert, and ProteinBERT.

### 2. Model Evaluation

Independent evaluation is performed using separately collected test datasets.

The evaluation metrics include:

- Accuracy (ACC)
- Sensitivity (SN)
- Specificity (SP)
- Precision
- F1-score
- Matthews correlation coefficient (MCC)
- Area under the ROC curve (AUROC)
- Area under the precision-recall curve (AUPRC)

### 3. Sequence and Motif Analysis

Amino acid composition and sequence motif analyses are used to characterize sequence-level patterns associated with CCPs.

### 4. Embedding Visualization

Sequence representations extracted from pretrained and fine-tuned models can be visualized using dimensionality reduction methods, including UMAP and t-SNE.

### 5. Model Interpretability

The framework includes several complementary analyses:

- **Integrated Gradients (IG):** Residue-level attribution analysis of model predictions.
- **Attention analysis:** Comparison of attention patterns before and after Ankh fine-tuning.
- **Precursor-region ablation:** Comparison of targeted deletion effects with equal-length random deletion controls for annotated signal peptide, propeptide, peptide, and chain regions.

### 6. Cross-Species Exploratory Evaluation

The trained model is also used for exploratory screening of protein sequences from other animal lineages to investigate its potential applicability beyond *Conus* proteins.

This analysis is exploratory and should not be interpreted as experimental toxin validation.

---

## 🔧 Installation

### Environment

ConoAH is implemented in Python and relies on deep learning and bioinformatics libraries.

It is recommended to create an isolated Python environment before installing the dependencies.

```bash
python -m venv conoah_env
```

Activate the environment:

**Linux / macOS**

```bash
source conoah_env/bin/activate
```

**Windows**

```bash
conoah_env\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

The exact package versions and hardware requirements should be checked against the corresponding scripts and configuration files.

### Pretrained Models

ConoAH uses pretrained checkpoints from the original model providers:

- [ESM2](https://huggingface.co/facebook/esm2_t36_150M_UR50D)
- [Ankh](https://huggingface.co/ElnaggarLab/ankh3-large)
- [ProtBert](https://huggingface.co/Rostlab/prot_bert)
- [ProteinBERT](https://github.com/nadavbra/protein_bert)

Please follow the original model documentation for checkpoint acquisition and setup. Model paths should be configured according to the corresponding training or inference scripts.

---

## 📊 Evaluation and Analysis

The project contains workflows for evaluating model performance and investigating sequence-level characteristics.

| Component | Description |
|---|---|
| Independent evaluation | Classification performance on independent CCP and NCP datasets |
| Sequence composition | Amino acid composition and sequence feature analysis |
| Motif analysis | Identification and characterization of sequence motifs |
| Embedding visualization | UMAP and t-SNE visualization of protein representations |
| Integrated Gradients | Residue-level attribution analysis |
| Attention analysis | Pre- and post-fine-tuning attention comparison |
| Region ablation | Annotation-guided deletion and random-deletion control analysis |
| Cross-species exploration | Exploratory evaluation on proteins from other animal lineages |

Refer to the corresponding directories and script documentation for task-specific execution instructions.

---

## 📦 Data and Model Availability

Protein sequences used in this project were collected from public protein databases and conotoxin-related resources.

Dataset construction, sequence filtering, redundancy reduction, and partitioning procedures are described in the corresponding project documentation and research publication.

Large datasets and model checkpoints may not be distributed directly through this repository. Where applicable, download links and access instructions will be provided separately.

---

## 🔁 Reproducibility

The repository is intended to provide the scripts and configuration information required to reproduce the computational analyses, including:

- Dataset preprocessing and preparation.
- Model fine-tuning and training.
- Independent model evaluation.
- Prediction and performance assessment.
- Sequence-level interpretability analyses.
- Downstream sequence and cross-species analyses.

Please refer to individual scripts and configuration files for implementation-specific parameters.

---

## 📄 Citation

If you use ConoAH in your research, please cite the corresponding publication:

**Citation information will be added after publication.**

---

## ⚠️ Notes

- The primary task is the recognition of complete conotoxin precursor peptides, not the prediction of toxin activity from isolated mature peptides.
- Model predictions represent computational classification results and do not establish biological toxicity or experimental activity.
- Reproducibility may depend on the availability of pretrained checkpoints, fine-tuned weights, datasets, and compatible computational environments.

---

## 📬 Contact

For questions, suggestions, or implementation-related issues, please open an issue in the [GitHub repository](https://github.com/21jiangyuqing/ConoAH).
