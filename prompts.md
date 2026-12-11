# Prompts

All prompts we gave the AI tool while making this page, word for word and in order.

**Tool used:** Claude (claude.ai, model Claude Opus 5.5), with access to this repository.

---

## Prompt 1

> We are two students (Alex Rodriguez and Oriol Arbonies) doing a bonus assignment for an Engineering Optimisation course. The task: make a web page, with your help, that explains one idea from the course so that a classmate who missed the lecture understands it in two minutes. The page must open in a browser with nothing to install.
>
> Our idea: when to use direct differentiation and when to use the adjoint method to compute sensitivities of a system governed by a linear equation A(x) p = q (Lecture 5 and Assignment 3, Task 1). The key message is "count first, then choose": both methods give identical derivatives, but direct costs one linear solve per design variable and the adjoint one per response.
>
> Rules we must follow:
> - Public GitHub repository Alexro67/Assignment_5, published with GitHub Pages from main, / (root).
> - No course material ever: no slides, PDFs, figures, MATLAB code or assignment answers. Use our own example network, not the one from the assignment. Add a .gitignore that lists a course/ folder.
> - A file prompts.md with all our prompts, word for word, in order, plus the tool used. Update it with every prompt we give you.
> - Commit as the page grows, one commit per step, each with a message that says what changed. Never squash or rewrite history. Commit author: "Alex Rodriguez and Oriol Arbonies".
> - A README.md saying what the page explains, with the link to it.
>
> For this first step, only set up the repository: .gitignore, a short README.md skeleton and prompts.md with this prompt. Commit and push. Do not build the page yet.

## Prompt 2

> Now build the first version of the page as a single index.html with plain HTML, CSS and JavaScript (no libraries). Use our own small pipe network: 6 junctions and 8 pipes, a unit flow entering at junction 1, junction 6 as the outlet with p = 0. Draw it as an SVG where pipe thickness shows its conductance x_e, and add one slider per pipe. Every time a slider moves, solve A(x) p = q (A(x) = sum of x_e times the matrix of pipe e) and show the pressure at each junction. Commit and push.

## Prompt 3

> Add the core of the page. The reader chooses which pipes are design variables (click a pipe or tick a checkbox) and which junction pressures are responses (click a junction). Compute the sensitivities dp_k/dx_e by both methods: direct (solve A dp/dx_e = -A_e p once per design variable) and adjoint (solve A^T lambda = -c once per response, then lambda^T A_e p). Count the linear solves each method actually performs and show the two counts side by side, highlighting the cheaper one (and showing a tie as a tie). Show the sensitivities in a table and state that both methods agree, with the largest difference. Commit and push.

## Prompt 4

> Add the explanation, keeping it short enough to read in two minutes: a one-line summary of the idea at the top; a section "Why the counts are what they are" deriving the direct and adjoint equations in three steps (rows versus columns of the table); three preset buttons (many design variables and one response, two design variables and every pressure, a tie); a button that checks the table against central finite differences; and a note explaining why, when the response is p1 (where the flow enters), every sensitivity is negative (c = q so lambda = -p and the derivative is minus a squared pressure drop), while other junctions can give positive values. Commit and push.

## Prompt 5

> Check the page before we trust it. Recompute the pressures and the full Jacobian independently (for example in Python with numpy) for the default conductances and compare every number shown on the page. Then test every interaction in a headless browser: each preset, the finite-difference check, ticking and unticking pipes and junctions, the sliders. Report every discrepancy, wrong statement or confusing text you find, but do not fix anything yet: list the problems first.

*(This step produced a list of 13 problems and changed no files, so it has no commit of its own.)*

## Prompt 6

> Solve all the problems.

## Prompt 7

> We reviewed the published page and want a few clarity improvements (no change to the maths):
> 1. In the sensitivity table, show positive values in a different colour from negative ones, so the sign discussion in "Why is dp1/dx_e never positive?" is visible at a glance.
> 2. Show each derivative only once per cell instead of the direct and adjoint values stacked; the green agreement box already says they match. Add a small toggle to show both methods if the reader wants.
> 3. In the two solve-count boxes, also show the shared analysis solve, for example "1 solve (+1 shared for p)", so the totals match the way the course counts (1 + responses or 1 + design variables).
> 4. Replace "Try it: tick e1 and p2" with a button that selects e1 and p2 for the reader.
> 5. On a phone, the sticky count bar at the bottom covers the content while scrolling; make it smaller or show it only when the count boxes are off screen.
> Commit and push.

## Prompt 8

> Final polish: make sure the page works on a phone screen, that no labels overlap the drawing, and that the text is clear for a classmate who missed the lecture. Finish the README.md with the page link (https://alexro67.github.io/Assignment_5/) and the repository link, check that prompts.md contains every prompt in order, commit and push. Then tell us how to enable GitHub Pages and confirm the full commit history is visible.
