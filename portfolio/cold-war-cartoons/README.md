# Capitalists, Workers, and Communists in Cold War Cartoons

A HIST 280 (Data and History) final project at Denison University by Theo Wolf. It looks at how Herbert Block ("Herblock") drew communists, workers and capitalists in his *Washington Post* cartoons between 1947 and 1991. A vision-language model (Qwen2.5-VL-7B) noted which figures and symbols appear in each cartoon, I checked its coding against 50 cartoons I coded myself, and I compared how often each thing appears in five-year periods. The sources are in the Sources section of the notebook, and the AI disclosure is in Section 7.

**Read it:** https://theojwolf.github.io/portfolio/cold-war-cartoons/HIST280_Cartoons_Notebook.html

## What is in this folder

| File | What it is |
|---|---|
| `HIST280_Cartoons_Notebook.ipynb` | The main notebook: argument, analysis, charts and close readings. |
| `HIST280_Cartoons_Notebook.html` | The same notebook exported to HTML (made with `nbconvert`). |
| `coded_pilot_v3.csv` | One row per cartoon (356): Library of Congress metadata, sampling information and the model's yes/no coding for 18 fields. |
| `coding_sheet_50.csv` | My own coding of the 50-image reference set, used to check the model. |
| `pipeline.ipynb` | The steps that produced the data: the Library of Congress pull, sampling, the reference sheet, and the model run. It was run in Google Colab. |

## How to run the notebook

1. Put `HIST280_Cartoons_Notebook.ipynb`, `coded_pilot_v3.csv` and `coding_sheet_50.csv` in the same folder.
2. Install `pandas`, `numpy`, `matplotlib`, `scikit-learn` and Jupyter.
3. Run all cells. You don't need the model or the images. Running the notebook also writes `field_share_by_period.csv`.

## How the data was made

`pipeline.ipynb` shows each step. I pulled item information for the Herblock Cartoon Drawings collection from the Library of Congress loc.gov API and kept items dated 1947-1991. I then sampled about 33 cartoons per five-year period from the cartoons tagged Cold War, labor or politician, plus a separate 60-image supplement that is left out of the period shares. The cartoon images are not stored in this repository. `pipeline.ipynb` downloads them from the image links in the CSV. Re-running the model needs a GPU (I used a Colab T4) and the images.

The notebook explains the sampling choices, the fields, and the limits of the sample in Sections 1 and 2.
