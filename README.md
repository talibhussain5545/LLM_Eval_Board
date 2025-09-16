# LLM_Eval_Board

**LLM_Eval_Board** is a **Streamlit** application that takes a markdown table containing evaluation metrics for various language models and generates a **Plotly radar chart** for visual comparison.

More visualization types are planned in future updates.

<p align="center">
  <img src="static/llm-dashboard-screenshot.png" width="700" height="450" alt="LLM Eval Visualizer Screenshot">
</p>

---

## Features

- Visualizes model performance across multiple evaluation metrics
- Accepts flexible markdown table formats
- Generates interactive radar charts using Plotly
- Simple to run with minimal setup

---

## Installation

Clone the repository and install the required packages:

```bash
git clone https://github.com/your_name/LLM_Eval_Board.git
cd LLM_Eval_Board
pip install -r requirements.txt
```

Make sure you are using an environment with Python 3.8+.

---

## Launch the App

To start the Streamlit application:

```bash
streamlit run app.py
```

---

## Usage

### Input Format

The app expects a **markdown table** containing models as rows and evaluation metrics as columns. The format is flexible — headers and row labels can vary.

#### Example Input (Markdown)

```markdown
| model_name                     |  average | world_knowledge | commonsense_reasoning | language_understanding | symbolic_problem_solving | reading_comprehension |
| :----------------------------- | -------: | --------------: | --------------------: | ---------------------: | -----------------------: | --------------------: |
| llama-30b                      | 0.508013 |        0.570561 |              0.521302 |               0.549439 |                 0.321474 |              0.577292 |
| huggyllama/llama-13b           | 0.428223 |        0.511058 |              0.464285 |               0.482423 |                 0.238440 |              0.444907 |
| huggyllama/llama-7b            | 0.351241 |        0.354118 |              0.396072 |               0.428827 |                 0.182015 |              0.395171 |
| together/RedPajama-7B-Instruct | 0.354936 |        0.368793 |              0.367142 |               0.395898 |                 0.210048 |              0.432801 |
| mosaicml/mpt-7b-instruct       | 0.338077 |        0.338253 |              0.416911 |               0.371509 |                 0.172650 |              0.391062 |
```

Simply paste your table into the input box on the app page, and the radar chart will update accordingly.

---

## Future Plans

The app is under active development. Upcoming features include:

- [ ] Support for more input formats (e.g., `.csv`, `.tsv`, `.xlsx`)
- [ ] Additional visualizations (e.g., bar charts, comparative trend lines)
- [ ] Individual model dashboards with granular metrics
- [ ] Dataset-level performance breakdowns

---

## Contributing

We welcome contributions! Here are a few ideas:

- Add support for alternate file input formats
- Add new chart types (bar, line, heatmap)
- Improve UI and UX
- Add dark mode or themes
- Incorporate LLM benchmark datasets or standardized evals

To contribute:

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Submit a pull request

---
