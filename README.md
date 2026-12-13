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

Each class has its own notebook, which you fill in during class and submit on Canvas the same day. New notebooks appear here as the semester goes on.

| # | Topic | Class | |
|---|-------|-------|---|
| 01 | [Jupyter, Colab, Markdown & LaTeX](LectureNotes/01_Jupyter_and_Colab.ipynb) | Wed Jan 20 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/burzynski-lab/OU_PHYS2222_ComputationalPhysics/blob/main/LectureNotes/01_Jupyter_and_Colab.ipynb) |
| 02 | Python basics: numbers, variables, types | Mon Jan 25 | _coming soon_ |
| 03 | Lists, loops, and conditionals | Wed Jan 27 | _coming soon_ |
| 04 | Functions and debugging | Mon Feb 1 | _coming soon_ |
| 05 | Libraries, documentation, and first NumPy | Wed Feb 3 | _coming soon_ |
| 06 | NumPy: indexing, masks, and data files | Mon Feb 8 | _coming soon_ |
| 07 | Visualization with Matplotlib | Wed Feb 10 | _coming soon_ |
| 08 | Floating point and numerical derivatives | Mon Feb 15 | _coming soon_ |
| 09 | Derivatives in practice: data, noise, physics | Wed Feb 17 | _coming soon_ |
| 10 | Numerical integration | Mon Feb 22 | _coming soon_ |
| 11 | Root finding | Wed Feb 24 | _coming soon_ |
| 12 | ODEs I: Euler and Runge-Kutta | Mon Mar 1 | _coming soon_ |
| 13 | ODEs II: `solve_ivp` and physical systems | Wed Mar 3 | _coming soon_ |
| 14 | The Schrödinger equation I: shooting | Mon Mar 8 | _coming soon_ |
| 15 | The Schrödinger equation II: the matrix method | Wed Mar 10 | _coming soon_ |
| 16 | PDEs I: diffusion and stability | Mon Mar 22 | _coming soon_ |
| 17 | PDEs II: the time-dependent Schrödinger equation | Wed Mar 24 | _coming soon_ |
| 18 | Random numbers and Monte Carlo integration | Mon Mar 29 | _coming soon_ |
| 19 | Random walks and sampling from distributions | Wed Mar 31 | _coming soon_ |
| 20 | The Metropolis algorithm | Mon Apr 5 | _coming soon_ |
| 21 | The Ising model and the phase transition | Wed Apr 7 | _coming soon_ |
| 22 | Fitting I: least squares and χ² | Mon Apr 12 | _coming soon_ |
| 23 | Fitting I: pitfalls and real data | Wed Apr 14 | _coming soon_ |
| 24 | Fitting II: maximum likelihood | Mon Apr 19 | _coming soon_ |
| 25 | Machine learning: classification with scikit-learn | Wed Apr 21 | _coming soon_ |
| 26 | Neural networks | Mon Apr 26 | _coming soon_ |
| 27 | Machine learning in physics | Wed Apr 28 | _coming soon_ |

## Projects

Projects are due at 11:59 pm on the Friday listed.

| Project | Topic | Assigned | Due |
|---------|-------|----------|-----|
| 1 | Relativity by the Numbers _(coming soon)_ | Wed Feb 10 | Fri Feb 26 |
| 2 | Orbits and Chaos _(coming soon)_ | Wed Mar 3 | Fri Mar 26 |
| 3 | Quantum Movies _(coming soon)_ | Wed Mar 24 | Fri Apr 9 |
| 4 | The Ising Model _(coming soon)_ | Wed Apr 7 | Fri Apr 23 |
| Final | Your choice, in pairs: proposal Wed Apr 21, presentations Mon May 3 and Wed May 5 | | |

## Optional: running locally

This is not required. If you want Python on your own computer, install [uv](https://docs.astral.sh/uv/), then from this directory run:

```bash
uv venv && uv pip install -r requirements.txt
uv run jupyter lab
```

Or open the repository in a [GitHub Codespace](https://github.com/features/codespaces) (free with the [GitHub Student Developer Pack](https://education.github.com/pack)). The `.devcontainer/` folder sets it up for you.
