# Build a Blog Writing Crew with CrewAI

| | |
|---|---|
| **Category** | Content Creation |
| **Status** | ✅ Completed |
| **Repo** | [nextwork-build-a-blog-writing-crew-with-crewai](https://github.com/SFitz911/nextwork-build-a-blog-writing-crew-with-crewai) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/99b558af-381c-5c9e-afef-a2d5e19992c0) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's [Build a Blog Writing Crew with CrewAI](https://nextwork.ai/projects/99b558af-381c-5c9e-afef-a2d5e19992c0) guide. It is part of my **Learning** portfolio and is fully separate from my production projects.

*Build a multi-agent AI system with CrewAI to write blog posts.*

**Category:** Learning › Content Creation  
**Status:** ✅ Completed. A 4-agent CrewAI crew (Researcher → Writer → Editor → Social Media Manager, secret mission) ran end to end on a local model and wrote `output/blog_post.md` and `output/social_posts.md`.

## Overview

This is CrewAI's YAML-first project layout. The agents (role, goal, backstory) live in `agents.yaml`, the chained tasks in `tasks.yaml`, and `crew.py` wires them into a sequential process. The model is a small local one through Ollama, so it runs for free. Point `MODEL` at a hosted model for better writing.

**The guide's goals:**

- 🤖 A CrewAI project scaffolded with the CLI, complete with YAML configuration files for agents and tasks.
- 🔬 Three specialized AI agents (Researcher, Writer, Editor) each with their own role, goal, and backstory defined in agents.yaml.
- 🔗 Three chained tasks wired together in a sequential workflow using crew.py.
- 📝 A generated markdown blog post saved to output/blog_post.md, created entirely by your AI crew.
- 💎 Secret Mission: Add a fourth Social Media Manager agent that creates Twitter/X thread and LinkedIn post summaries from the blog post.

## Skills & tools

CrewAI, Multi-agent systems, YAML configuration, Ollama, Python

## What I built

- `src/blog_crew/config/agents.yaml`: 4 agents, including the secret-mission Social Media Manager.
- `src/blog_crew/config/tasks.yaml`: 4 sequential tasks, two of which write output files.
- `src/blog_crew/crew.py` and `main.py`: the crew wiring and entry point.
- `output/blog_post.md`, `output/social_posts.md`: what the crew produced in the verification run (unedited).

## Steps (following the NextWork guide)

1. Set Up Your Environment
2. Create Your CrewAI Project
3. Define Your Agents
4. Define Your Tasks
5. Wire Up the Crew in Python
6. Run Your Blog Writing Crew

## How to run

```bash
ollama pull qwen2.5:1.5b
pip install crewai
PYTHONPATH=src python -m blog_crew.main "Running AI models locally with Ollama"
# or: crewai install && crewai run
```

## Verification

I ran the verification command on 2026-12-02. The full output is in [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-blog-writing-crew-with-crewai/blob/main/docs/verification.txt).

```bash
rm -rf output && PYTHONPATH=src CREWAI_TRACING_ENABLED=false OTEL_SDK_DISABLED=true timeout 1500 /workspace/nextwork-portfolio/.venv/bin/python -m blog_crew.main 'Running AI models locally with Ollama' > /tmp/crew-run.log 2>&1; rc=$?; tail -40 /tmp/crew-run.log; test $rc = 0 && test -s output/blog_post.md && test -s output/social_posts.md && head -30 output/blog_post.md && echo && cat output/social_posts.md
```

## Notes

The guide scaffolds with `crewai create crew`. I wrote the same layout by hand (the `pyproject.toml` `[tool.crewai]` section makes `crewai run` work). Output quality reflects a 1.5B-parameter local model.

---

Original project: <https://nextwork.ai/projects/99b558af-381c-5c9e-afef-a2d5e19992c0> · Part of my NextWork Learning portfolio ([hub](https://github.com/SFitz911/nextwork-portfolio)).

## Verification output

From [`docs/verification.txt`](https://github.com/SFitz911/nextwork-build-a-blog-writing-crew-with-crewai/blob/main/docs/verification.txt):

```text
$ rm -rf output && PYTHONPATH=src CREWAI_TRACING_ENABLED=false OTEL_SDK_DISABLED=true timeout 1500 /workspace/nextwork-portfolio/.venv/bin/python -m blog_crew.main 'Running AI models locally with Ollama' > /tmp/crew-run.log 2>&1; rc=$?; tail -40 /tmp/crew-run.log; test $rc = 0 && test -s output/blog_post.md && test -s output/social_posts.md && head -30 output/blog_post.md && echo && cat output/social_posts.md


To run Ollama locally, you will need a powerful machine with sufficient processing power and memory. A minimum of 16GB of RAM and a CPU with at least 2 cores and 3.0 GHz of clock speed are recommended. Additionally, you will need a stable internet connection to download and train the model.

### Installation and Setup

1. **Download Ollama Model**: Start by downloading the Ollama model from the official repository or a trusted source.
2. **Install Dependencies**: Ensure you have all the necessary dependencies installed on your machine. This typically includes Python, TensorFlow, and any other required libraries.
3. **Configure Environment**: Set up your environment by creating a virtual environment and installing the necessary packages.
4. **Train and Inference**: Once the model is downloaded, you can start training it on your machine. This involves loading the model, training it on your dataset, and then using the trained model for inference.

### Example Code

```python
import ollama

# Load the model
model = ollama.load_model('path/to/your/model')

# Train the model on your dataset
model.train('path/to/your/dataset')

# Inference
predictions = model.predict('path/to/your/inference/data')
```

## Section 3: Benefits of Running Ollama Locally

Running Ollama locally offers several benefits:

1. **Reduced Latency**: By reducing latency, Ollama can provide faster response times, making it ideal for applications that require quick decision-making.
2. **Scalability**: The model's architecture is designed to be highly scalable, allowing it to handle large datasets efficiently and process complex tasks with ease.
3. **Efficiency**: Ollama is optimized for memory management and parallel processing, ensuring optimal performance on various hardware configurations.
4. **Security**: The model's architecture is designed to be highly secure, with features that prevent unauthorized access and ensure data privacy.
5. **Continuously Updated**: Ollama is continuously updated with the latest research and advancements in AI, keeping it at the forefront of the field.

## Conclusion

Running AI models locally with Ollama is an excellent way to leverage the power of cutting-edge technology in a practical and efficient manner. By reducing latency, improving performance, and ensuring data privacy, Ollama can significantly enhance the capabilities of your applications. With the right hardware and setup, you can run Ollama locally on a powerful machine, making it ideal for real-time applications and complex tasks.

As the field of AI continues to evolve, Ollama remains at the forefront, ensuring it remains at the forefront of the field. Whether you are a developer looking to improve the performance of your applications or a business looking to enhance the capabilities of your products, running Ollama locally can be a game-changer.
```markdown
# Running AI Models Locally with Ollama: A Beginner's Guide

## Introduction

As artificial intelligence (AI) continues to evolve, the need for efficient and powerful models has become increasingly important. One such model that stands out is Ollama, a cutting-edge AI model designed for high-performance computing. This model is optimized for efficiency, making it suitable for running locally on powerful machines. In this blog post, we will explore how to run Ollama locally, reducing latency and improving performance in real-time applications.

## Section 1: Understanding Ollama

Ollama is a high-performance AI model designed to handle complex tasks and large datasets efficiently. It is optimized for memory management and parallel processing, ensuring optimal performance on various hardware configurations. The model's architecture is designed to be highly secure, with features that prevent unauthorized access and ensure data privacy. Additionally, Ollama is continuously updated with the latest research and advancements in AI, keeping it at the forefront of the field.

## Section 2: Running Ollama Locally

Running Ollama locally can significantly reduce latency and improve performance in real-time applications. By running the model on a powerful machine, you can achieve faster response times and more efficient processing of large datasets. This is particularly beneficial in applications that require quick decision-making, such as real-time monitoring, predictive analytics, and intelligent automation.

### Hardware Requirements

To run Ollama locally, you will need a powerful machine with sufficient processing power and memory. A minimum of 16GB of RAM and a CPU with at least 2 cores and 3.0 GHz of clock speed are recommended. Additionally, you will need a stable internet connection to download and train the model.

### Installation and Setup

1. **Download Ollama Model**: Start by downloading the Ollama model from the official repository or a trusted source.
2. **Install Dependencies**: Ensure you have all the necessary dependencies installed on your machine. This typically includes Python, TensorFlow, and any other required libraries.
3. **Configure Environment**: Set up your environment by creating a virtual environment and installing the necessary packages.
4. **Train and Inference**: Once the model is downloaded, you can start training it on your machine. This involves loading the model, training it on your dataset, and then using the trained model for inference.

### Example Code

```python
import ollama

# Running AI Models Locally with Ollama: A Beginner's Guide

## Introduction

As artificial intelligence (AI) continues to evolve, the need for efficient and pow
… (truncated; full file in the repo)
```

