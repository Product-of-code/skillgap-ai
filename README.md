# SkillGap Studio

Practice reading, debugging, explaining and completing Python, and see which concepts you need to revisit.

**[Try the live demo](https://product-of-code.github.io/skillgap-ai/)**. It runs in your browser, with no sign-up.

![SkillGap Studio showing a loops challenge and the learning paths](docs/screenshot.jpg)

## What it does

- **Five topics, three levels:** variables, conditions, loops, functions and lists
- **Four ways to practice:** read, debug, explain and complete code, or a mix
- **New questions each time:** 30 concepts, each filled with fresh numbers
- **Honest progress:** answers you got alone are counted separately from answers you got with help
- **Adapts to you:** two right answers in a row raise the level, and a mistake brings a guided retry
- **Export:** download your progress as JSON

## How it works

The page is plain HTML, CSS and JavaScript. It builds each question from a template, works out the correct answer itself and checks yours against it. No AI is needed, so it works offline.

An optional Python server adds an AI coach through the OpenAI API. The server keeps the API key out of the page. The model can pick question settings and explain ideas, but no code written by the model is ever run.

## Run it yourself

Download the project and open `index.html` in a browser.

To turn on the AI coach, use Python 3.9 or later and your own OpenAI API key, which may cost money to use:

```bash
read -rs -p 'API key: ' OPENAI_API_KEY; echo
export OPENAI_API_KEY
python3 server.py
```

On Windows PowerShell, set the key with `$env:OPENAI_API_KEY = Read-Host 'API key'`, then run `python server.py`.

Open http://127.0.0.1:8000. The default model is `gpt-4.1-mini`, and you can change it with `OPENAI_MODEL`. Never put a key in the HTML or commit it.

## Testing

6,000 generated questions, 200 for each of the 30 concepts, were run through real Python. Every answer the app expected matched.

## Limits

- It checks exact answers and multiple choice. It doesn't grade free-form code.
- It's a practice tool, not a validated skills test or a hiring assessment.

## Built with

HTML, CSS, JavaScript and Python's standard library, with help from AI tools. Made by [Luis Cruz](https://github.com/Product-of-code).
