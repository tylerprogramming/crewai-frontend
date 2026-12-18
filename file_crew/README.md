# FileCrew Crew

Welcome to the FileCrew Crew project, powered by [crewAI](https://crewai.com). This template is designed to help you set up a multi-agent AI system with ease, leveraging the powerful and flexible framework provided by crewAI. Our goal is to enable your agents to collaborate effectively on complex tasks, maximizing their collective intelligence and capabilities.

## Installation

Ensure you have Python >=3.10 <3.14 installed on your system (the range in `pyproject.toml`). This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```
### Customizing

**Add your Google AI Studio key as `GOOGLE_API_KEY` (or `GEMINI_API_KEY`) in the `.env` file.** The agent runs on Gemini through `crewai[google-genai]` (`gemini-3.8-flash` unless you set `GEMINI_MODEL`, see `src/file_crew/crew.py`), so no OpenAI key is needed. `crew.py` calls `load_dotenv()`, which searches upward from `src/file_crew/`, so the repository-root `.env` described in `../README.md` works too.

- Modify `src/file_crew/config/agents.yaml` to define your agents
- Modify `src/file_crew/config/tasks.yaml` to define your tasks
- Modify `src/file_crew/crew.py` to add your own logic, tools and specific args
- Modify `src/file_crew/main.py` to add custom inputs for your agents and tasks

## Running the Project

This crew is not meant to be started on its own. The FastAPI app in the repository root (`../app.py`) converts an uploaded PDF to markdown with Docling and calls `run(markdown_content)` from `src/file_crew/main.py`, which returns the structured `ResearchOutput` (summary, key points, insights and so on). Start it from the repository root as described in `../README.md`:

```bash
python app.py
```

`crewai run` in this folder does not work: it runs the `run_crew` script (`file_crew.main:run`) with no arguments, and `run()` needs the document text (`file_text`), so it stops with a `TypeError`. To try the crew without the API, call it from Python in the repository root:

```python
from file_crew.src.file_crew.main import run
print(run("# My document\n\nSome markdown text to analyse."))
```

## Understanding Your Crew

The file_crew Crew has one agent, `researcher` (`config/agents.yaml`), and one task, `research_task` (`config/tasks.yaml`), which analyses the `{file_text}` input and returns the fields of `ResearchOutput` in `crew.py`.

## Support

For support, questions, or feedback regarding the FileCrew Crew or crewAI.
- Visit our [documentation](https://docs.crewai.com)
- Reach out to us through our [GitHub repository](https://github.com/joaomdmoura/crewai)
- [Join our Discord](https://discord.com/invite/X4JWnZnxPb)
- [Chat with our docs](https://chatg.pt/DWjSBZn)

Let's create wonders together with the power and simplicity of crewAI.
