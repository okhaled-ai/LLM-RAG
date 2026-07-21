# LLM-RAG
NEW PROJECT LLM AND RAG

**Installation**

- Create a virtual environment and activate it:

```bash
python3 -m venv venv
source venv/bin/activate
```

- Install requirements:

```bash
pip install -r requirements.txt
```

**Environment**

- Copy the example env file and edit values:

```bash
cp .env .inv
# then edit .inv to add real secrets
```

- Example variables included (edit `.inv`):

```
APP_NAME="mini-rag"
APP_VERSION="0.1"
OPENAI_API_KEY="sk-1521xc"
```

Replace placeholders (especially API keys) before running the project.

**Quick start**

- With the virtualenv active and `.inv` configured, run your app (example):

```bash
python main.py
```