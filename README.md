# SkillGap AI | 6.4

An adaptive Python competency practice prototype for students and junior developers. It distinguishes independent practice, guided practice and immediate independent retry. It is not a validated competency or hiring assessment.

## Features
- Five topics: variables, conditions, loops, functions and lists; three heuristic difficulty levels.
- Four assessment modes: read, debug, explain and complete code, plus mixed mode.
- Thirty parameterized concept templates, targeted practice, local progress and JSON export.
- Optional live AI coach and AI-directed exercise parameters; deterministic answer checking.

## Setup
Open `index.html` in Chrome for offline practice. No dependencies needed. Progress is saved when local browser storage is available.

For the optional live coach, use Python 3.9+ and a configured OpenAI API account/key. In a Linux terminal inside this folder:

```bash
read -rs -p 'API key: ' OPENAI_API_KEY; echo
export OPENAI_API_KEY
python3 server.py
```

On Windows PowerShell, set `$env:OPENAI_API_KEY = Read-Host 'API key'` and run `python server.py`. Open http://127.0.0.1:8000. The default model is `gpt-4.1-mini`; override with `OPENAI_MODEL` if needed. API usage may incur charges. Never paste keys into HTML or commit them. The header indicates configuration, not successful authentication. An AI-directed challenge or actual live coach response is needed to verify the connection.

## Technology and workflow
HTML/CSS/JavaScript generate and score challenges. The standard-library Python HTTP server proxies requests to the OpenAI Responses API. The model can choose template parameters and offer guided explanations; no model-generated Python is executed. Recent answers and exercise context are sent to the API when enabled. Two independent correct responses raise difficulty; mistakes trigger guided practice and independent retry; repeated guided misses lower difficulty. Offline hints are scripted. The application works offline if the API fails.

## Testing and limitations
20 correct submissions across five topics and four modes passed in Chromium content testing, with no page errors. Direct browser navigation was blocked by the testing environment, and the live provider has not been tested with credentials. The assessment uses exact output/line matching and multiple-choice explanations, not arbitrary program execution or free-form reasoning grading. Template variants can recur; immediate retry is not long-term retention. The server is localhost-only, not production-ready. No verified profitability or institutional adoption.

## GitHub publishing
Create a repository named `skillgap-ai`, extract this package, and upload its files to the repository. GitHub Pages can serve `index.html` in offline mode; the Python server must run separately locally for live AI. Add your actual repository URL to the presentation before submitting.
