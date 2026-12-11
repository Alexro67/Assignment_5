# Direct or adjoint? Count first, then choose

A one-page explainer for the Engineering Optimisation course, written by Alex Rodriguez and Oriol Arbonies with the help of an AI assistant (Claude).

- **Page:** <https://alexro67.github.io/Assignment_5/>
- **Repository:** <https://github.com/Alexro67/Assignment_5>

## What the page explains

For a system governed by a linear equation **A(x) p = q**, the sensitivities dp_k/dx_e of the responses with respect to the design variables can be computed with **direct differentiation** or with the **adjoint method**. Both give the same derivatives (identical in exact arithmetic, equal up to rounding on a computer). What differs is the cost:

- direct differentiation needs one extra linear solve per **design variable**;
- the adjoint method needs one extra linear solve per **response**.

Both also need the one solve for p itself, so the totals are 1 + design variables and 1 + responses. **Count first, then choose** the smaller number. The page is meant to get this across in about two minutes to a classmate who missed the lecture.

## What is on the page

- **A small pipe network of our own:** 6 junctions and 8 pipes, with a unit flow entering at junction 1 and the outlet at junction 6 (p = 0). Pipe thickness shows each conductance x_e, and one slider per pipe changes it. The pressures are recomputed live.
- **Choose design variables and responses:** click pipes and junctions, or tick their boxes.
- **Solve counts side by side:** the page shows how many linear solves each method actually runs, plus the shared solve for p. The cheaper method is highlighted, or both are marked as a tie.
- **Sensitivity table:** positive values in blue and negative in red. The page confirms that both methods agree and gives the largest difference. A toggle shows both values in each cell, and a button checks the table against central finite differences.
- **Three presets:** an adjoint win, a direct win and a tie.
- **Why the counts are what they are:** a three-step derivation. Each direct solve fills a row of the table, and each adjoint solve fills a column.
- **Why dp1/dx_e is never positive:** for the inlet pressure, c = q, so λ = −p and the derivative is minus a squared pressure drop.

## How to open it

Everything is in one file, `index.html`: plain HTML, CSS and JavaScript with no libraries and nothing to install. Open the page link above, or download `index.html` and double-click it. It works on phones as well as on larger screens.

## How we checked it

The pressures and all 40 sensitivities shown on the page were compared with an independent computation in Python (numpy) at several sets of conductances, and they agree to the displayed rounding. Every interaction was tested in a headless browser, and the drawing was checked for overlapping labels at screen widths from 320 to 1100 pixels.

## Repository contents

- `index.html` - the page
- `README.md` - this file
- `prompts.md` - every prompt we gave the AI tool, word for word, in order, and the tool used
- `.gitignore` - keeps the `course/` folder (course material) out of the repository

No course material (slides, PDFs, figures, MATLAB code or assignment answers) is included. The example network is our own.
