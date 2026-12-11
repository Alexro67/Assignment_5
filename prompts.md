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
