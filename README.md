# Execution-Agent-Protoype

Minimal repository to host an example Python agent and publish it to LangSmith.

Contents
- example/agent.py — minimal runnable agent skeleton (Flask-based echo example)
- requirements.txt — example Python dependencies
- langsmith.yaml — template config for publishing (fill placeholders)
- .gitignore — Python ignores
- .github/workflows/langsmith-publish.yml — optional CI workflow (commented publish step)

Quick start
1. Clone:
   git clone https://github.com/yugvir1998/Execution-Agent-Protoype.git
   cd Execution-Agent-Protoype

2. Create and activate a virtualenv:
   python -m venv .venv
   source .venv/bin/activate  # on Windows: .venv\Scripts\activate

3. Install dependencies:
   pip install -r requirements.txt

4. Run the example agent:
   python example/agent.py
   # The example runs a small HTTP server on http://127.0.0.1:8080

Publishing to LangSmith
- Replace placeholders in langsmith.yaml with your project/agent metadata.
- Set your LangSmith API key in the environment: export LANGSMITH_API_KEY="your_key_here"
- Use the LangSmith CLI or SDK to register/publish your agent (example workflow file shows a commented step).
- If you want, I can add a concrete publish step to the CI once you provide the exact CLI/SDK command or confirm which tool you’ll use.

Notes
- I kept dependencies minimal so you can replace the example agent with your own code before publishing.
- If you want me to push now, confirm and tell me whether to include the GitHub Actions workflow (yes/no).