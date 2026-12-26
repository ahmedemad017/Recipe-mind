# RecipeMind

**A bilingual dessert recommendation assistant that works from the ingredients you already have.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ahmedemad017/Recipe-mind/blob/main/notebooks/RecipeMind.ipynb)
![Python](https://img.shields.io/badge/Python-3-1f4e8c)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1f4e8c)
![Gradio](https://img.shields.io/badge/Gradio-6-1f4e8c)

Write what is in your kitchen, in English or Arabic, with a time limit and anything you want to avoid. RecipeMind understands the message, searches 43,196 dessert recipes, ranks the ones that fit, shows what is missing, and suggests a substitute when you need one.

The project follows the pipeline of a 2026 paper by [Srg, Ulya and Saleh](https://journal-center.litpam.com/index.php/empiricism/article/view/5811), implements each step as described, then improves or extends it and measures the difference on the same data.

## Results

Both rows run on our data. The ranking test uses 591 requests from dishes that were never used for tuning.

| | nDCG@10 | Hit@5 | Accuracy | F1 | Missing ingredients |
|---|---|---|---|---|---|
| Paper pipeline | 0.085 | 0.223 | 0.805 | 0.203 | **2.2** |
| **RecipeMind** | **0.203** | **0.491** | **0.926** | **0.811** | 5.1 |

![nDCG@10 after each change](docs/images/ranking_results.png)

- The nDCG@10 gain over the paper pipeline is 0.118, with a 95% bootstrap interval of 0.082 to 0.155.
- RecipeMind also stays ahead of BM25 (0.203 against 0.185).
- The better ranking has a cost: it asks for more missing ingredients. The application shows both rankings side by side.
- Accuracy and F1 repeat the paper's own test, whose labels come from a rule rather than from people.

## Features

- **Free-text requests in English and Arabic**, covering ingredients, time, exclusions and dessert type in one message or several.
- **Ingredient vectors** that know strawberry is close to raspberry, learned with PPMI and SVD from 41,602 recipes.
- **Exclusions by family**: avoiding eggs also removes egg whites and yolks, with groups for nuts, dairy, gluten and alcohol.
- **Dessert type prediction** over six classes, with 91.6% accuracy and 0.893 Macro-F1.
- **Substitutes** backed by evidence from the 300 most similar recipes.
- **Gradio interface** with three screens: find a dessert, compare rankings, and the research paper.

## Example

A shortened conversation from the notebook:

```text
User:  i have eggs, flour, sugar and butter
Agent: Ingredients: egg, flour, sugar, butter
       How many minutes do you have? You can also write: any time.

User:  45
User:  nuts
User:  any
Agent: Ingredients: egg, flour, sugar, butter
       Time: up to 45 minutes
       Avoid: nut
       Type: any
       Best matches:
       1. Ann's Shortbread: you have 4 of 4
       2. Gaufres Authentic Belgian Waffles: you have 4 of 4
       3. Sugar Cookie Cutouts: you have 4 of 4
       4. Hong Kong Fortune Cookies: you have 4 of 5
       5. Stamp Mold Butter Cookies: you have 4 of 5

User:  swap 1 butter
Agent: Instead of butter in Ann's Shortbread:
       oil, used in 72 similar recipes
       shortening, used in 60 similar recipes
       margarine, used in 54 similar recipes
       Check the quantity before baking.
```

A similar request in Arabic: `عندي بيض ودقيق وسكر في 45 دقيقة من غير مكسرات`

Other commands: `steps 1`, `add milk`, `remove milk`, `cookies`, `back`, `new`.

## How it works

![System pipeline](docs/images/pipeline.png)

| Part | Paper | RecipeMind |
|---|---|---|
| 1. Data and preprocessing | 150 recipes, unified by hand | 43,196 recipes, 5,447 ingredient names unified into 4,659 automatically |
| 2. Index and similarity | Set matching, TF-IDF and cosine | Adds an inverted index, time and exclusion filters, and Arabic input |
| 3. Limits and ingredient vectors | Three fixed limits | Limits tuned on data, 100-dimensional ingredient vectors |
| 4. Ranking | Share of the recipe available | One weighted score: 0.6 meaning, 0.2 coverage, 0.2 pantry use |
| 5. Type and substitutes | Lists missing ingredients | Logistic Regression for the type, role and evidence for substitutes |
| 6. Understanding the message | A form | Frames and slots filled from free text |
| 7. Dialogue and interface | A results page | A conversation, plus a screen that compares both rankings |

## Run it

**On Google Colab:** open the notebook with the badge above, then choose *Runtime* and *Run all*. A CPU is enough. The link to the application appears under the last code cell.

**On your computer:**

```bash
git clone https://github.com/ahmedemad017/Recipe-mind.git
cd Recipe-mind
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/RecipeMind.ipynb
```

The notebook downloads the dataset through `kagglehub`. To use a local copy, place `RAW_recipes.csv` in the `notebooks` folder. The last cell opens a temporary public link; set `share=False` to keep the application local.

## Repository structure

```text
Recipe-mind/
├── notebooks/
│   └── RecipeMind.ipynb                 Full implementation with saved outputs
├── docs/
│   ├── RecipeMind_Project_Report.pdf    Project report
│   └── images/                          Figures used in this page
├── requirements.txt
└── README.md
```

## Dataset

[Food.com Recipes and Interactions](https://www.kaggle.com/datasets/shuyangli94/food-com-recipes-and-user-interactions) by Shuyang Li, on Kaggle. It has 231,637 recipes, of which 43,196 desserts remain after cleaning. The data is not stored in this repository.

## Limitations

- **Exclusions are not an allergy guarantee.** They read ingredient names only and cannot see what is inside a packaged product.
- Substitution is the weakest part: the expected substitute appears in the first three suggestions for 45.1% of 71 test pairs.
- The lexicon, synonyms and substitute families were written by hand, so rare names are not covered.
- The dialogue follows rules. It passes its 18 scripted conversations, but a new way of asking may need a new rule.
- The evaluation is automatic and does not include a study with real users.

## References

1. Srg, G. M. A., Ulya, R., and Saleh, A. (2026). [Dessert Recipe Recommendation System Based on Available Ingredients Using the Content-Based Filtering Method](https://journal-center.litpam.com/index.php/empiricism/article/view/5811). *Empiricism Journal*, 7(2), 2388-2403.
2. Levy, O., and Goldberg, Y. (2014). [Neural Word Embedding as Implicit Matrix Factorization](https://papers.nips.cc/paper/5477-neural-word-embedding-as-implicit-matrix-factorization). *Advances in Neural Information Processing Systems 27*.
3. Achananuparp, P., and Weber, I. (2016). [Extracting Food Substitutes From Food Diary via Distributional Similarity](https://arxiv.org/abs/1607.08807).
4. Li, S. [Food.com Recipes and Interactions](https://www.kaggle.com/datasets/shuyangli94/food-com-recipes-and-user-interactions). Kaggle.
