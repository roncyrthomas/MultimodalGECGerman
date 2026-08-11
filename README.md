# Multimodal German Grammatical Error Correction

This repository contains the implementation and experimental code for my **Master's thesis on Multimodal Grammatical Error Correction (GEC) for German**.

The project investigates whether incorporating **multimodal information** alongside textual representations can improve the detection and correction of grammatical errors in German.

---

## Abstract

Grammatical Error Correction (GEC) is the task of automatically identifying and correcting errors in written language. While recent neural approaches have achieved strong performance using textual information, written language can also be interpreted in relation to other modalities.

This thesis investigates the use of **multimodal information for German GEC**, exploring how information from different sources can be combined to improve grammatical error correction.

The research focuses on developing and evaluating a system-combination framework in which multiple correction hypotheses can be generated and subsequently combined using different decoding and selection strategies.

The implemented framework explores approaches including **voting, stacking, greedy decoding, beam search, edit-based processing, and fluency-aware candidate selection**.

---

## Research Question

The central research question investigated in this thesis is:

> **Can multimodal and multi-system information be effectively combined to improve grammatical error correction for German text?**

The work explores how complementary information from different models and representations can be incorporated into the correction process and whether system combination can improve the quality and robustness of the resulting corrections.

---

## Research Objectives

The thesis aims to:

1. Investigate approaches for German Grammatical Error Correction.
2. Explore the use of multimodal information for grammatical correction.
3. Develop a framework for combining predictions from multiple GEC systems.
4. Investigate different candidate selection and decoding strategies.
5. Evaluate the effectiveness of system combination for German GEC.
6. Analyse the strengths and limitations of different combination strategies.

---

## Methodology

The proposed framework treats GEC as a **candidate generation and selection problem**.

Multiple systems generate candidate corrections for the same input sentence. These candidates are subsequently processed and combined to determine the most suitable correction.

```text
                    Input Text
                        │
                        ▼
              ┌──────────────────┐
              │  GEC Systems /    │
              │  Model Outputs    │
              └─────────┬────────┘
                        │
             Multiple Candidates
                        │
                        ▼
               Edit Representation
                        │
          ┌─────────────┼─────────────┐
          │             │             │
          ▼             ▼             ▼
       Voting       Stacking      Decoding
          │             │        ┌────┴────┐
          │             │     Greedy     Beam
          │             │
          └─────────────┼─────────────┘
                        │
                        ▼
                 Fluency Scoring
                        │
                        ▼
                Final Correction
```

The framework is designed to allow different system-combination approaches to be investigated independently.

---

## System Combination

A major component of the research is the combination of predictions produced by different GEC systems.

### Voting

Voting uses agreement between systems to identify corrections that are supported by multiple predictions.

### Stacking

Stacking investigates whether the outputs of multiple GEC systems can be combined at a higher level to produce improved predictions.

### Greedy Decoding

Greedy decoding selects corrections iteratively based on the scoring mechanism available at each stage.

### Beam Search

Beam search maintains multiple candidate correction hypotheses simultaneously, allowing alternative correction paths to be explored before selecting the final output.

### Edit-Based Combination

Rather than treating each corrected sentence as a single prediction, the framework represents corrections in terms of individual edits. This enables more fine-grained comparison and combination of the outputs of different systems.

### Fluency-Aware Selection

Fluency information is incorporated as an additional signal when comparing candidate corrections, allowing the framework to consider not only whether a correction addresses an error but also whether the resulting sentence is linguistically natural.

---

## Repository Structure

```text
MultimodalGECGerman/
│
├── beam.py
├── edits.py
├── fluency.py
├── greedy.py
├── models.py
├── pipeline.py
├── stacking.py
├── voting.py
├── utils.py
├── run_gec.py
│
├── requirements.txt
├── LICENSE
└── README.md
```

### Core Components

| File          | Description                                         |
| ------------- | --------------------------------------------------- |
| `models.py`   | Model loading and prediction utilities              |
| `edits.py`    | Representation and manipulation of correction edits |
| `voting.py`   | Voting-based system combination                     |
| `stacking.py` | Stacking-based system combination                   |
| `greedy.py`   | Greedy decoding                                     |
| `beam.py`     | Beam-search decoding                                |
| `fluency.py`  | Fluency-based candidate evaluation                  |
| `pipeline.py` | Overall GEC processing pipeline                     |
| `utils.py`    | Supporting utilities                                |
| `run_gec.py`  | Main execution entry point                          |

---

## Experimental Framework

The experimental framework is designed to compare individual GEC systems against different system-combination approaches.

A typical experiment follows the process:

```text
Dataset
   │
   ▼
Generate predictions
   │
   ▼
Extract / represent edits
   │
   ▼
Generate candidate corrections
   │
   ├── Voting
   ├── Stacking
   ├── Greedy decoding
   └── Beam search
   │
   ▼
Candidate scoring
   │
   ▼
Final prediction
   │
   ▼
Evaluation
```

This enables analysis of both **overall performance** and the behaviour of individual combination strategies.

---

## Evaluation

The systems are evaluated using established evaluation methodologies for Grammatical Error Correction.

The evaluation considers factors including:

* Correction precision
* Correction recall
* F-score
* Quality of generated corrections
* Fluency of corrected sentences

Where applicable, the performance of the combined systems is compared against the underlying individual GEC systems.

---

## Research Contributions

The thesis investigates several aspects of system combination for German GEC:

* A framework for combining outputs from multiple GEC systems.
* Edit-level representation of candidate corrections.
* Investigation of voting and stacking approaches.
* Investigation of greedy and beam-search decoding strategies.
* Incorporation of fluency as an additional candidate-selection signal.
* Experimental analysis of different system-combination strategies for German GEC.

---

## Reproducibility

The repository contains the implementation used during the research and is intended to support reproduction and further experimentation.

Install the required dependencies with:

```bash
pip install -r requirements.txt
```

The primary execution entry point is:

```bash
python run_gec.py
```

Dataset paths, model configurations, and experiment-specific settings may need to be adapted according to the experimental environment.

---

## Thesis

This repository accompanies my Master's thesis in **Artificial Intelligence at King's College London**.

The thesis provides the detailed background, literature review, methodology, experimental setup, results, and discussion underlying the implementation contained in this repository.

### Thesis focus

**Domain:** Natural Language Processing
**Task:** Grammatical Error Correction
**Language:** German
**Approach:** Multimodal / multi-system GEC and system combination
**Degree:** MSc Artificial Intelligence
**Institution:** King's College London

---

## Limitations

The repository represents the implementation developed as part of an academic research project. It is therefore primarily intended for **research, experimentation, and reproducibility**, rather than as a production-ready GEC service.

Some components may depend on the original experimental environment, datasets, models, and configurations used during the thesis.

---

## Future Work

Possible directions for extending this research include:

* Evaluating additional German GEC models.
* Incorporating additional modalities and linguistic signals.
* Learning edit-level combination weights automatically.
* Exploring transformer-based reranking models.
* Improving fluency estimation.
* Evaluating on additional German GEC benchmarks.
* Extending the approach to other languages.
* Investigating multilingual and cross-lingual system combination.

---

## Citation

If you use this work in your research, please cite the associated thesis:

```bibtex
@mastersthesis{thomas2024multimodalgec,
  author  = {Thomas, Roncy Reji},
  title   = {Multimodal German Grammatical Error Correction},
  school  = {King's College London},
  year    = {2024},
  type    = {Master's Thesis}
}
```

---

## Author

**Roncy Reji Thomas**

MSc Artificial Intelligence
King's College London

[GitHub](https://github.com/roncyrthomas)
