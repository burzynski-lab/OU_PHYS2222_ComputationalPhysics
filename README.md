# PHYS 2222: Computational Physics, Spring 2027

University of Oklahoma · Dr. Jackson Burzynski · [burzynski@ou.edu](mailto:burzynski@ou.edu)

Course materials for PHYS 2222. The syllabus and grades are on [Canvas](https://canvas.ou.edu). Notebooks, data, and project descriptions are here.

## Getting started: run everything in your browser

You don't need to install anything. All coursework uses Jupyter notebooks on [Google Colab](https://colab.research.google.com), which runs in your web browser and already has every package we use.

1. Sign in to Google (a personal Gmail account is fine).
2. Click the **Open in Colab** badge next to any notebook below.
3. Right away, choose **File → Save a copy in Drive**. If you skip this, your changes are lost when you close the tab.
4. Submit your work on Canvas via **File → Download → Download .ipynb**.

You can also open any notebook by hand. In Colab, choose **File → Open notebook → GitHub** and paste this repository's URL.

## Lecture notebooks

Each class has its own notebook, which you fill in during class. Submit the week's Monday and Wednesday notebooks on Canvas by 11:59 pm on Friday. New notebooks appear here as the semester goes on.

| # | Topic | Class | |
|---|-------|-------|---|
| 01 | [Jupyter, Colab, Markdown & LaTeX](LectureNotes/01_Jupyter_and_Colab.ipynb) | Wed Jan 20 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/burzynski-lab/OU_PHYS2222_ComputationalPhysics/blob/main/LectureNotes/01_Jupyter_and_Colab.ipynb) |

## Projects

Each project appears here when it is assigned. Projects are due at 11:59 pm on the Friday listed.

## Optional: running locally

This is not required. If you want Python on your own computer, install [uv](https://docs.astral.sh/uv/), then from this directory run:

```bash
uv venv && uv pip install -r requirements.txt
uv run jupyter lab
```

Or open the repository in a [GitHub Codespace](https://github.com/features/codespaces) (free with the [GitHub Student Developer Pack](https://education.github.com/pack)). The `.devcontainer/` folder sets it up for you.
