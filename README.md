# Direct or adjoint? Count first, then choose

A one-page explainer for the Engineering Optimisation course, written by Alex Rodriguez and Oriol Arbonies.

## What the page explains

For a system governed by a linear equation **A(x) p = q**, the sensitivities of the responses with respect to the design variables can be computed with **direct differentiation** or with the **adjoint method**. Both give the same derivatives (identical in exact arithmetic, equal up to rounding on a computer). What differs is the cost:

- direct differentiation needs one extra linear solve per **design variable**;
- the adjoint method needs one extra linear solve per **response**.

So: count first, then choose. On the page you click pipes to make them design variables and junctions to make their pressures responses. The page computes every sensitivity both ways, counts the linear solves each method actually runs, highlights the cheaper one, and shows that the two sets of derivatives agree. It also has three presets, a check against central finite differences, a three-step derivation of why direct fills the table row by row and the adjoint column by column, and a note on why the inlet sensitivities dp1/dx_e are never positive. The page aims to get this across to a classmate who missed the lecture in about two minutes, using our own example network.

## Link

The page is published with GitHub Pages at:
<https://alexro67.github.io/Assignment_5/>

Everything is in one file, `index.html`: plain HTML, CSS and JavaScript with no libraries, so it opens in any browser with nothing to install. You can also open it locally by double-clicking the file.

## Repository contents

- `index.html` - the page
- `README.md` - this file
- `prompts.md` - every prompt we gave the AI tool, word for word, in order
- `.gitignore` - keeps the `course/` folder (course material) out of the repository

No course material (slides, PDFs, figures, MATLAB code or assignment answers) is included.
