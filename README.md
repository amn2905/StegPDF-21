

# StegPDF-21

**A multi-technique benchmark dataset for PDF steganalysis and machine-learning-based detection.**

<p align="center">
  <a href="https://doi.org/10.1016/j.mex.2026.104333"><img src="https://img.shields.io/badge/Publication-MethodsX-blue?style=for-the-badge" alt="MethodsX Publication"></a>
  <a href="https://data.mendeley.com/datasets/pfvvrydk96/2"><img src="https://img.shields.io/badge/Feature_Dataset-Mendeley_Data-orange?style=for-the-badge" alt="Mendeley Data"></a>
  <a href="https://doi.org/10.5281/zenodo.20256786"><img src="https://img.shields.io/badge/PDF_Corpus-Zenodo-5b6fb5?style=for-the-badge" alt="Zenodo"></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.12-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12"></a>
</p>

<p align="center">
  <a href="https://github.com/amn2905/StegPDF-21"><img src="https://img.shields.io/github/stars/amn2905/StegPDF-21?style=flat-square&color=yellow" alt="GitHub Stars"></a>
  <a href="https://github.com/amn2905/StegPDF-21/fork"><img src="https://img.shields.io/github/forks/amn2905/StegPDF-21?style=flat-square" alt="GitHub Forks"></a>
  <a href="https://github.com/amn2905/StegPDF-21/commits/main"><img src="https://img.shields.io/github/last-commit/amn2905/StegPDF-21?style=flat-square" alt="Last Commit"></a>
  <a href="https://github.com/amn2905/StegPDF-21/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=flat-square" alt="License"></a>
</p>

---

StegPDF-21 provides a reproducible methodology and benchmark resource for studying **hidden-data detection in Portable Document Format (PDF) files**. It combines clean documents with documents generated using eight PDF steganographic techniques, three payload sizes, and a feature representation designed to capture structural, metadata, textual, stream, comment, and image-related characteristics.

The benchmark contains **19,372 PDF samples** and a released feature dataset with **21 numerical features** and a binary class label.

---

## Contents

