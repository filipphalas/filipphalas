# Hi, I'm Filip Halas

Computer Science student at IMC Krems. I focus on AI/ML, backend development
and infrastructure automation. Currently building my own chess AI from scratch
and researching LLM compression methods.

[LinkedIn](https://www.linkedin.com/in/filip-hal%C3%A1s-1647aa384/)

## Technical Skills

- **Primary:** Python, SQL, HTML, CSS, JavaScript
- **Familiar:** Java, PHP
- **Backend & Web:** Django, FastAPI, REST APIs, SQLite, MySQL, PostgreSQL
- **AI/ML:** PyTorch, NumPy, Hugging Face Transformers, model compression *(AWQ, GPTQ — learning)*
- **DevOps & Infrastructure:** Docker, Ansible, Nginx, Linux
- **Tools:** Git, GitHub, Pytest, PyCharm, Cisco Packet Tracer, Wireshark, Hydra (basics)

## Research

### [Compressing Large Language Models](https://github.com/filipphalas/model-compression-review) — Literature Review

Co-authored literature review on quantization, pruning and distillation for LLMs,
covering 13 sources (AWQ, GPTQ, SparseGPT, Wanda, LLM-Pruner, DistilBERT and more).
Follow-up work in progress: implementation and benchmarking of AWQ / GPTQ on a
small open LLM.

## Featured Projects

### [Terp](https://github.com/filipphalas/Interpreter) — Interpreter in Python

A small interpreter written from scratch in Python to learn how languages work.

- **Tokenizer:** Splits source text into number and symbol tokens (`+ - * / =`) and skips whitespace.
- **Parser:** Recursive descent parser based on a context-free grammar. It builds a syntax tree from the tokens.
- **Operators:** Addition, subtraction, multiplication and division with correct precedence (`*` and `/` before `+` and `-`) and left-to-right grouping.
- **Expressions:** Unary minus (`-5`) and parentheses (`(1 + 2) * 3`) for nested expressions.
- **Errors:** Clear syntax errors for leftover tokens, missing brackets and unexpected end of input.
- **Next:** Evaluator that walks the tree, then variables and assignment.
- **Concepts:** Context-free grammars, recursive descent, abstract syntax trees.

### [SovoChess](https://github.com/filipphalas/SovoChessApp) — Chess Platform in Django

A chess web app with my own AI model in development, growing into a tool for chess clubs.

- **Backend:** Python and Django, built with object-oriented design.
- **Frontend:** HTML, CSS and JavaScript.
- **Database:** SQLite, migrating to PostgreSQL.
- **Testing:** Unit tests with Pytest.
- **Next:** Game database for clubs, league opponent preparation and Docker deployment.

### SovoLLM — Chess Move Prediction Model *(In Progress)*

A transformer model in PyTorch that learns to play chess from human games.

- **Model:** Decoder-only transformer that predicts the next move from UCI move tokens.
- **Data:** Trained on public Lichess game databases.
- **Inference:** Legal-move masking so the model only plays valid moves.
- **Goal:** Runs inside SovoChess as a playable, human-like opponent.

### [Ansible Nginx Automation](https://github.com/filipphalas/ansible-nginx-automation) — Infrastructure as Code

Automated setup and configuration of an Nginx web server with Ansible.

- **Automation:** Ansible playbooks that make the whole setup repeatable with one command.
- **Web server:** Nginx configuration.
- **Environment:** Docker.
- **Concepts:** Infrastructure as Code, idempotent deployment.

## Currently Learning

Transformers, PyTorch internals, LangChain/RAG, FastAPI for serving ML models.
