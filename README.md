# quiz-app

A Streamlit quiz application for ISTQB certification practice. Pick a certificate on the home page, then choose a 40-question exam and answer it with instant explanations.

Current certificates:

| Key | Certificate | Data folder |
|---|---|---|
| `CTFL` | ISTQB Certified Tester Foundation Level 4.0 | `data/istqb/ctfl/en/` |
| `CTAI` | ISTQB Certified Tester AI Testing v2.0 | `data/istqb/ctai/en/` (Vietnamese: `vi/`) |
| `CTGenAI` | ISTQB Certified Tester – Testing with Generative AI | `data/istqb/ctgenai/en/` |

## Prerequisites

- **Python 3.13** (the project pins it in `.python-version`)
- **uv** (recommended) – a fast Python package and environment manager
- **Git**

Install uv if you don't have it:

- macOS / Linux:

  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```

- Windows (PowerShell):

  ```powershell
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  ```

  Then restart your terminal.

## 1. Clone the repository

```bash
git clone <repository-url> quiz-app
cd quiz-app
```

## 2. Set up the environment

### Option A – uv (recommended)

uv reads `pyproject.toml` and `uv.lock`, installs Python 3.13 if needed, and creates a `.venv` folder in the project.

```bash
uv sync
```

Run commands through uv so the project environment is used:

```bash
uv run streamlit run home.py
```

### Option B – pip and a virtual environment

Use this if you don't want to install uv. You need Python 3.13 installed first.

```bash
python3.13 -m venv .venv
```

Activate it:

- macOS / Linux:

  ```bash
  source .venv/bin/activate
  ```

- Windows (PowerShell):

  ```powershell
  .venv\Scripts\Activate.ps1
  ```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## 3. Run the app

From the project root:

```bash
streamlit run home.py
```

With uv, use `uv run streamlit run home.py`.

Streamlit prints a local address, usually <http://localhost:8501>. Open it in your browser.

To stop the app, press `Ctrl+C` in the terminal.

## How to use the app

1. On the home page, find the certificate you want and click **Learn more**.
2. Choose one of the exams (each has 40 questions, shuffled).
3. Answer each question. Explanations for every option are shown after you answer.

If you see **"Exam Unavailable"** after clicking **Learn more**, the certificate has no data it can load. See [Troubleshooting](#troubleshooting).

## Project structure

```text
quiz-app/
├── home.py                  # Entry point: certificate catalog (run this file)
├── pages/
│   ├── exam.py              # Exam selection and quiz screens
│   └── unavailable.py       # Shown when an exam has no data
├── constants/
│   ├── cert_constant.py     # Certificate keys, names and descriptions
│   └── language_constant.py # Supported languages (en, vi)
├── utils/
│   ├── json_util.py         # Loads quiz data and splits it into 40-question exams
│   └── string_util.py
├── data/
│   └── istqb/
│       ├── ctfl/en/quiz_data.json
│       ├── ctai/en/quiz_data.json
│       ├── ctai/vi/quiz_data.json
│       └── ctgenai/en/quiz_data.json
├── .streamlit/config.toml   # Streamlit settings
├── pyproject.toml           # Project metadata and dependencies
├── requirements.txt         # Dependencies for pip
└── uv.lock                  # Locked dependency versions for uv
```

## Adding or updating quiz data

Quiz files are JSON arrays stored at `data/<exam>/<exam_type>/<lang>/quiz_data.json`. Each question looks like this:

```json
{
    "id": "1",
    "question": "Question text",
    "options": [
        "a) First option",
        "b) Second option",
        "c) Third option",
        "d) Fourth option"
    ],
    "answer": ["b) Second option"],
    "explaination": {
        "a) First option": "Incorrect! Why this is wrong.",
        "b) Second option": "Correct! Why this is right.",
        "c) Third option": "Incorrect! Why this is wrong.",
        "d) Fourth option": "Incorrect! Why this is wrong."
    }
}
```

Rules:

- `answer` holds the **full text** of each correct option. Use more than one entry for multiple-choice questions.
- Every key in `explaination` must match an entry in `options` exactly.
- Keep `id` values unique within a file.
- The app splits the questions into exams of 40. A final short exam is filled up with randomly repeated questions.

## Adding a new certificate

1. Create the data folder, for example `data/istqb/<new-folder>/en/quiz_data.json`.
2. Add an entry to `ISTQB` in `constants/cert_constant.py` with a `key`, `name` and `description`. The `key` is passed to the loader as the exam type, so it must match the folder name.
3. Run the app and check that **Learn more** opens the exam list.

## Troubleshooting

**"Exam Unavailable" after clicking Learn more**

The loader builds the file path from the certificate key, so the key in `constants/cert_constant.py` must match the data folder name. For example, key `CTGenAI` loads `data/ISTQB/CTGenAI/en/quiz_data.json`, which only matches the `ctgenai` folder on case-insensitive file systems (macOS and Windows by default). Check that:

- the key matches the folder name under `data/istqb/` (ignoring case), and
- the folder contains `en/quiz_data.json`, and the file is valid JSON.

**`command not found: streamlit`**

The virtual environment is not active. Run `uv run streamlit run home.py`, or activate `.venv` and try again.

**`Python 3.13` not found or wrong version**

Run `uv python install 3.13`, then `uv sync` again. For pip, make sure `python3.13 --version` works.

**Port 8501 already in use**

Run on another port: `streamlit run home.py --server.port 8502`.

## Development notes

- The project uses Python 3.13. Pin it for uv with `uv python pin 3.13` (already done in `.python-version`).
- To add a dependency with uv: `uv add <package>`. Then commit both `pyproject.toml` and `uv.lock`.
- If you use pip, update `requirements.txt` as well.
- Virtual environments (`.venv/`), `__pycache__/` and other generated files are ignored by git.
