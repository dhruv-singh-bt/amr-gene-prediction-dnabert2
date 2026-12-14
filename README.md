# Predicting antimicrobial resistance genes from DNA with DNABERT-2

A fine-tuned DNA language model that reads a bacterial gene sequence and decides whether it is an **antimicrobial resistance (AMR) gene**, meaning a gene that helps bacteria survive antibiotics. The model reaches **F1 0.925** and **AUROC 0.977** on genes it has never seen, ahead of a BLAST similarity baseline (F1 0.873, AUROC 0.962).

This is my B.Tech Project III at UPES, supervised by Mr. Vishal Anand.

![Test-set results](step1_results.png)

## Why this matters

Antibiotic resistance is one of the biggest threats in modern medicine. The standard way to find resistance genes is to compare a new sequence with a database of known ones using BLAST, a tool that searches for similar sequences. That works well when the new gene looks like a known one, and fails when it does not. This project asks whether a language model trained on DNA can recognise resistance genes even when BLAST finds no match.

## Results

All numbers below are measured on a **held-out test set of 3,352 genes** that the model never saw during training.

| Model | Precision | Recall | F1 | AUROC | MCC |
| --- | --- | --- | --- | --- | --- |
| **DNABERT-2, fine-tuned** | 0.957 | 0.895 | **0.925** | **0.977** | **0.898** |
| BLAST (searching training genes only) | 1.000 | 0.775 | 0.873 | 0.962 | 0.844 |
| 4-mer features + logistic regression | 0.847 | 0.783 | 0.813 | 0.945 | 0.744 |
| Gene length only (sanity check) | 0.000 | 0.000 | 0.000 | 0.526 | 0.000 |

The length-only row is a check that the model is not just learning how long genes are. It scores close to chance, as it should.

**What the measures mean.** Precision is the share of genes called resistant that really are. Recall is the share of real resistance genes that were found. F1 combines the two. AUROC measures how well the model ranks resistant genes above ordinary ones (1.0 is perfect, 0.5 is a coin flip). MCC is a single balanced score that stays honest when the classes are unequal.

### How well does it do on unfamiliar genes?

Recall (the share of real resistance genes found), split by how similar each test gene is to the closest training gene:

| Similarity to training genes | Genes | 4-mer + LogReg | BLAST | DNABERT-2 |
| --- | --- | --- | --- | --- |
| No BLAST match at all | 71 | 0.352 | 0.000 | **0.535** |
| 60 to 80% identity | 751 | 0.803 | 0.876 | **0.917** |
| 80% identity or more | 130 | 0.900 | 0.615 | **0.962** |

On the 71 resistance genes that BLAST could not match to anything, the model still found 53.5%. This is the case where a language model is most useful, and also the smallest group, so treat it as a promising sign and not a final answer.

## Data

| Item | Count |
| --- | --- |
| Resistance genes (positives), from the [CARD database](https://card.mcmaster.ca/) | 5,992 |
| Ordinary genes (negatives), from E. coli K-12, K. pneumoniae, P. aeruginosa and S. aureus | 15,801 |
| Hidden resistance genes found among the negatives by BLAST and removed | 107 |
| Clean negatives | 15,694 |
| Final balanced set (all positives, two negatives per positive) | 17,976 |
| Clusters of similar genes (CD-HIT) | 12,407 |

The final split keeps whole clusters together:

| Split | Genes | Share that is resistant |
| --- | --- | --- |
| Train | 13,199 | 0.36 |
| Validation | 1,425 | 0.23 |
| Test | 3,352 | 0.28 |

## Method

1. **Collect positives and negatives.** Resistance genes come from CARD. Ordinary genes come from the genomes of four bacterial species.
2. **Clean the negatives.** Some genes labelled ordinary are really resistance genes. BLAST compared every negative with CARD and removed 107 matches, so the model is not punished for finding real resistance genes.
3. **Split without leakage.** CD-HIT is a tool that groups near-identical sequences into clusters. Whole clusters go into training, validation or test, never across them. Without this, a near-copy of a training gene could sit in the test set and make the score look better than it is.
4. **Fine-tune DNABERT-2.** [DNABERT-2](https://huggingface.co/zhihan1996/DNABERT-2-117M) is a 117-million-parameter language model pretrained on DNA from many species. Fine-tuning means continuing its training on this one task, with a binary output: resistant or not. Training ran for 3 epochs (3 passes over the training data) on a Kaggle Tesla T4 GPU.
5. **Compare with baselines.** A BLAST baseline that searches only the training genes, a k-mer logistic regression (counts of short 4-letter DNA words fed to a simple classifier), and a length-only model.

Training history on the validation set:

| Epoch | Validation F1 | Validation AUROC |
| --- | --- | --- |
| 1 | 0.548 | 0.894 |
| 2 | 0.788 | 0.957 |
| 3 | 0.853 | 0.962 |

## Limitations

- One training run and one data split. I have not yet repeated it with different random seeds.
- The validation score was still rising at epoch 3, so more epochs would probably help.
- The group of resistance genes with no BLAST match has only 71 genes.
- The model only says resistant or not. It does not say which drug class a gene acts against.
- Negatives come from four species, so results on other bacteria are untested.

## Repository contents

| File | What it is |
| --- | --- |
| `AMR_Project_III_Step1_Kaggle.ipynb` | The full notebook, with the outputs from the run |
| `results_table.csv` | Test-set scores for all four models |
| `recall_by_novelty.csv` | Recall split by similarity to training genes |
| `training_history.csv` | Loss and validation scores for each epoch |
| `step1_results.png` | The results figure shown above |

The trained model file is 447 MB, which is over GitHub's 100 MB limit, so it is not stored here. Running the notebook creates it again.

## How to run

1. Open the notebook on [Kaggle](https://www.kaggle.com/) and turn on a GPU (Settings, then Accelerator, then GPU T4) and internet access.
2. Run all cells. The notebook downloads the CARD database and the bacterial genomes, builds the dataset, trains the model and writes the result files. The full run took about 64 minutes.

## Next steps

- Repeat the run with several seeds and report the average.
- Train for more epochs.
- Add more bacterial species to the negatives.
- Cluster at a stricter similarity cut-off so the test genes are more unfamiliar.
- Extend the model to predict the drug class of each resistance gene.

## Author

**Dhruv Singh**, B.Tech Biotechnology (2023 to 2027), School of Health Sciences and Technology, UPES.
Supervisor: Mr. Vishal Anand, Assistant Professor.

LinkedIn: [add your LinkedIn link here]
Email: [add your email here]

## Credits

- Resistance genes: the Comprehensive Antibiotic Resistance Database (CARD).
- Base model: DNABERT-2 by Zhou et al.
- Tools: PyTorch, Hugging Face Transformers, scikit-learn, BLAST, CD-HIT.
