🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎮 Soc Ops – Social Bingo for Real-World Connections

**Meet people. Have fun. Get 5 in a row.** 

Soc Ops is an interactive social bingo game designed for in-person mixers, events, and team gatherings. Players move around the room finding people who match creative prompts, mark their squares, and compete to be first with 5 in a row. It's icebreaker meets game night.

---

## 🎯 How It Works

1. **Get Your Board** – Join a game and receive a unique bingo card with social prompts
2. **Find People** – Walk around and find people who match each prompt ("Find someone who's visited 3+ countries")
3. **Mark Your Card** – When you find someone, they sign off, and you mark that square
4. **Win!** – Be first to get 5 in a row (horizontally, vertically, or diagonally)

It's social, it's fun, and it gets people talking.

---

## ✨ Features

- **🚀 Fast & Responsive** – Built with FastAPI for instant game interactions
- **🎨 Beautiful UI** – Modern, intuitive interface with HTMX for smooth interactions
- **🔒 Secure** – Player sessions managed with signed cookies (no backend session storage)
- **⚡ Real-Time** – Dynamic board generation and live move validation
- **🌍 Multi-Language** – Available in English, Portuguese, and Spanish

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **FastAPI** | High-performance Python web framework |
| **HTMX** | Interactive frontend without JavaScript complexity |
| **Jinja2** | Templating for dynamic pages |
| **itsdangerous** | Secure session management via signed cookies |

---

## 🚀 Quick Start

### Prerequisites
- Python 3.13+
- `uv` package manager

### Installation & Running

```bash
# Clone the repository
git clone https://github.com/purvivinayagam/my-soc-ops-python.git
cd my-soc-ops-python

# Install dependencies
uv sync

# Run the application
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Then visit **http://localhost:8000** in your browser and start playing!

---

## 📚 Learning Lab

This project is also a comprehensive GitHub Copilot development lab. Learn full-stack Python development with AI assistance:

| Part | Focus |
|------|-------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Setup Checklist |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Project Setup & Context Engineering |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend with Copilot |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom AI Agents (Quiz Master) |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development Patterns |

📝 Lab materials also available in [`workshop/`](workshop/) for offline reference.

---

## 📋 Project Structure

```
app/
├── main.py              # FastAPI routes & HTMX endpoints
├── game_service.py      # Game session state management
├── game_logic.py        # Board generation & win detection
├── models.py            # Data models
├── templates/           # Jinja2 HTML templates
└── static/              # CSS, images, and assets

tests/                   # pytest test suite
workshop/               # Lab guide materials
```

---

## 🎓 Development

### Running Tests
```bash
uv run pytest
```

### Linting
```bash
uv run ruff check .
```

### Code Style
- Python 3.13+ syntax
- Type hints required on all functions
- Line length: 88 characters
- snake_case for functions/variables, PascalCase for classes

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙋 Support

Have questions? Check out [SUPPORT.md](SUPPORT.md) or open an issue on GitHub.
