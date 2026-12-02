# Week 6 – Golden Question Set Baseline Evaluation (Release v0.1)

This package follows the Week 6 document. It uses Ollama locally with the `llama3.2` model, evaluates all 30 golden questions, checks keyword coverage, and saves results to `baseline_results.csv`.

## Files
- `main.py` – runs the baseline evaluation
- `golden_set.json` – all 30 questions, expected answers, keywords, and source URLs
- `requirements.txt` – Python dependency

## Mac setup and run
1. Open this folder in VS Code.
2. In Terminal, make sure Ollama is installed and running. If needed, start the Ollama app from Applications.
3. Pull the model (only once):
   ```bash
   ollama pull llama3.2
   ```
4. Verify it is installed:
   ```bash
   ollama list
   ```
   You should see `llama3.2`.
5. Create and activate a virtual environment in this Week-6 folder:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
6. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
7. Run the evaluation:
   ```bash
   python3 main.py
   ```
8. Wait for all 30 questions to finish. The process can take several minutes depending on your Mac and model.
9. Open `baseline_results.csv` in VS Code or Excel. It contains each question, the model's answer, expected answer, matched/missing keywords, score, status, source, model, and release.

## Screenshots to add to your practical document
Take screenshots of:
1. VS Code showing the folder with `main.py`, `golden_set.json`, and `requirements.txt`.
2. Terminal showing `ollama list` with `llama3.2`.
3. Terminal showing the baseline run starting and questions being processed.
4. Terminal showing the final baseline summary.
5. `baseline_results.csv` opened and showing the generated evaluation records.

## Important notes
- Do not run `pip install requirements.py`; the correct command is `pip install -r requirements.txt`.
- The CSV is generated automatically after running the program.
- Keyword scoring is a simple baseline metric, not a full semantic evaluation of answer correctness.
- The status is `PASS` when keyword coverage is at least 60%; otherwise it is `REVIEW`. Failed model/API requests are recorded as `ERROR`.
