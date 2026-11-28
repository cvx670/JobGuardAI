# JobGuard AI

A student project that compares machine-learning models for identifying suspicious job postings. It includes a notebook, a local prediction website, and an optional Ollama chat panel.

## What is included

- `notebooks/01_exploration_and_models.ipynb` — data exploration, text preparation, model comparison, tuning, and evaluation.
- `app.py` and `web/index.html` — local website and prediction/chat endpoints.
- `ollama-bot/README.md` — instructions for the optional local chat assistant.
- `requirements.txt` — Python packages used by the project.

The source dataset, trained model file, virtual environment, and local cache files are not included. The notebook creates the trained model after you provide the dataset and run it.

## Dataset

The notebook was developed with the Employment Scam Aegean Dataset (EMSCAD), described by Vidros et al. (2017). EMSCAD contains historical job postings and has a small fraud class. The CSV is not included here because its redistribution terms were not confirmed for this project. Obtain it from a source you are allowed to use, check that source's terms, then save it as `data/fake_job_postings.csv`.

Paper: Vidros, S., et al. “Automatic Detection of Online Recruitment Frauds: Characteristics, Methods, and a Public Dataset.” *Future Internet*, 9(1), 6 (2017). https://doi.org/10.3390/fi9010006

## Run locally (Windows PowerShell)

1. Install Python 3.10 or newer and obtain the dataset as described above.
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

The MIT license in `LICENSE` applies to this project's code only. It does not grant rights to the EMSCAD dataset, downloaded files, trained model artifacts, or Ollama/Qwen model weights. Check the applicable terms for those separately.
