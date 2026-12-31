# Early detection of Alzheimer's from speech

My final degree project for the double degree in Computer Science and Mathematics at Universidad Complutense de Madrid (2026). Its original title is *Detección temprana de Alzheimer con análisis multimodal*.

It trains models to tell people with dementia from healthy controls by **how they describe a picture**, combining what they say (language) with how they sound (acoustics).

[En español](README.es.md). The notebooks are in Spanish.

> This is a research project, not a diagnostic tool.

## How it works

```
Recording  -> openSMILE (eGeMAPS) -> 88 acoustic features   \
                                                             > 125 features -> model -> dementia or control
Transcript -> CLAN (KidEval)      -> 37 linguistic features /
```

- **Data:** 552 samples of the *Cookie Theft* picture description task, from the Pitt corpus of DementiaBank: 309 with dementia and 243 controls.
- **Validation:** five folds grouped by participant, so the same person is never in both training and validation.
- **Main metric:** recall on dementia, because missing a case is the worst mistake. AUC, accuracy and F1 are measured too.
- **Final model:** gradient boosting, on the features left after removing those that say almost the same as another.
- **Explanations:** SHAP values show which features weigh most, for the whole model and for single patients. The top five are all linguistic, such as retracing (going back to rephrase) and word errors.

## Notebooks

Each one uses the results of the one before.

| Notebook | What it does |
|---|---|
| [`crear_matrices`](crear_matrices.ipynb) | Extracts the features from recordings and transcripts and joins them in one table |
| [`algoritmia_preprocesado`](algoritmia_preprocesado.ipynb) | Compares ways to fill in missing values, scale the data and weigh the classes (E1 to E3) |
| [`algoritmia_experimentos`](algoritmia_experimentos.ipynb) | Compares features, seven algorithms and their settings, and picks the final model (E4 to E9) |
| [`algoritmia_shap`](algoritmia_shap.ipynb) | Explains the model, and checks how well it detects mild and severe dementia separately (E10 and E11) |

## Running it

**The recordings and transcripts aren't here**, because they are clinical data. You can ask for access to the Pitt corpus at [DementiaBank](https://dementia.talkbank.org/). The paths they should go in are in `crear_matrices.ipynb`.

```bash
pip install jupyter pandas numpy scikit-learn shap opensmile matplotlib seaborn joblib tqdm openpyxl
```

The first notebook runs on your computer. The second one asks for its file through Google Colab, and the last two work in both.

## Licence

[MIT](LICENSE) for the code. The data belongs to DementiaBank and has its own terms.
