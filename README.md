# Chatbot Base Model

![Python](https://img.shields.io/badge/Python-3.9+-blue)
![AI](https://img.shields.io/badge/AI-Powered-purple)
![License](https://img.shields.io/badge/License-MIT-green)

A customizable chatbot framework designed as a foundation for building conversational AI applications. Provides a clean architecture with theming support, making it easy to extend and deploy domain-specific chatbots.

---

## Features

- **Pluggable Architecture** -- Swap AI backends, models, and data sources with minimal code changes
- **Theming Support** -- Built-in CSS theming engine with customizable primary colors and dark mode
- **Conversation Management** -- Handles multi-turn dialogue with context retention
- **Template Responses** -- Pre-built response templates for common conversation patterns
- **Session Handling** -- Manages user sessions and conversation history
- **Easy Deployment** -- Ready to deploy as a web service or embed in existing applications

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.9+ | Core runtime |
| CSS3 | UI theming and styling |
| LLM API | Conversational AI backend |
| Makefile | Build and test automation |

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/razinahmed/chatbot-base-model.git
cd chatbot-base-model

# Install dependencies
pip install -r requirements.txt

# Start the chatbot
python main.py
```

---

## Project Structure

```
chatbot-base-model/
├── styles/
│   └── theme.css           # UI theme configuration
├── Makefile                # Build and test commands
├── LICENSE                 # MIT License
├── SECURITY.md             # Security policy
└── README.md
```

---

## Theming

Customize the chatbot appearance by editing `styles/theme.css`:

```css
.theme {
  --primary: #00d4aa;
  --background: #1e1e2e;
}
```

---

## Usage

```bash
# Build the project
make build

# Run tests
make test
```

---

## Contributing

1. Fork the repository
2. Create a feature branch -- `git checkout -b feature/your-feature`
3. Commit your changes -- `git commit -m "feat: add new feature"`
4. Push and open a Pull Request

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

**Built by [Razin Ahmed](https://github.com/razinahmed)**
