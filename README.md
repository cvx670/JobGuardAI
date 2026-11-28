# JobGuard AI

A student project that compares machine-learning models for identifying suspicious job postings. It includes a notebook, a local prediction website, and an optional Ollama chat panel.

## What is included

- `notebooks/01_exploration_and_models.ipynb` — data exploration, text preparation, model comparison, tuning, and evaluation.
- `app.py` and `web/index.html` — local website and prediction/chat endpoints.
- `ollama-bot/README.md` — instructions for the optional local chat assistant.
- `requirements.txt` — Python packages used by the project.

The CSV dataset, trained model file, virtual environment, and local cache files are not stored in the source tree. The notebook creates the trained model after you download the dataset and run it.

## Dataset

This project uses the Employment Scam Aegean Dataset (EMSCAD), described by Vidros et al. (2017). It contains job postings collected in 2012–2014 and is a historical research dataset, so it does not represent current job scams.

Download the project copy from the [dataset-v1 GitHub release](https://github.com/cvx670/JobGuardAI/releases/download/dataset-v1/fake_job_postings.csv), then save it as `data/fake_job_postings.csv` in the project folder. The file is about 50 MB.

The source is [Shivam Bansal's Kaggle copy](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction). That uploader labels their copy CC0; Kaggle says license labels are supplied by uploaders, so check the source page and its terms yourself before reusing or redistributing the data. The dataset originates from the work described in this [EMSCAD paper](https://doi.org/10.3390/fi9010006).

### Replacing the dataset with a newer one

If you have a newer job-posting dataset and permission to use it, you can replace this CSV:

1. Make a backup of the current `data/fake_job_postings.csv`.
2. Put the replacement file at `data/fake_job_postings.csv`.
3. Check that it includes the columns used by this notebook: `title`, `description`, `requirements`, `company_profile`, and `fraudulent`. The label should use `1` for fraudulent and `0` for legitimate postings. If the new dataset has different column names or labels, update the notebook's column mapping and preprocessing first.
4. Run every notebook cell from the beginning, then compare the evaluation results. The reported scores below apply only to the EMSCAD version linked above.
5. If you publish a replacement dataset, confirm its license allows public sharing, credit its source, and update this README and the release link.

## Run locally (Windows PowerShell)

1. Install Python 3.10 or newer and download the dataset as described above.
2. From the project folder, create an environment and install packages:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

3. Open `notebooks/01_exploration_and_models.ipynb` in VS Code or Jupyter. Run the notebook cells in order. The final cell saves `models/jobguard_svm.joblib`.
4. Start the website:

   ```powershell
   .\.venv\Scripts\python.exe app.py
   ```

5. Visit http://127.0.0.1:8000.

## Optional Ollama chat

The chat panel uses the local Ollama service and defaults to `qwen3:8b`. Install and start Ollama, make sure that model is available, then run the website as above. The chat assistant is separate from the Linear SVM classifier. It does not browse the web or verify employers. See `ollama-bot/README.md`.

## Results and limitations

On the notebook's held-out split, the tuned Linear SVM reached about 0.89 fraud-class F1. This is a result on one split of historical data, not a guarantee for current job ads. The data is imbalanced, and predictions may be wrong. Check employers through trusted sources; do not treat a model result or chatbot answer as proof.

## License

The MIT license in `LICENSE` applies to this project's code only. It does not grant rights to the EMSCAD dataset, downloaded files, trained model artifacts, or Ollama/Qwen model weights. The linked Kaggle copy is labeled CC0 by its uploader; check the dataset source's terms before reusing it.