- [At a glance](#at-a-glance)
- [Research paper and data access](#research-paper-and-data-access)
- [Dataset composition](#dataset-composition)
- [Construction methodology](#construction-methodology)
- [Steganographic techniques](#steganographic-techniques)
- [Feature set](#feature-set)
- [Machine-learning benchmark](#machine-learning-benchmark)
- [Repository contents](#repository-contents)
- [Installation and usage](#installation-and-usage)
- [Scope and limitations](#scope-and-limitations)
- [Authors and correspondence](#authors-and-correspondence)
- [Citation](#citation)
- [License](#license)

## At a glance

| Item | Description |
|---|---|
| Dataset | **StegPDF-21** |
| Research area | Cybersecurity, PDF steganalysis, digital forensics, and machine learning |
| Total PDF samples | **19,372** |
| Clean PDFs | **9,621 (49.66%)** |
| Steganographic PDFs | **9,751 (50.34%)** |
| Final feature set | **21 numerical features** |
| Classes | 2: clean (`0`) and steganographic (`1`) |
| Embedding techniques | 8 |
| Payload sizes | 256, 2,048, and 16,384 bytes |
| Feature-data format | CSV |
| PDF format | PDF documents |
| Source corpus | PDF Association Stressful Corpus |

## Research paper and data access

The dataset and methodology are described in the following peer-reviewed article:

> **Alam, R., & Hamid, M. A. (2027).** StegPDF-21: A systematic methodology for constructing a multi-technique PDF steganalysis benchmark dataset. *MethodsX, 18*, 104333.  
> [https://doi.org/10.1016/j.mex.2026.104333](https://doi.org/10.1016/j.mex.2026.104333)

| Resource | Description |
|---|---|
| [Published research article](https://doi.org/10.1016/j.mex.2026.104333) | Methodology, dataset construction, feature analysis, and benchmark evaluation |
| [Mendeley Data — Version 2](https://data.mendeley.com/datasets/pfvvrydk96/2) | Released feature dataset (DOI: [10.17632/pfvvrydk96.2](https://doi.org/10.17632/pfvvrydk96.2)) |
| [Zenodo PDF repository](https://doi.org/10.5281/zenodo.20256786) | Clean and generated steganographic PDF documents |
| [GitHub repository](https://github.com/amn2905/StegPDF-21) | Source scripts for PDF steganographic generation and feature extraction |
| [PDF Association Stressful Corpus](https://labs.pdfa.org/stressful-corpus/) | Source corpus used during dataset construction |

The **Mendeley Data record** contains the structured feature dataset. The corresponding PDF documents are available separately through **Zenodo**. Each feature-data record is associated with a PDF document through its unique file identifier (for example, `PDF_00001`).

## Dataset composition

The source collection comprised approximately 32,000 PDF documents obtained from six compressed archives of the PDF Association Stressful Corpus. Following validation and duplicate removal, 20,000 unique PDFs were retained. From these, 10,000 documents were selected as clean carrier PDFs for the construction process.

The final released benchmark contains:

| Class | Label | Samples | Share |
|---|---:|---:|---:|
| Clean PDF | `0` | 9,621 | 49.66% |
| Steganographic PDF | `1` | 9,751 | 50.34% |
| **Total** | — | **19,372** | **100.00%** |

The class distribution is close to balanced, making the dataset suitable for supervised binary-classification experiments.

### Dataset construction in numbers

1. Approximately **32,000** source PDFs were collected.
2. **20,000** valid, unique PDFs remained after validation and duplicate removal.
3. **10,000** clean carrier PDFs were selected.
4. Eight embedding techniques and three payload sizes defined **24 technique–payload configurations**.
5. The sampling procedure selected **416 candidates per configuration**, giving **9,984 steganographic candidates**.
6. After feature-extraction and quality-control filtering, **9,751 steganographic PDFs** were retained. The final clean class contains **9,621 PDFs**.

The theoretical generation space from 10,000 carriers and 24 configurations was approximately 240,000 steganographic variants; the released benchmark uses the controlled sample described above rather than the entire theoretical set.

## Construction methodology

The benchmark methodology follows a controlled, repeatable workflow:

```text
PDF Association Stressful Corpus
              |
              v
     PDF validation and cleaning
              |
              v
    Duplicate removal and selection
              |
              v
       Clean carrier PDFs
              |
              v
  8 techniques x 3 payload sizes
              |
              v
    Steganographic PDF generation
              |
              v
       Integrity and quality checks
              |
              v
        Feature extraction
              |
              v
  Correlation-based feature reduction
              |
              v
       Final StegPDF-21 dataset
```

The feature-extraction process initially generated 25 numerical candidate features. Pearson correlation analysis was then used to identify redundancy. Four features with an absolute pairwise correlation greater than `0.90` were removed, leaving the **21-feature representation** released with the benchmark.

## Steganographic techniques

Eight representative PDF steganographic techniques were implemented across different PDF components:

| ID | Technique | Embedding component |
|---|---|---|
| T01 | Metadata hiding | PDF metadata fields, including Title, Author, Keywords, and XMP metadata |
| T02 | White / invisible text insertion | Text layer |
| T03 | Text spacing manipulation | Text objects |
| T04 | Zero-width Unicode injection | Text content |
| T05 | PDF comment injection | PDF comment objects |
| T06 | Embedding unused objects | PDF object structure |
| T07 | Stream padding / junk byte insertion | PDF streams |
| T08 | Image steganography in embedded images | Images embedded within PDF documents |

Each technique was evaluated using three payload sizes:

| Payload level | Size |
|---|---:|
| Low | 256 bytes |
| Medium | 2,048 bytes |
| High | 16,384 bytes |

## Feature set

The released benchmark contains 21 numerical features. They represent document size and structure, metadata, text characteristics, comments, streams, and embedded images.

| Feature group | Features in the released 21-feature set |
|---|---|
| Structural | `file_size`, `page_count`, `object_count`, `avg_objects_per_page`, `orphan_object_depth`, `xref_gap_score`, `page_object_distribution_entropy`, `structural_complexity_score` |
| Metadata | `metadata_length`, `metadata_key_count`, `metadata_value_entropy` |
| Text | `zero_width_unicode_density`, `invisible_text_ratio`, `avg_char_spacing_deviation`, `whitespace_run_variance`, `text_to_nontext_ratio` |
| Comments | `comment_length_ratio` |
| Streams | `padding_byte_ratio` |
| Images | `image_count`, `image_entropy_delta`, `image_size_anomaly` |

### Features removed during correlation analysis

The following four candidate features were excluded from the released feature set:

- `orphan_object_count`
- `unused_object_ratio`
- `custom_metadata_key_count`
- `comment_object_count`

**Important distinction:** `extraction.py` in this repository produces an intermediate 25-candidate-feature output named `features_25_FINAL.csv`. The published benchmark on Mendeley Data contains the final 21-feature representation after correlation-based feature reduction. These are different processing stages and should not be treated as identical files.

### Feature-data labels

Each row in the released CSV represents one PDF document and includes its unique document identifier, numerical feature values, and binary class label:

| Label | Meaning |
|---:|---|
| `0` | Clean PDF |
| `1` | Steganographic PDF |

## Machine-learning benchmark

Six supervised classifiers were evaluated using the released 21-feature representation. The table below reports the results from the published study. **All metrics are expressed as percentages.**

| Classifier | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 64.87% | 64.59% | 66.88% | 65.72% | 71.11% |
| Gaussian Naïve Bayes | 60.24% | 68.38% | 39.10% | 49.75% | 69.01% |
| Support Vector Machine | 74.28% | 76.85% | 69.99% | 73.26% | 82.39% |
| Random Forest | 79.78% | 81.37% | 77.61% | 79.45% | 87.99% |
| **XGBoost** | **81.09%** | 82.90% | 78.67% | **80.73%** | 89.00% |
| LightGBM | 80.83% | **83.02%** | 77.85% | 80.35% | **89.22%** |

### Benchmark highlights

- **Highest accuracy:** XGBoost — **81.09%**.
- **Highest F1-score:** XGBoost — **80.73%**.
- **Highest precision:** LightGBM — **83.02%**.
- **Highest ROC-AUC:** LightGBM — **89.22%**.

These results are baseline comparisons for the StegPDF-21 feature representation under the evaluation protocol reported in the paper. They are not intended to establish a universally best classifier for PDF steganalysis.

### Evaluation protocol

The experiments reported in the article used:

- A stratified **70:30** training–testing split.
- Stratified **5-fold cross-validation** on the training partition.
- Optuna-based hyperparameter optimization with a Median Pruner.
- An independent test partition reserved for final model evaluation.
- A fixed random seed of `42` for randomized sampling and data splitting.

The reported evaluation metrics are accuracy, precision, recall, F1-score, and area under the receiver operating characteristic curve (ROC-AUC).

## Repository contents

```text
StegPDF-21/
|
|-- extraction.py        # Extracts numerical features from PDF documents
|-- stego_generation.py  # Generates PDF samples using the implemented techniques
|-- README.md            # Project and dataset documentation
|-- LICENSE              # Repository license
```

The repository provides the PDF-generation and feature-extraction scripts. The published feature dataset and PDF corpus are distributed through their respective data repositories linked above.

## Installation and usage

### Requirements

- Python **3.12**
- The PDF-processing and feature-extraction dependencies listed below

Install the packages used by the repository scripts:

```bash
pip install numpy pikepdf PyMuPDF Pillow tqdm PyPDF2
```

The machine-learning evaluation described in the paper additionally used Pandas, scikit-learn, XGBoost, LightGBM, Optuna, Matplotlib, Seaborn, and Joblib.

### 1. Clone the repository

```bash
git clone https://github.com/amn2905/StegPDF-21.git
cd StegPDF-21
```

### 2. Generate steganographic PDFs

Before running `stego_generation.py`, update the paths in the `Config` class to match your local environment:

- `clean_dir`: directory containing the clean carrier PDFs.
- `out_root`: destination for generated samples and outputs.

The script expects source files to follow the configured naming convention (for example, `00001.pdf`). Adjust `start_id`, `end_id`, or `clean_name_fmt` when your filenames differ.

Run the generator:

```bash
python stego_generation.py
```

The generated files and split directories are written under the configured output location.

### 3. Extract PDF features

`extraction.py` expects the working directory to contain the following split structure:

```text
splits/
|-- train/
|   |-- clean/
|   `-- stego/
|-- test/
|   |-- clean/
|   `-- stego/
`-- val/
    |-- clean/
    `-- stego/
```

The generation script creates these folders inside its configured `splits/` directory. Run the extractor from that directory, using the path to `extraction.py` in your cloned repository:

```bash
cd <configured-output-directory>/splits
python <path-to-cloned-repository>/extraction.py
```

The script writes its intermediate output to:

```text
output/features_25_FINAL.csv
```

This file contains the 25 candidate features extracted by the script. For experiments using the **published 21-feature benchmark**, download the final feature dataset from [Mendeley Data](https://data.mendeley.com/datasets/pfvvrydk96/2).

## Scope and limitations

StegPDF-21 is designed as a reproducible benchmark for research on PDF steganalysis. Its coverage is bounded by the eight implemented techniques and three predefined payload sizes. It is based on a public source corpus and a handcrafted numerical feature representation; it does not represent every possible PDF-hiding method or all forms of real-world steganographic activity.

Researchers should consider these boundaries when training, evaluating, or comparing detection approaches. The dataset is intended to support further experimentation, extension, and independent benchmarking.

## Authors and correspondence

This dataset and its construction methodology are described in the following publication:

**Rizwan Alam**<sup>1</sup> and **Mohd. Amaan Hamid**<sup>1,*</sup>  
<sup>1</sup> Amity Institute of Information Technology, Amity University Rajasthan, India

<sup>*</sup> Corresponding author: [mohd.hamid@s.amity.edu](mailto:mohd.hamid@s.amity.edu)

**Author contributions (CRediT):**

- **Mohd. Amaan Hamid:** Conceptualization, Methodology, Software, Data curation, Formal analysis, Investigation, Validation, Resources, Visualization, Writing – original draft, Writing – review and editing.
- **Rizwan Alam:** Supervision, Methodology, Validation, Project administration, Resources, Writing – review and editing.

**Repository maintainer:** [Mohd. Amaan Hamid (@amn2905)](https://github.com/amn2905)

## Citation

If you use StegPDF-21, its feature data, PDF samples, or the construction methodology in academic work, please cite the following article:

```bibtex
@article{alam2027stegpdf21,
  title   = {StegPDF-21: A systematic methodology for constructing a multi-technique PDF steganalysis benchmark dataset},
  author  = {Alam, Rizwan and Hamid, Mohd. Amaan},
  journal = {MethodsX},
  volume  = {18},
  pages   = {104333},
  year    = {2027},
  doi     = {10.1016/j.mex.2026.104333}
}
```

## License

This repository states the **Apache License 2.0**. See the [`LICENSE`](LICENSE) file for the applicable terms.

---

<p align="center">
  <strong>StegPDF-21</strong><br>
  A reproducible benchmark for PDF steganalysis research.
</p>

<p align="center">
  <a href="https://doi.org/10.1016/j.mex.2026.104333">Read the paper</a> ·
  <a href="https://data.mendeley.com/datasets/pfvvrydk96/2">Access the dataset</a> ·
  <a href="https://github.com/amn2905/StegPDF-21">Explore the repository</a>
</p>

